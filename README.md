# NMT-preparation1.1
<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta http-equiv="X-Content-Type-Options" content="nosniff">
<meta http-equiv="X-Frame-Options" content="DENY">
<meta name="referrer" content="strict-origin-when-cross-origin">
<title>НМТ Академія — Підготовка 2025/2026</title>
<link href="https://fonts.googleapis.com/css2?family=Unbounded:wght@400;600;700;900&family=Manrope:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
:root {
  --bg:#030b16; --surface:#071525; --surface2:#0c1e32; --surface3:#122a45; --surface4:#163556;
  --border:rgba(100,160,220,.09); --border2:rgba(100,160,220,.16); --border3:rgba(130,185,235,.28);
  --text:#dce8f4; --text-muted:#7c9cbb; --text-dim:#4a6b8a;
  --accent:#3b8aed; --accent2:#2563c4; --accent3:#22a3dc;
  --accent-glow:rgba(59,138,237,.32); --accent-soft:rgba(59,138,237,.14); --accent-ring:rgba(59,138,237,.22);
  --coin:#c9a227; --xp:#7eb8ff; --success:#2eb87a; --error:#e85555; --warn:#e5a01a;
  --radius:18px; --radius-sm:10px; --radius-xs:6px;
  --shadow:0 4px 28px rgba(0,8,24,.65); --shadow-lg:0 16px 56px rgba(0,10,30,.78);
  --glow:0 0 48px rgba(37,99,196,.22);
  --font-display:'Unbounded',sans-serif; --font-body:'Manrope',sans-serif;
  --tr:.28s cubic-bezier(.4,0,.2,1);
}
html { font-family:var(--font-body); background:var(--bg); color:var(--text); scroll-behavior:smooth; }
body { min-height:100vh; overflow-x:hidden; }
a { color:var(--accent); text-decoration:none; }
.screen { display:none; min-height:100vh; animation:fadeIn .4s ease; }
.screen.active { display:flex; }
@keyframes fadeIn { from{opacity:0;transform:translateY(10px)} to{opacity:1;transform:none} }

