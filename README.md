<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>小动物兽医诊所 · 看病小游戏</title>
<style>
  :root{
    --bg:#eef5fb; --card:#fff; --ink:#243447; --muted:#6b7d90;
    --primary:#2f80ed; --primary-d:#1d60c4; --ok:#16a34a; --bad:#dc2626;
    --line:#d9e5f2; --soft:#eaf3ff; --gold:#f59e0b;
    --shadow:0 10px 28px rgba(36,52,71,.09);
  }
  *{box-sizing:border-box}
  body{margin:0;font-family:"Microsoft YaHei","PingFang SC",system-ui,sans-serif;background:var(--bg);color:var(--ink);min-height:100vh;display:flex;flex-direction:column}
  header{background:linear-gradient(120deg,#2f80ed,#1d4ed8);color:#fff;padding:16px 22px;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:10px}
  header h1{margin:0;font-size:20px}
  header .sub{font-size:12px;opacity:.88;margin-top:3px}
  .pill{background:rgba(255,255,255,.18);padding:6px 12px;border-radius:999px;font-size:13px}
  main{flex:1;max-width:860px;width:100%;margin:22px auto;padding:0 16px}

  /* 开始界面 */
  .start-screen{background:var(--card);border:1px solid var(--line);border-radius:20px;box-shadow:var(--shadow);padding:48px 28px;text-align:center}
  .start-emoji{font-size:64px;line-height:1}
  .start-screen h2{margin:16px 0 8px;font-size:26px}
  .start-screen p{color:var(--muted);line-height:1.8;max-width:520px;margin:0 auto 26px;font-size:15px}
  .rules{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;max-width:620px;margin:0 auto 28px;text-align:left}
  .rule{background:var(--soft);border:1px solid var(--line);border-radius:12px;padding:12px 14px;font-size:13px;line-height:1.6}
  .rule b{display:block;color:var(--primary-d);margin-bottom:3px;font-size:14px}
  @media(max-width:600px){.rules{grid-template-columns:1fr}}

  .btn{cursor:pointer;border:0;border-radius:12px;padding:12px 26px;font-size:16px;font-weight:700;transition:.15s}
  .btn-p{background:var(--primary);color:#fff}
  .btn-p:hover{background:var(--primary-d)}
  .btn-p:disabled{opacity:.5;cursor:not-allowed}
  .btn-g{background:var(--soft);color:var(--primary-d);border:1px solid var(--line)}

  /* 接诊界面 */
  .hud{display:flex;flex-wrap:wrap;gap:10px 18px;align-items:center;justify-content:space-between;background:var(--card);border:1px solid var(--line);border-radius:14px;padding:12px 18px;box-shadow:var(--shadow);margin-bottom:16px;font-size:14px}
  .stats{display:flex;gap:16px;flex-wrap:wrap;align-items:center}
  .stats b{font-size:17px;color:var(--primary-d)}
  .hearts{letter-spacing:3px;font-size:18px}
  .heart-off{opacity:.22;filter:grayscale(1)}
  .timer{display:inline-flex;align-items:center;gap:6px;background:#fff4e5;border:1px solid #fed7aa;color:#b45309;padding:5px 12px;border-radius:999px;font-weight:700;font-variant-numeric:tabular-nums}
  .timer.urgent{background:#fee2e2;border-color:#fca5a5;color:#b91c1c;animation:pulse 0.8s infinite}
  @keyframes pulse{0%,100%{transform:scale(1)}50%{transform:scale(1.06)}}

  .case-card{background:var(--card);border:1px solid var(--line);border-radius:18px;box-shadow:var(--shadow);padding:24px 26px}
  .patient{display:flex;align-items:center;gap:18px;border-bottom:1px dashed var(--line);padding-bottom:18px;margin-bottom:20px}
  .patient .big{font-size:58px;line-height:1}
  .patient h2{margin:0 0 6px;font-size:21px}
  .patient .meta{font-size:13px;color:var(--muted);display:flex;gap:14px;flex-wrap:wrap}
  .symptom-title{font-size:14px;font-weight:700;color:var(--primary-d);margin:0 0 8px}
  .symptoms{margin:0;padding-left:20px;line-height:1.9;font-size:15px}
  .q-title{font-size:16px;font-weight:700;margin:18px 0 12px}
  .options{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-top:6px}
  @media(max-width:600px){.options{grid-template-columns:1fr}}
  .opt{
    position:relative;display:flex;align-items:center;gap:13px;
    text-align:left;background:linear-gradient(180deg,#fff,#f8fbff);
    border:2px solid #dbe8f7;border-radius:16px;padding:15px 18px;
    font-size:15px;font-weight:600;font-family:inherit;color:var(--ink);
    cursor:pointer;transition:transform .16s,box-shadow .16s,border-color .16s,background .16s;
    box-shadow:0 3px 10px rgba(36,52,71,.05);
  }
  .opt::before{
    content:attr(data-letter);flex:0 0 30px;height:30px;border-radius:9px;
    background:var(--soft);color:var(--primary-d);font-weight:800;font-size:14px;
    display:grid;place-items:center;border:1px solid #cfe2fa;transition:.16s;
  }
  .opt:hover:not(:disabled){
    transform:translateY(-2px);border-color:var(--primary);
    background:linear-gradient(180deg,#fff,#eef6ff);
    box-shadow:0 8px 20px rgba(47,128,237,.16);
  }
  .opt:hover:not(:disabled)::before{background:var(--primary);color:#fff;border-color:var(--primary)}
  .opt:active:not(:disabled){transform:translateY(0)}
  .opt:disabled{cursor:default;opacity:.88}
  .opt.correct{border-color:var(--ok);background:linear-gradient(180deg,#f0fdf4,#dcfce7);color:#14532d;box-shadow:0 6px 16px rgba(22,163,74,.15)}
  .opt.correct::before{background:var(--ok);color:#fff;border-color:var(--ok)}
  .opt.wrong{border-color:var(--bad);background:linear-gradient(180deg,#fef2f2,#fee2e2);color:#7f1d1d}
  .opt.wrong::before{background:var(--bad);color:#fff;border-color:var(--bad)}
  .opt.miss{border-color:var(--gold);background:linear-gradient(180deg,#fffbeb,#fef3c7);color:#78350f}
  .opt.miss::before{background:var(--gold);color:#fff;border-color:var(--gold)}

  .feedback{margin-top:18px;border-radius:12px;padding:14px 16px;font-size:14px;line-height:1.7;display:none}
  .feedback.show{display:block}
  .feedback.ok{background:#e9f9ef;border:1px solid #bbf7d0;color:#14532d}
  .feedback.err{background:#fef0f0;border:1px solid #fecaca;color:#7f1d1d}
  .feedback b{font-size:15px}
  .next-row{margin-top:16px;text-align:right}

  /* 结算界面 */
  .over-screen{background:var(--card);border:1px solid var(--line);border-radius:20px;box-shadow:var(--shadow);padding:44px 28px;text-align:center}
  .over-screen h2{margin:0 0 10px;font-size:26px}
  .over-screen .score-big{font-size:44px;font-weight:800;color:var(--primary-d);margin:10px 0}
  .over-screen p{color:var(--muted);line-height:1.8}
  .hidden{display:none!important}
</style>
</head>
<body>

<header>
  <div>
    <h1>🐾 小动物兽医诊所</h1>
    <div class="sub">看症状、辨疾病，当一名靠谱的兽医</div>
  </div>
  <div class="pill" id="headerPill">待开诊</div>
</header>

<main>
  <!-- 开始界面 -->
  <section class="start-screen" id="startScreen">
    <div class="start-emoji">🩺🐱🐶🐄🐑🐔</div>
    <h2>欢迎来到兽医诊所</h2>
    <p>猫、狗、牛、羊、鸡轮流来就诊，每种动物各有 5 种常见病。根据主诉症状，从 4 个选项里选出唯一正确的疾病诊断。</p>
    <div class="rules">
      <div class="rule"><b>① 四选一诊断</b>每题仅 1 个正确答案，选对得 1 分并自动进入下一位。</div>
      <div class="rule"><b>② 60 秒倒计时</b>每例限时 1 分钟，超时扣 1 条命并自动进入下一位。</div>
      <div class="rule"><b>③ 三条命</b>选错扣 1 条并公布答案，点「下一位」继续；命数归零结束本局。</div>
    </div>
    <button class="btn btn-p" id="btnStart">开始游戏</button>
  </section>

  <!-- 接诊界面 -->
  <section id="gameScreen" class="hidden">
    <div class="hud">
      <div class="stats">
        <span>得分 <b id="scoreVal">0</b></span>
        <span>生命 <span class="hearts" id="heartsVal">❤️❤️❤️</span></span>
        <span>接诊 <b id="caseNo">1</b></span>
        <span class="timer" id="timerVal">⏱ 60s</span>
      </div>
      <span style="color:var(--muted);font-size:13px" id="tipText">选出正确疾病即可得分</span>
    </div>

    <div class="case-card">
      <div class="patient">
        <div class="big" id="pEmoji">🐱</div>
        <div>
          <h2 id="pName">来诊小动物</h2>
          <div class="meta">
            <span id="pVital"></span>
            <span id="pTag"></span>
          </div>
        </div>
      </div>

      <p class="symptom-title">📋 主诉症状</p>
      <ul class="symptoms" id="pSymptoms"></ul>

      <p class="q-title">请判断它得了什么病？（单选）</p>
      <div class="options" id="optBox"></div>

      <div class="feedback" id="feedback"></div>
      <div class="next-row">
        <button class="btn btn-p hidden" id="btnNext">下一位 →</button>
      </div>
    </div>
  </section>

  <!-- 结束界面 -->
  <section id="overScreen" class="over-screen hidden">
    <div style="font-size:54px" id="overEmoji">🏥</div>
    <h2 id="overTitle">今日接诊结束</h2>
    <div class="score-big" id="overScore">0 分</div>
    <p id="overDesc"></p>
    <div style="margin-top:24px">
      <button class="btn btn-p" id="btnRestart">返回开始界面</button>
    </div>
  </section>
</main>

<script>
// 5 种动物 × 每种 5 种常见病
const DATA = [
  { key:'cat', name:'猫', emoji:'🐱', diseases:[
    {id:'cat_uri', name:'猫上呼吸道感染（猫鼻支/杯状）', sym:['打喷嚏、流鼻涕','眼睛分泌物多、结膜炎','食欲下降、发热'], vital:'体温 39.6℃ · 精神略差', tip:'疱疹/杯状病毒常见，需隔离防传染，抗生素只防继发感染。'},
    {id:'cat_hairball', name:'毛球症', sym:['频繁干呕、吐出毛团','食欲时好时坏','排便偏干、偶尔便秘'], vital:'体温 38.5℃ · 腹软', tip:'长毛猫高发，勤梳毛+化毛膏比发病后处理更重要。'},
    {id:'cat_uti', name:'猫下泌尿道综合征（膀胱炎/尿闭）', sym:['频繁进猫砂盆但尿少','排尿时嚎叫、痛苦','尿血或舔尿道口'], vital:'体温 38.7℃ · 膀胱胀大（公猫危险）', tip:'公猫尿道细，尿闭超24小时可致肾衰，属急诊。'},
    {id:'cat_otitis', name:'猫耳螨/外耳炎', sym:['频繁甩头、抓耳朵','耳道有黑褐色分泌物','耳朵有异味'], vital:'体温 38.4℃ · 耳廓敏感', tip:'镜检见耳螨虫体；多猫家庭要同步驱虫与环境消毒。'},
    {id:'cat_pan', name:'猫泛白细胞减少症（猫瘟）', sym:['剧烈呕吐、腹泻','高热后突然不吃不喝','幼猫迅速脱水虚弱'], vital:'体温 40.2℃ · 白细胞显著降低', tip:'未免疫幼猫致死率高，核心是隔离+输液支持疗法。'}
  ]},
  { key:'dog', name:'狗', emoji:'🐶', diseases:[
    {id:'dog_parvo', name:'犬细小病毒病', sym:['呕吐、腥臭血便','突然不吃、精神沉郁','幼犬快速脱水'], vital:'体温 39.8℃ · 白细胞低', tip:'CPV抗原阳性；未打全疫苗幼犬高发，血便带腥味是典型信号。'},
    {id:'dog_otitis', name:'犬外耳炎（细菌/马拉色菌）', sym:['甩头、摩擦耳朵','耳道红肿有异味','分泌物呈黄褐色或油脂样'], vital:'体温 38.6℃ · 触耳躲闪', tip:'垂耳犬、洗澡后未擦干易发，别乱滴人用药。'},
    {id:'dog_gastro', name:'犬急性肠胃炎', sym:['呕吐、腹泻但无血','食欲废绝1天','轻微腹痛'], vital:'体温 38.9℃ · 轻度脱水', tip:'多与换粮/偷吃有关，需先排除细小和异物。'},
    {id:'dog_heartworm', name:'犬心丝虫病', sym:['运动后易咳嗽、气喘','耐力下降、消瘦','严重时有腹水'], vital:'体温 38.5℃ · 心率偏快', tip:'蚊虫传播；驱虫须在兽医监护下分阶段进行。'},
    {id:'dog_hip', name:'犬髋关节发育不良', sym:['起身困难、不爱上下楼','后肢跛行、兔子跳步态','活动后疼痛'], vital:'体温 38.4℃ · 髋部压痛', tip:'大型犬常见，X光可确诊，幼年控重是重要预防手段。'}
  ]},
  { key:'cow', name:'牛', emoji:'🐄', diseases:[
    {id:'cow_mast', name:'奶牛乳房炎', sym:['乳房红肿热痛','乳汁稀薄有凝块/血丝','产奶量骤降、拒按'], vital:'体温 39.8℃ · 体细胞数升高', tip:'乳汁细菌培养可确诊，弃奶期须遵守休药规定。'},
    {id:'cow_bloat', name:'牛瘤胃臌气（胀肚）', sym:['左侧腹围急剧膨大','叩诊呈鼓音、呼吸急促','不安、反刍停止'], vital:'体温 38.6℃ · 左肷部鼓胀', tip:'采食大量嫩草/豆科后易发，急性臌气可窒息，需穿刺放气。'},
    {id:'cow_fmd', name:'口蹄疫', sym:['口腔、蹄部、乳头出现水疱','流涎、跛行、不敢站立','多维呈地方性暴发'], vital:'体温 40.5℃ · 高度接触传染', tip:'法定传染病！立即隔离上报，严禁私自治疗流转。'},
    {id:'cow_met', name:'奶牛产后子宫内膜炎', sym:['产后恶露臭、持续排脓','发情延迟或不发情','低热、食欲差'], vital:'体温 39.5℃ · 阴道排脓性分泌物', tip:'产后护理/胎衣不下易诱发，影响下次受孕。'},
    {id:'cow_lameness', name:'牛蹄病（腐蹄病/蹄叶炎）', sym:['跛行、站立时患蹄负重轻','蹄间隙红肿溃烂、恶臭','蹄底可见溃疡或过度生长'], vital:'体温 38.8℃ · 蹄部敏感', tip:'圈舍潮湿泥泞是主因，定期修蹄和蹄浴可预防。'}
  ]},
  { key:'sheep', name:'羊', emoji:'🐑', diseases:[
    {id:'sheep_ppr', name:'羊小反刍兽疫（PPR）', sym:['发热、口腔糜烂流涎','腹泻、咳嗽、眼鼻分泌物','群发、死亡率较高'], vital:'体温 40.8℃ · 高度传染', tip:'重大动物疫病！立即隔离上报，疫苗免疫是核心防控。'},
    {id:'sheep_scab', name:'羊疥癣（螨病）', sym:['剧烈瘙痒、蹭墙啃咬','被毛脱落、皮肤结痂','多在秋冬群发'], vital:'体温 38.5℃ · 皮屑镜检阳性', tip:'接触传播，必须全群药浴才能断根。'},
    {id:'sheep_enterotox', name:'羊肠毒血症（软肾病）', sym:['突然死亡、死前抽搐','病程极短、多见于膘情好羊','剖检肾软化、肠道出血'], vital:'常突发于采食过量精料后', tip:'又称软肾病，以疫苗免疫和控精料预防为主。'},
    {id:'sheep_footrot', name:'羊腐蹄病', sym:['跛行、蹄间溃烂流脓','蹄壳变形、恶臭','潮湿草地高发'], vital:'体温 38.7℃ · 蹄部肿痛', tip:'湿冷环境是最大诱因，修蹄清创+干燥蹄浴。'},
    {id:'sheep_bloat', name:'羊瘤胃臌气', sym:['左腹迅速胀大、叩之鼓音','呼吸急促、流涎','采食嫩苜蓿/露水草后发'], vital:'体温 38.6℃ · 左肷部膨隆', tip:'豆科牧草最易引发，放牧前先晒露水。'}
  ]},
  { key:'chicken', name:'鸡', emoji:'🐔', diseases:[
    {id:'chick_nd', name:'鸡新城疫（ND）', sym:['呼吸困难、伸颈张口','下痢、产蛋骤降','神经症状（扭颈）与高死亡率'], vital:'体温 43℃ · 全群迅速波及', tip:'烈性传染病，按法规处置，疫苗免疫程序是根本。'},
    {id:'chick_cocc', name:'鸡球虫病', sym:['下痢带血、羽毛松乱','消瘦、扎堆、饮水增多','地面平养雏鸡高发'], vital:'体温 42℃ · 粪便带血丝/血便', tip:'粪便镜检见卵囊；抗球虫药需轮换防耐药。'},
    {id:'chick_ib', name:'鸡传染性支气管炎（IB）', sym:['咳嗽、喷嚏、气管啰音','产蛋下降、蛋壳变薄畸形','肾型可见花斑肾与死亡'], vital:'体温 42.5℃ · 呼吸道症状明显', tip:'病原/血清学检测确诊，血清型多需匹配免疫。'},
    {id:'chick_pullorum', name:'鸡白痢', sym:['雏鸡糊肛、排白色石灰样粪','精神萎靡、不吃、死亡率较高','成鸡可隐性带菌'], vital:'体温 42℃ · 脐部/卵黄吸收不良', tip:'沙门氏菌经蛋垂直传播，净化种鸡群才是治本。'},
    {id:'chick_resp', name:'鸡慢性呼吸道病（支原体）', sym:['咳嗽、气管啰音、流鼻液','眼结膜红肿、眼睑肿胀','生长缓慢、产蛋下降'], vital:'体温 42.2℃ · 病程迁延', tip:'常与ND/IB混感，改善通风、降氨气很关键。'}
  ]}
];

const $ = id => document.getElementById(id);
let pool = [], idx = 0, score = 0, lives = 3, answered = false, current = null;
let timerId = null, timeLeft = 60, autoNextId = null;

function clearTimers(){
  if(timerId){ clearInterval(timerId); timerId=null; }
  if(autoNextId){ clearTimeout(autoNextId); autoNextId=null; }
}

function renderTimer(){
  const el = $('timerVal');
  el.textContent = `⏱ ${timeLeft}s`;
  el.classList.toggle('urgent', timeLeft<=10);
}

function startTimer(){
  clearTimers();
  timeLeft = 60;
  renderTimer();
  timerId = setInterval(()=>{
    if(answered){ clearInterval(timerId); timerId=null; return; }
    timeLeft--;
    renderTimer();
    if(timeLeft<=0){
      clearInterval(timerId); timerId=null;
      onTimeout();
    }
  },1000);
}

function onTimeout(){
  if(answered) return;
  answered = true;
  lives--;
  const correct = current.disease;
  const allBtns = $('optBox').querySelectorAll('.opt');
  allBtns.forEach(b=>b.disabled=true);
  allBtns.forEach(b=>{ if(b.textContent===correct.name) b.classList.add('miss'); });

  $('heartsVal').innerHTML = Array.from({length:3},(_,i)=>
    `<span class="${i<lives?'':'heart-off'}">❤️</span>`).join('');
  const fb = $('feedback');
  fb.className='feedback err show';
  fb.innerHTML = `<b>⏰ 时间到！扣 1 条命（剩余 ${lives} 条）</b><br><b>正确答案：${correct.name}</b><br>${correct.tip}<br><span style="color:#991b1b">即将自动进入下一位……</span>`;
  $('tipText').textContent = lives>0 ? '超时，马上接诊下一位' : '生命已用完，本局即将结束';
  autoNextId = setTimeout(()=>{ if(lives<=0) endGame(); else { idx++; showCase(); } }, 1500);
}

function shuffle(a){
  const r = a.slice();
  for(let i=r.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[r[i],r[j]]=[r[j],r[i]]}
  return r;
}

function buildPool(){
  const arr=[];
  DATA.forEach(animal=>animal.diseases.forEach(disease=>arr.push({animal,disease})));
  return shuffle(arr);
}

function startGame(){
  clearTimers();
  pool = buildPool();
  idx = 0; score = 0; lives = 3;
  $('startScreen').classList.add('hidden');
  $('overScreen').classList.add('hidden');
  $('gameScreen').classList.remove('hidden');
  $('headerPill').textContent = '接诊中';
  showCase();
}

function showCase(){
  if(lives<=0){ endGame(); return; }
  answered = false;
  current = pool[idx];
  const {animal,disease} = current;

  $('scoreVal').textContent = score;
  $('caseNo').textContent = idx+1;
  $('heartsVal').innerHTML = Array.from({length:3},(_,i)=>
    `<span class="${i<lives?'':'heart-off'}">❤️</span>`).join('');
  $('tipText').textContent = '四选一，判断正确疾病';

  $('pEmoji').textContent = animal.emoji;
  $('pName').textContent = `第 ${idx+1} 位 · ${animal.name}`;
  $('pVital').textContent = '体征：'+disease.vital;
  $('pTag').textContent = '请在以下 4 个诊断中选出唯一正确项';
  $('pSymptoms').innerHTML = '';
  disease.sym.forEach(s=>{
    const li=document.createElement('li'); li.textContent=s; $('pSymptoms').appendChild(li);
  });

  const wrongs = shuffle(animal.diseases.filter(d=>d.id!==disease.id)).slice(0,3);
  const opts = shuffle([disease, ...wrongs]);
  const box = $('optBox'); box.innerHTML='';
  const letters = ['A','B','C','D'];
  opts.forEach((d,i)=>{
    const btn=document.createElement('button');
    btn.className='opt'; btn.textContent=d.name; btn.dataset.letter=letters[i];
    btn.onclick=()=>choose(d,btn);
    box.appendChild(btn);
  });

  $('feedback').className='feedback';
  $('btnNext').classList.add('hidden');
  startTimer();
}

function choose(picked, btn){
  if(answered) return;
  answered = true;
  if(timerId){ clearInterval(timerId); timerId=null; }
  const correct = current.disease;
  const allBtns = $('optBox').querySelectorAll('.opt');
  allBtns.forEach(b=>b.disabled=true);

  const fb = $('feedback');
  if(picked.id===correct.id){
    score++;
    btn.classList.add('correct');
    fb.className='feedback ok show';
    fb.innerHTML = `<b>✅ 诊断正确！+1 分</b><br>病例：${correct.name}。${correct.tip}<br><span style="color:#166534">自动进入下一位……</span>`;
    $('scoreVal').textContent = score;
    $('tipText').textContent = '判断正确，马上接诊下一位';
    setTimeout(()=>{ idx++; showCase(); }, 1100);
  } else {
    lives--;
    btn.classList.add('wrong');
    allBtns.forEach(b=>{ if(b.textContent===correct.name) b.classList.add('miss'); });
    $('heartsVal').innerHTML = Array.from({length:3},(_,i)=>
      `<span class="${i<lives?'':'heart-off'}">❤️</span>`).join('');
    fb.className='feedback err show';
    fb.innerHTML = `<b>❌ 诊断错误，扣 1 条命（剩余 ${lives} 条）</b><br>你选了：${picked.name}<br><b>正确答案：${correct.name}</b><br>${correct.tip}`;
    $('tipText').textContent = lives>0 ? '点击「下一位」继续接诊' : '生命已用完，点击「下一位」查看结算';
    $('btnNext').classList.remove('hidden');
  }
}

function nextCase(){
  if(lives<=0){ endGame(); return; }
  idx++;
  showCase();
}

function endGame(){
  clearTimers();
  $('gameScreen').classList.add('hidden');
  $('overScreen').classList.remove('hidden');
  $('headerPill').textContent = '今日停诊';
  $('overEmoji').textContent = score>=15?'🏆':score>=8?'🩺':'💤';
  $('overTitle').textContent = '三条命已用完 · 接诊结束';
  $('overScore').textContent = score + ' 分';
  $('overDesc').textContent = `本局共接诊 ${idx+1} 位小动物，正确诊断 ${score} 例。`
    + (score>=15?' 医术扎实，是诊所的顶梁柱！':score>=8?' 有模有样，再练练就稳了。':' 别灰心，多记几种典型症状再来～');
}

function backToStart(){
  clearTimers();
  $('gameScreen').classList.add('hidden');
  $('overScreen').classList.add('hidden');
  $('startScreen').classList.remove('hidden');
  $('headerPill').textContent = '待开诊';
}

$('btnStart').onclick = startGame;
$('btnNext').onclick = nextCase;
$('btnRestart').onclick = backToStart;
</script>
</body>
</html>
