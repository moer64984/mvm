# mvm
1
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>《军团要塞2》曼恩 vs. 机器（MvM）服役之旅结算奖励模拟器</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-deep: #1a1714;
      --bg-panel: #2d2721;
      --bg-dark: #211c18;
      --border-metal: #4d4338;
      --text-cream: #ece3cc;
      --text-muted: #a69982;
      --tf-strange: #CF6A32;
      --tf-unique: #FFD700;
      --tf-aussie: #F5C542;
      --tf-spec: #8650AC;
      --tf-pro: #E4AE39;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", "Microsoft YaHei", sans-serif;
      background-color: var(--bg-deep);
      background-image:
        radial-gradient(circle at 18% 0%, rgba(207, 106, 50, 0.09) 0%, transparent 42%),
        radial-gradient(circle at 82% 100%, rgba(245, 197, 66, 0.07) 0%, transparent 45%),
        repeating-linear-gradient(45deg, rgba(255, 255, 255, 0.012) 0px, rgba(255, 255, 255, 0.012) 2px, transparent 2px, transparent 8px);
      color: var(--text-cream);
      min-height: 100vh;
      overflow-x: hidden;
    }

    .mann-panel {
      background: linear-gradient(180deg, #332c25 0%, #27221c 100%);
      border: 2px solid var(--border-metal);
      box-shadow: inset 0 1px 0 rgba(255, 245, 220, 0.08), 0 6px 18px rgba(0, 0, 0, 0.45);
      border-radius: 10px;
    }

    .mann-panel-dark {
      background: linear-gradient(180deg, #221d19 0%, #1b1714 100%);
      border: 2px solid #3d352c;
      box-shadow: inset 0 2px 8px rgba(0, 0, 0, 0.55);
      border-radius: 10px;
    }

    .mann-btn {
      background: linear-gradient(180deg, #4b4238 0%, #362f28 100%);
      border: 2px solid #685c4e;
      color: var(--text-cream);
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.14), 0 3px 0 #1f1b17;
      transition: all 0.12s ease;
    }
    .mann-btn:hover:not(:disabled) {
      background: linear-gradient(180deg, #5a4f43 0%, #433a31 100%);
      border-color: #827362;
      transform: translateY(-1px);
    }
    .mann-btn:active:not(:disabled) {
      transform: translateY(2px);
      box-shadow: 0 1px 0 #1f1b17;
    }
    .mann-btn:disabled { opacity: 0.45; cursor: not-allowed; }

    .mann-btn-primary {
      background: linear-gradient(180deg, #dc7c40 0%, #a94e1d 100%);
      border: 2px solid #f2a26b;
      color: #fff9ee;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.25), 0 4px 0 #5e290c, 0 6px 16px rgba(207, 106, 50, 0.3);
      transition: all 0.12s ease;
    }
    .mann-btn-primary:hover:not(:disabled) {
      background: linear-gradient(180deg, #e8894c 0%, #ba5722 100%);
      transform: translateY(-1px);
    }
    .mann-btn-primary:active:not(:disabled) {
      transform: translateY(2px);
      box-shadow: 0 1px 0 #5e290c;
    }
    .mann-btn-primary:disabled { opacity: 0.5; cursor: not-allowed; }

    .mann-btn-gold {
      background: linear-gradient(180deg, #f5c542 0%, #b88212 100%);
      border: 2px solid #ffe88a;
      color: #211502;
      font-weight: 800;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.45), 0 3px 0 #664504;
      transition: all 0.12s ease;
    }
    .mann-btn-gold:hover:not(:disabled) {
      background: linear-gradient(180deg, #ffd45c 0%, #cc9218 100%);
      transform: translateY(-1px);
    }
    .mann-btn-gold:active:not(:disabled) {
      transform: translateY(2px);
      box-shadow: 0 1px 0 #664504;
    }
    .mann-btn-gold:disabled { opacity: 0.45; cursor: not-allowed; }

    .australium-card {
      background: linear-gradient(135deg, #544012 0%, #2c2108 45%, #634a14 100%);
      border: 2px solid #F5C542 !important;
      box-shadow: 0 0 18px rgba(245, 197, 66, 0.38), inset 0 0 14px rgba(255, 224, 102, 0.2);
      position: relative;
      overflow: hidden;
    }
    .australium-card::after {
      content: "";
      position: absolute;
      top: -50%; left: -120%;
      width: 70%; height: 200%;
      background: linear-gradient(90deg, transparent, rgba(255, 245, 190, 0.45), transparent);
      transform: rotate(25deg);
      animation: sheenSweep 3.2s infinite ease-in-out;
      pointer-events: none;
    }

    .golden-pan-card {
      background: linear-gradient(135deg, #8f6608 0%, #3d2a02 38%, #c28d0c 75%, #ffe67a 100%);
      border: 2px solid #fff5ad !important;
      box-shadow: 0 0 28px rgba(255, 225, 80, 0.8), 0 0 55px rgba(255, 190, 20, 0.42), inset 0 0 22px rgba(255, 245, 175, 0.45);
      position: relative;
      overflow: hidden;
      animation: panPulse 1.9s infinite alternate ease-in-out;
    }
    .golden-pan-card::after {
      content: "";
      position: absolute;
      top: -50%; left: -120%;
      width: 80%; height: 200%;
      background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.72), transparent);
      transform: rotate(25deg);
      animation: sheenSweep 1.7s infinite ease-in-out;
      pointer-events: none;
    }

    @keyframes sheenSweep {
      0% { left: -120%; }
      45% { left: 165%; }
      100% { left: 165%; }
    }
    @keyframes panPulse {
      0% { box-shadow: 0 0 22px rgba(255, 225, 80, 0.65), 0 0 42px rgba(255, 190, 20, 0.35); }
      100% { box-shadow: 0 0 38px rgba(255, 240, 125, 0.95), 0 0 68px rgba(255, 200, 30, 0.68); }
    }
    @keyframes itemPop {
      0% { opacity: 0; transform: scale(0.78) translateY(8px); }
      70% { opacity: 1; transform: scale(1.03) translateY(-2px); }
      100% { opacity: 1; transform: scale(1) translateY(0); }
    }
    .animate-item-pop { animation: itemPop 0.3s cubic-bezier(0.22, 1, 0.36, 1) forwards; }

    .australium-text {
      background: linear-gradient(180deg, #fff6bd 0%, #F5C542 50%, #c98f12 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    #tf2Tooltip {
      position: fixed;
      z-index: 60;
      pointer-events: none;
      max-width: 300px;
      background: rgba(24, 21, 18, 0.97);
      border: 2px solid #5e5244;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.78);
      border-radius: 8px;
      padding: 10px 12px;
      display: none;
    }

    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-track { background: #1a1714; }
    ::-webkit-scrollbar-thumb { background: #4d4338; border-radius: 4px; }
    ::-webkit-scrollbar-thumb:hover { background: #6b5e4f; }
  </style>
</head>
<body class="antialiased selection:bg-[#CF6A32] selection:text-white pb-12">

  <!-- Hover Item Detail Tooltip -->
  <div id="tf2Tooltip"></div>

  <!-- Golden Frying Pan Server-Wide Announcement Banner -->
  <div id="goldenPanBanner" class="fixed inset-x-0 top-0 z-50 hidden px-4 pt-4 pointer-events-none">
    <div class="max-w-3xl mx-auto bg-gradient-to-r from-[#3a2804] via-[#755006] to-[#3a2804] border-2 border-[#ffe875] rounded-xl p-4 shadow-[0_0_45px_rgba(245,197,66,0.75)] pointer-events-auto flex items-center justify-between gap-4 animate-item-pop">
      <div class="flex items-center gap-3.5">
        <div class="w-12 h-12 rounded-lg bg-[#241802] border border-[#F5C542] flex items-center justify-center shrink-0">
          <svg viewBox="0 0 64 64" class="w-9 h-9">
            <defs>
              <linearGradient id="bannerPanGrad" x1="0" y1="0" x2="1" y2="1">
                <stop offset="0%" stop-color="#fff8c4"/>
                <stop offset="50%" stop-color="#F5C542"/>
                <stop offset="100%" stop-color="#b8820a"/>
              </linearGradient>
            </defs>
            <circle cx="24" cy="24" r="16" fill="url(#bannerPanGrad)" stroke="#fff3a1" stroke-width="2.5"/>
            <circle cx="24" cy="24" r="11" fill="#c79112" opacity="0.55"/>
            <rect x="35" y="34" width="22" height="7" rx="3" transform="rotate(42 35 34)" fill="url(#bannerPanGrad)" stroke="#fff3a1" stroke-width="1.5"/>
          </svg>
        </div>
        <div>
          <div class="text-[11px] font-extrabold tracking-widest uppercase text-[#ffe875]">《军团要塞2》全服系统广播</div>
          <div class="text-base sm:text-lg font-black text-[#fff7d1]">你刚刚获得了 <span class="text-[#F5C542] underline decoration-[#ffe875]">奇异 黄金平底锅</span>！</div>
          <div id="goldenPanBannerSub" class="text-xs text-[#e6cf8b] mt-0.5">全服务器玩家都听到了清脆的黄金平底锅敲击声！</div>
        </div>
      </div>
      <button onclick="hideGoldenPanBanner()" class="mann-btn px-3 py-1.5 rounded-lg text-xs font-bold shrink-0">收起</button>
    </div>
  </div>

  <!-- Reset Confirmation Modal -->
  <div id="resetModal" class="fixed inset-0 z-50 hidden bg-black/75 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="mann-panel max-w-md w-full p-6 animate-item-pop">
      <h3 class="text-lg font-extrabold text-[#ece3cc] flex items-center gap-2">
        <span class="w-2.5 h-2.5 rounded-full bg-[#b8383b] inline-block"></span>
        重置曼恩升级存档？
      </h3>
      <p class="text-sm text-[#a69982] mt-2 leading-relaxed">
        此操作将清空你的所有服役之旅轮数、门票消费、财务账本、高价值历史记录以及澳元素图鉴（汇率设置将保留），且无法恢复。确定要重置吗？
      </p>
      <div class="mt-5 flex justify-end gap-3">
        <button onclick="closeResetModal()" class="mann-btn px-4 py-2 rounded-lg text-sm font-semibold">取消</button>
        <button onclick="confirmReset()" class="bg-[#b8383b] hover:bg-[#cc4145] border-2 border-[#e06366] text-white px-4 py-2 rounded-lg text-sm font-bold shadow">确认重置</button>
      </div>
    </div>
  </div>

  <!-- Top Header -->
  <header class="border-b-2 border-[#3f372e] bg-[#201c18]/95 sticky top-0 z-30 backdrop-blur-sm">
    <div class="max-w-7xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-lg bg-gradient-to-br from-[#CF6A32] to-[#873b13] border-2 border-[#f2a26b] flex items-center justify-center shadow-md shrink-0">
          <svg viewBox="0 0 40 40" class="w-7 h-7 text-[#fff5e0]" fill="currentColor">
            <path d="M20 4l2.8 4.2 5-.9.9 5L33 15l-2.5 4.4L33 24l-4.3 2.7-.9 5-5-.9L20 35l-2.8-4.2-5 .9-.9-5L7 24l2.5-4.4L7 15l4.3-2.7.9-5 5 .9L20 4zm0 9a7 7 0 100 14 7 7 0 000-14z"/>
          </svg>
        </div>
        <div>
          <h1 class="text-base sm:text-xl font-black tracking-tight text-[#ece3cc] leading-tight">
            曼恩 vs. 机器（MvM）服役之旅结算奖励模拟器
          </h1>
          <p class="text-[11px] sm:text-xs text-[#a69982]">2026.12 STN.Trading / backpack.tf / Mannco.store 真实行情校准</p>
        </div>
      </div>

      <!-- Quick Rate Switcher & Controls -->
      <div class="flex flex-wrap items-center gap-2">
        <div class="flex items-center bg-[#1a1714] border border-[#4d4338] rounded-lg p-0.5 text-[11px] font-bold">
          <button id="quickRateCash" onclick="setCnyPreset('cash')" class="px-2.5 py-1 rounded-md transition-colors bg-[#CF6A32] text-white">现金 ¥11.50</button>
          <button id="quickRateSteam" onclick="setCnyPreset('steam')" class="px-2.5 py-1 rounded-md transition-colors text-[#a69982] hover:text-[#ece3cc]">Steam ¥14.70</button>
        </div>
        <button onclick="switchTab('prices')" class="mann-btn px-2.5 py-1.5 rounded-lg text-xs font-semibold text-[#FFD700]">
          1🔑=<span id="headerRefRate">83.88</span>ref
        </button>
        <button id="soundToggleBtn" onclick="toggleSound()" class="mann-btn px-2.5 py-1.5 rounded-lg text-xs font-semibold flex items-center gap-1">
          <span id="soundIcon">🔊</span>
          <span id="soundLabel" class="hidden sm:inline">音效: 开</span>
        </button>
        <button onclick="openResetModal()" class="mann-btn px-2.5 py-1.5 rounded-lg text-xs font-semibold text-[#e68a8a] hover:text-white">
          重置
        </button>
      </div>
    </div>
  </header>

  <main class="max-w-7xl mx-auto px-4 mt-5 space-y-5">

    <!-- Quick Summary Bar -->
    <section class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3">
      <div class="mann-panel p-3.5">
        <div class="text-[11px] font-bold text-[#a69982]">累计服役之旅</div>
        <div id="statTotalTours" class="text-xl sm:text-2xl font-black text-[#ece3cc] mt-0.5">0 轮</div>
        <div id="statDryStreak" class="text-[11px] text-[#CF6A32] mt-0.5 font-semibold">已连续 0 轮未出澳</div>
      </div>
      <div class="mann-panel p-3.5">
        <div class="text-[11px] font-bold text-[#a69982]">总成本支出</div>
        <div id="statSpentCny" class="text-xl sm:text-2xl font-black text-[#ece3cc] mt-0.5">¥0.0</div>
        <div id="statSpentSub" class="text-[11px] text-[#a69982] mt-0.5 truncate">0 张门票 · 0 ref</div>
      </div>
      <div class="mann-panel p-3.5">
        <div class="text-[11px] font-bold text-[#a69982]">战利品总估值</div>
        <div id="statLootCny" class="text-xl sm:text-2xl font-black text-[#FFD700] mt-0.5">¥0.0</div>
        <div id="statLootKeys" class="text-[11px] text-[#a69982] mt-0.5 truncate">0.00 ref</div>
      </div>
      <div class="mann-panel p-3.5">
        <div class="text-[11px] font-bold text-[#a69982]">净盈亏 / ROI</div>
        <div id="statNetPnl" class="text-xl sm:text-2xl font-black text-[#ece3cc] mt-0.5">¥0.0</div>
        <div id="statRoi" class="text-[11px] text-[#a69982] mt-0.5">回报率 0.0%</div>
      </div>
      <div class="mann-panel p-3.5 border-[#7a6125]">
        <div class="text-[11px] font-bold text-[#F5C542]">奇异 澳元素武器</div>
        <div id="statAussieCount" class="text-xl sm:text-2xl font-black australium-text mt-0.5">0</div>
        <div id="statAussieRate" class="text-[11px] text-[#a69982] mt-0.5">实测出货率 0.00%</div>
      </div>
      <div class="mann-panel p-3.5 border-[#99781c]">
        <div class="text-[11px] font-bold text-[#ffe875]">奇异 黄金平底锅</div>
        <div id="statPanCount" class="text-xl sm:text-2xl font-black text-[#ffe875] mt-0.5">0</div>
        <div class="text-[11px] text-[#a69982] mt-0.5">4,350 钥匙 · 0.0053%</div>
      </div>
    </section>

    <!-- Tour Selection Grid -->
    <section>
      <div class="flex flex-wrap items-center justify-between gap-2 mb-2.5">
        <h2 class="text-sm font-extrabold text-[#a69982]">选择曼恩升级服役之旅行动</h2>
        <div class="flex flex-wrap items-center gap-3 text-xs text-[#a69982]">
          <div class="flex items-center gap-1.5">
            <span>小队剩余代金券：</span>
            <select id="voucherSelect" onchange="updateVoucherCount(this.value)" class="bg-[#211c18] border border-[#5a4f43] rounded-md px-2 py-1 text-[#ece3cc] font-bold focus:outline-none focus:border-[#CF6A32]">
              <option value="0">0 张</option>
              <option value="1">1 张 (+1 额外掉落)</option>
              <option value="2">2 张 (+2 额外掉落)</option>
              <option value="3">3 张 (+3 额外掉落)</option>
              <option value="4">4 张 (+4 额外掉落)</option>
              <option value="5">5 张 (+5 额外掉落)</option>
              <option value="6">6 张 (+6 额外掉落)</option>
            </select>
          </div>
          <label class="inline-flex items-center gap-1.5 cursor-pointer select-none text-[#d4cbb8] hover:text-white">
            <input type="checkbox" id="voucherCostCheckbox" onchange="toggleVoucherCost(this.checked)" class="accent-[#CF6A32] w-3.5 h-3.5 rounded" />
            <span>计入个人代金券成本 (72.11 ref/张)</span>
          </label>
        </div>
      </div>
      <div id="tourCardsContainer" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3">
        <!-- Injected by JS -->
      </div>
    </section>

    <!-- Main 5-Tab Workspace -->
    <section class="mann-panel overflow-hidden">
      <div class="flex flex-wrap border-b-2 border-[#4d4338] bg-[#221d19]">
        <button onclick="switchTab('loot')" id="tabBtn-loot" class="tab-btn px-4 sm:px-5 py-3.5 text-xs sm:text-sm font-extrabold border-b-2 border-[#CF6A32] text-[#ece3cc] bg-[#2f2923]">
          🎁 战利品展示
        </button>
        <button onclick="switchTab('collection')" id="tabBtn-collection" class="tab-btn px-4 sm:px-5 py-3.5 text-xs sm:text-sm font-bold border-b-2 border-transparent text-[#a69982] hover:text-[#ece3cc]">
          🏆 澳元素图鉴 <span id="tabCollectionCount" class="ml-1 text-[11px] px-1.5 py-0.5 rounded bg-[#383028] text-[#F5C542]">0/20</span>
        </button>
        <button onclick="switchTab('ledger')" id="tabBtn-ledger" class="tab-btn px-4 sm:px-5 py-3.5 text-xs sm:text-sm font-bold border-b-2 border-transparent text-[#a69982] hover:text-[#ece3cc]">
          📒 财务账本 <span id="tabHistoryCount" class="ml-1 text-[11px] px-1.5 py-0.5 rounded bg-[#383028] text-[#FFD700]">0</span>
        </button>
        <button onclick="switchTab('prices')" id="tabBtn-prices" class="tab-btn px-4 sm:px-5 py-3.5 text-xs sm:text-sm font-bold border-b-2 border-transparent text-[#a69982] hover:text-[#ece3cc]">
          💰 参考价位表
        </button>
        <button onclick="switchTab('rates')" id="tabBtn-rates" class="tab-btn px-4 sm:px-5 py-3.5 text-xs sm:text-sm font-bold border-b-2 border-transparent text-[#a69982] hover:text-[#ece3cc]">
          📊 爆率与译名说明
        </button>
      </div>

      <!-- TAB 1: 战利品展示 -->
      <div id="tabPanel-loot" class="p-4 sm:p-6">
        <div class="flex flex-wrap items-center justify-between gap-4 border-b border-[#4d4338] pb-4">
          <div class="flex items-center gap-3.5">
            <div id="stageBadgeIcon" class="w-12 h-12 rounded-xl bg-[#211c18] border-2 border-[#685c4e] flex items-center justify-center shrink-0"></div>
            <div>
              <div class="flex items-center gap-2 flex-wrap">
                <h2 id="stageTourName" class="text-lg sm:text-xl font-black text-[#ece3cc]">双城行动</h2>
                <span id="stageTourBadge" class="text-xs font-bold px-2 py-0.5 rounded bg-[#4b4238] text-[#FFD700]">第 0 轮服役之旅</span>
              </div>
              <p id="stageTourSub" class="text-xs text-[#a69982] mt-0.5"></p>
            </div>
          </div>

          <div id="oilSpillNotice" class="hidden text-xs font-bold px-3 py-1.5 rounded-lg bg-[#b8383b]/25 border border-[#b8383b] text-[#ff9999]">
            ⚠️ 注意：漏油行动不掉落澳元素武器与黄金平底锅
          </div>
        </div>

        <!-- Action Buttons -->
        <div class="mt-4 flex flex-wrap items-center gap-2.5">
          <button id="btnRunOne" onclick="startSingleTour()" class="mann-btn-primary px-5 py-3 rounded-xl text-sm sm:text-base font-extrabold flex items-center gap-2">
            <span>📦 单轮结算</span>
            <span id="btnRunOneCost" class="text-xs bg-black/25 px-2 py-0.5 rounded-md">4 张门票</span>
          </button>
          <button id="btnRun10" onclick="runBatchTours(10)" class="mann-btn px-4 py-3 rounded-xl text-sm font-bold">连刷 10 轮</button>
          <button id="btnRun100" onclick="runBatchTours(100)" class="mann-btn px-4 py-3 rounded-xl text-sm font-bold">连刷 100 轮</button>
          <button id="btnHuntAussie" onclick="huntUntilRare('australium')" class="mann-btn-gold px-4 py-3 rounded-xl text-sm">✨ 刷到出澳元素</button>
          <button id="btnHuntPan" onclick="huntUntilRare('pan')" class="mann-btn px-4 py-3 rounded-xl text-sm font-bold border-[#F5C542] text-[#ffe875]">🍳 挑战黄金平底锅</button>
        </div>

        <!-- Async Hunt Progress Bar -->
        <div id="huntProgressBox" class="hidden mt-4 mann-panel-dark p-3.5 border-[#F5C542]/60">
          <div class="flex items-center justify-between gap-3 mb-2">
            <div class="flex items-center gap-2">
              <span class="w-2.5 h-2.5 rounded-full bg-[#F5C542] animate-ping"></span>
              <span id="huntStatusText" class="text-sm font-bold text-[#ffe875]">高速模拟中...</span>
            </div>
            <button onclick="cancelHunt()" class="bg-[#b8383b] hover:bg-[#cf4044] text-white text-xs font-bold px-3 py-1 rounded-md">停止模拟</button>
          </div>
          <div class="w-full h-2.5 bg-[#161310] rounded-full overflow-hidden border border-[#3f372e]">
            <div id="huntProgressBar" class="h-full bg-gradient-to-r from-[#CF6A32] via-[#F5C542] to-[#ffe875] w-1/4 transition-all duration-150"></div>
          </div>
          <div id="huntLiveStats" class="text-xs text-[#a69982] mt-1.5">已模拟 0 轮 · 成本 ¥0</div>
        </div>

        <!-- Loot Crate Stage -->
        <div id="lootStage" class="mt-5 mann-panel-dark p-4 sm:p-5 min-h-[270px] flex flex-col justify-center">
          <div id="stageEmptyState" class="text-center py-8">
            <div class="w-16 h-16 mx-auto mb-3 rounded-2xl bg-[#2a241e] border-2 border-[#4d4338] flex items-center justify-center opacity-85">
              <svg viewBox="0 0 64 64" class="w-10 h-10" fill="none">
                <rect x="10" y="16" width="44" height="36" rx="4" fill="#362e26" stroke="#685c4e" stroke-width="2.5"/>
                <path d="M10 28h44M26 16v36M38 16v36" stroke="#685c4e" stroke-width="2"/>
                <rect x="27" y="24" width="10" height="8" rx="1.5" fill="#CF6A32" stroke="#f2a26b" stroke-width="1.5"/>
              </svg>
            </div>
            <p class="text-base font-bold text-[#ece3cc]">准备好结算曼恩升级战利品了吗？</p>
            <p class="text-xs text-[#a69982] mt-1">点击上方「单轮结算」逐个开启战利品箱，悬停任意物品可查看精确钥匙 + ref 与人民币估值！</p>
          </div>

          <div id="stageActiveContent" class="hidden space-y-5">
            <div>
              <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                <div class="flex items-center gap-2 flex-wrap">
                  <span class="text-xs font-black px-2 py-0.5 rounded bg-[#CF6A32]/25 text-[#f2a26b] border border-[#CF6A32]/50">服役之旅通关战利品</span>
                  <span id="crateCountHint" class="text-xs sm:text-sm font-extrabold text-[#F5C542]"></span>
                </div>
                <div class="flex items-center gap-2">
                  <button id="btnOpenAllCrates" onclick="openAllRemainingCrates()" class="hidden mann-btn-gold px-3 py-1 rounded-lg text-xs">⚡ 一键全部打开</button>
                  <span id="lastTourSummary" class="text-xs text-[#a69982]"></span>
                </div>
              </div>
              <div id="tourLootRow" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3"></div>
            </div>

            <div class="pt-3 border-t border-[#383028]">
              <div class="flex flex-wrap items-center justify-between gap-1 mb-2">
                <span class="text-xs font-bold text-[#a69982]">任务掉落（机器人零件 / 常规武器 / 小队剩余代金券）</span>
                <span id="missionLootValue" class="text-xs font-semibold text-[#a69982]"></span>
              </div>
              <div id="missionLootRow" class="flex flex-wrap gap-2"></div>
            </div>
          </div>
        </div>
      </div>

      <!-- TAB 2: 澳元素图鉴 -->
      <div id="tabPanel-collection" class="hidden p-4 sm:p-6">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
          <div>
            <h3 class="text-base font-extrabold text-[#ece3cc]">奇异 澳元素武器与黄金平底锅图鉴（共 20 件）</h3>
            <p class="text-xs text-[#a69982]">参考 2026.12 STN.Trading 实测价；奇异 澳元素苏格兰斩首剑权重最低（约占澳元素池 1.5%）。</p>
          </div>
          <div id="collectionProgressText" class="text-sm font-black text-[#F5C542]">已解锁 0 / 20</div>
        </div>
        <div id="collectionContainer" class="space-y-4"></div>
      </div>

      <!-- TAB 3: 财务账本 -->
      <div id="tabPanel-ledger" class="hidden p-4 sm:p-6 space-y-5">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-3">
          <div class="mann-panel-dark p-4">
            <div class="text-xs text-[#a69982]">总成本支出明细</div>
            <div id="ledgerSpent" class="text-lg sm:text-xl font-black text-[#ece3cc] mt-1">¥0.0</div>
            <div id="ledgerTickets" class="text-xs text-[#a69982] mt-1"></div>
          </div>
          <div class="mann-panel-dark p-4">
            <div class="text-xs text-[#a69982]">战利品总估值</div>
            <div id="ledgerValue" class="text-lg sm:text-xl font-black text-[#FFD700] mt-1">¥0.0</div>
            <div id="ledgerRateInfo" class="text-xs text-[#a69982] mt-1"></div>
          </div>
          <div class="mann-panel-dark p-4">
            <div class="text-xs text-[#a69982]">综合盈亏与回报率（ROI）</div>
            <div id="ledgerPnl" class="text-lg sm:text-xl font-black text-[#ece3cc] mt-1">¥0.0 (0.0%)</div>
            <div id="ledgerToursBreakdown" class="text-xs text-[#a69982] mt-1"></div>
          </div>
        </div>

        <div>
          <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
            <h3 class="text-sm font-extrabold text-[#ece3cc]">高价值掉落历史记录</h3>
            <div class="flex flex-wrap gap-1.5">
              <button onclick="setHistoryFilter('all')" data-hfilter="all" class="h-filter-btn px-3 py-1 rounded-lg text-xs font-bold bg-[#CF6A32] text-white">全部高价值</button>
              <button onclick="setHistoryFilter('aussie')" data-hfilter="aussie" class="h-filter-btn px-3 py-1 rounded-lg text-xs font-bold bg-[#211c18] text-[#F5C542] border border-[#4d4338]">澳元素与金锅</button>
              <button onclick="setHistoryFilter('pro')" data-hfilter="pro" class="h-filter-btn px-3 py-1 rounded-lg text-xs font-bold bg-[#211c18] text-[#E4AE39] border border-[#4d4338]">职业连杀制造器</button>
              <button onclick="setHistoryFilter('botkiller')" data-hfilter="botkiller" class="h-filter-btn px-3 py-1 rounded-lg text-xs font-bold bg-[#211c18] text-[#CF6A32] border border-[#4d4338]">稀有机器人杀手</button>
            </div>
          </div>
          <div id="historyGrid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3"></div>
        </div>
      </div>

      <!-- TAB 4: 参考价位表 -->
      <div id="tabPanel-prices" class="hidden p-4 sm:p-6 space-y-6">
        <!-- Currency & Exchange Calibration Panel -->
        <div class="mann-panel-dark p-4 sm:p-5 border-[#CF6A32]/50">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
            <h3 class="text-base font-extrabold text-[#FFD700]">⚙️ 实时货币与汇率校准（修改后全站同步重算）</h3>
            <button onclick="resetDefaultRates()" class="mann-btn px-3 py-1 rounded-lg text-xs font-semibold">恢复 2026.12 默认行情</button>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <!-- Ref per Key -->
            <div class="bg-[#27221c] border border-[#4d4338] rounded-lg p-3">
              <label class="block text-xs font-bold text-[#a69982] mb-1.5">1 曼恩公司补给箱钥匙 = ? 精炼金属 (ref)</label>
              <div class="flex items-center gap-2">
                <input id="inputRefPerKey" type="number" step="0.11" min="10" max="500" onchange="updateCustomRates()"
                       class="w-full bg-[#1a1714] border border-[#5a4f43] rounded-md px-3 py-1.5 text-sm font-black text-[#FFD700] focus:outline-none focus:border-[#CF6A32]" />
                <span class="text-xs font-bold text-[#a69982] shrink-0">ref</span>
              </div>
              <p class="text-[11px] text-[#8c806c] mt-1.5">默认 83.88 ref（STN.Trading 实时报价）</p>
            </div>

            <!-- CNY per Key -->
            <div class="bg-[#27221c] border border-[#4d4338] rounded-lg p-3">
              <label class="block text-xs font-bold text-[#a69982] mb-1.5">钥匙人民币汇率 (¥ / 钥匙)</label>
              <div class="flex items-center gap-1.5 mb-2">
                <button onclick="setCnyPreset('cash')" id="btnPresetCash" class="flex-1 py-1 rounded text-[11px] font-bold bg-[#CF6A32] text-white">第三方现金 ¥11.50</button>
                <button onclick="setCnyPreset('steam')" id="btnPresetSteam" class="flex-1 py-1 rounded text-[11px] font-bold bg-[#1a1714] text-[#a69982] border border-[#4d4338]">Steam 市场 ¥14.70</button>
              </div>
              <div class="flex items-center gap-2">
                <span class="text-xs font-bold text-[#a69982]">自定义 ¥</span>
                <input id="inputKeyCny" type="number" step="0.1" min="1" max="100" onchange="updateCustomRates()"
                       class="w-full bg-[#1a1714] border border-[#5a4f43] rounded-md px-2.5 py-1 text-sm font-black text-[#ece3cc] focus:outline-none focus:border-[#CF6A32]" />
              </div>
            </div>

            <!-- Ticket Pricing Mode -->
            <div class="bg-[#27221c] border border-[#4d4338] rounded-lg p-3">
              <label class="block text-xs font-bold text-[#a69982] mb-1.5">服役之旅门票计价模式</label>
              <div class="flex flex-col gap-1.5">
                <button onclick="setTicketMode('stn')" id="btnTicketStn" class="text-left px-2.5 py-1.5 rounded text-xs font-bold bg-[#CF6A32] text-white">
                  STN.Trading 交易价：37.44 ref / 张
                </button>
                <button onclick="setTicketMode('store')" id="btnTicketStore" class="text-left px-2.5 py-1.5 rounded text-xs font-bold bg-[#1a1714] text-[#a69982] border border-[#4d4338]">
                  官方商店原价：$0.99（约 ¥7.00 / 张）
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- Australium & Golden Pan Table -->
        <div class="mann-panel-dark p-4">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
            <h3 class="text-sm sm:text-base font-extrabold text-[#F5C542]">全部 19 把奇异澳元素武器 + 黄金平底锅（STN.Trading / Mannco.store 核对）</h3>
            <span class="text-[11px] text-[#a69982]">按估值从高到低排列</span>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs sm:text-sm">
              <thead>
                <tr class="border-b border-[#4d4338] text-[#a69982]">
                  <th class="py-2 pr-3">武器名称（TF2 中文维基）</th>
                  <th class="py-2 pr-3">兵种</th>
                  <th class="py-2 pr-3">精确估值（钥匙 + ref）</th>
                  <th class="py-2 pr-3">人民币估值</th>
                  <th class="py-2">行情来源</th>
                </tr>
              </thead>
              <tbody id="priceTableAussieBody" class="divide-y divide-[#332c25]"></tbody>
            </table>
          </div>
        </div>

        <!-- Robot Parts & Botkillers --