<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Global Opportunity Hub — Your Future Has No Borders</title>
<style>
:root {
  --navy: #0A1F44;
  --navy-light: #122A56;
  --gold: #C9A227;
  --gold-light: #E8C547;
  --white: #FFFFFF;
  --gray-50: #F8FAFC;
  --gray-100: #F1F5F9;
  --gray-200: #E2E8F0;
  --gray-400: #94A3B8;
  --gray-600: #475569;
  --gray-800: #1E293B;
  --green: #059669;
  --red: #DC2626;
  --shadow: 0 4px 6px -1px rgba(0,0,0,0.1), 0 2px 4px -2px rgba(0,0,0,0.1);
  --shadow-lg: 0 10px 15px -3px rgba(0,0,0,0.1), 0 4px 6px -4px rgba(0,0,0,0.1);
  --shadow-xl: 0 20px 25px -5px rgba(0,0,0,0.1), 0 8px 10px -6px rgba(0,0,0,0.1);
  --radius: 12px;
  --radius-lg: 16px;
}
* { margin: 0; padding: 0; box-sizing: border-box; }
body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  color: var(--gray-800);
  background: var(--gray-50);
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
}
a { color: var(--navy); text-decoration: none; }
button { font-family: inherit; cursor: pointer; border: none; }
input, select, textarea { font-family: inherit; font-size: 0.95rem; }

/* ===== TOP BAR ===== */
.topbar {
  background: var(--navy);
  color: var(--white);
  padding: 0.5rem 0;
  font-size: 0.8rem;
  text-align: center;
}
.topbar span { opacity: 0.9; }

/* ===== HEADER ===== */
header {
  background: var(--white);
  box-shadow: var(--shadow);
  position: sticky;
  top: 0;
  z-index: 100;
}
.header-inner {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0.75rem 1.5rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}
.logo {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  font-weight: 800;
  font-size: 1.15rem;
  color: var(--navy);
  white-space: nowrap;
}
.logo-icon {
  width: 40px; height: 40px;
  background: linear-gradient(135deg, var(--navy), var(--navy-light));
  border-radius: 10px;
  display: flex; align-items: center; justify-content: center;
  color: var(--gold);
  font-size: 1.3rem;
  font-weight: 900;
  flex-shrink: 0;
}
.logo small { display: block; font-size: 0.65rem; color: var(--gray-400); font-weight: 500; letter-spacing: 1px; }
nav.main-nav { display: flex; gap: 1.5rem; align-items: center; }
nav.main-nav a {
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--gray-600);
  transition: color 0.2s;
  padding: 0.25rem 0;
}
nav.main-nav a:hover { color: var(--gold); }
.header-actions { display: flex; gap: 0.6rem; align-items: center; }
.btn {
  padding: 0.6rem 1.25rem;
  border-radius: 8px;
  font-weight: 600;
  font-size: 0.875rem;
  transition: all 0.2s;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.4rem;
  white-space: nowrap;
}
.btn-primary { background: var(--navy); color: var(--white); }
.btn-primary:hover { background: var(--navy-light); transform: translateY(-1px); box-shadow: var(--shadow-lg); }
.btn-gold { background: var(--gold); color: var(--navy); }
.btn-gold:hover { background: var(--gold-light); transform: translateY(-1px); box-shadow: var(--shadow-lg); }
.btn-outline { background: transparent; border: 2px solid var(--navy); color: var(--navy); }
.btn-outline:hover { background: var(--navy); color: var(--white); }
.btn-ghost { background: transparent; color: var(--gray-600); border: 1px solid var(--gray-200); }
.btn-ghost:hover { background: var(--gray-100); }
.btn-sm { padding: 0.4rem 0.85rem; font-size: 0.8rem; }
.btn-block { width: 100%; }
.mobile-toggle { display: none; background: none; font-size: 1.5rem; color: var(--navy); }

/* ===== MAIN ===== */
main { min-height: calc(100vh - 200px); }
.container { max-width: 1280px; margin: 0 auto; padding: 0 1.5rem; }

