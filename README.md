<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#24172d">
<title>A little letter for you ♡</title>
<style>
:root{--rose:#f4b9cc;--pink:#f8dce5;--wine:#70445f;--cream:#fffaf5;--gold:#e9c98e}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;overflow-x:hidden;color:#fff8f5;font-family:Georgia,serif;background:radial-gradient(ellipse at 50% 0%,#68465e 0%,transparent 52%),linear-gradient(150deg,#1b1427,#352039 58%,#172536)}
body:before{content:"";position:fixed;inset:0;pointer-events:none;opacity:.65;background-image:radial-gradient(2px 2px at 12% 18%,#fff 98%,transparent),radial-gradient(1px 1px at 72% 13%,#fff 98%,transparent),radial-gradient(2px 2px at 88% 72%,#f8dce5 98%,transparent),radial-gradient(1px 1px at 34% 82%,#fff 98%,transparent),radial-gradient(1px 1px at 55% 45%,#fff 98%,transparent);background-size:240px 220px}
main{width:min(94%,620px);margin:auto;padding:38px 0 30px;text-align:center;position:relative}
.kicker{font:11px Arial,sans-serif;letter-spacing:.25em;text-transform:uppercase;color:var(--gold)}
h1{font-weight:400;font-size:clamp(35px,8vw,53px);margin:13px 0 9px}
.intro{font:14px/1.7 Arial,sans-serif;color:#f0dfe9;max-width:390px;margin:0 auto 30px}
.scene{height:290px;display:grid;place-items:center;perspective:1000px;position:relative}
.envelope{width:min(82vw,350px);height:220px;position:relative;cursor:pointer;filter:drop-shadow(0 20px 22px #09061177);transition:transform .3s}
.envelope:hover{transform:translateY(-5px)}
.env-back{position:absolute;inset:0;background:#d99aaf;border-radius:12px}
.letter-peek{position:absolute;left:7%;width:86%;height:83%;bottom:8%;background:var(--cream);border-radius:8px;transition:transform 1s cubic-bezier(.2,.8,.2,1);display:flex;align-items:center;justify-content:center;color:var(--wine);font-size:25px}
.env-front{position:absolute;inset:0;background:linear-gradient(145deg,#eab2c3,#ca829f);clip-path:polygon(0 0,50% 58%,100% 0,100% 100%,0 100%);border-radius:0 0 12px 12px}
.env-flap{position:absolute;inset:0;background:linear-gradient(145deg,#f6cad6,#d88fa9);clip-path:polygon(0 0,100% 0,50% 58%);transform-origin:top;transition:transform .8s cubic-bezier(.2,.8,.2,1);z-index:3}
.seal{position:absolute;z-index:4;left:50%;top:48%;transform:translate(-50%,-50%);width:48px;height:48px;border-radius:50%;display:grid;place-items:center;background:linear-gradient(145deg,#a65377,#783b60);border:2px solid #f7dce4;color:white;font-size:23px;box-shadow:0 4px 12px #69344d66;transition:opacity .3s}
.envelope.open .env-flap{transform:rotateX(180deg);z-index:0}
.envelope.open .seal{opacity:0}
.envelope.open .letter-peek{transform:translateY(-110px);transition-delay:.35s}
.hint{font:12px Arial,sans-serif;color:#f0dce8;margin-top:-3px}
.letter-card{display:none;text-align:left;background:var(--cream);color:#493346;border:1px solid #e9c98e;border-radius:20px;padding:clamp(23px,6vw,39px);box-shadow:0 22px 70px #0005;margin:6px auto 0;animation:rise .8s ease both;position:relative}
.letter-card.show{display:block}
@keyframes rise{from{opacity:0;transform:translateY(35px) scale(.97)}to{opacity:1;transform:none}}
.to{color:#a56e87;font-size:14px;margin-bottom:20px}
.message{font-size:clamp(16px,3.8vw,19px);line-height:1.82}
.message p{margin:0 0 15px}
.sign{text-align:right;color:#93627b;font-style:italic;line-height:1.8;margin-top:25px}
.actions{display:flex;gap:10px;justify-content:center;flex-wrap:wrap;margin:24px 0 0}
button{border:1px solid #eac7d5;border-radius:999px;padding:12px 18px;background:#f7dce5;color:#633e59;font:13px Arial,sans-serif;cursor:pointer;transition:.2s}
button:hover{transform:translateY(-2px);background:#fff0f5}
button.primary{background:#a65e7e;color:white;border-color:#a65e7e}
.foot{font:11px/1.8 Arial,sans-serif;color:#e5cfdd;margin-top:24px}
.heart{position:fixed;bottom:-30px;left:var(--x);font-size:var(--s);opacity:0;pointer-events:none;animation:floatUp var(--d) linear forwards;z-index:8}
@keyframes floatUp{0%{transform:translateY(0) rotate(0);opacity:0}10%{opacity:.85}100%{transform:translateY(-110vh) rotate(35deg);opacity:0}}
.hidden{display:none!important}
@media(max-width:420px){.scene{height:260px}.envelope{height:190px}.letter-peek{font-size:21px}}
</style>
</head>
<body>
<main>
  <div class="kicker">A little note for a new beginning</div>
  <h1>For a lovely new year ✨</h1>
  <p class="intro">A tiny surprise, wrapped in a little envelope, just for you.</p>

  <div class="scene" id="scene">
    <div class="envelope" id="envelope" role="button" tabindex="0" aria-label="Open the letter">
      <div class="env-back"></div>
      <div class="letter-peek">A little note ♡</div>
      <div class="env-front"></div>
      <div class="env-flap"></div>
      <div class="seal">♡</div>
    </div>
  </div>
  <div class="hint" id="hint">Tap the envelope to open your surprise</div>

  <article class="letter-card" id="letter">
    <div class="to">To: <strong>Asin ji 💗</strong></div>
    <div class="message">
      <p>As the year turns a new page, I just wanted to send a little wish your way.</p>
      <p>May 2027 bring you peaceful mornings, genuine smiles, lovely surprises, and plenty of reasons to feel proud of yourself. I hope the things you quietly wish for find their way to you.</p>
      <p>And thank you for being someone whose presence can make an ordinary day feel a little brighter. No big promises or expectations—just a sincere wish that your year is as kind and beautiful as your heart.</p>
      <p>Keep smiling, keep being you, and may this new chapter be full of good moments. 🌷</p>
    </div>
    <div class="sign">With warm wishes,<br><strong>Your Nishant 😊</strong></div>
  </article>

  <div class="actions">
    <button class="primary" id="music">♫ Play soft background sound</button>
    <button id="replay">↻ Replay envelope</button>
  </div>
  <div class="foot">Made with a little thought and lots of good wishes · 2027<br>Sound is optional—tap play whenever you like.</div>
</main>
<script>
const envelope=document.getElementById('envelope');
const letter=document.getElementById('letter');
const hint=document.getElementById('hint');
const replay=document.getElementById('replay');
let opened=false;
function hearts(){
  for(let i=0;i<13;i++){
    const h=document.createElement('span');h.className='heart';h.textContent=['♡','♥','✦','💗'][i%4];
    h.style.setProperty('--x',Math.random()*100+'vw');
    h.style.setProperty('--s',(13+Math.random()*17)+'px');
    h.style.setProperty('--d',(4+Math.random()*3)+'s');
    document.body.appendChild(h);setTimeout(()=>h.remove(),7500);
  }
}
function openLetter(){
  if(opened)return;opened=true;envelope.classList.add('open');hint.textContent='A little wish, just for you…';
  setTimeout(()=>{letter.classList.add('show');hint.classList.add('hidden');letter.scrollIntoView({behavior:'smooth',block:'start'});hearts()},850);
}
envelope.addEventListener('click',openLetter);
envelope.addEventListener('keydown',e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();openLetter()}});
replay.addEventListener('click',()=>{opened=false;envelope.classList.remove('open');letter.classList.remove('show');hint.classList.remove('hidden');hint.textContent='Tap the envelope to open your surprise';document.getElementById('scene').scrollIntoView({behavior:'smooth',block:'center'})});

// Gentle original chime melody generated in-browser; no external audio file or paid service.
let audio=null,master=null,playing=false,loopTimer=null,noteIndex=0;
const melody=[523.25,659.25,783.99,659.25,587.33,698.46,880,698.46];
function playNotes(){
  if(!playing)return;
  const now=audio.currentTime;
  function note(freq,delay,duration,volume){
    const osc=audio.createOscillator(),gain=audio.createGain();
    osc.type='sine';osc.frequency.value=freq;
    gain.gain.setValueAtTime(.0001,now+delay);
    gain.gain.exponentialRampToValueAtTime(volume,now+delay+.07);
    gain.gain.exponentialRampToValueAtTime(.0001,now+delay+duration);
    osc.connect(gain);gain.connect(master);osc.start(now+delay);osc.stop(now+delay+duration+.03);
  }
  note(melody[noteIndex%melody.length],0,.75,.045);
  if(noteIndex%2===0)note(melody[(noteIndex+2)%melody.length]/2,.04,.9,.022);
  noteIndex++;loopTimer=setTimeout(playNotes,850);
}
document.getElementById('music').addEventListener('click',async()=>{
  const btn=document.getElementById('music');
  if(!playing){
    const AC=window.AudioContext||window.webkitAudioContext;
    if(!AC){btn.textContent='Sound is not supported in this browser';return}
    audio=audio||new AC();await audio.resume();master=master||audio.createGain();master.gain.value=.55;master.connect(audio.destination);
    playing=true;btn.textContent='Ⅱ Pause background sound';playNotes();
  }else{
    playing=false;clearTimeout(loopTimer);await audio.suspend();btn.textContent='♫ Play soft background sound';
  }
});
</script>
</body>
</html>
