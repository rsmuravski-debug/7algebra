<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Інтерактивне жеребкування — 7-7 клас (12 учнів / 10 варіантів)</title>
  <!-- PeerJS для миттєвої синхронізації між телефонами учнів та вчителем без сервера -->
  <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
  <style>
    :root {
      --primary: #2563eb;
      --primary-dark: #1d4ed8;
      --primary-soft: #eff6ff;
      --accent: #f59e0b;
      --accent-dark: #d97706;
      --purple: #7c3aed;
      --purple-soft: #f5f3ff;
      --success: #16a34a;
      --success-soft: #f0fdf4;
      --danger: #dc2626;
      --bg: #f1f5f9;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #64748b;
      --border: #cbd5e1;
      --radius: 16px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", system-ui, -apple-system, Roboto, sans-serif;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    /* Top Header */
    .topbar {
      background: linear-gradient(135deg, #1e3a8a 0%, #2563eb 100%);
      color: #ffffff;
      padding: 14px 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      box-shadow: 0 2px 10px rgba(15, 23, 42, 0.15);
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .topbar-title {
      font-size: 1.02rem;
      font-weight: 700;
      line-height: 1.25;
    }

    .topbar-sub {
      font-size: 0.76rem;
      color: #dbeafe;
      margin-top: 2px;
    }

    .status-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: rgba(255, 255, 255, 0.16);
      border: 1px solid rgba(255, 255, 255, 0.28);
      padding: 5px 10px;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 600;
      white-space: nowrap;
    }

    .status-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #fbbf24;
    }

    .status-dot.online {
      background: #4ade80;
      box-shadow: 0 0 8px #4ade80;
    }

    .status-dot.offline {
      background: #f87171;
    }

    /* Main Container */
    .container {
      width: 100%;
      max-width: 760px;
      margin: 0 auto;
      padding: 16px;
      flex: 1;
    }

    .screen {
      display: none;
    }

    .screen.active {
      display: block;
      animation: fadeIn 0.25s ease;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .card {
      background: var(--card);
      border: 1px solid #e2e8f0;
      border-radius: var(--radius);
      padding: 18px;
      margin-bottom: 14px;
      box-shadow: 0 4px 14px rgba(15, 23, 42, 0.04);
    }

    h2 {
      font-size: 1.15rem;
      margin-bottom: 6px;
      color: #0f172a;
    }

    p.desc {
      font-size: 0.88rem;
      color: var(--muted);
      line-height: 1.45;
      margin-bottom: 14px;
    }

    /* Role Selection Cards */
    .role-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin-top: 10px;
    }

    @media (max-width: 520px) {
      .role-grid {
        grid-template-columns: 1fr;
      }
    }

    .role-btn {
      background: #ffffff;
      border: 2px solid #cbd5e1;
      border-radius: 16px;
      padding: 22px 16px;
      text-align: center;
      cursor: pointer;
      transition: all 0.18s ease;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
    }

    .role-btn:hover, .role-btn:active {
      border-color: var(--primary);
      background: var(--primary-soft);
      transform: translateY(-2px);
    }

    .role-btn.teacher:hover, .role-btn.teacher:active {
      border-color: var(--accent-dark);
      background: #fffbeb;
    }

    .role-icon {
      font-size: 2.5rem;
      line-height: 1;
    }

    .role-name {
      font-size: 1.12rem;
      font-weight: 700;
      color: var(--text);
    }

    .role-hint {
      font-size: 0.8rem;
      color: var(--muted);
    }

    /* Form Elements */
    label.field-label {
      display: block;
      font-size: 0.82rem;
      font-weight: 700;
      color: #334155;
      margin-bottom: 6px;
    }

    input[type="text"],
    input[type="password"],
    input[type="tel"],
    textarea,
    select {
      width: 100%;
      padding: 12px 14px;
      border: 1.5px solid var(--border);
      border-radius: 12px;
      font-size: 1rem;
      color: var(--text);
      background: #ffffff;
      transition: border-color 0.15s;
    }

    input:focus, textarea:focus, select:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.14);
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      width: 100%;
      padding: 13px 18px;
      border: none;
      border-radius: 12px;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.1s, background 0.15s, opacity 0.15s;
    }

    .btn:active {
      transform: scale(0.98);
    }

    .btn:disabled {
      opacity: 0.5;
      cursor: not-allowed;
      transform: none;
    }

    .btn-primary {
      background: var(--primary);
      color: #ffffff;
    }

    .btn-primary:hover:not(:disabled) {
      background: var(--primary-dark);
    }

    .btn-start {
      background: linear-gradient(135deg, #16a34a 0%, #15803d 100%);
      color: #ffffff;
      font-size: 1.15rem;
      padding: 15px 20px;
      box-shadow: 0 6px 18px rgba(22, 163, 74, 0.32);
      letter-spacing: 0.3px;
    }

    .btn-start:hover:not(:disabled) {
      background: linear-gradient(135deg, #15803d 0%, #166534 100%);
    }

    .btn-purple {
      background: linear-gradient(135deg, #7c3aed 0%, #6d28d9 100%);
      color: #ffffff;
      box-shadow: 0 4px 14px rgba(124, 58, 237, 0.28);
    }

    .btn-purple:hover:not(:disabled) {
      background: linear-gradient(135deg, #6d28d9 0%, #5b21b6 100%);
    }

    .btn-accent {
      background: var(--accent);
      color: #ffffff;
    }

    .btn-accent:hover:not(:disabled) {
      background: var(--accent-dark);
    }

    .btn-outline {
      background: #f8fafc;
      color: #334155;
      border: 1.5px solid #cbd5e1;
      font-size: 0.88rem;
      padding: 10px 14px;
    }

    .btn-outline:hover:not(:disabled) {
      background: #e2e8f0;
    }

    .btn-sm {
      width: auto;
      padding: 7px 12px;
      font-size: 0.82rem;
      border-radius: 9px;
    }

    .btn-xs {
      width: auto;
      padding: 4px 8px;
      font-size: 0.72rem;
      border-radius: 7px;
    }

    /* Student Name Quick Chips */
    .name-suggestions {
      display: flex;
      flex-wrap: wrap;
      gap: 7px;
      margin-top: 10px;
      margin-bottom: 14px;
    }

    .name-chip {
      padding: 8px 12px;
      border-radius: 999px;
      border: 1.5px solid #cbd5e1;
      background: #f8fafc;
      font-size: 0.86rem;
      font-weight: 600;
      color: #1e293b;
      cursor: pointer;
      transition: all 0.15s;
    }

    .name-chip:hover {
      border-color: var(--primary);
      background: var(--primary-soft);
    }

    .name-chip.selected {
      background: var(--primary);
      color: #ffffff;
      border-color: var(--primary);
    }

    /* Flipping Roulette Drum ("Перелистується вибір") */
    .roulette-box {
      background: linear-gradient(145deg, #0f172a 0%, #1e293b 100%);
      color: #ffffff;
      border-radius: 18px;
      padding: 20px 16px;
      text-align: center;
      position: relative;
      overflow: hidden;
      border: 2px solid #334155;
      margin-bottom: 14px;
    }

    .roulette-label {
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 1.1px;
      color: #94a3b8;
      margin-bottom: 10px;
      font-weight: 700;
    }

    .roulette-window {
      position: relative;
      height: 86px;
      background: rgba(255, 255, 255, 0.06);
      border: 2px solid #3b82f6;
      border-radius: 14px;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      box-shadow: inset 0 0 20px rgba(0, 0, 0, 0.45);
    }

    .roulette-window.spinning {
      border-color: #fbbf24;
      box-shadow: 0 0 22px rgba(251, 191, 36, 0.35), inset 0 0 18px rgba(0, 0, 0, 0.5);
    }

    .roulette-window.winner {
      border-color: #4ade80;
      background: rgba(22, 163, 74, 0.22);
      box-shadow: 0 0 26px rgba(74, 222, 128, 0.4);
    }

    .roulette-window.relay {
      border-color: #c084fc;
      background: rgba(124, 58, 237, 0.22);
      box-shadow: 0 0 24px rgba(192, 132, 252, 0.35);
    }

    .roulette-card-text {
      font-size: 1.38rem;
      font-weight: 800;
      letter-spacing: 0.2px;
      padding: 0 14px;
      transition: transform 0.08s ease;
    }

    .flip-anim {
      animation: cardFlip 0.14s ease-out;
    }

    @keyframes cardFlip {
      0% { opacity: 0.35; transform: translateY(24px) scale(0.94); }
      100% { opacity: 1; transform: translateY(0) scale(1); }
    }

    .roulette-sub {
      margin-top: 10px;
      font-size: 0.86rem;
      color: #cbd5e1;
      min-height: 22px;
      line-height: 1.4;
    }

    /* Relay Picker Card (Учень обирає наступного після виконаного завдання) */
    .relay-picker-box {
      background: var(--purple-soft);
      border: 2.5px solid var(--purple);
      border-radius: 16px;
      padding: 16px;
      margin-top: 12px;
      margin-bottom: 14px;
      box-shadow: 0 6px 20px rgba(124, 58, 237, 0.15);
      animation: fadeIn 0.25s ease;
    }

    .relay-picker-box h3 {
      color: #5b21b6;
      font-size: 1.06rem;
      margin-bottom: 6px;
    }

    .relay-candidates-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-top: 12px;
    }

    @media (max-width: 520px) {
      .relay-candidates-grid {
        grid-template-columns: 1fr;
      }
    }

    .relay-candidate-btn {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding: 11px 13px;
      background: #ffffff;
      border: 2px solid #c4b5fd;
      border-radius: 12px;
      font-size: 0.9rem;
      font-weight: 700;
      color: #1e1b4b;
      cursor: pointer;
      text-align: left;
      transition: all 0.15s ease;
    }

    .relay-candidate-btn:hover, .relay-candidate-btn:active {
      background: var(--purple);
      color: #ffffff;
      border-color: var(--purple);
      transform: translateY(-1px);
    }

    .relay-candidate-btn .online-tag {
      font-size: 0.72rem;
      font-weight: 700;
      padding: 2px 7px;
      border-radius: 999px;
      background: #dcfce7;
      color: #166534;
      white-space: nowrap;
    }

    .relay-candidate-btn:hover .online-tag {
      background: rgba(255, 255, 255, 0.22);
      color: #ffffff;
    }

    /* 10 Variants Grid */
    .variants-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
      margin-top: 10px;
    }

    @media (min-width: 560px) {
      .variants-grid {
        grid-template-columns: repeat(5, 1fr);
      }
    }

    .variant-card {
      background: #ffffff;
      border: 2px solid #cbd5e1;
      border-radius: 14px;
      padding: 14px 10px;
      text-align: center;
      cursor: default;
      transition: all 0.18s ease;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 88px;
      position: relative;
    }

    .variant-card.selectable {
      border-color: var(--primary);
      background: #eff6ff;
      cursor: pointer;
      box-shadow: 0 4px 12px rgba(37, 99, 235, 0.16);
      animation: pulseBorder 1.6s infinite;
    }

    @keyframes pulseBorder {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.03); }
    }

    .variant-card.selectable:hover, .variant-card.selectable:active {
      background: var(--primary);
      color: #ffffff;
    }

    .variant-card.selectable:hover .v-status,
    .variant-card.selectable:active .v-status {
      color: #dbeafe;
    }

    .variant-card.claimed {
      background: #f1f5f9;
      border-color: #cbd5e1;
      color: #64748b;
    }

    .variant-card.mine {
      background: var(--success-soft);
      border-color: var(--success);
      color: #14532d;
    }

    .v-num {
      font-size: 1.05rem;
      font-weight: 800;
    }

    .v-status {
      font-size: 0.72rem;
      margin-top: 4px;
      font-weight: 600;
      color: var(--muted);
      line-height: 1.2;
      word-break: break-word;
    }

    /* Task Detail Box */
    .my-task-box {
      background: #f0fdf4;
      border: 2px solid #16a34a;
      border-radius: 14px;
      padding: 16px;
      margin-top: 12px;
    }

    .my-task-box h3 {
      color: #15803d;
      font-size: 1.02rem;
      margin-bottom: 8px;
    }

    .my-task-content {
      font-size: 0.96rem;
      line-height: 1.6;
      color: #0f172a;
      white-space: pre-wrap;
      background: #ffffff;
      border: 1px solid #bbf7d0;
      border-radius: 10px;
      padding: 12px;
    }

    /* Teacher Dashboard Roster */
    .room-banner {
      background: #eff6ff;
      border: 1.5px dashed #3b82f6;
      border-radius: 14px;
      padding: 12px 14px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 14px;
    }

    .room-code-big {
      font-size: 1.5rem;
      font-weight: 900;
      color: var(--primary-dark);
      letter-spacing: 2px;
    }

    .roster-list {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-top: 10px;
    }

    @media (max-width: 560px) {
      .roster-list {
        grid-template-columns: 1fr;
      }
    }

    .roster-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 9px 11px;
      border: 1px solid #e2e8f0;
      border-radius: 10px;
      background: #f8fafc;
      font-size: 0.85rem;
      gap: 8px;
    }

    .roster-item.online {
      background: #ffffff;
      border-color: #93c5fd;
    }

    .roster-item.solving {
      background: #eff6ff;
      border-color: #3b82f6;
    }

    .roster-item.picking {
      background: #f5f3ff;
      border-color: #a855f7;
    }

    .roster-item.done {
      background: #f0fdf4;
      border-color: #86efac;
    }

    .roster-left {
      display: flex;
      align-items: center;
      gap: 8px;
      font-weight: 600;
    }

    .dot-online {
      width: 9px;
      height: 9px;
      border-radius: 50%;
      background: #cbd5e1;
      flex-shrink: 0;
    }

    .dot-online.active {
      background: #22c55e;
      box-shadow: 0 0 6px #22c55e;
    }

    .badge {
      font-size: 0.71rem;
      font-weight: 700;
      padding: 3px 8px;
      border-radius: 999px;
      background: #e2e8f0;
      color: #334155;
      white-space: nowrap;
    }

    .badge.green {
      background: #dcfce7;
      color: #166534;
    }

    .badge.blue {
      background: #dbeafe;
      color: #1e40af;
    }

    .badge.purple {
      background: #f3e8ff;
      color: #6b21a8;
    }

    .badge.amber {
      background: #fef3c7;
      color: #92400e;
    }

    /* Modals */
    .modal-backdrop {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.58);
      z-index: 500;
      align-items: center;
      justify-content: center;
      padding: 14px;
    }

    .modal-backdrop.active {
      display: flex;
    }

    .modal {
      background: #ffffff;
      border-radius: 16px;
      width: 100%;
      max-width: 540px;
      max-height: 88vh;
      overflow-y: auto;
      padding: 18px;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.25);
    }

    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
      padding-bottom: 8px;
      border-bottom: 1px solid #e2e8f0;
    }

    .close-btn {
      background: none;
      border: none;
      font-size: 1.5rem;
      cursor: pointer;
      color: var(--muted);
    }

    .toast {
      position: fixed;
      bottom: 18px;
      left: 50%;
      transform: translateX(-50%);
      background: #0f172a;
      color: #ffffff;
      padding: 10px 18px;
      border-radius: 999px;
      font-size: 0.86rem;
      font-weight: 600;
      z-index: 900;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.25);
      display: none;
      max-width: 92vw;
      text-align: center;
    }

    .toolbar-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 10px;
    }

    .error-text {
      color: var(--danger);
      font-size: 0.83rem;
      font-weight: 600;
      margin-top: 6px;
      display: none;
    }
  </style>
