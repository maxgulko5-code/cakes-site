[Солодка школа — рецепти тортів.html](https://github.com/user-attachments/files/35631996/default.html)
<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Солодка школа — рецепти тортів</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,700&family=Nunito+Sans:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{--bg:#fff7f5;--surface:#ffffff;--ink:#3a1a26;--muted:#7d5a66;--berry:#8c1f4a;--berry-ink:#ffffff;--pist:#dfe8cf;--line:#f0d9de;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#22121a;--surface:#2f1b25;--ink:#fbe9ee;--muted:#c9a3b0;--berry:#f08fb0;--berry-ink:#2a0f1a;--pist:#3a4a2f;--line:#4a2d3a;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#22121a;--surface:#2f1b25;--ink:#fbe9ee;--muted:#c9a3b0;--berry:#f08fb0;--berry-ink:#2a0f1a;--pist:#3a4a2f;--line:#4a2d3a;color-scheme:dark}
*{box-sizing:border-box}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--ink);font:400 17px/1.6 "Nunito Sans",system-ui,sans-serif}
h1,h2,h3{font-family:"Fraunces",Georgia,serif;line-height:1.15;margin:0}
.wrap{max-width:1040px;margin:0 auto;padding:0 20px}
header{padding:56px 0 28px}
h1{font-size:clamp(2.4rem,7vw,4.6rem);font-weight:700;max-width:12ch;letter-spacing:-.02em}
header p{max-width:46ch;color:var(--muted);margin:16px 0 28px;font-size:1.1rem}
.tools{display:flex;flex-wrap:wrap;gap:12px;align-items:center}
input[type=search]{flex:1 1 240px;max-width:360px;padding:12px 16px;border:2px solid var(--line);border-radius:999px;background:var(--surface);color:var(--ink);font:inherit}
input[type=search]:focus,button:focus-visible,.card:focus-visible{outline:3px solid var(--berry);outline-offset:2px}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chip{border:2px solid var(--line);background:var(--surface);color:var(--ink);padding:8px 16px;border-radius:999px;font:600 .95rem inherit;font-family:inherit;cursor:pointer}
.chip[aria-pressed=true]{background:var(--berry);border-color:var(--berry);color:var(--berry-ink)}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:20px;padding:12px 0 56px}
.card{background:var(--surface);border:2px solid var(--line);border-radius:20px;overflow:hidden;cursor:pointer;display:flex;flex-direction:column;text-align:left;font:inherit;color:inherit;padding:0}
.card:hover{border-color:var(--berry)}
.pic{height:140px;display:grid;place-items:center;font-size:64px}
.body{padding:16px 18px 20px}
.body h3{font-size:1.4rem;margin-bottom:6px}
.body p{margin:0 0 10px;color:var(--muted);font-size:.97rem}
.meta{font-weight:600;font-size:.9rem}
.empty{grid-column:1/-1;padding:40px 0;color:var(--muted)}
dialog{border:0;border-radius:24px;padding:0;max-width:640px;width:calc(100% - 24px);max-height:90vh;background:var(--surface);color:var(--ink)}
dialog::backdrop{background:rgba(40,10,25,.55)}
.dh{display:flex;justify-content:space-between;gap:12px;align-items:flex-start;padding:24px 24px 8px}
.dh h2{font-size:2rem}
.x{border:0;background:var(--pist);color:var(--ink);width:40px;height:40px;border-radius:50%;font-size:20px;cursor:pointer;flex:none}
.db{padding:0 24px 28px;overflow:auto;max-height:calc(90vh - 90px)}
.db h3{font-size:1.25rem;margin:20px 0 8px}
.db ul,.db ol{padding-left:22px;margin:0}
.db li{margin-bottom:6px}
.tip{background:var(--pist);border-radius:14px;padding:12px 16px;margin-top:20px}
footer{padding:0 0 40px;color:var(--muted);font-size:.9rem}
@media (prefers-reduced-motion:no-preference){dialog[open]{animation:pop .2s ease-out}@keyframes pop{from{transform:scale(.97);opacity:0}}}
</style>
</head>
<body>
<div class="wrap">
<header>
<h1>Торти, які вдаються з першого разу</h1>
<p>Перевірені рецепти з точними пропорціями та зрозумілими кроками. Оберіть торт і почніть готувати.</p>
<div class="tools">
<input type="search" id="q" placeholder="Знайти торт або інгредієнт" aria-label="Пошук рецептів">
<div class="chips" id="chips"></div>
</div>
</header>
<main><div class="grid" id="grid" aria-live="polite"></div></main>
<footer>Кількість порцій вказана для форми діаметром 20–22 см.</footer>
</div>
<dialog id="dlg" aria-labelledby="dt">
<div class="dh"><h2 id="dt"></h2><button class="x" id="close" aria-label="Закрити">×</button></div>
<div class="db" id="db"></div>
</dialog>
<script>
var R=[
{n:"Наполеон",c:"Кремові",e:"🍰",bg:"#f7d9a8",t:"1 год 30 хв",s:12,d:"Тонкі хрусткі коржі та ніжний заварний крем.",
i:["500 г листкового тіста","1 л молока","6 жовтків","200 г цукру","60 г борошна","200 г вершкового масла","2 ч. л. ванільного цукру"],
st:["Розкачайте тісто, наріжте на 8 кругів і випікайте при 200 °C по 8–10 хвилин до золотистого кольору.","Збийте жовтки з цукром і борошном, влийте гаряче молоко і варіть на малому вогні до загущення.","Охолодіть крем, додайте м’яке масло та ванільний цукор і збийте.","Змастіть коржі кремом, а обрізки подрібніть і посипте зверху.","Залиште в холодильнику на 6 годин."],
tip:"Крем має бути холодним, коли ви додаєте масло, інакше він розшаруватиметься."},
{n:"Медовик",c:"Кремові",e:"🍯",bg:"#f2c46d",t:"2 год",s:10,d:"М’які медові коржі та сметанний крем.",
i:["3 яйця","150 г цукру","3 ст. л. меду","100 г масла","1 ч. л. соди","400 г борошна","700 г сметани 20%","150 г цукрової пудри"],
st:["Розтопіть на водяній бані цукор, мед і масло. Додайте соду та збиті яйця, прогрійте 5 хвилин.","Вмішайте борошно і замісіть м’яке тісто, поділіть на 8 частин.","Розкачайте кожну частину тонко і випікайте по 4 хвилини при 180 °C.","Збийте сметану з пудрою, змастіть коржі.","Дайте торту настоятися в холодильнику 8 годин."],
tip:"Коржі краще різати теплими: холодні кришаться."},
{n:"Шоколадний торт",c:"Шоколадні",e:"🍫",bg:"#c99a86",t:"1 год 20 хв",s:12,d:"Вологий шоколадний бісквіт і гладка глазур.",
i:["250 г борошна","300 г цукру","75 г какао","2 ч. л. розпушувача","2 яйця","250 мл молока","120 мл олії","250 мл гарячої води","200 г шоколаду","200 мл вершків 33%"],
st:["Змішайте сухі інгредієнти.","Додайте яйця, молоко та олію, збийте, потім влийте гарячу воду. Тісто буде рідким.","Розлийте у дві форми та випікайте 30–35 хвилин при 175 °C.","Підігрійте вершки, залийте ними подрібнений шоколад і перемішайте до гладкості.","Охолодіть ганаш до густоти, склейте коржі та вкрийте торт."],
tip:"Гаряча вода розкриває смак какао, тому не пропускайте цей крок."},
{n:"Чизкейк Нью-Йорк",c:"Фруктові",e:"🍓",bg:"#f4b8c8",t:"1 год + охолодження",s:10,d:"Щільний кремовий чизкейк на пісочній основі.",
i:["200 г печива","90 г розтопленого масла","700 г вершкового сиру","200 г цукру","3 яйця","200 г сметани","1 ст. л. крохмалю","300 г полуниці або конфітюру"],
st:["Змішайте крихту печива з маслом і втрамбуйте у форму.","Збийте сир з цукром, додайте яйця по одному, потім сметану і крохмаль.","Вилийте на основу та випікайте 50 хвилин при 160 °C. Центр має трохи тремтіти.","Залиште в вимкненій духовці з відчиненими дверцятами на годину.","Охолодіть у холодильнику 6 годин, прикрасьте полуницею."],
tip:"Усі продукти мають бути кімнатної температури, тоді масса не тріскається."},
{n:"Пташине молоко",c:"Кремові",e:"🥛",bg:"#e5ecf7",t:"2 год + застигання",s:14,d:"Повітряне суфле в шоколадній глазурі.",
i:["4 яйця","200 г цукру","150 г борошна","15 г желатину","300 мл молока","200 г масла","1 бан. згущеного молока","200 г шоколаду"],
st:["Спечіть бісквіт із яєць, 100 г цукру та борошна, нарізаний на два коржі.","Замочіть желатин, розчиніть у теплому молоці.","Збийте масло зі згущеним молоком, поступово влийте молоко з желатином.","Викладіть суфле між коржами та поставте в холодильник на 4 години.","Розтопіть шоколад із 50 г масла і залийте торт."],
tip:"Желатин не можна кип’ятити: він втрачає силу."},
{n:"Морквяний торт",c:"Без складного крему",e:"🥕",bg:"#f6c9a0",t:"1 год",s:10,d:"Соковитий корж зі спеціями та горіхами.",
i:["300 г тертої моркви","3 яйця","200 г цукру","200 мл олії","250 г борошна","2 ч. л. кориці","1 ч. л. соди","100 г волоських горіхів","300 г вершкового сиру","80 г цукрової пудри"],
st:["Збийте яйця з цукром, влийте олію.","Додайте борошно, корицю та соду, потім моркву і горіхи.","Випікайте у формі 40 хвилин при 175 °C.","Збийте сир із пудрою.","Охолодіть корж, розріжте навпіл і змастіть кремом."],
tip:"Моркву натріть дрібно, щоб корж вийшов однорідним."}
];
var cat="Усі",chips=document.getElementById("chips"),grid=document.getElementById("grid"),q=document.getElementById("q");
var cats=["Усі"].concat(R.map(function(r){return r.c}).filter(function(c,i,a){return a.indexOf(c)==i}));
function drawChips(){chips.innerHTML="";cats.forEach(function(c){var b=document.createElement("button");b.className="chip";b.textContent=c;b.setAttribute("aria-pressed",c==cat);b.onclick=function(){cat=c;drawChips();draw()};chips.appendChild(b)})}
function draw(){var t=q.value.trim().toLowerCase();grid.innerHTML="";
var list=R.filter(function(r){return(cat=="Усі"||r.c==cat)&&(!t||(r.n+" "+r.i.join(" ")).toLowerCase().indexOf(t)>-1)});
if(!list.length){grid.innerHTML='<p class="empty">Нічого не знайдено. Змініть запит або оберіть інший розділ.</p>';return}
list.forEach(function(r){var b=document.createElement("button");b.className="card";
b.innerHTML='<div class="pic" style="background:'+r.bg+'">'+r.e+'</div><div class="body"><h3>'+r.n+'</h3><p>'+r.d+'</p><span class="meta">'+r.t+' · '+r.s+' порцій</span></div>';
b.onclick=function(){open_(r)};grid.appendChild(b)})}
var dlg=document.getElementById("dlg");
function open_(r){document.getElementById("dt").textContent=r.n;
document.getElementById("db").innerHTML='<p class="meta">'+r.t+' · '+r.s+' порцій</p><h3>Інгредієнти</h3><ul>'+r.i.map(function(x){return"<li>"+x+"</li>"}).join("")+'</ul><h3>Приготування</h3><ol>'+r.st.map(function(x){return"<li>"+x+"</li>"}).join("")+'</ol><div class="tip"><b>Порада.</b> '+r.tip+'</div>';
dlg.showModal()}
document.getElementById("close").onclick=function(){dlg.close()};
dlg.addEventListener("click",function(e){if(e.target===dlg)dlg.close()});
q.addEventListener("input",draw);
drawChips();draw();
</script>
</body>
</html>