/* ===== HERO ===== */
.hero {
  background: linear-gradient(135deg, var(--navy) 0%, #1a3a6b 50%, var(--navy-light) 100%);
  color: var(--white);
  padding: 4rem 1.5rem 5rem;
  position: relative;
  overflow: hidden;
  text-align: center;
}
.hero::before {
  content: '';
  position: absolute;
  top: -100px; right: -100px;
  width: 400px; height: 400px;
  background: radial-gradient(circle, rgba(201,162,39,0.15) 0%, transparent 70%);
  border-radius: 50%;
}
.hero::after {
  content: '';
  position: absolute;
  bottom: -150px; left: -100px;
  width: 500px; height: 500px;
  background: radial-gradient(circle, rgba(201,162,39,0.1) 0%, transparent 70%);
  border-radius: 50%;
}
.hero-content { position: relative; z-index: 2; max-width: 900px; margin: 0 auto; }
.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  background: rgba(201,162,39,0.15);
  border: 1px solid rgba(201,162,39,0.3);
  padding: 0.4rem 1rem;
  border-radius: 50px;
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--gold-light);
  margin-bottom: 1.5rem;
}
.hero h1 {
  font-size: clamp(2rem, 5vw, 3.5rem);
  font-weight: 900;
  line-height: 1.1;
  margin-bottom: 1rem;
  letter-spacing: -1px;
}
.hero h1 .gold { color: var(--gold); }
.hero p.sub {
  font-size: clamp(1rem, 2vw, 1.2rem);
  opacity: 0.9;
  margin-bottom: 2rem;
  max-width: 700px;
  margin-left: auto;
  margin-right: auto;
}
.hero-buttons { display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap; margin-bottom: 2.5rem; }
.hero-search {
  background: var(--white);
  border-radius: var(--radius-lg);
  padding: 0.5rem;
  display: flex;
  gap: 0.5rem;
  max-width: 700px;
  margin: 0 auto;
  box-shadow: var(--shadow-xl);
  flex-wrap: wrap;
}
.hero-search input {
  flex: 1;
  min-width: 200px;
  border: none;
  padding: 0.9rem 1rem;
  font-size: 1rem;
  outline: none;
  color: var(--gray-800);
  border-radius: 8px;
}
.hero-search select {
  border: none;
  background: var(--gray-100);
  padding: 0.9rem 1rem;
  border-radius: 8px;
  font-weight: 600;
  color: var(--gray-600);
  outline: none;
  cursor: pointer;
}
.hero-stats {
  display: flex;
  justify-content: center;
  gap: 3rem;
  margin-top: 3rem;
  flex-wrap: wrap;
}
.hero-stat { text-align: center; }
.hero-stat .num { font-size: 2rem; font-weight: 900; color: var(--gold); }
.hero-stat .lbl { font-size: 0.85rem; opacity: 0.8; }

/* ===== SECTIONS ===== */
.section { padding: 4rem 0; }
.section-header { text-align: center; margin-bottom: 2.5rem; }
.section-header .kicker {
  color: var(--gold);
  font-weight: 700;
  font-size: 0.85rem;
  text-transform: uppercase;
  letter-spacing: 2px;
  margin-bottom: 0.5rem;
}
.section-header h2 {
  font-size: clamp(1.6rem, 3vw, 2.2rem);
  font-weight: 800;
  color: var(--navy);
  margin-bottom: 0.75rem;
}
.section-header p { color: var(--gray-600); max-width: 600px; margin: 0 auto; }

