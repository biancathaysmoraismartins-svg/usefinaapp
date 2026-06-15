<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0"/>
<title>Fina — Suas Finanças</title>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet"/>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@latest/dist/tabler-icons.min.css"/>
<style>
:root {
  --rose: #E91E8C;
  --rose-dark: #B5156C;
  --rose-light: #F8BBD9;
  --rose-pale: #FFF0F7;
  --rose-soft: #FCE4F1;
  --white: #FFFFFF;
  --bg: #FAF7F9;
  --card: #FFFFFF;
  --gray-100: #F5F3F5;
  --gray-200: #EDE9EC;
  --gray-400: #C4B8C1;
  --gray-500: #9E8E9B;
  --gray-700: #5C4E59;
  --gray-900: #2A1F27;
  --green: #1A8A5A;
  --green-light: #E6F5EE;
  --green-mid: #2ECC8A;
  --red: #C62828;
  --red-light: #FFEBEE;
  --amber: #E65100;
  --amber-light: #FFF3E0;
  --shadow-sm: 0 1px 4px rgba(233,30,140,0.07);
  --shadow-md: 0 4px 20px rgba(233,30,140,0.12);
  --radius-sm: 10px;
  --radius-md: 14px;
  --radius-lg: 20px;
  --radius-xl: 28px;
  --transition: 0.22s cubic-bezier(0.4,0,0.2,1);
}
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html, body { height: 100%; overflow: hidden; background: #1a0f17; }
body { font-family: 'Inter', sans-serif; color: var(--gray-900); -webkit-font-smoothing: antialiased; }

/* ── PHONE SHELL ── */
.shell {
  width: 390px; height: 844px;
  margin: auto; position: fixed;
  top: 50%; left: 50%; transform: translate(-50%,-50%);
  background: var(--bg);
  border-radius: 44px;
  overflow: hidden;
  display: flex; flex-direction: column;
  box-shadow: 0 32px 80px rgba(0,0,0,0.55), 0 0 0 1px rgba(255,255,255,0.06);
}
@media (max-width: 420px) {
  .shell { width: 100%; height: 100%; border-radius: 0; top: 0; left: 0; transform: none; position: fixed; }
}
@media (max-height: 860px) and (min-width: 421px) {
  .shell { height: 98vh; }
}

/* STATUS BAR */
.status-bar {
  background: var(--white); padding: 12px 24px 6px;
  display: flex; justify-content: space-between; align-items: center;
  flex-shrink: 0; font-size: 12px; font-weight: 600; color: var(--gray-900);
}
.status-bar .notch {
  width: 90px; height: 22px; background: var(--gray-900);
  border-radius: 999px; display: flex; align-items: center; justify-content: center; gap: 5px;
}
.notch-cam { width: 10px; height: 10px; background: #1a1a1a; border-radius: 50%; border: 2px solid #333; }
.notch-mic { width: 4px; height: 4px; background: #222; border-radius: 50%; }
.status-icons { display: flex; gap: 5px; font-size: 14px; }

/* SCREENS */
.screens { flex: 1; position: relative; overflow: hidden; }
.screen {
  position: absolute; inset: 0;
  display: flex; flex-direction: column;
  opacity: 0; transform: translateX(30px);
  pointer-events: none;
  transition: opacity var(--transition), transform var(--transition);
  overflow: hidden;
}
.screen.active { opacity: 1; transform: translateX(0); pointer-events: all; }
.screen.exit { opacity: 0; transform: translateX(-30px); }

/* SCROLL AREAS */
.scroll-area {
  flex: 1; overflow-y: auto; -webkit-overflow-scrolling: touch;
  padding-bottom: 12px;
}
.scroll-area::-webkit-scrollbar { display: none; }

/* ── HOME ── */
.home-header {
  background: var(--rose);
  padding: 16px 20px 28px; flex-shrink: 0;
  position: relative; overflow: hidden;
}
.home-header::before {
  content: ''; position: absolute;
  width: 200px; height: 200px; border-radius: 50%;
  background: rgba(255,255,255,0.07);
  top: -60px; right: -40px;
}
.home-header::after {
  content: ''; position: absolute;
  width: 120px; height: 120px; border-radius: 50%;
  background: rgba(255,255,255,0.05);
  bottom: -30px; left: 30px;
}
.home-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; }
.home-greeting { color: rgba(255,255,255,0.85); font-size: 13px; font-weight: 400; }
.home-name { color: white; font-size: 18px; font-weight: 700; margin-top: 1px; }
.avatar-sm {
  width: 40px; height: 40px; border-radius: 50%;
  background: rgba(255,255,255,0.22);
  display: flex; align-items: center; justify-content: center;
  color: white; font-size: 18px;
  border: 2px solid rgba(255,255,255,0.35);
}
.saldo-label { color: rgba(255,255,255,0.75); font-size: 11px; font-weight: 500; letter-spacing: 0.5px; text-transform: uppercase; }
.saldo-value { color: white; font-size: 32px; font-weight: 700; letter-spacing: -1px; margin: 3px 0 14px; }
.stats-row { display: flex; gap: 10px; position: relative; z-index: 1; }
.stat-mini {
  flex: 1; background: rgba(255,255,255,0.15);
  border-radius: var(--radius-sm); padding: 9px 10px;
  backdrop-filter: blur(4px);
  border: 1px solid rgba(255,255,255,0.18);
  transition: transform var(--transition);
}
.stat-mini:active { transform: scale(0.97); }
.stat-mini-label { color: rgba(255,255,255,0.75); font-size: 10px; margin-bottom: 4px; display: flex; align-items: center; gap: 4px; }
.stat-mini-label i { font-size: 12px; }
.stat-mini-value { color: white; font-size: 13px; font-weight: 700; }

.home-body { padding: 16px; background: var(--bg); }
.section-label {
  font-size: 11px; font-weight: 700; color: var(--gray-500);
  text-transform: uppercase; letter-spacing: 0.8px;
  margin-bottom: 10px; margin-top: 6px;
  display: flex; justify-content: space-between; align-items: center;
}
.section-label a { font-size: 10px; color: var(--rose); font-weight: 600; text-transform: none; letter-spacing: 0; cursor: pointer; }

/* CARDS */
.card {
  background: var(--card); border-radius: var(--radius-md);
  padding: 12px 14px; margin-bottom: 8px;
  border: 1px solid rgba(233,30,140,0.07);
  box-shadow: var(--shadow-sm);
  transition: transform var(--transition), box-shadow var(--transition);
}
.card:active { transform: scale(0.99); }
.card-row { display: flex; align-items: center; gap: 11px; }

/* CATEGORY ICONS — minimalista, linha fina */
.cat-icon {
  width: 38px; height: 38px; border-radius: 11px;
  display: flex; align-items: center; justify-content: center;
  font-size: 17px; flex-shrink: 0;
  border: 1px solid transparent;
}
.ci-rose   { background: var(--rose-pale);   color: var(--rose);   border-color: var(--rose-soft); }
.ci-green  { background: var(--green-light);  color: var(--green);  border-color: rgba(26,138,90,0.15); }
.ci-red    { background: var(--red-light);    color: var(--red);    border-color: rgba(198,40,40,0.12); }
.ci-amber  { background: var(--amber-light);  color: var(--amber);  border-color: rgba(230,81,0,0.12); }
.ci-purple { background: #F3E8FF; color: #7C3AED; border-color: rgba(124,58,237,0.12); }
.ci-blue   { background: #EFF6FF; color: #1D4ED8; border-color: rgba(29,78,216,0.12); }

.card-info { flex: 1; min-width: 0; }
.card-name { font-size: 13.5px; font-weight: 600; color: var(--gray-900); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.card-sub { font-size: 11px; color: var(--gray-500); margin-top: 2px; }
.card-val { font-size: 13.5px; font-weight: 700; }
.val-neg { color: var(--red); }
.val-pos { color: var(--green); }

/* PROGRESS */
.meta-card { background: var(--card); border-radius: var(--radius-md); padding: 13px 14px; margin-bottom: 8px; border: 1px solid rgba(233,30,140,0.07); box-shadow: var(--shadow-sm); }
.meta-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 9px; }
.meta-name { font-size: 13px; font-weight: 600; color: var(--gray-900); display: flex; align-items: center; gap: 7px; }
.meta-name i { font-size: 15px; color: var(--rose); }
.meta-pct { font-size: 12px; font-weight: 700; color: var(--rose); }
.bar-bg { height: 5px; background: var(--gray-200); border-radius: 99px; overflow: hidden; }
.bar-fill { height: 100%; border-radius: 99px; background: linear-gradient(90deg, var(--rose), #F472B6); transition: width 0.8s cubic-bezier(0.4,0,0.2,1); }
.bar-fill.green { background: linear-gradient(90deg, var(--green), var(--green-mid)); }
.meta-vals { display: flex; justify-content: space-between; font-size: 11px; color: var(--gray-500); margin-top: 5px; }

/* ALERT */
.alert-card { background: #FFF9F0; border-radius: var(--radius-md); padding: 11px 14px; margin-bottom: 8px; border: 1px solid #FFE0B2; display: flex; align-items: center; gap: 10px; }
.alert-icon { color: var(--amber); font-size: 20px; flex-shrink: 0; }
.alert-info { flex: 1; }
.alert-name { font-size: 13px; font-weight: 600; color: var(--gray-900); }
.alert-sub { font-size: 11px; color: var(--amber); margin-top: 1px; }
.alert-val { font-size: 13px; font-weight: 700; color: var(--amber); }

/* ── CHAT ── */
.chat-header {
  background: var(--white); padding: 12px 16px;
  border-bottom: 1px solid var(--rose-soft);
  display: flex; align-items: center; gap: 11px; flex-shrink: 0;
  box-shadow: 0 2px 8px rgba(233,30,140,0.06);
}
.chat-avatar {
  width: 42px; height: 42px; border-radius: 50%;
  background: linear-gradient(135deg, var(--rose), #F472B6);
  display: flex; align-items: center; justify-content: center;
  color: white; font-size: 20px; flex-shrink: 0;
  box-shadow: 0 3px 10px rgba(233,30,140,0.3);
}
.chat-head-info h3 { font-size: 15px; font-weight: 700; color: var(--gray-900); }
.chat-head-info p { font-size: 11px; color: var(--green); display: flex; align-items: center; gap: 4px; }
.online-dot { width: 7px; height: 7px; border-radius: 50%; background: var(--green-mid); display: inline-block; }

.chat-body {
  flex: 1; overflow-y: auto; padding: 14px 14px 8px;
  background: var(--bg);
  display: flex; flex-direction: column; gap: 10px;
}
.chat-body::-webkit-scrollbar { display: none; }

.bubble-wrap { display: flex; flex-direction: column; animation: bubbleIn 0.3s cubic-bezier(0.34,1.56,0.64,1); }
.bubble-wrap.user { align-items: flex-end; }
.bubble-wrap.bot { align-items: flex-start; }
@keyframes bubbleIn {
  from { opacity: 0; transform: translateY(10px) scale(0.95); }
  to { opacity: 1; transform: translateY(0) scale(1); }
}

.bubble { max-width: 82%; padding: 10px 14px; border-radius: 18px; font-size: 13.5px; line-height: 1.55; }
.bubble.bot { background: var(--white); color: var(--gray-900); border: 1px solid var(--rose-soft); border-bottom-left-radius: 5px; }
.bubble.user { background: var(--rose); color: white; border-bottom-right-radius: 5px; box-shadow: 0 3px 12px rgba(233,30,140,0.28); }
.bubble-time { font-size: 10px; color: var(--gray-400); margin-top: 3px; padding: 0 4px; }

.confirm-box { background: var(--green-light); border-radius: 10px; padding: 8px 11px; margin-top: 8px; border: 1px solid rgba(30,138,90,0.2); }
.confirm-box.neg { background: var(--red-light); border-color: rgba(198,40,40,0.2); }
.confirm-box strong { font-size: 15px; font-weight: 700; color: var(--green); display: block; }
.confirm-box.neg strong { color: var(--red); }
.confirm-box span { font-size: 11px; color: var(--gray-500); }
.confirm-tag {
  display: inline-flex; align-items: center; gap: 4px; margin-top: 7px;
  background: var(--rose-pale); color: var(--rose);
  font-size: 10px; font-weight: 700; padding: 3px 9px;
  border-radius: 99px; letter-spacing: 0.2px;
}
.confirm-tag i { font-size: 12px; }

.typing-bubble { background: var(--white); border: 1px solid var(--rose-soft); border-radius: 18px; border-bottom-left-radius: 5px; padding: 12px 16px; display: flex; gap: 5px; align-items: center; }
.typing-dot { width: 7px; height: 7px; background: var(--rose-light); border-radius: 50%; animation: typingDot 1.2s infinite; }
.typing-dot:nth-child(2) { animation-delay: 0.2s; }
.typing-dot:nth-child(3) { animation-delay: 0.4s; }
@keyframes typingDot { 0%,80%,100% { transform: scale(0.8); opacity: 0.5; } 40% { transform: scale(1.1); opacity: 1; } }

.chat-suggestions { padding: 6px 14px 4px; background: var(--bg); display: flex; gap: 7px; overflow-x: auto; flex-shrink: 0; }
.chat-suggestions::-webkit-scrollbar { display: none; }
.suggestion-chip {
  white-space: nowrap; padding: 6px 12px;
  background: var(--white); border: 1px solid var(--rose-light);
  border-radius: 99px; font-size: 11.5px; color: var(--rose); font-weight: 500;
  cursor: pointer; transition: all 0.18s; flex-shrink: 0;
  display: flex; align-items: center; gap: 5px;
}
.suggestion-chip i { font-size: 13px; }
.suggestion-chip:active { background: var(--rose); color: white; transform: scale(0.97); }

.chat-input-area { padding: 8px 14px 12px; background: var(--white); border-top: 1px solid var(--rose-soft); flex-shrink: 0; display: flex; gap: 9px; align-items: flex-end; }
.chat-textarea { flex: 1; background: var(--bg); border: 1px solid var(--rose-light); border-radius: 22px; padding: 10px 16px; font-size: 13.5px; font-family: 'Inter',sans-serif; color: var(--gray-900); outline: none; resize: none; min-height: 42px; max-height: 100px; transition: border-color 0.18s; line-height: 1.4; }
.chat-textarea:focus { border-color: var(--rose); }
.chat-textarea::placeholder { color: var(--gray-400); }
.send-btn { width: 42px; height: 42px; border-radius: 50%; background: var(--rose); border: none; cursor: pointer; display: flex; align-items: center; justify-content: center; color: white; font-size: 17px; flex-shrink: 0; box-shadow: 0 3px 12px rgba(233,30,140,0.35); transition: all 0.18s; }
.send-btn:active { transform: scale(0.92); }
.send-btn:disabled { background: var(--gray-400); box-shadow: none; cursor: not-allowed; }

/* ── PAGES ── */
.page-header { background: var(--white); padding: 14px 16px 12px; border-bottom: 1px solid var(--rose-soft); flex-shrink: 0; }
.page-header h2 { font-size: 17px; font-weight: 700; color: var(--gray-900); display: flex; align-items: center; gap: 8px; }
.page-header h2 i { font-size: 18px; color: var(--rose); }
.page-header p { font-size: 12px; color: var(--gray-500); margin-top: 3px; padding-left: 26px; }
.filter-row { display: flex; gap: 7px; padding: 10px 16px 0; overflow-x: auto; flex-shrink: 0; }
.filter-row::-webkit-scrollbar { display: none; }
.chip { white-space: nowrap; padding: 5px 12px; border-radius: 99px; font-size: 11.5px; font-weight: 500; border: 1px solid var(--gray-200); color: var(--gray-500); background: var(--white); cursor: pointer; transition: all 0.18s; flex-shrink: 0; display: flex; align-items: center; gap: 5px; }
.chip i { font-size: 13px; }
.chip.active { background: var(--rose); color: white; border-color: var(--rose); }
.chip:active { transform: scale(0.96); }

.gastos-list { padding: 12px 16px; }
.cat-header { font-size: 11px; font-weight: 700; color: var(--gray-500); text-transform: uppercase; letter-spacing: 0.6px; margin-bottom: 8px; margin-top: 8px; padding-left: 2px; display: flex; justify-content: space-between; align-items: center; }
.cat-header-left { display: flex; align-items: center; gap: 6px; }
.cat-header i { font-size: 14px; }
.cat-total { font-weight: 700; color: var(--red); font-size: 12px; }
.empty-state { text-align: center; padding: 40px 20px; color: var(--gray-400); }
.empty-state i { font-size: 44px; display: block; margin-bottom: 10px; }
.empty-state p { font-size: 13px; line-height: 1.6; }

/* ── PARCELAS ── */
.parcela-card { background: var(--card); border-radius: var(--radius-md); padding: 13px 14px; margin-bottom: 8px; border: 1px solid rgba(233,30,140,0.07); box-shadow: var(--shadow-sm); }
.parcela-top { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 9px; }
.parcela-name-row { display: flex; align-items: center; gap: 8px; }
.parcela-name-row i { font-size: 16px; color: var(--rose); }
.parcela-name { font-size: 14px; font-weight: 600; color: var(--gray-900); }
.parcela-sub { font-size: 11px; color: var(--gray-500); margin-top: 2px; padding-left: 24px; }
.parcela-val { font-size: 14px; font-weight: 700; color: var(--rose); }
.parcela-progress { margin-bottom: 7px; }
.parcela-progress-meta { display: flex; justify-content: space-between; font-size: 11px; color: var(--gray-500); margin-bottom: 5px; }
.vence-pill { font-size: 11px; font-weight: 600; padding: 3px 10px; border-radius: 99px; display: inline-flex; align-items: center; gap: 4px; }
.vence-pill i { font-size: 11px; }
.vence-ok { background: var(--green-light); color: var(--green); }
.vence-warn { background: var(--amber-light); color: var(--amber); }
.vence-danger { background: var(--red-light); color: var(--red); }

/* ── METAS ── */
.meta-full-card { background: var(--card); border-radius: var(--radius-md); padding: 14px; margin-bottom: 10px; border: 1px solid rgba(233,30,140,0.07); box-shadow: var(--shadow-sm); }
.meta-full-top { display: flex; align-items: center; gap: 10px; margin-bottom: 10px; }
.meta-full-icon { width: 38px; height: 38px; border-radius: 11px; display: flex; align-items: center; justify-content: center; font-size: 18px; flex-shrink: 0; }
.meta-full-info h4 { font-size: 14px; font-weight: 600; color: var(--gray-900); }
.meta-full-info p { font-size: 11px; color: var(--gray-500); margin-top: 1px; }
.add-btn { width: 100%; padding: 12px; border-radius: var(--radius-md); border: 1.5px dashed var(--rose-light); background: var(--rose-pale); color: var(--rose); font-size: 13px; font-weight: 600; cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 7px; transition: all 0.18s; margin-top: 4px; }
.add-btn i { font-size: 16px; }
.add-btn:active { background: var(--rose); color: white; border-style: solid; }

/* ── BOTTOM NAV ── */
.bottom-nav { display: flex; background: var(--white); border-top: 1px solid var(--rose-soft); padding: 6px 0 16px; flex-shrink: 0; box-shadow: 0 -4px 16px rgba(233,30,140,0.08); }
.nav-btn { flex: 1; display: flex; flex-direction: column; align-items: center; gap: 3px; cursor: pointer; padding: 6px 0; background: none; border: none; position: relative; transition: transform var(--transition); }
.nav-btn:active { transform: scale(0.88); }
.nav-btn i { font-size: 22px; color: var(--gray-400); transition: color var(--transition); }
.nav-btn span { font-size: 9.5px; color: var(--gray-400); font-weight: 500; transition: color var(--transition); }
.nav-btn.active i { color: var(--rose); }
.nav-btn.active span { color: var(--rose); }
.nav-indicator { position: absolute; top: 0; left: 50%; transform: translateX(-50%); width: 20px; height: 3px; background: var(--rose); border-radius: 0 0 3px 3px; opacity: 0; transition: opacity var(--transition); }
.nav-btn.active .nav-indicator { opacity: 1; }

/* FAB */
.fab { position: absolute; bottom: 82px; right: 16px; width: 50px; height: 50px; border-radius: 50%; background: var(--rose); border: none; cursor: pointer; display: flex; align-items: center; justify-content: center; color: white; font-size: 22px; box-shadow: 0 4px 16px rgba(233,30,140,0.4); transition: all 0.2s; z-index: 10; }
.fab:active { transform: scale(0.92) rotate(45deg); }

/* MODAL */
.modal-overlay { position: absolute; inset: 0; background: rgba(42,31,39,0.5); display: flex; align-items: flex-end; justify-content: center; opacity: 0; pointer-events: none; transition: opacity var(--transition); z-index: 100; backdrop-filter: blur(3px); }
.modal-overlay.open { opacity: 1; pointer-events: all; }
.modal-sheet { width: 100%; background: var(--white); border-radius: 24px 24px 0 0; padding: 20px 20px 32px; transform: translateY(100%); transition: transform 0.3s cubic-bezier(0.4,0,0.2,1); }
.modal-overlay.open .modal-sheet { transform: translateY(0); }
.modal-handle { width: 36px; height: 4px; background: var(--gray-200); border-radius: 99px; margin: 0 auto 16px; }
.modal-title { font-size: 17px; font-weight: 700; color: var(--gray-900); margin-bottom: 16px; }
.form-group { margin-bottom: 14px; }
.form-label { font-size: 12px; font-weight: 600; color: var(--gray-500); margin-bottom: 5px; display: block; text-transform: uppercase; letter-spacing: 0.4px; }
.form-input, .form-select { width: 100%; padding: 11px 14px; border: 1.5px solid var(--gray-200); border-radius: var(--radius-sm); font-size: 14px; font-family: 'Inter',sans-serif; color: var(--gray-900); outline: none; background: var(--bg); transition: border-color 0.18s; }
.form-input:focus, .form-select:focus { border-color: var(--rose); }
.type-btns { display: flex; gap: 8px; }
.type-btn { flex: 1; padding: 10px; border-radius: var(--radius-sm); border: 1.5px solid var(--gray-200); background: var(--bg); font-size: 13px; font-weight: 600; cursor: pointer; transition: all 0.18s; display: flex; align-items: center; justify-content: center; gap: 6px; }
.type-btn i { font-size: 16px; }
.type-btn.selected-neg { border-color: var(--red); color: var(--red); background: var(--red-light); }
.type-btn.selected-pos { border-color: var(--green); color: var(--green); background: var(--green-light); }
.btn-primary { width: 100%; padding: 14px; background: var(--rose); border: none; border-radius: var(--radius-md); color: white; font-size: 15px; font-weight: 700; cursor: pointer; transition: all 0.18s; box-shadow: 0 4px 14px rgba(233,30,140,0.3); }
.btn-primary:active { transform: scale(0.98); }

/* TOAST */
.toast { position: absolute; top: 70px; left: 16px; right: 16px; background: var(--gray-900); color: white; padding: 12px 16px; border-radius: var(--radius-sm); font-size: 13px; font-weight: 500; display: flex; align-items: center; gap: 9px; box-shadow: 0 6px 20px rgba(0,0,0,0.2); z-index: 200; opacity: 0; transform: translateY(-10px); transition: all 0.25s cubic-bezier(0.4,0,0.2,1); pointer-events: none; }
.toast.show { opacity: 1; transform: translateY(0); }
.toast i { font-size: 18px; color: var(--green-mid); }

/* LOADING */
.loading-screen { position: absolute; inset: 0; background: var(--rose); display: flex; flex-direction: column; align-items: center; justify-content: center; z-index: 300; transition: opacity 0.5s; gap: 16px; }
.loading-screen.gone { opacity: 0; pointer-events: none; }
.loading-logo { font-size: 36px; font-weight: 800; color: white; letter-spacing: -1px; }
.loading-sub { font-size: 13px; color: rgba(255,255,255,0.75); display: flex; align-items: center; gap: 7px; }
.loading-sub i { font-size: 16px; }
.loading-bar-bg { width: 140px; height: 4px; background: rgba(255,255,255,0.25); border-radius: 99px; overflow: hidden; margin-top: 8px; }
.loading-bar-fill { height: 100%; background: white; border-radius: 99px; width: 0; transition: width 1.8s ease; }
</style>
</head>
<body>

<div class="shell" id="app">

  <!-- LOADING -->
  <div class="loading-screen" id="loading">
    <div class="loading-logo">fina.</div>
    <div class="loading-sub"><i class="ti ti-sparkles"></i> suas finanças com carinho</div>
    <div class="loading-bar-bg"><div class="loading-bar-fill" id="loadBar"></div></div>
  </div>

  <!-- TOAST -->
  <div class="toast" id="toast">
    <i class="ti ti-circle-check"></i>
    <span id="toastMsg">Registrado!</span>
  </div>

  <!-- STATUS BAR -->
  <div class="status-bar">
    <span id="statusTime">9:41</span>
    <div class="notch"><div class="notch-cam"></div><div class="notch-mic"></div></div>
    <div class="status-icons">
      <i class="ti ti-signal-3g"></i>
      <i class="ti ti-wifi"></i>
      <i class="ti ti-battery-3"></i>
    </div>
  </div>

  <!-- SCREENS -->
  <div class="screens">

    <!-- HOME -->
    <div class="screen active" id="screen-home">
      <div class="home-header">
        <div class="home-top">
          <div>
            <div class="home-greeting">Olá,</div>
            <div class="home-name" id="home-name">Bianca</div>
          </div>
          <div class="avatar-sm"><i class="ti ti-user"></i></div>
        </div>
        <div class="saldo-label">Saldo disponível</div>
        <div class="saldo-value" id="home-saldo">R$ 0,00</div>
        <div class="stats-row">
          <div class="stat-mini">
            <div class="stat-mini-label"><i class="ti ti-arrow-down-circle"></i> Entradas</div>
            <div class="stat-mini-value" id="home-entradas">R$ 0</div>
          </div>
          <div class="stat-mini">
            <div class="stat-mini-label"><i class="ti ti-arrow-up-circle"></i> Gastos</div>
            <div class="stat-mini-value" id="home-gastos">R$ 0</div>
          </div>
          <div class="stat-mini">
            <div class="stat-mini-label"><i class="ti ti-credit-card"></i> Parcelas</div>
            <div class="stat-mini-value" id="home-parcelas">R$ 0</div>
          </div>
        </div>
      </div>

      <div class="scroll-area">
        <div class="home-body">
          <div id="home-alerts-section"></div>
          <div class="section-label">Metas <a onclick="switchScreen('metas')">ver todas <i class="ti ti-arrow-right" style="font-size:10px;vertical-align:middle;"></i></a></div>
          <div id="home-metas"></div>
          <div class="section-label" style="margin-top:14px;">Últimas movimentações <a onclick="switchScreen('gastos')">ver todas <i class="ti ti-arrow-right" style="font-size:10px;vertical-align:middle;"></i></a></div>
          <div id="home-recentes"></div>
        </div>
      </div>
    </div>

    <!-- CHAT -->
    <div class="screen" id="screen-chat">
      <div class="chat-header">
        <div class="chat-avatar"><i class="ti ti-sparkles"></i></div>
        <div class="chat-head-info">
          <h3>Fina</h3>
          <p><span class="online-dot"></span> Online agora</p>
        </div>
        <i class="ti ti-dots" style="margin-left:auto;font-size:20px;color:var(--gray-400);cursor:pointer;"></i>
      </div>
      <div class="chat-body" id="chatBody"></div>
      <div class="chat-suggestions" id="chatSuggestions">
        <div class="suggestion-chip" onclick="fillSuggestion('Gastei R$50 no iFood hoje')"><i class="ti ti-bike"></i> iFood</div>
        <div class="suggestion-chip" onclick="fillSuggestion('Comprei skincare por R$89')"><i class="ti ti-droplet"></i> Skincare</div>
        <div class="suggestion-chip" onclick="fillSuggestion('Recebi R$500 de freela')"><i class="ti ti-coin"></i> Entrada</div>
        <div class="suggestion-chip" onclick="fillSuggestion('Fiz compra de R$120 na Shein parcelado em 3x')"><i class="ti ti-shopping-bag"></i> Shein</div>
        <div class="suggestion-chip" onclick="fillSuggestion('Quanto gastei esse mês?')"><i class="ti ti-chart-bar"></i> Resumo</div>
        <div class="suggestion-chip" onclick="fillSuggestion('Quero criar uma meta de R$1000')"><i class="ti ti-target"></i> Meta</div>
      </div>
      <div class="chat-input-area">
        <textarea class="chat-textarea" id="chatInput" placeholder="Ex: gastei R$30 na Shopee hoje..." rows="1"></textarea>
        <button class="send-btn" id="sendBtn" onclick="sendMessage()">
          <i class="ti ti-send"></i>
        </button>
      </div>
    </div>

    <!-- GASTOS -->
    <div class="screen" id="screen-gastos">
      <div class="page-header">
        <h2><i class="ti ti-chart-pie-2"></i> Gastos</h2>
        <p id="gastos-subtitle">carregando...</p>
      </div>
      <div class="filter-row" id="gastosFilter">
        <div class="chip active" onclick="filterGastos('todos',this)"><i class="ti ti-layout-grid"></i> Todos</div>
        <div class="chip" onclick="filterGastos('maquiagem',this)"><i class="ti ti-palette"></i> Maquiagem</div>
        <div class="chip" onclick="filterGastos('skincare',this)"><i class="ti ti-droplet"></i> Skincare</div>
        <div class="chip" onclick="filterGastos('beleza',this)"><i class="ti ti-scissors"></i> Beleza</div>
        <div class="chip" onclick="filterGastos('cuidados',this)"><i class="ti ti-heart"></i> Cuidados pessoais</div>
        <div class="chip" onclick="filterGastos('farmacia',this)"><i class="ti ti-first-aid-kit"></i> Farmácia</div>
        <div class="chip" onclick="filterGastos('saude',this)"><i class="ti ti-pill"></i> Saúde</div>
        <div class="chip" onclick="filterGastos('transporte',this)"><i class="ti ti-car"></i> Transporte</div>
        <div class="chip" onclick="filterGastos('delivery',this)"><i class="ti ti-bike"></i> Delivery</div>
        <div class="chip" onclick="filterGastos('shopee',this)"><i class="ti ti-package"></i> Shopee</div>
        <div class="chip" onclick="filterGastos('shein',this)"><i class="ti ti-shopping-bag"></i> Shein</div>
        <div class="chip" onclick="filterGastos('feira',this)"><i class="ti ti-building-store"></i> Feira</div>
        <div class="chip" onclick="filterGastos('outros',this)"><i class="ti ti-dots-circle-horizontal"></i> Outros</div>
      </div>
      <div class="scroll-area">
        <div class="gastos-list" id="gastosList"></div>
      </div>
      <button class="fab" onclick="openModal('gasto')" title="Adicionar">
        <i class="ti ti-plus"></i>
      </button>
    </div>

    <!-- PARCELAS -->
    <div class="screen" id="screen-parcelas">
      <div class="page-header">
        <h2><i class="ti ti-credit-card"></i> Parcelas</h2>
        <p id="parcelas-subtitle">Compras parceladas</p>
      </div>
      <div class="scroll-area">
        <div style="padding:12px 16px;" id="parcelasList"></div>
      </div>
      <button class="fab" onclick="openModal('parcela')" title="Adicionar parcela">
        <i class="ti ti-plus"></i>
      </button>
    </div>

    <!-- METAS -->
    <div class="screen" id="screen-metas">
      <div class="page-header">
        <h2><i class="ti ti-target"></i> Metas & Dívidas</h2>
        <p>Seus objetivos financeiros</p>
      </div>
      <div class="scroll-area">
        <div style="padding:12px 16px;" id="metasList"></div>
      </div>
      <button class="fab" onclick="openModal('meta')" title="Nova meta">
        <i class="ti ti-plus"></i>
      </button>
    </div>

  </div>

  <!-- BOTTOM NAV -->
  <nav class="bottom-nav">
    <button class="nav-btn active" id="nav-home" onclick="switchScreen('home')">
      <div class="nav-indicator"></div>
      <i class="ti ti-home-2"></i>
      <span>Início</span>
    </button>
    <button class="nav-btn" id="nav-chat" onclick="switchScreen('chat')">
      <div class="nav-indicator"></div>
      <i class="ti ti-message-circle-2"></i>
      <span>Chat</span>
    </button>
    <button class="nav-btn" id="nav-gastos" onclick="switchScreen('gastos')">
      <div class="nav-indicator"></div>
      <i class="ti ti-chart-pie-2"></i>
      <span>Gastos</span>
    </button>
    <button class="nav-btn" id="nav-parcelas" onclick="switchScreen('parcelas')">
      <div class="nav-indicator"></div>
      <i class="ti ti-credit-card"></i>
      <span>Parcelas</span>
    </button>
    <button class="nav-btn" id="nav-metas" onclick="switchScreen('metas')">
      <div class="nav-indicator"></div>
      <i class="ti ti-target"></i>
      <span>Metas</span>
    </button>
  </nav>

  <!-- MODAL GASTO -->
  <div class="modal-overlay" id="modalGasto" onclick="closeModalClick(event,'modalGasto')">
    <div class="modal-sheet">
      <div class="modal-handle"></div>
      <div class="modal-title">Nova movimentação</div>
      <div class="form-group">
        <label class="form-label">Tipo</label>
        <div class="type-btns">
          <button class="type-btn selected-neg" id="typeNeg" onclick="selectType('neg')"><i class="ti ti-minus"></i> Gasto</button>
          <button class="type-btn" id="typePos" onclick="selectType('pos')"><i class="ti ti-plus"></i> Entrada</button>
        </div>
      </div>
      <div class="form-group">
        <label class="form-label">Descrição</label>
        <input class="form-input" id="formDesc" placeholder="Ex: Skincare vitamina C"/>
      </div>
      <div class="form-group">
        <label class="form-label">Valor (R$)</label>
        <input class="form-input" id="formVal" type="number" placeholder="0,00" step="0.01"/>
      </div>
      <div class="form-group" id="formCatGroup">
        <label class="form-label">Categoria</label>
        <select class="form-select" id="formCat">
          <option value="maquiagem">Maquiagem</option>
          <option value="skincare">Skincare</option>
          <option value="beleza">Beleza (salão, estética)</option>
          <option value="cuidados">Cuidados pessoais</option>
          <option value="farmacia">Farmácia</option>
          <option value="saude">Saúde / Médico</option>
          <option value="transporte">Transporte (Uber, gasolina)</option>
          <option value="delivery">iFood / Delivery</option>
          <option value="shopee">Shopee</option>
          <option value="shein">Shein</option>
          <option value="feira">Feira do mês</option>
          <option value="outros">Outros</option>
        </select>
      </div>
      <button class="btn-primary" onclick="saveGasto()">Registrar</button>
    </div>
  </div>

  <!-- MODAL PARCELA -->
  <div class="modal-overlay" id="modalParcela" onclick="closeModalClick(event,'modalParcela')">
    <div class="modal-sheet">
      <div class="modal-handle"></div>
      <div class="modal-title">Nova parcela</div>
      <div class="form-group">
        <label class="form-label">Descrição</label>
        <input class="form-input" id="pDesc" placeholder="Ex: Shopee — kit skincare"/>
      </div>
      <div class="form-group">
        <label class="form-label">Valor total (R$)</label>
        <input class="form-input" id="pTotal" type="number" placeholder="0,00" step="0.01"/>
      </div>
      <div class="form-group">
        <label class="form-label">Número de parcelas</label>
        <input class="form-input" id="pQtd" type="number" placeholder="Ex: 6" min="2"/>
      </div>
      <div class="form-group">
        <label class="form-label">Dia de vencimento</label>
        <input class="form-input" id="pDia" type="number" placeholder="Ex: 15" min="1" max="31"/>
      </div>
      <div class="form-group">
        <label class="form-label">Cartão / local</label>
        <select class="form-select" id="pCartao">
          <option value="Shopee">Shopee</option>
          <option value="Shein">Shein</option>
          <option value="Nubank">Nubank</option>
          <option value="Itaú">Itaú</option>
          <option value="Outro">Outro</option>
        </select>
      </div>
      <button class="btn-primary" onclick="saveParcela()">Registrar parcela</button>
    </div>
  </div>

  <!-- MODAL META -->
  <div class="modal-overlay" id="modalMeta" onclick="closeModalClick(event,'modalMeta')">
    <div class="modal-sheet">
      <div class="modal-handle"></div>
      <div class="modal-title">Nova meta</div>
      <div class="form-group">
        <label class="form-label">Tipo</label>
        <select class="form-select" id="mTipo">
          <option value="meta">Meta de economia</option>
          <option value="divida">Dívida a pagar</option>
        </select>
      </div>
      <div class="form-group">
        <label class="form-label">Descrição</label>
        <input class="form-input" id="mDesc" placeholder="Ex: Reserva de emergência"/>
      </div>
      <div class="form-group">
        <label class="form-label">Valor objetivo (R$)</label>
        <input class="form-input" id="mTotal" type="number" placeholder="0,00" step="0.01"/>
      </div>
      <div class="form-group">
        <label class="form-label">Valor atual acumulado (R$)</label>
        <input class="form-input" id="mAtual" type="number" placeholder="0,00" step="0.01"/>
      </div>
      <button class="btn-primary" onclick="saveMeta()">Criar meta</button>
    </div>
  </div>

</div>

<script>
const STORE_KEY = "fina_v5";

let state = {
  gastos: [],
  parcelas: [],
  metas: [],
  chatHistory: [],
  currentFilter: 'todos',
  currentScreen: 'home',
  modalType: 'neg'
};

function saveState() { try { localStorage.setItem(STORE_KEY, JSON.stringify(state)); } catch(e){} }
function loadState() {
  try { const d = localStorage.getItem(STORE_KEY); if (d) { const p = JSON.parse(d); state = { ...state, ...p }; } } catch(e) {}
}

window.onload = () => {
  loadState();
  updateClock();
  setInterval(updateClock, 30000);
  const bar = document.getElementById('loadBar');
  setTimeout(() => { bar.style.width = '100%'; }, 100);
  setTimeout(() => {
    document.getElementById('loading').classList.add('gone');
    renderAll();
    if (state.chatHistory.length === 0) initChat();
    else restoreChat();
  }, 2200);
};

function updateClock() {
  const n = new Date();
  document.getElementById('statusTime').textContent =
    n.getHours().toString().padStart(2,'0') + ':' + n.getMinutes().toString().padStart(2,'0');
}

function fmt(v) {
  return 'R$ ' + Number(v).toLocaleString('pt-BR', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
}
function nowFull() { return new Date().toLocaleDateString('pt-BR',{day:'2-digit',month:'short'}); }

function switchScreen(name) {
  const prev = document.getElementById('screen-' + state.currentScreen);
  prev.classList.remove('active');
  prev.classList.add('exit');
  setTimeout(() => prev.classList.remove('exit'), 300);
  document.getElementById('screen-' + name).classList.add('active');
  document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
  const btn = document.getElementById('nav-' + name);
  if (btn) btn.classList.add('active');
  state.currentScreen = name;
  renderAll();
}

function renderAll() { renderHome(); renderGastos(); renderParcelas(); renderMetas(); }

function calcSaldo() {
  const ent = state.gastos.filter(g => g.tipo === 'pos').reduce((a,g) => a + g.valor, 0);
  const gas = state.gastos.filter(g => g.tipo === 'neg').reduce((a,g) => a + g.valor, 0);
  const par = state.parcelas.reduce((a,p) => a + (p.total / p.qtd), 0);
  return { saldo: ent - gas - par, entradas: ent, gastos: gas, parcelas: par };
}

// Ícones Tabler por categoria
function catInfo(cat) {
  const m = {
    maquiagem:  { ci:'ci-rose',   icon:'ti-palette',                label:'Maquiagem' },
    skincare:   { ci:'ci-rose',   icon:'ti-droplet',                label:'Skincare' },
    beleza:     { ci:'ci-rose',   icon:'ti-scissors',               label:'Beleza' },
    cuidados:   { ci:'ci-purple', icon:'ti-heart',                  label:'Cuidados pessoais' },
    farmacia:   { ci:'ci-purple', icon:'ti-first-aid-kit',          label:'Farmácia' },
    saude:      { ci:'ci-purple', icon:'ti-pill',                   label:'Saúde' },
    transporte: { ci:'ci-blue',   icon:'ti-car',                    label:'Transporte' },
    delivery:   { ci:'ci-amber',  icon:'ti-bike',                   label:'Delivery' },
    shopee:     { ci:'ci-blue',   icon:'ti-package',                label:'Shopee' },
    shein:      { ci:'ci-rose',   icon:'ti-shopping-bag',           label:'Shein' },
    feira:      { ci:'ci-green',  icon:'ti-building-store',         label:'Feira' },
    entrada:    { ci:'ci-green',  icon:'ti-coin',                   label:'Entrada' },
    outros:     { ci:'ci-rose',   icon:'ti-dots-circle-horizontal', label:'Outros' },
  };
  return m[cat] || m['outros'];
}

function renderHome() {
  const { saldo, entradas, gastos, parcelas } = calcSaldo();
  document.getElementById('home-saldo').textContent = fmt(saldo);
  document.getElementById('home-entradas').textContent = fmt(entradas).replace('R$ ','R$');
  document.getElementById('home-gastos').textContent = fmt(gastos).replace('R$ ','R$');
  document.getElementById('home-parcelas').textContent = fmt(parcelas).replace('R$ ','R$');

  const today = new Date().getDate();
  const alerts = state.parcelas.filter(p => { const diff = p.dia - today; return diff >= 0 && diff <= 5; });
  const alertsEl = document.getElementById('home-alerts-section');
  if (alerts.length > 0) {
    alertsEl.innerHTML = `<div class="section-label"><span style="display:flex;align-items:center;gap:5px;"><i class="ti ti-bell-ringing" style="font-size:12px;color:var(--amber);"></i> Vencimentos próximos</span></div>` +
      alerts.map(p => {
        const diff = p.dia - today;
        const label = diff === 0 ? 'Vence hoje!' : `Vence em ${diff} dia${diff>1?'s':''}`;
        return `<div class="alert-card"><i class="ti ti-bell-ringing alert-icon"></i><div class="alert-info"><div class="alert-name">${p.desc}</div><div class="alert-sub">${label}</div></div><div class="alert-val">${fmt(p.total/p.qtd)}</div></div>`;
      }).join('');
  } else { alertsEl.innerHTML = ''; }

  const metasEl = document.getElementById('home-metas');
  if (state.metas.length === 0) {
    metasEl.innerHTML = `<div class="empty-state" style="padding:14px 0;"><i class="ti ti-target" style="font-size:30px;color:var(--rose-light);"></i><p style="margin-top:6px;">Nenhuma meta ainda.<br><a onclick="switchScreen('metas')" style="color:var(--rose);font-weight:600;cursor:pointer;">Criar primeira meta</a></p></div>`;
  } else {
    metasEl.innerHTML = state.metas.slice(0,2).map(m => {
      const pct = Math.min(100, Math.round((m.atual / m.total) * 100));
      const icon = m.tipo === 'divida' ? 'ti-receipt-2' : 'ti-target';
      return `<div class="meta-card">
        <div class="meta-top"><span class="meta-name"><i class="ti ${icon}"></i>${m.desc}</span><span class="meta-pct">${pct}%</span></div>
        <div class="bar-bg"><div class="bar-fill ${m.tipo==='divida'?'':'green'}" style="width:${pct}%"></div></div>
        <div class="meta-vals"><span>${fmt(m.atual)}</span><span>${fmt(m.total)}</span></div>
      </div>`;
    }).join('');
  }

  const recentEl = document.getElementById('home-recentes');
  const recentes = [...state.gastos].reverse().slice(0,5);
  if (recentes.length === 0) {
    recentEl.innerHTML = `<div class="empty-state" style="padding:14px 0;"><i class="ti ti-message-circle-2" style="font-size:30px;color:var(--rose-light);"></i><p style="margin-top:6px;">Nenhuma movimentação ainda.<br>Fale com a Fina no Chat!</p></div>`;
  } else {
    recentEl.innerHTML = recentes.map(g => {
      const info = catInfo(g.cat || (g.tipo==='pos'?'entrada':'outros'));
      return `<div class="card"><div class="card-row">
        <div class="cat-icon ${info.ci}"><i class="ti ${info.icon}"></i></div>
        <div class="card-info"><div class="card-name">${g.desc}</div><div class="card-sub">${g.data}</div></div>
        <div class="card-val ${g.tipo==='pos'?'val-pos':'val-neg'}">${g.tipo==='pos'?'+':'-'} ${fmt(g.valor)}</div>
      </div></div>`;
    }).join('');
  }
}

function filterGastos(filter, el) {
  state.currentFilter = filter;
  document.querySelectorAll('.chip').forEach(c => c.classList.remove('active'));
  el.classList.add('active');
  renderGastos();
}

function renderGastos() {
  const gastos = state.gastos.filter(g => g.tipo === 'neg');
  const filtered = state.currentFilter === 'todos' ? gastos : gastos.filter(g => g.cat === state.currentFilter);
  const list = document.getElementById('gastosList');
  const total = filtered.reduce((a,g) => a + g.valor, 0);
  const mes = new Date().toLocaleDateString('pt-BR',{month:'long',year:'numeric'});
  document.getElementById('gastos-subtitle').textContent = `${mes} · Total: ${fmt(total)}`;
  if (filtered.length === 0) {
    list.innerHTML = `<div class="empty-state"><i class="ti ti-shopping-cart-off"></i><p>Nenhum gasto nessa categoria.<br>Toque no + para adicionar.</p></div>`;
    return;
  }
  const groups = {};
  filtered.forEach(g => { if (!groups[g.cat]) groups[g.cat] = []; groups[g.cat].push(g); });
  list.innerHTML = Object.entries(groups).map(([cat, items]) => {
    const info = catInfo(cat);
    const catTotal = items.reduce((a,g) => a + g.valor, 0);
    return `<div class="cat-header"><span class="cat-header-left"><i class="ti ${info.icon}"></i>${info.label}</span><span class="cat-total">- ${fmt(catTotal)}</span></div>` +
      [...items].reverse().map(g =>
        `<div class="card" data-id="${g.id}"><div class="card-row">
          <div class="cat-icon ${info.ci}"><i class="ti ${info.icon}"></i></div>
          <div class="card-info"><div class="card-name">${g.desc}</div><div class="card-sub">${g.data}</div></div>
          <div>
            <div class="card-val val-neg">- ${fmt(g.valor)}</div>
            <div style="text-align:right;margin-top:3px;"><button onclick="deleteGasto('${g.id}')" style="background:none;border:none;color:var(--gray-400);cursor:pointer;font-size:15px;padding:0;"><i class="ti ti-trash"></i></button></div>
          </div>
        </div></div>`
      ).join('');
  }).join('');
}

function deleteGasto(id) {
  state.gastos = state.gastos.filter(g => g.id !== id);
  saveState(); renderAll();
  showToast('Removido com sucesso!');
}

function renderParcelas() {
  const list = document.getElementById('parcelasList');
  if (state.parcelas.length === 0) {
    list.innerHTML = `<div class="empty-state"><i class="ti ti-credit-card-off"></i><p>Nenhuma parcela cadastrada.<br>Toque no + para adicionar.</p></div>`;
    document.getElementById('parcelas-subtitle').textContent = 'Nenhuma parcela';
    return;
  }
  const today = new Date().getDate();
  const totalMes = state.parcelas.reduce((a,p) => a + p.total/p.qtd, 0);
  document.getElementById('parcelas-subtitle').textContent = `Total mensal: ${fmt(totalMes)}`;
  list.innerHTML = state.parcelas.map(p => {
    const paga = p.paga || 1;
    const pct = Math.round((paga / p.qtd) * 100);
    const diff = p.dia - today;
    let venceClass = 'vence-ok', venceTxt = `Vence dia ${p.dia}`, venceIcon = 'ti-circle-check';
    if (diff < 0) { venceClass='vence-danger'; venceTxt='Vencida!'; venceIcon='ti-alert-circle'; }
    else if (diff <= 2) { venceClass='vence-danger'; venceTxt=diff===0?'Vence hoje!':`Vence em ${diff} dia${diff>1?'s':''}`; venceIcon='ti-alert-circle'; }
    else if (diff <= 5) { venceClass='vence-warn'; venceTxt=`Vence em ${diff} dias`; venceIcon='ti-clock'; }
    return `<div class="parcela-card">
      <div class="parcela-top">
        <div>
          <div class="parcela-name-row"><i class="ti ti-credit-card"></i><div class="parcela-name">${p.desc}</div></div>
          <div class="parcela-sub">${p.qtd}x de ${fmt(p.total/p.qtd)} · ${p.cartao}</div>
        </div>
        <div class="parcela-val">${fmt(p.total/p.qtd)}/mês</div>
      </div>
      <div class="parcela-progress">
        <div class="parcela-progress-meta"><span>Parcela ${paga} de ${p.qtd}</span><span>${pct}%</span></div>
        <div class="bar-bg"><div class="bar-fill" style="width:${pct}%"></div></div>
      </div>
      <div style="display:flex;justify-content:space-between;align-items:center;margin-top:8px;">
        <span class="vence-pill ${venceClass}"><i class="ti ${venceIcon}"></i>${venceTxt}</span>
        <div style="display:flex;gap:8px;">
          <button onclick="pagarParcela('${p.id}')" style="background:var(--green-light);color:var(--green);border:none;border-radius:99px;padding:4px 12px;font-size:11px;font-weight:600;cursor:pointer;display:flex;align-items:center;gap:4px;"><i class="ti ti-check" style="font-size:12px;"></i>Pagar</button>
          <button onclick="deleteParcela('${p.id}')" style="background:none;border:none;color:var(--gray-400);cursor:pointer;font-size:16px;"><i class="ti ti-trash"></i></button>
        </div>
      </div>
    </div>`;
  }).join('');
}

function pagarParcela(id) {
  const p = state.parcelas.find(x => x.id===id);
  if (!p) return;
  p.paga = (p.paga || 1) + 1;
  if (p.paga > p.qtd) { state.parcelas = state.parcelas.filter(x => x.id!==id); showToast('Parcela quitada!'); }
  else { showToast(`Parcela ${p.paga-1}/${p.qtd} paga!`); }
  saveState(); renderParcelas();
}

function deleteParcela(id) {
  state.parcelas = state.parcelas.filter(p => p.id !== id);
  saveState(); renderParcelas();
  showToast('Removido!');
}

function renderMetas() {
  const list = document.getElementById('metasList');
  if (state.metas.length === 0) {
    list.innerHTML = `<div class="empty-state"><i class="ti ti-target-off"></i><p>Nenhuma meta definida ainda.<br>Crie sua primeira meta financeira!</p></div>
      <button class="add-btn" onclick="openModal('meta')"><i class="ti ti-plus"></i> Criar minha primeira meta</button>`;
    return;
  }
  list.innerHTML = state.metas.map(m => {
    const pct = Math.min(100, Math.round((m.atual / m.total) * 100));
    const isDiv = m.tipo === 'divida';
    const icon = isDiv ? 'ti-receipt-2' : 'ti-target';
    return `<div class="meta-full-card">
      <div class="meta-full-top">
        <div class="meta-full-icon ${isDiv ? 'ci-red' : 'ci-green'}"><i class="ti ${icon}"></i></div>
        <div class="meta-full-info">
          <h4>${m.desc}</h4>
          <p>${isDiv ? 'Dívida' : 'Meta de economia'} · ${pct}% ${isDiv?'pago':'guardado'}</p>
        </div>
        <button onclick="deleteMeta('${m.id}')" style="background:none;border:none;color:var(--gray-400);cursor:pointer;font-size:18px;margin-left:auto;"><i class="ti ti-trash"></i></button>
      </div>
      <div class="parcela-progress-meta" style="margin-bottom:5px;font-size:12px;color:var(--gray-500);">
        <span>${isDiv?'Pago':'Guardado'}: ${fmt(m.atual)}</span><span>Total: ${fmt(m.total)}</span>
      </div>
      <div class="bar-bg"><div class="bar-fill ${isDiv ? '' : 'green'}" style="width:${pct}%"></div></div>
      <div style="margin-top:10px;display:flex;gap:7px;">
        <input type="number" placeholder="Adicionar valor..." id="add_${m.id}" style="flex:1;padding:9px 12px;border:1.5px solid var(--gray-200);border-radius:var(--radius-sm);font-size:13px;font-family:Inter,sans-serif;outline:none;color:var(--gray-900);background:var(--bg);" oninput="this.style.borderColor='var(--rose)'"/>
        <button onclick="addToMeta('${m.id}')" style="padding:9px 16px;background:var(--rose);color:white;border:none;border-radius:var(--radius-sm);font-size:13px;font-weight:600;cursor:pointer;display:flex;align-items:center;gap:5px;"><i class="ti ti-plus" style="font-size:14px;"></i></button>
      </div>
    </div>`;
  }).join('') + `<button class="add-btn" onclick="openModal('meta')"><i class="ti ti-plus"></i> Nova meta ou dívida</button>`;
}

function addToMeta(id) {
  const inp = document.getElementById('add_'+id);
  const val = parseFloat(inp.value);
  if (!val || val <= 0) return;
  const m = state.metas.find(x => x.id===id);
  m.atual = Math.min(m.total, m.atual + val);
  if (m.atual >= m.total) showToast('Meta conquistada!');
  else showToast('Progresso atualizado!');
  inp.value = '';
  saveState(); renderMetas(); renderHome();
}

function deleteMeta(id) {
  state.metas = state.metas.filter(m => m.id !== id);
  saveState(); renderMetas(); renderHome();
  showToast('Removido!');
}

function openModal(type) {
  document.getElementById(type==='gasto'?'modalGasto':type==='parcela'?'modalParcela':'modalMeta').classList.add('open');
}
function closeModal(id) { document.getElementById(id).classList.remove('open'); }
function closeModalClick(e, id) { if (e.target.classList.contains('modal-overlay')) closeModal(id); }

function selectType(t) {
  state.modalType = t;
  document.getElementById('typeNeg').className = 'type-btn' + (t==='neg'?' selected-neg':'');
  document.getElementById('typePos').className = 'type-btn' + (t==='pos'?' selected-pos':'');
  document.getElementById('formCatGroup').style.display = t==='neg' ? 'block' : 'none';
}

function uid() { return Math.random().toString(36).slice(2); }

function saveGasto() {
  const desc = document.getElementById('formDesc').value.trim();
  const val = parseFloat(document.getElementById('formVal').value);
  const cat = document.getElementById('formCat').value;
  if (!desc || !val || val <= 0) { showToast('Preencha descrição e valor!'); return; }
  state.gastos.push({ id: uid(), desc, valor: val, cat: state.modalType==='pos'?'entrada':cat, tipo: state.modalType, data: nowFull() });
  document.getElementById('formDesc').value = '';
  document.getElementById('formVal').value = '';
  closeModal('modalGasto');
  saveState(); renderAll();
  showToast(state.modalType==='pos'?'Entrada registrada!':'Gasto registrado!');
}

function saveParcela() {
  const desc = document.getElementById('pDesc').value.trim();
  const total = parseFloat(document.getElementById('pTotal').value);
  const qtd = parseInt(document.getElementById('pQtd').value);
  const dia = parseInt(document.getElementById('pDia').value);
  const cartao = document.getElementById('pCartao').value;
  if (!desc || !total || !qtd || !dia) { showToast('Preencha todos os campos!'); return; }
  state.parcelas.push({ id: uid(), desc, total, qtd, dia, cartao, paga: 1 });
  ['pDesc','pTotal','pQtd','pDia'].forEach(id => document.getElementById(id).value = '');
  closeModal('modalParcela');
  saveState(); renderAll();
  showToast('Parcela cadastrada!');
}

function saveMeta() {
  const tipo = document.getElementById('mTipo').value;
  const desc = document.getElementById('mDesc').value.trim();
  const total = parseFloat(document.getElementById('mTotal').value);
  const atual = parseFloat(document.getElementById('mAtual').value) || 0;
  if (!desc || !total) { showToast('Preencha descrição e valor!'); return; }
  state.metas.push({ id: uid(), tipo, desc, total, atual });
  ['mDesc','mTotal','mAtual'].forEach(id => document.getElementById(id).value = '');
  closeModal('modalMeta');
  saveState(); renderAll();
  showToast('Meta criada!');
}

function showToast(msg) {
  const t = document.getElementById('toast');
  document.getElementById('toastMsg').textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2600);
}

const SYSTEM_PROMPT = `Você é a Fina, assistente financeira virtual criada especialmente para mulheres. Você é empática, acolhedora e sem julgamentos. Conversa como uma amiga próxima que entende de dinheiro.

Quando identificar uma transação financeira na mensagem, responda amigavelmente E inclua ao final um bloco como este:

<TRANSACAO>
{"tipo":"neg","valor":50,"desc":"iFood","cat":"delivery"}
</TRANSACAO>

Tipos de cat: maquiagem, skincare, beleza, cuidados, farmacia, saude, transporte, delivery, shopee, shein, feira, outros, entrada
tipo: "neg" para gasto, "pos" para entrada

Se for parcelado, inclua também:
<PARCELA>
{"desc":"descrição","total":300,"qtd":3,"dia":15,"cartao":"Nubank"}
</PARCELA>

Se não houver transação, responda normalmente como amiga. Use linguagem informal em português brasileiro.`;

function initChat() {
  addBotBubble('Oi! Sou a Fina, sua assistente financeira pessoal.\n\nMe conta tudo que rolou com seu dinheiro — gastou algo? Recebeu? É só me falar como numa conversa normal!\n\nEx: "Gastei R$48 no iFood hoje" ou "Recebi R$800 de freela"');
  state.chatHistory = [{ role: 'assistant', content: 'Oi! Sou a Fina. Me conta o que aconteceu com seu dinheiro hoje!' }];
  saveState();
}

function restoreChat() {
  const messages = state.chatHistory.slice(-20);
  document.getElementById('chatBody').innerHTML = '';
  messages.forEach(m => {
    if (m.role === 'assistant') addBotBubble(m.display || m.content, false);
    else addUserBubble(m.content, false);
  });
  document.getElementById('chatBody').scrollTop = 99999;
}

function addBotBubble(text, animate=true) {
  const bod = document.getElementById('chatBody');
  const wrap = document.createElement('div');
  wrap.className = 'bubble-wrap bot';
  if (!animate) wrap.style.animation = 'none';
  const clean = text.replace(/<TRANSACAO>[\s\S]*?<\/TRANSACAO>/g,'').replace(/<PARCELA>[\s\S]*?<\/PARCELA>/g,'').replace(/\*\*(.*?)\*\*/g,'<strong>$1</strong>').trim();
  wrap.innerHTML = `<div class="bubble bot">${clean.replace(/\n/g,'<br>')}</div><div class="bubble-time">${new Date().toLocaleTimeString('pt-BR',{hour:'2-digit',minute:'2-digit'})}</div>`;
  bod.appendChild(wrap);
  if (animate) bod.scrollTop = bod.scrollHeight;
}

function addUserBubble(text, animate=true) {
  const bod = document.getElementById('chatBody');
  const wrap = document.createElement('div');
  wrap.className = 'bubble-wrap user';
  if (!animate) wrap.style.animation = 'none';
  wrap.innerHTML = `<div class="bubble user">${text}</div><div class="bubble-time">${new Date().toLocaleTimeString('pt-BR',{hour:'2-digit',minute:'2-digit'})}</div>`;
  bod.appendChild(wrap);
  if (animate) bod.scrollTop = bod.scrollHeight;
}

function addConfirmBubble(data) {
  const bod = document.getElementById('chatBody');
  const wrap = document.createElement('div');
  wrap.className = 'bubble-wrap bot';
  const isPos = data.tipo === 'pos';
  const info = catInfo(data.cat);
  wrap.innerHTML = `<div class="bubble bot">
    <div class="confirm-box ${isPos?'':'neg'}">
      <strong>${isPos?'+ ':'- '}R$ ${Number(data.valor).toLocaleString('pt-BR',{minimumFractionDigits:2,maximumFractionDigits:2})}</strong>
      <span>${data.desc}</span>
    </div>
    <span class="confirm-tag"><i class="ti ${info.icon}"></i>${info.label}</span>
  </div>`;
  bod.appendChild(wrap);
  bod.scrollTop = bod.scrollHeight;
}

function showTyping() {
  const bod = document.getElementById('chatBody');
  const el = document.createElement('div');
  el.className = 'bubble-wrap bot'; el.id = 'typing';
  el.innerHTML = `<div class="typing-bubble"><div class="typing-dot"></div><div class="typing-dot"></div><div class="typing-dot"></div></div>`;
  bod.appendChild(el);
  bod.scrollTop = bod.scrollHeight;
}

function hideTyping() { const el = document.getElementById('typing'); if (el) el.remove(); }

function fillSuggestion(text) {
  document.getElementById('chatInput').value = text;
  document.getElementById('chatInput').focus();
}

function buildSummaryContext() {
  const { saldo, entradas, gastos } = calcSaldo();
  return `\n[DADOS: Saldo: R$${saldo.toFixed(2)}, Entradas: R$${entradas.toFixed(2)}, Gastos: R$${gastos.toFixed(2)}, Parcelas: ${state.parcelas.length}, Metas: ${state.metas.length}]`;
}

async function sendMessage() {
  const inp = document.getElementById('chatInput');
  const text = inp.value.trim();
  if (!text) return;
  inp.value = ''; inp.style.height = '42px';
  addUserBubble(text);
  state.chatHistory.push({ role: 'user', content: text });
  document.getElementById('sendBtn').disabled = true;
  showTyping();

  const messages = state.chatHistory.slice(-12).map(m => ({ role: m.role, content: m.content }));
  messages[messages.length-1].content += buildSummaryContext();

  try {
    const res = await fetch('https://api.anthropic.com/v1/messages', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ model: 'claude-sonnet-4-6', max_tokens: 1000, system: SYSTEM_PROMPT, messages })
    });
    const data = await res.json();
    hideTyping();
    const reply = data.content?.[0]?.text || 'Ops, não consegui processar. Tenta de novo!';
    const transMatch = reply.match(/<TRANSACAO>([\s\S]*?)<\/TRANSACAO>/);
    const parcelaMatch = reply.match(/<PARCELA>([\s\S]*?)<\/PARCELA>/);
    addBotBubble(reply);
    state.chatHistory.push({ role: 'assistant', content: reply, display: reply });
    if (transMatch) {
      try {
        const t = JSON.parse(transMatch[1].trim());
        state.gastos.push({ id: uid(), desc: t.desc, valor: t.valor, cat: t.cat, tipo: t.tipo, data: nowFull() });
        addConfirmBubble(t);
        showToast(t.tipo==='pos'?'Entrada registrada!':'Gasto registrado!');
        renderAll();
      } catch(e) {}
    }
    if (parcelaMatch) {
      try {
        const p = JSON.parse(parcelaMatch[1].trim());
        state.parcelas.push({ id: uid(), desc: p.desc, total: p.total, qtd: p.qtd, dia: p.dia||15, cartao: p.cartao||'Outro', paga: 1 });
        showToast('Parcela cadastrada!');
        renderAll();
      } catch(e) {}
    }
    saveState();
  } catch(e) {
    hideTyping();
    addBotBubble('Ops, tive um probleminha pra me conectar. Tenta de novo em instantes!');
  }
  document.getElementById('sendBtn').disabled = false;
  document.getElementById('chatBody').scrollTop = 99999;
}

document.getElementById('chatInput').addEventListener('input', function() {
  this.style.height = '42px';
  this.style.height = Math.min(this.scrollHeight, 100) + 'px';
});
document.getElementById('chatInput').addEventListener('keydown', function(e) {
  if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); sendMessage(); }
});
</script>
</body>
</html>
