<!doctype html>
<html lang="pt-BR"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>AEA — Anomaly Extermination Agency</title>
<meta name="claude:search" content="Jogo de terror psicológico e investigação em pixel art. O jogador atende uma ligação, vigia três câmeras de uma casa e identifica a anomalia disfarçada.">
<link href="https://fonts.googleapis.com/css2?family=Oswald:wght@400;700&family=Special+Elite&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}
*{box-sizing:border-box}
body{margin:0;background:#080b0e;color:#b9c4c4;font:16px/1.55 'Special Elite',monospace}
#s{max-width:860px;margin:auto;padding:12px;transition:opacity .35s}
h1,h2,button,.o{font-family:Oswald,sans-serif}
h1{font-size:clamp(56px,20vw,120px);margin:0;letter-spacing:.18em;line-height:1;color:#d5dedb;text-shadow:3px 0 #5b2b32,-3px 0 #22495a}
h2{font-weight:400;margin:6px 0}
canvas{width:100%;display:block;image-rendering:pixelated;border:3px solid #2b353b;background:#000;filter:saturate(.38) contrast(1.14)}
body::after{content:'';position:fixed;inset:0;pointer-events:none;z-index:9;background:repeating-linear-gradient(#0000 0 2px,#0003 3px),radial-gradient(#0000 55%,#000a)}
.crt{animation:crt .7s forwards}@keyframes crt{60%{transform:scaleY(.01);filter:brightness(6)}100%{transform:scale(0,.004);filter:brightness(6)}}
.shake{animation:sh .09s 16}@keyframes sh{25%{transform:translate(-9px,5px)}75%{transform:translate(8px,-6px)}}
button{display:block;width:100%;margin:8px 0;padding:11px;background:#141b20;color:#cdd7d5;border:1px solid #47565c;border-left:4px solid #718b8c;font-size:16px;text-align:left;cursor:pointer}
button:hover,button:focus-visible{background:#222e34;outline:1px solid #9fb8b5}
.row{display:flex;gap:6px;align-items:center}.row button{text-align:center;margin:6px 0;padding:8px 4px;font-size:14px}
.on{background:#31454a}
.doc{background:#b7b2a0;color:#211f1b;padding:18px;border-top:14px solid #59292c;box-shadow:0 0 40px #000}
.b{border:1px solid #435258;background:#11181d;padding:10px;margin:8px 0;animation:in .4s both}.me{margin-left:12%;border-color:#687a5f}
.b b{display:block;color:#8fa9a8}
.bar{height:10px;background:#222;border:1px solid #555}.bar i{display:block;height:100%;background:#7f9c8d;transition:width 1s}
.o{display:flex;justify-content:space-between;gap:8px}
#m{position:fixed;inset:0;background:#000c;display:none;overflow:auto;padding:30px 12px;z-index:5}#m>div{max-width:520px;margin:auto}
@keyframes in{from{opacity:0;transform:translateY(8px)}}
.dos{background:radial-gradient(circle at 80% 12%,#6b4a2030,#0000 30%),radial-gradient(circle at 8% 90%,#4a35152e,#0000 35%),repeating-linear-gradient(3deg,#0000 0 3px,#4a3b2012 4px),#b9b19a;border:1px solid #4d4636;outline:4px double #6b624d;outline-offset:-10px;padding:22px}
.dos h2{font-family:Oswald;font-weight:700;border-bottom:3px double #46241f;letter-spacing:.06em}.dos h3{font:700 15px Oswald;text-transform:uppercase;border-bottom:1px dashed #5a5140;margin:14px 0 4px}
.stamp{display:inline-block;border:3px solid #6e2a2a;color:#6e2a2a;padding:0 10px;transform:rotate(-4deg);font:700 18px Oswald;letter-spacing:.2em}
.dos figure{margin:14px 0;padding:8px 8px 4px;background:#d3ccb8;box-shadow:2px 5px 12px #0008;transform:rotate(-.7deg)}.dos canvas{filter:saturate(.6) contrast(1.1);border:0}.dos figcaption{font-size:12px}
.dos table{width:100%;border-collapse:collapse;font-size:13px}.dos th,.dos td{border:1px solid #6b624d;padding:4px 6px;text-align:left;vertical-align:top}.dg{color:#6e2a2a}
.topo{position:sticky;top:env(safe-area-inset-top,0px);z-index:4;background:#080b0e;padding:6px 0;border-bottom:1px solid #2b353b}.topo p{margin:6px 0 0}
html,body{overscroll-behavior:none}.topo{transform:translateZ(0);-webkit-backface-visibility:hidden}
.alerta{border:4px solid #7a1f24;background:repeating-linear-gradient(#0000 0 3px,#0002 4px),#1c1011;color:#d9c3bd;animation:sh .12s 8}.alerta h2{color:#d4565c}
</style></head><body><main id="s"></main><div id="m"></div>
<script>
const W=480,H=270,$=q=>document.querySelector(q),S=$('#s'),wait=t=>new Promise(r=>setTimeout(r,t));
let G={stage:null,trust:100,sus:0,lives:3},cfg={som:1,ruido:1},cam=0,gone=false,ent=false,off=false,busy=false,scr='';
try{G=JSON.parse(localStorage.aea)||G}catch(e){}
const save=()=>{try{localStorage.aea=JSON.stringify(G)}catch(e){}};

/* áudio */
let A,M;
function audio(){try{navigator.audioSession.type='playback'}catch(e){}
if(A){A.resume();return}try{A=new(window.AudioContext||window.webkitAudioContext)();A.resume();M=A.createGain();const boost=A.createGain(),comp=A.createDynamicsCompressor();boost.gain.value=3.5;M.connect(boost);boost.connect(comp);comp.connect(A.destination);M.gain.value=cfg.som;
[55,82.4,164.2].forEach(f=>tone(f,0,.02,'triangle'));
[50,100.7].forEach(f=>tone(f,0,.025,'sawtooth'));
const hb=A.createBuffer(1,A.sampleRate*2,A.sampleRate),hd=hb.getChannelData(0);hd.forEach((_,i)=>hd[i]=Math.random()*2-1);const hs=A.createBufferSource(),hf=A.createBiquadFilter(),hg=A.createGain();hs.buffer=hb;hs.loop=true;hf.type='highpass';hf.frequency.value=3500;hg.gain.value=.035;hs.connect(hf);hf.connect(hg);hg.connect(M);hs.start();
addEventListener('click',e=>{if(!/^v/.test(e.target.id))noise(.04,.2,2200)});
setInterval(()=>{if(busy||scr!='inv')return;const r=Math.random();if(cam==1)tone(1300+r*300,.05,.07,'sine');else if(r<.35)[0,350,700].forEach(t=>setTimeout(()=>noise(.12,.25,120),t));else if(r<.6)tone(70+r*40,1.2,.04,'triangle');else noise(.5,.1,5000)},3400);
setInterval(()=>{if(busy||Math.random()>.5)return;noise(.08+Math.random()*.2,.12,300+Math.random()*900)},2600)}catch(e){}}
function tone(f,d,v=.08,t='square'){if(!A)return;const o=A.createOscillator(),g=A.createGain();o.type=t;o.frequency.value=f;g.gain.value=v;o.connect(g);g.connect(M);o.start();if(d)o.stop(A.currentTime+d)}
function noise(d,v,f){if(!A)return;const b=A.createBuffer(1,A.sampleRate*d,A.sampleRate),a=b.getChannelData(0);a.forEach((_,i)=>a[i]=(Math.random()*2-1)*(1-i/a.length)**2);const s=A.createBufferSource(),q=A.createBiquadFilter(),g=A.createGain();s.buffer=b;q.type='bandpass';q.frequency.value=f;g.gain.value=v*2;s.connect(q);q.connect(g);g.connect(M);s.start()}
const mute=v=>{if(M)M.gain.value=v?0:cfg.som};
for(const ev of['pointerdown','touchend','keydown'])addEventListener(ev,audio);
function teste(){audio();mute(0);[440,660,880].forEach((f,i)=>setTimeout(()=>tone(f,.25,.2),i*250))}

/* pixel art */
let c,sd=1;
const rnd=()=>(sd=sd*16807%2147483647)/2147483647;
const R=(x,y,w,h,f)=>{c.fillStyle=f;c.fillRect(x|0,y|0,w|0,h|0)};
const grain=(x,y,w,h,n)=>{for(let i=0;i<n;i++)R(x+rnd()*w,y+rnd()*h,1+rnd()*2,1,rnd()<.5?'#0003':'#fff1')};
const box=(x,y,w,h,f)=>{R(x+4,y+4,w,h,'#0006');R(x,y,w,h,'#0b0d0e');R(x+1,y+1,w-2,h-2,f);R(x+1,y+1,w-2,2,'#fff2');R(x+w-5,y+1,4,h-2,'#0004');grain(x,y,w,h,w*h/25)};
const crack=(x,y)=>{for(let i=0;i<28;i++){x+=rnd()*4-2;y+=2;R(x,y,1,2,'#2226')}};
function glow(x,y,r,col){const g=c.createRadialGradient(x,y,1,x,y,r);g.addColorStop(0,col);g.addColorStop(1,'#0000');c.fillStyle=g;c.fillRect(0,0,W,H)}
function shell(wall,floor,tile){R(0,0,W,190,wall);grain(0,0,W,190,2600);R(0,190,W,80,floor);
for(let y=190,h=8;y<H;y+=h,h+=4){R(0,y,W,1,'#0007');for(let x=(y*7)%50;x<W;x+=tile)R(x,y,1,h,'#0005')}grain(0,190,W,80,1400);R(0,185,W,6,'#211d1b');crack(40,4);crack(430,30)}

const rooms=[
{n:'Sala de estar',o:[[212,42,70,58,'quadro'],[18,44,66,92,'cortina'],[120,135,190,75,'sofá'],[370,120,75,52,'televisão'],[318,198,70,34,'mesa'],[98,70,26,26,'relógio']],
d(){shell('#4b514c','#3b302a',70);for(let x=8;x<W;x+=24)R(x,0,2,185,'#0001');
R(328,48,44,137,'#050608');R(332,52,36,133,'#0a0c10');
box(22,48,58,70,'#17242f');R(50,49,2,68,'#566');R(23,82,56,2,'#566');for(let i=0;i<14;i++){R(18+i*2,44,2,92-rnd()*9,i%3?'#5a4b45':'#42352f');R(58+i*2,44,2,90-rnd()*9,i%3?'#5a4b45':'#42352f')}R(14,42,76,4,'#222');
box(100,72,22,22,'#77705f');R(110,76,2,8,'#111');R(111,83,7,2,'#111');
if(!gone){box(212,42,70,58,'#8a7d62');for(let x=214;x<280;x+=4){R(x,43,2,3,'#c9bd98');R(x+1,46,1,1,'#3a3222');R(x,96,2,3,'#b3a783')}for(let y=49;y<95;y+=4){R(213,y,3,2,'#c9bd98');R(278,y,3,2,'#b3a783')}R(218,48,58,46,'#2a251c');R(219,49,56,44,'#a99c78');R(221,51,52,40,'#7d858a');for(let i=0;i<14;i++)R(221,51+i,52,1,'#c8c4b4'+(70-i*4));for(let i=0;i<20;i++){R(240-i,56+i,i*2,1,'#545c66');R(258-i/2,62+i,i,1,'#454d55')}R(238,57,5,2,'#d5d6d2');R(221,75,52,16,'#444a40');for(let i=0;i<40;i++)R(222+rnd()*48,77+rnd()*12,3,1,'#8b9290');R(227,62,2,24,'#242620');for(let i=0;i<90;i++)R(219+rnd()*16,56+rnd()*16,2,2,i%3?'#2e352d':'#535b48');R(262,54,6,6,'#d9d5bd');R(258,82,6,2,'#6b5a48');R(261,77,1,5,'#ddd');[[210,40],[275,40],[210,93],[275,93]].forEach(p=>{box(p[0],p[1],9,9,'#c4b58c');R(p[0]+3,p[1]+3,3,3,'#5d5138')});box(240,36,14,8,'#b9ab84');box(236,101,22,6,'#c4b58c');R(232,32,30,3,'#d8cfa8');glow(247,52,45,'#e8e0c02a')}
box(125,136,180,48,'#55504a');box(120,166,190,30,'#635c53');box(112,156,20,48,'#4b4641');box(298,156,20,48,'#4b4641');R(214,167,2,28,'#222');box(146,146,32,24,'#5e5148');R(250,176,16,10,'#39332f');
box(362,172,92,30,'#453428');box(370,120,75,52,'#33312d');R(376,126,50,40,'#1b272b');R(380,130,18,2,'#789');box(432,130,7,7,'#888');R(400,104,2,16,'#777');R(390,102,10,2,'#777');
box(318,198,70,8,'#59422f');R(324,206,5,26,'#35271d');R(377,206,5,26,'#35271d');box(335,188,9,11,'#8a8d88');box(353,194,22,4,'#9a9482');
glow(240,0,200,'#d9cfa022')}},
{n:'Banheiro',o:[[198,42,70,70,'espelho'],[195,130,76,60,'pia'],[340,140,60,75,'vaso sanitário'],[30,60,100,160,'cortina do box'],[405,60,46,50,'armário']],
d(){shell('#65736f','#343a3a',34);for(let y=80;y<185;y+=18){R(0,y,W,1,'#35403f');for(let x=(y%36)/2;x<W;x+=18)R(x,y,1,18,'#35403f')}for(let i=0;i<14;i++)R(rnd()*W,80+rnd()*90,16,16,'#4b4c3b55');
R(30,58,108,3,'#99a');for(let i=0;i<25;i++)R(32+i*4,61,4,155-rnd()*6,i%4<2?'#6f7773':'#596260');grain(32,61,100,155,500);
box(198,42,70,70,'#4a4d4c');R(203,47,60,60,'#3b4c55');for(let i=0;i<30;i++)R(210+i,100-i*1.6,5,2,'#fff1');crack(246,48);
box(195,134,76,18,'#aeb3aa');box(222,152,22,42,'#8d948d');R(231,120,4,14,'#aaa');R(226,120,10,3,'#aaa');box(204,126,8,8,'#76635c');
box(345,138,48,36,'#a5aaa2');box(340,174,58,14,'#bfc3ba');box(352,188,34,28,'#9a9f97');box(405,60,46,50,'#59493b');R(427,62,2,46,'#111');R(422,82,3,5,'#bbb');box(160,215,95,18,'#4c3f48');
glow(233,10,190,'#b8e0d82a')}},
{n:'Quarto',o:[[145,120,185,100,'cama'],[18,50,85,160,'guarda-roupa'],[345,160,50,55,'criado-mudo'],[356,128,26,32,'abajur'],[410,50,50,70,'janela'],[180,52,40,32,'foto de família']],
d(){shell('#4a4652','#362b27',60);for(let x=0;x<W;x+=32)for(let y=10;y<180;y+=28)R(x+(y%56?16:0),y,3,4,'#706a7855');
box(18,50,85,160,'#4a3527');R(60,54,2,150,'#111');R(25,60,28,130,'#0002');R(68,60,28,130,'#0002');R(54,125,3,9,'#b39b6a');R(64,125,3,9,'#b39b6a');
box(410,50,50,70,'#152231');R(434,51,2,68,'#667');R(411,82,48,2,'#667');R(418,60,9,9,'#bbc6c4');box(180,52,40,32,'#59432f');R(184,56,32,24,'#837b69');[[191,62],[204,65]].forEach(p=>{R(p[0],p[1],7,6,'#3b342f');R(p[0]-2,p[1]+6,11,11,'#3b342f')});
box(145,110,185,62,'#47362a');box(152,150,172,52,'#6d7072');box(162,136,56,24,'#b0ada0');box(152,170,172,42,'#4d5b66');for(let x=165;x<320;x+=26)R(x,172,2,38,'#0003');R(155,212,8,16,'#2a1f19');R(312,212,8,16,'#2a1f19');
box(345,165,50,48,'#503a2a');R(350,185,40,2,'#111');box(356,128,26,18,'#8c7b5b');R(367,146,4,19,'#333');box(378,158,12,6,'#667');box(250,232,26,9,'#322c2a');box(282,238,26,9,'#322c2a');
glow(369,140,120,'#e0b9703a')}}];

function draw(cv,i){c=cv.getContext('2d');sd=7+i*99;rooms[i].d();
extra(i);if(i==0&&ent)entity();
const g=c.createRadialGradient(240,120,90,240,140,330);g.addColorStop(0,'#0001');g.addColorStop(1,'#000d');c.fillStyle=g;c.fillRect(0,0,W,H)}

function extra(i){for(let k=0;k<14;k++){const x=rnd()*W,y=rnd()*170;glow(x,y,8+rnd()*24,'#0e0c0a44')}
for(const[ox,d]of[[0,1],[479,-1]])for(let k=0;k<34;k++){R(ox+d*k,34-k,1,1,'#bbb5');R(ox+d*k,k/3,1,1,'#bbb4');R(ox+d*k/2,k,1,1,'#bbb4')}
crack(130+i*60,8);crack(300-i*40,120);R(0,0,W,7,'#1c1c1c');R(0,7,W,2,'#fff1');
box(455,150,9,12,'#999');R(458,154,1,3,'#111');for(let k=0;k<30;k++)R(459-k*2,162+Math.sin(k/4)*3+k*.8,3,1,'#111');
if(i==0){box(120,233,230,32,'#3d3438');for(let x=124;x<346;x+=7){R(x,237,3,3,'#6a5d60');R(x,258,3,3,'#6a5d60');R(x,265,1,4,'#877')}
for(let k=0;k<9;k++)box(402+k*5,155+k%2*3,5,17-k%2*3,['#554','#465','#644'][k%3]);box(150,148,26,20,'#6a6258');for(let x=154;x<300;x+=12)R(x,140,1,42,'#0003');box(296,190,26,6,'#99968a');box(30,200,34,30,'#584335');for(let k=0;k<22;k++)R(47+Math.sin(k*3)*k*.8,200-k,4,2,'#3f4a38')}
if(i==1){box(40,232,70,26,'#6e6a66');box(290,90,5,60,'#999');box(280,96,26,52,'#8b8478');for(let y=100;y<146;y+=5)R(281,y,24,1,'#0003');[[199,'#667a70'],[208,'#8a8070'],[260,'#556']].forEach(([x,f])=>box(x,122,6,13,f));R(249,116,2,18,'#ccc');R(249,116,6,3,'#ddd');box(388,200,24,30,'#666');box(322,160,14,16,'#c9c6bb');R(233,195,1,30,'#9ab5');for(let k=0;k<9;k++)R(226+rnd()*18,240+rnd()*8,7,2,'#9bb3')}
if(i==2){box(110,225,250,40,'#453a3c');for(let x=114;x<356;x+=9)R(x,229,4,32,'#0003');for(let k=0;k<5;k++)box(24+k*3,34-k*5,60-k*7,6,'#66594a');box(120,60,30,42,'#8a867a');for(let y=66;y<98;y+=4)R(124,y,22,1,'#333');box(268,48,28,28,'#999588');R(281,54,2,10,'#111');R(282,63,7,1,'#111');box(358,155,8,10,'#aaa');box(100,215,30,12,'#59606a');box(220,185,40,14,'#777064')}}
function P(a,f){c.fillStyle=f;c.beginPath();a.forEach((p,i)=>c[i?'lineTo':'moveTo'](p[0],p[1]));c.fill()}
function entity(){glow(350,110,100,'#000c');P([[343,88],[357,88],[368,100],[362,138],[366,187],[356,187],[350,146],[344,187],[334,187],[338,138],[332,100]],'#000');P([[340,66],[346,58],[355,59],[361,68],[358,86],[350,93],[342,85]],'#000');
for(const d of[-1,1]){const X=v=>350+d*v;P([[X(14),97],[X(22),104],[X(27),140],[X(24),168],[X(21),167],[X(22),140],[X(13),108]],'#000');for(let k=0;k<4;k++)P([[X(20+k*2),164],[X(22+k*2),164],[X(19+k*4),188-k%3*4]],'#000')}
for(let k=0;k<420;k++){const y=60+rnd()*130;R(350+(rnd()-.5)*(y<92?28:52),y,1,2+rnd()*5,'#000b')}}
function fx(){const t=Date.now();for(let i=0;i<45;i++)R((i*97+t/90*(1+i%3))%W,(i*53+t/160)%190,1,1,'#dde4');
if(cam==0&&!gone)R(376,126,50,40,Math.random()<.15?'#9bc4':'#68a1');
if(cam==1){R(233,126+(t/6)%24,1,4,'#cde')}
if(cam==2&&Math.random()<.08)R(0,0,W,H,'#0005');
if(Math.random()<.02)R(0,0,W,H,'#0007');
if(cam==0&&ent){for(let i=0;i<70;i++){const a=(t/20+i*31)%80;R(350+Math.sin(i*7+t/300)*(18+i%20),185-a*1.8-i%40,3,5,'#0009')}const p=7+Math.sin(t/130)*3;for(const x of[346,355]){glow(x,74,p,'#fffc');R(x-2,73,5,2,'#fff')}for(let i=0;i<6;i++){const y=Math.random()*260;c.drawImage(c.canvas,0,y,W,4,Math.random()*30-15,y,W,4)}}
if(t<stat)for(let y=0;y<H;y+=3)for(let x=0;x<W;x+=4){const g=Math.random()*200|0;R(x,y,4,3,`rgb(${g},${g},${g})`)}
if(cor){const k=Math.min(1,(t-cor)/4500),v=c.canvas;for(let i=0;i<4+k*30;i++){const y=Math.random()*H,h=2+Math.random()*22*k;c.drawImage(v,0,y,W,h,(Math.random()-.5)*130*k,y,W,h)}
for(let i=0;i<k*45;i++)R(Math.random()*W,Math.random()*H,8+Math.random()*70,2+Math.random()*9,['#000','#dff','#722','#265'][i%4]);
for(let i=0;i<k*2600;i++)R(Math.random()*W,Math.random()*H,3,2,Math.random()<.5?'#fff':'#000');
if(Math.random()<k*.3){R(0,0,W,H,'#000b');for(const x of[200,280]){glow(x,100,30+40*k,'#fff');R(x-12,97,24,7,'#fff')}}
}}
let stat=0,cor=0;
function horror(){if(!A)return;const n=A.currentTime,d=4.8,b=A.createBuffer(1,A.sampleRate*d,A.sampleRate),a=b.getChannelData(0);let h=1;a.forEach((_,i)=>{if(i%900==0)h=Math.random()<.25?.1:1;a[i]=(Math.random()*2-1)*h});const s=A.createBufferSource(),g=A.createGain();s.buffer=b;g.gain.setValueAtTime(.04,n);g.gain.exponentialRampToValueAtTime(.4,n+d);s.connect(g);g.connect(M);s.start();[46,49,1870,1985].forEach((f,i)=>{const o=A.createOscillator(),v=A.createGain();o.type='sawtooth';o.frequency.setValueAtTime(f,n);o.frequency.linearRampToValueAtTime(i<2?f*.6:f*1.5,n+d);v.gain.setValueAtTime(.005,n);v.gain.exponentialRampToValueAtTime(i<2?.2:.05,n+d);o.connect(v);v.connect(M);o.start();o.stop(n+d)})}
function scream(){if(!A)return;const n=A.currentTime;[620,655,930,1310].forEach((f,i)=>{const o=A.createOscillator(),g=A.createGain(),l=A.createOscillator(),lg=A.createGain();o.type='sawtooth';o.frequency.setValueAtTime(f,n);o.frequency.exponentialRampToValueAtTime(f*1.7,n+.25);o.frequency.exponentialRampToValueAtTime(f*.6,n+1.6);l.frequency.value=23+i*6;lg.gain.value=55;l.connect(lg);lg.connect(o.frequency);g.gain.setValueAtTime(.001,n);g.gain.exponentialRampToValueAtTime(.16,n+.05);g.gain.exponentialRampToValueAtTime(.001,n+1.7);o.connect(g);g.connect(M);o.start();l.start();o.stop(n+1.7);l.stop(n+1.7)});noise(1.6,.5,2600)}
/* animação da câmera e tela inicial */
const buf=[0,1,2].map(()=>{const v=document.createElement('canvas');v.width=W;v.height=H;return v});
const render=()=>buf.forEach((v,i)=>draw(v,i));
setInterval(()=>{const v=$('#v');if(v){c=v.getContext('2d');if(off){R(0,0,W,H,'#000')}else{c.drawImage(buf[cam],0,0);
if(cfg.ruido){for(let i=0;i<260;i++)R(Math.random()*W,Math.random()*H,2,1,'#cde1');if(Math.random()<.04){const y=Math.random()*250;c.drawImage(v,0,y,W,8,9,y,W,8)}}
R(0,(Date.now()/25)%H,W,3,'#fff1');fx();c.font='12px monospace';c.fillStyle='#cdd';c.fillText('CAM 0'+(cam+1)+'  '+rooms[cam].n.toUpperCase(),10,18);if(Date.now()%1400<800){c.fillStyle='#b55';c.fillText('● REC',430,18)}}}
const h=$('#h');if(h){c=h.getContext('2d');R(0,0,W,H,'#0c1115');grain(0,0,W,H,900);for(let i=0;i<8;i++){const x=12+i%4*117,y=20+(i>>2)*88;box(x,y,106,72,'#283036');c.drawImage(buf[i%3],x+6,y+6,94,54);R(x+6,y+6,94,54,Math.random()<.02?'#9ab4':'#0a223055');R(x+6,y+6+(Date.now()/40+i*13)%52,94,1,'#fff3');R(x+95,y+64,3,3,'#8b9')}box(0,205,480,65,'#20262a');for(let i=0;i<60;i++)R(14+i*7.5,218+i%3*9,5,4,'#59666b');R(215,190,50,80,'#05070a');R(226,168,28,28,'#05070a');glow(240,100,260,'#6aa0b015')}
const w=$('#w');if(w){c=w.getContext('2d');R(0,0,W,110,'#071014');box(20,15,70,80,'#1a262b');R(44,30,22,24,'#526b70');R(33,56,44,36,'#526b70');const t=Date.now()/90,talk=$('#log')&&$('#log').dataset.t;for(let i=0;i<60;i++){const a=3+(talk?Math.abs(Math.sin(i*.7+t))*34*Math.random():Math.random()*3);R(108+i*6,55-a,3,a*2,'#83aaa0')}c.fillStyle='#9bb';c.font='11px monospace';c.fillText('U.S. POLICE DISPATCH · LINHA 911',108,14)}},80);

/* telas */
async function go(n,html){scr=n;S.style.opacity=0;await wait(300);S.innerHTML=html;S.style.opacity=1;scrollTo(0,0)}
const btn=(t,f)=>`<button onclick="${f}">${t}</button>`;
function menu(){busy=false;mute(0);render();go('menu',`<h1>AEA</h1><h2>ANOMALY EXTERMINATION AGENCY</h2><canvas id="h" width="480" height="270"></canvas>${btn('Jogar','start()')}${btn('Modo admin: '+(cfg.admin?'ligado':'desligado'),'cfg.admin^=1;menu()')}${G.stage?btn('Continuar','cont()'):''}${btn('🔊 Testar som','teste()')}${btn('Configurações','config()')}${btn('Créditos','cred()')}`)}
const pop=h=>{$('#m').innerHTML='<div>'+h+btn('Fechar',"$('#m').style.display='none'")+'</div>';$('#m').style.display='block'};
function config(){pop(`<h2>Configurações</h2>${btn('Som: '+(cfg.som?'ligado':'desligado'),"audio();cfg.som^=1;mute(0);config()")}${btn('Interferência: '+(cfg.ruido?'ligada':'desligada'),'cfg.ruido^=1;config()')}`)}
const cred=()=>pop('<div class="doc"><h2>Créditos</h2>Conceito e direção: o autor do projeto AEA.<br>Código e pixel art: Claude.</div>');
function start(){audio();G={stage:'rel',trust:100,sus:0,lives:3};save();rel()}
function cont(){audio();if(G.lives<1)G.lives=3;({rel,call,msg,inv,fim})[G.stage]()}
function rel(){go('rel',`<div class="doc"><h2>PROTOCOLO DE ATENDIMENTO — AEA</h2><p>Após receber uma ligação, tente acalmar a vítima, que acredita que algo estranho está acontecendo dentro de sua casa.</p><p>Não permita, em hipótese alguma, que ela descubra a existência de algo sobrenatural. Convença-a de que há explicações normais: problemas estruturais, falhas elétricas, encanamentos ou reformas.</p><p>Nunca revele a verdadeira natureza dos acontecimentos.</p><p><b>ATENÇÃO: se a barra de confiança da vítima zerar, sua identidade será comprometida e você será exterminado.</b></p></div>${btn('Iniciar primeira ligação','call()')}`)}

/* ligação */
async function say(who,t,me){const L=$('#log');if(!L)return;const d=document.createElement('div');d.className='b'+(me?' me':'');d.innerHTML=`<b>${who}</b>${t}`;L.append(d);L.dataset.t=1;noise(.3,.12,1400);for(let i=0;i<Math.min(22,t.length/4);i++)setTimeout(()=>tone((who=='MULHER'?330:170)+Math.random()*90,.06,.035,'triangle'),i*75);await wait(900+t.length*12);L.dataset.t='';d.scrollIntoView({block:'nearest',behavior:'smooth'})}
const Q=[[['Cochichar devagar, para si mesmo: “Sinal de anomalia… Melhor tentar enganar ela.”',75],['Acalmá-la: “Fique tranquila, o serviço responsável já está chegando.”',0],['“Calma… o governo vai bancar toda a reforma da residência.”',25]],
[['“É um serviço da Anomaly Extermination Agency.”',50],['“É um serviço público especializado nesse tipo de acontecimento.”',10],['“É um serviço de construtores públicos.”',0]]];
const trustUI=d=>{$('#t').innerHTML=`Confiança da vítima<div class="bar"><i style="width:${G.trust}%;background:${G.trust>60?'#7f9c8d':G.trust>30?'#a08f5c':'#8a3d42'}"></i></div>`};
async function call(){G={...G,stage:'call',trust:100,sus:0};save();await go('call','<div class="topo"><canvas id="w" width="480" height="110"></canvas><p id="t"></p></div><div id="log"></div><div id="op"></div>');trustUI();
for(let i=0;i<3;i++){tone(440,.7,.05,'sine');await wait(1100)}
await say('MULHER','Olá, é da polícia. Queria falar que está acontecendo algo estranho na minha casa.');await say('VOCÊ','O que foi?',1);await say('MULHER','Faz três dias que estou ouvindo rangidos pela minha casa inteira. Eu não sei o que é.');ask(0)}
async function ask(n){const o=$('#op');if(!o)return;o.innerHTML='';for(let i=0;i<3;i++){const b=document.createElement('button');b.className='b';b.textContent=Q[n][i][0];b.onclick=()=>pick(n,i);o.append(b);await wait(350)}}
async function pick(n,i){const[t,d]=Q[n][i];$('#op').innerHTML='';G.trust=Math.max(0,G.trust-d);if(d)G.sus++;trustUI(d);if(d)tone(120,.4);
await say('VOCÊ',t,1);if(!G.trust)await say('MULHER',i?'Espera… isso não faz sentido. Quem é você de verdade?!':'Anomalia?! Você está mentindo pra mim!');if(!G.trust)return dead('A vítima desconfiou de você. Identidade comprometida.','call()');
if(!n){await say('MULHER',['Anomalia? Enganar? Eu ouvi isso! Quem vocês estão mandando pra cá?','Ai, que alívio… E quem é que vem me ajudar?','Reforma de graça? Eu só falei de uns barulhos… Que equipe faz isso?'][i]);ask(1)}else{await say('MULHER',['Extermínio?! O que tem aqui dentro que precisa ser exterminado?',G.trust<50?'Sei… Primeiro aquele cochicho, agora isso. Vou ficar na porta, esperando.':'Então outras casas também fazem esses rangidos? Está certo, eu aguardo.',G.trust<50?'Construtores, é? Espero que seja verdade, porque o senhor me assustou.':G.trust<100?'Ah, são pedreiros! Então deve ser alguma viga solta.':'Construtores! Deve ser a madeira velha mesmo. Muito obrigada, fico tranquila.'][i]);if($('#op'))$('#op').innerHTML=btn('Desligar','msg()')}}
function msg(){G.stage='msg';save();tone(880,.15);go('msg',`<div class="b"><b>REMETENTE: AEA — ADMINISTRAÇÃO</b>Bem-vindo, novato.<br><br>Sua primeira missão começa agora.<br><br>Você deverá detectar uma anomalia presente na residência da vítima.<br><br>Leia atentamente o relatório da entidade antes de iniciar a investigação.</div>${btn('Abrir arquivo da entidade','book()')}${btn('Ler relatório da residência','house()')}${btn('Iniciar investigação','inv()')}`)}
const house=()=>pop('<div class="doc"><h2>RELATÓRIO DA RESIDÊNCIA</h2>Tipo: residência familiar.<br>Condição financeira: baixa.<br>Conservação: simples.<br>Estrutura: necessita de reparos.<br>Decoração: poucos objetos, móveis antigos e utensílios básicos.<br>Valor imobiliário: baixo.</div>');

/* investigação */
async function inv(){G.stage='inv';save();gone=ent=off=busy=false;cam=0;render();await go('inv',`<div class="row"><span id="l" style="flex:1"></span><button style="width:auto" onclick="book()">📕 Arquivo</button><button style="width:auto" onclick="house()">Casa</button></div><small>Missão 001 · Sinal ▂▄▆</small><canvas id="v" width="480" height="270"></canvas><div class="row">${rooms.map((r,i)=>`<button class="c" onclick="swap(${i})">0${i+1} ${r.n}</button>`).join('')}</div><p id="st">Toque no objeto que você acredita ser a anomalia.</p>`);hud();$('#v').onclick=hit}
function hud(){$('#l').textContent='Vidas '+'♥'.repeat(G.lives)+'♡'.repeat(3-G.lives);document.querySelectorAll('.c').forEach((b,i)=>b.classList.toggle('on',i==cam))}
async function swap(i){if(busy||i==cam)return;stat=Date.now()+450;noise(.5,.5,3000);tone(1900,.12,.05);await wait(220);cam=i;off=false;hud()}
async function hit(e){if(busy)return;const r=e.target.getBoundingClientRect(),x=(e.clientX-r.left)/r.width*W,y=(e.clientY-r.top)/r.height*H,o=rooms[cam].o.find(([a,b,w,h])=>x>=a&&x<=a+w&&y>=b&&y<=b+h);if(!o)return;
busy=true;const st=$('#st');for(let p=0;p<=100;p+=20){st.textContent='ANALISANDO OBJETO… '+p+'%';await wait(300)}
if(scr!='inv'||!st.isConnected)return;
if(o[4]!='quadro'){G.lives--;save();hud();tone(90,.6,.15,'sawtooth');st.textContent=`Identificação incorreta: ${o[4]} é um objeto comum.`;if(!G.lives)return dead('Três identificações incorretas.','retry()');busy=false;return}
st.textContent='';scream();S.classList.add('shake');stat=Date.now()+900;await wait(1700);S.classList.remove('shake');mute(1);off=true;await wait(1500);cam=0;hud();gone=ent=true;render();off=false;mute(0);await wait(900);cor=Date.now();horror();S.classList.add('shake');await wait(1500);S.classList.remove('shake');await wait(3000);S.classList.add('shake');$('#v').classList.add('crt');noise(.5,.6,1200);tone(9000,.4,.08,'sine');await wait(700);S.classList.remove('shake');cor=0;off=true;mute(1);await wait(2500);mute(0);G.stage='fim';save();fim()}
function retry(){G.lives=3;inv()}
async function fim(){busy=false;await go('fim','<div class="b"><b>CHEFE — AEA · Diretor de Operações, ID 001</b><span id="x"></span></div><div id="n"></div>');const t='Parabéns, você conseguiu.\n\nAgora quero ver esse mesmo desempenho nos outros acontecimentos.',x=$('#x');x.style.whiteSpace='pre-line';for(const ch of t){if(!x.isConnected)return;x.textContent+=ch;tone(700,.02,.02);await wait(55)}$('#n').innerHTML=btn('Avançar','G.lives=3;n2()')}
const next=()=>go('next',`<div class="doc"><h2>PRÓXIMO ACONTECIMENTO</h2>Aguardando nova ligação. Arquivo 002 ainda classificado.<p>Fim da primeira missão.</p></div>${btn('Voltar ao menu','menu()')}`);
function dead(why,again){busy=true;noise(1,.3,500);$('#m').style.display='none';go('dead',`<div class="doc" style="animation:in .1s 6"><h2 style="color:#6d1f24;font-size:32px;text-shadow:3px 0 #2225">VOCÊ FOI EXTERMINADO.</h2>RELATÓRIO CONFIDENCIAL<br>${why}<br>Agente: ██████ · Status: encerrado</div>${btn('Tentar novamente',again)}${btn('Menu','menu()')}`)}
/* ===== NÍVEL 2 — SKINWALKER ===== */
let k2=0,ap=null,B2=null,loop2=0;
const many=(n,f)=>{for(let i=0;i<n;i++)f(i)};
const wood=(x,y,w,h,col='#4a382a')=>{box(x,y,w,h,col);many(w*h/45,()=>R(x+2+rnd()*(w-9),y+3+rnd()*(h-6),3+rnd()*7,1,rnd()<.6?'#0005':'#a8865a33'));R(x+3+rnd()*(w-8),y+3+rnd()*(h-7),3,2,'#1d140e')};
const jar=(x,y,col)=>{box(x,y,8,12,col);R(x+1,y-2,6,2,'#777469');R(x+2,y+2,1,8,'#fff3')};
const shelf=(x,y,w)=>{wood(x,y,w,5);for(let i=x+3;i<x+w-9;i+=9+rnd()*4){if(rnd()<.5)jar(i,y-12,['#4d5a46','#6b5a43','#56636a','#5d433b'][rnd()*4|0]);else many(3,k=>R(i+k*3,y-9-rnd()*5,2,14,'#000')||R(i+k*3,y-8-k,2,8+k,['#5a3f38','#3f4a40','#6a6250'][k]))}};
const cloth=(x,y,w,h,col)=>{box(x,y,w,h,col);for(let i=x+4;i<x+w-4;i+=5+rnd()*7){R(i,y+3,1,h-6-rnd()*8,'#0005');R(i+1,y+4,1,h/2,'#fff1')}};
const photo2=(x,y)=>{wood(x,y,24,20,'#5b4630');R(x+4,y+4,16,12,'#8a8371');R(x+9,y+6,5,4,'#38332c');R(x+7,y+10,9,6,'#38332c')};
const win=(x,y,w,h)=>{wood(x-5,y-5,w+10,h+10);R(x,y,w,h,'#101b20');P([[x,y+h],[x,y+h-14],[x+w*.35,y+h-24],[x+w*.7,y+h-12],[x+w,y+h-20],[x+w,y+h]],'#070d0b');many(9,i=>R(x+i*w/9,y+h-16,2,16,'#2a2a22'));R(x,y+h-11,w,2,'#2a2a22');R(x+w*.6,y+8,7,7,'#aab4ae');R(x+w/2,y,2,h,'#3b3026');R(x,y+h/2,w,2,'#3b3026')};
function shell2(wall,paper){R(0,0,480,200,wall);if(paper)for(let x=4;x<480;x+=13){R(x,0,2,190,'#0002');for(let y=8;y<190;y+=17)R(x+5,y,2,3,'#a9a08a22')}
many(45,()=>glow(rnd()*480,rnd()*190,6+rnd()*26,rnd()<.5?'#1a140c55':'#20281855'));many(9,()=>crack(30+rnd()*420,rnd()*120));
R(0,190,480,80,'#2e251d');for(let x=-240;x<=720;x+=34)P([[240+(x-240)*.55,190],[241+(x-240)*.55,190],[x+2,270],[x,270]],'#0009');many(260,()=>R(rnd()*480,192+rnd()*76,2+rnd()*9,1,rnd()<.5?'#0006':'#8a6e4a33'));
P([[0,0],[36,22],[36,190],[0,252]],'#0007');P([[480,0],[444,22],[444,190],[480,252]],'#0009');R(0,0,480,14,'#1b140f');many(6,i=>wood(i*92,0,16,22,'#35281d'));R(0,186,480,5,'#1c150f')}
const front=()=>{P([[0,270],[0,224],[24,218],[34,232],[62,240],[70,270]],'#07090a');P([[480,270],[480,206],[462,210],[456,244],[420,252],[414,270]],'#07090a')};
const R2=[
{n:'Sala',s:[[446,120],[120,178],[300,30]],d(){shell2('#4d4a3c',1);win(52,50,66,70);cloth(38,40,18,112,'#4a382f');cloth(116,40,18,104,'#4a382f');
wood(350,40,88,148);many(4,i=>shelf(355,72+i*33,78));many(5,i=>photo2(152+i*30,44+(i%2)*14));
box(230,86,26,8,'#6d6451');many(4,i=>R(232-i*5,84-i*4,2,10,'#c2b79a'));
cloth(138,128,158,44,'#515341');cloth(130,160,176,34,'#5c5d49');cloth(122,146,22,52,'#444636');cloth(294,146,22,52,'#444636');cloth(158,136,34,26,'#6a5344');R(250,166,18,3,'#c9bfa0');
box(112,210,250,44,'#4a302c');many(120,i=>R(118+(i%40)*6,214+(i/40|0)*16,3,3,i%2?'#80705a':'#2a1b19'));
wood(318,160,64,42);box(324,122,52,40,'#34312b');R(329,127,32,30,'#0e1517');R(365,130,7,7,'#777');R(344,104,1,18,'#888');
wood(180,212,100,10);wood(186,222,7,30);wood(266,222,7,30);jar(196,200,'#6b5a43');box(220,206,30,6,'#a49c85');box(254,203,11,9,'#77807a');many(14,()=>box(40+rnd()*400,235+rnd()*26,8+rnd()*12,4,'#8d8570'));front();glow(300,90,190,'#c9a86022')}},
{n:'Cozinha',s:[[52,176],[322,60],[270,224]],d(){shell2('#515446');win(196,50,74,56);for(const x of[40,110]){wood(x,34,66,62,'#48513f');R(x+32,36,2,58,'#111');R(x+27,62,3,9,'#b09c6c');R(x+37,62,3,9,'#b09c6c')}
for(let x=40;x<300;x+=52){wood(x,140,52,56,'#48513f');R(x+22,160,8,3,'#b09c6c')}box(36,132,270,10,'#77715f');box(204,134,60,8,'#3c4446');box(232,116,4,18,'#aaa');R(222,116,12,3,'#aaa');
box(380,48,60,148,'#8f948a');R(382,104,56,2,'#222');box(386,72,4,26,'#ccc');box(386,112,4,40,'#ccc');many(30,()=>R(384+rnd()*50,52+rnd()*140,2,1+rnd()*5,'#70402a88'));
shelf(286,62,84);shelf(286,96,84);R(120,108,200,2,'#222');many(6,i=>{const x=126+i*11;R(x+4,108,1,8,'#999');box(x,116,9+i%3*2,10,'#3a3d3c')});box(122,122,30,10,'#33383a');
wood(150,192,190,14);wood(160,206,10,52);wood(320,206,10,52);for(const x of[118,344]){wood(x,158,36,52);wood(x,208,36,10);wood(x+2,218,6,40);wood(x+28,218,6,40)}
many(5,i=>{box(166+i*34,184,24,7,'#a7a18e');many(3,()=>box(166+i*34+rnd()*18,180+rnd()*5,6,5,['#77503a','#5f6b45','#93804f'][rnd()*3|0]))});jar(214,178,'#6d7b66');box(40,110,22,22,'#6b4a38');front();glow(233,70,170,'#aec4b01e')}},
{n:'Quarto principal',s:[[104,60],[400,214],[456,90]],d(){shell2('#4c4146',1);wood(30,40,84,166);R(71,46,2,152,'#0c0806');wood(38,50,30,140);wood(76,50,30,140);R(108,60,7,140,'#050505');
win(380,50,50,70);cloth(366,40,16,110,'#5a4a48');wood(170,78,180,66,'#3d2a1d');many(9,i=>wood(176+i*19,84,11,52));photo2(186,40);photo2(248,34);photo2(312,42);
cloth(168,130,186,44,'#8a857a');cloth(184,126,62,22,'#b3ad9c');cloth(268,126,62,22,'#a39d8d');cloth(160,158,202,62,'#57463f');many(70,i=>R(166+(i%14)*14,164+(i/14|0)*11,7,5,i%3?'#6a5a4655':'#2c3a3655'));wood(160,218,10,28);wood(352,218,10,28);
wood(368,160,54,52);R(374,186,42,2,'#111');R(393,136,4,24,'#555');P([[382,138],[388,118],[406,118],[412,138]],'#99855c');box(372,150,10,10,'#777');
wood(120,170,32,38);cloth(118,150,30,26,'#465058');cloth(96,224,48,18,'#5d3f3b');cloth(260,236,40,16,'#39443c');box(312,240,24,9,'#2b211a');box(340,246,24,9,'#2b211a');front();glow(397,132,130,'#d8ae6430')}},
{n:'Segundo quarto',s:[[68,120],[238,186],[430,44]],d(){shell2('#40463f');win(206,44,44,50);shelf(52,64,120);shelf(52,102,120);shelf(300,58,130);
cloth(56,146,150,28,'#77756a');cloth(62,138,42,18,'#999484');cloth(92,160,116,40,'#46524a');wood(48,126,10,88);wood(204,156,8,58);
[[290,150,60,48],[352,162,54,38],[300,112,48,38],[376,128,42,34],[382,96,34,32],[244,190,46,34]].forEach(b=>{wood(...b,'#6a5538');R(b[0]+b[2]/2-3,b[1],6,b[3],'#b09a6a66')});
wood(246,108,30,60);box(250,92,22,18,'#8c7f68');R(256,98,3,3,'#000');R(264,98,3,3,'#000');
for(let a=0;a<6.3;a+=.4)box(130+Math.cos(a)*18,236+Math.sin(a)*10,6,4,'#5d5d55');many(30,()=>box(30+rnd()*410,226+rnd()*36,4+rnd()*11,3+rnd()*4,['#80745c','#4c5550','#6a463c'][rnd()*3|0]));front();glow(228,70,140,'#8fa8a01c')}},
{n:'Banheiro',s:[[84,150],[330,44],[442,180]],d(){shell2('#56655c');for(let y=24;y<186;y+=15)for(let x=36+(y%2)*7;x<440;x+=17){R(x,y,16,14,rnd()<.08?'#2c3028':rnd()<.5?'#6a776d':'#606d64');R(x,y,16,1,'#fff2');if(rnd()<.15)R(x+rnd()*12,y+4,1,9,'#2a2b1f')}
R(46,52,110,3,'#999');cloth(52,55,68,150,'#6b6a58');R(140,56,3,40,'#aaa');box(134,96,16,8,'#999');many(30,()=>glow(56+rnd()*60,150+rnd()*50,5,'#2a1d0c66'));
box(190,44,70,74,'#584532');R(196,50,58,62,'#33444a');crack(228,52);many(14,i=>R(200+i*3,100-i*3,4,2,'#cde3'));
box(186,136,80,18,'#a9ac9c');box(212,154,28,48,'#86897c');R(224,122,4,14,'#bbb');R(217,122,11,3,'#bbb');box(194,128,7,9,'#8a5f55');jar(248,122,'#56636a');
box(330,142,46,34,'#9ea294');box(322,176,58,13,'#bbbfaf');box(336,189,32,30,'#8e9284');
wood(392,48,42,56);R(412,52,2,48,'#111');shelf(280,80,64);R(286,120,50,3,'#999');cloth(290,121,20,46,'#7a5c50');cloth(314,121,18,36,'#8b8a7a');cloth(150,226,100,22,'#4a4f44');wood(400,180,36,46);cloth(402,172,32,14,'#8f8a78');front();glow(240,30,200,'#b5d4c01e')}}];
function build2(){if(B2)return;B2=R2.map((r,i)=>{const v=document.createElement('canvas');v.width=960;v.height=540;c=v.getContext('2d');c.scale(2,2);sd=31+i*777;r.d();
many(16000,()=>R(rnd()*480,rnd()*270,.5,.5,rnd()<.6?'#0005':'#d8d0b01c'));const g=c.createRadialGradient(240,130,70,240,140,310);g.addColorStop(0,'#0002');g.addColorStop(1,'#000e');c.fillStyle=g;c.fillRect(0,0,480,270);return v})}

function n2(){G.stage='n2';G.lv=2;save();tone(880,.2);go('n2',`<div class="b"><b>REMETENTE: AEA — ADMINISTRAÇÃO</b>Agente, temos uma nova ocorrência.<br><br>Uma residência localizada em uma região rural relatou a possível invasão de um animal. O proprietário acredita que um urso entrou em sua casa.<br><br>Entretanto, os registros da região apresentam inconsistências. Sua função será investigar a residência e identificar qualquer presença anômala.<br><br>Não confie em tudo que enxergar.</div>${btn('Iniciar atendimento','call2()')}`)}
const E2=[
['Olá, senhor. Eu acho que um urso entrou na minha casa. É da polícia?',[['“É da polícia, sim. O senhor está em um lugar seguro agora?”',0,'Tô trancado na despensa… seguro eu não sei.'],['“Deve ser um animal da região. Nossa equipe já está verificando.”',30,'Já? Mas eu nem passei o endereço…'],['“Tem certeza de que aquilo era um animal comum?”',50,'Como assim, comum? Que diabo mais podia ser?']]],
['Escuta… tem uns barulhos esquisitos lá na sala. E as galinhas, o cachorro… tá tudo agitado, nunca vi assim.',[['“Anotado. Fique onde está e não faça barulho.”',0,'Tá bom… vou ficar quietinho aqui.'],['“Casa antiga estala, e bicho se assusta com qualquer coisa.”',10,'Moro aqui há trinta anos, sei como essa casa estala.'],['“Os animais percebem quando a coisa imita outro bicho.”',40,'Imita? Do que o senhor tá falando?']]],
['Eu vi um troço lá fora, perto do curral. Não deu pra saber o que era… mas tava em pé.',[['“Urso às vezes se ergue nas patas de trás. É normal.”',0,'É… pode ser. Só que era muito magro pra um urso.'],['“Entendido. Não saia para olhar de novo.”',5,'Nem que me pagassem eu saía.'],['“Ele olhou para o senhor? Os olhos eram verdes?”',40,'Eram… Meu Deus, como o senhor sabe?']]],
['Me responde uma coisa. Se é só um urso… por que ele tá me chamando com a voz da minha mãe?',[['“Senhor, não responda a nenhum som. A equipe está a caminho.”',0,'Tá certo. Não vou abrir a boca. Vem logo.'],['“É o vento na fresta da janela. O medo faz a gente ouvir coisas.”',10,'Vento… tomara que o senhor esteja certo.'],['“Não abra a porta. Aquilo não é sua mãe e não é um urso.”',50,'Então o senhor sabe o que é…']]]];
async function call2(){G={...G,stage:'call2',lv:2,trust:100,sus:0};save();await go('call2','<div class="topo"><canvas id="w" width="480" height="110"></canvas><p id="t"></p></div><div id="log"></div><div id="op"></div>');trustUI();many(2,i=>setTimeout(()=>tone(440,.7,.08,'sine'),i*900));await wait(1900);step(0)}
async function step(n){await say('HOMEM',E2[n][0]);const o=$('#op');if(!o)return;o.innerHTML='';E2[n][1].forEach(([t,d,r])=>{const b=document.createElement('button');b.className='b';b.textContent=t;b.onclick=async()=>{o.innerHTML='';G.trust=Math.max(0,G.trust-d);if(d)G.sus++;trustUI();await say('VOCÊ',t,1);await say('HOMEM',r);if(scr!='call2')return;if(G.sus>=2||!G.trust)return dead('O homem desconfiou de você. Identidade comprometida.','call2()');if(n<3)step(n+1);else $('#op').innerHTML=btn('Desligar','rep2()')};o.append(b)})}
const house2=()=>pop('<div class="doc"><h2>RELATÓRIO DA RESIDÊNCIA 002</h2>Localização: região rural.<br>Tipo: casa de fazenda, antiga e grande.<br>Proprietário: homem adulto.<br>Condição financeira: moderada.<br>Conservação: precária.<br><br>Móveis antigos em estado deplorável, manchas, pisos gastos, ferramentas e utensílios envelhecidos, objetos espalhados. Lá fora: curral, cercas e animais.</div>');
function rep2(){G.stage='rep2';save();go('rep2',`<div class="doc"><h2>ARQUIVO 002 ADICIONADO</h2>O livro de anomalias recebeu uma nova página.</div>${btn('Abrir livro de anomalias','book2()')}${btn('Relatório da residência','house2()')}${btn('Iniciar investigação','inv2()')}`)}
async function inv2(){G.stage='inv2';save();build2();busy=ent=off=false;cam=9;k2=0;evs=[];due=[Date.now()+9000,Date.now()+16000];
await go('inv2',`<div class="row"><span id="l" style="flex:1"></span><button style="width:auto" onclick="book2()">📕 Arquivo</button><button style="width:auto" onclick="house2()">Casa</button></div><small>Missão 002 · Fazenda · Sinal ▂▄▆</small><canvas id="v2" width="960" height="540"></canvas><div class="row" style="flex-wrap:wrap">${R2.map((r,i)=>`<button class="c" style="flex:1 0 30%" onclick="swap2(${i})">0${i+1} ${r.n}</button>`).join('')}</div><p id="st">Observe as câmeras. Toque exatamente onde perceber a presença.</p>`);hud2();$('#v2').onclick=hit2}
function hud2(){$('#l').textContent='Vidas '+'♥'.repeat(G.lives)+'♡'.repeat(3-G.lives);document.querySelectorAll('.c').forEach((b,i)=>b.classList.toggle('on',i==k2))}
async function swap2(i){if(busy||i==k2)return;off=true;stat=Date.now()+350;noise(.4,.4,3000);await wait(200);k2=i;off=false;hud2()}
setInterval(()=>{const v=$('#v2');if(!v||!B2)return;const t=Date.now();c=v.getContext('2d');c.setTransform(1,0,0,1,0,0);
if(off){c.fillStyle='#000';c.fillRect(0,0,960,540);return}c.drawImage(B2[k2],0,0);c.setTransform(2,0,0,2,0,0);
events(t);
fx();c.font='11px monospace';c.fillStyle='#bcc';c.fillText('CAM 0'+(k2+1)+'  '+R2[k2].n.toUpperCase(),10,32);c.setTransform(1,0,0,1,0,0)},90);
setInterval(()=>{if(busy||scr!='inv2')return;const r=Math.random();if(r<.25)noise(2,.12,450);else if(r<.45)many(7,i=>setTimeout(()=>tone(4200,.03,.02,'sine'),i*90));else if(r<.6){tone(300,.5,.04,'sawtooth');setTimeout(()=>tone(230,.7,.04,'sawtooth'),450)}else if(r<.75)noise(.25,.3,140);else if(r<.85)many(3,i=>setTimeout(()=>tone(900,.08,.04,'sine'),i*300))},3200);
async function hit2(e){if(busy)return;const r=e.target.getBoundingClientRect(),x=(e.clientX-r.left)/r.width*480,y=(e.clientY-r.top)/r.height*270,ok=touch(x,y);
busy=true;const st=$('#st');st.textContent='ANALISANDO ANOMALIA…';await wait(1800);if(!st.isConnected)return;
if(!ok){G.lives--;save();hud2();tone(90,.6,.2,'sawtooth');st.textContent='Identificação incorreta. Nada foi confirmado nessa região.';if(!G.lives)return dead('Três identificações incorretas.','retry2()');busy=false;return}
st.textContent='';off=true;mute(1);await wait(1600);mute(0);off=false;cor=Date.now();horror();S.classList.add('shake');
for(const ms of[200,900,300,250,1100]){await wait(ms);noise(.45,.9,220);tone(55,.3,.3,'triangle');if(ms>800)scream()}
await wait(1500);S.classList.remove('shake');cor=0;off=true;noise(.3,.5,1200);mute(1);await wait(2500);mute(0);G.stage='fim2';save();fim2()}
function retry2(){G.lives=3;inv2()}
function fim2(){busy=false;go('fim2',`<div class="b"><b>REMETENTE: AEA — ADMINISTRAÇÃO</b>Anomalia identificada.<br><br>O registro foi adicionado ao arquivo da agência.<br><br>A ocorrência foi encerrada.<br><br>Prepare-se para os próximos acontecimentos.</div>${btn('Próxima ocorrência','G.lives=3;n3()')}${btn('Livro de anomalias','book2()')}${btn('Voltar ao menu','menu()')}`)}
const cont1=cont;cont=()=>{const f={n2,call2,rep2,inv2,fim2}[G.stage];if(!f)return cont1();audio();if(G.lives<1)G.lives=3;f()};
/* ===== livro e aparições ===== */
function L(x0,y0,x1,y1,w0,w1,f){const n=Math.ceil(Math.hypot(x1-x0,y1-y0))||1;for(let i=0;i<=n;i++){const k=i/n,w=w0+(w1-w0)*k;R(x0+(x1-x0)*k-w/2,y0+(y1-y0)*k-w/2,w,w,f)}}
const speck=(w,h,n,cols)=>{c.globalCompositeOperation='source-atop';for(let i=0;i<n;i++)R(Math.random()*w,Math.random()*h,1+Math.random()*3,1,cols[i%cols.length]);c.globalCompositeOperation='source-over'};
function art(id){c=$('#art').getContext('2d');sd=17;R(0,0,320,220,id==1?'#373a36':'#2c302a');grain(0,0,320,220,3500);for(let x=0;x<320;x+=16)R(x,0,1,220,'#0003');glow(160,90,170,'#8c8a6a33');
if(id==1){R(0,180,320,40,'#201912');box(228,120,66,64,'#4a3829');box(20,140,56,44,'#43392c');box(34,104,22,38,'#77705c');
box(92,26,136,140,'#8d8062');for(let i=96;i<224;i+=7){R(i,29,4,5,'#c2b592');R(i,157,4,5,'#a3977a')}for(let i=34;i<160;i+=7){R(95,i,5,4,'#c2b592');R(220,i,5,4,'#a3977a')}box(106,40,108,112,'#59666a');R(108,110,104,40,'#343c30');
for(let i=0;i<16;i++){const x=116+i*6,y=130+rnd()*20;L(160,100,x,y,14,5,'#060807');L(x,y,x+rnd()*30-15,y+20+rnd()*34,5,1,'#060807')}
L(160,150,160,70,46,26,'#060807');L(160,70,160,54,30,22,'#060807');L(140,92,86,70,11,3,'#060807');L(86,70,66,98,4,1,'#060807');L(180,88,240,104,11,3,'#060807');L(240,104,262,78,4,1,'#060807');
for(const x of[152,170]){glow(x,62,10,'#fffc');R(x-3,61,6,3,'#fff')}for(let i=0;i<60;i++)R(100+rnd()*120,30+rnd()*130,3+rnd()*9,2,i%2?'#8d806299':'#060807')}
else{L(64,220,82,120,66,56,'#171914');L(82,120,66,84,44,34,'#171914');for(const x of[46,84])L(x,80,x,66,14,7,'#171914');
L(196,220,190,128,74,42,'#070907');L(190,128,182,86,34,26,'#070907');L(182,80,182,112,40,26,'#b9b49c');L(182,112,182,142,22,10,'#aaa48c');
for(const d of[-1,1]){const X=v=>182+d*v;L(X(14),66,X(44),36,9,6,'#8e8974');L(X(44),36,X(74),30,6,2,'#8e8974');L(X(34),46,X(38),10,6,1,'#8e8974');L(X(58),32,X(68),8,4,1,'#8e8974');
L(X(30),146,X(72),168,18,10,'#070907');L(X(72),168,X(66),214,10,4,'#070907');for(let k=0;k<4;k++)L(X(66),212,X(52+k*9),219,3,1,'#b9b49c');
glow(X(10),86,13,'#7fd08acc');R(X(10)-5,83,10,6,'#111');R(X(10)-3,84,6,4,'#b4f0bc');R(X(10)-1,84,2,4,'#111')}
for(let i=0;i<14;i++)L(170+i*2,122,170+i*2,128+i%3*4,2,1,'#111');for(let i=0;i<700;i++){const x=20+rnd()*260,y=110+rnd()*110;R(x,y,1,3+rnd()*9,'#0008')}}
for(let i=0;i<5000;i++)R(rnd()*320,rnd()*220,1,1,rnd()<.6?'#0007':'#cfc8a822');const g=c.createRadialGradient(160,100,70,160,110,210);g.addColorStop(0,'#0000');g.addColorStop(1,'#000d');c.fillStyle=g;c.fillRect(0,0,320,220)}
const DOS=[,{t:'DISFARÇADORA',k:'Anomalia de transformação ambiental',d:3,n:'MODERADA',h:'Regiões frias',f:'Assume a aparência de objetos',p:'Registro visual: a entidade rompendo a forma de um quadro decorativo.',x:'<p>Modifica a própria aparência para se adaptar ao ambiente. Imita objetos, características e decoração para não chamar atenção.</p><h3>Como identificar</h3><p>Nem sempre reproduz perfeitamente os elementos. Diferenças de aparência, qualidade, conservação ou acabamento podem revelá-la.</p><h3>Atenção</h3><p>A entidade desta missão está disfarçada de um objeto decorativo. Estude os ambientes antes de identificar.</p>'},
{t:'SKINWALKER',k:'Entidade metamórfica',d:5,n:'EXTREMA',h:'Propriedades rurais',f:'Assume formas animais',p:'Registro visual: forma híbrida observada junto a um urso. Autenticidade não confirmada.',x:'<p>Capaz de assumir a aparência de diferentes animais para se aproximar de residências e ambientes habitados. Na forma animal, pode invadir propriedades com comportamento extremamente agressivo.</p><h3>Como identificar</h3><p>A imitação nem sempre é perfeita: silhuetas incomuns, olhos de aparência anormal, movimentos difíceis de identificar e presença em locais inesperados.</p>'}];
function dossier(n){const d=DOS[n];pop(`<div class="doc dos"><small>AEA · ANOMALY EXTERMINATION AGENCY · CATÁLOGO DE INVESTIGAÇÃO</small><h2>ARQUIVO 00${n} — ${d.t}</h2><span class="stamp">CONFIDENCIAL</span><figure><canvas id="art" width="320" height="220"></canvas><figcaption>${d.p}</figcaption></figure><table><tr><th>Classificação</th><td>${d.k}</td></tr><tr><th>Capacidade</th><td>${d.f}</td></tr><tr><th>Ocorrência</th><td>${d.h}</td></tr><tr><th>Perigo</th><td><b class="dg">${'■'.repeat(d.d)}${'□'.repeat(5-d.d)}</b> ${d.n}</td></tr>${n>2?`<tr><th>Status</th><td>${(n==6?G.f5:n>4?G.f4&&G.f4[n-5]:G.f3&&G.f3[n-3])?'IDENTIFICADA':'Em investigação'}</td></tr>`:''}</table><h3>Descrição</h3>${d.x}${n==2&&G.lv==4?`<h3>Ocorrência 004: duas manifestações da mesma espécie</h3><table>${[1,2].map(i=>`<tr><th>Skinwalker ${i}</th><td>${G.f4&&G.f4[i]?'IDENTIFICADO':'Em investigação'}</td></tr>`).join('')}</table>`:''}<hr><small>Cópia controlada nº 00${n}-██ · Proibida a reprodução</small></div>${[1,2,3,4,5,6].filter(k=>k!=n&&k<=(G.lv==5?6:G.lv==4?5:G.lv==3?4:G.lv||1)).map(k=>btn('Ver Arquivo 00'+k,`dossier(${k})`)).join('')}`);$('#m').scrollTop=0;art(n)}
function book(){dossier(1)}
function book2(){dossier(2)}

let evs=[],due=[0,0];const last=[-1,-1];
let hs=null;
function events(t){if(!busy)for(const h of[0,1])if(t>due[h]){due[h]=t+15000;if(Math.random()<.8){let r;do r=Math.random()*5|0;while(r==last[h]);last[h]=r;const p=R2[r].s[Math.random()*3|0];evs.push({h:!h,room:r,x:p[0],y:p[1],corner:Math.random()*4|0,t})}}
evs=evs.filter(e=>t-e.t<6200);if(cor)return;for(const e of evs){const a=t-e.t;if(e.room==k2&&a<5000)(e.h?hand:eyes)(e,a)}}
const ease=k=>{k=Math.max(0,Math.min(1,k));return k*k*(3-2*k)};
function hand(e,a){if(!hs){hs=document.createElement('canvas');hs.width=320;hs.height=240}const main=c,p=ease(a/1800)*(1-ease((a-3700)/1300));c=hs.getContext('2d');c.clearRect(0,0,320,240);
const S0='#090c0a',H='#465043';L(-30,10,96,70,58,30,S0);L(96,70,140,88,38,46,S0);L(-30,-6,96,56,3,2,H);
[[182,66,232,80,246,118],[190,88,244,116,250,162],[176,104,218,148,214,194],[154,112,178,162,164,200],[136,62,168,30,208,34]].forEach((f,i)=>{const w=Math.sin(a/380+i*1.3)*6*ease((a-600-i*180)/900),[x1,y1,x2,y2,x3,y3]=f,pt=[[142,88],[x1,y1+w/2],[x2+w/2,y2+w],[x3-w,y3+w]];
for(let j=0;j<3;j++){const[u,v]=pt[j],[m,q]=pt[j+1];L(u,v,m,q,19-j*5,14-j*5,S0);L(u,v-6+j*2,m,q-5+j*2,2,1,H);L(m,q,m,q,17-j*5,17-j*5,S0)}L(pt[3][0],pt[3][1],pt[3][0]-9,pt[3][1]+14,4,1,'#8f8d78')});
sd=9;for(let i=0;i<14;i++)crack(20+rnd()*170,20+rnd()*70);speck(320,240,1500,['#0009','#5b665433','#1d261d']);
c=main;c.save();c.translate(e.corner&1?480:0,e.corner&2?270:0);c.scale(e.corner&1?-1:1,e.corner&2?-1:1);c.shadowColor='#000';c.shadowBlur=14;c.imageSmoothingEnabled=false;c.drawImage(hs,-150*(1-p)-4,-90*(1-p),160,120);c.restore()}
function eyes(e,a){c.save();c.globalAlpha=ease(a/900)*ease((5000-a)/900);const{x,y}=e;glow(x,y,20,'#00000099');glow(x,y,11,'#5fa86a2a');
for(const d of[-1,1]){const u=x+d*6;glow(u,y,5,'#8fe09a55');[[-3,.5,1,1],[-2,0,1.5,2],[-.5,-.5,2,2.5],[1.5,0,1.5,1.5]].forEach(([i,j,w,h])=>R2px(u+i*d-(d<0?w:0),y+j+(i<0?-1:0),w,h,'#7fc489'));R2px(u-1,y-.5,2,1.5,'#d5ffd9');R2px(u-.25,y-1,.5,3,'#06100a');R2px(u-4,y-3+(d<0?0:0),8,1,'#000c')}c.restore()}
const R2px=(x,y,w,h,f)=>{c.fillStyle=f;c.fillRect(Math.round(x*2)/2,Math.round(y*2)/2,w,h)};
function touch(x,y){const t=Date.now();return evs.some(e=>{if(e.room!=k2||t-e.t>6200)return false;if(!e.h)return Math.hypot(x-e.x,y-e.y)<28;const u=e.corner&1?480-x:x,v=e.corner&2?270-y:y;return u<135&&v<110})}
/* ===== NÍVEL 3 — A SALTADORA ===== */
let k3=0,B3=null,bg3,it3,sw=0,clk=0;
const gold='#8a7748',GL='#c2ae77';
const trim=(x,y,w,h)=>{R(x,y,w,1,GL);R(x,y+h-1,w,1,gold);R(x,y,1,h,gold);R(x+w-1,y,1,h,gold)};
const lux=(x,y,w,h,col='#3b241a')=>{wood(x,y,w,h,col);if(h>14&&w>14)trim(x+4,y+4,w-8,h-8)};
const orn=(x,y)=>{R(x-1,y-4,3,9,gold);R(x-4,y-1,9,3,gold);R(x,y,1,1,'#e0d2a0')};
function shell3(wall){R(0,0,480,200,wall);for(let x=14;x<480;x+=26)for(let y=20;y<150;y+=24){R(x,y,2,9,'#c2ae7718');R(x-3,y+3,8,2,'#c2ae7718');R(x+13,y+12,2,4,'#0003')}
R(0,152,480,48,'#271a14');for(let x=6;x<480;x+=60)lux(x,156,52,38,'#2f1e16');R(0,150,480,3,gold);
R(0,200,480,70,'#1b1a19');for(let x=-240;x<=720;x+=40)P([[240+(x-240)*.6,200],[260+(x-240)*.6,200],[x+40,270],[x,270]],'#34302a');many(90,()=>L(rnd()*480,202+rnd()*66,rnd()*480,202+rnd()*66,.5,.5,'#8a867a14'));
R(0,0,480,14,'#17100c');R(0,14,480,3,gold);for(let x=6;x<480;x+=12)R(x,8,5,6,'#4a3b28')}
const lamp=(x,y)=>{R(x,0,2,y,gold);for(const[w,dy]of[[56,0],[34,-12]]){R(x-w/2,y+dy,w,3,gold);for(let i=0;i<=w;i+=7){R(x-w/2+i,y+dy-7,2,8,'#cfc4a0');R(x-w/2+i,y+dy+3,1,5+i%3*2,'#b9c4c2')}}glow(x,y,110,'#d8bc7230')};
const art3=(x,y,w,h)=>{box(x,y,w,h,gold);trim(x+2,y+2,w-4,h-4);R(x+7,y+7,w-14,h-14,'#232a28');P([[x+7,y+h-7],[x+w*.35,y+h*.45],[x+w*.6,y+h*.7],[x+w-7,y+h*.4],[x+w-7,y+h-7]],'#3b4034');glow(x+w*.65,y+h*.3,9,'#c9bd9466')};
const TP=[
(x,y)=>{L(x,y-3,x,y-9,8,13,'#3f5a50');L(x,y-10,x,y-17,11,4,'#3f5a50');R(x-3,y-20,7,3,GL);R(x-5,y-9,11,2,GL);R(x-3,y-13,1,6,'#fff4')},
(x,y)=>{P([[x-6,y],[x,y-12],[x+6,y]],'#a9a695');R(x-2,y-17,5,5,'#b9b6a4');P([[x-2,y-11],[x-11,y-17],[x-6,y-6]],'#928f80');P([[x+2,y-11],[x+11,y-17],[x+6,y-6]],'#928f80');R(x-3,y-19,7,1,GL)},
(x,y)=>{box(x-8,y-18,16,18,'#4a2f1e');R(x-5,y-15,10,10,'#c9c2a8');R(x,y-13,1,4,'#111');R(x,y-10,3,1,'#111');R(x-3,y-21,6,3,gold)},
(x,y)=>{R(x-6,y-3,13,3,gold);R(x-1,y-9,3,6,gold);R(x-7,y-10,15,2,gold);for(const d of[-6,0,6]){R(x+d-1,y-17,3,7,'#cfc6ac');R(x+d,y-20,1,3,'#e8b860')}},
(x,y)=>{['#5a2f2c','#2f4438','#394052'].forEach((f,i)=>{R(x-8+i%2,y-5*(i+1),16,5,f);R(x-6,y-5*i-3,11,1,GL)})},
(x,y)=>{P([[x-7,y-17],[x+7,y-17],[x+2,y-8],[x-2,y-8]],'#9fb4b688');R(x-1,y-8,2,7,'#b9c9ca');R(x-5,y-2,11,2,'#b9c9ca');R(x-4,y-15,2,4,'#fff9')},
(x,y)=>{for(let r=9;r>0;r-=3){c.fillStyle=r==6?'#3d4f6a':'#bdb8a8';c.beginPath();c.arc(x,y-10,r,0,7);c.fill()}R(x-4,y-1,9,2,gold)},
(x,y)=>{wood(x-7,y-10,15,10,'#5a3420');trim(x-7,y-10,15,10);R(x-1,y-7,3,3,GL)},
(x,y)=>{P([[x-6,y],[x+6,y],[x+3,y-8],[x+6,y-14],[x-1,y-20],[x-3,y-12]],'#6d6a62');R(x-2,y-17,2,2,'#111')}];
function filtro(x,y){glow(x,y-20,30,'#f0d8a83a');const b='#b9693f',h='#d58a5a',e='#8a4a2c';
R(x-8,y-2,16,2,e);box(x-10,y-18,20,17,b);R(x-9,y-17,4,14,h);R(x-10,y-21,20,3,e);box(x-9,y-35,18,15,b);R(x-8,y-34,4,12,h);R(x-11,y-22,22,2,h);
R(x-10,y-38,20,3,e);R(x-7,y-41,14,3,b);R(x-2,y-44,4,3,e);R(x+6,y-9,9,3,'#d9d6c8');R(x+12,y-7,3,4,'#d9d6c8');R(x+9,y-12,3,3,'#b0ada0');many(45,()=>R(x-9+rnd()*18,y-34+rnd()*32,1,1,'#5a2f1c99'))}
const row=(x,y,n,d)=>Array.from({length:n},(_,i)=>[x+i*d,y]);
const shelves=(x,y,w,n)=>{lux(x,y,w,n*32+8);for(let i=0;i<n;i++){R(x+5,y+5+i*32,w-10,27,'#120b08');R(x+4,y+31+i*32,w-8,3,gold)}};
const R3=[
{n:'Sala principal',s:[...row(46,83,4,22),...row(46,115,4,22),...row(186,126,5,26),...row(385,139,3,26),...row(206,236,3,30)],d(){shell3('#233129');shelves(30,48,102,3);art3(182,34,110,64);lux(160,126,160,10);lux(372,139,96,60);lamp(240,30);
cloth(150,150,180,40,'#4a2c2a');cloth(140,176,200,28,'#5a3431');for(const x of[134,324])cloth(x,166,24,44,'#4a2c2a');many(12,i=>orn(164+i*14,160));box(110,212,260,50,'#3a2224');trim(116,217,248,40);many(30,i=>orn(128+i%10*25,226+(i/10|0)*13));lux(188,236,104,9);front()}},
{n:'Cozinha',s:[...row(44,82,5,22),...row(44,114,5,22),...row(176,138,3,24),...row(362,138,4,24)],f:[300,138],d(){shell3('#34362f');shelves(26,47,124,2);for(const x of[170,240])lux(x,32,64,66,'#2c3a31');lux(400,30,66,56,'#2c3a31');
for(let x=26;x<330;x+=50)lux(x,146,50,54,'#2c3a31');box(20,138,316,10,'#8f8d85');lux(352,146,110,54,'#2c3a31');box(348,138,120,10,'#8f8d85');many(5,i=>{const x=182+i*22;R(x+4,100,1,8,gold);box(x,108,11+i%2*4,11,'#7a5238')});
for(const x of[252,272,330]){L(x,137,x,127,11,9,'#77513a');R(x-3,119,7,3,'#5d3c2a')}lux(140,212,210,14);lux(154,226,10,42);lux(326,226,10,42);for(const x of[178,240,300]){box(x-14,208,28,5,'#b9b5a6')}lamp(240,26);front()}},
{n:'Quarto principal',s:[...row(34,148,3,22),...row(378,148,3,22),...row(178,60,5,30),...row(196,240,3,40)],d(){shell3('#3a2d2a');lux(150,60,180,86,'#2e1c14');many(7,i=>orn(168+i*24,76));art3(32,44,62,70);art3(386,44,62,70);
cloth(148,128,184,40,'#8d8778');cloth(162,122,66,22,'#bdb6a2');cloth(252,122,66,22,'#bdb6a2');cloth(138,162,204,48,'#2f4034');many(36,i=>orn(150+i%12*16,172+(i/12|0)*14));lux(22,148,76,58);lux(366,148,76,58);lux(172,240,136,12);lamp(240,32);front()}},
{n:'Segundo quarto',s:[...row(52,96,3,24),...row(176,136,4,24),...row(384,83,3,22),...row(384,115,3,22),...row(384,147,3,22)],d(){shell3('#2a2c36');win(286,48,48,90);cloth(266,38,18,130,'#3f2a3a');cloth(336,38,18,130,'#3f2a3a');shelves(366,48,88,3);lux(38,96,82,8);art3(164,34,88,62);
lux(164,136,106,10);lux(168,146,10,56);lux(256,146,10,56);cloth(30,170,150,30,'#77706a');cloth(36,154,48,20,'#aaa393');cloth(60,184,128,40,'#46304a');cloth(196,178,40,44,'#2f4034');box(300,214,70,30,'#40291d');trim(304,218,62,22);front()}},
{n:'Banheiro',s:[...row(52,96,3,22),...row(178,138,2,22),...row(268,138,2,22),...row(384,83,3,22),...row(384,115,3,22)],d(){shell3('#3b4a44');for(let y=20;y<196;y+=22)for(let x=0;x<480;x+=30){R(x,y,29,21,'#68736c33');R(x,y,29,1,'#fff1')}
lux(40,96,80,8);art3(176,30,116,82);R(188,42,92,58,'#2b3d42');many(14,i=>R(196+i*5,94-i*4,7,2,'#cde2'));lux(166,146,136,54,'#2f241c');box(160,138,148,10,'#a9a89e');R(232,120,4,18,GL);R(224,120,12,3,GL);shelves(366,48,88,2);
cloth(372,128,22,54,'#7a6a58');cloth(402,128,22,46,'#4c5a52');box(56,192,200,44,'#b3b4aa');box(50,184,212,12,'#c6c7bc');trim(50,184,212,12);for(const x of[68,236])R(x,236,10,12,gold);lamp(120,34);front()}}];
function comp(i){const v=B3[i];c=v.getContext('2d');c.setTransform(1,0,0,1,0,0);c.drawImage(bg3[i],0,0);c.setTransform(2,0,0,2,0,0);R3[i].s.forEach(([x,y],j)=>{R(x-8,y-1,17,2,'#0008');TP[it3[i][j]](x,y)});if(R3[i].f){R(291,137,19,2,'#0008');filtro(...R3[i].f)}}
function build3(){const mk=()=>{const v=document.createElement('canvas');v.width=960;v.height=540;return v};if(!bg3)bg3=R3.map((r,i)=>{const v=mk();c=v.getContext('2d');c.scale(2,2);sd=53+i*913;r.d();many(14000,()=>R(rnd()*480,rnd()*270,.5,.5,rnd()<.6?'#0005':'#d8c89018'));const g=c.createRadialGradient(240,130,90,240,140,320);g.addColorStop(0,'#0000');g.addColorStop(1,'#000d');c.fillStyle=g;c.fillRect(0,0,480,270);return v});
it3=R3.map((r,i)=>r.s.map((_,j)=>(j*4+i*2+(j/9|0))%9));B3=R3.map(mk);R3.forEach((_,i)=>comp(i))}
function trocar(){const i=Math.random()*5|0,a=it3[i],x=Math.random()*a.length|0;let y;do y=Math.random()*a.length|0;while(a[y]==a[x]);[a[x],a[y]]=[a[y],a[x]];comp(i)}

function n3(){G.stage='n3';G.lv=3;G.f3=[0,0];save();tone(880,.2);go('n3',`<div class="b"><b>REMETENTE: AEA — ADMINISTRAÇÃO</b>Agente, temos uma nova ocorrência.<br><br>Uma residência de alto padrão registrou movimentações inexplicáveis de móveis durante a madrugada. A proprietária acredita que alguém esteja entrando na propriedade. Não existem sinais claros de invasão. Ela também relata rangidos sem origem.<br><br>Investigue cuidadosamente os ambientes. Nem tudo que parece estar no lugar correto realmente está.</div>${btn('Iniciar atendimento','call3()')}`)}
const E3=[
['Começou com os objetos. Vasos, enfeites, meus anjos… toda madrugada alguma coisa aparece em outro lugar.',[['“Quais objetos mudaram, e onde a senhora os deixou?”',0,'Um vaso da estante foi parar na mesa. E o enfeite da mesa foi pra estante.'],['“Em casa grande é comum alguém arrumar e esquecer.”',10,'Às três da manhã? Eu moro sozinha.'],['“A senhora já viu algum deles se mexer?”',40,'Se mexer sozinho?! O que o senhor está insinuando?']]],
['E tem os rangidos. Pela casa inteira, principalmente quando estou sozinha.',[['“Madeira dilata e estala com o frio. Vamos verificar, fique calma.”',10,'Já morei aqui muitos invernos. Nunca foi assim.'],['“Em que horários a senhora costuma ouvir?”',0,'De noite, assim que apago as luzes.'],['“Eles parecem seguir a senhora?”',40,'Seguir… agora que o senhor falou, parecem. Como sabe?']]],
['Eles vêm de um cômodo, depois de outro. Vou até lá, e o barulho já está atrás de mim. Não acho de onde sai.',[['“Vamos checar piso, portas e móveis, cômodo por cômodo.”',0,'Certo. Comecem pelos quartos, por favor.'],['“Pode ser o encanamento. O som viaja pelas paredes.”',10,'Encanamento não faz barulho de passo, faz?'],['“Não vá atrás do som. Fique onde está.”',50,'Por quê?! Tem alguma coisa esperando lá?']]],
['Agora mesmo está tudo no lugar. Eu conferi. E o rangido continua… O senhor está ouvindo? Veio de cima de mim.',[['“Estou registrando. Vá para perto da saída e aguarde a equipe.”',0,'Estou indo. Devagar… ele range junto com os meus passos.'],['“É só a casa assentando. A senhora está segura.”',10,'Casa nenhuma para de ranger quando eu prendo a respiração.'],['“Não olhe para cima.”',40,'…Por que eu não devo olhar para cima?']]]];
async function call3(){G={...G,stage:'call3',lv:3,trust:100,sus:0};save();await go('call3','<div class="topo"><canvas id="w" width="480" height="110"></canvas><p id="t"></p></div><div id="log"></div><div id="op"></div>');trustUI();many(2,i=>setTimeout(()=>tone(440,.7,.08,'sine'),i*900));await wait(1900);
await say('MULHER','Olá, é da polícia? Eu queria falar que está acontecendo umas coisas muito estranhas na minha casa.');await say('VOCÊ','O que está acontecendo, senhora?',1);await say('MULHER','Primeiro, os móveis e alguns objetos da minha casa estão aparecendo em lugares diferentes toda madrugada. E, além disso, eu escuto uns rangidos muito estranhos pela casa inteira.');step3(0)}
async function step3(n){if(scr!='call3')return;await say('MULHER',E3[n][0]);const o=$('#op');if(!o)return;o.innerHTML='';E3[n][1].forEach(([t,d,r])=>{const b=document.createElement('button');b.className='b';b.textContent=t;b.onclick=async()=>{o.innerHTML='';G.trust=Math.max(0,G.trust-d);if(d)G.sus++;trustUI();await say('VOCÊ',t,1);await say('MULHER',r);if(scr!='call3')return;if(G.sus>=2||!G.trust)return dead('A vítima desconfiou de você. Identidade comprometida.','call3()');if(n<3)step3(n+1);else $('#op').innerHTML=btn('Desligar','rep3()')};o.append(b)})}
const house3=()=>pop('<div class="doc"><h2>RELATÓRIO DA RESIDÊNCIA 003</h2>Tipo: mansão residencial.<br>Condição financeira: extremamente alta.<br>Conservação: excelente.<br>Decoração: luxuosa e abundante.<br><br>Sofás sofisticados, madeira trabalhada, quadros caros, esculturas, vasos, lustres, tapetes, estantes cheias, anjos, relógios antigos, cristais e porcelanas.</div>');
DOS[3]={t:'SALTADORA',k:'Anomalia de deslocamento de objetos',d:3,n:'MEDIANA',h:'Residências com móveis e objetos',f:'Salta entre objetos e troca suas posições',p:'Registro visual: vulto surpreendido no salto entre dois móveis.',x:'<p>Salta entre móveis e objetos e altera a posição de itens aleatórios, criando cenas aparentemente normais que não correspondem à organização original.</p><p>Pode permanecer escondida por longos períodos. A periculosidade cresce com o tempo.</p><h3>Registro de comportamento</h3><p><b class="dg">Após mais de três anos na mesma residência, representa risco extremo: pode capturar e engolir todos os ocupantes.</b></p>'};
const art0=art;art=id=>{if(id!=3)return art0(id);c=$('#art').getContext('2d');sd=23;R(0,0,320,220,'#252b28');grain(0,0,320,220,3500);lux(18,140,82,62);lux(232,124,72,78);TP[0](58,138);TP[1](268,122);R(0,200,320,20,'#17120f');
glow(170,90,100,'#8c8a6a2a');const S0='#050706';L(150,110,180,72,26,36,S0);L(182,66,190,52,26,22,S0);for(const[a,b,x,y,u,v]of[[152,110,100,86,64,138],[160,112,126,164,92,186],[186,80,238,62,262,104],[176,100,232,130,246,176]]){L(a,b,x,y,12,7,S0);L(x,y,u,v,7,3,S0);for(let k=-2;k<3;k++)L(u,v,u+k*5,v+14-Math.abs(k)*2,2,1,S0)}
for(const x of[184,197]){glow(x,50,7,'#e8e0b0cc');R(x-2,49,4,2,'#fff')}R(182,60,18,2,'#999582');for(let i=0;i<9;i++)R(183+i*2,58,1,6,'#050706');for(let i=1;i<5;i++){c.globalAlpha=.14;TP[1](150-i*24,108+i*8);c.globalAlpha=1}for(let i=0;i<5000;i++)R(rnd()*320,rnd()*220,1,1,rnd()<.6?'#0008':'#cfc8a822')};
function rep3(){G.stage='rep3';save();go('rep3',`<div class="doc"><h2>ARQUIVOS 003 E 004 ADICIONADOS</h2>Memorize a disposição dos objetos. A residência está sob observação.</div>${btn('Arquivo 003 — Saltadora','dossier(3)')}${btn('Arquivo 004 — Rangente','dossier(4)')}${btn('Relatório da residência','house3()')}${btn('Iniciar investigação','inv3()')}`)}
async function inv3(){G.stage='inv3';save();build3();busy=ent=off=false;cam=9;k3=0;clk=0;await go('inv3',`<div class="row"><span id="l" style="flex:1"></span><button style="width:auto" onclick="dossier(3)">📕 Arquivo</button><button style="width:auto" onclick="house3()">Casa</button></div><small>Missão 003 · Mansão · Sinal ▂▄▆</small><canvas id="v3" width="960" height="540"></canvas><div class="row" style="flex-wrap:wrap">${R3.map((r,i)=>`<button class="c" style="flex:1 0 30%" onclick="swap3(${i})">0${i+1} ${r.n}</button>`).join('')}</div><p id="st"></p>`);hud3();$('#v3').onclick=hit3}
function hud3(){$('#l').textContent='Vidas '+'♥'.repeat(G.lives)+'♡'.repeat(3-G.lives);document.querySelectorAll('.c').forEach((b,i)=>b.classList.toggle('on',i==k3))}
async function swap3(i){if(busy||i==k3)return;off=true;stat=Date.now()+350;noise(.4,.4,3000);await wait(200);k3=i;off=false;hud3()}
setInterval(()=>{const v=$('#v3');if(!v||!B3)return;if(!busy&&$('#m').style.display!='block'){clk+=.1;if(clk>=25){clk=0;if(!(G.f3&&G.f3[0]))trocar()}}c=v.getContext('2d');c.setTransform(1,0,0,1,0,0);if(off){c.fillStyle='#000';c.fillRect(0,0,960,540);return}c.drawImage(B3[k3],0,0);c.setTransform(2,0,0,2,0,0);if(k3==3)cadeira();fx();c.font='11px monospace';c.fillStyle='#cdc6a8';c.fillText('CAM 0'+(k3+1)+'  '+R3[k3].n.toUpperCase(),10,30);c.setTransform(1,0,0,1,0,0)},100);
async function hit3(e){if(busy)return;const r=e.target.getBoundingClientRect(),x=(e.clientX-r.left)/r.width*480,y=(e.clientY-r.top)/r.height*270,near=([a,b],h)=>Math.abs(x-a)<12&&y>b-h&&y<b+4,f=G.f3||(G.f3=[0,0]),a=!f[0]&&k3==1&&near(R3[1].f,46),b=!f[1]&&k3==3&&Math.abs(x-262)<24&&y>196&&y<250,ok=a||b;if(!ok&&!R3[k3].s.some(p=>near(p,24)))return;
busy=true;const st=$('#st');st.textContent='ANALISANDO OBJETO…';await wait(1800);if(!st.isConnected)return;
if(!ok){G.lives--;save();hud3();tone(90,.6,.2,'sawtooth');st.textContent='Identificação incorreta. Objeto sem atividade anômala.';if(!G.lives)return dead('Três identificações incorretas.','retry3()');busy=false;return}
st.textContent='';stat=Date.now()+1600;noise(1.6,.7,2000);if(b)creak(1);S.classList.add('shake');await wait(1500);S.classList.remove('shake');off=true;mute(1);await wait(2200);mute(0);f[a?0:1]=1;save();if(f[0]&&f[1]){G.stage='fim3';save();return fim3()}off=false;tone(880,.3,.1,'sine');st.textContent=a?'Saltadora identificada. Arquivo 003 atualizado. Uma anomalia ainda está ativa.':'Rangente identificada. Arquivo 004 atualizado. Uma anomalia ainda está ativa.';busy=false}
function retry3(){G.lives=3;G.f3=[0,0];inv3()}
async function fim3(){busy=false;await go('fim3','<div class="b"><b>CHEFE — AEA</b><span id="x" style="white-space:pre-line"></span></div><div id="n"></div>');const x=$('#x');for(const ch of 'Boa investigação, agente.\n\nA Saltadora e a Rangente foram identificadas e seus registros foram atualizados.\n\nEntretanto, não se esqueça de que algumas entidades não precisam aparecer para continuar agindo.'){if(!x.isConnected)return;x.textContent+=ch;tone(700,.02,.02);await wait(45)}$('#n').innerHTML=btn('Próxima ocorrência','G.lives=3;n4()')+btn('Livro de anomalias','dossier(3)')+btn('Voltar ao menu','menu()')}
const cont2=cont;cont=()=>{const f={n3,call3,rep3,inv3,fim3}[G.stage];if(!f)return cont2();audio();if(G.lives<1)G.lives=3;f()};
const start1=start;start=()=>{if(!cfg.admin)return start1();audio();go('adm',`<h2>MODO ADMIN — ESCOLHA A FASE</h2>${[['1 — Disfarçadora'],['2 — Skinwalker'],['3 — Saltadora'],['4 — Arranjador e Skinwalkers'],['5 — Possessor']].map(([t],i)=>`<h2>Fase ${t}</h2><div class="row">${btn('Investigação (pula a conversa)',`fase(${i+1},1)`)}${btn('Desde o começo',`fase(${i+1},0)`)}</div>`).join('')}${btn('Voltar ao menu','menu()')}`)};
function fase(n,pula){audio();G={stage:'rel',lv:n,trust:100,sus:0,lives:3};save();[[rel,inv],[n2,inv2],[n3,inv3],[n4,inv4],[n5,inv5]][n-1][pula]()}
DOS[4]={t:'RANGENTE',k:'Anomalia acústica de estrutura',d:3,n:'MEDIANA',h:'Casas com madeira, portas e móveis antigos',f:'Produz rangidos à distância',p:'Registro visual: forma delgada entre as tábuas, curvada sobre um móvel.',x:'<p>Habita estruturas de madeira e faz pisos, portas e móveis rangerem em vários cômodos, escondendo a própria origem. Não move objetos de lugar.</p><h3>Como identificar</h3><p>Ancora-se em uma peça de madeira feita para se mover. Observe o que balança sem ninguém tocar, e onde o som chega mais forte.</p>'};
const art1=art;art=id=>{if(id!=4)return art1(id);c=$('#art').getContext('2d');sd=41;R(0,0,320,220,'#2a241e');for(let x=0;x<320;x+=34){wood(x,0,34,220,'#3b2a1d')}R(128,0,36,220,'#060504');glow(160,110,150,'#8c7a5a22');const S0='#080605';
L(146,180,150,80,20,28,S0);L(150,70,154,52,26,20,S0);for(const d of[-1,1]){const X=v=>150+d*v;L(X(8),86,X(52),62,9,6,S0);L(X(52),62,X(66),128,6,4,S0);for(let k=0;k<4;k++)L(X(66),128,X(54+k*8),156-k%2*6,3,1,S0);L(X(6),170,X(44),150,10,6,S0);L(X(44),150,X(36),210,6,3,S0)}
for(const x of[148,161]){glow(x,52,6,'#d8b878cc');R(x-2,51,4,2,'#f4e4bc')}for(let i=0;i<9;i++)L(150,90+i*9,138,94+i*9,2,1,'#6a604e');L(100,204,210,204,4,4,'#6a4a30');for(let i=0;i<5000;i++)R(rnd()*320,rnd()*220,1,1,rnd()<.6?'#0008':'#cfc8a822')};
let sway=0;
function cadeira(){const t=Date.now(),x=262,y=244;c.fillStyle='#0007';c.fillRect(x-20,y,40,3);c.save();c.translate(x,y);if(t<sway)c.rotate(Math.sin((sway-t)/190)*.07);
const W0='#6e4a2e',W1='#946a43',S1='#24170e';L(-20,-4,0,0,3,3,S1);L(0,0,20,-4,3,3,S1);for(const u of[-12,10]){L(u,-2,u,-22,3,3,W0)}L(-12,-22,-15,-48,4,3,W0);L(3,-22,0,-48,4,3,W0);for(let v=-46;v<-24;v+=6)L(-14,v,1,v,2,2,W1);L(-16,-49,2,-49,4,4,W1);R(-14,-24,30,5,W1);R(-14,-20,30,2,S1);L(-10,-35,14,-33,3,3,W0);L(14,-33,13,-22,2,2,W0);c.restore()}
function creak(v){if(!A)return;const n=A.currentTime,o=A.createOscillator(),q=A.createBiquadFilter(),g=A.createGain(),p=A.createStereoPanner?A.createStereoPanner():A.createGain();o.type='sawtooth';o.frequency.setValueAtTime(38+Math.random()*30,n);o.frequency.linearRampToValueAtTime(70+Math.random()*60,n+.6);o.frequency.linearRampToValueAtTime(30,n+1.2);q.type='bandpass';q.frequency.value=500+Math.random()*900;q.Q.value=4;g.gain.setValueAtTime(.001,n);for(let i=1;i<9;i++)g.gain.linearRampToValueAtTime(i%2?v:v*.2,n+i*.13);g.gain.linearRampToValueAtTime(.001,n+1.3);if(p.pan)p.pan.value=Math.random()*1.6-.8;o.connect(q);q.connect(g);g.connect(p);p.connect(M);o.start();o.stop(n+1.3)}
(function ranger(){setTimeout(()=>{if(scr=='inv3'&&!busy&&!(G.f3&&G.f3[1])){creak(k3==3?.9:.25+Math.random()*.25);if(Math.random()<.65)sway=Date.now()+1500}ranger()},4000+Math.random()*5000)})();
/* ===== NÍVEL 4 ===== */
let B4=null,cs=[0,1,2],tr=[null,null,null],k4=0,nx=0,sks=[null,null],skn=[0,0],intr={cam:0,p:0};
function sh(w,fl,t){R(0,0,480,200,w);many(40,()=>glow(rnd()*480,rnd()*190,6+rnd()*24,'#0d0a0844'));many(6,()=>crack(rnd()*480,rnd()*110));R(0,190,480,80,fl);
if(t==0)for(let y=196;y<270;y+=12){R(0,y,480,1,'#0008');for(let x=y*7%60;x<480;x+=70)R(x,y,1,12,'#0007')}
if(t==1)for(let y=190,i=0;y<270;y+=16,i++)for(let x=0;x<480;x+=24)if((x/24+i)%2)R(x,y,24,16,'#c8c4b433');
if(t==2)many(150,()=>box(rnd()*470,192+rnd()*72,8+rnd()*20,4+rnd()*7,'#4a4a44'));
if(t==3)many(1500,()=>R(rnd()*480,192+rnd()*76,1,2,'#c0a08022'));
R(0,0,480,12,'#111');R(0,186,480,5,'#14100d');P([[0,0],[30,18],[30,190],[0,250]],'#0008');P([[480,0],[450,18],[450,190],[480,250]],'#0008')}
const books=(x,y,w,n)=>{wood(x,y,w,n*30+6,'#35241a');for(let j=0;j<n;j++){R(x+5,y+5+j*30,w-10,24,'#100a07');for(let i=x+7;i<x+w-10;i+=5){const h=14+rnd()*9;R(i,y+29+j*30-h,4,h,['#5a302b','#2f4438','#384052','#6a5a3a'][rnd()*4|0]);R(i,y+33+j*30-h,4,1,GL)}}};
const table=(x,y,w,h=44,col)=>{wood(x,y,w,9,col);wood(x+6,y+9,7,h,col);wood(x+w-13,y+9,7,h,col)};
const chair=(x,y,col='#4a3222')=>{wood(x,y-34,6,62,col);wood(x+22,y,5,28,col);wood(x,y,28,7,col);R(x+1,y-30,4,20,'#0006')};
const bed=(x,y,w,col)=>{wood(x,y-40,12,90);cloth(x+10,y,w,38,col);cloth(x+14,y-10,40,16,'#aaa596');wood(x+w+8,y-6,10,56)};
const Z=[
['Sala antiga',()=>{sh('#413b2e','#2c2018',0);win(60,46,60,74);books(360,44,76,4);cloth(40,36,18,120,'#4b2f28');cloth(128,142,160,56,'#43492f');cloth(120,160,176,30,'#535a3a');table(180,214,100);lux(304,110,36,86);glow(322,128,16,'#d8c89066');art3(180,44,84,56);lamp(230,26)}],
['Cozinha moderna',()=>{sh('#6b7472','#3b4042',1);for(let x=36;x<310;x+=56){box(x,34,52,56,'#aab0ac');R(x+22,78,10,2,'#444');box(x,142,52,54,'#8d9592');R(x+20,150,12,2,'#333')}box(32,132,282,10,'#2b2f31');box(120,134,64,6,'#111');box(350,44,76,152,'#b4bab8');R(352,100,72,2,'#444');R(358,60,3,32,'#555');box(206,98,62,28,'#222a2c');box(150,212,200,12,'#c4c8c4');box(170,224,8,42,'#777');box(322,224,8,42,'#777')}],
['Corredor',()=>{sh('#5a5040','#30251b',0);for(let x=0;x<480;x+=16)R(x,0,6,190,'#2a251c55');P([[0,0],[180,60],[180,180],[0,270]],'#3f382c');P([[480,0],[300,60],[300,180],[480,270]],'#393327');R(180,60,120,120,'#2a261f');wood(215,86,50,94);R(255,134,4,4,GL);P([[0,270],[180,180],[300,180],[480,270]],'#2b1c18');for(const[x,y,w,h]of[[40,60,34,120],[108,76,22,92],[350,76,22,92],[406,60,34,120]]){wood(x,y,w,h,'#4a3a28');R(x+w-6,y+h/2,3,3,GL)}lamp(240,40)}],
['Quarto infantil',()=>{sh('#4d5a66','#4a3a30',3);for(let x=20;x<470;x+=44)for(let y=30;y<170;y+=44){R(x,y,3,9,'#c9c4a022');R(x-3,y+3,9,3,'#c9c4a022')}bed(46,166,130,'#6a4a52');for(let i=0;i<9;i++)box(250+(i%5)*24+(i/5|0)*12,226-(i/5|0)*18,18,18,['#7a4a40','#4a6258','#8a7a46'][i%3]);L(330,200,372,180,14,14,'#70503a');L(372,180,380,156,9,9,'#70503a');L(318,222,380,222,5,5,'#4a3222');wood(370,44,66,70);R(390,60,26,30,'#a9a48f');win(230,44,50,50)}],
['Biblioteca',()=>{sh('#2e241c','#2a1c12',0);books(32,22,100,5);books(140,22,90,5);books(350,22,100,5);win(266,48,52,100);L(330,30,300,196,3,3,'#8a7748');L(344,30,318,196,3,3,'#8a7748');for(let y=50;y<190;y+=22)L(328-(y-50)/6,y,342-(y-50)/6,y,2,2,gold);table(150,206,170,52,'#4a2a1a');box(196,198,40,8,'#a8a089');chair(96,230)}],
['Sala luxuosa',()=>{shell3('#2b2436');art3(178,36,120,72);for(const x of[38,414]){box(x,30,26,166,'#8f8a7c');box(x-6,26,38,10,'#a9a494')}cloth(140,148,190,44,'#3f2440');cloth(130,172,210,26,'#4e2e4e');many(14,i=>orn(148+i*13,160));lux(186,218,110,12);lamp(130,44);lamp(350,44)}],
['Banheiro antigo',()=>{sh('#66756c','#404844',1);for(let y=20;y<186;y+=14)for(let x=(y%28)/2;x<480;x+=16){R(x,y,15,13,rnd()<.1?'#252a2455':'#c8d4c814')}box(186,40,100,90,'#5a4632');R(194,48,84,74,'#2e3e44');many(12,i=>R(200+i*6,108-i*5,8,2,'#cde2'));box(196,136,80,16,'#b0b2a4');box(224,152,24,44,'#909488');box(40,196,150,46,'#aeb0a4');box(34,188,162,12,'#c4c6b8');box(360,150,42,34,'#a2a698');box(352,184,56,14,'#bec2b2');box(366,198,30,34,'#90948a');cloth(318,70,28,60,'#70483e')}],
['Quarto minimalista',()=>{sh('#8a887f','#55504a',3);box(60,190,220,34,'#6e6c66');box(56,168,70,24,'#a8a69c');box(120,180,164,20,'#4c5054');box(344,28,4,162,'#333');box(330,48,110,142,'#232a30');R(384,48,3,142,'#777');box(300,206,30,30,'#3a3a38');L(100,0,100,70,1,1,'#222');box(86,70,28,12,'#2a2a2a');glow(100,92,50,'#e8e0c022');box(180,64,70,46,'#4a4a46')}],
['Sala de jantar',()=>{sh('#4a2a2a','#2e2018',0);for(let x=8;x<480;x+=40)R(x,12,2,178,'#c2ae7722');art3(54,44,66,52);lux(352,110,90,86);many(4,i=>box(362+i*20,100,14,10,'#b8b4a4'));chair(100,184,'#5a3a24');chair(166,166,'#222');chair(252,166,'#6a5a44');table(120,190,240,60,'#4a2416');many(5,i=>{box(140+i*46,184,26,6,'#bab5a2');R(152+i*46,174,2,10,'#9ab')});chair(356,196,'#3a4038');lamp(240,38)}],
['Escritório',()=>{sh('#46504a','#33302a',1);win(40,36,90,70);for(let y=40;y<104;y+=7)R(40,y,90,2,'#777a');for(let x=360;x<440;x+=40){box(x,76,38,120,'#5c625e');for(let y=84;y<190;y+=28){R(x+4,y,30,22,'#4a504c');R(x+14,y+6,10,3,'#999')}}table(100,160,200,70,'#4a3a2a');box(126,118,56,42,'#8a877a');R(132,124,44,28,'#1c2e24');many(5,i=>R(136,128+i*5,20+rnd()*16,1,'#6a9a6a'));box(196,150,40,9,'#6a675c');many(18,()=>box(230+rnd()*60,150+rnd()*8,16,2,'#c0bba6'));many(10,()=>box(60+rnd()*340,236+rnd()*26,16,9,'#aaa590'));chair(318,214,'#222')}]];
const bear=(x,y)=>{L(x,y-4,x,y-12,13,11,'#7a5638');for(const d of[-1,1]){R(x+d*6-2,y-24,5,5,'#6a482e');R(x+d*7-2,y-3,5,4,'#6a482e')}L(x,y-18,x,y-18,11,11,'#86603e');R(x-3,y-19,2,2,'#111');R(x+2,y-19,2,2,'#111');R(x-1,y-16,3,2,'#c0a080')};
const duck=(x,y)=>{L(x-4,y-5,x+4,y-5,10,8,'#b8a045');L(x+4,y-13,x+4,y-13,8,8,'#c4ac4c');R(x+8,y-13,5,3,'#a8602c');R(x+4,y-15,2,2,'#111')};
const toaster=(x,y)=>{box(x-10,y-14,20,14,'#b0b4b0');R(x-7,y-16,5,3,'#222');R(x+2,y-16,5,3,'#222');R(x+10,y-9,3,3,'#222')};
const pc=(x,y)=>{box(x-10,y-20,21,17,'#99968a');R(x-7,y-17,15,11,'#1c2e24');R(x-5,y-14,9,1,'#6a9a6a');box(x-7,y-3,15,4,'#7a776c')};
/* objetos estranhos que cada cenário aceita como intrusos */
const IN=[[duck,pc,toaster],[TP[3],bear,TP[1]],[duck,toaster,pc],[TP[3],pc,TP[5]],[duck,toaster,bear],[toaster,duck,pc],[pc,TP[2],bear],[TP[3],TP[1],TP[5]],[duck,pc,bear],[duck,bear,TP[1]]];
const SP=[[322,110],[96,132],[325,180],[210,166],[118,224],[240,218],[300,188],[215,64],[410,110],[330,196]];
const NAT=[[[TP[4],200,214],[TP[0],400,44]],[[TP[5],70,132],[toaster,285,132]],[[TP[2],120,240],[TP[0],370,240]],[[bear,90,166],[TP[7],400,190]],[[TP[4],170,206],[TP[6],290,206]],[[TP[1],200,218],[TP[5],270,218]],[[duck,120,188],[TP[0],262,136]],[[TP[0],200,64],[TP[4],240,190]],[[TP[3],240,190],[TP[5],397,110]],[[pc,262,160],[TP[4],120,160]]];
const rnd5=a=>a[Math.random()*a.length|0];
function build4(){if(B4)return;B4=Z.map((z,i)=>{const v=document.createElement('canvas');v.width=960;v.height=540;c=v.getContext('2d');c.scale(2,2);sd=71+i*557;z[1]();NAT[i].forEach(([f,x,y])=>f(x,y));
many(14000,()=>R(rnd()*480,rnd()*270,.5,.5,rnd()<.6?'#0005':'#d0d0c018'));const g=c.createRadialGradient(240,130,90,240,140,320);g.addColorStop(0,'#0000');g.addColorStop(1,'#000d');c.fillStyle=g;c.fillRect(0,0,480,270);return v})}
function mudar(){const cam4=Math.random()*3|0;let z;do z=Math.random()*10|0;while(cs.includes(z));tr[cam4]={t:Date.now(),old:cs[cam4]};cs[cam4]=z;intr={cam:cam4,p:rnd5(IN[z])};noise(1.1,cam4==k4?.6:.25,2800);tone(1700,.15,.03)}
const SK=[[350,120],[96,130],[440,118],[250,190],[90,188],[380,192],[36,96],[446,60]];

function n4(){G.stage='n4';G.lv=4;G.f4=[0,0,0];save();tone(220,1,.15,'sawtooth');many(3,i=>setTimeout(()=>tone(660,.4,.12),i*600));go('n4',`<div class="doc alerta"><h2>⚠ ALERTA DE CONTENÇÃO — CLASSIFICAÇÃO CONTINENTAL ⚠</h2><p>Agente, a ocorrência que você está prestes a investigar apresenta um nível de risco continental.</p><p>Os registros indicam a presença de mais de uma manifestação anômala dentro da residência.</p><p>Uma das entidades identificadas possui a capacidade de modificar completamente a estrutura interna de uma construção, alterando cômodos, arquitetura, decoração e disposição dos ambientes.</p><p>Outra manifestação ainda não foi completamente compreendida.</p><p><b>Você NÃO PODE cometer erros nesta operação.</b></p><p>Não confie na aparência dos ambientes. Não confie naquilo que parece familiar. A residência pode mudar enquanto você estiver observando.</p><p>A identificação incorreta das entidades poderá resultar em consequências extremamente graves.</p><h2>NÍVEL DE RISCO: CONTINENTAL</h2>INICIANDO COMUNICAÇÃO COM O PROPRIETÁRIO…</div>${btn('Atender','call4()')}`)}
const E4=[
['Os cômodos estão mudando. Ontem entrei no meu quarto e era uma cozinha. Uma cozinha que eu nunca vi.',[['“Desde quando o senhor percebe essas diferenças?”',0,'Há uns quatro dias. Ou mais… já não sei.'],['“Cansaço pode confundir a memória de qualquer um.”',10,'Eu sei onde eu durmo, amigo.'],['“O senhor consegue lembrar como a casa era antes?”',40,'Não… meu Deus, não consigo. Como o senhor sabia?']]],
['E aparecem coisas. Um pato de borracha na biblioteca, um computador onde nunca teve um. Nada combina.',[['“Anote o que achar fora do lugar, sem tocar em nada.”',0,'Certo. Vou anotar.'],['“Na correria, a gente larga objetos em qualquer canto.”',10,'Objetos que nunca foram meus?'],['“Esses objetos podem não ser objetos.”',40,'Como é que é?!']]],
['Tem mais alguém aqui. Vi uma coisa parada no fim do corredor. Não sei se era gente… ou bicho.',[['“Uma sombra pode enganar. A equipe vai checar a casa.”',10,'Sombra não vira a cabeça.'],['“Fique num cômodo só e mantenha a linha aberta.”',0,'Estou tentando. O cômodo é que não fica.'],['“Não olhe nos olhos dele. São verdes, não são?”',50,'São… O senhor já viu isso antes!']]],
['A casa está mudando mais rápido. E aquela coisa continua aparecendo… cada vez mais perto.',[['“Permaneça na linha. Já estamos monitorando as câmeras.”',0,'Que câmeras? Eu nunca instalei câmera nenhuma…'],['“Calma. Vai ficar tudo bem, falta pouco.”',10,'O senhor não está aqui pra saber.'],['“Se uma porta que não existia aparecer, não entre.”',40,'Ela já apareceu. E tem alguém batendo do lado de dentro.']]]];
async function call4(){G={...G,stage:'call4',lv:4,trust:100,sus:0};save();await go('call4','<div class="topo"><canvas id="w" width="480" height="110"></canvas><p id="t"></p></div><div id="log"></div><div id="op"></div>');trustUI();await wait(900);await say('HOMEM','Olá? É da polícia? Eu preciso de ajuda. Tem alguma coisa muito errada acontecendo na minha casa.');step4(0)}
async function step4(n){if(scr!='call4')return;await say('HOMEM',E4[n][0]);const o=$('#op');if(!o)return;o.innerHTML='';E4[n][1].forEach(([t,d,r])=>{const b=document.createElement('button');b.className='b';b.textContent=t;b.onclick=async()=>{o.innerHTML='';G.trust=Math.max(0,G.trust-d);if(d)G.sus++;trustUI();await say('VOCÊ',t,1);await say('HOMEM',r);if(scr!='call4')return;if(G.sus>=2||!G.trust)return dead('O proprietário desconfiou de você. Identidade comprometida.','call4()');if(n<3)step4(n+1);else{await say('HOMEM','Espera… tem alguém falando aí com o senhor. Com a minha voz.');creak(.6);$('#op').innerHTML=btn('A ligação caiu','rep4()')}};o.append(b)})}
DOS[5]={t:'O ARRANJADOR',k:'Alteração e reorganização espacial',d:5,n:'CONTINENTAL',h:'Interiores de residências',f:'Substitui cômodos inteiros',p:'Registro visual: três ambientes ocupando o mesmo espaço.',x:'<p>Entidade única, sem forma física própria. Manifesta-se pela residência: troca arquitetura, paredes, pisos, portas e objetos.</p><h3>Sinais de manifestação</h3><p>Interferência de sinal seguida de um cômodo diferente, em intervalos de 5 a 10 segundos.</p><h3>Método de identificação</h3><p>Procure um objeto comum, mas incompatível com o ambiente atual, e aponte-o.</p>'};
const art4=art;art=id=>{if(id<5)return art4(id);c=$('#art').getContext('2d');sd=60+id;R(0,0,320,220,'#24251f');grain(0,0,320,220,3500);if(id==5){[[0,'#4a3a28'],[107,'#6b7472'],[214,'#3b2c46']].forEach(([x,f])=>R(x,0,106,220,f));books(12,60,70,3);box(126,90,60,110,'#aab0ac');art3(232,60,70,60);for(let i=0;i<30;i++){const y=rnd()*220,h=2+rnd()*9;c.drawImage(c.canvas,0,y,320,h,rnd()*50-25,y,320,h)}for(let a=0;a<30;a+=.2)L(160+Math.cos(a)*a*3,110+Math.sin(a)*a*2,160+Math.cos(a+.2)*(a+.2)*3,110+Math.sin(a+.2)*(a+.2)*2,3,3,'#050505')}
for(let i=0;i<4000;i++)R(rnd()*320,rnd()*220,1,1,rnd()<.6?'#0008':'#cfc8a822')};
function rep4(){G.stage='rep4';save();go('rep4',`<div class="doc alerta"><h2>ARQUIVO 005 LIBERADO · ARQUIVO 002 ATUALIZADO</h2>Três entidades. Três vidas.</div>${btn('Arquivo 005 — O Arranjador','dossier(5)')}${btn('Arquivo 002 — Skinwalker','dossier(2)')}${btn('Iniciar investigação','inv4()')}`)}
async function inv4(){G.stage='inv4';G.lv=4;G.f4=G.f4||[0,0,0];save();build4();busy=ent=off=false;cam=9;k4=0;cs=[0,1,2];tr=[null,null,null];intr={cam:0,p:IN[0][0]};sks=[null,null];nx=Date.now()+10000;skn=[Date.now()+7000,Date.now()+13000];await go('inv4',`<div class="row"><span id="l" style="flex:1"></span><button style="width:auto" onclick="dossier(5)">📕 Arquivo</button></div><small>Missão 004 · RISCO CONTINENTAL · Sinal ▂▄_</small><canvas id="v4" width="960" height="540"></canvas><div class="row">${[0,1,2].map(i=>`<button class="c" onclick="swap4(${i})">CAM 0${i+1}</button>`).join('')}</div><p id="st"></p>`);hud4();$('#v4').onclick=hit4}
function hud4(){$('#l').textContent='Vidas '+'♥'.repeat(G.lives)+'♡'.repeat(3-G.lives);document.querySelectorAll('.c').forEach((b,i)=>b.classList.toggle('on',i==k4))}
async function swap4(i){if(busy||i==k4)return;off=true;stat=Date.now()+300;noise(.35,.35,3000);await wait(180);k4=i;off=false;hud4()}
setInterval(()=>{const v=$('#v4');if(!v||!B4)return;const t=Date.now(),open=$('#m').style.display=='block';if(!busy&&!open){if(t>nx){nx=t+(Math.random()<.25?5000:10000);if(!G.f4[0])mudar()}for(const i of[0,1])if(t>skn[i]){skn[i]=t+11000+Math.random()*5000;if(!G.f4[i+1]){const o=sks[1-i],usada=o&&t<o.end+1200?o.cam:-1;let q;do q=Math.random()*3|0;while(q==usada);const[x,y]=rnd5(SK);sks[i]={cam:q,h:Math.random()<.4,x,y,corner:Math.random()*4|0,t,end:t+5000};tone(48,1.4,.2,'sawtooth');noise(.3,.2,200)}}}
c=v.getContext('2d');c.setTransform(1,0,0,1,0,0);if(off){c.fillStyle='#000';c.fillRect(0,0,960,540);return}const T=tr[k4],a=T?t-T.t:9999;c.drawImage(B4[a<450?T.old:cs[k4]],0,0);if(a<450)for(let i=0;i<22;i++){const y=Math.random()*520;c.drawImage(v,0,y,960,18,Math.random()*140-70,y,960,18)}c.setTransform(2,0,0,2,0,0);
if(a>=450&&a<700)R(0,0,480,270,'#000');else{if(intr.cam==k4&&!G.f4[0]&&a>=1100){const[x,y]=SP[cs[k4]];R(x-9,y,18,2,'#0008');intr.p(x,y)}for(const e of sks)if(e&&e.cam==k4&&t<e.end)(e.h?hand:eyes)(e,t-e.t)}
if(a>=700&&a<1100)stat=Math.max(stat,T.t+1100);fx();c.font='11px monospace';c.fillStyle='#d8b8b0';c.fillText('CAM 0'+(k4+1)+'  '+Z[cs[k4]][0].toUpperCase(),10,28);c.setTransform(1,0,0,1,0,0)},90);
(function r4(){setTimeout(()=>{if(scr=='inv4'&&!busy){const q=Math.random();if(q<.4)creak(.2);else if(q<.7)noise(.08,.3,1500);else tone(70+q*40,2,.04,'triangle')}r4()},3500+Math.random()*4000)})();
async function hit4(e){if(busy)return;const r=e.target.getBoundingClientRect(),x=(e.clientX-r.left)/r.width*480,y=(e.clientY-r.top)/r.height*270,near=(a,b)=>Math.abs(x-a)<15&&y>b-30&&y<b+5,z=cs[k4];
const q=!G.f4[0]&&intr.cam==k4&&near(...SP[z]),k=q?-1:sks.findIndex((e,i)=>e&&!G.f4[i+1]&&e.cam==k4&&Date.now()<e.end+1200&&(e.h?(e.corner&1?480-x:x)<135&&(e.corner&2?270-y:y)<110:Math.hypot(x-e.x,y-e.y)<28)),b=k>=0;if(!b&&!q&&!NAT[z].some(([f,u,w])=>near(u,w)))return;
busy=true;const st=$('#st');st.textContent='ANALISANDO…';await wait(1600);if(!st.isConnected)return;
if(!b&&!q){G.lives--;save();hud4();tone(90,.6,.2,'sawtooth');st.textContent='Identificação incorreta.';if(!G.lives)return dead('Três identificações incorretas.','retry4()');busy=false;return}
st.textContent='';stat=Date.now()+1500;noise(1.5,.7,2000);if(b){scream();sks[k]=null}else horror();S.classList.add('shake');await wait(1500);S.classList.remove('shake');off=true;mute(1);await wait(2200);mute(0);G.f4[b?k+1:0]=1;save();const resta=3-G.f4.filter(Boolean).length;if(!resta){G.stage='fim4';save();return fim4()}off=false;st.textContent=(b?`Skinwalker ${k+1} identificado. Arquivo 002`:'Arranjador identificado. Arquivo 005')+` atualizado. Entidades ativas: ${resta}.`;busy=false}
function retry4(){G.lives=3;G.f4=[0,0,0];inv4()}
function fim4(){busy=false;go('fim4',`<div class="b"><b>CHEFE — AEA</b>Contenção concluída, agente. As três entidades foram registradas.<br><br>Só uma coisa: os nossos arquivos não mostram nenhuma casa naquele endereço.</div>${btn('Próxima ocorrência','G.lives=3;n5()')}${btn('Livro de anomalias','dossier(2)')}${btn('Voltar ao menu','menu()')}`)}
const cont3=cont;cont=()=>{const f={n4,call4,rep4,inv4,fim4}[G.stage];if(!f)return cont3();audio();if(G.lives<1)G.lives=3;f()};
/* ===== NÍVEL 5 — POSSESSOR ===== */
let B5=null,A5=[],k5=0,q5=0,sv5=0,fm5=0;
const DIA=90000,NC=['Quarto','Cozinha','Sala','Galinheiro','Chiqueiro','Estábulo','Ovelhas','Pátio'];
// espécie: corpo, altura, perna, cabeça, cor, detalhe
const SPC=[[14,10,5,6,'#a9a190','#8c3a30'],[30,17,7,12,'#a97f76','#7d5a54'],[44,24,17,14,'#b8b2a4','#2b2522'],[30,19,11,10,'#bcb7a6','#35302b'],[27,14,14,10,'#8d8272','#d0c8b4'],[26,12,12,10,'#7a5a3a','#3c2b1c'],[18,8,6,9,'#4a474a','#9a9488'],[16,10,4,7,'#c4c0ae','#b07a30'],[42,21,23,13,'#5a3d2a','#1c130d']];
const POP=[[5,6,6],[6,6,5],[5,6,5,6],[0,0,0,0,0,0,0,0,0,0,0],[1,1,1,1,1,1,1,1,1],[2,2,2,2,2,2,2],[3,3,3,3,3,3,3,3,3],[4,4,4,4,5,7,7,8,8,7]];
const pk5=a=>a[Math.random()*a.length|0],ACT=['anda','come','come','para','deita','olha','afasta'];
function lay5(k){const l=A5.filter(a=>a.cam==k&&!a.m),low=k<3?200:158;l.forEach((a,i)=>{a.x=36+(i+Math.random()*.8)*408/l.length;a.y=low+Math.random()*(260-low);a.d=Math.random()<.5?1:-1;a.act=pk5(ACT.concat('grupo','grupo',a.s==1?['mexe','mexe']:a.s==2?['bebe','bebe']:[]));a.f=Math.random()*9000;if(a.act=='afasta'){a.x=Math.random()<.5?26:454;a.d=a.x<200?-1:1}const q=l[i-1];if(a.act=='grupo'&&q&&q.s==a.s){a.x=Math.min(456,q.x+28);a.y=Math.min(262,q.y+4);a.d=-1;q.d=1}})}
/* ===== SPRITES DA FAZENDA ===== */
const PAL=[['#d8d0bc','#a8673a','#4a4650'],['#c08e86','#a87a70','#8a6a66'],['#d0ccc0','#b8ac98','#8a5a3c'],['#cfc9b6','#b4ae9e','#dcd6c8'],['#a0907a','#6e6a66','#c4bca8'],['#8a6238','#4a3a30','#a88850'],['#57545a','#a06a34','#807a72'],['#d8d4c0','#9a8a68','#e4e0d4'],['#6a442c','#3a2a24','#8a6038']];
const hh=(x,y)=>{const n=Math.sin(x*127.1+y*311.7)*43758.5453;return n-Math.floor(n)},hex=s=>[1,3,5].map(i=>parseInt(s.slice(i,i+2),16));
function sprite(s,v,o){const[w,h,l0,hd]=SPC[s].map((n,i)=>i<4?n*2:n),D=SPC[s][5],C=PAL[s][v],bird=s==0||s==7,l=o.lie?3:l0;
const gw=Math.ceil(w*1.7+hd*4),gh=Math.ceil(h+l0+hd*3.2),px=Array(gw*gh).fill(null),cx=Math.round(gw*.44),gy=gh-3;
const ell=(x,y,rx,ry,col,tx,dim=1)=>{const base=hex(col);for(let j=Math.max(0,y-ry|0);j<=Math.min(gh-1,y+ry+1);j++)for(let i=Math.max(0,x-rx|0);i<=Math.min(gw-1,x+rx+1);i++){const dx=(i-x)/rx,dy=(j-y)/ry;if(dx*dx+dy*dy>1)continue;
let k=1.02-dy*.38-dx*.1-(dx*dx+dy*dy)*.18+((i&1)^(j&1)?.07:-.04);k=Math.round(k*6)/6*dim*(.93+hh(i,j)*.14);const t=tx&&tx(i,j);px[j*gw+i]=(t?hex(t):base).map(c=>Math.min(255,c*k|0))}};
const limb=(x0,y0,x1,y1,r0,r1,col,dim)=>{const n=Math.ceil(Math.hypot(x1-x0,y1-y0))+1;for(let i=0;i<=n;i++){const t=i/n,r=r0+(r1-r0)*t;ell(x0+(x1-x0)*t,y0+(y1-y0)*t,r,r,col,0,dim)}};
const dot=(x,y,col,a=1,b=1)=>{for(let j=0;j<b;j++)for(let i=0;i<a;i++){const p=(Math.round(y)+j)*gw+Math.round(x)+i;if(p>=0&&p<px.length)px[p]=hex(col)}};
const tex=[(i,j)=>(i+(j/3&1)*2)%5<2&&j%3==0?'#6a5a50':0,(i,j)=>j>gy-l-h*.3&&hh(i>>2,j>>2)>.5?'#4e3628':hh(i,j)>.93?'#d8aca0':0,(i,j)=>Math.sin(i*.19+v*2)+Math.sin(j*.27+v)+Math.sin((i+j)*.11)>.8?D:0,(i,j)=>hh(i>>1,j>>1)>.72?'#8e897a':0,(i,j)=>Math.sin(i*.13+v)*Math.sin(j*.2)>.45?D:hh(i,j>>2)>.85?'#5a5046':0,(i,j)=>j<gy-l-h*.62?D:hh(i>>1,j)>.88?'#b08a58':0,(i,j)=>(i+(j>>2))%8<3&&j<gy-l-h*.3?'#2c2a30':0,(i,j)=>hh(i>>1,j>>1)>.85?'#aaa690':0,(i,j)=>hh(i>>2,j)>.9?'#94663e':0][s];
const by=o.dead?gy-h*.32:gy-l-h/2,bh=o.dead?h*.34:h/2;
const legs=(far)=>{(bird?[far?-.08:.14]:far?[-.27,.2]:[-.38,.32]).forEach((f,n)=>{const x=cx+w*f,st=o.leg?((n+(far?1:0)+o.leg)%2?3:-3):0,r=bird?1.3:Math.max(2,w*.055),col=bird?'#b08830':far||s==3?D:C,dim=far?.6:1;
if(o.dead){limb(x,by+bh*(far?0:.5),x+l0*.9+n*3,gy-(far?5:1),r*1.3,r*.8,col,dim);dot(x+l0*.9+n*3,gy-(far?6:2),'#1c1410',3,3);return}
if(o.lie){ell(x+4,gy-2,r*2.2,r,col,0,dim);return}limb(x,by+h*.25,x+st*.4,by+h*.25+l*.55,r*1.5,r,col,dim);limb(x+st*.4,by+h*.25+l*.55,x+st,gy-2,r,r*.8,col,dim);
if(bird){dot(x+st-1,gy-1,col,6,1)}else dot(x+st-r,gy-2,'#1c1410',r*2+1|0,3)})};
legs(1);
const tx=cx-w*.48,ty=by-h*.2;
if(bird)for(let k=0;k<4;k++)limb(tx+4,by,tx-hd*(.5+k*.12),o.dead?by+k*2:by-h*.6+k*4,3,1,s==0&&k%2?'#3a3438':C);
else if(s==8||s==6)limb(tx+2,ty,tx-8,o.dead?gy-2:s==6?by-h*1.1:gy-l*.4,s==8?5:2.5,s==8?2:1.5,s==8?D:C);
else if(s==1)for(let a=0;a<9;a+=.5)dot(tx-3-Math.cos(a)*3-a*.4,ty+Math.sin(a)*3,'#b08078',2,2);
else limb(tx+2,ty,tx-6,o.dead?gy-3:ty+(s==3?5:-6),3,1.5,C);
ell(cx,by,w*.46,bh,C,tex);ell(cx-w*.24,by-bh*.08,w*.27,bh*.98,C,tex);ell(cx+w*.25,by+bh*.04,w*.25,bh*(bird?1.05:.96),C,tex);
if(s==3)for(let i=0;i<34;i++){const a=i*2.4,r=Math.sqrt(i/34);ell(cx+Math.cos(a)*r*w*.44,by+Math.sin(a)*r*bh*.9,6,5.5,C,tex)}
if(bird){ell(cx-w*.08,by,w*.3,bh*.6,C,(i,j)=>(j+(i>>2))%4==0?'#5a4c48':0,.88)}
if(s==2)ell(cx-w*.1,by+bh*.85,9,5,'#c08a86');
legs(0);
const front=o.f=='f',q=o.f=='q',d=o.d||0;
let X=cx+w*.5+hd*(front?.05:q?.2:.38),Y=by-h*.55+d*(gy-hd*.55-by+h*.55);
if(o.lie)Y=by-h*.4;if(o.dead){X=cx+w*.55+hd*.3;Y=gy-hd*.42}
limb(cx+w*.3,by-bh*.2,X-hd*.2,Y+hd*.1,Math.min(bh*.62,hd*.55),hd*.3,s==3?D:C);
if(s==8)limb(cx+w*.28,by-bh*.9,X-hd*.3,Y-hd*.45,5,3,D);
const HC=s==3?D:C,side=[front||q?-1:0,front||q?1:0];
const ear=(ex,dir)=>{if(bird)return;if(s==5)limb(ex,Y-hd*.3,ex+dir*4,Y+hd*.25,3.5,2.5,D);else{const up=s==6||s==8||s==1;limb(ex,Y-hd*.3,ex+dir*(up?3:hd*.45),Y-hd*(up?.8:.35),Math.max(2,hd*.14),1,HC);dot(ex+dir*2,Y-hd*(up?.55:.35),'#b07a72',2,2)}
if(s==2||s==4)limb(ex+dir*2,Y-hd*.4,ex+dir*(s==4?7:9),Y-hd*(s==4?1.15:.75),2.2,.8,'#d8ceac')};
if(front){ear(X-hd*.4,-1);ear(X+hd*.4,1)}else ear(X-hd*.22,q?-1:-.6);
ell(X,Y,hd*(front?.55:.52),hd*(front?.56:.47),HC,s==2||s==4?tex:0);
if(q&&!bird)ear(X+hd*.34,1);
if(s==0){ell(X-1,Y-hd*.52,3,3,'#a8302c');ell(X+3,Y-hd*.48,2.5,2.5,'#a8302c')}
const mx=front?X:X+hd*(q?.24:.48),my=Y+hd*(front?.3:.18);
if(bird){limb(mx,my-2,front?X:mx+(s?8:5),front?my+3:my,2.6,1,s?'#c88830':'#d0a038');if(!s)ell(mx-1,my+5,2,3,'#a8302c')}
else{const M=s==1?'#c4928a':s==2?'#b89088':s==3?'#35302b':s==8?'#3a2a22':s==5||s==6?'#c0ac90':'#b8ac98';ell(mx,my,hd*(s==6?.2:.3),hd*(s==6?.16:.24),M);
if(s==5||s==6)dot(mx-1,my-3,'#1c1010',3,2);else{dot(mx-3,my,'#2a1414',2,2);dot(mx+2,my,'#2a1414',2,2)}
if(s==4)limb(mx-3,my+4,mx-4,my+hd*.55,2.5,.8,'#d8d0bc')}
const eye=(ex,ey)=>{if(o.dead){for(let i=-2;i<3;i++){dot(ex+i,ey+i,'#140a0a');dot(ex+i,ey-i,'#140a0a')}return}if(o.shut){dot(ex-2,ey,'#181010',5,1);return}
if(front||q){dot(ex-2,ey-2,'#e8e0b8',5,4);dot(ex-1,ey-2,'#0c0808',s==4?4:3,s==4?2:4);dot(ex-1,ey-2,'#fff')}else{dot(ex-1,ey-1,'#140c0c',3,3);dot(ex-1,ey-1,'#f0ead0')}};
const eo=Math.max(3,hd*.24);if(front){eye(X-eo,Y-hd*.1);eye(X+eo,Y-hd*.1)}else if(q){eye(X-hd*.12,Y-hd*.12);eye(X+hd*.3,Y-hd*.1)}else eye(X+hd*.12,Y-hd*.12);
if(o.dead){for(let i=0;i<26;i++){const x=cx+w*.08+(hh(i,v)-.5)*w*.22,y=by+(hh(v,i)-.5)*bh*.6;dot(x,y,i%3?'#5e0c10':'#3a0608',2,i%4?1:2)}}
const out=px.slice();for(let j=1;j<gh-1;j++)for(let i=1;i<gw-1;i++){const p=j*gw+i;if(!px[p]){if(px[p-1]||px[p+1]||px[p-gw]||px[p+gw])out[p]=[16,11,10]}else if(!px[p-gw])out[p]=px[p].map((c,k)=>Math.min(255,c*1.18+(k==2?20:6)|0))}
return{w:gw,h:gh,cx,gy,px:out}}
const SPR={};
function img(s,v,o){const k=[s,v,o.f,o.d,o.leg,o.lie,o.dead,o.shut].join();if(SPR[k])return SPR[k];const p=sprite(s,v,o),e=document.createElement('canvas');e.width=p.w;e.height=p.h;const g=e.getContext('2d'),m=g.createImageData(p.w,p.h);p.px.forEach((q,i)=>q&&m.data.set([...q,255],i*4));g.putImageData(m,0,0);return SPR[k]={e,w:p.w,h:p.h,cx:p.cx,gy:p.gy}}
let FE=null,feCool=0,staring=false,beat=0;
function pool(x,y,r){for(let j=-r*.3|0;j<=r*.3;j++)for(let i=-r|0;i<=r;i++){const k=(i/r)**2+(j/(r*.3))**2+hh(i>>1,j>>1)*.35;if(k<1)R(x+i,y+j,1,1,k<.45?'#2c0306':'#510a0e')}R(x-r*.4,y-r*.1,4,1,'#a8484c')}
function beast(a,t){const s=(.62+(a.y-140)/240)*1.15,v=a.id%3,m=a.m,T=t+a.f,poss=!m&&a.id==G.p5.cur,o={f:'s',d:0,leg:0};
let dy=0,rot=0;
if(m){const age=t-(a.dt||0),g=Math.min(1,.25+age/5000);pool(a.x+a.d*SPC[a.s][0]*s*.5,a.y+1,(7+SPC[a.s][0]*.35)*g);
if(age<700){rot=age/700*1.4;dy=rot*4}else o.dead=1}
else{const win=T/6000|0,ph=T%6000/6000,z=hh(win,a.id)*100;
let mode=poss?['turn','turn','still','jerk',''][(win+a.id)%5]:z<6?'peek':z<10?'turn':z<14?'still':z<16?'jerk':'';
if(a.act=='olha'&&!mode)mode='turn';
if(mode=='turn'){const end=poss?.92:.6;o.f=ph<.15||ph>end+.06?'s':ph<.3||ph>end?'q':'f'}
else if(mode=='peek'&&ph<.3)o.f='f';
if(o.f=='f'&&!poss&&T%1300<200)o.shut=1;
if(a.act=='deita')o.lie=1;
if(['come','bebe','mexe'].includes(a.act)&&o.f=='s')o.d=T%900<450?1:.82;
if(a.act=='anda'&&T%9000<5500&&o.f=='s')o.leg=1+(T/220&1);
if(mode!='still'&&!o.leg)dy=Math.sin(T/600)>.3?-1:0;
if(mode=='jerk'&&T%1600<260){dy=-3;rot=-.09}
if(FE&&FE.id==a.id){const e=FE.n?t-FE.n:0;dy=0;rot=0;Object.assign(o,{lie:0,leg:0,shut:0,f:'s',d:T%500<250?1:.86});
if(FE.n){o.d=e<700?1:e<1100?.75:e<1500?.5:e<1900?.25:0;o.f=e<2500?'s':e<3200?'q':'f';if(!poss&&e>4200&&e%1300<200)o.shut=1;if(e>7500)FE=null}else if(t-FE.t0>5000){FE.n=t;tone(55,2.2,.16,'sawtooth')}}}
if(o.f=='f'&&!m)staring=true;
const p=img(a.s,v,o),k=s/2;
for(let i=-14;i<=14;i+=2)R(a.x+i*SPC[a.s][0]*s/26,a.y-1,SPC[a.s][0]*s/13,3-Math.abs(i)/7,'#0004');
c.save();c.translate(a.x,a.y+dy*s);c.scale(a.d*k,k);c.rotate(rot);c.imageSmoothingEnabled=false;c.drawImage(p.e,-p.cx,-p.gy);c.restore();
a.box=[a.x-SPC[a.s][0]*s*.65,a.y-(SPC[a.s][1]+(m?0:SPC[a.s][2]+SPC[a.s][3]))*s,a.x+SPC[a.s][0]*s*.65+SPC[a.s][3]*s,a.y+8]}
function clima(t,k){R(0,0,480,270,'rgba(8,14,34,.2)');
if(k<3){glow(k==2?120:130,k==2?40:110,120,`rgba(230,160,70,${.1+(t%5300<150?0:.05)+Math.sin(t/130)*.012})`)}
else for(let i=0;i<5;i++){const x=(t/90+i*130)%680-100,y=150+i*24;glow(x,y,70,'#9aaec014')}
for(let i=0;i<22;i++)R((i*97+t/(k<3?220:70))%480,40+(i*53+Math.sin(t/800+i)*14)%220,1,1,k<3?'#d8c8a055':(t/400+i|0)%5?'#b8c8d855':'#e0e890');
if(staring){const g=c.createRadialGradient(240,150,80,240,150,290);g.addColorStop(0,'#0000');g.addColorStop(1,'#1a0005bb');c.fillStyle=g;c.fillRect(0,0,480,270);if(t>beat){beat=t+1400;tone(52,.18,.12,'sine');setTimeout(()=>tone(46,.22,.09,'sine'),240)}}}
function comer(){const now=Date.now();FE=null;if(now<feCool||Math.random()>.55)return;const l=A5.filter(a=>a.cam==k5),m=pk5(l.filter(a=>a.m));if(!m)return;const live=l.filter(a=>!a.m),p=live.find(a=>a.id==G.p5.cur),a=p&&Math.random()<.5?p:pk5(live);if(!a)return;
const sz=n=>(.62+(n.y-140)/240)*1.15,bx=m.x+m.d*SPC[m.s][0]*sz(m)*.5,off=(SPC[a.s][0]*.5+SPC[a.s][3]*.5)*sz(a);let d=bx+off<460?-1:1;a.y=Math.min(262,m.y+5);a.x=bx-d*off;a.d=d;FE={id:a.id,t0:now,n:0};feCool=now+35000}

const tree=(x,y,r)=>{L(x,y,x,y-r*1.6,9,5,'#2a1f16');many(26,()=>glow(x+rnd()*r*2-r,y-r*1.8+rnd()*r-r/2,8+rnd()*10,'#16261aee'))};
const fence=(y,h)=>{for(let x=4;x<480;x+=42)wood(x,y,7,h,'#5a4330');for(const d of[5,h*.55])wood(0,y+d,480,5,'#6a5038')};
const hay=(x,y,w=46,h=28)=>{box(x,y,w,h,'#9a8040');many(70,()=>R(x+rnd()*w,y+rnd()*h,6,1,rnd()<.5?'#d0b060':'#5a481f'));R(x+w/3,y,2,h,'#4a3018')};
const trough=(x,y,f='#54663a')=>{wood(x,y,90,16);R(x+4,y+2,82,5,f);R(x+8,y+16,6,8,'#2a1d12');R(x+76,y+16,6,8,'#2a1d12')};
const tool=(x,y)=>{L(x,y,x+12,y-70,3,3,'#6a4a2a');for(let i=-2;i<3;i++)L(x+12+i*4,y-70,x+13+i*4,y-84,2,1,'#888')};
function yard(soil){const g=c.createLinearGradient(0,0,0,150);g.addColorStop(0,'#10202c');g.addColorStop(1,'#56604e');c.fillStyle=g;c.fillRect(0,0,480,150);R(390,22,16,16,'#d4d8c4');for(let i=0;i<9;i++)tree(i*62+rnd()*20,140,16+rnd()*14);R(0,138,480,132,soil);
many(1400,()=>R(rnd()*480,140+rnd()*128,2+rnd()*5,1+rnd(),rnd()<.5?'#0004':'#b0a06a2a'));many(160,()=>{const x=rnd()*480,y=142+rnd()*125;L(x,y,x+rnd()*4-2,y-4-rnd()*5,1,1,'#5a6a38')});fence(112,42)}
const barn=(x,w,col)=>{wood(x,62,w,92,col);P([[x-8,64],[x+w/2,28],[x+w+8,64]],'#2a1a14');for(let i=x+10;i<x+w;i+=12)R(i,64,1,90,'#0006');R(x+w/2-18,104,36,50,'#0b0806')};
const S5=[
()=>{shell2('#4a4238',1);win(196,44,70,56);bed(46,168,150,'#5a3a36');wood(356,42,86,146);R(398,46,2,138,'#100a07');wood(282,150,50,40);box(296,126,18,24,'#a89c70');glow(305,130,80,'#e0b86040');photo2(100,50);photo2(130,62);cloth(150,236,190,30,'#6a3a30');L(330,80,330,120,3,3,'#8a7a50');L(312,84,348,84,6,6,'#7a6038')},
()=>{shell2('#56584a');win(200,40,76,58);for(let x=38;x<190;x+=50)wood(x,140,50,50,'#4a3e2a');box(36,132,154,9,'#77705c');box(330,110,84,76,'#2e3032');R(340,130,64,30,'#120c08');glow(372,146,40,'#e07a3060');R(362,20,12,90,'#1c1c1c');shelf(52,70,110);shelf(330,66,110);for(let i=0;i<6;i++){L(300+i*9,14,300+i*9,34,1,1,'#888');box(296+i*9,34,7,12,'#4a3a30')}table(160,190,150,44,'#5a3a22');jar(180,176,'#8a8a6a');box(220,178,30,12,'#a07a40');box(262,182,22,8,'#c0b8a0')},
()=>{shell2('#4c4436',1);win(44,46,70,66);cloth(150,126,170,40,'#4a5238');cloth(140,158,190,32,'#566040');wood(360,140,90,48);box(372,96,60,46,'#302c26');R(377,101,40,34,'#1a2a2e');L(402,96,386,70,1,1,'#999');L(402,96,424,72,1,1,'#999');for(let i=0;i<4;i++)photo2(160+i*40,46+i%2*12);box(206,208,100,9,'#4a3020');cloth(120,226,250,40,'#5a2e2a');lamp(120,38);shelf(352,56,88)},
()=>{yard('#4a3b26');barn(20,160,'#6a4a30');for(let r=0;r<2;r++){wood(210,86+r*34,180,6);for(let x=218;x<380;x+=40){box(x,72+r*34,28,14,'#7a6438');R(x+8,74+r*34,6,7,'#d8d0b8')}}trough(330,214,'#b09a50');hay(20,160);tool(450,200)},
()=>{yard('#3a2a1c');barn(300,150,'#4a3a28');many(30,()=>glow(rnd()*480,170+rnd()*90,10+rnd()*22,'#1a0f08cc'));trough(40,160,'#6a5a30');trough(200,226,'#4a4a30');fence(236,34);box(160,142,30,34,'#4a5052')},
()=>{yard('#44351f');wood(0,30,480,14);for(let x=0;x<=470;x+=94){wood(x,40,12,128,'#4a3220');L(x+12,70,x+40,44,5,5,'#3a2818')}for(let x=20;x<460;x+=110){hay(x,128,56,30);trough(x,172,'#8a7438')}hay(400,82,60,34);tool(14,210);L(240,44,240,70,1,1,'#aaa');glow(240,80,90,'#e0b86050')},
()=>{yard('#3e4428');barn(180,130,'#55483a');tree(56,190,40);tree(434,180,36);trough(300,156,'#40565c');hay(120,152,40,24);many(70,()=>{const x=rnd()*480,y=150+rnd()*110;R(x,y,2,2,rnd()<.5?'#c8c0a0':'#8a7aa0')})},
()=>{yard('#4c3e28');barn(14,120,'#5a2e24');barn(360,104,'#4a4434');box(222,118,48,46,'#77746a');R(228,126,36,8,'#0a1418');L(226,118,226,86,4,4,'#4a3220');L(266,118,266,86,4,4,'#4a3220');P([[214,90],[246,70],[278,90]],'#3a2418');hay(150,150);box(318,150,34,30,'#5a4a3a');tool(300,190);trough(60,222,'#40565c')}];
function build5(){if(B5)return;B5=S5.map((f,i)=>{const v=document.createElement('canvas');v.width=960;v.height=540;c=v.getContext('2d');c.scale(2,2);sd=97+i*613;f();many(11000,()=>R(rnd()*480,rnd()*270,.5,.5,rnd()<.6?'#0005':'#d8d0b018'));const g=c.createRadialGradient(240,140,90,240,140,320);g.addColorStop(0,'#0000');g.addColorStop(1,'#000c');c.fillStyle=g;c.fillRect(0,0,480,270);return v})}
function herd(){A5=[];FE=null;POP.forEach((l,cam)=>{l.forEach(s=>A5.push({id:A5.length,cam,s}));lay5(cam)});const p=G.p5;for(const id in p.mortos){const a=A5[id];a.m=1;[a.x,a.y,a.d]=p.mortos[id]}if(p.cur==null)p.cur=pk5(A5.filter(a=>!a.m)).id}
function swap5p(){const p=G.p5,old=A5[p.cur],n=pk5(A5.filter(a=>!a.m&&a!=old&&a.s!=old.s));if(!n)return;old.m=1;old.dt=Date.now();old.act='para';FE=null;p.mortos[old.id]=[old.x,old.y,old.d];p.cur=n.id;p.tell=Math.random()*3|0;if(Math.random()<.6)n.act=pk5(['para','olha','anda','come','deita']);noise(.35,.14,160);save()}
function voz(k){if(!A||Math.random()<.2)return;const bee=(f,n,g)=>{for(let i=0;i<n;i++)setTimeout(()=>tone(f+Math.random()*f*.15,g,.04,'sawtooth'),i*g*1100)};
if(Math.random()<.3)return pk5([()=>noise(2,.12,400),()=>creak(.2),()=>bee(700,2,.04),()=>noise(.3,.2,900)])();
[()=>creak(.2),()=>tone(1900,.04,.02,'sine'),()=>bee(620,2,.15),()=>bee(750,4,.07),()=>bee(130,3,.14),()=>bee(105,2,.6),()=>bee(330,6,.07),()=>bee(260,4,.1)][k]()}
(function r5(){setTimeout(()=>{if(scr=='inv5'&&!busy)voz(k5);r5()},2500+Math.random()*3500)})();
const msg5=(t,b)=>`<div class="doc alerta"><h2>${t}</h2>${b}</div>`;
function n5(){G.stage='n5';G.lv=5;G.f5=0;G.p5=null;save();tone(440,.8,.12,'sawtooth');go('n5',msg5('⚠ CONFIDENCIAL · AEA · PERIGO EXTREMO ⚠',['AGENTE, TEMOS UMA NOVA OCORRÊNCIA.','Uma fazenda localizada em uma região rural isolada apresentou comportamentos incomuns entre seus animais.','Os registros indicam que diferentes animais começaram a apresentar atitudes incompatíveis com seus comportamentos naturais.','Alguns tentam fugir. Outros permanecem imóveis por períodos incomuns, encarando pontos específicos do ambiente.','A investigação aponta para a presença de uma entidade conhecida como POSSESSOR.','<b>CLASSIFICAÇÃO: PERIGO EXTREMO.</b>','A entidade pode assumir a aparência de diferentes animais e permanecer disfarçada por períodos prolongados.','Caso permaneça na residência por uma semana sem levantar suspeitas, poderá abandonar seu disfarce e assumir sua forma original.','<b>ENCONTRE A ENTIDADE ANTES QUE ISSO ACONTEÇA.</b>','Não confie apenas na aparência dos animais.'].map(x=>'<p>'+x+'</p>').join(''))+btn('Atender a ligação','call5()'))}
const E5=[
['Os bichos estão diferentes. A Mimosa tentou arrebentar a porteira, e umas ovelhas ficam olhando pro canto do galpão. Se bem que ontem teve trovoada…',[['“Entendo. Desde quando? Foi antes ou depois da trovoada?”',0,'Antes… acho que antes. O leite de terça já azedou, e isso foi antes.'],['“Fique tranquilo, trovoada assusta mesmo os animais.”',30,'O senhor nem deixou eu terminar.'],['“Mate os animais que estiverem agindo estranho.”',50,'Matar minha criação?! Que tipo de polícia é o senhor?']]],
['Achei uns parados um tempão. Mas o porco velho sempre deita na lama até tarde, e galinha choca não se mexe mesmo. Vai ver é cisma minha.',[['“Então não há nada de errado, pelo que o senhor descreve.”',30,'Se não tivesse nada, eu não ligava.'],['“O senhor conhece seus animais. O que, nesses parados, não é costume deles?”',0,'É o jeito. Parece que esqueceram de respirar. Ou dão um tranco no pescoço, do nada.'],['“Chegue bem perto e cutuque um deles para testar.”',40,'O senhor quer que eu meta a mão? Com essa cara que eles fazem?']]],
['Tem coisa trocada. A cabra malhada tava no pátio… ou era no curral? O cachorro latiu pra cozinha, mas eu tava no galinheiro e juro que vi ele lá.',[['“O senhor está se confundindo. Descanse um pouco.”',30,'Confundindo? Eu dou nome pra cada um.'],['“Então a cabra é a causa. Prenda a cabra.”',40,'E como o senhor sabe? Eu nem sei se era ela!'],['“Sem pressa. Não separe nem toque em nenhum; vamos observar todas as áreas.”',0,'Tá… porque o que eu vejo num lugar, depois já não é igual.']]],
['Agora há pouco uma galinha caiu dura. No mesmo instante um bicho lá longe levantou a cabeça… e ficou me olhando como gente.',[['“Permaneça dentro de casa enquanto observamos as câmeras.”',20,'Dentro de casa? Moço… o gato tá me olhando do mesmo jeito.'],['“Não encare nenhum deles. Fique onde há só o senhor e me mantenha na linha.”',0,'Só eu… Tá. Tô indo pra despensa.'],['“Deve ter sido um mal súbito. Acontece em fazenda.”',40,'Sete dias que isso acontece na sua cabeça também?']]]];
async function call5(){G={...G,stage:'call5',lv:5,trust:100,sus:0};save();await go('call5','<div class="topo"><canvas id="w" width="480" height="110"></canvas><p id="t"></p></div><div id="log"></div><div id="op"></div>');trustUI();await wait(900);await say('HOMEM','Alô? É da polícia? Eu moro numa fazenda aqui na região e estou tendo uns problemas muito estranhos com meus animais. Não sei muito bem como explicar.');step5(0)}
async function step5(n){if(scr!='call5')return;await say('HOMEM',E5[n][0]);const o=$('#op');if(!o)return;o.innerHTML='';E5[n][1].forEach(([t,d,r])=>{const b=document.createElement('button');b.className='b';b.textContent=t;b.onclick=async()=>{o.innerHTML='';G.trust=Math.max(0,G.trust-d);if(d)G.sus++;trustUI();await say('VOCÊ',t,1);await say('HOMEM',r);if(scr!='call5')return;if(G.sus>=2||!G.trust)return dead('O homem desconfiou de você. Identidade comprometida.','call5()');if(n<3)step5(n+1);else{await say('HOMEM','Tem alguma coisa arranhando a porta da despensa. Não sei se é um dos meus. Pelo amor de Deus… venham antes que ela aprenda a falar.');$('#op').innerHTML=btn('A linha ficou muda','rep5()')}};o.append(b)})}
function rep5(){G.stage='rep5';save();go('rep5',msg5('ARQUIVO 006 LIBERADO','Uma entidade. Ela troca de corpo. Três vidas. Sete dias (1 dia = 1 minuto e meio).')+btn('Arquivo 006 — Possessor','dossier(6)')+btn('Iniciar investigação','inv5()'))}
DOS[6]={t:'POSSESSOR',k:'Entidade de possessão e mimetismo animal',d:5,n:'EXTREMA',h:'Locais com grande concentração de animais',f:'Assume a aparência de diferentes espécies',p:'Registro visual não confirmado: uma presença atrás do rebanho.',x:'<p>Instala-se onde há muitos animais e se mistura aos verdadeiros. Não mantém uma aparência fixa e pode passar de um animal a outro durante a investigação.</p><p>Os animais da propriedade ficam inquietos, tentam fugir ou encaram algo por muito tempo. Outros parecem normais.</p><h3>Como identificar</h3><p><b>Ele não pisca.</b> Animais comuns às vezes encaram a câmera, por pouco tempo, e piscam. A entidade vira a cabeça devagar e sustenta o olhar. Também pode prender a respiração ou dar trancos. O corpo deixado para trás indica uma troca.</p><h3>Aviso da agência</h3><p>Pode permanecer disfarçado por uma semana. Identifique o Possessor antes da manifestação completa.</p>'};
const art5=art;art=id=>{if(id!=6)return art5(id);c=$('#art').getContext('2d');sd=66;R(0,0,320,220,'#1c1f1a');grain(0,0,320,220,3500);glow(160,90,150,'#8a8a6a40');L(160,200,160,70,60,22,'#07080688');L(160,66,160,54,26,18,'#070806aa');for(let i=0;i<7;i++){const x=30+i*43,y=188+i%2*14;L(x,y,x+18,y,22,20,'#030403');L(x+20,y-8,x+26,y-14,11,9,'#030403')}for(let i=0;i<70;i++)R(rnd()*320,rnd()*220,20+rnd()*40,1,'#cfc8a818')};
function inv5(){G.stage='inv5';G.lv=5;G.p5=G.p5||{t:0,nx:30000,cur:null,tell:0,mortos:{}};build5();herd();save();busy=ent=off=false;cam=9;k5=0;fm5=0;q5=Date.now();go('inv5',`<div class="row"><span id="l" style="flex:1"></span><button style="width:auto" onclick="dossier(6)">📕 Arquivo</button></div><small id="dia"></small><canvas id="v5" width="960" height="540"></canvas><div class="row" style="flex-wrap:wrap">${NC.map((n,i)=>`<button class="c" style="flex:1 0 22%" onclick="swap5(${i})">0${i+1} ${n}</button>`).join('')}</div><p id="st">Observe os animais. Toque no suspeito.</p>`).then(()=>{q5=Date.now();hud5();$('#v5').onclick=hit5})}
function hud5(){$('#l').textContent='Vidas '+'♥'.repeat(G.lives)+'♡'.repeat(3-G.lives);document.querySelectorAll('.c').forEach((b,i)=>b.classList.toggle('on',i==k5))}
async function swap5(i){if(busy||off||i==k5)return;off=true;stat=Date.now()+300;noise(.3,.3,3000);await wait(180);lay5(k5);k5=i;FE=null;comer();off=false;save();hud5()}
function monstro(k){c.fillStyle=`rgba(0,0,0,${Math.min(.85,k)})`;c.fillRect(0,0,480,270);const y=330-Math.min(1,k/1.6)*90,S='#050604';L(240,y,240,y-130,110,44,S);L(240,y-135,240,y-165,34,26,S);for(const d of[-1,1]){const X=v=>240+d*v;L(X(18),y-175,X(60),y-225,8,3,S);L(X(44),y-207,X(92),y-214,5,1,S);L(X(30),y-110,X(120),y-70,18,9,S);L(X(120),y-70,X(150),y+10,9,4,S);for(let i=0;i<4;i++)L(X(150),y+10,X(136+i*13),y+44,4,1,S);for(let i=0;i<3;i++){const x=X(40+i*24),h=y-60+i*30+Math.sin(k*4+i)*5;L(X(20),y-60,x,h,14,9,S);L(x,h,x+d*16,h+6,15,8,S);R(x+d*8,h,3,2,'#a8a890')}R(X(9)-2,y-154,5,3,'#d8d8c0')}}
async function fail5(){busy=true;fm5=Date.now();$('#m').style.display='none';$('#st').textContent='O PRAZO DE UMA SEMANA TERMINOU.';horror();S.classList.add('shake');await wait(1200);scream();await wait(3600);S.classList.remove('shake');G.p5=null;G.stage='rep5';save();busy=false;go('fail5',msg5('AEA · MANIFESTAÇÃO COMPLETA','<p>O Possessor permaneceu uma semana sem ser identificado e abandonou o disfarce. A propriedade foi isolada e o contato com o morador foi perdido.</p><b>MISSÃO FRACASSADA.</b>')+btn('Tentar novamente','G.lives=3;inv5()')+btn('Menu','menu()'))}
setInterval(()=>{const v=$('#v5');if(!v||!B5||scr!='inv5'||!G.p5)return;const now=Date.now(),d=now-q5,p=G.p5;q5=now;if(!busy&&$('#m').style.display!='block'){p.t+=Math.min(d,1000);while(p.t>=p.nx){p.nx+=30000;swap5p()}if(now>sv5){sv5=now+5000;save()}$('#dia').textContent=`Missão 005 · Fazenda · DIA ${Math.min(7,1+(p.t/DIA|0))} de 7${p.t>=5*DIA?' · ⚠ PRAZO ACABANDO':''}`;if(p.t>=7*DIA)fail5()}
c=v.getContext('2d');c.setTransform(1,0,0,1,0,0);if(off){c.fillStyle='#000';c.fillRect(0,0,960,540);return}c.drawImage(B5[k5],0,0);c.setTransform(2,0,0,2,0,0);A5.filter(a=>a.cam==k5).sort((a,b)=>a.y-b.y).forEach(a=>{if(a.m)beast(a,now)});staring=false;A5.filter(a=>a.cam==k5&&!a.m).sort((a,b)=>a.y-b.y).forEach(a=>beast(a,now));clima(now,k5);if(fm5)monstro((now-fm5)/1500);fx();c.font='11px monospace';c.fillStyle='#cdd';c.fillText('CAM 0'+(k5+1)+'  '+NC[k5].toUpperCase(),10,18);c.setTransform(1,0,0,1,0,0)},60);
async function hit5(e){if(busy||off)return;const r=e.target.getBoundingClientRect(),x=(e.clientX-r.left)/r.width*480,y=(e.clientY-r.top)/r.height*270;
const a=A5.filter(a=>a.cam==k5&&a.box&&x>=a.box[0]-4&&x<=a.box[2]+4&&y>=a.box[1]-4&&y<=a.box[3]).sort((a,b)=>a.m-b.m||b.y-a.y)[0];if(!a)return;
if(a.m){$('#st').textContent='Corpo sem atividade. Nenhuma vida perdida.';return}
if(FE&&FE.id==a.id&&!FE.n){FE.n=Date.now();tone(55,2.2,.16,'sawtooth');return}
const ok=!a.m&&a.id==G.p5.cur;busy=true;const st=$('#st');st.textContent='ANALISANDO POSSÍVEL MANIFESTAÇÃO…';await wait(1800);if(!st.isConnected)return;
if(!ok){G.lives--;save();hud5();tone(90,.6,.2,'sawtooth');st.textContent='Análise incorreta. Nenhuma manifestação neste animal.';if(!G.lives){G.p5=null;save();return dead('Três análises incorretas.','G.lives=3;inv5()')}busy=false;return}
st.textContent='MANIFESTAÇÃO CONFIRMADA.';stat=Date.now()+1500;noise(1.5,.6,1800);S.classList.add('shake');scream();await wait(1500);S.classList.remove('shake');G.f5=1;G.stage='fim5';save();fim5()}
function fim5(){busy=false;go('fim5',msg5('POSSESSOR IDENTIFICADO','A entidade foi contida antes da manifestação completa. Arquivo 006 atualizado. Ocorrência encerrada.')+btn('Livro de anomalias','dossier(6)')+btn('Voltar ao menu','menu()'))}
const cont4=cont;cont=()=>{const f={n5,call5,rep5,inv5,fim5}[G.stage];if(!f)return cont4();audio();if(G.lives<1)G.lives=3;f()};
menu();
</script></body></html>