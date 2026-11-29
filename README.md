
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gaks's Ketchin | Filipino Restaurant</title>

<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Playfair+Display:wght@600;700;800&display=swap" rel="stylesheet">

<style>
:root{
--bg:#fffaf2;
--surface:#fff;
--text:#29251f;
--muted:#777064;
--accent:#a43b24;
--gold:#d6a34b;
--border:#eee5d8;
--nav:rgba(255,250,242,.96);
}

body.dark{
--bg:#171714;
--surface:#24231f;
--text:#f8f0e5;
--muted:#c0b6a6;
--accent:#e27b55;
--gold:#e1b765;
--border:#39362f;
--nav:rgba(23,23,20,.96);
}

*{margin:0;padding:0;box-sizing:border-box;scroll-behavior:smooth}
body{font-family:'DM Sans',sans-serif;background:var(--bg);color:var(--text);transition:.3s}
a{text-decoration:none;color:inherit}
button{font-family:inherit;cursor:pointer}
.container{width:min(1150px,90%);margin:auto}
section{padding:85px 0;scroll-margin-top:80px}

.section-title{
font:700 42px 'Playfair Display',serif;
text-align:center;margin-bottom:14px
}
.section-desc{
color:var(--muted);text-align:center;
max-width:650px;line-height:1.7;margin:0 auto 40px
}
.btn{
display:inline-block;background:var(--accent);color:white;
padding:13px 25px;border:0;border-radius:6px;
font-weight:700;transition:.3s
}
.btn:hover{transform:translateY(-3px);opacity:.9}
.btn-secondary{
background:transparent;color:var(--text);
border:1px solid var(--border);padding:12px 20px;
border-radius:6px;font-weight:700;transition:.25s
}
.btn-secondary:hover{border-color:var(--accent);color:var(--accent)}

.toast-banner{
position:fixed;top:90px;left:50%;transform:translate(-50%,-16px);
z-index:800;width:min(460px,92%);
background:var(--surface);color:var(--text);
border:1px solid var(--border);border-left:5px solid var(--accent);
border-radius:12px;padding:14px 18px;
box-shadow:0 16px 40px rgba(0,0,0,.22);
display:flex;align-items:center;justify-content:space-between;gap:12px;
opacity:0;pointer-events:none;transition:opacity .25s ease,transform .25s ease
}
.toast-banner.show{
opacity:1;pointer-events:auto;transform:translate(-50%,0)
}
.toast-text{font-size:14px;font-weight:600;line-height:1.45}
.toast-close{
background:none;border:0;color:var(--muted);font-size:20px;line-height:1;padding:2px 6px
}
.toast-close:hover{color:var(--text)}

header{
position:sticky;top:0;z-index:100;
background:var(--nav);backdrop-filter:blur(12px);
border-bottom:1px solid var(--border)
}
nav{height:76px;display:flex;justify-content:space-between;align-items:center}
.logo{
display:flex;align-items:center;gap:10px;
color:var(--accent);font:800 21px 'Playfair Display',serif
}
.logo-icon{font-size:28px}
.nav-links{display:flex;gap:28px;align-items:center}
.nav-links a{font-size:14px;font-weight:700;transition:.2s}
.nav-links a:hover,.nav-links a.active{color:var(--accent)}
.nav-actions{display:flex;gap:10px;align-items:center}
.user-chip{
height:40px;padding:0 14px;border-radius:999px;
border:1px solid var(--border);background:var(--surface);
color:var(--text);font-size:13px;font-weight:700;
display:inline-flex;align-items:center;gap:6px;transition:.2s
}
.user-chip:hover{border-color:var(--accent);color:var(--accent)}
.theme-btn,.menu-btn{
width:40px;height:40px;border-radius:50%;
border:1px solid var(--border);background:var(--surface);
color:var(--text);font-size:18px
}
.menu-btn{display:none}

