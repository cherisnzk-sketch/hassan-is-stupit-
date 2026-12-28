<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Burger House | برگر هاوس</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;600;700;800;900&display=swap');

:root {
  --red:#e32636;
  --dark:#171717;
  --yellow:#ffc928;
  --cream:#fff8ed;
  --white:#fff;
}

* {box-sizing:border-box;margin:0;padding:0}

body {
  font-family:'Vazirmatn',Tahoma,sans-serif;
  background:var(--cream);
  color:var(--dark);
}

button,input,textarea,select {font:inherit}
button {cursor:pointer}

header {
  background:var(--dark);
  color:white;
  padding:16px 7%;
  display:flex;
  align-items:center;
  justify-content:space-between;
  position:sticky;
  top:0;
  z-index:20;
}

.logo {
  font-size:24px;
  font-weight:900;
  color:var(--yellow);
}

nav {display:flex;gap:25px}
nav a {
  text-decoration:none;
  color:white;
  font-size:14px;
}

.cart-btn {
  background:var(--yellow);
  border:0;
  border-radius:8px;
  padding:10px 17px;
  font-weight:800;
}

.hero {
  min-height:490px;
  background:linear-gradient(90deg,#171717 10%,#171717dd 55%,#17171766),
  url('https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=1400')
  center/cover;
  display:flex;
  align-items:center;
  padding:60px 9%;
  color:white;
}

.hero-content {max-width:600px}

.hero small {
  color:var(--yellow);
  font-weight:800;
  font-size:17px;
}

.hero h1 {
  font-size:clamp(42px,7vw,75px);
  font-weight:900;
  line-height:1.3;
  margin:15px 0;
}

.hero h1 span {color:var(--yellow)}

.hero p {
  color:#ddd;
  font-size:17px;
  line-height:2;
  margin-bottom:25px;
}

.primary-btn {
  display:inline-block;
  background:var(--red);
  color:white;
  border:0;
  padding:14px 30px;
  border-radius:8px;
  text-decoration:none;
  font-weight:800;
}

section {padding:65px 7%}

.heading {
  font-size:32px;
  font-weight:900;
  margin-bottom:12px;
}

.subheading {
  color:#777;
  margin-bottom:30px;
}

.categories {
  display:flex;
  gap:12px;
  flex-wrap:wrap;
  margin-bottom:30px;
}

.category {
  background:white;
  border:1px solid #ddd;
  border-radius:30px;
  padding:10px 22px;
}

.category.active {
  background:var(--red);
  color:white;
  border-color:var(--red);
}

.products {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(230px,1fr));
  gap:22px;
}

.product {
  background:white;
  border-radius:14px;
  overflow:hidden;
  box-shadow:0 5px 20px #0000000d;
  transition:.2s;
}

.product:hover {transform:translateY(-5px)}

.product-img {
  height:190px;
  width:100%;
  object-fit:cover;
  background:#222;
}

.product-info {padding:18px}

.product h3 {font-size:19px;margin-bottom:8px}

.product p {
  font-size:13px;
  color:#777;
  min-height:42px;
  line-height:1.8;
}

.price {
  color:var(--red);
  font-size:19px;
  font-weight:900;
  margin:12px 0;
}

.add-btn {
  background:var(--dark);
  color:white;
  border:0;
  border-radius:7px;
  padding:11px;
  width:100%;
  font-weight:800;
}

.add-btn:hover {background:var(--red)}

.features {
  background:var(--dark);
  color:white;
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
  gap:30px;
  text-align:center;
}

.feature h3 {color:var(--yellow);margin-bottom:8px}