/* ===== CARDS ===== */
.grid { display: grid; gap: 1.25rem; }
.grid-3 { grid-template-columns: repeat(auto-fill, minmax(320px, 1fr)); }
.grid-4 { grid-template-columns: repeat(auto-fill, minmax(250px, 1fr)); }
.card {
  background: var(--white);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow);
  overflow: hidden;
  transition: all 0.25s;
  border: 1px solid var(--gray-200);
  display: flex;
  flex-direction: column;
}
.card:hover { transform: translateY(-4px); box-shadow: var(--shadow-xl); border-color: var(--gold); }
.card-body { padding: 1.25rem; flex: 1; display: flex; flex-direction: column; }
.card-top { display: flex; justify-content: space-between; align-items: flex-start; gap: 0.5rem; margin-bottom: 0.75rem; }
.card h3 { font-size: 1.05rem; font-weight: 700; color: var(--navy); line-height: 1.35; margin-bottom: 0.35rem; }
.card .org { font-size: 0.85rem; color: var(--gray-600); font-weight: 600; }
.badge {
  display: inline-block;
  padding: 0.25rem 0.65rem;
  border-radius: 50px;
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  white-space: nowrap;
}
.badge-gold { background: rgba(201,162,39,0.15); color: #8a6d0f; }
.badge-green { background: rgba(5,150,105,0.12); color: var(--green); }
.badge-navy { background: rgba(10,31,68,0.08); color: var(--navy); }
.badge-red { background: rgba(220,38,38,0.1); color: var(--red); }
.card-meta { display: flex; flex-wrap: wrap; gap: 0.75rem; margin: 0.75rem 0; font-size: 0.8rem; color: var(--gray-600); }
.card-meta span { display: inline-flex; align-items: center; gap: 0.3rem; }
.card-desc { font-size: 0.85rem; color: var(--gray-600); margin-bottom: 1rem; flex: 1; display: -webkit-box; -webkit-line-clamp: 3; -webkit-box-orient: vertical; overflow: hidden; }
.card-footer { display: flex; gap: 0.5rem; margin-top: auto; padding-top: 0.75rem; border-top: 1px solid var(--gray-100); }

/* ===== DESTINATIONS ===== */
.dest-card {
  background: var(--white);
  border-radius: var(--radius);
  padding: 1.5rem 1rem;
  text-align: center;
  box-shadow: var(--shadow);
  transition: all 0.25s;
  border: 1px solid var(--gray-200);
  cursor: pointer;
}
.dest-card:hover { transform: translateY(-4px); border-color: var(--gold); box-shadow: var(--shadow-lg); }
.dest-flag { font-size: 2.5rem; margin-bottom: 0.5rem; }
.dest-card h4 { color: var(--navy); font-weight: 700; font-size: 0.95rem; }
.dest-card p { font-size: 0.75rem; color: var(--gray-400); }

/* ===== HOW IT WORKS ===== */
.steps { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 2rem; }
.step { text-align: center; position: relative; }
.step-num {
  width: 60px; height: 60px;
  background: linear-gradient(135deg, var(--navy), var(--navy-light));
  color: var(--gold);
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  font-size: 1.5rem; font-weight: 900;
  margin: 0 auto 1rem;
  box-shadow: var(--shadow-lg);
}
.step h4 { color: var(--navy); font-weight: 700; margin-bottom: 0.5rem; }
.step p { font-size: 0.9rem; color: var(--gray-600); }

/* ===== PRICING ===== */
.pricing-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 1.5rem; }
.price-card {
  background: var(--white);
  border-radius: var(--radius-lg);
  padding: 2rem 1.5rem;
  box-shadow: var(--shadow);
  border: 2px solid var(--gray-200);
  text-align: center;
  transition: all 0.25s;
  position: relative;
}
.price-card:hover { border-color: var(--gold); transform: translateY(-4px); box-shadow: var(--shadow-xl); }
.price-card.featured { border-color: var(--gold); background: linear-gradient(180deg, #FFFDF5, var(--white)); }
.price-tag {
  position: absolute; top: -12px; left: 50%; transform: translateX(-50%);
  background: var(--gold); color: var(--navy);
  padding: 0.25rem 1rem; border-radius: 50px;
  font-size: 0.7rem; font-weight: 800; text-transform: uppercase; letter-spacing: 1px;
}
.price-amount { font-size: 2.5rem; font-weight: 900; color: var(--navy); margin: 1rem 0 0.25rem; }
.price-amount small { font-size: 1rem; font-weight: 600; color: var(--gray-400); }
.price-card h4 { color: var(--navy); font-weight: 700; font-size: 1.05rem; }
.price-card ul { list-style: none; text-align: left; margin: 1.5rem 0; font-size: 0.85rem; color: var(--gray-600); }
.price-card ul li { padding: 0.4rem 0; display: flex; gap: 0.5rem; align-items: flex-start; }
.price-card ul li::before { content: '✓'; color: var(--green); font-weight: 900; flex-shrink: 0; }

/* ===== TESTIMONIALS ===== */
.testimonial {
  background: var(--white);
  border-radius: var(--radius-lg);
  padding: 1.75rem;
  box-shadow: var(--shadow);
  border-left: 4px solid var(--gold);
}
.testimonial p { font-style: italic; color: var(--gray-600); font-size: 0.95rem; margin-bottom: 1rem; }
.testimonial-author { display: flex; align-items: center; gap: 0.75rem; }
.avatar {
  width: 44px; height: 44px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--navy), var(--navy-light));
  color: var(--gold);
  display: flex; align-items: center; justify-content: center;
  font-weight: 800; font-size: 1rem;
  flex-shrink: 0;
}
.testimonial-author strong { color: var(--navy); display: block; font-size: 0.9rem; }
.testimonial-author span { font-size: 0.75rem; color: var(--gray-400); }

