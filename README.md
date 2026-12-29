<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Zeend — кофейня</title>
<link href="https://fonts.googleapis.com/css2?family=Onest:wght@400;500;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#fff;--ink:#181a19;--mute:#6d726f;--line:#e4e7e5;--acc:#2f5d46;color-scheme:light}
@media (prefers-color-scheme:dark){:root{--bg:#141615;--ink:#eef0ef;--mute:#9aa09c;--line:#2c302e;--acc:#8cc4a5;color-scheme:dark}}
*{box-sizing:border-box;margin:0}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--ink);font:400 1rem/1.5 Onest,system-ui,sans-serif;max-width:68rem;margin:auto;padding:0 1.25rem 4rem}
header{display:flex;justify-content:space-between;align-items:center;padding:1.25rem 0;position:sticky;top:0;background:var(--bg);border-bottom:1px solid var(--line)}
a{color:inherit;text-decoration:none}
.logo{font-weight:700;font-size:1.5rem}
h1{font-size:clamp(2.2rem,7vw,4.2rem);line-height:1.1;font-weight:500;max-width:14ch;margin:3rem 0 2rem}
h2{font-weight:500;font-size:1.6rem;margin:3.5rem 0 .5rem}
.photos{display:grid;grid-template-columns:2fr 1fr 1fr;gap:.75rem}
figure{height:16rem;background:var(--line);display:grid;place-items:center;color:var(--mute);overflow:hidden}
figure img{width:100%;height:100%;object-fit:cover;grid-area:1/1}
figure span{grid-area:1/1}
.menu{display:grid;grid-template-columns:repeat(auto-fill,minmax(16rem,1fr));column-gap:2rem}
.item{display:flex;justify-content:space-between;gap:1rem;width:100%;padding:1rem 0;border:0;border-bottom:1px solid var(--line);background:none;color:inherit;font:inherit;text-align:left;cursor:pointer}
.item:hover,.item:focus-visible{color:var(--acc)}
.item b{font-weight:500;white-space:nowrap}
#cart li{display:flex;gap:.75rem;align-items:center;padding:.6rem 0;border-bottom:1px solid var(--line);list-style:none}
#cart li span{flex:1}
ul{padding:0}
.q{width:2.2rem;height:2.2rem;border:1px solid var(--line);background:none;color:inherit;font:inherit;cursor:pointer}
#total{font-size:1.4rem;margin-top:1rem}
.mute{color:var(--mute)}
@media (max-width:40rem){.photos{grid-template-columns:1fr 1fr}figure:first-child{grid-column:1/-1}figure{height:11rem}}
</style>
</head>
<body>
<header><a class="logo" href="#">Zeend</a><a href="#order">Корзина: <span id="count">0</span></a></header>
<h1>Хороший кофе без лишней суеты</h1>
<div class="photos">
<figure><span>Фото зала</span><img src="foto1.jpg" alt="Зал кофейни" onerror="this.remove()"></figure>
<figure><span>Фото стойки</span><img src="foto2.jpg" alt="Стойка" onerror="this.remove()"></figure>
<figure><span>Фото фасада</span><img src="foto3.jpg" alt="Фасад" onerror="this.remove()"></figure>
</div>
<h2>Напитки</h2><p class="mute">Нажмите на позицию, чтобы добавить в корзину.</p><div class="menu" id="drinks"></div>
<h2>Десерты</h2><div class="menu" id="desserts"></div>
<section id="order">
<h2>Корзина</h2>
<ul id="cart"></ul>
<p id="total"></p>
</section>
<script>
const drinks=[["Эспрессо",150],["Американо",180],["Капучино",250],["Латте",270],["Флэт уайт",290],["Раф",320],["Мокко",310],["Какао",240],["Матча латте",330],["Лимонад",260]];
const desserts=[["Круассан",190],["Чизкейк",350],["Тирамису",390],["Брауни",260],["Эклер",220],["Медовик",320],["Наполеон",330],["Маффин",200],["Макарон",140],["Синнабон",280]];
const all=[...drinks,...desserts];
let cart={};
try{cart=JSON.parse(localStorage.getItem("zeend"))||{}}catch(e){}
const $=id=>document.getElementById(id);
function add(name,n){cart[name]=(cart[name]||0)+n;if(cart[name]<1)delete cart[name];draw()}
function button(text,label,fn){const b=document.createElement("button");b.className="q";b.textContent=text;b.setAttribute("aria-label",label);b.onclick=fn;return b}
function draw(){
  $("cart").textContent="";
  let sum=0,count=0;
  for(const [name,price] of all){
    const n=cart[name];if(!n)continue;
    sum+=price*n;count+=n;
    const li=document.createElement("li"),s=document.createElement("span");
    s.textContent=name+" × "+n+" — "+price*n+" ₽";
    li.append(s,button("−","Убрать "+name,()=>add(name,-1)),button("+","Добавить "+name,()=>add(name,1)));
    $("cart").append(li);
  }
  $("count").textContent=count;
  $("total").textContent=count?"Итого: "+sum+" ₽":"Пока пусто";
  try{localStorage.setItem("zeend",JSON.stringify(cart))}catch(e){}
}
for(const [id,list] of [["drinks",drinks],["desserts",desserts]])
  for(const [name,price] of list){
    const b=document.createElement("button");b.className="item";
    b.innerHTML="<span>"+name+"</span><b>"+price+" ₽</b>";
    b.onclick=()=>add(name,1);$(id).append(b);
  }
draw();
</script>
</body>
</html>
