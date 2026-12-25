<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#f85606">
  <meta name="description" content="Shopora — everyday finds across electronics, fashion, home, books, toys and more.">
  <title>Shopora — Everyday finds, great prices</title>
  <style>
    :root{color-scheme:light;--o:#f85606;--od:#d94300;--ink:#202124;--muted:#73777d;--line:#eceef0;--page:#f5f6f8;font-family:Inter,ui-sans-serif,system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif}
    *{box-sizing:border-box}[hidden]{display:none!important}body{margin:0;color:var(--ink);background:var(--page)}body.locked{overflow:hidden}
    button,input,select,textarea{font:inherit}button{cursor:pointer}a{color:inherit;text-decoration:none}.container{width:min(1180px,calc(100% - 40px));margin:auto}
    .top{background:#fff2eb;color:#93401b;font-size:12px}.top .container{display:flex;justify-content:space-between;padding:8px 0}
    header{position:sticky;z-index:4;top:0;background:white;box-shadow:0 2px 8px #20212408}.head{min-height:72px;display:flex;align-items:center;gap:22px}
    .logo{color:var(--o);font-size:27px;font-weight:850;letter-spacing:-1.5px}.logo span{color:var(--ink)}
    .search{height:44px;display:flex;flex:1;overflow:hidden;border:1px solid #e4e6e9;border-radius:8px;background:#f8f9fa}.search:focus-within{border-color:var(--o)}
    .search input{flex:1;min-width:0;padding:0 14px;border:0;outline:0;background:transparent}.search button{width:50px;border:0;color:#fff;background:var(--o);font-size:20px}
    .actions{display:flex;align-items:center;gap:13px}.link{display:flex;align-items:center;gap:5px;max-width:170px;padding:5px 0;overflow:hidden;border:0;background:none;font-size:13px;white-space:nowrap;text-overflow:ellipsis}
    .cart-icon{position:relative;font-size:22px}.count{position:absolute;top:-8px;right:-11px;min-width:18px;height:18px;display:grid;place-items:center;padding:0 4px;border-radius:20px;color:white;background:var(--o);font-size:11px}
    .nav{border-top:1px solid #f1f1f1}.nav .container{display:flex;gap:23px;overflow:auto;scrollbar-width:none}.nav button{flex:0 0 auto;padding:11px 0;border:0;border-bottom:2px solid transparent;color:#54585d;background:none;font-size:13px}.nav button.active,.nav button:hover{border-bottom-color:var(--o);color:var(--o)}
    main{padding:23px 0 48px}.hero{position:relative;min-height:265px;display:flex;align-items:center;overflow:hidden;padding:38px 7%;border-radius:14px;color:#fff;background:linear-gradient(110deg,#f85606,#ff8a45 58%,#ffc18c)}
    .hero:after{content:"🛍️";position:absolute;right:9%;bottom:-27px;font-size:clamp(120px,20vw,220px);filter:drop-shadow(0 14px 14px #9f360a30);transform:rotate(-9deg)}
    .hero-copy{position:relative;z-index:1}.eyebrow{margin:0 0 10px;font-size:12px;font-weight:750;letter-spacing:1.6px;text-transform:uppercase}
    h1{margin:0;font-size:clamp(34px,5vw,52px);line-height:1.05;letter-spacing:-2px}.hero p{margin:14px 0 20px;color:#fff7f1;font-size:14px}.hero-cta{padding:10px 17px;border:0;border-radius:6px;color:var(--od);background:white;font-weight:700}
    .benefits{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin:15px 0}.benefit{display:flex;align-items:center;gap:10px;padding:12px;border:1px solid var(--line);border-radius:8px;background:#fff}.benefit strong,.benefit small{display:block}.benefit strong{font-size:12px}.benefit small{margin-top:3px;color:var(--muted);font-size:11px}
    .section-heading{display:flex;align-items:end;justify-content:space-between;gap:12px;margin:29px 0 14px}.section-heading h2{margin:0;font-size:21px}.section-heading p{margin:4px 0 0;color:var(--muted);font-size:13px}
    .categories{display:grid;grid-template-columns:repeat(6,1fr);gap:10px}.category-card{min-height:88px;display:grid;place-items:center;gap:4px;padding:8px;border:1px solid var(--line);border-radius:9px;background:#fff}.category-card:hover{box-shadow:0 7px 18px #0001;transform:translateY(-2px)}.category-card .emoji{font-size:25px}.category-card span:last-child{font-size:11px;font-weight:650}
    .toolbar select{padding:8px 26px 8px 9px;border:1px solid #dfe1e4;border-radius:6px;background:#fff;font-size:12px}
    .products{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:13px}.product{overflow:hidden;border:1px solid #eff0f2;border-radius:9px;background:white;transition:transform .18s,box-shadow .18s}.product:hover{transform:translateY(-2px);box-shadow:0 8px 22px #20212412}
    .product-image{position:relative;height:184px;overflow:hidden;background:#f1f2f4}.product-image img{width:100%;height:100%;object-fit:cover}.tag{position:absolute;top:9px;left:9px;padding:5px 7px;border-radius:4px;color:#bd3b00;background:#fff0e8;font-size:10px;font-weight:750}
    .favorite{position:absolute;top:8px;right:8px;width:33px;height:33px;border:0;border-radius:50%;background:#fffffff0;font-size:19px}.favorite[aria-pressed=true]{color:#e23e55}
    .product-info{padding:12px}.product-name{min-height:38px;margin:0 0 6px;font-size:13px;font-weight:550;line-height:1.45}.price-row{display:flex;align-items:baseline;gap:7px}.price{color:var(--o);font-size:18px;font-weight:750}.old-price{color:#999;font-size:11px;text-decoration:line-through}
    .rating{margin:7px 0 11px;color:#f4a623;font-size:12px}.rating span{margin-left:4px;color:#888}.product-buttons{display:grid;grid-template-columns:1fr auto;gap:7px}
    .add,.detail{padding:8px;border:1px solid var(--o);border-radius:5px;color:var(--o);background:white;font-size:12px;font-weight:700}.add:hover,.detail:hover{color:white;background:var(--o)}
    .empty{grid-column:1/-1;padding:42px 12px;border-radius:8px;background:#fff;color:var(--muted);text-align:center}.load-more-wrap{display:flex;justify-content:center;margin-top:20px}.load-more{padding:10px 22px;border:1px solid #d5d8db;border-radius:6px;background:#fff;font-weight:650}
    footer{padding:27px 0;background:#fff;color:#74787d;font-size:12px}.footer-row{display:flex;justify-content:space-between;gap:20px}.footer-row strong{display:block;margin-bottom:7px;color:var(--ink)}.footer-row p{margin:4px 0}.footer-bottom{margin-top:17px;padding-top:13px;border-top:1px solid var(--line)}
    .overlay{position:fixed;z-index:5;inset:0;visibility:hidden;background:#10111470;opacity:0;transition:.2s}.overlay.open{visibility:visible;opacity:1}
    .cart-panel{position:fixed;z-index:6;inset:0 0 0 auto;width:min(420px,100%);height:100dvh;display:flex;flex-direction:column;padding:20px;background:#fff;box-shadow:-8px 0 35px #0002;transform:translateX(105%);transition:transform .25s}.cart-panel.open{transform:translateX(0)}
    .cart-heading,.dialog-header{display:flex;align-items:center;justify-content:space-between;gap:10px;padding-bottom:13px;border-bottom:1px solid var(--line)}.cart-heading h2,.dialog-header h2{margin:0;font-size:20px}
    .icon-button{width:34px;height:34px;border:0;border-radius:50%;background:#f3f4f5;font-size:20px}.cart-items{flex:1;overflow:auto}.cart-item{display:grid;grid-template-columns:60px 1fr auto;gap:10px;align-items:center;padding:13px 0;border-bottom:1px solid var(--line)}
    .cart-item img{width:60px;height:60px;border-radius:5px;object-fit:cover}.cart-item-name{margin:0 0 4px;font-size:12px}.cart-item-price{color:var(--o);font-size:12px;font-weight:700}.quantity{display:flex;align-items:center;gap:7px;margin-top:6px}.quantity button,.remove{border:0;background:none;color:#555}.quantity button{width:22px;height:22px;border:1px solid #ddd;border-radius:4px}.remove{font-size:10px;text-decoration:underline}
    .cart-bottom{padding-top:12px;border-top:1px solid var(--line)}.subtotal,.shipping-line,.total-line{display:flex;justify-content:space-between;margin-bottom:8px;font-size:13px}.shipping-line{color:var(--muted)}.total-line{padding-top:8px;border-top:1px solid var(--line);font-size:15px;font-weight:750}.ship-note{margin:0 0 10px;color:#35744a;font-size:11px}
    .primary{width:100%;padding:12px;border:0;border-radius:6px;color:white;background:var(--o);font-weight:750}.primary:hover{background:var(--od)}.primary:disabled{opacity:.5;cursor:not-allowed}
    dialog{width:min(640px,calc(100% - 28px));max-height:90dvh;padding:0;overflow:auto;border:0;border-radius:12px;box-shadow:0 18px 70px #0003}dialog::backdrop{background:#10111480}.dialog-content{padding:22px}.dialog-header{margin-bottom:16px}
    .modal-grid{display:grid;grid-template-columns:1fr 1fr;gap:18px}.modal-grid img{width:100%;max-height:300px;object-fit:cover;border-radius:7px}.modal-grid .tag{position:static;display:inline-block;margin-bottom:8px}.modal-grid h3{margin:0 0 10px;font-size:18px}.modal-grid p,.dialog-content>p{color:var(--muted);font-size:13px;line-height:1.5}
    .form-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}.field{display:grid;gap:5px}.field.full{grid-column:1/-1}.field label{font-size:12px;font-weight:650}.field input,.field textarea{width:100%;padding:10px;border:1px solid #dfe1e4;border-radius:5px;outline-color:var(--o)}
    .auth-tabs{display:flex;gap:8px;margin-bottom:14px}.auth-tab{padding:8px 12px;border:1px solid #ddd;border-radius:5px;background:#fff;font-size:12px}.auth-tab.active{border-color:var(--o);color:var(--o);background:#fff6f1}
    .notice{margin:11px 0;padding:10px;border-radius:5px;background:#f2f4f6;color:#444;font-size:12px;line-height:1.5}.notice.error{color:#9c2525;background:#fff0f0}.notice.success{color:#27623b;background:#effaf2}
    .auth-secondary{display:flex;justify-content:space-between;gap:8px;margin-top:10px}.text-button{padding:4px 0;border:0;color:var(--od);background:none;font-size:12px;text-decoration:underline}
    .payment-note{margin:14px 0;padding:11px;border-radius:6px;background:#fff8e9;color:#735321;font-size:12px;line-height:1.5}.checkout-summary{margin:14px 0;padding:10px 0;border-block:1px solid var(--line)}
    .success{text-align:center;padding:20px}.success h3{font-size:22px}.success p{color:var(--muted);line-height:1.5}
    .toast{position:fixed;z-index:9;right:18px;bottom:18px;max-width:calc(100% - 36px);padding:11px 15px;border-radius:6px;color:#fff;background:#25282b;font-size:13px;opacity:0;pointer-events:none;transform:translateY(8px);transition:.2s}.toast.show{opacity:1;transform:translateY(0)}
    .visually-hidden{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border:0}:focus-visible{outline:3px solid #f8560666;outline-offset:2px}
    @media(max-width:850px){.head{flex-wrap:wrap;gap:10px;padding:10px 0}.actions{margin-left:auto}.search{order:3;flex-basis:100%}.products{grid-template-columns:repeat(3,minmax(0,1fr))}.categories{grid-template-columns:repeat(5,1fr)}}
    @media(max-width:600px){.container{width:min(100% - 24px,1180px)}.top{font-size:10px}.actions{gap:8px}.link{max-width:100px;font-size:11px}main{padding-top:14px}
      .hero{min-height:220px;padding:24px 18px}.hero:after{right:-15px;bottom:-8px;font-size:105px;opacity:.6}.hero h1{font-size:34px}.hero p{font-size:13px}.benefits{grid-template-columns:1fr;gap:7px}
      .section-heading{align-items:flex-start;flex-direction:column;margin-top:24px}.categories{grid-template-columns:repeat(3,1fr);gap:6px}.category-card{min-height:78px}.category-card .emoji{font-size:21px}
      .products{grid-template-columns:repeat(2,minmax(0,1fr));gap:8px}.product-image{height:135px}.product-info{padding:9px}.product-name{font-size:12px}.price{font-size:16px}.product-buttons{grid-template-columns:1fr}.detail{display:none}
      .footer-row{display:grid;grid-template-columns:1fr 1fr}.modal-grid,.form-grid{grid-template-columns:1fr}.field.full{grid-column:auto}
    }
    @media(prefers-reduced-motion:reduce){*,*::before,*::after{scroll-behavior:auto!important;transition-duration:.01ms!important}}
  </style>
</head>
<body>
  <div class="top"><div class="container"><span>Everyday finds, delivered with a smile</span><span>Free delivery over $50 · Demo storefront</span></div></div>
  <header><div class="container head">
    <a class="logo" href="#" aria-label="Shopora home">shop<span>ora</span></a>
    <form class="search" id="search-form" role="search"><input id="search-input" type="search" placeholder="Search products..." aria-label="Search products"><button type="submit" aria-label="Search">⌕</button></form>
    <div class="actions"><button class="link" id="account-button" type="button" aria-label="Sign in">♙ <span id="account-label">Sign in</span></button>
      <button class="link" id="wishlist-open" type="button" aria-label="Show saved items">♡ Saved <span id="wishlist-count">0</span></button>
      <button class="link" id="cart-open" type="button" aria-label="Open shopping cart"><span class="cart-icon">🛒<span class="count" id="cart-count">0</span></span>Cart</button></div>
  </div><nav class="nav" aria-label="Product categories"><div class="container" id="category-nav"></div></nav></header>
  <main class="container">
    <section class="hero"><div class="hero-copy"><p class="eyebrow">Good finds. Great prices.</p><h1>Your next favorite<br>is waiting.</h1><p>Explore handpicked deals on the things you love.</p><button class="hero-cta" id="shop-now" type="button">Shop the collection →</button></div></section>
    <section class="benefits" aria-label="Store details"><div class="benefit"><span>🚚</span><span><strong>Easy delivery</strong><small>Example: free over $50</small></span></div>
      <div class="benefit"><span>↩️</span><span><strong>Example return policy</strong><small>Replace with your real policy</small></span></div>
      <div class="benefit"><span>🔒</span><span><strong>Demo checkout</strong><small>No real payment is taken</small></span></div></section>
    <section aria-labelledby="categories-heading"><div class="section-heading"><h2 id="categories-heading">Shop by category</h2><p>Browse the whole store</p></div><div class="categories" id="category-cards"></div></section>
    <section aria-labelledby="products-heading"><div class="section-heading"><div><h2 id="products-heading">Popular right now</h2><p id="result-count"></p></div>
      <div class="toolbar"><label for="sort-select" class="visually-hidden">Sort products</label><select id="sort-select"><option value="featured">Featured</option><option value="price-low">Price: low to high</option><option value="price-high">Price: high to low</option><option value="rating">Top rated</option></select></div>
    </div><div class="products" id="products" aria-live="polite"></div><div class="load-more-wrap"><button class="load-more" id="load-more" type="button" hidden>Load more products</button></div></section>
  </main>
  <footer><div class="container"><div class="footer-row"><div><strong>Shopora</strong><p>Everyday finds. Great prices.</p></div>
    <div><strong>Customer care</strong><p>Replace with your real business contact</p></div><div><strong>Example policies</strong><p>Replace delivery and return details</p><p>Checkout is demo only</p></div></div>
    <div class="footer-bottom">© <span id="year"></span> Shopora · Sample catalog, not a live store.</div></div></footer>
  <div class="overlay" id="overlay"></div>
  <aside class="cart-panel" id="cart-panel" aria-label="Shopping cart" aria-hidden="true"><div class="cart-heading"><h2>Your cart</h2><button class="icon-button" id="cart-close" aria-label="Close cart">×</button></div><div class="cart-items" id="cart-items"></div><div class="cart-bottom" id="cart-bottom"></div></aside>
  <dialog id="product-dialog" aria-labelledby="detail-title"><div class="dialog-content" id="product-detail"></div></dialog>
  <dialog id="checkout-dialog" aria-labelledby="checkout-title"><div class="dialog-content">
    <div class="dialog-header"><h2 id="checkout-title">Checkout preview</h2><button class="icon-button" type="button" data-close-dialog="checkout-dialog" aria-label="Close checkout">×</button></div>
    <form id="checkout-form"><p>This is a demo. It does not submit personal details or create a real order.</p><div class="form-grid">
      <div class="field"><label for="customer-name">Name</label><input id="customer-name" required minlength="2"></div><div class="field"><label for="customer-email">Email</label><input id="customer-email" type="email" required></div>
      <div class="field"><label for="customer-phone">Phone</label><input id="customer-phone" type="tel" required minlength="7"></div><div class="field"><label for="customer-city">City</label><input id="customer-city" required></div>
      <div class="field full"><label for="customer-address">Delivery address</label><textarea id="customer-address" rows="2" required></textarea></div></div>
      <div class="payment-note">No cash-on-delivery order or eSewa payment is placed by this demo.</div><div class="checkout-summary" id="checkout-summary"></div><button class="primary" type="submit">Preview order</button>
    </form><div class="success" id="order-success" hidden><div style="font-size:42px">✅</div><h3>Demo complete</h3><p id="order-message"></p><button class="primary" type="button" data-close-dialog="checkout-dialog">Continue shopping</button></div>
  </div></dialog>
  <dialog id="auth-dialog" aria-labelledby="auth-title"><div class="dialog-content">
    <div class="dialog-header"><h2 id="auth-title">Sign in</h2><button class="icon-button" type="button" data-close-dialog="auth-dialog" aria-label="Close sign-in">×</button></div>
    <div id="auth-account" hidden><p class="notice success" id="signed-in-message"></p><button class="primary" type="button" id="sign-out-button">Sign out</button></div>
    <div id="auth-forms"><div class="auth-tabs" id="auth-tabs"><button type="button" class="auth-tab active" data-auth-mode="signin">Sign in</button><button type="button" class="auth-tab" data-auth-mode="signup">Create account</button></div>
      <p id="auth-description">Sign in to your Shopora account.</p><div class="notice" id="auth-setup-notice" hidden></div><div class="notice" id="auth-notice" role="status" aria-live="polite" hidden></div>
      <form id="auth-form"><div class="field" id="auth-email-field"><label for="auth-email">Email</label><input id="auth-email" type="email" autocomplete="email" required></div>
        <div class="field" id="auth-password-field" style="margin-top:10px"><label for="auth-password">Password</label><input id="auth-password" type="password" autocomplete="current-password"></div>
        <div class="field" id="auth-confirm-field" style="margin-top:10px" hidden><label for="auth-confirm">Confirm password</label><input id="auth-confirm" type="password" autocomplete="new-password"></div>
        <button class="primary" id="auth-submit" type="submit" style="margin-top:14px">Sign in</button></form>
      <div class="auth-secondary" id="auth-secondary"><button class="text-button" id="auth-reset-link" type="button" data-auth-mode="reset">Forgot password?</button><button class="text-button" id="auth-signup-link" type="button" data-auth-mode="signup">Create account</button><button class="text-button" id="auth-signin-link" type="button" data-auth-mode="signin" hidden>Already have an account? Sign in</button><button class="text-button" id="auth-back-link" type="button" data-auth-mode="signin" hidden>Back to sign in</button></div>
    </div>
  </div></dialog>
  <div class="toast" id="toast" role="status" aria-live="polite"></div>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <script>
    // Replace with your Supabase project URL and public anon/publishable key.
    // Never put a service_role or payment secret in browser code.
    const SUPABASE_URL="YOUR_SUPABASE_PROJECT_URL";
    const SUPABASE_ANON_KEY="YOUR_SUPABASE_PUBLIC_ANON_KEY";
    const FREE_SHIPPING_MINIMUM=50,SHIPPING_FEE=4.99,PAGE_SIZE=16;
    const categories=[{name:"All",emoji:"✨"},{name:"Electronics",emoji:"🎧"},{name:"Fashion",emoji:"👟"},{name:"Home",emoji:"🪴"},{name:"Beauty",emoji:"🧴"},{name:"Sports",emoji:"🏃"},{name:"Books",emoji:"📚"},{name:"Kitchen",emoji:"🍳"},{name:"Toys",emoji:"🧸"},{name:"Gaming",emoji:"🎮"},{name:"Pets",emoji:"🐾"}];
    const photos=[
      "photo-1505740420928-5e560c06d30e","photo-1542291026-7eec264c27ff","photo-1485955900006-10f4d324d411","photo-1608248543803-ba4f8c70ae0b",
      "photo-1523275335684-37898b6baf30","photo-1553062407-98eeb64c6a62","photo-1602143407151-7111542de6e8","photo-1507473885765-e6ed057f782c",
      "photo-1608043152269-423dbba4e7e1","photo-1548036328-c9fa89d128fa","photo-1601049541289-9b1b7bbbfe19","photo-1592432678016-e910b452f9a2",
      "photo-1517336714731-489689fd1ca8","photo-1587829741301-dc798b83add3","photo-1527814050087-3793815479db","photo-1521572163474-6864f9cf17ab",
      "photo-1529139574466-a303027c1d8b","photo-1556911220-bff31c812dba","photo-1544947950-fa07a98d237f","photo-1512820790803-83ca734da794",
      "photo-1599623560574-39d485900c95","photo-1566576912321-d58ddd7a6088","photo-1592840496694-26d035b52b48","photo-1543466835-00a7907e9de1"
    ].map(id=>`https://images.unsplash.com/${id}?auto=format&fit=crop&w=700&q=80`);
    const catalog=[
      ["Wireless Noise-Cancelling Headphones","Electronics",39.99,59.99,4.8,"BESTSELLER",0,"Rich sound, soft ear cushions and wireless listening."],
      ["Everyday Classic Sneakers","Fashion",34.5,49,4.6,"SALE",1,"A comfortable everyday pair with a clean, versatile look."],
      ["Minimal Ceramic Desk Planter","Home",18,24,4.7,"POPULAR",2,"A simple ceramic planter for a shelf or desk."],
      ["Hydrating Daily Face Serum","Beauty",16.99,22,4.9,"TOP RATED",3,"A lightweight serum for a fresh skincare routine."],
      ["Smart Watch with Fitness Tracker","Electronics",45,69,4.5,"DEAL",4,"Keep track of daily activity and notifications."],
      ["Lightweight Everyday Backpack","Fashion",29.99,39.99,4.7,"BESTSELLER",5,"A roomy carry-all for work, school and weekends."],
      ["Insulated Stainless Steel Bottle","Sports",14.5,19,4.6,"SALE",6,"A reusable bottle for your walk, workout or commute."],
      ["Soft Glow Table Lamp","Home",26,35,4.8,"POPULAR",7,"A warm light for a bedside table or reading corner."],
      ["Compact Bluetooth Speaker","Electronics",22,30,4.4,"GREAT VALUE",8,"A portable speaker for music and podcasts."],
      ["Soft Cotton Everyday Tote","Fashion",12.5,18,4.5,"ECO PICK",9,"A reusable tote bag for everyday essentials."],
      ["Gentle Daily Body Lotion","Beauty",13.99,18.5,4.6,"POPULAR",10,"A simple moisturizing lotion for everyday use."],
      ["Comfort Fit Training Mat","Sports",27,36,4.7,"TOP RATED",11,"A supportive mat for yoga and home workouts."],
      ["Slim Aluminum Laptop Stand","Electronics",28.99,39.99,4.7,"WORKSPACE",12,"Raise your laptop for a comfortable desk setup."],
      ["Mechanical Keyboard, Compact","Electronics",54.99,74.99,4.6,"POPULAR",13,"A compact mechanical keyboard for home or office."],
      ["Wireless Optical Mouse","Electronics",18.49,25,4.5,"DEAL",14,"A comfortable mouse with precise wireless tracking."],
      ["Classic Cotton Crew T-Shirt","Fashion",15.99,22,4.4,"EVERYDAY",15,"A soft cotton tee with an easy everyday fit."],
      ["City Weekend Crossbody Bag","Fashion",31.5,44,4.7,"BESTSELLER",9,"A hands-free bag with room for daily essentials."],
      ["Polarized Everyday Sunglasses","Fashion",19.99,29,4.3,"SALE",16,"Lightweight frames for sunny days out."],
      ["Insulated Travel Mug","Kitchen",17.99,24,4.6,"POPULAR",6,"A reusable mug for hot drinks on the move."],
      ["Nonstick Frying Pan, 10 inch","Kitchen",26.99,35,4.5,"KITCHEN PICK",17,"An everyday pan for quick breakfasts and dinners."],
      ["Glass Food Storage Set","Kitchen",23.5,32,4.6,"SET OF 4",7,"Stackable storage containers for meal prep."],
      ["Pour-Over Coffee Dripper","Kitchen",14.99,20,4.8,"TOP RATED",8,"A simple pour-over brewer for home coffee."],
      ["The Little Book of Big Ideas","Books",12.99,18,4.7,"READER PICK",18,"An inspiring collection for curious minds."],
      ["Mystery at the Old Lighthouse","Books",10.5,15,4.5,"POPULAR",19,"A page-turning mystery for a quiet evening."],
      ["Pocket Notebook Set","Books",8.99,12,4.6,"SET OF 3",19,"Handy notebooks for notes, plans and sketches."],
      ["Watercolor Sketchbook","Books",16.49,22,4.8,"ART PICK",18,"A textured sketchbook for watercolor and drawing."],
      ["Wooden Building Blocks","Toys",24.99,34,4.7,"BESTSELLER",20,"Colorful blocks for open-ended creative play."],
      ["Plush Adventure Bear","Toys",18.99,26,4.8,"SOFT & COZY",21,"A soft plush companion for playtime."],
      ["Beginner Science Kit","Toys",29.99,42,4.6,"LEARN & PLAY",20,"Hands-on activities for curious young minds."],
      ["Family Puzzle, 500 Pieces","Toys",13.99,19,4.5,"FAMILY PICK",19,"An illustrated puzzle to enjoy together."],
      ["Wireless Game Controller","Gaming",39.99,55,4.6,"GAMER PICK",22,"A comfortable controller for compatible setups."],
      ["RGB Gaming Mouse Pad","Gaming",21.99,30,4.4,"POPULAR",22,"A smooth desk surface with colorful lighting."],
      ["Gaming Headset with Microphone","Gaming",49.99,68,4.5,"SALE",0,"Clear chat audio and comfortable ear cushions."],
      ["Portable Console Carry Case","Gaming",17.99,25,4.6,"TRAVEL READY",5,"Protective storage for handheld gaming gear."],
      ["Adjustable Pet Walking Leash","Pets",14.99,20,4.5,"PET FAVORITE",23,"A sturdy adjustable leash for daily walks."],
      ["Cozy Washable Pet Bed","Pets",34.99,48,4.7,"COMFORT PICK",23,"A soft pet bed with a removable washable cover."],
      ["Interactive Cat Toy Set","Pets",12.49,17,4.4,"PLAYTIME",21,"Toys to keep indoor cats engaged."],
      ["Stainless Pet Food Bowls","Pets",19.99,27,4.6,"SET OF 2",17,"Easy-clean bowls for everyday feeding."],
      ["Resistance Band Workout Set","Sports",18.99,26,4.6,"FITNESS PICK",11,"Portable bands for strength and mobility."],
      ["Adjustable Jump Rope","Sports",11.99,16,4.4,"GREAT VALUE",11,"A lightweight rope for cardio workouts."],
      ["Everyday Running Cap","Fashion",16.99,23,4.5,"LIGHTWEIGHT",16,"A breathable cap for running and travel."],
      ["Essential Makeup Brush Set","Beauty",21.99,30,4.7,"BEAUTY PICK",10,"Soft brushes for an everyday makeup routine."],
      ["Daily Sunscreen SPF 50","Beauty",15.99,22,4.8,"TOP RATED",3,"A lightweight sunscreen for outdoor protection."],
      ["Reusable Makeup Remover Pads","Beauty",9.99,14,4.5,"ECO PICK",10,"Washable soft pads for skincare routines."],
      ["Foldable Storage Basket","Home",19.99,28,4.5,"HOME PICK",2,"A fabric basket for shelves and closets."],
      ["Cotton Cushion Cover Set","Home",24.99,35,4.6,"SET OF 2",7,"Refresh a room with a pair of cushion covers."],
      ["LED Reading Light","Home",13.49,19,4.7,"READER PICK",7,"An adjustable light for a desk or bedside."],
      ["Digital Kitchen Scale","Kitchen",15.99,22,4.6,"KITCHEN PICK",17,"A compact scale for everyday measurements."]
    ];
    const products=catalog.map((p,i)=>({id:i+1,name:p[0],category:p[1],price:p[2],oldPrice:p[3],rating:p[4],badge:p[5],image:photos[p[6]],description:p[7]}));
    const fallback="data:image/svg+xml;charset=UTF-8,"+encodeURIComponent('<svg xmlns="http://www.w3.org/2000/svg" width="600" height="500"><rect width="100%" height="100%" fill="#f3e8df"/><text x="50%" y="50%" dominant-baseline="middle" text-anchor="middle" font-family="sans-serif" font-size="38" fill="#f85606">Shopora</text></svg>');
    const money=n=>"$"+n.toFixed(2),validIds=new Set(products.map(p=>String(p.id)));
    const supabaseConfigured=SUPABASE_URL.startsWith("https://")&&!SUPABASE_URL.includes("YOUR_")&&SUPABASE_ANON_KEY.length>20&&!SUPABASE_ANON_KEY.includes("YOUR_");
    let supabaseClient=null,currentUser=null,authMode="signin",activeCategory="All",searchTerm="",sortOrder="featured",savedOnly=false,visibleLimit=PAGE_SIZE,toastTimer;
    const nav=document.getElementById("category-nav"),categoryCards=document.getElementById("category-cards"),grid=document.getElementById("products");
    const cartPanel=document.getElementById("cart-panel"),overlay=document.getElementById("overlay"),productDialog=document.getElementById("product-dialog"),checkoutDialog=document.getElementById("checkout-dialog"),authDialog=document.getElementById("auth-dialog"),toast=document.getElementById("toast");
    function readMap(key){try{const x=JSON.parse(localStorage.getItem(key)||"{}");if(!x||typeof x!=="object"||Array.isArray(x))return{};return Object.fromEntries(Object.entries(x).filter(([id,q])=>validIds.has(id)&&Number.isSafeInteger(q)&&q>0).map(([id,q])=>[id,Math.min(q,99)]))}catch(e){console.warn("Could not restore cart.",e);return{}}}
    function readList(key){try{const x=JSON.parse(localStorage.getItem(key)||"[]");return Array.isArray(x)?[...new Set(x.filter(id=>validIds.has(String(id))).map(String))]:[]}catch(e){console.warn("Could not restore saved items.",e);return[]}}
    let cart=readMap("shopora-cart"),wishlist=readList("shopora-wishlist");
    function store(key,value){try{localStorage.setItem(key,JSON.stringify(value))}catch(e){console.warn("Could not save browser state.",e);notify("Could not save changes in this browser.")}}
    function renderCategories(){nav.innerHTML=categories.map(c=>`<button type="button" class="${activeCategory===c.name?"active":""}" data-category="${c.name}">${c.name==="All"?"All products":c.name}</button>`).join("");categoryCards.innerHTML=categories.filter(c=>c.name!=="All").map(c=>`<button class="category-card" type="button" data-category="${c.name}"><span class="emoji">${c.emoji}</span><span>${c.name}</span></button>`).join("")}
    function filteredProducts(){let list=products.filter(p=>(activeCategory==="All"||p.category===activeCategory)&&`${p.name} ${p.category}`.toLowerCase().includes(searchTerm.toLowerCase())&&(!savedOnly||wishlist.includes(String(p.id))));if(sortOrder==="price-low")list=list.slice().sort((a,b)=>a.price-b.price);if(sortOrder==="price-high")list=list.slice().sort((a,b)=>b.price-a.price);if(sortOrder==="rating")list=list.slice().sort((a,b)=>b.rating-a.rating);return list}
    function renderProducts(){const all=filteredProducts(),shown=all.slice(0,visibleLimit);document.getElementById("result-count").textContent=savedOnly?`${all.length} saved items`:`Showing ${shown.length} of ${all.length} products`;document.getElementById("load-more").hidden=shown.length>=all.length||!all.length;
      if(!shown.length){grid.innerHTML=`<div class="empty">${savedOnly?"No saved items yet. Tap a heart to save a product.":"No products found. Try another search or category."}</div>`;return}
      grid.innerHTML=shown.map(p=>{const fav=wishlist.includes(String(p.id));return `<article class="product"><div class="product-image"><img src="${p.image}" alt="${p.name}" loading="lazy"><span class="tag">${p.badge}</span><button class="favorite" type="button" data-action="wishlist" data-id="${p.id}" aria-label="${fav?"Remove from":"Add to"} saved items" aria-pressed="${fav}">${fav?"♥":"♡"}</button></div>
        <div class="product-info"><h3 class="product-name">${p.name}</h3><div class="price-row"><span class="price">${money(p.price)}</span><span class="old-price">${money(p.oldPrice)}</span></div><div class="rating" aria-label="${p.rating} out of five stars">★★★★★ <span>${p.rating} · ${p.category}</span></div>
        <div class="product-buttons"><button class="add" type="button" data-action="add" data-id="${p.id}">＋ Add to cart</button><button class="detail" type="button" data-action="detail" data-id="${p.id}">Details</button></div></div></article>`}).join("")}
    function count(){return Object.values(cart).reduce((a,b)=>a+b,0)}function subtotal(){return products.reduce((n,p)=>n+p.price*(cart[p.id]||0),0)}function shipping(total){return !total||total>=FREE_SHIPPING_MINIMUM?0:SHIPPING_FEE}
    function renderCart(){document.getElementById("cart-count").textContent=count();document.getElementById("wishlist-count").textContent=wishlist.length;const lines=products.filter(p=>(cart[p.id]||0)>0),sum=subtotal(),fee=shipping(sum);
      if(!lines.length){document.getElementById("cart-items").innerHTML='<div class="cart-empty">Your cart is empty.<br><br>Find something you love!</div>';document.getElementById("cart-bottom").innerHTML="";return}
      document.getElementById("cart-items").innerHTML=lines.map(p=>`<div class="cart-item"><img src="${p.image}" alt=""><div><p class="cart-item-name">${p.name}</p><span class="cart-item-price">${money(p.price)}</span><div class="quantity"><button aria-label="Decrease ${p.name}" data-action="qty" data-id="${p.id}" data-change="-1">−</button><span>${cart[p.id]}</span><button aria-label="Increase ${p.name}" data-action="qty" data-id="${p.id}" data-change="1">+</button><button class="remove" data-action="remove" data-id="${p.id}">Remove</button></div></div><strong>${money(p.price*cart[p.id])}</strong></div>`).join("");
      document.getElementById("cart-bottom").innerHTML=`<p class="ship-note">${fee?"Add "+money(FREE_SHIPPING_MINIMUM-sum)+" more for free delivery.":"Free delivery."}</p><div class="subtotal"><span>Subtotal</span><span>${money(sum)}</span></div><div class="shipping-line"><span>Delivery</span><span>${fee?money(fee):"Free"}</span></div><div class="total-line"><span>Estimated total</span><span>${money(sum+fee)}</span></div><button class="primary" id="checkout-button">Continue to checkout</button>`}
    function addCart(id){if(!validIds.has(String(id)))return;cart[id]=Math.min(99,(cart[id]||0)+1);store("shopora-cart",cart);renderCart();notify("Added to your cart")}
    function qty(id,delta){const n=(cart[id]||0)+delta;if(n<=0)delete cart[id];else cart[id]=Math.min(n,99);store("shopora-cart",cart);renderCart()}
    function toggleSaved(id){const key=String(id);wishlist=wishlist.includes(key)?wishlist.filter(x=>x!==key):[...wishlist,key];store("shopora-wishlist",wishlist);renderProducts();renderCart();notify(wishlist.includes(key)?"Saved for later":"Removed from saved items")}
    function openDetail(id){const p=products.find(x=>x.id===Number(id));if(!p)return;const fav=wishlist.includes(String(id));document.getElementById("product-detail").innerHTML=`<div class="dialog-header"><h2 id="detail-title">Product details</h2><button class="icon-button" data-close-dialog="product-dialog" aria-label="Close details">×</button></div><div class="modal-grid"><img src="${p.image}" alt="${p.name}"><div><span class="tag">${p.badge}</span><h3>${p.name}</h3><div class="price-row"><span class="price">${money(p.price)}</span><span class="old-price">${money(p.oldPrice)}</span></div><div class="rating">★★★★★ <span>${p.rating} out of 5</span></div><p>${p.description}</p><p>Sample listing. Replace with accurate details before launch.</p><button class="primary" data-action="add" data-id="${p.id}">Add to cart</button><button class="add" style="width:100%;margin-top:8px" data-action="wishlist" data-id="${p.id}">${fav?"♥ Saved":"♡ Save for later"}</button></div></div>`;productDialog.showModal();lockBody()}
    function lockBody(){document.body.classList.toggle("locked",cartPanel.classList.contains("open")||productDialog.open||checkoutDialog.open||authDialog.open)}
    function cartOpen(open){cartPanel.classList.toggle("open",open);overlay.classList.toggle("open",open);cartPanel.setAttribute("aria-hidden",String(!open));lockBody()}
    function notify(s){toast.textContent=s;toast.classList.add("show");clearTimeout(toastTimer);toastTimer=setTimeout(()=>toast.classList.remove("show"),2400)}
    function openCheckout(){if(!count()){notify("Add a product to your cart first.");return}const sum=subtotal(),fee=shipping(sum);document.getElementById("checkout-summary").innerHTML=`<div class="subtotal"><span>Subtotal</span><span>${money(sum)}</span></div><div class="shipping-line"><span>Delivery</span><span>${fee?money(fee):"Free"}</span></div><div class="total-line"><span>Estimated total</span><span>${money(sum+fee)}</span></div>`;document.getElementById("checkout-form").reset();document.getElementById("checkout-form").hidden=false;document.getElementById("order-success").hidden=true;cartOpen(false);checkoutDialog.showModal();lockBody()}

    function redirectUrl(){return location.protocol==="http:"||location.protocol==="https:"?location.origin+location.pathname:undefined}
    function authReady(){return Boolean(supabaseConfigured&&supabaseClient&&redirectUrl())}
    function authNotice(message,type){const n=document.getElementById("auth-notice");n.textContent=message;n.className="notice"+(type?" "+type:"");n.hidden=!message}
    function authModeSet(mode){authMode=mode;const up=mode==="update",reset=mode==="reset",signup=mode==="signup";
      document.getElementById("auth-title").textContent=up?"Set a new password":reset?"Reset password":signup?"Create your account":"Sign in";
      document.getElementById("auth-description").textContent=up?"Choose a new password.":reset?"Enter your email and we’ll send a reset link.":signup?"Create an account with your email and password.":"Sign in to Shopora.";
      document.getElementById("auth-tabs").hidden=reset||up;document.getElementById("auth-secondary").hidden=up;
      document.getElementById("auth-reset-link").hidden=signup||reset;document.getElementById("auth-signup-link").hidden=signup||reset;document.getElementById("auth-signin-link").hidden=!signup;document.getElementById("auth-back-link").hidden=!reset;
      document.getElementById("auth-email-field").hidden=up;document.getElementById("auth-password-field").hidden=reset;document.getElementById("auth-confirm-field").hidden=!(signup||up);
      const email=document.getElementById("auth-email"),pw=document.getElementById("auth-password"),confirm=document.getElementById("auth-confirm");email.required=!up;pw.required=!reset;pw.minLength=signup||up?8:0;pw.autocomplete=signup||up?"new-password":"current-password";confirm.required=signup||up;
      document.getElementById("auth-submit").textContent=up?"Update password":reset?"Send reset link":signup?"Create account":"Sign in";document.querySelectorAll("[data-auth-mode]").forEach(b=>b.classList.toggle("active",b.dataset.authMode===mode));authNotice("","")}
    function authState(){const signed=Boolean(currentUser);document.getElementById("auth-account").hidden=!signed;document.getElementById("auth-forms").hidden=signed;document.getElementById("signed-in-message").textContent=signed?`Signed in as ${currentUser.email||"your account"}.`:"";document.getElementById("account-label").textContent=signed?(currentUser.email||"Account"):"Sign in"}
    function showAuth(){if(!currentUser)authModeSet("signin");authState();const setup=document.getElementById("auth-setup-notice");setup.hidden=false;
      if(!supabaseConfigured)setup.textContent="Supabase is not set up. Add a real project URL and public key in the script configuration.";
      else if(!redirectUrl())setup.textContent="Run the site from localhost or HTTPS. Authentication will not work from file://.";
      else setup.hidden=true;
      if(supabaseConfigured&&!supabaseClient)authNotice("Supabase could not initialize. Check configuration and network.","error");
      document.getElementById("auth-submit").disabled=!authReady();if(!authDialog.open)authDialog.showModal();lockBody()}
    async function submitAuth(event){event.preventDefault();if(!authReady()){authNotice("Configure Supabase and use localhost or HTTPS before signing in.","error");return}
      const email=document.getElementById("auth-email").value.trim(),password=document.getElementById("auth-password").value,confirm=document.getElementById("auth-confirm").value,button=document.getElementById("auth-submit");
      if((authMode==="signup"||authMode==="update")&&password!==confirm){authNotice("The passwords do not match.","error");return}button.disabled=true;authNotice("","");
      try{let result;const redirect=redirectUrl();
        if(authMode==="signin"){result=await supabaseClient.auth.signInWithPassword({email,password});if(result.error)throw result.error;currentUser=result.data.user;authState();authDialog.close();notify("Signed in.")}
        else if(authMode==="signup"){result=await supabaseClient.auth.signUp({email,password,options:{emailRedirectTo:redirect}});if(result.error)throw result.error;if(result.data.session){currentUser=result.data.user;authState();authDialog.close();notify("Account created.")}else authNotice("Account created. Check your email to confirm, then sign in.","success")}
        else if(authMode==="reset"){result=await supabaseClient.auth.resetPasswordForEmail(email,{redirectTo:redirect});if(result.error)throw result.error;authNotice("If the account exists, a reset link has been sent.","success")}
        else if(authMode==="update"){result=await supabaseClient.auth.updateUser({password});if(result.error)throw result.error;authDialog.close();notify("Password updated.")}
      }catch(error){console.error("Authentication request failed.",error);authNotice(error.message||"Authentication failed.","error")}finally{button.disabled=!authReady()}}
    async function initAuth(){if(!supabaseConfigured||!redirectUrl()||!window.supabase?.createClient)return;try{supabaseClient=window.supabase.createClient(SUPABASE_URL,SUPABASE_ANON_KEY,{auth:{persistSession:true,autoRefreshToken:true,detectSessionInUrl:true}});
      supabaseClient.auth.onAuthStateChange((event,session)=>{currentUser=session?.user||null;authState();if(event==="PASSWORD_RECOVERY"){authModeSet("update");authDialog.showModal();lockBody()}});
      const {data,error}=await supabaseClient.auth.getSession();if(error)throw error;currentUser=data.session?.user||null;authState()
    }catch(error){console.error("Supabase initialization failed.",error)}}

    document.addEventListener("click",event=>{
      const c=event.target.closest("[data-category]");if(c){activeCategory=c.dataset.category;savedOnly=false;visibleLimit=PAGE_SIZE;renderCategories();renderProducts();document.getElementById("products-heading").scrollIntoView({behavior:"smooth"});return}
      const mode=event.target.closest("[data-auth-mode]");if(mode){authModeSet(mode.dataset.authMode);return}
      const close=event.target.closest("[data-close-dialog]");if(close){document.getElementById(close.dataset.closeDialog).close();return}
      const a=event.target.closest("[data-action]");if(a){const id=a.dataset.id;switch(a.dataset.action){case"add":addCart(Number(id));if(productDialog.open)productDialog.close();break;case"wishlist":toggleSaved(id);break;case"detail":openDetail(id);break;case"qty":qty(Number(id),Number(a.dataset.change));break;case"remove":delete cart[id];store("shopora-cart",cart);renderCart();break}return}
      if(event.target.closest("#checkout-button"))openCheckout()
    });
    document.getElementById("search-form").addEventListener("submit",e=>e.preventDefault());
    document.getElementById("search-input").addEventListener("input",e=>{searchTerm=e.target.value.trim();activeCategory="All";savedOnly=false;visibleLimit=PAGE_SIZE;renderCategories();renderProducts()});
    document.getElementById("sort-select").addEventListener("change",e=>{sortOrder=e.target.value;visibleLimit=PAGE_SIZE;renderProducts()});
    document.getElementById("load-more").addEventListener("click",()=>{visibleLimit+=PAGE_SIZE;renderProducts()});
    document.getElementById("cart-open").addEventListener("click",()=>cartOpen(true));document.getElementById("cart-close").addEventListener("click",()=>cartOpen(false));overlay.addEventListener("click",()=>cartOpen(false));
    document.getElementById("wishlist-open").addEventListener("click",()=>{savedOnly=true;activeCategory="All";searchTerm="";visibleLimit=PAGE_SIZE;document.getElementById("search-input").value="";renderCategories();renderProducts();document.getElementById("products-heading").scrollIntoView({behavior:"smooth"})});
    document.getElementById("account-button").addEventListener("click",showAuth);document.getElementById("auth-form").addEventListener("submit",submitAuth);
    document.getElementById("sign-out-button").addEventListener("click",async()=>{if(!supabaseClient)return;try{const {error}=await supabaseClient.auth.signOut();if(error)throw error;currentUser=null;authState();authDialog.close();notify("Signed out.")}catch(error){document.getElementById("signed-in-message").textContent=error.message||"Could not sign out."}});
    document.getElementById("shop-now").addEventListener("click",()=>document.getElementById("products-heading").scrollIntoView({behavior:"smooth"}));
    document.getElementById("checkout-form").addEventListener("submit",e=>{e.preventDefault();const name=document.getElementById("customer-name").value.trim();document.getElementById("order-message").textContent=`Thanks, ${name}. This was only a demo; no order or payment was processed.`;document.getElementById("checkout-form").hidden=true;document.getElementById("order-success").hidden=false});
    [productDialog,checkoutDialog,authDialog].forEach(d=>d.addEventListener("close",lockBody));
    document.addEventListener("error",e=>{const img=e.target;if(img instanceof HTMLImageElement&&!img.dataset.fallback){img.dataset.fallback="true";img.src=fallback}},true);
    document.addEventListener("keydown",e=>{if(e.key==="Escape"&&cartPanel.classList.contains("open"))cartOpen(false)});
    document.getElementById("year").textContent=new Date().getFullYear();renderCategories();renderProducts();renderCart();authState();initAuth();
  </script>
</body>
</html>