</head>
<body>

  <header class="topbar">
    <div>
      <div class="topbar-title">🎯 Естафета завдань • 7-7 клас</div>
      <div class="topbar-sub" id="topbarRoleInfo">Оберіть роль для входу на урок</div>
    </div>
    <div class="status-pill" id="connPill" style="display:none;">
      <span class="status-dot" id="connDot"></span>
      <span id="connText">Підключення...</span>
    </div>
  </header>

  <main class="container">

    <!-- ЕКРАН 1: Вибір ролі (Вчитель / Учень) -->
    <section class="screen active" id="screenRole">
      <div class="card">
        <h2>Хто заходить на сайт?</h2>
        <p class="desc">
          Вчитель запускає першого учня кнопкою «Старт». Далі кожен учень обирає варіант, виконує завдання і сам передає хід наступному однокласнику!
        </p>
        <div class="role-grid">
          <button class="role-btn" onclick="chooseRole('student')">
            <span class="role-icon">📱</span>
            <span class="role-name">Я — Учень</span>
            <span class="role-hint">Ввести своє прізвище та брати участь</span>
          </button>
          <button class="role-btn teacher" onclick="chooseRole('teacher')">
            <span class="role-icon">🎓</span>
            <span class="role-name">Я — Вчитель</span>
            <span class="role-hint">Керувати списком та естафетою</span>
          </button>
        </div>
      </div>
    </section>

    <!-- ЕКРАН 2А: Вхід учня (Код кімнати + Прізвище) -->
    <section class="screen" id="screenStudentLogin">
      <div class="card">
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:8px;">
          <h2>Вхід учня</h2>
          <button class="btn btn-outline btn-sm" onclick="backToRoles()">← Назад</button>
        </div>
        <p class="desc">Введіть код уроку від вчителя та напишіть або оберіть своє прізвище зі списку.</p>

        <div style="margin-bottom: 14px;">
          <label class="field-label" for="studentRoomInput">Код уроку (4 цифри)</label>
          <input type="tel" id="studentRoomInput" maxlength="4" placeholder="Наприклад: 7429" />
        </div>

        <div>
          <label class="field-label" for="studentNameInput">Ваше прізвище та ім'я</label>
          <input
            type="text"
            id="studentNameInput"
            placeholder="Почніть писати своє прізвище..."
            autocomplete="off"
            oninput="filterStudentChips()"
          />
          <div class="name-suggestions" id="studentChipsContainer"></div>
        </div>

        <div class="error-text" id="studentLoginError"></div>

        <button class="btn btn-primary" onclick="joinAsStudent()">Увійти на урок →</button>
      </div>
    </section>

    <!-- ЕКРАН 2Б: Вхід вчителя -->
    <section class="screen" id="screenTeacherLogin">
      <div class="card">
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:8px;">
          <h2>Вхід для вчителя</h2>
          <button class="btn btn-outline btn-sm" onclick="backToRoles()">← Назад</button>
        </div>
        <p class="desc">
          Введіть код вчителя, щоб відкрити панель керування уроком, списком 12 учнів та запуском естафети.
        </p>

        <div style="margin-bottom: 12px;">
          <label class="field-label" for="teacherPinInput">Код вчителя</label>
          <input type="password" id="teacherPinInput" inputmode="numeric" placeholder="Введіть код (стандартний: 7777)" />
          <div style="font-size:0.78rem; color:#64748b; margin-top:5px;">
            Підказка для вчителя: стандартний код <strong>7777</strong> (його можна змінити в налаштуваннях).
          </div>
        </div>

        <div class="error-text" id="teacherLoginError">Невірний код вчителя. Спробуйте ще раз (стандартний: 7777).</div>

        <button class="btn btn-accent" onclick="loginAsTeacher()">Відкрити панель вчителя →</button>
      </div>
    </section>

    <!-- ЕКРАН 3А: Робочий екран УЧНЯ -->
    <section class="screen" id="screenStudentRoom">
      <!-- Блок вибору наступного учня (з'являється після того, як учень натиснув "Завдання виконано") -->
      <div class="relay-picker-box" id="studentRelayPickerBox" style="display:none;">
        <h3>🤝 Ти виконав(ла) завдання! Обери наступного учня:</h3>
        <p style="font-size:0.86rem; color:#4c1d95; line-height:1.4;">
          Натисни на прізвище однокласника, якому передаєш хід, або запусти випадковий вибір:
        </p>
        <div style="margin-top:10px;">
          <button class="btn btn-purple btn-sm" onclick="studentPickNext(null)">
            🎲 Обрати випадково (рулетка)
          </button>
        </div>
        <div class="relay-candidates-grid" id="studentRelayCandidatesGrid"></div>
      </div>

      <!-- Закріплене завдання учня, якщо він вже обрав варіант -->
      <div class="my-task-box" id="studentMyTaskBox" style="display:none;">
        <h3 id="studentMyTaskTitle">✅ Твій обраний варіант: Варіант №1</h3>
        <div class="my-task-content" id="studentMyTaskText"></div>
        <div id="studentFinishActionArea" style="margin-top:12px;">
          <button class="btn btn-start" onclick="studentFinishTask()">
            ✅ Завдання виконано — обрати наступного
          </button>
        </div>
      </div>

      <!-- Барабан перелистування вибору -->
      <div class="roulette-box" style="margin-top: 12px;">
        <div class="roulette-label" id="studentRouletteLabel">Очікування запуску вчителем</div>
        <div class="roulette-window" id="studentRouletteWindow">
          <div class="roulette-card-text" id="studentRouletteText">Готові до старту!</div>
        </div>
        <div class="roulette-sub" id="studentRouletteSub">
          Коли вчитель натисне «Старт», тут перелистуватимуться прізвища учнів.
        </div>
      </div>

      <!-- Сітка 10 варіантів завдань -->
      <div class="card">
        <div style="display:flex; justify-content:space-between; align-items:center;">
          <h2>10 варіантів завдань</h2>
          <span class="badge" id="studentVariantsLeftBadge">Вільно: 10 / 10</span>
        </div>
        <p class="desc" id="studentVariantsHint">
          Вибір варіанта відкриється на твоєму телефоні одразу після того, як хід дійде до тебе.
        </p>
        <div class="variants-grid" id="studentVariantsGrid"></div>
      </div>

      <div style="text-align:center; margin-top:8px;">
        <button class="btn btn-outline btn-sm" onclick="leaveStudentRoom()">Змінити прізвище / вийти</button>
      </div>
    </section>

    <!-- ЕКРАН 3Б: Робочий екран ВЧИТЕЛЯ -->
    <section class="screen" id="screenTeacherRoom">
      <!-- Код кімнати та посилання для учнів -->
      <div class="room-banner">
        <div>
          <div style="font-size:0.76rem; font-weight:700; color:#1e40af; text-transform:uppercase;">Код уроку для учнів</div>
          <div class="room-code-big" id="teacherRoomCodeDisplay">----</div>
        </div>
        <div style="display:flex; flex-wrap:wrap; gap:8px;">
          <button class="btn btn-primary btn-sm" onclick="copyInviteLink()">🔗 Посилання для учнів</button>
          <button class="btn btn-outline btn-sm" onclick="newRoomCode()">Новий код</button>
        </div>
      </div>

      <!-- Барабан + Кнопка СТАРТ -->
      <div class="roulette-box">
        <div class="roulette-label" id="teacherRouletteLabel">Естафета 7-7 класу</div>
        <div class="roulette-window" id="teacherRouletteWindow">
          <div class="roulette-card-text" id="teacherRouletteText">Натисніть «СТАРТ»</div>
        </div>
        <div class="roulette-sub" id="teacherRouletteSub">
          Підключено учнів: <strong id="teacherOnlineCount">0</strong> із 12
        </div>
        <div style="margin-top: 14px;">
          <button class="btn btn-start" id="btnTeacherStart" onclick="teacherStartDraw()">
            🎲 СТАРТ (випадковий вибір)
          </button>
        </div>
        <div style="margin-top:10px; display:flex; justify-content:center; gap:12px; flex-wrap:wrap; font-size:0.8rem; color:#cbd5e1;">
          <label style="display:inline-flex; align-items:center; gap:6px; cursor:pointer;">
            <input type="checkbox" id="chkOnlyOnline" />
            Обирати лише серед підключених з телефону
          </label>
        </div>
      </div>

      <!-- Список 12 учнів -->
      <div class="card">
        <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px;">
          <h2>Список учнів (12)</h2>
          <button class="btn btn-outline btn-sm" onclick="openEditStudentsModal()">✏️ Редагувати список</button>
        </div>
        <p class="desc" style="margin-bottom:8px;">
          Після виконання завдання учень сам обирає наступного. За потреби вчитель може передати хід вручну:
        </p>
        <div class="roster-list" id="teacherRosterList"></div>
      </div>

      <!-- 10 варіантів завдань -->
      <div class="card">
        <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px;">
          <h2>Варіанти завдань (10)</h2>
          <button class="btn btn-outline btn-sm" onclick="openEditTasksModal()">📝 Тексти 10 завдань</button>
        </div>
        <div class="variants-grid" id="teacherVariantsGrid"></div>

        <div class="toolbar-row" style="margin-top:14px;">
          <button class="btn btn-outline btn-sm" onclick="teacherResetRound()">🔄 Скинути вибір (новий урок)</button>
          <button class="btn btn-outline btn-sm" onclick="exportResultsCSV()">📥 Завантажити результати (CSV)</button>
          <button class="btn btn-outline btn-sm" onclick="openChangePinModal()">🔑 Змінити PIN вчителя</button>
        </div>
      </div>
    </section>

  </main>

  <!-- Модальне вікно: Редагування списку 12 учнів -->
  <div class="modal-backdrop" id="modalEditStudents">
    <div class="modal">
      <div class="modal-header">
        <h2>Редагувати список 12 учнів</h2>
        <button class="close-btn" onclick="closeModal('modalEditStudents')">&times;</button>
      </div>
      <p class="desc">Введіть по одному прізвищу та імені в кожному рядку (рівно 12 учнів):</p>
      <textarea id="textareaStudents" rows="12" style="line-height:1.5; font-size:0.92rem;"></textarea>
      <div style="display:flex; gap:8px; margin-top:12px;">
        <button class="btn btn-outline" onclick="closeModal('modalEditStudents')">Скасувати</button>
        <button class="btn btn-primary" onclick="saveStudentsList()">Зберегти список</button>
      </div>
    </div>
  </div>

  <!-- Модальне вікно: Редагування 10 завдань -->
  <div class="modal-backdrop" id="modalEditTasks">
    <div class="modal">
      <div class="modal-header">
        <h2>Умови 10 варіантів завдань</h2>
        <button class="close-btn" onclick="closeModal('modalEditTasks')">&times;</button>
      </div>
      <p class="desc">Цей текст побачить учень на своєму телефоні одразу після вибору варіанта:</p>
      <div id="tasksEditorContainer"></div>
      <div style="display:flex; gap:8px; margin-top:12px;">
        <button class="btn btn-outline" onclick="closeModal('modalEditTasks')">Скасувати</button>
        <button class="btn btn-primary" onclick="saveTasksList()">Зберегти завдання</button>
      </div>
    </div>
  </div>

  <!-- Модальне вікно: Зміна PIN вчителя -->
  <div class="modal-backdrop" id="modalChangePin">
    <div class="modal">
      <div class="modal-header">
        <h2>Змінити код (PIN) вчителя</h2>
        <button class="close-btn" onclick="closeModal('modalChangePin')">&times;</button>
      </div>
      <label class="field-label">Новий код вчителя (мінімум 4 символи)</label>
      <input type="text" id="newPinInput" placeholder="Наприклад: 2026" />
      <div style="display:flex; gap:8px; margin-top:12px;">
        <button class="btn btn-outline" onclick="closeModal('modalChangePin')">Скасувати</button>
        <button class="btn btn-primary" onclick="saveNewPin()">Зберегти код</button>
      </div>
    </div>
  </div>

  <div class="toast" id="toast"></div>

  <script>
    // =========================================================
    // 1. БАЗОВІ ДАНІ (12 УЧНІВ ТА 10 ВАРІАНТІВ ЗАВДАНЬ)
    // =========================================================
    const DEFAULT_STUDENTS = [
      "Антонюк Валерій Віленович",
      "Баранчук Назар Володимирович",
      "Бевзо Ангеліна Степанівна",
      "Гніда Діана Сергіївна",
      "Дорош Евеліна Іванівна",
      "Іванюк Тетяна Олексіївна",
      "Карась Ангеліна Юріївна",
      "Ковальчук Мирослава Володимирівна",
      "Лисак Єгор Ігорович",
      "Метельський Тимофій Юрійович",
      "Федорова Вікторія Василівна",
      "Цівінська Марія Артемівна"
    ];

    const DEFAULT_TASKS = [
      {
        num: 1,
        text: "Виконайте множення:
1) (x + 4)(x − 7)
2) (2x − 3)(3x + 1)
3) (x − 2)(x² + 3x − 5)
4) (x + 2)(x − 3) + (x + 4)(x − 1)"
      },
      {
        num: 2,
        text: "Виконайте множення:
1) (a − 5)(a + 8)
2) (3a + 2)(2a − 5)
3) (a + 3)(a² − 4a + 2)
4) (a − 1)(a + 6) − (a − 2)(a + 3)"
      },
      {
        num: 3,
        text: "Виконайте множення:
1) (y + 6)(y − 3)
2) (4y − 1)(2y + 3)
3) (y − 4)(y² + 2y + 5)
4) (y + 3)(y − 5) + (y − 2)(y + 4)"
      },
      {
        num: 4,
        text: "Виконайте множення:
1) (b − 8)(b + 2)
2) (2b + 5)(3b − 4)
3) (b + 2)(b² − 5b + 3)
4) (b + 4)(b − 2) − (b − 3)(b + 1)"
      },
      {
        num: 5,
        text: "Виконайте множення:
1) (m + 9)(m − 4)
2) (3m − 4)(2m + 3)
3) (m − 3)(m² + 4m − 1)
4) (m − 5)(m + 2) + (m + 1)(m − 6)"
      },
      {
        num: 6,
        text: "Виконайте множення:
1) (n − 7)(n + 5)
2) (5n + 1)(2n − 3)
3) (n + 4)(n² − 3n − 2)
4) (n + 6)(n − 1) − (n + 2)(n − 4)"
      },
      {
        num: 7,
        text: "Виконайте множення:
1) (c + 3)(c − 9)
2) (2c − 7)(3c + 2)
3) (c − 5)(c² + 2c − 4)
4) (c − 4)(c + 3) + (c + 5)(c − 2)"
      },
      {
        num: 8,
        text: "Виконайте множення:
1) (p − 6)(p + 9)
2) (4p + 3)(2p − 1)
3) (p + 5)(p² − 2p + 4)
4) (p + 1)(p − 7) − (p − 4)(p + 2)"
      },
      {
        num: 9,
        text: "Виконайте множення:
1) (k + 7)(k − 2)
2) (3k − 5)(2k + 1)
3) (k − 1)(k² + 5k − 6)
4) (k − 3)(k + 7) + (k − 4)(k + 2)"
      },
      {
        num: 10,
        text: "Виконайте множення:
1) (t − 9)(t + 4)
2) (2t + 3)(5t − 2)
3) (t + 6)(t² − 4t + 1)
4) (t + 5)(t − 3) − (t − 1)(t + 6)"
      }
    ];

    const LS_KEYS = {
      pin: "lesson7_teacher_pin_v1",
      room: "lesson7_room_code_v1",
      students: "lesson7_students_v2",
      tasks: "lesson7_tasks_v3",
      state: "lesson7_state_v5"
    };

    // Стан уроку (зберігається у вчителя та синхронізується на всі телефони)
    let lessonState = {
      students: loadJSON(LS_KEYS.students, DEFAULT_STUDENTS).map((name, idx) => ({
        id: idx + 1,
        name: name,
        online: false,
        drawn: false,
        variant: null,
        cycle: null,
        completed: false,
        pickedNextName: null
      })),
      tasks: loadJSON(LS_KEYS.tasks, DEFAULT_TASKS),
      activeWinnerId: null,       // ID учня, який зараз обирає варіант (1..10)
      solvingStudentId: null,     // ID учня, який обрав варіант і зараз виконує завдання
      pickingNextStudentId: null, // ID учня, який виконав завдання і зараз обирає наступного
      lastBannerTitle: null,      // Заголовок статусу для рулетки
      lastBannerText: null,       // Основний текст у вікні рулетки
      lastBannerSub: null,        // Підзаголовок у вікні рулетки
      isSpinning: false,          // Чи триває зараз анімація перелистування
      allVariantsCycle: 1         // Коли всі 10 варіантів розібрані, 11-й та 12-й учні можуть обрати повторно
    };

    // Відновлення збереженого прогресу вчителя, якщо сторінку оновили
    const savedTeacherState = loadJSON(LS_KEYS.state, null);
    if (savedTeacherState && Array.isArray(savedTeacherState.students) && savedTeacherState.students.length === 12) {
      lessonState = Object.assign(lessonState, savedTeacherState);
      lessonState.students.forEach(s => {
        s.online = false;
        if (typeof s.completed !== "boolean") s.completed = false;
      });
      lessonState.isSpinning = false;
    }

    let currentRole = null; // 'teacher' | 'student'
    let peer = null;
    let roomCode = "";
    let teacherConnections = {}; // studentId -> DataConnection
    let studentConn = null;
    let myStudentId = null;
    let selectedChipStudentId = null;
    let spinTimer = null;
    let reconnectTimer = null;

    // Звуковий синтезатор (легке клацання при перелистуванні імен)
    let audioCtx = null;
    function playTick(freq = 520, duration = 0.03) {
      try {
        if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        if (audioCtx.state === "suspended") audioCtx.resume();
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = "triangle";
        osc.frequency.value = freq;
        gain.gain.setValueAtTime(0.06, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + duration);
      } catch (e) {}
    }

    function playWinChime() {
      playTick(523, 0.12);
      setTimeout(() => playTick(659, 0.12), 110);
      setTimeout(() => playTick(784, 0.25), 220);
    }

    // =========================================================
    // 2. УТИЛІТИ ТА НАВІГАЦІЯ
    // =========================================================
    function loadJSON(key, fallback) {
      try {
        const raw = localStorage.getItem(key);
        return raw ? JSON.parse(raw) : fallback;
      } catch (e) {
        return fallback;
      }
    }

    function saveTeacherStorage() {
      localStorage.setItem(LS_KEYS.state, JSON.stringify(lessonState));
      localStorage.setItem(LS_KEYS.students, JSON.stringify(lessonState.students.map(s => s.name)));
      localStorage.setItem(LS_KEYS.tasks, JSON.stringify(lessonState.tasks));
    }

    function showToast(msg) {
      const t = document.getElementById("toast");
      t.textContent = msg;
      t.style.display = "block";
      clearTimeout(t._timer);
      t._timer = setTimeout(() => { t.style.display = "none"; }, 3000);
    }

    function showScreen(screenId) {
      document.querySelectorAll(".screen").forEach(s => s.classList.remove("active"));
      document.getElementById(screenId).classList.add("active");
    }

    function setConnectionStatus(status, text) {
      const pill = document.getElementById("connPill");
      const dot = document.getElementById("connDot");
      const label = document.getElementById("connText");
      pill.style.display = "inline-flex";
      dot.className = "status-dot " + (status === "online" ? "online" : status === "offline" ? "offline" : "");
      label.textContent = text;
    }

    // Перевірка ?room=XXXX у посиланні при відкритті на телефоні учня
    window.addEventListener("DOMContentLoaded", () => {
      const params = new URLSearchParams(window.location.search);
      const urlRoom = params.get("room");
      if (urlRoom && /^\d{4}$/.test(urlRoom)) {
        document.getElementById("studentRoomInput").value = urlRoom;
        chooseRole("student");
      }
    });

    function chooseRole(role) {
      currentRole = role;
      if (role === "student") {
        document.getElementById("topbarRoleInfo").textContent = "Режим учня • Введіть прізвище";
        renderStudentChips();
        showScreen("screenStudentLogin");
      } else {
        document.getElementById("topbarRoleInfo").textContent = "Режим вчителя • Авторизація";
        document.getElementById("teacherLoginError").style.display = "none";
        showScreen("screenTeacherLogin");
      }
    }

    function backToRoles() {
      currentRole = null;
      document.getElementById("topbarRoleInfo").textContent = "Оберіть роль для входу на урок";
      document.getElementById("connPill").style.display = "none";
      showScreen("screenRole");
    }

    // =========================================================
    // 3. ЛОГІКА ВЧИТЕЛЯ (HOST)
    // =========================================================
    function loginAsTeacher() {
      const savedPin = localStorage.getItem(LS_KEYS.pin) || "7777";
      const entered = document.getElementById("teacherPinInput").value.trim();
      if (entered !== savedPin) {
        document.getElementById("teacherLoginError").style.display = "block";
        return;
      }
      document.getElementById("teacherLoginError").style.display = "none";
      initTeacherSession();
    }

    function initTeacherSession() {
      let savedRoom = localStorage.getItem(LS_KEYS.room);
      if (!savedRoom || !/^\d{4}$/.test(savedRoom)) {
        savedRoom = String(Math.floor(1000 + Math.random() * 9000));
        localStorage.setItem(LS_KEYS.room, savedRoom);
      }
      roomCode = savedRoom;
      document.getElementById("teacherRoomCodeDisplay").textContent = roomCode;
      document.getElementById("topbarRoleInfo").textContent = `Вчитель • Кімната уроку №${roomCode}`;
      showScreen("screenTeacherRoom");
      renderTeacherDashboard();
      startTeacherPeer(roomCode);
    }

    function newRoomCode() {
      const code = String(Math.floor(1000 + Math.random() * 9000));
      localStorage.setItem(LS_KEYS.room, code);
      roomCode = code;
      document.getElementById("teacherRoomCodeDisplay").textContent = roomCode;
      document.getElementById("topbarRoleInfo").textContent = `Вчитель • Кімната уроку №${roomCode}`;
      if (peer) {
        try { peer.destroy(); } catch (e) {}
      }
      teacherConnections = {};
      lessonState.students.forEach(s => s.online = false);
      renderTeacherDashboard();
      startTeacherPeer(roomCode);
      showToast(`Створено новий код уроку: ${roomCode}`);
    }

    function startTeacherPeer(code) {
      setConnectionStatus("connecting", "Запуск кімнати...");
      const peerId = `ukr-7class-teacher-${code}`;
      peer = new Peer(peerId, { debug: 1 });

      peer.on("open", () => {
        setConnectionStatus("online", `Кімната ${code} активна`);
      });

      peer.on("connection", (conn) => {
        conn.on("data", (msg) => handleTeacherMessage(conn, msg));
        conn.on("close", () => {
          if (conn._studentId) {
            const st = lessonState.students.find(s => s.id === conn._studentId);
            if (st) st.online = false;
            delete teacherConnections[conn._studentId];
            renderTeacherDashboard();
            broadcastState();
          }
        });
      });

      peer.on("error", (err) => {
        console.warn("PeerJS teacher error:", err);
        setConnectionStatus("offline", "Помилка мережі — оновіть");
      });
    }

    function handleTeacherMessage(conn, msg) {
      if (!msg || !msg.type) return;

      // 1. Учень заходить на урок
      if (msg.type === "JOIN_STUDENT") {
        let student = null;
        if (msg.studentId) {
          student = lessonState.students.find(s => s.id === msg.studentId);
        }
        if (!student && msg.typedName) {
          const query = msg.typedName.trim().toLowerCase();
          student = lessonState.students.find(s => s.name.toLowerCase().includes(query));
        }

        if (!student) {
          conn.send({
            type: "JOIN_ERROR",
            message: "Прізвище не знайдено у списку 12 учнів. Перевірте написання або оберіть зі списку."
          });
          return;
        }

        conn._studentId = student.id;
        teacherConnections[student.id] = conn;
        student.online = true;

        conn.send({
          type: "JOIN_OK",
          studentId: student.id,
          studentName: student.name,
          state: getPublicState()
        });

        renderTeacherDashboard();
        broadcastState();
      }

      // 2. Учень обирає один із 10 варіантів
      if (msg.type === "CLAIM_VARIANT") {
        const { studentId, variantNum } = msg;
        if (lessonState.isSpinning) return;
        if (lessonState.activeWinnerId !== studentId) return;

        const student = lessonState.students.find(s => s.id === studentId);
        if (!student) return;

        const alreadyClaimed = lessonState.students.some(
          s => s.variant === variantNum && s.cycle === lessonState.allVariantsCycle
        );
        if (alreadyClaimed) {
          conn.send({ type: "TOAST", message: "Цей варіант щойно обрали! Оберіть інший." });
          return;
        }

        student.variant = variantNum;
        student.cycle = lessonState.allVariantsCycle;
        student.completed = false;
        lessonState.activeWinnerId = null;
        lessonState.solvingStudentId = student.id;
        lessonState.pickingNextStudentId = null;

        // Якщо всі 10 варіантів розібрали (для 11-го та 12-го учня відкриваємо 2-й цикл)
        const claimedInCycle = lessonState.students.filter(
          s => s.variant !== null && s.cycle === lessonState.allVariantsCycle
        ).length;
        if (claimedInCycle >= 10) {
          lessonState.allVariantsCycle += 1;
        }

        lessonState.lastBannerTitle = "Виконання завдання";
        lessonState.lastBannerText = `${student.name} → Варіант №${variantNum}`;
        lessonState.lastBannerSub = "Після виконання завдання учень натисне кнопку і вибере наступного!";

        saveTeacherStorage();
        renderTeacherDashboard();
        broadcastState();
      }

      // 3. Учень виконав завдання і натиснув "Завдання виконано — обрати наступного"
      if (msg.type === "FINISH_TASK") {
        const { studentId } = msg;
        if (lessonState.isSpinning) return;
        const student = lessonState.students.find(s => s.id === studentId);
        if (!student || student.variant === null) return;

        student.completed = true;
        if (lessonState.solvingStudentId === student.id) {
          lessonState.solvingStudentId = null;
        }

        const remaining = lessonState.students.filter(s => !s.drawn);
        if (remaining.length === 0) {
          // Усі 12 учнів завершили естафету!
          lessonState.pickingNextStudentId = null;
          lessonState.activeWinnerId = null;
          lessonState.lastBannerTitle = "Естафету завершено!";
          lessonState.lastBannerText = "🎉 Усі 12 учнів виконали завдання!";
          lessonState.lastBannerSub = "Чудова робота! Всі варіанти опрацьовано.";
        } else {
          lessonState.pickingNextStudentId = student.id;
          lessonState.lastBannerTitle = "Передача естафети";
          lessonState.lastBannerText = `${student.name} виконав(ла) завдання!`;
          lessonState.lastBannerSub = `${student.name} зараз обирає наступного учня...`;
        }

        saveTeacherStorage();
        renderTeacherDashboard();
        broadcastState();
      }

      // 4. Учень обирає наступного однокласника (конкретно зі списку або випадково)
      if (msg.type === "PICK_NEXT_STUDENT") {
        const { fromStudentId, nextStudentId } = msg;
        if (lessonState.isSpinning) return;
        if (lessonState.pickingNextStudentId !== fromStudentId) return;

        const fromStudent = lessonState.students.find(s => s.id === fromStudentId);
        const remaining = lessonState.students.filter(s => !s.drawn);

        if (remaining.length === 0) {
          lessonState.pickingNextStudentId = null;
          saveTeacherStorage();
          renderTeacherDashboard();
          broadcastState();
          return;
        }

        let nextStudent = null;
        if (nextStudentId) {
          nextStudent = remaining.find(s => s.id === nextStudentId);
        }
        if (!nextStudent) {
          // Випадковий вибір серед решти учнів
          nextStudent = remaining[Math.floor(Math.random() * remaining.length)];
        }

        if (fromStudent) {
          fromStudent.pickedNextName = nextStudent.name;
        }

        launchTurnForStudent(nextStudent, fromStudent ? fromStudent.name : null);
      }
    }

    // Спільний запуск ходу для обраного учня (від вчителя або по естафеті від попереднього учня)
    function launchTurnForStudent(winner, passedByName) {
      winner.drawn = true;
      lessonState.isSpinning = true;
      lessonState.activeWinnerId = winner.id;
      lessonState.solvingStudentId = null;
      lessonState.pickingNextStudentId = null;
      saveTeacherStorage();

      // Якщо учень обрав конкретного однокласника — коротка динамічна анімація передачі ходу;
      // якщо випадковий вибір — повна рулетка по списку
      const poolNames = lessonState.students.map(s => s.name);
      const steps = passedByName ? 14 : 26;
      const sequence = [];
      for (let i = 0; i < steps - 1; i++) {
        let randomName = poolNames[Math.floor(Math.random() * poolNames.length)];
        if (i > 0 && randomName === sequence[i - 1]) {
          randomName = poolNames[(poolNames.indexOf(randomName) + 1) % poolNames.length];
        }
        sequence.push(randomName);
      }
      sequence.push(winner.name);

      broadcastRaw({
        type: "START_SPIN",
        winnerId: winner.id,
        winnerName: winner.name,
        passedByName: passedByName,
        sequence: sequence
      });

      document.getElementById("btnTeacherStart").disabled = true;
      runFlipAnimation({
        windowEl: document.getElementById("teacherRouletteWindow"),
        textEl: document.getElementById("teacherRouletteText"),
        labelEl: document.getElementById("teacherRouletteLabel"),
        subEl: document.getElementById("teacherRouletteSub"),
        sequence: sequence,
        onComplete: () => {
          lessonState.isSpinning = false;
          lessonState.lastBannerTitle = passedByName
            ? `Естафета від: ${passedByName}`
            : "Обрано учня!";
          lessonState.lastBannerText = winner.name;
          lessonState.lastBannerSub = `${winner.name} обирає один із 10 варіантів завдань...`;
          saveTeacherStorage();
          document.getElementById("btnTeacherStart").disabled = false;
          renderTeacherDashboard();
          broadcastState();
        }
      });
    }

    function getPublicState() {
      return {
        students: lessonState.students,
        tasks: lessonState.tasks,
        activeWinnerId: lessonState.activeWinnerId,
        solvingStudentId: lessonState.solvingStudentId,
        pickingNextStudentId: lessonState.pickingNextStudentId,
        lastBannerTitle: lessonState.lastBannerTitle,
        lastBannerText: lessonState.lastBannerText,
        lastBannerSub: lessonState.lastBannerSub,
        isSpinning: lessonState.isSpinning,
        allVariantsCycle: lessonState.allVariantsCycle
      };
    }

    function broadcastState() {
      const payload = { type: "SYNC_STATE", state: getPublicState() };
      Object.values(teacherConnections).forEach(conn => {
        if (conn && conn.open) {
          try { conn.send(payload); } catch (e) {}
        }
      });
    }

    function broadcastRaw(payload) {
      Object.values(teacherConnections).forEach(conn => {
        if (conn && conn.open) {
          try { conn.send(payload); } catch (e) {}
        }
      });
    }

    // Запуск жеребкування вчителем ("СТАРТ")
    function teacherStartDraw() {
      if (lessonState.isSpinning) return;

      // Якщо зараз хтось виконує або обирає наступного — попереджаємо вчителя, що це примусовий перехід
      if (lessonState.solvingStudentId || lessonState.pickingNextStudentId) {
        const busyId = lessonState.solvingStudentId || lessonState.pickingNextStudentId;
        const busySt = lessonState.students.find(s => s.id === busyId);
        if (busySt) {
          const ok = confirm(
            `Зараз хід у учня: ${busySt.name}.
Позначити його завдання як виконане та запустити вибір наступного учня?`
          );
          if (!ok) return;
          busySt.completed = true;
          lessonState.solvingStudentId = null;
          lessonState.pickingNextStudentId = null;
        }
      }

      const onlyOnline = document.getElementById("chkOnlyOnline").checked;
      let candidates = lessonState.students.filter(s => !s.drawn);
      if (onlyOnline) {
        candidates = candidates.filter(s => s.online);
      }

      if (candidates.length === 0) {
        if (onlyOnline) {
          showToast("Немає вільних підключених учнів. Зніміть галочку або скиньте вибір.");
        } else {
          showToast("Усі 12 учнів вже випадали! Натисніть «Скинути вибір» для нового кола.");
        }
        return;
      }

      const winner = candidates[Math.floor(Math.random() * candidates.length)];
      launchTurnForStudent(winner, null);
    }

    // Вчитель може вручну передати хід конкретному учневі зі списку
    function teacherHandTurnTo(studentId) {
      if (lessonState.isSpinning) return;
      const target = lessonState.students.find(s => s.id === studentId);
      if (!target) return;

      if (lessonState.solvingStudentId) {
        const prev = lessonState.students.find(s => s.id === lessonState.solvingStudentId);
        if (prev) prev.completed = true;
      }
      launchTurnForStudent(target, "Вчитель");
    }

    // Спільна функція анімації перелистування ("перелистується вибір")
    function runFlipAnimation({ windowEl, textEl, labelEl, subEl, sequence, onComplete }) {
      clearTimeout(spinTimer);
      windowEl.classList.remove("winner", "relay");
      windowEl.classList.add("spinning");
      labelEl.textContent = "Перелистуємо список учнів...";
      subEl.textContent = "Визначається учень, який виконуватиме завдання...";

      let idx = 0;
      const total = sequence.length;

      function nextStep() {
        if (idx >= total) {
          windowEl.classList.remove("spinning");
          windowEl.classList.add("winner");
          playWinChime();
          if (onComplete) onComplete();
          return;
        }

        textEl.textContent = sequence[idx];
        textEl.classList.remove("flip-anim");
        void textEl.offsetWidth;
        textEl.classList.add("flip-anim");
        playTick(440 + idx * 10, 0.025);

        const progress = idx / total;
        const delay = Math.round(55 + Math.pow(progress, 2.5) * 260);
        idx++;
        spinTimer = setTimeout(nextStep, delay);
      }

      nextStep();
    }

    function renderTeacherDashboard() {
      const onlineCount = lessonState.students.filter(s => s.online).length;
      document.getElementById("teacherOnlineCount").textContent = onlineCount;

      // Оновлюємо верхній банер статусу вчителя, якщо не крутиться барабан
      if (!lessonState.isSpinning && lessonState.lastBannerText) {
        const winEl = document.getElementById("teacherRouletteWindow");
        winEl.classList.remove("spinning");
        winEl.classList.toggle("relay", Boolean(lessonState.pickingNextStudentId));
        winEl.classList.toggle("winner", !lessonState.pickingNextStudentId);
        document.getElementById("teacherRouletteLabel").textContent =
          lessonState.lastBannerTitle || "Естафета 7-7 класу";
        document.getElementById("teacherRouletteText").textContent = lessonState.lastBannerText;
        document.getElementById("teacherRouletteSub").textContent = lessonState.lastBannerSub || "";
      }

      // Список 12 учнів
      const rosterEl = document.getElementById("teacherRosterList");
      rosterEl.innerHTML = lessonState.students.map(s => {
        let itemClass = "roster-item";
        if (s.online) itemClass += " online";
        if (s.completed) itemClass += " done";
        else if (lessonState.pickingNextStudentId === s.id) itemClass += " picking";
        else if (lessonState.solvingStudentId === s.id) itemClass += " solving";

        let badgeHtml = `<span class="badge">Очікує</span>`;
        if (lessonState.pickingNextStudentId === s.id) {
          badgeHtml = `<span class="badge purple">Обирає наступного...</span>`;
        } else if (s.completed && s.variant !== null) {
          badgeHtml = `<span class="badge green">Виконав (В-${s.variant})</span>`;
        } else if (lessonState.solvingStudentId === s.id && s.variant !== null) {
          badgeHtml = `<span class="badge blue">Виконує В-${s.variant}</span>`;
        } else if (lessonState.activeWinnerId === s.id) {
          badgeHtml = `<span class="badge amber">Обирає варіант...</span>`;
        } else if (s.drawn) {
          badgeHtml = `<span class="badge amber">Випав</span>`;
        }

        const canHandTurn = !s.drawn && !lessonState.isSpinning;

        return `
          <div class="${itemClass}">
            <div class="roster-left">
              <span class="dot-online ${s.online ? "active" : ""}" title="${s.online ? "Онлайн з телефону" : "Не підключено"}"></span>
              <span>${s.id}. ${s.name}</span>
            </div>
            <div style="display:flex; align-items:center; gap:5px; flex-shrink:0;">
              ${badgeHtml}
              ${canHandTurn ? `<button class="btn btn-outline btn-xs" title="Передати хід цьому учню" onclick="teacherHandTurnTo(${s.id})">▶</button>` : ""}
            </div>
          </div>
        `;
      }).join("");

      // Сітка 10 варіантів у вчителя
      const vGrid = document.getElementById("teacherVariantsGrid");
      vGrid.innerHTML = lessonState.tasks.map(t => {
        const owner = lessonState.students.find(
          s => s.variant === t.num && s.cycle === lessonState.allVariantsCycle
        );
        return `
          <div class="variant-card ${owner ? "claimed" : ""}">
            <div class="v-num">Варіант ${t.num}</div>
            <div class="v-status">${owner ? `🔒 ${owner.name}` : "Вільний"}</div>
          </div>
        `;
      }).join("");
    }

    function teacherResetRound() {
      if (!confirm("Скинути результати естафети та звільнити всі 10 варіантів для нового уроку?")) return;
      lessonState.students.forEach(s => {
        s.drawn = false;
        s.variant = null;
        s.cycle = null;
        s.completed = false;
        s.pickedNextName = null;
      });
      lessonState.activeWinnerId = null;
      lessonState.solvingStudentId = null;
      lessonState.pickingNextStudentId = null;
      lessonState.lastBannerTitle = null;
      lessonState.lastBannerText = null;
      lessonState.lastBannerSub = null;
      lessonState.isSpinning = false;
      lessonState.allVariantsCycle = 1;
      saveTeacherStorage();
      renderTeacherDashboard();
      broadcastState();
      document.getElementById("teacherRouletteWindow").classList.remove("winner", "spinning", "relay");
      document.getElementById("teacherRouletteLabel").textContent = "Естафета 7-7 класу";
      document.getElementById("teacherRouletteText").textContent = "Натисніть «СТАРТ»";
      document.getElementById("teacherRouletteSub").innerHTML =
        `Підключено учнів: <strong id="teacherOnlineCount">${lessonState.students.filter(s => s.online).length}</strong> із 12`;
      showToast("Результати скинуто!");
    }

    function copyInviteLink() {
      const baseUrl = window.location.href.split("?")[0].split("#")[0];
      const inviteUrl = `${baseUrl}?room=${roomCode}`;
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(inviteUrl).then(() => {
          showToast("Посилання скопійовано! Надішліть його учням у чат.");
        }).catch(() => {
          prompt("Скопіюйте це посилання для учнів:", inviteUrl);
        });
      } else {
        prompt("Скопіюйте це посилання для учнів:", inviteUrl);
      }
    }

    // Редагування списку 12 учнів
    function openEditStudentsModal() {
      document.getElementById("textareaStudents").value =
        lessonState.students.map(s => s.name).join("
");
      document.getElementById("modalEditStudents").classList.add("active");
    }

    function saveStudentsList() {
      const lines = document.getElementById("textareaStudents").value
        .split("
")
        .map(l => l.trim())
        .filter(Boolean);

      if (lines.length === 0) {
        alert("Список не може бути порожнім.");
        return;
      }

      const updated = [];
      for (let i = 0; i < 12; i++) {
        const old = lessonState.students[i] || {
          id: i + 1, online: false, drawn: false, variant: null, cycle: null, completed: false, pickedNextName: null
        };
        updated.push({
          ...old,
          id: i + 1,
          name: lines[i] || `Учень №${i + 1}`
        });
      }
      lessonState.students = updated;
      saveTeacherStorage();
      renderTeacherDashboard();
      broadcastState();
      closeModal("modalEditStudents");
      showToast("Список 12 учнів оновлено!");
    }

    // Редагування 10 завдань
    function openEditTasksModal() {
      const box = document.getElementById("tasksEditorContainer");
      box.innerHTML = lessonState.tasks.map(t => `
        <div style="margin-bottom:10px;">
          <label class="field-label">Варіант №${t.num}</label>
          <textarea id="taskEdit_${t.num}" rows="4">${t.text}</textarea>
        </div>
      `).join("");
      document.getElementById("modalEditTasks").classList.add("active");
    }

    function saveTasksList() {
      lessonState.tasks = lessonState.tasks.map(t => ({
        num: t.num,
        text: document.getElementById(`taskEdit_${t.num}`).value.trim() || `Варіант №${t.num}`
      }));
      saveTeacherStorage();
      renderTeacherDashboard();
      broadcastState();
      closeModal("modalEditTasks");
      showToast("Завдання збережено та оновлено в учнів!");
    }

    function openChangePinModal() {
      document.getElementById("newPinInput").value = localStorage.getItem(LS_KEYS.pin) || "7777";
      document.getElementById("modalChangePin").classList.add("active");
    }

    function saveNewPin() {
      const val = document.getElementById("newPinInput").value.trim();
      if (val.length < 4) {
        alert("Введіть код довжиною щонайменше 4 символи.");
        return;
      }
      localStorage.setItem(LS_KEYS.pin, val);
      closeModal("modalChangePin");
      showToast(`Новий PIN вчителя збережено: ${val}`);
    }

    function closeModal(id) {
      document.getElementById(id).classList.remove("active");
    }

    function exportResultsCSV() {
      const rows = [
        ["№", "Прізвище та ім'я учня", "Обраний варіант", "Статус", "Кому передав хід", "Текст завдання"].join(";")
      ];
      lessonState.students.forEach(s => {
        const taskObj = lessonState.tasks.find(t => t.num === s.variant);
        rows.push([
          s.id,
          `"${s.name.replace(/"/g, '""')}"`,
          s.variant ? `Варіант ${s.variant}` : "Не обрано",
          s.completed ? "Виконано" : (s.variant ? "Виконує" : "Очікує"),
          `"${(s.pickedNextName || "").replace(/"/g, '""')}"`,
          `"${(taskObj ? taskObj.text : "").replace(/"/g, '""')}"`
        ].join(";"));
      });
      const blob = new Blob(["﻿" + rows.join("
")], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `estafeta_7-7klas_kimnata_${roomCode}.csv`;
      a.click();
      URL.revokeObjectURL(url);
    }

    // =========================================================
    // 4. ЛОГІКА УЧНЯ (CLIENT НА ТЕЛЕФОНІ)
    // =========================================================
    function renderStudentChips() {
      const container = document.getElementById("studentChipsContainer");
      const query = document.getElementById("studentNameInput").value.trim().toLowerCase();
      const filtered = lessonState.students.filter(s =>
        s.name.toLowerCase().includes(query)
      );

      container.innerHTML = filtered.map(s => `
        <button
          type="button"
          class="name-chip ${selectedChipStudentId === s.id ? "selected" : ""}"
          onclick="selectStudentChip(${s.id}, '${s.name.replace(/'/g, "\'")}')"
        >
          ${s.name}
        </button>
      `).join("");
    }

    function filterStudentChips() {
      selectedChipStudentId = null;
      renderStudentChips();
    }

    function selectStudentChip(id, name) {
      selectedChipStudentId = id;
      document.getElementById("studentNameInput").value = name;
      renderStudentChips();
    }

    function joinAsStudent() {
      const code = document.getElementById("studentRoomInput").value.trim();
      const typedName = document.getElementById("studentNameInput").value.trim();
      const errEl = document.getElementById("studentLoginError");

      if (!/^\d{4}$/.test(code)) {
        errEl.textContent = "Введіть коректний 4-значний код уроку від вчителя.";
        errEl.style.display = "block";
        return;
      }
      if (!typedName && !selectedChipStudentId) {
        errEl.textContent = "Напишіть або оберіть своє прізвище зі списку.";
        errEl.style.display = "block";
        return;
      }

      errEl.style.display = "none";
      roomCode = code;
      connectStudentToTeacher(code, selectedChipStudentId, typedName);
    }

    function connectStudentToTeacher(code, studentId, typedName) {
      setConnectionStatus("connecting", "Підключення до вчителя...");
      if (peer) {
        try { peer.destroy(); } catch (e) {}
      }

      peer = new Peer({ debug: 1 });

      peer.on("open", () => {
        const teacherPeerId = `ukr-7class-teacher-${code}`;
        studentConn = peer.connect(teacherPeerId, { reliable: true });

        studentConn.on("open", () => {
          studentConn.send({
            type: "JOIN_STUDENT",
            studentId: studentId,
            typedName: typedName
          });
        });

        studentConn.on("data", (msg) => handleStudentMessage(msg));

        studentConn.on("close", () => {
          setConnectionStatus("offline", "Зв'язок перервано — перепідключення...");
          clearTimeout(reconnectTimer);
          reconnectTimer = setTimeout(() => {
            if (currentRole === "student" && myStudentId) {
              connectStudentToTeacher(roomCode, myStudentId, typedName);
            }
          }, 3000);
        });
      });

      peer.on("error", (err) => {
        console.warn("Student Peer error:", err);
        setConnectionStatus("offline", "Не вдалося знайти кімнату");
        const errEl = document.getElementById("studentLoginError");
        errEl.textContent = "Кімнату вчителя не знайдено. Перевірте 4-значний код уроку.";
        errEl.style.display = "block";
      });
    }

    function handleStudentMessage(msg) {
      if (!msg || !msg.type) return;

      if (msg.type === "JOIN_ERROR") {
        const errEl = document.getElementById("studentLoginError");
        errEl.textContent = msg.message;
        errEl.style.display = "block";
        setConnectionStatus("offline", "Помилка входу");
        return;
      }

      if (msg.type === "JOIN_OK") {
        myStudentId = msg.studentId;
        lessonState = msg.state;
        setConnectionStatus("online", "На уроці (онлайн)");
        document.getElementById("topbarRoleInfo").textContent = `Учень: ${msg.studentName}`;
        showScreen("screenStudentRoom");
        renderStudentView();
        return;
      }

      if (msg.type === "SYNC_STATE") {
        lessonState = msg.state;
        if (!lessonState.isSpinning) {
          renderStudentView();
        }
        return;
      }

      if (msg.type === "START_SPIN") {
        lessonState.isSpinning = true;
        lessonState.activeWinnerId = msg.winnerId;
        lessonState.pickingNextStudentId = null;

        runFlipAnimation({
          windowEl: document.getElementById("studentRouletteWindow"),
          textEl: document.getElementById("studentRouletteText"),
          labelEl: document.getElementById("studentRouletteLabel"),
          subEl: document.getElementById("studentRouletteSub"),
          sequence: msg.sequence,
          onComplete: () => {
            lessonState.isSpinning = false;
            renderStudentView();
          }
        });
        return;
      }

      if (msg.type === "TOAST") {
        showToast(msg.message);
      }
    }

    function renderStudentView() {
      const me = lessonState.students.find(s => s.id === myStudentId);
      const activeWinner = lessonState.students.find(s => s.id === lessonState.activeWinnerId);
      const solvingStudent = lessonState.students.find(s => s.id === lessonState.solvingStudentId);
      const pickingStudent = lessonState.students.find(s => s.id === lessonState.pickingNextStudentId);

      const isMyTurnToPickVariant = (lessonState.activeWinnerId === myStudentId);
      const isMyTurnToPickNext = (lessonState.pickingNextStudentId === myStudentId);

      // 1. Панель вибору наступного учня (якщо САМЕ Я щойно виконав завдання)
      const relayBox = document.getElementById("studentRelayPickerBox");
      if (isMyTurnToPickNext) {
        const remaining = lessonState.students.filter(s => !s.drawn && s.id !== myStudentId);
        if (remaining.length > 0) {
          relayBox.style.display = "block";
          const candGrid = document.getElementById("studentRelayCandidatesGrid");
          candGrid.innerHTML = remaining.map(s => `
            <button type="button" class="relay-candidate-btn" onclick="studentPickNext(${s.id})">
              <span>${s.name}</span>
              ${s.online ? `<span class="online-tag">● онлайн</span>` : `<span style="font-size:0.72rem; color:#64748b;">у класі</span>`}
            </button>
          `).join("");
        } else {
          relayBox.style.display = "none";
        }
      } else {
        relayBox.style.display = "none";
      }

      // 2. Закріплене завдання учня (якщо він уже обрав свій варіант)
      const myTaskBox = document.getElementById("studentMyTaskBox");
      const finishArea = document.getElementById("studentFinishActionArea");
      if (me && me.variant !== null) {
        const taskObj = lessonState.tasks.find(t => t.num === me.variant);
        myTaskBox.style.display = "block";
        document.getElementById("studentMyTaskTitle").textContent = me.completed
          ? `✅ Виконано • Варіант №${me.variant}`
          : `📝 Твій обраний варіант: Варіант №${me.variant}`;
        document.getElementById("studentMyTaskText").textContent =
          taskObj ? taskObj.text : `Завдання до варіанта №${me.variant}`;

        if (!me.completed) {
          finishArea.style.display = "block";
        } else {
          finishArea.style.display = "none";
        }
      } else {
        myTaskBox.style.display = "none";
      }

      // 3. Вікно статусу естафети / барабана
      const winEl = document.getElementById("studentRouletteWindow");
      const textEl = document.getElementById("studentRouletteText");
      const labelEl = document.getElementById("studentRouletteLabel");
      const subEl = document.getElementById("studentRouletteSub");

      winEl.classList.remove("spinning", "winner", "relay");

      if (activeWinner) {
        winEl.classList.add("winner");
        textEl.textContent = activeWinner.name;
        if (isMyTurnToPickVariant) {
          labelEl.textContent = "🎉 ХІД ПЕРЕЙШОВ ДО ТЕБЕ!";
          subEl.innerHTML = "<strong>Натисни на один із вільних варіантів нижче (1–10)!</strong>";
        } else {
          labelEl.textContent = "Вибір варіанта";
          subEl.textContent = `Очікуємо, поки ${activeWinner.name} обере варіант завдання...`;
        }
      } else if (pickingStudent) {
        winEl.classList.add("relay");
        textEl.textContent = `${pickingStudent.name} обирає наступного...`;
        if (isMyTurnToPickNext) {
          labelEl.textContent = "🤝 ТВОЯ ЧЕРГА ПЕРЕДАТИ ЕСТАФЕТУ";
          subEl.innerHTML = "<strong>Обери однокласника у фіолетовій рамці вище!</strong>";
        } else {
          labelEl.textContent = "Передача естафети";
          subEl.textContent = `${pickingStudent.name} виконав(ла) завдання і зараз обере, хто працюватиме далі.`;
        }
      } else if (solvingStudent) {
        winEl.classList.add("winner");
        textEl.textContent = `${solvingStudent.name} → Варіант №${solvingStudent.variant}`;
        if (solvingStudent.id === myStudentId) {
          labelEl.textContent = "✍️ ТИ ВИКОНУЄШ ЗАВДАННЯ";
          subEl.innerHTML = "Розв’яжи приклади в зошиті та натисни <strong>«✅ Завдання виконано»</strong>!";
        } else {
          labelEl.textContent = "Виконання завдання";
          subEl.textContent = `Після виконання завдання ${solvingStudent.name} обере наступного учня.`;
        }
      } else if (lessonState.lastBannerText) {
        winEl.classList.add("winner");
        labelEl.textContent = lessonState.lastBannerTitle || "Естафета 7-7 класу";
        textEl.textContent = lessonState.lastBannerText;
        subEl.textContent = lessonState.lastBannerSub || "";
      } else {
        labelEl.textContent = "Очікування старту";
        textEl.textContent = me ? `Ти в списку: ${me.name}` : "Готові до старту!";
        subEl.textContent = "Коли вчитель натисне «Старт», почнеться естафета завдань.";
      }

      // 4. Сітка 10 варіантів завдань
      const claimedCount = lessonState.students.filter(
        s => s.variant !== null && s.cycle === lessonState.allVariantsCycle
      ).length;
      document.getElementById("studentVariantsLeftBadge").textContent =
        `Вільно: ${10 - claimedCount} / 10`;

      const hintEl = document.getElementById("studentVariantsHint");
      if (isMyTurnToPickVariant) {
        hintEl.innerHTML = "<strong style='color:#1d4ed8;'>Твоя черга! Обери будь-який вільний варіант завдання:</strong>";
      } else {
        hintEl.textContent = "Вибір варіанта відкриється на твоєму телефоні, коли тобі передадуть хід.";
      }

      const gridEl = document.getElementById("studentVariantsGrid");
      gridEl.innerHTML = lessonState.tasks.map(t => {
        const owner = lessonState.students.find(
          s => s.variant === t.num && s.cycle === lessonState.allVariantsCycle
        );
        const isMine = me && me.variant === t.num;
        const canSelect = isMyTurnToPickVariant && !owner;

        let cardClass = "variant-card";
        let statusText = "Вільний";
        if (isMine) {
          cardClass += " mine";
          statusText = "✅ Твій варіант";
        } else if (owner) {
          cardClass += " claimed";
          statusText = `🔒 ${owner.name}`;
        } else if (canSelect) {
          cardClass += " selectable";
          statusText = "Натисни, щоб обрати";
        }

        return `
          <div class="${cardClass}" ${canSelect ? `onclick="studentPickVariant(${t.num})"` : ""}>
            <div class="v-num">Варіант ${t.num}</div>
            <div class="v-status">${statusText}</div>
          </div>
        `;
      }).join("");
    }

    function studentPickVariant(variantNum) {
      if (lessonState.activeWinnerId !== myStudentId) return;
      if (!studentConn || !studentConn.open) {
        showToast("Немає зв'язку з вчителем. Зачекайте секунду...");
        return;
      }
      studentConn.send({
        type: "CLAIM_VARIANT",
        studentId: myStudentId,
        variantNum: variantNum
      });
      playWinChime();
    }

    function studentFinishTask() {
      if (!myStudentId) return;
      if (!studentConn || !studentConn.open) {
        showToast("Немає зв'язку з вчителем. Зачекайте секунду...");
        return;
      }
      studentConn.send({
        type: "FINISH_TASK",
        studentId: myStudentId
      });
      playWinChime();
    }

    function studentPickNext(nextStudentId) {
      if (lessonState.pickingNextStudentId !== myStudentId) return;
      if (!studentConn || !studentConn.open) {
        showToast("Немає зв'язку з вчителем. Зачекайте секунду...");
        return;
      }
      studentConn.send({
        type: "PICK_NEXT_STUDENT",
        fromStudentId: myStudentId,
        nextStudentId: nextStudentId
      });
    }

    function leaveStudentRoom() {
      myStudentId = null;
      if (peer) {
        try { peer.destroy(); } catch (e) {}
      }
      setConnectionStatus("offline", "Відключено");
      showScreen("screenStudentLogin");
    }
  </script>
</body>
</html>
