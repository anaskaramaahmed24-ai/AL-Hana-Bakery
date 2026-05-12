<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AL-Hana Bakery | مخبز الهناء</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700;800&family=Playfair+Display:wght@400;700&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --primary: #C8882A;
      --primary-dark: #A06A18;
      --bg: #FAF7F2;
      --fg: #1C1510;
      --muted: #7A6A57;
      --accent-bg: #F3EDE2;
      --border: #E5DAC8;
      --white: #FFFFFF;
      --whatsapp: #25D366;
    }

    html { scroll-behavior: smooth; }

    body {
      font-family: 'Tajawal', sans-serif;
      background-color: var(--bg);
      color: var(--fg);
      overflow-x: hidden;
    }

    .serif { font-family: 'Playfair Display', serif; }
    .container { max-width: 1200px; margin: 0 auto; padding: 0 1.5rem; }

    /* ===== HEADER ===== */
    header {
      position: fixed; top: 0; left: 0; right: 0; z-index: 100;
      background: rgba(250,247,242,0.85);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border);
      transition: all 0.3s;
    }
    .header-inner {
      display: flex; align-items: center; justify-content: space-between;
      height: 72px; max-width: 1200px; margin: 0 auto; padding: 0 1.5rem;
    }
    .logo { font-family: 'Playfair Display', serif; font-size: 1.6rem; font-weight: 700; color: var(--primary); text-decoration: none; }
    nav { display: flex; gap: 2rem; }
    nav a { text-decoration: none; color: var(--fg); font-size: 0.9rem; font-weight: 500; transition: color 0.2s; }
    nav a:hover { color: var(--primary); }
    .btn {
      display: inline-flex; align-items: center; justify-content: center;
      padding: 0.6rem 1.4rem; border-radius: 999px; font-family: 'Tajawal', sans-serif;
      font-size: 0.95rem; font-weight: 700; cursor: pointer; border: none;
      text-decoration: none; transition: all 0.2s;
    }
    .btn-primary { background: var(--primary); color: var(--white); }
    .btn-primary:hover { background: var(--primary-dark); transform: translateY(-1px); }
    .btn-outline { background: transparent; color: var(--white); border: 1.5px solid rgba(255,255,255,0.4); backdrop-filter: blur(4px); }
    .btn-outline:hover { background: rgba(255,255,255,0.1); }
    .btn-outline-dark { background: transparent; color: var(--primary); border: 1.5px solid var(--primary); }
    .btn-outline-dark:hover { background: var(--primary); color: var(--white); }

    @media (max-width: 768px) {
      nav { display: none; }
      .header-btn { display: none; }
    }

    /* ===== HERO ===== */
    #hero {
      position: relative; height: 100vh; min-height: 600px;
      display: flex; align-items: center; padding-top: 72px;
      overflow: hidden;
    }
    .hero-bg {
      position: absolute; inset: 0; z-index: 0;
      background: linear-gradient(135deg, #1a0f00 0%, #3d2000 50%, #5a3200 100%);
    }
    .hero-bg::after {
      content: '';
      position: absolute; inset: 0;
      background: url('https://images.unsplash.com/photo-1509440159596-0249088772ff?w=1600&q=80') center/cover no-repeat;
      opacity: 0.45;
      mix-blend-mode: multiply;
    }
    .hero-overlay {
      position: absolute; inset: 0; z-index: 1;
      background: linear-gradient(to left, transparent 30%, rgba(15,8,0,0.75) 100%);
    }
    .hero-content { position: relative; z-index: 2; max-width: 680px; color: var(--white); }
    .hero-tag {
      display: inline-block; font-size: 0.8rem; font-weight: 700;
      letter-spacing: 0.15em; text-transform: uppercase; color: var(--primary);
      margin-bottom: 1.2rem;
    }
    .hero-title {
      font-family: 'Playfair Display', serif; font-size: clamp(2.8rem, 6vw, 5rem);
      font-weight: 700; line-height: 1.15; margin-bottom: 1.2rem;
      text-shadow: 0 2px 20px rgba(0,0,0,0.5);
    }
    .hero-subtitle {
      font-size: 1.1rem; font-weight: 300; line-height: 1.8;
      color: rgba(255,255,255,0.85); margin-bottom: 2.5rem; max-width: 520px;
    }
    .hero-btns { display: flex; gap: 1rem; flex-wrap: wrap; }
    .btn-lg { padding: 0.9rem 2rem; font-size: 1.05rem; border-radius: 999px; }

    /* ===== SECTION COMMONS ===== */
    section { padding: 5rem 0; }
    .section-tag { font-size: 0.75rem; font-weight: 700; letter-spacing: 0.15em; text-transform: uppercase; color: var(--primary); margin-bottom: 0.75rem; }
    .section-title { font-family: 'Playfair Display', serif; font-size: clamp(2rem, 4vw, 3rem); font-weight: 700; line-height: 1.2; margin-bottom: 1rem; }
    .section-sub { color: var(--muted); font-size: 1.05rem; line-height: 1.8; }
    .divider { width: 48px; height: 3px; background: var(--primary); border-radius: 2px; margin-top: 1.2rem; }

    /* ===== ABOUT ===== */
    #about { background: var(--white); }
    .about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 4rem; align-items: center; }
    .about-img { border-radius: 2rem; overflow: hidden; aspect-ratio: 4/5; box-shadow: 0 20px 60px rgba(0,0,0,0.12); }
    .about-img img { width: 100%; height: 100%; object-fit: cover; }
    .stats { display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; border-top: 1px solid var(--border); padding-top: 2rem; margin-top: 2rem; }
    .stat-num { font-family: 'Playfair Display', serif; font-size: 2.5rem; font-weight: 700; color: var(--primary); }
    .stat-label { font-size: 0.75rem; font-weight: 700; text-transform: uppercase; letter-spacing: 0.1em; color: var(--muted); margin-top: 0.25rem; }
    @media (max-width: 768px) { .about-grid { grid-template-columns: 1fr; } }

    /* ===== PRODUCTS ===== */
    #products { background: var(--accent-bg); }
    .products-header { text-align: center; max-width: 600px; margin: 0 auto 3.5rem; }
    .products-header .divider { margin: 1.2rem auto 0; }
    .products-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 2rem; }
    .product-card { background: var(--white); border-radius: 1.5rem; overflow: hidden; box-shadow: 0 4px 20px rgba(0,0,0,0.06); transition: transform 0.3s, box-shadow 0.3s; cursor: pointer; }
    .product-card:hover { transform: translateY(-6px); box-shadow: 0 12px 40px rgba(0,0,0,0.12); }
    .product-img { aspect-ratio: 1; overflow: hidden; }
    .product-img img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.5s; }
    .product-card:hover .product-img img { transform: scale(1.08); }
    .product-info { padding: 1.2rem 1.4rem 1.5rem; }
    .product-title { font-family: 'Playfair Display', serif; font-size: 1.15rem; font-weight: 700; margin-bottom: 0.4rem; }
    .product-desc { color: var(--muted); font-size: 0.85rem; line-height: 1.6; margin-bottom: 0.75rem; }
    .product-price { color: var(--primary); font-weight: 800; font-size: 1.05rem; }
    .product-btn { display: block; width: 100%; padding: 0.6rem; margin-top: 0.75rem; background: var(--primary); color: var(--white); border: none; border-radius: 0.75rem; font-family: 'Tajawal', sans-serif; font-size: 0.9rem; font-weight: 700; cursor: pointer; transition: background 0.2s; }
    .product-btn:hover { background: var(--primary-dark); }

    /* ===== MENU ===== */
    #menu { background: var(--white); border-top: 1px solid var(--border); border-bottom: 1px solid var(--border); }
    .menu-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 4rem; }
    .menu-item { display: flex; justify-content: space-between; align-items: baseline; border-bottom: 1px solid var(--border); padding-bottom: 1.25rem; margin-bottom: 1.25rem; }
    .menu-item:last-child { border-bottom: none; }
    .menu-item-name { font-weight: 700; margin-bottom: 0.2rem; }
    .menu-item-en { color: var(--muted); font-size: 0.8rem; }
    .menu-item-price { color: var(--primary); font-family: 'Playfair Display', serif; font-weight: 700; font-size: 1.1rem; white-space: nowrap; margin-right: 1rem; }
    @media (max-width: 768px) { .menu-grid { grid-template-columns: 1fr; gap: 2rem; } }

    /* ===== TESTIMONIAL ===== */
    #testimonial { background: var(--accent-bg); text-align: center; }
    .quote-icon { color: rgba(200,136,42,0.3); margin: 0 auto 1.5rem; display: block; }
    .quote-text { font-family: 'Playfair Display', serif; font-size: clamp(1.3rem, 3vw, 2.2rem); line-height: 1.6; max-width: 800px; margin: 0 auto 1.5rem; color: var(--fg); }
    .quote-author { color: var(--muted); font-weight: 700; letter-spacing: 0.05em; }

    /* ===== CONTACT ===== */
    #contact { background: var(--bg); }
    .contact-box { background: var(--accent-bg); border-radius: 3rem; padding: 4rem; }
    .contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 4rem; }
    .contact-info-item { display: flex; align-items: center; gap: 1rem; margin-bottom: 1.5rem; cursor: pointer; }
    .contact-icon { width: 48px; height: 48px; border-radius: 50%; background: var(--white); display: flex; align-items: center; justify-content: center; color: var(--primary); box-shadow: 0 2px 8px rgba(0,0,0,0.08); flex-shrink: 0; }
    .contact-label { font-weight: 700; margin-bottom: 0.15rem; }
    .contact-value { color: var(--muted); font-size: 0.95rem; }
    .social-links { display: flex; gap: 0.75rem; margin-top: 1.5rem; }
    .social-link { width: 40px; height: 40px; border-radius: 50%; background: var(--primary); color: var(--white); display: flex; align-items: center; justify-content: center; text-decoration: none; transition: background 0.2s; }
    .social-link:hover { background: var(--primary-dark); }
    .form-box { background: var(--white); border-radius: 1.5rem; padding: 2rem; box-shadow: 0 8px 30px rgba(0,0,0,0.08); }
    .form-group { margin-bottom: 1.2rem; }
    label { display: block; font-size: 0.88rem; font-weight: 700; margin-bottom: 0.5rem; }
    input, textarea {
      width: 100%; padding: 0.75rem 1rem; border-radius: 0.75rem;
      border: 1.5px solid var(--border); background: var(--accent-bg);
      font-family: 'Tajawal', sans-serif; font-size: 0.95rem; color: var(--fg);
      outline: none; transition: border-color 0.2s;
    }
    input:focus, textarea:focus { border-color: var(--primary); }
    textarea { min-height: 110px; resize: none; }
    .form-submit { width: 100%; padding: 0.85rem; border-radius: 0.75rem; background: var(--primary); color: var(--white); font-family: 'Tajawal', sans-serif; font-size: 1rem; font-weight: 700; border: none; cursor: pointer; transition: background 0.2s; }
    .form-submit:hover { background: var(--primary-dark); }
    .success-msg { text-align: center; padding: 3rem 1rem; color: var(--primary); }
    .success-icon { width: 64px; height: 64px; border-radius: 50%; background: rgba(200,136,42,0.1); display: flex; align-items: center; justify-content: center; margin: 0 auto 1rem; }
    @media (max-width: 768px) {
      .contact-grid { grid-template-columns: 1fr; }
      .contact-box { padding: 2rem 1.25rem; border-radius: 1.5rem; }
    }

    /* ===== FOOTER ===== */
    footer { background: var(--fg); color: rgba(255,255,255,0.6); padding: 3rem 0; border-top: 4px solid var(--primary); }
    .footer-inner { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 1.5rem; }
    .footer-logo { font-family: 'Playfair Display', serif; font-size: 1.4rem; font-weight: 700; color: var(--primary); }
    .footer-links { display: flex; gap: 1.5rem; }
    .footer-links a { color: rgba(255,255,255,0.5); text-decoration: none; font-size: 0.85rem; transition: color 0.2s; }
    .footer-links a:hover { color: var(--primary); }
    .footer-copy { font-size: 0.82rem; }

    /* ===== FLOATING WHATSAPP ===== */
    .wa-float {
      position: fixed; bottom: 1.5rem; left: 1.5rem; z-index: 999;
      display: flex; align-items: center; gap: 0.75rem;
      background: var(--whatsapp); color: var(--white);
      padding: 0.9rem 1.4rem; border-radius: 999px;
      text-decoration: none; font-weight: 700; font-size: 0.95rem;
      box-shadow: 0 6px 30px rgba(37,211,102,0.4);
      transition: transform 0.2s;
      animation: float-in 0.5s 1s both;
    }
    .wa-float:hover { transform: scale(1.06); }
    .wa-pulse {
      position: absolute; inset: 0; border-radius: 999px;
      background: rgba(37,211,102,0.35);
      animation: pulse 2s infinite;
    }
    @keyframes float-in { from { opacity:0; transform: scale(0.5); } to { opacity:1; transform: scale(1); } }
    @keyframes pulse { 0%,100% { transform: scale(1); opacity:0.6; } 50% { transform: scale(1.15); opacity:0; } }

    /* ===== FADE IN ANIMATION ===== */
    .fade-in { opacity: 0; transform: translateY(24px); transition: opacity 0.7s ease, transform 0.7s ease; }
    .fade-in.visible { opacity: 1; transform: none; }
    .fade-in-delay-1 { transition-delay: 0.1s; }
    .fade-in-delay-2 { transition-delay: 0.2s; }
    .fade-in-delay-3 { transition-delay: 0.3s; }
  </style>
