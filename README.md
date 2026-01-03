
window.addEventListener('load', () => {
  const loader = document.getElementById('loader');
  const app = document.getElementById('app');
  setTimeout(() => {
    loader.style.display = 'none';
    app.classList.add('ready');
  }, 700);
});


const I18N = {
  fr: {
    'loader.text': 'Votre dose de fraîcheur arrive...',
    'cta.discover': 'Découvrir',
    'hero.subtitle': '100% Tunisien — santé, fraîcheur et plaisir 💧✨',
    'story.title': 'Histoire & Ingrédients',
    'story.p1': 'ALTUS est une boisson vitaminée, aromatisée, sans sucre et sans colorant, pensée pour allier santé, fraîcheur et plaisir.',
    'story.p2': 'Grâce à un système d’abonnement illimité, les consommateurs peuvent profiter chaque jour, tout le mois, de boissons désaltérantes et riches en vitalité.',
    'story.p3': 'Fruit de l’innovation 100% tunisienne, ALTUS développe des machines intelligentes qui rendent l’expérience simple, rapide et moderne : un scan, et c’est servi ! 💧✨',
    'story.ingredients': 'Eau, acidifiant (acide citrique), arôme naturel, édulcorants (sucralose et acésulfame K) ; mélange de vitamines : niacine (vitamine B3), acide pantothénique (vitamine B5), pyridoxine (vitamine B6), thiamine (vitamine B1) ; conservateur (sorbate de potassium E202).',
    'flavors.title': 'Alors, on part sur quelle saveur ? 😋',
    'intensity.title': 'Intensité sur mesure : douce, classique ou intense ?',
    'intensity.mild': 'Douce',
    'intensity.classic': 'Classique',
    'intensity.strong': 'Intense',
    'intensity.note': 'Choisissez l’intensité qui vous correspond.',
    'scan.title': 'Scanne ton doigt',
    'scan.p1': 'Si vous êtes déjà abonné, passez simplement votre doigt devant le scanner ✅',
    'scan.p2': 'Sinon, dirigez-vous à l’accueil pour vous inscrire et profitez de notre eau vitaminée aromatisée, sans sucre, ultra désaltérante ! 💧✨',
    'nutrition.title': 'Tableau nutritionnel (400 ml)',
    'thanks.title': 'Ta dose de fraîcheur arrive... ⏳💧',
    'thanks.p1': 'Merci d’avoir choisi ALTUS 💧',
    'thanks.p2': 'Vous venez de déguster notre eau vitaminée aromatisée — une expérience unique signée ALTUS.',
    'thanks.p3': 'ALTUS, c’est bien plus qu’une boisson : c’est une entreprise 100% tunisienne, spécialisée dans la création et le développement de machines intelligentes.',
    'thanks.p4': 'À très vite ! XOXO'
  },
  en: {
    'loader.text': 'Your dose of freshness is on its way...',
    'cta.discover': 'Discover',
    'hero.subtitle': '100% Tunisian—health, freshness, and enjoyment 💧✨',
    'story.title': 'Ingredients & Story',
    'story.p1': 'ALTUS SPORT DRINK is a vitamin-enriched, flavored beverage, free from sugar and artificial coloring, designed to combine health, freshness, and enjoyment.',
    'story.p2': 'With an unlimited subscription system, consumers can enjoy refreshing and vitality-packed drinks every day, all month long.',
    'story.p3': 'As a 100% Tunisian innovation, ALTUS develops smart machines that make the experience simple, fast, and modern: one scan, and it’s served! 💧✨',
    'story.ingredients': 'Water, acidifier (citric acid), natural flavor, sweeteners (sucralose and acesulfame K); vitamin blend: niacin (vitamin B3), pantothenic acid (vitamin B5), pyridoxine (vitamin B6), thiamine (vitamin B1); preservative (potassium sorbate E202).',
    'flavors.title': 'So, which flavor are we going with? 😋',
    'intensity.title': 'Custom intensity: mild, classic, or strong?',
    'intensity.mild': 'Mild',
    'intensity.classic': 'Classic',
    'intensity.strong': 'Strong',
    'intensity.note': 'Choose the intensity that suits you.',
    'scan.title': 'Scan your finger',
    'scan.p1': 'If you are already a subscriber, simply pass your finger over the scanner ✅',
    'scan.p2': 'If not, head to the reception to sign up and enjoy our flavored vitamin water, sugar-free and ultra-refreshing! 💧✨',
    'nutrition.title': 'Nutrition facts (400 ml)',
    'thanks.title': 'Your dose of freshness is on its way... ⏳💧',
    'thanks.p1': 'Thank you for choosing ALTUS 💧',
    'thanks.p2': 'You’ve just enjoyed our flavored vitamin water—a unique experience by ALTUS.',
    'thanks.p3': 'ALTUS is much more than a drink: it’s a 100% Tunisian company specialized in creating and developing smart machines.',
    'thanks.p4': 'See you soon! XOXO'
  },
  ar: {
    'loader.text': 'جرعتك من الانتعاش جاية...',
    'cta.discover': 'اكتشف',
    'hero.subtitle': 'ابتكار تونسي 100% — صحة، انتعاش ومتعة 💧✨',
    'story.title': 'القصة والمكونات',
    'story.p1': 'ALTUS هو مشروب مُعزز بالفيتامينات ومنكه، خالٍ من السكر والألوان الاصطناعية، صُمم ليمزج بين الصحة، الانتعاش والمتعة.',
    'story.p2': 'بفضل نظام الاشتراك غير المحدود، يمكن للمستهلكين الاستمتاع يومياً طيلة الشهر بمشروبات منعشة وغنية بالحيوية.',
    'story.p3': 'وباعتباره ثمرة ابتكار تونسي 100%، تطوّر ALTUS آلات ذكية تجعل التجربة بسيطة، سريعة وعصرية: امسح واحد... وتقدّم على الفور! 💧✨',
    'story.ingredients': 'ماء، مادة مُحمّضة (حمض الستريك)، نكهة طبيعية، مُحليات (سكرالوز وأسيسولفام ك)؛ خليط فيتامينات: النياسين (فيتامين B3)، حمض البانتوثينيك (فيتامين B5)، البيريدوكسين (فيتامين B6)، الثيامين (فيتامين B1)؛ مادة حافظة (سوربات البوتاسيوم E202).',
    'flavors.title': 'على أي نكهة باش نمشيو؟ 😋',
    'intensity.title': 'شدة على القياس: خفيفة، كلاسيك، ولا قوية؟',
    'intensity.mild': 'خفيفة',
    'intensity.classic': 'كلاسيك',
    'intensity.strong': 'قوية',
    'intensity.note': 'اختار الشدة اللي تناسبك.',
    'scan.title': 'امسح إصبعك',
    'scan.p1': 'إذا كنتم مشتركين بالفعل، مرّروا إصبعكم ببساطة أمام جهاز المسح ✅',
    'scan.p2': 'وإلا، توجهوا إلى الاستقبال للتسجيل واستمتعوا بمياهنا الفيتامينية المنكهة، الخالية من السكر، والمنعشة جداً! 💧✨',
    'nutrition.title': 'القيم الغذائية (400 مل)',
    'thanks.title': 'جرعتك من الانتعاش جاية... ⏳💧',
    'thanks.p1': 'شكراً على اختياركم ALTUS 💧',
    'thanks.p2': 'توا ذقتوا مياهنا الفيتامينية المنكهة — تجربة ALTUS فريدة من نوعها.',
    'thanks.p3': 'ALTUS ماهيش كان مشروب: هي شركة 100% تونسية متخصصة في ابتكار وتطوير الماكينات الذكية.',
    'thanks.p4': 'أشوفكم قريباً! XOXO'
  }
};


function applyI18n(lang) {
  const dict = I18N[lang] || I18N.fr;
  document.documentElement.lang = lang;
  document.documentElement.dir = lang === 'ar' ? 'rtl' : 'ltr';

  document.querySelectorAll('[data-i18n]').forEach(el => {
    const key = el.getAttribute('data-i18n');
    if (dict[key]) el.textContent = dict[key];
  });
}


document.addEventListener('click', (e) => {
  const btn = e.target.closest('.lang-btn');
  if (!btn) return;
  const lang = btn.dataset.lang;
  document.querySelectorAll('.lang-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  applyI18n(lang);
});


document.addEventListener('click', (e) => {
  const btn = e.target.closest('.intensity-btn');
  if (!btn) return;
  document.querySelectorAll('.intensity-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
});


applyI18n('fr');
