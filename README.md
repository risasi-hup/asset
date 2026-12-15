[index (1).html](https://github.com/user-attachments/files/36356831/index.1.html)
[index (3).js](https://github.com/user-attachments/files/36356835/index.3.js)// Netlify Function: logoyu Trust Wallet "assets" yoluna GitHub'a yayınlar:
//   blockchains/smartchain/assets/<ChecksumAdres>/logo.png   (256×256 PNG)
//   blockchains/smartchain/assets/<ChecksumAdres>/info.json  (zincirdeki adlandırma ve resmi linklerden üretilir)
//   tokenlist.json                                           (Uniswap Token Lists biçimi; tokenlist.js bunu okur)
// Sonuç: https://raw.githubusercontent.com/<REPO>/HEAD/blockchains/smartchain/assets/<Adres>/logo.png  (kalıcı, hızlı, ağ geçidi gerektirmez)
//
// Ortam değişkenleri (Netlify → Site configuration → Environment variables):
//   GITHUB_TOKEN  zorunlu · yalnızca ASSETS_REPO deposuna "Contents: Read and write" izinli (fine-grained) kişisel erişim anahtarı
//   ASSETS_REPO   isteğe bağlı · varsayılan risasi-hup/assets  (tokenlist.js ile aynı)
//
// İzin: cüzdan imzası geçerli VE (kayıt sözleşmesi sahibi | bu token için ödeme yapmış cüzdan | bedelsiz kullanıcı).
// Başkasının kaydettiği tokenın logosu, sahibi olmayan biri tarafından değiştirilemez.
const { ethers } = require('ethers');
const crypto = require('crypto');
const REG = '0xF961EabC452152d3739AD40711c18c301d9bCf7f';
const ABI = [
  'function owner() view returns (address)',
  'function freeUser(address) view returns (bool)',
  'function paidService(address,address) view returns (bool)',
  'function getTokenService(address) view returns (tuple(bool registered,bool active,bool logoCancelled,string logoURI,string metadataURI,string websiteURI,string socialURI,string documentationURI,uint256 updatedAt,address registeredBy))'
];
const TABI = ['function name() view returns (string)', 'function symbol() view returns (string)', 'function decimals() view returns (uint8)'];
const REPO = process.env.ASSETS_REPO || 'risasi-hup/assets';
const J = (c, o) => ({ statusCode: c, headers: { 'content-type': 'application/json' }, body: JSON.stringify(o) });
const ZERO = '0x0000000000000000000000000000000000000000';
const https = (u) => { try { return new URL(u).protocol === 'https:' ? String(u) : ''; } catch (_) { return ''; } };

function checkPng(buf) {
  const sig = Buffer.from([0x89, 0x50, 0x4e, 0x47, 0x0d, 0x0a, 0x1a, 0x0a]);
  if (buf.length < 33 || !buf.subarray(0, 8).equals(sig)) throw Error('Dosya geçerli bir PNG değil');
  if (buf.length > 300 * 1024) throw Error('PNG çok büyük (en çok 300 KB)');
  const w = buf.readUInt32BE(16), h = buf.readUInt32BE(20);
  if (w !== 256 || h !== 256) throw Error('Trust Wallet yolu için logo tam 256×256 px olmalı (' + w + '×' + h + ' geldi)');
}

function linkName(u) {
  const h = (() => { try { return new URL(u).hostname.replace(/^www\./, ''); } catch (_) { return ''; } })();
  if (/(^|\.)(x|twitter)\.com$/.test(h)) return 'twitter';
  if (/(^|\.)(t|telegram)\.me$/.test(h) || h === 'telegram.org') return 'telegram';
  if (h.endsWith('medium.com')) return 'medium';
  if (h.endsWith('discord.gg') || h.endsWith('discord.com')) return 'discord';
  if (h.endsWith('github.com')) return 'github';
  if (h.endsWith('reddit.com')) return 'reddit';
  if (h.endsWith('youtube.com')) return 'youtube';
  if (h.endsWith('facebook.com')) return 'facebook';
  return 'blog';
}

exports.handler = async (e) => {
  try {
    if (e.httpMethod !== 'POST') return J(405, { error: 'POST gerekli' });
    const GT = process.env.GITHUB_TOKEN;
    if (!GT) return J(500, { error: 'Sunucuda GITHUB_TOKEN tanımlı değil (Netlify → Environment variables).' });
    if (!/^[\w.-]+\/[\w.-]+$/.test(REPO)) return J(500, { error: 'ASSETS_REPO "kullanici/depo" biçiminde olmalı' });
    const b = JSON.parse(e.body || '{}');

    const m = /^RSM-ASSETS (\d+)$/.exec(b.msg || '');
    if (!m || Math.abs(Date.now() - Number(m[1])) > 10 * 60 * 1000) throw Error('İmza süresi dolmuş, tekrar deneyin');
    const who = ethers.verifyMessage(b.msg, b.sig);
    if (!ethers.isAddress(b.token)) throw Error('Geçersiz token adresi');
    const tk = ethers.getAddress(b.token);

    const p = new ethers.JsonRpcProvider('https://bsc-dataseed.binance.org', 56);
    const reg = new ethers.Contract(REG, ABI, p);
    const isOwner = (await reg.owner()).toLowerCase() === who.toLowerCase();
    const sv = await reg.getTokenService(tk);
    if (!isOwner) {
      if (sv.logoCancelled) throw Error('Bu token için logo hizmeti iptal edilmiş');
      const by = String(sv.registeredBy || ZERO).toLowerCase();
      const mine = by === who.toLowerCase();
      if (by !== ZERO && !mine) throw Error('Bu token başka bir cüzdan tarafından kaydedilmiş; yalnızca o cüzdan ya da yönetici yayınlayabilir.');
      const ok = mine || (await reg.freeUser(who)) || (await reg.paidService(who, tk));
      if (!ok) throw Error('Bu cüzdan için ödenmiş hizmet hakkı yok. Önce 1. adımda hizmet hakkı alın.');
    }

    const png = Buffer.from(String(b.logo || ''), 'base64');
    checkPng(png);

    const t = new ethers.Contract(tk, TABI, p);
    const [name, symbol, dec] = await Promise.all([t.name(), t.symbol(), t.decimals()]);
    const links = [];
    const add = (u, n) => { const h = https(u); if (h) links.push({ name: n || linkName(h), url: h }); };
    add(sv.socialURI); add(sv.documentationURI, 'docs');
    const web = https(sv.websiteURI);
    const desc = String(b.description || '').replace(/[\u0000-\u001f]/g, ' ').trim().slice(0, 400) || (name + ' (' + symbol + ') BNB Smart Chain üzerinde BEP20 tokenıdır.');
    const info = {
      name, type: 'BEP20', symbol, decimals: Number(dec), website: web, description: desc,
      explorer: 'https://bscscan.com/token/' + tk, status: 'active', id: tk
    };
    if (links.length) info.links = links;

    const gh = (path, opt = {}) => fetch('https://api.github.com/repos/' + REPO + path, Object.assign({}, opt, {
      headers: Object.assign({ authorization: 'Bearer ' + GT, accept: 'application/vnd.github+json', 'x-github-api-version': '2022-11-28', 'user-agent': 'rsm-assets', 'content-type': 'application/json' }, opt.headers || {})
    }));
    const rr = await gh('');
    if (!rr.ok) throw Error('GitHub deposuna erişilemedi (' + REPO + ', ' + rr.status + '). GITHUB_TOKEN ve ASSETS_REPO değerlerini kontrol edin.');
    const branch = (await rr.json()).default_branch || 'master';
    const blobSha = (buf) => crypto.createHash('sha1').update(Buffer.concat([Buffer.from('blob ' + buf.length + '\0'), buf])).digest('hex');
    const getFile = async (path) => {
      const g = await gh('/contents/' + path.split('/').map(encodeURIComponent).join('/') + '?ref=' + encodeURIComponent(branch));
      if (g.status === 404) return null;
      if (!g.ok) throw Error('GitHub okuma hatası (' + g.status + ')');
      return g.json();
    };
    const putFile = async (path, buf, msg) => {
      for (let i = 0; i < 2; i++) {
        const cur = await getFile(path);
        if (cur && cur.sha === blobSha(buf)) return false;
        const r = await gh('/contents/' + path.split('/').map(encodeURIComponent).join('/'), {
          method: 'PUT', body: JSON.stringify({ message: msg, content: buf.toString('base64'), branch, sha: cur ? cur.sha : undefined })
        });
        if (r.ok) return true;
        if (r.status !== 409 && r.status !== 422) throw Error('GitHub yazma hatası (' + r.status + ')');
      }
      throw Error('GitHub yazma çakışması; birkaç saniye sonra tekrar deneyin');
    };

    const dir = 'blockchains/smartchain/assets/' + tk;
    const raw = 'https://raw.githubusercontent.com/' + REPO + '/HEAD/' + dir + '/logo.png';
    const c1 = await putFile(dir + '/logo.png', png, 'logo: ' + symbol + ' ' + tk);
    const c2 = await putFile(dir + '/info.json', Buffer.from(JSON.stringify(info, null, 2) + '\n'), 'info: ' + symbol + ' ' + tk);

    // tokenlist.json: Uniswap Token Lists biçimi; tokenlist.js depodaki bu dosyadan hangi tokenlara bakacağını öğrenir
    let listChanged = false;
    for (let i = 0; i < 2 && !listChanged; i++) {
      const cur = await getFile('tokenlist.json');
      let list = { name: 'Token Güncelleme Makinesi · BNB Smart Chain', tokens: [] };
      if (cur && cur.content) { try { list = JSON.parse(Buffer.from(cur.content, 'base64').toString('utf8')); } catch (_) {} }
      if (!Array.isArray(list.tokens)) list.tokens = [];
      const row = { chainId: 56, address: tk, name, symbol, decimals: Number(dec), logoURI: raw };
      const k = list.tokens.findIndex((x) => x && String(x.address).toLowerCase() === tk.toLowerCase());
      if (k >= 0) { if (JSON.stringify(list.tokens[k]) === JSON.stringify(row)) break; list.tokens[k] = row; } else list.tokens.push(row);
      list.timestamp = new Date().toISOString();
      const v = list.version || { major: 1, minor: 0, patch: 0 };
      list.version = { major: v.major || 1, minor: v.minor || 0, patch: (v.patch || 0) + 1 };
      const buf = Buffer.from(JSON.stringify(list, null, 2) + '\n');
      const r = await gh('/contents/tokenlist.json', { method: 'PUT', body: JSON.stringify({ message: 'tokenlist: ' + symbol, content: buf.toString('base64'), branch, sha: cur ? cur.sha : undefined }) });
      if (r.ok) listChanged = true; else if (r.status !== 409 && r.status !== 422) throw Error('tokenlist.json yazılamadı (' + r.status + ')');
    }

    return J(200, {
      ok: true, repo: REPO, branch, path: dir, symbol, raw,
      cdn: 'https://cdn.jsdelivr.net/gh/' + REPO + '@' + branch + '/' + dir + '/logo.png',
      changed: { logo: c1, info: c2, tokenlist: listChanged }
    });
  } catch (err) { return J(400, { error: String(err.message || err) }); }
};
