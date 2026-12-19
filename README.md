<!DOCTYPE html>
<html lang="en" data-theme="gold">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>VEDRI AI - Custom Edition</title>
  <style>
    :root, [data-theme="gold"] {
      --bg: #050506;
      --bg-glow-1: rgba(212, 175, 55, 0.14);
      --bg-glow-2: rgba(212, 175, 55, 0.06);
      --header-bg: linear-gradient(180deg, rgba(5, 5, 6, 0.94) 0%, rgba(5, 5, 6, 0) 100%);
      --surface: rgba(18, 16, 14, 0.88);
      --surface-2: rgba(28, 24, 18, 0.94);
      --nav-bg: rgba(14, 12, 10, 0.95);
      --dropdown-bg: #14120e;
      --accent: #d4af37;
      --accent-light: #f6e29c;
      --accent-dark: #8a6d1c;
      --accent-glow: rgba(212, 175, 55, 0.30);
      --border: rgba(212, 175, 55, 0.20);
      --border-strong: rgba(212, 175, 55, 0.48);
      --text: #f7f4eb;
      --muted: #9a9280;
      --on-accent: #0b0904;
      --switch-bg: #27231b;
      --switch-knob: #9a9280;
      --input-bg: rgba(255, 255, 255, 0.04);
      --green: #3ddc84;
      --splash-bg: radial-gradient(circle at 50% 45%, rgba(212, 175, 55, 0.18) 0%, #050506 72%);
      --splash-ring: rgba(212, 175, 55, 0.36);
      --splash-card: #120f0b;
    }

    [data-theme="black"] {
      --bg: #000000;
      --bg-glow-1: rgba(255, 255, 255, 0.08);
      --bg-glow-2: rgba(255, 255, 255, 0.03);
      --header-bg: linear-gradient(180deg, rgba(0, 0, 0, 0.94) 0%, rgba(0, 0, 0, 0) 100%);
      --surface: rgba(16, 16, 18, 0.92);
      --surface-2: rgba(28, 28, 32, 0.96);
      --nav-bg: rgba(12, 12, 14, 0.95);
      --dropdown-bg: #141417;
      --accent: #e5e5ea;
      --accent-light: #ffffff;
      --accent-dark: #636366;
      --accent-glow: rgba(255, 255, 255, 0.22);
      --border: rgba(255, 255, 255, 0.14);
      --border-strong: rgba(255, 255, 255, 0.38);
      --text: #ffffff;
      --muted: #8e8e93;
      --on-accent: #000000;
      --switch-bg: #222225;
      --switch-knob: #8e8e93;
      --input-bg: rgba(255, 255, 255, 0.05);
      --green: #30d158;
      --splash-bg: radial-gradient(circle at 50% 45%, rgba(255, 255, 255, 0.10) 0%, #000000 72%);
      --splash-ring: rgba(255, 255, 255, 0.26);
      --splash-card: #101013;
    }

    [data-theme="white"] {
      --bg: #f6f4ef;
      --bg-glow-1: rgba(79, 70, 229, 0.09);
      --bg-glow-2: rgba(168, 85, 247, 0.06);
      --header-bg: linear-gradient(180deg, rgba(246, 244, 239, 0.94) 0%, rgba(246, 244, 239, 0) 100%);
      --surface: rgba(255, 255, 255, 0.88);
      --surface-2: rgba(241, 245, 249, 0.96);
      --nav-bg: rgba(255, 255, 255, 0.92);
      --dropdown-bg: #ffffff;
      --accent: #4f46e5;
      --accent-light: #6366f1;
      --accent-dark: #3730a3;
      --accent-glow: rgba(79, 70, 229, 0.22);
      --border: rgba(79, 70, 229, 0.14);
      --border-strong: rgba(79, 70, 229, 0.35);
      --text: #1e293b;
      --muted: #64748b;
      --on-accent: #ffffff;
      --switch-bg: #cbd5e1;
      --switch-knob: #ffffff;
      --input-bg: rgba(79, 70, 229, 0.04);
      --green: #16a34a;
      --splash-bg: radial-gradient(circle at 50% 45%, rgba(79, 70, 229, 0.12) 0%, #f6f4ef 74%);
      --splash-ring: rgba(79, 70, 229, 0.30);
      --splash-card: #ffffff;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }

    body {
      min-height: 100dvh;
      background-color: var(--bg);
      background-image:
        radial-gradient(circle at 50% 18%, var(--bg-glow-1) 0%, transparent 55%),
        radial-gradient(circle at 80% 75%, var(--bg-glow-2) 0%, transparent 45%);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      display: flex;
      flex-direction: column;
      overflow-x: hidden;
      padding-bottom: 112px;
      transition: background-color 0.25s ease, color 0.25s ease;
    }

    .splash-screen {
      position: fixed; inset: 0; z-index: 120;
      background-color: var(--bg);
      background-image: var(--splash-bg);
      opacity: 1;
      display: flex; flex-direction: column; align-items: center; justify-content: center;
      gap: 18px;
      transition: opacity 0.45s ease, visibility 0.45s ease;
    }
    .splash-screen.hide { opacity: 0; visibility: hidden; pointer-events: none; }
    .splash-screen.done { display: none; }
    .splash-stage {
      position: relative; width: 188px; height: 188px;
      display: grid; place-items: center;
      animation: splashPop 0.7s cubic-bezier(.18,.89,.32,1.15) forwards;
    }
    .splash-dashed-ring {
      position: absolute; inset: 8px; border-radius: 50%;
      border: 1.5px dashed var(--splash-ring);
      animation: ringSpin 14s linear infinite;
    }
    @keyframes ringSpin { to { transform: rotate(360deg); } }
    #splashOrbCanvas {
      position: absolute; inset: 0; z-index: 1; width: 188px; height: 188px; display: block;
      opacity: 0.34;
    }
    .splash-logo-badge {
      position: relative; z-index: 3; width: 78px; height: 78px; border-radius: 24px;
      background: var(--splash-card);
      border: 1.5px solid var(--border-strong);
      box-shadow: 0 14px 36px var(--accent-glow);
      display: grid; place-items: center;
    }
    .splash-logo-badge svg { width: 52px; height: 52px; stroke: none !important; }
    .splash-title { position: relative; z-index: 3; font-size: 1.85rem; font-weight: 800; letter-spacing: 0.24em; color: var(--text); }
    .splash-title span { color: var(--accent); }
    .splash-sub { position: relative; z-index: 3; font-size: 0.68rem; letter-spacing: 0.30em; text-transform: uppercase; color: var(--muted); }
    .splash-bar { position: relative; z-index: 3; width: 150px; height: 2px; border-radius: 999px; background: var(--border); overflow: hidden; }
    .splash-bar::after { content: ""; display: block; height: 100%; width: 48%; background: linear-gradient(90deg, var(--accent), var(--accent-light)); border-radius: 999px; animation: splashSweep 1.25s ease-in-out infinite; }
    @keyframes splashPop { 0% { transform: scale(0.82) translateY(10px); opacity: 0; } 100% { transform: scale(1) translateY(0); opacity: 1; } }
    @keyframes splashSweep { 0% { transform: translateX(-110%); } 100% { transform: translateX(310%); } }

    .auth-screen {
      display: none; position: fixed; inset: 0; z-index: 90;
      background-color: var(--bg);
      background-image:
        radial-gradient(ellipse 85% 55% at 50% 0%, var(--bg-glow-1) 0%, transparent 65%),
        linear-gradient(180deg, var(--surface-2) 0%, var(--bg) 100%);
      padding: 28px 22px; align-items: center; justify-content: center; overflow-y: auto;
    }
    .auth-screen.active { display: flex; }
    .auth-card {
      position: relative; z-index: 2; width: 100%; max-width: 420px;
      background: var(--surface);
      border: 1px solid var(--border-strong);
      box-shadow: 0 28px 80px rgba(0, 0, 0, 0.45);
      border-radius: 28px; padding: 28px 22px; backdrop-filter: blur(22px);
      display: flex; flex-direction: column; gap: 16px; animation: fadeIn 0.35s ease;
    }
    .auth-head { text-align: center; display: flex; flex-direction: column; align-items: center; gap: 8px; }
    .auth-logo-box { width: 74px; height: 74px; border-radius: 22px; background: var(--surface-2); border: 1px solid var(--border-strong); box-shadow: 0 12px 32px var(--accent-glow); display: grid; place-items: center; }
    .auth-logo-box svg { width: 52px; height: 52px; stroke: none !important; }
    .auth-head h2 { font-size: 1.5rem; letter-spacing: 0.18em; font-weight: 800; color: var(--text); }
    .auth-head h2 span { color: var(--accent); }
    .auth-head p { font-size: 0.82rem; color: var(--muted); }
    .google-btn {
      width: 100%; padding: 13px 14px; border-radius: 14px; border: 1px solid var(--border);
      background: var(--input-bg); color: var(--text); font-weight: 700; font-size: 0.9rem;
      display: flex; align-items: center; justify-content: center; gap: 10px; cursor: pointer;
    }
    .divider { display: flex; align-items: center; gap: 10px; color: var(--muted); font-size: 0.7rem; text-transform: uppercase; letter-spacing: 0.14em; }
    .divider::before, .divider::after { content: ""; flex: 1; height: 1px; background: var(--border); }
    .auth-form { display: flex; flex-direction: column; gap: 12px; }
    .auth-error { font-size: 0.78rem; color: #ff5563; min-height: 18px; }
    .auth-footer-row { display: flex; justify-content: space-between; align-items: center; gap: 10px; }
    .link-btn { background: none; border: none; color: var(--accent-light); font-size: 0.78rem; font-weight: 600; cursor: pointer; }

    header { position: sticky; top: 0; z-index: 10; display: flex; align-items: center; justify-content: space-between; padding: 16px 20px; background: var(--header-bg); backdrop-filter: blur(8px); }
    .brand { display: flex; align-items: center; gap: 11px; }
    .brand-mark { width: 40px; height: 40px; border-radius: 12px; background: var(--surface-2); border: 1px solid var(--border-strong); display: grid; place-items: center; overflow: hidden; box-shadow: 0 4px 16px var(--accent-glow); }
    .vedri-logo { width: 30px; height: 30px; stroke: none !important; }
    .vedri-dot { animation: vedriAssemble 4s cubic-bezier(.2, .8, .2, 1) infinite; }
    @keyframes vedriAssemble { 0% { transform: translateY(-7px); opacity: 0.3; } 22%, 100% { transform: translateY(0); opacity: 1; } }
    .brand-name { font-weight: 800; font-size: 1.05rem; letter-spacing: 0.14em; }
    .brand-name span { color: var(--accent); }
    .brand-tag { font-size: 0.65rem; color: var(--accent-light); letter-spacing: 0.16em; text-transform: uppercase; opacity: 0.9; }

    .status-badge { display: flex; align-items: center; gap: 7px; padding: 7px 12px; border-radius: 999px; background: var(--surface); border: 1px solid var(--border); font-size: 0.72rem; color: var(--accent-light); letter-spacing: 0.06em; }
    .dot { width: 7px; height: 7px; border-radius: 50%; background: var(--green); box-shadow: 0 0 8px var(--green); }

    .view { display: none; width: 100%; max-width: 480px; margin: 0 auto; padding: 8px 20px 16px; flex: 1; flex-direction: column; gap: 18px; animation: fadeIn 0.22s ease; }
    .view.active { display: flex; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }

    .greeting { text-align: center; margin-top: 2px; }
    .greeting h1 { font-size: 1.35rem; font-weight: 700; }
    .greeting p { margin-top: 4px; font-size: 0.84rem; color: var(--muted); }

    .hero-orb-section { display: flex; flex-direction: column; align-items: center; padding: 12px 0 42px; margin-bottom: 12px; }
    .orb-stage { position: relative; width: 210px; height: 210px; display: grid; place-items: center; cursor: pointer; }
    #heroOrbCanvas { width: 210px; height: 210px; display: block; }
    .orb-name-label { margin-top: 4px; font-size: 0.72rem; letter-spacing: 0.18em; text-transform: uppercase; color: var(--muted); font-weight: 600; }
    .orb-status { margin-top: 4px; font-size: 0.8rem; letter-spacing: 0.14em; text-transform: uppercase; color: var(--accent-light); font-weight: 700; }

    .command-bar { margin-top: 10px; display: flex; align-items: center; gap: 10px; background: var(--surface); border: 1px solid var(--border); border-radius: 999px; padding: 6px 6px 6px 18px; backdrop-filter: blur(12px); }
    .command-bar:focus-within { border-color: var(--accent); box-shadow: 0 0 0 3px var(--accent-glow); }
    .command-bar input { flex: 1; background: transparent; border: none; outline: none; color: var(--text); font-size: 0.94rem; }
    .command-bar input::placeholder { color: var(--muted); }
    .send-btn { width: 42px; height: 42px; border-radius: 50%; border: none; background: linear-gradient(135deg, var(--accent-light), var(--accent)); color: var(--on-accent); display: grid; place-items: center; cursor: pointer; }

    .section-label { margin-top: 4px; font-size: 0.72rem; text-transform: uppercase; letter-spacing: 0.14em; color: var(--muted); margin-bottom: -8px; }
    .quick-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; }
    .q-card { background: var(--surface); border: 1px solid var(--border); border-radius: 18px; padding: 15px; display: flex; flex-direction: column; gap: 8px; text-align: left; color: var(--text); cursor: pointer; backdrop-filter: blur(10px); }
    .q-card:hover { border-color: var(--border-strong); background: var(--surface-2); }
    .q-icon { width: 34px; height: 34px; border-radius: 10px; background: var(--bg-glow-1); border: 1px solid var(--border); color: var(--accent-light); display: grid; place-items: center; }
    .q-card strong { font-size: 0.9rem; font-weight: 600; }
    .q-card span { font-size: 0.74rem; color: var(--muted); line-height: 1.3; }

    .panel { background: var(--surface); border: 1px solid var(--border); border-radius: 20px; overflow: visible; backdrop-filter: blur(12px); box-shadow: 0 6px 22px rgba(0, 0, 0, 0.06); }
    .panel-title { padding: 14px 18px 8px; font-size: 0.74rem; text-transform: uppercase; letter-spacing: 0.14em; color: var(--accent-light); font-weight: 600; display: flex; justify-content: space-between; align-items: center; }
    .list-row { display: flex; align-items: center; justify-content: space-between; gap: 12px; padding: 14px 18px; border-top: 1px solid var(--border); }
    .list-row:first-of-type { border-top: none; }
    .row-left { display: flex; align-items: center; gap: 12px; min-width: 0; }
    .row-icon { width: 36px; height: 36px; border-radius: 11px; background: var(--bg-glow-1); color: var(--accent-light); display: grid; place-items: center; flex-shrink: 0; }
    .row-text { min-width: 0; }
    .row-text strong { display: block; font-size: 0.9rem; font-weight: 600; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
    .row-text small { display: block; font-size: 0.74rem; color: var(--muted); margin-top: 2px; line-height: 1.4; }
    .clickable-row { cursor: pointer; transition: background 0.2s; border-radius: 20px; }
    .clickable-row:hover { background: var(--surface-2); }

    .icon-action {
      width: 34px; height: 34px; border-radius: 999px;
      border: 1px solid var(--border-strong); background: var(--bg-glow-1);
      color: var(--accent-light); display: grid; place-items: center; flex-shrink: 0;
    }

    .creator-card { padding: 16px 18px; display: flex; align-items: center; justify-content: space-between; gap: 12px; }
    .creator-meta small { display: block; font-size: 0.68rem; letter-spacing: 0.14em; text-transform: uppercase; color: var(--muted); }
    .creator-meta strong { display: block; margin-top: 3px; font-size: 1.08rem; letter-spacing: 0.08em; color: var(--accent-light); }

    .tools-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; }
    .tool-card { background: var(--surface); border: 1px solid var(--border); border-radius: 18px; padding: 16px 15px; display: flex; flex-direction: column; gap: 8px; text-align: left; color: var(--text); cursor: pointer; }
    .tool-card:hover { border-color: var(--border-strong); background: var(--surface-2); transform: translateY(-1px); }
    .tool-card .q-icon { width: 34px; height: 34px; border-radius: 10px; background: var(--bg-glow-1); border: 1px solid var(--border); color: var(--accent-light); display: grid; place-items: center; }
    .tool-card strong { font-size: 0.94rem; font-weight: 700; }
    .tool-card span { font-size: 0.75rem; color: var(--muted); line-height: 1.38; }

    .workspace-box { padding: 4px 18px 18px; display: flex; flex-direction: column; gap: 12px; }
    .workspace-textarea { width: 100%; min-height: 92px; padding: 12px 14px; border-radius: 14px; border: 1px solid var(--border); background: var(--input-bg); color: var(--text); font-size: 0.88rem; resize: vertical; outline: none; font-family: inherit; }
    .workspace-output { padding: 12px 14px; border-radius: 14px; border: 1px solid var(--border); background: var(--bg); color: var(--accent-light); font-size: 0.8rem; line-height: 1.45; white-space: pre-wrap; min-height: 64px; }

    .theme-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; padding: 6px 18px 16px; }
    .theme-chip { border: 1px solid var(--border); background: var(--input-bg); border-radius: 14px; padding: 10px 8px; display: flex; flex-direction: column; align-items: center; gap: 7px; color: var(--text); font-size: 0.76rem; font-weight: 600; cursor: pointer; }
    .theme-chip.active { border-color: var(--accent); box-shadow: 0 0 0 2px var(--accent-glow); }
    .swatch { width: 26px; height: 26px; border-radius: 50%; border: 2px solid rgba(128,128,128,0.28); }
    .swatch.gold { background: linear-gradient(135deg, #f6e29c, #d4af37, #1c1912); }
    .swatch.black { background: linear-gradient(135deg, #ffffff, #3a3a3c, #000000); }
    .swatch.white { background: linear-gradient(135deg, #ffffff, #818cf8, #4f46e5); }

    .modal-backdrop { display: none; position: fixed; inset: 0; z-index: 60; background: rgba(0, 0, 0, 0.72); backdrop-filter: blur(8px); align-items: flex-end; justify-content: center; padding: 12px; }
    .modal-backdrop.open { display: flex; }
    .modal-sheet { width: 100%; max-width: 480px; max-height: 82dvh; background: var(--dropdown-bg); border: 1px solid var(--border-strong); border-radius: 26px; display: flex; flex-direction: column; overflow: hidden; }
    .modal-header { display: flex; align-items: center; justify-content: space-between; padding: 16px 18px; border-bottom: 1px solid var(--border); }
    .modal-header strong { font-size: 0.95rem; letter-spacing: 0.08em; text-transform: uppercase; color: var(--accent-light); }
    .close-btn { width: 34px; height: 34px; border-radius: 10px; border: 1px solid var(--border); background: var(--input-bg); color: var(--text); display: grid; place-items: center; cursor: pointer; }
    .orb-gallery { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; padding: 14px; overflow-y: auto; }
    .orb-card { border: 1px solid var(--border); background: var(--surface); border-radius: 16px; padding: 10px 8px; display: flex; flex-direction: column; align-items: center; gap: 6px; cursor: pointer; color: var(--text); }
    .orb-card.active { border-color: var(--accent); box-shadow: 0 0 0 2px var(--accent-glow); background: var(--surface-2); }
    .orb-card canvas { width: 88px; height: 88px; display: block; }
    .orb-card span { font-size: 0.72rem; font-weight: 600; color: var(--muted); text-align: center; }
    .orb-card.active span { color: var(--accent-light); }

    .api-form { padding: 4px 18px 16px; display: flex; flex-direction: column; gap: 12px; }
    .field label { display: block; font-size: 0.72rem; color: var(--muted); margin-bottom: 6px; letter-spacing: 0.06em; text-transform: uppercase; }
    .field input { width: 100%; padding: 11px 13px; border-radius: 12px; border: 1px solid rgba(255,255,255,0.12); background: rgba(255,255,255,0.04); color: var(--text); font-size: 0.88rem; outline: none; }
    .field input:focus { border-color: var(--accent); }

    .custom-select { position: relative; }
    .select-trigger { width: 100%; padding: 11px 13px; border-radius: 12px; border: 1px solid var(--border); background: var(--input-bg); color: var(--text); font-size: 0.88rem; font-weight: 500; display: flex; align-items: center; justify-content: space-between; cursor: pointer; }
    .select-menu { display: none; position: absolute; left: 0; right: 0; top: calc(100% + 6px); z-index: 40; background: var(--dropdown-bg); border: 1px solid var(--border-strong); border-radius: 14px; overflow: hidden; }
    .select-menu.open { display: block; }
    .select-option { width: 100%; padding: 12px 14px; border: none; background: transparent; color: var(--text); font-size: 0.88rem; text-align: left; display: flex; align-items: center; justify-content: space-between; cursor: pointer; border-top: 1px solid var(--border); }
    .select-option:first-child { border-top: none; }
    .select-option.selected { background: var(--bg-glow-1); color: var(--accent-light); font-weight: 600; }
    .radio-dot { width: 14px; height: 14px; border-radius: 50%; border: 2px solid var(--border-strong); display: grid; place-items: center; }
    .select-option.selected .radio-dot { border-color: var(--accent); }
    .select-option.selected .radio-dot::after { content: ""; width: 6px; height: 6px; border-radius: 50%; background: var(--accent); }

    .api-actions { display: flex; align-items: center; justify-content: space-between; gap: 10px; }
    .save-btn { flex: 1; padding: 12px 14px; border-radius: 12px; border: none; background: linear-gradient(135deg, var(--accent-light), var(--accent)); color: var(--on-accent); font-weight: 700; font-size: 0.86rem; cursor: pointer; }

    .switch { position: relative; width: 44px; height: 24px; flex-shrink: 0; }
    .switch input { opacity: 0; width: 0; height: 0; }
    .slider { position: absolute; inset: 0; border-radius: 999px; background: var(--switch-bg); border: 1px solid var(--border); cursor: pointer; transition: 0.2s; }
    .slider::before { content: ""; position: absolute; width: 18px; height: 18px; left: 2px; top: 2px; border-radius: 50%; background: var(--switch-knob); transition: 0.2s; }
    .switch input:checked + .slider { background: var(--accent-glow); border-color: var(--accent); }
    .switch input:checked + .slider::before { transform: translateX(20px); background: var(--accent-light); }

    .pill-btn { padding: 6px 12px; border-radius: 999px; border: 1px solid var(--border-strong); background: var(--bg-glow-1); color: var(--accent-light); font-size: 0.74rem; font-weight: 600; cursor: pointer; }

    .history-list { max-height: 220px; overflow-y: auto; }
    .about-toggle {
      width: 100%;
      background: transparent;
      border: none;
      padding: 15px 18px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      cursor: pointer;
      color: var(--accent-light);
    }
    .about-chevron {
      width: 30px;
      height: 30px;
      border-radius: 999px;
      border: 1px solid var(--border-strong);
      background: var(--bg-glow-1);
      display: grid;
      place-items: center;
      transition: transform 0.2s ease;
    }
    .about-toggle[aria-expanded="true"] .about-chevron {
      transform: rotate(90deg);
    }
    .about-copy { padding: 12px 18px 16px; border-top: 1px solid var(--border); display: flex; flex-direction: column; gap: 8px; }
    .about-copy[hidden] { display: none; }
    .about-copy p { font-size: 0.82rem; line-height: 1.55; color: var(--muted); }
    .about-copy strong { color: var(--accent-light); }
    .copyright-note { text-align: center; font-size: 0.74rem; color: var(--muted); padding: 6px 10px 4px; letter-spacing: 0.04em; }

    .bottom-nav-wrap { position: fixed; left: 0; right: 0; bottom: 0; z-index: 30; padding: 0 12px 14px; display: flex; justify-content: center; pointer-events: none; }
    nav.bottom-nav { pointer-events: auto; position: relative; width: 100%; max-width: 460px; height: 70px; background: var(--nav-bg); backdrop-filter: blur(18px); border: 1px solid var(--border); border-radius: 26px; display: grid; grid-template-columns: repeat(5, 1fr); align-items: center; }
    .nav-item { background: none; border: none; color: var(--muted); display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 4px; font-size: 0.68rem; font-weight: 500; cursor: pointer; height: 100%; }
    .nav-item.active { color: var(--accent-light); }
    .nav-live-slot { position: relative; display: flex; flex-direction: column; align-items: center; justify-content: flex-end; height: 100%; padding-bottom: 7px; cursor: pointer; background: none; border: none; color: var(--accent-light); }
    .nav-live-orb { position: absolute; top: -28px; width: 66px; height: 66px; border-radius: 50%; background: var(--bg); border: 3px solid var(--accent); display: grid; place-items: center; color: var(--accent-light); overflow: hidden; }
    #miniOrbCanvas { position: absolute; inset: 0; width: 100%; height: 100%; pointer-events: none; opacity: 0.9; }
    .nav-live-orb svg { position: relative; z-index: 2; width: 24px; height: 24px; stroke: #ffffff; filter: drop-shadow(0 1px 4px rgba(0,0,0,0.85)); }
    [data-theme="white"] .nav-live-orb svg { stroke: var(--accent-dark); }
    .nav-live-slot.listening .nav-live-orb { transform: scale(1.08); }
    .nav-live-label { font-size: 0.65rem; font-weight: 700; letter-spacing: 0.12em; color: var(--accent-light); }

    .ui-svg { width: 20px; height: 20px; stroke: currentColor; fill: none; stroke-width: 1.9; stroke-linecap: round; stroke-linejoin: round; }
  </style>
</head>
<body>

  <div class="splash-screen" id="splashScreen" aria-hidden="true">
    <div class="splash-stage">
      <div class="splash-dashed-ring"></div>
      <canvas id="splashOrbCanvas" width="376" height="376"></canvas>
      <div class="splash-logo-badge">
        <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="splashGrad" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#f6e29c" />
              <stop offset="100%" stop-color="#d4af37" />
            </linearGradient>
          </defs>
          <path d="M5 18H36L72 85L56 110Z" fill="url(#splashGrad)" stroke="none" />
          <path d="M54 110L82 57H112L82 110Z" fill="url(#splashGrad)" stroke="none" />
          <path class="vedri-dot" d="M95 18H120L116 43H83Z" fill="url(#splashGrad)" stroke="none" />
        </svg>
      </div>
    </div>
    <div class="splash-title">VEDR<span>I</span> AI</div>
    <div class="splash-sub">Beyond Intelligence</div>
    <div class="splash-bar"></div>
  </div>

  <div class="auth-screen" id="authScreen">
    <div class="auth-card">
      <div class="auth-head">
        <div class="auth-logo-box">
          <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <linearGradient id="authGrad" x1="0" y1="0" x2="1" y2="1">
                <stop offset="0%" stop-color="#f6e29c" />
                <stop offset="100%" stop-color="#d4af37" />
              </linearGradient>
            </defs>
            <path d="M5 18H36L72 85L56 110Z" fill="url(#authGrad)" stroke="none" />
            <path d="M54 110L82 57H112L82 110Z" fill="url(#authGrad)" stroke="none" />
            <path class="vedri-dot" d="M95 18H120L116 43H83Z" fill="url(#authGrad)" stroke="none" />
          </svg>
        </div>
        <h2>VEDR<span>I</span> AI</h2>
        <p>Sign in to access your AI workspace &amp; history</p>
      </div>

      <button type="button" class="google-btn" id="googleLoginBtn">
        <svg viewBox="0 0 24 24" style="width:18px;height:18px;fill:currentColor;stroke:none;">
          <path d="M21.35 11.1h-9.17v2.73h6.51c-.33 3.81-3.5 5.44-6.5 5.44C8.36 19.27 5 16.25 5 12c0-4.1 3.2-7.27 7.2-7.27 3.09 0 4.9 1.97 4.9 1.97L19 4.72S16.56 2 12.1 2C6.42 2 2.03 6.8 2.03 12c0 5.05 4.13 10 10.22 10 5.35 0 9.25-3.67 9.25-9.09 0-1.15-.15-1.81-.15-1.81z"/>
        </svg>
        <span>Continue with Google</span>
      </button>

      <div class="divider">or Gmail &amp; Password</div>

      <form class="auth-form" id="emailAuthForm">
        <div class="field">
          <label for="authEmail">Gmail Address</label>
          <input type="email" id="authEmail" placeholder="name@gmail.com" required autocomplete="email" />
        </div>
        <div class="field">
          <label for="authPassword">Password</label>
          <input type="password" id="authPassword" placeholder="Enter your password" required autocomplete="current-password" />
        </div>
        <div class="auth-error" id="authError"></div>
        <button type="submit" class="save-btn" id="authSubmitBtn">Sign In</button>
      </form>

      <div class="auth-footer-row">
        <button type="button" class="link-btn" id="toggleAuthMode">Create Gmail Account</button>
        <button type="button" class="link-btn" id="skipAuthBtn">Continue as Guest</button>
      </div>
    </div>
  </div>

  <header>
    <div class="brand">
      <div class="brand-mark" aria-label="Vedri AI logo">
        <svg class="vedri-logo" viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="vedriRedline" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#f6e29c" />
              <stop offset="100%" stop-color="#d4af37" />
            </linearGradient>
          </defs>
          <path d="M5 18H36L72 85L56 110Z" fill="url(#vedriRedline)" stroke="none" />
          <path d="M54 110L82 57H112L82 110Z" fill="url(#vedriRedline)" stroke="none" />
          <path class="vedri-dot" d="M95 18H120L116 43H83Z" fill="url(#vedriRedline)" stroke="none" />
        </svg>
      </div>
      <div>
        <div class="brand-name">VEDR<span>I</span> AI</div>
        <div class="brand-tag" id="themeTag">Solar Gold</div>
      </div>
    </div>
    <div class="status-badge">
      <span class="dot"></span>
      <span id="userBadge">AGENT READY</span>
    </div>
  </header>

  <section class="view active" id="view-home">
    <div class="hero-orb-section">
      <div class="orb-stage" id="heroOrb">
        <canvas id="heroOrbCanvas" width="420" height="420"></canvas>
      </div>
      <div class="orb-name-label" id="heroOrbName">Atomic Core</div>
      <div class="orb-status" id="orbStatus">Tap Orb or Live Mic</div>
    </div>

    <form class="command-bar" id="commandForm">
      <input type="text" id="commandInput" placeholder="Ask VEDRI or run a device action..." autocomplete="off" />
      <button class="send-btn" type="submit" aria-label="Send">
        <svg class="ui-svg" viewBox="0 0 24 24"><path d="M5 12h14M13 5l7 7-7 7"/></svg>
      </button>
    </form>

    <div class="section-label">Quick Automations</div>
    <div class="quick-grid">
      <button class="q-card" data-run="Play music on YouTube">
        <div class="q-icon"><svg class="ui-svg" viewBox="0 0 24 24"><polygon points="6 4 20 12 6 20 6 4"/></svg></div>
        <strong>Media Control</strong>
        <span>Play, pause, or switch tracks</span>
      </button>
      <button class="q-card" data-run="Check unread WhatsApp messages">
        <div class="q-icon"><svg class="ui-svg" viewBox="0 0 24 24"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg></div>
        <strong>Smart Reply</strong>
        <span>Read and reply to messages</span>
      </button>
      <button class="q-card" data-run="Open and navigate apps">
        <div class="q-icon"><svg class="ui-svg" viewBox="0 0 24 24"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/></svg></div>
        <strong>App Navigator</strong>
        <span>Automate any app</span>
      </button>
      <button class="q-card" data-run="Adjust Wi-Fi and brightness">
        <div class="q-icon"><svg class="ui-svg" viewBox="0 0 24 24"><path d="M12 2v4M12 18v4M4.93 4.93l2.83 2.83M16.24 16.24l2.83 2.83M2 12h4M18 12h4"/></svg></div>
        <strong>System Toggle</strong>
        <span>Brightness, Wi-Fi, and silent mode</span>
      </button>
    </div>
  </section>

  <section class="view" id="view-actions">
    <div class="panel">
      <div class="panel-title">On-Device Automation</div>
      <div class="list-row">
        <div class="row-left">
          <div class="row-icon"><svg class="ui-svg" viewBox="0 0 24 24"><path d="M13 2L3 14h9l-1 8 10-12h-9l1-8z"/></svg></div>
          <div class="row-text"><strong>Morning Briefing</strong><small>Weather and alerts after your alarm</small></div>
        </div>
        <button class="pill-btn" data-run="Morning Briefing started">Run</button>
      </div>
      <div class="list-row">
        <div class="row-left">
          <div class="row-icon"><svg class="ui-svg" viewBox="0 0 24 24"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/></svg></div>
          <div class="row-text"><strong>Focus Mode</strong><small>DND on + brightness at 30%</small></div>
        </div>
        <button class="pill-btn" data-run="Focus Mode enabled">Run</button>
      </div>
    </div>
  </section>

  <section class="view" id="view-tools">
    <div class="greeting">
      <h1>AI Tools Suite</h1>
      <p>Media, coding, web builder, and automation modules</p>
    </div>

    <div class="tools-grid">
      <button class="tool-card" data-tool="Image Creation">
        <div class="q-icon"><svg class="ui-svg" viewBox="0 0 24 24"><rect x="3" y="3" width="18" height="18" rx="3"/><circle cx="8.5" cy="8.5" r="1.5"/><path d="M21 15l-5-5L5 21"/></svg></div>
        <strong>Image Creation</strong>
        <span>Posters, concept art, and UI assets from prompts</span>
      </button>
      <button class="tool-card" data-tool="Video Creation">
        <div class="q-icon"><svg class="ui-svg" viewBox="0 0 24 24"><rect x="2" y="5" width="15" height="14" rx="2"/><polygon points="17 9 22 6 22 18 17 15 17 9"/></svg></div>
        <strong>Video Creation</strong>
        <span>Reels, shots, and storyboard scenes</span>
      </button>
      <button class="tool-card" data-tool="Thumbnail Maker">
        <div class="q-icon"><svg class="ui-svg" viewBox="0 0 24 24"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="M10 9l5 3-5 3V9z"/></svg></div>
        <strong>Thumbnail Maker</strong>
        <span>High-CTR concepts, hooks, and layouts</span>
      </button>
      <button class="tool-card" data-tool="Question Solver">
        <div class="q-icon"><svg class="ui-svg" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M9.5 9a2.5 2.5 0 0 1 4.8 1c0 1.8-2.3 2.3-2.3 4"/><circle cx="12" cy="17.2" r="0.6" fill="currentColor"/></svg></div>
        <strong>Question Solver</strong>
        <span>Step-by-step answers and explanations</span>
      </button>
      <button class="tool-card" data-tool="Description Maker">
        <div class="q-icon"><svg class="ui-svg" viewBox="0 0 24 24"><path d="M4 6h16M4 12h16M4 18h10"/></svg></div>
        <strong>Description Maker</strong>
        <span>SEO-ready summaries, chapters, and tags</span>
      </button>
      <button class="tool-card" data-tool="Title Maker">
        <div class="q-icon"><svg class="ui-svg" viewBox="0 0 24 24"><path d="M4 6h16M12 6v13M8 19h8"/></svg></div>
        <strong>Title Maker</strong>
        <span>Catchy headlines and viral title ideas</span>
      </button>
      <button class="tool-card" data-tool="Code Fixer">
        <div class="q-icon"><svg class="ui-svg" viewBox="0 0 24 24"><polyline points="16 18 22 12 16 6"/><polyline points="8 6 2 12 8 18"/></svg></div>
        <strong>Code Fixer</strong>
        <span>Fix bugs, syntax errors, and logic</span>
      </button>
      <button class="tool-card" data-tool="Web Builder">
        <div class="q-icon"><svg class="ui-svg" viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="16" rx="2"/><line x1="3" y1="9" x2="21" y2="9"/><line x1="8" y1="9" x2="8" y2="20"/></svg></div>
        <strong>Web Builder</strong>
        <span>Landing pages, components, and layouts</span>
      </button>
      <button class="tool-card" data-tool="Prompt Architect">
        <div class="q-icon"><svg class="ui-svg" viewBox="0 0 24 24"><path d="M12 3l1.9 4.4L18.3 9l-4.4 1.6L12 15l-1.9-4.4L5.7 9l4.4-1.6L12 3z"/><path d="M19 15l.8 1.9 1.9.8-1.9.8-.8 1.9-.8-1.9-1.9-.8 1.9-.8.8-1.9z"/></svg></div>
        <strong>Prompt Architect</strong>
        <span>System prompts and JSON workflows</span>
      </button>
      <button class="tool-card" data-tool="Voice & Script">
        <div class="q-icon"><svg class="ui-svg" viewBox="0 0 24 24"><path d="M12 2a3 3 0 0 0-3 3v7a3 3 0 0 0 6 0V5a3 3 0 0 0-3-3z"/><path d="M19 10v2a7 7 0 0 1-14 0v-2"/><line x1="12" y1="19" x2="12" y2="22"/></svg></div>
        <strong>Voice &amp; Script</strong>
        <span>Hooks, voiceovers, and scripts</span>
      </button>
    </div>

    <div class="panel">
      <div class="panel-title">
        <span id="activeToolTitle">Workspace — Code Fixer</span>
        <button class="pill-btn" id="clearToolBtn" type="button">Clear</button>
      </div>
      <div class="workspace-box">
        <textarea class="workspace-textarea" id="toolPromptInput" placeholder="Paste your prompt or broken code here..."></textarea>
        <button class="save-btn" id="runToolBtn" type="button">Run Tool</button>
        <div class="workspace-output" id="toolOutput">Ready. Select any AI tool and run your prompt.</div>
      </div>
    </div>
  </section>

  <section class="view" id="view-settings">
    <div class="panel">
      <div class="creator-card">
        <div class="creator-meta">
          <small>Created &amp; Engineered By</small>
          <strong>VISHAL SAHANI</strong>
        </div>
        <button type="button" class="pill-btn" id="logoutBtn">Switch Account</button>
      </div>
    </div>

    <div class="panel">
      <div class="panel-title">Theme</div>
      <div class="theme-grid">
        <button class="theme-chip active" data-set-theme="gold" data-label="Solar Gold">
          <span class="swatch gold"></span><span>Gold</span>
        </button>
        <button class="theme-chip" data-set-theme="black" data-label="Midnight Black">
          <span class="swatch black"></span><span>Black</span>
        </button>
        <button class="theme-chip" data-set-theme="white" data-label="Pearl White">
          <span class="swatch white"></span><span>White</span>
        </button>
      </div>
    </div>

    <div class="panel">
      <div class="list-row clickable-row" id="openOrbStudio">
        <div class="row-left">
          <div class="row-icon">
            <svg class="ui-svg" viewBox="0 0 24 24"><circle cx="12" cy="12" r="3"/><ellipse cx="12" cy="12" rx="10" ry="4" transform="rotate(30 12 12)"/><ellipse cx="12" cy="12" rx="10" ry="4" transform="rotate(-30 12 12)"/></svg>
          </div>
          <div class="row-text">
            <strong>Orb Studio (20 Designs)</strong>
            <small id="selectedOrbSub">Current: Atomic Core</small>
          </div>
        </div>
        <div class="icon-action" aria-hidden="true">
          <svg class="ui-svg" style="width:16px;height:16px;" viewBox="0 0 24 24"><path d="M9 18l6-6-6-6"/></svg>
        </div>
      </div>
    </div>

    <div class="panel">
      <div class="panel-title">Permission</div>
      <div class="list-row">
        <div class="row-left">
          <div class="row-icon"><svg class="ui-svg" viewBox="0 0 24 24"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg></div>
          <div class="row-text"><strong>Accessibility Service</strong><small>For screen reading &amp; auto-tap</small></div>
        </div>
        <label class="switch"><input type="checkbox" checked /><span class="slider"></span></label>
      </div>
      <div class="list-row">
        <div class="row-left">
          <div class="row-icon"><svg class="ui-svg" viewBox="0 0 24 24"><path d="M12 1a3 3 0 0 0-3 3v8a3 3 0 0 0 6 0V4a3 3 0 0 0-3-3z"/><path d="M19 10v2a7 7 0 0 1-14 0v-2"/></svg></div>
          <div class="row-text"><strong>Always-On Wake Word</strong><small>Start voice with "Hey Vedri"</small></div>
        </div>
        <label class="switch"><input type="checkbox" /><span class="slider"></span></label>
      </div>
      <div class="list-row">
        <div class="row-left">
          <div class="row-icon"><svg class="ui-svg" viewBox="0 0 24 24"><path d="M18 8a6 6 0 0 0-12 0c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/></svg></div>
          <div class="row-text"><strong>Notification Access</strong><small>Smart reply and read aloud</small></div>
        </div>
        <label class="switch"><input type="checkbox" checked /><span class="slider"></span></label>
      </div>
    </div>

    <div class="panel">
      <div class="panel-title">
        <span>History</span>
        <button class="pill-btn" id="clearHistoryBtn" type="button">Clear</button>
      </div>
      <div class="history-list" id="historyList"></div>
    </div>

    <div class="panel">
      <div class="panel-title">API Configuration</div>
      <div class="api-form">
        <div class="field">
          <label>Provider</label>
          <div class="custom-select" id="providerDropdown">
            <button type="button" class="select-trigger" id="selectTrigger">
              <span id="selectLabel">Google Gemini</span>
              <svg class="ui-svg" style="width:16px;height:16px;" viewBox="0 0 24 24"><path d="M6 9l6 6 6-6"/></svg>
            </button>
            <div class="select-menu" id="selectMenu">
              <button type="button" class="select-option selected" data-value="gemini"><span>Google Gemini</span><span class="radio-dot"></span></button>
              <button type="button" class="select-option" data-value="groq"><span>Groq</span><span class="radio-dot"></span></button>
              <button type="button" class="select-option" data-value="openai"><span>OpenAI / Custom</span><span class="radio-dot"></span></button>
            </div>
          </div>
        </div>
        <div class="field">
          <label for="apiKeyInput">API Key</label>
          <input type="password" id="apiKeyInput" placeholder="Paste your API key here..." autocomplete="off" />
        </div>
        <div class="api-actions">
          <button class="save-btn" id="saveApiBtn" type="button">Save API Key</button>
          <span class="pill-btn" id="apiSavedStatus">Not Set</span>
        </div>
      </div>
    </div>

    <div class="panel">
      <div class="panel-title">Privacy</div>
      <div class="list-row">
        <div class="row-left">
          <div class="row-icon"><svg class="ui-svg" viewBox="0 0 24 24"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg></div>
          <div class="row-text"><strong>Local Key Storage</strong><small>API key is stored only in your device's localStorage</small></div>
        </div>
        <label class="switch"><input type="checkbox" checked /><span class="slider"></span></label>
      </div>
      <div class="list-row">
        <div class="row-left">
          <div class="row-icon"><svg class="ui-svg" viewBox="0 0 24 24"><path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/><circle cx="12" cy="12" r="3"/></svg></div>
          <div class="row-text"><strong>Screen Masking</strong><small>Auto-hide sensitive fields</small></div>
        </div>
        <label class="switch"><input type="checkbox" checked /><span class="slider"></span></label>
      </div>
    </div>

    <div class="panel">
      <button type="button" class="about-toggle" id="aboutToggleBtn" aria-expanded="false" aria-controls="aboutPanelBody">
        <span class="panel-title" style="padding:0;">About</span>
        <span class="about-chevron" id="aboutChevron">
          <svg class="ui-svg" style="width:16px;height:16px;" viewBox="0 0 24 24"><path d="M9 18l6-6-6-6"/></svg>
        </span>
      </button>
      <div class="about-copy" id="aboutPanelBody" hidden>
        <p><strong>VEDRI AI (Redline Edition)</strong> is a personal intelligence and automation suite engineered by <strong>Vishal Sahani</strong> for fast commands, modular AI tools, and adaptive visual themes.</p>
        <p>Includes 20 live canvas orb structures, AI Tools Suite (Image, Video, Thumbnail Maker, Question Solver, Description Maker, Title Maker, Code Fixer, Web Builder, Prompt Architect, Voice &amp; Script), and multi-provider API support.</p>
      </div>
    </div>

    <div class="copyright-note">Copyright © 2026 Vishal Sahani. All rights reserved.</div>
  </section>

  <div class="modal-backdrop" id="orbModal">
    <div class="modal-sheet">
      <div class="modal-header">
        <strong>Orb Studio (20 Designs)</strong>
        <button class="close-btn" id="closeOrbStudio" aria-label="Close">✕</button>
      </div>
      <div class="orb-gallery" id="orbGallery"></div>
    </div>
  </div>

  <div class="bottom-nav-wrap">
    <nav class="bottom-nav">
      <button class="nav-item active" data-view="view-home">
        <svg class="ui-svg" viewBox="0 0 24 24"><path d="M3 10.5L12 3l9 7.5V20a1 1 0 0 1-1 1h-5v-7h-6v7H4a1 1 0 0 1-1-1z"/></svg>
        <span>Home</span>
      </button>
      <button class="nav-item" data-view="view-actions">
        <svg class="ui-svg" viewBox="0 0 24 24"><path d="M13 2L3 14h9l-1 8 10-12h-9l1-8z"/></svg>
        <span>Actions</span>
      </button>
      <button class="nav-live-slot" id="liveMicBtn" aria-label="Live Voice">
        <div class="nav-live-orb">
          <canvas id="miniOrbCanvas" width="132" height="132"></canvas>
          <svg class="ui-svg" viewBox="0 0 24 24">
            <path d="M12 2a3 3 0 0 0-3 3v7a3 3 0 0 0 6 0V5a3 3 0 0 0-3-3z"/>
            <path d="M19 10v2a7 7 0 0 1-14 0v-2"/>
            <line x1="12" y1="19" x2="12" y2="22"/>
          </svg>
        </div>
        <span class="nav-live-label">LIVE</span>
      </button>
      <button class="nav-item" data-view="view-tools">
        <svg class="ui-svg" viewBox="0 0 24 24"><path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/></svg>
        <span>Tools</span>
      </button>
      <button class="nav-item" data-view="view-settings">
        <svg class="ui-svg" viewBox="0 0 24 24"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09a1.65 1.65 0 0 0-1-1.51 1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09a1.65 1.65 0 0 0 1.51-1 1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33h.01a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51h.01a1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82v.01a1.65 1.65 0 0 0 1.51 1H21a2 2 0 1 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>
        <span>Settings</span>
      </button>
    </nav>
  </div>

  <script>
    const root = document.documentElement;
    const navItems = document.querySelectorAll('.nav-item');
    const views = document.querySelectorAll('.view');
    const heroOrb = document.getElementById('heroOrb');
    const liveMicBtn = document.getElementById('liveMicBtn');
    const orbStatus = document.getElementById('orbStatus');
    const heroOrbName = document.getElementById('heroOrbName');
    const selectedOrbSub = document.getElementById('selectedOrbSub');
    const historyList = document.getElementById('historyList');
    const themeTag = document.getElementById('themeTag');
    const themeChips = document.querySelectorAll('.theme-chip');

    const splashScreen = document.getElementById('splashScreen');
    const authScreen = document.getElementById('authScreen');
    const userBadge = document.getElementById('userBadge');

    function syncUserBadge() {
      const session = JSON.parse(localStorage.getItem('vedri_session') || 'null');
      userBadge.textContent = session ? session.label : 'AGENT READY';
    }
    syncUserBadge();

    setTimeout(() => {
      splashScreen.classList.add('hide');
      setTimeout(() => {
        splashScreen.classList.add('done');
        const session = JSON.parse(localStorage.getItem('vedri_session') || 'null');
        if (!session) authScreen.classList.add('active');
      }, 460);
    }, 1500);

    let isSignUpMode = false;
    const emailAuthForm = document.getElementById('emailAuthForm');
    const authError = document.getElementById('authError');
    const toggleAuthMode = document.getElementById('toggleAuthMode');
    const authSubmitBtn = document.getElementById('authSubmitBtn');
    const gmailRegex = /^[a-z0-9._%+-]+@gmail\.com$/;

    toggleAuthMode.addEventListener('click', () => {
      isSignUpMode = !isSignUpMode;
      authSubmitBtn.textContent = isSignUpMode ? 'Create Account' : 'Sign In';
      toggleAuthMode.textContent = isSignUpMode ? 'Already have account? Sign In' : 'Create Gmail Account';
      authError.textContent = '';
    });

    emailAuthForm.addEventListener('submit', (e) => {
      e.preventDefault();
      const email = document.getElementById('authEmail').value.trim().toLowerCase();
      const pass = document.getElementById('authPassword').value;
      if (!gmailRegex.test(email)) {
        authError.textContent = 'Please enter a valid @gmail.com address.';
        return;
      }
      if (pass.length < 6) {
        authError.textContent = 'Password must be at least 6 characters long.';
        return;
      }
      const users = JSON.parse(localStorage.getItem('vedri_users') || '{}');
      const encodedPass = btoa(unescape(encodeURIComponent(pass)));

      if (isSignUpMode) {
        if (users[email]) {
          authError.textContent = 'This Gmail account already exists. Please sign in.';
          return;
        }
        users[email] = encodedPass;
        localStorage.setItem('vedri_users', JSON.stringify(users));
      } else {
        if (!users[email]) {
          authError.textContent = 'Account not found. Please create a Gmail account first.';
          return;
        }
        if (users[email] !== encodedPass) {
          authError.textContent = 'Incorrect Gmail or password.';
          return;
        }
      }

      authError.textContent = '';
      localStorage.setItem('vedri_session', JSON.stringify({ provider: 'gmail', email, label: email.split('@')[0].toUpperCase() }));
      syncUserBadge();
      authScreen.classList.remove('active');
      addHistory('Signed in via Gmail', email);
    });

    document.getElementById('googleLoginBtn').addEventListener('click', () => {
      localStorage.setItem('vedri_session', JSON.stringify({ provider: 'google', email: 'google.user@gmail.com', label: 'GOOGLE USER' }));
      syncUserBadge(); authScreen.classList.remove('active');
      addHistory('Signed in with Google', 'Account connected');
    });

    document.getElementById('skipAuthBtn').addEventListener('click', () => {
      localStorage.setItem('vedri_session', JSON.stringify({ provider: 'guest', email: '', label: 'GUEST' }));
      syncUserBadge(); authScreen.classList.remove('active');
    });

    document.getElementById('logoutBtn').addEventListener('click', () => {
      localStorage.removeItem('vedri_session'); syncUserBadge(); authScreen.classList.add('active');
    });

    const HISTORY_KEY = 'vedri_history_v2';
    function getHistoryData() {
      try { const parsed = JSON.parse(localStorage.getItem(HISTORY_KEY) || 'null'); if (Array.isArray(parsed) && parsed.length) return parsed; } catch (_) {}
      const initial = [{ title: 'Recent Activity Log', sub: 'Voice, tool, and automation commands will be saved here', time: 'Ready' }];
      localStorage.setItem(HISTORY_KEY, JSON.stringify(initial));
      return initial;
    }
    function escapeHtml(str) { return String(str).replace(/[&<>"']/g, m => ({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' }[m])); }
    function renderHistory() {
      const items = getHistoryData();
      historyList.innerHTML = items.map(item => `
        <div class="list-row"><div class="row-left"><div class="row-icon"><svg class="ui-svg" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 3"/></svg></div><div class="row-text"><strong>${escapeHtml(item.title)}</strong><small>${escapeHtml(item.sub)} • ${escapeHtml(item.time || '')}</small></div></div></div>
      `).join('');
    }
    function addHistory(title, sub) {
      const items = getHistoryData();
      items.unshift({ title, sub, time: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }) });
      localStorage.setItem(HISTORY_KEY, JSON.stringify(items.slice(0, 40)));
      renderHistory();
    }
    renderHistory();
    document.getElementById('clearHistoryBtn').addEventListener('click', () => {
      localStorage.setItem(HISTORY_KEY, JSON.stringify([{ title: 'History Cleared', sub: 'New commands will be recorded here', time: 'Now' }]));
      renderHistory();
    });

    const aboutToggleBtn = document.getElementById('aboutToggleBtn');
    const aboutPanelBody = document.getElementById('aboutPanelBody');
    if (aboutToggleBtn && aboutPanelBody) {
      aboutToggleBtn.setAttribute('aria-expanded', 'false');
      aboutPanelBody.hidden = true;
      aboutToggleBtn.addEventListener('click', () => {
        const isExpanded = aboutToggleBtn.getAttribute('aria-expanded') === 'true';
        aboutToggleBtn.setAttribute('aria-expanded', String(!isExpanded));
        aboutPanelBody.hidden = isExpanded;
      });
    }

    const ORBS = [
      { id: 0, name: 'Atomic Core', type: 'atomic' }, { id: 1, name: 'Celestial Halo', type: 'halo' },
      { id: 2, name: 'Neural Burst', type: 'burst' }, { id: 3, name: 'Particle Globe', type: 'dotglobe' },
      { id: 4, name: 'Solar Gyro', type: 'gyro' }, { id: 5, name: 'Sound Matrix', type: 'eqring' },
      { id: 6, name: 'Hex Shield', type: 'hex' }, { id: 7, name: 'Spiral Vortex', type: 'spiral' },
      { id: 8, name: 'Sonar Radar', type: 'radar' }, { id: 9, name: 'Quantum Lattice', type: 'lattice' },
      { id: 10, name: 'Infinity Ribbon', type: 'lissajous' }, { id: 11, name: 'Eclipse Ring', type: 'eclipse' },
      { id: 12, name: 'Starburst Nova', type: 'nova' }, { id: 13, name: 'Orbital Moon', type: 'moons' },
      { id: 14, name: 'Pulse Ripples', type: 'ripples' }, { id: 15, name: 'Flower Sacred', type: 'flower' },
      { id: 16, name: 'Prism Polygon', type: 'poly' }, { id: 17, name: 'Plasma Wave', type: 'wave' },
      { id: 18, name: 'Double Helix', type: 'helix' }, { id: 19, name: 'Horizon Grid', type: 'horizon' }
    ];
    let activeOrbId = parseInt(localStorage.getItem('vedri_orb_struct') || '0', 10);
    if (isNaN(activeOrbId) || activeOrbId < 0 || activeOrbId >= ORBS.length) activeOrbId = 0;
    let isListening = false;

    function getThemeColors() {
      const s = getComputedStyle(root);
      return { accent: s.getPropertyValue('--accent').trim() || '#d4af37', light: s.getPropertyValue('--accent-light').trim() || '#f6e29c' };
    }
    function updateLogoTheme() {
      const c = getThemeColors();
      ['vedriRedline', 'splashGrad', 'authGrad'].forEach(id => {
        const grad = document.getElementById(id);
        if (!grad) return;
        const stops = grad.querySelectorAll('stop');
        if (stops[0]) stops[0].setAttribute('stop-color', c.light);
        if (stops[1]) stops[1].setAttribute('stop-color', c.accent);
      });
    }
    function drawOrb(ctx, w, h, type, t, listening) {
      ctx.clearRect(0, 0, w, h);
      const cx = w / 2, cy = h / 2, r = Math.min(w, h) * 0.34, c = getThemeColors(), tt = t * (listening ? 2.4 : 1.0);
      const pulse = 1 + Math.sin(tt * 3) * (listening ? 0.08 : 0.03);
      ctx.save(); ctx.translate(cx, cy);
      const coreGlow = (rad, alpha = 0.9) => {
        const g = ctx.createRadialGradient(0, 0, rad * 0.1, 0, 0, rad);
        g.addColorStop(0, c.light); g.addColorStop(0.55, c.accent); g.addColorStop(1, 'transparent');
        ctx.globalAlpha = alpha; ctx.fillStyle = g; ctx.beginPath(); ctx.arc(0, 0, rad, 0, Math.PI * 2); ctx.fill(); ctx.globalAlpha = 1;
      };
      switch (type) {
        case 'atomic':
          coreGlow(r * 0.85 * pulse, 0.85); ctx.lineWidth = Math.max(1.2, r * 0.025);
          for (let i = 0; i < 3; i++) { ctx.save(); ctx.rotate(i * Math.PI / 3 + tt * 0.35); ctx.beginPath(); ctx.ellipse(0, 0, r * 1.12, r * 0.44, 0, 0, Math.PI * 2); ctx.strokeStyle = i === 0 ? c.light : c.accent; ctx.stroke(); const a = tt * 1.6 + i * 2.1; ctx.fillStyle = '#fff'; ctx.beginPath(); ctx.arc(Math.cos(a) * r * 1.12, Math.sin(a) * r * 0.44, Math.max(2, r * 0.06), 0, Math.PI * 2); ctx.fill(); ctx.restore(); }
          break;
        case 'halo':
          coreGlow(r * 0.55 * pulse, 0.95);
          for (let i = 1; i <= 4; i++) { ctx.beginPath(); ctx.arc(0, 0, r * (0.42 + i * 0.19), tt * (i % 2 ? 0.5 : -0.4), tt * (i % 2 ? 0.5 : -0.4) + Math.PI * 1.65); ctx.strokeStyle = i % 2 ? c.light : c.accent; ctx.lineWidth = Math.max(1.2, r * 0.022); ctx.stroke(); }
          for (let i = 0; i < 12; i++) { const a = i * (Math.PI * 2 / 12) + tt * 0.15, d = r * (0.95 + (i % 3) * 0.14); ctx.fillStyle = c.light; ctx.beginPath(); ctx.arc(Math.cos(a) * d, Math.sin(a) * d, Math.max(1, r * 0.025), 0, Math.PI * 2); ctx.fill(); }
          break;
        case 'burst':
          coreGlow(r * 0.45 * pulse, 0.95);
          for (let i = 0; i < 48; i++) { const a = i * (Math.PI * 2 / 48) + tt * 0.18, len = r * (0.55 + Math.sin(i * 5 + tt * 3) * 0.35 + 0.18); ctx.beginPath(); ctx.moveTo(Math.cos(a) * r * 0.28, Math.sin(a) * r * 0.28); ctx.lineTo(Math.cos(a) * len, Math.sin(a) * len); ctx.strokeStyle = i % 2 ? c.light : c.accent; ctx.lineWidth = Math.max(1, r * 0.018); ctx.stroke(); ctx.fillStyle = c.light; ctx.beginPath(); ctx.arc(Math.cos(a) * len, Math.sin(a) * len, Math.max(1.2, r * 0.03), 0, Math.PI * 2); ctx.fill(); }
          break;
        case 'dotglobe':
          coreGlow(r * 0.65 * pulse, 0.25);
          for (let i = 0; i < 70; i++) { const phi = Math.acos(1 - 2 * (i + 0.5) / 70), theta = Math.PI * (1 + Math.sqrt(5)) * i + tt * 0.7; const x = Math.sin(phi) * Math.cos(theta), y = Math.cos(phi), z = Math.sin(phi) * Math.sin(theta), scale = (z + 1.5) / 2.5; ctx.globalAlpha = 0.25 + scale * 0.75; ctx.fillStyle = z > 0 ? c.light : c.accent; ctx.beginPath(); ctx.arc(x * r * pulse, y * r * pulse, Math.max(1.2, r * 0.048 * scale), 0, Math.PI * 2); ctx.fill(); }
          ctx.globalAlpha = 1; break;
        case 'gyro':
          coreGlow(r * 0.42 * pulse, 0.9);
          for (let i = 0; i < 4; i++) { ctx.save(); ctx.rotate(tt * (0.4 + i * 0.15) * (i % 2 ? 1 : -1)); ctx.beginPath(); ctx.ellipse(0, 0, r * (0.55 + i * 0.16), r * (0.28 + i * 0.12), 0, 0, Math.PI * 2); ctx.strokeStyle = c.light; ctx.lineWidth = Math.max(1.2, r * 0.025); ctx.stroke(); ctx.restore(); }
          break;
        case 'eqring':
          coreGlow(r * 0.5 * pulse, 0.55);
          for (let i = 0; i < 36; i++) { const a = i * (Math.PI * 2 / 36), hBar = r * (0.14 + Math.abs(Math.sin(tt * 3.5 + i * 0.6)) * (listening ? 0.5 : 0.28)); ctx.beginPath(); ctx.moveTo(Math.cos(a) * r * 0.58, Math.sin(a) * r * 0.58); ctx.lineTo(Math.cos(a) * (r * 0.58 + hBar), Math.sin(a) * (r * 0.58 + hBar)); ctx.strokeStyle = i % 3 === 0 ? c.light : c.accent; ctx.lineWidth = Math.max(1.8, r * 0.045); ctx.stroke(); }
          break;
        case 'hex':
          coreGlow(r * 0.5 * pulse, 0.7);
          for (let l = 1; l <= 3; l++) { ctx.save(); ctx.rotate(tt * 0.35 * (l % 2 ? 1 : -1)); ctx.beginPath(); const rr = r * (0.35 + l * 0.26); for (let i = 0; i <= 6; i++) { const a = i * Math.PI / 3; const x = Math.cos(a) * rr, y = Math.sin(a) * rr; i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y); } ctx.strokeStyle = l % 2 ? c.light : c.accent; ctx.lineWidth = Math.max(1.2, r * 0.028); ctx.stroke(); ctx.restore(); }
          break;
        case 'spiral':
          coreGlow(r * 0.38 * pulse, 0.9);
          for (let arm = 0; arm < 3; arm++) { ctx.beginPath(); for (let i = 0; i < 40; i++) { const rad = r * (i / 36), ang = i * 0.28 + arm * (Math.PI * 2 / 3) - tt * 1.4; const x = Math.cos(ang) * rad, y = Math.sin(ang) * rad; i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y); } ctx.strokeStyle = arm === 0 ? c.light : c.accent; ctx.lineWidth = Math.max(1.4, r * 0.03); ctx.stroke(); }
          break;
        case 'radar':
          for (let i = 1; i <= 3; i++) { ctx.beginPath(); ctx.arc(0, 0, r * i * 0.35, 0, Math.PI * 2); ctx.strokeStyle = c.accent; ctx.globalAlpha = 0.45; ctx.lineWidth = Math.max(1, r * 0.02); ctx.stroke(); }
          ctx.globalAlpha = 1; ctx.save(); ctx.rotate(tt * 1.8); const rg = ctx.createConicGradient(0, 0, 0); rg.addColorStop(0, c.light); rg.addColorStop(0.18, 'transparent'); ctx.fillStyle = rg; ctx.globalAlpha = 0.45; ctx.beginPath(); ctx.arc(0, 0, r * 1.05, 0, Math.PI * 2); ctx.fill(); ctx.restore(); ctx.globalAlpha = 1; coreGlow(r * 0.22 * pulse, 1);
          break;
        case 'lattice':
          const pts = []; for (let i = 0; i < 10; i++) { const a = i * (Math.PI * 2 / 10) + tt * 0.3; pts.push([Math.cos(a) * r, Math.sin(a) * r]); }
          ctx.lineWidth = Math.max(0.8, r * 0.015); ctx.strokeStyle = c.accent; ctx.globalAlpha = 0.6;
          for (let i = 0; i < pts.length; i++) for (let j = i + 2; j < pts.length; j += 2) { ctx.beginPath(); ctx.moveTo(pts[i][0], pts[i][1]); ctx.lineTo(pts[j][0], pts[j][1]); ctx.stroke(); }
          ctx.globalAlpha = 1; coreGlow(r * 0.42 * pulse, 0.85); break;
        case 'lissajous':
          ctx.beginPath(); for (let i = 0; i <= 120; i++) { const u = i / 120 * Math.PI * 2; const x = Math.sin(2 * u + tt) * r, y = Math.sin(3 * u) * r * 0.85; i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y); }
          ctx.strokeStyle = c.light; ctx.lineWidth = Math.max(1.6, r * 0.036); ctx.stroke(); coreGlow(r * 0.32 * pulse, 0.8); break;
        case 'eclipse':
          coreGlow(r * 1.15 * pulse, 0.55); ctx.fillStyle = '#08080a'; ctx.beginPath(); ctx.arc(0, 0, r * 0.72, 0, Math.PI * 2); ctx.fill();
          ctx.strokeStyle = c.light; ctx.lineWidth = Math.max(1.8, r * 0.035); ctx.beginPath(); ctx.arc(0, 0, r * 0.74, tt * 0.6, tt * 0.6 + Math.PI * 1.3); ctx.stroke(); break;
        case 'nova':
          coreGlow(r * 0.45 * pulse, 0.9);
          for (let i = 0; i < 16; i++) { ctx.save(); ctx.rotate(i * Math.PI / 8 + tt * 0.25); ctx.fillStyle = i % 2 ? c.light : c.accent; ctx.globalAlpha = 0.4; ctx.beginPath(); ctx.moveTo(0, -r * 0.2); ctx.lineTo(r * (i % 2 ? 0.8 : 1.15) * pulse, 0); ctx.lineTo(0, r * 0.2); ctx.closePath(); ctx.fill(); ctx.restore(); }
          ctx.globalAlpha = 1; break;
        case 'moons':
          coreGlow(r * 0.52 * pulse, 0.95);
          for (let i = 1; i <= 3; i++) { const dist = r * (0.58 + i * 0.2), ang = tt * (1.2 / i) + i * 2; ctx.beginPath(); ctx.arc(0, 0, dist, 0, Math.PI * 2); ctx.strokeStyle = c.accent; ctx.globalAlpha = 0.3; ctx.lineWidth = 1; ctx.stroke(); ctx.globalAlpha = 1; ctx.fillStyle = c.light; ctx.beginPath(); ctx.arc(Math.cos(ang) * dist, Math.sin(ang) * dist, Math.max(2.5, r * 0.08), 0, Math.PI * 2); ctx.fill(); }
          break;
        case 'ripples':
          coreGlow(r * 0.32 * pulse, 0.95);
          for (let i = 0; i < 4; i++) { const p = ((tt * 0.45 + i * 0.25) % 1); ctx.beginPath(); ctx.arc(0, 0, r * (0.2 + p * 0.95), 0, Math.PI * 2); ctx.strokeStyle = c.light; ctx.globalAlpha = 1 - p; ctx.lineWidth = Math.max(1.2, r * 0.03); ctx.stroke(); }
          ctx.globalAlpha = 1; break;
        case 'flower':
          coreGlow(r * 0.4 * pulse, 0.7); ctx.save(); ctx.rotate(tt * 0.25); ctx.strokeStyle = c.light; ctx.lineWidth = Math.max(1.1, r * 0.022);
          for (let i = 0; i < 6; i++) { const a = i * Math.PI / 3; ctx.beginPath(); ctx.arc(Math.cos(a) * r * 0.42, Math.sin(a) * r * 0.42, r * 0.48, 0, Math.PI * 2); ctx.stroke(); }
          ctx.restore(); break;
        case 'poly':
          coreGlow(r * 0.45 * pulse, 0.6);
          for (let s = 3; s <= 5; s++) { ctx.save(); ctx.rotate(tt * 0.4 * (s % 2 ? 1 : -1)); ctx.beginPath(); const rr = r * (0.45 + (s - 3) * 0.28); for (let i = 0; i <= s; i++) { const a = i * (Math.PI * 2 / s); const x = Math.cos(a) * rr, y = Math.sin(a) * rr; i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y); } ctx.strokeStyle = s === 4 ? c.light : c.accent; ctx.lineWidth = Math.max(1.2, r * 0.028); ctx.stroke(); ctx.restore(); }
          break;
        case 'wave':
          coreGlow(r * 0.7 * pulse, 0.25); ctx.beginPath(); ctx.arc(0, 0, r * 0.95, 0, Math.PI * 2); ctx.strokeStyle = c.accent; ctx.lineWidth = Math.max(1.2, r * 0.022); ctx.stroke();
          for (let wv = 0; wv < 3; wv++) { ctx.beginPath(); for (let x = -r * 0.85; x <= r * 0.85; x += 4) { const y = Math.sin(x * 0.06 + tt * 3 + wv * 1.5) * r * (0.28 + (listening ? 0.14 : 0)) * (1 - Math.abs(x) / r); x === -r * 0.85 ? ctx.moveTo(x, y) : ctx.lineTo(x, y); } ctx.strokeStyle = wv === 1 ? c.light : c.accent; ctx.lineWidth = Math.max(1.4, r * 0.03); ctx.stroke(); }
          break;
        case 'helix':
          for (let i = -8; i <= 8; i++) { const y = i * r * 0.11, x1 = Math.sin(i * 0.45 + tt * 2.2) * r * 0.55, x2 = -x1; ctx.strokeStyle = c.accent; ctx.lineWidth = 1; ctx.beginPath(); ctx.moveTo(x1, y); ctx.lineTo(x2, y); ctx.stroke(); ctx.fillStyle = c.light; ctx.beginPath(); ctx.arc(x1, y, Math.max(1.8, r * 0.055), 0, Math.PI * 2); ctx.arc(x2, y, Math.max(1.8, r * 0.055), 0, Math.PI * 2); ctx.fill(); }
          break;
        case 'horizon':
          ctx.save(); ctx.beginPath(); ctx.arc(0, 0, r * 0.96, 0, Math.PI * 2); ctx.clip(); coreGlow(r * 0.85 * pulse, 0.7); ctx.strokeStyle = c.light; ctx.lineWidth = Math.max(1, r * 0.02);
          for (let i = -4; i <= 4; i++) { const yy = ((i * 0.25 + (tt * 0.25) % 0.25)) * r; ctx.beginPath(); ctx.moveTo(-r, yy); ctx.lineTo(r, yy); ctx.stroke(); }
          ctx.restore(); ctx.beginPath(); ctx.arc(0, 0, r * 0.96, 0, Math.PI * 2); ctx.strokeStyle = c.light; ctx.lineWidth = Math.max(1.4, r * 0.028); ctx.stroke(); break;
      }
      ctx.restore();
    }

    const orbGallery = document.getElementById('orbGallery'), previewCanvases = [];
    function setActiveOrb(id) {
      activeOrbId = id; const orb = ORBS[id];
      heroOrbName.textContent = orb.name; selectedOrbSub.textContent = `Current: ${orb.name}`;
      localStorage.setItem('vedri_orb_struct', String(id));
      document.querySelectorAll('.orb-card').forEach(card => card.classList.toggle('active', parseInt(card.dataset.id, 10) === id));
    }
    ORBS.forEach(o => {
      const card = document.createElement('button'); card.type = 'button';
      card.className = 'orb-card' + (o.id === activeOrbId ? ' active' : ''); card.dataset.id = o.id;
      const cv = document.createElement('canvas'); cv.width = 176; cv.height = 176;
      const label = document.createElement('span'); label.textContent = o.name;
      card.appendChild(cv); card.appendChild(label);
      card.addEventListener('click', () => { setActiveOrb(o.id); orbModal.classList.remove('open'); });
      orbGallery.appendChild(card); previewCanvases.push({ ctx: cv.getContext('2d'), type: o.type, w: 176, h: 176 });
    });
    setActiveOrb(activeOrbId);

    const splashCtx = document.getElementById('splashOrbCanvas').getContext('2d');
    const heroCtx = document.getElementById('heroOrbCanvas').getContext('2d');
    const miniCtx = document.getElementById('miniOrbCanvas').getContext('2d');
    const orbModal = document.getElementById('orbModal');
    function animate(ms) {
      const t = ms * 0.001, orb = ORBS[activeOrbId];
      if (!splashScreen.classList.contains('done')) drawOrb(splashCtx, 376, 376, orb.type, t, false);
      drawOrb(heroCtx, 420, 420, orb.type, t, isListening);
      drawOrb(miniCtx, 132, 132, orb.type, t, isListening);
      if (orbModal.classList.contains('open')) previewCanvases.forEach(p => drawOrb(p.ctx, p.w, p.h, p.type, t, false));
      requestAnimationFrame(animate);
    }
    requestAnimationFrame(animate);

    document.getElementById('openOrbStudio').addEventListener('click', () => orbModal.classList.add('open'));
    document.getElementById('closeOrbStudio').addEventListener('click', () => orbModal.classList.remove('open'));
    orbModal.addEventListener('click', (e) => { if (e.target === orbModal) orbModal.classList.remove('open'); });

    function applyTheme(theme, label) {
      root.setAttribute('data-theme', theme); themeTag.textContent = label;
      themeChips.forEach(c => c.classList.toggle('active', c.dataset.setTheme === theme));
      localStorage.setItem('vedri_theme', theme); localStorage.setItem('vedri_theme_label', label);
      updateLogoTheme();
    }
    applyTheme(localStorage.getItem('vedri_theme') || 'gold', localStorage.getItem('vedri_theme_label') || 'Solar Gold');
    themeChips.forEach(chip => chip.addEventListener('click', () => applyTheme(chip.dataset.setTheme, chip.dataset.label)));

    const selectTrigger = document.getElementById('selectTrigger'), selectMenu = document.getElementById('selectMenu');
    const selectLabel = document.getElementById('selectLabel'), selectOptions = document.querySelectorAll('.select-option');
    let selectedProvider = localStorage.getItem('vedri_api_provider') || 'gemini';
    function setProvider(val) {
      selectedProvider = val;
      selectOptions.forEach(opt => { const m = opt.dataset.value === val; opt.classList.toggle('selected', m); if (m) selectLabel.textContent = opt.querySelector('span').textContent; });
    }
    setProvider(selectedProvider);
    selectTrigger.addEventListener('click', (e) => { e.stopPropagation(); selectTrigger.classList.toggle('open'); selectMenu.classList.toggle('open'); });
    selectOptions.forEach(opt => opt.addEventListener('click', () => { setProvider(opt.dataset.value); selectTrigger.classList.remove('open'); selectMenu.classList.remove('open'); }));
    document.addEventListener('click', () => { selectTrigger.classList.remove('open'); selectMenu.classList.remove('open'); });

    const apiKeyInput = document.getElementById('apiKeyInput'), apiSavedStatus = document.getElementById('apiSavedStatus');
    const savedKey = localStorage.getItem('vedri_api_key');
    if (savedKey) { apiKeyInput.value = savedKey; apiSavedStatus.textContent = 'Saved'; }
    document.getElementById('saveApiBtn').addEventListener('click', () => {
      const k = apiKeyInput.value.trim();
      localStorage.setItem('vedri_api_provider', selectedProvider);
      if (k) { localStorage.setItem('vedri_api_key', k); apiSavedStatus.textContent = 'Saved'; }
      else { localStorage.removeItem('vedri_api_key'); apiSavedStatus.textContent = 'Not Set'; }
    });

    let currentTool = 'Code Fixer';
    const activeToolTitle = document.getElementById('activeToolTitle'), toolPromptInput = document.getElementById('toolPromptInput'), toolOutput = document.getElementById('toolOutput');
    document.querySelectorAll('.tool-card').forEach(card => {
      card.addEventListener('click', () => {
        currentTool = card.dataset.tool;
        activeToolTitle.textContent = `Workspace — ${currentTool}`;
        toolOutput.textContent = `${currentTool} selected. Provider: ${selectedProvider.toUpperCase()}`;
      });
    });
    document.getElementById('runToolBtn').addEventListener('click', () => {
      const promptText = toolPromptInput.value.trim();
      if (!promptText) { toolOutput.textContent = 'Please enter a prompt or code first.'; return; }
      const hasKey = Boolean(localStorage.getItem('vedri_api_key'));
      toolOutput.textContent = `[${currentTool} • ${selectedProvider.toUpperCase()}]\nInput queued: "${promptText}"\nStatus: ${hasKey ? 'API key configured — ready for live request wiring.' : 'Saved in local queue (add your API key in Settings).'}`;
      addHistory(`${currentTool}: ${promptText.slice(0, 34)}`, 'Executed from Tools Suite');
    });
    document.getElementById('clearToolBtn').addEventListener('click', () => { toolPromptInput.value = ''; toolOutput.textContent = 'Ready. Select any AI tool and run your prompt.'; });

    function switchView(id) { views.forEach(v => v.classList.toggle('active', v.id === id)); navItems.forEach(n => n.classList.toggle('active', n.dataset.view === id)); }
    function toggleLive() {
      isListening = !isListening; liveMicBtn.classList.toggle('listening', isListening);
      orbStatus.textContent = isListening ? 'Listening... speak a command' : 'Tap Orb or Live Mic';
      if (isListening) switchView('view-home');
    }
    navItems.forEach(btn => btn.addEventListener('click', () => switchView(btn.dataset.view)));
    heroOrb.addEventListener('click', toggleLive); liveMicBtn.addEventListener('click', toggleLive);

    document.getElementById('commandForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const input = document.getElementById('commandInput'), val = input.value.trim();
      if (!val) return;
      orbStatus.textContent = `Queued: ${val}`; addHistory(val, 'Executed via command bar'); input.value = '';
    });

    document.querySelectorAll('[data-run]').forEach(el => {
      el.addEventListener('click', () => { switchView('view-home'); orbStatus.textContent = el.dataset.run; addHistory(el.dataset.run, 'Quick automation'); });
    });
  </script>
</body>
</html>
