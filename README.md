<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>GGRINDSHUB — Premium Christmas Gifts</title>
  <meta name="description" content="GGRINDSHUB — Premium Christmas Gifts Delivered Fast." />
  <style>
    /* Brand: Black + Gold */
    :root{--black:#000000;--soft-black:#111111;--gold:#C9A858;--white:#ffffff;--muted:#666}
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,system-ui,Arial,Helvetica,sans-serif;background:linear-gradient(180deg,var(--soft-black),#070707);color:var(--white);min-height:100vh}
    a{color:var(--gold);text-decoration:none}
    header{display:flex;align-items:center;justify-content:space-between;padding:18px 28px;border-bottom:1px solid rgba(255,255,255,0.03)}
    .logo{display:flex;gap:12px;align-items:center}
    .logo svg{width:48px;height:48px}
    .brand{font-weight:800;letter-spacing:0.6px}
    nav{display:flex;gap:14px;align-items:center}
    .btn{background:var(--gold);color:var(--black);padding:10px 14px;border-radius:8px;font-weight:700;cursor:pointer}

    .container{max-width:1100px;margin:30px auto;padding:0 18px}

    /* Hero */
    .hero{display:grid;grid-template-columns:1fr 420px;gap:30px;align-items:center}
    .hero-left h1{font-size:34px;margin:0 0 12px;line-height:1.03}
    .hero-left p{color:var(--muted);margin:0 0 20px}
    .hero-cta{display:flex;gap:12px}

    .card{background:linear-gradient(180deg,rgba(255,255,255,0.02),rgba(255,255,255,0.01));padding:18px;border-radius:12px;border:1px solid rgba(201,168,88,0.08)}

    /* Product grid */
    .grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;margin-top:28px}
    .product{background:var(--black);padding:14px;border-radius:12px;border:1px solid rgba(255,255,255,0.04);min-height:240px;display:flex;flex-direction:column;justify-content:space-between}
    .product img{width:100%;height:140px;object-fit:cover;border-radius:8px}
    .price{font-weight:800;color:var(--gold);margin-top:8px}

    /* Footer */
    footer{margin-top:48px;padding:28px;border-top:1px solid rgba(255,255,255,0.03);text-align:center;color:var(--muted)}

    /* Auth modal */
    .modal{position:fixed;inset:0;background:rgba(0,0,0,0.6);display:none;align-items:center;justify-content:center}
    .modal .panel{background:var(--soft-black);padding:20px;border-radius:10px;width:360px}
    input{width:100%;padding:10px;margin:8px 0;border-radius:8px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:var(--white)}

    /* Dashboard */
    .dashboard{display:none;padding:20px;background:linear-gradient(180deg,#0b0b0b,#050505);border-radius:12px}
    .row{display:flex;gap:12px}
    .overview{display:flex;gap:12px;flex-wrap:wrap}
    .tile{background:linear-gradient(180deg,rgba(201,168,88,0.06),rgba(255,255,255,0.01));padding:14px;border-radius:12px;min-width:160px}

    /* Responsive */
    @media(max-width:900px){.hero{grid-template-columns:1fr}.grid{grid-template-columns:repeat(2,1fr)}.product img{height:120px}}
    @media(max-width:560px){.grid{grid-template-columns:1fr}.logo .brand{font-size:16px}}
  </style>
</head>
<body>
  <header>
    <div class="logo">
      <!-- SVG logo: G monogram in gold -->
      <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
        <rect width="100" height="100" rx="16" fill="#000" />
        <path d="M70 20 H40 A20 20 0 1 0 40 80 H70" fill="none" stroke="#C9A858" stroke-width="6" stroke-linecap="round" stroke-linejoin="round" />
        <circle cx="55" cy="50" r="3" fill="#C9A858" />
      </svg>
      <div>
        <div class="brand">GGRINDSHUB</div>
        <div style="font-size:12px;color:var(--muted)">Premium Christmas Gifts Delivered Fast.</div>
      </div>
    </div>
    <nav>
      <a href="#products">Products</a>
      <a href="#about">About</a>
      <button class="btn" id="openAuth">Sign In</button>
    </nav>
  </header>

  <main class="container">
    <section class="hero">
      <div class="hero-left">
        <h1>Premium Christmas Gifts Delivered Fast.</h1>
        <p>Curated luxury gifts — watches, jewelry, earbuds, hampers and more. Limited Christmas drops. Shop with confidence.</p>
        <div class="hero-cta">
          <button class="btn" id="shopNow">Shop Deals</button>
          <a href="#contact" style="align-self:center;color:var(--muted)">Contact us</a>
        </div>

        <div style="margin-top:18px;display:flex;gap:10px;align-items:center">
          <div class="card" style="padding:10px;border-radius:10px;display:flex;gap:10px;align-items:center">
            <strong style="color:var(--gold)">Flash Deal:</strong>
            <span style="color:var(--muted)">Up to 45% off on select gift hampers — while stocks last</span>
          </div>
        </div>
      </div>

      <aside class="card" style="border-radius:12px">
        <img src="https://images.unsplash.com/photo-1601315377064-0c8b7a1f4d9e?q=80&w=800&auto=format&fit=crop&crop=faces" alt="gift" style="width:100%;border-radius:10px;margin-bottom:12px;object-fit:cover;height:220px">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <div>
            <div style="font-size:12px;color:var(--muted)">Free delivery over KSh 3000</div>
            <div style="font-weight:800;color:var(--gold)">Secure checkout • Fast shipping</div>
          </div>
          <button class="btn" id="buyGift">Grab Now</button>
        </div>
      </aside>
    </section>

    <section id="products">
      <h2 style="margin-top:28px">Featured Christmas Gifts</h2>
      <div class="grid" id="productGrid"></div>
    </section>

    <section id="about" style="margin-top:28px">
      <div class="card">
        <h3>About GGRINDSHUB</h3>
        <p style="color:var(--muted)">GGRINDSHUB is a premium gift shop built for hustlers and premium shoppers. We curate high-quality gifts, wrap them beautifully and deliver quickly with trusted local partners.</p>
      </div>
    </section>

    <section id="dashboardArea" style="margin-top:28px">
      <div class="dashboard card" id="dashboard">
        <h3>Admin Dashboard</h3>
        <div class="overview" id="overview">
          <div class="tile"><div style="font-size:12px;color:var(--muted)">Sales (24h)</div><div style="font-weight:800">KSh 0</div></div>
          <div class="tile"><div style="font-size:12px;color:var(--muted)">Orders</div><div style="font-weight:800">0</div></div>
          <div class="tile"><div style="font-size:12px;color:var(--muted)">Visitors</div><div style="font-weight:800">0</div></div>
        </div>
        <div style="margin-top:12px;color:var(--muted)">This is a UI skeleton. Connect a backend (Firebase / Supabase) for real data.</div>
      </div>
    </section>

    <section id="contact" style="margin-top:28px">
      <div class="card">
        <h3>Contact</h3>
        <p style="color:var(--muted)">Email: <a href="mailto:ggrindshub.business@gmail.com">ggrindshub.business@gmail.com</a></p>
      </div>
    </section>

    <footer>
      © GGRINDSHUB • All rights reserved • Built for Hustlers
    </footer>
  </main>

  <!-- Auth modal -->
  <div class="modal" id="modal">
    <div class="panel card">
      <h3>Sign in</h3>
      <input type="email" id="email" placeholder="you@example.com" />
      <input type="password" id="password" placeholder="Password" />
      <button class="btn" id="loginBtn">Sign in</button>
      <div style="margin-top:10px;color:var(--muted);font-size:13px">Or continue with:</div>
      <div style="display:flex;gap:8px;margin-top:8px">
        <button class="card" onclick="fakeAuth('mpesa')">M-PESA (placeholder)</button>
        <button class="card" onclick="fakeAuth('card')">Card (placeholder)</button>
        <button class="card" onclick="fakeAuth('paypal')">PayPal (placeholder)</button>
      </div>
    </div>
  </div>

  <script>
    // Sample products (replace with real data later)
    const products = [
      {id:1,title:'Luxury Leather Wallet',price:2499,img:'https://images.unsplash.com/photo-1542293787937-8cf04a1c5026?q=80&w=800&auto=format&fit=crop'},
      {id:2,title:'Bluetooth Earbuds Pro',price:3499,img:'https://images.unsplash.com/photo-1580910051070-30b2a4b6f2b0?q=80&w=800&auto=format&fit=crop'},
      {id:3,title:'Gold Plated Necklace',price:4599,img:'https://images.unsplash.com/photo-1520975681540-5f38f55b7754?q=80&w=800&auto=format&fit=crop'},
      {id:4,title:'Premium Gift Hamper',price:4999,img:'https://images.unsplash.com/photo-1600585154340-be6161a56a0c?q=80&w=800&auto=format&fit=crop'},
      {id:5,title:'Smart Watch Series 5',price:6999,img:'https://images.unsplash.com/photo-1516575190173-4f6b54a26b8f?q=80&w=800&auto=format&fit=crop'},
      {id:6,title:'Luxury Perfume Set',price:3999,img:'https://images.unsplash.com/photo-1541532713592-79a0317b6b77?q=80&w=800&auto=format&fit=crop'}
    ];

    const grid = document.getElementById('productGrid');
    function render(){
      grid.innerHTML = '';
      products.forEach(p=>{
        const el = document.createElement('div');el.className='product';
        el.innerHTML = `\n          <div>\n            <img src="${p.img}" alt="${p.title}">\n            <div style=\"margin-top:8px\">\n              <div style=\"font-weight:700\">${p.title}</div>\n              <div class=\"price\">KSh ${p.price.toLocaleString()}</div>\n            </div>\n          </div>\n          <div style=\"display:flex;gap:8px;margin-top:10px\">\n            <button class=\"btn\" onclick=\"addToCart(${p.id})\">Add to cart</button>\n            <button class=\"card\" onclick=\"quickView(${p.id})\">Quick view</button>\n          </div>\n        `;
        grid.appendChild(el);
      })
    }

    // Basic cart (local only)
    let cart = [];
    function addToCart(id){
      const p = products.find(x=>x.id===id);cart.push(p);alert(p.title+' added to cart');
    }
    function quickView(id){
      const p = products.find(x=>x.id===id);alert(p.title+' — KSh '+p.price);
    }

    // Auth modal handlers
    const modal = document.getElementById('modal');
    document.getElementById('openAuth').addEventListener('click',()=>modal.style.display='flex');
    modal.addEventListener('click',(e)=>{if(e.target===modal)modal.style.display='none'});
    document.getElementById('loginBtn').addEventListener('click',()=>{modal.style.display='none';document.getElementById('dashboard').style.display='block';alert('Signed in (demo)')});

    function fakeAuth(method){alert('Placeholder for '+method+' integration — connect real API when ready')}

    document.getElementById('shopNow').addEventListener('click',()=>{location.href='#products'});
    document.getElementById('buyGift').addEventListener('click',()=>{location.href='#products'});

    render();

    // Deployment notes (will not run in page) — visible in canvas code only
  </script>
</body>
</html>
# GGRINDSHUB
DESIGNED FOR THE BEST
