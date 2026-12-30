<!DOCTYPE html>
<html lang="it" data-theme="sakura">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="referrer" content="strict-origin-when-cross-origin" />
  <title>TabiLog Japan 🇯🇵 — Il tuo Planner di Viaggio</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Serif+JP:wght@600;700&family=Space+Grotesk:wght@500;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.css" />

  <style>
    :root {
      --bg-app: #fff9fa;
      --bg-panel: #ffffff;
      --bg-card: #ffffff;
      --bg-subtle: #fdf2f4;
      --text-main: #1f1924;
      --text-muted: #6b5e6d;
      --border: #f1dce2;
      --accent: #e11d48;
      --accent-hover: #be123c;
      --accent-soft: rgba(225, 29, 72, 0.12);
      --shadow: 0 6px 20px rgba(31, 25, 36, 0.08);
      --radius: 14px;
      --font-main: 'Inter', system-ui, sans-serif;
    }

    [data-theme="zen"] {
      --bg-app: #f6f7f5;
      --bg-panel: #ffffff;
      --bg-card: #ffffff;
      --bg-subtle: #eef2ee;
      --text-main: #1a241c;
      --text-muted: #5c6b5f;
      --border: #dce4dd;
      --accent: #2e7d32;
      --accent-hover: #1b5e20;
      --accent-soft: rgba(46, 125, 50, 0.12);
      --font-main: 'Inter', system-ui, sans-serif;
    }

    [data-theme="neon"] {
      --bg-app: #090b14;
      --bg-panel: #101424;
      --bg-card: #161b30;
      --bg-subtle: #1c233d;
      --text-main: #f0f4ff;
      --text-muted: #94a3b8;
      --border: #262f4d;
      --accent: #00e5ff;
      --accent-hover: #00b8d4;
      --accent-soft: rgba(0, 229, 255, 0.15);
      --shadow: 0 8px 28px rgba(0, 0, 0, 0.45);
      --font-main: 'Space Grotesk', system-ui, sans-serif;
    }

    [data-theme="kyoto"] {
      --bg-app: #141110;
      --bg-panel: #1c1816;
      --bg-card: #241f1c;
      --bg-subtle: #2e2622;
      --text-main: #f7efe8;
      --text-muted: #b5a499;
      --border: #3a302b;
      --accent: #f59e0b;
      --accent-hover: #d97706;
      --accent-soft: rgba(245, 158, 11, 0.16);
      --shadow: 0 8px 28px rgba(0, 0, 0, 0.5);
      --font-main: 'Noto Serif JP', serif;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body { height: 100%; width: 100%; overflow: hidden; }
    body {
      font-family: var(--font-main);
      background: var(--bg-app);
      color: var(--text-main);
      display: flex;
      flex-direction: column;
    }

    .topbar {
      height: 60px; background: var(--bg-panel); border-bottom: 1px solid var(--border);
      display: flex; align-items: center; justify-content: space-between;
      padding: 0 16px; gap: 12px; z-index: 1000; flex-shrink: 0;
    }

    .brand { display: flex; align-items: center; gap: 10px; min-width: 0; }
    .brand-logo {
      width: 36px; height: 36px; border-radius: 10px; background: var(--accent); color: #fff;
      display: grid; place-items: center; font-size: 18px; flex-shrink: 0;
      box-shadow: 0 2px 10px var(--accent-soft);
    }
    [data-theme="neon"] .brand-logo { color: #050814; }
    .trip-title-input {
      background: transparent; border: 1px solid transparent; color: var(--text-main);
      font-family: inherit; font-size: 16px; font-weight: 700; padding: 4px 8px;
      border-radius: 8px; width: 240px; max-width: 40vw; text-overflow: ellipsis;
    }
    .trip-title-input:hover, .trip-title-input:focus { border-color: var(--border); background: var(--bg-subtle); outline: none; }

    .topbar-actions { display: flex; align-items: center; gap: 8px; flex-wrap: nowrap; }

    .btn {
      border: 1px solid var(--border); background: var(--bg-card); color: var(--text-main);
      padding: 7px 12px; border-radius: 10px; font-family: inherit; font-size: 13px;
      font-weight: 600; cursor: pointer; display: inline-flex; align-items: center;
      gap: 6px; transition: all 0.15s ease; white-space: nowrap; text-decoration: none;
    }
    .btn:hover { border-color: var(--accent); transform: translateY(-1px); }
    .btn-primary { background: var(--accent); color: #ffffff; border-color: var(--accent); }
    [data-theme="neon"] .btn-primary { color: #050814; }
    .btn-primary:hover { background: var(--accent-hover); border-color: var(--accent-hover); }
    .btn-sm { padding: 4px 8px; font-size: 11.5px; border-radius: 8px; }
    .btn-danger { color: #ef4444; border-color: rgba(239,68,68,0.3); }
    .btn-danger:hover { background: rgba(239,68,68,0.1); border-color: #ef4444; }

    .workspace { flex: 1; display: flex; min-height: 0; position: relative; width: 100%; }

    .sidebar {
      width: 475px; max-width: 100%; background: var(--bg-panel);
      border-right: 1px solid var(--border); display: flex; flex-direction: column;
      min-height: 0; z-index: 500; flex-shrink: 0;
    }

    .nav-tabs {
      display: grid; grid-template-columns: repeat(3, 1fr); padding: 10px 12px 0;
      gap: 6px; border-bottom: 1px solid var(--border); background: var(--bg-panel);
    }
    .nav-tab {
      padding: 10px 6px; text-align: center; font-size: 13px; font-weight: 600;
      color: var(--text-muted); cursor: pointer; border-bottom: 2px solid transparent; transition: all 0.15s;
    }
    .nav-tab.active { color: var(--accent); border-bottom-color: var(--accent); }

    .tab-content { flex: 1; overflow-y: auto; padding: 14px; display: none; }
    .tab-content.active { display: block; }

    .days-toolbar { display: flex; align-items: center; justify-content: space-between; gap: 8px; margin-bottom: 6px; }
    .days-bar { display: flex; gap: 6px; overflow-x: auto; padding-bottom: 4px; scrollbar-width: thin; flex: 1; }
    .day-pill {
      padding: 6px 11px; border-radius: 999px; font-size: 12px; font-weight: 600;
      border: 1px solid var(--border); background: var(--bg-subtle); color: var(--text-main);
      cursor: pointer; white-space: nowrap; display: inline-flex; align-items: center; gap: 6px;
    }
    .day-pill.active { background: var(--accent); color: #fff; border-color: var(--accent); }
    [data-theme="neon"] .day-pill.active { color: #050814; }
    .day-dot { width: 8px; height: 8px; border-radius: 50%; display: inline-block; flex-shrink: 0; }

    .reorder-hint {
      font-size: 11px; color: var(--text-muted); margin-bottom: 10px;
      display: flex; align-items: center; gap: 5px;
    }

    .day-accordion {
      border: 1px solid var(--border); border-radius: var(--radius); background: var(--bg-card);
      margin-bottom: 12px; overflow: hidden; transition: border-color 0.15s ease, box-shadow 0.15s ease;
    }
    .day-accordion.on-map { border-color: var(--accent); box-shadow: 0 4px 16px var(--accent-soft); }

    .day-acc-header {
      background: var(--bg-subtle); padding: 11px 12px; display: flex;
      align-items: center; justify-content: space-between; gap: 8px; cursor: pointer; user-select: none;
    }
    .day-acc-left { display: flex; align-items: center; gap: 8px; min-width: 0; flex: 1; }
    .day-chevron { font-size: 11px; color: var(--text-muted); transition: transform 0.2s ease; flex-shrink: 0; }
    .day-accordion.collapsed .day-chevron { transform: rotate(-90deg); }
    .day-title-edit {
      font-weight: 700; font-size: 14px; background: transparent; border: 1px solid transparent;
      color: var(--text-main); width: 100%; font-family: inherit; padding: 2px 4px; border-radius: 6px; min-width: 0;
    }
    .day-title-edit:hover, .day-title-edit:focus { outline: none; border-color: var(--border); background: var(--bg-card); }

    .day-acc-right { display: flex; align-items: center; gap: 6px; flex-shrink: 0; }
    .map-active-badge {
      font-size: 10.5px; font-weight: 700; padding: 3px 8px; border-radius: 999px;
      background: var(--accent); color: #fff; white-space: nowrap;
    }
    [data-theme="neon"] .map-active-badge { color: #050814; }
    .day-count-badge { font-size: 11px; color: var(--text-muted); font-weight: 600; }

    .day-acc-body { padding: 10px 12px 12px; border-top: 1px solid var(--border); }
    .day-accordion.collapsed .day-acc-body { display: none; }

    .day-controls-bar {
      display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between;
      gap: 6px; padding-bottom: 10px; margin-bottom: 10px; border-bottom: 1px dashed var(--border);
      font-size: 12px; color: var(--text-muted);
    }

    .stop-card {
      background: var(--bg-card); border: 1px solid var(--border); border-radius: var(--radius);
      padding: 10px; display: flex; gap: 11px; cursor: pointer;
      transition: transform 0.15s ease, border-color 0.15s ease, box-shadow 0.15s ease, opacity 0.15s ease;
      position: relative; overflow: hidden; user-select: none; -webkit-user-select: none;
    }
    .stop-card:hover { border-color: var(--accent); box-shadow: var(--shadow); }
    .stop-hold-bar {
      position: absolute; top: 0; left: 0; height: 3.5px; width: 0%;
      background: var(--accent); transition: none; pointer-events: none;
    }
    .stop-card.holding .stop-hold-bar { width: 100%; transition: width 1.4s linear; }
    .stop-card.drag-unlocked {
      border: 2px solid var(--accent); box-shadow: 0 10px 26px var(--accent-soft);
      opacity: 0.55; transform: scale(0.98); cursor: grabbing;
    }
    .stop-card.drop-target-before { box-shadow: 0 -4px 0 0 var(--accent); }
    .stop-card.drop-target-after { box-shadow: 0 4px 0 0 var(--accent); }

    .drag-ghost {
      position: fixed; z-index: 3000; pointer-events: none;
      background: var(--accent); color: #fff; padding: 8px 14px;
      border-radius: 999px; font-size: 13px; font-weight: 700;
      box-shadow: 0 10px 25px rgba(0,0,0,0.35);
      transform: translate(-50%, -50%);
      display: flex; align-items: center; gap: 6px;
    }
    [data-theme="neon"] .drag-ghost { color: #050814; }

    .stop-thumb {
      width: 76px; height: 76px; border-radius: 10px; object-fit: cover; flex-shrink: 0;
      background: var(--bg-subtle); display: flex; align-items: center; justify-content: center;
      font-size: 26px; overflow: hidden;
    }
    .stop-thumb img { width: 100%; height: 100%; object-fit: cover; display: block; pointer-events: none; }
    .stop-body { flex: 1; min-width: 0; }
    .stop-top { display: flex; align-items: center; gap: 6px; margin-bottom: 3px; }
    .stop-badge {
      width: 21px; height: 21px; border-radius: 50%; color: #fff; font-size: 11px;
      font-weight: 700; display: grid; place-items: center; flex-shrink: 0;
      border: 1.5px solid #000000;
    }
    .stop-title { font-weight: 700; font-size: 13.5px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
    .stop-sub { font-size: 11px; color: var(--accent); font-weight: 600; margin-bottom: 4px; display: flex; gap: 8px; }
    .stop-desc {
      font-size: 12px; color: var(--text-muted); display: -webkit-box;
      -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; line-height: 1.4;
    }
    .stop-actions { display: flex; gap: 4px; margin-top: 7px; flex-wrap: wrap; }
    .icon-btn {
      border: 1px solid var(--border); background: var(--bg-subtle); color: var(--text-main);
      border-radius: 6px; padding: 3px 7px; font-size: 11px; cursor: pointer;
    }
    .icon-btn:hover { border-color: var(--accent); color: var(--accent); }

    .leg-connector {
      position: relative; margin: 4px 0 4px 26px; padding: 6px 10px 6px 14px;
      border-left: 3.5px solid #10b981; display: flex; flex-direction: column; gap: 5px;
    }
    .leg-row {
      display: flex; align-items: center; justify-content: space-between; gap: 8px; flex-wrap: wrap;
      background: var(--bg-subtle); border: 1px solid var(--border); border-radius: 10px; padding: 5px 9px;
    }
    .leg-color-dot { width: 10px; height: 10px; border-radius: 50%; display: inline-block; flex-shrink: 0; border: 1.5px solid #000000; }
    .leg-select {
      background: var(--bg-card); color: var(--text-main); border: 1px solid var(--border);
      border-radius: 7px; padding: 3px 7px; font-size: 11.5px; font-weight: 600; font-family: inherit; cursor: pointer;
    }
    .leg-meta { font-size: 11px; color: var(--text-muted); font-weight: 600; }

    .station-box {
      background: var(--bg-card); border: 1px solid var(--border); border-radius: 10px;
      padding: 7px 10px; font-size: 11.5px; line-height: 1.45;
      display: flex; flex-direction: column; gap: 4px;
    }
    .station-row { display: flex; align-items: center; justify-content: space-between; gap: 6px; }
    .station-name { font-weight: 700; color: var(--text-main); }
    .station-walk { font-size: 10.5px; color: var(--text-muted); white-space: nowrap; }
    .station-via {
      font-size: 10.5px; color: var(--text-muted);
      background: var(--bg-subtle); padding: 3px 6px; border-radius: 6px;
    }
    .station-transfer-badge {
      font-size: 11px; font-weight: 700; color: #92400e;
      background: #fef3c7; border: 1px solid #f59e0b;
      padding: 4px 7px; border-radius: 7px;
    }
    .station-direct-badge {
      font-size: 10.5px; font-weight: 700; color: #065f46;
      background: #d1fae5; border: 1px solid #10b981;
      padding: 3px 7px; border-radius: 7px;
    }
    .station-net {
      font-size: 10.5px; color: var(--accent); font-weight: 600;
      display: flex; align-items: center; justify-content: space-between; gap: 6px; flex-wrap: wrap; margin-top: 2px;
    }

    .leg-note-input {
      width: 100%; background: transparent; border: none; border-bottom: 1px dashed transparent;
      color: var(--text-muted); font-size: 11px; font-family: inherit; padding: 2px 2px;
    }
    .leg-note-input:hover, .leg-note-input:focus { outline: none; border-bottom-color: var(--accent); color: var(--text-main); }

    .search-box { display: flex; gap: 6px; margin-bottom: 10px; }
    .input {
      width: 100%; padding: 9px 12px; border-radius: 10px; border: 1px solid var(--border);
      background: var(--bg-card); color: var(--text-main); font-family: inherit; font-size: 13px;
    }
    .input:focus { outline: none; border-color: var(--accent); }
    .quick-chips { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 14px; }
    .chip {
      padding: 5px 10px; border-radius: 999px; border: 1px solid var(--border);
      background: var(--bg-subtle); color: var(--text-main); font-size: 12px; cursor: pointer;
    }
    .chip:hover { border-color: var(--accent); color: var(--accent); }
    .chip.selected { background: var(--accent); color: #fff; border-color: var(--accent); }

    .result-item {
      border: 1px solid var(--border); background: var(--bg-card); border-radius: 12px;
      padding: 10px; margin-bottom: 8px; display: flex; justify-content: space-between; align-items: center; gap: 10px;
    }

    .ai-box {
      background: var(--bg-subtle); border: 1px solid var(--border);
      border-radius: var(--radius); padding: 12px; margin-bottom: 12px;
    }
    .ai-log {
      background: var(--bg-card); border: 1px solid var(--border); border-radius: 12px;
      padding: 12px; min-height: 150px; max-height: 290px; overflow-y: auto;
      font-size: 13px; line-height: 1.5; margin-bottom: 10px;
    }
    .ai-msg { margin-bottom: 10px; padding-bottom: 8px; border-bottom: 1px dashed var(--border); }
    .ai-msg:last-child { border-bottom: none; margin-bottom: 0; }

    .map-container { flex: 1; position: relative; min-width: 0; min-height: 0; height: 100%; }
    #map, #gmap { position: absolute; inset: 0; width: 100%; height: 100%; background: #dbe4ee; z-index: 1; }
    #gmap { display: none; z-index: 2; }

    .map-filter-dark .leaflet-tile-pane { filter: invert(100%) hue-rotate(190deg) brightness(92%) contrast(95%) saturate(130%); }
    .map-filter-ukiyoe .leaflet-tile-pane { filter: sepia(52%) contrast(95%) brightness(97%) saturate(90%); }
    .map-filter-sakura .leaflet-tile-pane { filter: sepia(18%) hue-rotate(305deg) saturate(112%) brightness(102%); }
    .map-filter-gstyle .leaflet-tile-pane { filter: brightness(104%) contrast(95%) saturate(122%) hue-rotate(-4deg); }

    .map-day-banner {
      position: absolute; top: 12px; left: 52px; z-index: 800; background: var(--bg-panel);
      border: 1px solid var(--border); border-radius: 12px; padding: 7px 12px; box-shadow: var(--shadow);
      display: flex; align-items: center; gap: 8px; font-size: 12.5px; font-weight: 700; max-width: 240px;
    }

    .map-style-bar {
      position: absolute; top: 12px; right: 12px; z-index: 800; background: var(--bg-panel);
      border: 1px solid var(--border); border-radius: 12px; padding: 6px; box-shadow: var(--shadow);
      display: flex; flex-wrap: wrap; gap: 4px; max-width: calc(100% - 310px);
    }
    .map-style-btn {
      border: none; background: transparent; color: var(--text-main); padding: 5px 8px;
      border-radius: 8px; font-size: 11px; font-weight: 600; cursor: pointer; font-family: inherit;
    }
    .map-style-btn.active { background: var(--accent); color: #fff; }
    [data-theme="neon"] .map-style-btn.active { color: #050814; }
    .map-style-btn.gm-btn { border: 1px solid rgba(66,133,244,0.35); }

    .map-legend {
      position: absolute; bottom: 58px; left: 12px; z-index: 800; background: var(--bg-panel);
      border: 1px solid var(--border); border-radius: 12px; padding: 8px 10px; box-shadow: var(--shadow);
      font-size: 11px; display: flex; flex-direction: column; gap: 4px;
    }
    .legend-item { display: flex; align-items: center; gap: 7px; font-weight: 600; color: var(--text-main); }
    .legend-line { width: 24px; height: 7px; border-radius: 4px; display: inline-block; border: 2px solid #000000; }
    .map-is-dark .legend-line { border-color: #ffffff; }

    .map-hint {
      position: absolute; bottom: 16px; left: 50%; transform: translateX(-50%); z-index: 800;
      background: var(--bg-panel); color: var(--text-main); border: 1px solid var(--border);
      padding: 7px 14px; border-radius: 999px; font-size: 12px; box-shadow: var(--shadow);
      pointer-events: none; white-space: nowrap;
    }

    .empty-div-icon { background: transparent !important; border: none !important; }
    .map-pin-wrap {
      position: relative; transform: translate(-50%, -100%);
      display: inline-flex; flex-direction: column; align-items: center;
      cursor: grab; user-select: none;
    }
    .map-pill-pin {
      display: inline-flex; align-items: center; gap: 4px;
      padding: 3px 8px 3px 4px; border-radius: 999px;
      border: 2.5px solid #000000;
      box-shadow: 0 0 0 1.5px rgba(255,255,255,0.85), 0 4px 10px rgba(0,0,0,0.45);
      color: #ffffff; white-space: nowrap;
    }
    .map-is-dark .map-pill-pin {
      border-color: #ffffff;
      box-shadow: 0 0 0 1.5px rgba(0,0,0,0.75), 0 4px 12px rgba(0,0,0,0.7);
    }
    .map-pill-num {
      min-width: 20px; height: 20px; padding: 0 4px; border-radius: 999px;
      background: rgba(0, 0, 0, 0.36); color: #ffffff; font-size: 11.5px;
      font-weight: 800; display: grid; place-items: center;
      border: 1px solid rgba(255,255,255,0.4);
    }
    .map-pill-icon { font-size: 15px; line-height: 1; text-shadow: 0 1px 2px rgba(0,0,0,0.65); }
    .map-pin-tip-wrap { position: relative; width: 0; height: 0; margin-top: -1px; }
    .map-pin-tip-border {
      position: absolute; left: -8px; top: 0; width: 0; height: 0;
      border-left: 8px solid transparent; border-right: 8px solid transparent; border-top: 10px solid #000000;
    }
    .map-is-dark .map-pin-tip-border { border-top-color: #ffffff; }
    .map-pin-tip-fill {
      position: absolute; left: -5px; top: -1px; width: 0; height: 0;
      border-left: 5px solid transparent; border-right: 5px solid transparent; border-top: 7px solid #e11d48;
    }

    .station-pin {
      display: flex; align-items: center; justify-content: center;
      width: 26px; height: 26px; border-radius: 50%;
      background: #ffffff; border: 2.5px solid #2563eb;
      box-shadow: 0 0 0 2px #000000, 0 3px 8px rgba(0,0,0,0.45);
      font-size: 13px; transform: translate(-50%, -50%);
    }
    .map-is-dark .station-pin { box-shadow: 0 0 0 2px #ffffff, 0 3px 8px rgba(0,0,0,0.7); }

    .transfer-pin {
      display: flex; align-items: center; justify-content: center;
      width: 28px; height: 28px; border-radius: 50%;
      background: #f59e0b; border: 2.5px solid #000000;
      box-shadow: 0 0 0 2px rgba(255,255,255,0.9), 0 3px 8px rgba(0,0,0,0.5);
      font-size: 14px; transform: translate(-50%, -50%);
    }
    .map-is-dark .transfer-pin {
      border-color: #ffffff;
      box-shadow: 0 0 0 2px rgba(0,0,0,0.8), 0 3px 8px rgba(0,0,0,0.75);
    }

    .mid-station-dot {
      width: 11px; height: 11px; border-radius: 50%;
      background: #ffffff; border: 2.5px solid #2563eb;
      box-shadow: 0 0 0 1.5px #000000;
      transform: translate(-50%, -50%);
    }
    .map-is-dark .mid-station-dot { box-shadow: 0 0 0 1.5px #ffffff; }

    .leaflet-popup-content-wrapper {
      background: var(--bg-panel); color: var(--text-main); border-radius: 14px;
      border: 1px solid var(--border); padding: 0; overflow: hidden;
    }
    .leaflet-popup-content { margin: 0; width: 278px !important; }
    .popup-img { width: 100%; height: 115px; object-fit: cover; display: block; background: var(--bg-subtle); }
    .popup-body { padding: 10px 12px; color: #1f1924; }
    .leaflet-popup-content .popup-body { color: var(--text-main); }
    .popup-title { font-weight: 700; font-size: 14px; margin-bottom: 4px; }
    .popup-desc { font-size: 12px; color: #555; line-height: 1.4; margin-bottom: 8px; }
    .leaflet-popup-content .popup-desc { color: var(--text-muted); }
    .popup-icon-bar {
      display: flex; flex-wrap: wrap; gap: 3px; margin-bottom: 8px;
      padding: 5px; background: #f8f5f6; border-radius: 8px; border: 1px solid #e5dce0;
    }
    .leaflet-popup-content .popup-icon-bar { background: var(--bg-subtle); border-color: var(--border); }
    .popup-emoji-btn {
      border: 1px solid transparent; background: transparent; cursor: pointer;
      font-size: 15px; padding: 2px 4px; border-radius: 6px;
    }
    .popup-emoji-btn:hover, .popup-emoji-btn.active { background: #fff; border-color: var(--accent); }

    .modal-backdrop {
      position: fixed; inset: 0; background: rgba(0,0,0,0.55); backdrop-filter: blur(4px);
      z-index: 2000; display: none; align-items: center; justify-content: center; padding: 16px;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      background: var(--bg-panel); color: var(--text-main); border: 1px solid var(--border);
      border-radius: 18px; width: 100%; max-width: 540px; max-height: 90vh; overflow-y: auto;
      padding: 20px; box-shadow: 0 20px 50px rgba(0,0,0,0.35);
    }
    .modal-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; }
    .form-group { margin-bottom: 11px; }
    .form-label { display: block; font-size: 12px; font-weight: 600; margin-bottom: 4px; color: var(--text-muted); }
    .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .emoji-picker { display: flex; flex-wrap: wrap; gap: 5px; margin-top: 4px; }
    .emoji-opt {
      border: 1px solid var(--border); background: var(--bg-subtle); border-radius: 8px;
      padding: 4px 8px; cursor: pointer; font-size: 16px;
    }
    .emoji-opt.selected { border-color: var(--accent); background: var(--accent-soft); }

    .station-picker-card {
      background: var(--bg-subtle); border: 1px solid var(--border);
      border-radius: 12px; padding: 12px; margin-bottom: 12px;
    }
    .station-search-list {
      max-height: 140px; overflow-y: auto; margin-top: 6px;
      display: flex; flex-direction: column; gap: 5px;
    }

    .theme-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 12px; }
    .theme-card {
      border: 1px solid var(--border); border-radius: 12px; padding: 10px;
      cursor: pointer; background: var(--bg-subtle); text-align: left;
    }
    .theme-card.active { border: 2px solid var(--accent); }

    .mobile-toggle {
      display: none; position: fixed; bottom: 20px; right: 16px; z-index: 1500;
      padding: 10px 18px; border-radius: 999px; box-shadow: 0 8px 25px rgba(0,0,0,0.3);
    }

    @media (max-width: 1080px) {
      .map-day-banner { display: none; }
      .map-style-bar { max-width: calc(100% - 70px); }
    }
    @media (max-width: 860px) {
      .sidebar { width: 100%; position: absolute; inset: 0; }
      .sidebar.mobile-hidden { display: none; }
      .mobile-toggle { display: inline-flex; }
      .trip-title-input { width: 145px; font-size: 14px; }
      .btn-hide-sm { display: none; }
      .map-hint { display: none; }
      .map-legend { bottom: 20px; }
    }
  </style>
</head>
<body>

  <header class="topbar">
    <div class="brand">
      <div class="brand-logo">⛩️</div>
      <input id="tripTitleInput" class="trip-title-input" value="Viaggio in Giappone 🇯🇵" title="Clicca per modificare il titolo" />
    </div>
    <div class="topbar-actions">
      <button class="btn" onclick="openModal('themeModal')">🎨 <span class="btn-hide-sm">Stile Sito</span></button>
      <button class="btn" onclick="switchTab('ai')">✨ <span class="btn-hide-sm">AI Planner</span></button>
      <button class="btn btn-primary" onclick="openModal('shareModal')">🚀 <span class="btn-hide-sm">Condividi / Pubblica</span></button>
    </div>
  </header>

  <main class="workspace">
    <aside id="sidebar" class="sidebar">
      <div class="nav-tabs">
        <div class="nav-tab active" data-tab="itinerary" onclick="switchTab('itinerary')">📅 Itinerario</div>
        <div class="nav-tab" data-tab="explore" onclick="switchTab('explore')">🔍 Esplora</div>
        <div class="nav-tab" data-tab="ai" onclick="switchTab('ai')">✨ AI Giappone</div>
      </div>

      <section id="tab-itinerary" class="tab-content active">
        <div class="days-toolbar">
          <div id="daysBar" class="days-bar"></div>
          <button class="btn btn-sm" onclick="toggleAllAccordions()" title="Apri o chiudi tutti i giorni">⇅</button>
        </div>
        <div class="reorder-hint">✋ Tieni premuto ~1,5s su una tappa per spostarla nell'elenco</div>
        <div id="daysAccordionList"></div>
      </section>

      <section id="tab-explore" class="tab-content">
        <div class="search-box">
          <input id="searchInput" class="input" placeholder="Cerca luoghi in Giappone (es. Ramen Shibuya, Kyoto)..." onkeydown="if(event.key==='Enter') searchPhoton()" />
          <button class="btn btn-primary" onclick="searchPhoton()">Cerca</button>
        </div>
        <div class="form-label" style="margin-bottom:6px;">Scopri intorno alla vista attuale della mappa:</div>
        <div class="quick-chips">
          <button class="chip" onclick="searchNearbyOSM('restaurant')">🍜 Ristoranti</button>
          <button class="chip" onclick="searchNearbyOSM('temple')">⛩️ Templi & Santuari</button>
          <button class="chip" onclick="searchNearbyOSM('cafe')">☕ Café & Matcha</button>
          <button class="chip" onclick="searchNearbyOSM('hotel')">🏨 Hotel</button>
          <button class="chip" onclick="searchNearbyOSM('attraction')">🎡 Attrazioni</button>
        </div>
        <div id="searchStatus" style="font-size:12px; color:var(--text-muted); margin-bottom:8px;"></div>
        <div id="searchResults"></div>
      </section>

      <section id="tab-ai" class="tab-content">
        <div class="ai-box">
          <div style="font-weight:700; font-size:14px; margin-bottom:6px;">🤖 Generatore Itinerario Giappone (100% Gratuito)</div>
          <div class="form-row" style="margin-bottom:8px;">
            <select id="aiCity" class="input">
              <option value="Tokyo">🗼 Tokyo</option>
              <option value="Kyoto">⛩️ Kyoto</option>
              <option value="Osaka">🐙 Osaka</option>
              <option value="Nara">🦌 Nara</option>
              <option value="Hakone">🗻 Hakone & Fuji</option>
              <option value="Kamakura">🌊 Kamakura</option>
              <option value="Hiroshima">🕊️ Hiroshima & Miyajima</option>
            </select>
            <select id="aiMood" class="input">
              <option value="all">✨ Mix Completo</option>
              <option value="food">🍜 Foodie & Street Food</option>
              <option value="culture">⛩️ Templi & Tradizione</option>
              <option value="pop">🎮 Anime, Tech & Neon</option>
              <option value="nature">🌸 Natura & Relax</option>
            </select>
          </div>
          <div style="display:flex; gap:8px;">
            <select id="aiTargetDay" class="input"></select>
            <button class="btn btn-primary" onclick="generateLocalAIStops()">✨ Aggiungi Tappe</button>
          </div>
        </div>

        <div id="aiLog" class="ai-log">
          <div class="ai-msg">
            <strong>TabiBot 🇯🇵:</strong> Ciao! Posso generare tappe geolocalizzate in Giappone gratuitamente, ottimizzare i percorsi del giorno o collegarmi gratuitamente a <strong>Google Gemini</strong> se inserisci la tua API key personale.
          </div>
        </div>

        <div class="search-box">
          <input id="aiPrompt" class="input" placeholder="Chiedi all'AI (es. 'Migliori posti per ramen a Shinjuku')..." onkeydown="if(event.key==='Enter') handleAIChat()" />
          <button class="btn btn-primary" onclick="handleAIChat()">Invia</button>
        </div>

        <details style="font-size:12px; color:var(--text-muted); margin-top:8px;">
          <summary style="cursor:pointer; font-weight:600;">⚙️ Collega Google Gemini Free Tier (Opzionale)</summary>
          <div style="margin-top:8px; display:flex; flex-direction:column; gap:6px;">
            <span>Ottieni una chiave gratis su <em>aistudio.google.com</em> (salvata solo sul tuo browser):</span>
            <input id="geminiKeyInput" type="password" class="input" placeholder="Incolla Gemini API Key (AIza...)" onchange="saveGeminiConfig()" />
            <input id="geminiModelInput" class="input" value="gemini-2.5-flash" placeholder="Modello (es. gemini-2.5-flash)" onchange="saveGeminiConfig()" />
          </div>
        </details>
      </section>
    </aside>

    <section id="mapContainer" class="map-container map-is-light">
      <div id="mapDayBanner" class="map-day-banner"></div>
      <div class="map-style-bar" id="mapStyleBar">
        <button class="map-style-btn gm-btn" data-style="gm_roadmap" onclick="setMapStyle('gm_roadmap')">🇬 Google Strade</button>
        <button class="map-style-btn gm-btn" data-style="gm_hybrid" onclick="setMapStyle('gm_hybrid')">🇬 Google Ibrida</button>
        <button class="map-style-btn gm-btn" data-style="gm_satellite" onclick="setMapStyle('gm_satellite')">🇬 Google Sat</button>
        <button class="map-style-btn gm-btn" data-style="gm_terrain" onclick="setMapStyle('gm_terrain')">🇬 Google Rilievi</button>
        <button class="map-style-btn active" data-style="street" onclick="setMapStyle('street')">🗺️ Standard</button>
        <button class="map-style-btn" data-style="gstyle" onclick="setMapStyle('gstyle')">🎨 Stradale Vivo</button>
        <button class="map-style-btn" data-style="gsi" onclick="setMapStyle('gsi')">🇯🇵 GSI</button>
        <button class="map-style-btn" data-style="light" onclick="setMapStyle('light')">🤍 Minimal</button>
        <button class="map-style-btn" data-style="darkgray" onclick="setMapStyle('darkgray')">🌑 Dark</button>
        <button class="map-style-btn" data-style="dark" onclick="setMapStyle('dark')">🌃 Cyberpunk</button>
        <button class="map-style-btn" data-style="ukiyoe" onclick="setMapStyle('ukiyoe')">📜 Ukiyo-e</button>
        <button class="map-style-btn" data-style="sakura" onclick="setMapStyle('sakura')">🌸 Sakura</button>
        <button class="map-style-btn" data-style="hybrid" onclick="setMapStyle('hybrid')">🛰️ Ibrida</button>
        <button class="map-style-btn" data-style="topo" onclick="setMapStyle('topo')">⛰️ Topo</button>
        <button class="map-style-btn" style="border-left:1px solid var(--border); color:var(--accent);" onclick="openModal('gmapsKeyModal')" title="Inserisci o cambia la tua Google Maps Demo Key">🔑 Key Google</button>
        <button class="map-style-btn" style="color:var(--accent);" onclick="openViewInGoogleMaps()" title="Apri la zona attuale su Google Maps">↗️</button>
      </div>
      <div id="map"></div>
      <div id="gmap"></div>
      <div class="map-legend" id="mapLegend"></div>
      <div class="map-hint" id="mapHint">💡 Trascina per muoverti • Rotellina senza Ctrl • Percorsi pedonali & ferroviari reali</div>
    </section>
  </main>

  <button id="mobileToggleBtn" class="btn btn-primary mobile-toggle" onclick="toggleMobileView()">🗺️ Vedi Mappa</button>

  <!-- MODAL: GOOGLE MAPS DEMO KEY -->
  <div id="gmapsKeyModal" class="modal-backdrop">
    <div class="modal">
      <div class="modal-header">
        <h3>🔑 Google Maps API / Demo Key</h3>
        <button class="btn btn-sm" onclick="closeModal('gmapsKeyModal')">✕</button>
      </div>
      <div class="ai-box" style="font-size:12.5px; line-height:1.5;">
        <strong>Sicurezza 100%:</strong> La chiave viene salvata <strong>solo nel tuo browser</strong> (<code>localStorage</code>) e <strong>non</strong> viene pubblicata nel codice su GitHub.<br>
        Puoi usare la tua <em>Maps Demo Key</em> (per uso personale/test) oppure una chiave standard di Google Maps.
      </div>
      <div class="form-group">
        <label class="form-label">Incolla qui la tua Google Maps Key (AIza...)</label>
        <input id="gmapsKeyInput" type="password" class="input" placeholder="AIzaSy..." />
      </div>
      <div style="display:flex; justify-content:space-between; gap:8px; margin-top:12px;">
        <button class="btn btn-sm btn-danger" onclick="clearGoogleMapsKey()">🗑️ Rimuovi chiave</button>
        <div style="display:flex; gap:8px;">
          <button class="btn" onclick="closeModal('gmapsKeyModal')">Annulla</button>
          <button class="btn btn-primary" onclick="saveAndActivateGoogleMapsKey()">✅ Salva e Attiva Google Maps</button>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL: AGGIUNGI / MODIFICA TAPPA -->
  <div id="stopModal" class="modal-backdrop">
    <div class="modal">
      <div class="modal-header">
        <h3 id="stopModalTitle">📍 Nuovo Segnaposto</h3>
        <button class="btn btn-sm" onclick="closeModal('stopModal')">✕</button>
      </div>
      <input type="hidden" id="editStopId" />
      <div class="form-group">
        <label class="form-label">Nome del luogo *</label>
        <div style="display:flex; gap:6px;">
          <input id="stopName" class="input" placeholder="Es. Tokyo Tower, Ichiran Shibuya, Castello di Himeji..." />
          <button class="btn btn-sm btn-primary" type="button" onclick="locateStopInModal()" title="Trova le coordinate esatte in Giappone + foto">🔍 Trova</button>
          <button class="btn btn-sm" type="button" onclick="autoFetchWikipedia()" title="Cerca solo foto e info da Wikipedia">✨ Wiki</button>
        </div>
        <div id="stopGeoStatus" style="font-size:11.5px; color:var(--accent); margin-top:4px; font-weight:600;"></div>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label class="form-label">Giorno</label>
          <select id="stopDay" class="input"></select>
        </div>
        <div class="form-group">
          <label class="form-label">Orario</label>
          <input id="stopTime" class="input" placeholder="Es. 09:30" />
        </div>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label class="form-label">Categoria</label>
          <select id="stopCat" class="input">
            <option value="Attrazione">Attrazione / Tempio</option>
            <option value="Ristorante">Ristorante / Cibo</option>
            <option value="Hotel">Hotel / Ryokan</option>
            <option value="Trasporto">Stazione / Trasporto</option>
            <option value="Shopping">Shopping / Quartiere</option>
            <option value="Natura">Natura / Parco</option>
          </select>
        </div>
        <div class="form-group">
          <label class="form-label">Colore Pin</label>
          <input id="stopColor" type="color" class="input" style="height:38px; padding:3px;" value="#e11d48" />
        </div>
      </div>
      <div class="form-group">
        <label class="form-label">Icona sulla mappa (accanto al numero)</label>
        <input id="stopIcon" class="input" value="⛩️" style="width:70px; text-align:center; font-size:18px;" />
        <div class="emoji-picker">
          <span class="emoji-opt" onclick="pickEmoji('⛩️')">⛩️</span>
          <span class="emoji-opt" onclick="pickEmoji('🍜')">🍜</span>
          <span class="emoji-opt" onclick="pickEmoji('🍣')">🍣</span>
          <span class="emoji-opt" onclick="pickEmoji('🗼')">🗼</span>
          <span class="emoji-opt" onclick="pickEmoji('🏯')">🏯</span>
          <span class="emoji-opt" onclick="pickEmoji('🌸')">🌸</span>
          <span class="emoji-opt" onclick="pickEmoji('🗻')">🗻</span>
          <span class="emoji-opt" onclick="pickEmoji('🚅')">🚅</span>
          <span class="emoji-opt" onclick="pickEmoji('🏨')">🏨</span>
          <span class="emoji-opt" onclick="pickEmoji('🛍️')">🛍️</span>
          <span class="emoji-opt" onclick="pickEmoji('☕')">☕</span>
          <span class="emoji-opt" onclick="pickEmoji('🦌')">🦌</span>
          <span class="emoji-opt" onclick="pickEmoji('🍡')">🍡</span>
          <span class="emoji-opt" onclick="pickEmoji('🐙')">🐙</span>
          <span class="emoji-opt" onclick="pickEmoji('🍈')">🍈</span>
          <span class="emoji-opt" onclick="pickEmoji('🌊')">🌊</span>
        </div>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label class="form-label">Latitudine</label>
          <input id="stopLat" type="number" step="any" class="input" oninput="modalCoordsSource='manual'" />
        </div>
        <div class="form-group">
          <label class="form-label">Longitudine</label>
          <input id="stopLng" type="number" step="any" class="input" oninput="modalCoordsSource='manual'" />
        </div>
      </div>
      <div class="form-group">
        <label class="form-label">URL Foto (lascia vuoto o clicca "🔍 Trova")</label>
        <input id="stopPhoto" class="input" placeholder="https://..." />
      </div>
      <div class="form-group">
        <label class="form-label">Descrizione & Note</label>
        <textarea id="stopDesc" class="input" rows="3" placeholder="Cosa vedere, piatti da provare, consigli..."></textarea>
      </div>
      <div style="display:flex; justify-content:flex-end; gap:8px; margin-top:14px;">
        <button class="btn" onclick="closeModal('stopModal')">Annulla</button>
        <button id="saveStopBtn" class="btn btn-primary" onclick="saveStopFromModal()">💾 Salva Segnaposto</button>
      </div>
    </div>
  </div>

  <!-- MODAL: SCEGLI STAZIONI METRO / TRENO -->
  <div id="stationModal" class="modal-backdrop">
    <div class="modal">
      <div class="modal-header">
        <h3>🚉 Scegli Stazione di Partenza e Arrivo</h3>
        <button class="btn btn-sm" onclick="closeModal('stationModal')">✕</button>
      </div>
      <input type="hidden" id="stationLegStopId" />
      <div id="stationLegSubtitle" style="font-size:12.5px; color:var(--text-muted); margin-bottom:12px;"></div>

      <div class="station-picker-card">
        <div style="font-weight:700; font-size:13px; margin-bottom:6px;">🚉 1. Stazione di Partenza</div>
        <div id="currentFromStationLabel" style="font-size:12px; color:var(--accent); font-weight:700; margin-bottom:8px;"></div>
        <div class="form-label">Stazioni vicine suggerite:</div>
        <div id="nearbyFromChips" class="quick-chips" style="margin-bottom:8px;"></div>
        <div class="search-box" style="margin-bottom:4px;">
          <input id="searchFromStationInput" class="input" placeholder="Cerca qualsiasi stazione (es. Shibuya, Tokyo, Ueno)..." onkeydown="if(event.key==='Enter') searchCustomStation('from')" />
          <button class="btn btn-sm btn-primary" onclick="searchCustomStation('from')">🔍 Cerca</button>
        </div>
        <div id="resultsFromStation" class="station-search-list"></div>
      </div>

      <div class="station-picker-card">
        <div style="font-weight:700; font-size:13px; margin-bottom:6px;">🏁 2. Stazione di Arrivo</div>
        <div id="currentToStationLabel" style="font-size:12px; color:var(--accent); font-weight:700; margin-bottom:8px;"></div>
        <div class="form-label">Stazioni vicine suggerite:</div>
        <div id="nearbyToChips" class="quick-chips" style="margin-bottom:8px;"></div>
        <div class="search-box" style="margin-bottom:4px;">
          <input id="searchToStationInput" class="input" placeholder="Cerca qualsiasi stazione (es. Kyoto, Namba, Shinagawa)..." onkeydown="if(event.key==='Enter') searchCustomStation('to')" />
          <button class="btn btn-sm btn-primary" onclick="searchCustomStation('to')">🔍 Cerca</button>
        </div>
        <div id="resultsToStation" class="station-search-list"></div>
      </div>

      <div style="display:flex; justify-content:space-between; gap:8px; margin-top:12px;">
        <button class="btn btn-sm" onclick="resetCustomStations()">✨ Ripristina Automatiche</button>
        <button class="btn btn-primary" onclick="closeModal('stationModal')">✅ Fatto</button>
      </div>
    </div>
  </div>

  <!-- MODAL: STILE SITO -->
  <div id="themeModal" class="modal-backdrop">
    <div class="modal">
      <div class="modal-header">
        <h3>🎨 Personalizza Stile del Sito</h3>
        <button class="btn btn-sm" onclick="closeModal('themeModal')">✕</button>
      </div>
      <div class="theme-grid">
        <div class="theme-card" data-theme-pick="sakura" onclick="applySiteTheme('sakura')">
          <strong>🌸 Sakura</strong><br><small style="color:var(--text-muted)">Elegante, rosa ciliegio e crema</small>
        </div>
        <div class="theme-card" data-theme-pick="zen" onclick="applySiteTheme('zen')">
          <strong>🎋 Zen Minimal</strong><br><small style="color:var(--text-muted)">Pulito stile Wanderlog, verde matcha</small>
        </div>
        <div class="theme-card" data-theme-pick="neon" onclick="applySiteTheme('neon')">
          <strong>🌃 Tokyo Neon</strong><br><small style="color:var(--text-muted)">Dark mode ciano cyberpunk</small>
        </div>
        <div class="theme-card" data-theme-pick="kyoto" onclick="applySiteTheme('kyoto')">
          <strong>🏮 Kyoto Notte</strong><br><small style="color:var(--text-muted)">Scuro caldo, oro e serif</small>
        </div>
      </div>
      <div class="ai-box">
        <div style="font-weight:700; font-size:13px; margin-bottom:8px;">🖌️ Personalizzazione Libera</div>
        <div class="form-row">
          <div class="form-group">
            <label class="form-label">Colore Principale</label>
            <input id="customAccent" type="color" class="input" style="height:38px; padding:3px;" value="#e11d48" onchange="applyCustomAccent(this.value)" />
          </div>
          <div class="form-group">
            <label class="form-label">Font del Sito</label>
            <select id="customFont" class="input" onchange="applyCustomFont(this.value)">
              <option value="'Inter', sans-serif">Moderno (Inter)</option>
              <option value="'Noto Serif JP', serif">Editoriale Giapponese</option>
              <option value="'Space Grotesk', sans-serif">Futuristico (Tokyo)</option>
            </select>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL: CONDIVIDI & PUBBLICA ONLINE -->
  <div id="shareModal" class="modal-backdrop">
    <div class="modal">
      <div class="modal-header">
        <h3>🚀 Condividi & Pubblica Online (0€)</h3>
        <button class="btn btn-sm" onclick="closeModal('shareModal')">✕</button>
      </div>
      <div class="ai-box">
        <div style="font-weight:700; font-size:13px; margin-bottom:6px;">🔗 Link Diretto al Tuo Itinerario</div>
        <p style="font-size:12px; color:var(--text-muted); margin-bottom:8px;">Genera un URL che contiene tutto il tuo viaggio: chiunque aprirà il link vedrà i tuoi giorni e i tuoi segnaposto.</p>
        <button class="btn btn-primary" onclick="copyShareUrl()">📋 Copia Link Condivisibile</button>
        <span id="shareFeedback" style="font-size:12px; margin-left:8px; color:var(--accent);"></span>
      </div>
      <div style="display:flex; gap:8px; flex-wrap:wrap; margin-bottom:14px;">
        <button class="btn" onclick="exportTripJSON()">⬇️ Scarica JSON</button>
        <label class="btn" style="cursor:pointer;">⬆️ Importa JSON <input type="file" accept=".json" style="display:none;" onchange="importTripJSON(event)" /></label>
        <button class="btn btn-danger" onclick="resetToDefaultTrip()">↺ Ripristina Demo Giappone</button>
      </div>
      <div style="font-size:12px; color:var(--text-muted); line-height:1.5; border-top:1px solid var(--border); padding-top:10px;">
        <strong>Come aggiornarlo su GitHub Pages:</strong><br>
        Apri il file <code>index.html</code> nel tuo repository → clicca l'icona della matita ✏️ → sostituisci il codice → <strong>Commit changes</strong>!
      </div>
    </div>
  </div>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.js"></script>
  <script>
    if (typeof L === "undefined") {
      document.write('<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"><\/script>');
    }
  </script>

  <script>
    const DAY_COLORS = ['#e11d48', '#2563eb', '#059669', '#d97706', '#7c3aed', '#0891b2', '#db2777'];
    const QUICK_ICONS = ['⛩️', '🍜', '🍣', '🗼', '🏯', '🌸', '🗻', '🚅', '🏨', '🛍️', '☕', '🦌', '🍡', '🐙', '🍈', '🌊', '📍'];

    const TRANSPORT_MODES = {
      foot:       { label: "🚶 A piedi",       short: "A piedi",       icon: "🚶", color: "#10b981", speedKmh: 4.5,  valhalla: "pedestrian", dash: "4, 7",   weight: 4.5 },
      metro:      { label: "🚇 Metro / Treno", short: "Metro / Treno", icon: "🚇", color: "#2563eb", speedKmh: 28,   valhalla: null,         dash: "9, 6",   weight: 4.5 },
      shinkansen: { label: "🚄 Shinkansen",    short: "Shinkansen",    icon: "🚄", color: "#e11d48", speedKmh: 210,  valhalla: null,         dash: "14, 7",  weight: 5.5 },
      bus:        { label: "🚌 Autobus",       short: "Autobus",       icon: "🚌", color: "#f59e0b", speedKmh: 22,   valhalla: "bus",        dash: null,     weight: 4.5 },
      car:        { label: "🚕 Taxi / Auto",   short: "Taxi / Auto",   icon: "🚕", color: "#8b5cf6", speedKmh: 35,   valhalla: "auto",       dash: null,     weight: 4.5 },
      ferry:      { label: "⛴️ Traghetto",     short: "Traghetto",     icon: "⛴️", color: "#06b6d4", speedKmh: 25,   valhalla: null,         dash: "7, 7",   weight: 4.5 }
    };

    const SHINKANSEN_CORRIDOR = [
      { name: "Hiroshima (広島)", lat: 34.3977, lng: 132.4754 },
      { name: "Fukuyama (福山)", lat: 34.4892, lng: 133.3614 },
      { name: "Okayama (岡山)", lat: 34.6664, lng: 133.9185 },
      { name: "Himeji (姫路)", lat: 34.8271, lng: 134.6906 },
      { name: "Shin-Kobe (新神戸)", lat: 34.7064, lng: 135.1956 },
      { name: "Shin-Osaka (新大阪)", lat: 34.7335, lng: 135.5003 },
      { name: "Kyoto (京都)", lat: 34.9858, lng: 135.7588 },
      { name: "Maibara (米原)", lat: 35.3145, lng: 136.2896 },
      { name: "Nagoya (名古屋)", lat: 35.1709, lng: 136.8815 },
      { name: "Hamamatsu (浜松)", lat: 34.7038, lng: 137.7347 },
      { name: "Shizuoka (静岡)", lat: 34.9717, lng: 138.3889 },
      { name: "Atami (熱海)", lat: 35.1036, lng: 139.0777 },
      { name: "Odawara (小田原)", lat: 35.2562, lng: 139.1556 },
      { name: "Shin-Yokohama (新横浜)", lat: 35.5075, lng: 139.6176 },
      { name: "Shinagawa (品川)", lat: 35.6285, lng: 139.7388 },
      { name: "Tokyo (東京)", lat: 35.6812, lng: 139.7671 },
      { name: "Ueno (上野)", lat: 35.7138, lng: 139.7773 },
      { name: "Omiya (大宮)", lat: 35.9063, lng: 139.6240 }
    ];

    const JAPAN_STATIONS_DB = [
      { name: "Asakusa (浅草)", lat: 35.7118, lng: 139.7984, net: "Tokyo Metro Ginza / Toei Asakusa / Tobu", shinkansen: false },
      { name: "Tokyo Skytree (とうきょうスカイツリー)", lat: 35.7104, lng: 139.8087, net: "Tobu Skytree Line", shinkansen: false },
      { name: "Oshiage / Skytree (押上)", lat: 35.7102, lng: 139.8133, net: "Tokyo Metro Hanzomon / Toei Asakusa", shinkansen: false },
      { name: "Ueno (上野)", lat: 35.7138, lng: 139.7773, net: "JR East / Tokyo Metro Ginza & Hibiya", shinkansen: true },
      { name: "Tokyo (東京)", lat: 35.6812, lng: 139.7671, net: "JR Shinkansen / Yamanote / Marunouchi", shinkansen: true },
      { name: "Harajuku (原宿)", lat: 35.6702, lng: 139.7027, net: "JR Yamanote Line", shinkansen: false },
      { name: "Meiji-jingumae (明治神宮前)", lat: 35.6685, lng: 139.7051, net: "Tokyo Metro Chiyoda / Fukutoshin", shinkansen: false },
      { name: "Shibuya (渋谷)", lat: 35.6580, lng: 139.7016, net: "JR Yamanote / Tokyo Metro Ginza & Hanzomon", shinkansen: false },
      { name: "Shinjuku (新宿)", lat: 35.6896, lng: 139.7006, net: "JR Yamanote / Chuo / Metro Marunouchi", shinkansen: false },
      { name: "Akihabara (秋葉原)", lat: 35.6984, lng: 139.7731, net: "JR Yamanote / Metro Hibiya / Tsukuba Exp", shinkansen: false },
      { name: "Tsukiji (築地)", lat: 35.6680, lng: 139.7725, net: "Tokyo Metro Hibiya Line", shinkansen: false },
      { name: "Shin-Toyosu (新豊洲)", lat: 35.6491, lng: 139.7900, net: "Yurikamome Line", shinkansen: false },
      { name: "Roppongi (六本木)", lat: 35.6628, lng: 139.7314, net: "Tokyo Metro Hibiya / Toei Oedo", shinkansen: false },
      { name: "Ikebukuro (池袋)", lat: 35.7295, lng: 139.7109, net: "JR Yamanote / Tokyo Metro Marunouchi", shinkansen: false },
      { name: "Ginza (銀座)", lat: 35.6717, lng: 139.7649, net: "Tokyo Metro Ginza / Marunouchi / Hibiya", shinkansen: false },
      { name: "Shinagawa (品川)", lat: 35.6285, lng: 139.7388, net: "JR Shinkansen / Yamanote / Keikyu", shinkansen: true },
      { name: "Shimoyoshida (下吉田)", lat: 35.4979, lng: 138.8045, net: "Fujikyu Railway Line", shinkansen: false },
      { name: "Kawaguchiko (河口湖)", lat: 35.4983, lng: 138.7689, net: "Fujikyu Railway Line", shinkansen: false },
      { name: "Odawara (小田原)", lat: 35.2562, lng: 139.1556, net: "JR Tokaido Shinkansen / Odakyu", shinkansen: true },
      { name: "Chokoku-no-Mori (彫刻の森)", lat: 35.2442, lng: 139.0496, net: "Hakone Tozan Railway", shinkansen: false },
      { name: "Kyoto (京都)", lat: 34.9858, lng: 135.7588, net: "JR Shinkansen / Nara / Subway Karasuma", shinkansen: true },
      { name: "Fushimi-Inari (伏見稲荷)", lat: 34.9673, lng: 135.7695, net: "Keihan Main Line / JR Inari", shinkansen: false },
      { name: "Shijo / Karasuma (四条・烏丸)", lat: 35.0037, lng: 135.7596, net: "Kyoto Subway Karasuma / Hankyu", shinkansen: false },
      { name: "Gion-Shijo (祇園四条)", lat: 35.0038, lng: 135.7722, net: "Keihan Main Line", shinkansen: false },
      { name: "Kiyomizu-Gojo (清水五条)", lat: 34.9960, lng: 135.7688, net: "Keihan Main Line", shinkansen: false },
      { name: "Arashiyama / Saga-Arashiyama (嵐山)", lat: 35.0185, lng: 135.6810, net: "JR Sagano / Randen / Hankyu", shinkansen: false },
      { name: "Kintetsu-Nara (近鉄奈良)", lat: 34.6841, lng: 135.8280, net: "Kintetsu Nara Line", shinkansen: false },
      { name: "JR Nara (奈良)", lat: 34.6808, lng: 135.8189, net: "JR Yamatoji / Nara Line", shinkansen: false },
      { name: "Osakajokoen (大阪城公園)", lat: 34.6890, lng: 135.5345, net: "JR Osaka Loop Line", shinkansen: false },
      { name: "Morinomiya (森ノ宮)", lat: 34.6813, lng: 135.5340, net: "Osaka Metro Chuo / JR Loop", shinkansen: false },
      { name: "Namba / Shinsaibashi (難波・心斎橋)", lat: 34.6715, lng: 135.5008, net: "Osaka Metro Midosuji / Kintetsu", shinkansen: false },
      { name: "Osaka / Umeda (大阪・梅田)", lat: 34.7025, lng: 135.4959, net: "JR / Osaka Metro Midosuji / Hankyu", shinkansen: false },
      { name: "Shin-Osaka (新大阪)", lat: 34.7335, lng: 135.5003, net: "JR Tokaido-Sanyo Shinkansen / Midosuji", shinkansen: true },
      { name: "Kamakura (鎌倉)", lat: 35.3190, lng: 139.5504, net: "JR Yokosuka / Enoden", shinkansen: false },
      { name: "Hase (長谷)", lat: 35.3113, lng: 139.5361, net: "Enoden Electric Railway", shinkansen: false },
      { name: "Hiroshima (広島)", lat: 34.3977, lng: 132.4754, net: "JR Sanyo Shinkansen / Hiroden", shinkansen: true },
      { name: "Miyajimaguchi (宮島口)", lat: 34.3125, lng: 132.3030, net: "JR Sanyo Line / Ferry", shinkansen: false }
    ];

    const DEFAULT_TRIP = {
      title: "Viaggio in Giappone 🇯🇵",
      theme: "sakura",
      mapStyle: "street",
      days: [
        { id: "d1", title: "Giorno 1: Tokyo Storica (Asakusa & Ueno)", color: "#e11d48", collapsed: false },
        { id: "d2", title: "Giorno 2: Tokyo Pop (Harajuku, Shibuya, Shinjuku)", color: "#2563eb", collapsed: true },
        { id: "d3", title: "Giorno 3: Monte Fuji & Hakone", color: "#059669", collapsed: true },
        { id: "d4", title: "Giorno 4: Kyoto Imperiale & Templi", color: "#d97706", collapsed: true },
        { id: "d5", title: "Giorno 5: Nara & Osaka Street Food", color: "#7c3aed", collapsed: true }
      ],
      stops: [
        { id: "s1", dayId: "d1", name: "Tempio Senso-ji", category: "Attrazione", icon: "⛩️", color: "#e11d48", time: "09:00", lat: 35.714765, lng: 139.796655, description: "Il tempio buddista più antico di Tokyo, famoso per la grande lanterna rossa Kaminarimon e la via Nakamise.", photo: "", wikiTitle: "Sensō-ji", transportToNext: "foot", transportNote: "Passeggiata su Nakamise-dori" },
        { id: "s2", dayId: "d1", name: "Asakusa Kagetsudo (Melonpan)", category: "Ristorante", icon: "🍈", color: "#e11d48", time: "11:00", lat: 35.7153, lng: 139.7952, description: "Storica pasticceria vicino al Senso-ji celebre per il Melonpan caldo e croccante.", photo: "", wikiTitle: "Asakusa", transportToNext: "metro", transportNote: "Linea Tobu Skytree / Asakusa" },
        { id: "s3", dayId: "d1", name: "Tokyo Skytree", category: "Attrazione", icon: "🗼", color: "#e11d48", time: "14:00", lat: 35.710063, lng: 139.8107, description: "Torre panoramica alta 634 metri con vista spettacolare su tutta Tokyo e sul Monte Fuji nelle giornate limpide.", photo: "", wikiTitle: "Tokyo Skytree", transportToNext: "metro", transportNote: "Metro Ginza / Asakusa Line" },
        { id: "s4", dayId: "d1", name: "Parco di Ueno & Ameyoko", category: "Natura", icon: "🌸", color: "#e11d48", time: "17:00", lat: 35.7141, lng: 139.7741, description: "Parco famoso per i ciliegi in fiore, musei nazionali e il vivace mercato all'aperto di Ameyoko.", photo: "", wikiTitle: "Ueno Park", transportToNext: "foot", transportNote: "" },

        { id: "s5", dayId: "d2", name: "Santuario Meiji Jingu", category: "Attrazione", icon: "⛩️", color: "#2563eb", time: "09:30", lat: 35.676398, lng: 139.699326, description: "Oasi di pace immersa in una foresta secolare nel cuore di Tokyo, dedicata all'Imperatore Meiji.", photo: "", wikiTitle: "Meiji Shrine", transportToNext: "foot", transportNote: "Uscita sud verso Harajuku" },
        { id: "s6", dayId: "d2", name: "Takeshita Street (Harajuku)", category: "Shopping", icon: "🛍️", color: "#2563eb", time: "11:30", lat: 35.6715, lng: 139.7031, description: "Strada iconica della moda giovanile giapponese, crêpe colorate e negozi eccentrici.", photo: "", wikiTitle: "Takeshita Street", transportToNext: "foot", transportNote: "Passeggiata lungo Cat Street" },
        { id: "s7", dayId: "d2", name: "Shibuya Crossing & Hachiko", category: "Attrazione", icon: "🚶", color: "#2563eb", time: "15:00", lat: 35.659495, lng: 139.700553, description: "L'incrocio pedonale più trafficato del mondo e la celebre statua del cane fedele Hachiko.", photo: "", wikiTitle: "Shibuya Crossing", transportToNext: "metro", transportNote: "JR Yamanote Line verso Shinjuku" },
        { id: "s8", dayId: "d2", name: "Omoide Yokocho (Shinjuku)", category: "Ristorante", icon: "🍜", color: "#2563eb", time: "19:30", lat: 35.6929, lng: 139.6995, description: "Suggestivi vicoli di lanterne pieni di minuscoli izakaya per gustare yakitori e ramen.", photo: "", wikiTitle: "Shinjuku", transportToNext: "foot", transportNote: "" },

        { id: "s9", dayId: "d3", name: "Pagoda Chureito", category: "Attrazione", icon: "🗻", color: "#059669", time: "09:30", lat: 35.5012, lng: 138.8014, description: "Uno dei panorami più fotografati del Giappone: la pagoda rossa a cinque piani con il Monte Fuji sullo sfondo.", photo: "", wikiTitle: "Chureito Pagoda", transportToNext: "metro", transportNote: "Treno Fujikyu Line" },
        { id: "s10", dayId: "d3", name: "Lago Kawaguchiko", category: "Natura", icon: "🌊", color: "#059669", time: "12:30", lat: 35.5171, lng: 138.7518, description: "Splendido lago ai piedi del Monte Fuji, perfetto per pranzo vista vulcano e passeggiata sul lungolago.", photo: "", wikiTitle: "Lake Kawaguchi", transportToNext: "bus", transportNote: "" },

        { id: "s11", dayId: "d4", name: "Fushimi Inari-taisha", category: "Attrazione", icon: "⛩️", color: "#d97706", time: "08:00", lat: 34.96714, lng: 135.77267, description: "Santuario shintoista celebre per le migliaia di portali torii vermigli che si snodano lungo il monte Inari.", photo: "", wikiTitle: "Fushimi Inari-taisha", transportToNext: "metro", transportNote: "Linea Keihan" },
        { id: "s12", dayId: "d4", name: "Mercato Nishiki", category: "Ristorante", icon: "🍡", color: "#d97706", time: "12:00", lat: 35.0050, lng: 135.7649, description: "La 'cucina di Kyoto': galleria coperta lunga cinque isolati tra street food, matcha e specialità locali.", photo: "", wikiTitle: "Nishiki Market", transportToNext: "bus", transportNote: "Autobus #207 per Kiyomizu-michi" },
        { id: "s13", dayId: "d4", name: "Kiyomizu-dera & Gion", category: "Attrazione", icon: "🏯", color: "#d97706", time: "15:00", lat: 34.994856, lng: 135.785046, description: "Tempio patrimonio UNESCO con terrazza panoramica in legno e passeggiata serale tra le case da tè di Gion.", photo: "", wikiTitle: "Kiyomizu-dera", transportToNext: "foot", transportNote: "" },

        { id: "s14", dayId: "d5", name: "Parco di Nara & Todai-ji", category: "Natura", icon: "🦌", color: "#7c3aed", time: "09:30", lat: 34.6851, lng: 135.8430, description: "Incontra i cervi sika in libertà e visita il maestoso Grande Buddha di bronzo nel tempio Todai-ji.", photo: "", wikiTitle: "Nara Park", transportToNext: "metro", transportNote: "Treno Kintetsu / JR verso Osaka" },
        { id: "s15", dayId: "d5", name: "Castello di Osaka", category: "Attrazione", icon: "🏯", color: "#7c3aed", time: "14:00", lat: 34.6873, lng: 135.5262, description: "Uno dei castelli più famosi del Giappone, circondato da fossati e giardini di ciliegi e albicocchi.", photo: "", wikiTitle: "Osaka Castle", transportToNext: "metro", transportNote: "Metro fino a Namba / Shinsaibashi" },
        { id: "s16", dayId: "d5", name: "Dotonbori (Osaka)", category: "Ristorante", icon: "🐙", color: "#7c3aed", time: "19:00", lat: 34.6687, lng: 135.5013, description: "Il cuore pulsante dello street food e delle insegne al neon di Osaka: imperdibili takoyaki e okonomiyaki!", photo: "", wikiTitle: "Dōtonbori", transportToNext: "foot", transportNote: "" }
      ]
    };

    let trip = loadInitialTrip();
    let activeMapDayId = (trip.days[0] && trip.days[0].id) || null;
    let activeEngine = "leaflet";
    let map, currentTileGroup, markersLayer, routesLayer, stationsLayer, previewLayer;
    let gmap, gmapTransitLayer, gmapInfoWindow, gmapMarkers = [], gmapPolylines = [], gmapPreviewMarker = null, gmapPendingStyle = null;
    let routeCache = {};
    let railRouteCache = {};
    let osmStationCache = {};
    let showingMobileMap = false;
    let modalCoordsSource = "auto";

    const GMAPS_STYLES = {
      gm_roadmap:   { type: "roadmap",   isDark: false },
      gm_hybrid:    { type: "hybrid",    isDark: true  },
      gm_satellite: { type: "satellite", isDark: true  },
      gm_terrain:   { type: "terrain",   isDark: false }
    };

    const TILE_PROVIDERS = {
      street:   { url: "https://server.arcgisonline.com/ArcGIS/rest/services/World_Street_Map/MapServer/tile/{z}/{y}/{x}", attr: "Tiles © Esri", maxNativeZoom: 18, filter: "", isDark: false },
      gstyle:   { url: "https://server.arcgisonline.com/ArcGIS/rest/services/World_Street_Map/MapServer/tile/{z}/{y}/{x}", attr: "Tiles © Esri", maxNativeZoom: 18, filter: "map-filter-gstyle", isDark: false },
      gsi:      { url: "https://cyberjapandata.gsi.go.jp/xyz/std/{z}/{x}/{y}.png", attr: "Map © GSI Japan (国土地理院)", maxNativeZoom: 18, filter: "", isDark: false },
      light:    { url: "https://server.arcgisonline.com/ArcGIS/rest/services/Canvas/World_Light_Gray_Base/MapServer/tile/{z}/{y}/{x}", overlays: ["https://server.arcgisonline.com/ArcGIS/rest/services/Canvas/World_Light_Gray_Reference/MapServer/tile/{z}/{y}/{x}"], attr: "Tiles © Esri", maxNativeZoom: 16, filter: "", isDark: false },
      darkgray: { url: "https://server.arcgisonline.com/ArcGIS/rest/services/Canvas/World_Dark_Gray_Base/MapServer/tile/{z}/{y}/{x}", overlays: ["https://server.arcgisonline.com/ArcGIS/rest/services/Canvas/World_Dark_Gray_Reference/MapServer/tile/{z}/{y}/{x}"], attr: "Tiles © Esri", maxNativeZoom: 16, filter: "", isDark: true },
      dark:     { url: "https://server.arcgisonline.com/ArcGIS/rest/services/World_Street_Map/MapServer/tile/{z}/{y}/{x}", attr: "Tiles © Esri", maxNativeZoom: 18, filter: "map-filter-dark", isDark: true },
      ukiyoe:   { url: "https://cyberjapandata.gsi.go.jp/xyz/pale/{z}/{x}/{y}.png", attr: "Map © GSI Japan (国土地理院)", maxNativeZoom: 18, filter: "map-filter-ukiyoe", isDark: false },
      sakura:   { url: "https://server.arcgisonline.com/ArcGIS/rest/services/World_Street_Map/MapServer/tile/{z}/{y}/{x}", attr: "Tiles © Esri", maxNativeZoom: 18, filter: "map-filter-sakura", isDark: false },
      hybrid: {
        url: "https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}",
        overlays: [
          "https://server.arcgisonline.com/ArcGIS/rest/services/Reference/World_Transportation/MapServer/tile/{z}/{y}/{x}",
          "https://server.arcgisonline.com/ArcGIS/rest/services/Reference/World_Boundaries_and_Places/MapServer/tile/{z}/{y}/{x}"
        ],
        attr: "Tiles © Esri World Imagery & Transportation", maxNativeZoom: 18, filter: "", isDark: true
      },
      topo:     { url: "https://server.arcgisonline.com/ArcGIS/rest/services/World_Topo_Map/MapServer/tile/{z}/{y}/{x}", attr: "Tiles © Esri World Topo", maxNativeZoom: 18, filter: "", isDark: false }
    };

    function getGoogleMapsKey() {
      try { return localStorage.getItem("tablog_gmaps_key") || ""; } catch (e) { return ""; }
    }

    function isCurrentMapDark() {
      const style = trip.mapStyle || "street";
      if (GMAPS_STYLES[style]) return GMAPS_STYLES[style].isDark;
      return !!(TILE_PROVIDERS[style] && TILE_PROVIDERS[style].isDark);
    }

    function getMapContrastCasingColor() {
      return isCurrentMapDark() ? "#ffffff" : "#000000";
    }

    function getActiveMapCenter() {
      if (activeEngine === "gmaps" && gmap) {
        const c = gmap.getCenter();
        return { lat: c.lat(), lng: c.lng() };
      }
      if (map) {
        const c = map.getCenter();
        return { lat: c.lat, lng: c.lng };
      }
      return { lat: 35.68, lng: 139.76 };
    }

    function closeActivePopups() {
      if (map) map.closePopup();
      if (gmapInfoWindow) gmapInfoWindow.close();
    }

    function buildSvgPinUrl(num, emoji, fillColor, borderColor) {
      const safeNum = String(num).replace(/[<>&]/g, "");
      const safeEm = String(emoji || "📍").replace(/[<>&]/g, "");
      const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="70" height="44" viewBox="0 0 70 44">
        <path d="M27,29 L35,42 L43,29 Z" fill="${borderColor}"/>
        <rect x="3" y="2" width="64" height="30" rx="15" fill="${fillColor}" stroke="${borderColor}" stroke-width="2.5"/>
        <path d="M29.5,30 L35,39 L40.5,30 Z" fill="${fillColor}"/>
        <circle cx="18" cy="17" r="10.5" fill="rgba(0,0,0,0.38)" stroke="rgba(255,255,255,0.45)" stroke-width="1"/>
        <text x="18" y="21" text-anchor="middle" font-family="Arial,sans-serif" font-size="12" font-weight="800" fill="#ffffff">${safeNum}</text>
        <text x="45.5" y="22.5" text-anchor="middle" font-size="16">${safeEm}</text>
      </svg>`;
      return "data:image/svg+xml;charset=UTF-8," + encodeURIComponent(svg);
    }

    function buildSvgStationUrl(ringColor, outerBorder) {
      const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" viewBox="0 0 32 32">
        <circle cx="16" cy="16" r="14" fill="${outerBorder}"/>
        <circle cx="16" cy="16" r="12" fill="#ffffff" stroke="${ringColor}" stroke-width="2.5"/>
        <text x="16" y="21" text-anchor="middle" font-size="14">🚉</text>
      </svg>`;
      return "data:image/svg+xml;charset=UTF-8," + encodeURIComponent(svg);
    }

    function buildSvgTransferUrl(outerBorder) {
      const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="34" height="34" viewBox="0 0 34 34">
        <circle cx="17" cy="17" r="15" fill="${outerBorder}"/>
        <circle cx="17" cy="17" r="13" fill="#f59e0b" stroke="#ffffff" stroke-width="1.5"/>
        <text x="17" y="22" text-anchor="middle" font-size="15">🔄</text>
      </svg>`;
      return "data:image/svg+xml;charset=UTF-8," + encodeURIComponent(svg);
    }

    function buildSvgMidDotUrl(ringColor, outerBorder) {
      const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 16 16">
        <circle cx="8" cy="8" r="7" fill="${outerBorder}"/>
        <circle cx="8" cy="8" r="5" fill="#ffffff" stroke="${ringColor}" stroke-width="2"/>
      </svg>`;
      return "data:image/svg+xml;charset=UTF-8," + encodeURIComponent(svg);
    }

    // Disegna OGNI traccia con BORDO NERO (#000000) o BIANCO (#ffffff) netto e continuo (100% visibile)
    function drawContrastedPolyline(latlngs, opts, tooltipText) {
      const casingColor = getMapContrastCasingColor();
      const innerWeight = opts.weight || 4.5;
      const casingWeight = innerWeight + 5; // 2.5px di bordo netto su entrambi i lati

      if (activeEngine === "gmaps" && gmap) {
        const path = latlngs.map(([lat, lng]) => ({ lat, lng }));
        const casing = new google.maps.Polyline({
          path, map: gmap, strokeColor: casingColor, strokeWeight: casingWeight,
          strokeOpacity: 1, zIndex: 1
        });
        gmapPolylines.push(casing);

        if (opts.dashArray) {
          const dashed = new google.maps.Polyline({
            path, map: gmap, strokeOpacity: 0, zIndex: 2,
            icons: [{
              icon: { path: "M 0,-1 0,1", strokeOpacity: 1, strokeColor: opts.color, strokeWeight: innerWeight, scale: 3.5 },
              offset: "0", repeat: "15px"
            }]
          });
          gmapPolylines.push(dashed);
        } else {
          const solid = new google.maps.Polyline({
            path, map: gmap, strokeColor: opts.color, strokeWeight: innerWeight, strokeOpacity: 1, zIndex: 2
          });
          gmapPolylines.push(solid);
        }
        return;
      }

      // Leaflet: bordo esterno continuo opaco + traccia interna colorata
      L.polyline(latlngs, {
        color: casingColor,
        weight: casingWeight,
        opacity: 1,
        lineCap: "round",
        lineJoin: "round"
      }).addTo(routesLayer);

      const inner = L.polyline(latlngs, {
        color: opts.color,
        weight: innerWeight,
        dashArray: opts.dashArray || null,
        opacity: 1,
        lineCap: opts.dashArray ? "butt" : "round",
        lineJoin: "round"
      }).addTo(routesLayer);
      if (tooltipText) inner.bindTooltip(tooltipText, { sticky: true });
    }

    /* =======================================================
       DECODIFICA POLYLINE6 VALHALLA & ROUTING MULTIMODALE REALE
       ======================================================= */
    function decodePolyline6(str) {
      let index = 0, lat = 0, lon = 0;
      const coords = [];
      const factor = 1e6;
      while (index < str.length) {
        let shift = 0, result = 0, byte;
        do {
          byte = str.charCodeAt(index++) - 63;
          result |= (byte & 0x1f) << shift;
          shift += 5;
        } while (byte >= 0x20);
        lat += (result & 1) ? ~(result >> 1) : (result >> 1);

        shift = 0; result = 0;
        do {
          byte = str.charCodeAt(index++) - 63;
          result |= (byte & 0x1f) << shift;
          shift += 5;
        } while (byte >= 0x20);
        lon += (result & 1) ? ~(result >> 1) : (result >> 1);

        coords.push([lat / factor, lon / factor]);
      }
      return coords;
    }

    async function fetchRealRoadOrWalkRoute(ptA, ptB, modeKey) {
      const distStraight = haversine(ptA, ptB);
      if (distStraight < 30) {
        const speed = (TRANSPORT_MODES[modeKey] || TRANSPORT_MODES.foot).speedKmh;
        return { coords: [[ptA.lat, ptA.lng], [ptB.lat, ptB.lng]], distance: distStraight, duration: Math.max(30, (distStraight / 1000) / speed * 3600) };
      }

      const cacheKey = `val:${modeKey}:${ptA.lat.toFixed(4)},${ptA.lng.toFixed(4)}->${ptB.lat.toFixed(4)},${ptB.lng.toFixed(4)}`;
      if (routeCache[cacheKey]) return routeCache[cacheKey];

      const cfg = TRANSPORT_MODES[modeKey] || TRANSPORT_MODES.foot;
      const costing = cfg.valhalla || "pedestrian";

      // 1. Prova Valhalla (FOSSGIS) - ha profili REALI per pedestrian, bus, auto fino a 150 km!
      if (distStraight <= 145000) {
        try {
          const payload = JSON.stringify({
            locations: [
              { lat: ptA.lat, lon: ptA.lng },
              { lat: ptB.lat, lon: ptB.lng }
            ],
            costing,
            units: "kilometers"
          });
          const controller = new AbortController();
          const tid = setTimeout(() => controller.abort(), 5000);
          const resp = await fetch("https://valhalla1.openstreetmap.de/route?json=" + encodeURIComponent(payload), { signal: controller.signal });
          clearTimeout(tid);
          const data = await resp.json();

          if (data && data.trip && data.trip.legs && data.trip.legs[0] && data.trip.legs[0].shape) {
            const coords = decodePolyline6(data.trip.legs[0].shape);
            const distance = (data.trip.summary.length || 0) * 1000;
            let duration = data.trip.summary.time || ((distance / 1000) / cfg.speedKmh * 3600);
            if (modeKey === "bus") duration *= 1.25; // fermate e semafori bus urbano
            const res = { coords, distance, duration };
            routeCache[cacheKey] = res;
            return res;
          }
        } catch (e) {}
      }

      // 2. Fallback OSRM (solo per geometria stradale; se a piedi ricalcola la durata a 4.5 km/h!)
      try {
        const coordStr = `${ptA.lng},${ptA.lat};${ptB.lng},${ptB.lat}`;
        const controller = new AbortController();
        const tid = setTimeout(() => controller.abort(), 4500);
        const resp = await fetch(`https://router.project-osrm.org/route/v1/driving/${coordStr}?overview=full&geometries=geojson`, { signal: controller.signal });
        clearTimeout(tid);
        const data = await resp.json();
        if (data.code === "Ok" && data.routes && data.routes[0]) {
          const r = data.routes[0];
          const coords = r.geometry.coordinates.map(c => [c[1], c[0]]);
          const distance = r.distance;
          const duration = modeKey === "foot"
            ? (distance / 1000) / 4.5 * 3600
            : (modeKey === "bus" ? r.duration * 1.35 : r.duration);
          const res = { coords, distance, duration };
          routeCache[cacheKey] = res;
          return res;
        }
      } catch (e) {}

      // 3. Fallback geometrico
      const est = estimateLeg(ptA, ptB, modeKey);
      return { coords: [[ptA.lat, ptA.lng], [ptB.lat, ptB.lng]], distance: est.meters, duration: est.mins * 60 };
    }

    /* =======================================================
       ROUTING REALE SU BINARI + RILEVAMENTO SCALI / CAMBI LINEA
       ======================================================= */
    class MinHeap {
      constructor() { this.a = []; }
      push(x) {
        this.a.push(x);
        let i = this.a.length - 1;
        while (i > 0) {
          const p = (i - 1) >> 1;
          if (this.a[p].f <= this.a[i].f) break;
          [this.a[p], this.a[i]] = [this.a[i], this.a[p]];
          i = p;
        }
      }
      pop() {
        const top = this.a[0];
        const last = this.a.pop();
        if (this.a.length > 0) {
          this.a[0] = last;
          let i = 0, n = this.a.length;
          while (true) {
            let l = i * 2 + 1, r = l + 1, s = i;
            if (l < n && this.a[l].f < this.a[s].f) s = l;
            if (r < n && this.a[r].f < this.a[s].f) s = r;
            if (s === i) break;
            [this.a[i], this.a[s]] = [this.a[s], this.a[i]];
            i = s;
          }
        }
        return top;
      }
      get size() { return this.a.length; }
    }

    function normalizeLineKey(name) {
      return String(name || "")
        .toLowerCase()
        .replace(/tokyo metro|toei|jr east|jr west|osaka metro|kyoto subway|keihan|tobu|hankyu|kintetsu|line|railway|subway|sen|線|電鉄|鉄道/g, "")
        .replace(/[^a-z0-9\u3040-\u30ff\u4e00-\u9faf]/g, "")
        .trim();
    }

    function linesDiffer(a, b) {
      const ka = normalizeLineKey(a);
      const kb = normalizeLineKey(b);
      if (!ka || !kb) return false;
      if (ka === kb) return false;
      if (ka.length >= 3 && kb.length >= 3 && (ka.includes(kb) || kb.includes(ka))) return false;
      return true;
    }

    function computeShinkansenCorridorRoute(stFrom, stTo) {
      let i1 = 0, i2 = 0, d1 = Infinity, d2 = Infinity;
      SHINKANSEN_CORRIDOR.forEach((st, idx) => {
        const a = haversine(stFrom, st), b = haversine(stTo, st);
        if (a < d1) { d1 = a; i1 = idx; }
        if (b < d2) { d2 = b; i2 = idx; }
      });
      const step = i1 <= i2 ? 1 : -1;
      const chain = [];
      for (let i = i1; step > 0 ? i <= i2 : i >= i2; i += step) {
        chain.push(SHINKANSEN_CORRIDOR[i]);
      }
      const coords = [[stFrom.lat, stFrom.lng]];
      chain.forEach(st => coords.push([st.lat, st.lng]));
      coords.push([stTo.lat, stTo.lng]);
      const midStations = chain.slice(1, -1);
      let totalM = 0;
      for (let i = 0; i < coords.length - 1; i++) {
        totalM += haversine({ lat: coords[i][0], lng: coords[i][1] }, { lat: coords[i + 1][0], lng: coords[i + 1][1] });
      }
      return { coords, midStations, transfers: [], linesUsed: ["Tokaido-Sanyo Shinkansen"], distance: totalM };
    }

    async function computeRailwayTrackRoute(stFrom, stTo, modeKey) {
      const cacheKey = `${modeKey}:${stFrom.lat.toFixed(4)},${stFrom.lng.toFixed(4)}->${stTo.lat.toFixed(4)},${stTo.lng.toFixed(4)}`;
      if (railRouteCache[cacheKey]) return railRouteCache[cacheKey];

      const directDist = haversine(stFrom, stTo);

      if (modeKey === "shinkansen" || directDist > 65000) {
        const res = computeShinkansenCorridorRoute(stFrom, stTo);
        railRouteCache[cacheKey] = res;
        return res;
      }

      const spanLat = Math.abs(stFrom.lat - stTo.lat);
      const spanLng = Math.abs(stFrom.lng - stTo.lng);
      const padLat = Math.max(0.025, spanLat * 0.35);
      const padLng = Math.max(0.030, spanLng * 0.35);
      const minLat = Math.min(stFrom.lat, stTo.lat) - padLat;
      const maxLat = Math.max(stFrom.lat, stTo.lat) + padLat;
      const minLng = Math.min(stFrom.lng, stTo.lng) - padLng;
      const maxLng = Math.max(stFrom.lng, stTo.lng) + padLng;

      try {
        // Esclude i binari Shinkansen (highspeed=yes) quando si viaggia in Metro/Treno locale!
        const railFilter = directDist > 22000
          ? `way["railway"~"rail|subway"]["highspeed"!="yes"]["service"!~"yard|siding|spur"]`
          : `way["railway"~"rail|subway|light_rail|monorail"]["highspeed"!="yes"]["service"!~"yard|siding|spur"]`;
        const query = `[out:json][timeout:10];(${railFilter}(${minLat},${minLng},${maxLat},${maxLng});node["railway"="station"](${minLat},${minLng},${maxLat},${maxLng}););out body;>;out skel qt;`;

        const controller = new AbortController();
        const tid = setTimeout(() => controller.abort(), 7500);
        const resp = await fetch("https://overpass-api.de/api/interpreter?data=" + encodeURIComponent(query), { signal: controller.signal });
        clearTimeout(tid);
        const data = await resp.json();

        const nodeMap = new Map();
        const stations = [];
        const ways = [];

        (data.elements || []).forEach(el => {
          if (el.type === "node") {
            const pt = { id: el.id, lat: el.lat, lng: el.lon };
            nodeMap.set(el.id, pt);
            if (el.tags && el.tags.railway === "station") {
              const en = el.tags["name:en"] || el.tags["int_name"] || "";
              const ja = el.tags.name || "";
              const label = en && ja && en !== ja ? `${en} (${ja})` : (en || ja || "");
              if (label) stations.push({ id: "st_" + el.id, name: label, lat: el.lat, lng: el.lon });
            }
          } else if (el.type === "way" && el.nodes && el.nodes.length >= 2) {
            const t = el.tags || {};
            const lineLabel = t["name:en"] || t["int_name"] || t.name || t.operator || "";
            ways.push({ nodes: el.nodes, line: lineLabel });
          }
        });

        const adj = new Map();
        const grid = new Map();
        const gKey = (lat, lng) => `${Math.floor(lat * 200)},${Math.floor(lng * 200)}`;
        const addEdge = (u, v, w, line = "", isHub = false) => {
          if (!adj.has(u)) adj.set(u, []);
          adj.get(u).push({ to: v, w, line, isHub });
        };

        ways.forEach(wObj => {
          const nds = wObj.nodes;
          for (let i = 0; i < nds.length; i++) {
            const a = nodeMap.get(nds[i]);
            if (!a) continue;
            const k = gKey(a.lat, a.lng);
            if (!grid.has(k)) grid.set(k, new Set());
            grid.get(k).add(a.id);

            if (i < nds.length - 1) {
              const b = nodeMap.get(nds[i + 1]);
              if (b) {
                const d = haversine(a, b);
                addEdge(a.id, b.id, d, wObj.line, false);
                addEdge(b.id, a.id, d, wObj.line, false);
              }
            }
          }
        });

        const findNearbyGraphNodes = (pt, radiusM) => {
          const cx = Math.floor(pt.lat * 200), cy = Math.floor(pt.lng * 200);
          const found = [];
          for (let dx = -1; dx <= 1; dx++) {
            for (let dy = -1; dy <= 1; dy++) {
              const cell = grid.get(`${cx + dx},${cy + dy}`);
              if (!cell) continue;
              cell.forEach(nid => {
                const n = nodeMap.get(nid);
                if (!n) return;
                const d = haversine(pt, n);
                if (d <= radiusM) found.push({ id: nid, d });
              });
            }
          }
          return found.sort((a, b) => a.d - b.d);
        };

        stations.forEach(st => {
          nodeMap.set(st.id, { id: st.id, lat: st.lat, lng: st.lng, stationName: st.name });
          const near = findNearbyGraphNodes(st, 220).slice(0, 8);
          near.forEach(n => {
            addEdge(st.id, n.id, n.d + 280, "", true);
            addEdge(n.id, st.id, n.d + 280, "", true);
          });
        });

        let startCands = findNearbyGraphNodes(stFrom, 250).slice(0, 4);
        if (startCands.length === 0) startCands = findNearbyGraphNodes(stFrom, 550).slice(0, 4);

        let goalCands = findNearbyGraphNodes(stTo, 250).slice(0, 4);
        if (goalCands.length === 0) goalCands = findNearbyGraphNodes(stTo, 550).slice(0, 4);

