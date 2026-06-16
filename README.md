# Wojaks_Nightmares_Demo
Demo Phase
cat > /mnt/user-data/outputs/wojaks_nightmare_v2.html << 'GAMEEOF'
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>Wojak's Nightmare – Gothic Cathedral</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700;900&family=Rajdhani:wght@400;600;700&display=swap');
  *{margin:0;padding:0;box-sizing:border-box;}
  html,body{width:100%;height:100%;background:#000;overflow:hidden;font-family:'Rajdhani',sans-serif;}
  #container{position:relative;width:100%;height:100%;display:flex;align-items:center;justify-content:center;}
  canvas{display:block;image-rendering:pixelated;}
  #ui-overlay{position:absolute;top:0;left:0;width:100%;height:100%;pointer-events:none;}
  /* Title screen */
  #title{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;
    background:radial-gradient(ellipse at 50% 60%,#0d0a1a 0%,#030306 100%);z-index:200;}
  #title canvas{position:absolute;inset:0;width:100%;height:100%;}
  .title-content{position:relative;z-index:2;display:flex;flex-direction:column;align-items:center;gap:16px;}
  .game-title{font-family:'Cinzel',serif;font-size:clamp(28px,7vw,72px);font-weight:900;
    color:#cc1111;letter-spacing:6px;text-align:center;line-height:1;
    text-shadow:0 0 30px #ff0000,0 0 60px #880000,0 0 100px #440000,3px 3px 0 #000;}
  .game-sub{font-family:'Cinzel',serif;font-size:clamp(10px,2vw,18px);color:#00ff88;
    letter-spacing:4px;text-shadow:0 0 12px #00ff88;text-align:center;}
  .start-btn{background:none;border:none;cursor:pointer;
    font-family:'Cinzel',serif;font-size:clamp(14px,2.5vw,22px);font-weight:700;
    color:#00ff88;letter-spacing:5px;padding:16px 52px;
    outline:1px solid #00ff8866;outline-offset:6px;
    text-shadow:0 0 12px #00ff88;box-shadow:0 0 30px #00ff8833;
    animation:titlePulse 2s ease-in-out infinite;transition:all .3s;}
  .start-btn:hover{color:#ffffff;text-shadow:0 0 20px #00ff88;box-shadow:0 0 50px #00ff8866;outline-color:#00ff88;}
  .ctrl-hint{font-size:clamp(10px,1.5vw,13px);color:#334433;letter-spacing:3px;margin-top:8px;}
  @keyframes titlePulse{0%,100%{box-shadow:0 0 30px #00ff8833;}50%{box-shadow:0 0 60px #00ff8866;}}

  /* Mobile controls */
  #mctrl{display:none;position:absolute;bottom:0;left:0;right:0;
    padding:8px 12px 12px;background:linear-gradient(transparent,#000000bb);
    pointer-events:all;z-index:50;}
  .mrow{display:flex;gap:8px;justify-content:space-between;margin-top:6px;}
  .mb{background:#ffffff08;border:1px solid #00ff8833;color:#00ff88;
    font-family:'Rajdhani',sans-serif;font-weight:700;font-size:15px;
    padding:12px 0;border-radius:4px;flex:1;text-align:center;
    letter-spacing:1px;user-select:none;-webkit-user-select:none;
    transition:background .1s,box-shadow .1s;}
  .mb:active,.mb.on{background:#00ff8815;box-shadow:0 0 12px #00ff8844;}
  .mb.fire{border-color:#ff220033;color:#ff4422;}
  .mb.fire:active,.mb.fire.on{background:#ff220015;box-shadow:0 0 12px #ff220044;}
  @media(max-width:700px){#mctrl{display:block;}}
</style>
</head>
<body>
<div id="container">
  <!-- TITLE -->
  <div id="title">
    <canvas id="titleBg"></canvas>
    <div class="title-content">
      <div class="game-title">WOJAK'S<br>NIGHTMARE</div>
      <div class="game-sub">The Keeper of Artifacts · All Evil Edition</div>
      <div style="height:24px"></div>
      <button class="start-btn" id="startBtn">► ENTER NIGHTMARE</button>
      <div class="ctrl-hint">WASD · SPACE/W=JUMP · Z/X/CTRL=SHOOT · R=RESTART</div>
    </div>
  </div>

  <!-- GAME CANVAS -->
  <canvas id="gc"></canvas>

  <!-- MOBILE -->
  <div id="mctrl">
    <div class="mrow">
      <div class="mb" id="ml">◀ LEFT</div>
      <div class="mb fire" id="mf">🔴 FIRE</div>
      <div class="mb" id="mr">RIGHT ▶</div>
    </div>
    <div class="mrow">
      <div class="mb" id="mj" style="flex:2">▲ JUMP</div>
    </div>
  </div>
</div>

<script>
// ═══════════════════════════════════════════════
//  WOJAK'S NIGHTMARE v2 — Gothic Cathedral Build
// ═══════════════════════════════════════════════
const gc = document.getElementById('gc');
const ctx = gc.getContext('2d');

// Canvas sizing
function resize() {
  const asp = 16/9, ww = window.innerWidth, wh = window.innerHeight;
  let w = ww, h = ww / asp;
  if (h > wh) { h = wh; w = h * asp; }
  gc.width = Math.floor(w); gc.height = Math.floor(h);
  gc.style.width = w + 'px'; gc.style.height = h + 'px';
}
resize(); window.addEventListener('resize', resize);

// Scale factor for drawing
const BASE_W = 960, BASE_H = 540;
function sx(v) { return v * gc.width / BASE_W; }
function sy(v) { return v * gc.height / BASE_H; }
function ss(v) { return v * Math.min(gc.width/BASE_W, gc.height/BASE_H); }

// ─── INPUT ───────────────────────────────────────
const K = {left:false,right:false,jump:false,shoot:false};
document.addEventListener('keydown', e => {
  if(['ArrowLeft','KeyA'].includes(e.code)) K.left=true;
  if(['ArrowRight','KeyD'].includes(e.code)) K.right=true;
  if(['ArrowUp','KeyW','Space'].includes(e.code)) K.jump=true;
  if(['KeyZ','KeyX','KeyJ','ControlLeft','ShiftLeft'].includes(e.code)) K.shoot=true;
  if(e.code==='KeyR') tryRestart();
  e.preventDefault();
});
document.addEventListener('keyup', e => {
  if(['ArrowLeft','KeyA'].includes(e.code)) K.left=false;
  if(['ArrowRight','KeyD'].includes(e.code)) K.right=false;
  if(['ArrowUp','KeyW','Space'].includes(e.code)) K.jump=false;
  if(['KeyZ','KeyX','KeyJ','ControlLeft','ShiftLeft'].includes(e.code)) K.shoot=false;
});
// Mobile
function mb(id, key) {
  const el = document.getElementById(id);
  ['touchstart','mousedown'].forEach(ev => el.addEventListener(ev, e => { K[key]=true; el.classList.add('on'); e.preventDefault(); },{passive:false}));
  ['touchend','mouseup','touchcancel'].forEach(ev => el.addEventListener(ev, e => { K[key]=false; el.classList.remove('on'); },{passive:false}));
}
mb('ml','left'); mb('mr','right'); mb('mj','jump'); mb('mf','shoot');

// ─── CONSTANTS ──────────────────────────────────
const G = 0.6, LEVEL_W = 8000;
let frame=0, scroll=0, gameState='title'; // title|play|dead|win
let score=0, lives=3, shootCD=0, shakeAmt=0;
let particles=[], bullets=[], enemies=[], orbs=[], platforms=[];
let bossActive=false, bossSpawned=false;
let msgTimer=0, msgTitle='', msgSub='';

// ─── PLAYER ─────────────────────────────────────
const P = {
  x:160, y:380, w:30, h:46,
  vx:0, vy:0, grounded:false,
  hp:100, maxHp:100, inv:0, facing:1,
  walkT:0, runT:0
};

// ─── BOSS ────────────────────────────────────────
const B = {
  x:0,y:0,w:110,h:140,
  vx:0,vy:0,grounded:false,
  hp:0,maxHp:500,phase:1,
  shootT:0,chargeT:180,charging:false,
  active:false, deathAnim:0,
  armSwing:0, eyePulse:0
};

// ─── BUILD LEVEL ─────────────────────────────────
function buildLevel() {
  platforms=[]; enemies=[]; orbs=[]; bullets=[]; particles=[];
  scroll=0; bossActive=false; bossSpawned=false; score=0;
  P.x=160; P.y=380; P.vx=0; P.vy=0; P.hp=100; P.inv=0;
  gameState='play'; msgTitle=''; msgTimer=0; shootCD=0;

  // Ground tiles
  for(let x=0;x<LEVEL_W;x+=200) platforms.push({x,y:490,w:205,h:80,t:'ground'});

  // Platform layout — gothic cathedral aesthetic
  const pls=[
    [280,410,110],[500,360,90],[720,400,100],[900,340,80],
    [1080,420,120],[1300,370,90],[1500,310,100],[1700,380,110],
    [1900,340,90],[2100,280,80],[2300,360,100],[2500,300,90],
    [2700,380,110],[2900,330,80],[3100,400,100],[3300,350,90],
    [3500,290,80],[3700,370,110],[3900,320,90],[4100,280,100],
    [4300,360,80],[4500,400,110],[4700,340,90],[4900,310,100],
    [5100,380,80],[5300,350,90],[5500,290,110],[5700,360,100],
    [5900,320,80],[6100,400,90],[6300,350,110],[6500,290,100],
    [6700,360,80],[6900,310,90],[7100,380,110],[7300,340,100]
  ];
  for(let[x,y,w]of pls) platforms.push({x,y,w,h:16,t:'plat'});

  // High ledges
  const ledges=[
    [400,300,60],[800,260,55],[1200,290,60],[1600,250,55],
    [2000,270,60],[2400,245,55],[2800,265,60],[3200,250,55],
    [3600,240,60],[4000,260,55],[4400,255,60],[4800,235,55],
    [5200,250,60],[5600,240,55],[6000,255,60],[6400,240,55],[6800,250,60]
  ];
  for(let[x,y,w]of ledges) platforms.push({x,y,w,h:12,t:'ledge'});

  // Enemies
  const eDat=[
    [600,449,'basic'],[950,299,'basic'],[1350,329,'gunner'],
    [1700,339,'basic'],[2100,239,'gunner'],[2500,259,'elite'],
    [2900,289,'basic'],[3300,309,'gunner'],[3700,249,'elite'],
    [4100,239,'gunner'],[4500,359,'basic'],[4900,269,'elite'],
    [5300,209,'gunner'],[5700,219,'elite'],[6100,359,'basic'],
    [6500,199,'gunner'],[6900,209,'elite'],[7200,339,'elite']
  ];
  for(let[x,y,t]of eDat) spawnEnemy(x,y-40,t);

  // Faith orbs
  for(let cx=350;cx<LEVEL_W-800;cx+=380)
    orbs.push({x:cx,y:430-Math.random()*120,t:0,alive:true});
}

function spawnEnemy(x,y,type){
  const hp={basic:35,gunner:50,elite:80}[type]||35;
  enemies.push({x,y,w:28,h:42,vx:0,vy:0,grounded:false,
    hp,maxHp:hp,type,facing:-1,shootT:60+Math.random()*80,
    walkT:0,aggroR:type==='gunner'?380:240,alive:true});
}

// ─── PHYSICS ─────────────────────────────────────
function collide(a,ax,ay,b,bx,by){
  return ax<bx+b.w&&ax+a.w>bx&&ay<by+b.h&&ay+a.h>by;
}

function resolveEntity(e, wx, wy) {
  e.grounded=false;
  for(let p of platforms){
    const pw=p.x-scroll, ph=p.y;
    if(!collide(e,wx,wy,p,pw,ph)) continue;
    const prevB=wy+e.h-e.vy;
    if(prevB<=ph+3&&e.vy>=0){
      e.y=ph-e.h; e.vy=0; e.grounded=true;
    } else if(p.t==='ground'){
      const ox=Math.min(wx+e.w,pw+p.w)-Math.max(wx,pw);
      const oy=Math.min(wy+e.h,ph+p.h)-Math.max(wy,ph);
      if(ox<oy){if(wx<pw)e.x-=ox;else e.x+=ox;e.vx=0;}
      else if(e.vy<0){e.y=ph+p.h;e.vy=0;}
    }
  }
}

// ─── UPDATE ──────────────────────────────────────
function update(){
  frame++; if(shakeAmt>0) shakeAmt*=0.8;
  if(msgTimer>0) msgTimer--;

  if(gameState==='dead'||gameState==='win') return;

  // ── Player ──
  if(K.left){P.vx=-4.2;P.facing=-1;}
  else if(K.right){P.vx=4.2;P.facing=1;}
  else P.vx*=0.72;

  if(K.jump&&P.grounded){P.vy=-14.5;spawn_p(P.x+P.w/2,P.y+P.h,'#00ff88',5);}

  P.vy+=G; P.x+=P.vx; P.y+=P.vy;
  const px=P.x-scroll, py=P.y;
  resolveEntity(P,px,py);

  // Scroll camera
  const target=P.x-gc.width*0.33;
  scroll+=(target-scroll)*0.09;
  scroll=Math.max(0,Math.min(LEVEL_W-gc.width,scroll));

  // Screen clamp
  if(P.x-scroll<10){P.x=scroll+10;P.vx=0;}
  if(P.x-scroll>gc.width-10){P.x=scroll+gc.width-10;P.vx=0;}
  if(P.y>BASE_H+100) diePlayer();

  if(P.inv>0) P.inv--;
  P.walkT+= Math.abs(P.vx)>0.5?1:0;
  if(shootCD>0) shootCD--;
  if(K.shoot&&shootCD===0){
    fireBullet(P.x-scroll+(P.facing>0?P.w+4:-4), P.y+18, P.facing*11, 0,'player');
    shootCD=12; spawn_p(P.x-scroll+(P.facing>0?P.w:0),P.y+18,'#00ff88',4);
  }

  // ── Boss trigger ──
  if(!bossSpawned&&P.x>LEVEL_W-900){
    bossSpawned=true; enemies=[];
    B.x=LEVEL_W-400; B.y=300; B.hp=B.maxHp=500;
    B.phase=1; B.active=true; B.vx=1.8; B.vy=0;
    B.chargeT=200; B.shootT=0; B.charging=false; B.deathAnim=0;
    bossActive=true;
    showMsg('⚡ REKT ⚡','THE CORRUPTED CHAD AWAKENS',2800);
    shake(2.5);
  }

  // ── Boss ──
  if(B.active) updateBoss();

  // ── Enemies ──
  for(let i=enemies.length-1;i>=0;i--){
    const e=enemies[i];
    if(!e.alive){enemies.splice(i,1);continue;}
    const ex=e.x-scroll;
    if(Math.abs(ex-P.x+scroll)>1200) continue;
    const pdx=(P.x-scroll)-ex;
    const dir=pdx<0?-1:1;
    const dist=Math.abs(pdx);
    if(dist<e.aggroR){
      e.facing=dir;
      if(e.type!=='gunner'||dist>120) e.vx=dir*(e.type==='elite'?2:1.4);
      else e.vx*=0.8;
    } else { e.vx*=0.85; }
    if((e.type==='gunner'||e.type==='elite')&&dist<e.aggroR){
      e.shootT--;
      if(e.shootT<=0){
        fireBullet(ex+e.w/2,e.y+12,dir*6.5,0,'enemy');
        e.shootT=(e.type==='elite'?45:75)+Math.random()*20;
      }
    }
    e.vy+=G; e.x+=e.vx; e.y+=e.vy;
    resolveEntity(e,e.x-scroll,e.y);
    if(e.y>BASE_H+80){e.alive=false;continue;}
    e.walkT++;
    // Hit player
    if(P.inv===0&&collide(P,P.x-scroll,P.y,e,ex,e.y)){hitPlayer(15);}
  }

  // ── Bullets ──
  for(let i=bullets.length-1;i>=0;i--){
    const b=bullets[i];
    b.x+=b.vx; b.y+=b.vy; b.life--;
    if(b.life<=0){bullets.splice(i,1);continue;}
    const bsx=b.x-scroll;
    // Platform hit
    let hitWall=false;
    for(let p of platforms){
      if(p.t==='ground'&&collide({w:8,h:6},bsx,b.y,p,p.x-scroll,p.y)){
        spawn_p(bsx,b.y,'#334',3); bullets.splice(i,1); hitWall=true; break;
      }
    }
    if(hitWall) continue;
    if(b.owner==='player'){
      // Boss
      if(B.active){
        if(collide({w:10,h:8},bsx,b.y,B,B.x-scroll,B.y)){
          hitBoss(14); spawn_p(bsx,b.y,'#ff2200',6); bullets.splice(i,1); continue;
        }
      }
      // Enemies
      let hit=false;
      for(let j=enemies.length-1;j>=0;j--){
        const e=enemies[j];
        if(!e.alive) continue;
        if(collide({w:10,h:8},bsx,b.y,e,e.x-scroll,e.y)){
          e.hp-=22;
          spawn_p(bsx,b.y,'#00ff88',5);
          if(e.hp<=0){
            e.alive=false;
            score+=e.type==='elite'?350:e.type==='gunner'?200:100;
            for(let k=0;k<10;k++) spawn_p(e.x-scroll+e.w/2,e.y+e.h/2,
              ['#ff2200','#ffaa00','#00ff88'][k%3],3);
          }
          bullets.splice(i,1); hit=true; break;
        }
      }
      if(hit) continue;
    }
    if(b.owner!=='player'&&P.inv===0){
      if(collide({w:10,h:8},bsx,b.y,P,P.x-scroll,P.y)){
        hitPlayer(b.owner==='boss'?22:14);
        spawn_p(bsx,b.y,'#ff4422',4);
        bullets.splice(i,1); continue;
      }
    }
  }

  // ── Orbs ──
  for(let i=orbs.length-1;i>=0;i--){
    const o=orbs[i];
    o.t+=0.07;
    const ox=o.x-scroll, oy=o.y+Math.sin(o.t)*6;
    if(Math.abs(ox-(P.x-scroll+P.w/2))<22&&Math.abs(oy-(P.y+P.h/2))<22){
      P.hp=Math.min(P.maxHp,P.hp+25);
      score+=60;
      spawn_p(ox,oy,'#00ff88',12);
      orbs.splice(i,1);
    }
  }

  // ── Particles ──
  for(let i=particles.length-1;i>=0;i--){
    const p=particles[i];
    p.x+=p.vx; p.y+=p.vy; p.vy+=0.15; p.life--;
    p.a=p.life/p.ml;
    if(p.life<=0) particles.splice(i,1);
  }
}

function updateBoss(){
  const bsx=B.x-scroll;
  const pdx=(P.x-scroll)-bsx;
  const dir=pdx<0?-1:1;
  B.armSwing=Math.sin(frame*0.06)*8;
  B.eyePulse=0.5+Math.sin(frame*0.12)*0.5;

  // Phase transitions
  if(B.hp<B.maxHp*0.65&&B.phase===1){
    B.phase=2; shake(2.5);
    showMsg('PHASE 2 — REKT RAGES','THE NIGHTMARE INTENSIFIES',2200);
    spawn_p(bsx+B.w/2,B.y+B.h/2,'#ff0000',25);
  }
  if(B.hp<B.maxHp*0.33&&B.phase===2){
    B.phase=3; shake(4);
    showMsg('⚠ RAGE MODE ⚠','ALL WILL BE LIQUIDATED',2500);
    for(let k=0;k<20;k++) spawn_p(bsx+Math.random()*B.w,B.y+Math.random()*B.h,'#ff0000',4);
  }

  // Movement
  if(!B.charging){
    const spd=B.phase===3?2.8:B.phase===2?2.1:1.6;
    B.vx+=(dir*spd-B.vx)*0.03;
  }

  // Charge
  B.chargeT--;
  if(B.chargeT<=0&&B.phase>=2){
    B.charging=true; B.vx=-dir*(B.phase===3?9:6);
    shake(0.8);
    B.chargeT=B.phase===3?90:140;
    setTimeout(()=>B.charging=false,700);
  }

  // Shoot
  B.shootT--;
  const rate=B.phase===3?40:B.phase===2?62:90;
  if(B.shootT<=0){
    const ang=Math.atan2((P.y+P.h/2)-(B.y+50),(P.x-scroll)-(bsx+B.w/2));
    const spd=B.phase===3?7.5:5.5;
    fireBullet(bsx+B.w/2,B.y+50,Math.cos(ang)*spd,Math.sin(ang)*spd,'boss');
    if(B.phase>=2){
      fireBullet(bsx+B.w/2,B.y+50,Math.cos(ang-.3)*spd,Math.sin(ang-.3)*spd,'boss');
      fireBullet(bsx+B.w/2,B.y+50,Math.cos(ang+.3)*spd,Math.sin(ang+.3)*spd,'boss');
    }
    if(B.phase===3){
      fireBullet(bsx+B.w/2,B.y+50,Math.cos(ang-.6)*spd,Math.sin(ang-.6)*spd,'boss');
      fireBullet(bsx+B.w/2,B.y+50,Math.cos(ang+.6)*spd,Math.sin(ang+.6)*spd,'boss');
    }
    B.shootT=rate;
  }

  B.vy+=G; B.x+=B.vx; B.y+=B.vy;
  resolveEntity(B,B.x-scroll,B.y);

  // Arena bounds
  const AL=LEVEL_W-900, AR=LEVEL_W-80;
  if(B.x<AL){B.x=AL;B.vx*=-0.8;shake(0.5);}
  if(B.x+B.w>AR){B.x=AR-B.w;B.vx*=-0.8;shake(0.5);}
  if(B.y>BASE_H+80) B.y=260;

  // Hit player contact
  if(P.inv===0&&collide(P,P.x-scroll,P.y,B,B.x-scroll,B.y)) hitPlayer(25);
}

function fireBullet(x,y,vx,vy,owner){
  bullets.push({x:x+scroll,y,vx,vy,owner,life:70,
    color:owner==='player'?'#00ff88':owner==='boss'?'#ff2200':'#ffcc00'});
}

function hitPlayer(dmg){
  if(P.inv>0) return;
  P.hp-=dmg; P.inv=70; shake(0.7);
  spawn_p(P.x-scroll+P.w/2,P.y+P.h/2,'#cc1111',8);
  if(P.hp<=0) diePlayer();
}

function hitBoss(dmg){
  B.hp=Math.max(0,B.hp-dmg);
  score+=12;
  shake(0.3);
  if(B.hp<=0){
    B.active=false; bossActive=false;
    gameState='win';
    for(let k=0;k<40;k++)
      setTimeout(()=>spawn_p(
        B.x-scroll+Math.random()*B.w,
        B.y+Math.random()*B.h,
        ['#ff2200','#ffaa00','#00ff88','#ffffff'][Math.floor(Math.random()*4)],8),k*60);
    score+=2000;
    setTimeout(()=>showMsg('NIGHTMARE DEFEATED','PRESS R TO RISE AGAIN',99999),1400);
  }
}

function diePlayer(){
  lives--;
  spawn_p(P.x-scroll+P.w/2,P.y+P.h/2,'#cc1111',20);
  shake(1.5);
  if(lives<=0){gameState='dead';showMsg('YOU WERE REKT','PRESS R TO TRY AGAIN',99999);}
  else{
    P.hp=100;P.x=Math.max(200,scroll+200);P.y=320;P.vy=0;P.inv=120;
    showMsg('REKT','',1000);
  }
}

function tryRestart(){
  if(gameState==='dead'||gameState==='win'){lives=3;score=0;buildLevel();}
}

function spawn_p(x,y,col,n){
  for(let i=0;i<n;i++){
    const a=Math.random()*Math.PI*2,s=Math.random()*3.5+0.5;
    particles.push({x,y,vx:Math.cos(a)*s,vy:Math.sin(a)*s-1.5,
      color:col,life:25+Math.random()*25,ml:50,a:1,size:Math.random()*4+1.5});
  }
}
function shake(n){shakeAmt=Math.max(shakeAmt,n*9);}
function showMsg(t,s,dur){msgTitle=t;msgSub=s;msgTimer=dur;}

// ─── DRAW HELPERS ─────────────────────────────────
const W=()=>gc.width, H=()=>gc.height;
const scx=()=>W()/BASE_W, scy=()=>H()/BASE_H;

function tx(v){return v*scx();}
function ty(v){return v*scy();}

// ─── BACKGROUND LAYERS ────────────────────────────
function drawBG(){
  // Deep void
  const bg=ctx.createLinearGradient(0,0,0,H());
  bg.addColorStop(0,'#04030d'); bg.addColorStop(0.4,'#070614');
  bg.addColorStop(0.8,'#0a0818'); bg.addColorStop(1,'#080610');
  ctx.fillStyle=bg; ctx.fillRect(0,0,W(),H());
}

function drawStars(){
  ctx.save(); ctx.globalAlpha=0.6;
  // Precomputed star positions (seeded feel)
  const starSeed=[17,43,89,137,211,307,401,503,601,701,809,907];
  for(let i=0;i<60;i++){
    const sx2=(((starSeed[i%12]*i*37+i*131)%BASE_W)/BASE_W)*W();
    const sy2=((starSeed[(i+3)%12]*i*19%200)/200)*H()*0.55;
    const pulse=0.4+Math.sin(frame*0.03+i*0.7)*0.3;
    ctx.globalAlpha=pulse*0.7;
    ctx.fillStyle='#aaaacc';
    ctx.fillRect(sx2,sy2,tx(1.5),ty(1.5));
  }
  ctx.restore();
}

function drawFarBg(){
  // LAYER 1: Distant mist / fog
  ctx.save();
  ctx.globalAlpha=0.12;
  const fogX=(scroll*0.05)%W();
  const fogGrad=ctx.createLinearGradient(0,ty(180),0,ty(420));
  fogGrad.addColorStop(0,'transparent');
  fogGrad.addColorStop(0.5,'#00ff4408');
  fogGrad.addColorStop(1,'transparent');
  ctx.fillStyle=fogGrad;
  ctx.fillRect(0,ty(180),W(),ty(240));
  ctx.restore();
}

function drawCathedralBg(){
  // LAYER 2: Far cathedral silhouette (parallax 0.08)
  const off=scroll*0.08;
  ctx.save();
  ctx.globalAlpha=0.18;
  ctx.fillStyle='#0d0818';

  // Cathedral spires every 800 units
  for(let cx=-off%tx(800); cx<W()+tx(200); cx+=tx(800)){
    // Central spire
    ctx.fillStyle='#0a0516';
    drawSpire(cx+tx(200),ty(420),tx(60),ty(320));
    drawSpire(cx+tx(400),ty(420),tx(80),ty(380));
    drawSpire(cx+tx(600),ty(420),tx(50),ty(280));
    // Side towers
    drawSpire(cx+tx(80),ty(450),tx(40),ty(200));
    drawSpire(cx+tx(720),ty(450),tx(40),ty(200));

    // Cathedral body
    ctx.fillStyle='#090514';
    ctx.fillRect(cx+tx(100),ty(280),tx(600),ty(170));
    // Rose window glow
    const wx=cx+tx(400), wy=ty(310), wr=tx(40);
    const rg=ctx.createRadialGradient(wx,wy,0,wx,wy,wr);
    rg.addColorStop(0,'#8833cc33');rg.addColorStop(0.5,'#44118811');rg.addColorStop(1,'transparent');
    ctx.fillStyle=rg;
    ctx.beginPath();ctx.arc(wx,wy,wr,0,Math.PI*2);ctx.fill();
  }
  ctx.restore();
}

function drawSpire(x,groundY,w,h){
  ctx.beginPath();
  ctx.moveTo(x-w/2,groundY);
  ctx.lineTo(x-w/4,groundY-h*0.7);
  ctx.lineTo(x,groundY-h);
  ctx.lineTo(x+w/4,groundY-h*0.7);
  ctx.lineTo(x+w/2,groundY);
  ctx.closePath(); ctx.fill();
}

function drawMidBg(){
  // LAYER 3: Mid-ground gothic arches (parallax 0.2)
  const off=scroll*0.2;
  ctx.save();
  ctx.globalAlpha=0.22;
  ctx.strokeStyle='#1a0d2e'; ctx.lineWidth=tx(3);
  ctx.fillStyle='#0d0618';

  for(let ax=(-off%tx(320))-tx(80); ax<W()+tx(320); ax+=tx(320)){
    // Arch
    ctx.beginPath();
    ctx.moveTo(ax,H());
    ctx.lineTo(ax,ty(250));
    ctx.quadraticCurveTo(ax+tx(80),ty(170),ax+tx(160),ty(250));
    ctx.lineTo(ax+tx(160),H());
    ctx.closePath(); ctx.fill(); ctx.stroke();

    // Stained glass glow
    const colors=['#cc2200','#7722cc','#00aa44','#cc8800','#2244cc'];
    for(let p=0;p<5;p++){
      const gy=ty(260+p*28);
      const gx=ax+tx(20+p*24);
      const pw=tx(22), ph=ty(22);
      const sg=ctx.createLinearGradient(gx,gy,gx+pw,gy+ph);
      sg.addColorStop(0,colors[p]+'44');sg.addColorStop(1,colors[(p+2)%5]+'22');
      ctx.fillStyle=sg; ctx.globalAlpha=0.3;
      ctx.fillRect(gx,gy,pw,ph);
    }
    ctx.globalAlpha=0.22;

    // Candle flicker
    const cf=0.6+Math.sin(frame*0.08+ax)*0.4;
    ctx.fillStyle=`rgba(255,180,60,${0.4*cf})`;
    ctx.shadowColor='#ff8800'; ctx.shadowBlur=tx(8)*cf;
    ctx.fillRect(ax+tx(156),ty(245),tx(8),ty(14));
    ctx.shadowBlur=0;
  }
  ctx.restore();
}

function drawColumns(){
  // LAYER 4: Foreground columns / pillars (parallax 0.5)
  const off=scroll*0.5;
  ctx.save();
  ctx.globalAlpha=0.55;

  for(let cx=(-off%tx(480))-tx(60); cx<W()+tx(480); cx+=tx(480)){
    // Column
    const cg=ctx.createLinearGradient(cx,0,cx+tx(38),0);
    cg.addColorStop(0,'#0e0820');cg.addColorStop(0.3,'#1a1030');
    cg.addColorStop(0.7,'#120c22');cg.addColorStop(1,'#080614');
    ctx.fillStyle=cg;
    ctx.fillRect(cx,ty(60),tx(38),H());
    // Capital detail
    ctx.fillStyle='#221040';
    ctx.fillRect(cx-tx(6),ty(60),tx(50),ty(18));
    ctx.fillRect(cx-tx(3),ty(78),tx(44),ty(10));
    // Stone texture lines
    ctx.strokeStyle='#ffffff08'; ctx.lineWidth=1;
    for(let sy2=ty(90);sy2<H();sy2+=ty(28)){
      ctx.strokeRect(cx+tx(4),sy2,tx(30),ty(24));
    }
  }
  ctx.restore();
}

function drawGround(){
  // Gothic cathedral floor with candlelight
  ctx.save();
  for(let p of platforms){
    const px=p.x-scroll, py=p.y;
    if(px+p.w<-20||px>W()+20) continue;

    if(p.t==='ground'){
      // Stone floor
      const fg=ctx.createLinearGradient(0,ty(py),0,ty(py)+ty(p.h));
      fg.addColorStop(0,'#18122e');fg.addColorStop(0.15,'#120e24');
      fg.addColorStop(1,'#080612');
      ctx.fillStyle=fg; ctx.fillRect(tx(px),ty(py),tx(p.w),ty(p.h));

      // Top edge glimmer
      ctx.strokeStyle='#2a1844'; ctx.lineWidth=ty(2);
      ctx.beginPath();ctx.moveTo(tx(px),ty(py));ctx.lineTo(tx(px+p.w),ty(py));ctx.stroke();
      ctx.strokeStyle='#9944ff22'; ctx.lineWidth=ty(1);
      ctx.beginPath();ctx.moveTo(tx(px),ty(py+1));ctx.lineTo(tx(px+p.w),ty(py+1));ctx.stroke();

      // Stone tile pattern
      ctx.strokeStyle='#ffffff05'; ctx.lineWidth=1;
      for(let bx=tx(px);bx<tx(px+p.w);bx+=tx(50)){
        ctx.strokeRect(bx,ty(py+4),tx(48),ty(16));
      }
      // Acid/green seep from cracks
      if(bossActive&&B.phase===3){
        ctx.globalAlpha=0.15+Math.sin(frame*0.06)*0.05;
        for(let dx=tx(px)+tx(15);dx<tx(px+p.w)-tx(10);dx+=tx(30)){
          const drip=ctx.createLinearGradient(0,ty(py),0,ty(py)+ty(20));
          drip.addColorStop(0,'#00ff88'); drip.addColorStop(1,'transparent');
          ctx.fillStyle=drip;
          ctx.fillRect(dx,ty(py-2),tx(4),ty(22));
        }
        ctx.globalAlpha=1;
      }
    } else if(p.t==='plat'){
      // Floating gothic slab
      const pg=ctx.createLinearGradient(0,ty(py),0,ty(py)+ty(p.h));
      pg.addColorStop(0,'#1e1040');pg.addColorStop(1,'#12082a');
      ctx.fillStyle=pg; ctx.fillRect(tx(px),ty(py),tx(p.w),ty(p.h));
      // Purple neon edge
      ctx.shadowColor='#9933ff'; ctx.shadowBlur=ty(8);
      ctx.strokeStyle='#6622cc'; ctx.lineWidth=ty(1.5);
      ctx.strokeRect(tx(px),ty(py),tx(p.w),ty(p.h));
      ctx.shadowBlur=0;
      // Top glow
      ctx.strokeStyle='#aa44ff88'; ctx.lineWidth=ty(2);
      ctx.beginPath();ctx.moveTo(tx(px),ty(py));ctx.lineTo(tx(px+p.w),ty(py));ctx.stroke();
      // Green drip
      ctx.globalAlpha=0.35+Math.sin(frame*0.04)*0.1;
      for(let dx=tx(10);dx<tx(p.w-8);dx+=tx(20)){
        const dh=ty(6+Math.sin(frame*0.05+dx)*3);
        ctx.fillStyle='#00ff4488';
        ctx.fillRect(tx(px)+dx,ty(py+p.h),tx(3),dh);
      }
      ctx.globalAlpha=1;
    } else {
      // Ledge — blood-red stone
      ctx.fillStyle='#1a0810';
      ctx.fillRect(tx(px),ty(py),tx(p.w),ty(p.h));
      ctx.strokeStyle='#cc224466'; ctx.lineWidth=ty(1);
      ctx.strokeRect(tx(px),ty(py),tx(p.w),ty(p.h));
      ctx.strokeStyle='#ff224444'; ctx.lineWidth=ty(1.5);
      ctx.beginPath();ctx.moveTo(tx(px),ty(py));ctx.lineTo(tx(px+p.w),ty(py));ctx.stroke();
    }
  }
  ctx.restore();
}

// ─── PLAYER SPRITE ─────────────────────────────────
function drawPlayer(){
  const ex=P.x-scroll, ey=P.y;
  const blink=P.inv>0&&Math.floor(P.inv/5)%2===0;
  if(blink) return;

  ctx.save();
  const walk=Math.sin(P.walkT*0.25)*tx(4);
  const cx=tx(ex), cy=ty(ey), cw=tx(P.w), ch=ty(P.h);

  if(P.facing===-1){ctx.translate(cx+cw,cy);ctx.scale(-1,1);}
  else{ctx.translate(cx,cy);}

  // Shadow
  ctx.globalAlpha=0.3;
  ctx.fillStyle='#000';
  ctx.ellipse(cw/2,ch+ty(4),cw*0.5,ty(5),0,0,Math.PI*2);
  ctx.fill(); ctx.globalAlpha=1;

  // Cloak base
  const cloakG=ctx.createLinearGradient(0,ch*0.2,cw,ch);
  cloakG.addColorStop(0,'#1a0935');cloakG.addColorStop(0.5,'#260d4a');cloakG.addColorStop(1,'#150728');
  ctx.fillStyle=cloakG;
  ctx.beginPath();
  ctx.moveTo(cw*0.1,ch*0.25);
  ctx.lineTo(-cw*0.15+walk*0.5,ch);
  ctx.lineTo(cw*1.15-walk*0.5,ch);
  ctx.lineTo(cw*0.9,ch*0.25);
  ctx.closePath(); ctx.fill();
  // Cloak highlight/trim
  ctx.strokeStyle='#7733cc55'; ctx.lineWidth=ty(1);
  ctx.stroke();
  // Purple accent stripe
  ctx.strokeStyle='#9944ee'; ctx.lineWidth=ty(1.5);
  ctx.beginPath();ctx.moveTo(cw*0.15,ch*0.25);ctx.lineTo(cw*0.05,ch);ctx.stroke();
  ctx.beginPath();ctx.moveTo(cw*0.85,ch*0.25);ctx.lineTo(cw*0.95,ch);ctx.stroke();

  // Shoulders / armor
  ctx.fillStyle='#0e0828';
  ctx.fillRect(cw*0.05,ch*0.2,cw*0.9,ch*0.35);
  ctx.strokeStyle='#44226688'; ctx.lineWidth=ty(1); ctx.strokeRect(cw*0.05,ch*0.2,cw*0.9,ch*0.35);

  // Medallion ($ symbol)
  const mg=ctx.createRadialGradient(cw/2,ch*0.45,0,cw/2,ch*0.45,cw*0.18);
  mg.addColorStop(0,'#00ff88cc');mg.addColorStop(0.5,'#00aa55');mg.addColorStop(1,'#005522');
  ctx.fillStyle=mg;
  ctx.shadowColor='#00ff88'; ctx.shadowBlur=ty(10);
  ctx.beginPath();ctx.arc(cw/2,ch*0.45,cw*0.16,0,Math.PI*2);ctx.fill();
  ctx.shadowBlur=0;
  ctx.fillStyle='#ffffff'; ctx.font=`bold ${ty(10)}px Rajdhani`;
  ctx.textAlign='center'; ctx.fillText('$',cw/2,ch*0.49); ctx.textAlign='left';

  // Head — wojak round
  const headY=ch*0.06;
  ctx.fillStyle='#d4c4a8';
  ctx.beginPath();ctx.ellipse(cw/2,headY+ty(11),tx(11),ty(13),0,0,Math.PI*2);ctx.fill();
  // Ear
  ctx.fillStyle='#c4b498';
  ctx.beginPath();ctx.ellipse(cw*0.9,headY+ty(11),tx(4),ty(6),0,0,Math.PI*2);ctx.fill();
  // Hair / bald top
  ctx.fillStyle='#2a1a0a';
  ctx.beginPath();ctx.ellipse(cw/2,headY+ty(4),tx(11),ty(7),0,0,Math.PI*2);ctx.fill();
  // Sad wojak eyes (defined look)
  ctx.fillStyle='#1a0a02';
  ctx.beginPath();ctx.ellipse(cw/2-tx(4),headY+ty(11),tx(2.5),ty(3),-.3,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.ellipse(cw/2+tx(4),headY+ty(11),tx(2.5),ty(3),0.3,0,Math.PI*2);ctx.fill();
  // Tear
  ctx.fillStyle='#88aacc'; ctx.globalAlpha=0.7;
  ctx.fillRect(cw/2-tx(3),headY+ty(13),tx(1.5),ty(5));
  ctx.globalAlpha=1;
  // Frown
  ctx.strokeStyle='#3a2a12'; ctx.lineWidth=ty(1.5);
  ctx.beginPath();
  ctx.moveTo(cw/2-tx(4),headY+ty(18));
  ctx.quadraticCurveTo(cw/2,headY+ty(22),cw/2+tx(4),headY+ty(18));
  ctx.stroke();
  // Nose
  ctx.strokeStyle='#9a8a72'; ctx.lineWidth=ty(1);
  ctx.beginPath();ctx.moveTo(cw/2+tx(1),headY+ty(13));ctx.lineTo(cw/2+tx(3),headY+ty(16));ctx.stroke();

  // Staff / weapon
  ctx.strokeStyle='#005522'; ctx.lineWidth=ty(2);
  ctx.shadowColor='#00ff44'; ctx.shadowBlur=ty(8);
  ctx.beginPath();ctx.moveTo(cw*0.9,ch*0.15);ctx.lineTo(cw*1.25,ch*0.08);ctx.stroke();
  // Staff tip orb
  const sg=ctx.createRadialGradient(cw*1.25,ch*0.08,0,cw*1.25,ch*0.08,tx(6));
  sg.addColorStop(0,'#00ff88');sg.addColorStop(1,'transparent');
  ctx.fillStyle=sg; ctx.beginPath();ctx.arc(cw*1.25,ch*0.08,tx(6),0,Math.PI*2);ctx.fill();
  ctx.shadowBlur=0;

  // Walking legs
  const l1=Math.sin(P.walkT*0.25)*ty(6);
  const l2=-l1;
  ctx.fillStyle='#1a0935';
  ctx.fillRect(cw*0.2,ch*0.82+l1,cw*0.28,ty(14));
  ctx.fillRect(cw*0.52,ch*0.82+l2,cw*0.28,ty(14));
  // Boot tips
  ctx.fillStyle='#0a0415';
  ctx.fillRect(cw*0.18,ch*0.82+l1+ty(12),cw*0.32,ty(5));
  ctx.fillRect(cw*0.50,ch*0.82+l2+ty(12),cw*0.32,ty(5));

  ctx.restore();
}

// ─── ENEMY SPRITES ─────────────────────────────────
function drawEnemies(){
  for(let e of enemies){
    if(!e.alive) continue;
    const ex=e.x-scroll, ey=e.y;
    if(ex+e.w<-30||ex>W()+30) continue;
    drawEnemy(ex,ey,e);
  }
}

function drawEnemy(ex,ey,e){
  ctx.save();
  const cx=tx(ex), cy=ty(ey), cw=tx(e.w), ch=ty(e.h);
  if(e.facing===1){ctx.translate(cx+cw,cy);ctx.scale(-1,1);}
  else{ctx.translate(cx,cy);}

  const walk=Math.sin(e.walkT*0.2)*ty(4);
  const colMain=e.type==='elite'?'#3a0808':e.type==='gunner'?'#0a1a08':'#12121e';
  const colAcc=e.type==='elite'?'#ff2200':e.type==='gunner'?'#00ff44':'#8866cc';
  const glassCol=e.type==='elite'?'#ff000099':e.type==='gunner'?'#00ff4499':'#6644cc99';

  // Shadow
  ctx.globalAlpha=0.25; ctx.fillStyle='#000';
  ctx.ellipse(cw/2,ch+ty(4),cw*0.45,ty(4),0,0,Math.PI*2);ctx.fill();ctx.globalAlpha=1;

  // Body
  ctx.fillStyle=colMain;
  ctx.fillRect(cw*0.15,ch*0.3,cw*0.7,ch*0.55);
  ctx.strokeStyle=colAcc+'44'; ctx.lineWidth=ty(1);
  ctx.strokeRect(cw*0.15,ch*0.3,cw*0.7,ch*0.55);

  // Chad head (big blocky)
  ctx.fillStyle='#c0a882';
  ctx.beginPath();ctx.ellipse(cw/2,ch*0.18,tx(12),ty(14),0,0,Math.PI*2);ctx.fill();
  // Massive chad chin
  ctx.fillStyle='#b09878';
  ctx.fillRect(cw*0.3,ch*0.24,cw*0.4,ty(8));
  ctx.beginPath();ctx.ellipse(cw/2,ch*0.32,tx(8),ty(6),0,0,Math.PI*2);ctx.fill();

  // Sunglasses — chad vibes
  ctx.fillStyle=glassCol;
  ctx.shadowColor=colAcc; ctx.shadowBlur=ty(6);
  ctx.fillRect(cw*0.12,ch*0.1,cw*0.76,ty(7));
  ctx.shadowBlur=0;
  ctx.strokeStyle=colAcc+'aa'; ctx.lineWidth=ty(1);
  ctx.strokeRect(cw*0.12,ch*0.1,cw*0.76,ty(7));
  // Lens glare
  ctx.fillStyle='#ffffff22';
  ctx.fillRect(cw*0.14,ch*0.1,cw*0.15,ty(3));

  // $PUMP text (gunner/elite only)
  if(e.type!=='basic'){
    ctx.fillStyle=colAcc;
    ctx.shadowColor=colAcc; ctx.shadowBlur=ty(4);
    ctx.font=`bold ${ty(7)}px Rajdhani`;
    ctx.textAlign='center';
    ctx.fillText(e.type==='elite'?'CHAD':'$PUMP',cw/2,ch*0.45);
    ctx.textAlign='left'; ctx.shadowBlur=0;
  }

  // Legs with walk cycle
  ctx.fillStyle=colMain;
  ctx.fillRect(cw*0.2,ch*0.82+walk,cw*0.25,ty(12));
  ctx.fillRect(cw*0.55,ch*0.82-walk,cw*0.25,ty(12));

  // Weapon (gunner has a glow staff)
  if(e.type==='gunner'||e.type==='elite'){
    ctx.strokeStyle=colAcc; ctx.lineWidth=ty(2);
    ctx.shadowColor=colAcc; ctx.shadowBlur=ty(6);
    ctx.beginPath();ctx.moveTo(cw*0.85,ch*0.3);ctx.lineTo(cw*1.2,ch*0.2);ctx.stroke();
    ctx.fillStyle=colAcc+'cc'; ctx.shadowBlur=ty(10);
    ctx.beginPath();ctx.arc(cw*1.2,ch*0.2,tx(5),0,Math.PI*2);ctx.fill();
    ctx.shadowBlur=0;
  }

  // HP strip (tiny, on head, no frame)
  if(e.hp<e.maxHp){
    const hf=e.hp/e.maxHp;
    ctx.globalAlpha=0.7;
    ctx.fillStyle='#ff2200';
    ctx.fillRect(0,ty(-6),cw*hf,ty(3));
    ctx.globalAlpha=1;
  }
  ctx.restore();
}

// ─── BOSS REKT ─────────────────────────────────────
function drawBoss(){
  if(!B.active) return;
  const bsx=B.x-scroll, bsy=B.y;
  ctx.save();
  const cx=tx(bsx), cy=ty(bsy), cw=tx(B.w), ch=ty(B.h);

  // Outer aura / corruption glow
  const auraR=cw*(1.2+Math.sin(frame*0.06)*0.15);
  const ag=ctx.createRadialGradient(cx+cw/2,cy+ch/2,cw*0.2,cx+cw/2,cy+ch/2,auraR);
  const auraAlpha=B.phase===3?0.22:B.phase===2?0.14:0.09;
  ag.addColorStop(0,`rgba(200,0,0,${auraAlpha})`);
  ag.addColorStop(0.5,`rgba(100,0,0,${auraAlpha*0.5})`);
  ag.addColorStop(1,'transparent');
  ctx.fillStyle=ag; ctx.shadowBlur=0;
  ctx.beginPath();ctx.ellipse(cx+cw/2,cy+ch/2,auraR,auraR*0.9,0,0,Math.PI*2);ctx.fill();

  // Ground shadow
  ctx.globalAlpha=0.4;
  const shg=ctx.createRadialGradient(cx+cw/2,cy+ch+ty(8),0,cx+cw/2,cy+ch+ty(8),cw*0.8);
  shg.addColorStop(0,'#ff000044');shg.addColorStop(1,'transparent');
  ctx.fillStyle=shg;ctx.beginPath();ctx.ellipse(cx+cw/2,cy+ch+ty(8),cw*0.8,ty(14),0,0,Math.PI*2);ctx.fill();
  ctx.globalAlpha=1;

  // Arms (drawn behind body)
  drawBossArm(cx,cy,cw,ch,-1,B.armSwing);
  drawBossArm(cx,cy,cw,ch,1,-B.armSwing);

  // Torso — mech armor
  const tg=ctx.createLinearGradient(cx+cw*0.1,cy+ch*0.25,cx+cw*0.9,cy+ch);
  tg.addColorStop(0,'#2e0808');tg.addColorStop(0.3,'#1e0505');tg.addColorStop(0.7,'#160404');tg.addColorStop(1,'#0e0303');
  ctx.fillStyle=tg;
  ctx.beginPath();
  ctx.moveTo(cx+cw*0.12,cy+ch*0.28);
  ctx.lineTo(cx+cw*0.08,cy+ch);
  ctx.lineTo(cx+cw*0.92,cy+ch);
  ctx.lineTo(cx+cw*0.88,cy+ch*0.28);
  ctx.closePath();ctx.fill();

  // Armor plates
  ctx.strokeStyle='#550000'; ctx.lineWidth=ty(2);
  ctx.strokeRect(cx+cw*0.12,cy+ch*0.28,cw*0.76,ch*0.72);
  // Rivet lines
  for(let rl=0;rl<3;rl++){
    ctx.strokeStyle='#3a000066'; ctx.lineWidth=ty(1);
    ctx.beginPath();ctx.moveTo(cx+cw*0.12,cy+ch*(0.42+rl*0.18));
    ctx.lineTo(cx+cw*0.88,cy+ch*(0.42+rl*0.18));ctx.stroke();
  }
  // Wires / tubes
  ctx.strokeStyle='#00aa2288'; ctx.lineWidth=ty(1.5);
  ctx.beginPath();ctx.moveTo(cx+cw*0.25,cy+ch*0.3);
  ctx.bezierCurveTo(cx+cw*0.1,cy+ch*0.55,cx+cw*0.4,cy+ch*0.7,cx+cw*0.3,cy+ch);ctx.stroke();
  ctx.strokeStyle='#cc000088';
  ctx.beginPath();ctx.moveTo(cx+cw*0.75,cy+ch*0.3);
  ctx.bezierCurveTo(cx+cw*0.9,cy+ch*0.55,cx+cw*0.6,cy+ch*0.7,cx+cw*0.7,cy+ch);ctx.stroke();

  // REKT chest inscription
  const rektPulse=0.6+Math.sin(frame*0.1)*0.4;
  ctx.shadowColor='#ff0000'; ctx.shadowBlur=ty(20*rektPulse);
  ctx.font=`900 ${ty(B.phase===3?28:22)}px Cinzel`;
  ctx.textAlign='center';
  ctx.fillStyle=`rgba(255,${Math.floor(rektPulse*30)},0,1)`;
  ctx.fillText('REKT',cx+cw/2,cy+ch*0.62);
  ctx.shadowBlur=0; ctx.textAlign='left';

  // Head
  const headG=ctx.createLinearGradient(cx+cw*0.25,cy,cx+cw*0.75,cy+ch*0.28);
  headG.addColorStop(0,'#2e2e2e');headG.addColorStop(0.5,'#1e1e1e');headG.addColorStop(1,'#141414');
  ctx.fillStyle=headG;
  ctx.beginPath();ctx.ellipse(cx+cw/2,cy+ch*0.14,cw*0.34,ch*0.17,0,0,Math.PI*2);ctx.fill();
  ctx.strokeStyle='#880000'; ctx.lineWidth=ty(2.5);ctx.stroke();

  // Cracks on head
  ctx.strokeStyle='#cc000055'; ctx.lineWidth=ty(1.5);
  ctx.beginPath();ctx.moveTo(cx+cw*0.42,cy);ctx.lineTo(cx+cw*0.47,cy+ch*0.14);
  ctx.lineTo(cx+cw*0.38,cy+ch*0.22);ctx.stroke();
  ctx.beginPath();ctx.moveTo(cx+cw*0.65,cy+ch*0.04);ctx.lineTo(cx+cw*0.7,cy+ch*0.18);ctx.stroke();

  // Eyes — blazing red
  const eyeInt=B.eyePulse;
  ctx.shadowColor='#ff0000'; ctx.shadowBlur=ty(18*eyeInt);
  ctx.fillStyle=`rgba(255,${Math.floor(eyeInt*20)},0,1)`;
  ctx.beginPath();ctx.ellipse(cx+cw*0.38,cy+ch*0.12,tx(8),ty(7),-.15,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.ellipse(cx+cw*0.62,cy+ch*0.12,tx(8),ty(7),.15,0,Math.PI*2);ctx.fill();
  // Eye pupils
  ctx.fillStyle='#300000';
  ctx.beginPath();ctx.arc(cx+cw*0.38,cy+ch*0.12,tx(3),0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.arc(cx+cw*0.62,cy+ch*0.12,tx(3),0,Math.PI*2);ctx.fill();
  ctx.shadowBlur=0;

  // Mech jaw
  ctx.fillStyle='#1a0000';
  ctx.fillRect(cx+cw*0.28,cy+ch*0.22,cw*0.44,ch*0.08);
  ctx.strokeStyle='#55000066';ctx.lineWidth=ty(1);ctx.strokeRect(cx+cw*0.28,cy+ch*0.22,cw*0.44,ch*0.08);
  // Teeth
  ctx.fillStyle='#cccccc22';
  for(let t=0;t<5;t++) ctx.fillRect(cx+cw*(0.3+t*0.09),cy+ch*0.22,cw*0.06,ch*0.06);

  // Phase 3 flames
  if(B.phase===3){
    for(let f2=0;f2<4;f2++){
      const fx=cx+cw*(0.1+f2*0.27), fy=cy+ch*(0.08+Math.sin(frame*0.15+f2)*0.04);
      const fh=ty(18+Math.sin(frame*0.2+f2)*8);
      const fg2=ctx.createLinearGradient(0,fy,0,fy-fh);
      fg2.addColorStop(0,'#ff440066');fg2.addColorStop(0.5,'#ff880033');fg2.addColorStop(1,'transparent');
      ctx.fillStyle=fg2;
      ctx.beginPath();ctx.ellipse(fx,fy,tx(6),fh,0,0,Math.PI*2);ctx.fill();
    }
  }
  // Phase 2+ green drips from hands
  if(B.phase>=2){
    [0.02, 0.95].forEach((xFrac,i)=>{
      const gx=cx+cw*xFrac, gy=cy+ch*0.78+B.armSwing*(i===0?1:-1);
      ctx.fillStyle='#00ff44';
      ctx.shadowColor='#00ff44'; ctx.shadowBlur=ty(8);
      const dh=ty(20+Math.sin(frame*0.1+i)*5);
      const dg2=ctx.createLinearGradient(0,gy,0,gy+dh);
      dg2.addColorStop(0,'#00ff44cc');dg2.addColorStop(1,'transparent');
      ctx.fillStyle=dg2;
      ctx.fillRect(gx,gy,tx(8),dh);
      ctx.shadowBlur=0;
    });
  }
  ctx.restore();
}

function drawBossArm(cx,cy,cw,ch,side,swing){
  ctx.save();
  const ax=cx+(side<0?cw*0.1:cw*0.9);
  const ay=cy+ch*0.32;
  const ex2=cx+(side<0?-cw*0.35:cw*1.35);
  const ey2=cy+ch*0.75+swing;

  // Upper arm
  ctx.strokeStyle='#1e0505'; ctx.lineWidth=tx(16);
  ctx.lineCap='round';
  ctx.shadowColor='#880000'; ctx.shadowBlur=ty(6);
  ctx.beginPath();ctx.moveTo(ax,ay);ctx.lineTo(ex2,ey2);ctx.stroke();
  ctx.strokeStyle='#44000066'; ctx.lineWidth=tx(12);
  ctx.beginPath();ctx.moveTo(ax,ay);ctx.lineTo(ex2,ey2);ctx.stroke();
  ctx.shadowBlur=0;

  // Claw / fist
  ctx.fillStyle='#1a0303';
  ctx.shadowColor='#cc0000'; ctx.shadowBlur=ty(8);
  ctx.beginPath();ctx.arc(ex2,ey2,tx(12),0,Math.PI*2);ctx.fill();
  ctx.strokeStyle='#550000'; ctx.lineWidth=ty(2); ctx.stroke();
  ctx.shadowBlur=0;

  // Green drip from claw
  ctx.fillStyle='#00ff4499';
  ctx.shadowColor='#00ff44'; ctx.shadowBlur=ty(6);
  ctx.fillRect(ex2-tx(3),ey2+tx(10),tx(6),ty(16+Math.sin(frame*0.08)*5));
  ctx.shadowBlur=0;
  ctx.restore();
}

// ─── FAITH ORBS ─────────────────────────────────────
function drawOrbs(){
  for(let o of orbs){
    const ox=o.x-scroll, oy=o.y+Math.sin(o.t)*6;
    if(ox<-30||ox>W()+30) continue;
    ctx.save();
    // Outer glow
    const og=ctx.createRadialGradient(tx(ox)+tx(8),ty(oy)+ty(8),0,tx(ox)+tx(8),ty(oy)+ty(8),tx(18));
    og.addColorStop(0,'#00ff8866');og.addColorStop(0.5,'#00ff4422');og.addColorStop(1,'transparent');
    ctx.fillStyle=og;
    ctx.beginPath();ctx.arc(tx(ox)+tx(8),ty(oy)+ty(8),tx(18),0,Math.PI*2);ctx.fill();
    // Core
    ctx.shadowColor='#00ff88'; ctx.shadowBlur=ty(12+Math.sin(o.t*2)*4);
    ctx.fillStyle='#00ff88cc';
    ctx.beginPath();ctx.arc(tx(ox)+tx(8),ty(oy)+ty(8),tx(8),0,Math.PI*2);ctx.fill();
    // Inner light
    ctx.fillStyle='#aaffdd';
    ctx.beginPath();ctx.arc(tx(ox)+tx(6),ty(oy)+ty(6),tx(3),0,Math.PI*2);ctx.fill();
    ctx.shadowBlur=0;
    // $ symbol
    ctx.fillStyle='#003322'; ctx.font=`bold ${ty(9)}px Rajdhani`;
    ctx.textAlign='center';ctx.fillText('$',tx(ox)+tx(8),ty(oy)+ty(11));ctx.textAlign='left';
    ctx.restore();
  }
}

// ─── BULLETS ──────────────────────────────────────
function drawBullets(){
  for(let b of bullets){
    const bx=b.x-scroll;
    if(bx<-20||bx>W()+20) continue;
    ctx.save();
    ctx.shadowColor=b.color; ctx.shadowBlur=ty(10);
    ctx.fillStyle=b.color;
    if(b.owner==='player'){
      // Energy bolt — elongated
      ctx.save();
      const ang=Math.atan2(b.vy,b.vx);
      ctx.translate(tx(bx),ty(b.y));
      ctx.rotate(ang);
      ctx.fillRect(-tx(12),-ty(3),tx(16),ty(6));
      ctx.fillStyle='#ffffff88';
      ctx.fillRect(-tx(8),-ty(1.5),tx(10),ty(3));
      ctx.restore();
    } else if(b.owner==='boss'){
      // Dark orb with corruption
      ctx.beginPath();ctx.arc(tx(bx),ty(b.y),tx(6),0,Math.PI*2);ctx.fill();
      ctx.fillStyle='#000000aa';
      ctx.beginPath();ctx.arc(tx(bx)-tx(2),ty(b.y)-ty(2),tx(2),0,Math.PI*2);ctx.fill();
    } else {
      ctx.fillRect(tx(bx)-tx(8),ty(b.y)-ty(2.5),tx(12),ty(5));
    }
    ctx.shadowBlur=0;
    ctx.restore();
  }
}

// ─── PARTICLES ─────────────────────────────────────
function drawParticles(){
  for(let p of particles){
    ctx.save();
    ctx.globalAlpha=p.a*0.9;
    ctx.fillStyle=p.color;
    ctx.shadowColor=p.color; ctx.shadowBlur=ty(4);
    ctx.beginPath();ctx.arc(tx(p.x),ty(p.y),ty(p.size)*0.5,0,Math.PI*2);ctx.fill();
    ctx.shadowBlur=0;
    ctx.restore();
  }
}

// ─── HUD — embedded in world, no frames ─────────────
function drawHUD(){
  ctx.save();
  ctx.font=`600 ${ty(11)}px Rajdhani`;

  // Faith bar — bottom left, just glowing line
  const hpFrac=P.hp/P.maxHp;
  const hbX=tx(18), hbY=H()-ty(28), hbW=tx(160), hbH=ty(6);

  // Track (invisible, no frame)
  ctx.fillStyle='#ffffff08';
  ctx.fillRect(hbX,hbY,hbW,hbH);
  // Fill
  const hbG=ctx.createLinearGradient(hbX,0,hbX+hbW,0);
  hbG.addColorStop(0,'#00aa44');hbG.addColorStop(0.5,'#00ff88');hbG.addColorStop(1,'#44ffaa');
  ctx.fillStyle=hbG;
  ctx.shadowColor='#00ff88'; ctx.shadowBlur=ty(6);
  ctx.fillRect(hbX,hbY,hbW*hpFrac,hbH);
  ctx.shadowBlur=0;
  // FAITH label, no box
  ctx.fillStyle='#00ff8866';
  ctx.fillText('FAITH',hbX,hbY-ty(4));

  // Lives — glowing hearts
  ctx.font=`${ty(13)}px Rajdhani`;
  let lx=hbX;
  for(let i=0;i<3;i++){
    ctx.fillStyle=i<lives?'#cc1111':'#220000';
    ctx.shadowColor=i<lives?'#ff0000':'transparent';
    ctx.shadowBlur=ty(6);
    ctx.fillText('♥',lx,H()-ty(36));
    lx+=tx(20);
  }
  ctx.shadowBlur=0;

  // Score — top right, glowing green
  const sc='$'+score.toLocaleString();
  ctx.font=`700 ${ty(18)}px Rajdhani`;
  ctx.textAlign='right';
  ctx.fillStyle='#00ff88';
  ctx.shadowColor='#00ff88'; ctx.shadowBlur=ty(8);
  ctx.fillText(sc,W()-tx(18),ty(28));
  ctx.shadowBlur=0; ctx.textAlign='left';

  // Boss bar — no frame, just a glowing strip at top center
  if(bossActive&&B.active){
    const bFrac=B.hp/B.maxHp;
    const bbW=W()*0.45, bbX=(W()-bbW)/2, bbY=ty(14), bbH=ty(5);
    ctx.fillStyle='#ff000011';ctx.fillRect(bbX,bbY,bbW,bbH);
    const bG=ctx.createLinearGradient(bbX,0,bbX+bbW,0);
    bG.addColorStop(0,'#880000');bG.addColorStop(0.5,'#ff2200');bG.addColorStop(1,'#ff4400');
    ctx.fillStyle=bG; ctx.shadowColor='#ff2200'; ctx.shadowBlur=ty(8);
    ctx.fillRect(bbX,bbY,bbW*bFrac,bbH); ctx.shadowBlur=0;
    // Boss name, no box, just glowing text
    ctx.font=`700 ${ty(10)}px Cinzel`;
    ctx.textAlign='center';
    const pulse=0.7+Math.sin(frame*0.12)*0.3;
    ctx.fillStyle=`rgba(255,${Math.floor(pulse*40)},0,${pulse})`;
    ctx.shadowColor='#ff0000'; ctx.shadowBlur=ty(6*pulse);
    ctx.fillText(`⚡ REKT — PHASE ${B.phase} ⚡`,W()/2,ty(10));
    ctx.shadowBlur=0; ctx.textAlign='left';

    // Phase indicator dots
    for(let pi=0;pi<3;pi++){
      const pdx=W()/2+(pi-1)*tx(18);
      ctx.fillStyle=pi<B.phase?'#ff2200':'#220000';
      ctx.shadowColor=pi<B.phase?'#ff0000':'transparent';
      ctx.shadowBlur=ty(4);
      ctx.beginPath();ctx.arc(pdx,ty(24),tx(4),0,Math.PI*2);ctx.fill();
    }
    ctx.shadowBlur=0;
  }

  // Progress ribbon — no bar, just glowing $ trail at bottom right
  if(!bossSpawned){
    const prog=Math.min(P.x/(LEVEL_W-900),1);
    ctx.font=`${ty(9)}px Rajdhani`;
    ctx.fillStyle='#00ff8833';
    ctx.textAlign='right';
    ctx.fillText('$PUMP → REKT',W()-tx(18),H()-ty(10));
    ctx.textAlign='left';
    // Tiny dots trail
    for(let d=0;d<20;d++){
      const active=d/20<prog;
      ctx.fillStyle=active?'#00ff8888':'#00ff8815';
      if(active){ctx.shadowColor='#00ff88';ctx.shadowBlur=ty(3);}
      ctx.beginPath();ctx.arc(W()-tx(18)-(19-d)*tx(8),H()-ty(18),ty(active?2.5:1.5),0,Math.PI*2);ctx.fill();
      ctx.shadowBlur=0;
    }
  }

  // Message overlay — world-embedded, no box
  if(msgTimer>0&&msgTitle){
    const fade=Math.min(msgTimer/40,1);
    ctx.globalAlpha=fade;
    ctx.textAlign='center';
    ctx.font=`900 ${ty(38)}px Cinzel`;
    ctx.fillStyle='#cc1111';
    ctx.shadowColor='#ff0000'; ctx.shadowBlur=ty(30);
    ctx.fillText(msgTitle,W()/2,H()*0.38);
    ctx.shadowBlur=0;
    if(msgSub){
      ctx.font=`600 ${ty(14)}px Rajdhani`;
      ctx.fillStyle='#00ff88';
      ctx.shadowColor='#00ff88'; ctx.shadowBlur=ty(10);
      ctx.fillText(msgSub,W()/2,H()*0.38+ty(38));
      ctx.shadowBlur=0;
    }
    ctx.textAlign='left';
    ctx.globalAlpha=1;
  }

  ctx.restore();
}

// ─── CHROMATIC ABERRATION (Phase 3) ─────────────────
function drawChromaticAberration(){
  if(!bossActive||B.phase<3) return;
  const amt=Math.floor(B.phase===3?3:0);
  if(amt===0) return;
  const imgData=ctx.getImageData(0,0,W(),H());
  const copy=new Uint8ClampedArray(imgData.data);
  const d=imgData.data;
  const stride=W()*4;
  for(let y=0;y<H();y++){
    for(let x=0;x<W();x++){
      const i=(y*W()+x)*4;
      const ri=Math.min(y*W()+(x+amt),W()*H()-1)*4;
      const bi=Math.max(y*W()+(x-amt),0)*4;
      d[i]=copy[ri]; // R offset right
      d[i+2]=copy[bi+2]; // B offset left
    }
  }
  ctx.putImageData(imgData,0,0);
}

// ─── ACID OVERLAY (Phase 3) ──────────────────────────
function drawAcidOverlay(){
  if(!bossActive||B.phase<2) return;
  const alpha=(B.phase===3?0.08:0.04)+Math.sin(frame*0.05)*0.02;
  const ag=ctx.createLinearGradient(0,0,0,H());
  ag.addColorStop(0,'transparent');
  ag.addColorStop(0.6,'transparent');
  ag.addColorStop(1,`rgba(0,255,60,${alpha})`);
  ctx.fillStyle=ag; ctx.fillRect(0,0,W(),H());
}

// ─── VIGNETTE ────────────────────────────────────────
function drawVignette(){
  const vg=ctx.createRadialGradient(W()/2,H()/2,H()*0.25,W()/2,H()/2,H()*0.82);
  vg.addColorStop(0,'transparent');
  vg.addColorStop(1,'rgba(0,0,0,0.72)');
  ctx.fillStyle=vg; ctx.fillRect(0,0,W(),H());
}

// ─── MAIN RENDER ─────────────────────────────────────
function render(){
  ctx.save();
  // Screen shake
  if(shakeAmt>0.5){
    ctx.translate((Math.random()-.5)*shakeAmt,(Math.random()-.5)*shakeAmt);
  }

  drawBG();
  drawStars();
  drawFarBg();
  drawCathedralBg();
  drawMidBg();
  drawColumns();
  drawGround();
  drawOrbs();
  drawEnemies();
  if(B.active) drawBoss();
  drawBullets();
  drawPlayer();
  drawParticles();
  drawAcidOverlay();
  drawVignette();

  ctx.restore();

  // These go after restore (no shake on HUD)
  if(gameState==='play'||gameState==='dead'||gameState==='win') drawHUD();

  // Chromatic aberration last
  if(bossActive&&B.phase===3) drawChromaticAberration();
}

// ─── GAME LOOP ────────────────────────────────────────
function loop(){
  if(gameState!=='title'){ update(); render(); }
  requestAnimationFrame(loop);
}

// ─── TITLE SCREEN ANIMATION ───────────────────────────
const tbc = document.getElementById('titleBg');
const tctx = tbc.getContext('2d');
let tf=0;
function titleLoop(){
  tbc.width=window.innerWidth; tbc.height=window.innerHeight;
  tf++;
  const tw=tbc.width, th=tbc.height;
  tctx.clearRect(0,0,tw,th);
  // Particle rain of $ signs
  tctx.fillStyle='rgba(0,0,0,0.08)'; tctx.fillRect(0,0,tw,th);
  for(let i=0;i<12;i++){
    const px2=((i*173+tf*0.8)%tw);
    const py2=((i*137+tf*(0.4+i*0.05))%th);
    const a=0.1+Math.sin(tf*0.05+i)*0.07;
    tctx.globalAlpha=a;
    tctx.fillStyle= i%3===0?'#00ff44': i%3===1?'#cc0000':'#7700cc';
    tctx.font=`${12+i%8}px Rajdhani`;
    tctx.fillText(i%2===0?'$PUMP':'REKT',px2,py2);
  }
  // Candlelight effect
  for(let c=0;c<5;c++){
    const cf2=0.4+Math.sin(tf*0.07+c*1.3)*0.3;
    const cx2=(c+0.5)*(tw/5);
    const rg=tctx.createRadialGradient(cx2,th,0,cx2,th,th*0.5);
    rg.addColorStop(0,`rgba(180,80,0,${0.06*cf2})`);rg.addColorStop(1,'transparent');
    tctx.globalAlpha=1; tctx.fillStyle=rg; tctx.fillRect(0,0,tw,th);
  }
  tctx.globalAlpha=1;
  requestAnimationFrame(titleLoop);
}
titleLoop();

// ─── START ────────────────────────────────────────────
document.getElementById('startBtn').addEventListener('click',()=>{
  document.getElementById('title').style.display='none';
  document.getElementById('mctrl').style.display='';
  buildLevel();
  loop();
});
loop();
</script>
</body>
</html>
GAMEEOF
echo "Done
{
  "returncode" : 0,
  "stdout" : "Done\n",
  "stderr" : ""
}