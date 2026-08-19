# K-Y<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>K&Y GOLF STUDIO | 代表 宮川勝大</title>
  <style>
    /* --------------------------------------------------
       デザイン変数設定（深い緑 × 海ブルー × 上質なゴールド）
    -------------------------------------------------- */
    :root {
      --primary-green: #0a2f1d;  /* ディープグリーン（深緑） */
      --ocean-blue: #0f3854;     /* ディープオーシャンブルー（海っぽい紺青） */
      --accent-gold: #c5a059;     /* 上質なゴールド */
      --bg-light: #f7f9fa;        /* 清潔感のあるライトグレー */
      --text-dark: #222222;
      --text-light: #ffffff;
    }

    /* --------------------------------------------------
       リセット & 基本スタイル
    -------------------------------------------------- */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }
    body {
      font-family: "Helvetica Neue", Arial, "Hiragino Kaku Gothic ProN", "Hiragino Sans", Meiryo, sans-serif;
      color: var(--text-dark);
      background-color: var(--bg-light);
      line-height: 1.6;
    }
    a {
      text-decoration: none;
      color: inherit;
    }

    /* --------------------------------------------------
       ヘッダー
    -------------------------------------------------- */
    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background-color: rgba(10, 47, 29, 0.95);
      backdrop-filter: blur(5px);
      border-bottom: 2px solid var(--accent-gold);
      padding: 1rem 5%;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .logo {
      color: var(--text-light);
      font-size: 1.5rem;
      font-weight: bold;
      letter-spacing: 2px;
    }
    .logo span {
      color: var(--accent-gold);
    }
    nav ul {
      display: flex;
      list-style: none;
      gap: 1.5rem;
    }
    nav a {
      color: var(--text-light);
      font-size: 0.95rem;
      transition: color 0.3s;
    }
    nav a:hover {
      color: var(--accent-gold);
    }

    /* --------------------------------------------------
       ヒーローセクション（メインビジュアル）
    -------------------------------------------------- */
    .hero {
      position: relative;
      height: 80vh;
      min-height: 500px;
      /* 背景画像の読み込み（仮画像パス。実際の画像を背景に設定してください） */
      background: linear-gradient(135deg, rgba(10, 47, 29, 0.8), rgba(15, 56, 84, 0.85)),
                  url('hero-bg.jpg') center/cover no-repeat;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      color: var(--text-light);
      padding: 0 1rem;
    }
    .hero-content {
      max-width: 800px;
    }
    .hero h1 {
      font-size: 2.5rem;
      margin-bottom: 1rem;
      letter-spacing: 3px;
    }
    .hero p {
      font-size: 1.2rem;
      margin-bottom: 2rem;
      opacity: 0.9;
    }
    .btn-cta {
      display: inline-block;
      background: linear-gradient(135deg, var(--accent-gold), #dfba73);
      color: var(--primary-green);
      padding: 1rem 2.5rem;
      font-size: 1.1rem;
      font-weight: bold;
      border-radius: 50px;
      box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
      transition: transform 0.3s, box-shadow 0.3s;
    }
    .btn-cta:hover {
      transform: translateY(-3px);
      box-shadow: 0 6px 20px rgba(197, 160, 89, 0.5);
    }

    /* --------------------------------------------------
       実績ハイライト（バナー）
    -------------------------------------------------- */
    .achievement-banner {
      background: linear-gradient(90deg, var(--ocean-blue), var(--primary-green));
      color: var(--text-light);
      text-align: center;
      padding: 2rem 1rem;
      border-bottom: 1px solid var(--accent-gold);
    }
    .achievement-banner h2 {
      font-size: 1.5rem;
      color: var(--accent-gold);
      margin-bottom: 0.5rem;
    }

    /* --------------------------------------------------
       共通セクションレイアウト
    -------------------------------------------------- */
    section {
      padding: 5rem 5%;
      max-width: 1200px;
      margin: 0 auto;
    }
    .section-title {
      text-align: center;
      font-size: 2rem;
      color: var(--primary-green);
      margin-bottom: 3rem;
      position: relative;
    }
    .section-title::after {
      content: '';
      display: block;
      width: 60px;
      height: 3px;
      background-color: var(--accent-gold);
      margin: 0.8rem auto 0;
    }

    /* --------------------------------------------------
       代表挨拶セクション
    -------------------------------------------------- */
    .greeting-container {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 3rem;
      background-color: #ffffff;
      padding: 3rem;
      border-radius: 15px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.05);
      border-left: 5px solid var(--ocean-blue);
    }
    .greeting-img {
      flex: 1 1 300px;
      text-align: center;
    }
    .greeting-img img {
      width: 250px;
      height: 250px;
      object-fit: cover;
      border-radius: 50%;
      border: 4px solid var(--accent-gold);
      box-shadow: 0 5px 15px rgba(0, 0, 0, 0.15);
    }
    .greeting-text {
      flex: 2 1 400px;
    }
    .greeting-text h3 {
      font-size: 1.5rem;
      color: var(--ocean-blue);
      margin-bottom: 1rem;
    }
    .greeting-text p {
      margin-bottom: 1rem;
    }

    /* --------------------------------------------------
       料金プラン
    -------------------------------------------------- */
    .price-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 2rem;
    }
    .price-card {
      background: #ffffff;
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 5px 20px rgba(0, 0, 0, 0.08);
      border: 1px solid #e0e0e0;
      transition: transform 0.3s;
    }
    .price-card:hover {
      transform: translateY(-5px);
    }
    .price-header {
      background-color: var(--primary-green);
      color: var(--text-light);
      padding: 1.5rem;
      text-align: center;
    }
    .price-header.blue {
      background-color: var(--ocean-blue);
    }
    .price-header.gold {
      background-color: var(--accent-gold);
      color: var(--primary-green);
    }
    .price-body {
      padding: 2rem;
    }
    .price-item {
      display: flex;
      justify-content: space-between;
      padding: 0.8rem 0;
      border-bottom: 1px dashed #eee;
    }
    .price-item:last-child {
      border-bottom: none;
    }
    .price-num {
      font-weight: bold;
      color: var(--ocean-blue);
      font-size: 1.1rem;
    }

    /* --------------------------------------------------
       アクセス・2拠点情報
    -------------------------------------------------- */
    .access-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 2rem;
    }
    .access-card {
      background: #ffffff;
      padding: 2rem;
      border-radius: 12px;
      box-shadow: 0 5px 20px rgba(0, 0, 0, 0.05);
      border-top: 4px solid var(--ocean-blue);
    }
    .access-card h3 {
      color: var(--primary-green);
      margin-bottom: 1rem;
      font-size: 1.3rem;
    }
    .access-info p {
      margin-bottom: 0.5rem;
      font-size: 0.95rem;
    }

    /* --------------------------------------------------
       フッター
    -------------------------------------------------- */
    footer {
      background-color: var(--primary-green);
      color: var(--text-light);
      text-align: center;
      padding: 3rem 1rem;
      margin-top: 3rem;
      border-top: 3px solid var(--accent-gold);
    }
    footer p {
      font-size: 0.85rem;
      opacity: 0.8;
      margin-top: 1rem;
    }

    /* レスポンシブ調整 */
    @media (max-width: 768px) {
      .hero h1 { font-size: 1.8rem; }
      header { flex-direction: column; gap: 1rem; }
      .greeting-container { padding: 1.5rem; }
    }
  </style>