.hero{
min-height:650px;display:flex;align-items:center;color:white;
background:linear-gradient(90deg,rgba(20,15,10,.88),rgba(20,15,10,.35)),
url('https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&fit=crop&w=1600&q=80')
center/cover
}
.hero-content{max-width:700px}
.eyebrow{
color:#f0c16e;font-size:12px;font-weight:800;
letter-spacing:4px;margin-bottom:20px;text-transform:uppercase
}
.hero h1{
font:800 clamp(45px,7vw,78px) 'Playfair Display',serif;
line-height:1.1;margin-bottom:23px
}
.hero h1 span{color:#e5b65f}
.hero p{max-width:560px;line-height:1.8;color:#f2e9dc;margin-bottom:30px}
.hero-buttons{display:flex;gap:14px;flex-wrap:wrap}
.btn-outline{background:transparent;border:1px solid white}
.greeting{
color:#ffe3a7;margin-top:25px;font-weight:600;
cursor:pointer;user-select:none;transition:opacity .25s ease,transform .25s ease;
display:inline-block
}
.greeting:hover{transform:translateX(3px)}
.greeting.pulse{opacity:.35}

.about-grid{
display:grid;grid-template-columns:1fr 1fr;
gap:55px;align-items:center
}
.about-img{width:100%;height:470px;object-fit:cover;border-radius:12px;background:var(--border)}
.about-label{
color:var(--accent);font-size:12px;font-weight:800;
letter-spacing:3px;text-transform:uppercase
}
.about-content h3{font:700 30px 'Playfair Display',serif;margin:15px 0}
.about-content p{color:var(--muted);line-height:1.8;margin-bottom:15px}
.values{display:grid;grid-template-columns:1fr 1fr;gap:15px;margin-top:25px}
.value-box{
padding:20px;background:var(--surface);
border:1px solid var(--border);border-radius:10px
}
.value-box h4{color:var(--accent);margin-bottom:8px}
.value-box p{font-size:13px;margin:0}

#projects{background:var(--surface)}
.food-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:25px}
.food-card{
background:var(--bg);border:1px solid var(--border);
border-radius:12px;overflow:hidden;transition:.3s
}
.food-card:hover{transform:translateY(-7px);box-shadow:0 12px 30px rgba(0,0,0,.09)}
.food-card img{width:100%;height:220px;object-fit:cover;display:block;background:var(--border)}
.food-info{padding:20px}
.food-info h3{font:700 22px 'Playfair Display',serif;margin-bottom:9px}
.food-info p{color:var(--muted);line-height:1.6;font-size:13px;min-height:42px}
.food-bottom{display:flex;justify-content:space-between;align-items:center;margin-top:18px}
.price{font-weight:800;color:var(--accent);font-size:19px}
.order-btn{
background:var(--accent);color:white;border:0;
border-radius:5px;padding:9px 15px;font-weight:700
}
.order-btn:hover{opacity:.85}

.menu-heading{
margin:65px 0 12px;font:700 32px 'Playfair Display',serif;text-align:center
}
.menu-intro{text-align:center;color:var(--muted);margin-bottom:30px}
.filters{
display:flex;justify-content:center;flex-wrap:wrap;
gap:12px;margin-bottom:35px
}
.filter-btn{
background:var(--bg);color:var(--text);
border:1px solid var(--border);border-radius:30px;
padding:10px 22px;font-weight:700;transition:.2s
}
.filter-btn:hover{border-color:var(--accent)}
.filter-btn.active{background:var(--accent);color:white;border-color:var(--accent)}
.menu-card.hidden{display:none}
.menu-card img{height:190px}
.category-tag{
display:inline-block;color:var(--accent);
font-size:11px;font-weight:800;text-transform:uppercase;
letter-spacing:1px;margin-bottom:8px
}
.menu-count{text-align:center;color:var(--muted);font-size:13px;margin-top:22px}

.offer{
margin-top:65px;padding:45px;
background:linear-gradient(120deg,#8e2d1d,#c26c35);
color:white;border-radius:15px;text-align:center
}
.offer h3{font:700 34px 'Playfair Display',serif;margin-bottom:12px}
.offer p{margin-bottom:20px;line-height:1.7}
.offer .btn{background:white;color:#92331f}

.contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:45px}
.contact-info h3{font:700 30px 'Playfair Display',serif;margin-bottom:20px}
.contact-item{
display:flex;gap:15px;padding:20px 0;
border-bottom:1px solid var(--border)
}
.contact-icon{font-size:25px}
.contact-item small{color:var(--muted)}
.contact-form{
background:var(--surface);border:1px solid var(--border);
border-radius:12px;padding:30px
}
.contact-form input,.contact-form textarea{
width:100%;padding:14px;margin-bottom:15px;
border:1px solid var(--border);border-radius:6px;
background:var(--bg);color:var(--text);font:inherit
}
.contact-form textarea{height:130px;resize:vertical}

footer{padding:30px 0;background:#211d19;color:white;text-align:center}
footer p{color:#c4b9a9;font-size:13px;margin-top:8px}

.modal{
position:fixed;inset:0;z-index:500;background:rgba(0,0,0,.78);
display:flex;align-items:center;justify-content:center;padding:20px
}
.modal.hidden{display:none}
.auth-box{
position:relative;width:min(430px,100%);
background:var(--surface);color:var(--text);
padding:35px;border-radius:14px;
border:1px solid var(--border);
box-shadow:0 20px 70px rgba(0,0,0,.35)
}
.close-modal{
position:absolute;right:18px;top:15px;
background:none;border:0;color:var(--text);font-size:25px
}
.auth-logo{
text-align:center;font:800 26px 'Playfair Display',serif;
color:var(--accent);margin-bottom:15px
}
.auth-box h2{text-align:center;margin-bottom:8px}
.auth-subtitle{color:var(--muted);text-align:center;font-size:13px;margin-bottom:25px}
.auth-box input{
width:100%;padding:13px;margin-bottom:13px;
border:1px solid var(--border);background:var(--bg);
color:var(--text);border-radius:6px;font:inherit
}
.auth-box .btn{width:100%;margin-top:5px}
.auth-switch{text-align:center;font-size:13px;color:var(--muted);margin-top:20px}
.auth-switch span{color:var(--accent);cursor:pointer;font-weight:800}
.guest-btn{
display:block;width:100%;margin-top:12px;padding:11px;
background:transparent;border:1px solid var(--border);
color:var(--text);border-radius:6px;font-weight:600
}
.guest-btn:hover{border-color:var(--accent);color:var(--accent)}

.order-modal{
position:fixed;inset:0;z-index:600;background:rgba(0,0,0,.75);
display:none;align-items:center;justify-content:center;padding:20px
}
.order-modal.show{display:flex}
.order-box{
width:min(430px,100%);background:var(--surface);
color:var(--text);border-radius:14px;padding:30px;position:relative;
border:1px solid var(--border);box-shadow:0 20px 60px rgba(0,0,0,.35)
}
.order-box h2{font:700 27px 'Playfair Display',serif;margin-bottom:8px}
.order-box p{color:var(--muted);margin-bottom:15px}
.order-box input,.order-box select{
width:100%;padding:12px;margin-bottom:14px;
border:1px solid var(--border);border-radius:6px;
background:var(--bg);color:var(--text);font:inherit
}
.order-total{font-weight:800;color:var(--accent);margin-bottom:15px;font-size:17px}
.order-box .btn{width:100%}
.order-close{
position:absolute;right:18px;top:12px;
border:0;background:none;color:var(--text);font-size:25px
}
.receipt-card{
background:var(--bg);border:1px solid var(--border);
border-radius:10px;padding:16px;margin:14px 0 18px
}
.receipt-row{
display:flex;justify-content:space-between;gap:12px;
padding:6px 0;font-size:14px;border-bottom:1px dashed var(--border)
}
.receipt-row:last-child{border-bottom:0;padding-top:10px;font-size:16px;font-weight:800;color:var(--accent)}
.receipt-actions{display:flex;gap:10px}
.receipt-actions button{flex:1}

@media(max-width:850px){
.nav-links{
display:none;position:absolute;top:76px;left:0;width:100%;
padding:25px;background:var(--surface);
border-bottom:1px solid var(--border);
flex-direction:column;gap:23px
}
.nav-links.show{display:flex}
.menu-btn{display:block}
.about-grid,.contact-grid{grid-template-columns:1fr}
.food-grid{grid-template-columns:repeat(2,1fr)}
.about-img{height:350px}
.user-chip span.chip-label{display:none}
}
@media(max-width:550px){
section{padding:65px 0}
.section-title{font-size:33px}
.hero{min-height:600px}
.food-grid,.values{grid-template-columns:1fr}
.offer{padding:30px 20px}
.auth-box,.order-box{padding:26px 20px}
}
</style>
</head>

<body>

<div class="toast-banner" id="toastBanner" role="status" aria-live="polite">
<div class="toast-text" id="toastText"></div>
<button class="toast-close" onclick="hideToast()" aria-label="Close notification">×</button>
</div>

<div class="modal" id="authModal">
<div class="auth-box">
<button class="close-modal" onclick="closeAuth()">×</button>
<div class="auth-logo">🍽️ Gaks's Ketchin</div>

<div id="loginForm">
<h2>Welcome Back!</h2>
<p class="auth-subtitle">Sign in and enjoy the taste of home.</p>
<form onsubmit="login(event)">
<input type="email" placeholder="Email address" required>
<input type="password" placeholder="Password" required>
<button class="btn" type="submit">Sign In</button>
</form>
<p class="auth-switch">Don't have an account? <span onclick="showSignup()">Sign Up</span></p>
<button class="guest-btn" onclick="continueAsGuest()">Continue as Guest</button>
</div>

<div id="signupForm" style="display:none">
<h2>Create Account</h2>
<p class="auth-subtitle">Join us and discover Filipino flavors.</p>
<form onsubmit="signup(event)">
<input type="text" placeholder="Full name" required>
<input type="email" placeholder="Email address" required>
<input type="password" placeholder="Create password" required>
<button class="btn" type="submit">Create Account</button>
</form>
<p class="auth-switch">Already have an account? <span onclick="showLogin()">Sign In</span></p>
</div>
</div>
</div>

<div class="order-modal" id="orderModal">
<div class="order-box">
<button class="order-close" onclick="closeOrder()">×</button>
<h2>Place Your Order</h2>
<p id="orderFoodName">Selected food</p>
<label for="quantity">Quantity</label>
<input type="number" id="quantity" min="1" max="50" value="1" oninput="updateTotal()">
<div class="order-total" id="orderTotal">Total: ₱0</div>
<label for="orderType">Order Type</label>
<select id="orderType">
<option>Dine In</option>
<option>Take Out</option>
<option>Pick Up</option>
</select>
<button class="btn" onclick="confirmOrder()">Confirm Order</button>
</div>
</div>

<div class="order-modal" id="receiptModal">
<div class="order-box">
<button class="order-close" onclick="closeReceipt()">×</button>
<h2>Order Confirmed!</h2>
<p id="receiptOrderCode">Order #GK-0000</p>
<div class="receipt-card" id="receiptDetails"></div>
<div class="receipt-actions">
<button class="btn-secondary" onclick="closeReceipt()">Done</button>
<button class="btn" onclick="orderMoreSameItem()">Order Again</button>
</div>
</div>
</div>

<header>
<div class="container">
<nav>
<a href="#header" class="logo"><span class="logo-icon">🍽️</span>Gaks's Ketchin</a>

<div class="nav-links" id="navLinks">
<a href="#header" class="active">Header</a>
<a href="#about">About</a>
<a href="#projects">Projects</a>
<a href="#contacts">Contacts</a>
</div>

<div class="nav-actions">
<button class="user-chip" onclick="openAuth()" id="userChip" title="Sign in or switch account">
<span>👤</span><span class="chip-label" id="userChipLabel">Guest</span>
</button>
<button class="theme-btn" onclick="toggleDark()" id="themeBtn">🌙</button>
<button class="menu-btn" onclick="toggleMenu()">☰</button>
</div>
</nav>
</div>
</header>

<section class="hero" id="header">
<div class="container">
<div class="hero-content">
<div class="eyebrow">Authentic Filipino Cuisine</div>
<h1>Good Food.<br><span>Great Memories.</span></h1>
<p>Welcome to Gaks's Ketchin! Experience the rich flavors of Filipino cuisine, prepared with love and served with the warmth of home. Every dish tells a story.</p>
<div class="hero-buttons">
<a href="#projects" class="btn">Explore Our Menu →</a>
<a href="#about" class="btn btn-outline">Discover Our Story</a>
</div>
<div class="greeting" id="greeting" title="Click for another greeting">Mabuhay! Welcome to our restaurant!</div>
</div>
</div>
</section>

<section id="about">
<div class="container">
<h2 class="section-title">About Our Restaurant</h2>
<p class="section-desc">More than just food, we serve memories, culture, and the heart of Filipino hospitality.</p>

<div class="about-grid">
<img class="about-img"
src="https://images.unsplash.com/photo-1504674900247-0877df9cc836?auto=format&fit=crop&w=900&q=80"
alt="Filipino food spread" loading="lazy">

<div class="about-content">
<div class="about-label">Our Background</div>
<h3>A Taste of Home in Every Bite</h3>
<p>Gaks's Ketchin is a Filipino-inspired restaurant created to celebrate the beauty and richness of local Filipino food. We bring traditional flavors to the table with a fresh and welcoming experience.</p>
<p>Our story started with a simple idea: food brings people together. From classic home-cooked meals to everyone's favorite Filipino dishes, we want every customer to feel at home.</p>

<div class="values">
<div class="value-box">
<h4>🎯 Our Mission</h4>
<p>To serve delicious, affordable, and quality Filipino meals while giving customers a warm and memorable dining experience.</p>
</div>
<div class="value-box">
<h4>🌟 Our Vision</h4>
<p>To become a loved Filipino restaurant known for its great food, friendly service, and celebration of Filipino culture.</p>
</div>
</div>
</div>
</div>
</div>
</section>

<section id="projects">
<div class="container">
<h2 class="section-title">Our Featured Foods</h2>
<p class="section-desc">Discover the flavors of the Philippines. Freshly prepared and made to satisfy your cravings.</p>

<div class="food-grid">

<div class="food-card">
<img src="https://www.unileverfoodsolutions.com.ph/dam/global-ufs/mcos/SEA/calcmenu/recipes/PH-recipes/appetisers/sizzling-pork-sisig-manila/sizzling-pork-sisig-manila-main.jpg" alt="Sizzling pork sisig" loading="lazy">
<div class="food-info">
<h3>Sizzling Pork Sisig</h3>
<p>Chopped pork with onions and spices, served on a hot sizzling plate.</p>
<div class="food-bottom"><span class="price">₱189</span><button class="order-btn" onclick="orderFood('Sizzling Pork Sisig',189)">Order</button></div>
</div>
</div>

<div class="food-card">
<img src="https://cdn.apartmenttherapy.info/image/upload/v1726594048/k/Photo/Recipes/2024-09-kare-kare/kare-kare-3458.jpg" alt="Classic Kare-Kare" loading="lazy">
<div class="food-info">
<h3>Classic Kare-Kare</h3>
<p>Tender meat and vegetables in a rich and creamy peanut sauce.</p>
<div class="food-bottom"><span class="price">₱249</span><button class="order-btn" onclick="orderFood('Classic Kare-Kare',249)">Order</button></div>
</div>
</div>

<div class="food-card">
<img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&fit=crop&w=800&q=80" alt="Filipino food platter" loading="lazy">
<div class="food-info">
<h3>Filipino Food Platter</h3>
<p>A delicious combination of Filipino favorites, perfect for sharing.</p>
<div class="food-bottom"><span class="price">₱399</span><button class="order-btn" onclick="orderFood('Filipino Food Platter',399)">Order</button></div>
</div>
</div>

<div class="food-card">
<img src="https://cdn.apartmenttherapy.info/image/upload/f_jpg,q_auto:eco,c_fill,g_auto,w_1500,ar_1:1/k%2FPhoto%2FRecipes%2F2024-04-filipino-adobo%2Ffilipino-adobo-426" alt="Chicken adobo" loading="lazy">
<div class="food-info">
<h3>Chicken Adobo</h3>
<p>Chicken cooked in soy sauce, vinegar, garlic, and spices.</p>
<div class="food-bottom"><span class="price">₱159</span><button class="order-btn" onclick="orderFood('Chicken Adobo',159)">Order</button></div>
</div>
</div>

<div class="food-card">
<img src="https://cdn.apartmenttherapy.info/image/upload/v1727718778/k/Photo/Recipes/2024-09-sinigang/sinigang-362.jpg" alt="Pork sinigang" loading="lazy">
<div class="food-info">
<h3>Pork Sinigang</h3>
<p>A warm and sour tamarind soup with pork and fresh vegetables.</p>
<div class="food-bottom"><span class="price">₱189</span><button class="order-btn" onclick="orderFood('Pork Sinigang',189)">Order</button></div>
</div>
</div>

<div class="food-card">
<img src="https://www.obsessivecooking.com/wp-content/uploads/2023/05/halohalo3-1200.jpg" alt="Special Halo-Halo" loading="lazy">
<div class="food-info">
<h3>Special Halo-Halo</h3>
<p>Shaved ice, sweet beans, fruits, milk, and ube ice cream.</p>
<div class="food-bottom"><span class="price">₱99</span><button class="order-btn" onclick="orderFood('Special Halo-Halo',99)">Order</button></div>
</div>
</div>

</div>

<h3 class="menu-heading">Explore Our Menu</h3>
<p class="menu-intro">Find your favorite Filipino dishes, snacks, desserts, and drinks.</p>

<div class="filters">
<button class="filter-btn active" onclick="filterMenu('all',this)">All Menu</button>
<button class="filter-btn" onclick="filterMenu('main',this)">Main Dishes</button>
<button class="filter-btn" onclick="filterMenu('snacks',this)">Snacks</button>
<button class="filter-btn" onclick="filterMenu('dessert',this)">Desserts</button>
<button class="filter-btn" onclick="filterMenu('drinks',this)">Drinks</button>
</div>

<div class="food-grid" id="menuGrid">

<div class="food-card menu-card" data-category="main">
<img src="https://cdn.apartmenttherapy.info/image/upload/f_jpg,q_auto:eco,c_fill,g_auto,w_1500,ar_1:1/k%2FPhoto%2FRecipes%2F2024-04-filipino-adobo%2Ffilipino-adobo-426" alt="Chicken adobo" loading="lazy">
<div class="food-info">
<span class="category-tag">Main Dish</span>
<h3>Chicken Adobo</h3>
<p>Classic Filipino chicken cooked in soy sauce, vinegar, garlic, and bay leaves.</p>
<div class="food-bottom"><span class="price">₱159</span><button class="order-btn" onclick="orderFood('Chicken Adobo',159)">Order</button></div>
</div>
</div>

<div class="food-card menu-card" data-category="main">
<img src="https://cdn.apartmenttherapy.info/image/upload/v1727718778/k/Photo/Recipes/2024-09-sinigang/sinigang-362.jpg" alt="Pork sinigang" loading="lazy">
<div class="food-info">
<span class="category-tag">Main Dish</span>
<h3>Pork Sinigang</h3>
<p>Sour tamarind soup with tender pork and fresh vegetables.</p>
<div class="food-bottom"><span class="price">₱189</span><button class="order-btn" onclick="orderFood('Pork Sinigang',189)">Order</button></div>
</div>
</div>

<div class="food-card menu-card" data-category="main">
<img src="https://www.kawalingpinoy.com/wp-content/uploads/2014/10/crispy-lechon-kawali-4.jpg" alt="Lechon kawali" loading="lazy">
<div class="food-info">
<span class="category-tag">Main Dish</span>
<h3>Lechon Kawali</h3>
<p>Crispy deep-fried pork belly served with a delicious dipping sauce.</p>
<div class="food-bottom"><span class="price">₱199</span><button class="order-btn" onclick="orderFood('Lechon Kawali',199)">Order</button></div>
</div>
</div>

<div class="food-card menu-card" data-category="main">
<img src="https://cdn.apartmenttherapy.info/image/upload/v1726594048/k/Photo/Recipes/2024-09-kare-kare/kare-kare-3458.jpg" alt="Beef kare kare" loading="lazy">
<div class="food-info">
<span class="category-tag">Main Dish</span>
<h3>Beef Kare-Kare</h3>
<p>Slow-cooked beef with vegetables in a creamy peanut sauce.</p>
<div class="food-bottom"><span class="price">₱249</span><button class="order-btn" onclick="orderFood('Beef Kare-Kare',249)">Order</button></div>
</div>
</div>

<div class="food-card menu-card" data-category="main">
<img src="https://www.unileverfoodsolutions.com.ph/dam/global-ufs/mcos/SEA/calcmenu/recipes/PH-recipes/appetisers/sizzling-pork-sisig-manila/sizzling-pork-sisig-manila-main.jpg" alt="Pork sisig" loading="lazy">
<div class="food-info">
<span class="category-tag">Main Dish</span>
<h3>Pork Sisig</h3>
<p>Chopped pork with onions, chili, and savory seasonings.</p>
<div class="food-bottom"><span class="price">₱189</span><button class="order-btn" onclick="orderFood('Pork Sisig',189)">Order</button></div>
</div>
</div>

<div class="food-card menu-card" data-category="main">
<img src="https://panlasangpinoy.com/wp-content/uploads/2017/06/How-to-Cook-Liempo-Sinangag-at-Itlog-Meal.jpg" alt="Porksilog" loading="lazy">
<div class="food-info">
<span class="category-tag">Main Dish</span>
<h3>Porksilog</h3>
<p>Fried pork, garlic rice, and a sunny-side-up egg.</p>
<div class="food-bottom"><span class="price">₱149</span><button class="order-btn" onclick="orderFood('Porksilog',149)">Order</button></div>
</div>
</div>

<div class="food-card menu-card" data-category="snacks">
<img src="https://thefoodietakesflight.com/wp-content/uploads/2020/10/Lumpiang-Shanghai.jpg" alt="Lumpiang Shanghai" loading="lazy">
<div class="food-info">
<span class="category-tag">Snack</span>
<h3>Lumpiang Shanghai</h3>
<p>Golden crispy spring rolls filled with seasoned ground meat.</p>
<div class="food-bottom"><span class="price">₱99</span><button class="order-btn" onclick="orderFood('Lumpiang Shanghai',99)">Order</button></div>
</div>
</div>

<div class="food-card menu-card" data-category="snacks">
<img src="https://i0.wp.com/aeslinbakes.com/wp-content/uploads/2020/08/Turon-sq-1-scaled-2047428226-1597800732719.jpg?resize=560%2C560&ssl=1" alt="Turon" loading="lazy">
<div class="food-info">
<span class="category-tag">Snack</span>
<h3>Turon</h3>
<p>Sweet banana and jackfruit wrapped in crispy caramelized wrapper.</p>
<div class="food-bottom"><span class="price">₱35</span><button class="order-btn" onclick="orderFood('Turon',35)">Order</button></div>
</div>
</div>

<div class="food-card menu-card" data-category="snacks">
<img src="https://i0.wp.com/www.russianfilipinokitchen.com/wp-content/uploads/2015/04/crispy-fried-calamari-01.jpg?fit=582%2C400" alt="Calamares" loading="lazy">
<div class="food-info">
<span class="category-tag">Snack</span>
<h3>Calamares</h3>
<p>Crispy battered squid rings served with a tasty dipping sauce.</p>
<div class="food-bottom"><span class="price">₱129</span><button class="order-btn" onclick="orderFood('Calamares',129)">Order</button></div>
</div>
</div>

<div class="food-card menu-card" data-category="snacks">
<img src="https://upload.wikimedia.org/wikipedia/commons/5/5b/1130Banana_cue_Street_vendors_02.jpg?utm_source=en.wikipedia.org&utm_campaign=index&utm_content=original" alt="Banana cue" loading="lazy">
<div class="food-info">
<span class="category-tag">Snack</span>
<h3>Banana Cue</h3>
<p>Deep-fried bananas coated with sweet caramelized sugar.</p>
<div class="food-bottom"><span class="price">₱40</span><button class="order-btn" onclick="orderFood('Banana Cue',40)">Order</button></div>
</div>
</div>

<div class="food-card menu-card" data-category="dessert">
<img src="https://www.obsessivecooking.com/wp-content/uploads/2023/05/halohalo3-1200.jpg" alt="Halo halo" loading="lazy">
<div class="food-info">
<span class="category-tag">Dessert</span>
<h3>Halo-Halo</h3>
<p>Shaved ice with sweet beans, fruits, milk, and ube ice cream.</p>
<div class="food-bottom"><span class="price">₱99</span><button class="order-btn" onclick="orderFood('Halo-Halo',99)">Order</button></div>
</div>
</div>

<div class="food-card menu-card" data-category="dessert">
<img src="https://bitesbybianca.com/wp-content/uploads/2024/12/filipino-leche-flan-1.jpg" alt="Leche flan" loading="lazy">
<div class="food-info">
<span class="category-tag">Dessert</span>
<h3>Leche Flan</h3>
<p>Sweet and creamy Filipino caramel custard dessert.</p>
<div class="food-bottom"><span class="price">₱79</span><button class="order-btn" onclick="orderFood('Leche Flan',79)">Order</button></div>
</div>
</div>

<div class="food-card menu-card" data-category="dessert">
<img src="https://www.foxyfolksy.com/wp-content/uploads/2015/11/halaya.jpg" alt="Ube halaya" loading="lazy">
<div class="food-info">
<span class="category-tag">Dessert</span>
<h3>Ube Halaya</h3>
<p>Rich and creamy Filipino purple yam dessert.</p>
<div class="food-bottom"><span class="price">₱85</span><button class="order-btn" onclick="orderFood('Ube Halaya',85)">Order</button></div>
</div>
</div>

<div class="food-card menu-card" data-category="dessert">
<img src="https://pilipinasrecipes.com/wp-content/uploads/2018/03/Mais-Con-Yelo-Recipe.jpg" alt="Mais con yelo" loading="lazy">
<div class="food-info">
<span class="category-tag">Dessert</span>
<h3>Mais Con Yelo</h3>
<p>Sweet corn, shaved ice, milk, and sugar for a refreshing treat.</p>
<div class="food-bottom"><span class="price">₱75</span><button class="order-btn" onclick="orderFood('Mais Con Yelo',75)">Order</button></div>
</div>
</div>

<div class="food-card menu-card" data-category="drinks">
<img src="https://www.kawalingpinoy.com/wp-content/uploads/2018/12/sago-at-gulaman-5.jpg" alt="Sago't gulaman" loading="lazy">
<div class="food-info">
<span class="category-tag">Drink</span>
<h3>Sago't Gulaman</h3>
<p>Refreshing Filipino palamig drink with sago, gulaman, and sweet arnibal.</p>
<div class="food-bottom"><span class="price">₱45</span><button class="order-btn" onclick="orderFood('Sago\'t Gulaman',45)">Order</button></div>
</div>
</div>

<div class="food-card menu-card" data-category="drinks">
<img src="https://www.thelittleepicurean.com/wp-content/uploads/2014/07/calamansi-juice-5.jpg" alt="Calamansi juice" loading="lazy">
<div class="food-info">
<span class="category-tag">Drink</span>
<h3>Calamansi Juice</h3>
<p>Freshly prepared citrus drink with a sweet and tangy taste.</p>
<div class="food-bottom"><span class="price">₱40</span><button class="order-btn" onclick="orderFood('Calamansi Juice',40)">Order</button></div>
</div>
</div>

<div class="food-card menu-card" data-category="drinks">
<img src="https://aromaticessence.co/wp-content/uploads/2021/04/Mango_shake_1.jpg" alt="Mango shake" loading="lazy">
<div class="food-info">
<span class="category-tag">Drink</span>
<h3>Mango Shake</h3>
<p>Sweet and creamy mango blended with ice and milk.</p>
<div class="food-bottom"><span class="price">₱69</span><button class="order-btn" onclick="orderFood('Mango Shake',69)">Order</button></div>
</div>
</div>

<div class="food-card menu-card" data-category="drinks">
<img src="https://images.unsplash.com/photo-1556679343-c7306c1976bc?auto=format&fit=crop&w=800&q=80" alt="Iced tea" loading="lazy">
<div class="food-info">
<span class="category-tag">Drink</span>
<h3>Classic Iced Tea</h3>
<p>Cold and refreshing iced tea, perfect with any meal.</p>
<div class="food-bottom"><span class="price">₱35</span><button class="order-btn" onclick="orderFood('Classic Iced Tea',35)">Order</button></div>
</div>
</div>

</div>

<p class="menu-count" id="menuCount">Showing all 18 menu items</p>

<div class="offer">
<div class="eyebrow">Special Offer</div>
<h3>Family Feast Deal!</h3>
<p>Enjoy a special family meal with your favorite Filipino dishes. Get a 10% discount on orders worth ₱1,000 or more.</p>
<a href="#contacts" class="btn">Contact Us Today</a>
</div>
</div>
</section>

<section id="contacts">
<div class="container">
<h2 class="section-title">Get In Touch</h2>
<p class="section-desc">Have questions or want to know more? We'd love to hear from you!</p>

<div class="contact-grid">
<div class="contact-info">
<h3>Contact Information</h3>

<div class="contact-item">
<span class="contact-icon">📞</span>
<div><strong>Phone Number</strong><br><small>+63 912 345 6789</small></div>
</div>

<div class="contact-item">
<span class="contact-icon">✉️</span>
<div><strong>Email Address</strong><br><small>gaksketchin@example.com</small></div>
</div>

<div class="contact-item">
<span class="contact-icon">📍</span>
<div><strong>Location</strong><br><small>Pampanga, Philippines</small></div>
</div>

<div class="contact-item">
<span class="contact-icon">🕒</span>
<div><strong>Opening Hours</strong><br><small>Monday - Sunday | 10:00 AM - 9:00 PM</small></div>
</div>
</div>

<form class="contact-form" onsubmit="sendMessage(event)">
<h3 style="margin-bottom:20px">Send Us a Message</h3>
<input type="text" placeholder="Your Name" required>
<input type="email" placeholder="Your Email" required>
<textarea placeholder="Write your message here..." required></textarea>
<button type="submit" class="btn">Send Message</button>
</form>

</div>
</div>
</section>

<footer>
<div class="container">
<div class="logo" style="justify-content:center;color:#e5b65f">🍽️ Gaks's Ketchin</div>
<p>Good Food. Great Memories. Filipino Flavors.</p>
<p>© 2026 Gaks's Ketchin. All Rights Reserved.</p>
</div>
</footer>

<script>
let currentUser="Guest";
let selectedFood="";
let selectedPrice=0;
let lastOrderData=null;
let greetingResetTimer=null;
let idleTimer=null;
let toastTimer=null;
let vibeIndex=0;

const authModal=document.getElementById("authModal");
const orderModal=document.getElementById("orderModal");
const receiptModal=document.getElementById("receiptModal");
const greetingEl=document.getElementById("greeting");
const toastBanner=document.getElementById("toastBanner");
const toastText=document.getElementById("toastText");

const interactiveVibes=[
"Mabuhay! Anong ulam ang trip mo ngayon?",
"Tara kain, {user}! Mainit pa ang lutong bahay dito.",
"Tip: Orders ₱1,000+ get 10% Family Feast discount!",
"Kain tayo! Pili na sa menu sa ibaba."
];

function showToast(message,duration=4000){
clearTimeout(toastTimer);
toastText.textContent=message;
toastBanner.classList.add("show");
toastTimer=setTimeout(()=>{
toastBanner.classList.remove("show");
},duration);
}

function hideToast(){
clearTimeout(toastTimer);
toastBanner.classList.remove("show");
}

document.querySelectorAll("img").forEach(img=>{
img.onerror=function(){
this.onerror=null;
this.src="https://images.unsplash.com/photo-1504674900247-0877df9cc836?auto=format&fit=crop&w=800&q=80";
};
});

function toggleMenu(){
document.getElementById("navLinks").classList.toggle("show");
}

document.querySelectorAll(".nav-links a").forEach(link=>{
link.addEventListener("click",()=>{
document.querySelectorAll(".nav-links a").forEach(a=>a.classList.remove("active"));
link.classList.add("active");
document.getElementById("navLinks").classList.remove("show");
});
});

function toggleDark(){
document.body.classList.toggle("dark");
const isDark=document.body.classList.contains("dark");
document.getElementById("themeBtn").textContent=isDark?"☀️":"🌙";
localStorage.setItem("gaksDarkMode",isDark?"on":"off");
showTempGreeting(isDark
? "Naka-Dark Mode na tayo, "+currentUser+"! Cozy kain mode 🌙"
: "Naka-Light Mode na ulit, "+currentUser+"! Bright & fresh ☀️"
);
}

if(localStorage.getItem("gaksDarkMode")==="on"){
document.body.classList.add("dark");
document.getElementById("themeBtn").textContent="☀️";
}

function syncUserBadge(){
document.getElementById("userChipLabel").textContent=currentUser;
}

function openAuth(){
showLogin();
authModal.classList.remove("hidden");
}

function closeAuth(){
authModal.classList.add("hidden");
syncUserBadge();
greetUser();
}

function continueAsGuest(){
currentUser="Guest";
closeAuth();
showToast("Nagpapatuloy ka bilang Guest.");
}

function showSignup(){
document.getElementById("loginForm").style.display="none";
document.getElementById("signupForm").style.display="block";
}

function showLogin(){
document.getElementById("signupForm").style.display="none";
document.getElementById("loginForm").style.display="block";
}

function login(event){
event.preventDefault();
const email=document.querySelector('#loginForm input[type="email"]').value.trim();
currentUser=email.split("@")[0]||"Guest";
event.target.reset();
closeAuth();
showToast("Welcome back, "+currentUser+"! Handa na ang menu para sa'yo 🍽️");
}

function signup(event){
event.preventDefault();
const name=document.querySelector('#signupForm input[type="text"]').value.trim();
currentUser=name||"Guest";
event.target.reset();
closeAuth();
showToast("Account created! Mabuhay, "+currentUser+"! 🎉");
}

function getTimeGreeting(){
const hour=new Date().getHours();
if(hour<12)return "Magandang umaga";
if(hour<18)return "Magandang hapon";
return "Magandang gabi";
}

function setGreetingText(text){
greetingEl.classList.add("pulse");
setTimeout(()=>{
greetingEl.textContent=text;
greetingEl.classList.remove("pulse");
},140);
}

function greetUser(){
clearTimeout(greetingResetTimer);
setGreetingText(getTimeGreeting()+", "+currentUser+"! Welcome to Gaks's Ketchin! 🍽️");
}

function showTempGreeting(message,duration=4500){
clearTimeout(greetingResetTimer);
setGreetingText(message);
greetingResetTimer=setTimeout(()=>{
greetUser();
},duration);
}

function cycleGreeting(){
const raw=interactiveVibes[vibeIndex%interactiveVibes.length];
vibeIndex++;
showTempGreeting(raw.replace("{user}",currentUser),5000);
}

greetingEl.addEventListener("click",cycleGreeting);

function resetIdleGreeting(){
clearTimeout(idleTimer);
idleTimer=setTimeout(()=>{
showTempGreeting("Nagugutom ka na ba, "+currentUser+"? Subukan ang Sisig o Kare-Kare! 😋",6000);
},25000);
}

["mousemove","keydown","scroll","touchstart"].forEach(evt=>{
window.addEventListener(evt,resetIdleGreeting,{passive:true});
});

function filterMenu(category,button){
const cards=document.querySelectorAll(".menu-card");
document.querySelectorAll(".filter-btn").forEach(btn=>btn.classList.remove("active"));
button.classList.add("active");

let count=0;
cards.forEach(card=>{
const show=category==="all"||card.dataset.category===category;
card.classList.toggle("hidden",!show);
if(show)count++;
});

document.getElementById("menuCount").textContent=
category==="all"?"Showing all "+count+" menu items":"Showing "+count+" "+category+" items";

const label=button.textContent.trim();
showTempGreeting("Tinitignan mo ngayon ang "+label+" ("+count+" items) para kay "+currentUser+".");
}

function orderFood(food,price){
selectedFood=food;
selectedPrice=price;
document.getElementById("orderFoodName").textContent=food+" - ₱"+price;
document.getElementById("quantity").value=1;
orderModal.classList.add("show");
updateTotal();
showTempGreeting("Sarap niyan, "+currentUser+"! Pinili mo ang "+food+".");
}

function updateTotal(){
let quantity=parseInt(document.getElementById("quantity").value)||1;
quantity=Math.max(1,Math.min(50,quantity));
document.getElementById("orderTotal").textContent=
"Total: ₱"+(selectedPrice*quantity).toLocaleString("en-PH");
}

function closeOrder(){
orderModal.classList.remove("show");
}

function closeReceipt(){
receiptModal.classList.remove("show");
}

function confirmOrder(){
let quantity=parseInt(document.getElementById("quantity").value)||1;
quantity=Math.max(1,Math.min(50,quantity));
let total=selectedPrice*quantity;
let orderType=document.getElementById("orderType").value;
let discount=total>=1000?total*.10:0;
let finalTotal=total-discount;
let code="GK-"+Math.floor(1000+Math.random()*9000);

lastOrderData={food:selectedFood,price:selectedPrice,quantity:quantity};

document.getElementById("receiptOrderCode").textContent="Order #"+code+" • "+orderType;
document.getElementById("receiptDetails").innerHTML=`
<div class="receipt-row"><span>Customer</span><strong>${currentUser}</strong></div>
<div class="receipt-row"><span>Item</span><strong>${selectedFood}</strong></div>
<div class="receipt-row"><span>Quantity</span><strong>${quantity}</strong></div>
<div class="receipt-row"><span>Subtotal</span><span>₱${total.toFixed(2)}</span></div>
${discount>0?`<div class="receipt-row"><span>Family Feast (10% Off)</span><span>-₱${discount.toFixed(2)}</span></div>`:""}
<div class="receipt-row"><span>Total</span><span>₱${finalTotal.toFixed(2)}</span></div>
`;

closeOrder();
receiptModal.classList.add("show");
showTempGreeting("Salamat sa order, "+currentUser+"! Inihahanda na ang "+quantity+"x "+selectedFood+" 🎉",7000);
}

function orderMoreSameItem(){
closeReceipt();
if(lastOrderData){
orderFood(lastOrderData.food,lastOrderData.price);
}
}

function sendMessage(event){
event.preventDefault();
const senderName=event.target.querySelector('input[type="text"]').value.trim()||currentUser;
showToast("Salamat, "+senderName+"! Natanggap na namin ang mensahe mo.",4500);
showTempGreeting("Natanggap na namin ang mensahe mo, "+senderName+"! Maraming salamat 💬",6000);
event.target.reset();
}

authModal.addEventListener("click",function(e){
if(e.target===authModal)closeAuth();
});

orderModal.addEventListener("click",function(e){
if(e.target===this)closeOrder();
});

receiptModal.addEventListener("click",function(e){
if(e.target===this)closeReceipt();
});

syncUserBadge();
greetUser();
resetIdleGreeting();
</script>

</body>
</html>
