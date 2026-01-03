:root {
  --bg1: #00aaff;
  --bg2: #0077cc;
  --accent: #ffffff;
  --text: #ffffff;
  --card: rgba(255,255,255,0.12);
  --card-border: rgba(255,255,255,0.25);
  --brand: #ff4fa3;
}

* { box-sizing: border-box; }
html, body { margin: 0; padding: 0; }
body {
  font-family: 'Inter', system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
  color: var(--text);
  background: linear-gradient(180deg, var(--bg1), var(--bg2));
  min-height: 100vh;
}


#loader {
  position: fixed; inset: 0;
  display: grid; place-items: center;
  background: linear-gradient(180deg, var(--bg1), var(--bg2));
  z-index: 9999;
}
.spinner {
  width: 48px; height: 48px;
  border: 4px solid rgba(255,255,255,0.4);
  border-top-color: #fff;
  border-radius: 50%;
  animation: spin 0.9s linear infinite;
  margin-bottom: 12px;
}
.loader-text { opacity: 0.9; font-weight: 600; }
@keyframes spin { to { transform: rotate(360deg); } }


.fade-in { opacity: 0; transform: translateY(8px); transition: opacity 500ms ease, transform 500ms ease; }
.fade-in.ready { opacity: 1; transform: translateY(0); }

.hero {
  padding: 32px 20px 60px;
  background-image:
    radial-gradient(ellipse at 20% 0%, rgba(255,255,255,0.25) 0%, transparent 40%),
    radial-gradient(ellipse at 80% 0%, rgba(255,255,255,0.15) 0%, transparent 45%);
}
.topbar {
  display: flex; justify-content: space-between; align-items: center;
  max-width: 1100px; margin: 0 auto 24px; padding: 0 12px;
}
.lang-switch { display: flex; gap: 8px; }
.lang-btn {
  background: rgba(255,255,255,0.15);
  border: 1px solid var(--card-border);
  color: #fff; padding: 8px 10px; border-radius: 999px; cursor: pointer;
  backdrop-filter: blur(6px);
}
.lang-btn.active { background: #fff; color: #0b5ea8; font-weight: 700; }

.btn {
  display: inline-block; padding: 10px 18px; border-radius: 999px;
  text-decoration: none; font-weight: 700;
}
.btn-outline {
  color: #0b5ea8; background: #fff; border: 2px solid #fff;
}

.hero-content {
  text-align: center; max-width: 900px; margin: 0 auto;
}
.brand {
  font-size: 42px; margin: 10px 0 6px; letter-spacing: 0.5px;
}
.brand span { color: var(--brand); font-weight: 700; }
.subtitle { opacity: 0.95; font-weight: 600; }


.section {
  max-width: 1100px; margin: 0 auto; padding: 40px 20px;
}
.card {
  background: var(--card);
  border: 1px solid var(--card-border);
  border-radius: 18px;
  backdrop-filter: blur(8px);
}


.flavor-grid {
  display: grid; gap: 18px;
  grid-template-columns: repeat(4, minmax(0, 1fr));
}
@media (max-width: 900px) { .flavor-grid { grid-template-columns: repeat(2, 1fr); } }
@media (max-width: 520px) { .flavor-grid { grid-template-columns: 1fr; } }

.flavor-card {
  background: var(--card);
  border: 1px solid var(--card-border);
  border-radius: 16px; overflow: hidden;
  transition: transform 200ms ease, box-shadow 200ms ease;
}
.flavor-card:hover { transform: translateY(-4px); box-shadow: 0 10px 24px rgba(0,0,0,0.15); }
.flavor-card img { width: 100%; height: 160px; object-fit: cover; display: block; }
.flavor-card h3 { margin: 12px; }


.intensity-options {
  display: flex; gap: 12px; flex-wrap: wrap; margin-top: 10px;
}
.intensity-btn {
  background: #fff; color: #0b5ea8; border: none; border-radius: 999px;
  padding: 10px 16px; font-weight: 700; cursor: pointer;
}
.intensity-btn.active { background: var(--brand); color: #fff; }


.scan-visual { display: grid; place-items: center; margin-top: 16px; }
.scanner {
  width: 160px; height: 220px; border-radius: 18px;
  background: linear-gradient(180deg, rgba(255,255,255,0.2), rgba(255,255,255,0.05));
  border: 1px solid var(--card-border);
  display: grid; place-items: center; position: relative; overflow: hidden;
}
.fingerprint {
  width: 90px; height: 90px; border-radius: 50%;
  background:
    radial-gradient(circle at 50% 50%, rgba(255,255,255,0.9) 0%, rgba(255,255,255,0.2) 60%, transparent 61%),
    repeating-radial-gradient(circle at 50% 50%, rgba(255,255,255,0.6) 0 2px, transparent 2px 4px);
  animation: pulse 1.8s ease-in-out infinite;
}
@keyframes pulse {
  0%, 100% { transform: scale(1); opacity: 0.9; }
  50% { transform: scale(1.06); opacity: 1; }
}


.nutrition-grid {
  display: grid; gap: 18px;
  grid-template-columns: repeat(3, minmax(0, 1fr));
}
@media (max-width: 900px) { .nutrition-grid { grid-template-columns: 1fr 1fr; } }
@media (max-width: 520px) { .nutrition-grid { grid-template-columns: 1fr; } }
.nutrition-col {
  background: rgba(255,255,255,0.08);
  border: 1px solid var(--card-border);
  border-radius: 14px; padding: 14px;
}
.nutrition-col h3 { margin: 8px 0 12px; }
.nutrition-col ul { list-style: none; padding: 0; margin: 0; }
.nutrition-col li { padding: 6px 0; border-bottom: 1px dashed rgba(255,255,255,0.25); }
.nutrition-col li:last-child { border-bottom: none; }


.footer {
  text-align: center; padding: 24px 20px; opacity: 0.9;
}
