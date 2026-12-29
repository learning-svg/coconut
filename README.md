<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>椰菲英文 - 專屬學習儀表板</title>
    <script charset="utf-8" src="https://static.line-scdn.net/liff/edge/2/sdk.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>

    <meta name="color-scheme" content="light only">
    <meta name="supported-color-schemes" content="light">
    <style>
      :root{
        color-scheme: light only;
        --coffee:#6F4E37; --coffee-deep:#4A3221; --coffee-light:#A67B5B;
        --cream:#FDFBF6; --paper:#FAF8F5;
        --blush:#4A6B3F; --accent:#6B8257; --leaf:#5F7A4A;
        /* 👑 2026-12-28：主色改為咖米綠。警示與連結保留暖色，避免全綠之後失去提醒感 */
        --warn:#C2673F; --warn-bg:#FBF0E4; --warn-text:#7A4A2B;
        --line:#DCCFC0; --text-soft:#8A7A68; --star:#F5C542;
        --primary-color:#D97B54; --border-color:#DCCFC0;
      }
      @media (prefers-color-scheme: dark){ :root{ color-scheme: light only; } }
      html{ background:#FDFBF6 !important; -webkit-text-size-adjust:100%; forced-color-adjust:none; }
      *{ box-sizing:border-box; margin:0; padding:0; forced-color-adjust:none; -webkit-print-color-adjust:exact; print-color-adjust:exact; }
      body{ font-family:-apple-system,BlinkMacSystemFont,"PingFang TC","Helvetica Neue","Microsoft JhengHei",sans-serif; background:#FDFBF6 !important; color:var(--coffee-deep); padding:0 0 40px; -webkit-font-smoothing:antialiased; min-height:100vh; }

      /* 載入畫面 */
      #loading-screen{ position:fixed; inset:0; background:#FDFBF6; display:flex; flex-direction:column; align-items:center; z-index:9999; overflow:hidden; }
      .skl{ background:linear-gradient(90deg, #EFE9DF 25%, #F7F3EC 50%, #EFE9DF 75%); background-size:200% 100%; border-radius:8px; animation:skl-shine 1.3s ease-in-out infinite; }
      .skl-card{ background:#FDFBF6; border:2px solid var(--line); border-radius:16px; padding:20px; margin-bottom:16px; }
      @keyframes skl-shine{ 0%{ background-position:200% 0; } 100%{ background-position:-200% 0; } }
      #loading-text{ color:var(--text-soft); font-size:14px; }
      .spinner{ width:40px; height:40px; border:3px solid var(--line); border-top-color:var(--coffee); border-radius:50%; animation:spin 1s linear infinite; margin-bottom:15px; }
      #loading-text{ color:var(--text-soft); font-size:14px; }
      @keyframes spin{ to{ transform:rotate(360deg); } }

      /* 分頁 (檔案夾效果) */
      .header{ background:#FDFBF6; padding-top:14px; position:sticky; top:0; z-index:100; }
      .tabs-container{ display:flex; gap:6px; overflow-x:auto; padding:0 18px; scrollbar-width:none; border-bottom:1.5px solid var(--coffee-light); }
      .tabs-container::-webkit-scrollbar{ display:none; }
      .tab{ font-family:-apple-system,BlinkMacSystemFont,"PingFang TC","Helvetica Neue","Microsoft JhengHei",sans-serif; font-weight:600; font-size:15px; padding:11px 22px 12px; border-radius:14px 14px 0 0; white-space:nowrap; color:var(--text-soft); cursor:pointer; border:1.5px solid transparent; border-bottom:none; }
      .tab.active{ color:var(--coffee-deep); border-color:var(--coffee-light); background:#FDFBF6; margin-bottom:-1.5px; }

      .content-container{ padding:20px 18px; }

      /* 學生標題 + 堂數膠囊 */
      .student-summary{ text-align:center; margin-bottom:20px; }
      .student-summary h2{ font-family:-apple-system,BlinkMacSystemFont,"PingFang TC","Helvetica Neue","Microsoft JhengHei",sans-serif; font-weight:700; font-size:24px; color:var(--coffee-deep); margin-bottom:10px; }
      .badge-pill{ display:inline-flex; align-items:center; gap:8px; background:#FDFBF6; border:2px solid var(--coffee); border-radius:22px; padding:6px 18px; font-size:14px; font-weight:700; color:var(--coffee-deep); }

      /* 卡片 */
      .card{ background:#FDFBF6; border-radius:16px; padding:20px; margin-bottom:16px; border:2px solid var(--coffee); }
      .card-title{ font-family:-apple-system,BlinkMacSystemFont,"PingFang TC","Helvetica Neue","Microsoft JhengHei",sans-serif; font-weight:700; font-size:17px; color:var(--coffee-deep); margin-bottom:14px; }

      /* 箭頭切換 */
      .prog-arrow{ width:30px; height:30px; border-radius:50%; border:2px solid var(--coffee); color:var(--coffee); display:flex; align-items:center; justify-content:center; font-size:16px; font-weight:700; cursor:pointer; background:#FDFBF6; user-select:none; }
      .prog-arrow.off{ border-color:var(--line); color:var(--line); }

      .material-text{ font-size:15px; font-weight:700; color:var(--coffee-deep); margin-bottom:10px; line-height:1.5; }
      #class-date-row{ font-weight:500 !important; color:var(--text-soft) !important; font-size:13px !important; }

      /* 回饋泡泡 */
      .feedback-bubble{ background:var(--paper); border-radius:6px 16px 16px 16px; padding:14px 16px; border:1.5px solid var(--line); margin-top:6px; }

      /* 作業 */
      .homework-box{ display:flex; align-items:center; gap:10px; margin-top:16px; padding-top:16px; border-top:1.5px dashed var(--line); }
      .hw-badge{ background:var(--blush); color:#fff; font-size:12px; font-weight:700; padding:6px 12px; border-radius:10px; white-space:nowrap; }
      .hw-content{ font-size:14px; line-height:1.5; word-break:break-word; }
      .hw-content a{ color:var(--warn); font-weight:700; text-decoration:underline; }

      /* 課表列 */
      .class-item{ display:flex; justify-content:space-between; align-items:center; padding:14px 0; border-bottom:1.5px solid var(--line); }
      .class-item:last-child{ border-bottom:none; }
      .class-info{ display:flex; flex-direction:column; gap:3px; }
      .class-date{ font-family:-apple-system,BlinkMacSystemFont,"PingFang TC","Helvetica Neue","Microsoft JhengHei",sans-serif; font-weight:600; font-size:16px; color:var(--coffee-deep); }
      .class-type{ font-size:12px; color:var(--text-soft); }

      /* 按鈕 */
      .btn-cancel{ background:#FDFBF6; border:2px solid var(--coffee); color:var(--coffee); padding:8px 16px; border-radius:12px; font-weight:700; font-size:13px; cursor:pointer; white-space:nowrap; font-family:-apple-system,BlinkMacSystemFont,"PingFang TC","Helvetica Neue","Microsoft JhengHei",sans-serif; }
      .btn-cancel:active{ background:var(--paper); }
      .btn-cancel:disabled{ background:var(--paper); border-color:var(--line); color:var(--text-soft); cursor:not-allowed; }

      /* 星星鼓勵條 */
      .cheer{ display:flex; align-items:center; gap:12px; background:#FDFBF6; border:2px solid var(--coffee); border-radius:16px; padding:14px 18px; margin-bottom:16px; }
      .cheer .star{ font-size:22px; color:var(--star); flex-shrink:0; line-height:1; }
      .cheer .cheer-text{ flex:1; text-align:center; }
      .cheer .en{ font-family:-apple-system,BlinkMacSystemFont,"PingFang TC","Helvetica Neue","Microsoft JhengHei",sans-serif; font-weight:700; font-size:15px; color:var(--coffee); }
      .cheer .zh{ font-size:12px; color:var(--text-soft); margin-top:3px; }

      /* 品牌條 */
      .brand-bar{ padding:16px 18px 4px; }
      .brand-name{ font-family:-apple-system,BlinkMacSystemFont,"PingFang TC","Helvetica Neue","Microsoft JhengHei",sans-serif; font-weight:700; font-size:18px; color:var(--coffee-deep); }
      .brand-sub{ font-size:11px; color:var(--text-soft); margin-top:-2px; }

      /* 特殊頁面 (email/價格/預約/退費) 共用 */
      .sv-wrap{ padding:24px 18px; }
      .sv-center{ text-align:center; padding:50px 24px; color:var(--text-soft); }
      .sv-emoji{ font-size:44px; margin-bottom:14px; }
      .sv-title{ font-family:-apple-system,BlinkMacSystemFont,"PingFang TC","Helvetica Neue","Microsoft JhengHei",sans-serif; font-size:18px; font-weight:700; color:var(--coffee-deep); margin-bottom:8px; }
      .sv-sub{ font-size:14px; color:var(--text-soft); line-height:1.5; }
      .sv-input{ width:100%; border:2px solid var(--coffee); border-radius:12px; padding:12px; font-size:15px; margin-bottom:14px; background:#FDFBF6; color:var(--coffee-deep); font-family:-apple-system,BlinkMacSystemFont,"PingFang TC","Helvetica Neue","Microsoft JhengHei",sans-serif; }
      .sv-btn{ width:100%; background:var(--blush); color:#fff; border:none; border-radius:12px; padding:13px; font-size:16px; font-weight:700; cursor:pointer; font-family:-apple-system,BlinkMacSystemFont,"PingFang TC","Helvetica Neue","Microsoft JhengHei",sans-serif; }
      .price-card{ background:#FDFBF6; border:2px solid var(--coffee); border-radius:16px; padding:18px; margin-bottom:20px; }
      .price-row{ display:flex; justify-content:space-between; align-items:center; padding:11px 0; border-bottom:1.5px solid var(--line); }
      .price-row:last-child{ border-bottom:none; }
      .price-name{ font-size:15px; font-weight:600; color:var(--coffee-deep); }
      .price-val{ font-size:15px; color:var(--blush); font-weight:700; }
      .sv-section-title{ text-align:center; font-family:-apple-system,BlinkMacSystemFont,"PingFang TC","Helvetica Neue","Microsoft JhengHei",sans-serif; font-size:20px; font-weight:700; color:var(--coffee-deep); margin-bottom:16px; }
    </style>
</head>
<body>

    <div id="loading-screen">
        <div class="brand-bar" style="width:100%; max-width:500px;">
            <div class="brand-name">Coconut English</div>
            <div class="brand-sub">椰菲英文 · 專屬學習區</div>
        </div>
        <div style="width:100%; max-width:500px; padding:20px 18px;">
            <div style="text-align:center; margin-bottom:20px;">
                <div class="skl" style="width:120px; height:26px; margin:0 auto 12px;"></div>
                <div class="skl" style="width:200px; height:36px; margin:0 auto; border-radius:22px;"></div>
            </div>
            <div class="skl-card"><div class="skl" style="width:60%; height:18px; margin-bottom:12px;"></div><div class="skl" style="width:90%; height:14px; margin-bottom:8px;"></div><div class="skl" style="width:80%; height:14px;"></div></div>
            <div class="skl-card"><div class="skl" style="width:50%; height:18px; margin-bottom:12px;"></div><div class="skl" style="width:100%; height:14px; margin-bottom:8px;"></div><div class="skl" style="width:70%; height:14px;"></div></div>
        </div>
    </div>

    <!-- 特殊畫面容器 (email註冊 / 價格優惠 / 預約體驗 / 退費擋) -->
    <div id="special-view" style="display:none;"></div>

    <div class="brand-bar" id="brand-bar" style="display:none;">
        <div class="brand-name">Coconut English</div>
        <div class="brand-sub">椰菲英文 · 專屬學習區</div>
    </div>

    <div class="header" id="header" style="display: none;"><div class="tabs-container" id="tabs-container"></div></div>

    <!-- 價格優惠 / 課程須知 分頁的內容 -->
    <div class="content-container" id="info-content" style="display:none;"></div>

    <div class="content-container" id="main-content" style="display:none;">
        <div id="student-switch" style="display:none; gap:8px; flex-wrap:wrap; justify-content:center; margin-bottom:16px;"></div>
        <div class="student-summary"><h2 id="display-name">學生姓名</h2><div class="badge-pill" id="display-remaining">剩餘堂數：- 堂</div></div>

        <div class="cheer">
            <span class="star">&#10022;</span>
            <div class="cheer-text">
                <div class="en">Every day is a new beginning!</div>
                <div class="zh">每一天都是新的開始，繼續加油</div>
            </div>
            <span class="star">&#10022;</span>
        </div>

        <div class="card">
            <h3 class="card-title" style="display:flex; justify-content:space-between; align-items:center;">
                <span>上次上課進度</span>
                <span id="progress-nav" style="display:none; align-items:center; gap:8px; font-size:14px;">
                    <span id="progress-prev" class="prog-arrow off" onclick="changeProgress(-1)">&#8249;</span>
                    <span id="progress-page" style="font-size:12px; color:var(--text-soft); font-weight:700;">1 / 2</span>
                    <span id="progress-next" class="prog-arrow" onclick="changeProgress(1)">&#8250;</span>
                </span>
            </h3>
            <div class="material-text" id="class-date-row">上課日期　<span id="display-class-date">-</span></div>
            <div class="material-text">目前教材　<span id="display-material">載入中...</span></div>
            <div class="feedback-bubble">
                <div style="font-size:11px; color:var(--leaf); font-weight:700; letter-spacing:.5px; margin-bottom:6px;">TEACHER'S FEEDBACK</div>
                <div style="font-style:italic; color:var(--coffee-deep); font-size:14px; line-height:1.6; word-break:break-word;"><span id="display-feedback-en">Loading...</span></div>
            </div>
            <div id="class-notes" style="display:none; margin-top:14px;"></div>
            <div class="homework-box" id="homework-container"><div class="hw-badge">課後作業</div><div class="hw-content" id="display-homework"></div></div>
        </div>

        <!-- 👑 2026-12-28：錄影移到繳交作業之前。順序＝進度 → 錄影 → 繳交作業 → 課表 -->
        <div id="recording-card" style="display:none;"></div>

        <div class="card">
            <h3 class="card-title">繳交作業 / 留言給老師</h3>
            <textarea id="hw-message" placeholder="老師好，這是我的功課 (Teacher, this is my homework...)" style="width:100%; height:70px; margin-bottom:14px; border-radius:12px; border:2px solid var(--border-color); padding:10px; font-size:14px; resize:none; background:#FDFBF6; color:var(--coffee-deep); font-family:inherit;"></textarea>
            <input type="file" id="hw-file" multiple style="margin-bottom:6px; width:100%; font-size:14px;" accept="image/*,.pdf,.mp3">
            <div style="font-size:12px; color:var(--text-soft); margin-bottom:14px; line-height:1.6;">可一次選擇多張，最多 5 個檔案；照片會自動壓縮，上傳更快</div>
            <button class="btn-cancel" style="width:100%; background:var(--blush); color:#fff; border-color:var(--blush);" onclick="submitHomeworkToTeacher()">送出給老師</button>
        </div>

        <div class="card"><h3 class="card-title">未來兩週課表</h3><div id="upcoming-list"></div></div>
    </div>

    <!-- 老師專用介面 (全英文) -->
    <div class="brand-bar" id="teacher-brand-bar" style="display:none;">
        <div class="brand-name">Coconut English</div>
        <div class="brand-sub">Teacher Portal</div>
    </div>
    <div class="header" id="teacher-header" style="display: none;">
        <div class="tabs-container" id="teacher-tabs">
            <div class="tab active" data-ttab="0" onclick="switchTeacherTab(0)">Today</div>
            <div class="tab" data-ttab="1" onclick="switchTeacherTab(1)">Feedback &amp; HW</div>
        </div>
    </div>
    <div class="content-container" id="teacher-content" style="display:none;">
        <div class="student-summary">
            <h2 id="t-name">Teacher</h2>
            <div class="badge-pill" id="t-summary">—</div>
        </div>
        <div id="t-tab-today"></div>
        <div id="t-tab-feedback" style="display:none;"></div>
    </div>
    <script>
        // ==========================================
        //   ⚙️ 填寫您的 LIFF 與 GAS 連動資訊
        // ==========================================
        const LIFF_ID = "2008845693-L2SUJz8X";
        const GAS_WEB_APP_URL = "https://script.google.com/macros/s/AKfycbztBUpKu11R_cPzDsRMLgzkbkdheqjNO7PqMon94X67Zx5ZTXRHq13lk0xg2NSVHSI-/exec";
        // 👑 Cloudflare Worker (getInit / getDetails / 老師端 / 存 email / 同意須知)
        //    Worker 出錯或 8 秒沒回應 → 自動改走 GAS；要完全停用 Worker 把 USE_WORKER 改成 false
        const WORKER_URL = "https://coconut-api.learning-6c8.workers.dev";
        const USE_WORKER = true;

        // 👑 請求統一入口：先試 Worker，失敗自動退回 GAS
        //    extra = 額外參數，例如 '&email=xxx'
        async function apiGet(action, extra) {
            const qs = `?action=${action}&userId=${encodeURIComponent(currentUserId)}${extra || ''}`;
            if (USE_WORKER && WORKER_URL) {
                try {
                    const ctrl = new AbortController();
                    const timer = setTimeout(() => ctrl.abort(), 8000);
                    const res = await fetch(WORKER_URL + qs, { signal: ctrl.signal });
                    clearTimeout(timer);
                    if (res.ok) return await res.json();
                    console.log('Worker 回應 ' + res.status + '，改走 GAS');
                } catch (err) {
                    console.log('Worker 失敗，改走 GAS', err);
                }
            }
            const res = await fetch(GAS_WEB_APP_URL + qs);
            return await res.json();
        }

        let studentDataList = [];
        let recordingsAll = null;   // 👑 這位家長名下全部的錄影，依課程過濾後才渲染
        let currentUserId = "";
        let currentTabIndex = 0;
        let progressRecords = [];      // 👑 最近 N 筆進度紀錄
        let currentProgressIndex = 0;  // 👑 目前顯示第幾筆 (0=最近)
        let teacherData = null;
        let agreedAtText = '';   // 課程須知同意時間 (後端回傳)
        // 👑 圖文選單「請假」入口：liff.line.me/<LIFF_ID>?view=leave → 直接開請假頁
        //    注意：LIFF 有時會先把參數包在 liff.state 裡，liff.init() 之後才還原，
        //    所以要在 init 完成後才判斷，且兩種寫法都要認。
        let LEAVE_MODE = false;
        let AGREE_MODE = false;      // 👑 從課程須知網頁點進來：?view=agree
        // 👑 通用的 view 參數判斷（leave / agree）
        function hasView(name) {
            try {
                const p = new URLSearchParams(window.location.search);
                if (p.get('view') === name) return true;
                const state = p.get('liff.state');
                if (state && decodeURIComponent(state).indexOf('view=' + name) !== -1) return true;
                if (window.location.href.indexOf('view%3D' + name) !== -1) return true;
            } catch (e) {}
            return false;
        }
        function detectLeaveMode() { return hasView('leave'); }
        function detectAgreeMode() { return hasView('agree'); }

        async function initializeApp() {
            try {
                LEAVE_MODE = detectLeaveMode();           // init 前先判斷一次 (liff.state 形式)
                AGREE_MODE = detectAgreeMode();
                await liff.init({ liffId: LIFF_ID });
                if (!LEAVE_MODE) LEAVE_MODE = detectLeaveMode(); // init 後網址已還原，再判斷一次
                if (!AGREE_MODE) AGREE_MODE = detectAgreeMode();
                if (!liff.isLoggedIn()) { liff.login(); return; }
                currentUserId = (await liff.getProfile()).userId;
                const result = await apiGet('getInit');
                routeByResult(result);
            } catch (err) { document.getElementById('loading-text').innerText = "LIFF 初始化失敗，請在 LINE 內開啟。"; }
        }

        // 👑 依後端回傳的 role/status 分流到對應畫面
        function routeByResult(result) {
            const role = result.role;
            if (result.agreedAt) agreedAtText = result.agreedAt;
            if (role === 'teacher') { renderTeacherResult(result); return; }
            if (role === 'refunded') { showRefundedBlock(); return; }
            if (role === 'needEmail') { showEmailRegister(result.nextView); return; }
            if (role === 'needAgreement') { showAgreementPage(result.nextView); return; }
            // 👑 從課程須知網頁點「前往同意」進來，而且已經同意過
            //    → 直接停在課程須知頁，最下方會顯示同意時間，不再重複要求勾選
            if (AGREE_MODE) { showTermsPage(); return; }
            if (role === 'pricing') { showPricingPage(); return; }
            if (role === 'booking') { showTermsPage(); return; }   // 👑 Memo 空白 / 未建檔 → 課程須知
            // role === 'student'
            renderStudentResult(result);
        }

        // 👑 退費 → 擋畫面
        function showRefundedBlock() {
            document.getElementById('loading-screen').style.display = 'none';
            const box = document.getElementById('special-view');
            box.style.display = 'block';
            box.innerHTML = `<div style="text-align:center; padding:60px 24px; color:var(--text-soft);">
                <div style="font-size:48px; margin-bottom:16px;">🔍</div>
                <div style="font-size:17px; font-weight:600; color:#333; margin-bottom:8px;">查無資料</div>
                <div style="font-size:14px;">如有疑問請聯繫客服</div>
            </div>`;
        }

        // 👑 email 註冊頁 (nextView = 填完後要去的頁面)
        let pendingNextView = null;
        function showEmailRegister(nextView) {
            pendingNextView = nextView;
            document.getElementById('loading-screen').style.display = 'none';
            const box = document.getElementById('special-view');
            box.style.display = 'block';
            box.innerHTML = `<div class="sv-wrap">
                <div style="text-align:center; margin-bottom:24px;">
                    <div style="width:64px; height:64px; margin:0 auto 14px; border-radius:50%; border:2.5px solid var(--coffee); display:flex; align-items:center; justify-content:center;">
                        <span style="font-size:30px; font-weight:700; color:var(--coffee);">@</span>
                    </div>
                    <div class="sv-title">請先登記聯絡 Email</div>
                    <div class="sv-sub">為確保重要通知不漏接，請留下您的 Email</div>
                </div>
                <input id="email-input" type="email" placeholder="example@gmail.com" class="sv-input">
                <div id="email-error" style="color:var(--warn); font-size:13px; margin-bottom:10px; display:none;"></div>
                <button id="email-submit" onclick="submitEmail()" class="sv-btn">送出</button>
            </div>`;
        }

        async function submitEmail() {
            const email = document.getElementById('email-input').value.trim();
            const errEl = document.getElementById('email-error');
            if (!email || email.indexOf('@') === -1 || email.indexOf('.') === -1) {
                errEl.style.display = 'block'; errEl.innerText = '請輸入正確的 Email 格式'; return;
            }
            const btn = document.getElementById('email-submit');
            btn.disabled = true; btn.innerText = '送出中...';
            try {
                // 👑 saveEmail 已直接回傳對應資料 (學生專區/價格頁身分)，不需再打 getInit
                const result = await apiGet('saveEmail', `&email=${encodeURIComponent(email)}`);
                if (result.saved) {
                    showEmailSuccess();
                    // 資料已在 result，短暫過場後直接渲染，不再二次請求
                    setTimeout(() => {
                        const box = document.getElementById('special-view');
                        box.innerHTML = ''; box.style.display = 'none';
                        routeByResult(result); // result 已含 role 與資料
                    }, 500);
                } else {
                    errEl.style.display = 'block'; errEl.innerText = result.message || '儲存失敗，請重試';
                    btn.disabled = false; btn.innerText = '送出';
                }
            } catch (err) {
                errEl.style.display = 'block'; errEl.innerText = '連線失敗，請重試';
                btn.disabled = false; btn.innerText = '送出';
            }
        }

        // 👑 Email 登記成功過場畫面
        function showEmailSuccess() {
            const box = document.getElementById('special-view');
            box.innerHTML = `<div class="sv-center" style="padding-top:100px;">
                <div style="width:72px; height:72px; margin:0 auto 20px; border-radius:50%; background:var(--leaf); display:flex; align-items:center; justify-content:center;">
                    <span style="color:#fff; font-size:38px; line-height:1;">&#10003;</span>
                </div>
                <div class="sv-title" style="font-size:20px;">登記成功！</div>
                <div class="sv-sub">Email 已儲存，正在為您跳轉…</div>
            </div>`;
            box.style.display = 'block';
        }

        // 👑 課程須知條文（2026-11-27 改版：分章節，條次連續編號 1–15）
        //    同意頁與學生專區的「課程須知」分頁共用同一份
        const COURSE_TERMS = [
            { heading: '一、預約、請假與改期', items: [
                { n: 1, text: '請假、改期或延後上課，請在預定上課時間 1 小時前通知。課程開始後才通知或未通知者，該堂課視為已上課，扣除一堂。' },
                { n: 2, text: '同一固定時段請假累計達 2 次（含）以上者，平台不再保留該時段，需重新預約。' },
                { n: 3, text: '授課老師與上課時段由平台安排。平台得因老師請假、離職或排課需要調整老師或時段，並會事先通知。' }
            ]},
            { heading: '二、課程內容與教材', items: [
                { n: 4, text: '本平台課程內容及教材為通用教材，平台保有完整著作權與主導權。課程可經雙方溝通同意後微調；高度客製化內容需另外報價。要求超出可服務範圍者，平台得拒絕。' }
            ]},
            { heading: '三、使用期限', items: [
                { n: 5, text: '課程使用期限為自付款日起 1 年。如有特殊需求，請盡早告知，可申請展延。' }
            ]},
            { heading: '四、同業告知', items: [
                { n: 6, text: '購課前或上課期間，任職、兼職、經營或提供服務於其他線上英語教學平台或相關業者者，應主動告知平台。平台得依服務及資訊安全需求評估是否提供或繼續提供服務。' },
                { n: 7, text: '隱匿或不實陳述者，平台得終止契約，並依第 13 條退費。' }
            ]},
            { heading: '五、師資聯繫與平台資訊', items: [
                { n: 8, text: '為保障服務品質與資訊安全，學員不得私下與授課老師聯繫或交換聯絡方式，不得招攬或介紹老師到其他平台任職，也不得向老師詢問薪資、契約等平台營運資訊。所有課程聯繫一律透過平台官方 LINE。' }
            ]},
            { heading: '六、著作權', items: [
                { n: 9, text: '未經平台書面同意，學員不得以任何方式重製、錄音、錄影、公開傳輸、散布或改作平台的教材、講義、PPT、課程架構及教學活動，也不得公開老師的個人資訊。' },
                { n: 10, text: '違反第 9 條者，平台得終止契約，並得向學員請求因此所受的損害賭償。' }
            ]},
            { heading: '七、終止與退費', items: [
                { n: 11, text: '學員得隨時終止課程，剩餘課程按比例退費，並酌收新臺幣 300 元手續費。' },
                { n: 12, text: '有下列情形之一者，平台得終止契約：', sub: [
                    '違反第 6、7、8、9 條；',
                    '要求超出可服務範圍，經溝通仍無法達成共識；',
                    '多次無故缺課或頻繁改期，致無法正常排課；',
                    '對老師或平台人員有騷擾、辱罵等不當行為。'
                ]},
                { n: 13, text: '退費金額＝已付金額 −（已上堂數 × 定價 × 優惠折扣）− 300 元手續費。優惠折扣依實際上課堂數重新計算：10 堂以內按原價，11–20 堂按 95 折，21–30 堂按 9 折，31 堂以上按 85 折。計算結果為負數時以 0 計，平台不向學員追收。因第 12 條第 2、3 款由平台終止者，不收手續費。' },
                { n: 14, text: '退費款項匯入學員指定帳戶後，雙方因本契約所生之權利義務即結算完畢。' }
            ]},
            { heading: '八、審閱與同意', items: [
                { n: 15, text: '本須知於報價時一併提供，學員享有 3 日審閱期。學員完成付款，即表示已詳閱並同意本須知全部內容。' }
            ]}
        ];

        // 👑 把條文渲染成 HTML（同意頁與課程須知分頁共用）
        function renderTermsItems() {
            return COURSE_TERMS.map((sec, si) => {
                const items = sec.items.map(it => {
                    const sub = it.sub
                        ? '<div style="margin-top:6px;">' + it.sub.map((x, i) =>
                            `<div style="font-size:13px; line-height:1.7; color:var(--coffee-deep); margin-top:2px;">(${i + 1}) ${x}</div>`).join('') + '</div>'
                        : '';
                    return `<div style="display:flex; gap:8px; margin-bottom:12px;">
                        <span style="font-weight:700; color:var(--coffee); flex-shrink:0;">${it.n}.</span>
                        <div style="font-size:13px; line-height:1.7; color:var(--coffee-deep);">${it.text}${sub}</div></div>`;
                }).join('');
                return `<div style="font-size:14px; font-weight:700; color:var(--coffee); margin:${si === 0 ? '0' : '18px'} 0 10px; padding-bottom:6px; border-bottom:1.5px solid var(--border-color);">${sec.heading}</div>${items}`;
            }).join('');
        }

        // 👑 價格與優惠內容 (價格頁與學生專區的「價格優惠」分頁共用)
        function buildPricingHtml() {
            return `<div class="sv-section-title">課程價格</div>
                <div class="price-card">
                    ${priceRow('體驗課程', '75元 / 25分鐘')}
                    ${priceRow('ESL 課程', '310元 / 50分鐘')}
                    ${priceRow('英檢證照', '330元 / 50分鐘')}
                    ${priceRow('商業英文', '340元 / 50分鐘')}
                    ${priceRow('多益課程', '380元 / 50分鐘')}
                    ${priceRow('雅思課程', '440元 / 50分鐘', true)}
                </div>
                <div class="sv-section-title">優惠折扣</div>
                <div class="price-card">
                    ${priceRow('優惠方案 1', '10堂享 95折')}
                    ${priceRow('優惠方案 2', '20堂享 9折')}
                    ${priceRow('優惠方案 3', '30堂享 85折')}
                    ${priceRow('優惠方案 4', '邀請好友折 100', true)}
                </div>
                <div class="sv-section-title">購課流程</div>
                <div class="price-card">
                    ${buyStep(1, '告訴我們想購買的堂數和固定上課時間')}
                    ${buyStep(2, '我們確認老師時間後，提供付款資訊')}
                    ${buyStep(3, '完成付款，就會幫您排入課表', true)}
                    <button onclick="backToChat()" style="width:100%; margin-top:14px; background:var(--blush); color:#fff; border:none; border-radius:12px; padding:13px; font-size:15px; font-weight:700; font-family:inherit; cursor:pointer;">回聊天室告訴我們</button>
                </div>`;
        }

        // 👑 購課流程的單一步驟
        function buyStep(n, text, last) {
            return `<div style="display:flex; gap:12px; align-items:flex-start; padding:12px 0; ${last ? '' : 'border-bottom:1px solid #EEE;'}">
                <span style="flex-shrink:0; width:24px; height:24px; border-radius:50%; background:var(--blush); color:#fff; font-size:13px; font-weight:700; display:flex; align-items:center; justify-content:center; margin-top:1px;">${n}</span>
                <span style="font-size:14px; line-height:1.65; color:var(--coffee-deep);">${text}</span>
            </div>`;
        }

        // 👑 關閉 LIFF 回到聊天室；在一般瀏覽器則改開官方帳號
        function backToChat() {
            try {
                if (typeof liff !== 'undefined' && liff.closeWindow) { liff.closeWindow(); return; }
            } catch (e) {}
            location.href = 'https://line.me/R/ti/p/@559awgvc';
        }

        // 👑 課程須知內容 (唯讀，不含勾選與同意按鈕)
        function buildTermsHtml() {
            const items = renderTermsItems();
            const agreed = agreedAtText
                ? `<div style="border:2px solid var(--leaf); background:#EEF2E4; border-radius:12px; padding:12px 14px; margin-bottom:12px; text-align:center;">
                       <div style="font-size:13px; font-weight:700; color:#4F5D2F;">您已同意本課程須知</div>
                       <div style="font-size:13px; color:var(--text-soft); margin-top:4px;">同意時間：${esc(agreedAtText)}</div>
                   </div>`
                : '';
            return `<div class="sv-section-title">課程須知項目</div>
                <div class="card">${items}</div>
                ${agreed}
                <div style="font-size:12px; color:var(--text-soft); text-align:center; margin-bottom:10px;">如對條款有疑問，請聯繫客服，謝謝您</div>`;
        }

        // 👑 課程須知同意頁 (第一次登入、填完 email 後顯示)
        let agreementNextView = null;
        function showAgreementPage(nextView) {
            agreementNextView = nextView;
            document.getElementById('loading-screen').style.display = 'none';
            let itemsHtml = renderTermsItems();
            const box = document.getElementById('special-view');
            box.style.display = 'block';
            box.innerHTML = `<div class="sv-wrap">
                <div class="sv-section-title" style="margin-bottom:18px;">課程須知項目</div>
                <div style="max-height:48vh; overflow-y:auto; border:2px solid var(--coffee); border-radius:14px; padding:18px; margin-bottom:16px; background:#FDFBF6;">
                    ${itemsHtml}
                </div>
                <label style="display:flex; align-items:center; gap:10px; margin-bottom:16px; cursor:pointer; padding:4px 2px;">
                    <input type="checkbox" id="agree-check" onchange="toggleAgreeBtn()" style="width:22px; height:22px; accent-color:var(--leaf); flex-shrink:0; cursor:pointer;">
                    <span style="font-size:14px; font-weight:600; color:var(--coffee-deep);">我已閱讀並同意課程須知項目</span>
                </label>
                <div id="agree-error" style="color:var(--warn); font-size:13px; margin-bottom:10px; display:none;"></div>
                <button id="agree-btn" onclick="submitAgreement()" class="sv-btn" disabled style="opacity:0.45; cursor:not-allowed;">確認同意</button>
            </div>`;
        }

        // 👑 勾選後才啟用「確認同意」按鈕
        function toggleAgreeBtn() {
            const checked = document.getElementById('agree-check').checked;
            const btn = document.getElementById('agree-btn');
            btn.disabled = !checked;
            btn.style.opacity = checked ? '1' : '0.45';
            btn.style.cursor = checked ? 'pointer' : 'not-allowed';
        }

        async function submitAgreement() {
            const btn = document.getElementById('agree-btn');
            const errEl = document.getElementById('agree-error');
            btn.disabled = true; btn.innerText = '處理中...';
            try {
                const result = await apiGet('saveAgreement');
                if (result.status === 'success') {
                    // 同意成功 → 進入對應頁面
                    const box = document.getElementById('special-view');
                    box.innerHTML = ''; box.style.display = 'none';
                    if (AGREE_MODE) {
                        // 👑 從課程須知網頁進來的：同意完就停在須知頁，讓他看到同意時間
                        if (result.agreedAt) agreedAtText = result.agreedAt;
                        showTermsPage();
                    } else if (result.role) {
                        // 👑 Worker 已直接回傳下一個畫面的資料，不用再打一次 getInit
                        routeByResult(result);
                    } else if (agreementNextView === 'student') {
                        // 重新抓學生資料進專區
                        routeByResult(await apiGet('getInit'));
                    } else if (agreementNextView === 'pricing') {
                        showPricingPage();
                    } else {
                        showTermsPage();
                    }
                } else {
                    errEl.style.display = 'block'; errEl.innerText = result.message || '儲存失敗，請重試';
                    btn.disabled = false; btn.innerText = '確認同意'; btn.style.opacity = '1'; btn.style.cursor = 'pointer';
                }
            } catch (err) {
                errEl.style.display = 'block'; errEl.innerText = '連線失敗，請重試';
                btn.disabled = false; btn.innerText = '確認同意'; btn.style.opacity = '1'; btn.style.cursor = 'pointer';
            }
        }

        // 👑 價格 + 優惠頁 (Trial / 結訓)
        // 👑 非正式學生 (體驗課 / 結訓 / 新好友)：只顯示「價格優惠」與「課程須知」兩個分頁
        function showPricingPage() {
            document.getElementById('loading-screen').style.display = 'none';
            document.getElementById('special-view').style.display = 'none';
            document.getElementById('brand-bar').style.display = 'block';
            document.getElementById('header').style.display = 'block';
            renderTabs(false);
            const box = document.getElementById('info-content');
            box.innerHTML = buildPricingHtml();
            box.style.display = 'block';
        }
        function priceRow(name, price, last) {
            return `<div style="display:flex; justify-content:space-between; align-items:center; padding:10px 0; ${last ? '' : 'border-bottom:1px solid #EEE;'}">
                <span style="font-size:15px; font-weight:600; color:#333;">${name}</span>
                <span style="font-size:15px; color:var(--blush); font-weight:600;">${price}</span>
            </div>`;
        }

        // 👑 2026-10-25：Memo 空白 / 未建檔的新好友 → 改顯示「課程須知」
        //    分頁列一樣是「價格優惠｜課程須知」，預設停在課程須知
        function showTermsPage() {
            document.getElementById('loading-screen').style.display = 'none';
            document.getElementById('special-view').style.display = 'none';
            document.getElementById('brand-bar').style.display = 'block';
            document.getElementById('header').style.display = 'block';
            renderTabs(false, '課程須知');
            const box = document.getElementById('info-content');
            box.innerHTML = buildTermsHtml();
            box.style.display = 'block';
        }

        // 👑 預約體驗頁 (目前未使用，保留供日後啟用)
        function showBookingPage() {
            document.getElementById('loading-screen').style.display = 'none';
            const box = document.getElementById('special-view');
            box.style.display = 'block';
            box.innerHTML = `<div style="text-align:center; padding:50px 24px; color:var(--text-soft);">
                <div style="font-size:44px; margin-bottom:14px;">🥥</div>
                <div style="font-size:17px; font-weight:600; color:#333; margin-bottom:8px;">預約體驗課</div>
                <div style="font-size:14px;">預約功能即將開放，敬請期待 😊</div>
            </div>`;
        }


        // 👑 請假模式：只顯示「未來兩週的課 + 申請請假」，不進學生專區
        async function renderLeaveMode(result) {
            document.getElementById('loading-screen').style.display = 'none';
            const box = document.getElementById('special-view');
            box.style.display = 'block';
            box.innerHTML = `<div class="sv-wrap"><div class="sv-section-title">申請請假</div>
                <div class="card"><div style="text-align:center; color:var(--text-soft); padding:10px 0;">課表載入中...</div></div></div>`;

            // 第一段沒有課表 → 補抓完整資料
            let data = result.data;
            if (!data || result.partial) {
                const full = await apiGet('getDetails');
                if (full.status === 'success' && full.data) data = full.data;
            }
            renderLeaveList(data);
        }

        function renderLeaveList(dataList) {
            const box = document.getElementById('special-view');
            let html = `<div class="sv-wrap"><div class="sv-section-title">申請請假</div>`;

            let hasAny = false;
            (dataList || []).forEach((student, sIdx) => {
                const classes = student.upcomingClasses || [];
                if (classes.length === 0) return;
                hasAny = true;
                const leaves = Number(student.leavesThisMonth) || 0;
                html += `<div class="card"><h3 class="card-title">${esc(student.studentName)}</h3>`;
                if (leaves >= 2) {
                    html += `<div class="leave-notice" style="background:var(--warn-bg); border:2px solid var(--warn); border-radius:12px; padding:12px 14px; margin-bottom:12px;">
                        <div style="font-size:14px; font-weight:700; color:#7A4A2B; margin-bottom:8px;">這堂課本月已請假 ${leaves} 次</div>
                        <div style="font-size:13px; color:#7A4A2B; line-height:1.6; border-top:1px solid rgba(122,74,43,0.2); padding-top:8px;"><b>請假規範</b><br>同一固定時段請假累計達 2 次（含）以上，平台將不再保留該時段，需重新預約。<br>如需保留原本的上課時間，請告知客服，謝謝您</div>
                    </div>`;
                }
                classes.forEach(course => {
                    const line = `${course.dateStr}（${course.weekday}）${course.timeStr}`;
                    if (course.cancelled) {
                        html += `<div class="class-item"><div class="class-info"><span class="class-date" style="text-decoration:line-through; color:var(--text-soft);">${esc(line)}</span></div>
                            <span style="padding:6px 14px; background:#F7C1C1; color:#791F1F; border-radius:8px; font-weight:bold; font-size:14px; white-space:nowrap;">已請假</span></div>`;
                    } else if (course.canCancel) {
                        html += `<div class="class-item"><div class="class-info"><span class="class-date">${esc(line)}</span></div>
                            <button class="btn-cancel" onclick="handleCancelClass('${esc(course.eventId)}', ${course.startTimeMs}, this)">申請請假</button></div>`;
                    } else {
                        html += `<div class="class-item"><div class="class-info"><span class="class-date">${esc(line)}</span><span class="class-type">距離上課不到 30 分鐘</span></div>
                            <button class="btn-cancel" disabled>不可取消</button></div>`;
                    }
                });
                html += `</div>`;
            });

            if (!hasAny) {
                html += `<div class="card"><div style="text-align:center; color:var(--text-soft); padding:15px 0;">目前未來兩週尚無排課紀錄喔！</div></div>`;
            }

            html += `<div style="font-size:13px; color:var(--text-soft); line-height:1.7; margin:4px 2px 16px;">
                ・請假、改期請於上課前 1 小時通知；課程開始後才通知或未通知者，該堂課視為已上課。<br>
                ・同一固定時段請假累計達 2 次（含）以上，平台將不再保留該時段，需重新預約。<br>
                ・系統在距離上課 30 分鐘內無法自行請假，請直接聯繫客服。</div>
                <button class="sv-btn" style="background:#FDFBF6; color:var(--coffee); border:2px solid var(--coffee);" onclick="location.href=location.pathname">回到學生專區</button></div>`;
            box.innerHTML = html;
        }

        // 👑 家長資料渲染 (從 getInit 拿到的結果直接用，不再另外 fetch)
        function renderStudentResult(result) {
            if (LEAVE_MODE) { renderLeaveMode(result); return; }
            if (result.status === 'success' && result.data && result.data.length > 0) {
                studentDataList = result.data;
                renderTabs(true); renderStudentData(0);
                document.getElementById('loading-screen').style.display = 'none';
                document.getElementById('special-view').style.display = 'none';
                document.getElementById('header').style.display = 'block';
                document.getElementById('main-content').style.display = 'block'; document.getElementById('brand-bar').style.display = 'block';
                // 👑 若為第一段 (partial)，在背景抓完整資料 (課表+進度) 後補上
                if (result.partial) loadDetailsInBackground();
                loadRecordings();   // 👑 課程錄影（有才顯示）
            } else {
                document.getElementById('loading-text').innerText = result.message || "找不到您的專屬課程資料，請確認是否綁定。";
            }
        }

        // 👑 課程錄影（2026-12-27）
        //    只有開啟錄影的學生才會有資料；沒有就整塊不渲染（連標題也沒有）。
        //    這支 API 走 Worker 且必須帶 LINE ID token，不接受 userId 參數。
        //    Worker 挂掉時錄影會暫時不顯示（不退回 GAS），這是刻意的。
        async function loadRecordings() {
            const box = document.getElementById('recording-card');
            if (!box || !WORKER_URL) return;
            try {
                const idToken = liff.getIDToken();
                if (!idToken) return;
                const res = await fetch(WORKER_URL + '?action=getRecordings&idToken=' + encodeURIComponent(idToken));
                if (!res.ok) return;
                const data = await res.json();
                recordingsAll = (data && data.recordings) || [];
                if (recordingsAll.length === 0) return;  // 沒有錄影 → 什麼都不做
                renderRecordingsForCurrent();
            } catch (err) {
                console.log('錄影載入失敗', err);
            }
        }

        // 👑 2026-12-29：一個家長可能有多門課，API 會一次回全部。
        //    只渲染「目前這一門課」的錄影，否則切到妹妹的課還看到哥哥的錄影。
        function renderRecordingsForCurrent() {
            const box = document.getElementById('recording-card');
            if (!box) return;
            const cur = studentDataList[currentTabIndex];
            const name = (cur && cur.studentName ? String(cur.studentName) : '').trim().toLowerCase();
            const list = (recordingsAll || []).filter(r =>
                String(r.courseKey || '').trim().toLowerCase() === name);
            if (list.length === 0) { box.innerHTML = ''; box.style.display = 'none'; return; }
            renderRecordings(list);
        }

        function renderRecordings(list) {
            const box = document.getElementById('recording-card');
            const EXPIRY_WARN_DAYS = 3;   // 剩幾天以內把到期提示標起來

            const items = list.map((r, i) => {
                const d = (r.classDate || '').split('-');
                // 這幾段最後會一起丟進 esc(head)，所以這裡不要先跳脫，否則 & 會變成 &amp;
                const dateTxt = d.length === 3 ? `${Number(d[1])}/${Number(d[2])}` : (r.classDate || '');
                const wk = r.weekday ? `（${r.weekday}）` : '';
                // 👑 2026-12-29：標題放「日期 + 課程名稱」。時間移到下面那行，
                //    因為 Sheets 會把 09:59 存成小數，直接印會變一長串數字。
                const head = `${dateTxt}${wk}　${r.courseKey || ''}`.trim();

                // 上課時間 + 保留到期。到期剩 3 天以內時，到期那段獨立成警示框。
                let expiry = '';
                let warn = false;
                let expiryTxt = '';
                if (r.expiresAt) {
                    const e = r.expiresAt.split('-');
                    const eTxt = e.length === 3 ? `${Number(e[1])}/${Number(e[2])}` : esc(r.expiresAt);
                    const ewk = r.expiresWeekday ? `（${esc(r.expiresWeekday)}）` : '';
                    const n = (r.daysLeft === null || r.daysLeft === undefined) ? null : Number(r.daysLeft);
                    const left = (n === null) ? '' : `　·　剩 ${n} 天`;
                    warn = (n !== null && n <= EXPIRY_WARN_DAYS);
                    expiryTxt = `保留至 ${eTxt}${ewk}${left}`;
                }
                const timeTxt = r.timeStr ? esc(r.timeStr) : '';
                if (warn) {
                    // 警示框只包到期資訊，時間另外一行，避免整條變紅
                    expiry = (timeTxt ? `<div style="font-size:12px; margin-top:3px; color:var(--text-soft);">${timeTxt}</div>` : '')
                        + `<div style="display:inline-block; font-size:12px; margin-top:3px; background:var(--warn-bg);
                             border:1px solid var(--warn); color:var(--warn-text); padding:3px 9px;
                             border-radius:8px; font-weight:700;">${expiryTxt}</div>`;
                } else {
                    const joined = [timeTxt, expiryTxt].filter(Boolean).join('　·　');
                    expiry = joined
                        ? `<div style="font-size:12px; margin-top:3px; color:var(--text-soft);">${joined}</div>`
                        : '';
                }

                // 👑 2026-12-29：密碼改放按鈕下方整串顯示，不再擠在按鈕裡被截斷。
                //    user-select:all → 點一下就整串選起來，剪貼簿被擋時還能手動複製。
                const pass = r.passcode
                    ? `<button class="btn-cancel" onclick="copyPasscode(this, ${i})" data-pass="${esc(r.passcode)}"
                               style="flex:1; min-width:0; padding:8px; font-size:13px; line-height:1.3;">
                         <span class="pc-label" style="display:block;">複製密碼</span>
                         <span style="display:block; font-size:11px; font-weight:400; color:var(--text-soft);
                                      margin-top:3px; white-space:normal; overflow-wrap:anywhere; word-break:break-all;
                                      font-family:ui-monospace,SFMono-Regular,Menlo,monospace;">${esc(r.passcode)}</span>
                       </button>`
                    : '';

                const last = (i === list.length - 1);
                return `<div style="padding:14px 0; ${last ? '' : 'border-bottom:1.5px solid var(--line);'}">
                    <div style="display:flex; justify-content:space-between; align-items:baseline; gap:10px;">
                        <span style="font-size:15px; font-weight:700; color:var(--coffee-deep);">${esc(head)}</span>
                        <span style="font-size:12px; color:var(--text-soft); white-space:nowrap;">${esc(r.teacher || '')}</span>
                    </div>
                    ${expiry}
                    <div style="display:flex; gap:10px; margin-top:11px; align-items:flex-start;">
                        ${pass}
                        <a href="${esc(r.url)}" target="_blank" rel="noopener noreferrer"
                           style="flex:1; min-width:0; background:var(--blush); color:#fff; border:2px solid var(--blush);
                                  border-radius:12px; padding:10px 8px; font-size:14px; font-weight:700;
                                  text-align:center; text-decoration:none; white-space:nowrap;">觀看錄影</a>
                    </div>
                </div>`;
            }).join('');

            box.innerHTML = `<div class="card">
                <h3 class="card-title">課程錄影</h3>
                <div style="font-size:12px; color:var(--text-soft); margin:-8px 0 2px; line-height:1.6;">下課後錄影會自動出現在這裡</div>
                ${items}
            </div>`;
            box.style.display = 'block';
        }

        // 👑 複製 Zoom 錄影密碼。LINE 內置瀏覽器有時不給 clipboard API，所以留舊做法當退路。
        function copyPasscode(btn, idx) {
            const text = btn.getAttribute('data-pass') || '';
            if (!text) return;
            // 👑 只換第一行的字，密碼那行留著，按鈕高度才不會跳動
            const done = () => {
                const label = btn.querySelector('.pc-label');
                if (!label) {
                    const html = btn.innerHTML;
                    btn.innerHTML = '已複製 ✓';
                    setTimeout(() => { btn.innerHTML = html; }, 1500);
                    return;
                }
                if (label.dataset.busy) return;
                label.dataset.busy = '1';
                const old = label.textContent;
                label.textContent = '已複製 ✓';
                setTimeout(() => { label.textContent = old; delete label.dataset.busy; }, 1500);
            };
            try {
                if (navigator.clipboard && navigator.clipboard.writeText) {
                    navigator.clipboard.writeText(text).then(done).catch(() => fallbackCopy(text, done));
                    return;
                }
            } catch (e) {}
            fallbackCopy(text, done);
        }
        function fallbackCopy(text, done) {
            try {
                const ta = document.createElement('textarea');
                ta.value = text;
                ta.setAttribute('readonly', '');
                ta.style.cssText = 'position:absolute; left:-9999px; top:0;';
                document.body.appendChild(ta);
                ta.select();
                ta.setSelectionRange(0, text.length);
                document.execCommand('copy');
                document.body.removeChild(ta);
                done();
            } catch (e) {
                Swal.fire('密碼', text, 'info');
            }
        }

        // 👑 分段載入第二段：背景抓課表與上課進度，抓到後重新渲染
        async function loadDetailsInBackground() {
            try {
                const full = await apiGet('getDetails');
                if (full.status === 'success' && full.data && full.data.length > 0) {
                    const idx = currentTabIndex; // 保留使用者目前看的分頁
                    studentDataList = full.data;
                    renderStudentData(idx < full.data.length ? idx : 0);
                }
            } catch (err) {
                console.log('背景載入詳細資料失敗', err);
            }
        }

        // 👑 老師資料渲染 (從 getInit 拿到的結果直接用)
        function renderTeacherResult(result) {
            if (result.status === 'success') {
                teacherData = result;
                renderTeacher();
                document.getElementById('loading-screen').style.display = 'none';
                document.getElementById('teacher-header').style.display = 'block';
                document.getElementById('teacher-content').style.display = 'block'; document.getElementById('teacher-brand-bar').style.display = 'block';
            } else {
                document.getElementById('loading-text').innerText = result.message || "Unable to load teacher data.";
            }
        }

        // ==========================================
        //   👑 老師端：抓資料 + 渲染三分頁
        // ==========================================
        async function fetchTeacherData(userId) {
            try {
                const result = await apiGet('getTeacherDashboard');
                renderTeacherResult(result);
            } catch (err) { document.getElementById('loading-text').innerText = "Connection failed. Please try again."; }
        }

        function esc(s) {
            const d = document.createElement('div'); d.textContent = (s == null ? '' : s); return d.innerHTML;
        }

        function renderTeacher() {
            document.getElementById('t-name').innerText = teacherData.teacherName;
            // 分頁1 今日
            document.getElementById('t-summary').innerText = `Today · ${teacherData.todayDateStr} · ${teacherData.today.length} classes`;
            // 👑 老師填寫可上課時間的按鈕 (連到另一個 LIFF 表單)
            const availBtn = `<a href="https://liff.line.me/2009789905-1PJRkuCz" target="_blank" style="display:block; text-align:center; background:var(--leaf); color:#fff; text-decoration:none; padding:13px; border-radius:12px; font-weight:700; font-size:15px; margin-bottom:16px;">📅 Update My Available Time / 填寫可上課時間</a>`;
            window.__todayAvailBtn = availBtn;
            renderTodayTab();
            if (!window.__todayTimer) window.__todayTimer = setInterval(renderTodayTab, 20000); // 20 秒重畫一次，按鈕到時間自動出現
            // 分頁3 明日
            // 分頁2 回饋作業
            document.getElementById('t-tab-feedback').innerHTML = renderFeedbackCards(teacherData.studentRecords);
        }

        // 👑 v5：老師端「提醒上課」按鈕
        //    上課時間到了才出現，按下後 3 分鐘內不能再按 (後端也會再擋一次)
        const REMIND_COOLDOWN_MS = 3 * 60 * 1000;  // 按過之後等 3 分鐘
        let remindCooldown = {};                   // courseKey → 可以再按的時間
        let remindUsed = {};                       // courseKey → 今天已經提醒幾次
        const REMIND_MAX_PER_DAY = 3;              // 每堂課每天最多 3 次 (後端也會擋)

        function renderTodayTab() {
            const box = document.getElementById('t-tab-today');
            if (!box || !teacherData || !teacherData.today) return;
            box.innerHTML = (window.__todayAvailBtn || '') + renderScheduleCards(teacherData.today, "No classes today.");
        }

        function remindButtonHtml(c, idx) {
            if (c.cancelled || !c.startTimeMs) return '';
            const now = Date.now();
            if (now < c.startTimeMs) return '';                        // 還沒開始 → 不顯示
            const used = remindUsed[c.courseKey] || 0;
            const waitMs = (remindCooldown[c.courseKey] || 0) - now;
            // 課程結束後鎖住按鈕，避免誤觸 (舊版 Worker 沒回 endTimeMs 時，以開始後 55 分鐘估算)
            const endMs = c.endTimeMs || (c.startTimeMs + 55 * 60 * 1000);
            const ended = now > endMs;
            const reachedLimit = used >= REMIND_MAX_PER_DAY;
            const waiting = !ended && !reachedLimit && waitMs > 0;
            const disabled = ended || reachedLimit || waiting;
            const label = ended
                ? '&#10003; Completed'
                : reachedLimit
                    ? `Limit reached (${REMIND_MAX_PER_DAY}/${REMIND_MAX_PER_DAY})`
                    : waiting
                        ? `Sent ${used}/${REMIND_MAX_PER_DAY} · wait ${Math.ceil(waitMs / 60000)} min`
                        : `&#128276; Remind student${used > 0 ? ` (${used}/${REMIND_MAX_PER_DAY})` : ''}`;
            return `<button onclick="sendRemind(${idx})" ${disabled ? 'disabled' : ''} style="width:100%;margin-top:12px;padding:11px;border-radius:12px;font-weight:700;font-size:14px;cursor:${disabled ? 'not-allowed' : 'pointer'};font-family:inherit;border:2px solid ${disabled ? 'var(--line)' : 'var(--blush)'};background:${disabled ? 'var(--paper)' : 'var(--blush)'};color:${disabled ? 'var(--text-soft)' : '#fff'};">${label}</button>`;
        }

        async function sendRemind(idx) {
            const c = teacherData.today[idx];
            if (!c) return;
            const nextTime = (remindUsed[c.courseKey] || 0) + 1;
            const isFinal = nextTime >= REMIND_MAX_PER_DAY;
            const confirmed = await Swal.fire({
                title: isFinal ? 'Send final reminder?' : 'Remind student?',
                text: isFinal
                    ? `This is reminder ${nextTime} of ${REMIND_MAX_PER_DAY}. ${c.courseKey} will be told this class will be counted as taken.`
                    : `A LINE message will be sent to ${c.courseKey} asking them to join the class now. (${nextTime}/${REMIND_MAX_PER_DAY})`,
                icon: 'question',
                showCancelButton: true,
                confirmButtonColor: 'var(--blush)',
                confirmButtonText: 'Send',
                cancelButtonText: 'Cancel'
            });
            if (!confirmed.isConfirmed) return;

            Swal.fire({ title: 'Sending...', allowOutsideClick: false, didOpen: () => Swal.showLoading() });
            try {
                // 提醒上課走 Worker (需在 Cloudflare 設定 LINE_TOKEN)
                const res = await fetch(`${WORKER_URL}?action=remindStudent&userId=${encodeURIComponent(currentUserId)}&courseKey=${encodeURIComponent(c.courseKey)}`);
                const result = await res.json();
                if (result.status === 'success') {
                    remindUsed[c.courseKey] = result.sentToday || nextTime;
                    remindCooldown[c.courseKey] = Date.now() + REMIND_COOLDOWN_MS;
                    Swal.fire(result.isFinal ? 'Final reminder sent' : 'Reminder sent', result.message, result.isFinal ? 'warning' : 'success');
                } else if (result.status === 'cooldown') {
                    if (result.sentToday) remindUsed[c.courseKey] = result.sentToday;
                    remindCooldown[c.courseKey] = Date.now() + (result.waitSec || 180) * 1000;
                    Swal.fire('Already sent', result.message, 'info');
                } else if (result.status === 'ended') {
                    Swal.fire('Class ended', result.message, 'info');
                } else if (result.status === 'limit') {
                    remindUsed[c.courseKey] = result.sentToday || REMIND_MAX_PER_DAY;
                    Swal.fire('Limit reached', result.message, 'info');
                } else {
                    Swal.fire('Not sent', result.message || 'Please try again.', 'warning');
                }
            } catch (err) {
                Swal.fire('Connection failed', 'Please check your network and try again.', 'error');
            }
            renderTodayTab();
        }

        function renderScheduleCards(list, emptyMsg) {
            if (!list || list.length === 0) return `<div style="text-align:center;color:#6c757d;padding:20px 0;">${emptyMsg}</div>`;
            return list.map((c, idx) => {
                if (c.cancelled) {
                    return `<div class="card" style="background:#F1EFE8;border-color:#B4B2A9;opacity:0.85;">
                        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:6px;">
                            <div style="font-size:15px;font-weight:bold;color:#5F5E5A;text-decoration:line-through;">${esc(c.courseKey)}</div>
                            <span style="padding:2px 8px;background:#F7C1C1;border-radius:6px;font-size:11px;font-weight:bold;color:#791F1F;">Cancelled</span>
                        </div>
                        <div style="font-size:13px;color:#5F5E5A;text-decoration:line-through;">${esc(c.timeStr)}</div>
                        ${c.leaveReason ? `<div style="margin-top:8px;padding:8px 10px;background:var(--warn-bg);border:1px solid var(--warn);border-radius:8px;font-size:13px;color:var(--warn-text);">&#128221; Reason: ${esc(c.leaveReason)}</div>` : ''}
                    </div>`;
                }
                return `<div class="card">
                    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:6px;">
                        <div style="font-size:15px;font-weight:bold;color:#333;">${esc(c.courseKey)}</div>
                        <div style="font-size:13px;font-weight:bold;color:#333;">${esc(c.timeStr)}</div>
                    </div>
                    ${c.material ? `<div style="font-size:13px;color:var(--text-soft);">${esc(c.material)}</div>` : ''}
                    ${remindButtonHtml(c, idx)}
                </div>`;
            }).join('');
        }

        function renderFeedbackCards(records) {
            if (!records || records.length === 0) return `<div style="text-align:center;color:#6c757d;padding:20px 0;">No students today.</div>`;
            return records.map(r => {
                const fb = (r.feedbackEn && r.feedbackEn !== 'No feedback yet.')
                    ? `<div style="font-size:13px;color:#555;font-style:italic;">${esc(r.feedbackEn)}</div>` : '';
                let hwBlock;
                if (r.homework && r.homework.hasSubmission) {
                    // 👑 學生可一次上傳多個檔案，E 欄存成「網址1, 網址2」，這裡拆開各給一個連結
                    const hwFileUrls = (r.homework.fileUrl && r.homework.fileUrl !== '無附件')
                        ? r.homework.fileUrl.split(/[,\s]+/).filter(u => /^https?:\/\//i.test(u)) : [];
                    const link = hwFileUrls.length > 0
                        ? '<div style="font-size:13px;margin-top:4px;">' + hwFileUrls.map((u, i) =>
                            `<a href="${esc(u)}" target="_blank" rel="noopener noreferrer" style="color:var(--warn);font-weight:bold;display:block;${i > 0 ? 'margin-top:4px;' : ''}">${hwFileUrls.length === 1 ? 'Open homework file' : 'Open homework file ' + (i + 1)}</a>`
                          ).join('') + '</div>' : '';
                    // 👑 學生留言獨立成醒目區塊 (綠色，與作業檔案分開)
                    const msgBlock = r.homework.comment
                        ? `<div style="background:#EEF2E4;padding:10px;border-radius:8px;border:1px solid var(--leaf);margin-bottom:8px;">
                               <div style="font-size:12px;color:var(--leaf);font-weight:bold;margin-bottom:3px;">💬 Student's Message / 學生留言</div>
                               <div style="font-size:13px;color:#333;line-height:1.5;">${esc(r.homework.comment)}</div>
                           </div>` : '';
                    hwBlock = `${msgBlock}<div style="background:var(--warn-bg);padding:10px;border-radius:8px;border:1px solid var(--warn);">
                        <div style="font-size:12px;color:var(--warn);font-weight:bold;">📤 Homework submitted${r.homework.course ? ' (' + esc(r.homework.course) + ')' : ''}</div>
                        <div style="font-size:12px;color:var(--warn);">🕐 ${esc(r.homework.submittedAt)}</div>
                        ${link}
                    </div>`;
                } else {
                    hwBlock = `<div style="background:#F1EFE8;padding:10px;border-radius:8px;border:1px solid #B4B2A9;font-size:13px;color:#5F5E5A;">📤 No homework submission yet</div>`;
                }
                return `<div class="card">
                    <div style="font-size:15px;font-weight:bold;color:#333;margin-bottom:10px;">${esc(r.courseKey)}</div>
                    <div style="background:var(--paper);padding:10px;border-radius:8px;border:1px solid var(--border-color);margin-bottom:10px;">
                        <div style="font-size:12px;color:var(--text-soft);">💬 Latest feedback${r.feedbackDate ? ' (' + esc(r.feedbackDate) + ')' : ''}</div>
                        <div style="font-size:13px;color:#333;">Material: ${esc(r.material)}</div>
                        ${fb}
                    </div>
                    ${hwBlock}
                </div>`;
            }).join('');
        }

        function switchTeacherTab(idx) {
            document.querySelectorAll('#teacher-tabs .tab').forEach(t => t.classList.remove('active'));
            document.querySelector(`#teacher-tabs .tab[data-ttab="${idx}"]`).classList.add('active');
            document.getElementById('t-tab-today').style.display = (idx === 0) ? 'block' : 'none';
            document.getElementById('t-tab-feedback').style.display = (idx === 1) ? 'block' : 'none';
            // 👑 日期膠囊跟著分頁更新
            const sum = document.getElementById('t-summary');
            if (idx === 0) {
                sum.style.display = 'inline-flex';
                sum.innerText = `Today · ${teacherData.todayDateStr} · ${teacherData.today.length} classes`;
            } else {
                sum.style.display = 'none'; // Feedback 分頁不顯示日期膠囊
            }
        }

        async function fetchDashboardData(userId) {
            try {
                const result = await apiGet('getDashboard');
                if (result.status === 'success' && result.data.length > 0) {
                    studentDataList = result.data;
                    renderTabs(true); renderStudentData(0);
                    document.getElementById('loading-screen').style.display = 'none';
                    document.getElementById('header').style.display = 'block';
                    document.getElementById('main-content').style.display = 'block'; document.getElementById('brand-bar').style.display = 'block';
                } else { document.getElementById('loading-text').innerText = result.message || "找不到您的專屬課程資料，請確認是否綁定。"; }
            } catch (err) { document.getElementById('loading-text').innerText = "連線失敗，請檢查網路或稍後再試。"; }
        }

        // 👑 分頁列：課程紀錄 / 價格優惠 / 課程須知
        //    withRecord = false 時 (體驗課、結訓、新好友) 只有價格優惠與課程須知
        function renderTabs(withRecord, defaultTabName) {
            const container = document.getElementById('tabs-container'); container.innerHTML = '';
            const setActive = (tab) => {
                container.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
                tab.classList.add('active');
            };
            const showInfo = (builder) => {
                const box = document.getElementById('info-content');
                box.innerHTML = builder();
                document.getElementById('main-content').style.display = 'none';
                box.style.display = 'block';
                window.scrollTo(0, 0);
            };

            const tabs = [];
            if (withRecord !== false) {
                tabs.push(['課程紀錄', () => {
                    document.getElementById('info-content').style.display = 'none';
                    document.getElementById('main-content').style.display = 'block';
                    renderStudentData(currentTabIndex);
                    window.scrollTo(0, 0);
                }]);
            }
            tabs.push(['價格優惠', () => showInfo(buildPricingHtml)]);
            tabs.push(['課程須知', () => showInfo(buildTermsHtml)]);

            // 👑 預設選取哪一個分頁：有指定就用指定的，沒有就第一個
            let activeIndex = 0;
            if (defaultTabName) {
                const idx = tabs.findIndex(([name]) => name === defaultTabName);
                if (idx !== -1) activeIndex = idx;
            }
            tabs.forEach(([name, onSelect], i) => {
                const tab = document.createElement('div');
                tab.className = `tab ${i === activeIndex ? 'active' : ''}`;
                tab.innerText = name;
                tab.onclick = () => { setActive(tab); onSelect(); };
                container.appendChild(tab);
            });
        }

        // 👑 同一家庭多位學生時，用膠囊按鈕在「課程紀錄」裡切換
        function renderStudentSwitch() {
            const box = document.getElementById('student-switch');
            if (!box) return;
            if (!studentDataList || studentDataList.length < 2) { box.style.display = 'none'; return; }
            box.innerHTML = studentDataList.map((student, i) =>
                `<span onclick="renderStudentData(${i})" style="cursor:pointer; padding:7px 14px; border-radius:16px; font-size:13px; font-weight:700; white-space:nowrap;
                    border:2px solid ${i === currentTabIndex ? 'var(--coffee)' : 'var(--line)'};
                    background:${i === currentTabIndex ? 'var(--coffee)' : '#FDFBF6'};
                    color:${i === currentTabIndex ? '#FFFFFF' : 'var(--text-soft)'};">${esc(student.studentName.split(' ')[0])}（${esc(student.courseType)}）</span>`
            ).join('');
            box.style.display = 'flex';
        }

        // 👑 顯示目前索引的那筆進度紀錄 (教材/回饋/作業/日期)
        // 👑 課堂筆記：老師在 class record 填的五個欄位。
        //    英文學習內容（更正、單字、發音）維持原文不翻譯。
        //    Corrections 支援「錯誤 -> 正確」或「錯誤 => 正確」，會自動排成✖／✔ 兩行。
        function renderClassNotes(notes) {
            const box = document.getElementById('class-notes');
            if (!box) return;
            if (!notes) { box.style.display = 'none'; box.innerHTML = ''; return; }

            const lines = t => (t || '').split(/\r?\n/).map(x => x.trim()).filter(Boolean);

            const block = (title, inner) => inner
                ? `<div style="margin-bottom:12px;">
                     <div style="font-size:11px; font-weight:700; letter-spacing:.5px; color:var(--leaf); margin-bottom:5px;">${title}</div>
                     ${inner}</div>` : '';

            const plain = t => lines(t).map(x =>
                `<div style="font-size:13px; line-height:1.65; color:var(--coffee-deep);">${esc(x)}</div>`).join('');

            const bullets = t => lines(t).map(x =>
                `<div style="font-size:13px; line-height:1.65; color:var(--coffee-deep); display:flex; gap:6px;"><span style="color:var(--blush);">•</span><span>${esc(x.replace(/^[-\u30fb\u2022]\s*/, ''))}</span></div>`).join('');

            const corrections = t => lines(t).map(x => {
                const m = x.split(/\s*(?:->|=>|\u2192)\s*/);
                if (m.length >= 2) {
                    return `<div style="margin-bottom:8px;">
                        <div style="font-size:13px; line-height:1.6; color:#9B3B3B;">✖️ ${esc(m[0])}</div>
                        <div style="font-size:13px; line-height:1.6; color:#3F6B3F; font-weight:600;">✔️ ${esc(m.slice(1).join(' '))}</div></div>`;
                }
                return `<div style="font-size:13px; line-height:1.65; color:var(--coffee-deep); margin-bottom:6px;">${esc(x)}</div>`;
            }).join('');

            let html = '';
            html += block('✅ GOOD', plain(notes.good));
            html += block('🎯 WORK ON', plain(notes.workOn));
            html += block('✏️ CORRECTIONS', corrections(notes.corrections));
            html += block('📚 NEW WORDS / GRAMMAR', bullets(notes.newWords));
            html += block('🗣️ PRONUNCIATION', bullets(notes.pronunciation));

            if (!html) { box.style.display = 'none'; box.innerHTML = ''; return; }

            box.style.display = 'block';
            box.innerHTML = `<div style="border:1.5px solid var(--border-color); border-radius:14px; padding:14px; background:#FDFBF6;">
                <div style="font-size:12px; font-weight:700; color:var(--coffee); letter-spacing:.5px; margin-bottom:12px; padding-bottom:8px; border-bottom:1.5px dashed var(--line);">📘 CLASS NOTES　課堂筆記</div>
                ${html}</div>`;
        }

        function renderProgress() {
            const rec = progressRecords[currentProgressIndex];
            if (!rec) return;

            // 上課日期
            const dateRow = document.getElementById('class-date-row');
            if (rec.classDate) {
                dateRow.style.display = 'block';
                document.getElementById('display-class-date').innerText = rec.classDate;
            } else {
                dateRow.style.display = 'none';
            }
            // 教材
            document.getElementById('display-material').innerText = rec.material;
            // 回饋
            document.getElementById('display-feedback-en').innerText = rec.feedbackEn;
            // 👑 課堂筆記（2026-11-30）
            renderClassNotes(rec.notes);
            // 作業 (跟著切換)
            const hwContainer = document.getElementById('homework-container');
            const hwText = rec.homework;
            if (!hwText || hwText.trim() === "" || hwText.trim().toLowerCase() === "無") {
                hwContainer.style.display = 'none';
            } else {
                hwContainer.style.display = 'flex';
                const hwContentEl = document.getElementById('display-homework');
                hwContentEl.innerHTML = '';
                // 👑 老師表單可上傳最多 5 個檔案，多個檔案時表單會存成「網址1, 網址2, ...」
                //    拆開後每個網址各給一個連結；只有 1 個檔案時維持原本文字
                const hwUrls = hwText.split(/[,\s]+/).filter(u => /^https?:\/\//i.test(u));
                if (hwText.startsWith('http') && hwUrls.length > 0) {
                    hwUrls.forEach((u, i) => {
                        const link = document.createElement('a');
                        link.href = u; link.target = '_blank'; link.rel = 'noopener noreferrer';
                        link.textContent = hwUrls.length === 1 ? '點擊下載作業附件' : `作業附件 ${i + 1}`;
                        link.style.display = 'block';
                        if (i > 0) link.style.marginTop = '6px';
                        hwContentEl.appendChild(link);
                    });
                } else {
                    hwContentEl.textContent = hwText;
                }
            }

            // 箭頭與頁碼 (只有超過1筆才顯示切換)
            const nav = document.getElementById('progress-nav');
            if (progressRecords.length > 1) {
                nav.style.display = 'flex';
                document.getElementById('progress-page').innerText = `${currentProgressIndex + 1} / ${progressRecords.length}`;
                // 到頭/到尾時箭頭變灰
                const prev = document.getElementById('progress-prev');
                const next = document.getElementById('progress-next');
                const atFirst = currentProgressIndex === 0;
                const atLast = currentProgressIndex === progressRecords.length - 1;
                prev.style.borderColor = atFirst ? 'var(--line)' : 'var(--blush)';
                prev.style.color = atFirst ? 'var(--line)' : 'var(--blush)';
                next.style.borderColor = atLast ? 'var(--line)' : 'var(--blush)';
                next.style.color = atLast ? 'var(--line)' : 'var(--blush)';
            } else {
                nav.style.display = 'none';
            }
        }

        // 👑 箭頭切換：dir = -1(較新) / +1(較舊)
        function changeProgress(dir) {
            const newIndex = currentProgressIndex + dir;
            if (newIndex < 0 || newIndex >= progressRecords.length) return; // 超出範圍不動作
            currentProgressIndex = newIndex;
            renderProgress();
        }

        function renderStudentData(index) {
            currentTabIndex = index; const data = studentDataList[index];
            renderStudentSwitch();
            renderRecordingsForCurrent();   // 👑 切課程時錄影區塊跟著換
            document.getElementById('display-name').innerText = data.studentName;
            // 👑 顯示格式：已上 X / 購買 Y ・剩餘 Z 堂 (購買堂數為 0 時只顯示剩餘，避免出現 0/0)
            if (data.totalClasses > 0) {
                document.getElementById('display-remaining').innerText = `已上 ${data.usedClasses} / ${data.totalClasses} 堂 ・ 剩餘 ${data.remainingClasses} 堂`;
            } else {
                document.getElementById('display-remaining').innerText = `剩餘堂數：${data.remainingClasses} 堂`;
            }
            // 👑 最近進度紀錄；第一段 (partial) 尚無資料時顯示載入中
            if (data.latestProgress === null && (!data.recentRecords || data.recentRecords.length === 0)) {
                progressRecords = [{ material: "載入中...", feedbackEn: "Loading...", feedbackZh: "", homework: "", classDate: "" }];
            } else {
                progressRecords = (data.recentRecords && data.recentRecords.length > 0) ? data.recentRecords : [data.latestProgress];
            }
            currentProgressIndex = 0;
            renderProgress();

            const listContainer = document.getElementById('upcoming-list'); listContainer.innerHTML = '';
            if (data.upcomingClasses.length === 0) {
                // 👑 第一段尚未取得課表 → 顯示載入中；已取得但真的沒課 → 顯示無排課
                listContainer.innerHTML = (data.latestProgress === null)
                    ? '<div style="text-align:center; color:var(--text-soft); padding:15px 0;">課表載入中...</div>'
                    : '<div style="text-align:center; color:var(--text-soft); padding:15px 0;">目前未來兩週尚無排課紀錄喔！</div>';
                return;
            }

            data.upcomingClasses.forEach(course => {
                const item = document.createElement('div'); item.className = 'class-item';

                if (course.cancelled) {
                    // 👑 已請假的課：日期時間劃掉 + 灰色 + 「請假」標籤 (保留時段、標註請假)
                    item.innerHTML = `<div class="class-info"><span class="class-date" style="text-decoration:line-through; color:var(--text-soft);">${course.dateStr}（${course.weekday}）${course.timeStr}</span><span class="class-type" style="color:#ADB5BD;">${data.courseType} Course</span></div>`;
                    const tag = document.createElement('span');
                    tag.innerText = '請假';
                    tag.style.cssText = 'padding:6px 14px; background:#F7C1C1; color:#791F1F; border-radius:8px; font-weight:bold; font-size:14px; white-space:nowrap;';
                    item.appendChild(tag);
                } else {
                    item.innerHTML = `<div class="class-info"><span class="class-date">${course.dateStr}（${course.weekday}）${course.timeStr}</span><span class="class-type">${data.courseType} Course</span></div>`;
                    const btn = document.createElement('button'); btn.className = 'btn-cancel';
                    if (course.canCancel) {
                        btn.innerText = '申請請假';
                        btn.onclick = () => handleCancelClass(course.eventId, course.startTimeMs, btn);
                    } else { btn.innerText = '不可取消'; btn.disabled = true; }
                    item.appendChild(btn);
                }
                listContainer.appendChild(item);
            });
        }

        // 👑 請假成功後，在該學生卡片最上方即時插入／更新橘色提醒框（不用關掉重開）
        function updateLeaveNotice(buttonElement, n) {
            const card = buttonElement.closest('.card');
            if (!card) return;
            let notice = card.querySelector('.leave-notice');
            if (!notice) {
                notice = document.createElement('div');
                notice.className = 'leave-notice';
                notice.style.cssText = 'background:var(--warn-bg); border:2px solid var(--warn); border-radius:12px; padding:12px 14px; margin-bottom:12px;';
                const title = card.querySelector('.card-title');
                if (title && title.nextSibling) card.insertBefore(notice, title.nextSibling);
                else card.appendChild(notice);
            }
            notice.innerHTML = `<div style="font-size:14px; font-weight:700; color:#7A4A2B; margin-bottom:8px;">這堂課本月已請假 ${n} 次</div>
                <div style="font-size:13px; color:#7A4A2B; line-height:1.6; border-top:1px solid rgba(122,74,43,0.2); padding-top:8px;"><b>請假規範</b><br>同一固定時段請假累計達 2 次（含）以上，平台將不再保留該時段，需重新預約。<br>如需保留原本的上課時間，請告知客服，謝謝您</div>`;
        }

        function handleCancelClass(eventId, startTimeMs, buttonElement) {
            // 👑 請假要填原因，系統會翻成英文讓老師看得懂
            Swal.fire({
                title: '申請請假',
                html: `<div style="text-align:left; background:#FBF0E4; border:1px solid var(--blush); border-radius:10px; padding:12px 14px; margin-bottom:14px; font-size:13px; color:#7A4A2B; line-height:1.7;">
                    <div style="font-weight:700; margin-bottom:6px;">請假規範</div>
                    ・請於上課前 1 小時通知，課程開始後該堂課視為已上課<br>
                    ・同一固定時段請假累計達 2 次（含）以上，將不再保留該時段<br>
                    ・如需保留原本的上課時間，請告知客服
                </div>`,
                input: 'textarea',
                inputLabel: '請簡短說明請假原因',
                inputPlaceholder: '例如：身體不舒服、學校活動、家庭因素',
                inputAttributes: { maxlength: 100 },
                icon: 'warning',
                showCancelButton: true,
                confirmButtonColor: 'var(--blush)',
                confirmButtonText: '送出請假',
                cancelButtonText: '先不要',
                inputValidator: (value) => (!value || !value.trim()) ? '請填寫請假原因' : undefined
            }).then(async (result) => {
                if (result.isConfirmed) {
                    const reason = (result.value || '').trim();
                    buttonElement.innerText = '處理中...'; buttonElement.disabled = true;
                    try {
                        // 👑 改用 POST 傳遞 (原本用 GET，userId/eventId 會留在網址列與伺服器 log 中)
                        const response = await fetch(GAS_WEB_APP_URL, {
                            method: 'POST',
                            headers: { 'Content-Type': 'text/plain;charset=utf-8' },
                            body: JSON.stringify({ action: 'liffCancel', userId: currentUserId, eventId: eventId, startTimeMs: startTimeMs, reason: reason })
                        });
                        const resultJson = await response.json();
                        if (resultJson.status === 'success') {
                            buttonElement.innerText = '已請假';
                            // 👑 本月第 2 次以上請假 → 成功訊息裡一併告知規範，並即時更新上方提醒框
                            const n = Number(resultJson.leavesThisMonth) || 0;
                            if (n >= 2) {
                                Swal.fire({
                                    icon: 'success',
                                    title: '已為您請假',
                                    html: `<div style="text-align:left; font-size:14px; line-height:1.7;">
                                        課程已順利請假。<br>
                                        這是這堂課本月第 <b>${n}</b> 次請假。<br><br>
                                        <div style="background:#FBF0E4; border:1px solid var(--blush); border-radius:10px; padding:12px 14px; color:#7A4A2B; font-size:13px; line-height:1.7;">
                                        <b>請假規範</b><br>
                                        同一固定時段請假累計達 2 次（含）以上，平台將不再保留該時段，需重新預約。<br>
                                        如需保留原本的上課時間，請告知客服，謝謝您
                                        </div></div>`,
                                    confirmButtonColor: 'var(--blush)'
                                });
                                updateLeaveNotice(buttonElement, n);
                            } else {
                                Swal.fire('成功！', '課程已順利請假。', 'success');
                            }
                        }
                        else { Swal.fire('無法取消', resultJson.message || '距離上課已不足 30 分鐘。', 'error'); buttonElement.innerText = '申請請假'; buttonElement.disabled = false; }
                    } catch (error) { Swal.fire('連線錯誤', '請稍後再試。', 'error'); buttonElement.innerText = '申請請假'; buttonElement.disabled = false; }
                }
            });
        }

        // 👑 一次最多幾個檔案
        const MAX_HW_FILES = 5;

        // 👑 把檔案轉成上傳用的 base64。
        //    照片先縮到長邊 1600px、JPEG 85%，一張 3MB 的手機照通常會降到 300KB 左右，
        //    這樣一次傳 5 張也不會超過 Apps Script 的請求上限。壓縮失敗時退回原檔。
        function readAsBase64(file) {
            return new Promise((resolve, reject) => {
                const reader = new FileReader();
                reader.onload = () => resolve({ name: file.name, mimeType: file.type || 'application/octet-stream', base64: reader.result.split(',')[1] });
                reader.onerror = () => reject(new Error('檔案讀取失敗'));
                reader.readAsDataURL(file);
            });
        }
        function fileToPayload(file) {
            if (!file.type || !file.type.startsWith('image/')) return readAsBase64(file);
            return new Promise((resolve) => {
                const url = URL.createObjectURL(file);
                const img = new Image();
                img.onload = () => {
                    try {
                        const MAX_EDGE = 1600;
                        let w = img.naturalWidth || img.width, hgt = img.naturalHeight || img.height;
                        const longest = Math.max(w, hgt);
                        if (longest > MAX_EDGE) { const r = MAX_EDGE / longest; w = Math.round(w * r); hgt = Math.round(hgt * r); }
                        const canvas = document.createElement('canvas');
                        canvas.width = w; canvas.height = hgt;
                        canvas.getContext('2d').drawImage(img, 0, 0, w, hgt);
                        const dataUrl = canvas.toDataURL('image/jpeg', 0.85);
                        URL.revokeObjectURL(url);
                        const base = (file.name || 'photo').replace(/\.[^.]+$/, '');
                        resolve({ name: base + '.jpg', mimeType: 'image/jpeg', base64: dataUrl.split(',')[1] });
                    } catch (e) {
                        URL.revokeObjectURL(url);
                        resolve(readAsBase64(file));
                    }
                };
                img.onerror = () => { URL.revokeObjectURL(url); resolve(readAsBase64(file)); };
                img.src = url;
            });
        }

        async function submitHomeworkToTeacher() {
            const fileInput = document.getElementById('hw-file');
            const message = document.getElementById('hw-message').value.trim();
            const currentStudent = studentDataList[currentTabIndex].studentName;

            if (!fileInput.files.length && !message) { Swal.fire('提示', '請選擇檔案或輸入留言！', 'info'); return; }
            Swal.fire({ title: '上傳分發中...', text: '正在將檔案安全投遞給外師，請勿關閉', allowOutsideClick: false, didOpen: () => Swal.showLoading() });

            try {
                // 👑 2026-11-23：改為支援多檔（最多 5 個），照片先在手機端壓縮再上傳
                const picked = Array.from(fileInput.files || []);
                if (picked.length > MAX_HW_FILES) {
                    Swal.fire('檔案太多', `一次最多 ${MAX_HW_FILES} 個檔案，請分兩次上傳`, 'warning'); return;
                }
                const filesData = [];
                for (const file of picked) {
                    if (!file.type.startsWith('image/') && file.size > 5 * 1024 * 1024) {
                        Swal.fire('檔案過大', `「${file.name}」超過 5MB，請改傳小一點的檔案`, 'warning'); return;
                    }
                    filesData.push(await fileToPayload(file));
                }

                const response = await fetch(GAS_WEB_APP_URL, {
                    method: 'POST',
                    headers: { 'Content-Type': 'text/plain;charset=utf-8' },
                    body: JSON.stringify({ action: 'uploadHomework', studentName: currentStudent, userId: currentUserId, message: message, filesData: filesData })
                });

                const resultJson = await response.json();
                if (resultJson.status === 'success') {
                    const cnt = Number(resultJson.fileCount) || 0;
                    Swal.fire('成功！', cnt > 0 ? `已送出 ${cnt} 個檔案給老師！` : '已送出給老師！', 'success');
                    document.getElementById('hw-message').value = ''; fileInput.value = '';
                } else { Swal.fire('提示', resultJson.message || '分發失敗，外師目前可能未綁定 LINE 註冊。', 'warning'); }
            } catch (err) { Swal.fire('錯誤', '連線失敗，請檢查設定。', 'error'); }
        }

        window.onload = initializeApp;
    </script>
</body>
</html>
