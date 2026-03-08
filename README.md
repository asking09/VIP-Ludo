<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VIP Ludo</title>
<link href="https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@700;900&family=Cinzel:wght@600;700;900&family=Nunito:wght@400;600;700;800;900&display=swap" rel="stylesheet">
<style>
:root{
  --red:#e8273a;--green:#16a34a;--yellow:#d97706;--blue:#1d4ed8;
  --red-l:#ff7b8a;--green-l:#4ade80;--yellow-l:#fcd34d;--blue-l:#60a5fa;
  --gold:#f59e0b;--gold2:#fde68a;--dark:#070711;--dark2:#0e0e20;
  --panel:rgba(255,255,255,.05);--border:rgba(255,255,255,.1);
}
*{box-sizing:border-box;margin:0;padding:0;}
html,body{height:100%;font-family:'Nunito',sans-serif;background:var(--dark);color:#fff;overflow-x:hidden;}
.screen{position:fixed;inset:0;overflow-y:auto;transition:opacity .5s,transform .5s;z-index:1;}
.screen.off{opacity:0;pointer-events:none;transform:scale(.96);}

/* HOME */
#sHome{
  background:radial-gradient(ellipse 100% 70% at 50% -10%,rgba(245,158,11,.22) 0%,transparent 55%),
    radial-gradient(ellipse 60% 60% at 5% 90%,rgba(232,39,58,.14) 0%,transparent 50%),
    radial-gradient(ellipse 60% 60% at 95% 90%,rgba(29,78,216,.14) 0%,transparent 50%),
    linear-gradient(180deg,#070711 0%,#0e0e20 100%);
  min-height:100vh;display:flex;flex-direction:column;align-items:center;padding-bottom:60px;}
.particles{position:fixed;inset:0;pointer-events:none;overflow:hidden;z-index:0;}
.p{position:absolute;border-radius:50%;animation:pFloat linear infinite;opacity:0;}
@keyframes pFloat{0%{transform:translateY(100vh) scale(0);opacity:0}10%{opacity:.6}90%{opacity:.3}100%{transform:translateY(-20vh) scale(1);opacity:0}}
.hero{position:relative;z-index:2;text-align:center;padding:50px 20px 0;animation:fadeUp .9s both;}
@keyframes fadeUp{from{opacity:0;transform:translateY(35px)}to{opacity:1;transform:none}}
.logo-crown{font-size:clamp(3rem,8vw,5rem);display:block;margin-bottom:10px;
  animation:crownBob 3s ease-in-out infinite;filter:drop-shadow(0 0 28px rgba(245,158,11,.75));}
@keyframes crownBob{0%,100%{transform:translateY(0) rotate(-4deg)}50%{transform:translateY(-14px) rotate(4deg)}}
.logo-title{font-family:'Cinzel Decorative',cursive;font-weight:900;font-size:clamp(2rem,6.5vw,4.5rem);line-height:1;
  background:linear-gradient(135deg,#92400e,var(--gold),var(--gold2),var(--gold),#92400e);
  background-size:300% auto;-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
  animation:shine 4s linear infinite;letter-spacing:3px;}
@keyframes shine{to{background-position:300% center}}
.logo-sub{font-size:.8rem;color:rgba(255,255,255,.35);letter-spacing:6px;text-transform:uppercase;margin-top:8px;}
.cbar{display:flex;height:6px;border-radius:99px;overflow:hidden;width:clamp(140px,25vw,200px);margin:22px auto 0;
  box-shadow:0 0 18px rgba(245,158,11,.4);}
.cbar div{flex:1;}
.cbar .r{background:var(--red)}.cbar .g{background:var(--green)}.cbar .y{background:var(--yellow)}.cbar .b{background:var(--blue)}
.mini-wrap{position:relative;z-index:2;margin:34px auto 0;animation:fadeUp .9s .15s both;}
.mini-glow{position:absolute;inset:-12px;border-radius:22px;
  background:radial-gradient(ellipse at center,rgba(245,158,11,.35),transparent 70%);filter:blur(14px);}
.mini-board{width:clamp(150px,28vw,220px);height:clamp(150px,28vw,220px);display:grid;
  grid-template-columns:repeat(3,1fr);grid-template-rows:repeat(3,1fr);
  border-radius:16px;overflow:hidden;border:3px solid rgba(245,158,11,.5);
  position:relative;box-shadow:0 20px 50px rgba(0,0,0,.6);}
.mb{display:flex;align-items:center;justify-content:center;font-size:clamp(.9rem,2.5vw,1.6rem);}
.mb-r{background:linear-gradient(135deg,#ff4757,#c0392b)}.mb-g{background:linear-gradient(135deg,#2ecc71,#1a7a3e)}
.mb-y{background:linear-gradient(135deg,#f39c12,#a96a00)}.mb-b{background:linear-gradient(135deg,#3498db,#1a4f7a)}
.mb-p{background:rgba(255,255,255,.06)}.mb-c{background:#12122a;border:2px solid rgba(245,158,11,.2);
  font-size:clamp(1.2rem,3vw,2rem);animation:spin 9s linear infinite;}
@keyframes spin{to{transform:rotate(360deg)}}
.btn-play{position:relative;z-index:2;margin-top:38px;
  background:linear-gradient(135deg,#92400e,var(--gold),#fde68a,var(--gold),#92400e);background-size:300% auto;
  animation:shine 3s linear infinite,fadeUp .9s .25s both;color:#1c0900;border:none;border-radius:18px;
  padding:20px 60px;font-family:'Cinzel',serif;font-size:1.2rem;font-weight:700;letter-spacing:3px;
  cursor:pointer;box-shadow:0 8px 32px rgba(245,158,11,.45),0 2px 0 rgba(255,255,255,.3) inset;
  transition:transform .2s,box-shadow .2s;overflow:hidden;}
.btn-play::before{content:'';position:absolute;top:0;left:-70%;width:45%;height:100%;
  background:linear-gradient(90deg,transparent,rgba(255,255,255,.4),transparent);transform:skewX(-20deg);
  animation:btnShine 2.8s ease-in-out infinite;}
@keyframes btnShine{0%,65%,100%{left:-70%}33%{left:120%}}
.btn-play:hover{transform:translateY(-3px) scale(1.04);}
.music-fab{position:fixed;top:16px;right:16px;z-index:999;width:44px;height:44px;border-radius:50%;
  border:2px solid rgba(245,158,11,.5);background:rgba(0,0,0,.5);backdrop-filter:blur(10px);
  display:flex;align-items:center;justify-content:center;font-size:1.2rem;cursor:pointer;transition:all .2s;}
.music-fab:hover{background:rgba(245,158,11,.2);}
.features{position:relative;z-index:2;display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));
  gap:12px;max-width:700px;width:100%;margin:40px auto 0;padding:0 20px;animation:fadeUp .9s .35s both;}
.feat{background:rgba(255,255,255,.04);border:1px solid rgba(255,255,255,.08);border-radius:16px;
  padding:18px 14px;text-align:center;transition:all .3s;backdrop-filter:blur(8px);}
.feat:hover{background:rgba(255,255,255,.08);border-color:rgba(245,158,11,.3);transform:translateY(-4px);}
.feat i{font-size:1.8rem;display:block;margin-bottom:7px;}
.feat h3{font-size:.82rem;font-weight:800;color:#fff;letter-spacing:.5px;}
.feat p{font-size:.68rem;color:rgba(255,255,255,.38);margin-top:3px;line-height:1.4;}
.home-footer{position:relative;z-index:2;margin-top:44px;color:rgba(255,255,255,.15);font-size:.68rem;letter-spacing:3px;text-align:center;}

/* SETUP */
#sSetup{background:radial-gradient(ellipse 80% 60% at 50% 0%,rgba(245,158,11,.1) 0%,transparent 60%),
  linear-gradient(180deg,#070711,#0e0e20);
  min-height:100vh;display:flex;flex-direction:column;align-items:center;padding:28px 16px 60px;}
.setup-header{text-align:center;margin-bottom:20px;}
.setup-header h2{font-family:'Cinzel',serif;font-size:clamp(1.3rem,4vw,1.9rem);color:var(--gold);letter-spacing:3px;}
.setup-header p{font-size:.75rem;color:rgba(255,255,255,.35);letter-spacing:2px;text-transform:uppercase;margin-top:4px;}
.steps{display:flex;gap:8px;margin-bottom:22px;background:rgba(255,255,255,.05);padding:6px;border-radius:14px;border:1px solid var(--border);max-width:560px;width:100%;}
.step-tab{flex:1;padding:8px 10px;border-radius:10px;text-align:center;font-size:.72rem;font-weight:700;letter-spacing:1px;cursor:pointer;transition:all .25s;color:rgba(255,255,255,.35);}
.step-tab.active{background:linear-gradient(135deg,rgba(245,158,11,.25),rgba(245,158,11,.1));color:var(--gold);border:1px solid rgba(245,158,11,.35);}
.step-panel{display:none;width:100%;max-width:560px;animation:fadeUp .4s both;}
.step-panel.active{display:block;}
.count-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:18px;}
.count-btn{padding:14px 8px;border-radius:14px;border:2px solid rgba(255,255,255,.1);background:rgba(255,255,255,.04);
  cursor:pointer;text-align:center;transition:all .25s;color:#fff;}
.count-btn:hover{border-color:rgba(245,158,11,.4);background:rgba(245,158,11,.08);}
.count-btn.sel{border-color:var(--gold);background:rgba(245,158,11,.15);box-shadow:0 0 18px rgba(245,158,11,.25);}
.count-btn .cn{font-size:1.6rem;font-weight:900;font-family:'Cinzel',serif;color:var(--gold);}
.count-btn .cl{font-size:.65rem;color:rgba(255,255,255,.45);margin-top:2px;letter-spacing:1px;}
.diff-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:18px;}
.diff-btn{padding:16px 10px;border-radius:14px;border:2px solid transparent;cursor:pointer;text-align:center;transition:all .25s;}
.diff-btn.easy{background:rgba(22,163,74,.12);border-color:rgba(22,163,74,.3);}
.diff-btn.normal{background:rgba(245,158,11,.12);border-color:rgba(245,158,11,.3);}
.diff-btn.hard{background:rgba(232,39,58,.12);border-color:rgba(232,39,58,.3);}
.diff-btn.sel.easy{box-shadow:0 0 24px rgba(22,163,74,.4);border-color:var(--green);}
.diff-btn.sel.normal{box-shadow:0 0 24px rgba(245,158,11,.4);border-color:var(--gold);}
.diff-btn.sel.hard{box-shadow:0 0 24px rgba(232,39,58,.4);border-color:var(--red);}
.diff-btn .di{font-size:2rem;display:block;margin-bottom:5px;}
.diff-btn .dn{font-size:.82rem;font-weight:800;letter-spacing:1px;}
.diff-btn.easy .dn{color:var(--green-l)}.diff-btn.normal .dn{color:var(--yellow-l)}.diff-btn.hard .dn{color:var(--red-l)}
.diff-btn .dd{font-size:.62rem;color:rgba(255,255,255,.4);margin-top:3px;line-height:1.4;}
.players-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;}
.pc-setup{border-radius:18px;padding:14px 12px;border:2px solid transparent;transition:all .3s;}
.pc-setup.r{background:linear-gradient(135deg,rgba(232,39,58,.18),rgba(232,39,58,.06));border-color:rgba(232,39,58,.35);}
.pc-setup.g{background:linear-gradient(135deg,rgba(22,163,74,.18),rgba(22,163,74,.06));border-color:rgba(22,163,74,.35);}
.pc-setup.y{background:linear-gradient(135deg,rgba(217,119,6,.18),rgba(217,119,6,.06));border-color:rgba(217,119,6,.35);}
.pc-setup.b{background:linear-gradient(135deg,rgba(29,78,216,.18),rgba(29,78,216,.06));border-color:rgba(29,78,216,.35);}
.pc-setup.inactive{opacity:.32;filter:grayscale(.7);}
.pc-label{font-size:.62rem;font-weight:800;letter-spacing:2px;text-transform:uppercase;margin-bottom:9px;}
.pc-setup.r .pc-label{color:var(--red-l)}.pc-setup.g .pc-label{color:var(--green-l)}
.pc-setup.y .pc-label{color:var(--yellow-l)}.pc-setup.b .pc-label{color:var(--blue-l)}
.pc-av-row{display:flex;align-items:center;gap:8px;margin-bottom:9px;}
.pc-av-big{width:40px;height:40px;border-radius:50%;display:flex;align-items:center;justify-content:center;
  font-size:1.3rem;flex-shrink:0;border:2px solid rgba(255,255,255,.2);}
.av-r{background:radial-gradient(circle at 35% 30%,var(--red-l),var(--red),#6a0010)}
.av-g{background:radial-gradient(circle at 35% 30%,var(--green-l),var(--green),#003d10)}
.av-y{background:radial-gradient(circle at 35% 30%,var(--yellow-l),var(--yellow),#6a3a00)}
.av-b{background:radial-gradient(circle at 35% 30%,var(--blue-l),var(--blue),#001060)}
.pc-av-picks{display:flex;gap:5px;flex-wrap:wrap;}
.av-pick{width:26px;height:26px;border-radius:50%;display:flex;align-items:center;justify-content:center;
  font-size:.8rem;cursor:pointer;border:2px solid transparent;background:rgba(255,255,255,.06);transition:all .2s;}
.av-pick:hover,.av-pick.sel{border-color:var(--gold);background:rgba(245,158,11,.15);transform:scale(1.15);}
.setup-name{background:rgba(0,0,0,.3);border:1.5px solid rgba(255,255,255,.12);border-radius:10px;
  padding:6px 10px;color:#fff;font-family:'Nunito',sans-serif;font-size:.8rem;font-weight:700;
  text-align:center;width:100%;outline:none;transition:border-color .2s;margin-bottom:7px;}
.setup-name:focus{border-color:rgba(245,158,11,.5);}
.type-toggle{display:flex;gap:5px;}
.type-btn{flex:1;padding:6px 4px;border-radius:9px;border:1.5px solid rgba(255,255,255,.12);
  background:rgba(255,255,255,.05);color:rgba(255,255,255,.5);font-size:.7rem;font-weight:700;
  letter-spacing:.5px;cursor:pointer;transition:all .22s;text-align:center;}
.type-btn.sel-human{border-color:var(--green);background:rgba(22,163,74,.18);color:var(--green-l);}
.type-btn.sel-robot{border-color:var(--blue-l);background:rgba(29,78,216,.18);color:var(--blue-l);}
.nav-btns{display:flex;gap:10px;margin-top:20px;justify-content:center;flex-wrap:wrap;}
.btn-gold{background:linear-gradient(135deg,#92400e,var(--gold));color:#1c0900;border:none;border-radius:14px;
  padding:12px 30px;font-family:'Cinzel',serif;font-size:.92rem;font-weight:700;letter-spacing:2px;
  cursor:pointer;box-shadow:0 5px 20px rgba(245,158,11,.35);transition:all .2s;}
.btn-gold:hover{transform:translateY(-2px);box-shadow:0 8px 28px rgba(245,158,11,.5);}
.btn-ghost{background:rgba(255,255,255,.06);border:1.5px solid rgba(255,255,255,.12);
  color:rgba(255,255,255,.6);border-radius:14px;padding:12px 26px;font-family:'Nunito',sans-serif;
  font-size:.88rem;font-weight:700;cursor:pointer;transition:all .2s;}
.btn-ghost:hover{background:rgba(255,255,255,.1);}

/* GAME */
#sGame{
  background:radial-gradient(ellipse 60% 50% at 15% 15%,rgba(232,39,58,.07) 0%,transparent 50%),
    radial-gradient(ellipse 60% 50% at 85% 85%,rgba(29,78,216,.07) 0%,transparent 50%),
    radial-gradient(ellipse 50% 50% at 85% 15%,rgba(22,163,74,.05) 0%,transparent 50%),
    radial-gradient(ellipse 50% 50% at 15% 85%,rgba(217,119,6,.05) 0%,transparent 50%),
    linear-gradient(180deg,#070711,#0e0e20);
  min-height:100vh;display:flex;flex-direction:column;align-items:center;padding:12px 8px 28px;}
.gtopbar{display:flex;align-items:center;gap:8px;width:100%;max-width:960px;margin-bottom:10px;flex-wrap:wrap;}
.gbtn{background:rgba(255,255,255,.07);border:1px solid rgba(255,255,255,.1);border-radius:10px;
  padding:7px 14px;color:#fff;font-size:.75rem;font-weight:700;letter-spacing:1px;cursor:pointer;transition:all .2s;}
.gbtn:hover{background:rgba(255,255,255,.12);}
.gtitle{font-family:'Cinzel',serif;font-size:.95rem;font-weight:700;
  background:linear-gradient(90deg,var(--gold),var(--gold2),var(--gold));
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;letter-spacing:2px;}
.diff-badge{font-size:.65rem;font-weight:800;letter-spacing:1.5px;text-transform:uppercase;padding:3px 10px;border-radius:99px;}
.diff-badge.easy{background:rgba(22,163,74,.2);color:var(--green-l);border:1px solid rgba(22,163,74,.4);}
.diff-badge.normal{background:rgba(245,158,11,.2);color:var(--yellow-l);border:1px solid rgba(245,158,11,.4);}
.diff-badge.hard{background:rgba(232,39,58,.2);color:var(--red-l);border:1px solid rgba(232,39,58,.4);}

.ggrid{display:grid;
  grid-template-areas:"tl . tr"". board .""bl . br";
  grid-template-columns:178px 1fr 178px;
  grid-template-rows:auto 1fr auto;
  gap:10px;width:100%;max-width:960px;align-items:center;justify-items:center;}
.pcard{width:176px;border-radius:20px;padding:12px 11px;border:2px solid transparent;
  backdrop-filter:blur(16px);transition:all .4s cubic-bezier(.34,1.2,.64,1);position:relative;overflow:hidden;}
.pcard.cr{grid-area:tl;background:linear-gradient(135deg,rgba(232,39,58,.18),rgba(232,39,58,.05));border-color:rgba(232,39,58,.32);}
.pcard.cg{grid-area:tr;background:linear-gradient(135deg,rgba(22,163,74,.18),rgba(22,163,74,.05));border-color:rgba(22,163,74,.32);}
.pcard.cy{grid-area:br;background:linear-gradient(135deg,rgba(217,119,6,.18),rgba(217,119,6,.05));border-color:rgba(217,119,6,.32);}
.pcard.cb{grid-area:bl;background:linear-gradient(135deg,rgba(29,78,216,.18),rgba(29,78,216,.05));border-color:rgba(29,78,216,.32);}
.pcard.gone{opacity:0;pointer-events:none;}
.pcard.act.cr{border-color:var(--red);box-shadow:0 0 28px rgba(232,39,58,.5),0 0 60px rgba(232,39,58,.14);transform:scale(1.05);}
.pcard.act.cg{border-color:var(--green);box-shadow:0 0 28px rgba(22,163,74,.5),0 0 60px rgba(22,163,74,.14);transform:scale(1.05);}
.pcard.act.cy{border-color:var(--yellow);box-shadow:0 0 28px rgba(217,119,6,.5),0 0 60px rgba(217,119,6,.14);transform:scale(1.05);}
.pcard.act.cb{border-color:var(--blue);box-shadow:0 0 28px rgba(29,78,216,.5),0 0 60px rgba(29,78,216,.14);transform:scale(1.05);}
.pcard::after{content:'';position:absolute;top:0;left:0;right:0;height:2px;border-radius:2px;opacity:0;transition:opacity .4s;}
.act.cr::after{background:var(--red);opacity:1}.act.cg::after{background:var(--green);opacity:1}
.act.cy::after{background:var(--yellow);opacity:1}.act.cb::after{background:var(--blue);opacity:1}
.turn-badge{position:absolute;top:-8px;left:50%;transform:translateX(-50%);
  background:var(--gold);color:#1a0800;font-size:.5rem;font-weight:900;letter-spacing:1.5px;
  padding:3px 10px;border-radius:20px;white-space:nowrap;opacity:0;transition:opacity .3s;}
.act .turn-badge{opacity:1;}
.ph-row{display:flex;align-items:center;gap:8px;margin-bottom:8px;}
.phav{width:40px;height:40px;border-radius:50%;display:flex;align-items:center;justify-content:center;
  font-size:1.3rem;flex-shrink:0;border:2px solid rgba(255,255,255,.18);box-shadow:0 3px 12px rgba(0,0,0,.35);transition:all .3s;}
.act .phav{animation:avGlow 1.4s ease-in-out infinite alternate;}
@keyframes avGlow{from{box-shadow:0 0 8px rgba(255,255,255,.1)}to{box-shadow:0 0 22px rgba(255,255,255,.5)}}
.phav-r{background:radial-gradient(circle at 35% 30%,var(--red-l),var(--red),#6a0010)}
.phav-g{background:radial-gradient(circle at 35% 30%,var(--green-l),var(--green),#003d10)}
.phav-y{background:radial-gradient(circle at 35% 30%,var(--yellow-l),var(--yellow),#6a3a00)}
.phav-b{background:radial-gradient(circle at 35% 30%,var(--blue-l),var(--blue),#001060)}
.ph-info .ph-name{font-size:.86rem;font-weight:800;color:#fff;line-height:1.1;}
.ph-info .ph-tag{font-size:.55rem;color:rgba(255,255,255,.35);letter-spacing:1.5px;text-transform:uppercase;}
.ph-bot-badge{font-size:.52rem;background:rgba(29,78,216,.3);color:var(--blue-l);border:1px solid rgba(29,78,216,.4);border-radius:6px;padding:1px 6px;margin-top:2px;display:inline-block;}
.ppips{display:flex;gap:4px;margin-bottom:8px;}
.ppip{width:18px;height:18px;border-radius:50%;border:2px solid rgba(255,255,255,.12);display:flex;align-items:center;justify-content:center;font-size:.46rem;font-weight:900;transition:all .3s;}
.ppip.phome{background:rgba(255,255,255,.07);}.ppip.pboard{box-shadow:0 0 9px currentColor;}
.ppip.pdone{background:var(--gold);border-color:var(--gold);box-shadow:0 0 10px var(--gold);}
.ppip.pdone::after{content:'✓';color:#000;font-size:.54rem;}
.ppip-r{color:var(--red);background:rgba(232,39,58,.45)}.ppip-g{color:var(--green);background:rgba(22,163,74,.45)}
.ppip-y{color:var(--yellow);background:rgba(217,119,6,.45)}.ppip-b{color:var(--blue);background:rgba(29,78,216,.45)}
.pstats{display:flex;justify-content:space-between;background:rgba(0,0,0,.25);border-radius:9px;padding:5px 7px;}
.pst .v{font-size:.86rem;font-weight:800;color:#fff;text-align:center;}
.pst .l{font-size:.5rem;color:rgba(255,255,255,.28);letter-spacing:.8px;text-transform:uppercase;text-align:center;}

/* BOARD */
.bwrap{grid-area:board;display:flex;flex-direction:column;align-items:center;gap:10px;}
.boardouter{position:relative;padding:7px;border-radius:18px;
  background:linear-gradient(135deg,#1c1000,#0c1400,#001018,#0c0016);
  box-shadow:0 0 0 2.5px rgba(245,158,11,.6),0 0 0 5px rgba(0,0,0,.8),
    0 0 0 6px rgba(245,158,11,.18),0 24px 60px rgba(0,0,0,.7),0 0 80px rgba(245,158,11,.07);}
.board{display:grid;grid-template-columns:repeat(15,1fr);grid-template-rows:repeat(15,1fr);
  width:clamp(260px,42vw,470px);height:clamp(260px,42vw,470px);border-radius:12px;overflow:hidden;border:2px solid rgba(200,160,70,.3);}
.cell{display:flex;align-items:center;justify-content:center;position:relative;border:.4px solid rgba(0,0,0,.1);transition:filter .12s;}
.cell.clk{cursor:pointer;}.cell.clk:hover{filter:brightness(1.3);z-index:5;}
.hr{background:linear-gradient(135deg,#ff4757,#b91c1c)}.hg{background:linear-gradient(135deg,#22c55e,#15803d)}
.hy{background:linear-gradient(135deg,#fbbf24,#b45309)}.hb{background:linear-gradient(135deg,#3b82f6,#1e40af)}
.hir{background:rgba(255,100,110,.2)}.hig{background:rgba(80,220,120,.2)}.hiy{background:rgba(255,210,60,.2)}.hib{background:rgba(60,150,255,.2)}
.pw{background:#f0f0f0}.pr{background:#ffd6d9}.pg{background:#d6fc
