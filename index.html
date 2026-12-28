```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>가디언 프론티어 보석 계산기</title>

  <!-- PWA / 모바일 웹앱 메타 태그 -->
  <meta name="theme-color" content="#000000" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="프론티어 보석 계산기" />
  <meta name="mobile-web-app-capable" content="yes" />
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='16' fill='%23000000'/%3E%3Crect x='4' y='4' width='56' height='56' rx='13' fill='%230d0d10' stroke='%23f5b841' stroke-width='2.5'/%3E%3Ctext x='32' y='41' text-anchor='middle' font-family='sans-serif' font-size='26' font-weight='800' fill='%23f5b841'%3EGF%3C/text%3E%3C/svg%3E" />
  <link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 180 180'%3E%3Crect width='180' height='180' rx='36' fill='%23000000'/%3E%3Crect x='12' y='12' width='156' height='156' rx='28' fill='%230d0d10' stroke='%23f5b841' stroke-width='6'/%3E%3Ctext x='90' y='112' text-anchor='middle' font-family='sans-serif' font-size='68' font-weight='800' fill='%23f5b841'%3EGF%3C/text%3E%3C/svg%3E" />

  <style>
    /* ============================================================
       1. OLED 리얼 블랙 디자인 토큰 및 기본 리셋
       ============================================================ */
    :root {
      --bg: #000000;
      --card: #0d0d10;
      --sub: #141418;
      --hover: #1c1c22;
      --border: #1f1f24;
      --border-strong: #2e2e36;
      --text: #f4f4f7;
      --muted: #8b8b99;
      --gold: #f5b841;
      --gold-soft: rgba(245, 184, 65, 0.13);
      --gold-border: rgba(245, 184, 65, 0.4);
      --cyan: #38bdf8;
      --cyan-soft: rgba(56, 189, 248, 0.13);
      --cyan-border: rgba(56, 189, 248, 0.38);
      --emerald: #34d399;
      --emerald-soft: rgba(52, 211, 153, 0.13);
      --emerald-border: rgba(52, 211, 153, 0.38);
      --rose: #fb7185;
      --rose-soft: rgba(251, 113, 133, 0.13);
      --rose-border: rgba(251, 113, 133, 0.38);
      --radius-lg: 16px;
      --radius-md: 12px;
      --radius-sm: 8px;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      background-color: var(--bg);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, "Pretendard", "Apple SD Gothic Neo", "Malgun Gothic", "Segoe UI", Roboto, sans-serif;
      line-height: 1.45;
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
    }

    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }

    button, input, select {
      font-family: inherit;
      color: inherit;
    }

    button {
      cursor: pointer;
      border: none;
      background: none;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    input[type="number"]::-webkit-inner-spin-button,
    input[type="number"]::-webkit-outer-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }
    input[type="number"] {
      -moz-appearance: textfield;
    }

    /* 슬라이더 */
    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 6px;
      background: #1f1f26;
      border-radius: 999px;
      outline: none;
    }
    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 20px;
      height: 20px;
      border-radius: 50%;
      background: var(--gold);
      border: 2px solid #000000;
      cursor: pointer;
    }
    input[type="range"]::-moz-range-thumb {
      width: 20px;
      height: 20px;
      border-radius: 50%;
      background: var(--gold);
      border: 2px solid #000000;
      cursor: pointer;
    }

    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #000000; }
    ::-webkit-scrollbar-thumb { background: #26262e; border-radius: 999px; }

    /* ============================================================
       2. 컨테이너, 헤더 및 모바일 상단 고정 미니 요약 바
       ============================================================ */
    .container {
      width: 100%;
      max-width: 1240px;
      margin: 0 auto;
      padding: 0 14px;
    }

    .header {
      background: rgba(0, 0, 0, 0.94);
      border-bottom: 1px solid var(--border);
      padding-top: env(safe-area-inset-top, 0px);
    }

    .header-inner {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 14px 0;
    }

    .brand-title-row {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .brand-title {
      margin: 0;
      font-size: 18px;
      font-weight: 800;
      letter-spacing: -0.02em;
      color: #ffffff;
    }

    .badge-part2 {
      font-size: 11px;
      font-weight: 700;
      padding: 2px 8px;
      border-radius: 999px;
      background: var(--gold-soft);
      border: 1px solid var(--gold-border);
      color: var(--gold);
    }

    .brand-sub {
      margin: 2px 0 0;
      font-size: 12px;
      color: var(--muted);
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    /* 모바일 상단 고정 미니 요약 바 */
    .mobile-sticky-bar {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(8, 8, 10, 0.94);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border-strong);
      display: block;
    }

    .mobile-sticky-inner {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 6px;
      padding: 9px 14px;
      text-align: center;
    }

    .sticky-item {
      display: flex;
      flex-direction: column;
      gap: 1px;
      min-width: 0;
    }

    .sticky-label {
      font-size: 10px;
      font-weight: 600;
      color: var(--muted);
    }

    .sticky-val {
      font-size: 13px;
      font-weight: 800;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    /* 공통 버튼 */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 5px;
      padding: 9px 13px;
      min-height: 36px;
      border-radius: 10px;
      font-size: 12px;
      font-weight: 700;
      border: 1px solid var(--border-strong);
      background: var(--sub);
      color: var(--text);
      transition: background 0.14s ease, border-color 0.14s ease, transform 0.1s ease;
      white-space: nowrap;
    }
    .btn:hover { background: var(--hover); }
    .btn:active { transform: scale(0.97); }
    .btn:disabled { opacity: 0.4; cursor: not-allowed; }

    .btn-gold {
      background: var(--gold-soft);
      border-color: var(--gold-border);
      color: var(--gold);
    }
    .btn-gold:hover { background: rgba(245, 184, 65, 0.22); color: #ffffff; }

    .btn-cyan {
      background: var(--cyan-soft);
      border-color: var(--cyan-border);
      color: var(--cyan);
    }
    .btn-cyan:hover { background: rgba(56, 189, 248, 0.22); color: #ffffff; }

    .btn-emerald {
      background: var(--emerald-soft);
      border-color: var(--emerald-border);
      color: var(--emerald);
    }
    .btn-emerald:hover { background: rgba(52, 211, 153, 0.22); color: #ffffff; }

    .btn-rose {
      background: var(--rose-soft);
      border-color: var(--rose-border);
      color: var(--rose);
    }
    .btn-rose:hover { background: rgba(251, 113, 133, 0.22); color: #ffffff; }

    .main {
      padding: 16px 0 calc(40px + env(safe-area-inset-bottom, 0px));
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    /* 카드 공통 */
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius-lg);
      padding: 16px;
    }

    .card-header {
      display: flex;
      flex-wrap: wrap;
      align-items: flex-start;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 12px;
    }

    .card-title {
      margin: 0;
      font-size: 15px;
      font-weight: 800;
      color: #ffffff;
      letter-spacing: -0.01em;
    }

    .card-desc {
      margin: 3px 0 0;
      font-size: 12px;
      color: var(--muted);
    }

    /* ============================================================
       3. 로아 등급별 컬러 텍스트 배지 (아이콘 없음)
       ============================================================ */
    .gem-pills-wrap {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }

    .gem-pill {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 4px 9px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 700;
      line-height: 1.2;
      white-space: nowrap;
    }

    .gem-pill-cnt {
      font-weight: 800;
      opacity: 0.95;
    }

    /* 1~2광휘: 고급(초록) */
    .tier-uncommon {
      background: rgba(34, 197, 94, 0.14);
      border: 1px solid rgba(74, 222, 128, 0.42);
      color: #86efac;
    }
    /* 3~4광휘: 희귀(파랑) */
    .tier-rare {
      background: rgba(56, 189, 248, 0.14);
      border: 1px solid rgba(56, 189, 248, 0.42);
      color: #7dd3fc;
    }
    /* 5~6광휘: 영웅(보라) */
    .tier-epic {
      background: rgba(192, 132, 252, 0.15);
      border: 1px solid rgba(192, 132, 252, 0.45);
      color: #d8b4fe;
    }
    /* 7~8광휘: 전설(주황) */
    .tier-legendary {
      background: rgba(251, 146, 60, 0.16);
      border: 1px solid rgba(251, 146, 60, 0.48);
      color: #fdba74;
    }
    /* 9~10광휘: 유물(주홍/코랄) */
    .tier-relic {
      background: rgba(249, 115, 22, 0.16);
      border: 1px solid rgba(251, 113, 133, 0.55);
      color: #ff8b7b;
    }
    /* 11~12성휘: 시안-골드 그라데이션 테두리 */
    .tier-seonghwi {
      background:
        linear-gradient(#121318, #121318) padding-box,
        linear-gradient(135deg, #38bdf8 0%, #f5b841 100%) border-box;
      border: 1.5px solid transparent;
      color: #fde68a;
    }

    /* ============================================================
       4. 3대 요약 카드
       ============================================================ */
    .kpi-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 12px;
    }

    .kpi-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius-lg);
      padding: 16px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 12px;
    }

    .kpi-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .kpi-label {
      font-size: 12px;
      font-weight: 700;
      color: var(--muted);
    }

    .kpi-tag {
      font-size: 11px;
      font-weight: 700;
      padding: 2px 8px;
      border-radius: 6px;
      background: var(--sub);
      border: 1px solid var(--border);
      color: var(--muted);
    }

    .kpi-value-row {
      display: flex;
      align-items: baseline;
      gap: 6px;
      margin-top: 6px;
    }

    .kpi-value {
      font-size: 28px;
      font-weight: 800;
      line-height: 1.1;
      letter-spacing: -0.02em;
    }

    .kpi-unit {
      font-size: 13px;
      font-weight: 600;
      color: var(--muted);
    }

    .chip-list {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }

    .stage-chip {
      font-size: 11px;
      font-weight: 700;
      padding: 3px 8px;
      border-radius: 6px;
      background: var(--sub);
      border: 1px solid var(--border-strong);
      color: var(--text);
    }
    .stage-chip strong { color: var(--gold); }

    .kpi-divider {
      border-top: 1px solid var(--border);
      padding-top: 10px;
    }

    .gold-stepper {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      background: var(--sub);
      border: 1px solid var(--border-strong);
      border-radius: 10px;
      padding: 3px;
    }

    .gold-step-btn {
      width: 32px;
      height: 28px;
      border-radius: 7px;
      background: #000000;
      color: var(--text);
      font-size: 11px;
      font-weight: 800;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }
    .gold-step-btn:hover { background: var(--hover); color: var(--gold); }

    .gold-input-wrap {
      position: relative;
      display: inline-flex;
      align-items: center;
    }

    .gold-input {
      width: 58px;
      height: 28px;
      background: transparent;
      border: none;
      outline: none;
      text-align: right;
      padding-right: 14px;
      font-size: 13px;
      font-weight: 800;
      color: var(--gold);
    }

    .gold-unit-suffix {
      position: absolute;
      right: 2px;
      font-size: 10px;
      font-weight: 700;
      color: rgba(245, 184, 65, 0.75);
      pointer-events: none;
    }

    .kpi-sub-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }

    .kpi-sub-label {
      font-size: 11px;
      color: var(--muted);
    }

    .kpi-sub-val {
      font-size: 13px;
      font-weight: 800;
      margin-top: 2px;
    }

    /* ============================================================
       5. 메인 레이아웃 (모바일 1단 -> PC 960px 이상 2단)
       ============================================================ */
    .main-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 16px;
      align-items: start;
    }

    .right-col {
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    /* 좌측 입력 패널 */
    .preset-row {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 10px;
    }

    .toolbar-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 12px;
    }

    .toggle-label {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 7px 11px;
      min-height: 36px;
      border-radius: 10px;
      background: var(--sub);
      border: 1px solid var(--border-strong);
      font-size: 12px;
      font-weight: 700;
      color: var(--muted);
      cursor: pointer;
      user-select: none;
    }
    .toggle-label:hover { background: var(--hover); color: var(--text); }
    .toggle-label input { accent-color: var(--gold); width: 15px; height: 15px; margin: 0; }

    .stage-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .stage-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding: 10px 12px;
      border-radius: var(--radius-md);
      background: var(--sub);
      border: 1px solid var(--border);
      transition: border-color 0.14s ease, background 0.14s ease;
    }
    .stage-row.active {
      border-color: var(--gold-border);
      background: #171510;
    }

    .stage-info {
      display: flex;
      flex-direction: column;
      gap: 3px;
      min-width: 0;
      flex: 1;
    }

    .stage-title-line {
      display: flex;
      align-items: center;
      gap: 5px;
      flex-wrap: wrap;
    }

    .stage-name {
      font-size: 14px;
      font-weight: 800;
      color: #ffffff;
    }

    .badge-eff {
      font-size: 10px;
      font-weight: 800;
      padding: 1px 6px;
      border-radius: 6px;
    }
    .badge-eff-green {
      background: var(--emerald-soft);
      border: 1px solid var(--emerald-border);
      color: var(--emerald);
    }
    .badge-eff-fire {
      background: rgba(245, 158, 11, 0.18);
      border: 1px solid rgba(251, 146, 60, 0.55);
      color: #fbbf24;
    }

    .stage-reward-line {
      display: flex;
      align-items: center;
      gap: 5px;
      font-size: 12px;
      color: var(--muted);
      flex-wrap: wrap;
    }

    .reward-val {
      font-weight: 700;
      color: var(--cyan);
    }

    .reward-input {
      width: 56px;
      padding: 3px 6px;
      border-radius: 6px;
      background: #000000;
      border: 1px solid var(--gold-border);
      color: var(--cyan);
      font-size: 12px;
      font-weight: 800;
      text-align: right;
      outline: none;
    }

    .delta-tag {
      font-size: 11px;
      font-weight: 700;
      color: #6b7280;
    }
    .delta-tag.highlight { color: var(--emerald); }
    .delta-tag.fire { color: #fbbf24; }

    .stage-controls {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-shrink: 0;
    }

    /* 모바일 터치 친화 스테퍼 (38px x 38px) */
    .char-stepper {
      display: inline-flex;
      align-items: center;
      background: #000000;
      border: 1px solid var(--border-strong);
      border-radius: 10px;
      padding: 2px;
    }

    .char-step-btn {
      width: 38px;
      height: 38px;
      border-radius: 8px;
      font-size: 18px;
      font-weight: 800;
      color: var(--text);
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }
    .char-step-btn:hover { background: var(--hover); color: var(--gold); }
    .char-step-btn:active { transform: scale(0.93); background: var(--hover); }

    .char-input {
      width: 40px;
      height: 38px;
      border: none;
      background: transparent;
      text-align: center;
      font-size: 15px;
      font-weight: 800;
      color: #ffffff;
      outline: none;
    }

    .stage-subtotal {
      min-width: 56px;
      text-align: right;
      font-size: 12px;
      font-weight: 700;
      color: var(--muted);
    }
    .stage-row.active .stage-subtotal { color: var(--gold); }

    .expand-btn {
      width: 100%;
      margin-top: 10px;
      min-height: 40px;
      border-radius: 10px;
      background: var(--sub);
      border: 1px solid var(--border-strong);
      color: var(--muted);
      font-size: 12px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .expand-btn:hover { background: var(--hover); color: #ffffff; }

    /* ============================================================
       6. 우측/하단 4개 분석 모듈
       ============================================================ */
    .table-wrap {
      width: 100%;
      overflow-x: auto;
      -webkit-overflow-scrolling: touch;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
    }

    th {
      text-align: right;
      font-size: 11px;
      font-weight: 700;
      color: var(--muted);
      padding: 0 6px 10px;
      border-bottom: 1px solid var(--border);
      white-space: nowrap;
    }
    th:first-child { text-align: left; padding-left: 0; }
    th:last-child { padding-right: 0; }

    td {
      text-align: right;
      padding: 10px 6px;
      border-bottom: 1px solid rgba(31, 31, 36, 0.8);
      white-space: nowrap;
    }
    td:first-child { text-align: left; padding-left: 0; }
    td:last-child { padding-right: 0; }
    tr:last-child td { border-bottom: none; }

    .sub-box {
      background: var(--sub);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 14px;
    }

    .week-presets {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 12px;
    }

    .week-btn.active {
      background: var(--gold-soft);
      border-color: var(--gold-border);
      color: var(--gold);
    }

    .acc-header-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      padding-bottom: 12px;
      border-bottom: 1px solid var(--border);
      margin-bottom: 12px;
    }

    .sim-controls-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 10px;
    }

    .field-label {
      display: block;
      font-size: 11px;
      font-weight: 700;
      color: var(--muted);
      margin-bottom: 6px;
    }

    .select-input, .num-input {
      width: 100%;
      min-height: 38px;
      padding: 8px 10px;
      border-radius: 10px;
      background: #000000;
      border: 1px solid var(--border-strong);
      color: #ffffff;
      font-size: 13px;
      font-weight: 700;
      outline: none;
    }
    .select-input:focus, .num-input:focus { border-color: var(--gold); }

    .sim-kpi-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 8px;
      margin-top: 12px;
    }

    .sim-kpi-box {
      background: var(--sub);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 10px 12px;
    }

    .sim-warning {
      margin-top: 10px;
      padding: 8px 12px;
      border-radius: 10px;
      background: var(--rose-soft);
      border: 1px solid var(--rose-border);
      color: var(--rose);
      font-size: 12px;
      font-weight: 700;
    }

    .price-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 8px;
    }

    .price-card {
      background: var(--sub);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 12px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .price-req {
      font-size: 11px;
      color: var(--muted);
    }

    .price-gold {
      font-size: 14px;
      font-weight: 800;
      color: var(--gold);
    }

    /* 토스트 */
    .toast {
      position: fixed;
      left: 50%;
      bottom: calc(20px + env(safe-area-inset-bottom, 0px));
      transform: translate(-50%, 14px);
      z-index: 80;
      padding: 10px 16px;
      border-radius: 12px;
      background: #141418;
      border: 1px solid var(--gold-border);
      color: var(--gold);
      font-size: 12px;
      font-weight: 700;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.85);
      opacity: 0;
      pointer-events: none;
      white-space: nowrap;
      transition: opacity 0.2s ease, transform 0.2s ease;
    }
    .toast.show {
      opacity: 1;
      transform: translate(-50%, 0);
    }

    .empty-msg { font-size: 12px; color: var(--muted); }
    .text-gold { color: var(--gold); }
    .text-cyan { color: var(--cyan); }
    .text-emerald { color: var(--emerald); }
    .text-muted { color: var(--muted); }
    .hidden { display: none !important; }

    /* ============================================================
       7. 태블릿 / PC 반응형 (960px 이상 2단 한눈에 보기)
       ============================================================ */
    @media (min-width: 640px) {
      .sim-controls-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
      .sim-kpi-grid { grid-template-columns: repeat(4, minmax(0, 1fr)); }
      .price-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
    }

    @media (min-width: 960px) {
      .mobile-sticky-bar { display: none; }
      .kpi-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 14px; }
      .main-grid { grid-template-columns: minmax(0, 5fr) minmax(0, 7fr); gap: 18px; }
      .container { padding: 0 20px; }
    }
  </style>
</head>
<body>

  <!-- 1. 상단 헤더 -->
  <header class="header">
    <div class="container header-inner">
      <div>
        <div class="brand-title-row">
          <h1 class="brand-title">가디언 프론티어 보석 계산기</h1>
          <span class="badge-part2">로스트아크 2부</span>
        </div>
        <p class="brand-sub">광휘(1~10) · 성휘(11~12) 주간 수급 및 목표 소요 기간 계산</p>
      </div>
      <div class="header-actions">
        <button id="btnCopySummary" type="button" class="btn btn-gold">결과 복사</button>
        <button id="btnCopyLink" type="button" class="btn btn-cyan">링크 복사</button>
      </div>
    </div>
  </header>

  <!-- 모바일 전용 상단 고정 미니 요약 바 -->
  <div class="mobile-sticky-bar" aria-label="실시간 요약">
    <div class="mobile-sticky-inner">
      <div class="sticky-item">
        <span class="sticky-label">총 캐릭터</span>
        <span id="stickyChars" class="sticky-val tabular-nums">0캐릭</span>
      </div>
      <div class="sticky-item">
        <span class="sticky-label">주간 1레벨</span>
        <span id="stickyGems" class="sticky-val tabular-nums text-cyan">0개</span>
      </div>
      <div class="sticky-item">
        <span class="sticky-label">주간 예상 골드</span>
        <span id="stickyGold" class="sticky-val tabular-nums text-gold">0 G</span>
      </div>
    </div>
  </div>

  <main class="container main">

    <!-- 2. 3대 요약 카드 -->
    <section class="kpi-grid">
      <!-- 카드 1: 총 캐릭터 수 -->
      <div class="kpi-card">
        <div>
          <div class="kpi-top">
            <span class="kpi-label">총 캐릭터 수</span>
            <span class="kpi-tag">입력된 단계</span>
          </div>
          <div class="kpi-value-row">
            <span id="kpiTotalChars" class="kpi-value tabular-nums">0</span>
            <span class="kpi-unit">캐릭</span>
          </div>
        </div>
        <div id="kpiActiveChips" class="chip-list"></div>
      </div>

      <!-- 카드 2: 주간 총 수급량 + 자동 합성 텍스트 배지 -->
      <div class="kpi-card">
        <div>
          <div class="kpi-top">
            <span class="kpi-label">주간 총 수급량</span>
            <span class="kpi-tag text-cyan">1레벨 광휘 기준</span>
          </div>
          <div class="kpi-value-row">
            <span id="kpiWeeklyGems" class="kpi-value tabular-nums text-cyan">0</span>
            <span class="kpi-unit">개 / 주</span>
          </div>
        </div>
        <div class="kpi-divider">
          <div class="kpi-sub-label" style="margin-bottom:7px;">주간 자동 합성 결과</div>
          <div id="kpiWeeklyPills" class="gem-pills-wrap"></div>
        </div>
      </div>

      <!-- 카드 3: 주간 예상 골드 수익 + 시세 조절기 -->
      <div class="kpi-card">
        <div>
          <div class="kpi-top">
            <span class="kpi-label">주간 예상 골드 수익</span>
            <div class="gold-stepper">
              <button type="button" class="gold-step-btn" data-gold-delta="-5">-5</button>
              <div class="gold-input-wrap">
                <input id="lv1GoldInput" type="number" min="0" step="1" value="110" aria-label="1레벨 보석 시세" class="gold-input tabular-nums" />
                <span class="gold-unit-suffix">G</span>
              </div>
              <button type="button" class="gold-step-btn" data-gold-delta="5">+5</button>
            </div>
          </div>
          <div class="kpi-value-row">
            <span id="kpiWeeklyGold" class="kpi-value tabular-nums text-gold">0</span>
            <span class="kpi-unit">G / 주</span>
          </div>
        </div>
        <div class="kpi-divider kpi-sub-grid">
          <div>
            <div class="kpi-sub-label">월간 (4주)</div>
            <div id="kpiMonthlyGold" class="kpi-sub-val tabular-nums">0 G</div>
          </div>
          <div style="text-align:right;">
            <div class="kpi-sub-label">연간 (52주)</div>
            <div id="kpiYearlyGold" class="kpi-sub-val tabular-nums text-emerald">0 G</div>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. 메인 2단 그리드 -->
    <div class="main-grid">

      <!-- 좌측: 캐릭터 수 입력 패널 -->
      <section class="card">
        <div class="card-header">
          <div>
            <h2 class="card-title">단계별 캐릭터 수 입력</h2>
            <p class="card-desc">[-] / [+] 버튼이나 숫자를 눌러 바로 계산하세요.</p>
          </div>
          <span id="inputCharsBadge" class="kpi-tag text-gold tabular-nums">총 0캐릭</span>
        </div>

        <!-- 퀵 프리셋 -->
        <div class="preset-row">
          <button id="btnPresetZero" type="button" class="btn btn-rose">초기화(0)</button>
          <button id="btnPreset6" type="button" class="btn">6캐릭 예시</button>
          <button id="btnPreset18" type="button" class="btn btn-gold">18캐릭 예시</button>
        </div>

        <!-- 정렬 & 보상 수정 토글 -->
        <div class="toolbar-row">
          <button id="btnToggleSort" type="button" class="btn">
            <span id="sortLabel">정렬: 15→5단계</span>
          </button>
          <label class="toggle-label">
            <input id="chkEditRewards" type="checkbox" />
            <span>보상 수정</span>
          </label>
        </div>

        <!-- 단계별 행 목록 -->
        <div id="stageListContainer" class="stage-list"></div>

        <!-- 1~4단계 접기/펼치기 -->
        <button id="btnToggleLowStages" type="button" class="expand-btn">
          <span id="toggleLowStagesText">1~4단계 펼치기 ▼</span>
        </button>
      </section>

      <!-- 우측/하단: 4개 핵심 계산 모듈 -->
      <div class="right-col">

        <!-- ① 목표 보석별 소요 기간표 -->
        <section class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">목표 보석별 소요 기간</h2>
              <p class="card-desc">광휘(3→1) · 11성휘(10광휘×3) · 12성휘(11성휘×2) 기준</p>
            </div>
          </div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th>목표 보석</th>
                  <th>이론 주차</th>
                  <th>실전 완성</th>
                  <th>잉여 1레벨</th>
                  <th>골드 가치</th>
                </tr>
              </thead>
              <tbody id="targetGemTableBody"></tbody>
            </table>
          </div>
        </section>

        <!-- ② 기간별 누적 시뮬레이터 -->
        <section class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">기간별 누적 시뮬레이터</h2>
              <p class="card-desc">1~52주 누적 1레벨 보석과 자동 합성 결과를 확인합니다.</p>
            </div>
            <div style="display:flex;align-items:center;gap:6px;">
              <input id="customWeeksInput" type="number" min="1" max="52" value="12" class="num-input tabular-nums" style="width:60px;text-align:center;color:var(--gold);" />
              <span class="text-muted" style="font-size:12px;font-weight:700;">주</span>
            </div>
          </div>

          <div class="week-presets">
            <button type="button" class="btn week-btn" data-weeks="4">4주</button>
            <button type="button" class="btn week-btn" data-weeks="8">8주</button>
            <button type="button" class="btn week-btn" data-weeks="12">12주</button>
            <button type="button" class="btn week-btn" data-weeks="26">26주</button>
            <button type="button" class="btn week-btn" data-weeks="52">52주</button>
          </div>

          <div style="margin-bottom:14px;">
            <input id="customWeeksSlider" type="range" min="1" max="52" value="12" />
          </div>

          <div class="sub-box">
            <div class="acc-header-grid">
              <div>
                <div class="kpi-sub-label"><strong id="accWeeksLabel" style="color:#fff;">12주</strong> 누적 1레벨</div>
                <div id="accTotalGems" class="tabular-nums text-cyan" style="font-size:20px;font-weight:800;margin-top:3px;">0개</div>
              </div>
              <div style="text-align:right;">
                <div class="kpi-sub-label">누적 예상 골드</div>
                <div id="accTotalGold" class="tabular-nums text-gold" style="font-size:20px;font-weight:800;margin-top:3px;">0 G</div>
              </div>
            </div>
            <div class="kpi-sub-label" style="margin-bottom:8px;">누적 자동 합성 결과</div>
            <div id="accPillsWrap" class="gem-pills-wrap"></div>
          </div>
        </section>

        <!-- ③ 단계 승급 시뮬레이터 -->
        <section class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">단계 승급 시뮬레이터</h2>
              <p class="card-desc">승급 시 주간 추가 보석·골드 및 9광휘~11성휘 단축 주차를 비교합니다.</p>
            </div>
            <button id="btnApplyUpgrade" type="button" class="btn btn-emerald">현재 세팅에 바로 적용</button>
          </div>

          <div class="preset-row">
            <button type="button" class="btn sim-preset-btn" data-from="5" data-to="6">5→6단</button>
            <button type="button" class="btn sim-preset-btn" data-from="5" data-to="7">5→7단</button>
            <button type="button" class="btn sim-preset-btn" data-from="7" data-to="9">7→9단</button>
            <button type="button" class="btn sim-preset-btn" data-from="9" data-to="11">9→11단</button>
            <button type="button" class="btn sim-preset-btn" data-from="11" data-to="15">11→15단</button>
          </div>

          <div class="sub-box sim-controls-grid">
            <div>
              <label for="simFromStage" class="field-label">출발 단계</label>
              <select id="simFromStage" class="select-input"></select>
            </div>
            <div>
              <label for="simToStage" class="field-label">도착 단계</label>
              <select id="simToStage" class="select-input"></select>
            </div>
            <div>
              <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:6px;">
                <label for="simCharInput" class="field-label" style="margin:0;">승급 캐릭 수</label>
                <span id="simCountLabel" class="tabular-nums text-gold" style="font-size:11px;font-weight:800;">0 / 0</span>
              </div>
              <div style="display:flex;align-items:center;gap:8px;">
                <input id="simCharSlider" type="range" min="0" max="0" value="0" />
                <input id="simCharInput" type="number" min="0" max="36" value="0" class="num-input tabular-nums" style="width:52px;text-align:center;" />
              </div>
            </div>
          </div>

          <div id="simWarningBox" class="sim-warning hidden"></div>

          <div class="sim-kpi-grid">
            <div class="sim-kpi-box">
              <div class="kpi-sub-label">변경 전 → 후</div>
              <div id="simBeforeAfter" class="kpi-sub-val tabular-nums">0 → 0개</div>
            </div>
            <div class="sim-kpi-box" style="border-color:var(--emerald-border);">
              <div class="kpi-sub-label text-emerald">주간 추가 보석</div>
              <div id="simDiffGems" class="kpi-sub-val tabular-nums text-emerald">+0개</div>
            </div>
            <div class="sim-kpi-box" style="border-color:var(--gold-border);">
              <div class="kpi-sub-label text-gold">주간 추가 골드</div>
              <div id="simDiffWeeklyGold" class="kpi-sub-val tabular-nums text-gold">+0 G</div>
            </div>
            <div class="sim-kpi-box">
              <div class="kpi-sub-label">연간 추가 골드</div>
              <div id="simDiffYearlyGold" class="kpi-sub-val tabular-nums">+0 G</div>
            </div>
          </div>

          <div class="table-wrap" style="margin-top:12px;">
            <table>
              <thead>
                <tr>
                  <th>목표 보석</th>
                  <th>기존 완성</th>
                  <th>승급 후</th>
                  <th>단축 주차</th>
                </tr>
              </thead>
              <tbody id="simCompareTableBody"></tbody>
            </table>
          </div>
        </section>

        <!-- ④ 레벨별 이론 시세표 -->
        <section class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">레벨별 이론 시세표 (7광휘~12성휘)</h2>
              <p class="card-desc">1레벨 보석 시세 <strong id="priceRefRate" class="tabular-nums text-gold">110G</strong> 기준 자동 환산</p>
            </div>
          </div>
          <div id="gemPriceGrid" class="price-grid"></div>
        </section>

      </div>
    </div>
  </main>

  <!-- 토스트 알림 -->
  <div id="toast" class="toast" role="status" aria-live="polite"></div>

  <script>
    (function () {
      'use strict';

      // ============================================================
      // 1. 확정 데이터 및 상수
      // ============================================================
      const STORAGE_KEY = 'gf_gem_calc_clean_v9';

      const DEFAULT_REWARDS = {
        1: 0, 2: 0, 3: 0, 4: 0,
        5: 87, 6: 100, 7: 108, 8: 116, 9: 125,
        10: 133, 11: 141, 12: 149, 13: 158, 14: 166, 15: 208
      };

      const GEM_REQUIRED_LV1 = {
        1: 1, 2: 3, 3: 9, 4: 27, 5: 81, 6: 243,
        7: 729, 8: 2187, 9: 6561, 10: 19683,
        11: 59049, 12: 118098
      };

      // 첫 방문 시 모든 단계 0으로 시작
      function createDefaultState() {
        const stages = {};
        for (let lv = 1; lv <= 15; lv++) {
          stages[lv] = { reward: DEFAULT_REWARDS[lv], chars: 0 };
        }
        return {
          stages: stages,
          lv1GoldPrice: 110,
          weeks: 12,
          sortAsc: false, // 기본 15→5단계
          showLowStages: false,
          editRewards: false,
          simFromStage: 5,
          simToStage: 6,
          simCharCount: 0
        };
      }

      let state = createDefaultState();
      let toastTimer = null;

      // ============================================================
      // 2. 안전한 저장소 / URL 해시 / 클립보드 유틸
      // ============================================================
      function safeSaveState() {
        try {
          window.localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch (e) {
          // localStorage 차단 환경 무시
        }
      }

      function encodeSharePayload(st) {
        try {
          const compact = { c: {}, r: {}, g: st.lv1GoldPrice, w: st.weeks };
          for (let lv = 1; lv <= 15; lv++) {
            if (st.stages[lv].chars > 0) compact.c[lv] = st.stages[lv].chars;
            if (st.stages[lv].reward !== DEFAULT_REWARDS[lv]) compact.r[lv] = st.stages[lv].reward;
          }
          return btoa(unescape(encodeURIComponent(JSON.stringify(compact))));
        } catch (e) {
          return '';
        }
      }

      function decodeSharePayload(encoded) {
        try {
          const obj = JSON.parse(decodeURIComponent(escape(atob(encoded))));
          return (obj && typeof obj === 'object') ? obj : null;
        } catch (e) {
          return null;
        }
      }

      function loadInitialState() {
        // 1순위: URL #data= 복원
        try {
          const hash = window.location.hash || '';
          if (hash.indexOf('#data=') === 0) {
            const payload = decodeSharePayload(hash.slice(6));
            if (payload) {
              const next = createDefaultState();
              for (let lv = 1; lv <= 15; lv++) {
                next.stages[lv].chars = Math.max(0, Math.min(36, parseInt((payload.c && payload.c[lv]) || 0, 10) || 0));
                if (payload.r && payload.r[lv] !== undefined) {
                  next.stages[lv].reward = Math.max(0, parseInt(payload.r[lv], 10) || 0);
                }
              }
              if (payload.g !== undefined) next.lv1GoldPrice = Math.max(0, parseInt(payload.g, 10) || 0);
              if (payload.w !== undefined) next.weeks = Math.max(1, Math.min(52, parseInt(payload.w, 10) || 12));
              next.simCharCount = next.stages[next.simFromStage].chars;
              state = next;
              return;
            }
          }
        } catch (e) {
          // 해시 파싱 오류 무시
        }

        // 2순위: localStorage 복원
        try {
          const raw = window.localStorage.getItem(STORAGE_KEY);
          if (raw) {
            const saved = JSON.parse(raw);
            if (saved && saved.stages) {
              const merged = createDefaultState();
              for (let lv = 1; lv <= 15; lv++) {
                if (saved.stages[lv]) {
                  merged.stages[lv].reward = Math.max(0, parseInt(saved.stages[lv].reward, 10) || 0);
                  merged.stages[lv].chars = Math.max(0, Math.min(36, parseInt(saved.stages[lv].chars, 10) || 0));
                }
              }
              merged.lv1GoldPrice = Math.max(0, parseInt(saved.lv1GoldPrice, 10) || 0);
              merged.weeks = Math.max(1, Math.min(52, parseInt(saved.weeks, 10) || 12));
              merged.sortAsc = Boolean(saved.sortAsc);
              merged.showLowStages = Boolean(saved.showLowStages);
              merged.editRewards = Boolean(saved.editRewards);
              merged.simFromStage = Math.max(1, Math.min(14, parseInt(saved.simFromStage, 10) || 5));
              merged.simToStage = Math.max(merged.simFromStage + 1, Math.min(15, parseInt(saved.simToStage, 10) || 6));
              merged.simCharCount = Math.max(0, Math.min(merged.stages[merged.simFromStage].chars, parseInt(saved.simCharCount, 10) || 0));
              state = merged;
            }
          }
        } catch (e) {
          // localStorage 오류 무시
        }
      }

      function safeCopyText(text) {
        let copied = false;
        try {
          const ta = document.createElement('textarea');
          ta.value = text;
          ta.setAttribute('readonly', '');
          ta.style.position = 'fixed';
          ta.style.top = '-9999px';
          ta.style.left = '-9999px';
          document.body.appendChild(ta);
          ta.select();
          copied = document.execCommand('copy');
          document.body.removeChild(ta);
        } catch (e) {
          copied = false;
        }
        if (!copied) {
          try {
            if (navigator.clipboard && navigator.clipboard.writeText) {
              navigator.clipboard.writeText(text);
              copied = true;
            }
          } catch (e) {
            copied = false;
          }
        }
        return copied;
      }

      function showToast(msg) {
        const el = document.getElementById('toast');
        if (!el) return;
        el.textContent = msg;
        el.classList.add('show');
        if (toastTimer) clearTimeout(toastTimer);
        toastTimer = setTimeout(function () {
          el.classList.remove('show');
        }, 2100);
      }

      function fmtNum(n) {
        return Number(n || 0).toLocaleString('ko-KR');
      }

      // ============================================================
      // 3. 보석 계산 및 등급별 배지 렌더러
      // ============================================================
      function getTotalChars() {
        let sum = 0;
        for (let lv = 1; lv <= 15; lv++) sum += state.stages[lv].chars;
        return sum;
      }

      function getWeeklyTotalGems() {
        let sum = 0;
        for (let lv = 1; lv <= 15; lv++) sum += state.stages[lv].chars * state.stages[lv].reward;
        return sum;
      }

      function synthesizeGems(totalLv1) {
        const list = [];
        let rem = Math.max(0, Math.floor(totalLv1 || 0));
        for (let lv = 12; lv >= 1; lv--) {
          const req = GEM_REQUIRED_LV1[lv];
          if (rem >= req) {
            list.push({ level: lv, count: Math.floor(rem / req) });
            rem = rem % req;
          }
        }
        return list;
      }

      function getGemShortName(level) {
        return level >= 11 ? (level + '성휘') : (level + '광휘');
      }

      function getGemTierClass(level) {
        if (level <= 2) return 'tier-uncommon';
        if (level <= 4) return 'tier-rare';
        if (level <= 6) return 'tier-epic';
        if (level <= 8) return 'tier-legendary';
        if (level <= 10) return 'tier-relic';
        return 'tier-seonghwi';
      }

      function renderGemPill(level, count) {
        const cls = getGemTierClass(level);
        const cntHtml = (count !== null && count !== undefined)
          ? ' <span class="gem-pill-cnt tabular-nums">×' + count + '</span>'
          : '';
        return '<span class="gem-pill ' + cls + '">' + getGemShortName(level) + cntHtml + '</span>';
      }

      // ============================================================
      // 4. 화면 렌더링
      // ============================================================
      function renderStageList() {
        const container = document.getElementById('stageListContainer');
        document.getElementById('sortLabel').textContent = state.sortAsc ? '정렬: 5→15단계' : '정렬: 15→5단계';
        document.getElementById('toggleLowStagesText').textContent = state.showLowStages ? '1~4단계 접기 ▲' : '1~4단계 펼치기 ▼';

        const levels = [];
        const minLv = state.showLowStages ? 1 : 5;
        if (state.sortAsc) {
          for (let lv = minLv; lv <= 15; lv++) levels.push(lv);
        } else {
          for (let lv = 15; lv >= minLv; lv--) levels.push(lv);
        }

        let html = '';
        for (let i = 0; i < levels.length; i++) {
          const lv = levels[i];
          const item = state.stages[lv];
          const prevReward = lv > 1 ? state.stages[lv - 1].reward : 0;
          const diff = lv > 5 ? (item.reward - prevReward) : 0;
          const subtotal = item.chars * item.reward;
          const isActive = item.chars > 0;

          let badgeHtml = '';
          if (lv === 6) badgeHtml = '<span class="badge-eff badge-eff-green">효율↑</span>';
          if (lv === 15) badgeHtml = '<span class="badge-eff badge-eff-fire">최고효율</span>';

          let diffHtml = '';
          if (lv > 5 && diff > 0) {
            const cls = lv === 15 ? 'delta-tag fire' : (lv === 6 ? 'delta-tag highlight' : 'delta-tag');
            diffHtml = '<span class="' + cls + ' tabular-nums">(+' + diff + ')</span>';
          }

          const rewardControl = state.editRewards
            ? '<input type="number" min="0" max="9999" data-stage="' + lv + '" value="' + item.reward + '" class="reward-input tabular-nums" aria-label="' + lv + '단계 보상" />'
            : '<span class="reward-val tabular-nums">' + fmtNum(item.reward) + '개</span>';

          html +=
            '<div class="stage-row' + (isActive ? ' active' : '') + '">' +
              '<div class="stage-info">' +
                '<div class="stage-title-line">' +
                  '<span class="stage-name">' + lv + '단계</span>' +
                  badgeHtml +
                '</div>' +
                '<div class="stage-reward-line">' +
                  rewardControl +
                  diffHtml +
                '</div>' +
              '</div>' +
              '<div class="stage-controls">' +
                '<div class="char-stepper">' +
                  '<button type="button" class="char-step-btn" data-stage="' + lv + '" data-delta="-1" aria-label="' + lv + '단계 감소">−</button>' +
                  '<input type="number" min="0" max="36" data-stage="' + lv + '" value="' + item.chars + '" class="char-input tabular-nums" aria-label="' + lv + '단계 캐릭터 수" />' +
                  '<button type="button" class="char-step-btn" data-stage="' + lv + '" data-delta="1" aria-label="' + lv + '단계 증가">+</button>' +
                '</div>' +
                '<div class="stage-subtotal tabular-nums">' + (subtotal > 0 ? (fmtNum(subtotal) + '개') : '-') + '</div>' +
              '</div>' +
            '</div>';
        }
        container.innerHTML = html;
      }

      function renderSimSelects() {
        const fromSel = document.getElementById('simFromStage');
        const toSel = document.getElementById('simToStage');
        let fromHtml = '';
        let toHtml = '';
        for (let lv = 1; lv <= 15; lv++) {
          const r = state.stages[lv].reward;
          const c = state.stages[lv].chars;
          if (lv <= 14) {
            fromHtml += '<option value="' + lv + '"' + (lv === state.simFromStage ? ' selected' : '') + '>' + lv + '단계 (' + r + '개 · ' + c + '캐릭)</option>';
          }
          if (lv >= 2) {
            toHtml += '<option value="' + lv + '"' + (lv === state.simToStage ? ' selected' : '') + '>' + lv + '단계 (' + r + '개)</option>';
          }
        }
        fromSel.innerHTML = fromHtml;
        toSel.innerHTML = toHtml;
      }

      function updateDashboard() {
        const totalChars = getTotalChars();
        const weeklyGems = getWeeklyTotalGems();
        const goldRate = state.lv1GoldPrice;
        const weeklyGold = weeklyGems * goldRate;
        const monthlyGold = weeklyGold * 4;
        const yearlyGold = weeklyGold * 52;

        // 모바일 상단 고정 미니 요약 바
        document.getElementById('stickyChars').textContent = fmtNum(totalChars) + '캐릭';
        document.getElementById('stickyGems').textContent = fmtNum(weeklyGems) + '개';
        document.getElementById('stickyGold').textContent = fmtNum(weeklyGold) + ' G';

        // 3대 요약 카드
        document.getElementById('kpiTotalChars').textContent = fmtNum(totalChars);
        document.getElementById('inputCharsBadge').textContent = '총 ' + fmtNum(totalChars) + '캐릭';

        let chipsHtml = '';
        for (let lv = 15; lv >= 1; lv--) {
          if (state.stages[lv].chars > 0) {
            chipsHtml += '<span class="stage-chip tabular-nums">' + lv + '단×<strong>' + state.stages[lv].chars + '</strong></span>';
          }
        }
        document.getElementById('kpiActiveChips').innerHTML = chipsHtml || '<span class="empty-msg">아래에서 단계별 캐릭터 수를 입력하세요.</span>';

        document.getElementById('kpiWeeklyGems').textContent = fmtNum(weeklyGems);
        const weeklySynth = synthesizeGems(weeklyGems);
        document.getElementById('kpiWeeklyPills').innerHTML = weeklySynth.length > 0
          ? weeklySynth.map(function (g) { return renderGemPill(g.level, g.count); }).join('')
          : '<span class="empty-msg">수급량 없음</span>';

        document.getElementById('kpiWeeklyGold').textContent = fmtNum(weeklyGold);
        document.getElementById('kpiMonthlyGold').textContent = fmtNum(monthlyGold) + ' G';
        document.getElementById('kpiYearlyGold').textContent = fmtNum(yearlyGold) + ' G';

        // ① 목표 보석별 소요 기간표 (8광휘~12성휘)
        const targetLevels = [8, 9, 10, 11, 12];
        let targetHtml = '';
        for (let i = 0; i < targetLevels.length; i++) {
          const lv = targetLevels[i];
          const req = GEM_REQUIRED_LV1[lv];
          let theoryText = '-';
          let realText = '-';
          let surplusText = '-';
          if (weeklyGems > 0) {
            const theoryW = req / weeklyGems;
            const realW = Math.ceil(theoryW);
            const surplus = (realW * weeklyGems) - req;
            theoryText = theoryW.toFixed(2) + '주';
            realText = fmtNum(realW) + '주차';
            surplusText = '+' + fmtNum(surplus) + '개';
          }
          targetHtml +=
            '<tr>' +
              '<td>' + renderGemPill(lv, null) + '</td>' +
              '<td class="tabular-nums">' + theoryText + '</td>' +
              '<td class="tabular-nums text-cyan" style="font-weight:800;">' + realText + '</td>' +
              '<td class="tabular-nums text-emerald">' + surplusText + '</td>' +
              '<td class="tabular-nums text-gold" style="font-weight:700;">' + fmtNum(req * goldRate) + ' G</td>' +
            '</tr>';
        }
        document.getElementById('targetGemTableBody').innerHTML = targetHtml;

        // ② 기간별 누적 시뮬레이터
        const weeks = state.weeks;
        const accGems = weeklyGems * weeks;
        const accGold = accGems * goldRate;
        document.getElementById('accWeeksLabel').textContent = weeks + '주';
        document.getElementById('accTotalGems').textContent = fmtNum(accGems) + '개';
        document.getElementById('accTotalGold').textContent = fmtNum(accGold) + ' G';

        document.querySelectorAll('.week-btn').forEach(function (btn) {
          btn.classList.toggle('active', parseInt(btn.getAttribute('data-weeks'), 10) === weeks);
        });

        const accSynth = synthesizeGems(accGems);
        document.getElementById('accPillsWrap').innerHTML = accSynth.length > 0
          ? accSynth.map(function (g) { return renderGemPill(g.level, g.count); }).join('')
          : '<span class="empty-msg">캐릭터를 입력하면 누적 합성 결과가 표시됩니다.</span>';

        // ③ 단계 승급 시뮬레이터
        renderSimSelects();
        const fromLv = state.simFromStage;
        const toLv = state.simToStage;
        const maxMovable = state.stages[fromLv].chars;
        if (state.simCharCount > maxMovable) state.simCharCount = maxMovable;
        const moveCnt = state.simCharCount;

        const slider = document.getElementById('simCharSlider');
        const input = document.getElementById('simCharInput');
        slider.max = String(maxMovable);
        slider.value = String(moveCnt);
        input.max = String(maxMovable);
        input.value = String(moveCnt);
        document.getElementById('simCountLabel').textContent = moveCnt + ' / ' + maxMovable;

        const warnBox = document.getElementById('simWarningBox');
        const applyBtn = document.getElementById('btnApplyUpgrade');
        const diffPerChar = state.stages[toLv].reward - state.stages[fromLv].reward;
        let validUpgrade = true;

        if (toLv <= fromLv) {
          warnBox.textContent = '도착 단계는 출발 단계보다 높아야 합니다.';
          warnBox.classList.remove('hidden');
          validUpgrade = false;
        } else if (maxMovable === 0) {
          warnBox.textContent = fromLv + '단계에 입력된 캐릭터가 없습니다.';
          warnBox.classList.remove('hidden');
          validUpgrade = false;
        } else {
          warnBox.classList.add('hidden');
        }

        applyBtn.disabled = !(validUpgrade && moveCnt > 0);

        const diffGems = validUpgrade ? (diffPerChar * moveCnt) : 0;
        const afterGems = Math.max(0, weeklyGems + diffGems);
        const diffWeeklyGold = diffGems * goldRate;
        const diffYearlyGold = diffWeeklyGold * 52;

        document.getElementById('simBeforeAfter').textContent = fmtNum(weeklyGems) + ' → ' + fmtNum(afterGems) + '개';
        document.getElementById('simDiffGems').textContent = (diffGems >= 0 ? '+' : '') + fmtNum(diffGems) + '개';
        document.getElementById('simDiffWeeklyGold').textContent = (diffWeeklyGold >= 0 ? '+' : '') + fmtNum(diffWeeklyGold) + ' G';
        document.getElementById('simDiffYearlyGold').textContent = (diffYearlyGold >= 0 ? '+' : '') + fmtNum(diffYearlyGold) + ' G';

        const simTargets = [9, 10, 11];
        let simHtml = '';
        for (let i = 0; i < simTargets.length; i++) {
          const lv = simTargets[i];
          const req = GEM_REQUIRED_LV1[lv];
          let beforeTxt = '-';
          let afterTxt = '-';
          let savedTxt = '-';

          if (weeklyGems > 0) {
            const bW = Math.ceil(req / weeklyGems);
            beforeTxt = fmtNum(bW) + '주차';
            if (afterGems > 0) {
              const aW = Math.ceil(req / afterGems);
              afterTxt = fmtNum(aW) + '주차';
              const saved = bW - aW;
              savedTxt = saved > 0 ? ('-' + saved + '주') : (saved < 0 ? ('+' + Math.abs(saved) + '주') : '동일');
            }
          } else if (afterGems > 0) {
            afterTxt = fmtNum(Math.ceil(req / afterGems)) + '주차';
          }

          simHtml +=
            '<tr>' +
              '<td>' + renderGemPill(lv, null) + '</td>' +
              '<td class="tabular-nums text-muted">' + beforeTxt + '</td>' +
              '<td class="tabular-nums text-cyan" style="font-weight:800;">' + afterTxt + '</td>' +
              '<td class="tabular-nums text-emerald" style="font-weight:800;">' + savedTxt + '</td>' +
            '</tr>';
        }
        document.getElementById('simCompareTableBody').innerHTML = simHtml;

        // ④ 레벨별 이론 시세표 (7광휘~12성휘)
        document.getElementById('priceRefRate').textContent = fmtNum(goldRate) + 'G';
        let priceHtml = '';
        for (let lv = 7; lv <= 12; lv++) {
          const req = GEM_REQUIRED_LV1[lv];
          priceHtml +=
            '<div class="price-card">' +
              '<div>' + renderGemPill(lv, null) + '</div>' +
              '<div class="price-req tabular-nums">1레벨 × ' + fmtNum(req) + '</div>' +
              '<div class="price-gold tabular-nums">' + fmtNum(req * goldRate) + ' G</div>' +
            '</div>';
        }
        document.getElementById('gemPriceGrid').innerHTML = priceHtml;
      }

      // ============================================================
      // 5. 결과 복사 요약 텍스트
      // ============================================================
      function buildSummaryText() {
        const totalChars = getTotalChars();
        const weeklyGems = getWeeklyTotalGems();
        const weeklyGold = weeklyGems * state.lv1GoldPrice;
        const synth = synthesizeGems(weeklyGems);

        const stageParts = [];
        for (let lv = 15; lv >= 1; lv--) {
          if (state.stages[lv].chars > 0) stageParts.push(lv + '단×' + state.stages[lv].chars);
        }

        const synthStr = synth.length > 0
          ? synth.map(function (g) { return getGemShortName(g.level) + ' ×' + g.count; }).join(' + ')
          : '없음';

        const lines = [
          '[가디언 프론티어 보석 계산 결과]',
          '• 구성: 총 ' + totalChars + '캐릭 (' + (stageParts.join(', ') || '없음') + ')',
          '• 주간 수급: 1레벨 ' + fmtNum(weeklyGems) + '개 (' + synthStr + ')',
          '• 예상 골드: 주간 ' + fmtNum(weeklyGold) + 'G / 월간 ' + fmtNum(weeklyGold * 4) + 'G (1레벨 ' + state.lv1GoldPrice + 'G 기준)'
        ];

        if (weeklyGems > 0) {
          lines.push(
            '• 목표 소요: 8광휘 ' + Math.ceil(2187 / weeklyGems) + '주 / 9광휘 ' + Math.ceil(6561 / weeklyGems) + '주 / 10광휘 ' + Math.ceil(19683 / weeklyGems) + '주 / 11성휘 ' + Math.ceil(59049 / weeklyGems) + '주'
          );
        }
        return lines.join('\n');
      }

      // ============================================================
      // 6. 이벤트 바인딩 및 초기화
      // ============================================================
      function syncInputsFromState() {
        document.getElementById('lv1GoldInput').value = state.lv1GoldPrice;
        document.getElementById('customWeeksInput').value = state.weeks;
        document.getElementById('customWeeksSlider').value = state.weeks;
        document.getElementById('chkEditRewards').checked = state.editRewards;
      }

      function bindEvents() {
        // 결과 복사 / 링크 복사
        document.getElementById('btnCopySummary').addEventListener('click', function () {
          const ok = safeCopyText(buildSummaryText());
          showToast(ok ? '계산 결과 요약이 복사되었습니다.' : '복사에 실패했습니다.');
        });

        document.getElementById('btnCopyLink').addEventListener('click', function () {
          let base = '';
          try { base = window.location.href.split('#')[0]; } catch (e) { base = ''; }
          const ok = safeCopyText(base + '#data=' + encodeSharePayload(state));
          showToast(ok ? '세팅 공유 링크가 복사되었습니다.' : '링크 복사에 실패했습니다.');
        });

        // 퀵 프리셋
        document.getElementById('btnPresetZero').addEventListener('click', function () {
          for (let lv = 1; lv <= 15; lv++) state.stages[lv].chars = 0;
          state.simCharCount = 0;
          safeSaveState();
          renderStageList();
          updateDashboard();
          showToast('모든 단계를 0으로 초기화했습니다.');
        });

        document.getElementById('btnPreset6').addEventListener('click', function () {
          for (let lv = 1; lv <= 15; lv++) state.stages[lv].chars = 0;
          state.stages[11].chars = 1;
          state.stages[9].chars = 2;
          state.stages[7].chars = 3;
          state.simFromStage = 7;
          state.simToStage = 9;
          state.simCharCount = 3;
          safeSaveState();
          renderStageList();
          updateDashboard();
          showToast('6캐릭 예시를 불러왔습니다.');
        });

        document.getElementById('btnPreset18').addEventListener('click', function () {
          for (let lv = 1; lv <= 15; lv++) state.stages[lv].chars = 0;
          state.stages[11].chars = 1;
          state.stages[9].chars = 5;
          state.stages[7].chars = 4;
          state.stages[5].chars = 8;
          state.simFromStage = 5;
          state.simToStage = 6;
          state.simCharCount = 8;
          safeSaveState();
          renderStageList();
          updateDashboard();
          showToast('18캐릭 예시(주간 1,894개)를 불러왔습니다.');
        });

        // 정렬 / 보상 수정 / 1~4단계 토글
        document.getElementById('btnToggleSort').addEventListener('click', function () {
          state.sortAsc = !state.sortAsc;
          safeSaveState();
          renderStageList();
        });

        document.getElementById('chkEditRewards').addEventListener('change', function (e) {
          state.editRewards = e.target.checked;
          safeSaveState();
          renderStageList();
        });

        document.getElementById('btnToggleLowStages').addEventListener('click', function () {
          state.showLowStages = !state.showLowStages;
          safeSaveState();
          renderStageList();
        });

        // 단계 리스트 이벤트 위임
        const stageList = document.getElementById('stageListContainer');
        stageList.addEventListener('click', function (e) {
          const btn = e.target.closest('.char-step-btn');
          if (!btn) return;
          const lv = parseInt(btn.getAttribute('data-stage'), 10);
          const delta = parseInt(btn.getAttribute('data-delta'), 10);
          state.stages[lv].chars = Math.max(0, Math.min(36, state.stages[lv].chars + delta));
          safeSaveState();
          renderStageList();
          updateDashboard();
        });

        stageList.addEventListener('focusin', function (e) {
          if (e.target.classList.contains('char-input') || e.target.classList.contains('reward-input')) {
            e.target.select();
          }
        });

        stageList.addEventListener('input', function (e) {
          if (e.target.classList.contains('char-input')) {
            const lv = parseInt(e.target.getAttribute('data-stage'), 10);
            state.stages[lv].chars = Math.max(0, Math.min(36, parseInt(e.target.value, 10) || 0));
            safeSaveState();
            updateDashboard();
          } else if (e.target.classList.contains('reward-input')) {
            const lv = parseInt(e.target.getAttribute('data-stage'), 10);
            state.stages[lv].reward = Math.max(0, Math.min(9999, parseInt(e.target.value, 10) || 0));
            safeSaveState();
            updateDashboard();
          }
        });

        stageList.addEventListener('change', function (e) {
          if (e.target.classList.contains('char-input') || e.target.classList.contains('reward-input')) {
            renderStageList();
          }
        });

        // 1레벨 시세 조절
        function setGoldPrice(val) {
          state.lv1GoldPrice = Math.max(0, parseInt(val, 10) || 0);
          document.getElementById('lv1GoldInput').value = state.lv1GoldPrice;
          safeSaveState();
          updateDashboard();
        }
        document.getElementById('lv1GoldInput').addEventListener('input', function (e) { setGoldPrice(e.target.value); });
        document.getElementById('lv1GoldInput').addEventListener('focus', function (e) { e.target.select(); });
        document.querySelectorAll('.gold-step-btn').forEach(function (btn) {
          btn.addEventListener('click', function () {
            setGoldPrice(state.lv1GoldPrice + parseInt(btn.getAttribute('data-gold-delta'), 10));
          });
        });

        // 기간별 누적 시뮬레이터
        function setWeeks(val) {
          state.weeks = Math.max(1, Math.min(52, parseInt(val, 10) || 1));
          document.getElementById('customWeeksInput').value = state.weeks;
          document.getElementById('customWeeksSlider').value = state.weeks;
          safeSaveState();
          updateDashboard();
        }
        document.querySelectorAll('.week-btn').forEach(function (btn) {
          btn.addEventListener('click', function () { setWeeks(btn.getAttribute('data-weeks')); });
        });
        document.getElementById('customWeeksInput').addEventListener('input', function (e) { setWeeks(e.target.value); });
        document.getElementById('customWeeksSlider').addEventListener('input', function (e) { setWeeks(e.target.value); });

        // 단계 승급 시뮬레이터
        document.querySelectorAll('.sim-preset-btn').forEach(function (btn) {
          btn.addEventListener('click', function () {
            const f = parseInt(btn.getAttribute('data-from'), 10);
            const t = parseInt(btn.getAttribute('data-to'), 10);
            state.simFromStage = f;
            state.simToStage = t;
            state.simCharCount = state.stages[f].chars;
            safeSaveState();
            updateDashboard();
          });
        });

        document.getElementById('simFromStage').addEventListener('change', function (e) {
          state.simFromStage = parseInt(e.target.value, 10);
          if (state.simToStage <= state.simFromStage) state.simToStage = Math.min(15, state.simFromStage + 1);
          state.simCharCount = state.stages[state.simFromStage].chars;
          safeSaveState();
          updateDashboard();
        });

        document.getElementById('simToStage').addEventListener('change', function (e) {
          state.simToStage = parseInt(e.target.value, 10);
          safeSaveState();
          updateDashboard();
        });

        function setSimCount(val) {
          const max = state.stages[state.simFromStage].chars;
          state.simCharCount = Math.max(0, Math.min(max, parseInt(val, 10) || 0));
          safeSaveState();
          updateDashboard();
        }
        document.getElementById('simCharSlider').addEventListener('input', function (e) { setSimCount(e.target.value); });
        document.getElementById('simCharInput').addEventListener('input', function (e) { setSimCount(e.target.value); });

        document.getElementById('btnApplyUpgrade').addEventListener('click', function () {
          const f = state.simFromStage;
          const t = state.simToStage;
          const c = state.simCharCount;
          if (c <= 0 || f >= t || state.stages[f].chars < c) return;
          state.stages[f].chars -= c;
          state.stages[t].chars += c;
          state.simCharCount = state.stages[f].chars;
          safeSaveState();
          renderStageList();
          updateDashboard();
          showToast(f + '단계 ' + c + '캐릭을 ' + t + '단계로 적용했습니다.');
        });
      }

      document.addEventListener('DOMContentLoaded', function () {
        loadInitialState();
        syncInputsFromState();
        renderStageList();
        updateDashboard();
        bindEvents();
      });
    })();
  </script>
</body>
</html>
```
