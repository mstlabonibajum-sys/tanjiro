<!DOCTYPE html>  
<html lang="bn">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>ADMIN TANJIRO | Official Profile</title>  
  <link rel="preconnect" href="https://fonts.googleapis.com" />  
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />  
  <link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;500;600;700&family=Outfit:wght@500;600;700;800&display=swap" rel="stylesheet" />  
  <style>  
    :root {  
      --bg-dark: #070b0a;  
      --card-bg: rgba(15, 25, 22, 0.72);  
      --card-border: rgba(16, 185, 129, 0.22);  
      --emerald: #10b981;  
      --emerald-glow: rgba(16, 185, 129, 0.35);  
      --gold: #f59e0b;  
      --text-main: #f3f4f6;  
      --text-muted: #9ca3af;  
    }  
  
    * {  
      margin: 0;  
      padding: 0;  
      box-sizing: border-box;  
    }  
  
    body {  
      font-family: 'Outfit', 'Hind Siliguri', sans-serif;  
      background-color: var(--bg-dark);  
      background-image:  
        radial-gradient(circle at 15% 15%, rgba(16, 185, 129, 0.16), transparent 40%),  
        radial-gradient(circle at 85% 80%, rgba(245, 158, 11, 0.10), transparent 40%);  
      color: var(--text-main);  
      min-height: 100vh;  
      display: flex;  
      justify-content: center;  
      padding: 20px 16px 40px;  
    }  
  
    .container {  
      width: 100%;  
      max-width: 460px;  
    }  
  
    /* Top Label */  
    .top-bar {  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
      font-size: 11px;  
      letter-spacing: 1.8px;  
      color: var(--text-muted);  
      text-transform: uppercase;  
      margin-bottom: 14px;  
      padding: 0 4px;  
    }  
  
    .top-bar span.tag {  
      color: var(--gold);  
      font-weight: 600;  
    }  
  
    /* Hero Card: Image Left, Info Right */  
    .hero-card {  
      background: var(--card-bg);  
      backdrop-filter: blur(16px);  
      -webkit-backdrop-filter: blur(16px);  
      border: 1px solid var(--card-border);  
      border-radius: 24px;  
      padding: 24px 20px;  
      display: flex;  
      align-items: center;  
      gap: 18px;  
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.55), inset 0 1px 0 rgba(255, 255, 255, 0.06);  
      position: relative;  
      overflow: hidden;  
      margin-bottom: 24px;  
    }  
  
    .hero-card::before {  
      content: "";  
      position: absolute;  
      top: 0;  
      left: 0;  
      right: 0;  
      height: 2px;  
      background: linear-gradient(90deg, var(--emerald), var(--gold), transparent);  
    }  
  
    .avatar-wrap {  
      flex-shrink: 0;  
      width: 102px;  
      height: 102px;  
      border-radius: 20px;  
      padding: 3px;  
      background: linear-gradient(135deg, var(--emerald), var(--gold));  
      box-shadow: 0 0 24px var(--emerald-glow);  
    }  
  
    .avatar-wrap img {  
      width: 100%;  
      height: 100%;  
      object-fit: cover;  
      border-radius: 17px;  
      display: block;  
      background: #0d1614;  
    }  
  
    .hero-info {  
      flex: 1;  
      min-width: 0;  
    }  
  
    .space-label {  
      font-size: 10px;  
      letter-spacing: 1.5px;  
      color: var(--emerald);  
      font-weight: 700;  
      text-transform: uppercase;  
      margin-bottom: 4px;  
    }  
  
    .hero-info h1 {  
      font-size: 26px;  
      line-height: 1.08;  
      font-weight: 800;  
      letter-spacing: 0.4px;  
      margin-bottom: 8px;  
    }  
  
    .hero-info h1 span {  
      background: linear-gradient(90deg, var(--emerald), #6ee7b7, var(--gold));  
      -webkit-background-clip: text;  
      -webkit-text-fill-color: transparent;  
    }  
  
    .bio {  
      font-size: 12.5px;  
      line-height: 1.45;  
      color: var(--text-muted);  
      margin-bottom: 10px;  
    }  
  
    .badge {  
      display: inline-flex;  
      align-items: center;  
      gap: 6px;  
      padding: 5px 11px;  
      border-radius: 999px;  
      background: rgba(16, 185, 129, 0.12);  
      border: 1px solid rgba(16, 185, 129, 0.35);  
      font-size: 10.5px;  
      font-weight: 600;  
      color: #a7f3d0;  
    }  
  
    .badge .dot {  
      width: 6px;  
      height: 6px;  
      border-radius: 50%;  
      background: var(--emerald);  
      box-shadow: 0 0 8px var(--emerald);  
    }  
  
    /* Section Title */  
    .section-head {  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
      margin: 0 4px 12px;  
    }  
  
    .section-head h2 {  
      font-size: 17px;  
      font-weight: 700;  
    }  
  
    .section-head span {  
      font-size: 11px;  
      color: var(--gold);  
      letter-spacing: 1px;  
      font-weight: 600;  
    }  
  
    /* Social Links */  
    .links-list {  
      display: flex;  
      flex-direction: column;  
      gap: 12px;  
    }  
  
    .link-card {  
      background: var(--card-bg);  
      backdrop-filter: blur(12px);  
      border: 1px solid rgba(255, 255, 255, 0.08);  
      border-radius: 18px;  
      padding: 14px 16px;  
      display: flex;  
      align-items: center;  
      gap: 14px;  
      text-decoration: none;  
      color: var(--text-main);  
      transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;  
      cursor: pointer;  
    }  
  
    .link-card:hover {  
      transform: translateY(-2px);  
      border-color: var(--emerald);  
      box-shadow: 0 10px 25px rgba(16, 185, 129, 0.16);  
    }  
  
    .icon-box {  
      width: 44px;  
      height: 44px;  
      border-radius: 14px;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      font-size: 20px;  
      flex-shrink: 0;  
    }  
  
    .ic-wa { background: rgba(16, 185, 129, 0.16); border: 1px solid rgba(16, 185, 129, 0.35); color: #34d399; }  
    .ic-tt { background: rgba(255, 255, 255, 0.08); border: 1px solid rgba(255, 255, 255, 0.18); color: #ffffff; }  
    .ic-rules { background: rgba(245, 158, 11, 0.15); border: 1px solid rgba(245, 158, 11, 0.35); color: #fbbf24; }  
    .ic-mail { background: rgba(244, 63, 94, 0.14); border: 1px solid rgba(244, 63, 94, 0.32); color: #fb7185; }  
  
    .link-text {  
      flex: 1;  
      min-width: 0;  
    }  
  
    .link-text strong {  
      display: block;  
      font-size: 15px;  
      font-weight: 600;  
      margin-bottom: 2px;  
    }  
  
    .link-text small {  
      display: block;  
      font-size: 12px;  
      color: var(--text-muted);  
      white-space: nowrap;  
      overflow: hidden;  
      text-overflow: ellipsis;  
    }  
  
    .arrow {  
      color: var(--text-muted);  
      font-size: 16px;  
      transition: transform 0.2s ease;  
    }  
  
    /* Deal Rules Accordion */  
    .accordion-wrap {  
      background: var(--card-bg);  
      backdrop-filter: blur(12px);  
      border: 1px solid rgba(245, 158, 11, 0.28);  
      border-radius: 18px;  
      overflow: hidden;  
    }  
  
    .accordion-btn {  
      width: 100%;  
      background: transparent;  
      border: none;  
      padding: 14px 16px;  
      display: flex;  
      align-items: center;  
      gap: 14px;  
      color: var(--text-main);  
      font-family: inherit;  
      text-align: left;  
      cursor: pointer;  
    }  
  
    .accordion-content {  
      display: none;  
      padding: 0 14px 14px;  
      font-family: 'Hind Siliguri', sans-serif;  
    }  
  
    .accordion-wrap.active .accordion-content {  
      display: block;  
    }  
  
    .accordion-wrap.active .arrow {  
      transform: rotate(180deg);  
      color: var(--gold);  
    }  
  
    .rule-box {  
      background: rgba(7, 11, 10, 0.65);  
      border: 1px solid rgba(255, 255, 255, 0.07);  
      border-radius: 14px;  
      padding: 13px 14px;  
      margin-top: 10px;  
    }  
  
    .rule-box h3 {  
      font-size: 14px;  
      font-weight: 700;  
      color: var(--gold);  
      margin-bottom: 6px;  
    }  
  
    .rule-box.warn h3 {  
      color: #fb7185;  
    }  
  
    .rule-box p {  
      font-size: 13px;  
      line-height: 1.55;  
      color: #d1d5db;  
      margin-bottom: 5px;  
    }  
  
    .rule-box p:last-child {  
      margin-bottom: 0;  
    }  
  
    .location-pill {  
      display: inline-block;  
      margin-top: 6px;  
      padding: 4px 10px;  
      border-radius: 8px;  
      background: rgba(16, 185, 129, 0.14);  
      border: 1px solid rgba(16, 185, 129, 0.3);  
      color: #6ee7b7;  
      font-weight: 600;  
      font-size: 12.5px;  
    }  
  
    /* Footer */  
    footer {  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
      margin-top: 24px;  
      padding-top: 14px;  
      border-top: 1px solid rgba(255, 255, 255, 0.08);  
      font-size: 10.5px;  
      letter-spacing: 1px;  
      color: var(--text-muted);  
      text-transform: uppercase;  
    }  
  </style>  
</head>  
<body>  
  <div class="container">  
    <div class="top-bar">  
      <span>INDEPENDENT PROFILE</span>  
      <span class="tag">TANJIRO / 01</span>  
    </div>  
  
    <!-- Hero Card: Left Avatar, Right Name -->  
    <section class="hero-card">  
      <div class="avatar-wrap">  
        <!-- আপনার ছবির নাম avatar.png রেখে একই ফোল্ডারে আপলোড করুন -->  
        <img src="avatar.png" alt="ADMIN TANJIRO" onerror="this.src='https://placehold.co/200x200/0d1614/10b981?text=AT'" />  
      </div>  
      <div class="hero-info">  
        <div class="space-label">The Official Space</div>  
        <h1>ADMIN<br><span>TANJIRO</span></h1>  
        <p class="bio">Free Fire Account Buy &amp; Sell • Content Creator • Trusted Official Middleman</p>  
        <div class="badge"><span class="dot"></span> VERIFIED OFFICIAL</div>  
      </div>  
    </section>  
  
    <div class="section-head">  
      <h2>Connect with Tanjiro</h2>  
      <span>01 / SOCIAL</span>  
    </div>  
  
    <div class="links-list">  
      <!-- WhatsApp Channel -->  
      <a class="link-card" href="https://whatsapp.com/channel/YOUR_LINK_HERE" target="_blank" rel="noopener">  
        <div class="icon-box ic-wa">💬</div>  
        <div class="link-text">  
          <strong>WhatsApp Channel</strong>  
          <small>Buy &amp; Sell Updates</small>  
        </div>  
        <span class="arrow">›</span>  
      </a>  
  
      <!-- TikTok Account -->  
      <a class="link-card" href="https://www.tiktok.com/@admintanjiro" target="_blank" rel="noopener">  
        <div class="icon-box ic-tt">♪</div>  
        <div class="link-text">  
          <strong>Main TikTok Account</strong>  
          <small>@admintanjiro</small>  
        </div>  
        <span class="arrow">›</span>  
      </a>  
  
      <!-- Deal Rules & Conditions -->  
      <div class="accordion-wrap" id="rulesBox">  
        <button class="accordion-btn" type="button" onclick="toggleRules()">  
          <div class="icon-box ic-rules">📋</div>  
          <div class="link-text">  
            <strong>Deal Rules &amp; Conditions</strong>  
            <small>Click to Read Rules</small>  
          </div>  
          <span class="arrow">▼</span>  
        </button>  
  
        <div class="accordion-content">  
          <div class="rule-box">  
            <h3>📍 1. Face to Face (F2F) Deal:</h3>  
            <p>• ৫০,০০০+ টাকার ডিল হলে আমরা নিজেরা গিয়ে F2F ডিল সম্পন্ন করি।</p>  
            <p>• ৫০,০০০ টাকার নিচের অ্যাকাউন্টের জন্য গ্রাহককে আমাদের লোকেশনে আসতে হবে।</p>  
            <div class="location-pill">📌 লোকেশন: কুমারখালী, কুষ্টিয়া।</div>  
          </div>  
  
          <div class="rule-box">  
            <h3>💳 2. Online Deal &amp; Payment:</h3>  
            <p>• F2F সম্ভব না হলে অনলাইনের মাধ্যমে নিতে পারেন। আগে আমাদের সকল ডিল রিভিউ দেখে ট্রাস্টেড মনে হলেই কেবল ডিল কন্টিনিউ করবেন।</p>  
            <p>• পেমেন্টের আগে সর্বোচ্চ স্ক্রিন শেয়ারে আইডি চেক করানো সম্ভব। পেমেন্টের আগে কোনোভাবেই লগইন এক্সেস দেওয়া সম্ভব না।</p>  
          </div>  
  
          <div class="rule-box warn">  
            <h3>⚠️ 3. Fake Account Warning:</h3>  
            <p>• আমাদের নামে অনেক ফেক একাউন্ট আছে, অন্য কোথাও প্রতারিত হলে আমরা দায়ভার নেব না।</p>  
          </div>  
        </div>  
      </div>  
  
      <!-- Official Email -->  
      <a class="link-card" href="mailto:youremail@gmail.com">  
        <div class="icon-box ic-mail">✉</div>  
        <div class="link-text">  
          <strong>Official Email</strong>  
          <small>youremail@gmail.com</small>  
        </div>  
        <span class="arrow">›</span>  
      </a>  
    </div>  
  
    <footer>  
      <span>© 2026 ADMIN TANJIRO</span>  
      <span>BUILT FOR THE COMMUNITY</span>  
    </footer>  
  </div>  
  
  <script>  
    function toggleRules() {  
      document.getElementById('rulesBox').classList.toggle('active');  
    }  
  </script>  
</body>  
</html>  
