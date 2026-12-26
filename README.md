// Röle: imzayı + zincirdeki yetkiyi doğrular, logo / info.json / tokenlist.json dosyalarını GitHub'a yazar.
// Ortam değişkenleri: GITHUB_TOKEN (zorunlu, repo içeriği yazma izni), ASSETS_REPO (varsayılan risasi-hup/asset),
// ASSETS_BRANCH (boş = varsayılan dal), REGISTRY, BSC_RPC. package.json içine "ethers": "^6.13.0" ekleyin.
const { ethers } = require('ethers');
const REPO = process.env.ASSETS_REPO || 'risasi-hup/asset';
const BRANCH = process.env.ASSETS_BRANCH || '';
const REG = process.env.REGISTRY || '0xF961EabC452152d3739AD40711c18c301d9bCf7f';
const RPC = process.env.BSC_RPC || 'https://bsc-dataseed.binance.org';
const GH = 'https://api.github.com/repos/' + REPO + '/contents/';
const ref = BRANCH ? '?ref=' + BRANCH : '';
const H = () => ({ Authorization: 'Bearer ' + process.env.GITHUB_TOKEN, Accept: 'application/vnd.github+json', 'User-Agent': 'rsm-assets', 'X-GitHub-Api-Version': '2022-11-28' });
const out = (c, o) => ({ statusCode: c, headers: { 'content-type': 'application/json' }, body: JSON.stringify(o) });
const b64 = s => Buffer.from(s).toString('base64');

async function put(path, content64, msg, tries = 3) {
  const g = await fetch(GH + path + ref, { headers: H() });
  let sha;
  if (g.ok) { const j = await g.json(); if ((j.content || '').replace(/\n/g, '') === content64) return false; sha = j.sha; }
  else if (g.status !== 404) throw new Error('GitHub okuma hatası ' + g.status);
  const p = await fetch(GH + path, { method: 'PUT', headers: H(), body: JSON.stringify({ message: msg, content: content64, sha, ...(BRANCH ? { branch: BRANCH } : {}) }) });
  if (p.status === 409 && tries > 1) return put(path, content64, msg, tries - 1);
  if (!p.ok) throw new Error('GitHub yazma hatası ' + p.status + ' ' + (await p.text()).slice(0, 160));
  return true;
}
const kind = u => { try { const h = new URL(u).hostname; return /x\.com|twitter/.test(h) ? 'twitter' : /t\.me|telegram/.test(h) ? 'telegram' : /github/.test(h) ? 'github' : /discord/.test(h) ? 'discord' : /medium/.test(h) ? 'medium' : 'blog'; } catch { return 'blog'; } };

