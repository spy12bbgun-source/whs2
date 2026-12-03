<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover,maximum-scale=1">
<title>สแกนบาร์โค้ด · WMS</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { background: #000; color: #fff; font: 16px/1.5 "Sarabun", "Noto Sans Thai", sans-serif; overflow: hidden; height: 100vh; height: 100dvh; }
  video { position: fixed; inset: 0; width: 100%; height: 100%; object-fit: cover; }
  #frame { position: fixed; left: 50%; top: 45%; width: min(80vw, 62vh); aspect-ratio: 1; transform: translate(-50%, -50%); border-radius: 18px; box-shadow: 0 0 0 200vmax rgba(0,0,0,.6); }
  #frame i { position: absolute; width: 34px; height: 34px; border: 4px solid #4ade80; }
  #frame i:nth-child(1) { left: 0; top: 0; border-right: 0; border-bottom: 0; border-radius: 18px 0 0 0; }
  #frame i:nth-child(2) { right: 0; top: 0; border-left: 0; border-bottom: 0; border-radius: 0 18px 0 0; }
  #frame i:nth-child(3) { left: 0; bottom: 0; border-right: 0; border-top: 0; border-radius: 0 0 0 18px; }
  #frame i:nth-child(4) { right: 0; bottom: 0; border-left: 0; border-top: 0; border-radius: 0 0 18px 0; }
  #laser { position: absolute; left: 8%; right: 8%; height: 2px; background: #f43f5e; box-shadow: 0 0 12px 2px #f43f5e; animation: go 1.8s ease-in-out infinite alternate; }
  @keyframes go { from { top: 8% } to { top: 92% } }
  header { position: fixed; top: 0; left: 0; right: 0; padding: calc(14px + env(safe-area-inset-top)) 16px 14px; display: flex; justify-content: space-between; align-items: center; z-index: 2; }
  footer { position: fixed; left: 0; right: 0; bottom: 0; padding: 14px 16px calc(18px + env(safe-area-inset-bottom)); text-align: center; z-index: 2; }
  button, label.btn { font: inherit; color: #fff; background: rgba(255,255,255,.16); border: 0; border-radius: 999px; padding: 10px 18px; cursor: pointer; display: inline-block; }
  #msg { margin-bottom: 12px; }
  #done { position: fixed; inset: 0; background: #052e16; display: none; flex-direction: column; align-items: center; justify-content: center; gap: 16px; padding: 24px; text-align: center; z-index: 5; }
  #done b { font-size: 26px; word-break: break-all; }
  .hide { display: none !important; }
</style>
</head>
<body>
<video id="v" playsinline muted autoplay></video>
<div id="frame"><i></i><i></i><i></i><i></i><div id="laser"></div></div>
<header><button id="close">✕ ปิด</button><span>สแกนบาร์โค้ด</span><button id="torch" class="hide">🔦 ไฟ</button></header>
<footer>
  <div id="msg">กำลังเปิดกล้อง…</div>
  <label class="btn">🖼️ ถ่ายรูป / เลือกรูปแทน<input id="file" type="file" accept="image/*" capture="environment" class="hide"></label>
</footer>
<div id="done"><div style="font-size:56px">✓</div><b id="code"></b><div id="hint"></div><button id="copy" class="hide">คัดลอกรหัส</button><button id="again" class="hide">สแกนต่อ</button></div>
<script src="https://cdn.jsdelivr.net/npm/@zxing/library@0.21.3/umd/index.min.js"></script>
<script>
const $ = id => document.getElementById(id);
const video = $('v'), canvas = document.createElement('canvas'), ctx = canvas.getContext('2d', { willReadFrequently: true });
let stream = null, running = false, last = '', turn = 0, native = null, reader = null;

async function setupDecoders() {
  try {
    if ('BarcodeDetector' in window) {
      const have = await BarcodeDetector.getSupportedFormats();
      if (have.includes('code_128')) native = new BarcodeDetector({ formats: ['code_128', 'qr_code', 'code_39', 'ean_13'].filter(f => have.includes(f)) });
    }
  } catch (e) { native = null; }
  if (window.ZXing) {
    const Z = window.ZXing, hints = new Map();
    hints.set(Z.DecodeHintType.POSSIBLE_FORMATS, [Z.BarcodeFormat.CODE_128, Z.BarcodeFormat.QR_CODE, Z.BarcodeFormat.CODE_39, Z.BarcodeFormat.EAN_13]);
    hints.set(Z.DecodeHintType.TRY_HARDER, true);
    reader = new Z.MultiFormatReader(); reader.setHints(hints);
  }
}
/* วาดภาพลงแคนวาส หมุนได้ เพราะบาร์โค้ดบนป้ายมักเป็นแนวตั้ง */
function paint(src, sx, sy, sw, sh, max, rot) {
  const k = Math.min(1, max / Math.max(sw, sh)), w = Math.round(sw * k), h = Math.round(sh * k);
  canvas.width = rot ? h : w; canvas.height = rot ? w : h;
  ctx.save(); if (rot) { ctx.translate(h, 0); ctx.rotate(Math.PI / 2); }
  ctx.drawImage(src, sx, sy, sw, sh, 0, 0, w, h); ctx.restore();
}
function zxing() {
  if (!reader) return '';
  const Z = window.ZXing;
  try { return reader.decodeWithState(new Z.BinaryBitmap(new Z.HybridBinarizer(new Z.HTMLCanvasElementLuminanceSource(canvas)))).getText(); }
  catch (e) { return ''; }
}
async function read(src, w, h, full) {
  if (native) { try { const r = await native.detect(src); if (r.length) return r[0].rawValue; } catch (e) {} }
  const s = Math.min(w, h) * (full ? 1 : 0.85), box = full ? [0, 0, w, h] : [(w - s) / 2, (h - s) / 2, s, s];
  const rots = full ? [0, 1] : [turn++ % 2];          // กล้องสด: สลับอ่านแนวนอน/แนวตั้งทีละเฟรม
  for (const max of full ? [1600, 1000, 2400] : [900]) for (const rot of rots) { paint(src, ...box, max, rot); const t = zxing(); if (t) return t; }
  return '';
}
async function loop() {
  if (!running) return;
  if (video.readyState >= 2 && video.videoWidth) {
    const t = (await read(video, video.videoWidth, video.videoHeight)).trim();
    if (t && running) {
      if (t === last) return found(t);           // อ่านได้ค่าเดิมสองครั้งจึงรับ กันอ่านผิด
      last = t; turn--;
    }
  }
  setTimeout(loop, 90);
}
async function start() {
  $('done').style.display = 'none'; last = '';
  try {
    stream = await navigator.mediaDevices.getUserMedia({ audio: false, video: { facingMode: { ideal: 'environment' }, width: { ideal: 1920 }, height: { ideal: 1080 } } });
    video.srcObject = stream; await video.play().catch(() => {});
    const track = stream.getVideoTracks()[0], cap = track.getCapabilities ? track.getCapabilities() : {};
    if (cap.focusMode && cap.focusMode.includes('continuous')) track.applyConstraints({ advanced: [{ focusMode: 'continuous' }] }).catch(() => {});
    if (cap.torch) { let on = false; $('torch').classList.remove('hide'); $('torch').onclick = () => { on = !on; track.applyConstraints({ advanced: [{ torch: on }] }); }; }
    $('msg').textContent = 'วางบาร์โค้ดให้อยู่ในกรอบ (แนวไหนก็ได้) ระบบจะอ่านเอง';
    running = true; loop();
  } catch (e) { $('msg').textContent = 'เปิดกล้องไม่ได้ (' + (e.name || e) + ') อนุญาตกล้องให้หน้านี้ หรือกดถ่ายรูปแทน'; }
}
function stop() { running = false; if (stream) stream.getTracks().forEach(t => t.stop()); stream = null; }
function beep() {
  try { const a = new (window.AudioContext || window.webkitAudioContext)(), o = a.createOscillator(); o.frequency.value = 1200; o.connect(a.destination); o.start(); o.stop(a.currentTime + 0.12); } catch (e) {}
  if (navigator.vibrate) navigator.vibrate(120);
}
function found(code) {
  stop(); beep(); $('code').textContent = code; $('done').style.display = 'flex';
  if (window.opener && !window.opener.closed) {      // เปิดมาจากแอป → ส่งค่ากลับแล้วปิดตัวเอง
    window.opener.postMessage({ type: 'wms-scan', code: code }, '*');
    $('hint').textContent = 'ส่งกลับเข้าแอปแล้ว';
    setTimeout(() => { window.close(); $('hint').textContent = 'ส่งกลับเข้าแอปแล้ว ปิดหน้านี้ได้เลย'; $('again').classList.remove('hide'); }, 700);
  } else {
    $('hint').textContent = 'หน้านี้ไม่ได้เปิดจากแอป คัดลอกรหัสไปวางในช่องสแกน';
    $('copy').classList.remove('hide'); $('again').classList.remove('hide');
  }
}
$('copy').onclick = () => navigator.clipboard.writeText($('code').textContent).then(() => $('copy').textContent = 'คัดลอกแล้ว');
$('again').onclick = start;
$('close').onclick = () => { stop(); window.close(); $('msg').textContent = 'ปิดแท็บนี้เพื่อกลับไปที่แอป'; };
$('file').onchange = e => {
  const f = e.target.files[0]; e.target.value = ''; if (!f) return;
  const img = new Image();
  img.onload = async () => { const t = (await read(img, img.naturalWidth, img.naturalHeight, true)).trim(); URL.revokeObjectURL(img.src); if (t) found(t); else $('msg').textContent = 'อ่านจากรูปไม่ได้ ถ่ายให้ชัดและใกล้ขึ้น'; };
  img.src = URL.createObjectURL(f);
};
document.addEventListener('visibilitychange', () => { if (document.hidden) stop(); else if (!stream && $('done').style.display !== 'flex') start(); });
setupDecoders().then(start);
</script>
</body>
</html>
