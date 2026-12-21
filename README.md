<!doctype html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Saaba turns twenty</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bodoni+Moda:ital,opsz,wght@0,6..96,500;0,6..96,700;1,6..96,500;1,6..96,700&family=Figtree:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{
  --night:#14091b; --plum:#241030; --velvet:#a8233f; --velvet-deep:#5a0e25;
  --gold:#f2c15a; --gold-soft:#ffe6ac; --gold-dim:#9a6f26;
  --cream:#fff3e0; --muted:#d7bccb; --berry:#ee6f8d; --flame:#ff8a1f;
  --display:"Bodoni Moda",Didot,"Bodoni 72","Times New Roman",serif;
  --body:"Figtree",system-ui,-apple-system,"Segoe UI",sans-serif;
  color-scheme:dark;
}
*{box-sizing:border-box}
html,body{height:100%;height:100dvh;overscroll-behavior:none;-webkit-text-size-adjust:100%}
body{margin:0;background:var(--night);color:var(--cream);font:500 1rem/1.5 var(--body);-webkit-font-smoothing:antialiased;overflow:hidden}
button{font:inherit;color:inherit}

#app{--glow:1;position:relative;height:100%;height:100dvh;overflow:hidden;
  background:
    radial-gradient(ellipse 70% 55% at 50% 38%, rgb(255 214 140 / calc(.07 + var(--glow) * .2)), transparent 72%),
    linear-gradient(180deg,#14091b 0%,#1d0d26 60%,#2a1230 100%)}
#app::after{content:"";position:absolute;left:0;right:0;bottom:0;height:22%;background:linear-gradient(180deg,transparent,rgb(0 0 0 / .5));pointer-events:none}

.scene{position:absolute;inset:0;display:none;overflow-y:auto;overflow-x:hidden;text-align:center;-webkit-overflow-scrolling:touch;overscroll-behavior:contain;
  padding-top:max(24px,calc(env(safe-area-inset-top,0px) + 18px));padding-bottom:max(28px,calc(env(safe-area-inset-bottom,0px) + 20px));padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));z-index:2}
.scene.on{display:flex;animation:sceneIn .8s cubic-bezier(.2,.8,.2,1) both}
@keyframes sceneIn{from{opacity:0;transform:translateY(18px)}to{opacity:1;transform:none}}
.col{margin:auto;width:100%;max-width:520px;display:flex;flex-direction:column;align-items:center;gap:clamp(8px,1.8vh,16px);min-width:0}

h1,h2{font-family:var(--display);margin:0;font-weight:700;text-wrap:balance}
h2{font-size:clamp(1.7rem,6.2vw,2.7rem);line-height:1.1;font-style:italic;color:var(--cream)}
.lede{margin:0;max-width:34ch;color:var(--muted);font-size:clamp(.98rem,2.6vw,1.1rem)}
.kicker{font-size:.74rem;font-weight:700;letter-spacing:.22em;text-transform:uppercase;color:var(--gold)}