</head>
<body>

  <!-- HEADER -->
  <header>
    <div class="header-inner">
      <a href="#" class="logo">AL-Hana Bakery</a>
      <nav>
        <a href="#about">قصتنا</a>
        <a href="#products">المخبوزات</a>
        <a href="#menu">القائمة</a>
        <a href="#contact">تواصل معنا</a>
      </nav>
      <a href="https://wa.me/201028532155?text=%D9%85%D8%B1%D8%AD%D8%A8%D8%A7%D8%8C%20%D8%A3%D8%B1%D9%8A%D8%AF%20%D8%A7%D9%84%D8%B7%D9%84%D8%A8%20%D9%85%D9%86%20%D9%85%D8%AE%D8%A8%D8%B2%20AL-Hana%20Bakery" target="_blank" class="btn btn-primary header-btn">اطلب الآن</a>
    </div>
  </header>

  <!-- HERO -->
  <section id="hero">
    <div class="hero-bg"></div>
    <div class="hero-overlay"></div>
    <div class="container">
      <div class="hero-content">
        <span class="hero-tag">Artisan Bakery &bull; مخبز حرفي</span>
        <h1 class="hero-title">فن الخبز الأصيل،<br/>بلمسة ذهبية.</h1>
        <p class="hero-subtitle">نخبز يومياً بشغف لنقدم لك مزيجاً فريداً من المخبوزات الباريسية الكلاسيكية والنكهات الشرقية الدافئة. عبق الهيل، زبدة غنية، وخبز يخرج تواً من الفرن.</p>
        <div class="hero-btns">
          <a href="#products" class="btn btn-primary btn-lg">استكشف مخبوزاتنا</a>
          <a href="https://wa.me/201028532155?text=%D9%85%D8%B1%D8%AD%D8%A8%D8%A7%D8%8C%20%D8%A3%D8%B1%D9%8A%D8%AF%20%D8%A7%D9%84%D8%B7%D9%84%D8%A8" target="_blank" class="btn btn-outline btn-lg">اطلب عبر واتساب</a>
        </div>
      </div>
    </div>
  </section>

  <!-- ABOUT -->
  <section id="about">
    <div class="container">
      <div class="about-grid">
        <div class="about-img fade-in">
          <img src="https://images.unsplash.com/photo-1557925923-33b27f3bdbc8?w=800&q=80" alt="داخل المخبز" />
        </div>
        <div class="fade-in fade-in-delay-1">
          <p class="section-tag">قصتنا</p>
          <h2 class="section-title">مخبوزة بحب،<br/>في كل صباح.</h2>
          <div class="divider"></div>
          <p class="section-sub" style="margin-top:1.5rem">في "AL-Hana Bakery"، نؤمن أن الخبز الجيد هو فن يتطلب صبراً ومكونات ممتازة. بدأنا رحلتنا من شغف بسيط: تقديم تجربة تذوق تجمع بين إتقان المعجنات الفرنسية ودفء الضيافة العربية.</p>
          <p class="section-sub" style="margin-top:1rem">خميرتنا الطبيعية (Sourdough) تتخمر ببطء لتعطي النكهة العميقة والقشرة المقرمشة. كل كرواسون يُطوى يدوياً، وكل كعكة تُزين بعناية.</p>
          <div class="stats">
            <div>
              <div class="stat-num">+٢٠</div>
              <div class="stat-label">نوع من المخبوزات</div>
            </div>
            <div>
              <div class="stat-num">طبيعي</div>
              <div class="stat-label">مكونات عضوية</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- PRODUCTS -->
  <section id="products">
    <div class="container">
      <div class="products-header fade-in">
        <p class="section-tag">إبداعاتنا</p>
        <h2 class="section-title">أشهر مخبوزاتنا</h2>
        <p class="section-sub">من الفرن إلى مائدتك، نخبز يومياً تشكيلة متنوعة ترضي جميع الأذواق.</p>
        <div class="divider"></div>
      </div>
      <div class="products-grid">
        <div class="product-card fade-in">
          <div class="product-img"><img src="https://images.unsplash.com/photo-1555507036-ab1f4038808a?w=500&q=80" alt="كرواسون فرنسي" /></div>
          <div class="product-info">
            <div class="product-title">كرواسون فرنسي</div>
            <div class="product-desc">طبقات هشة من الزبدة النقية والمذاق الغني.</div>
            <div class="product-price">١٥ جنيه</div>
            <button class="product-btn" onclick="orderItem('كرواسون فرنسي','١٥ جنيه')">اطلب الآن</button>
          </div>
        </div>
        <div class="product-card fade-in fade-in-delay-1">
          <div class="product-img"><img src="https://images.unsplash.com/photo-1509440159596-0249088772ff?w=500&q=80" alt="خبز الساور دو" /></div>
          <div class="product-info">
            <div class="product-title">خبز الساور دو</div>
            <div class="product-desc">مخبوز ببطء لطبقة مقرمشة ونكهة عميقة.</div>
            <div class="product-price">٢٥ جنيه</div>
            <button class="product-btn" onclick="orderItem('خبز الساور دو','٢٥ جنيه')">اطلب الآن</button>
          </div>
        </div>
        <div class="product-card fade-in fade-in-delay-2">
          <div class="product-img"><img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587?w=500&q=80" alt="كعكة الفستق" /></div>
          <div class="product-info">
            <div class="product-title">كعكة الفستق والورد</div>
            <div class="product-desc">مزيج فاخر من النكهات الشرقية الأصيلة.</div>
            <div class="product-price">١٨٠ جنيه</div>
            <button class="product-btn" onclick="orderItem('كعكة الفستق والورد','١٨٠ جنيه')">اطلب الآن</button>
          </div>
        </div>
        <div class="product-card fade-in fade-in-delay-3">
          <div class="product-img"><img src="https://images.unsplash.com/photo-1519915028121-7d3463d20b13?w=500&q=80" alt="بقلاوة ذهبية" /></div>
          <div class="product-info">
            <div class="product-title">بقلاوة ذهبية</div>
            <div class="product-desc">رقائق ذهبية محشوة بأجود أنواع المكسرات.</div>
            <div class="product-price">٤٥ جنيه</div>
            <button class="product-btn" onclick="orderItem('بقلاوة ذهبية','٤٥ جنيه')">اطلب الآن</button>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- MENU -->
  <section id="menu">
    <div class="container">
      <div class="fade-in" style="text-align:center;max-width:600px;margin:0 auto 3rem">
        <p class="section-tag">القائمة الكاملة</p>
        <h2 class="section-title">اختر من تشكيلتنا</h2>
        <div class="divider" style="margin:1rem auto 0"></div>
      </div>
      <div class="menu-grid">
        <div class="fade-in">
          <h3 class="section-title" style="font-size:1.8rem;margin-bottom:2rem">المخبوزات الصباحية</h3>
          <div class="menu-item">
            <div><div class="menu-item-name">بان أو شوكولا</div><div class="menu-item-en">Pain au Chocolat</div></div>
            <div class="menu-item-price">١٨ جنيه</div>
          </div>
          <div class="menu-item">
            <div><div class="menu-item-name">دانيش التوت</div><div class="menu-item-en">Berry Danish</div></div>
            <div class="menu-item-price">٢٢ جنيه</div>
          </div>
          <div class="menu-item">
            <div><div class="menu-item-name">كرواسون اللوز</div><div class="menu-item-en">Almond Croissant</div></div>
            <div class="menu-item-price">٢٠ جنيه</div>
          </div>
          <div class="menu-item">
            <div><div class="menu-item-name">بريوش بالقرفة</div><div class="menu-item-en">Cinnamon Brioche</div></div>
            <div class="menu-item-price">١٦ جنيه</div>
          </div>
        </div>
        <div class="fade-in fade-in-delay-1">
          <h3 class="section-title" style="font-size:1.8rem;margin-bottom:2rem">حلويات ومناسبات</h3>
          <div class="menu-item">
            <div><div class="menu-item-name">تارت الليمون</div><div class="menu-item-en">Lemon Tart</div></div>
            <div class="menu-item-price">٢٨ جنيه</div>
          </div>
          <div class="menu-item">
            <div><div class="menu-item-name">ميل فوي الفانيليا</div><div class="menu-item-en">Vanilla Mille-feuille</div></div>
            <div class="menu-item-price">٣٢ جنيه</div>
          </div>
          <div class="menu-item">
            <div><div class="menu-item-name">كيكة التمر والهيل</div><div class="menu-item-en">Date &amp; Cardamom Cake</div></div>
            <div class="menu-item-price">١٦٠ جنيه</div>
          </div>
          <div class="menu-item">
            <div><div class="menu-item-name">إكلير الكراميل</div><div class="menu-item-en">Caramel Éclair</div></div>
            <div class="menu-item-price">٢٤ جنيه</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- TESTIMONIAL -->
  <section id="testimonial">
    <div class="container">
      <div class="fade-in">
        <svg class="quote-icon" width="56" height="56" fill="currentColor" viewBox="0 0 32 32">
          <path d="M9.352 4C4.456 7.456 1 13.12 1 19.36c0 5.088 3.072 8.064 6.624 8.064 3.36 0 5.856-2.688 5.856-5.856 0-3.168-2.208-5.472-5.088-5.472-.576 0-1.344.096-1.536.192.48-3.264 3.552-7.104 6.624-9.024L9.352 4zm16.512 0c-4.8 3.456-8.256 9.12-8.256 15.36 0 5.088 3.072 8.064 6.624 8.064 3.264 0 5.856-2.688 5.856-5.856 0-3.168-2.304-5.472-5.184-5.472-.576 0-1.248.096-1.44.192.48-3.264 3.456-7.104 6.528-9.024L25.864 4z"/>
        </svg>
        <p class="quote-text">"أفضل ساور دو تذوقته خارج باريس. المخبز له رائحة تأخذك إلى عالم آخر، والتفاصيل في كل قطعة تظهر مدى حبهم لما يصنعون."</p>
        <p class="quote-author">انس كرامة</p>
      </div>
    </div>
  </section>

  <!-- CONTACT -->
  <section id="contact">
    <div class="container">
      <div class="contact-box">
        <div class="contact-grid">
          <div class="fade-in">
            <p class="section-tag">تواصل معنا</p>
            <h2 class="section-title">نحن بانتظارك</h2>
            <p class="section-sub" style="margin-bottom:2rem">تواصل معنا للطلبات الخاصة أو استفسر عن توفر منتجاتك المفضلة.</p>
            <div class="contact-info-item">
              <div class="contact-icon">
                <svg width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>
              </div>
              <div><div class="contact-label">الموقع</div><div class="contact-value">مصر - الزقازيق - الزرقية</div></div>
            </div>
            <div class="contact-info-item">
              <div class="contact-icon">
                <svg width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
              </div>
              <div><div class="contact-label">ساعات العمل</div><div class="contact-value">يومياً: ٧ صباحاً - ١١ مساءً</div></div>
            </div>
            <a href="https://wa.me/201028532155" target="_blank" class="contact-info-item" style="text-decoration:none;color:inherit">
              <div class="contact-icon">
                <svg width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07A19.5 19.5 0 0 1 4.69 12a19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 3.6 1h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 8.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
              </div>
              <div><div class="contact-label">واتساب</div><div class="contact-value" dir="ltr" style="text-align:right">+20 102 853 2155</div></div>
            </a>
            <div class="social-links">
              <a href="#" class="social-link" aria-label="Instagram">
                <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/></svg>
              </a>
              <a href="#" class="social-link" aria-label="Facebook">
                <svg width="18" height="18" fill="currentColor" viewBox="0 0 24 24"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"/></svg>
              </a>
            </div>
          </div>

          <div class="fade-in fade-in-delay-1">
            <div class="form-box">
              <h3 class="section-title" style="font-size:1.5rem;margin-bottom:1.5rem">أرسل طلباً أو استفساراً</h3>
              <div id="form-area">
                <form onsubmit="sendOrder(event)">
                  <div class="form-group">
                    <label for="name">الاسم</label>
                    <input id="name" type="text" required placeholder="أدخل اسمك" />
                  </div>
                  <div class="form-group">
                    <label for="phone">رقم الجوال</label>
                    <input id="phone" type="tel" required placeholder="01X XXXX XXXX" dir="ltr" style="text-align:right" />
                  </div>
                  <div class="form-group">
                    <label for="msg">الرسالة أو الطلب</label>
                    <textarea id="msg" required placeholder="أخبرنا كيف يمكننا مساعدتك..."></textarea>
                  </div>
                  <button type="submit" class="form-submit">إرسال عبر واتساب</button>
                </form>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <div class="container">
      <div class="footer-inner">
        <span class="footer-logo">AL-Hana Bakery</span>
        <span class="footer-copy">&copy; <span id="year"></span> مخبز AL-Hana Bakery. جميع الحقوق محفوظة.</span>
        <div class="footer-links">
          <a href="#">سياسة الخصوصية</a>
          <a href="#">الشروط والأحكام</a>
        </div>
      </div>
    </div>
  </footer>

  <!-- FLOATING WHATSAPP -->
  <a href="https://wa.me/201028532155?text=%D9%85%D8%B1%D8%AD%D8%A8%D8%A7%D8%8C%20%D8%A3%D8%B1%D9%8A%D8%AF%20%D8%A7%D9%84%D8%B7%D9%84%D8%A8%20%D9%85%D9%86%20%D9%85%D8%AE%D8%A8%D8%B2%20AL-Hana%20Bakery" target="_blank" class="wa-float">
    <div class="wa-pulse"></div>
    <svg viewBox="0 0 32 32" width="26" height="26" fill="white" xmlns="http://www.w3.org/2000/svg">
      <path d="M16.003 3C9.376 3 4 8.376 4 15.003c0 2.13.558 4.13 1.528 5.863L4 29l8.34-1.513A11.94 11.94 0 0 0 16.003 28c6.627 0 12.003-5.375 12.003-12.003C28.006 8.376 22.63 3 16.003 3zm0 22.003a9.926 9.926 0 0 1-5.062-1.386l-.362-.215-3.752.682.698-3.658-.237-.375A9.966 9.966 0 0 1 6 15.003C6 9.479 10.479 5 16.003 5 21.523 5 26 9.479 26 15.003c0 5.52-4.477 10-9.997 10zm5.474-7.489c-.3-.15-1.773-.875-2.048-.975-.275-.1-.475-.15-.675.15-.2.3-.775.975-.95 1.175-.175.2-.35.225-.65.075-.3-.15-1.267-.467-2.413-1.49-.892-.796-1.494-1.778-1.67-2.078-.175-.3-.019-.462.132-.61.136-.134.3-.35.45-.525.15-.175.2-.3.3-.5.1-.2.05-.375-.025-.525-.075-.15-.675-1.625-.925-2.225-.244-.585-.49-.505-.675-.514-.175-.01-.375-.012-.575-.012s-.525.075-.8.375c-.275.3-1.05 1.025-1.05 2.5s1.075 2.9 1.225 3.1c.15.2 2.113 3.226 5.12 4.522.716.309 1.274.494 1.71.632.718.229 1.372.197 1.888.12.576-.086 1.773-.725 2.023-1.425.25-.7.25-1.3.175-1.425-.074-.125-.274-.2-.574-.35z"/>
    </svg>
    <span>اطلب عبر واتساب</span>
  </a>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();

    function orderItem(name, price) {
      const msg = encodeURIComponent('مرحباً، أريد طلب: ' + name + ' - السعر: ' + price);
      window.open('https://wa.me/201028532155?text=' + msg, '_blank');
    }

    function sendOrder(e) {
      e.preventDefault();
      const name = document.getElementById('name').value;
      const phone = document.getElementById('phone').value;
      const msg = document.getElementById('msg').value;
      const text = encodeURIComponent('مرحباً، أنا ' + name + '\nرقمي: ' + phone + '\nالطلب: ' + msg);
      window.open('https://wa.me/201028532155?text=' + text, '_blank');
      document.getElementById('form-area').innerHTML = `
        <div class="success-msg">
          <div class="success-icon">
            <svg width="32" height="32" fill="none" stroke="#C8882A" stroke-width="2.5" viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12"/></svg>
          </div>
          <h4 style="font-size:1.2rem;font-weight:700;color:#C8882A;margin-bottom:0.5rem">تم الإرسال بنجاح!</h4>
          <p style="color:#7A6A57">سنتواصل معك في أقرب وقت ممكن.</p>
        </div>`;
    }

    const observer = new IntersectionObserver((entries) => {
      entries.forEach(el => {
        if (el.isIntersecting) { el.target.classList.add('visible'); }
      });
    }, { threshold: 0.1 });
    document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));
  </script>
</body>
</html>
# AL-Hana-Bakery