exports.handler = async ev => {
  // Teşhis: tarayıcıda /.netlify/functions/assets adresini açın
  if (ev.httpMethod === 'GET') {
    const x = process.env.GITHUB_TOKEN ? await fetch('https://api.github.com/repos/' + REPO, { headers: H() }) : null;
    return out(200, { servis: 'calisiyor', githubToken: !!x, depoYaniti: x && x.status, depo: REPO });
  }
  if (ev.httpMethod !== 'POST') return out(405, { error: 'POST gerekli' });
  if (!process.env.GITHUB_TOKEN) return out(500, { error: 'GITHUB_TOKEN tanımlı değil (Netlify → Site settings → Environment variables).' });
  try {
    const b = JSON.parse(ev.body || '{}');
    if (!ethers.isAddress(b.token)) return out(400, { error: 'Geçersiz token adresi' });
    // İmza tokene ve logoya bağlıdır: başka token ya da başka görsel için kullanılamaz
    const [tag, ts, forToken, hash] = String(b.msg || '').split('|');
    if (tag !== 'RSM-ASSETS' || !(Math.abs(Date.now() - Number(ts)) <= 10 * 60 * 1000)) return out(401, { error: 'İmza süresi doldu ya da sayfa eski; yenileyip tekrar deneyin.' });
    const signer = ethers.verifyMessage(b.msg, b.sig), token = ethers.getAddress(b.token);
    const png = Buffer.from(b.logo || '', 'base64');
    if (png.length < 100 || png.length > 600000 || png.readUInt32BE(0) !== 0x89504e47) return out(400, { error: 'Logo geçerli bir PNG olmalı.' });

    if (forToken !== token || hash !== ethers.sha256(png)) return out(401, { error: 'İmza bu token ve bu logo için atılmamış.' });

    const p = new ethers.JsonRpcProvider(RPC, 56, { staticNetwork: true });
    const reg = new ethers.Contract(REG, ['function owner() view returns (address)', 'function getTokenService(address) view returns (tuple(bool registered,bool active,bool logoCancelled,string logoURI,string metadataURI,string websiteURI,string socialURI,string documentationURI,uint256 updatedAt,address registeredBy))'], p);
    const tk = new ethers.Contract(token, ['function name() view returns (string)', 'function symbol() view returns (string)', 'function decimals() view returns (uint8)', 'function owner() view returns (address)', 'function getOwner() view returns (address)', 'function hasRole(bytes32,address) view returns (bool)'], p);
    const [svc, name, symbol, dec] = await Promise.all([reg.getTokenService(token), tk.name(), tk.symbol(), tk.decimals()]);
    // Sözleşme V4 ile aynı kural: yalnızca token sahibi; registry yöneticisi için istisna yok
    let who = await tk.owner().catch(() => null);
    if (!who || who === ethers.ZeroAddress) who = await tk.getOwner().catch(() => null);
    const mine = who === signer || await tk.hasRole(ethers.ZeroHash, signer).catch(() => false);
    if (!mine) return out(403, { error: 'Bu cüzdan token sahibi değil. Token sahibi: ' + (who || 'okunamadı') });
    if (!svc.registered || !svc.active || svc.logoCancelled) return out(403, { error: !svc.registered ? 'Token zincirde kayıtlı değil.' : !svc.active ? 'Token kaydı pasif.' : 'Logo kaydı iptal edilmiş.' });

    const dir = 'blockchains/smartchain/assets/' + token + '/';
    const raw = 'https://raw.githubusercontent.com/' + REPO + '/HEAD/' + dir + 'logo.png';
    const cdn = 'https://cdn.jsdelivr.net/gh/' + REPO + '/' + dir + 'logo.png';
    const links = [[svc.socialURI], [svc.documentationURI, 'docs']].filter(x => /^https?:\/\//.test(x[0] || '')).map(x => ({ name: x[1] || kind(x[0]), url: x[0] }));
    const info = { name, type: 'BEP20', symbol, decimals: Number(dec), website: /^https?:\/\//.test(svc.websiteURI || '') ? svc.websiteURI : '', description: name + ' (' + symbol + ') — BNB Smart Chain BEP20 token.', explorer: 'https://bscscan.com/token/' + token, status: 'active', id: token, links };
    const changed = {};
    // GitHub aynı dala paralel yazmada çakışma (409) verir: sırayla yaz
    changed.logo = await put(dir + 'logo.png', png.toString('base64'), 'logo ' + symbol);
    changed.info = await put(dir + 'info.json', b64(JSON.stringify(info, null, 2)), 'info ' + symbol);

    // DEX köprüsü: Uniswap token-list standardında tokenlist.json (PancakeSwap, 1inch vb. liste URL'si olarak ekleyebilir)
    let list = { name: 'Karakuzular Network Token List', timestamp: '', version: { major: 1, minor: 0, patch: 0 }, keywords: ['bsc'], tokens: [] };
    const g = await fetch(GH + 'tokenlist.json' + ref, { headers: H() });
    // Liste okunamazsa dur: aksi hâlde eski tokenlerin üstüne yeni liste yazılır
    if (g.ok) list = JSON.parse(Buffer.from((await g.json()).content, 'base64').toString());
    else if (g.status !== 404) throw new Error('tokenlist.json okunamadı ' + g.status);
    const entry = { chainId: 56, address: token, name, symbol, decimals: Number(dec), logoURI: raw };
    const i = list.tokens.findIndex(x => x.address.toLowerCase() === token.toLowerCase());
    if (JSON.stringify(i >= 0 ? list.tokens[i] : null) !== JSON.stringify(entry)) {
      if (i >= 0) list.tokens[i] = entry; else list.tokens.push(entry);
      list.version.patch++; list.timestamp = new Date().toISOString();
      changed.tokenlist = await put('tokenlist.json', b64(JSON.stringify(list, null, 2)), 'tokenlist ' + symbol);
    } else changed.tokenlist = false;
    return out(200, { raw, cdn, repo: REPO, changed });
  } catch (e) { return out(500, { error: String(e && e.message || e).slice(0, 300) }); }
};