</head>
<body>

  <!-- ヘッダー -->
  <header>
    <div class="logo">K&Y <span>GOLF STUDIO</span></div>
    <nav>
      <ul>
        <li><a href="#about">代表挨拶</a></li>
        <li><a href="#price">料金プラン</a></li>
        <li><a href="#access">アクセス</a></li>
      </ul>
    </nav>
  </header>

  <!-- ヒーローセクション -->
  <div class="hero">
    <div class="hero-content">
      <h1>K&Y Golf Studioへようこそ</h1>
      <p>代表 宮川勝大による直接指導で、あなたのゴルフが変わる。</p>
      <a href="#contact" class="btn-cta">無料体験レッスンに申し込む</a>
    </div>
  </div>

  <!-- 実績バナー -->
  <div class="achievement-banner">
    <h2>🏆 確かな指導力と実績</h2>
    <p><strong>全国大会上位ジュニアゴルファーも多数輩出！</strong><br>プロの技術と確かな理論で、初心者からアスリートまで理想のスイングへ導きます。</p>
  </div>

  <!-- 代表挨拶 -->
  <section id="about">
    <h2 class="section-title">MESSAGE</h2>
    <div class="greeting-container">
      <div class="greeting-img">
        <!-- 実際のご挨拶写真（パッティング画像）を指定してください -->
        <img src="miyagawa-photo.jpg" alt="代表 宮川勝大プロ">
      </div>
      <div class="greeting-text">
        <h3>【代表 宮川勝大 からのご挨拶】</h3>
        <p>皆様のゴルフライフをより豊かにするため、お一人おひとりの骨格や目標に合わせた丁寧な指導を心がけています。</p>
        <p>当スクールではジュニアゴルファーの育成にも力を入れており、これまでに<strong>全国大会上位で活躍する選手を多数輩出</strong>してまいりました。</p>
        <p>「ゴルフを基礎から始めたい」「スコアの伸び悩み・スイングを改善したい」という一般の方から、本気で高みを目指すジュニア・アスリートまで、一緒に上達を目指しましょう。</p>
      </div>
    </div>
  </section>

  <!-- 料金プラン -->
  <section id="price">
    <h2 class="section-title">PRICE LIST</h2>
    <div class="price-grid">
      
      <!-- 一般コース -->
      <div class="price-card">
        <div class="price-header">
          <h3>一般コース</h3>
        </div>
        <div class="price-body">
          <div class="price-item">
            <span>1時間レッスン</span>
            <span class="price-num">4,000円</span>
          </div>
          <div class="price-item">
            <span>3回券</span>
            <span class="price-num">11,000円</span>
          </div>
          <div class="price-item">
            <span>5回券</span>
            <span class="price-num">17,000円</span>
          </div>
        </div>
      </div>

      <!-- ジュニアコース -->
      <div class="price-card">
        <div class="price-header blue">
          <h3>ジュニアコース</h3>
        </div>
        <div class="price-body">
          <div class="price-item">
            <span>1時間レッスン</span>
            <span class="price-num">3,000円</span>
          </div>
          <div class="price-item">
            <span>3回券</span>
            <span class="price-num">8,000円</span>
          </div>
          <div class="price-item">
            <span>5回券</span>
            <span class="price-num">13,000円</span>
          </div>
        </div>
      </div>

      <!-- ジュニア限定 通い放題 -->
      <div class="price-card">
        <div class="price-header gold">
          <h3>通い放題プラン</h3>
        </div>
        <div class="price-body">
          <p style="font-size:0.85rem; color:#666; margin-bottom:1rem; text-align:center;">※ジュニア限定お得プラン</p>
          <div class="price-item" style="border:none; text-align:center; display:block;">
            <span style="font-size:0.9rem;">月額固定価格</span><br>
            <span class="price-num" style="font-size:1.8rem; color:var(--primary-green);">15,000円 / 月</span>
          </div>
        </div>
      </div>

    </div>
  </section>

  <!-- アクセス（2拠点） -->
  <section id="access">
    <h2 class="section-title">LOCATION / ACCESS</h2>
    <div class="access-grid">
      
      <!-- 大岳会場 -->
      <div class="access-card">
        <h3>【大岳会場】大岳ショートコース</h3>
        <div class="access-info">
          <p><strong>住所:</strong> 〒811-0322 福岡県福岡市東区大岳4丁目3-1</p>
          <p><strong>特徴:</strong> 実戦的なショートコース＆アプローチ指導に対応</p>
        </div>
      </div>

      <!-- 久留米会場 -->
      <div class="access-card">
        <h3>【久留米会場】フェニックスゴルフ</h3>
        <div class="access-info">
          <p><strong>住所:</strong> 〒839-0852 福岡県久留米市高良内町</p>
          <p><strong>特徴:</strong> 充実した打ちっぱなし練習場でのスイング解析＆フォーム改善</p>
        </div>
      </div>

    </div>
  </section>

  <!-- フッター -->
  <footer id="contact">
    <div class="logo">K&Y <span>GOLF STUDIO</span></div>
    <p>代表・プロインストラクター：宮川 勝大</p>
    <p style="margin-top:2rem;"><a href="#top" class="btn-cta" style="font-size:0.9rem; padding:0.6rem 1.5rem;">Page Top ▲</a></p>
    <p>&copy; 2026 K&Y GOLF STUDIO. All Rights Reserved.</p>
  </footer>

</body>
</html>