/* ===== FAQ ===== */
.faq-item {
  background: var(--white);
  border-radius: var(--radius);
  margin-bottom: 0.75rem;
  box-shadow: var(--shadow);
  overflow: hidden;
  border: 1px solid var(--gray-200);
}
.faq-q {
  padding: 1.1rem 1.25rem;
  font-weight: 700;
  color: var(--navy);
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.95rem;
}
.faq-q:hover { background: var(--gray-50); }
.faq-a { padding: 0 1.25rem 1.1rem; color: var(--gray-600); font-size: 0.9rem; display: none; }
.faq-item.open .faq-a { display: block; }
.faq-item.open .faq-q span { transform: rotate(45deg); }
.faq-q span { font-size: 1.3rem; color: var(--gold); transition: transform 0.2s; }

/* ===== FORMS / AUTH ===== */
.form-group { margin-bottom: 1rem; }
.form-group label { display: block; font-size: 0.85rem; font-weight: 600; color: var(--gray-800); margin-bottom: 0.4rem; }
.form-group input, .form-group select, .form-group textarea {
  width: 100%;
  padding: 0.75rem 1rem;
  border: 2px solid var(--gray-200);
  border-radius: 10px;
  outline: none;
  transition: border-color 0.2s;
  background: var(--white);
  color: var(--gray-800);
}
.form-group input:focus, .form-group select:focus, .form-group textarea:focus { border-color: var(--gold); }
.form-group textarea { resize: vertical; min-height: 90px; }
.form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }
.auth-container { max-width: 440px; margin: 3rem auto; padding: 0 1.5rem; }
.auth-card { background: var(--white); border-radius: var(--radius-lg); padding: 2rem; box-shadow: var(--shadow-lg); }
.auth-card h2 { color: var(--navy); font-weight: 800; margin-bottom: 0.25rem; }
.auth-card .sub { color: var(--gray-600); font-size: 0.9rem; margin-bottom: 1.5rem; }
.auth-switch { text-align: center; margin-top: 1.25rem; font-size: 0.85rem; color: var(--gray-600); }
.auth-switch a { color: var(--gold); font-weight: 700; cursor: pointer; }

/* ===== FILTERS ===== */
.filters {
  background: var(--white);
  border-radius: var(--radius-lg);
  padding: 1.25rem;
  box-shadow: var(--shadow);
  margin-bottom: 1.5rem;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
  gap: 0.75rem;
  border: 1px solid var(--gray-200);
}
.filters input, .filters select {
  padding: 0.65rem 0.9rem;
  border: 2px solid var(--gray-200);
  border-radius: 8px;
  outline: none;
  font-size: 0.875rem;
  width: 100%;
}
.filters input:focus, .filters select:focus { border-color: var(--gold); }

/* ===== DASHBOARD ===== */
.dash-layout { display: grid; grid-template-columns: 240px 1fr; gap: 1.5rem; padding: 2rem 0; }
.dash-sidebar {
  background: var(--white);
  border-radius: var(--radius-lg);
  padding: 1rem;
  box-shadow: var(--shadow);
  height: fit-content;
  position: sticky;
  top: 90px;
  border: 1px solid var(--gray-200);
}
.dash-nav { list-style: none; }
.dash-nav li { margin-bottom: 0.25rem; }
.dash-nav a {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  padding: 0.7rem 0.9rem;
  border-radius: 8px;
  font-size: 0.875rem;
  font-weight: 600;
  color: var(--gray-600);
  cursor: pointer;
  transition: all 0.15s;
}
.dash-nav a:hover { background: var(--gray-100); color: var(--navy); }
.dash-nav a.active { background: var(--navy); color: var(--white); }
.dash-content { min-width: 0; }
.dash-panel { background: var(--white); border-radius: var(--radius-lg); padding: 1.5rem; box-shadow: var(--shadow); border: 1px solid var(--gray-200); }
.dash-panel h2 { color: var(--navy); font-size: 1.3rem; margin-bottom: 1.25rem; font-weight: 800; }
.stat-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 1rem; margin-bottom: 1.5rem; }
.stat-box { background: linear-gradient(135deg, var(--navy), var(--navy-light)); color: var(--white); padding: 1.25rem; border-radius: var(--radius); }
.stat-box .n { font-size: 1.8rem; font-weight: 900; color: var(--gold); }
.stat-box .l { font-size: 0.75rem; opacity: 0.85; text-transform: uppercase; letter-spacing: 1px; }
.list-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  border: 1px solid var(--gray-200);
  border-radius: var(--radius);
  margin-bottom: 0.75rem;
  transition: all 0.2s;
  flex-wrap: wrap;
}
.list-item:hover { border-color: var(--gold); background: var(--gray-50); }
.list-item h4 { color: var(--navy); font-size: 0.95rem; font-weight: 700; }
.list-item p { font-size: 0.8rem; color: var(--gray-600); }
.empty { text-align: center; padding: 2.5rem 1rem; color: var(--gray-400); }
.empty .icon { font-size: 2.5rem; margin-bottom: 0.75rem; }

