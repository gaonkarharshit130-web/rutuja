<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>A Wish For You ✨</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap" rel="stylesheet">
<style>
  *{margin:0;padding:0;box-sizing:border-box}
  html,body{width:100%;height:100%;overflow:hidden}
  body{background:radial-gradient(circle at 50% 30%,#7b2ff7 0%,#4a0d8f 45%,#1e0342 100%);
       font-family:Poppins,sans-serif;color:#fff;text-align:center}
  canvas{position:fixed;inset:0;z-index:1;pointer-events:none}
  .layer{position:fixed;inset:0;z-index:2;display:flex;flex-direction:column;align-items:center;justify-content:center;
         padding:24px;opacity:0;visibility:hidden;transition:opacity .8s,visibility .8s}
  .layer.show{opacity:1;visibility:visible}
  .big{font-family:Poppins,sans-serif;font-size:clamp(24px,6.5vw,40px);font-weight:600;line-height:1.5;max-width:700px;
       text-shadow:0 0 12px #ff9df5,0 0 30px #c45cff}
  button{font:600 18px Poppins,sans-serif;color:#4a0d8f;background:#fff;border:0;border-radius:40px;
         padding:14px 34px;cursor:pointer;box-shadow:0 0 25px #ff9df5;animation:pulse 1.4s infinite}
  @keyframes pulse{50%{transform:scale(1.07)}}
  .cursor{animation:blink .7s infinite}
  @keyframes blink{50%{opacity:0}}

  .lantern{position:fixed;bottom:-220px;z-index:1;animation:fly linear forwards}
  @keyframes fly{
    25%{margin-left:25px} 50%{margin-left:-20px} 75%{margin-left:18px}
    to{transform:translateY(calc(-100vh - 440px))}
  }

  #rocketText{justify-content:flex-start;padding-top:12vh;gap:18px;pointer-events:none}
  .line{font-family:Poppins,sans-serif;font-size:clamp(19px,5vw,30px);text-shadow:0 0 15px #ffd86b;
        animation:pop .8s cubic-bezier(.2,1.6,.4,1) both}
  @keyframes pop{from{opacity:0;transform:scale(.3)}}

  #bears svg{width:min(94vw,520px);height:auto;overflow:visible}
  .flame{animation:flick .25s infinite alternate}
  @keyframes flick{to{opacity:.4}}
  .bearL>circle,.bearL>ellipse,.bearR>circle,.bearR>ellipse{filter:drop-shadow(0 3px 3px #0004)}
  .eye{transform-box:fill-box;transform-origin:center;animation:eye 3.5s infinite}
  @keyframes eye{0%,92%,100%{transform:scaleY(1)}95%{transform:scaleY(.1)}}
  #bears svg{animation:breathe 2.2s ease-in-out infinite}
  @keyframes breathe{50%{transform:translateY(-8px) scale(1.02)}}
  .bearL{animation:inL 1.6s ease-out both}
  .bearR{animation:inR 1.6s ease-out both}
  @keyframes inL{from{transform:translateX(-500px)}}
  @keyframes inR{from{transform:translateX(500px)}}
  .armL{transform-origin:170px 215px;animation:clinkL 1.4s 1.7s ease-in-out 3}
  .armR{transform-origin:350px 215px;animation:clinkR 1.4s 1.7s ease-in-out 3}
  @keyframes clinkL{50%{transform:rotate(-14deg) translateX(14px)}}
  @keyframes clinkR{50%{transform:rotate(14deg) translateX(-14px)}}

  .polaroid{background:#fff;color:#4a0d8f;padding:12px 12px 16px;border-radius:8px;width:min(78vw,340px);
            box-shadow:0 15px 45px #0008,0 0 30px #ff9df588;animation:photoIn 1s cubic-bezier(.2,1.3,.4,1) both}
  .frame{width:100%;aspect-ratio:4/5;max-height:55vh;border-radius:4px;overflow:hidden;
         background:linear-gradient(135deg,#ffb3ec,#b69cff);display:flex;align-items:center;justify-content:center;font-size:70px}
  .frame img{width:100%;height:100%;object-fit:cover}
  .polaroid p{font-family:Poppins,sans-serif;font-size:18px;font-weight:600;margin-top:10px}
  @keyframes photoIn{from{opacity:0;transform:translateY(80px) rotate(-15deg) scale(.6)}}
  .out{transition:.6s;opacity:0;transform:translateX(-120vw) rotate(-20deg)}
  #final button{margin-top:28px}
  #music{position:fixed;z-index:3;left:50%;bottom:8px;transform:translateX(-50%);width:200px;height:200px;
         border-radius:16px;overflow:hidden;box-shadow:0 0 25px #c45cff;display:none}
  body.music #music{display:block}
  body.music .layer{padding-bottom:220px}
  body.music .frame{max-height:36vh}
  body.music #bears svg{max-height:36vh}
</style>
</head>
<body>

<canvas id="sky"></canvas>
<div id="music"><div id="yt"></div></div>

<div class="layer show" id="start">
  <p class="big" style="margin-bottom:30px">I have something for you 🎁</p>
  <button id="openBtn">Tap to Open ✨</button>
</div>
<div class="layer" id="msg"><p class="big"><span id="typed"></span><span class="cursor">|</span></p></div>
<div class="layer" id="rocketText"></div>

<div class="layer" id="bears">
  <svg viewBox="0 0 520 380" aria-label="Two bears cheering">
    <defs><radialGradient id="f1" cx="40%" cy="35%" r="70%"><stop offset="0" stop-color="#d99a68"/><stop offset="1" stop-color="#8a5530"/></radialGradient>
    <radialGradient id="f2" cx="40%" cy="35%" r="70%"><stop offset="0" stop-color="#fff"/><stop offset="1" stop-color="#d3bfb3"/></radialGradient></defs>
    <g class="bearL">
      <ellipse cx="135" cy="270" rx="72" ry="82" fill="url(#f1)"/>
      <ellipse cx="135" cy="285" rx="44" ry="52" fill="#f1cfa5"/>
      <ellipse cx="100" cy="345" rx="34" ry="21" fill="#9c6238"/><ellipse cx="170" cy="345" rx="34" ry="21" fill="#9c6238"/>
      <circle cx="80" cy="95" r="28" fill="url(#f1)"/><circle cx="190" cy="95" r="28" fill="url(#f1)"/>
      <circle cx="80" cy="95" r="14" fill="#f1cfa5"/><circle cx="190" cy="95" r="14" fill="#f1cfa5"/>
      <circle cx="135" cy="150" r="72" fill="url(#f1)"/>
      <ellipse cx="135" cy="175" rx="34" ry="27" fill="#f1cfa5"/>
      <g class="eye"><circle cx="108" cy="140" r="9" fill="#2b1608"/><circle cx="111" cy="137" r="3" fill="#fff"/></g><g class="eye"><circle cx="162" cy="140" r="9" fill="#2b1608"/><circle cx="165" cy="137" r="3" fill="#fff"/></g>
      <ellipse cx="135" cy="163" rx="11" ry="8" fill="#2b1608"/>
      <path d="M120 180q15 16 30 0" stroke="#2b1608" stroke-width="4" fill="none" stroke-linecap="round"/>
      <circle cx="90" cy="168" r="11" fill="#ff7aa8" opacity=".6"/><circle cx="180" cy="168" r="11" fill="#ff7aa8" opacity=".6"/>
      <g class="armL">
        <path d="M170 225L232 215" stroke="#9c6238" stroke-width="34" stroke-linecap="round"/>
        <path d="M222 165h34l-4 34q-13 14-26 0z" fill="#ffd86b" stroke="#fff" stroke-width="3"/>
        <path d="M239 208v24M228 233h22" stroke="#fff" stroke-width="4"/>
      </g>
    </g>
    <g class="bearR">
      <ellipse cx="385" cy="270" rx="72" ry="82" fill="url(#f2)"/>
      <ellipse cx="385" cy="285" rx="44" ry="52" fill="#ffd3e2"/>
      <ellipse cx="350" cy="345" rx="34" ry="21" fill="#dccbc0"/><ellipse cx="420" cy="345" rx="34" ry="21" fill="#dccbc0"/>
      <circle cx="330" cy="95" r="28" fill="url(#f2)"/><circle cx="440" cy="95" r="28" fill="url(#f2)"/>
      <circle cx="330" cy="95" r="14" fill="#ffd3e2"/><circle cx="440" cy="95" r="14" fill="#ffd3e2"/>
      <circle cx="385" cy="150" r="72" fill="url(#f2)"/>
      <ellipse cx="385" cy="175" rx="34" ry="27" fill="#fff"/>
      <g class="eye"><circle cx="358" cy="140" r="9" fill="#2b1608"/><circle cx="361" cy="137" r="3" fill="#fff"/></g><g class="eye"><circle cx="412" cy="140" r="9" fill="#2b1608"/><circle cx="415" cy="137" r="3" fill="#fff"/></g>
      <ellipse cx="385" cy="163" rx="11" ry="8" fill="#2b1608"/>
      <path d="M370 180q15 16 30 0" stroke="#2b1608" stroke-width="4" fill="none" stroke-linecap="round"/>
      <circle cx="340" cy="168" r="11" fill="#ff7aa8" opacity=".6"/><circle cx="430" cy="168" r="11" fill="#ff7aa8" opacity=".6"/>
      <g class="armR">
        <path d="M350 225L288 215" stroke="#dccbc0" stroke-width="34" stroke-linecap="round"/>
        <path d="M264 165h34l-4 34q-13 14-26 0z" fill="#ff8ad0" stroke="#fff" stroke-width="3"/>
        <path d="M281 208v24M270 233h22" stroke="#fff" stroke-width="4"/>
      </g>
    </g>
  </svg>
  <p class="big">Cheers to us! 🥂</p>
</div>

<div class="layer" id="photos"></div>

<div class="layer" id="final">
  <p class="big" id="finalText"></p>
  <button onclick="location.reload()">Replay 🔁</button>
</div>

<script src="https://www.youtube.com/iframe_api"></script>
<script>
/* ========= YAHAN APNA TEXT AUR PHOTOS BADLO ========= */
const CONFIG = {
  thankYou: "Thank you for filling my life with so much happiness 💜",
  middle:   "A new year is almost here... and my first wish is for you ✨",
  rockets: [
    "May every morning begin with your smile 🌸",
    "May all your dreams come true this year 🌟",
    "And may our bond stay this special forever 🤝"
  ],
  photos: [
    { src: "photo1.jpg", caption: "Sweet memories 💜" },
    { src: "photo2.jpg", caption: "Our crazy days 😄" },
    { src: "photo3.jpg", caption: "Many more to come ✨" }
  ],
  final: "Happy New Year 2027! 🎉<br>Stay happy, always 💜",
  songId: "04GHrEWbQkg"   // YouTube video ID
};
/* ==================================================== */

const $ = id => document.getElementById(id);
const wait = ms => new Promise(r => setTimeout(r, ms));
const rand = (a, b) => a + Math.random() * (b - a);
const show = id => $(id).classList.add('show');
const hide = id => $(id).classList.remove('show');

/* ---- Canvas: sparkles, fatake, rockets ---- */
const cv = $('sky'), ctx = cv.getContext('2d');
let W, H, stars = [], parts = [], rockets = [];
function resize(){
  const d = Math.min(devicePixelRatio || 1, 2);
  W = innerWidth; H = innerHeight;
  cv.width = W * d; cv.height = H * d;
  cv.style.width = W + 'px'; cv.style.height = H + 'px';
  ctx.setTransform(d, 0, 0, d, 0, 0);
  stars = Array.from({length: 90}, () => ({x: rand(0, W), y: rand(0, H), r: rand(1, 3.5), p: rand(0, 6.3)}));
}
addEventListener('resize', resize); resize();

let meteors = [], petals = [];
function burst(x, y, n = 90){
  const hue = rand(0, 360);
  const fx = document.createElement('div');
  fx.style.cssText = `position:fixed;inset:0;pointer-events:none;background:radial-gradient(circle at ${x}px ${y}px,hsla(${hue},100%,70%,.45),transparent 45%)`;
  document.body.appendChild(fx);
  fx.animate([{opacity: 1}, {opacity: 0}], 600).onfinish = () => fx.remove();
  for (let i = 0; i < n; i++){
    const a = rand(0, Math.PI * 2), s = Math.sqrt(Math.random()) * 7;
    parts.push({x, y, vx: Math.cos(a) * s, vy: Math.sin(a) * s, life: rand(.7, 1.1), color: `hsl(${hue + rand(-30, 30)},100%,70%)`});
  }
}
function launch(x, targetY){
  return new Promise(done => rockets.push({x, y: H + 30, targetY, done}));
}
function drawRocket(x, y){
  ctx.save(); ctx.translate(x, y);
  const f = rand(18, 30), fl = ctx.createLinearGradient(0, 24, 0, 24 + f);
  fl.addColorStop(0, '#fff6b0'); fl.addColorStop(1, 'rgba(255,80,0,0)');
  ctx.fillStyle = fl; ctx.beginPath(); ctx.moveTo(-7, 24); ctx.quadraticCurveTo(0, 24 + f * 1.6, 7, 24); ctx.fill();
  ctx.fillStyle = '#e8344e';
  for (const d of [-1, 1]){ ctx.beginPath(); ctx.moveTo(d * 9, 6); ctx.lineTo(d * 19, 28); ctx.lineTo(d * 8, 22); ctx.fill(); }
  const body = ctx.createLinearGradient(-11, 0, 11, 0);
  body.addColorStop(0, '#9aa0b5'); body.addColorStop(.4, '#fff'); body.addColorStop(1, '#7d8298');
  ctx.fillStyle = body; ctx.beginPath(); ctx.moveTo(0, -30); ctx.bezierCurveTo(15, -14, 12, 10, 9, 24);
  ctx.lineTo(-9, 24); ctx.bezierCurveTo(-12, 10, -15, -14, 0, -30); ctx.fill();
  ctx.fillStyle = '#4cc9ff'; ctx.strokeStyle = '#555b75'; ctx.lineWidth = 2;
  ctx.beginPath(); ctx.arc(0, -5, 5, 0, 7); ctx.fill(); ctx.stroke();
  ctx.restore();
}
function loop(t){
  ctx.clearRect(0, 0, W, H);
  for (const s of stars){
    const r = s.r * (0.6 + 0.6 * Math.abs(Math.sin(t / 600 + s.p)));
    ctx.globalAlpha = Math.abs(Math.sin(t / 700 + s.p));
    ctx.fillStyle = '#fff';
    ctx.beginPath();
    ctx.moveTo(s.x, s.y - r * 2);
    ctx.quadraticCurveTo(s.x, s.y, s.x + r * 2, s.y);
    ctx.quadraticCurveTo(s.x, s.y, s.x, s.y + r * 2);
    ctx.quadraticCurveTo(s.x, s.y, s.x - r * 2, s.y);
    ctx.quadraticCurveTo(s.x, s.y, s.x, s.y - r * 2);
    ctx.fill();
  }
  ctx.globalAlpha = 1;
  // shooting stars
  if (Math.random() < .006) meteors.push({x: rand(W * .3, W * 1.2), y: rand(0, H * .35), life: 1});
  meteors = meteors.filter(m => {
    m.x -= 9; m.y += 4.5; m.life -= .018;
    const g = ctx.createLinearGradient(m.x, m.y, m.x + 90, m.y - 45);
    g.addColorStop(0, `rgba(255,255,255,${Math.max(m.life, 0)})`); g.addColorStop(1, 'rgba(255,255,255,0)');
    ctx.strokeStyle = g; ctx.lineWidth = 2; ctx.beginPath(); ctx.moveTo(m.x, m.y); ctx.lineTo(m.x + 90, m.y - 45); ctx.stroke();
    return m.life > 0;
  });
  // floating petals
  if (petals.length < 22 && Math.random() < .08) petals.push({x: rand(0, W), y: -20, s: rand(4, 9), a: rand(0, 6), v: rand(.5, 1.4)});
  petals = petals.filter(f => {
    f.y += f.v; f.a += .02; f.x += Math.sin(f.a) * .8;
    ctx.save(); ctx.translate(f.x, f.y); ctx.rotate(f.a); ctx.scale(1, Math.abs(Math.cos(f.a * 1.7)) * .7 + .3);
    ctx.fillStyle = 'rgba(255,170,230,.65)'; ctx.beginPath(); ctx.ellipse(0, 0, f.s, f.s * .6, 0, 0, 7); ctx.fill(); ctx.restore();
    return f.y < H + 20;
  });
  rockets = rockets.filter(k => {
    k.v = Math.min((k.v || 2) + .22, H / 70);   // dheere se speed pakde
    k.y -= k.v;
    drawRocket(k.x, k.y);
    for (let i = 0; i < 4; i++) parts.push({x: k.x + rand(-4, 4), y: k.y + 34, vx: rand(-.7, .7), vy: rand(1, 4), life: rand(.3, .7), color: i % 2 ? '#ffb03a' : '#fff0a8'});
    parts.push({x: k.x, y: k.y + 46, vx: rand(-.5, .5), vy: rand(.3, 1), life: .6, color: 'rgba(200,190,220,.4)', r: 7});
    if (k.y > k.targetY) return true;
    burst(k.x, k.y, 140); k.done(); return false;
  });
  parts = parts.filter(p => {
    const ox = p.x, oy = p.y;
    p.x += p.vx; p.y += p.vy; p.vy += .05; p.vx *= .975; p.vy *= .985; p.life -= .011;
    if (p.life <= 0) return false;
    ctx.globalAlpha = Math.min(p.life, 1) * (p.life < .35 ? rand(.3, 1) : 1);   // twinkle
    ctx.strokeStyle = p.color; ctx.lineCap = 'round'; ctx.lineWidth = (p.r || 1.6) * 2;
    ctx.beginPath(); ctx.moveTo(ox - p.vx * 3, oy - p.vy * 3); ctx.lineTo(p.x, p.y); ctx.stroke();
    return true;
  });
  ctx.globalAlpha = 1;
  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);

/* ---- Song (official YouTube player) ---- */
let player, ready = false, wanted = false;
function startSong(){
  wanted = true;
  if (!ready) return;
  document.body.classList.add('music');
  player.playVideo();
}
window.onYouTubeIframeAPIReady = () => {
  document.body.classList.add('music');          // player ko tap se pehle load hone do
  player = new YT.Player('yt', {
    width: 200, height: 200, videoId: CONFIG.songId,
    playerVars: {playsinline: 1, loop: 1, playlist: CONFIG.songId},
    events: {onReady: () => { ready = true; if (wanted) startSong(); }}
  });
};

/* ---- Scenes ---- */
async function type(text){
  const el = $('typed'); el.textContent = '';
  for (const ch of Array.from(text)){ el.textContent += ch; await wait(65); }
}
function lantern(left, size, dur, delay){
  const d = document.createElement('div');
  d.className = 'lantern';
  d.style.cssText = `left:${left}%;animation-duration:${dur}s;animation-delay:${delay}s`;
  d.innerHTML = `<svg width="${size}" height="${size * 1.4}" viewBox="0 0 100 140" style="filter:drop-shadow(0 0 18px #ffb347)">
    <defs><radialGradient id="pg" cx="50%" cy="80%" r="75%"><stop offset="0" stop-color="#fff6c2"/><stop offset=".45" stop-color="#ffb347"/><stop offset="1" stop-color="#c2410c"/></radialGradient></defs>
    <path d="M20 10Q50-5 80 10Q100 60 72 115H28Q0 60 20 10Z" fill="url(#pg)"/>
    <path d="M36 4Q22 60 38 114M64 4Q78 60 62 114M50 3V114" stroke="#9a3412" stroke-width="1" fill="none" opacity=".45"/>
    <ellipse class="flame" cx="50" cy="96" rx="14" ry="18" fill="#fff3b0" opacity=".8"/>
    <rect x="28" y="113" width="44" height="7" rx="3" fill="#8a3b12"/>
    <path d="M50 122q10 9 0 16q-10-7 0-16" fill="#ffd32a"/></svg>`;
  document.body.appendChild(d);
  setTimeout(() => d.remove(), (dur + delay) * 1000);
}

async function play(){
  hide('start');
  startSong();

  // 1. Thank you message
  show('msg');
  await type(CONFIG.thankYou);
  await wait(2500); hide('msg'); await wait(900);

  // 2. Lanterns
  lantern(38, 110, 7, 0);
  lantern(8, 60, 8, .8);
  lantern(75, 70, 7.5, 1.3);
  await wait(7000);

  // 3. Fatake
  for (let i = 0; i < 12; i++){
    burst(rand(W * .15, W * .85), rand(H * .12, H * .55));
    await wait(350);
  }
  await wait(1200);

  // 4. Doosra message
  $('typed').textContent = '';
  show('msg');
  await type(CONFIG.middle);
  await wait(2500); hide('msg'); await wait(900);

  // 5. Teen rockets, har ek ke saath ek line
  show('rocketText');
  const xs = [.25, .75, .5];
  for (let i = 0; i < CONFIG.rockets.length; i++){
    await launch(W * xs[i % 3], H * .4);
    const p = document.createElement('p');
    p.className = 'line'; p.textContent = CONFIG.rockets[i];
    $('rocketText').appendChild(p);
    await wait(2200);
  }
  await wait(2500); hide('rocketText'); await wait(900);

  // 6. Bears cheers (display reset taaki animation shuru se chale)
  const b = $('bears');
  b.style.display = 'none'; b.offsetHeight; b.style.display = '';
  show('bears');
  for (let i = 0; i < 3; i++){
    await wait(i ? 1400 : 2400);
    burst(W / 2, H * .3, 60);
  }
  await wait(2500); hide('bears'); await wait(900);

  // 7. Photos ek ek karke
  show('photos');
  for (const ph of CONFIG.photos){
    const card = document.createElement('div');
    card.className = 'polaroid';
    card.innerHTML = '<div class="frame">📸</div><p></p>';
    card.querySelector('p').textContent = ph.caption;
    const img = new Image();
    img.alt = ph.caption;
    img.onload = () => card.querySelector('.frame').replaceChildren(img);
    img.src = ph.src;
    $('photos').replaceChildren(card);
    await wait(3500);
    card.style.animation = 'none'; card.offsetHeight; card.classList.add('out');
    await wait(600);
  }
  hide('photos'); await wait(600);

  // 8. Last message
  $('finalText').innerHTML = CONFIG.final;
  show('final');
  lantern(5, 55, 10, 0); lantern(82, 65, 11, 1);
  while (true){
    burst(rand(W * .1, W * .9), rand(H * .08, H * .45), 70);
    await wait(900);
  }
}
$('openBtn').addEventListener('click', play, {once: true});
</script>
</body>
</html>