.auth-bg {
  position:fixed; inset:0; z-index:0;
  background:
    radial-gradient(ellipse 90% 55% at 50% -8%, rgba(45,120,210,.22) 0%, transparent 58%),
    radial-gradient(ellipse 50% 42% at 92% 92%, rgba(30,90,180,.18) 0%, transparent 52%),
    radial-gradient(ellipse 40% 32% at 6% 70%, rgba(20,140,200,.10) 0%, transparent 48%),
    linear-gradient(180deg,#050f1f 0%,var(--bg) 45%,#020812 100%);
}
.auth-bg::before {
  content:''; position:absolute; inset:0;
  background-image: radial-gradient(circle, rgba(120,175,230,.035) 1px, transparent 1px);
  background-size:36px 36px;
}
.auth-wrap { position:relative; z-index:1; display:flex; align-items:center; justify-content:center; min-height:100vh; padding:24px; }
.auth-card { background:var(--surface); border:1px solid var(--border2); border-radius:28px; padding:clamp(32px,5vw,52px) clamp(24px,5vw,48px); width:100%; max-width:460px; box-shadow:var(--shadow-lg),var(--glow); }
.auth-logo { display:flex; align-items:center; gap:14px; margin-bottom:8px; }
.auth-logo-icon { width:50px; height:50px; border-radius:14px; background:linear-gradient(135deg,var(--accent),var(--accent2)); display:flex; align-items:center; justify-content:center; font-size:22px; box-shadow:0 4px 22px rgba(37,99,196,.45); flex-shrink:0; }
.auth-logo h1 { font-family:var(--font-display); font-size:1.3rem; font-weight:700; line-height:1.2; background:linear-gradient(135deg,#9ec5f2,var(--accent3)); -webkit-background-clip:text; -webkit-text-fill-color:transparent; }
.auth-logo span { font-size:.62rem; color:var(--text-muted); font-weight:400; letter-spacing:.05em; display:block; -webkit-text-fill-color:var(--text-muted); }
.auth-subtitle { color:var(--text-muted); font-size:.88rem; margin-bottom:30px; line-height:1.5; }
.auth-tabs { display:flex; gap:4px; background:var(--surface2); border-radius:var(--radius-sm); padding:4px; margin-bottom:28px; border:1px solid var(--border); }
.auth-tab { flex:1; padding:9px; border:none; border-radius:8px; cursor:pointer; font-family:var(--font-display); font-size:.75rem; font-weight:700; color:var(--text-muted); background:transparent; transition:all var(--tr); }
.auth-tab.active { background:var(--surface3); color:var(--text); box-shadow:0 2px 12px rgba(0,0,0,.5); }

.form-group { margin-bottom:16px; position:relative; }
.form-group label { display:block; font-size:.76rem; font-weight:700; color:var(--text-muted); text-transform:uppercase; letter-spacing:.09em; margin-bottom:7px; }
.form-group input { width:100%; padding:13px 16px; background:var(--surface3); border:1.5px solid var(--border2); border-radius:var(--radius-sm); color:var(--text); font-family:var(--font-body); font-size:.95rem; transition:border-color var(--tr),box-shadow var(--tr); outline:none; -webkit-text-fill-color:var(--text); caret-color:var(--accent2); }
.form-group input::placeholder { color:var(--text-dim); }
.form-group input:focus { border-color:var(--accent); box-shadow:0 0 0 3px var(--accent-ring); }
.form-group input.valid { border-color:var(--success); }
.form-group input.invalid { border-color:var(--error); }
.form-group input.typing { border-color:var(--border2)!important; box-shadow:none!important; }
.field-hint { font-size:.75rem; margin-top:5px; min-height:18px; transition:color var(--tr); color:var(--text-dim); }
.field-hint.ok { color:var(--success); }
.field-hint.err { color:var(--error); }
.field-hint.info { color:var(--text-muted); }

.password-wrap { position:relative; }
.password-wrap input { padding-right:44px; }
.toggle-pw { position:absolute; right:12px; top:50%; transform:translateY(-50%); background:none; border:none; cursor:pointer; color:var(--text-muted); font-size:1rem; padding:4px; transition:color var(--tr); }
.toggle-pw:hover { color:var(--text); }

.pw-strength { margin-top:8px; }
.pw-strength-bar { display:flex; gap:4px; margin-bottom:4px; }
.pw-strength-seg { flex:1; height:4px; border-radius:2px; background:var(--surface2); transition:background var(--tr); }
.pw-strength-seg.weak { background:var(--error); }
.pw-strength-seg.medium { background:var(--warn); }
.pw-strength-seg.strong { background:var(--success); }
.pw-strength-label { font-size:.72rem; color:var(--text-muted); }

.btn-primary { width:100%; padding:14px; margin-top:6px; background:linear-gradient(135deg,var(--accent),var(--accent2)); border:none; border-radius:var(--radius-sm); color:#f0f7ff; font-family:var(--font-display); font-size:.88rem; font-weight:700; cursor:pointer; letter-spacing:.02em; transition:opacity var(--tr),transform var(--tr); display:flex; align-items:center; justify-content:center; gap:8px; }
.btn-primary:hover:not(:disabled){ opacity:.87; transform:translateY(-1px); }
.btn-primary:disabled{ opacity:.5; cursor:not-allowed; transform:none; }
.btn-primary .spinner{ width:16px; height:16px; border:2px solid rgba(200,225,255,.35); border-top-color:#f0f7ff; border-radius:50%; animation:spin .7s linear infinite; display:none; }
.btn-primary.loading .spinner { display:block; }
.btn-primary.loading .btn-text { display:none; }

.auth-switch { text-align:center; margin-top:18px; font-size:.8rem; color:var(--text-muted); }
.auth-switch span { color:var(--accent); cursor:pointer; font-weight:600; }
.auth-switch span:hover { text-decoration:underline; }

.alert-box{ padding:12px 16px; border-radius:var(--radius-sm); margin-bottom:14px; font-size:.85rem; display:none; align-items:center; gap:8px; }
.alert-box.error{ background:rgba(239,68,68,.12); border:1px solid rgba(239,68,68,.3); color:#fca5a5; display:flex; }
.alert-box.success{ background:rgba(34,197,94,.12); border:1px solid rgba(34,197,94,.3); color:#86efac; display:flex; }
@keyframes spin{ to{transform:rotate(360deg)} }

#app-screen { flex-direction:column; }
.app-header{ background:rgba(4,14,28,.94); border-bottom:1px solid var(--border2); padding:0 clamp(16px,4vw,48px); height:66px; display:flex; align-items:center; justify-content:space-between; position:sticky; top:0; z-index:100; backdrop-filter:blur(20px); box-shadow:0 1px 0 var(--border2); }
.header-logo{ font-family:var(--font-display); font-size:.9rem; font-weight:700; cursor:pointer; background:linear-gradient(135deg,#b8d4f0 0%,var(--accent) 55%,var(--accent3) 100%); -webkit-background-clip:text; -webkit-text-fill-color:transparent; white-space:nowrap; }
.header-right{ display:flex; align-items:center; gap:12px; }
.coin-badge{ display:flex; align-items:center; gap:6px; background:rgba(30,55,90,.55); border:1px solid rgba(201,162,39,.35); padding:6px 13px; border-radius:30px; font-weight:700; font-size:.88rem; color:var(--coin); white-space:nowrap; }
.xp-badge{ display:flex; align-items:center; gap:5px; background:rgba(40,70,120,.55); border:1px solid rgba(126,184,255,.35); padding:6px 12px; border-radius:30px; font-weight:700; font-size:.82rem; color:var(--xp); white-space:nowrap; }
.user-btn{ display:flex; align-items:center; gap:8px; background:var(--surface2); border:1px solid var(--border); border-radius:30px; padding:5px 14px 5px 5px; cursor:pointer; transition:border-color var(--tr); }
.user-btn:hover{ border-color:var(--accent); }
.user-avatar{ width:32px; height:32px; border-radius:50%; background:linear-gradient(135deg,var(--accent),var(--accent2)); display:flex; align-items:center; justify-content:center; font-family:var(--font-display); font-size:.72rem; font-weight:700; color:#f0f7ff; }
.user-name-header{ font-size:.82rem; font-weight:600; }
.btn-logout{ background:none; border:1px solid var(--border); border-radius:8px; color:var(--text-muted); font-family:var(--font-body); font-size:.78rem; padding:6px 12px; cursor:pointer; transition:all var(--tr); }
.btn-logout:hover{ border-color:var(--error); color:var(--error); }

.app-content{ flex:1; padding:clamp(20px,4vw,48px) clamp(16px,5vw,80px); max-width:1200px; margin:0 auto; width:100%; }
#dashboard{ display:none; }
#dashboard.active{ display:block; }
#subject-view,#theory-view,#test-view,#result-view,#security-view,#friends-view,#shop-view,#profile-view{ display:none; }
#subject-view.active,#theory-view.active,#test-view.active,#result-view.active,#security-view.active,#friends-view.active,#shop-view.active,#profile-view.active{ display:block; }

/* ... остальные стили оставь как в первом файле без изменений ... */
</style>
</head>
<body>

<div id="auth-screen" class="screen active">
  <div class="auth-bg"></div>
  <div class="auth-wrap">
    <div class="auth-card">
      <div class="auth-logo">
        <div class="auth-logo-icon">🎓</div>
        <h1>НМТ Академія<span>Підготовка до іспитів 2025/2026</span></h1>
      </div>
      <p class="auth-subtitle">Інтерактивний тренажер — навчайся, проходь тести, збирай монети і XP.</p>
      <div class="auth-tabs">
        <button type="button" class="auth-tab active" id="tab-login" onclick="switchAuthTab('login')">Увійти</button>
        <button type="button" class="auth-tab" id="tab-register" onclick="switchAuthTab('register')">Реєстрація</button>
      </div>
      <div id="alert-box" class="alert-box"></div>
      <div id="form-login">
        <div class="form-group"><label>Логін або Email</label><input type="text" id="login-ident" placeholder="user або user@gmail.com" autocomplete="username"></div>
        <div class="form-group"><label>Пароль</label><div class="password-wrap"><input type="password" id="login-pw" placeholder="••••••••" autocomplete="current-password"><button type="button" class="toggle-pw" onclick="togglePw('login-pw',this)">👁</button></div></div>
        <button type="button" class="btn-primary" id="btn-login" onclick="handleLogin()"><span class="btn-text">Увійти →</span><div class="spinner"></div></button>
        <p class="auth-switch">Немає акаунту? <span onclick="switchAuthTab('register')">Зареєструватись</span></p>
      </div>
      <div id="form-register" style="display:none">
        <div class="form-group"><label>Ім'я</label><input type="text" id="reg-name" placeholder="Олена або Олена Коваль" onblur="validateName(true)" autocomplete="name"><div class="field-hint info" id="hint-name">Мінімум 2 символи</div></div>
        <div class="form-group"><label>Email</label><input type="email" id="reg-email" placeholder="user@gmail.com" onblur="validateEmail(true)" autocomplete="email"><div class="field-hint info" id="hint-email">Введіть дійсний email</div></div>
        <div class="form-group"><label>Логін</label><input type="text" id="reg-username" placeholder="olenak_nmt" onblur="validateUsername(true)" autocomplete="username"><div class="field-hint info" id="hint-username">3–20 символів: a-z, 0-9, _</div></div>
        <div class="form-group"><label>Пароль</label><div class="password-wrap"><input type="password" id="reg-pw" placeholder="Мінімум 8 символів" oninput="validatePw(false)" onblur="validatePw(true)" autocomplete="new-password"><button type="button" class="toggle-pw" onclick="togglePw('reg-pw',this)">👁</button></div><div class="pw-strength" id="pw-strength" style="display:none"><div class="pw-strength-bar"><div class="pw-strength-seg" id="ps1"></div><div class="pw-strength-seg" id="ps2"></div><div class="pw-strength-seg" id="ps3"></div><div class="pw-strength-seg" id="ps4"></div></div><div class="pw-strength-label" id="ps-label"></div></div><div class="field-hint info" id="hint-pw">≥8 символів + цифри або великі букви</div></div>
        <div class="form-group"><label>Підтвердити пароль</label><div class="password-wrap"><input type="password" id="reg-pw2" placeholder="Повторіть пароль" onblur="validatePw2(true)" autocomplete="new-password"><button type="button" class="toggle-pw" onclick="togglePw('reg-pw2',this)">👁</button></div><div class="field-hint info" id="hint-pw2"></div></div>
        <button type="button" class="btn-primary" id="btn-register" onclick="handleRegister()"><span class="btn-text">Створити акаунт →</span><div class="spinner"></div></button>
      </div>
    </div>
  </div>
</div>

<!-- Оставь разметку app-screen полностью как в первом файле (магазин/друзья/безпека/профили) -->

<script>
const SUBJECTS = [
  // 1) оставь полностью предметы math/ukr/eng из первого файла
  // 2) объект history ЗАМЕНИ на этот (из второго файла):
  {
    id:'history',
    title:'Історія України',
    icon:'🏛️',
    desc:'Від козацтва до Революції 1917–1921 рр.',
    color:'#e67e22',
    blocks:[
      {title:'Блок 1 · Козацтво і Річ Посполита (XVI–XVII ст.)', ids:['h_lublin','h_sich','h_church','h_revolts']},
      {title:'Блок 2 · Визвольна війна (середина XVII ст.)', ids:['h_khmeln','h_treaties','h_pereiaslav']},
      {title:'Блок 3 · Руїна та Гетьманщина (XVII–XVIII ст.)', ids:['h_ruin','h_mazepa','h_orlik']},
      {title:'Блок 4 · Україна у складі імперій (XIX ст.)', ids:['h_culture19','h_bans']},
      {title:'Блок 5 · Українська революція (1917–1921)', ids:['h_rada','h_hetmanat','h_zunr']}
    ],
    topics: [
      {
  id:'h_lublin',
  title:'Люблінська унія (1569). Стан українських земель',
  meta:'10 питань · ~15 хв',
  theory:`<h2>Люблінська унія (1569) та українські землі</h2>
<h3>Стан до унії</h3>
<p>До 1569 р. українські землі були поділені: <strong>Волинь, Київщина, Поділля</strong> — у складі Великого князівства Литовського (ВКЛ); <strong>Галичина</strong> — у Польщі ще з XIV ст.</p>
<h3>Укладення унії — 1569 р. 📅</h3>
<p>1 липня 1569 р. у Любліні Польща і ВКЛ об'єдналися в <strong>Річ Посполиту</strong>. Волинь, Поділля, Брацлавщина і Київщина перейшли до Польщі.</p>`,
  questions:[
    {q:"У якому році укладено Люблінську унію?",options:["1569","1596","1648","1385"],correct:0,explanation:"Люблінська унія — 1569."},
    {q:"Яка держава утворилась внаслідок Люблінської унії?",options:["Річ Посполита","ВКЛ","Гетьманщина","Польське королівство"],correct:0,explanation:"Польща + ВКЛ = Річ Посполита."},
    {q:"Які українські землі перейшли від ВКЛ до Польщі?",options:["Волинь, Поділля, Київщина","Галичина і Закарпаття","Слобожанщина і Чернігівщина","Буковина і Поділля"],correct:0,explanation:"Ключові: Волинь, Поділля, Київщина."},
    {q:"Що таке «фільварок»?",options:["Шляхетський маєток з панщиною","Козацька фортеця","Монастир","Ратуша"],correct:0,explanation:"Фільварок — господарство шляхти на панщині."},
    {q:"Головний соціальний наслідок Люблінської унії:",options:["Посилення кріпацтва","Автономія","Поширення православ'я","Скасування козацтва"],correct:0,explanation:"Посилились панщина і залежність селян."},
    {q:"Ополячення шляхти означало:",options:["Перехід на польську мову/католицизм","Втечу до козаків","Прийняття православ'я","Переселення"],correct:0,explanation:"Це культурно-релігійна асиміляція."},
    {q:"Галичина ще до 1569 р. належала:",options:["Польщі","Литві","Угорщині","Московії"],correct:0,explanation:"Галичина в складі Польщі з XIV ст."},
    {q:"Річ Посполита існувала у:",options:["1569–1795","1385–1569","1648–1775","1596–1654"],correct:0,explanation:"Від Люблінської унії до 3-го поділу."},
    {q:"Що стало підґрунтям козацьких повстань?",options:["Захист православ'я і боротьба з кріпацтвом","Прагнення шляхетства","Союз з Москвою","Відновлення ВКЛ"],correct:0,explanation:"Соціальний і релігійний тиск."},
    {q:"Сейм у Речі Посполитій — це:",options:["Парламент","Трибунал","Церковний собор","Козацька рада"],correct:0,explanation:"Законодавчий орган."}
  ]
},
{
  id:'h_sich',
  title:'Запорізька Січ. Козацький устрій',
  meta:'10 питань · ~15 хв',
  theory:`<h2>Запорізька Січ і козацький устрій</h2>
<p>Перша відома Січ пов'язана з Дмитром Вишневецьким (~1556, Мала Хортиця). Реєстрове козацтво оформлюється з 1572 р.</p>`,
  questions:[
    {q:"Хто і де (~1556) заснував першу Запорізьку Січ?",options:["Дмитро Вишневецький, Мала Хортиця","Хмельницький, Переяслав","Сагайдачний, Київ","Підкова, Брацлав"],correct:0,explanation:"Традиційно — Вишневецький на Хортиці."},
    {q:"Що означає слово «козак»?",options:["Вільна людина","Воїн-вершник","Охоронець","Торговець"],correct:0,explanation:"Тюркське «вільний»."},
    {q:"З якого року ведуть реєстр козаків?",options:["1572","1648","1596","1556"],correct:0,explanation:"Перший реєстр 1572."},
    {q:"Кошовий отаман — це:",options:["Головний керівник Січі","Суддя","Дипломат","Курінний"],correct:0,explanation:"Вища виборна посада."},
    {q:"Хотинська битва за участі Сагайдачного:",options:["1621","1651","1648","1709"],correct:0,explanation:"Хотин — 1621."},
    {q:"Що зробив Сагайдачний у 1620 р.?",options:["Сприяв відновленню православної ієрархії","Заснував Січ","Підписав унію","Заснував академію"],correct:0,explanation:"Ключова церковна подія."},
    {q:"Курінь — це:",options:["Підрозділ на Січі","Фортеця","Назва Січі","Старшинська посада"],correct:0,explanation:"Бойово-господарська одиниця."},
    {q:"Похід на Кафу 1616 мав мету:",options:["Звільнення бранців","Підкорення Криму","Завоювання Туреччини","Розширення кордонів"],correct:0,explanation:"Антиработорговий рейд."},
    {q:"Запорізька Січ була:",options:["За Дніпровськими порогами","На Поділлі","У Галичині","Біля Чигирина"],correct:0,explanation:"«За порогами»."},
    {q:"Реєстрові козаки відрізнялись тим, що:",options:["Мали платню і привілеї","Жили лише на Січі","Були уніатами","Не мали відмінностей"],correct:0,explanation:"Державна служба Речі Посполитої."}
  ]
},
{
  id:'h_church',
  title:'Берестейська унія (1596). Петро Могила',
  meta:'10 питань · ~15 хв',
  theory:`<h2>Берестейська унія (1596)</h2>
<p>Унія створила греко-католицьку церкву: візантійський обряд + підпорядкування Папі. Петро Могила (з 1632) реформував православну церкву і заснував Києво-Могилянську колегію.</p>`,
  questions:[
    {q:"У якому році укладена Берестейська унія?",options:["1596","1569","1648","1620"],correct:0,explanation:"Берестя, 1596."},
    {q:"Греко-католицька церква — це:",options:["Грецький обряд + влада Папи","Православ'я Константинополя","Латинський католицизм","Протестантизм"],correct:0,explanation:"Суть унії."},
    {q:"Петро Могила заснував:",options:["Києво-Могилянську колегію (1632)","Січ","Острозьку академію","Реєстр"],correct:0,explanation:"Освітня реформа Могили."},
    {q:"Після унії козацтво:",options:["Захищало православ'я","Підтримало унію","Було нейтральним","Прийняло католицизм"],correct:0,explanation:"Козаки — опора православних."},
    {q:"Острозьку академію (1576) заснував:",options:["Костянтин Острозький","Петро Могила","Хмельницький","Вишенський"],correct:0,explanation:"Перша вища школа на укр. землях."},
    {q:"На Берестейському соборі були:",options:["Два паралельні собори","Один спільний","Лише православний","Лише уніатський"],correct:0,explanation:"Уніатський і православний."},
    {q:"Братства — це:",options:["Організації православних міщан","Католицькі ордени","Козацькі ради","Польські клуби"],correct:0,explanation:"Освіта і захист віри."},
    {q:"Острозька Біблія видана у:",options:["1581","1632","1596","1648"],correct:0,explanation:"Друкарня Острога."},
    {q:"Могила домігся:",options:["Юридичного визнання православ'я","Скасування унії","Незалежності козацтва","Реєстру 40 тис."],correct:0,explanation:"Компроміс із владою РП."},
    {q:"Острозьку Біблію надрукував:",options:["Іван Федоров","Петро Могила","Вишневецький","Острозький"],correct:0,explanation:"Першодрукар Федоров."}
  ]
},
{
  id:'h_revolts',
  title:'Козацькі повстання 1620–1638 рр. Ординація',
  meta:'10 питань · ~12 хв',
  theory:`<h2>Повстання і Ординація 1638</h2>
<p>Після повстань Польща ухвалила «Ординацію Війська Запорозького» (1638): реєстр 6000, урізання самоврядування, «золотий спокій» 1638–1648.</p>`,
  questions:[
    {q:"Хто очолив повстання 1594–1596 рр.?",options:["Северин Наливайко","Косинський","Трясило","Павлюк"],correct:0,explanation:"Наливайко страчений у Варшаві."},
    {q:"«Ординація» 1638 означала:",options:["Реєстр 6000 і обмеження прав","Автономію козаків","Мир з Туреччиною","Незалежність"],correct:0,explanation:"Жорстке урізання козацьких прав."},
    {q:"Куруківська угода пов'язана з:",options:["Повстанням 1625 (Жмайло)","Повстанням 1630","Повстанням 1637","Наливайком"],correct:0,explanation:"Реєстр 6000."},
    {q:"Перше велике козацьке повстання очолив:",options:["Криштоф Косинський","Наливайко","Трясило","Хмельницький"],correct:0,explanation:"1591–1593."},
    {q:"«Золотий спокій» 1638–1648 — це:",options:["Тимчасове придушення козацтва","Мир з Туреччиною","Повна гармонія","Економічний розквіт"],correct:0,explanation:"Переддень вибуху 1648."},
    {q:"Головна соціальна причина повстань:",options:["Закріпачення і обмеження реєстру","Монгольська навала","Московська агресія","Занепад торгівлі"],correct:0,explanation:"Фільварки + панщина."},
    {q:"Тарас Федорович (Трясило) — повстання:",options:["1630","1625","1637","1591"],correct:0,explanation:"Лівобережний виступ."},
    {q:"Після «Ординації» старшину:",options:["Призначали польські урядовці","Обирала рада","Затверджував гетьман","Призначав митрополит"],correct:0,explanation:"Скасування виборності."},
    {q:"Після Берестейської унії козаки:",options:["Обороняли православ'я","Підтримували унію","Не втручалися","Приймали католицизм"],correct:0,explanation:"Релігійний фактор повстань."},
    {q:"«Золотий спокій» завершився:",options:["Повстанням Хмельницького 1648","Новою Ординацією","Турецьким вторгненням","Андрусівським миром"],correct:0,explanation:"1648 — початок Визвольної війни."}
  ]
},
{
  id:'h_khmeln',
  title:'Богдан Хмельницький. Битви 1648–1653 рр.',
  meta:'10 питань · ~15 хв',
  theory:`<h2>Визвольна війна 1648–1657</h2>
<p>Перші перемоги 1648: Жовті Води, Корсунь, Пилявці. Поразка під Берестечком (1651) через відступ хана, реванш — Батіг (1652).</p>`,
  questions:[
    {q:"Початок війни Хмельницького:",options:["1648","1649","1651","1647"],correct:0,explanation:"Весна 1648."},
    {q:"Перша переможна битва 1648:",options:["Жовті Води","Корсунь","Пилявці","Зборів"],correct:0,explanation:"Квітень 1648."},
    {q:"Під Корсунем козаки:",options:["Взяли в полон польських гетьманів","Програли","Підписали мир","Відступили"],correct:0,explanation:"Травень 1648."},
    {q:"Причина поразки під Берестечком:",options:["Відступ/зрада кримського хана","Брак пороху","Хвороба Хмельницького","Погода"],correct:0,explanation:"Ключовий фактор — хан."},
    {q:"Правильна послідовність 1648:",options:["Жовті Води → Корсунь → Пилявці","Корсунь → Жовті Води → Берестечко","Пилявці → Зборів → Корсунь","Жовті Води → Зборів → Батіг"],correct:0,explanation:"Класична трійка перемог."},
    {q:"Головний союзник на старті війни:",options:["Кримське ханство","Московія","Швеція","Туреччина"],correct:0,explanation:"Союз з Іслам-Гіреєм III."},
    {q:"Реванш після Берестечка:",options:["Батіг (1652)","Жванець","Зборів","Корсунь"],correct:0,explanation:"Блискуча перемога."},
    {q:"Релігійна причина війни:",options:["Тиск на православ'я","Заборона католицизму","Боротьба з протестантами","Антимусульманська кампанія"],correct:0,explanation:"Нерівність конфесій у РП."},
    {q:"Перед 1648 Хмельницький був:",options:["Чигиринським сотником","Кошовим","Генписарем","Полковником Полтави"],correct:0,explanation:"Сотник реєстрового війська."},
    {q:"Соціальна причина війни:",options:["Кріпацтво і панщина","Спад торгівлі","Турецька агресія","Лише реєстр"],correct:0,explanation:"Фільваркова система."}
  ]
}

{
  id:'h_treaties',
  title:'Зборівський і Білоцерківський мири',
  meta:'10 питань · ~12 хв',
  theory:`<h2>Зборів (1649) і Біла Церква (1651)</h2><p>Зборів: реєстр 40 000, 3 воєводства. Біла Церква: реєстр 20 000, лише Київське воєводство.</p>`,
  questions:[
    {q:"Зборівський мир встановив реєстр:",options:["40 000","20 000","6 000","60 000"],correct:0,explanation:"1649 — 40 тис."},
    {q:"Автономія за Зборовом:",options:["3 воєводства","1 воєводство","5 воєводств","2 воєводства"],correct:0,explanation:"Київське, Брацлавське, Чернігівське."},
    {q:"Білоцерківський мир встановив реєстр:",options:["20 000","40 000","6 000","30 000"],correct:0,explanation:"1651 — після Берестечка."},
    {q:"Автономія за Білоцерківським миром:",options:["Лише Київське воєводство","3 воєводства","5 воєводств","2 воєводства"],correct:0,explanation:"Різке урізання."},
    {q:"Чому був Зборівський мир?",options:["Тиск кримського хана на перемир'я","Поразка козаків","Мирна ініціатива Польщі","Відсутність війська"],correct:0,explanation:"Хан примушував до угоди."},
    {q:"Спільне між двома мирами:",options:["Тимчасові, не вирішили конфлікт","Однаковий реєстр","Повна незалежність","Однакові території"],correct:0,explanation:"Війна продовжилась."},
    {q:"Після 1651 Хмельницький шукає:",options:["Новий зовнішній протекторат","Союз з Польщею","Лише Крим","Капітуляцію"],correct:0,explanation:"Курс на Москву."},
    {q:"Право православних за Зборовом:",options:["Обіймати уряди в 3 воєводствах","Вільно навертати католиків","Не платити податки","Скасувати унію"],correct:0,explanation:"Кадрова умова угоди."},
    {q:"Після якого договору автономія звузилась до 1 воєводства?",options:["Білоцерківський (1651)","Зборівський (1649)","Переяславський","Андрусівський"],correct:0,explanation:"Київське воєводство."},
    {q:"Формула запам'ятовування:",options:["Зборів 40/3, Біла Церква 20/1","Зборів 20/1, Біла Церква 40/3","Обидва 40/3","Обидва 20/1"],correct:0,explanation:"Ключове порівняння."}
  ]
},
{
  id:'h_pereiaslav',
  title:'Переяславська рада (1654). Мартовські статті',
  meta:'10 питань · ~15 хв',
  theory:`<h2>Переяслав 1654</h2><p>Рада 8(18) січня 1654. Березневі (Мартовські) статті: реєстр 60 000, автономія, але контроль Москви над зовнішньою політикою.</p>`,
  questions:[
    {q:"Дата Переяславської ради:",options:["8(18) січня 1654","8(18) березня 1654","1 лютого 1654","1653"],correct:0,explanation:"Січень 1654."},
    {q:"Хто очолював московське посольство?",options:["Бутурлін","Олексій Михайлович","Никон","Ромодановський"],correct:0,explanation:"Боярин Бутурлін."},
    {q:"Реєстр за Мартовськими статтями:",options:["60 000","40 000","20 000","80 000"],correct:0,explanation:"Максимальний."},
    {q:"Кому присягали козаки?",options:["Олексію Михайловичу","Михайлу Романову","Петру I","Івану IV"],correct:0,explanation:"Цар Московії."},
    {q:"Обмеження дипломатії Гетьманщини:",options:["Без згоди Москви — без контактів з Польщею/Туреччиною","Повна заборона дипломатії","Лише через Польщу","Повна свобода"],correct:0,explanation:"Ключова умова."},
    {q:"Передумова рішення Москви:",options:["Земський собор 1653","Полтава 1709","Андрусів 1667","Берестя 1596"],correct:0,explanation:"Собор схвалив протекцію."},
    {q:"Податки за статтями:",options:["Збирались в Україні, йшли до Москви","Лишались в гетьмана","Ділились навпіл","Йшли до Польщі"],correct:0,explanation:"Ознака залежності."},
    {q:"Чому суперечки про Переяслав тривають?",options:["Оригінал угоди не зберігся","Ніхто не присягав","Польща затвердила","Угода була усною"],correct:0,explanation:"Є різні копії/інтерпретації."},
    {q:"Сучасне трактування в Україні:",options:["Протекторат/військово-політичний союз","Возз'єднання","Повне підданство","Незалежність"],correct:0,explanation:"Не радянська схема."},
    {q:"Московські воєводи після угоди:",options:["У Києві","У Чигирині","У Переяславі","У кожному полку"],correct:0,explanation:"Передусім Київ."}
  ]
},
{
  id:'h_ruin',
  title:'Доба Руїни. Розкол Гетьманщини',
  meta:'10 питань · ~15 хв',
  theory:`<h2>Руїна (1657–1687)</h2><p>Після смерті Хмельницького — громадянські війни, зовнішнє втручання. Андрусів 1667 поділив Україну по Дніпру.</p>`,
  questions:[
    {q:"Доба 1657–1687 називається:",options:["Руїна","Гетьманщина","Доба Мазепи","Революція"],correct:0,explanation:"Термін з історіографії."},
    {q:"Договір поділу України 1667:",options:["Андрусівське перемир'я","Зборівський мир","Переяславська угода","Вічний мир"],correct:0,explanation:"Москва+Польща без козаків."},
    {q:"Гадяцький договір 1658 уклав:",options:["Іван Виговський","Хмельницький","Дорошенко","Мазепа"],correct:0,explanation:"Проєкт «Великого князівства Руського»."},
    {q:"Перемога Виговського над Москвою:",options:["Конотоп 1659","Берестечко","Полтава","Батіг"],correct:0,explanation:"Одна з найбільших."},
    {q:"Київ за Андрусівським:",options:["До Москви (формально на 2 роки)","До Польщі","Нейтральний","До Криму"],correct:0,explanation:"Фактично назавжди в Москви."},
    {q:"Дорошенко шукав опору у:",options:["Туреччині","Швеції","Австрії","Пруссії"],correct:0,explanation:"Протекторат 1669."},
    {q:"Вічний мир 1686:",options:["Закріпив поділ України","Відновив єдність","Скасував гетьманство","Передав Київ Польщі"],correct:0,explanation:"Підсумок розколу."},
    {q:"Чому «Руїна»?",options:["Хаос і спустошення","Знищення Січі","Землетрус","Монголи"],correct:0,explanation:"Громадянська війна + інтервенції."},
    {q:"Що передбачав Гадяч щодо статусу України?",options:["Третій суб'єкт РП","Повна незалежність","Підданство Туреччині","Союз з Москвою"],correct:0,explanation:"«Велике князівство Руське»."},
    {q:"Запоріжжя за Андрусівським:",options:["Спільне управління Польщі й Москви","Лише Москва","Лише Польща","Незалежність"],correct:0,explanation:"Формально спільне."}
  ]
},
{
  id:'h_mazepa',
  title:'Іван Мазепа. Полтавська битва (1709)',
  meta:'10 питань · ~15 хв',
  theory:`<h2>Мазепа і Полтава</h2><p>Мазепа (1687–1709), союз зі Швецією (1708), поразка під Полтавою (1709), посилення імперського контролю.</p>`,
  questions:[
    {q:"Роки гетьманування Мазепи:",options:["1687–1709","1672–1687","1700–1721","1657–1687"],correct:0,explanation:"22 роки."},
    {q:"Союзник Мазепи:",options:["Карл XII","Август II","Фрідріх I","Людовік XIV"],correct:0,explanation:"Шведський король."},
    {q:"Полтавська битва:",options:["1709","1708","1722","1659"],correct:0,explanation:"27.06 (8.07) 1709."},
    {q:"Після Полтави Мазепа помер у:",options:["Бендерах","Стокгольмі","Варшаві","Києві"],correct:0,explanation:"Еміграція з Карлом XII."},
    {q:"Що сталося з Батурином?",options:["Зруйнований військами Петра I","Став столицею","Переданий шведам","Залишився нейтральним"],correct:0,explanation:"Трагедія 1708."},
    {q:"Чому Мазепа змінив курс?",options:["Обмеження автономії Петром I","Релігійний конфлікт","Голод","Внутрішній бунт"],correct:0,explanation:"Захист прав Гетьманщини."},
    {q:"«Козацьке бароко» — це:",options:["Архітектурний стиль доби Мазепи","Польський стиль","Татарський стиль","Московський класицизм"],correct:0,explanation:"Культурний розквіт."},
    {q:"Малоросійська колегія 1722:",options:["Орган контролю Москви над Гетьманщиною","Освітній заклад","Церковний синод","Козацька рада"],correct:0,explanation:"Інструмент централізації."},
    {q:"Полтава була в межах:",options:["Великої Північної війни","Семилітньої війни","Кримської війни","Тридцятирічної"],correct:0,explanation:"1700–1721."},
    {q:"Що символізує курс Мазепи 1708?",options:["Спробу зберегти автономію Гетьманщини","Відмову від України","Перехід до Польщі","Союз з Туреччиною"],correct:0,explanation:"Антимосковський маневр."}
  ]
},
{
  id:'h_orlik',
  title:'Пилип Орлик. Конституція 1710 р. Ліквідація Гетьманщини',
  meta:'10 питань · ~12 хв',
  theory:`<h2>Орлик і згортання автономії</h2><p>1710, Бендери — «Пакти і конституції…». Далі імперська ліквідація: 1764 — гетьманство, 1775 — Січ.</p>`,
  questions:[
    {q:"Рік Конституції Орлика:",options:["1710","1709","1654","1722"],correct:0,explanation:"5 квітня 1710."},
    {q:"Місце прийняття:",options:["Бендери","Київ","Варшава","Стокгольм"],correct:0,explanation:"Еміграційний центр."},
    {q:"Посада Орлика до гетьманства:",options:["Генеральний писар","Кошовий","Полковник","Суддя"],correct:0,explanation:"Найближче оточення Мазепи."},
    {q:"Історичне значення документа:",options:["Одна з перших конституцій світу","Перша в Європі після 1800","Польський маніфест","Церковний статут"],correct:0,explanation:"Ранній модерний конституціоналізм."},
    {q:"Чи була реалізована Конституція Орлика?",options:["Ні, через еміграцію","Так повністю","Лише на Лівобережжі","Лише в Січі"],correct:0,explanation:"Практично не діяла."},
    {q:"Хто ліквідував гетьманство у 1764?",options:["Катерина II","Петро I","Єлизавета","Павло I"],correct:0,explanation:"Кінець посади гетьмана."},
    {q:"Останній гетьман:",options:["Кирило Розумовський","Мазепа","Самойлович","Апостол"],correct:0,explanation:"1750–1764."},
    {q:"Зруйнування Січі:",options:["1775, наказ Катерини II","1764","1709","1783"],correct:0,explanation:"Операція Текелія."},
    {q:"Малоросійська колегія (1722) — це:",options:["Імперський контрольний орган","Академія","Синод","Парламент"],correct:0,explanation:"Нагляд за Гетьманщиною."},
    {q:"Після 1775 частина запорожців:",options:["Пішла в Задунайську/Чорноморську традицію","Повністю зникла","Перейшла до Польщі","Оселилась у Москві"],correct:0,explanation:"Козацтво трансформувалось, не зникло миттєво."}
  ]
},
{
  id:'h_culture19',
  title:'Культурне відродження XIX ст. Кирило-Мефодіївське братство',
  meta:'10 питань · ~15 хв',
  theory:`<h2>XIX ст.: національне відродження</h2><p>«Руська трійця», Шевченко, КМБ (1845–1847). Формування модерної української нації.</p>`,
  questions:[
    {q:"«Руська трійця» — це:",options:["Шашкевич, Вагилевич, Головацький","Шевченко, Куліш, Костомаров","Франко, Грушевський, Леся","Мазепа, Орлик, Самойлович"],correct:0,explanation:"Галичина, 1830-ті."},
    {q:"Книга 1837 р. «Руської трійці»:",options:["«Русалка Дністрова»","«Кобзар»","«Гайдамаки»","«Енеїда»"],correct:0,explanation:"Символ галицького пробудження."},
    {q:"Перший «Кобзар» вийшов:",options:["1840","1837","1847","1861"],correct:0,explanation:"Петербург, 1840."},
    {q:"Найсуворіше покарання після розгрому КМБ отримав:",options:["Тарас Шевченко","Костомаров","Куліш","Гулак"],correct:0,explanation:"Солдатчина із забороною писати/малювати."},
    {q:"КМБ існувало у:",options:["1845–1847","1833–1837","1840–1860","1848–1861"],correct:0,explanation:"Короткий період."},
    {q:"Програмний автор КМБ:",options:["Микола Костомаров","Шевченко","Куліш","Гулак"],correct:0,explanation:"«Книга буття…»."},
    {q:"Державна ідея КМБ:",options:["Федерація слов'ян з автономією України","Монархія","Підданство Австрії","Союз з Польщею"],correct:0,explanation:"Християнсько-федералістська модель."},
    {q:"Промисловий переворот в Україні найпомітніший у:",options:["Півдні та Сході","Лише Галичині","Поділлі","Поліссі"],correct:0,explanation:"Донбас, Катеринослав, Харків."},
    {q:"Костомаров після арешту:",options:["Ув'язнення + заслання","Смертний вирок","10 років солдатчини","Еміграція одразу"],correct:0,explanation:"Менш суворо, ніж у Шевченка."},
    {q:"«Кобзар» став символом:",options:["Національного відродження","Козацького самоврядування","Петровських реформ","Польського руху"],correct:0,explanation:"Канон нової української культури."}
  ]
},
{
  id:'h_bans',
  title:'Валуєвський циркуляр (1863) і Емський указ (1876)',
  meta:'10 питань · ~12 хв',
  theory:`<h2>Імперські заборони мови</h2><p>Валуєв (1863): удари по освіті й друку. Емс (1876): тотальна заборона публічного українського слова.</p>`,
  questions:[
    {q:"Рік Валуєвського циркуляра:",options:["1863","1876","1840","1848"],correct:0,explanation:"Після Польського повстання."},
    {q:"Хто видав циркуляр?",options:["Петро Валуєв","Олександр II","Микола I","Катерина II"],correct:0,explanation:"Міністр внутрішніх справ."},
    {q:"Що частково дозволялось після 1863?",options:["Художня література","Підручники","Шкільне навчання","Наукові праці"],correct:0,explanation:"Белетристика."},
    {q:"Де підписаний Емський указ?",options:["Бад-Емс","Петербург","Москва","Київ"],correct:0,explanation:"Звідси назва указу."},
    {q:"Емський указ порівняно з Валуєвським:",options:["Суттєво суворіший","М'якший","Тільки для Галичини","Лише для церков"],correct:0,explanation:"Заборона театру, ввезення книг, освіти."},
    {q:"Відомий вислів Валуєва:",options:["«не було, немає і бути не може»","«єдина народність»","«мова селянська»","«заборонити назавжди»"],correct:0,explanation:"Про «малоросійську мову»."},
    {q:"Безпосередній політичний фон 1863:",options:["Польське повстання","Скасування кріпацтва","Смерть Шевченка","Революція 1905"],correct:0,explanation:"Імперський страх сепаратизму."},
    {q:"Щодо Галичини (Австрія):",options:["Там заборони РФ не діяли напряму","Повністю діяли","Було ще гірше","Культури не було"],correct:0,explanation:"Це підсилювало роль Львова."},
    {q:"Емський указ щодо сцени:",options:["Заборона укр. вистав/концертів","Дозвіл після цензури","Лише для опери","Не регулював"],correct:0,explanation:"Публічна мова під забороною."},
    {q:"Обидва акти були спрямовані на:",options:["Асиміляцію українців","Розвиток освіти","Підтримку УГКЦ","Польську мову"],correct:0,explanation:"Імперська русифікація."}
  ]
},
{
  id:'h_rada',
  title:'Центральна Рада. Чотири Універсали (1917–1918)',
  meta:'10 питань · ~15 хв',
  theory:`<h2>Центральна Рада і УНР</h2><p>I–IV Універсали: від автономії до незалежності. Брест-Литовський мир дав міжнародне визнання УНР.</p>`,
  questions:[
    {q:"Голова Центральної Ради:",options:["Михайло Грушевський","Петлюра","Винниченко","Скоропадський"],correct:0,explanation:"Очолював від березня 1917."},
    {q:"I Універсал (1917):",options:["Автономія України","Незалежність","Союз із Польщею","Монархія"],correct:0,explanation:"Червень 1917."},
    {q:"IV Універсал (1918):",options:["Незалежність УНР","Автономія","Федерація з Росією","Гетьманат"],correct:0,explanation:"22 січня 1918."},
    {q:"Брестський мир УНР:",options:["9 лютого 1918, Центральні держави","3 березня 1918, більшовики","22 січня 1918, Польща","1919, Антанта"],correct:0,explanation:"Перше міжнародне визнання."},
    {q:"III Універсал проголосив:",options:["УНР","Незалежність","Гетьманат","ЗУНР"],correct:0,explanation:"Листопад 1917."},
    {q:"Провідна партія ЦР:",options:["УСДРП","РСДРП(б)","Кадети","Октябристи"],correct:0,explanation:"Винниченко, Петлюра."},
    {q:"Петлюра в ЦР:",options:["Секретар військових справ","Голова Ради","Міністр освіти","Президент"],correct:0,explanation:"Військовий напрям."},
    {q:"ЦР виникла у:",options:["Березні 1917","Лютому 1917","Червні 1917","Листопаді 1917"],correct:0,explanation:"Після падіння царизму."},
    {q:"Передумова створення ЦР:",options:["Лютнева революція","Жовтневий переворот","Перша світова","1905"],correct:0,explanation:"Політичне вікно можливостей."},
    {q:"За Брестом УНР надавала:",options:["Продовольство (зерно)","Війська","Крим","Порти"],correct:0,explanation:"Економічна ціна визнання."}
  ]
},
{
  id:'h_hetmanat',
  title:'Гетьманат Скоропадського. Директорія УНР',
  meta:'10 питань · ~12 хв',
  theory:`<h2>1918: Гетьманат і Директорія</h2><p>Скоропадський (квітень–грудень 1918) спирався на німецько-австрійську силу. Після його падіння Директорія відновила УНР.</p>`,
  questions:[
    {q:"Дата приходу Скоропадського:",options:["29 квітня 1918","22 січня 1918","7 листопада 1917","14 грудня 1918"],correct:0,explanation:"Державний переворот."},
    {q:"Опора Гетьманату:",options:["Німецько-австрійські війська","Більшовики","Антанта","Польща"],correct:0,explanation:"Зовнішня військова підтримка."},
    {q:"Ключове культурне досягнення 1918:",options:["Заснування УАН","Перший університет Харкова","Кобзар","Конституція"],correct:0,explanation:"Українська академія наук."},
    {q:"Чому впав Гетьманат?",options:["Поразка Німеччини у ПСВ","Повстання більшовиків у Києві","Польська окупація","Антанта"],correct:0,explanation:"Втрата силової опори."},
    {q:"Лідер Директорії:",options:["Симон Петлюра","Грушевський","Скоропадський","Петрушевич"],correct:0,explanation:"Головна постать 1919–1920."},
    {q:"Директорія відновила:",options:["УНР","Гетьманат","ЗУНР","Кримську державу"],correct:0,explanation:"Після 14.12.1918."},
    {q:"Проти Директорії одночасно воювали:",options:["Більшовики, білі, поляки","Лише більшовики","Лише поляки","Лише Антанта"],correct:0,explanation:"Кілька фронтів."},
    {q:"Що скасував Скоропадський із курсу ЦР?",options:["Радикальну земельну реформу","Університети","Незалежність","Армію"],correct:0,explanation:"Повернення поміщицької власності."},
    {q:"Родовід Скоропадського:",options:["Нащадок гетьмана Івана Скоропадського","Нащадок Мазепи","Нащадок Розумовського","Не пов'язаний"],correct:0,explanation:"Козацько-старшинська лінія."},
    {q:"Хто вийшов із Директорії?",options:["Володимир Винниченко","Петлюра","Коновалець","Грушевський"],correct:0,explanation:"Через політичні розбіжності."}
  ]
},
{
  id:'h_zunr',
  title:'ЗУНР. Акт Злуки (1919). Причини поразки',
  meta:'10 питань · ~12 хв',
  theory:`<h2>ЗУНР і соборність</h2><p>ЗУНР постала 1.11.1918. Акт Злуки 22.01.1919 проголосив єдність УНР і ЗУНР, але війни не дали реалізувати інтеграцію.</p>`,
  questions:[
    {q:"Дата проголошення ЗУНР:",options:["1 листопада 1918","22 січня 1919","9 лютого 1918","28 листопада 1918"],correct:0,explanation:"Львів, після розпаду Австро-Угорщини."},
    {q:"Президент ЗУНР:",options:["Євген Петрушевич","Петлюра","Грушевський","Осьмак"],correct:0,explanation:"Керівник західної республіки."},
    {q:"Акт Злуки — це:",options:["Об'єднання УНР і ЗУНР","Мир з Польщею","Проголошення ЗУНР","Переворот"],correct:0,explanation:"22 січня 1919."},
    {q:"Де проголошено Акт Злуки?",options:["Київ, Софійська площа","Львів","Переяслав","Брест"],correct:0,explanation:"Соборний акт у столиці УНР."},
    {q:"Армія ЗУНР:",options:["УГА","Армія УНР","Запорізький Кіш","УСС як єдина"],correct:0,explanation:"Українська Галицька Армія."},
    {q:"Хто витіснив ЗУНР зі Східної Галичини?",options:["Польща","Більшовики","Румунія","Угорщина"],correct:0,explanation:"Війна 1918–1919."},
    {q:"Ризький мир 1921:",options:["Поділив українські землі між Польщею і радянською Росією","Визнав УНР","Об'єднав Україну","Ліквідував Польщу"],correct:0,explanation:"Фінал революції."},
    {q:"Головна зовнішня причина поразки УНР:",options:["Війна на кілька фронтів","Брак конституції","Сильна дипломатія Польщі","Культурні суперечки"],correct:0,explanation:"Більшовики+білі+Польща."},
    {q:"Внутрішня причина поразки:",options:["Політичні суперечності і слабка інституційність","Надлишок кадрів","Стабільний фронт","Повне міжнародне визнання"],correct:0,explanation:"Нестійка державна система."},
    {q:"Значення Акта Злуки:",options:["Символ соборності, частково нереалізований практично","Повна миттєва інтеграція","Вступ до Ліги Націй","Кінець війни"],correct:0,explanation:"Великий символічний акт."}
  ]
}
   ]
  }
];

// SECURITY_NOTES, TROPHY_CATALOG, API, auth, app navigation, friends/shop/profile и остальной JS — оставь полностью из первого файла.
</script>
<script src="./nmt_feature_pack.js"></script>
/* NMT Academy Feature Pack
 * Upgrades:
 * - Animated, glassmorphism UI polish
 * - Smart Error Archive with mastery loops
 * - Daily streak + life hearts engine
 * - Smooth transitions and loading skeletons
 * - Real-time progress and estimated NMT score
 */
(function () {
  "use strict";

  const KEY_PREFIX = "nmt_ext_";
  const HEARTS_PER_SESSION = 3;
  const MASTER_TARGET = 3;
  const FLASH_INTERVALS = [1, 3, 7, 14];
  const VIEW_IDS = [
    "dashboard",
    "subject-view",
    "theory-view",
    "test-view",
    "result-view",
    "security-view",
    "friends-view",
    "shop-view",
    "profile-view",
    "mistake-room-view",
    "flashcards-view"
  ];

  let examMode = false;
  let heartsLeft = HEARTS_PER_SESSION;
  let examTimerId = null;
  let examStartedAt = 0;
  let contentBusy = false;

  function sess() {
    return (typeof getSession === "function" && getSession()) || null;
  }
  function userKey(name) {
    const s = sess();
    return s ? `${KEY_PREFIX}${name}_${s.username}` : `${KEY_PREFIX}${name}_guest`;
  }
  function readStore(name, fallback) {
    try {
      return JSON.parse(localStorage.getItem(userKey(name)) || JSON.stringify(fallback));
    } catch {
      return fallback;
    }
  }
  function writeStore(name, value) {
    localStorage.setItem(userKey(name), JSON.stringify(value));
  }
  function todayIso() {
    return new Date().toISOString().slice(0, 10);
  }
  function addDays(dateStr, days) {
    const d = new Date(dateStr + "T00:00:00");
    d.setDate(d.getDate() + days);
    return d.toISOString().slice(0, 10);
  }
  function qKey(questionObj) {
    return btoa(unescape(encodeURIComponent((questionObj.q || "").slice(0, 180))));
  }
  function saveHearts() {
    sessionStorage.setItem(userKey("session_hearts"), String(Math.max(heartsLeft, 0)));
  }
  function loadHearts() {
    const raw = sessionStorage.getItem(userKey("session_hearts"));
    const parsed = Number(raw);
    heartsLeft = Number.isFinite(parsed) ? Math.max(0, parsed) : HEARTS_PER_SESSION;
    saveHearts();
  }
  function resetSessionHearts() {
    heartsLeft = HEARTS_PER_SESSION;
    saveHearts();
  }
  function allTopicsMap() {
    const map = {};
    (window.SUBJECTS || []).forEach((s) =>
      s.topics.forEach((t) => {
        map[t.id] = { title: t.title, subject: s.title };
      })
    );
    return map;
  }
  function countAllQuestions() {
    return (window.SUBJECTS || []).reduce((acc, s) => acc + (s.topics || []).reduce((topicAcc, t) => topicAcc + ((t.questions || []).length || 0), 0), 0);
  }

  function injectLivingStyles() {
    if (document.getElementById("nmt-living-style")) return;
    const style = document.createElement("style");
    style.id = "nmt-living-style";
    style.textContent = `
      :root{
        --nmt-glass-bg: linear-gradient(145deg, rgba(255,255,255,.12), rgba(255,255,255,.04));
        --nmt-glass-border: rgba(255,255,255,.25);
      }
      #feature-pack-actions,.nmt-grid,.nmt-mobile-nav{
        display:flex; gap:10px; flex-wrap:wrap;
      }
      #feature-pack-actions button,.nmt-mobile-nav button,.opt-btn,.btn-sec,.btn-primary{
        border-radius:14px;
        transition: transform .22s ease, box-shadow .25s ease, opacity .2s ease, background .22s ease;
        will-change: transform, opacity;
      }
      #feature-pack-actions button:hover,.nmt-mobile-nav button:hover,.opt-btn:hover,.btn-sec:hover,.btn-primary:hover{
        transform: translateY(-1px) scale(1.02);
        box-shadow: 0 10px 20px rgba(0,0,0,.15);
      }
      #feature-pack-actions button:active,.nmt-mobile-nav button:active,.opt-btn:active,.btn-sec:active,.btn-primary:active{
        transform: scale(.98);
      }
      .question-card,.friends-panel,.nmt-widget,.test-question{
        background: var(--nmt-glass-bg);
        border: 1px solid var(--nmt-glass-border);
        border-radius: 16px;
        backdrop-filter: blur(10px);
        -webkit-backdrop-filter: blur(10px);
      }
      .nmt-animate-in{
        animation: nmtFadeIn .35s ease both;
      }
      .nmt-stagger{
        opacity: 0;
        transform: translateY(8px);
        animation: nmtCardEnter .5s ease forwards;
      }
      .nmt-success-pulse{
        animation: nmtPulseSuccess .5s ease;
      }
      .nmt-error-shake{
        animation: nmtShake .35s ease;
      }
      .nmt-view-enter{
        animation: nmtViewIn .3s ease both;
      }
      .nmt-skeleton{
        border-radius: 14px;
        height: 80px;
        margin: 10px 0;
        background: linear-gradient(110deg, rgba(255,255,255,.08) 20%, rgba(255,255,255,.2) 35%, rgba(255,255,255,.08) 50%);
        background-size: 200% 100%;
        animation: nmtShimmer 1.2s linear infinite;
      }
      .nmt-progress{
        width:100%;
        height:10px;
        background: rgba(255,255,255,.18);
        border-radius: 999px;
        overflow:hidden;
      }
      .nmt-progress > div{
        height:100%;
        width:0%;
        border-radius:inherit;
        background: linear-gradient(90deg, #4dd0ff, #6effb8);
        transition: width .5s ease;
      }
      .nmt-chip{
        display:inline-flex;
        align-items:center;
        gap:6px;
        border-radius:999px;
        padding:6px 10px;
        font-size:.85rem;
        background: rgba(255,255,255,.14);
        border:1px solid rgba(255,255,255,.2);
      }
      .nmt-lives.low{ color: #ff6b6b; }
      .nmt-mobile-nav{
        position: fixed;
        left: 50%;
        bottom: max(14px, env(safe-area-inset-bottom));
        transform: translateX(-50%);
        padding: 8px;
        border-radius: 16px;
        background: rgba(20,20,20,.72);
        border: 1px solid rgba(255,255,255,.24);
        backdrop-filter: blur(8px);
        z-index: 90;
      }
      .nmt-mobile-nav button{
        padding: 10px 12px;
        font-size: .9rem;
      }
      .opt-btn:focus-visible,.btn-sec:focus-visible,.btn-primary:focus-visible,.nmt-mobile-nav button:focus-visible{
        outline: 2px solid #9ad3ff;
        outline-offset: 2px;
      }
      .q-text,.topic-title,.subject-card h3{
        line-height: 1.45;
      }
      .nmt-fade-swap{
        animation: nmtFadeSwap .28s ease both;
      }
      @media (max-width: 768px){
        #feature-pack-actions{ display:grid; grid-template-columns:1fr 1fr; }
        .question-card,.friends-panel,.nmt-widget{ padding:14px !important; }
      }
      @media (min-width: 769px){
        .nmt-mobile-nav{ display:none; }
      }
      @keyframes nmtFadeIn { from{opacity:0} to{opacity:1} }
      @keyframes nmtCardEnter { from{opacity:0;transform:translateY(10px)} to{opacity:1;transform:translateY(0)} }
      @keyframes nmtViewIn { from{opacity:0;transform:translateY(4px)} to{opacity:1;transform:translateY(0)} }
      @keyframes nmtPulseSuccess {
        0%{ box-shadow:0 0 0 0 rgba(52,211,153,.6); }
        100%{ box-shadow:0 0 0 14px rgba(52,211,153,0); }
      }
      @keyframes nmtShake {
        0%,100%{ transform:translateX(0);}
        30%{ transform:translateX(-4px);}
        60%{ transform:translateX(4px);}
      }
      @keyframes nmtShimmer {
        from{ background-position: 180% 0; }
        to{ background-position: -20% 0; }
      }
      @keyframes nmtFadeSwap {
        from { opacity:.35; transform:translateY(5px); }
        to { opacity:1; transform:translateY(0); }
      }
      @media (prefers-reduced-motion: reduce){
        *,*::before,*::after{
          animation: none !important;
          transition: none !important;
        }
      }
    `;
    document.head.appendChild(style);
  }

  function animateCardsStagger(selector) {
    const cards = document.querySelectorAll(selector);
    cards.forEach((card, idx) => {
      card.classList.add("nmt-stagger");
      card.style.animationDelay = `${Math.min(idx * 60, 500)}ms`;
    });
  }

  function ensureButtons() {
    const dash = document.getElementById("dashboard");
    if (!dash || document.getElementById("feature-pack-actions")) return;
    const row = document.createElement("div");
    row.id = "feature-pack-actions";
    row.style.cssText = "margin:14px 0 20px;";
    row.innerHTML =
      '<button type="button" class="btn-sec" id="btn-mistake-room">🧠 Mistake Room</button>' +
      '<button type="button" class="btn-sec" id="btn-flashcards">🗂 Flashcards</button>' +
      '<button type="button" class="btn-sec" id="btn-exam-mode">⏱ Exam Simulation</button>';
    dash.appendChild(row);
    document.getElementById("btn-mistake-room").onclick = openMistakeRoom;
    document.getElementById("btn-flashcards").onclick = openFlashcards;
    document.getElementById("btn-exam-mode").onclick = () => {
      examMode = !examMode;
      const btn = document.getElementById("btn-exam-mode");
      btn.textContent = examMode ? "⏱ Exam Simulation: ON" : "⏱ Exam Simulation";
      btn.style.borderColor = examMode ? "var(--warn)" : "";
      btn.classList.add("nmt-success-pulse");
      setTimeout(() => btn.classList.remove("nmt-success-pulse"), 450);
    };
  }

  function ensureMobileNav() {
    if (document.getElementById("nmt-mobile-nav")) return;
    const nav = document.createElement("div");
    nav.id = "nmt-mobile-nav";
    nav.className = "nmt-mobile-nav";
    nav.innerHTML = `
      <button type="button" class="btn-sec" id="nmt-nav-home">🏠</button>
      <button type="button" class="btn-sec" id="nmt-nav-mistakes">🧠</button>
      <button type="button" class="btn-sec" id="nmt-nav-cards">🗂</button>
      <button type="button" class="btn-sec" id="nmt-nav-profile">👤</button>
    `;
    document.body.appendChild(nav);
    document.getElementById("nmt-nav-home").onclick = () => typeof window.showDashboard === "function" && window.showDashboard();
    document.getElementById("nmt-nav-mistakes").onclick = openMistakeRoom;
    document.getElementById("nmt-nav-cards").onclick = openFlashcards;
    document.getElementById("nmt-nav-profile").onclick = () => switchOnly("profile-view");
  }

  function ensureCustomView(id, title, html) {
    let el = document.getElementById(id);
    if (!el) {
      el = document.createElement("div");
      el.id = id;
      el.style.display = "none";
      el.innerHTML =
        '<button type="button" class="back-btn" onclick="showDashboard()">← Назад</button>' +
        `<h2 style="font-family:var(--font-display);font-size:1.3rem;margin-bottom:10px">${title}</h2>` +
        html;
      document.querySelector(".app-content")?.appendChild(el);
    }
    return el;
  }

  function switchOnly(id) {
    VIEW_IDS.forEach((v) => {
      const e = document.getElementById(v);
      if (!e) return;
      e.classList.remove("active", "nmt-view-enter");
      e.style.display = v === id ? "block" : "none";
      if (v === id) {
        e.classList.add("active");
        requestAnimationFrame(() => e.classList.add("nmt-view-enter"));
      }
    });
  }
  function smoothSwapArea(areaId, nextHtml) {
    const area = document.getElementById(areaId);
    if (!area) return;
    area.style.opacity = "0.5";
    area.innerHTML = '<div class="nmt-skeleton"></div>';
    requestAnimationFrame(() => {
      setTimeout(() => {
        area.innerHTML = nextHtml;
        area.classList.remove("nmt-fade-swap");
        void area.offsetWidth;
        area.classList.add("nmt-fade-swap");
        area.style.opacity = "";
      }, 140);
    });
  }

  function getMistakes() {
    return readStore("mistakes", {});
  }
  function saveMistakes(v) {
    writeStore("mistakes", v);
  }
  function trackMistake(questionObj) {
    const m = getMistakes();
    const key = qKey(questionObj);
    if (!m[key]) {
      m[key] = {
        question: questionObj,
        solved: 0,
        mastered: false,
        topicId: window.curTopicId || null,
        fails: 0,
        updatedAt: Date.now()
      };
    } else {
      m[key].fails = (m[key].fails || 0) + 1;
      m[key].updatedAt = Date.now();
    }
    saveMistakes(m);
  }
  function markCorrectInMistakeRoom(questionObj) {
    const m = getMistakes();
    const key = qKey(questionObj);
    if (!m[key]) return;
    m[key].solved = (m[key].solved || 0) + 1;
    m[key].mastered = m[key].solved >= MASTER_TARGET;
    m[key].updatedAt = Date.now();
    saveMistakes(m);
  }

  function showSkeleton(targetId) {
    const el = document.getElementById(targetId);
    if (!el) return;
    el.innerHTML = '<div class="nmt-skeleton"></div><div class="nmt-skeleton"></div>';
  }

  function openMistakeRoom() {
    ensureCustomView("mistake-room-view", "🧠 Smart Error Archive", '<div id="mistake-room-content"></div>');
    const contentId = "mistake-room-content";
    showSkeleton(contentId);
    switchOnly("mistake-room-view");
    setTimeout(() => {
      const el = document.getElementById(contentId);
      if (!el) return;
      const list = Object.values(getMistakes())
        .filter((x) => !x.mastered)
        .sort((a, b) => (b.fails || 0) - (a.fails || 0));
      if (!list.length) {
        el.innerHTML = '<div class="friends-empty">Помилок для повторення немає. Чудово!</div>';
        return;
      }
      const cards = list
        .map((x, idx) => {
          const q = x.question;
          return `<div class="question-card nmt-animate-in" style="margin-bottom:14px;padding:14px">
            <div class="q-num">Повторення #${idx + 1} · Прогрес: ${x.solved}/${MASTER_TARGET} · Помилок: ${x.fails || 0}</div>
            <div class="q-text">${q.q}</div>
            <div class="options">
            ${q.options.map((o, i) => `<button class="opt-btn" data-idx="${idx}" data-opt="${i}">${o}</button>`).join("")}
            </div>
          </div>`;
        })
        .join("");
      el.innerHTML = cards;
      animateCardsStagger("#mistake-room-content .question-card");
      el.querySelectorAll(".opt-btn").forEach((btn) => {
        btn.onclick = function () {
          const idx = Number(this.dataset.idx);
          const selected = Number(this.dataset.opt);
          const item = list[idx];
          if (!item) return;
          const card = this.closest(".question-card");
          if (selected === item.question.correct) {
            card && card.classList.add("nmt-success-pulse");
            markCorrectInMistakeRoom(item.question);
            setTimeout(openMistakeRoom, 280);
          } else {
            card && card.classList.add("nmt-error-shake");
            setTimeout(() => card && card.classList.remove("nmt-error-shake"), 350);
          }
        };
      });
    }, 180);
  }

  function getFlashcards() {
    return readStore("flashcards", {});
  }
  function buildFlashcardsPool() {
    const fc = getFlashcards();
    (window.SUBJECTS || []).forEach((s) =>
      s.topics.forEach((t) =>
        (t.questions || []).slice(0, 2).forEach((q) => {
          const k = qKey(q);
          if (!fc[k]) fc[k] = { prompt: q.q, answer: q.options[q.correct], box: 0, due: todayIso(), topic: t.title };
        })
      )
    );
    writeStore("flashcards", fc);
    return fc;
  }
  function openFlashcards() {
    ensureCustomView("flashcards-view", "🗂 Spaced Repetition Flashcards", '<div id="flashcards-content"></div>');
    const contentId = "flashcards-content";
    showSkeleton(contentId);
    switchOnly("flashcards-view");
    setTimeout(() => {
      const fc = buildFlashcardsPool();
      const due = Object.entries(fc).filter(([, v]) => v.due <= todayIso());
      const el = document.getElementById(contentId);
      if (!el) return;
      if (!due.length) {
        el.innerHTML = '<div class="friends-empty">На сьогодні карток немає. Повернись завтра.</div>';
        return;
      }
      const [key, card] = due[0];
      el.innerHTML = `<div class="question-card nmt-animate-in" style="padding:14px">
        <div class="q-num">${card.topic}</div>
        <div class="q-text">${card.prompt}</div>
        <div class="expl-box show"><strong>Відповідь:</strong> ${card.answer}</div>
        <div style="display:flex;gap:10px;margin-top:14px;flex-wrap:wrap">
          <button class="btn-sec" id="nmt-fc-no">😵 Не знаю</button>
          <button class="btn-primary" style="width:auto;padding:11px 18px" id="nmt-fc-yes">✅ Знаю</button>
        </div>
      </div>`;
      const rate = (ok) => {
        const state = getFlashcards();
        if (!state[key]) return;
        state[key].box = ok ? Math.min(state[key].box + 1, FLASH_INTERVALS.length - 1) : 0;
        state[key].due = addDays(todayIso(), FLASH_INTERVALS[state[key].box]);
        writeStore("flashcards", state);
        openFlashcards();
      };
      document.getElementById("nmt-fc-no").onclick = () => rate(false);
      document.getElementById("nmt-fc-yes").onclick = () => rate(true);
    }, 160);
  }

  function updateStreak() {
    const s = sess();
    if (!s) return;
    const now = todayIso();
    const meta = readStore("streak_meta", { lastDay: now });
    if (meta.lastDay === now) return;
    const prev = new Date(meta.lastDay + "T00:00:00");
    const cur = new Date(now + "T00:00:00");
    const diff = Math.round((cur - prev) / 86400000);
    s.streak = diff === 1 ? (s.streak || 1) + 1 : 1;
    writeStore("streak_meta", { lastDay: now });
    if (window.API && typeof API.saveProgress === "function") API.saveProgress(s);
  }

  function pushAnalytics(score, total, topicId) {
    const hist = readStore("analytics", []);
    hist.push({ score, total, topicId, ts: Date.now() });
    writeStore("analytics", hist.slice(-80));
  }

  function estimateScore(hist) {
    const last10 = hist.slice(-10);
    if (!last10.length) return 100;
    return Math.round((last10.reduce((a, x) => a + x.score / Math.max(x.total, 1), 0) / last10.length) * 200);
  }

  function renderAnalytics() {
    const dashboard = document.getElementById("dashboard");
    if (!dashboard) return;
    let wrap = document.getElementById("analytics-box");
    if (!wrap) {
      wrap = document.createElement("div");
      wrap.id = "analytics-box";
      wrap.className = "friends-panel nmt-widget";
      wrap.style.padding = "16px";
      dashboard.appendChild(wrap);
    }
    const hist = readStore("analytics", []);
    const est = estimateScore(hist);
    const topicMap = allTopicsMap();
    const bySubject = {};
    hist.forEach((x) => {
      const subject = (topicMap[x.topicId] && topicMap[x.topicId].subject) || "Інше";
      bySubject[subject] = bySubject[subject] || { c: 0, t: 0 };
      bySubject[subject].c += x.score;
      bySubject[subject].t += x.total;
    });
    const mistakes = getMistakes();
    const totalErrors = Object.keys(mistakes).length;
    const mastered = Object.values(mistakes).filter((x) => x.mastered).length;
    const archiveProgress = totalErrors ? Math.round((mastered / totalErrors) * 100) : 100;
    const totalQuestions = countAllQuestions();
    const solvedInTests = hist.reduce((acc, x) => acc + x.score, 0);
    const learningProgress = totalQuestions ? Math.min(Math.round((solvedInTests / totalQuestions) * 100), 100) : 0;
    const streak = (sess() && sess().streak) || 1;

    const bars = Object.entries(bySubject)
      .map(([name, v]) => {
        const p = v.t ? Math.round((v.c / v.t) * 100) : 0;
        return `<div style="margin:8px 0">
          <div style="display:flex;justify-content:space-between;font-size:.88rem"><span>${name}</span><span>${p}%</span></div>
          <div class="subj-prog-bar"><div class="subj-prog-fill" style="width:${p}%;background:var(--accent3)"></div></div>
        </div>`;
      })
      .join("");

    wrap.innerHTML = `
      <h3 style="margin-bottom:10px">📊 Real-Time Progress Dashboard</h3>
      <div class="nmt-grid" style="margin-bottom:12px">
        <span class="nmt-chip">🎯 Estimated Score: <strong>${est}</strong></span>
        <span class="nmt-chip">🔥 Daily Streak: <strong>${streak}</strong></span>
        <span class="nmt-chip nmt-lives ${heartsLeft <= 1 ? "low" : ""}">❤️ Lives: <strong>${Math.max(heartsLeft, 0)}/${HEARTS_PER_TEST}</strong></span>
      </div>
      <div style="margin-bottom:8px;font-size:.88rem">Learning Completion: ${learningProgress}%</div>
      <div class="nmt-progress"><div id="nmt-learning-bar"></div></div>
      <div style="margin:10px 0 8px;font-size:.88rem">Error Archive Mastery: ${archiveProgress}%</div>
      <div class="nmt-progress"><div id="nmt-archive-bar" style="background:linear-gradient(90deg,#ffd166,#ef476f)"></div></div>
      <div style="margin-top:12px">${bars || '<p style="color:var(--text-muted)">Немає достатньо даних.</p>'}</div>
    `;
    requestAnimationFrame(() => {
      const lBar = document.getElementById("nmt-learning-bar");
      const aBar = document.getElementById("nmt-archive-bar");
      if (lBar) lBar.style.width = `${learningProgress}%`;
      if (aBar) aBar.style.width = `${archiveProgress}%`;
    });
  }

  function renderHearts() {
    const hd = document.querySelector("#test-view .test-hd");
    if (!hd) return;
    let badge = document.getElementById("heart-badge");
    if (!badge) {
      badge = document.createElement("span");
      badge.id = "heart-badge";
      badge.className = "test-counter";
      badge.style.marginLeft = "8px";
      hd.appendChild(badge);
    }
    badge.textContent = "❤️".repeat(Math.max(heartsLeft, 0)) + "🖤".repeat(Math.max(0, HEARTS_PER_SESSION - heartsLeft));
    badge.classList.add("nmt-animate-in");
  }

  function animateAnswerFeedback(sel, correct) {
    const options = Array.from(document.querySelectorAll(".opt-btn"));
    const selectedBtn = options[sel];
    if (!selectedBtn) return;
    selectedBtn.classList.remove("nmt-error-shake", "nmt-success-pulse");
    selectedBtn.classList.add(correct ? "nmt-success-pulse" : "nmt-error-shake");
    setTimeout(() => {
      selectedBtn.classList.remove("nmt-success-pulse", "nmt-error-shake");
    }, 400);
  }

  const _showDashboard = window.showDashboard;
  window.showDashboard = function () {
    _showDashboard();
    injectLivingStyles();
    ensureButtons();
    ensureMobileNav();
    renderAnalytics();
    animateCardsStagger("#dashboard .question-card, #dashboard .subject-card, #dashboard .friends-panel");
  };

  const _showSubject = window.showSubject;
  if (typeof _showSubject === "function") {
    window.showSubject = function (id) {
      if (contentBusy) return;
      contentBusy = true;
      const area = document.getElementById("topics-grid");
      if (area) smoothSwapArea("topics-grid", "");
      setTimeout(() => {
        _showSubject(id);
        animateCardsStagger("#topics-grid .topic-row");
        contentBusy = false;
      }, 120);
    };
  }

  const _showTheory = window.showTheory;
  if (typeof _showTheory === "function") {
    window.showTheory = function (topicId) {
      const area = document.getElementById("theory-content");
      if (area) smoothSwapArea("theory-content", "");
      setTimeout(() => {
        _showTheory(topicId);
        document.querySelector("#theory-view .theory-card")?.classList.add("nmt-fade-swap");
      }, 120);
    };
  }

  const _renderQ = window.renderQ;
  if (typeof _renderQ === "function") {
    window.renderQ = function () {
      const area = document.getElementById("q-area");
      if (area) {
        area.innerHTML = '<div class="nmt-skeleton"></div>';
        setTimeout(() => {
          _renderQ();
          const card = area.querySelector(".question-card");
          if (card) card.classList.add("nmt-fade-swap");
        }, 110);
        return;
      }
      _renderQ();
    };
  }

  const _startTest = window.startTest;
  window.startTest = function () {
    loadHearts();
    if (heartsLeft <= 0) {
      if (typeof window.showAlert === "function") {
        window.showAlert("Сердця вичерпані в цій сесії. Онови сторінку, щоб почати нову сесію.");
      }
      return;
    }
    examStartedAt = Date.now();
    _startTest();
    renderHearts();
    const testView = document.getElementById("test-view");
    testView && testView.classList.add("nmt-view-enter");
    if (examMode) {
      if (examTimerId) clearInterval(examTimerId);
      const title = document.getElementById("test-title");
      examTimerId = setInterval(() => {
        const sec = Math.floor((Date.now() - examStartedAt) / 1000);
        if (title) title.textContent = title.textContent.split(" · ")[0] + ` · ⏱ ${sec}s`;
      }, 1000);
    }
  };

  const _answerQ = window.answerQ;
  window.answerQ = function (sel) {
    const q = window.curQuestions && window.curQuestions[window.curQIdx];
    if (!q) return _answerQ(sel);
    const isCorrect = sel === q.correct;
    animateAnswerFeedback(sel, isCorrect);
    if (!isCorrect) {
      heartsLeft -= 1;
      saveHearts();
      trackMistake(q);
      renderHearts();
      if (heartsLeft <= 0) {
        const next = document.getElementById("btn-next");
        if (next) {
          next.classList.add("show");
          next.textContent = "🏁 Завершити (нема сердець)";
        }
      }
    }
    if (examMode) {
      const btns = document.querySelectorAll(".opt-btn");
      btns.forEach((b) => (b.disabled = true));
      if (isCorrect) window.curScore++;
      const nb = document.getElementById("btn-next");
      if (nb) {
        nb.classList.add("show");
        nb.textContent = window.curQIdx === window.curQuestions.length - 1 ? "🏁 Завершити" : "Далі →";
      }
      return;
    }
    setTimeout(() => _answerQ(sel), 170);
  };

  const _showResult = window.showResult;
  window.showResult = async function () {
    if (examTimerId) clearInterval(examTimerId);
    updateStreak();
    pushAnalytics(window.curScore || 0, (window.curQuestions || []).length || 10, window.curTopicId || null);
    await _showResult();
  };

  const _handleLogout = window.handleLogout;
  if (typeof _handleLogout === "function") {
    window.handleLogout = function () {
      resetSessionHearts();
      _handleLogout();
    };
  }

  injectLivingStyles();
  loadHearts();
})();


</body>
</html>
	◦	
