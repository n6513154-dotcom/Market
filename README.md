
<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#101827">
<title>MARKET HUB — маркетплейс України</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f4f6fa;color:#202938}
header{background:#101827;color:white;padding:15px 5%;display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
.logo{font-size:25px;font-weight:900;color:#50dda1}
nav{display:flex;gap:15px;flex-wrap:wrap}
nav a{color:white;text-decoration:none;font-size:14px}
button{border:0;border-radius:9px;padding:12px 16px;background:#13a878;color:white;font-weight:bold;cursor:pointer}
button:hover{opacity:.88}
.hero{padding:55px 15px;text-align:center;color:white;background:linear-gradient(120deg,#101827,#304b6e)}
.hero h1{font-size:clamp(27px,6vw,43px);margin:0 0 12px}
.hero p{color:#d9e3f1}
.search{width:90%;max-width:550px;padding:16px;border:0;border-radius:12px;font-size:16px}
main{max-width:1200px;margin:auto;padding:22px 15px}
h2{font-size:23px}
.categories{display:flex;gap:9px;flex-wrap:wrap}
.categories button{background:white;color:#253047;border:1px solid #ddd}
.categories button.active{background:#13a878;color:white}
.toolbar{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}
.products{display:grid;grid-template-columns:repeat(auto-fill,minmax(155px,1fr));gap:15px}
.card{background:white;border-radius:14px;padding:13px;box-shadow:0 3px 12px #0000000b}
.photo{height:130px;border-radius:10px;background:#edf1f6;display:flex;align-items:center;justify-content:center;font-size:52px}
.card h3{font-size:16px;margin:12px 0 5px}
.card small{color:#777}
.price{font-size:20px;font-weight:bold;color:#10976b;margin:10px 0}
.card-actions{display:flex;gap:7px}
.card-actions button{flex:1;padding:10px 5px}
.favorite{background:#f0f2f6;color:#d94b62}
.panel{background:white;padding:20px;border-radius:14px;margin-top:25px}
input,textarea,select{width:100%;padding:13px;margin:7px 0 13px;border:1px solid #d8dce5;border-radius:9px;font-size:15px}
textarea{min-height:80px}
.cart-item{display:flex;justify-content:space-between;align-items:center;gap:8px;padding:12px 0;border-bottom:1px solid #eee}
footer{margin-top:40px;padding:30px 15px;text-align:center;background:#101827;color:white}
.muted{color:#777;font-size:13px}
.empty{text-align:center;color:#777;padding:25px}
.stat{display:inline-block;background:#edf8f3;padding:10px 15px;border-radius:9px;margin:5px}
@media(max-width:500px){header{justify-content:center}nav{justify-content:center}.hero{padding:40px 12px}}
</style>
</head>
<body>

<header>
<div class="logo">MARKET HUB</div>
<nav>
<a href="#">Головна</a>
<a href="#catalog">Каталог</a>
<a href="#seller">Продавцям</a>
<a href="#cart">Кошик 🛒</a>
</nav>
</header>

<section class="hero">
<h1>Твій простір покупок</h1>
<p>Знаходь цікаві товари в одному місці</p>
<input class="search" id="search" placeholder="🔎 Що бажаєш знайти?">
</section>

<main>
<h2>Категорії</h2>
<div class="categories" id="categories">
<button class="active" onclick="setCategory('Усі',this)">Усі товари</button>
<button onclick="setCategory('Техніка',this)">📱 Техніка</button>
<button onclick="setCategory('Одяг',this)">👕 Одяг</button>
<button onclick="setCategory('Взуття',this)">👟 Взуття</button>
<button onclick="setCategory('Дім',this)">🏠 Для дому</button>
<button onclick="setCategory('Аксесуари',this)">🎒 Аксесуари</button>
</div>

<div class="toolbar">
<h2 id="catalog">Популярні товари</h2>
<select id="sort" style="width:auto">
<option value="default">За замовчуванням</option>
<option value="cheap">Спочатку дешевші</option>
<option value="expensive">Спочатку дорожчі</option>
</select>
</div>

<div class="products" id="products"></div>

<section class="panel" id="favorites">
<h2>❤️ Обрані товари</h2>
<div id="favoriteList" class="empty">Тут будуть твої обрані товари</div>
</section>

<section class="panel" id="cart">
<h2>🛒 Кошик</h2>
<div id="cartItems" class="empty">Кошик порожній</div>
<h3 id="total">Разом: 0 грн</h3>
<button onclick="checkout()">Перейти до оформлення</button>
<p id="checkoutMessage" class="muted"></p>
</section>

<section class="panel" id="seller">
<h2>🏪 Додавання товару</h2>
<p class="muted">Демонстраційна форма продавця. Товари зберігаються у браузері цього пристрою.</p>
<label>Назва товару</label>
<input id="productName" placeholder="Назва товару">
<label>Ціна (грн)</label>
<input id="productPrice" type="number" min="1" placeholder="Наприклад 1200">
<label>Категорія</label>
<select id="productCategory">
<option>Техніка</option>
<option>Одяг</option>
<option>Взуття</option>
<option>Дім</option>
<option>Аксесуари</option>
</select>
<label>Опис товару</label>
<textarea id="productDescription" placeholder="Короткий опис"></textarea>
<button onclick="addProduct()">Додати товар</button>
<p id="sellerMessage"></p>
</section>

<section class="panel">
<h2>Про MARKET HUB</h2>
<p>MARKET HUB — демонстраційний майданчик для пошуку товарів і знайомства з продавцями.</p>
<div class="stat">🛍️ Каталог товарів</div>
<div class="stat">🔎 Зручний пошук</div>
<div class="stat">❤️ Обране</div>
</section>
</main>

<footer>
<h2 style="color:#50dda1">MARKET HUB</h2>
<p>Твій простір покупок</p>
<p>© 2026 MARKET HUB</p>
</footer>

<script>
const starter=[
{id:1,name:"Смартфон",price:5999,category:"Техніка",icon:"📱",description:"Смартфон"},
{id:2,name:"Навушники",price:899,category:"Техніка",icon:"🎧",description:"Навушники"},
{id:3,name:"Футболка",price:450,category:"Одяг",icon:"👕",description:"Футболка"},
{id:4,name:"Кросівки",price:1500,category:"Взуття",icon:"👟",description:"Кросівки"},
{id:5,name:"Настільна лампа",price:350,category:"Дім",icon:"💡",description:"Лампа"},
{id:6,name:"Рюкзак",price:750,category:"Аксесуари",icon:"🎒",description:"Рюкзак"}
];

function read(key,fallback){
try{return JSON.parse(localStorage.getItem(key))??fallback}
catch(e){return fallback}
}
let products=read("mh_products",starter);
let cart=read("mh_cart",[]);
let favorites=read("mh_favorites",[]);
let category="Усі";

function persist(){
localStorage.setItem("mh_products",JSON.stringify(products));
localStorage.setItem("mh_cart",JSON.stringify(cart));
localStorage.setItem("mh_favorites",JSON.stringify(favorites));
}

function safe(s){
return String(s).replace(/[&<>"']/g,c=>({
"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
}[c]));
}

function renderProducts(){
let q=document.getElementById("search").value.toLowerCase();
let sort=document.getElementById("sort").value;
let list=products.filter(p=>
(category==="Усі"||p.category===category)&&
(p.name.toLowerCase().includes(q)||String(p.description||"").toLowerCase().includes(q))
);
if(sort==="cheap")list.sort((a,b)=>a.price-b.price);
if(sort==="expensive")list.sort((a,b)=>b.price-a.price);

document.getElementById("products").innerHTML=list.map(p=>`
<article class="card">
<div class="photo">${p.icon||"📦"}</div>
<h3>${safe(p.name)}</h3>
<small>${safe(p.category)}</small>
<div class="price">${Number(p.price).toLocaleString("uk-UA")} грн</div>
<div class="card-actions">
<button onclick="addCart(${p.id})">У кошик</button>
<button class="favorite" onclick="toggleFavorite(${p.id})">♡</button>
</div>
</article>`).join("")||'<div class="empty">Нічого не знайдено</div>';
}

function setCategory(c,btn){
category=c;
document.querySelectorAll(".categories button").forEach(x=>x.classList.remove("active"));
btn.classList.add("active");
renderProducts();
}

function addCart(id){
let p=products.find(x=>x.id===id);
if(!p)return;
cart.push(p);
persist();
renderCart();
}

function removeCart(i){
cart.splice(i,1);
persist();
renderCart();
}

function renderCart(){
document.getElementById("cartItems").innerHTML=cart.length?
cart.map((p,i)=>`
<div class="cart-item">
<span>${safe(p.name)} — ${Number(p.price).toLocaleString("uk-UA")} грн</span>
<button onclick="removeCart(${i})">Видалити</button>
</div>`).join(""):"Кошик порожній";
let total=cart.reduce((s,p)=>s+Number(p.price),0);
document.getElementById("total").textContent="Разом: "+total.toLocaleString("uk-UA")+" грн";
}

function toggleFavorite(id){
favorites=favorites.includes(id)?favorites.filter(x=>x!==id):[...favorites,id];
persist();
renderFavorites();
}

function renderFavorites(){
let list=products.filter(p=>favorites.includes(p.id));
document.getElementById("favoriteList").innerHTML=list.length?
list.map(p=>`<div class="cart-item"><span>${safe(p.name)} — ${p.price} грн</span><button onclick="toggleFavorite(${p.id})">Прибрати</button></div>`).join(""):"Тут будуть твої обрані товари";
}

function addProduct(){
let name=document.getElementById("productName").value.trim();
let price=Number(document.getElementById("productPrice").value);
let cat=document.getElementById("productCategory").value;
let description=document.getElementById("productDescription").value.trim();
if(!name||!Number.isFinite(price)||price<=0){
document.getElementById("sellerMessage").textContent="Введи назву та правильну ціну.";
return;
}
products.push({id:Date.now(),name,price,category:cat,description,icon:"📦"});
persist();
renderProducts();
document.getElementById("sellerMessage").textContent="Товар додано!";
document.getElementById("productName").value="";
document.getElementById("productPrice").value="";
document.getElementById("productDescription").value="";
}

function checkout(){
document.getElementById("checkoutMessage").textContent=
"Це демонстраційний сайт. Реальне оформлення замовлень та оплата ще не підключені.";
}

document.getElementById("search").addEventListener("input",renderProducts);
document.getElementById("sort").addEventListener("change",renderProducts);
renderProducts();
renderCart();
renderFavorites();
</script>
</body>
</html># Market