.feature p {font-size:13px;color:#ccc;line-height:1.9}

.cart-area {
  background:#fff;
  border-radius:15px;
  padding:25px;
  max-width:850px;
  margin:30px auto;
}

.cart-row {
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:10px;
  border-bottom:1px solid #eee;
  padding:14px 0;
}

.qty button {
  background:#eee;
  border:0;
  padding:5px 11px;
  border-radius:5px;
}

.total-row {
  display:flex;
  justify-content:space-between;
  padding:10px 0;
}

.grand-total {
  border-top:2px solid #eee;
  padding-top:18px;
  font-weight:900;
  font-size:21px;
  color:var(--red);
}

.checkout-btn {
  width:100%;
  background:var(--red);
  color:white;
  border:0;
  border-radius:8px;
  padding:16px;
  font-weight:900;
  margin-top:20px;
}

.modal {
  display:none;
  position:fixed;
  inset:0;
  background:#000b;
  z-index:100;
  overflow-y:auto;
  padding:20px;
}

.modal-content {
  background:white;
  border-radius:15px;
  max-width:600px;
  margin:30px auto;
  padding:25px;
}

.modal h2 {margin-bottom:20px}

.form-group {margin-bottom:16px}

.form-group label {
  display:block;
  font-weight:700;
  margin-bottom:7px;
  font-size:14px;
}

.form-group input,
.form-group textarea,
.form-group select {
  width:100%;
  border:1px solid #ddd;
  padding:13px;
  border-radius:8px;
  background:#fff;
}

.form-group textarea {resize:vertical}

.payment-option {
  display:flex;
  align-items:center;
  gap:10px;
  padding:12px;
  border:1px solid #ddd;
  border-radius:8px;
  margin:8px 0;
}

.payment-option input {width:auto}

.close-btn {
  float:left;
  background:#eee;
  border:0;
  padding:7px 13px;
  border-radius:6px;
}

footer {
  background:var(--dark);
  color:white;
  text-align:center;
  padding:35px 20px;
}

footer p {color:#aaa;margin-top:10px;font-size:13px}

@media(max-width:650px) {
  nav {display:none}
  .hero {min-height:420px}
  section {padding:45px 5%}
  .heading {font-size:27px}
  .cart-area {padding:16px}
}
</style>
</head>

<body>

<header>
  <div class="logo">🍔 BURGER HOUSE</div>

  <nav>
    <a href="#home">خانه</a>
    <a href="#menu">منو</a>
    <a href="#about">درباره ما</a>
  </nav>

  <button class="cart-btn"
    onclick="document.getElementById('cart').scrollIntoView()">
    🛒 سبد خرید (<span id="cartCount">۰</span>)
  </button>
</header>

<div class="hero" id="home">
  <div class="hero-content">
    <small>طعم واقعی غذای تازه!</small>
    <h1>یک گاز تا <span>حال خوب!</span></h1>
    <p>
      همبرگرهای تازه و سوسیس‌های دست‌ساز،
      با عشق آماده می‌شوند تا تجربه‌ای متفاوت داشته باشید.
    </p>
    <a href="#menu" class="primary-btn">مشاهده منو و سفارش</a>
  </div>
</div>

<section id="menu">
  <h2 class="heading">منوی برگر هاوس 🍔</h2>
  <p class="subheading">تازه، خوشمزه و آماده سفارش!</p>

  <div class="categories">
    <button class="category active" onclick="filterMenu('all',this)">همه محصولات</button>
    <button class="category" onclick="filterMenu('burger',this)">همبرگرها</button>
    <button class="category" onclick="filterMenu('sausage',this)">سوسیس‌های خانگی</button>
    <button class="category" onclick="filterMenu('side',this)">مخلفات</button>
  </div>

  <div class="products" id="products"></div>
</section>

<section class="features" id="about">
  <div class="feature">
    <h3>🥩 مواد اولیه تازه</h3>
    <p>استفاده از مواد اولیه تازه و باکیفیت.</p>
  </div>
  <div class="feature">
    <h3>🌭 سوسیس دست‌ساز</h3>
    <p>تهیه سوسیس خانگی با دستور اختصاصی.</p>
  </div>
  <div class="feature">
    <h3>🔥 آماده‌سازی تازه</h3>
    <p>غذاها با سفارش شما آماده می‌شوند.</p>
  </div>
  <div class="feature">
    <h3>🚚 ارسال سفارش</h3>
    <p>سفارش شما در کوتاه‌ترین زمان ارسال می‌شود.</p>
  </div>
</section>

<section>
  <h2 class="heading" id="cart">سبد خرید شما 🛒</h2>

  <div class="cart-area">
    <div id="cartItems">سبد خرید شما خالی است.</div>

    <div class="total-row">
      <span>جمع محصولات:</span>
      <strong><span id="subtotal">۰</span> تومان</strong>
    </div>

    <div class="total-row">
      <span>هزینه ارسال:</span>
      <strong><span id="delivery">۰</span> تومان</strong>
    </div>

    <div class="total-row grand-total">
      <span>مبلغ نهایی:</span>
      <span><span id="total">۰</span> تومان</span>
    </div>

    <button class="checkout-btn" onclick="openCheckout()">
      ادامه و ثبت سفارش
    </button>
  </div>
</section>

<div class="modal" id="checkoutModal">
  <div class="modal-content">
    <button class="close-btn" onclick="closeCheckout()">بستن ✕</button>

    <h2>تکمیل سفارش 📝</h2>

    <form id="checkoutForm">
      <div class="form-group">
        <label>نام و نام خانوادگی</label>
        <input name="name" required placeholder="نام شما">
      </div>

      <div class="form-group">
        <label>شماره موبایل</label>
        <input name="phone" type="tel"
          pattern="09[0-9]{9}" required
          placeholder="09123456789">
      </div>

      <div class="form-group">
        <label>آدرس کامل تحویل</label>
        <textarea name="address" rows="3"
          required placeholder="آدرس دقیق، پلاک و واحد"></textarea>
      </div>

      <div class="form-group">
        <label>توضیحات سفارش</label>
        <textarea name="notes" rows="2"
          placeholder="مثلاً بدون خیارشور..."></textarea>
      </div>

      <div class="form-group">
        <label>روش پرداخت</label>

        <label class="payment-option">
          <input type="radio" name="payment"
            value="online" checked>
          پرداخت اینترنتی از طریق درگاه بانکی
        </label>

        <label class="payment-option">
          <input type="radio" name="payment"
            value="cash">
          پرداخت نقدی هنگام تحویل
        </label>

        <label class="payment-option">
          <input type="radio" name="payment"
            value="pos">
          پرداخت با کارت‌خوان هنگام تحویل
        </label>
      </div>

      <div class="total-row grand-total">
        مبلغ قابل پرداخت:
        <span id="checkoutTotal">۰ تومان</span>
      </div>

      <button class="checkout-btn" type="submit">
        تأیید و ثبت نهایی سفارش
      </button>
    </form>

    <p id="status" style="margin-top:15px;color:#d92332"></p>
  </div>
</div>

<footer>
  <h2 style="color:#ffc928">BURGER HOUSE</h2>
  <p>تازه درست می‌کنیم، با عشق سرو می‌کنیم ❤️</p>
  <p>تمام حقوق محفوظ است © ۱۴۰۵</p>
</footer>

<script>

// PRODUCT DATABASE
// Prices are examples in Toman. Change them to your real prices.

const products = [
  {
    id:1,
    name:"همبرگر کلاسیک",
    desc:"همبرگر تازه با نان مخصوص و سبزیجات",
    price:180000,
    category:"burger",
    image:"https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=600"
  },
  {
    id:2,
    name:"چیزبرگر دوبل",
    desc:"دو لایه گوشت تازه و پنیر مخصوص",
    price:280000,
    category:"burger",
    image:"https://images.unsplash.com/photo-1553979459-d2229ba7433a?w=600"
  },
  {
    id:3,
    name:"برگر مخصوص خانه",
    desc:"برگر ویژه با سس اختصاصی",
    price:320000,
    category:"burger",
    image:"https://images.unsplash.com/photo-1550547660-d9450f859349?w=600"
  },
  {
    id:4,
    name:"سوسیس خانگی",
    desc:"سوسیس دست‌ساز و تازه",
    price:220000,
    category:"sausage",
    image:"https://images.unsplash.com/photo-1524438418049-ab2acb7aa48f?w=600"
  },
  {
    id:5,
    name:"هات داگ مخصوص",
    desc:"هات داگ با سوسیس خانگی",
    price:190000,
    category:"sausage",
    image:"https://images.unsplash.com/photo-1612392062126-2f4e7a1f9a7d?w=600"
  },
  {
    id:6,
    name:"سیب زمینی سرخ کرده",
    desc:"سیب زمینی ترد و تازه",
    price:90000,
    category:"side",
    image:"https://images.unsplash.com/photo-1573080496219-bb080dd4f877?w=600"
  }
];

let cart = [];
const deliveryFee = 30000;

const money = n => new Intl.NumberFormat('fa-IR').format(n);

function showProducts(category="all") {
  const list = category==="all"
    ? products
    : products.filter(p=>p.category===category);

  document.getElementById("products").innerHTML =
    list.map(p=>`
      <article class="product">
        <img class="product-img"
          src="${p.image}" alt="${p.name}">
        <div class="product-info">
          <h3>${p.name}</h3>
          <p>${p.desc}</p>
          <div class="price">${money(p.price)} تومان</div>
          <button class="add-btn"
            onclick="addToCart(${p.id})">
            افزودن به سبد خرید +
          </button>
        </div>
      </article>
    `).join("");
}

function filterMenu(category,button) {
  document.querySelectorAll(".category")
    .forEach(b=>b.classList.remove("active"));

  button.classList.add("active");
  showProducts(category);
}

function addToCart(id) {
  let item=cart.find(p=>p.id===id);

  if(item) item.quantity++;
  else cart.push({
    ...products.find(p=>p.id===id),
    quantity:1
  });

  updateCart();
}

function changeQty(id,amount) {
  let item=cart.find(p=>p.id===id);
  if(!item)return;

  item.quantity+=amount;

  if(item.quantity<=0)
    cart=cart.filter(p=>p.id!==id);

  updateCart();
}

function updateCart() {
  const count=cart.reduce((s,p)=>s+p.quantity,0);
  const subtotal=cart.reduce((s,p)=>s+p.price*p.quantity,0);
  const delivery=subtotal>0?deliveryFee:0;

  document.getElementById("cartCount").textContent=money(count);
  document.getElementById("subtotal").textContent=money(subtotal);
  document.getElementById("delivery").textContent=money(delivery);
  document.getElementById("total").textContent=money(subtotal+delivery);
  document.getElementById("checkoutTotal").textContent=
    money(subtotal+delivery)+" تومان";

  document.getElementById("cartItems").innerHTML=cart.length
    ? cart.map(p=>`
      <div class="cart-row">
        <div>
          <strong>${p.name}</strong><br>
          <small>${money(p.price*p.quantity)} تومان</small>
        </div>
        <div class="qty">
          <button onclick="changeQty(${p.id},-1)">−</button>
          ${money(p.quantity)}
          <button onclick="changeQty(${p.id},1)">+</button>
        </div>
      </div>
    `).join("")
    : "سبد خرید شما خالی است.";
}

function openCheckout() {
  if(!cart.length) {
    alert("لطفاً ابتدا محصولی انتخاب کنید.");
    return;
  }

  document.getElementById("checkoutModal").style.display="block";
}

function closeCheckout() {
  document.getElementById("checkoutModal").style.display="none";
}

// REAL BACKEND INTEGRATION
document.getElementById("checkoutForm")
.addEventListener("submit",async function(e) {
  e.preventDefault();

  const status=document.getElementById("status");
  const button=this.querySelector("button[type=submit]");

  const formData=Object.fromEntries(new FormData(this));

  const subtotal=cart.reduce((s,p)=>s+p.price*p.quantity,0);

  const order={
    customer:formData,
    items:cart.map(p=>({
      productId:p.id,
      quantity:p.quantity
    })),
    deliveryFee:deliveryFee,
    total:subtotal+deliveryFee
  };

  status.textContent="در حال ارسال سفارش...";
  button.disabled=true;

  try {
    // Your backend must implement this endpoint.
    const response=await fetch("/api/orders",{
      method:"POST",
      headers:{"Content-Type":"application/json"},
      body:JSON.stringify(order)
    });

    const result=await response.json();

    if(!response.ok) {
      throw new Error(result.message||"ثبت سفارش ناموفق بود.");
    }

    if(formData.payment==="online") {
      if(!result.paymentUrl)
        throw new Error("لینک پرداخت از سرور دریافت نشد.");

      window.location.href=result.paymentUrl;
      return;
    }

    status.textContent=
      "سفارش شما با موفقیت ثبت شد. شماره سفارش: "+
      result.orderNumber;

    cart=[];
    updateCart();
    this.reset();

  } catch(error) {
    status.textContent=error.message||
      "خطا در ارتباط با سرور. لطفاً دوباره تلاش کنید.";
  } finally {
    button.disabled=false;
  }
});

showProducts();
updateCart();

</script>
</body>
</html>
