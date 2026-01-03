<!DOCTYPE html>
<html lang="fr" dir="ltr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>ALTUS Sport Drink</title>
  <link rel="stylesheet" href="style.css" />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
</head>
<body>
  
  <div id="loader">
    <div class="spinner"></div>
    <p class="loader-text" data-i18n="loader.text">Votre dose de fraîcheur arrive...</p>
  </div>

  
  <div id="app" class="fade-in">
    <header class="hero">
      <div class="topbar">
        <div class="lang-switch">
          <button class="lang-btn" data-lang="en" aria-label="English">🇬🇧</button>
          <button class="lang-btn active" data-lang="fr" aria-label="Français">🇫🇷</button>
          <button class="lang-btn" data-lang="ar" aria-label="العربية">🇹🇳</button>
        </div>
        <a href="#discover" class="btn btn-outline" data-i18n="cta.discover">Découvrir</a>
      </div>

      <div class="hero-content">
        <h1 class="brand">ALTUS <span>SPORT DRINK</span></h1>
        <p class="subtitle" data-i18n="hero.subtitle">100% Tunisien — santé, fraîcheur et plaisir 💧✨</p>
      </div>
    </header>

    <main>
      
      <section id="discover" class="section card">
        <h2 data-i18n="story.title">Histoire & Ingrédients</h2>
        <p data-i18n="story.p1">
          ALTUS est une boisson vitaminée, aromatisée, sans sucre et sans colorant, pensée pour allier santé, fraîcheur et plaisir.
        </p>
        <p data-i18n="story.p2">
          Grâce à un système d’abonnement illimité, les consommateurs peuvent profiter chaque jour, tout le mois, de boissons désaltérantes et riches en vitalité.
        </p>
        <p data-i18n="story.p3">
          Fruit de l’innovation 100% tunisienne, ALTUS développe des machines intelligentes qui rendent l’expérience simple, rapide et moderne : un scan, et c’est servi ! 💧✨
        </p>
        <p class="ingredients" data-i18n="story.ingredients">
          Eau, acidifiant (acide citrique), arôme naturel, édulcorants (sucralose et acésulfame K) ; mélange de vitamines : niacine (vitamine B3), acide pantothénique (vitamine B5), pyridoxine (vitamine B6), thiamine (vitamine B1) ; conservateur (sorbate de potassium E202).
        </p>
      </section>

     
      <section class="section">
        <h2 data-i18n="flavors.title">Alors, on part sur quelle saveur ? 😋</h2>
        <div class="flavor-grid">
          <article class="flavor-card">
            <img src="assets/img/produits/red-boom.jpg.jpg" alt="Red Boom" />
            <h3>Red Boom</h3>
          </article>
          <article class="flavor-card">
            <img src="assets/img/produits/zest-attack.jpg.jpg" alt="Zest Attack" />
            <h3>Zest Attack</h3>
          </article>
          <article class="flavor-card">
            <img src="assets/img/produits/sunny-vibes.jpg.jpg" alt="Sunny Vibes" />
            <h3>Sunny Vibes</h3>
          </article>
          <article class="flavor-card">
            <img src="assets/img/produits/pure-flow.jpg.jpg" alt="Pure Flow" />
            <h3>Pure Flow</h3>
          </article>
        </div>
      </section>

      
      <section class="section card">
        <h2 data-i18n="intensity.title">Intensité sur mesure : douce, classique ou intense ?</h2>
        <div class="intensity-options">
          <button class="intensity-btn" data-level="mild">+ <span data-i18n="intensity.mild">Douce</span></button>
          <button class="intensity-btn active" data-level="classic">++ <span data-i18n="intensity.classic">Classique</span></button>
          <button class="intensity-btn" data-level="strong">+++ <span data-i18n="intensity.strong">Intense</span></button>
        </div>
        <p class="intensity-note" data-i18n="intensity.note">Choisissez l’intensité qui vous correspond.</p>
      </section>

      
      <section class="section scan card">
        <h2 data-i18n="scan.title">Scanne ton doigt</h2>
        <p data-i18n="scan.p1">Si vous êtes déjà abonné, passez simplement votre doigt devant le scanner ✅</p>
        <p data-i18n="scan.p2">Sinon, dirigez-vous à l’accueil pour vous inscrire et profitez de notre eau vitaminée aromatisée, sans sucre, ultra désaltérante ! 💧✨</p>
        <div class="scan-visual">
          <div class="scanner">
            <div class="fingerprint"></div>
          </div>
        </div>
      </section>

      
      <section class="section card">
        <h2 data-i18n="nutrition.title">Tableau nutritionnel (400 ml)</h2>
        <div class="nutrition-grid">
          <div class="nutrition-col">
            <h3>FR</h3>
            <ul>
              <li><strong>Portion:</strong> 400 ml</li>
              <li><strong>Énergie:</strong> 2,4 kcal</li>
              <li><strong>Vitamine B1:</strong> 0,48 mg</li>
              <li><strong>Vitamine B3:</strong> 7,2 mg</li>
              <li><strong>Vitamine B5:</strong> 2,72 mg</li>
              <li><strong>Vitamine B6:</strong> 0,64 mg</li>
              <li><strong>Lipides:</strong> 0 g (dont saturés: 0 g)</li>
              <li><strong>Glucides:</strong> 0 g (dont sucres: 0 g)</li>
              <li><strong>Protéines:</strong> 0 g</li>
              <li><strong>Sel:</strong> 0 g</li>
            </ul>
          </div>
          <div class="nutrition-col" dir="rtl">
            <h3>AR</h3>
            <ul>
              <li><strong>الحصة:</strong> 400 مل</li>
              <li><strong>الطاقة:</strong> 2.4 كالوري</li>
              <li><strong>فيتامين B1:</strong> 0.48 ملغ</li>
              <li><strong>فيتامين B3:</strong> 7.2 ملغ</li>
              <li><strong>فيتامين B5:</strong> 2.72 ملغ</li>
              <li><strong>فيتامين B6:</strong> 0.64 ملغ</li>
              <li><strong>الدهون:</strong> 0 غ (منها المشبعة: 0 غ)</li>
              <li><strong>الكربوهيدرات:</strong> 0 غ (منها السكريات: 0 غ)</li>
              <li><strong>البروتينات:</strong> 0 غ</li>
              <li><strong>الملح:</strong> 0 غ</li>
            </ul>
          </div>
          <div class="nutrition-col">
            <h3>EN</h3>
            <ul>
              <li><strong>Serving:</strong> 400 ml</li>
              <li><strong>Energy:</strong> 2.4 kcal</li>
              <li><strong>Vitamin B1:</strong> 0.48 mg</li>
              <li><strong>Vitamin B3:</strong> 7.2 mg</li>
              <li><strong>Vitamin B5:</strong> 2.72 mg</li>
              <li><strong>Vitamin B6:</strong> 0.64 mg</li>
              <li><strong>Fat:</strong> 0 g (of which saturates: 0 g)</li>
              <li><strong>Carbohydrate:</strong> 0 g (of which sugars: 0 g)</li>
              <li><strong>Protein:</strong> 0 g</li>
              <li><strong>Salt:</strong> 0 g</li>
            </ul>
          </div>
        </div>
      </section>

      
      <section class="section thankyou card">
        <h2 data-i18n="thanks.title">Ta dose de fraîcheur arrive... ⏳💧</h2>
        <p data-i18n="thanks.p1">Merci d’avoir choisi ALTUS 💧</p>
        <p data-i18n="thanks.p2">Vous venez de déguster notre eau vitaminée aromatisée — une expérience unique signée ALTUS.</p>
        <p data-i18n="thanks.p3">ALTUS, c’est bien plus qu’une boisson : c’est une entreprise 100% tunisienne, spécialisée dans la création et le développement de machines intelligentes.</p>
        <p data-i18n="thanks.p4">À très vite ! XOXO</p>
      </section>
    </main>

    <footer class="footer">
      <p>© ALTUS — 100% Tunisien</p>
    </footer>
  </div>

  <script src="app.js"></script>
</body>
</html>
