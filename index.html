<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>Fighter</title>
<style>
  *{margin:0;padding:0;box-sizing:border-box}
  html,body{width:100%;height:100%;background:#1a1410;overflow:hidden;
    touch-action:none;-webkit-user-select:none;user-select:none;
    font-family:system-ui,-apple-system,sans-serif}
  #wrap{position:fixed;inset:0;display:flex;align-items:center;justify-content:center}
  canvas{display:block;max-width:100%;max-height:100%;touch-action:none;
    image-rendering:pixelated;image-rendering:crisp-edges}
  #loading{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;
    color:#c9a876;font-size:18px;background:#1a1410;z-index:10}
</style>
</head>
<body>
<div id="wrap"><canvas id="game" width="960" height="540"></canvas></div>
<div id="loading">Loading…</div>
<script>
(() => {
'use strict';

/* ============================================================
   CONSTANTS
   ============================================================ */
const W = 960, H = 540;
const FPS = 60, TICK = 1000 / FPS;
let GROUND = 420;

const clamp = (v,a,b)=> v<a?a:v>b?b:v;
const rand  = (a,b)=> a+Math.random()*(b-a);
const aabb  = (a,b)=> a.x<b.x+b.w && a.x+a.w>b.x && a.y<b.y+b.h && a.y+a.h>b.y;

/* ============================================================
   CANVAS + TOP-LEVEL STATE  (declared EARLY so input handlers
   registered below can safely reference them)
   ============================================================ */
const cvs = document.getElementById('game');
const ctx = cvs.getContext('2d');
ctx.imageSmoothingEnabled = false;

let state = 'loading';
let p1 = null, p2 = null;
let koTimer = 0;
let winner = null;

/* ============================================================
   AUDIO (synthesized)
   ============================================================ */
let AC=null, noiseBuf=null;
function ac(){ if(!AC) AC=new (window.AudioContext||window.webkitAudioContext)(); return AC; }
function getNoise(){
  const a=ac();
  if(!noiseBuf){
    noiseBuf=a.createBuffer(1,a.sampleRate,a.sampleRate);
    const d=noiseBuf.getChannelData(0);
    for(let i=0;i<d.length;i++) d[i]=Math.random()*2-1;
  }
  return noiseBuf;
}
function noise(dur,freq,q,gain,type='bandpass'){
  const a=ac(),t=a.currentTime;
  const src=a.createBufferSource(); src.buffer=getNoise();
  const f=a.createBiquadFilter(); f.type=type; f.frequency.value=freq; f.Q.value=q;
  const g=a.createGain();
  g.gain.setValueAtTime(gain,t);
  g.gain.exponentialRampToValueAtTime(0.0001,t+dur);
  src.connect(f); f.connect(g); g.connect(a.destination);
  src.start(t); src.stop(t+dur+0.03);
}
function tone(freq,dur,type='sine',gain=0.2,slideTo=null,delay=0){
  const a=ac(),t=a.currentTime+delay;
  const o=a.createOscillator(); o.type=type;
  o.frequency.setValueAtTime(freq,t);
  if(slideTo) o.frequency.exponentialRampToValueAtTime(Math.max(20,slideTo),t+dur);
  const g=a.createGain();
  g.gain.setValueAtTime(0.0001,t);
  g.gain.exponentialRampToValueAtTime(gain,t+0.008);
  g.gain.exponentialRampToValueAtTime(0.0001,t+dur);
  o.connect(g); g.connect(a.destination);
  o.start(t); o.stop(t+dur+0.03);
}
const SFX = {
  whoosh(){ noise(0.12,1400,1.2,0.07); },
  jab(){ noise(0.07,2400,2,0.11); tone(200,0.06,'square',0.07,100); },
  heavy(){ noise(0.17,900,1.4,0.16); tone(130,0.15,'sine',0.17,50); },
  hit(){ noise(0.14,700,1.2,0.15); tone(95,0.14,'sine',0.16,42); },
  charge(){ tone(160,0.55,'sawtooth',0.045,800); noise(0.55,420,3,0.035); },
  beam(){ tone(110,0.45,'sawtooth',0.11,850); noise(0.45,1900,1,0.075); },
  boom(){ noise(0.55,300,1,0.22); tone(70,0.45,'sine',0.22,26); },
  transform(){ tone(120,0.4,'sawtooth',0.07,600); tone(300,0.5,'triangle',0.06,1200,0.15); noise(0.6,500,2,0.05); },
  ko(){ tone(460,0.8,'square',0.13,80); tone(215,1.1,'sawtooth',0.09,40,0.05); noise(0.75,260,1,0.14); },
  round(){ tone(520,0.09,'square',0.05); tone(780,0.12,'square',0.05,null,0.08); },
  select(){ tone(700,0.07,'square',0.06); tone(1050,0.1,'square',0.05,null,0.06); }
};

/* ============================================================
   ASSETS
   ============================================================ */
const ASSETS = {
  gojo:     { src:'gojo.png',      canvas:null, ready:false },
  gokuBase: { src:'goku_base.png', canvas:null, ready:false },
  gokuSsj:  { src:'goku_ssj.png',  canvas:null, ready:false },
  bg:       { src:'bg.png',        canvas:null, ready:false }
};

function removeWhiteBackground(img){
  const c = document.createElement('canvas');
  c.width = img.width; c.height = img.height;
  const cx = c.getContext('2d');
  cx.drawImage(img, 0, 0);
  const imageData = cx.getImageData(0, 0, c.width, c.height);
  const d = imageData.data;
  const w = c.width, h = c.height;

  const bgR = d[0], bgG = d[1], bgB = d[2];
  const tol = 30;

  function isBg(x, y){
    const i = (y*w + x)*4;
    if (d[i+3] < 50) return false;
    return Math.abs(d[i]-bgR) < tol
        && Math.abs(d[i+1]-bgG) < tol
        && Math.abs(d[i+2]-bgB) < tol;
  }

  const visited = new Uint8Array(w*h);
  const stack = [];

  for (let x=0; x<w; x++){
    if (isBg(x,0)) stack.push(x,0);
    if (isBg(x,h-1)) stack.push(x,h-1);
  }
  for (let y=0; y<h; y++){
    if (isBg(0,y)) stack.push(0,y);
    if (isBg(w-1,y)) stack.push(w-1,y);
  }

  while (stack.length){
    const y = stack.pop();
    const x = stack.pop();
    const idx = y*w + x;
    if (visited[idx]) continue;
    if (!isBg(x,y)) continue;
    visited[idx] = 1;
    d[idx*4+3] = 0;
    if (x>0)   stack.push(x-1,y);
    if (x<w-1) stack.push(x+1,y);
    if (y>0)   stack.push(x,y-1);
    if (y<h-1) stack.push(x,y+1);
  }

  cx.putImageData(imageData, 0, 0);
  return c;
}

function loadAll(){
  return new Promise(resolve => {
    const keys = Object.keys(ASSETS);
    let done = 0;
    keys.forEach(key => {
      const a = ASSETS[key];
      const img = new Image();
      img.onload = () => {
        a.canvas = (key === 'bg') ? img : removeWhiteBackground(img);
        a.ready = true;
        done++;
        if (done === keys.length) resolve();
      };
      img.onerror = () => {
        console.error('Failed to load', a.src);
        done++;
        if (done === keys.length) resolve();
      };
      img.src = a.src;
    });
  });
}

function computeGround(){
  const bg = ASSETS.bg.canvas;
  if (!bg) return;
  const scale = Math.max(W/bg.width, H/bg.height);
  const dh = bg.height * scale;
  const oy = (H - dh) / 2;
  GROUND = 0.72 * dh + oy;
}

/* ============================================================
   ATTACK DATA
   ============================================================ */
const PUNCHES = [
  { idx:0, startup:4, active:3, recovery:8,  dmg:5,  reach:70, top:145, h:50, kb:2, hitstun:12, meter:12, lunge:3, sfx:'jab' },
  { idx:1, startup:4, active:3, recovery:9,  dmg:7,  reach:80, top:145, h:55, kb:3, hitstun:14, meter:14, lunge:5, sfx:'jab' },
  { idx:2, startup:5, active:4, recovery:10, dmg:9,  reach:75, top:135, h:60, kb:4, hitstun:16, meter:16, lunge:4, sfx:'heavy' },
  { idx:3, startup:6, active:5, recovery:16, dmg:13, reach:80, top:160, h:80, kb:5, up:8, hitstun:22, meter:20, lunge:2, sfx:'heavy' }
];

const SPECIAL_BLAST = {
  isSpecial:true,
  projectileType:'purple',
  frameDurations:[17,17,23,16],
  dmg:20, kb:7, hitstun:26
};

const SPECIAL_TRANSFORM = {
  isTransform:true,
  frameDurations:[16,16,18,25]
};

const SPECIAL_ULTIMATE = {
  isSpecial:true,
  projectileType:'golden',
  frameDurations:[18,18,25,16],
  dmg:34, kb:11, hitstun:30
};

/* ============================================================
   FX POOLS
   ============================================================ */
const particles = [];
const rings = [];
const projectiles = [];
let shakeAmt = 0, flashAmt = 0;

function shake(n){ shakeAmt = Math.max(shakeAmt, n); }

function spawnHitSpark(x, y, color, power){
  const n = 10 + power*2;
  for (let i=0;i<n;i++){
    const a = rand(0, Math.PI*2);
    const sp = rand(2, 6+power);
    particles.push({
      x, y, vx:Math.cos(a)*sp, vy:Math.sin(a)*sp-1,
      life: 14+rand(0,10), max:24,
      color: Math.random()<0.4 ? '#ffffff' : color,
      size: rand(2,5), grav:0.16, type:'spark'
    });
  }
  rings.push({ x, y, r:6, maxR:36+power*6, life:12, max:12, color, w:4 });
}

function bigBurst(x, y, color){
  for (let i=0;i<44;i++){
    const a = rand(0, Math.PI*2), sp = rand(3,13);
    particles.push({
      x, y, vx:Math.cos(a)*sp, vy:Math.sin(a)*sp,
      life: 22+rand(0,18), max:40,
      color: Math.random()<0.35 ? '#ffffff' : (Math.random()<0.5 ? color : '#fff8d0'),
      size: rand(3,9), grav:0.12, type:'spark'
    });
  }
  rings.push({ x, y, r:10, maxR:150, life:22, max:22, color:'#ffffff', w:7 });
  rings.push({ x, y, r:6,  maxR:100, life:16, max:16, color, w:5 });
}

function updateFX(){
  for (let i=particles.length-1;i>=0;i--){
    const p = particles[i];
    p.life--;
    if (p.life <= 0){ particles.splice(i,1); continue; }
    p.vy += p.grav; p.x += p.vx; p.y += p.vy;
  }
  for (let i=rings.length-1;i>=0;i--){
    const r = rings[i];
    r.life--;
    r.r += (r.maxR - r.r) * 0.22;
    if (r.life <= 0) rings.splice(i,1);
  }
}

/* ============================================================
   PROJECTILE
   ============================================================ */
class Projectile {
  constructor(owner, type){
    this.owner = owner;
    this.opp = owner.opponent;
    this.type = type;
    this.dir = owner.facing;
    this.x = owner.x + this.dir * 50;
    this.y = GROUND - owner.y - 100;
    this.vx = this.dir * (type === 'golden' ? 16 : 13);
    this.w = type === 'golden' ? 160 : 80;
    this.h = type === 'golden' ? 80 : 50;
    this.dmg = type === 'golden' ? SPECIAL_ULTIMATE.dmg : SPECIAL_BLAST.dmg;
    this.kb = type === 'golden' ? SPECIAL_ULTIMATE.kb : SPECIAL_BLAST.kb;
    this.hitstun = type === 'golden' ? SPECIAL_ULTIMATE.hitstun : SPECIAL_BLAST.hitstun;
    this.color = type === 'golden' ? '#fbbf24' : '#a855f7';
    this.colorLight = type === 'golden' ? '#fff8d0' : '#e9d5ff';
    this.life = 120;
    this.t = 0;
    this.dead = false;
  }
  update(){
    this.t++;
    this.x += this.vx;
    this.life--;

    if (this.t % 2 === 0){
      particles.push({
        x: this.x - this.dir * this.w * 0.35 + rand(-8,8),
        y: this.y + rand(-10,10),
        vx: -this.dir * rand(1,4),
        vy: rand(-1.5,1.5),
        life: 12, max:12,
        color: Math.random()<0.5 ? this.colorLight : this.color,
        size: rand(2,6), grav:0, type:'spark'
      });
    }

    const opp = this.opp;
    if (opp && !this.dead && opp.state !== 'ko'){
      const hb = { x: this.x - this.w/2, y: this.y - this.h/2, w: this.w, h: this.h };
      if (aabb(hb, opp.hurtbox())){
        opp.takeHit(this.owner, {
          dmg: this.dmg, kb: this.kb, hitstun: this.hitstun,
          up: this.type === 'golden' ? 10 : 6,
          sfx: 'boom', shake: this.type === 'golden' ? 16 : 10, meter: 0
        }, this.dir);
        bigBurst(this.x, this.y, this.color);
        shake(this.type === 'golden' ? 16 : 10);
        flashAmt = this.type === 'golden' ? 8 : 4;
        this.dead = true;
      }
    }
    if (this.life <= 0 || this.x < -150 || this.x > W+150) this.dead = true;
  }
}

/* ============================================================
   FIGHTER
   ============================================================ */
class Fighter {
  constructor(cfg){
    this.x = cfg.x;
    this.y = 0;
    this.vx = 0; this.vy = 0;
    this.onGround = true;
    this.facing = cfg.facing;
    this.charType = cfg.charType;
    this.form = 0;
    this.maxHp = 100; this.hp = 100; this.hpLag = 100;
    this.meter = 0; this.maxMeter = 100;
    this.state = 'idle';
    this.animT = 0;
    this.hurtFlash = 0;
    this.hitstun = 0;
    this.attack = null;
    this.moveDir = 0;
    this.isAI = !!cfg.isAI;
    this.opponent = null;
    this.koT = 0;
    this.comboCount = 0; this.comboTimer = 0;
    this.ai = { timer: 0, act: 'wait', atkCd: 0 };
  }

  hurtbox(){
    return { x: this.x - 32, y: GROUND - this.y - 150, w: 64, h: 150 };
  }

  attackbox(a){
    const dir = this.facing;
    const x = dir > 0 ? this.x + 15 : this.x - 15 - a.reach;
    return { x, y: GROUND - this.y - a.top, w: a.reach, h: a.h };
  }

  integrate(){
    if (!this.onGround) this.vy -= 0.9;
    this.y += this.vy;
    if (this.y <= 0){
      this.y = 0; this.vy = 0; this.onGround = true;
    } else this.onGround = false;

    this.x += this.vx;
    this.vx *= 0.82;
    if (Math.abs(this.vx) < 0.1) this.vx = 0;
    this.x = clamp(this.x, 50, W-50);
  }

  update(opp){
    this.animT++;
    if (this.hurtFlash > 0) this.hurtFlash--;

    if (this.state === 'ko'){
      this.koT++;
      this.integrate();
      return;
    }

    if (this.hitstun > 0){
      this.hitstun--;
      this.integrate();
      if (this.hitstun === 0){
        this.state = this.onGround ? 'idle' : 'hurt';
        this.animT = 0;
      }
      return;
    }

    if (this.attack){
      const a = this.attack;
      a.t++;

      if (a.data.frameDurations){
        a.animTimer++;
        const dur = a.data.frameDurations[a.animFrame] || 16;
        if (a.animTimer >= dur){
          a.animFrame++;
          a.animTimer = 0;

          if (a.animFrame === 2 && a.data.projectileType && !a.spawned){
            a.spawned = true;
            projectiles.push(new Projectile(this, a.data.projectileType));
            SFX.beam();
            shake(a.data.projectileType === 'golden' ? 10 : 6);
          }

          if (a.animFrame >= 4){
            if (a.data.isTransform){
              this.form = 1;
              SFX.transform();
              shake(12);
              flashAmt = 10;
              bigBurst(this.x, GROUND - this.y - 100, '#fbbf24');
            }
            this.attack = null;
            this.state = 'idle';
            this.animT = 0;
          }
        }
      } else {
        const p = a.data;
        const total = p.startup + p.active + p.recovery;

        if (a.t > p.startup && a.t <= p.startup + p.active && !a.hit){
          const hb = this.attackbox(p);
          const ub = opp.hurtbox();
          if (opp.state !== 'ko' && aabb(hb, ub)){
            a.hit = true;
            const formBonus = (this.charType === 'goku' && this.form === 1) ? 1.5 : 1;
            opp.takeHit(this, {
              dmg: Math.round(p.dmg * formBonus),
              kb: p.kb * formBonus,
              hitstun: p.hitstun,
              up: p.up || 0,
              sfx: p.sfx,
              shake: 3 + p.idx * 2,
              meter: 0
            });
          }
        }

        if (a.t >= total){
          this.attack = null;
          this.state = 'idle';
          this.animT = 0;
        }
      }
      this.integrate();
      return;
    }

    if (this.moveDir !== 0){
      this.x += this.moveDir * 3.2;
      this.x = clamp(this.x, 50, W-50);
    }
    this.integrate();

    if (this.state === 'hurt' && this.hitstun === 0) this.state = 'idle';

    if (this.onGround) this.facing = (opp.x >= this.x) ? 1 : -1;
    if (!this.onGround) this.state = 'jump';
    else if (this.state !== 'hurt') this.state = this.moveDir !== 0 ? 'walk' : 'idle';
  }

  takeHit(attacker, a, dirOverride){
    if (this.state === 'ko') return;
    const dir = dirOverride !== undefined ? dirOverride : (Math.sign(this.x - attacker.x) || 1);

    this.hp -= a.dmg;
    this.hurtFlash = 6;
    this.vx = dir * a.kb;
    if (a.up){ this.vy = a.up; this.onGround = false; }
    this.hitstun = a.hitstun;
    this.state = 'hurt';
    this.animT = 0;
    this.attack = null;

    (SFX[a.sfx] || SFX.hit)();
    const sparkColor = attacker.charType === 'gojo' ? '#a855f7' :
                       (attacker.form === 1 ? '#fbbf24' : '#f97316');
    spawnHitSpark(this.x - dir*15, GROUND - this.y - 100, sparkColor, a.dmg * 0.5);
    shake(a.shake || 3);

    const gainMul = (attacker.charType === 'goku' && attacker.form === 1) ? 2 : 1;
    if (a.meter) attacker.meter = Math.min(attacker.maxMeter, attacker.meter + a.meter * gainMul);
    this.meter = Math.min(this.maxMeter, this.meter + 6);

    attacker.comboCount++;
    attacker.comboTimer = 70;

    if (this.hp <= 0){
      this.hp = 0;
      this.knockOut(dir);
    }
  }

  knockOut(dir){
    this.state = 'ko';
    this.koT = 0;
    this.hitstun = 0;
    this.attack = null;
    this.vx = dir * 4.5;
    this.vy = 7;
    this.onGround = false;
    SFX.ko();
    bigBurst(this.x, GROUND - this.y - 80, this.charType === 'gojo' ? '#a855f7' : '#fbbf24');
    shake(16);
    flashAmt = 10;
    onKO(this);
  }
}

/* ============================================================
   ACTIONS
   ============================================================ */
function startPunch(f, idx){
  const p = PUNCHES[idx];
  f.attack = { data:p, t:0, hit:false };
  f.state = 'punch';
  f.animT = 0;
  f.moveDir = 0;
  f.vx = f.facing * p.lunge;
  SFX.whoosh();
}

function startSpecial(f){
  if (f.meter < 100) return;
  if (f.attack || f.hitstun > 0 || f.state === 'ko') return;

  f.meter = 0;
  let data;
  if (f.charType === 'gojo'){
    data = SPECIAL_BLAST;
  } else if (f.charType === 'goku'){
    data = f.form === 0 ? SPECIAL_TRANSFORM : SPECIAL_ULTIMATE;
  }
  f.attack = { data, t:0, hit:true, animFrame:0, animTimer:0, spawned:false };
  f.state = 'special';
  f.animT = 0;
  f.moveDir = 0;
  f.vx = 0;

  SFX.charge();
}

/* ============================================================
   AI
   ============================================================ */
function updateAI(f, opp){
  if (f.hitstun > 0 || f.state === 'ko') return;

  const dx = opp.x - f.x;
  const dist = Math.abs(dx);
  const dir = Math.sign(dx) || 1;

  if (f.attack && f.attack.data.idx !== undefined){
    const a = f.attack.data;
    if (a.idx < 3 && f.attack.t > a.startup + a.active && Math.random() < 0.7){
      startPunch(f, a.idx + 1);
    }
    return;
  }

  if (f.attack) return;

  f.ai.timer--;
  if (f.ai.timer <= 0){
    f.ai.timer = 14 + Math.floor(Math.random()*22);

    if (f.meter >= 100){
      if (f.charType === 'gojo'){
        if (dist > 130) f.ai.act = 'special';
        else f.ai.act = 'approach';
      } else if (f.form === 0){
        if (dist > 90) f.ai.act = 'special';
        else f.ai.act = 'approach';
      } else {
        if (dist > 130) f.ai.act = 'special';
        else f.ai.act = 'attack';
      }
    } else if (dist > 160){
      f.ai.act = Math.random() < 0.85 ? 'approach' : 'wait';
    } else if (dist > 95){
      f.ai.act = Math.random() < 0.7 ? 'approach' : 'wait';
    } else {
      const r = Math.random();
      f.ai.act = r < 0.72 ? 'attack' : (r < 0.9 ? 'retreat' : 'approach');
    }
  }

  f.moveDir = 0;

  switch (f.ai.act){
    case 'approach': f.moveDir = dir; break;
    case 'retreat':  f.moveDir = -dir; break;
    case 'wait':     break;
    case 'attack':
      if (dist < 105) startPunch(f, 0);
      else f.moveDir = dir;
      break;
    case 'special':
      if (f.meter >= 100) startSpecial(f);
      f.ai.act = 'wait';
      break;
  }
}

/* ============================================================
   INPUT  (all state/cvs is declared at the top now — safe)
   ============================================================ */
const TOUCH = {
  joystick: { pointerId:null, baseX:0, baseY:0, curX:0, curY:0, active:false },
  punch:    { pressed:false, pointerId:null },
  special:  { pressed:false, pointerId:null }
};
const JOYSTICK_ZONE_MAX_X = W / 2;
const JOYSTICK_MAX = 70;

const PUNCH_BTN = { cx: 850, cy: 440, r: 58 };
const SPECIAL_BTN = { cx: 720, cy: 455, r: 52 };

const CARD_GOJO = { x: 150, y: 120, w: 300, h: 400 };
const CARD_GOKU = { x: 510, y: 120, w: 300, h: 400 };

let punchBuffer = 0;
let specialBuffer = 0;

function toCanvas(e){
  const r = cvs.getBoundingClientRect();
  return {
    x: (e.clientX - r.left) / r.width * W,
    y: (e.clientY - r.top) / r.height * H
  };
}
function distTo(p, c){
  const dx = p.x - c.cx, dy = p.y - c.cy;
  return Math.sqrt(dx*dx + dy*dy);
}

cvs.addEventListener('pointerdown', e => {
  e.preventDefault();
  if (!AC) ac();
  const p = toCanvas(e);

  if (state === 'menu'){
    if (p.x >= CARD_GOJO.x && p.x <= CARD_GOJO.x + CARD_GOJO.w &&
        p.y >= CARD_GOJO.y && p.y <= CARD_GOJO.y + CARD_GOJO.h){
      SFX.select();
      startFight('gojo');
    } else if (p.x >= CARD_GOKU.x && p.x <= CARD_GOKU.x + CARD_GOKU.w &&
               p.y >= CARD_GOKU.y && p.y <= CARD_GOKU.y + CARD_GOKU.h){
      SFX.select();
      startFight('goku');
    }
    return;
  }

  if (state !== 'fight') return;

  if (distTo(p, PUNCH_BTN) < PUNCH_BTN.r){
    TOUCH.punch.pressed = true;
    TOUCH.punch.pointerId = e.pointerId;
  } else if (distTo(p, SPECIAL_BTN) < SPECIAL_BTN.r){
    TOUCH.special.pressed = true;
    TOUCH.special.pointerId = e.pointerId;
    specialBuffer = 1;
  } else if (p.x < JOYSTICK_ZONE_MAX_X){
    TOUCH.joystick.pointerId = e.pointerId;
    TOUCH.joystick.baseX = p.x;
    TOUCH.joystick.baseY = p.y;
    TOUCH.joystick.curX = p.x;
    TOUCH.joystick.curY = p.y;
    TOUCH.joystick.active = true;
  }
});

cvs.addEventListener('pointermove', e => {
  if (e.pointerId !== TOUCH.joystick.pointerId) return;
  if (!TOUCH.joystick.active) return;
  const p = toCanvas(e);
  const dx = p.x - TOUCH.joystick.baseX;
  const dy = p.y - TOUCH.joystick.baseY;
  const dist = Math.sqrt(dx*dx + dy*dy);
  if (dist > JOYSTICK_MAX){
    TOUCH.joystick.curX = TOUCH.joystick.baseX + dx/dist * JOYSTICK_MAX;
    TOUCH.joystick.curY = TOUCH.joystick.baseY + dy/dist * JOYSTICK_MAX;
  } else {
    TOUCH.joystick.curX = p.x;
    TOUCH.joystick.curY = p.y;
  }
});

function releasePointer(e){
  if (e.pointerId === TOUCH.joystick.pointerId){
    TOUCH.joystick.active = false;
    TOUCH.joystick.pointerId = null;
  }
  if (e.pointerId === TOUCH.punch.pointerId){
    TOUCH.punch.pressed = false;
    TOUCH.punch.pointerId = null;
  }
  if (e.pointerId === TOUCH.special.pointerId){
    TOUCH.special.pressed = false;
    TOUCH.special.pointerId = null;
  }
}
cvs.addEventListener('pointerup', releasePointer);
cvs.addEventListener('pointercancel', releasePointer);

/* ============================================================
   GAME FLOW
   ============================================================ */
function startFight(playerChar){
  const aiChar = playerChar === 'gojo' ? 'goku' : 'gojo';
  p1 = new Fighter({ x: 280, facing: 1,  charType: playerChar, isAI: false });
  p2 = new Fighter({ x: 680, facing: -1, charType: aiChar,     isAI: true  });
  p1.opponent = p2;
  p2.opponent = p1;
  state = 'fight';
  winner = null;
  koTimer = 0;
  particles.length = 0;
  rings.length = 0;
  projectiles.length = 0;
  punchBuffer = 0;
  specialBuffer = 0;
  TOUCH.joystick.active = false;
  TOUCH.punch.pressed = false;
  TOUCH.special.pressed = false;
  SFX.round();
}

function onKO(loser){
  state = 'ko';
  koTimer = 180;
  winner = (loser === p1) ? p2 : p1;
}

function backToMenu(){
  state = 'menu';
  p1 = null; p2 = null;
  particles.length = 0;
  rings.length = 0;
  projectiles.length = 0;
}

/* ============================================================
   UPDATE
   ============================================================ */
function update(){
  shakeAmt *= 0.88;
  if (shakeAmt < 0.3) shakeAmt = 0;
  if (flashAmt > 0) flashAmt--;

  if (state === 'fight'){
    let moveDir = 0;
    if (TOUCH.joystick.active){
      const dx = TOUCH.joystick.curX - TOUCH.joystick.baseX;
      if (Math.abs(dx) > 15) moveDir = Math.sign(dx);
    }

    if (p1 && p1.state !== 'ko' && p1.hitstun <= 0){
      p1.moveDir = moveDir;
    }

    if (TOUCH.punch.pressed){
      punchBuffer = Math.min(punchBuffer + 1, 4);
    }

    if (punchBuffer > 0 && p1.state !== 'ko' && p1.hitstun <= 0){
      if (!p1.attack){
        startPunch(p1, 0);
        punchBuffer--;
      } else if (p1.attack.data.idx !== undefined
                 && p1.attack.data.idx < 3
                 && p1.attack.t > p1.attack.data.startup + p1.attack.data.active){
        startPunch(p1, p1.attack.data.idx + 1);
        punchBuffer--;
      }
    }

    if (specialBuffer > 0 && p1.state !== 'ko' && p1.hitstun <= 0){
      if (p1.meter >= 100 && !p1.attack){
        startSpecial(p1);
        specialBuffer = 0;
      } else if (p1.meter >= 100 && p1.attack
                 && p1.attack.data.idx !== undefined
                 && p1.attack.t > p1.attack.data.startup + p1.attack.data.active){
        startSpecial(p1);
        specialBuffer = 0;
      } else if (p1.meter < 100){
        specialBuffer = 0;
      }
    }

    if (p2) updateAI(p2, p1);

    if (p1) p1.update(p2);
    if (p2) p2.update(p1);

    if (p1 && p2 && p1.state !== 'ko' && p2.state !== 'ko'){
      const dx = p2.x - p1.x;
      const minDist = 56;
      if (Math.abs(dx) < minDist){
        const push = (minDist - Math.abs(dx)) * 0.5 * (dx >= 0 ? 1 : -1);
        p1.x = clamp(p1.x - push, 50, W-50);
        p2.x = clamp(p2.x + push, 50, W-50);
      }
    }

    for (const f of [p1, p2]){
      if (!f) continue;
      if (f.comboTimer > 0){
        f.comboTimer--;
        if (f.comboTimer === 0) f.comboCount = 0;
      }
      f.hpLag += (f.hp - f.hpLag) * 0.08;
    }
  } else if (state === 'ko'){
    if (p1) p1.update(p2);
    if (p2) p2.update(p1);
    koTimer--;
    if (koTimer <= 0){
      backToMenu();
    }
  }

  for (const pr of projectiles) pr.update();
  for (let i = projectiles.length-1; i >= 0; i--){
    if (projectiles[i].dead) projectiles.splice(i,1);
  }

  updateFX();
}

/* ============================================================
   RENDER
   ============================================================ */
function drawBackground(){
  const bg = ASSETS.bg.canvas;
  if (!bg){
    ctx.fillStyle = '#2a2018';
    ctx.fillRect(0,0,W,H);
    return;
  }
  const scale = Math.max(W/bg.width, H/bg.height);
  const dw = bg.width * scale;
  const dh = bg.height * scale;
  const ox = (W - dw) / 2;
  const oy = (H - dh) / 2;
  ctx.drawImage(bg, ox, oy, dw, dh);

  const gg = ctx.createLinearGradient(0, GROUND-2, 0, GROUND+8);
  gg.addColorStop(0, 'rgba(0,0,0,0)');
  gg.addColorStop(0.5, 'rgba(0,0,0,0.25)');
  gg.addColorStop(1, 'rgba(0,0,0,0)');
  ctx.fillStyle = gg;
  ctx.fillRect(0, GROUND-2, W, 10);
}

function getSheetKey(f){
  if (f.charType === 'gojo') return 'gojo';
  return f.form === 1 ? 'gokuSsj' : 'gokuBase';
}

function getFrame(f){
  const st = f.state;
  if (st === 'idle') return [0,1][Math.floor(f.animT/24) % 2];
  if (st === 'walk') return [2,3][Math.floor(f.animT/8) % 2];
  if (st === 'jump') return 2;
  if (st === 'punch' && f.attack && f.attack.data.idx !== undefined) return 4 + f.attack.data.idx;
  if (st === 'special' && f.attack) return 8 + Math.min(f.attack.animFrame, 3);
  if (st === 'hurt') return f.animT < 8 ? 12 : 13;
  if (st === 'ko') return f.koT < 25 ? 14 : 15;
  return 0;
}

function drawFighter(f){
  ctx.save();
  ctx.globalAlpha = 0.35 * clamp(1 - f.y/300, 0.15, 1);
  ctx.fillStyle = '#000';
  ctx.beginPath();
  ctx.ellipse(f.x, GROUND + 5, 34, 8, 0, 0, 7);
  ctx.fill();
  ctx.restore();

  const key = getSheetKey(f);
  const a = ASSETS[key];
  if (!a || !a.ready){
    ctx.fillStyle = f.charType === 'gojo' ? '#3a2a5a' : '#c85a1a';
    ctx.fillRect(f.x - 26, GROUND - f.y - 150, 52, 150);
    return;
  }

  const frame = getFrame(f);
  const cols = 4, rows = 4;
  const cw = a.canvas.width / cols;
  const ch = a.canvas.height / rows;
  const col = frame % cols;
  const row = Math.floor(frame / cols);

  const scale = 1.5;
  const dw = cw * scale;
  const dh = ch * scale;
  const feetY = GROUND - f.y;

  ctx.save();
  ctx.translate(f.x, feetY);
  ctx.scale(f.facing, 1);
  ctx.drawImage(a.canvas, col*cw, row*ch, cw, ch,
    -dw/2, -dh * 0.92, dw, dh);

  if (f.hurtFlash > 0){
    ctx.globalCompositeOperation = 'source-atop';
    ctx.fillStyle = `rgba(255,255,255,${f.hurtFlash / 10})`;
    ctx.fillRect(-dw/2, -dh * 0.92, dw, dh);
    ctx.globalCompositeOperation = 'source-over';
  }
  ctx.restore();
}

function drawProjectiles(){
  for (const p of projectiles){
    for (let i = 0; i < 6; i++){
      const a = 1 - i/6;
      ctx.globalAlpha = a * 0.4;
      ctx.fillStyle = i < 2 ? p.colorLight : p.color;
      ctx.beginPath();
      ctx.ellipse(p.x - p.dir*(i*12), p.y, p.w*0.35*a + 4, p.h*0.35*a + 3, 0, 0, 7);
      ctx.fill();
    }
    ctx.globalAlpha = 1;

    const g = ctx.createRadialGradient(p.x, p.y, 2, p.x, p.y, p.w*0.85);
    g.addColorStop(0, p.colorLight);
    g.addColorStop(0.4, p.color);
    g.addColorStop(1, 'rgba(0,0,0,0)');
    ctx.fillStyle = g;
    ctx.beginPath();
    ctx.ellipse(p.x, p.y, p.w*0.8, p.h*0.95, 0, 0, 7);
    ctx.fill();

    ctx.fillStyle = '#ffffff';
    ctx.beginPath();
    ctx.ellipse(p.x, p.y, p.w*0.32, p.h*0.36, 0, 0, 7);
    ctx.fill();
  }
}

function drawFX(){
  for (const r of rings){
    const p = r.life / r.max;
    ctx.save();
    ctx.globalAlpha = p * 0.85;
    ctx.strokeStyle = r.color;
    ctx.lineWidth = r.w * p;
    ctx.beginPath();
    ctx.arc(r.x, r.y, r.r, 0, 7);
    ctx.stroke();
    ctx.restore();
  }
  for (const p of particles){
    const a = clamp(p.life / p.max, 0, 1);
    ctx.globalAlpha = a;
    ctx.fillStyle = p.color;
    const s = p.size * (0.4 + a*0.6);
    ctx.fillRect(p.x - s/2, p.y - s/2, s, s);
  }
  ctx.globalAlpha = 1;
}

/* ---------- HUD ---------- */
function drawBar(x, y, w, h, pct, lagPct, fillColor, flip){
  ctx.fillStyle = '#1a1410';
  ctx.fillRect(x - 3, y - 3, w + 6, h + 6);
  ctx.fillStyle = '#2a2018';
  ctx.fillRect(x, y, w, h);

  if (lagPct > pct){
    const lagW = w * lagPct;
    ctx.fillStyle = '#c94a3a';
    ctx.fillRect(flip ? x + w - lagW : x, y, lagW, h);
  }

  const barW = w * pct;
  ctx.fillStyle = fillColor;
  ctx.fillRect(flip ? x + w - barW : x, y, barW, h);

  ctx.strokeStyle = '#8b6f47';
  ctx.lineWidth = 2;
  ctx.strokeRect(x - 1, y - 1, w + 2, h + 2);
}

function drawHUD(){
  if (!p1 || !p2) return;
  const bw = 360, bh = 20, top = 24;

  const hp1pct = clamp(p1.hp / p1.maxHp, 0, 1);
  const hp1lag = clamp(p1.hpLag / p1.maxHp, 0, 1);
  let c1 = '#7eb96a';
  if (hp1pct < 0.25) c1 = '#c94a3a';
  else if (hp1pct < 0.5) c1 = '#d4a94a';
  drawBar(30, top, bw, bh, hp1pct, hp1lag, c1, false);

  const hp2pct = clamp(p2.hp / p2.maxHp, 0, 1);
  const hp2lag = clamp(p2.hpLag / p2.maxHp, 0, 1);
  let c2 = '#7eb96a';
  if (hp2pct < 0.25) c2 = '#c94a3a';
  else if (hp2pct < 0.5) c2 = '#d4a94a';
  drawBar(W - 30 - bw, top, bw, bh, hp2pct, hp2lag, c2, true);

  const mw = 240, mh = 9;
  const m1pct = clamp(p1.meter / p1.maxMeter, 0, 1);
  const m2pct = clamp(p2.meter / p2.maxMeter, 0, 1);

  drawBar(30, top + bh + 8, mw, mh, m1pct, m1pct, '#e8a838', false);
  drawBar(W - 30 - mw, top + bh + 8, mw, mh, m2pct, m2pct, '#e8a838', true);

  ctx.font = 'bold 15px system-ui, sans-serif';
  ctx.textAlign = 'left';
  ctx.fillStyle = '#f5e6c8';
  ctx.fillText(p1.charType.toUpperCase() + (p1.form === 1 ? ' SSJ' : ''), 32, top + bh + 40);

  ctx.textAlign = 'right';
  ctx.fillStyle = '#f5e6c8';
  ctx.fillText(p2.charType.toUpperCase() + (p2.form === 1 ? ' SSJ' : ''), W - 32, top + bh + 40);

  for (const [f, side] of [[p1, 0], [p2, 1]]){
    if (f.comboCount >= 2 && f.comboTimer > 0){
      const a = clamp(f.comboTimer / 70, 0, 1);
      ctx.save();
      ctx.globalAlpha = a;
      ctx.font = 'bold 32px system-ui, sans-serif';
      ctx.textAlign = side ? 'right' : 'left';
      ctx.fillStyle = '#f5e6c8';
      const x = side ? W - 40 : 40;
      ctx.strokeStyle = '#1a1410';
      ctx.lineWidth = 5;
      ctx.strokeText(f.comboCount + ' HIT', x, 150);
      ctx.fillText(f.comboCount + ' HIT', x, 150);
      ctx.restore();
    }
  }
}

/* ---------- Touch controls ---------- */
function drawTouchControls(){
  if (state !== 'fight') return;

  if (TOUCH.joystick.active){
    ctx.save();
    ctx.globalAlpha = 0.55;
    ctx.fillStyle = '#2a2018';
    ctx.beginPath();
    ctx.arc(TOUCH.joystick.baseX, TOUCH.joystick.baseY, JOYSTICK_MAX, 0, 7);
    ctx.fill();
    ctx.strokeStyle = '#8b6f47';
    ctx.lineWidth = 3;
    ctx.stroke();

    ctx.globalAlpha = 0.85;
    ctx.fillStyle = '#f5e6c8';
    ctx.beginPath();
    ctx.arc(TOUCH.joystick.curX, TOUCH.joystick.curY, 28, 0, 7);
    ctx.fill();
    ctx.restore();
  } else {
    ctx.save();
    ctx.globalAlpha = 0.18;
    ctx.strokeStyle = '#f5e6c8';
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.arc(140, 420, JOYSTICK_MAX, 0, 7);
    ctx.stroke();
    ctx.restore();
  }

  ctx.save();
  ctx.globalAlpha = TOUCH.punch.pressed ? 0.95 : 0.75;
  ctx.fillStyle = '#5a3a1a';
  ctx.beginPath();
  ctx.arc(PUNCH_BTN.cx, PUNCH_BTN.cy, PUNCH_BTN.r, 0, 7);
  ctx.fill();
  ctx.strokeStyle = '#f5e6c8';
  ctx.lineWidth = 3;
  ctx.stroke();

  ctx.fillStyle = '#f5e6c8';
  ctx.font = 'bold 20px system-ui, sans-serif';
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';
  ctx.fillText('HIT', PUNCH_BTN.cx, PUNCH_BTN.cy);
  ctx.restore();

  const meterFull = p1 && p1.meter >= 100;
  ctx.save();
  ctx.globalAlpha = TOUCH.special.pressed ? 0.95 : (meterFull ? 0.95 : 0.5);
  ctx.fillStyle = meterFull ? '#8b6f47' : '#3a2a18';
  ctx.beginPath();
  ctx.arc(SPECIAL_BTN.cx, SPECIAL_BTN.cy, SPECIAL_BTN.r, 0, 7);
  ctx.fill();
  ctx.strokeStyle = meterFull ? '#fbbf24' : '#8b6f47';
  ctx.lineWidth = meterFull ? 4 : 3;
  ctx.stroke();

  let label = 'SP';
  if (p1){
    if (p1.charType === 'gojo') label = meterFull ? 'BLAST' : 'SP';
    else if (p1.form === 0) label = meterFull ? 'TRANS' : 'SP';
    else label = meterFull ? 'ULT' : 'SP';
  }

  ctx.fillStyle = meterFull ? '#f5e6c8' : '#8b6f47';
  ctx.font = 'bold 16px system-ui, sans-serif';
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';
  ctx.fillText(label, SPECIAL_BTN.cx, SPECIAL_BTN.cy);
  ctx.restore();
}

/* ---------- Menu ---------- */
function drawMenu(){
  drawBackground();

  ctx.fillStyle = 'rgba(26,20,16,0.55)';
  ctx.fillRect(0, 0, W, H);

  ctx.save();
  ctx.textAlign = 'center';
  ctx.font = 'bold 44px system-ui, sans-serif';
  ctx.fillStyle = '#1a1410';
  ctx.fillText('CHOOSE YOUR FIGHTER', W/2 + 3, 83);
  ctx.fillStyle = '#f5e6c8';
  ctx.fillText('CHOOSE YOUR FIGHTER', W/2, 80);
  ctx.restore();

  drawCard(CARD_GOJO, 'gojo', 'GOJO');
  drawCard(CARD_GOKU, 'goku', 'GOKU');
}

function drawCard(rect, charType, label){
  ctx.fillStyle = 'rgba(42,32,24,0.9)';
  ctx.fillRect(rect.x, rect.y, rect.w, rect.h);
  ctx.strokeStyle = '#8b6f47';
  ctx.lineWidth = 4;
  ctx.strokeRect(rect.x, rect.y, rect.w, rect.h);

  const key = charType === 'gojo' ? 'gojo' : 'gokuBase';
  const a = ASSETS[key];
  if (a && a.ready){
    const cols = 4, rows = 4;
    const cw = a.canvas.width / cols;
    const ch = a.canvas.height / rows;
    const frame = 0;
    const col = frame % cols;
    const row = Math.floor(frame / cols);

    const scale = 1.7;
    const dw = cw * scale;
    const dh = ch * scale;
    const cx = rect.x + rect.w/2;
    const feetY = rect.y + rect.h - 60;

    ctx.drawImage(a.canvas, col*cw, row*ch, cw, ch,
      cx - dw/2, feetY - dh * 0.92, dw, dh);
  }

  ctx.save();
  ctx.textAlign = 'center';
  ctx.font = 'bold 28px system-ui, sans-serif';
  ctx.fillStyle = '#f5e6c8';
  ctx.fillText(label, rect.x + rect.w/2, rect.y + rect.h - 20);
  ctx.restore();
}

/* ---------- Main render ---------- */
function render(){
  ctx.setTransform(1, 0, 0, 1, 0, 0);
  ctx.clearRect(0, 0, W, H);

  if (state === 'loading'){
    ctx.fillStyle = '#1a1410';
    ctx.fillRect(0, 0, W, H);
    return;
  }

  if (state === 'menu'){
    drawMenu();
    return;
  }

  ctx.save();
  if (shakeAmt > 0.4){
    ctx.translate(rand(-shakeAmt, shakeAmt), rand(-shakeAmt, shakeAmt));
  }

  drawBackground();
  drawProjectiles();

  if (p1 && p2){
    if (p1.x <= p2.x){ drawFighter(p1); drawFighter(p2); }
    else             { drawFighter(p2); drawFighter(p1); }
  }

  drawFX();
  ctx.restore();

  drawHUD();
  drawTouchControls();

  if (state === 'ko'){
    const p = clamp(koTimer / 180, 0, 1);
    const alpha = clamp((1 - p) * 3, 0, 1);
    ctx.save();
    ctx.globalAlpha = alpha;
    ctx.textAlign = 'center';
    ctx.font = 'bold 96px system-ui, sans-serif';
    ctx.fillStyle = '#1a1410';
    ctx.fillText('K.O.', W/2 + 4, H/2 - 16);
    ctx.fillStyle = '#f5e6c8';
    ctx.fillText('K.O.', W/2, H/2 - 20);
    ctx.font = 'bold 22px system-ui, sans-serif';
    ctx.fillStyle = '#f5e6c8';
    ctx.fillText((winner ? winner.charType.toUpperCase() : '') + ' WINS', W/2, H/2 + 30);
    ctx.restore();
  }

  if (flashAmt > 0){
    ctx.fillStyle = `rgba(255,255,255,${flashAmt / 12})`;
    ctx.fillRect(0, 0, W, H);
  }
}

/* ============================================================
   LOOP
   ============================================================ */
let last = performance.now(), acc = 0;
function loop(now){
  const dt = Math.min(now - last, 100);
  last = now;
  acc += dt;

  let guard = 0;
  while (acc >= TICK && guard++ < 5){
    update();
    acc -= TICK;
  }

  render();
  requestAnimationFrame(loop);
}

/* ============================================================
   INIT
   ============================================================ */
loadAll().then(() => {
  computeGround();
  document.getElementById('loading').style.display = 'none';
  state = 'menu';
  requestAnimationFrame(loop);
});

})();
</script>
</body>
</html>