.btn{appearance:none;border:1.5px solid var(--gold);background:linear-gradient(180deg,#ffdc88,#e8a838);color:#3a1020;font-weight:700;font-size:1rem;letter-spacing:.06em;text-transform:uppercase;
  padding:14px 26px;border-radius:8px;cursor:pointer;box-shadow:0 5px 0 var(--gold-dim),0 14px 28px rgb(0 0 0 / .4);
  transition:transform .15s,box-shadow .15s,filter .15s;touch-action:manipulation;user-select:none;-webkit-user-select:none;-webkit-touch-callout:none;-webkit-tap-highlight-color:transparent}
.btn:hover{transform:translateY(-2px);filter:brightness(1.06);box-shadow:0 7px 0 var(--gold-dim),0 18px 30px rgb(0 0 0 / .45)}
.btn:active,.btn.held{transform:translateY(4px);box-shadow:0 1px 0 var(--gold-dim),0 6px 14px rgb(0 0 0 / .4)}
.btn.ghost{background:transparent;color:var(--gold-soft);box-shadow:none;font-size:.82rem;padding:10px 18px;border-color:rgb(242 193 90 / .5)}
.btn.ghost:hover{background:rgb(242 193 90 / .12);transform:none}
[hidden]{display:none!important}
:focus-visible{outline:3px solid var(--cream);outline-offset:3px}

#curtain{position:absolute;inset:0;z-index:20;overflow:hidden}
#curtain.gone{display:none}
.drape{position:absolute;top:0;bottom:0;width:52%;
  background:
    linear-gradient(180deg,rgb(0 0 0 / .45),transparent 22%,transparent 80%,rgb(0 0 0 / .5)),
    repeating-linear-gradient(90deg,#5a0e25 0,#b3294a 26px,#7e1631 50px,#5a0e25 72px);
  transition:transform 2.6s cubic-bezier(.6,0,.2,1);will-change:transform}
.drape.l{left:0;transform-origin:0 50%;box-shadow:12px 0 40px rgb(0 0 0 / .5)}
.drape.r{right:0;transform-origin:100% 50%;box-shadow:-12px 0 40px rgb(0 0 0 / .5)}
#curtain.open .drape{transform:scaleX(.09)}
.valance{position:absolute;top:0;left:0;right:0;height:clamp(44px,8vh,72px);z-index:3;background:linear-gradient(180deg,#43091c,var(--velvet-deep));border-bottom:4px solid var(--gold);box-shadow:0 10px 24px rgb(0 0 0 / .5)}
.valance::after{content:"";position:absolute;left:0;right:0;top:100%;height:22px;background:radial-gradient(circle at 50% 0,var(--velvet-deep) 0 13px,transparent 14px) 0 0/34px 22px repeat-x;filter:drop-shadow(0 4px 3px rgb(0 0 0 / .4))}
.plaque-wrap{position:absolute;inset:0;z-index:4;display:flex;padding-inline:max(24px,env(safe-area-inset-left,0px));transition:opacity .9s,transform .9s}
#curtain.open .plaque-wrap{opacity:0;transform:scale(1.08);pointer-events:none}
.marquee{margin:auto;position:relative;padding:clamp(26px,5vh,44px) clamp(22px,6vw,48px);background:linear-gradient(180deg,#210a18,#12060e);border:3px solid var(--gold);border-radius:6px;
  box-shadow:0 0 0 10px #12060e,0 0 50px rgb(242 193 90 / .25),0 30px 60px rgb(0 0 0 / .6);display:flex;flex-direction:column;align-items:center;gap:10px;max-width:min(calc(100% - 40px),440px)}
.marquee::before{content:"";position:absolute;inset:-18px;border:8px dotted var(--gold-soft);border-radius:12px;pointer-events:none;animation:bulbs 1.1s steps(1) infinite;filter:drop-shadow(0 0 5px rgb(255 214 120 / .8))}
@keyframes bulbs{0%{border-color:var(--gold-soft)}50%{border-color:#9a7a3a}}
.name{font-family:var(--display);font-style:italic;font-weight:700;font-size:clamp(3.6rem,17vw,6.6rem);line-height:.95;margin:2px 0 0;
  background:linear-gradient(180deg,#fff2c4 0%,#f2c15a 48%,#b9801f 100%);-webkit-background-clip:text;background-clip:text;color:transparent;padding:0 .06em .08em}
.turns{font-family:var(--display);font-weight:500;font-style:italic;font-size:clamp(1.3rem,5vw,1.9rem);margin:0;color:var(--cream)}
.cd{margin:0;font-size:.9rem;color:var(--muted);max-width:30ch}

.cakeWrap{width:min(88vw,370px);position:relative}
.cakeWrap svg{display:block;width:100%;height:auto;max-height:44dvh;overflow:visible;user-select:none;-webkit-user-select:none;-webkit-touch-callout:none}
#cakeSvg.cutting{cursor:grab;touch-action:none}
#cakeSvg.cutting.drag{cursor:grabbing}
.fl .halo{transition:opacity .25s}
.fl .fw{transform-box:fill-box;transform-origin:50% 100%;transform:skewX(calc(var(--b,0) * -34deg)) scale(calc(1 - var(--b,0) * .35));transition:opacity .2s}
.fl .fire,.fl .core{transform-box:fill-box;transform-origin:50% 100%;animation:flick .45s ease-in-out infinite alternate}
.fl:nth-child(2n) .fire{animation-duration:.36s}
.fl:nth-child(3n) .fire{animation-duration:.52s;animation-delay:-.2s}
@keyframes flick{from{transform:scale(1,1) rotate(-3deg)}to{transform:scale(.9,1.12) rotate(3deg)}}
.fl.out .fw,.fl.out .halo{opacity:0}
.knifeHint{animation:nudge 1.3s ease-in-out infinite}
@keyframes nudge{50%{transform:translateY(9px)}}
.guide{stroke-dasharray:5 7;animation:dash 1s linear infinite}
@keyframes dash{to{stroke-dashoffset:-24}}

.holdRow{display:flex;flex-direction:column;align-items:center;gap:12px;width:100%}
#blowBtn{min-width:min(78vw,260px);padding:18px 26px;font-size:1.1rem;touch-action:none;-webkit-touch-callout:none}
.meter{width:min(78vw,260px);height:8px;border-radius:99px;background:rgb(255 243 224 / .14);overflow:hidden}
.meter i{display:block;height:100%;width:0;background:linear-gradient(90deg,var(--gold),var(--flame));border-radius:inherit}
.stack{display:flex;flex-direction:column;align-items:center;gap:12px;width:100%}

#burst{position:absolute;inset:0;z-index:25;display:flex;align-items:center;justify-content:center;pointer-events:none;opacity:0;padding-inline:16px}
#burst span{font-family:var(--display);font-style:italic;font-weight:700;font-size:clamp(2.6rem,13vw,6rem);line-height:1;text-align:center;text-wrap:balance;
  background:linear-gradient(180deg,#fff2c4,#f2c15a 55%,#b9801f);-webkit-background-clip:text;background-clip:text;color:transparent;filter:drop-shadow(0 6px 22px rgb(0 0 0 / .55));padding:.1em .1em}
#burst.show{animation:burst 2s ease both}
@keyframes burst{0%{opacity:0;transform:scale(.6)}18%{opacity:1;transform:scale(1.06)}30%{transform:scale(1)}80%{opacity:1}100%{opacity:0;transform:scale(1.04)}}

.sliceWrap{width:min(92vw,360px)}
.sliceWrap svg{display:block;width:100%;height:auto;overflow:visible}
#wedge{transform-origin:180px 190px;transition:transform .7s cubic-bezier(.2,.8,.2,1)}
#wedge.bitten{transform:translateY(-12px) scale(1.05)}

#s-balloons{overflow:hidden;padding:0}
.hud{position:absolute;top:0;left:0;right:0;z-index:3;display:flex;flex-direction:column;align-items:center;gap:4px;pointer-events:none;
  padding-top:clamp(16px,4vh,36px);padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
.count{font-family:var(--display);font-weight:700;font-size:clamp(2.6rem,12vw,4.6rem);line-height:1;color:var(--gold-soft);font-variant-numeric:tabular-nums}
.count small{font-size:.4em;font-style:italic;font-weight:500;color:var(--muted);margin-left:.3em}
.skip{position:absolute;bottom:max(20px,calc(env(safe-area-inset-bottom,0px) + 12px));left:50%;transform:translateX(-50%);z-index:4}
.sky{position:absolute;inset:0;z-index:2}
.bln{position:absolute;left:0;top:0;width:68px;height:84px;padding:0;border:0;background:none;cursor:pointer;touch-action:manipulation;-webkit-tap-highlight-color:transparent;will-change:transform}
.bln::before{content:"";position:absolute;left:4px;top:0;width:60px;height:74px;border-radius:50% 50% 48% 48%/46% 46% 54% 54%;
  background:radial-gradient(circle at 34% 28%,rgba(255,255,255,.75) 0 7%,transparent 22%),radial-gradient(circle at 50% 60%,var(--c),rgba(0,0,0,.38)),var(--c);
  background:radial-gradient(circle at 34% 28%,rgb(255 255 255 / .75) 0 7%,transparent 22%),radial-gradient(circle at 50% 60%,var(--c),color-mix(in srgb,var(--c) 62%,#000));box-shadow:inset -6px -8px 14px rgb(0 0 0 / .22),0 6px 14px rgb(0 0 0 / .3)}
.bln::after{content:"";position:absolute;left:50%;top:72px;width:2px;height:34px;background:linear-gradient(rgb(255 243 224 / .6),transparent);transform:translateX(-50%) rotate(4deg);transform-origin:top}

.envs{display:flex;flex-direction:column;gap:14px;width:min(92vw,460px)}
.env{appearance:none;display:block;width:100%;text-align:left;border:0;padding:0;cursor:pointer;border-radius:10px;overflow:hidden;position:relative;
  background:linear-gradient(180deg,#fff6e6,#f1dcb8);color:#3a1020;box-shadow:0 12px 28px rgb(0 0 0 / .4);transition:transform .2s;touch-action:manipulation;-webkit-tap-highlight-color:transparent}
.env:hover{transform:translateY(-2px)}
.env .top{position:relative;display:flex;align-items:center;gap:14px;min-height:78px;padding:14px 18px 14px 82px}
.env .flap{position:absolute;left:0;top:0;width:68px;height:100%;background:linear-gradient(135deg,#c8344f,#8a1b36);clip-path:polygon(0 0,100% 50%,0 100%);transition:opacity .4s,transform .5s}
.env .seal{position:absolute;left:18px;top:50%;width:34px;height:34px;margin-top:-17px;border-radius:50%;background:radial-gradient(circle at 35% 30%,#ffe9a8,#d9962b);box-shadow:0 3px 8px rgb(0 0 0 / .4);display:grid;place-items:center;font-family:var(--display);font-weight:700;font-style:italic;color:#6b3a06;transition:transform .4s,opacity .4s}
.env .lab{font-family:var(--display);font-style:italic;font-weight:700;font-size:1.25rem;line-height:1.15}
.env .msg{display:grid;grid-template-rows:0fr;transition:grid-template-rows .5s ease}
.env .msg>div{overflow:hidden;min-height:0}
.env .msg p{margin:0;padding:0 20px 20px 20px;font-size:1.05rem;line-height:1.55}
.env.open .msg{grid-template-rows:1fr}
.env.open .flap{opacity:0;transform:translateX(-12px)}
.env.open .seal{opacity:0;transform:scale(.4)}
.env.open .top{padding-left:20px}

.chk{list-style:none;margin:4px 0 0;padding:0;display:flex;flex-direction:column;gap:8px;width:min(92vw,440px);text-align:left}
.chk li{display:flex;gap:12px;align-items:center;padding:8px 12px 8px 8px;border-radius:12px;background:rgb(255 243 224 / .08);border:1px solid rgb(242 193 90 / .25);font-size:1rem;animation:rise .55s cubic-bezier(.2,.8,.2,1) both}
.chk li:nth-child(1){animation-delay:.8s}.chk li:nth-child(2){animation-delay:1.7s}.chk li:nth-child(3){animation-delay:2.6s}
.shot{margin:0;flex:none;width:84px;height:84px;border-radius:12px;overflow:hidden;background:radial-gradient(circle at 30% 18%,#3c1a46,#12060e 72%);border:1px solid rgb(242 193 90 / .5);box-shadow:inset 0 0 0 1px rgb(255 243 224 / .06)}
.shot svg{display:block;width:100%;height:100%}
@keyframes rise{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:none}}
.stamp{margin:10px 0 2px;font-family:var(--display);font-weight:700;font-size:clamp(1.45rem,7.5vw,3.2rem);max-width:92%;line-height:1.05;text-transform:uppercase;letter-spacing:.04em;color:#ff6577;
  border:5px solid #ff6577;border-radius:10px;padding:.14em .4em;box-shadow:inset 0 0 0 2px rgb(255 101 119 / .45),0 0 40px rgb(255 101 119 / .25);
  transform:rotate(-7deg);animation:stamp .5s cubic-bezier(.2,1.3,.4,1) 3.3s both}
@keyframes stamp{0%{opacity:0;transform:rotate(-7deg) scale(3.2)}60%{opacity:1;transform:rotate(-7deg) scale(.9)}100%{opacity:1;transform:rotate(-7deg) scale(1)}}
.kidding{margin:0;font-family:var(--display);font-style:italic;font-weight:500;font-size:clamp(1.3rem,5vw,1.8rem);color:var(--gold-soft);animation:rise .7s ease 4.8s both}

.gift{width:176px;height:158px;position:relative;border:0;background:transparent;padding:0;cursor:pointer;margin:6px 0;touch-action:manipulation;-webkit-tap-highlight-color:transparent}
.gift .box{position:absolute;left:0;right:0;bottom:0;height:104px;border-radius:10px;background:linear-gradient(180deg,#c4334e,#6d142c);box-shadow:0 14px 28px rgb(0 0 0 / .4),inset 0 0 0 2px rgb(242 193 90 / .35)}
.gift .lid{position:absolute;left:-7px;right:-7px;top:22px;height:42px;border-radius:8px;background:linear-gradient(180deg,#e04562,#8e1b36);box-shadow:0 8px 16px rgb(0 0 0 / .35),inset 0 0 0 2px rgb(242 193 90 / .45);transform-origin:50% 0;transition:transform .8s cubic-bezier(.2,.7,.2,1);z-index:2}
.gift.open .lid{transform:translateY(-36px) rotate(-12deg)}
.gift .band{position:absolute;left:50%;bottom:0;width:18px;height:104px;margin-left:-9px;background:linear-gradient(180deg,#ffe6ac,#e0a33a);z-index:1;pointer-events:none}
.gift .lidband{position:absolute;left:50%;top:22px;width:18px;height:42px;margin-left:-9px;background:linear-gradient(180deg,#fff2c4,#f2c15a);z-index:3;pointer-events:none;transition:transform .8s cubic-bezier(.2,.7,.2,1);transform-origin:50% 0}
.gift.open .lidband{transform:translateY(-36px) rotate(-12deg)}
.gift .bow{position:absolute;left:50%;top:6px;width:62px;height:32px;margin-left:-31px;z-index:4;pointer-events:none;background:radial-gradient(circle at 28% 60%,#fff2c4 0 12px,transparent 13px),radial-gradient(circle at 72% 60%,#f2c15a 0 12px,transparent 13px);filter:drop-shadow(0 3px 2px rgb(0 0 0 / .35));transition:transform .8s cubic-bezier(.2,.7,.2,1)}
.gift.open .bow{transform:translateY(-28px) rotate(-12deg)}
.charm{display:flex;flex-direction:column;align-items:center;gap:6px;animation:rise .6s ease both}
.charm svg{width:128px;height:96px}
.charm p{margin:0;max-width:28ch;font-family:var(--display);font-style:italic;color:var(--gold-soft);font-size:1.2rem}

.big20{font-family:var(--display);font-weight:700;font-style:italic;font-size:clamp(7rem,38vw,15rem);line-height:.9;margin:0;
  background:linear-gradient(110deg,#b9801f 10%,#fff2c4 32%,#f2c15a 50%,#fff2c4 68%,#b9801f 90%);background-size:250% 100%;-webkit-background-clip:text;background-clip:text;color:transparent;animation:sheen 5s ease-in-out infinite;padding:0 .08em .06em;filter:drop-shadow(0 10px 30px rgb(242 193 90 / .25))}
@keyframes sheen{0%{background-position:100% 0}60%,100%{background-position:0 0}}
.row{display:flex;flex-wrap:wrap;gap:12px;justify-content:center}

#fx{position:fixed;inset:0;width:100%;height:100%;z-index:30;pointer-events:none}
#mute{position:fixed;z-index:40;top:calc(env(safe-area-inset-top,0px) + 12px);right:max(12px,env(safe-area-inset-right,0px));width:42px;height:42px;border-radius:50%;border:1.5px solid rgb(242 193 90 / .6);background:rgb(20 9 27 / .7);color:var(--gold-soft);display:grid;place-items:center;cursor:pointer;padding:0;backdrop-filter:blur(6px);-webkit-backdrop-filter:blur(6px);touch-action:manipulation;-webkit-tap-highlight-color:transparent}
#mute svg{width:20px;height:20px}
#mute .x{display:none}
#mute[aria-pressed="true"] .x{display:block}
#mute[aria-pressed="true"] .wave{display:none}

@media (max-height:680px){.cakeWrap svg{max-height:36dvh}.sliceWrap{width:min(76vw,300px)}}
@media (max-width:480px){.shot{width:64px;height:64px}.chk li{font-size:.94rem;gap:10px}.hud{padding-top:calc(env(safe-area-inset-top,0px) + 18px)}.env .top{min-height:68px;padding:12px 16px 12px 76px}}
@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{animation-duration:.01ms!important;animation-delay:0s!important;animation-iteration-count:1!important;transition-duration:.01ms!important}
  .marquee::before{animation:none}
}
</style>
</head>
<body>
<div id="app">

  <section class="scene on" id="s-cake" aria-live="polite">
    <div class="col">
      <div class="kicker" id="cKick">The cake</div>
      <h2 id="cTitle">Blow out the candles.</h2>
      <p class="lede" id="cText">Press and hold the button. Keep going until every flame is out.</p>
      <div class="cakeWrap">
        <svg id="cakeSvg" viewBox="0 0 400 420" role="img" aria-label="A two-tier birthday cake with number candles 2 and 0">
          <defs>
            <linearGradient id="gB" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f7899f"/><stop offset="1" stop-color="#d9557a"/></linearGradient>
            <linearGradient id="gT" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#fff8ec"/><stop offset="1" stop-color="#f4d9b8"/></linearGradient>
            <linearGradient id="cyl" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#000" stop-opacity=".3"/><stop offset=".22" stop-color="#000" stop-opacity="0"/><stop offset=".72" stop-color="#fff" stop-opacity=".08"/><stop offset="1" stop-color="#000" stop-opacity=".34"/></linearGradient>
            <linearGradient id="gPlate" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#fbeec9"/><stop offset="1" stop-color="#c79a45"/></linearGradient>
            <linearGradient id="stripe" x1="0" y1="0" x2="13" y2="13" gradientUnits="userSpaceOnUse" spreadMethod="repeat"><stop offset="0" stop-color="#fff3e0"/><stop offset=".5" stop-color="#fff3e0"/><stop offset=".5" stop-color="#ee6f8d"/><stop offset="1" stop-color="#ee6f8d"/></linearGradient>
            <radialGradient id="glow"><stop offset="0" stop-color="#ffc562" stop-opacity=".85"/><stop offset=".5" stop-color="#ff9a2e" stop-opacity=".25"/><stop offset="1" stop-color="#ff9a2e" stop-opacity="0"/></radialGradient>
            <clipPath id="clipL"><rect x="-60" y="-40" width="260" height="520"/></clipPath>
            <clipPath id="clipR"><rect x="200" y="-40" width="260" height="520"/></clipPath>
          </defs>
          <ellipse cx="200" cy="392" rx="176" ry="13" fill="#000" opacity=".4"/>
          <ellipse cx="200" cy="382" rx="180" ry="20" fill="url(#gPlate)"/>
          <ellipse cx="200" cy="378" rx="168" ry="15" fill="#fff6dc" opacity=".55"/>
          <g id="inside" opacity="0">
            <rect x="166" y="190" width="68" height="184" fill="#f1c58a"/>
            <rect x="166" y="216" width="68" height="6" fill="#d8466b"/>
            <rect x="166" y="248" width="68" height="8" fill="#fff3e0"/>
            <rect x="166" y="282" width="68" height="6" fill="#d8
              