/* ===== TABS ===== */
.tabs { display: flex; gap: 0.5rem; margin-bottom: 1.5rem; flex-wrap: wrap; border-bottom: 2px solid var(--gray-200); padding-bottom: 0.5rem; }
.tab {
  padding: 0.5rem 1rem;
  border-radius: 8px 8px 0 0;
  font-size: 0.875rem;
  font-weight: 600;
  color: var(--gray-600);
  cursor: pointer;
  background: none;
  border: none;
}
.tab:hover { background: var(--gray-100); }
.tab.active { background: var(--navy); color: var(--white); }

/* ===== MODAL ===== */
.modal-overlay {
  position: fixed; inset: 0;
  background: rgba(10,31,68,0.6);
  backdrop-filter: blur(4px);
  display: none;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 1rem;
}
.modal-overlay.show { display: flex; }
.modal {
  background: var(--white);
  border-radius: var(--radius-lg);
  max-width: 540px;
  width: 100%;
  max-height: 90vh;
  overflow-y: auto;
  padding: 1.75rem;
  box-shadow: var(--shadow-xl);
  animation: slideUp 0.25s ease;
}
@keyframes slideUp { from { transform: translateY(20px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }
.modal-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 1.25rem; }
.modal-header h3 { color: var(--navy); font-weight: 800; font-size: 1.2rem; }
.modal-close { background: none; font-size: 1.5rem; color: var(--gray-400); line-height: 1; }
.modal-close:hover { color: var(--red); }

/* ===== TOAST ===== */
#toast-wrap { position: fixed; bottom: 1.5rem; right: 1.5rem; z-index: 2000; display: flex; flex-direction: column; gap: 0.5rem; }
.toast {
  background: var(--navy);
  color: var(--white);
  padding: 0.9rem 1.25rem;
  border-radius: 10px;
  box-shadow: var(--shadow-xl);
  font-size: 0.875rem;
  font-weight: 600;
  animation: slideIn 0.3s ease;
  border-left: 4px solid var(--gold);
  max-width: 340px;
}
.toast.error { border-left-color: var(--red); }
.toast.success { border-left-color: var(--green); }
@keyframes slideIn { from { transform: translateX(100%); opacity: 0; } to { transform: translateX(0); opacity: 1; } }

/* ===== FOOTER ===== */
footer {
  background: var(--navy);
  color: var(--white);
  padding: 3rem 1.5rem 1.5rem;
  margin-top: 3rem;
}
.footer-inner { max-width: 1280px; margin: 0 auto; display: grid; grid-template-columns: 2fr 1fr 1fr 1fr; gap: 2rem; }
.footer-inner h4 { color: var(--gold); font-size: 0.85rem; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 1rem; }
.footer-inner p, .footer-inner a { color: rgba(255,255,255,0.7); font-size: 0.85rem; display: block; margin-bottom: 0.5rem; }
.footer-inner a:hover { color: var(--gold); }
.footer-bottom { max-width: 1280px; margin: 2rem auto 0; padding-top: 1.5rem; border-top: 1px solid rgba(255,255,255,0.1); text-align: center; font-size: 0.8rem; color: rgba(255,255,255,0.5); }

/* ===== RESPONSIVE ===== */
@media (max-width: 900px) {
  .dash-layout { grid-template-columns: 1fr; }
  .dash-sidebar { position: static; }
  .footer-inner { grid-template-columns: 1fr 1fr; }
}
@media (max-width: 768px) {
  nav.main-nav { display: none; }
  nav.main-nav.open {
    display: flex;
    flex-direction: column;
    position: absolute;
    top: 100%; left: 0; right: 0;
    background: var(--white);
    padding: 1rem 1.5rem;
    box-shadow: var(--shadow-lg);
    ga
