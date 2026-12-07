<!DOCTYPE html>
<html lang="vi" class="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PhysicaBook — Sách Tương Tác & Ôn Thi Vật Lí Toàn Diện</title>
  <script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']],
      displayMath: [['$$', '$$'], ['\\[', '\\]']]
    },
    svg: { fontCache: 'global' }
  };
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"></script>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts: Inter & Merriweather -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:ital,wght@0,400;0,500;0,600;0,700;0,800;1,400&family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;700&family=Merriweather:ital,wght@0,400;0,700;1,400&family=Noto+Serif:ital,wght@0,400;0,700;1,400&display=swap&subset=vietnamese" rel="stylesheet">

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <!-- KaTeX for crisp Physics & Math formulas -->
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.css">
  <script src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/contrib/auto-render.min.js"></script>
  <script defer src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>

  <script>
    if (window.tailwind) {
      tailwind.config = {
        darkMode: 'class',
        theme: {
          extend: {
            fontFamily: {
              sans: ['"Be Vietnam Pro"', 'Inter', 'system-ui', '-apple-system', 'sans-serif'],
              serif: ['Merriweather', '"Noto Serif"', 'Georgia', 'serif'],
              mono: ['"JetBrains Mono"', 'ui-monospace', 'SFMono-Regular', 'monospace']
            },
            colors: {
              paper: {
                light: '#FDFBF7',
                card: '#FFFFFF',
                border: '#E8E2D5',
                dark: '#0F172A',
                darkCard: '#1E293B',
                darkBorder: '#334155'
              },
              science: {
                blue: '#1E3A8A',
                teal: '#0D9488',
                amber: '#F59E0B',
                rose: '#E11D48'
              }
            }
          }
        }
      };
    }
  </script>

  <style>
    /* Custom scrollbar & Book page aesthetics */
    body {
      font-family: 'Be Vietnam Pro', 'Inter', system-ui, -apple-system, sans-serif;
      font-feature-settings: "kern" 1, "liga" 1;
      text-rendering: optimizeLegibility;
      background-color: #FDFBF7;
      color: #1E293B;
      transition: background-color 0.3s ease, color 0.3s ease;
    }
    .font-serif {
      font-family: 'Merriweather', 'Noto Serif', Georgia, serif;
    }
    .font-mono {
      font-family: 'JetBrains Mono', ui-monospace, SFMono-Regular, monospace;
    }
    .katex, .katex * {
      font-family: KaTeX_Main, 'Noto Serif', 'Times New Roman', serif !important;
    }
    .katex .mtext {
      font-family: 'Be Vietnam Pro', 'Noto Serif', sans-serif !important;
    }
    header.sticky {
      background-color: rgba(242, 246, 242, 0.96);
    }
    html.dark body {
      background-color: #0B1120;
      background-image: linear-gradient(145deg, rgba(13, 148, 136, 0.08), transparent 48%, rgba(245, 158, 11, 0.025));
      color: #F1F5F9;
    }
    html.dark header.sticky {
      background-color: rgba(15, 23, 42, 0.96);
    }
    .book-shadow {
      box-shadow: 0 10px 30px -5px rgba(30, 58, 138, 0.08), 0 4px 10px -2px rgba(0, 0, 0, 0.04);
    }
    html.dark .book-shadow {
      box-shadow: 0 10px 30px -5px rgba(0, 0, 0, 0.5);
    }
    .duo-btn {
      transition: all 0.15s cubic-bezier(0.4, 0, 0.2, 1);
      border-bottom-width: 4px;
    }
    .duo-btn:active {
      transform: translateY(2px);
      border-bottom-width: 2px;
    }
    .book-spine {
      background: linear-gradient(90deg, rgba(0,0,0,0.06) 0%, rgba(255,255,255,0) 15%, rgba(255,255,255,0) 85%, rgba(0,0,0,0.04) 100%);
    }
    /* Custom Range Slider */
    input[type=range] {
      appearance: none;
      -webkit-appearance: none;
      background: transparent;
    }
    input[type=range]::-webkit-slider-thumb {
      appearance: none;
      -webkit-appearance: none;
      height: 18px;
      width: 18px;
      border-radius: 50%;
      background: #0D9488;
      cursor: pointer;
      margin-top: -6px;
      box-shadow: 0 2px 6px rgba(13,148,136,0.4);
    }
    input[type=range]::-webkit-slider-runnable-track {
      width: 100%;
      height: 6px;
      cursor: pointer;
      background: #CBD5E1;
      border-radius: 999px;
    }
    html.dark input[type=range]::-webkit-slider-runnable-track {
      background: #475569;
    }
    /* Typing animation for AI */
    .dot-flashing {
      position: relative;
      width: 8px;
      height: 8px;
      border-radius: 5px;
      background-color: #0D9488;
      color: #0D9488;
      animation: dot-flashing 1s infinite linear alternate;
      animation-delay: 0.5s;
    }
    .dot-flashing::before, .dot-flashing::after {
      content: "";
      display: inline-block;
      position: absolute;
      top: 0;
    }
    .dot-flashing::before {
      left: -14px;
      width: 8px;
      height: 8px;
      border-radius: 5px;
      background-color: #0D9488;
      animation: dot-flashing 1s infinite alternate;
      animation-delay: 0s;
    }
    .dot-flashing::after {
      left: 14px;
      width: 8px;
      height: 8px;
      border-radius: 5px;
      background-color: #0D9488;
      animation: dot-flashing 1s infinite alternate;
      animation-delay: 1s;
    }
    @keyframes dot-flashing {
      0% { background-color: #0D9488; }
      50%, 100% { background-color: rgba(13, 148, 136, 0.2); }
    }
    .katex { font-size: 1.05em; }
  </style>
</head>
<body class="min-h-screen flex flex-col font-sans antialiased selection:bg-teal-200 selection:text-teal-900">

  <!-- TOP GAMIFICATION & BOOK HEADER -->
  <header class="sticky top-0 z-40 bg-[#FDFBF7]/95 dark:bg-slate-900/95 backdrop-blur-md border-b border-[#E8E2D5] dark:border-slate-800 px-3 sm:px-6 py-2.5">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
      <!-- Brand / Book Title -->
      <div class="flex items-center gap-3">
        <button id="mobileMenuBtn" class="lg:hidden p-2 rounded-xl bg-amber-100/70 dark:bg-slate-800 text-blue-900 dark:text-teal-400">
          <i class="fas fa-book-open text-lg"></i>
        </button>
        <div class="flex items-center gap-2.5 cursor-pointer" onclick="switchMainTab('book')">
          <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-blue-900 to-teal-700 text-white flex items-center justify-center shadow-md font-serif font-bold text-xl">
            Φ
          </div>

          <label class="relative block mb-3">
            <i class="fas fa-search absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 text-xs" aria-hidden="true"></i>
            <input id="chapterSearchInput" type="search" oninput="searchChapters(this.value)" placeholder="Tìm chương, chủ đề..." aria-label="Tìm chương vật lí" class="w-full pl-9 pr-3 py-2 rounded-xl bg-[#F8F9FA] dark:bg-slate-900 border border-slate-200 dark:border-slate-700 text-xs focus:outline-none focus:border-teal-600 dark:text-white" />
          </label>
          <div>
            <div class="flex items-center gap-2">
              <span class="font-serif font-bold text-lg sm:text-xl text-blue-950 dark:text-white tracking-tight">PhysicaBook</span>
              <span class="hidden sm:inline-block text-[10px] font-bold uppercase tracking-wider px-2 py-0.5 rounded-full bg-teal-100 text-teal-800 dark:bg-teal-900/60 dark:text-teal-300">KNTT & Nâng Cao</span>
            </div>
            <p class="text-[11px] text-slate-500 dark:text-slate-400 hidden sm:block">Sách tương tác Vật lí THPT • HSG • ĐGNL • ĐH</p>
          </div>
        </div>
      </div>

      <!-- Primary Navigation Tabs -->
      <nav class="hidden md:flex items-center bg-[#F3EFE6] dark:bg-slate-800 p-1 rounded-2xl border border-[#E8E2D5] dark:border-slate-700">
        <button onclick="switchMainTab('book')" id="nav-book" class="main-nav-btn px-4 py-2 rounded-xl text-sm font-bold flex items-center gap-2 bg-white dark:bg-slate-700 text-blue-900 dark:text-white shadow-sm">
          <i class="fas fa-book"></i> Sách & Lộ Trình
        </button>
        <button onclick="switchMainTab('lab')" id="nav-lab" class="main-nav-btn px-4 py-2 rounded-xl text-sm font-semibold flex items-center gap-2 text-slate-600 dark:text-slate-300 hover:text-blue-900">
          <i class="fas fa-flask"></i> Physics Lab
        </button>
        <button onclick="switchMainTab('exams')" id="nav-exams" class="main-nav-btn px-4 py-2 rounded-xl text-sm font-semibold flex items-center gap-2 text-slate-600 dark:text-slate-300 hover:text-blue-900">
          <i class="fas fa-file-signature"></i> Kho Đề Thi
        </button>
        <button onclick="switchMainTab('tutor')" id="nav-tutor" class="main-nav-btn px-4 py-2 rounded-xl text-sm font-semibold flex items-center gap-2 text-slate-600 dark:text-slate-300 hover:text-blue-900">
          <i class="fas fa-atom"></i> Gia Sư Vật Lí
        </button>
      </nav>

      <!-- Duolingo Gamification Stats + Dark Mode -->
      <div class="flex items-center gap-2 sm:gap-3">
        <!-- Streak -->
        <div class="flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl bg-amber-50 dark:bg-amber-950/40 border border-amber-200/80 dark:border-amber-800/50" title="Chuỗi ngày học liên tiếp">
          <span class="text-base">🔥</span>
          <span id="stat-streak" class="font-bold text-sm text-amber-600 dark:text-amber-400">12</span>
        </div>
        <!-- XP -->
        <div class="flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl bg-teal-50 dark:bg-teal-950/40 border border-teal-200/80 dark:border-teal-800/50" title="Điểm kinh nghiệm Vật lí">
          <span class="text-base">⚡</span>
          <span id="stat-xp" class="font-bold text-sm text-teal-700 dark:text-teal-300">1450</span>
        </div>
        <!-- Hearts -->
        <div class="flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl bg-rose-50 dark:bg-rose-950/40 border border-rose-200/80 dark:border-rose-800/50" title="Năng lượng làm bài">
          <span class="text-base">❤️</span>
          <span id="stat-hearts" class="font-bold text-sm text-rose-600 dark:text-rose-400">5</span>
        </div>
        <!-- Theme Toggle -->
        <button onclick="toggleDarkMode()" class="p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-amber-300 hover:bg-slate-200 dark:hover:bg-slate-700 transition" title="Chuyển chế độ Bảng Đen / Trang Sách">
          <i id="themeIcon" class="fas fa-moon"></i>
        </button>
      </div>
    </div>

    <!-- Mobile Bottom-Style Quick Nav -->
    <div class="flex md:hidden items-center justify-around mt-2 pt-2 border-t border-[#E8E2D5] dark:border-slate-800 gap-1">
      <button onclick="switchMainTab('book')" id="m-nav-book" class="flex-1 py-1.5 rounded-lg text-xs font-bold bg-blue-900 text-white">📖 Sách</button>
      <button onclick="switchMainTab('lab')" id="m-nav-lab" class="flex-1 py-1.5 rounded-lg text-xs font-semibold text-slate-600 dark:text-slate-300">🔬 Lab Ảo</button>
      <button onclick="switchMainTab('exams')" id="m-nav-exams" class="flex-1 py-1.5 rounded-lg text-xs font-semibold text-slate-600 dark:text-slate-300">📝 Đề Thi</button>
      <button onclick="switchMainTab('tutor')" id="m-nav-tutor" class="flex-1 py-1.5 rounded-lg text-xs font-semibold text-slate-600 dark:text-slate-300">🧠 Gia Sư</button>
    </div>
  </header>

  <!-- NOTIFICATION TOAST (Replaces alert) -->
  <div id="toastBox" class="fixed bottom-5 right-5 z-50 hidden max-w-sm bg-slate-900 dark:bg-white text-white dark:text-slate-900 px-4 py-3 rounded-2xl shadow-2xl border border-slate-700 dark:border-slate-200 flex items-center gap-3 transition-all">
    <span id="toastIcon" class="text-xl">⚡</span>
    <div>
      <p id="toastTitle" class="font-bold text-sm">Thông báo</p>
      <p id="toastMsg" class="text-xs opacity-90">Nội dung</p>
    </div>
  </div>

  <!-- MAIN WORKSPACE -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-3 sm:px-6 py-5">

    <!-- =====================================================================
         SECTION 1: SÁCH ĐIỆN TỬ TƯƠNG TÁC & LỘ TRÌNH DUOLINGO
    ====================================================================== -->
    <section id="view-book" class="grid grid-cols-1 lg:grid-cols-12 gap-6">
      
      <!-- LEFT SIDEBAR: MỤC LỤC SÁCH (Table of Contents) -->
      <aside id="bookSidebar" class="hidden lg:block lg:col-span-4 xl:col-span-3 space-y-4">
        <div class="bg-white dark:bg-slate-800/90 rounded-2xl border border-[#E8E2D5] dark:border-slate-700 p-4 book-shadow sticky top-24 max-h-[calc(100vh-7rem)] overflow-y-auto">
          <div class="flex items-center justify-between pb-3 mb-3 border-b border-[#E8E2D5] dark:border-slate-700">
            <h2 class="font-serif font-bold text-blue-950 dark:text-white flex items-center gap-2">
              <i class="fas fa-list-ul text-teal-600"></i> Mục Lục Sách
            </h2>
            <span class="text-xs font-semibold text-teal-600 dark:text-teal-400" id="overallProgressText">28% Hoàn thành</span>
          </div>

          <!-- Progress Bar -->
          <div class="w-full h-2.5 bg-slate-100 dark:bg-slate-700 rounded-full overflow-hidden mb-4">
            <div id="overallProgressBar" class="h-full bg-gradient-to-r from-teal-500 to-amber-500 rounded-full transition-all duration-500" style="width: 28%"></div>
          </div>

          <!-- Grade Filter Pills -->
          <div class="grid grid-cols-5 gap-1 mb-4 bg-[#F3EFE6] dark:bg-slate-900 p-1 rounded-xl">
            <button onclick="filterGrade('all', this)" class="grade-pill active-grade text-[11px] font-bold py-1.5 rounded-lg bg-white dark:bg-slate-700 text-blue-900 dark:text-white shadow-sm">Tất cả</button>
            <button onclick="filterGrade('10', this)" class="grade-pill text-[11px] font-semibold py-1.5 rounded-lg text-slate-600 dark:text-slate-400">Lớp 10</button>
            <button onclick="filterGrade('11', this)" class="grade-pill text-[11px] font-semibold py-1.5 rounded-lg text-slate-600 dark:text-slate-400">Lớp 11</button>
            <button onclick="filterGrade('12', this)" class="grade-pill text-[11px] font-semibold py-1.5 rounded-lg text-slate-600 dark:text-slate-400">Lớp 12</button>
            <button onclick="filterGrade('adv', this)" class="grade-pill text-[11px] font-semibold py-1.5 rounded-lg text-slate-600 dark:text-slate-400">HSG/ĐH</button>
          </div>

          <!-- Chapter List Container -->
          <div id="tocContainer" class="space-y-3">
            <!-- Populated by JS -->
          </div>
        </div>
      </aside>

      <!-- RIGHT MAIN BOOK PAGE: NỘI DUNG CHƯƠNG, LÝ THUYẾT, DẠNG BÀI & LUYỆN TẬP -->
      <div class="lg:col-span-8 xl:col-span-9 space-y-6">
        
        <!-- Duolingo Chapter Map Banner -->
        <div class="bg-gradient-to-r from-blue-950 via-blue-900 to-teal-800 rounded-3xl p-5 sm:p-6 text-white shadow-lg relative overflow-hidden">
          <div class="absolute right-0 top-0 opacity-10 text-9xl font-serif select-none pointer-events-none">∑F=ma</div>
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 relative z-10">
            <div>
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/15 text-amber-300 text-xs font-bold mb-2">
                <i class="fas fa-crown"></i> <span id="chapterGradeBadge">VẬT LÍ 12 • KẾT NỐI TRI THỨC</span>
              </div>
              <h1 id="chapterTitle" class="font-serif text-xl sm:text-2xl md:text-3xl font-bold leading-snug">Chương 1: Vật Lí Nhiệt & Nhiệt Động Lực Học</h1>
              <p id="chapterSubtitle" class="text-blue-100 text-xs sm:text-sm mt-1">Cấu trúc chất • Nội năng • Nguyên lí I Nhiệt động lực học • Nhiệt dung riêng & Nhiệt chuyển thể</p>
            </div>
            <div class="flex items-center gap-2 shrink-0">
              <button onclick="openChapterLab()" class="duo-btn px-4 py-2.5 rounded-2xl bg-teal-500 hover:bg-teal-400 border-teal-700 text-slate-950 font-bold text-xs sm:text-sm flex items-center gap-2">
                <i class="fas fa-flask"></i> Mở Thí Nghiệm
              </button>
              <button onclick="askTutorAboutChapter()" class="duo-btn px-4 py-2.5 rounded-2xl bg-amber-400 hover:bg-amber-300 border-amber-600 text-slate-950 font-bold text-xs sm:text-sm flex items-center gap-2">
                <i class="fas fa-robot"></i> Hỏi Thầy AI
              </button>
            </div>
          </div>

          <!-- Duolingo Stepping Stones inside Chapter -->
          <div class="mt-5 pt-4 border-t border-white/15 flex items-center justify-between gap-2 overflow-x-auto pb-1">
            <button onclick="switchBookSubTab('theory')" id="subtab-theory" class="book-subtab flex items-center gap-2 px-4 py-2 rounded-xl bg-white text-blue-950 font-bold text-xs sm:text-sm shrink-0 shadow">
              <span class="w-6 h-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center font-bold">1</span>
              Trang Lý Thuyết & Sơ Đồ
            </button>
            <div class="h-0.5 w-6 bg-white/30 shrink-0"></div>
            <button onclick="switchBookSubTab('methods')" id="subtab-methods" class="book-subtab flex items-center gap-2 px-4 py-2 rounded-xl bg-white/15 hover:bg-white/25 text-white font-semibold text-xs sm:text-sm shrink-0">
              <span class="w-6 h-6 rounded-full bg-white/20 flex items-center justify-center font-bold">2</span>
              Phân Dạng Bài Tập (NB → VDC)
            </button>
            <div class="h-0.5 w-6 bg-white/30 shrink-0"></div>
            <button onclick="switchBookSubTab('practice')" id="subtab-practice" class="book-subtab flex items-center gap-2 px-4 py-2 rounded-xl bg-white/15 hover:bg-white/25 text-white font-semibold text-xs sm:text-sm shrink-0">
              <span class="w-6 h-6 rounded-full bg-amber-400 text-slate-950 flex items-center justify-center font-bold">3</span>
              Luyện Tập Duolingo (+XP)
            </button>
          </div>
        </div>

        <!-- BOOK PAGE CONTAINER -->
        <div class="bg-white dark:bg-slate-800/95 rounded-3xl border border-[#E8E2D5] dark:border-slate-700 book-shadow book-spine p-5 sm:p-8 min-h-[520px]">
          
          <!-- SUBTAB 1: LÝ THUYẾT TRỌNG TÂM & MỞ RỘNG -->
          <div id="content-theory" class="space-y-6">
            <!-- Rendered dynamically by JS -->
          </div>

          <!-- SUBTAB 2: PHÂN DẠNG BÀI TẬP ĐẦY ĐỦ -->
          <div id="content-methods" class="hidden space-y-6">
            <!-- Rendered dynamically by JS -->
          </div>

          <!-- SUBTAB 3: LUYỆN TẬP GAMIFICATION KIỂU DUOLINGO -->
          <div id="content-practice" class="hidden space-y-6">
            <!-- Rendered dynamically by JS -->
          </div>

        </div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION 2: PHÒNG THÍ NGHIỆM VẬT LÍ ẢO (PHYSICS LAB)
    ====================================================================== -->
    <section id="view-lab" class="hidden space-y-6">
      <div class="bg-white dark:bg-slate-800 rounded-3xl border border-[#E8E2D5] dark:border-slate-700 p-5 sm:p-6 book-shadow">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 pb-5 border-b border-[#E8E2D5] dark:border-slate-700">
          <div>
            <span class="text-xs font-bold uppercase tracking-wider text-teal-600 dark:text-teal-400">Interactive HTML5 Physics Simulation</span>
            <h2 class="font-serif text-2xl font-bold text-blue-950 dark:text-white mt-0.5">Phòng Thí Nghiệm Vật Lí Ảo Trực Quan</h2>
            <p class="text-xs sm:text-sm text-slate-500 dark:text-slate-400">Thay đổi thông số thời gian thực, quan sát quỹ đạo, đồ thị dao động và hiện tượng vi mô.</p>
          </div>
          <!-- Lab Selector Buttons -->
          <div class="flex flex-wrap gap-2">
            <button onclick="selectLab('projectile')" id="lab-btn-projectile" class="lab-tab-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-blue-900 text-white shadow">1. Ném Xiên</button>
            <button onclick="selectLab('oscillation')" id="lab-btn-oscillation" class="lab-tab-btn px-3 py-1.5 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-700 text-slate-700 dark:text-slate-200">2. Con Lắc Lò Xo</button>
            <button onclick="selectLab('wave')" id="lab-btn-wave" class="lab-tab-btn px-3 py-1.5 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-700 text-slate-700 dark:text-slate-200">3. Sóng Dừng</button>
            <button onclick="selectLab('em')" id="lab-btn-em" class="lab-tab-btn px-3 py-1.5 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-700 text-slate-700 dark:text-slate-200">4. Cảm Ứng Điện Từ</button>
            <button onclick="selectLab('gas')" id="lab-btn-gas" class="lab-tab-btn px-3 py-1.5 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-700 text-slate-700 dark:text-slate-200">5. Khí Lí Tưởng</button>
            <button onclick="selectLab('optics')" id="lab-btn-optics" class="lab-tab-btn px-3 py-1.5 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-700 text-slate-700 dark:text-slate-200">6. Khe Young</button>
            <button onclick="selectLab('rlc')" id="lab-btn-rlc" class="lab-tab-btn px-3 py-1.5 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-700 text-slate-700 dark:text-slate-200">7. Mạch RLC & Giản Đồ</button>
            <button onclick="selectLab('radioactive')" id="lab-btn-radioactive" class="lab-tab-btn px-3 py-1.5 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-700 text-slate-700 dark:text-slate-200">8. Phóng Xạ Hạt Nhân</button>
          </div>
        </div>

        <!-- Lab Workspace Grid -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 mt-6">
          <!-- Canvas Display -->
          <div class="lg:col-span-8 flex flex-col min-w-0">
            <div id="canvasContainer" class="relative w-full h-[380px] sm:h-[440px] min-h-[340px] rounded-2xl overflow-hidden border-2 border-slate-200 dark:border-slate-700 bg-[#090D16] shadow-inner">
              <canvas id="physicsCanvas" class="w-full h-full block"></canvas>
              <!-- Live Telemetry Overlay -->
              <div id="labTelemetry" class="absolute top-3 left-3 max-w-[calc(100%-1.5rem)] bg-slate-900/85 backdrop-blur-md text-white px-3.5 py-2 rounded-xl border border-slate-700/90 text-xs font-mono space-y-0.5 pointer-events-none shadow-lg">
                <!-- Dynamic stats -->
              </div>
            </div>
            <!-- Formula & Explanation under Canvas -->
            <div id="labFormulaBox" class="mt-4 p-4 rounded-2xl bg-[#FDFBF7] dark:bg-slate-900/70 border border-[#E8E2D5] dark:border-slate-700 text-sm">
              <!-- Dynamic physics explanation -->
            </div>
          </div>

          <!-- Controls Panel -->
          <div class="lg:col-span-4 bg-[#F8F9FA] dark:bg-slate-900/80 rounded-2xl border border-[#E8E2D5] dark:border-slate-700 p-5 flex flex-col justify-between space-y-5">
            <div>
              <h3 id="labControlTitle" class="font-bold text-base text-blue-950 dark:text-white mb-1">Bảng Điều Khiển Thông Số</h3>
              <p id="labControlDesc" class="text-xs text-slate-500 dark:text-slate-400 mb-4">Kéo thanh trượt để quan sát sự biến đổi đại lượng vật lí.</p>
              
              <div id="labSlidersContainer" class="space-y-4">
                <!-- Dynamic Sliders -->
              </div>
            </div>

            <div class="pt-4 border-t border-slate-200 dark:border-slate-700 flex items-center gap-2">
              <button onclick="toggleLabPlay()" id="labPlayBtn" class="duo-btn flex-1 py-2.5 rounded-xl bg-teal-600 hover:bg-teal-500 border-teal-800 text-white font-bold text-sm flex items-center justify-center gap-2">
                <i class="fas fa-pause"></i> Tạm Dừng
              </button>
              <button onclick="resetLab()" class="duo-btn px-4 py-2.5 rounded-xl bg-slate-200 dark:bg-slate-700 hover:bg-slate-300 border-slate-400 dark:border-slate-900 text-slate-800 dark:text-white font-bold text-sm">
                <i class="fas fa-rotate-right"></i> Đặt lại
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION 3: KHO ĐỀ THI THỰC CHIẾN (NGUỒN THUVIENVATLY.COM)
    ====================================================================== -->
    <section id="view-exams" class="hidden space-y-6">
      <div class="bg-white dark:bg-slate-800 rounded-3xl border border-[#E8E2D5] dark:border-slate-700 p-5 sm:p-7 book-shadow">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 pb-5 border-b border-[#E8E2D5] dark:border-slate-700">
          <div>
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-50 dark:bg-blue-950 text-blue-800 dark:text-blue-300 text-xs font-bold mb-1">
              <i class="fas fa-book-open"></i> Tra cứu tài liệu bên ngoài: thuvienvatly.com
            </div>
            <h2 class="font-serif text-2xl font-bold text-blue-950 dark:text-white">Luyện Đề & Tra Cứu Đề Gốc</h2>
            <p class="text-xs sm:text-sm text-slate-500 dark:text-slate-400">Bộ luyện tập trực tuyến dùng câu hỏi nội bộ, không phải đề thi chính thức. Tìm đề gốc trên Thư viện Vật lí bằng liên kết tra cứu; tài liệu bên ngoài không được sao chép vào bộ luyện tập.</p>
          </div>
          <div class="flex items-center gap-2 shrink-0">
            <span id="examCountBadge" class="px-3.5 py-2 rounded-xl bg-amber-100/80 dark:bg-amber-950/60 text-amber-800 dark:text-amber-300 font-bold text-xs">
              Bộ luyện tập nội bộ
            </span>
          </div>
        </div>

        <!-- Exam Filters & Search -->
        <div class="flex flex-col gap-3 my-5">
          <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-3">
            <div class="flex flex-wrap items-center gap-2">
              <button onclick="filterExams('all', this)" class="exam-filter-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-teal-600 text-white">Tất cả (200 đề)</button>
              <button onclick="filterExams('thptqg', this)" class="exam-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-700 text-slate-700 dark:text-slate-200">Tốt nghiệp (50)</button>
              <button onclick="filterExams('hocky', this)" class="exam-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-700 text-slate-700 dark:text-slate-200">Học kì (50)</button>
              <button onclick="filterExams('dgnl', this)" class="exam-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-700 text-slate-700 dark:text-slate-200">Đánh giá năng lực (50)</button>
              <button onclick="filterExams('ontn', this)" class="exam-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-700 text-slate-700 dark:text-slate-200">Ôn thi tốt nghiệp (50)</button>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <!-- Grade Filter for Exams -->
              <select id="examGradeSelect" onchange="filterExamGrade(this.value)" class="px-3 py-2 rounded-xl bg-[#F8F9FA] dark:bg-slate-900 border border-slate-200 dark:border-slate-700 text-xs font-semibold text-slate-700 dark:text-slate-200 focus:outline-none focus:border-teal-600">
                <option value="all">Tất cả khối lớp</option>
                <option value="12">Lớp 12 & Thi THPT</option>
                <option value="11">Lớp 11</option>
                <option value="10">Lớp 10</option>
                <option value="tonghop">Tổng hợp / Đại học</option>
              </select>
              <div class="relative w-full sm:w-64">
                <i class="fas fa-search absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-xs"></i>
                <input id="examSearchInput" oninput="searchExams(this.value)" type="text" placeholder="Tìm trường, năm, tỉnh (VD: 2025, Ams, Nghệ An)..." class="w-full pl-9 pr-3 py-2 rounded-xl bg-[#F8F9FA] dark:bg-slate-900 border border-slate-200 dark:border-slate-700 text-xs focus:outline-none focus:border-teal-600 dark:text-white" />
              </div>
            </div>
          </div>
        </div>

        <!-- Exam Cards Grid -->
        <div id="examGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
          <!-- Populated by JS -->
        </div>

        <!-- Pagination Controls -->
        <div id="examPagination" class="flex flex-wrap items-center justify-between gap-3 mt-6 pt-4 border-t border-slate-200 dark:border-slate-700">
          <!-- Populated by JS -->
        </div>

        <!-- Active Online Exam Modal / Runner -->
        <div id="examRunnerBox" class="hidden mt-6 p-5 sm:p-6 rounded-2xl bg-[#FDFBF7] dark:bg-slate-900 border-2 border-blue-900/30 dark:border-teal-500/40">
          <div class="flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-slate-200 dark:border-slate-700">
            <div>
              <span id="runnerSourceBadge" class="text-[11px] font-bold px-2.5 py-0.5 rounded bg-amber-100 text-amber-800">Bộ luyện tập PhysicaBook</span>
              <h3 id="runnerTitle" class="font-serif font-bold text-lg sm:text-xl text-blue-950 dark:text-white mt-1">Đề thi thử</h3>
              <p id="runnerStructureInfo" class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">Cấu trúc chuẩn 2025+: 18 câu Trắc nghiệm • 4 câu Đúng/Sai (16 ý) • 6 câu Trả lời ngắn</p>
            </div>
            <div class="flex items-center gap-3">
              <div class="px-3.5 py-1.5 rounded-xl bg-rose-100 dark:bg-rose-950 text-rose-700 dark:text-rose-300 font-mono font-bold text-sm">
                <i class="far fa-clock mr-1"></i> <span id="examTimer">50:00</span>
              </div>
              <button onclick="closeExamRunner()" class="px-3 py-1.5 rounded-xl bg-slate-200 dark:bg-slate-700 text-xs font-bold hover:bg-slate-300">Đóng phòng thi</button>
            </div>
          </div>

          <!-- Question Navigator Palette -->
          <div id="examPaletteBox" class="my-4 p-3.5 rounded-xl bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700">
            <div class="text-xs font-bold text-slate-600 dark:text-slate-300 mb-2 flex items-center justify-between">
              <span><i class="fas fa-th text-teal-600 mr-1"></i> Bảng điều hướng nhanh 28 câu hỏi</span>
              <span class="text-[11px] font-normal text-slate-400">Nhấn vào số câu để cuộn tới câu đó</span>
            </div>
            <div id="examNavPalette" class="flex flex-wrap gap-1.5"></div>
          </div>

          <div id="examQuestionsContainer" class="space-y-6 my-5">
            <!-- Questions rendered here -->
          </div>

          <div class="flex flex-wrap items-center justify-between gap-3 pt-4 border-t border-slate-200 dark:border-slate-700 sticky bottom-0 bg-[#FDFBF7]/95 dark:bg-slate-900/95 py-3 backdrop-blur">
            <div id="examScoreResult" class="font-bold text-sm sm:text-base text-teal-600 dark:text-teal-400"></div>
            <button onclick="submitExam()" id="submitExamBtn" class="duo-btn px-6 py-3 rounded-2xl bg-blue-900 hover:bg-blue-800 border-blue-950 text-white font-bold text-sm">
              <i class="fas fa-check-circle mr-1"></i> Nộp Bài & Chấm Điểm Thang 10
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION 4: GIA SƯ VẬT LÍ NGOẠI TUYẾN
    ====================================================================== -->
    <section id="view-tutor" class="hidden">
      <div class="bg-white dark:bg-slate-800 rounded-3xl border border-[#E8E2D5] dark:border-slate-700 book-shadow overflow-hidden grid grid-cols-1 lg:grid-cols-12 min-h-[600px]">
        
        <!-- Left Persona Panel -->
        <div class="lg:col-span-4 bg-gradient-to-b from-blue-950 to-slate-900 text-white p-6 flex flex-col justify-between">
          <div>
            <div class="flex items-center gap-3 mb-4">
              <div class="w-14 h-14 rounded-2xl bg-gradient-to-tr from-amber-400 to-teal-400 text-slate-950 flex items-center justify-center text-2xl font-bold shadow-lg">
                <i class="fas fa-atom"></i>
              </div>
              <div>
                <span class="text-[10px] font-bold uppercase tracking-widest px-2 py-0.5 rounded bg-amber-400/20 text-amber-300 border border-amber-400/30">GIA SƯ VẬT LÍ NGOẠI TUYẾN</span>
                <h2 class="font-serif font-bold text-lg mt-0.5">Physica Tutor</h2>
                <p class="text-xs text-slate-300">Tra cứu sách và tài liệu bạn tải lên</p>
              </div>
            </div>

            <p class="text-xs text-slate-300 leading-relaxed mb-5">
              Gia sư tra cứu nội dung sách và tệp bạn tải lên ngay trên thiết bị, rồi trích nguồn và gợi ý quy trình giải theo chương. Tệp không được gửi lên máy chủ; câu hỏi ngoài dữ liệu hiện có sẽ được báo rõ.
            </p>

            <div class="space-y-2">
              <p class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Gợi ý câu hỏi chuyên sâu:</p>
              <button onclick="sendQuickPrompt('Phân tích bản chất vật lí và chứng minh công thức tính nhiệt lượng chuyển thể, nguyên lí I Nhiệt động lực học trong chương trình Vật lí 12 Kết Nối Tri Thức.')" class="w-full text-left p-2.5 rounded-xl bg-white/10 hover:bg-white/15 text-xs transition flex items-start gap-2">
                <i class="fas fa-fire text-amber-400 mt-0.5"></i>
                <span>Bản chất Nguyên lí I Nhiệt động lực học (VL 12 KNTT)</span>
              </button>
              <button onclick="sendQuickPrompt('Hướng dẫn phương pháp giải nhanh bài toán Dao động điều hòa bằng vòng tròn lượng giác đa trục và kỹ thuật bấm máy tính Casio số phức.')" class="w-full text-left p-2.5 rounded-xl bg-white/10 hover:bg-white/15 text-xs transition flex items-start gap-2">
                <i class="fas fa-wave-square text-teal-400 mt-0.5"></i>
                <span>Kỹ thuật Vòng tròn lượng giác & Casio Dao động</span>
              </button>
              <button onclick="sendQuickPrompt('Cho một con lắc đơn chiều dài l = 1m treo trong thang máy đi lên nhanh dần đều với gia tốc a = 2 m/s². Tính chu kì dao động nhỏ của con lắc (g = 10 m/s²) và phân tích lực quán tính.')" class="w-full text-left p-2.5 rounded-xl bg-white/10 hover:bg-white/15 text-xs transition flex items-start gap-2">
                <i class="fas fa-calculator text-rose-400 mt-0.5"></i>
                <span>Giải mẫu bài tập Vận dụng cao Con lắc & Lực quán tính</span>
              </button>
              <button onclick="sendQuickPrompt('Giải thích hiện tượng cảm ứng điện từ bằng định luật Lenz, suất điện động cảm ứng và ứng dụng trong máy phát điện xoay chiều.')" class="w-full text-left p-2.5 rounded-xl bg-white/10 hover:bg-white/15 text-xs transition flex items-start gap-2">
                <i class="fas fa-magnet text-blue-300 mt-0.5"></i>
                <span>Bản chất Cảm ứng điện từ & Định luật Lenz</span>
              </button>
            </div>
          </div>

          <div class="mt-6 pt-4 border-t border-white/10 text-[11px] text-slate-400 flex items-center justify-between">
            <span><i class="fas fa-shield-alt text-teal-400 mr-1"></i> Chế độ Thuần Chuyên Môn</span>
            <button onclick="clearChat()" class="text-amber-300 hover:underline">Xóa hội thoại</button>
          </div>
        </div>

        <!-- Right Chat Interface -->
        <div class="lg:col-span-8 flex flex-col h-[620px] bg-[#FDFBF7] dark:bg-slate-900">
          <div class="px-4 py-3 bg-white dark:bg-slate-800 border-b border-[#E8E2D5] dark:border-slate-700">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div>
                <h3 class="font-bold text-sm text-blue-950 dark:text-white">Tài liệu học tập của bạn</h3>
                <p class="text-[11px] text-slate-500 dark:text-slate-400">PDF có văn bản, TXT, Markdown, CSV • xử lý và lưu trên thiết bị này</p>
              </div>
              <label for="tutorFileInput" class="duo-btn px-3 py-2 rounded-xl bg-teal-600 hover:bg-teal-500 border-teal-800 text-white text-xs font-bold cursor-pointer">
                <i class="fas fa-upload mr-1" aria-hidden="true"></i> Thêm tài liệu
              </label>
              <input id="tutorFileInput" type="file" accept=".pdf,.txt,.md,.csv,application/pdf,text/plain,text/markdown,text/csv" multiple class="sr-only" onchange="handleTutorFileUpload(event)" aria-label="Tải tài liệu Vật lí lên" />
            </div>
            <p id="tutorFileStatus" role="status" class="text-xs text-teal-700 dark:text-teal-300 mt-2">Chưa có tài liệu bổ sung.</p>
            <div id="tutorDocumentList" class="flex flex-wrap gap-2 mt-2"></div>
          </div>
          <!-- Messages Stream -->
          <div id="chatMessages" class="flex-1 overflow-y-auto p-4 sm:p-6 space-y-4">
            <!-- Initial Welcome Message -->
            <div class="flex items-start gap-3">
              <div class="w-9 h-9 rounded-xl bg-blue-900 text-white flex items-center justify-center font-bold shrink-0">Φ</div>
              <div class="bg-white dark:bg-slate-800 border border-[#E8E2D5] dark:border-slate-700 rounded-2xl rounded-tl-none p-4 max-w-2xl shadow-sm text-sm leading-relaxed">
                <p class="font-bold text-blue-950 dark:text-teal-400 mb-1">Chào em, thầy là Physica Tutor.</p>
                <p>Thầy có thể tìm chương phù hợp, trích công thức và ví dụ trong sách, hoặc giải thích câu hỏi có sẵn trong ngân hàng. Hãy nêu chủ đề, dữ kiện và đại lượng cần tìm.</p>
              </div>
            </div>
          </div>

          <!-- Chat Input Bar -->
          <form onsubmit="handleChatSubmit(event)" class="p-3 sm:p-4 bg-white dark:bg-slate-800 border-t border-[#E8E2D5] dark:border-slate-700 flex items-center gap-2">
            <input id="chatInput" type="text" placeholder="Nhập đề bài hoặc câu hỏi Vật lí (VD: Tính vận tốc cực đại của vật dao động...)" class="flex-1 px-4 py-3 rounded-2xl bg-[#F8F9FA] dark:bg-slate-900 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:border-teal-600 dark:text-white" required />
            <button type="submit" id="chatSendBtn" class="duo-btn px-5 py-3 rounded-2xl bg-teal-600 hover:bg-teal-500 border-teal-800 text-white font-bold text-sm flex items-center gap-2 shrink-0">
              <span>Giải Bài</span> <i class="fas fa-paper-plane"></i>
            </button>
          </form>
        </div>

      </div>
    </section>

  </main>

  <!-- MOBILE TABLE OF CONTENTS DRAWER -->
  <div id="mobileDrawer" class="fixed inset-0 z-50 hidden bg-slate-950/60 backdrop-blur-sm lg:hidden">
    <div class="w-80 max-w-[85vw] h-full bg-[#FDFBF7] dark:bg-slate-900 p-4 overflow-y-auto shadow-2xl">
      <div class="flex items-center justify-between pb-3 mb-3 border-b border-slate-200 dark:border-slate-700">
        <span class="font-serif font-bold text-lg text-blue-950 dark:text-white">Mục Lục Sách Vật Lí</span>
        <button onclick="closeMobileDrawer()" class="p-2 rounded-lg bg-slate-200 dark:bg-slate-800"><i class="fas fa-times"></i></button>
      </div>
      <label class="relative block mb-3">
        <i class="fas fa-search absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 text-xs" aria-hidden="true"></i>
        <input id="mobileChapterSearchInput" type="search" oninput="searchChapters(this.value)" placeholder="Tìm chương, chủ đề..." aria-label="Tìm chương vật lí" class="w-full pl-9 pr-3 py-2 rounded-xl bg-[#F8F9FA] dark:bg-slate-950 border border-slate-200 dark:border-slate-700 text-xs focus:outline-none focus:border-teal-600 dark:text-white" />
      </label>
      <div id="mobileTocContainer" class="space-y-3"></div>
    </div>
  </div>

  <!-- =========================================================================
       JAVASCRIPT: DATA CURRICULUM, GAMIFICATION, PHYSICS LAB, EXAMS & GEMINI AI
  ========================================================================== -->
  <script>
    // -------------------------------------------------------------------------
    // 1. CHƯƠNG TRÌNH SÁCH VẬT LÍ 18 CHƯƠNG (LỚP 10, 11, 12 KNTT & MỞ RỘNG HSG/ĐH)
    // -------------------------------------------------------------------------
    const curriculumData = [
      // ==================== LỚP 10 (5 CHƯƠNG) ====================
      {
        id: 'vl10-c1',
        grade: '10',
        gradeLabel: 'Lớp 10',
        badge: 'VẬT LÍ 10 • KẾT NỐI TRI THỨC',
        title: 'Chương 1: Động Học Chất Điểm & Chuyển Động Ném',
        subtitle: 'Độ dịch chuyển, vận tốc, gia tốc • Chuyển động thẳng biến đổi đều • Rơi tự do & Ném xiên',
        labId: 'projectile',
        theory: `
          <div class="space-y-4">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div class="p-4 rounded-2xl bg-[#F8F9FA] dark:bg-slate-900/70 border border-slate-200 dark:border-slate-700">
                <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">1. Chuyển động thẳng biến đổi đều</h4>
                <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                  $$v = v_0 + at \\qquad d = v_0 t + \\frac{1}{2}at^2 \\qquad v^2 - v_0^2 = 2ad$$
                </div>
              </div>
              <div class="p-4 rounded-2xl bg-[#F8F9FA] dark:bg-slate-900/70 border border-slate-200 dark:border-slate-700">
                <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">2. Chuyển động ném ngang & ném xiên</h4>
                <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                  $$L = \\frac{v_0^2 \\sin(2\\alpha)}{g} \\qquad H_{\\text{max}} = \\frac{v_0^2 \\sin^2\\alpha}{2g}$$
                </div>
              </div>
            </div>
          </div>
        `,
        methods: [
          {
            level: 'Thông Hiểu & Vận Dụng',
            title: 'Dạng 1: Phân tích chuyển động ném xiên thành hai thành phần Ox, Oy',
            formula: '$$x = (v_0\\cos\\alpha)t \\qquad y = (v_0\\sin\\alpha)t - \\frac{1}{2}gt^2$$',
            example: 'Ném vật từ mặt đất với $v_0 = 20\\text{ m/s}$ nghiêng góc $\\alpha = 30^\\circ$ ($g = 10\\text{ m/s}^2$). Tính tầm xa và độ cao cực đại.',
            solution: '$H_{\\text{max}} = \\frac{20^2 \\sin^2 30^\\circ}{20} = 5\\text{ m}$; $L = \\frac{20^2 \\sin 60^\\circ}{10} = 20\\sqrt{3} \\approx 34,64\\text{ m}$.'
          }
        ],
        quiz: [
          {
            type: 'mcq',
            question: 'Ở độ cao cực đại của quỹ đạo chuyển động ném xiên (bỏ qua lực cản không khí), vectơ vận tốc của vật:',
            options: ['Nằm ngang và có độ lớn $v = v_0\\cos\\alpha$', 'Bằng $0$', 'Thẳng đứng hướng xuống', 'Hợp với phương ngang góc $\\alpha$'],
            correct: 0,
            explain: 'Tại đỉnh parabol, thành phần vận tốc thẳng đứng $v_y = 0$, chỉ còn thành phần ngang $v_x = v_0\\cos\\alpha$.'
          },
          {
            type: 'short',
            question: 'Một vật rơi tự do từ độ cao $h = 45\\text{ m}$ xuống đất tại nơi có $g = 10\\text{ m/s}^2$. Tốc độ của vật ngay trước khi chạm đất là bao nhiêu $\\text{m/s}$?',
            answer: '30',
            explain: '$v = \\sqrt{2gh} = \\sqrt{2 \\times 10 \\times 45} = \\sqrt{900} = 30\\text{ m/s}$.'
          }
        ]
      },
      {
        id: 'vl10-c2',
        grade: '10',
        gradeLabel: 'Lớp 10',
        badge: 'VẬT LÍ 10 • KẾT NỐI TRI THỨC',
        title: 'Chương 2: Động Lực Học & Các Lực Cơ Học',
        subtitle: 'Ba định luật Newton • Lực hấp dẫn, trọng lực • Lực ma sát, lực đàn hồi, lực căng dây',
        labId: 'projectile',
        theory: `
          <div class="space-y-4">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div class="p-4 rounded-2xl bg-[#F8F9FA] dark:bg-slate-900/70 border border-slate-200 dark:border-slate-700">
                <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">1. Định luật II Newton</h4>
                <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                  $$\\vec{a} = \\frac{\\vec{F}_{\\text{hl}}}{m} \\iff \\sum \\vec{F} = m\\vec{a}$$
                </div>
              </div>
              <div class="p-4 rounded-2xl bg-[#F8F9FA] dark:bg-slate-900/70 border border-slate-200 dark:border-slate-700">
                <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">2. Lực ma sát trượt & Lực đẩy Archimedes</h4>
                <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                  $$F_{\\text{mst}} = \\mu_t N \\qquad F_A = \\rho g V$$
                </div>
              </div>
            </div>
          </div>
        `,
        methods: [
          {
            level: 'Vận Dụng',
            title: 'Dạng 1: Phương pháp động lực học cho vật trượt trên mặt phẳng nghiêng',
            formula: '$$a = g(\\sin\\alpha - \\mu\\cos\\alpha)$$',
            example: 'Một vật trượt không vận tốc đầu từ đỉnh mặt phẳng nghiêng góc $\\alpha = 30^\\circ$, hệ số ma sát $\\mu = \\frac{1}{2\\sqrt{3}}$, $g = 10\\text{ m/s}^2$. Tính gia tốc của vật.',
            solution: '$a = 10\\left(\\sin 30^\\circ - \\frac{1}{2\\sqrt{3}}\\cos 30^\\circ\\right) = 10(0,5 - 0,25) = 2,5\\text{ m/s}^2$.'
          }
        ],
        quiz: [
          {
            type: 'mcq',
            question: 'Cặp "lực và phản lực" trong Định luật III Newton có đặc điểm nào sau đây?',
            options: ['Cùng giá, cùng độ lớn, ngược chiều và đặt vào hai vật khác nhau', 'Cân bằng nhau vì đặt vào cùng một vật', 'Luôn xuất hiện sau khi vật chuyển động', 'Có độ lớn tỉ lệ nghịch với khối lượng'],
            correct: 0,
            explain: 'Lực và phản lực luôn xuất hiện đồng thời, cùng bản chất, ngược chiều, cùng độ lớn và tác dụng lên 2 vật tương tác.'
          }
        ]
      },
      {
        id: 'vl10-c3',
        grade: '10',
        gradeLabel: 'Lớp 10',
        badge: 'VẬT LÍ 10 • KẾT NỐI TRI THỨC',
        title: 'Chương 3: Công, Năng Lượng & Công Suất',
        subtitle: 'Công cơ học • Công suất • Động năng, Thế năng • Định luật bảo toàn cơ năng & Hiệu suất',
        labId: 'oscillation',
        theory: `
          <div class="space-y-4">
            <div class="p-4 rounded-2xl bg-[#F8F9FA] dark:bg-slate-900/70 border border-slate-200 dark:border-slate-700">
              <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">Công, Động Năng & Bảo Toàn Cơ Năng</h4>
              <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                $$A = F \\cdot s \\cdot \\cos\\alpha \\qquad W_đ = \\frac{1}{2}mv^2 \\qquad W = W_đ + W_t = \\text{const}$$
              </div>
              <p class="text-xs text-slate-600 dark:text-slate-300 mt-2">Định lí động năng: $\\Delta W_đ = W_{đ2} - W_{đ1} = A_{\\text{ngoại lực}}$.</p>
            </div>
          </div>
        `,
        methods: [
          {
            level: 'Vận Dụng',
            title: 'Dạng 1: Áp dụng Định lí động năng khi có lực cản',
            formula: '$$\\frac{1}{2}mv_2^2 - \\frac{1}{2}mv_1^2 = A_P + A_{\\text{cản}}$$',
            example: 'Một ô tô khối lượng $1,2\\text{ tấn}$ đang chạy với tốc độ $72\\text{ km/h}$ ($20\\text{ m/s}$) thì hãm phanh, đi thêm $50\\text{ m}$ thì dừng hẳn. Tính độ lớn lực hãm trung bình.',
            solution: '$0 - \\frac{1}{2} \\times 1200 \\times 20^2 = -F_h \\times 50 \\Rightarrow -240\\,000 = -50 F_h \\Rightarrow F_h = 4800\\text{ N}$.'
          }
        ],
        quiz: [
          {
            type: 'mcq',
            question: 'Khi một vật chuyển động thẳng đều trên mặt phẳng nằm ngang có ma sát, công của trọng lực tác dụng lên vật bằng:',
            options: ['$0$', '$mgh$', '$-F_{\\text{ms}} \\cdot s$', '$\\frac{1}{2}mv^2$'],
            correct: 0,
            explain: 'Trọng lực $\\vec{P}$ vuông góc với phương dịch chuyển ngang ($\\alpha = 90^\\circ$) nên $A_P = P s \\cos 90^\\circ = 0$.'
          }
        ]
      },
      {
        id: 'vl10-c4',
        grade: '10',
        gradeLabel: 'Lớp 10',
        badge: 'VẬT LÍ 10 • KẾT NỐI TRI THỨC',
        title: 'Chương 4: Động Lượng & Định Luật Bảo Toàn Động Lượng',
        subtitle: 'Động lượng • Xung lượng của lực • Va chạm đàn hồi & Va chạm mềm • Chuyển động bằng phản lực',
        labId: 'projectile',
        theory: `
          <div class="space-y-4">
            <div class="p-4 rounded-2xl bg-[#F8F9FA] dark:bg-slate-900/70 border border-slate-200 dark:border-slate-700">
              <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">Động lượng & Hệ kín (Hệ cô lập)</h4>
              <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                $$\\vec{p} = m\\vec{v} \\qquad \\Delta \\vec{p} = \\vec{F}\\Delta t \\qquad m_1\\vec{v}_1 + m_2\\vec{v}_2 = m_1\\vec{v}_1' + m_2\\vec{v}_2'$$
              </div>
            </div>
          </div>
        `,
        methods: [
          {
            level: 'Vận Dụng',
            title: 'Dạng 1: Va chạm mềm & Bài toán đạn nổ',
            formula: '$$\\vec{v} = \\frac{m_1\\vec{v}_1 + m_2\\vec{v}_2}{m_1 + m_2}$$',
            example: 'Viên đạn khối lượng $20\\text{ g}$ bay ngang với tốc độ $300\\text{ m/s}$ găm vào bao cát khối lượng $2,98\\text{ kg}$ đang đứng yên. Tính tốc độ của bao cát ngay sau va chạm.',
            solution: '$v = \\frac{0,02 \\times 300 + 2,98 \\times 0}{0,02 + 2,98} = \\frac{6}{3} = 2\\text{ m/s}$.'
          }
        ],
        quiz: [
          {
            type: 'mcq',
            question: 'Trong va chạm mềm giữa hai vật, đại lượng nào sau đây của hệ được bảo toàn?',
            options: ['Động lượng', 'Động năng', 'Cơ năng', 'Vận tốc'],
            correct: 0,
            explain: 'Trong va chạm mềm, động lượng của hệ kín luôn được bảo toàn, còn một phần động năng chuyển hóa thành nhiệt năng biến dạng.'
          }
        ]
      },
      {
        id: 'vl10-c5',
        grade: '10',
        gradeLabel: 'Lớp 10',
        badge: 'VẬT LÍ 10 • KẾT NỐI TRI THỨC',
        title: 'Chương 5: Chuyển Động Tròn Đều & Biến Dạng Vật Rắn',
        subtitle: 'Tốc độ góc • Gia tốc hướng tâm & Lực hướng tâm • Biến dạng đàn hồi & Định luật Hooke',
        labId: 'oscillation',
        theory: `
          <div class="space-y-4">
            <div class="p-4 rounded-2xl bg-[#F8F9FA] dark:bg-slate-900/70 border border-slate-200 dark:border-slate-700">
              <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">Chuyển động tròn đều & Định luật Hooke</h4>
              <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                $$a_{\\text{ht}} = \\frac{v^2}{r} = \\omega^2 r \\qquad F_{\\text{ht}} = m\\omega^2 r \\qquad F_{\\text{đh}} = k|\\Delta l|$$
              </div>
            </div>
          </div>
        `,
        methods: [
          {
            level: 'Vận Dụng',
            title: 'Dạng 1: Cân bằng của lò xo treo thẳng đứng',
            formula: '$$k\\Delta l_0 = mg \\implies k = \\frac{mg}{\\Delta l_0}$$',
            example: 'Treo vật $m = 200\\text{ g}$ vào lò xo thẳng đứng có $k = 50\\text{ N/m}$ ($g = 10\\text{ m/s}^2$). Tính độ giãn của lò xo khi cân bằng.',
            solution: '$\\Delta l_0 = \\frac{mg}{k} = \\frac{0,2 \\times 10}{50} = 0,04\\text{ m} = 4\\text{ cm}$.'
          }
        ],
        quiz: [
          {
            type: 'mcq',
            question: 'Trong chuyển động tròn đều, vectơ gia tốc hướng tâm luôn có đặc điểm:',
            options: ['Hướng vào tâm quỹ đạo và có độ lớn không đổi', 'Cùng hướng với vectơ vận tốc', 'Bằng $0$ vì tốc độ không đổi', 'Vuông góc với mặt phẳng quỹ đạo'],
            correct: 0,
            explain: 'Gia tốc hướng tâm đặc trưng cho sự thay đổi hướng của vận tốc nên luôn hướng vào tâm quỹ đạo.'
          }
        ]
      },

      // ==================== LỚP 11 (4 CHƯƠNG) ====================
      {
        id: 'vl11-c1',
        grade: '11',
        gradeLabel: 'Lớp 11',
        badge: 'VẬT LÍ 11 • KẾT NỐI TRI THỨC',
        title: 'Chương 6: Dao Động Điều Hòa & Con Lắc',
        subtitle: 'Phương trình li độ, vận tốc, gia tốc • Con lắc lò xo, con lắc đơn • Cộng hưởng cơ',
        labId: 'oscillation',
        theory: `
          <div class="space-y-4">
            <div class="p-4 rounded-2xl bg-[#F8F9FA] dark:bg-slate-900/70 border border-slate-200 dark:border-slate-700">
              <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">Hệ thức độc lập thời gian & Chu kì con lắc</h4>
              <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                $$A^2 = x^2 + \\frac{v^2}{\\omega^2} \\qquad T_{\\text{lò xo}} = 2\\pi\\sqrt{\\frac{m}{k}} \\qquad T_{\\text{đơn}} = 2\\pi\\sqrt{\\frac{\\ell}{g}}$$
              </div>
            </div>
          </div>
        `,
        methods: [
          {
            level: 'Vận Dụng',
            title: 'Dạng 1: Tìm thời gian ngắn nhất bằng Vòng tròn lượng giác',
            formula: '$$\\Delta t = \\frac{\\Delta \\varphi}{\\omega} = \\frac{\\Delta \\varphi}{2\\pi} T$$',
            example: 'Vật dao động điều hòa chu kì $T = 1,2\\text{ s}$. Thời gian ngắn nhất vật đi từ vị trí cân bằng $x = 0$ đến vị trí $x = A/2$ là bao nhiêu?',
            solution: 'Góc quét từ $x = 0$ đến $x = A/2$ là $\\Delta \\varphi = \\frac{\\pi}{6} \\Rightarrow \\Delta t = \\frac{T}{12} = 0,1\\text{ s}$.'
          }
        ],
        quiz: [
          {
            type: 'mcq',
            question: 'Trong dao động điều hòa, đại lượng nào sau đây luôn hướng về vị trí cân bằng?',
            options: ['Gia tốc và Lực kéo về', 'Vận tốc', 'Li độ', 'Động năng'],
            correct: 0,
            explain: 'Lực kéo về $F = -kx$ và gia tốc $a = -\\omega^2 x$ luôn trái dấu với li độ $x$, tức luôn hướng về VTCB.'
          }
        ]
      },
      {
        id: 'vl11-c2',
        grade: '11',
        gradeLabel: 'Lớp 11',
        badge: 'VẬT LÍ 11 • KẾT NỐI TRI THỨC',
        title: 'Chương 7: Sóng Cơ, Sóng Điện Từ & Giao Thoa',
        subtitle: 'Phương trình sóng • Giao thoa sóng cơ • Sóng dừng • Giao thoa ánh sáng khe Young',
        labId: 'wave',
        theory: `
          <div class="space-y-4">
            <div class="p-4 rounded-2xl bg-[#F8F9FA] dark:bg-slate-900/70 border border-slate-200 dark:border-slate-700">
              <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">Sóng dừng & Giao thoa ánh sáng Young</h4>
              <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                $$\\ell = k\\frac{\\lambda}{2} \\text{ (2 đầu cố định)} \\qquad i = \\frac{\\lambda D}{a}$$
              </div>
            </div>
          </div>
        `,
        methods: [
          {
            level: 'Vận Dụng',
            title: 'Dạng 1: Xác định vân sáng, vân tối trong giao thoa Young',
            formula: '$$x_s = k \\cdot i \\qquad x_t = \\left(k + \\frac{1}{2}\\right)i$$',
            example: 'Trong thí nghiệm Young có $a = 1\\text{ mm}, D = 2\\text{ m}, \\lambda = 0,6\\,\\mu\\text{m}$. Tính khoảng vân $i$ và vị trí vân sáng bậc 3.',
            solution: '$i = \\frac{0,6 \\times 2}{1} = 1,2\\text{ mm}$. Vân sáng bậc 3: $x_{s3} = 3 \\times 1,2 = 3,6\\text{ mm}$.'
          }
        ],
        quiz: [
          {
            type: 'mcq',
            question: 'Trên một sợi dây đàn hồi hai đầu cố định đang có sóng dừng với $4$ bó sóng, số nút sóng trên dây (kể cả hai đầu) là:',
            options: ['$5$ nút', '$4$ nút', '$3$ nút', '$8$ nút'],
            correct: 0,
            explain: 'Dây hai đầu cố định có $k$ bó sóng thì có $k$ bụng sóng và $k + 1 = 5$ nút sóng.'
          }
        ]
      },
      {
        id: 'vl11-c3',
        grade: '11',
        gradeLabel: 'Lớp 11',
        badge: 'VẬT LÍ 11 • KẾT NỐI TRI THỨC',
        title: 'Chương 8: Trường Tĩnh Điện & Tụ Điện',
        subtitle: 'Định luật Coulomb • Cường độ điện trường • Điện thế, Hiệu điện thế • Tụ điện & Năng lượng điện trường',
        labId: 'em',
        theory: `
          <div class="space-y-4">
            <div class="p-4 rounded-2xl bg-[#F8F9FA] dark:bg-slate-900/70 border border-slate-200 dark:border-slate-700">
              <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">Định luật Coulomb, Điện trường & Tụ điện</h4>
              <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                $$F = k\\frac{|q_1 q_2|}{\\varepsilon r^2} \\qquad E = \\frac{U}{d} \\qquad Q = C \\cdot U \\qquad W = \\frac{1}{2}CU^2$$
              </div>
            </div>
          </div>
        `,
        methods: [
          {
            level: 'Vận Dụng',
            title: 'Dạng 1: Chuyển động của điện tích trong điện trường đều',
            formula: '$$A_{MN} = q U_{MN} = \\frac{1}{2}mv_N^2 - \\frac{1}{2}mv_M^2$$',
            example: 'Electron ($q = -1,6\\cdot 10^{-19}\\text{ C}, m = 9,1\\cdot 10^{-31}\\text{ kg}$) được tăng tốc từ trạng thái nghỉ qua hiệu điện thế $U = 100\\text{ V}$. Tính tốc độ đạt được.',
            solution: '$\\frac{1}{2}mv^2 = |q|U \\Rightarrow v = \\sqrt{\\frac{2 \\times 1,6\\cdot 10^{-19} \\times 100}{9,1\\cdot 10^{-31}}} \\approx 5,93\\cdot 10^6\\text{ m/s}$.'
          }
        ],
        quiz: [
          {
            type: 'mcq',
            question: 'Khi khoảng cách giữa hai điện tích điểm tăng lên $3$ lần thì lực tương tác tĩnh điện giữa chúng sẽ:',
            options: ['Giảm đi $9$ lần', 'Giảm đi $3$ lần', 'Tăng lên $9$ lần', 'Tăng lên $3$ lần'],
            correct: 0,
            explain: 'Theo định luật Coulomb $F \\propto \\frac{1}{r^2}$, khi $r$ tăng $3$ lần thì $F$ giảm $3^2 = 9$ lần.'
          }
        ]
      },
      {
        id: 'vl11-c4',
        grade: '11',
        gradeLabel: 'Lớp 11',
        badge: 'VẬT LÍ 11 • KẾT NỐI TRI THỨC',
        title: 'Chương 9: Dòng Điện & Mạch Điện Không Đổi',
        subtitle: 'Cường độ dòng điện • Điện trở • Nguồn điện & Suất điện động • Định luật Ohm toàn mạch',
        labId: 'em',
        theory: `
          <div class="space-y-4">
            <div class="p-4 rounded-2xl bg-[#F8F9FA] dark:bg-slate-900/70 border border-slate-200 dark:border-slate-700">
              <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">Định luật Ohm toàn mạch & Hiệu suất nguồn</h4>
              <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                $$I = \\frac{\\mathscr{E}}{R_N + r} \\qquad U_N = \\mathscr{E} - I r \\qquad H = \\frac{U_N}{\\mathscr{E}} = \\frac{R_N}{R_N + r}$$
              </div>
            </div>
          </div>
        `,
        methods: [
          {
            level: 'Vận Dụng Cao',
            title: 'Dạng 1: Công suất mạch ngoài cực đại',
            formula: '$$P_{\\text{max}} = \\frac{\\mathscr{E}^2}{4r} \\iff R_N = r$$',
            example: 'Nguồn điện có $\\mathscr{E} = 12\\text{ V}, r = 2\\,\\Omega$ mắc với biến trở $R$. Điều chỉnh $R$ để công suất trên $R$ cực đại. Tìm $P_{\\text{max}}$.',
            solution: 'Khi $R = r = 2\\,\\Omega$, $P_{\\text{max}} = \\frac{12^2}{4 \\times 2} = 18\\text{ W}$.'
          }
        ],
        quiz: [
          {
            type: 'mcq',
            question: 'Khi xảy ra hiện tượng đoản mạch ($R_N \\approx 0$), cường độ dòng điện qua nguồn bằng:',
            options: ['$\\mathscr{E}/r$', '$0$', '$\\mathscr{E} \\cdot r$', '$\\infty$'],
            correct: 0,
            explain: 'Khi $R_N = 0$, $I = \\frac{\\mathscr{E}}{r}$ đạt giá trị cực đại.'
          }
        ]
      },

      // ==================== LỚP 12 - KẾT NỐI TRI THỨC (4 CHƯƠNG) ====================
      {
        id: 'vl12-c1',
        grade: '12',
        gradeLabel: 'Lớp 12',
        badge: 'VẬT LÍ 12 • KẾT NỐI TRI THỨC',
        title: 'Chương 10: Vật Lí Nhiệt & Nhiệt Động Lực Học',
        subtitle: 'Nội năng • Nguyên lí I NĐLH • Nhiệt dung riêng, Nhiệt nóng chảy riêng & Nhiệt hóa hơi riêng',
        labId: 'gas',
        theory: `
          <div class="space-y-4">
            <div class="p-4 rounded-2xl bg-amber-50/80 dark:bg-amber-950/30 border-l-4 border-amber-500">
              <h4 class="font-bold text-amber-900 dark:text-amber-300 text-sm mb-1">💡 Trọng Tâm SGK Vật Lí 12 Mới</h4>
              <p class="text-xs sm:text-sm text-slate-700 dark:text-slate-300">Nội năng $U$ là tổng động năng và thế năng của các phân tử cấu tạo nên vật. Nội năng phụ thuộc vào nhiệt độ $T$ và thể tích $V$.</p>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div class="p-4 rounded-2xl bg-[#F8F9FA] dark:bg-slate-900/70 border border-slate-200 dark:border-slate-700">
                <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">1. Nguyên lí I Nhiệt động lực học</h4>
                <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                  $$\\Delta U = A + Q$$
                </div>
                <p class="text-xs text-slate-600 dark:text-slate-400 mt-2">$Q>0$: nhận nhiệt; $Q<0$: tỏa nhiệt; $A>0$: nhận công; $A<0$: sinh công.</p>
              </div>
              <div class="p-4 rounded-2xl bg-[#F8F9FA] dark:bg-slate-900/70 border border-slate-200 dark:border-slate-700">
                <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">2. Nhiệt chuyển thể</h4>
                <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                  $$Q = m c \\Delta T \\qquad Q_{\\text{nc}} = \\lambda m \\qquad Q_{\\text{hh}} = L m$$
                </div>
              </div>
            </div>
          </div>
        `,
        methods: [
          {
            level: 'Vận Dụng',
            title: 'Dạng 1: Cân bằng nhiệt có kèm chuyển thể nóng chảy / hóa hơi',
            formula: '$$\\sum Q_{\\text{tỏa}} + \\sum Q_{\\text{thu}} = 0$$',
            example: 'Thả $200\\text{ g}$ nước đá ở $0^\\circ\\text{C}$ vào $500\\text{ g}$ nước ở $40^\\circ\\text{C}$. Biết $c_{\\text{nước}} = 4200\\text{ J/kg.K}$ và $\\lambda = 3,36\\cdot 10^5\\text{ J/kg}$. Tìm nhiệt độ cân bằng.',
            solution: '$Q_{\\text{tan}} = 0,2 \\times 3,36\\cdot 10^5 = 67\\,200\\text{ J} < Q_{\\text{tỏa max}} = 84\\,000\\text{ J}$.<br>Đá tan hết: $67\\,200 + 0,2 \\times 4200 t = 0,5 \\times 4200(40 - t) \\Rightarrow t \\approx 5,71^\\circ\\text{C}$.'
          }
        ],
        quiz: [
          {
            type: 'mcq',
            question: 'Trường hợp nào sau đây ứng với quá trình hệ <strong>truyền nhiệt ra môi trường</strong> và <strong>nhận công</strong>?',
            options: ['$Q < 0$ và $A > 0$', '$Q > 0$ và $A < 0$', '$Q < 0$ và $A < 0$', '$Q > 0$ và $A > 0$'],
            correct: 0,
            explain: 'Hệ tỏa nhiệt nên $Q < 0$; hệ nhận công từ bên ngoài nên $A > 0$.'
          },
          {
            type: 'tf',
            question: 'Đúng hay Sai: <em>"Trong suốt quá trình nước đá đang tan ở áp suất tiêu chuẩn $1\\text{ atm}$, nhiệt độ của hỗn hợp nước và nước đá không đổi dù vẫn tiếp tục nhận nhiệt lượng."</em>',
            correctBool: true,
            explain: 'ĐÚNG! Nhiệt lượng nhận vào dùng để phá vỡ liên kết mạng tinh thể (tăng thế năng phân tử) nên nhiệt độ giữ nguyên ở $0^\\circ\\text{C}$.'
          },
          {
            type: 'short',
            question: 'Viên đạn chì bay với tốc độ $v = 200\\text{ m/s}$ xuyên vào tấm gỗ và dừng lại. Biết $60\\%$ động năng biến thành nội năng của đạn ($c = 130\\text{ J/kg.K}$). Độ tăng nhiệt độ của đạn là bao nhiêu Kelvin (làm tròn 1 chữ số thập phân)?',
            answer: '92.3',
            explain: '$\\Delta T = \\frac{0,3 v^2}{c} = \\frac{0,3 \\times 40000}{130} \\approx 92,3\\text{ K}$.'
          }
        ]
      },
      {
        id: 'vl12-c2',
        grade: '12',
        gradeLabel: 'Lớp 12',
        badge: 'VẬT LÍ 12 • KẾT NỐI TRI THỨC',
        title: 'Chương 11: Khí Lí Tưởng & Thuyết Động Học Phân Tử',
        subtitle: 'Định luật Boyle, Charles • Phương trình Clapeyron • Áp suất chất khí & Động năng phân tử',
        labId: 'gas',
        theory: `
          <div class="space-y-4">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div class="p-4 rounded-2xl bg-[#F8F9FA] dark:bg-slate-900/70 border border-slate-200 dark:border-slate-700">
                <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">1. Phương trình trạng thái Khí lí tưởng</h4>
                <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                  $$\\frac{p_1 V_1}{T_1} = \\frac{p_2 V_2}{T_2} \\qquad pV = nRT$$
                </div>
              </div>
              <div class="p-4 rounded-2xl bg-[#F8F9FA] dark:bg-slate-900/70 border border-slate-200 dark:border-slate-700">
                <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">2. Áp suất & Động năng phân tử</h4>
                <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                  $$p = \\frac{1}{3}\\mu m \\overline{v^2} = \\mu k T \\qquad \\overline{E_đ} = \\frac{3}{2}kT$$
                </div>
              </div>
            </div>
          </div>
        `,
        methods: [
          {
            level: 'Vận Dụng',
            title: 'Dạng 1: Bài toán bơm khí đẳng nhiệt',
            formula: '$$p_1 (V_0 + n\\Delta V) = p_2 V_0$$',
            example: 'Dùng bơm tay dung tích $100\\text{ cm}^3$ bơm không khí ở $1\\text{ atm}$ vào bóng $2\\text{ lít}$ ban đầu chứa khí ở $1\\text{ atm}$. Sau $30$ lần bơm, áp suất trong bóng là bao nhiêu?',
            solution: '$1 \\times (2000 + 30 \\times 100) = p_2 \\times 2000 \\Rightarrow p_2 = 2,5\\text{ atm}$.'
          }
        ],
        quiz: [
          {
            type: 'mcq',
            question: 'Khi nhiệt độ tuyệt đối của một khối khí lí tưởng tăng lên $4$ lần thì tốc độ căn quân phương $v_{\\text{rms}}$ của các phân tử khí sẽ:',
            options: ['Tăng lên $2$ lần', 'Tăng lên $4$ lần', 'Tăng lên $16$ lần', 'Giảm đi $2$ lần'],
            correct: 0,
            explain: '$v_{\\text{rms}} = \\sqrt{\\frac{3kT}{m}} \\propto \\sqrt{T}$ nên $T$ tăng $4$ lần thì $v_{\\text{rms}}$ tăng $2$ lần.'
          }
        ]
      },
      {
        id: 'vl12-c3',
        grade: '12',
        gradeLabel: 'Lớp 12',
        badge: 'VẬT LÍ 12 • KẾT NỐI TRI THỨC',
        title: 'Chương 12: Từ Trường & Cảm Ứng Điện Từ',
        subtitle: 'Lực từ Ampère • Từ thông • Định luật Faraday & Lenz • Dòng điện xoay chiều & Máy biến áp',
        labId: 'em',
        theory: `
          <div class="space-y-4">
            <div class="p-4 rounded-2xl bg-[#F8F9FA] dark:bg-slate-900/70 border border-slate-200 dark:border-slate-700">
              <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">Từ thông, Suất điện động cảm ứng & Máy biến áp</h4>
              <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                $$\\Phi = NBS\\cos\\alpha \\qquad e_c = -\\frac{\\Delta\\Phi}{\\Delta t} \\qquad \\frac{U_1}{U_2} = \\frac{N_1}{N_2}$$
              </div>
            </div>
          </div>
        `,
        methods: [
          {
            level: 'Vận Dụng Cao',
            title: 'Dạng 1: Thanh dẫn chuyển động cắt đường sức từ',
            formula: '$$|e_c| = B l v \\sin\\theta \\qquad F_t = B I l$$',
            example: 'Thanh kim loại dài $l = 0,5\\text{ m}$ trượt đều tốc độ $v = 4\\text{ m/s}$ vuông góc từ trường $B = 0,4\\text{ T}$, mạch kín $R = 2\\,\\Omega$. Tính lực từ cản trở thanh.',
            solution: '$|e_c| = 0,4 \\times 0,5 \\times 4 = 0,8\\text{ V} \\Rightarrow I = 0,4\\text{ A} \\Rightarrow F_t = 0,4 \\times 0,4 \\times 0,5 = 0,08\\text{ N}$.'
          }
        ],
        quiz: [
          {
            type: 'mcq',
            question: 'Khi đưa cực Bắc (N) của nam châm lại gần vòng dây dẫn kín, dòng điện cảm ứng trong vòng dây tạo ra từ trường có tác dụng:',
            options: ['Đẩy cực Bắc của nam châm ra xa', 'Hút cực Bắc của nam châm lại gần', 'Không tương tác với nam châm', 'Làm nam châm quay ngang'],
            correct: 0,
            explain: 'Theo định luật Lenz, dòng cảm ứng luôn chống lại nguyên nhân sinh ra nó.'
          }
        ]
      },
      {
        id: 'vl12-c4',
        grade: '12',
        gradeLabel: 'Lớp 12',
        badge: 'VẬT LÍ 12 • KẾT NỐI TRI THỨC',
        title: 'Chương 13: Vật Lí Hạt Nhân & Phóng Xạ',
        subtitle: 'Độ hụt khối & Năng lượng liên kết • Phản ứng phân hạch, nhiệt hạch • Định luật phóng xạ',
        labId: 'radioactive',
        theory: `
          <div class="space-y-4">
            <div class="p-4 rounded-2xl bg-[#F8F9FA] dark:bg-slate-900/70 border border-slate-200 dark:border-slate-700">
              <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">Năng lượng liên kết & Định luật phóng xạ</h4>
              <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                $$W_{\\text{lk}} = \\Delta m \\cdot c^2 \\qquad N(t) = N_0 \\cdot 2^{-\\frac{t}{T}} \\qquad H(t) = \\lambda N(t)$$
              </div>
            </div>
          </div>
        `,
        methods: [
          {
            level: 'Vận Dụng',
            title: 'Dạng 1: Định tuổi cổ vật bằng đồng vị Carbon $^{14}\\text{C}$',
            formula: '$$t = T \\cdot \\log_2\\left(\\frac{H_0}{H}\\right)$$',
            example: 'Mẫu gỗ cổ có độ phóng xạ bằng $12,5\\%$ mẫu gỗ tươi cùng khối lượng ($T = 5730\\text{ năm}$). Tính tuổi mẫu gỗ.',
            solution: '$\\frac{H}{H_0} = \\frac{1}{8} = 2^{-3} \\Rightarrow t = 3 \\times 5730 = 17\\,190\\text{ năm}$.'
          }
        ],
        quiz: [
          {
            type: 'mcq',
            question: 'Đại lượng đặc trưng cho mức độ bền vững của một hạt nhân là:',
            options: ['Năng lượng liên kết riêng', 'Năng lượng liên kết', 'Số khối A', 'Số neutron'],
            correct: 0,
            explain: 'Năng lượng liên kết riêng $\\varepsilon = W_{\\text{lk}}/A$ càng lớn thì hạt nhân càng bền vững.'
          }
        ]
      },

      // ==================== MỞ RỘNG HSG / ĐGTD / ĐẠI HỌC (5 CHUYÊN ĐỀ) ====================
      {
        id: 'adv-c14',
        grade: 'adv',
        gradeLabel: 'HSG/ĐH',
        badge: 'MỞ RỘNG • HSG QUỐC GIA & ĐẠI HỌC',
        title: 'Chuyên Đề 14: Cơ Học Vật Rắn & Chuyển Động Quay',
        subtitle: 'Moment quán tính • Phương trình động lực học vật rắn • Bảo toàn moment động lượng',
        labId: 'oscillation',
        theory: `
          <div class="space-y-4">
            <div class="p-4 rounded-2xl bg-blue-50/70 dark:bg-blue-950/30 border border-blue-200 dark:border-blue-900">
              <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">Động lực học vật rắn quay quanh trục cố định</h4>
              <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                $$M = I \\cdot \\gamma \\qquad L = I \\cdot \\omega = \\text{const} \\qquad W_{\\text{đ quay}} = \\frac{1}{2}I\\omega^2$$
              </div>
              <p class="text-xs text-slate-600 dark:text-slate-300 mt-2">Moment quán tính: Trụ đặc $I = \\frac{1}{2}mR^2$; Quả cầu đặc $I = \\frac{2}{5}mR^2$; Vành tròn $I = mR^2$.</p>
            </div>
          </div>
        `,
        methods: [
          {
            level: 'HSG & Đại Học',
            title: 'Dạng 1: Vật rắn lăn không trượt trên mặt phẳng nghiêng',
            formula: '$$a = \\frac{g\\sin\\alpha}{1 + \\frac{I}{mR^2}}$$',
            example: 'Một quả cầu đặc đồng chất lăn không trượt từ đỉnh dốc nghiêng góc $\\alpha = 30^\\circ$ ($g = 10\\text{ m/s}^2$). Tính gia tốc khối tâm.',
            solution: 'Với quả cầu đặc $I = \\frac{2}{5}mR^2 \\Rightarrow a = \\frac{10 \\sin 30^\\circ}{1 + 0,4} = \\frac{5}{1,4} \\approx 3,57\\text{ m/s}^2$.'
          }
        ],
        quiz: [
          {
            type: 'mcq',
            question: 'Thả cùng lúc một vành tròn ($I = mR^2$) và một trụ đặc ($I = \\frac{1}{2}mR^2$) cùng khối lượng, cùng bán kính lăn không trượt từ đỉnh dốc. Vật nào xuống chân dốc trước?',
            options: ['Trụ đặc xuống trước vì có moment quán tính nhỏ hơn', 'Vành tròn xuống trước', 'Cả hai xuống cùng lúc', 'Phụ thuộc vào hệ số ma sát'],
            correct: 0,
            explain: 'Gia tốc $a = \\frac{g\\sin\\alpha}{1 + I/(mR^2)}$, trụ đặc có $I$ nhỏ hơn nên gia tốc lớn hơn và xuống chân dốc trước.'
          }
        ]
      },
      {
        id: 'adv-c15',
        grade: 'adv',
        gradeLabel: 'HSG/ĐH',
        badge: 'MỞ RỘNG • NHIỆT ĐỘNG LỰC HỌC ĐẠI CƯƠNG',
        title: 'Chuyên Đề 15: Chu Trình Carnot, Động Cơ Nhiệt & Entropy',
        subtitle: 'Nhiệt dung mol đẳng tích/đẳng áp • Quá trình đoạn nhiệt Poisson • Chu trình Carnot & Entropy',
        labId: 'gas',
        theory: `
          <div class="space-y-4">
            <div class="p-4 rounded-2xl bg-blue-50/70 dark:bg-blue-950/30 border border-blue-200 dark:border-blue-900">
              <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">Quá trình đoạn nhiệt & Hiệu suất Carnot</h4>
              <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                $$p V^\\gamma = \\text{const} \\qquad H_{\\text{Carnot}} = 1 - \\frac{T_2}{T_1} \\qquad \\Delta S = \\int \\frac{\\delta Q}{T}$$
              </div>
              <p class="text-xs text-slate-600 dark:text-slate-300 mt-2">Hệ số đoạn nhiệt $\\gamma = \\frac{C_p}{C_V} = \\frac{i+2}{i}$ ($\\gamma = 5/3$ cho khí đơn nguyên tử, $\\gamma = 7/5$ cho khí lưỡng nguyên tử).</p>
            </div>
          </div>
        `,
        methods: [
          {
            level: 'HSG & Đại Học',
            title: 'Dạng 1: Hiệu suất tối đa của động cơ nhiệt',
            formula: '$$H_{\\text{max}} = 1 - \\frac{T_{\\text{lạnh}}}{T_{\\text{nóng}}}$$',
            example: 'Một động cơ nhiệt hoạt động giữa nguồn nóng $327^\\circ\\text{C}$ và nguồn lạnh $27^\\circ\\text{C}$. Hiệu suất cực đại động cơ có thể đạt là bao nhiêu?',
            solution: '$T_1 = 327 + 273 = 600\\text{ K}; T_2 = 27 + 273 = 300\\text{ K} \\Rightarrow H_{\\text{max}} = 1 - \\frac{300}{600} = 50\\%$.'
          }
        ],
        quiz: [
          {
            type: 'mcq',
            question: 'Trong quá trình giãn nở đoạn nhiệt ($Q = 0$) của một khối khí lí tưởng, nhiệt độ của khí sẽ:',
            options: ['Giảm xuống vì nội năng chuyển hóa thành công giãn nở', 'Tăng lên', 'Không đổi', 'Tăng rồi giảm'],
            correct: 0,
            explain: 'Vì $Q = 0$ và khí giãn nở sinh công ($A < 0$) nên $\\Delta U = A < 0 \\Rightarrow T$ giảm.'
          }
        ]
      },
      {
        id: 'adv-c16',
        grade: 'adv',
        gradeLabel: 'HSG/ĐH',
        badge: 'MỞ RỘNG • QUANG HỌC & LƯỢNG TỬ',
        title: 'Chuyên Đề 16: Quang Hình Học & Quang Lượng Tử',
        subtitle: 'Thấu kính mỏng, Lăng kính • Hiện tượng quang điện ngoài • Mẫu nguyên tử Bohr',
        labId: 'optics',
        theory: `
          <div class="space-y-4">
            <div class="p-4 rounded-2xl bg-blue-50/70 dark:bg-blue-950/30 border border-blue-200 dark:border-blue-900">
              <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">Công thức Einstein & Thấu kính mỏng</h4>
              <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                $$\\varepsilon = hf = \\frac{hc}{\\lambda} = A + \\frac{1}{2}mv_{0\\text{max}}^2 \\qquad \\frac{1}{f} = \\frac{1}{d} + \\frac{1}{d'}$$
              </div>
            </div>
          </div>
        `,
        methods: [
          {
            level: 'Vận Dụng Cao',
            title: 'Dạng 1: Giới hạn quang điện & Động năng ban đầu cực đại',
            formula: '$$\\lambda_0 = \\frac{hc}{A} \\qquad |e|U_h = \\frac{1}{2}mv_{0\\text{max}}^2$$',
            example: 'Kim loại làm catốt có công thoát $A = 2,48\\text{ eV}$. Chiếu ánh sáng có bước sóng $\\lambda = 0,4\\,\\mu\\text{m}$ ($hc = 1,242\\text{ eV}\\cdot\\mu\\text{m}$). Tính động năng ban đầu cực đại của quang electron.',
            solution: '$\\varepsilon = \\frac{1,242}{0,4} = 3,105\\text{ eV} \\Rightarrow W_{đ0\\text{max}} = 3,105 - 2,48 = 0,625\\text{ eV}$.'
          }
        ],
        quiz: [
          {
            type: 'mcq',
            question: 'Hiện tượng quang điện ngoài chỉ xảy ra khi bước sóng $\\lambda$ của ánh sáng kích thích thỏa mãn:',
            options: ['$\\lambda \\le \\lambda_0$', '$\\lambda > \\lambda_0$', 'Cường độ sáng rất lớn với mọi $\\lambda$', '$\\lambda = 2\\lambda_0$'],
            correct: 0,
            explain: 'Điều kiện xảy ra quang điện ngoài là năng lượng photon $\\varepsilon \\ge A \\iff \\lambda \\le \\lambda_0$.'
          }
        ]
      },
      {
        id: 'adv-c17',
        grade: 'adv',
        gradeLabel: 'HSG/ĐH',
        badge: 'MỞ RỘNG • ĐIỆN XOAY CHIỀU NÂNG CAO',
        title: 'Chuyên Đề 17: Mạch Điện Xoay Chiều RLC & Giản Đồ Fresnel',
        subtitle: 'Tổng trở mạch RLC nối tiếp • Cộng hưởng điện • Hệ số công suất • Mạch dao động LC',
        labId: 'rlc',
        theory: `
          <div class="space-y-4">
            <div class="p-4 rounded-2xl bg-blue-50/70 dark:bg-blue-950/30 border border-blue-200 dark:border-blue-900">
              <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">Tổng trở & Điều kiện Cộng hưởng điện</h4>
              <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                $$Z = \\sqrt{R^2 + (Z_L - Z_C)^2} \\qquad \\tan\\varphi = \\frac{Z_L - Z_C}{R} \\qquad \\omega_0 = \\frac{1}{\\sqrt{LC}}$$
              </div>
            </div>
          </div>
        `,
        methods: [
          {
            level: 'Vận Dụng Cao',
            title: 'Dạng 1: Bài toán Cộng hưởng điện trong mạch RLC',
            formula: '$$Z_L = Z_C \\implies Z_{\\text{min}} = R, \\quad I_{\\text{max}} = \\frac{U}{R}, \\quad \\cos\\varphi = 1$$',
            example: 'Mạch RLC nối tiếp có $R = 50\\,\\Omega, L = \\frac{1}{\\pi}\\text{ H}$. Đặt điện áp xoay chiều $f = 50\\text{ Hz}, U = 100\\text{ V}$. Tìm $C$ để công suất mạch cực đại và tính $P_{\\text{max}}$.',
            solution: '$Z_L = 100\\,\\Omega$. Để cộng hưởng $Z_C = 100\\,\\Omega \\Rightarrow C = \\frac{10^{-4}}{\\pi}\\text{ F}$. Khi đó $P_{\\text{max}} = \\frac{U^2}{R} = \\frac{100^2}{50} = 200\\text{ W}$.'
          }
        ],
        quiz: [
          {
            type: 'mcq',
            question: 'Khi trong mạch điện xoay chiều RLC nối tiếp xảy ra hiện tượng cộng hưởng điện thì hệ số công suất $\\cos\\varphi$ bằng:',
            options: ['$1$', '$0$', '$0,5$', '$\\sqrt{2}/2$'],
            correct: 0,
            explain: 'Khi cộng hưởng $Z_L = Z_C$, điện áp cùng pha với dòng điện ($\\varphi = 0$) nên $\\cos\\varphi = 1$.'
          }
        ]
      },
      {
        id: 'adv-c18',
        grade: 'adv',
        gradeLabel: 'HSG/ĐH',
        badge: 'MỞ RỘNG • VẬT LÍ HIỆN ĐẠI ĐẠI HỌC',
        title: 'Chuyên Đề 18: Thuyết Tương Đối Hẹp Einstein',
        subtitle: 'Hai tiên đề Einstein • Sự giãn nở thời gian • Sự co độ dài • Hệ thức năng lượng E = mc²',
        labId: 'radioactive',
        theory: `
          <div class="space-y-4">
            <div class="p-4 rounded-2xl bg-blue-50/70 dark:bg-blue-950/30 border border-blue-200 dark:border-blue-900">
              <h4 class="font-serif font-bold text-blue-950 dark:text-teal-400 text-sm mb-2">Hệ số Lorentz & Hệ thức Einstein</h4>
              <div class="p-3 rounded-xl bg-white dark:bg-slate-800 text-center font-bold border border-slate-200 dark:border-slate-700">
                $$\\gamma = \\frac{1}{\\sqrt{1 - v^2/c^2}} \\qquad \\Delta t = \\gamma \\Delta t_0 \\qquad l = \\frac{l_0}{\\gamma} \\qquad E = \\gamma m_0 c^2$$
              </div>
            </div>
          </div>
        `,
        methods: [
          {
            level: 'Đại Học & Olympic',
            title: 'Dạng 1: Động năng tương đối tính của hạt chuyển động nhanh',
            formula: '$$W_đ = E - E_0 = (\\gamma - 1)m_0 c^2$$',
            example: 'Một hạt chuyển động với tốc độ $v = 0,6c$. Tính hệ số Lorentz $\\gamma$ và tỉ số giữa động năng với năng lượng nghỉ của hạt.',
            solution: '$\\gamma = \\frac{1}{\\sqrt{1 - 0,6^2}} = \\frac{1}{0,8} = 1,25$.<br>Tỉ số $\\frac{W_đ}{E_0} = \\gamma - 1 = 0,25 = 25\\%$.'
          }
        ],
        quiz: [
          {
            type: 'mcq',
            question: 'Theo thuyết tương đối hẹp của Einstein, một đồng hồ chuyển động rất nhanh so với người quan sát đứng yên sẽ chạy:',
            options: ['Chậm hơn đồng hồ đứng yên ($\\Delta t > \\Delta t_0$)', 'Nhanh hơn đồng hồ đứng yên', 'Hoàn toàn giống đồng hồ đứng yên', 'Chạy ngược chiều thời gian'],
            correct: 0,
            explain: 'Hiện tượng giãn nở thời gian: $\\Delta t = \\gamma \\Delta t_0 > \\Delta t_0$.'
          }
        ]
      }
    ];

    const extendedTheoryData = {
      'vl10-c1': `
        <section class="space-y-4 pt-5 border-t border-slate-200 dark:border-slate-700">
          <h3 class="font-serif font-bold text-lg text-blue-950 dark:text-white">Lý thuyết mở rộng: Mô tả chuyển động</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl bg-teal-50/70 dark:bg-teal-950/25 border border-teal-200 dark:border-teal-900"><h4 class="font-bold text-sm text-teal-900 dark:text-teal-300 mb-2">Đại lượng và đồ thị</h4><p class="text-sm leading-relaxed">Chọn vật làm mốc, hệ quy chiếu và chiều dương trước khi lập phương trình. Quãng đường là độ dài đường đi; độ dịch chuyển là vectơ nối vị trí đầu với vị trí cuối. Vận tốc trung bình dùng độ dịch chuyển, còn tốc độ trung bình dùng tổng quãng đường. Trên đồ thị tọa độ–thời gian, độ dốc biểu thị vận tốc; trên đồ thị vận tốc–thời gian, diện tích có dấu biểu thị độ dịch chuyển.</p></div>
            <div class="p-4 rounded-xl bg-amber-50/70 dark:bg-amber-950/20 border border-amber-200 dark:border-amber-900"><h4 class="font-bold text-sm text-amber-900 dark:text-amber-300 mb-2">Chuyển động biến đổi đều và chuyển động ném</h4><p class="text-sm leading-relaxed">Gia tốc không đổi nghĩa là vận tốc biến thiên đều theo thời gian. Rơi tự do là chuyển động có gia tốc hướng xuống $g$ khi bỏ qua lực cản. Với vật ném, tách chuyển động theo hai trục: phương ngang đều, phương thẳng đứng biến đổi đều; hai chuyển động có cùng thời gian $t$.</p><p class="mt-2 text-sm font-mono">$v_x=v₀ cosα$; $v_y=v₀ sinα-gt$; $x=v₀ cosα·t$; $y=v₀ sinα·t-gt²/2$.</p></div>
          </div>
          <p class="text-sm text-rose-800 dark:text-rose-300"><strong>Dễ nhầm:</strong> đổi km/h sang m/s bằng cách chia 3,6; xác định dấu của $a$ theo chiều dương đã chọn, không mặc định gia tốc luôn dương.</p>
        </section>`,
      'vl10-c2': `
        <section class="space-y-4 pt-5 border-t border-slate-200 dark:border-slate-700">
          <h3 class="font-serif font-bold text-lg text-blue-950 dark:text-white">Lý thuyết mở rộng: Phân tích lực và lập phương trình động lực học</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl bg-teal-50/70 dark:bg-teal-950/25 border border-teal-200 dark:border-teal-900"><h4 class="font-bold text-sm text-teal-900 dark:text-teal-300 mb-2">Sơ đồ lực tự do</h4><p class="text-sm leading-relaxed">Cô lập vật đang xét, vẽ các lực do những vật khác tác dụng: trọng lực, phản lực, lực căng, ma sát và lực đàn hồi. Chọn trục thuận tiện rồi chiếu định luật II Newton lên từng trục. Trên mặt phẳng nghiêng góc $α$, trọng lực có các thành phần $mg sinα$ dọc mặt phẳng và $mg cosα$ vuông góc mặt phẳng.</p></div>
            <div class="p-4 rounded-xl bg-amber-50/70 dark:bg-amber-950/20 border border-amber-200 dark:border-amber-900"><h4 class="font-bold text-sm text-amber-900 dark:text-amber-300 mb-2">Nhận diện các lực</h4><p class="text-sm leading-relaxed">Ma sát nghỉ tự điều chỉnh đến một giá trị giới hạn; ma sát trượt thường có độ lớn $F_ms=μN$ và ngược chiều trượt tương đối. Lực đàn hồi hướng chống lại biến dạng. Cặp lực và phản lực cùng độ lớn, ngược chiều nhưng đặt lên hai vật khác nhau nên không triệt tiêu trong sơ đồ lực của một vật.</p></div>
          </div>
          <p class="text-sm text-slate-700 dark:text-slate-300"><strong>Quy trình:</strong> vẽ lực → chọn trục → chiếu $ΣF=ma$ → bổ sung điều kiện động học hoặc liên kết dây → kiểm tra đơn vị và chiều gia tốc. Không đồng nhất lực hướng tâm với một lực mới: đó là hợp lực theo phương bán kính.</p>
        </section>`,
      'vl10-c3': `
        <section class="space-y-4 pt-5 border-t border-slate-200 dark:border-slate-700">
          <h3 class="font-serif font-bold text-lg text-blue-950 dark:text-white">Lý thuyết mở rộng: Theo dõi sự chuyển hóa năng lượng</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl bg-teal-50/70 dark:bg-teal-950/25 border border-teal-200 dark:border-teal-900"><h4 class="font-bold text-sm text-teal-900 dark:text-teal-300 mb-2">Công và định lí động năng</h4><p class="text-sm leading-relaxed">Công của lực không đổi phụ thuộc vào hình chiếu độ dịch chuyển lên phương lực; công dương làm tăng động năng, công âm làm giảm động năng. Tổng công của các lực bằng độ biến thiên động năng: $A_tổng=ΔW_đ$. Công suất cho biết tốc độ thực hiện công; với lực cùng hướng vận tốc, $P=Fv$.</p></div>
            <div class="p-4 rounded-xl bg-amber-50/70 dark:bg-amber-950/20 border border-amber-200 dark:border-amber-900"><h4 class="font-bold text-sm text-amber-900 dark:text-amber-300 mb-2">Cơ năng và hiệu suất</h4><p class="text-sm leading-relaxed">Gần mặt đất, chọn mốc thế năng rồi dùng $W_t=mgh$; với lò xo, $W_t=kx²/2$. Khi chỉ có lực thế sinh công, tổng động năng và thế năng không đổi. Nếu có ma sát, cơ năng giảm nhưng năng lượng toàn phần vẫn được bảo toàn khi tính cả nhiệt năng.</p><p class="mt-2 text-sm">Hiệu suất $H=A_{ích}/A_{toàn} = P_{ích}/P_{toàn}$, luôn không vượt quá 1.</p></div>
          </div>
          <p class="text-sm text-rose-800 dark:text-rose-300"><strong>Dễ nhầm:</strong> công là đại lượng vô hướng có thể âm; chọn mốc thế năng tùy ý nhưng phải nhất quán trong cả bài.</p>
        </section>`,
      'vl10-c4': `
        <section class="space-y-4 pt-5 border-t border-slate-200 dark:border-slate-700">
          <h3 class="font-serif font-bold text-lg text-blue-950 dark:text-white">Lý thuyết mở rộng: Xung lượng, va chạm và hệ kín</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl bg-teal-50/70 dark:bg-teal-950/25 border border-teal-200 dark:border-teal-900"><h4 class="font-bold text-sm text-teal-900 dark:text-teal-300 mb-2">Động lượng là vectơ</h4><p class="text-sm leading-relaxed">Động lượng $p=mv$ cùng hướng với vận tốc. Xung lượng của lực trong khoảng thời gian ngắn bằng độ biến thiên động lượng: $FΔt=Δp$ khi lực không đổi. Vì là phương trình vectơ, hãy chọn chiều dương và giữ dấu vận tốc khi giải va chạm một chiều.</p></div>
            <div class="p-4 rounded-xl bg-amber-50/70 dark:bg-amber-950/20 border border-amber-200 dark:border-amber-900"><h4 class="font-bold text-sm text-amber-900 dark:text-amber-300 mb-2">Bảo toàn trong va chạm</h4><p class="text-sm leading-relaxed">Tổng động lượng của hệ được bảo toàn khi xung lượng ngoại lực không đáng kể trong thời gian tương tác. Va chạm mềm: hai vật dính nhau, động lượng bảo toàn nhưng động năng thường giảm. Va chạm đàn hồi lí tưởng: bảo toàn cả động lượng lẫn động năng.</p></div>
          </div>
          <p class="text-sm text-slate-700 dark:text-slate-300"><strong>Cách làm:</strong> xác định hệ → kiểm tra ngoại lực → viết phương trình vectơ → chiếu lên trục → kiểm tra kết quả có phù hợp giới hạn vật lí hay không.</p>
        </section>`,
      'vl10-c5': `
        <section class="space-y-4 pt-5 border-t border-slate-200 dark:border-slate-700">
          <h3 class="font-serif font-bold text-lg text-blue-950 dark:text-white">Lý thuyết mở rộng: Chuyển động tròn và tính đàn hồi</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl bg-teal-50/70 dark:bg-teal-950/25 border border-teal-200 dark:border-teal-900"><h4 class="font-bold text-sm text-teal-900 dark:text-teal-300 mb-2">Đại lượng góc</h4><p class="text-sm leading-relaxed">Một vòng ứng với $2π$ rad. Tốc độ góc $ω=Δφ/Δt$ liên hệ với tốc độ dài qua $v=ωr$; chu kì $T=2π/ω$ và tần số $f=1/T$. Trong chuyển động tròn đều, độ lớn tốc độ không đổi nhưng hướng vận tốc đổi liên tục, tạo gia tốc hướng tâm $a_ht=v²/r$.</p></div>
            <div class="p-4 rounded-xl bg-amber-50/70 dark:bg-amber-950/20 border border-amber-200 dark:border-amber-900"><h4 class="font-bold text-sm text-amber-900 dark:text-amber-300 mb-2">Lực hướng tâm và lực đàn hồi</h4><p class="text-sm leading-relaxed">Hợp lực hướng tâm là thành phần hợp lực hướng vào tâm quỹ đạo, không phải một loại lực riêng. Định luật Hooke $F_đh=k|Δl|$ chỉ đúng trong giới hạn đàn hồi; khi bỏ lực, vật có xu hướng trở về kích thước ban đầu. Độ cứng $k$ càng lớn thì lò xo càng khó biến dạng.</p></div>
          </div>
          <p class="text-sm text-rose-800 dark:text-rose-300"><strong>Dễ nhầm:</strong> lực hướng tâm luôn vuông góc vận tốc tức thời trong chuyển động tròn đều; lực đàn hồi không phải lúc nào cũng bằng trọng lực, chỉ bằng trọng lực ở cân bằng tĩnh thích hợp.</p>
        </section>`,
      'vl11-c1': `
        <section class="space-y-4 pt-5 border-t border-slate-200 dark:border-slate-700">
          <h3 class="font-serif font-bold text-lg text-blue-950 dark:text-white">Lý thuyết mở rộng: Dao động điều hòa và năng lượng</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl bg-teal-50/70 dark:bg-teal-950/25 border border-teal-200 dark:border-teal-900"><h4 class="font-bold text-sm text-teal-900 dark:text-teal-300 mb-2">Pha và trạng thái dao động</h4><p class="text-sm leading-relaxed">Dao động điều hòa có dạng $x=A cos(ωt+φ)$. Biên độ $A$ không âm, pha xác định trạng thái tại thời điểm đang xét; vận tốc sớm pha hơn li độ $π/2$, gia tốc ngược pha với li độ. Từ $a=-ω²x$, gia tốc hướng về vị trí cân bằng.</p></div>
            <div class="p-4 rounded-xl bg-amber-50/70 dark:bg-amber-950/20 border border-amber-200 dark:border-amber-900"><h4 class="font-bold text-sm text-amber-900 dark:text-amber-300 mb-2">Con lắc và cộng hưởng</h4><p class="text-sm leading-relaxed">Con lắc lò xo lí tưởng có $ω=√(k/m)$; con lắc đơn góc nhỏ có $ω=√(g/l)$. Cơ năng trao đổi giữa động năng và thế năng, cực đại ở vị trí biên về thế năng và ở vị trí cân bằng về động năng. Cộng hưởng tăng mạnh khi tần số lực cưỡng bức gần tần số riêng; ma sát làm giảm biên độ.</p></div>
          </div>
          <p class="text-sm text-rose-800 dark:text-rose-300"><strong>Dễ nhầm:</strong> vận tốc bằng 0 ở hai biên, nhưng gia tốc ở đó có độ lớn cực đại; công thức con lắc đơn cần điều kiện dao động góc nhỏ.</p>
        </section>`,
      'vl11-c2': `
        <section class="space-y-4 pt-5 border-t border-slate-200 dark:border-slate-700">
          <h3 class="font-serif font-bold text-lg text-blue-950 dark:text-white">Lý thuyết mở rộng: Truyền sóng, giao thoa và sóng dừng</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl bg-teal-50/70 dark:bg-teal-950/25 border border-teal-200 dark:border-teal-900"><h4 class="font-bold text-sm text-teal-900 dark:text-teal-300 mb-2">Đặc trưng sóng</h4><p class="text-sm leading-relaxed">Sóng truyền trạng thái dao động và năng lượng, không chuyển vật chất đi xa theo phương truyền. Vận tốc truyền phụ thuộc môi trường; tần số do nguồn quyết định. Hệ thức cơ bản là $v=fλ$. Hai điểm cách nhau $d$ có độ lệch pha $Δφ=2πd/λ$ khi xét cùng phương truyền.</p></div>
            <div class="p-4 rounded-xl bg-amber-50/70 dark:bg-amber-950/20 border border-amber-200 dark:border-amber-900"><h4 class="font-bold text-sm text-amber-900 dark:text-amber-300 mb-2">Giao thoa và sóng dừng</h4><p class="text-sm leading-relaxed">Giao thoa ổn định cần hai nguồn kết hợp cùng tần số và có độ lệch pha không đổi. Với hai nguồn cùng pha, cực đại khi hiệu đường đi $Δd=kλ$, cực tiểu khi $Δd=(k+1/2)λ$. Sóng dừng có nút đứng yên, bụng dao động cực đại; khoảng nút–nút liên tiếp bằng $λ/2$.</p></div>
          </div>
          <p class="text-sm text-slate-700 dark:text-slate-300"><strong>Sóng điện từ:</strong> là sóng ngang, truyền được trong chân không với tốc độ $c≈3·10⁸$ m/s. Trong thí nghiệm Young, khoảng vân $i=λD/a$ tăng theo $λ,D$ và giảm khi khoảng cách hai khe $a$ tăng.</p>
        </section>`,
      'vl11-c3': `
        <section class="space-y-4 pt-5 border-t border-slate-200 dark:border-slate-700">
          <h3 class="font-serif font-bold text-lg text-blue-950 dark:text-white">Lý thuyết mở rộng: Điện trường và tụ điện</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl bg-teal-50/70 dark:bg-teal-950/25 border border-teal-200 dark:border-teal-900"><h4 class="font-bold text-sm text-teal-900 dark:text-teal-300 mb-2">Điện tích tạo điện trường</h4><p class="text-sm leading-relaxed">Điện trường mô tả khả năng tác dụng lực lên điện tích thử dương. Cường độ điện trường $E=F/q$ là vectơ; điện trường tổng hợp bằng tổng vectơ các điện trường thành phần. Điện trường đều có các đường sức song song, cùng chiều và cách đều; giữa hai bản phẳng, gần đúng $E=U/d$ khi bỏ qua hiệu ứng mép.</p></div>
            <div class="p-4 rounded-xl bg-amber-50/70 dark:bg-amber-950/20 border border-amber-200 dark:border-amber-900"><h4 class="font-bold text-sm text-amber-900 dark:text-amber-300 mb-2">Điện thế và tụ điện</h4><p class="text-sm leading-relaxed">Công của lực điện trong điện trường tĩnh không phụ thuộc đường đi; hiệu điện thế liên hệ với công trên một đơn vị điện tích. Tụ điện lưu trữ điện tích và năng lượng điện trường: $Q=CU$, $W=CU²/2$. Ghép song song: điện dung cộng trực tiếp; ghép nối tiếp: nghịch đảo điện dung tương đương bằng tổng các nghịch đảo.</p></div>
          </div>
          <p class="text-sm text-rose-800 dark:text-rose-300"><strong>Dễ nhầm:</strong> chiều điện trường là chiều lực tác dụng lên điện tích dương; lực lên electron ngược chiều điện trường.</p>
        </section>`,
      'vl11-c4': `
        <section class="space-y-4 pt-5 border-t border-slate-200 dark:border-slate-700">
          <h3 class="font-serif font-bold text-lg text-blue-950 dark:text-white">Lý thuyết mở rộng: Dòng điện không đổi và mạch điện</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl bg-teal-50/70 dark:bg-teal-950/25 border border-teal-200 dark:border-teal-900"><h4 class="font-bold text-sm text-teal-900 dark:text-teal-300 mb-2">Dòng điện và định luật Ohm</h4><p class="text-sm leading-relaxed">Cường độ dòng điện $I=Δq/Δt$ đo điện lượng qua tiết diện trong một đơn vị thời gian. Với dây dẫn ohmic ở nhiệt độ không đổi, $U=IR$. Mắc nối tiếp: dòng điện như nhau, điện trở cộng; mắc song song: hiệu điện thế như nhau, nghịch đảo điện trở tương đương cộng.</p></div>
            <div class="p-4 rounded-xl bg-amber-50/70 dark:bg-amber-950/20 border border-amber-200 dark:border-amber-900"><h4 class="font-bold text-sm text-amber-900 dark:text-amber-300 mb-2">Nguồn điện và năng lượng</h4><p class="text-sm leading-relaxed">Suất điện động $ℰ$ đặc trưng công của nguồn trên một đơn vị điện tích. Với nguồn có điện trở trong $r$, dòng mạch kín $I=ℰ/(R+r)$ và điện áp hai cực $U=ℰ-Ir$. Công suất tỏa nhiệt trên điện trở $P=I²R=UI$; công suất hao phí trong nguồn là $I²r$.</p></div>
          </div>
          <p class="text-sm text-rose-800 dark:text-rose-300"><strong>An toàn:</strong> đo dòng bằng ampe kế mắc nối tiếp, đo hiệu điện thế bằng vôn kế mắc song song; không nối tắt hai cực nguồn.</p>
        </section>`,
      'vl12-c1': `
        <section class="space-y-4 pt-5 border-t border-slate-200 dark:border-slate-700">
          <h3 class="font-serif font-bold text-lg text-blue-950 dark:text-white">Lý thuyết mở rộng: Nội năng và cân bằng nhiệt</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl bg-teal-50/70 dark:bg-teal-950/25 border border-teal-200 dark:border-teal-900"><h4 class="font-bold text-sm text-teal-900 dark:text-teal-300 mb-2">Nội năng thay đổi thế nào?</h4><p class="text-sm leading-relaxed">Nội năng gồm động năng chuyển động nhiệt và thế năng tương tác giữa các phân tử. Truyền nhiệt hoặc thực hiện công đều làm thay đổi nội năng. Với quy ước $A$ là công hệ nhận và $Q$ là nhiệt hệ nhận, $ΔU=A+Q$. Trong quá trình đẳng nhiệt của khí lí tưởng, nội năng không đổi vì nội năng chỉ phụ thuộc nhiệt độ.</p></div>
            <div class="p-4 rounded-xl bg-amber-50/70 dark:bg-amber-950/20 border border-amber-200 dark:border-amber-900"><h4 class="font-bold text-sm text-amber-900 dark:text-amber-300 mb-2">Nhiệt lượng và chuyển thể</h4><p class="text-sm leading-relaxed">Khi không đổi trạng thái, $Q=mcΔT$. Trong lúc nóng chảy hoặc hóa hơi ở áp suất xác định, nhiệt độ có thể giữ nguyên; năng lượng cung cấp dùng để biến đổi cấu trúc liên kết. Bài cân bằng nhiệt cần chia từng giai đoạn và chỉ viết tổng nhiệt lượng bằng 0 cho hệ cô lập.</p></div>
          </div>
          <p class="text-sm text-rose-800 dark:text-rose-300"><strong>Dễ nhầm:</strong> độ biến thiên nhiệt độ tính bằng °C có cùng trị số với K, nhưng nhiệt độ tuyệt đối trong phương trình khí phải dùng kelvin.</p>
        </section>`,
      'vl12-c2': `
        <section class="space-y-4 pt-5 border-t border-slate-200 dark:border-slate-700">
          <h3 class="font-serif font-bold text-lg text-blue-950 dark:text-white">Lý thuyết mở rộng: Các quá trình biến đổi trạng thái khí</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl bg-teal-50/70 dark:bg-teal-950/25 border border-teal-200 dark:border-teal-900"><h4 class="font-bold text-sm text-teal-900 dark:text-teal-300 mb-2">Ba quá trình cơ bản</h4><p class="text-sm leading-relaxed">Với lượng khí xác định: đẳng nhiệt $pV=const$; đẳng áp $V/T=const$; đẳng tích $p/T=const$. Phương trình trạng thái chung là $pV/T=const$ hay $pV=nRT$. Luôn đổi Celsius sang kelvin bằng $T=t+273,15$ trước khi lập tỉ số.</p></div>
            <div class="p-4 rounded-xl bg-amber-50/70 dark:bg-amber-950/20 border border-amber-200 dark:border-amber-900"><h4 class="font-bold text-sm text-amber-900 dark:text-amber-300 mb-2">Giải thích vi mô</h4><p class="text-sm leading-relaxed">Áp suất sinh ra do phân tử va chạm lên thành bình. Nhiệt độ tuyệt đối tỉ lệ với động năng tịnh tiến trung bình của phân tử: $Ē_đ=3kT/2$. Khi giữ $V$ không đổi và tăng $T$, phân tử chuyển động nhanh hơn nên áp suất tăng; khi giữ $T$ không đổi và giảm $V$, mật độ va chạm tăng nên áp suất tăng.</p></div>
          </div>
          <p class="text-sm text-rose-800 dark:text-rose-300"><strong>Đọc đồ thị:</strong> xác định đại lượng không đổi trước, sau đó chọn hệ thức đúng; trên đồ thị $p-V$, đường đẳng nhiệt không phải đường thẳng.</p>
        </section>`,
      'vl12-c3': `
        <section class="space-y-4 pt-5 border-t border-slate-200 dark:border-slate-700">
          <h3 class="font-serif font-bold text-lg text-blue-950 dark:text-white">Lý thuyết mở rộng: Từ trường và cảm ứng điện từ</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl bg-teal-50/70 dark:bg-teal-950/25 border border-teal-200 dark:border-teal-900"><h4 class="font-bold text-sm text-teal-900 dark:text-teal-300 mb-2">Từ thông và chiều dòng cảm ứng</h4><p class="text-sm leading-relaxed">Từ thông qua diện tích phẳng $Φ=BS cosα$ với $α$ là góc giữa vectơ cảm ứng từ và pháp tuyến mặt. Suất điện động cảm ứng xuất hiện khi từ thông biến thiên; dấu âm trong định luật Faraday thể hiện định luật Lenz: dòng cảm ứng chống lại sự biến thiên gây ra nó, không nhất thiết luôn chống từ trường ban đầu.</p></div>
            <div class="p-4 rounded-xl bg-amber-50/70 dark:bg-amber-950/20 border border-amber-200 dark:border-amber-900"><h4 class="font-bold text-sm text-amber-900 dark:text-amber-300 mb-2">Máy phát và máy biến áp</h4><p class="text-sm leading-relaxed">Thanh dẫn dài $l$ chuyển động vuông góc với từ trường có suất điện động $|e|=Blv$. Máy phát tạo dòng điện xoay chiều nhờ từ thông qua cuộn dây biến thiên. Máy biến áp lí tưởng dùng dòng xoay chiều, có $U₁/U₂=N₁/N₂$ và gần đúng bảo toàn công suất $U₁I₁≈U₂I₂$.</p></div>
          </div>
          <p class="text-sm text-rose-800 dark:text-rose-300"><strong>Dễ nhầm:</strong> xác định chiều Lenz bằng cách hỏi “từ thông đang tăng hay giảm?” rồi chọn từ trường cảm ứng chống lại chính sự biến thiên đó.</p>
        </section>`,
      'vl12-c4': `
        <section class="space-y-4 pt-5 border-t border-slate-200 dark:border-slate-700">
          <h3 class="font-serif font-bold text-lg text-blue-950 dark:text-white">Lý thuyết mở rộng: Cấu tạo hạt nhân và phóng xạ</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl bg-teal-50/70 dark:bg-teal-950/25 border border-teal-200 dark:border-teal-900"><h4 class="font-bold text-sm text-teal-900 dark:text-teal-300 mb-2">Hạt nhân và năng lượng liên kết</h4><p class="text-sm leading-relaxed">Kí hiệu hạt nhân $ᴬ_ZX$ có $Z$ proton và $N=A-Z$ neutron. Đồng vị có cùng $Z$ nhưng khác $N$. Độ hụt khối so sánh khối lượng các nucleon rời với khối lượng hạt nhân; năng lượng liên kết $W=Δmc²$. Độ bền thường so bằng năng lượng liên kết riêng $W/A$.</p></div>
            <div class="p-4 rounded-xl bg-amber-50/70 dark:bg-amber-950/20 border border-amber-200 dark:border-amber-900"><h4 class="font-bold text-sm text-amber-900 dark:text-amber-300 mb-2">Định luật phân rã</h4><p class="text-sm leading-relaxed">Số hạt chưa phân rã giảm theo hàm mũ: $N=N₀·2^{-t/T}$; độ phóng xạ $H=λN$, với $λ=ln2/T$. Sau mỗi chu kì bán rã, lượng chất mẹ còn một nửa. Trong phương trình phản ứng hạt nhân, tổng số khối và tổng điện tích được bảo toàn.</p></div>
          </div>
          <p class="text-sm text-slate-700 dark:text-slate-300"><strong>Nhận biết:</strong> tia α là hạt nhân heli, β là electron hoặc positron, γ là photon năng lượng cao. Phân hạch tách hạt nhân nặng; nhiệt hạch kết hợp hạt nhân nhẹ.</p>
        </section>`,
      'adv-c14': `
        <section class="space-y-4 pt-5 border-t border-slate-200 dark:border-slate-700">
          <h3 class="font-serif font-bold text-lg text-blue-950 dark:text-white">Lý thuyết mở rộng: Động lực học quay của vật rắn</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl bg-teal-50/70 dark:bg-teal-950/25 border border-teal-200 dark:border-teal-900"><h4 class="font-bold text-sm text-teal-900 dark:text-teal-300 mb-2">Phương trình quay</h4><p class="text-sm leading-relaxed">Mômen lực đối với trục bằng lực nhân cánh tay đòn vuông góc. Với vật rắn quanh trục cố định, $ΣM=Iα$, trong đó mômen quán tính $I$ đo mức chống lại biến đổi chuyển động quay. Động năng quay $W=Iω²/2$; công của mômen lực làm thay đổi động năng quay.</p></div>
            <div class="p-4 rounded-xl bg-amber-50/70 dark:bg-amber-950/20 border border-amber-200 dark:border-amber-900"><h4 class="font-bold text-sm text-amber-900 dark:text-amber-300 mb-2">Lăn không trượt</h4><p class="text-sm leading-relaxed">Điều kiện lăn không trượt là $v_cm=ωR$ và $a_cm=αR$. Động năng gồm tịnh tiến và quay: $W=mv_cm²/2+Iω²/2$. Nếu tổng mômen ngoại lực đối với trục bằng 0 thì mômen động lượng được bảo toàn.</p></div>
          </div>
          <p class="text-sm text-rose-800 dark:text-rose-300"><strong>Chiến lược:</strong> viết phương trình tịnh tiến cho khối tâm và phương trình quay quanh khối tâm, nối chúng bằng điều kiện lăn; tránh chỉ dùng một phương trình.</p>
        </section>`,
      'adv-c15': `
        <section class="space-y-4 pt-5 border-t border-slate-200 dark:border-slate-700">
          <h3 class="font-serif font-bold text-lg text-blue-950 dark:text-white">Lý thuyết mở rộng: Chu trình nhiệt và giới hạn hiệu suất</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl bg-teal-50/70 dark:bg-teal-950/25 border border-teal-200 dark:border-teal-900"><h4 class="font-bold text-sm text-teal-900 dark:text-teal-300 mb-2">Quá trình đoạn nhiệt</h4><p class="text-sm leading-relaxed">Đoạn nhiệt là quá trình không trao đổi nhiệt với môi trường ($Q=0$), không đồng nghĩa nhiệt độ không đổi. Với khí lí tưởng trong quá trình đoạn nhiệt thuận nghịch, $pV^γ=const$ và $TV^{γ-1}=const$, với $γ=C_p/C_v$. Khí giãn nở sinh công thường giảm nội năng và nhiệt độ.</p></div>
            <div class="p-4 rounded-xl bg-amber-50/70 dark:bg-amber-950/20 border border-amber-200 dark:border-amber-900"><h4 class="font-bold text-sm text-amber-900 dark:text-amber-300 mb-2">Carnot và entropy</h4><p class="text-sm leading-relaxed">Hiệu suất động cơ nhiệt $H=A/Q₁=1-Q₂/Q₁$. Động cơ Carnot thuận nghịch giữa hai nguồn có giới hạn $H_C=1-T₂/T₁$, nhiệt độ phải tính bằng kelvin; động cơ thực luôn kém hơn. Entropy là hàm trạng thái; với quá trình thuận nghịch $ΔS=∫δQ_rev/T$.</p></div>
          </div>
          <p class="text-sm text-rose-800 dark:text-rose-300"><strong>Dễ nhầm:</strong> phân biệt nhiệt lượng nhận, nhiệt lượng thải và công theo quy ước dấu đã chọn; không dùng nhiệt độ Celsius trong hiệu suất Carnot.</p>
        </section>`,
      'adv-c16': `
        <section class="space-y-4 pt-5 border-t border-slate-200 dark:border-slate-700">
          <h3 class="font-serif font-bold text-lg text-blue-950 dark:text-white">Lý thuyết mở rộng: Tạo ảnh và lượng tử ánh sáng</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl bg-teal-50/70 dark:bg-teal-950/25 border border-teal-200 dark:border-teal-900"><h4 class="font-bold text-sm text-teal-900 dark:text-teal-300 mb-2">Thấu kính mỏng</h4><p class="text-sm leading-relaxed">Với quy ước dấu nhất quán, hệ thức thấu kính là $1/f=1/d+1/d′$ và độ phóng đại có dấu $k=-d′/d$. Thấu kính hội tụ có tiêu cự dương theo quy ước thường dùng, phân kì có tiêu cự âm. Dựng ảnh bằng hai tia đặc biệt; ảnh thật hứng được trên màn, ảnh ảo thì không.</p></div>
            <div class="p-4 rounded-xl bg-amber-50/70 dark:bg-amber-950/20 border border-amber-200 dark:border-amber-900"><h4 class="font-bold text-sm text-amber-900 dark:text-amber-300 mb-2">Photon và mẫu Bohr</h4><p class="text-sm leading-relaxed">Photon có năng lượng $ε=hf=hc/λ$. Quang điện xảy ra khi photon đủ năng lượng thắng công thoát: $hf=A+W_đ,max$; tăng cường độ sáng làm tăng số photon, không làm tăng năng lượng mỗi photon. Trong mẫu Bohr, nguyên tử phát hoặc hấp thụ photon khi chuyển mức, với $hf=|E_i-E_f|$.</p></div>
          </div>
          <p class="text-sm text-rose-800 dark:text-rose-300"><strong>Dễ nhầm:</strong> phân biệt giới hạn quang điện của vật liệu với bước sóng ánh sáng chiếu tới; trước khi thế số thấu kính cần xác định dấu và đơn vị các khoảng cách.</p>
        </section>`,
      'adv-c17': `
        <section class="space-y-4 pt-5 border-t border-slate-200 dark:border-slate-700">
          <h3 class="font-serif font-bold text-lg text-blue-950 dark:text-white">Lý thuyết mở rộng: Phasor và công suất mạch xoay chiều</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl bg-teal-50/70 dark:bg-teal-950/25 border border-teal-200 dark:border-teal-900"><h4 class="font-bold text-sm text-teal-900 dark:text-teal-300 mb-2">Tổng trở và độ lệch pha</h4><p class="text-sm leading-relaxed">Trong RLC nối tiếp, $Z_L=ωL$, $Z_C=1/(ωC)$ và $Z=√(R²+(Z_L-Z_C)²)$. Dòng điện cùng pha với điện áp trên R; điện áp trên L sớm pha dòng $π/2$, trên C trễ pha $π/2$. Giản đồ vectơ giúp cộng các điện áp theo phương ngang và đứng.</p></div>
            <div class="p-4 rounded-xl bg-amber-50/70 dark:bg-amber-950/20 border border-amber-200 dark:border-amber-900"><h4 class="font-bold text-sm text-amber-900 dark:text-amber-300 mb-2">Cộng hưởng và năng lượng</h4><p class="text-sm leading-relaxed">Cộng hưởng xảy ra khi $Z_L=Z_C$, khi đó $Z=R$, dòng điện đạt cực đại với điện áp nguồn không đổi và hệ số công suất bằng 1. Công suất trung bình $P=UI cosφ=I²R$. Mạch LC lí tưởng trao đổi tuần hoàn năng lượng giữa điện trường của tụ và từ trường của cuộn cảm.</p></div>
          </div>
          <p class="text-sm text-rose-800 dark:text-rose-300"><strong>Dễ nhầm:</strong> các giá trị $U,I$ trong công thức công suất là giá trị hiệu dụng; không cộng đại số $U_L$ và $U_C$ như cùng pha.</p>
        </section>`,
      'adv-c18': `
        <section class="space-y-4 pt-5 border-t border-slate-200 dark:border-slate-700">
          <h3 class="font-serif font-bold text-lg text-blue-950 dark:text-white">Lý thuyết mở rộng: Những hệ quả của thuyết tương đối hẹp</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl bg-teal-50/70 dark:bg-teal-950/25 border border-teal-200 dark:border-teal-900"><h4 class="font-bold text-sm text-teal-900 dark:text-teal-300 mb-2">Không gian và thời gian</h4><p class="text-sm leading-relaxed">Hai tiên đề: các định luật vật lí như nhau trong mọi hệ quy chiếu quán tính; tốc độ ánh sáng trong chân không như nhau với mọi người quan sát quán tính. Hệ quả là giãn thời gian $Δt=γΔt₀$ và co chiều dài theo phương chuyển động $L=L₀/γ$, với $γ=1/√(1-v²/c²)$.</p></div>
            <div class="p-4 rounded-xl bg-amber-50/70 dark:bg-amber-950/20 border border-amber-200 dark:border-amber-900"><h4 class="font-bold text-sm text-amber-900 dark:text-amber-300 mb-2">Năng lượng tương đối tính</h4><p class="text-sm leading-relaxed">Năng lượng nghỉ $E₀=m₀c²$; năng lượng toàn phần $E=γm₀c²$; động năng $W_đ=(γ-1)m₀c²$. Khi $v$ nhỏ hơn nhiều so với $c$, $γ≈1+v²/(2c²)$ nên công thức động năng gần trở về $m₀v²/2$ của cơ học cổ điển.</p></div>
          </div>
          <p class="text-sm text-rose-800 dark:text-rose-300"><strong>Diễn giải:</strong> $Δt₀$ là thời gian riêng đo trong hệ mà hai sự kiện xảy ra tại cùng một vị trí; $L₀$ là chiều dài riêng đo trong hệ vật đứng yên.</p>
        </section>`
    };

    // -------------------------------------------------------------------------
    // 2. NGÂN HÀNG CÂU HỎI & CÁC BỘ LUYỆN TẬP
    // -------------------------------------------------------------------------
    const formulaConceptNotes = {
      'vl10-c1': [
        { concept: 'Vận tốc và tốc độ trung bình', formula: '$v_tb=Δx/Δt$; $tốc độ_tb=s/Δt$', meaning: 'Δx là độ dịch chuyển có hướng, s là tổng quãng đường. Vận tốc trung bình có thể âm theo trục chọn; tốc độ trung bình luôn không âm.' },
        { concept: 'Chuyển động thẳng biến đổi đều', formula: '$v=v₀+at$; $Δx=v₀t+at²/2$; $v²-v₀²=2aΔx$', meaning: 'v₀, v là vận tốc đầu và cuối; a không đổi; t là thời gian. Chọn chiều dương trước và giữ dấu đại số của v, a, Δx nhất quán.' },
        { concept: 'Rơi tự do', formula: '$v=v₀+gt$; $h=v₀t+gt²/2$', meaning: 'Nếu chọn chiều dương hướng xuống thì gia tốc rơi là +g; nếu chọn chiều lên thì gia tốc là −g. Dùng mô hình này khi có thể bỏ qua lực cản không khí.' },
        { concept: 'Ném xiên', formula: '$vₓ=v₀cosα$; $vᵧ=v₀sinα−gt$; $x=v₀cosα·t$; $y=v₀sinα·t−gt²/2$; $L=v₀²sin(2α)/g$; $H_max=v₀²sin²α/(2g)$', meaning: 'Tách vận tốc ban đầu theo hai trục; phương ngang không gia tốc, phương đứng có gia tốc −g nếu chiều dương hướng lên. L là tầm xa, H_max là độ cao cực đại; hai công thức sau chỉ áp dụng khi điểm ném và điểm rơi cùng độ cao, bỏ qua lực cản.' }
      ],
      'vl10-c2': [
        { concept: 'Định luật II Newton', formula: '$ΣF⃗=ma⃗$', meaning: 'Hợp lực ΣF⃗ tác dụng lên vật bằng khối lượng m nhân gia tốc a⃗. Đây là phương trình vectơ, dùng trong hệ quy chiếu quán tính; các lực phải là lực thật tác dụng lên đúng vật đang xét.' },
        { concept: 'Trọng lực và phản lực', formula: '$P=mg$; mặt phẳng nghiêng: $P_song song=mg sinα$, $P_vuông góc=mg cosα$', meaning: 'P hướng về tâm Trái Đất; g là gia tốc trọng trường. Phản lực N vuông góc mặt tiếp xúc, không mặc định bằng mg mà phải suy ra từ phương trình lực theo phương vuông góc.' },
        { concept: 'Ma sát và lực đàn hồi', formula: '$F_ms trượt=μN$; $F_đh=k|Δl|$', meaning: 'μ là hệ số ma sát trượt, N là phản lực; ma sát chống xu hướng trượt tương đối. k là độ cứng lò xo, Δl là độ biến dạng; định luật Hooke chỉ đúng trong giới hạn đàn hồi.' },
        { concept: 'Lực đẩy Archimedes', formula: '$F_A=ρ_lỏng gV_chìm$', meaning: 'ρ_lỏng là khối lượng riêng chất lỏng, V_chìm là thể tích phần vật ngập. Lực đẩy hướng lên và có độ lớn bằng trọng lượng chất lỏng bị vật chiếm chỗ.' }
      ],
      'vl10-c3': [
        { concept: 'Công của lực không đổi', formula: '$A=Fs cosα$', meaning: 'F là độ lớn lực, s là độ dịch chuyển, α là góc giữa lực và độ dịch chuyển. Công dương khi lực hỗ trợ chuyển động, âm khi cản trở, bằng 0 khi vuông góc.' },
        { concept: 'Động năng và định lí động năng', formula: '$W_đ=mv²/2$; $A_tổng=ΔW_đ$', meaning: 'Động năng phụ thuộc khối lượng và tốc độ, không phụ thuộc chiều chuyển động. Tổng công của mọi lực bằng độ biến thiên động năng; hệ thức vẫn dùng được khi có ma sát.' },
        { concept: 'Thế năng và cơ năng', formula: '$W_t=mgh$; $W_đh=kx²/2$; $W=W_đ+W_t$', meaning: 'h được đo từ mốc thế năng đã chọn; x là độ biến dạng lò xo. Cơ năng bảo toàn khi chỉ có lực thế sinh công; nếu ma sát sinh công thì cần tính cả công của lực không bảo toàn.' },
        { concept: 'Công suất và hiệu suất', formula: '$P=A/t$; $H=A_ích/A_toàn$', meaning: 'P cho biết tốc độ thực hiện công; với lực cùng hướng vận tốc, P=Fv. Hiệu suất là tỉ số năng lượng hoặc công có ích trên phần cung cấp, thường biểu diễn theo phần trăm và không vượt 100%.' }
      ],
      'vl10-c4': [
        { concept: 'Động lượng', formula: '$p⃗=mv⃗$', meaning: 'Động lượng là vectơ cùng hướng với vận tốc; đơn vị kg·m/s. Hai vật cùng tốc độ nhưng khác khối lượng có động lượng khác nhau.' },
        { concept: 'Xung lượng của lực', formula: '$F⃗Δt=Δp⃗$', meaning: 'Với lực không đổi, xung lượng bằng lực nhân khoảng thời gian tác dụng và bằng độ biến thiên động lượng. Trong va chạm ngắn, xung lượng ngoại lực có thể nhỏ so với xung lượng nội lực.' },
        { concept: 'Bảo toàn động lượng', formula: '$Σp⃗_trước=Σp⃗_sau$', meaning: 'Áp dụng cho hệ cô lập hoặc khi tổng xung lượng ngoại lực trong khoảng xét bằng không/không đáng kể. Viết theo vectơ rồi chiếu lên trục; trong một chiều phải giữ dấu vận tốc.' },
        { concept: 'Va chạm mềm và đàn hồi', formula: '$m₁v⃗₁+m₂v⃗₂=(m₁+m₂)v⃗$', meaning: 'Công thức sau va chạm dùng khi hai vật dính nhau. Động lượng được bảo toàn nếu hệ kín; động năng chỉ bảo toàn trong va chạm đàn hồi lí tưởng, không áp dụng cho va chạm mềm.' }
      ],
      'vl10-c5': [
        { concept: 'Tốc độ góc, chu kì, tần số', formula: '$ω=Δφ/Δt=2π/T=2πf$; $v=ωr$', meaning: 'Δφ đo bằng radian; T là thời gian một vòng, f là số vòng mỗi giây. Quan hệ v=ωr liên hệ tốc độ dài với tốc độ góc tại bán kính r.' },
        { concept: 'Gia tốc và lực hướng tâm', formula: '$a_ht=v²/r=ω²r$; $F_ht=mv²/r$', meaning: 'Gia tốc hướng vào tâm quỹ đạo, làm đổi hướng vận tốc. F_ht là hợp lực theo phương bán kính, có thể do lực căng, ma sát, trọng lực hoặc tổng hợp nhiều lực tạo nên.' },
        { concept: 'Định luật Hooke', formula: '$F_đh=k|Δl|$', meaning: 'k là độ cứng lò xo (N/m), Δl là độ biến dạng (m). Lực đàn hồi có chiều chống lại biến dạng; công thức độ lớn chỉ đúng trong giới hạn đàn hồi.' },
        { concept: 'Cân bằng lò xo treo', formula: '$kΔl₀=mg$', meaning: 'Ở cân bằng tĩnh, lực đàn hồi cân bằng trọng lực. Δl₀ là độ giãn khi cân bằng, không phải li độ dao động; chỉ dùng khi vật đứng yên hoặc xét vị trí cân bằng.' }
      ],
      'vl11-c1': [
        { concept: 'Phương trình dao động điều hòa', formula: '$x=A cos(ωt+φ)$; $v=−ωA sin(ωt+φ)$; $a=−ω²x$', meaning: 'A là biên độ, ω là tần số góc, φ là pha ban đầu. x, v, a phụ thuộc thời gian; dấu âm trong gia tốc cho biết gia tốc luôn hướng về vị trí cân bằng.' },
        { concept: 'Hệ thức độc lập thời gian', formula: '$A²=x²+v²/ω²$', meaning: 'Liên hệ biên độ A với li độ x và vận tốc v tại cùng một thời điểm, không cần biết pha. Đổi đơn vị x, v nhất quán và dùng ω theo rad/s.' },
        { concept: 'Chu kì con lắc', formula: '$T_lò xo=2π√(m/k)$; $T_đơn=2π√(l/g)$', meaning: 'm là khối lượng, k là độ cứng; l là chiều dài con lắc đơn. Công thức con lắc lò xo giả thiết lò xo lí tưởng; con lắc đơn cần góc dao động nhỏ.' },
        { concept: 'Cơ năng dao động', formula: '$W=kA²/2=mω²A²/2$', meaning: 'Cơ năng không đổi trong dao động điều hòa lí tưởng. Ở biên năng lượng là thế năng đàn hồi; qua vị trí cân bằng năng lượng là động năng.' }
      ],
      'vl11-c2': [
        { concept: 'Sóng cơ', formula: '$v=fλ$; $T=1/f$', meaning: 'v là tốc độ truyền sóng trong môi trường, f do nguồn quyết định, λ là bước sóng và T là chu kì. Khi sóng sang môi trường khác, tốc độ và bước sóng có thể đổi nhưng tần số nguồn giữ nguyên.' },
        { concept: 'Độ lệch pha và giao thoa', formula: '$Δφ=2πΔd/λ$; cùng pha: $Δd=kλ$ (cực đại)', meaning: 'Δd là hiệu đường đi, k là số nguyên. Với hai nguồn cùng pha, cực tiểu ở $Δd=(k+1/2)λ$; điều kiện này đổi nếu hai nguồn ngược pha.' },
        { concept: 'Sóng dừng trên dây', formula: '$L=nλ/2$ (hai đầu cố định); khoảng nút liên tiếp $=λ/2$', meaning: 'n là số bó sóng nguyên trên dây dài L. Nút đứng yên, bụng dao động cực đại; nếu một đầu cố định, một đầu tự do thì điều kiện cộng hưởng khác.' },
        { concept: 'Giao thoa khe Young', formula: '$i=λD/a$; $x_s=ki$; $x_t=(k+1/2)i$', meaning: 'D là khoảng cách từ hai khe đến màn, a là khoảng cách hai khe, i là khoảng vân. x_s và x_t lần lượt là vị trí vân sáng và vân tối tính từ vân trung tâm; góc nhỏ và D lớn so với a.' }
      ],
      'vl11-c3': [
        { concept: 'Định luật Coulomb', formula: '$F=k|q₁q₂|/(ε_r r²)$', meaning: 'q₁, q₂ là điện tích điểm, r là khoảng cách, ε_r là hằng số điện môi tương đối. Lực nằm trên đường nối hai điện tích; cùng dấu đẩy nhau, trái dấu hút nhau.' },
        { concept: 'Cường độ điện trường', formula: '$E=F/q₀$; điện trường đều: $E=U/d$', meaning: 'q₀ là điện tích thử dương. E là vectơ, chiều theo lực điện lên q₀; hệ thức U/d dùng cho điện trường đều giữa hai bản phẳng, bỏ qua hiệu ứng mép.' },
        { concept: 'Điện tích và điện dung', formula: '$Q=CU$', meaning: 'Q là điện tích trên một bản tụ, C là điện dung, U là hiệu điện thế giữa hai bản. Điện dung phụ thuộc cấu tạo và môi trường điện môi, không phụ thuộc Q hay U riêng lẻ trong tụ lí tưởng.' },
        { concept: 'Năng lượng tụ điện', formula: '$W=CU²/2=QU/2=Q²/(2C)$', meaning: 'Ba dạng tương đương, chọn dạng phù hợp với các đại lượng đã biết. Năng lượng được tích trữ trong điện trường của tụ.' }
      ],
      'vl11-c4': [
        { concept: 'Cường độ dòng điện và định luật Ohm', formula: '$I=Δq/Δt$; $U=IR$', meaning: 'I là điện lượng qua tiết diện trong một đơn vị thời gian; U là hiệu điện thế, R là điện trở. Hệ thức Ohm cho dây dẫn ohmic khi nhiệt độ và điều kiện vật lí không đổi.' },
        { concept: 'Điện trở tương đương', formula: 'Nối tiếp: $R=ΣR_i$; song song: $1/R=Σ(1/R_i)$', meaning: 'Nối tiếp có cùng dòng điện qua các điện trở; song song có cùng hiệu điện thế. Các biểu thức giả thiết dây nối lí tưởng và điện trở không đổi.' },
        { concept: 'Nguồn điện có điện trở trong', formula: '$I=ℰ/(R+r)$; $U=ℰ−Ir$', meaning: 'ℰ là suất điện động, r là điện trở trong, R là điện trở mạch ngoài, U là điện áp hai cực nguồn khi phát điện. Khi hở mạch I=0 nên U=ℰ.' },
        { concept: 'Công suất và hiệu suất nguồn', formula: '$P=UI=I²R$; $H=U/ℰ=R/(R+r)$', meaning: 'Công thức công suất Joule áp dụng cho phần mạch tiêu thụ điện. Hiệu suất nguồn là phần công suất có ích trên mạch ngoài chia cho công suất toàn phần; mô hình này giả sử nguồn có ℰ, r không đổi.' }
      ],
      'vl12-c1': [
        { concept: 'Nội năng và nguyên lí I', formula: '$ΔU=A+Q$', meaning: 'ΔU là biến thiên nội năng; theo quy ước SGK dùng ở đây, A>0 khi hệ nhận công và Q>0 khi hệ nhận nhiệt. Đổi dấu khi hệ sinh công hoặc tỏa nhiệt; cần nêu rõ quy ước trước khi tính.' },
        { concept: 'Nhiệt lượng làm đổi nhiệt độ', formula: '$Q=mcΔT$', meaning: 'm là khối lượng, c là nhiệt dung riêng, ΔT là độ biến thiên nhiệt độ. Dùng khi không có chuyển thể và nhiệt dung riêng được xem không đổi trong khoảng nhiệt độ xét.' },
        { concept: 'Nhiệt nóng chảy và hóa hơi', formula: '$Q=λm$; $Q=Lm$', meaning: 'λ là nhiệt nóng chảy riêng, L là nhiệt hóa hơi riêng. Trong quá trình chuyển thể ở áp suất xác định, nhiệt độ thường không đổi; năng lượng làm thay đổi trạng thái cấu trúc.' },
        { concept: 'Cân bằng nhiệt', formula: '$ΣQ_i=0$', meaning: 'Áp dụng cho hệ cô lập về nhiệt: tổng nhiệt lượng các vật nhận và tỏa bằng không. Phải kiểm tra vật có chuyển thể không và chia bài thành từng giai đoạn trước khi lập phương trình.' }
      ],
      'vl12-c2': [
        { concept: 'Định luật Boyle', formula: '$pV=const$ (T không đổi)', meaning: 'Với một lượng khí xác định ở nhiệt độ không đổi, áp suất tỉ lệ nghịch với thể tích. Dùng áp suất tuyệt đối và cùng đơn vị thể tích trong hai trạng thái.' },
        { concept: 'Định luật Charles và Gay-Lussac', formula: '$V/T=const$ (p không đổi); $p/T=const$ (V không đổi)', meaning: 'T là nhiệt độ tuyệt đối tính bằng kelvin. Không thay nhiệt độ Celsius trực tiếp vào tỉ số; các hệ thức áp dụng cho cùng lượng khí.' },
        { concept: 'Phương trình trạng thái khí lí tưởng', formula: '$pV=nRT$; $p₁V₁/T₁=p₂V₂/T₂$', meaning: 'n là số mol, R là hằng số khí lí tưởng. Dạng tỉ lệ giữa hai trạng thái chỉ dùng khi lượng khí không đổi; cần dùng bộ đơn vị tương thích với R.' },
        { concept: 'Thuyết động học phân tử', formula: '$p=(1/3) n₀m v²_tb$; $Ē_đ=3kT/2$', meaning: 'n₀ là mật độ phân tử, m là khối lượng một phân tử, v²_tb là bình phương tốc độ trung bình; k là hằng số Boltzmann. Mô hình khí lí tưởng bỏ qua kích thước phân tử và lực tương tác ngoài va chạm.' }
      ],
      'vl12-c3': [
        { concept: 'Lực từ lên dây dẫn', formula: '$F=BIl sinθ$', meaning: 'B là cảm ứng từ, I là dòng điện, l là chiều dài đoạn dây trong từ trường, θ là góc giữa dây và vectơ B. Lực cực đại khi dây vuông góc B, bằng 0 khi song song.' },
        { concept: 'Từ thông', formula: '$Φ=BS cosα$; cuộn N vòng: $Φ_tổng=NBS cosα$', meaning: 'S là diện tích vòng dây, α là góc giữa pháp tuyến mặt và B. Từ thông thay đổi khi B, S hoặc hướng đặt khung thay đổi.' },
        { concept: 'Faraday–Lenz', formula: '$e_c=−NΔΦ/Δt$', meaning: 'Độ lớn suất điện động cảm ứng tỉ lệ tốc độ biến thiên từ thông qua mỗi vòng và số vòng N. Dấu âm biểu thị chiều dòng cảm ứng chống lại sự biến thiên từ thông gây ra nó.' },
        { concept: 'Máy biến áp lí tưởng', formula: '$U₁/U₂=N₁/N₂$; $U₁I₁≈U₂I₂$', meaning: 'N₁, N₂ là số vòng sơ cấp, thứ cấp; các U, I là giá trị hiệu dụng. Máy biến áp cần từ thông biến thiên, nên hoạt động với dòng xoay chiều; bỏ qua hao phí trong mô hình lí tưởng.' }
      ],
      'vl12-c4': [
        { concept: 'Kí hiệu và thành phần hạt nhân', formula: '$ᴬ_ZX$; $N=A−Z$', meaning: 'A là số nucleon, Z là số proton, N là số neutron. Điện tích hạt nhân là +Ze; đồng vị có cùng Z nhưng khác A.' },
        { concept: 'Độ hụt khối và năng lượng liên kết', formula: '$Δm=Zm_p+Nm_n−m_hạt nhân$; $W_lk=Δmc²$', meaning: 'Độ hụt khối là chênh lệch khối lượng giữa các nucleon rời và hạt nhân liên kết. Nếu Δm tính theo u thì $W_lk(MeV)=Δm(u)·931,5$; năng lượng liên kết riêng dùng so sánh độ bền.' },
        { concept: 'Định luật phóng xạ', formula: '$N=N₀·2^{-t/T}=N₀e^{-λt}$; $λ=ln2/T$', meaning: 'N₀ và N là số hạt chưa phân rã lúc đầu và thời điểm t; T là chu kì bán rã, λ là hằng số phóng xạ. Thời gian và T phải dùng cùng đơn vị.' },
        { concept: 'Độ phóng xạ', formula: '$H=λN$; $H=H₀·2^{-t/T}$', meaning: 'H đo số phân rã trung bình trong một đơn vị thời gian, đơn vị SI là becquerel (Bq). Độ phóng xạ giảm cùng quy luật với số hạt nhân mẹ còn lại.' }
      ],
      'adv-c14': [
        { concept: 'Động học quay', formula: '$ω=ω₀+αt$; $Δφ=ω₀t+αt²/2$', meaning: 'ω là tốc độ góc, α là gia tốc góc; các công thức tương tự chuyển động thẳng biến đổi đều khi α không đổi. Góc đo bằng radian.' },
        { concept: 'Mômen lực và phương trình quay', formula: '$M=F d⊥$; $ΣM=Iα$', meaning: 'd⊥ là cánh tay đòn vuông góc từ trục tới giá lực. I là mômen quán tính đối với chính trục xét; phải dùng cùng một trục trong mọi đại lượng.' },
        { concept: 'Động năng quay và lăn', formula: '$W_quay=Iω²/2$; lăn không trượt: $v_cm=ωR$', meaning: 'Động năng của vật lăn bằng tổng động năng tịnh tiến của khối tâm và động năng quay quanh khối tâm. Quan hệ v=ωR chỉ đúng khi tiếp xúc lăn không trượt.' },
        { concept: 'Mômen quán tính và mômen động lượng', formula: '$I_vành=mR²$; $I_trụ=mR²/2$; $I_cầu=2mR²/5$; $L=Iω$', meaning: 'I phụ thuộc khối lượng, hình dạng, phân bố khối lượng và trục quay; các giá trị trên áp dụng cho vật đồng chất quanh trục đối xứng thích hợp. Mômen động lượng L được bảo toàn khi tổng mômen ngoại lực đối với trục bằng không.' }
      ],
      'adv-c15': [
        { concept: 'Nhiệt dung mol', formula: '$Q=nC_VΔT$ (đẳng tích); $Q=nC_pΔT$ (đẳng áp)', meaning: 'n là số mol, C_V và C_p là nhiệt dung mol ở thể tích và áp suất không đổi. Với khí lí tưởng, $C_p−C_V=R$; đẳng áp cần nhiệt lượng lớn hơn vì khí còn thực hiện công nở.' },
        { concept: 'Đoạn nhiệt thuận nghịch', formula: '$pV^γ=const$; $TV^{γ−1}=const$; $γ=C_p/C_V$', meaning: 'Đoạn nhiệt nghĩa là Q=0; các hệ thức Poisson dùng cho khí lí tưởng trong quá trình đoạn nhiệt thuận nghịch, không có trao đổi nhiệt. γ phụ thuộc loại khí và bậc tự do phân tử.' },
        { concept: 'Hiệu suất động cơ nhiệt', formula: '$H=A/Q₁=1−Q₂/Q₁$', meaning: 'Q₁ là nhiệt nhận từ nguồn nóng, Q₂ là nhiệt thải ra nguồn lạnh, A là công có ích trong một chu trình. Năng lượng được bảo toàn: A=Q₁−Q₂.' },
        { concept: 'Hệ số đoạn nhiệt', formula: '$γ=C_p/C_v=(i+2)/i$', meaning: 'C_p, C_v là nhiệt dung mol đẳng áp và đẳng tích; i là số bậc tự do trong mô hình khí lí tưởng cổ điển. Khí đơn nguyên tử có i=3, khí lưỡng nguyên tử ở nhiệt độ thường thường lấy i=5.' },
        { concept: 'Giới hạn Carnot và entropy', formula: '$H_C=1−T₂/T₁$; $ΔS=∫δQ_rev/T$', meaning: 'T₁>T₂ là nhiệt độ tuyệt đối của hai nguồn, dùng kelvin. H_C là hiệu suất cực đại lí tưởng; biểu thức entropy tích phân áp dụng theo đường thuận nghịch giữa hai trạng thái.' }
      ],
      'adv-c16': [
        { concept: 'Khúc xạ ánh sáng', formula: '$n₁ sin i=n₂ sin r$', meaning: 'n₁, n₂ là chiết suất hai môi trường; i và r đo với pháp tuyến. Tia đổi hướng khi tốc độ truyền ánh sáng đổi; khi truyền từ môi trường chiết suất lớn sang nhỏ có thể xảy ra phản xạ toàn phần.' },
        { concept: 'Thấu kính mỏng', formula: '$1/f=1/d+1/d′$; $k=−d′/d$', meaning: 'f là tiêu cự, d là khoảng cách vật, d′ là khoảng cách ảnh theo quy ước dấu đã chọn. k là độ phóng đại có dấu; cần thống nhất quy ước ảnh thật/ảo trước khi thay số.' },
        { concept: 'Photon và quang điện', formula: '$ε=hf=hc/λ$; $hf=A+W_đ,max$', meaning: 'h là hằng số Planck, A là công thoát. Quang điện xảy ra khi photon đơn lẻ có năng lượng ít nhất bằng A; tần số quyết định năng lượng photon, cường độ liên quan số photon tới.' },
        { concept: 'Mức năng lượng Bohr', formula: '$hf=|E_i−E_f|$', meaning: 'Photon phát ra khi nguyên tử chuyển từ mức năng lượng cao xuống thấp; hấp thụ khi chuyển lên mức cao. Tần số photon xác định bởi độ chênh năng lượng hai mức.' }
      ],
      'adv-c17': [
        { concept: 'Giá trị hiệu dụng', formula: '$U=U₀/√2$; $I=I₀/√2$', meaning: 'U₀, I₀ là biên độ điện áp và dòng hình sin; giá trị hiệu dụng tương đương dòng một chiều về tác dụng nhiệt trên điện trở.' },
        { concept: 'Cảm kháng và dung kháng', formula: '$Z_L=ωL$; $Z_C=1/(ωC)$', meaning: 'ω=2πf là tần số góc. Cuộn cảm cản dòng biến thiên mạnh hơn khi f tăng; tụ điện có dung kháng giảm khi f tăng.' },
        { concept: 'Tổng trở mạch RLC nối tiếp', formula: '$Z=√(R²+(Z_L−Z_C)²)$; $I=U/Z$', meaning: 'R là điện trở thuần; Z là độ lớn tổng trở. Hiệu $Z_L−Z_C$ xác định tính cảm hoặc dung của mạch; U và I là giá trị hiệu dụng.' },
        { concept: 'Cộng hưởng, công suất và mạch LC', formula: '$Z_L=Z_C$; $P=UI cosφ=I²R$; $ω₀=1/√(LC)$', meaning: 'Ở cộng hưởng RLC nối tiếp, trở kháng đạt R, dòng cực đại với U cố định và hệ số công suất bằng 1. Với mạch LC lí tưởng, ω₀ là tần số góc dao động riêng; L là độ tự cảm, C là điện dung.' }
      ],
      'adv-c18': [
        { concept: 'Hệ số Lorentz', formula: '$γ=1/√(1−v²/c²)$', meaning: 'v là tốc độ tương đối giữa vật và người quan sát, c là tốc độ ánh sáng chân không. Công thức dùng trong thuyết tương đối hẹp với v<c; khi v≪c thì γ gần 1.' },
        { concept: 'Giãn thời gian', formula: '$Δt=γΔt₀$', meaning: 'Δt₀ là thời gian riêng đo trong hệ mà hai sự kiện cùng vị trí; Δt là khoảng thời gian giữa chúng trong hệ chuyển động tương đối. Đồng hồ chuyển động được quan sát chạy chậm hơn.' },
        { concept: 'Co độ dài', formula: '$L=L₀/γ$', meaning: 'L₀ là chiều dài riêng đo trong hệ vật đứng yên; L là chiều dài đo trong hệ vật chuyển động. Sự co chỉ theo phương song song với chuyển động tương đối.' },
        { concept: 'Năng lượng tương đối tính', formula: '$E=γm₀c²$; $W_đ=(γ−1)m₀c²$', meaning: 'm₀ là khối lượng nghỉ; năng lượng nghỉ E₀=m₀c². Khi tốc độ nhỏ so với c, động năng gần bằng m₀v²/2, phù hợp giới hạn cổ điển.' }
      ]
    };

    const problemSolvingGuides = {
      'vl10-c1': [
        { type: 'Đồ thị và chuyển động thẳng biến đổi đều', thinking: 'Xem độ dốc và diện tích của đồ thị là thông tin về vận tốc, gia tốc và độ dịch chuyển.', steps: ['Chọn mốc thời gian, gốc tọa độ và chiều dương; đổi dữ kiện về SI.', 'Nhận dạng đại lượng không đổi, lập phương trình hoặc đọc độ dốc/diện tích đồ thị.', 'Thế điều kiện đầu-cuối, giải ẩn và kiểm tra dấu, đơn vị, chiều chuyển động.'] },
        { type: 'Rơi tự do và ném ngang', thinking: 'Phân tích chuyển động theo trục độc lập nhưng dùng chung thời gian.', steps: ['Vẽ trục, xác định chiều dương và gia tốc trọng trường có dấu.', 'Tìm thời gian theo phương thẳng đứng; dùng thời gian đó cho chuyển động ngang.', 'Tính vận tốc thành phần hoặc tầm xa, rồi đối chiếu giới hạn vật lí.'] },
        { type: 'Ném xiên', thinking: 'Tách vận tốc đầu thành thành phần ngang và đứng; tại đỉnh quỹ đạo chỉ có vận tốc đứng bằng 0.', steps: ['Chiếu v₀ lên Ox, Oy; viết x(t), y(t), vᵧ(t).', 'Dùng điều kiện đỉnh vᵧ=0 hoặc điều kiện độ cao nơi rơi để tìm thời gian.', 'Thế thời gian vào tọa độ; chỉ dùng công thức tầm xa cùng độ cao khi đủ điều kiện.'] }
      ],
      'vl10-c2': [
        { type: 'Bài toán định luật II Newton', thinking: 'Gia tốc do hợp lực quyết định, không do riêng một lực nào.', steps: ['Cô lập vật, vẽ sơ đồ tất cả lực thật tác dụng lên vật.', 'Chọn trục thuận tiện; phân tích lực xiên thành các thành phần.', 'Viết ΣF=ma theo từng trục và giải đồng thời với điều kiện chuyển động.'] },
        { type: 'Mặt phẳng nghiêng có ma sát', thinking: 'Tách trọng lực song song/vuông góc mặt phẳng; xác định đúng chiều ma sát theo xu hướng trượt.', steps: ['Chọn Ox dọc dốc, Oy vuông góc mặt; vẽ P, N, lực ma sát.', 'Dùng phương Oy để tìm N; tính ma sát trượt nếu vật đang trượt.', 'Chiếu phương Ox, tìm gia tốc hoặc điều kiện đứng yên; kiểm tra giới hạn ma sát nghỉ nếu cần.'] },
        { type: 'Hệ vật nối dây hoặc ròng rọc', thinking: 'Từng vật có phương trình lực riêng nhưng các gia tốc liên hệ bởi dây không dãn.', steps: ['Vẽ sơ đồ lực riêng cho từng vật, chọn chiều dự đoán chuyển động.', 'Viết định luật II cho mỗi vật và phương trình ràng buộc dây.', 'Giải hệ; nếu gia tốc âm, chiều thực ngược chiều đã chọn.'] }
      ],
      'vl10-c3': [
        { type: 'Công của lực và định lí động năng', thinking: 'Khi cần liên hệ vận tốc với quãng đường mà không cần thời gian, dùng công–động năng.', steps: ['Chọn vật/hệ và xác định các lực sinh công trên đoạn đường.', 'Tính công có dấu từng lực theo góc giữa lực và độ dịch chuyển.', 'Lập tổng công bằng độ biến thiên động năng rồi giải đại lượng cần tìm.'] },
        { type: 'Bảo toàn cơ năng', thinking: 'Dùng cơ năng khi lực thế chi phối; phải nhận diện ma sát hoặc lực ngoài.', steps: ['Chọn mốc thế năng và hai trạng thái cần so sánh.', 'Viết Wđ+Wt ở mỗi trạng thái, dùng bảo toàn nếu không có công lực không thế.', 'Nếu có ma sát, bổ sung công lực ma sát hoặc chuyển hóa sang nhiệt.'] },
        { type: 'Công suất và hiệu suất', thinking: 'Phân biệt công toàn phần với công có ích và xác định cùng khoảng thời gian.', steps: ['Đổi đơn vị công, năng lượng và thời gian về SI.', 'Tính P=A/t hoặc P=Fv khi lực cùng hướng vận tốc.', 'Tính H=Aích/Atoàn hoặc Pích/Ptoàn; kiểm tra H không vượt 100%.'] }
      ],
      'vl10-c4': [
        { type: 'Va chạm một chiều', thinking: 'Chọn hệ gồm các vật tương tác; trong thời gian va chạm ngắn, ngoại lực thường có xung lượng nhỏ.', steps: ['Chọn chiều dương và ghi vận tốc có dấu trước va chạm.', 'Viết bảo toàn động lượng cho hệ trước và sau.', 'Với va chạm mềm dùng điều kiện hai vật cùng vận tốc; chỉ bảo toàn động năng nếu va chạm đàn hồi.'] },
        { type: 'Vật nổ hoặc chuyển động bằng phản lực', thinking: 'Trước và sau biến cố có thể bảo toàn động lượng nếu hệ cô lập tức thời.', steps: ['Xác định các phần của hệ và trạng thái ban đầu.', 'Viết tổng động lượng vectơ trước bằng sau; chú ý các hướng ngược nhau.', 'Chiếu lên trục hoặc phân tích hai phương vuông góc để tìm vận tốc.'] },
        { type: 'Lực trung bình trong va chạm', thinking: 'Xung lượng phụ thuộc độ biến thiên động lượng và thời gian tương tác.', steps: ['Chọn vật chịu lực và tính p⃗_trước, p⃗_sau.', 'Tính Δp⃗; dùng khoảng thời gian va chạm đã cho.', 'Suy ra lực trung bình F⃗=Δp⃗/Δt và diễn giải chiều lực.'] }
      ],
      'vl10-c5': [
        { type: 'Chuyển động tròn đều', thinking: 'Tốc độ có thể không đổi nhưng vận tốc vẫn đổi hướng nên có gia tốc hướng tâm.', steps: ['Đổi chu kì, tần số, vòng/phút về đại lượng SI.', 'Tính ω=2π/T hoặc v=ωr.', 'Dùng aht=v²/r và lập hợp lực hướng tâm theo bán kính.'] },
        { type: 'Lực hướng tâm trong tình huống thực tế', thinking: 'Không thêm một lực mới; tổng các thành phần lực hướng tâm tạo gia tốc vào tâm.', steps: ['Vẽ lực thật trên vật và xác định tâm quỹ đạo.', 'Chiếu các lực lên phương bán kính, chọn chiều vào tâm dương.', 'Đặt tổng thành phần hướng tâm bằng mv²/r, kèm phương trình phương khác nếu cần.'] },
        { type: 'Lò xo và biến dạng đàn hồi', thinking: 'Lực đàn hồi phụ thuộc độ biến dạng; ở cân bằng tĩnh tổng lực bằng 0.', steps: ['Xác định chiều dài tự nhiên và chiều dài khi có tải để tìm Δl.', 'Dùng Fđh=k|Δl|; ở cân bằng treo đứng có thể dùng kΔl=mg.', 'Kiểm tra đơn vị m, N/m và giới hạn đàn hồi của lò xo.'] }
      ],
      'vl11-c1': [
        { type: 'Lập phương trình dao động', thinking: 'Tìm A, ω và φ từ trạng thái ban đầu hoặc dữ kiện tại một thời điểm.', steps: ['Tính ω=2π/T hoặc từ tham số hệ; xác định A từ biên độ hay hệ thức độc lập.', 'Thế x(0), v(0) vào phương trình để chọn đúng pha φ và góc phần tư.', 'Viết x(t), suy ra v(t), a(t); kiểm tra tại t=0.'] },
        { type: 'Chu kì con lắc', thinking: 'Chu kì do tham số hệ quyết định, không phụ thuộc biên độ trong mô hình dao động nhỏ/lí tưởng.', steps: ['Nhận dạng con lắc lò xo hay con lắc đơn.', 'Đổi m, k, l về SI và chọn công thức chu kì phù hợp.', 'Nếu g thay đổi, dùng gia tốc hiệu dụng; với con lắc đơn kiểm tra góc nhỏ.'] },
        { type: 'Vận tốc, năng lượng tại li độ x', thinking: 'Dùng bảo toàn cơ năng hoặc hệ thức độc lập thời gian để tránh tìm thời điểm.', steps: ['Xác định A, ω và li độ x; kiểm tra |x|≤A.', 'Dùng v²=ω²(A²−x²), chọn dấu vận tốc theo chiều chuyển động nếu cần.', 'Tính Wđ, Wt; xác nhận tổng cơ năng không đổi trong mô hình lí tưởng.'] }
      ],
      'vl11-c2': [
        { type: 'Phương trình sóng và độ lệch pha', thinking: 'Pha phụ thuộc thời gian và vị trí; khoảng cách truyền được trong một chu kì là một bước sóng.', steps: ['Tìm T=1/f và λ=v/f với tốc độ của đúng môi trường.', 'Xác định điểm đang xét cách nguồn bao xa và thời gian truyền sóng tới đó.', 'Thay tọa độ, thời gian vào pha; phân biệt cùng pha, ngược pha, vuông pha.'] },
        { type: 'Giao thoa hai nguồn', thinking: 'Dùng hiệu đường đi và pha ban đầu của hai nguồn để xác định cực đại/cực tiểu.', steps: ['Kiểm tra hai nguồn có cùng tần số và quan hệ pha xác định.', 'Tính Δd=|d₁−d₂| tại điểm hoặc trên đoạn khảo sát.', 'Áp điều kiện cực đại/cực tiểu tương ứng rồi đếm số nguyên k thỏa miền.'] },
        { type: 'Sóng dừng và thí nghiệm Young', thinking: 'Sóng dừng bị ràng buộc bởi điều kiện biên; Young dùng khoảng vân để suy ra đại lượng.', steps: ['Sóng dừng: xác định hai đầu cố định/tự do và số nút, bụng để lập điều kiện chiều dài.', 'Young: đổi λ, a, D về đơn vị tương thích rồi tính i=λD/a.', 'Đối chiếu vị trí vân sáng/tối với bậc k và quy ước vân trung tâm.'] }
      ],
      'vl11-c3': [
        { type: 'Lực Coulomb và nguyên lí chồng chất', thinking: 'Lực là vectơ; với nhiều điện tích phải cộng vectơ từng lực hoặc từng điện trường.', steps: ['Vẽ vị trí, dấu điện tích và chọn trục/tọa độ.', 'Tính độ lớn từng tương tác bằng Coulomb, xác định chiều hút/đẩy.', 'Cộng thành phần vectơ để tìm hợp lực; kiểm tra đối xứng trước khi tính.'] },
        { type: 'Điện trường và chuyển động điện tích', thinking: 'Tách điện trường do nguồn với lực lên điện tích thử: F⃗=qE⃗.', steps: ['Tính E⃗ tổng hợp hoặc E=U/d trong điện trường đều.', 'Dùng F⃗=qE⃗; với q âm, lực ngược chiều E⃗.', 'Nếu cần chuyển động, kết hợp định luật II Newton hoặc định lí công–động năng.'] },
        { type: 'Tụ điện và năng lượng', thinking: 'Xác định cách ghép trước khi tìm điện dung tương đương; sau đó dùng Q=CU.', steps: ['Ghép song song: cùng U; ghép nối tiếp: cùng độ lớn Q.', 'Tính C tương đương, rồi suy ra Q hoặc U từng tụ.', 'Tính năng lượng bằng biểu thức phù hợp với Q, U hoặc C đã biết.'] }
      ],
      'vl11-c4': [
        { type: 'Mạch điện nhiều điện trở', thinking: 'Rút gọn mạch theo quan hệ nối tiếp/song song trước khi áp dụng định luật Ohm.', steps: ['Đánh dấu nút mạch và nhận dạng nhánh nối tiếp/song song.', 'Tìm R tương đương; áp dụng định luật Ohm để tìm dòng/áp toàn mạch.', 'Phục hồi đại lượng ở từng điện trở, kiểm tra tổng dòng tại nút và tổng áp vòng kín.'] },
        { type: 'Nguồn điện có điện trở trong', thinking: 'Phân biệt suất điện động với điện áp hai cực khi nguồn có dòng.', steps: ['Xác định ℰ, r, điện trở ngoài và cách ghép tải.', 'Dùng I=ℰ/(R+r), sau đó tính U=IR=ℰ−Ir.', 'Nếu hỏi hiệu suất hay công suất, tách công suất mạch ngoài và hao phí trong nguồn.'] },
        { type: 'Công suất và biến trở', thinking: 'Công suất tải phụ thuộc điện trở tải và điện trở trong; đọc rõ đại lượng giữ cố định.', steps: ['Viết I theo R tải và điện trở trong.', 'Lập P tải=I²R hoặc P=U²/R.', 'Tìm cực trị bằng biến đổi đại số/đạo hàm; kiểm tra miền giá trị và trường hợp giới hạn.'] }
      ],
      'vl12-c1': [
        { type: 'Nhiệt lượng làm đổi nhiệt độ', thinking: 'Lập cân bằng năng lượng cho hệ cô lập, phân biệt vật thu nhiệt và tỏa nhiệt.', steps: ['Đổi khối lượng về kg, nhiệt dung về J/(kg·K), xác định nhiệt độ đầu.', 'Viết Q=mcΔT cho từng vật với quy ước dấu nhất quán.', 'Dùng tổng Q bằng 0 để tìm nhiệt độ cân bằng, kiểm tra nằm giữa các nhiệt độ đầu.'] },
        { type: 'Bài toán có chuyển thể', thinking: 'Tách quá trình thành các chặng: tăng/giảm nhiệt độ, nóng chảy, hóa hơi.', steps: ['So sánh nhiệt lượng vật nóng có thể tỏa với nhiệt nóng chảy/hóa hơi cần thiết.', 'Xác định chuyển thể hoàn toàn hay một phần rồi viết phương trình từng chặng.', 'Lập cân bằng nhiệt và kiểm tra trạng thái cuối phù hợp với năng lượng.'] },
        { type: 'Nguyên lí I nhiệt động lực học', thinking: 'Theo quy ước ở chương: hệ nhận công và nhận nhiệt mang dấu dương.', steps: ['Xác định hệ nhận/tỏa nhiệt để gán dấu Q.', 'Xác định hệ nhận công hay sinh công để gán dấu A.', 'Tính ΔU=A+Q và diễn giải nội năng tăng hay giảm.'] }
      ],
      'vl12-c2': [
        { type: 'Biến đổi một trạng thái khí', thinking: 'Nhận diện đại lượng giữ không đổi trước khi chọn định luật.', steps: ['Đổi nhiệt độ sang kelvin, giữ nhất quán đơn vị p và V.', 'Đẳng nhiệt dùng pV; đẳng áp dùng V/T; đẳng tích dùng p/T.', 'Lập tỉ số trạng thái 1 và 2, giải ẩn rồi kiểm tra chiều biến thiên hợp lí.'] },
        { type: 'Bài toán nhiều giai đoạn', thinking: 'Giải tuần tự qua các trạng thái trung gian, không gộp hai quá trình khác điều kiện.', steps: ['Vẽ sơ đồ trạng thái p–V hoặc liệt kê p,V,T ở từng giai đoạn.', 'Áp dụng phương trình trạng thái cho từng đoạn với điều kiện riêng.', 'Truyền kết quả đoạn trước làm dữ kiện đoạn sau và kiểm tra đơn vị.'] },
        { type: 'Động năng phân tử và tốc độ rms', thinking: 'Ở cùng loại khí, tốc độ đặc trưng tỉ lệ căn bậc hai nhiệt độ tuyệt đối.', steps: ['Xác định khối lượng phân tử hoặc hằng số Boltzmann cần dùng.', 'Dùng Ēđ=3kT/2 hoặc v_rms=√(3kT/m).', 'Khi so sánh hai nhiệt độ, dùng tỉ số kelvin để tránh đổi các hằng số không cần thiết.'] }
      ],
      'vl12-c3': [
        { type: 'Xác định chiều dòng cảm ứng', thinking: 'Định luật Lenz chống lại sự biến thiên từ thông, không phải luôn chống từ trường ban đầu.', steps: ['Xác định chiều B ngoài qua khung và từ thông đang tăng hay giảm.', 'Chọn B cảm ứng chống lại xu hướng biến thiên đó.', 'Dùng quy tắc nắm tay phải để suy ra chiều dòng điện cảm ứng.'] },
        { type: 'Từ thông và suất điện động cảm ứng', thinking: 'Từ thông có thể đổi do B, diện tích, góc quay hoặc chuyển động tương đối.', steps: ['Viết Φ=BS cosα cho mỗi trạng thái; nhân N nếu xét cuộn N vòng.', 'Tính ΔΦ và khoảng thời gian Δt.', 'Dùng Faraday tìm độ lớn suất điện động; dùng Lenz cho chiều.'] },
        { type: 'Máy biến áp', thinking: 'Tỉ số điện áp đi cùng tỉ số vòng dây ngược/thuận theo cách viết; dòng điện biến thiên ngược chiều tỉ số áp.', steps: ['Xác định cuộn sơ cấp, thứ cấp và số vòng dây tương ứng.', 'Dùng U₁/U₂=N₁/N₂ cho máy lí tưởng.', 'Nếu cần dòng, dùng gần đúng U₁I₁=U₂I₂; kiểm tra đây là dòng xoay chiều.'] }
      ],
      'vl12-c4': [
        { type: 'Định tuổi bằng phóng xạ', thinking: 'Tỉ số lượng chất còn lại hoặc độ phóng xạ xác định số chu kì bán rã đã trôi qua.', steps: ['Lập tỉ số N/N₀ hoặc H/H₀; cùng đồng vị thì hai tỉ số bằng nhau.', 'Nhận ra lũy thừa của 1/2 hoặc dùng hàm mũ để tìm t/T.', 'Nhân số chu kì với T và giữ thống nhất đơn vị thời gian.'] },
        { type: 'Phản ứng hạt nhân', thinking: 'Bảo toàn số khối A và điện tích Z để nhận dạng hạt còn thiếu.', steps: ['Viết hạt nhân dưới dạng A ở trên, Z ở dưới.', 'Cân bằng tổng A và tổng Z ở hai vế độc lập.', 'Nhận dạng hạt từ A,Z rồi kiểm tra loại phân rã có phù hợp.'] },
        { type: 'Năng lượng phản ứng và liên kết', thinking: 'Độ hụt khối hoặc chênh lệch khối lượng trước–sau chuyển thành năng lượng theo Einstein.', steps: ['Tính Δm theo đúng quy ước khối lượng hạt nhân/nguyên tử.', 'Đổi u sang MeV/c² nếu dùng hệ MeV; hoặc nhân c² trong SI.', 'Dấu Q dương biểu thị phản ứng tỏa năng lượng; so sánh năng lượng liên kết riêng khi xét độ bền.'] }
      ],
      'adv-c14': [
        { type: 'Vật rắn lăn không trượt', thinking: 'Kết hợp phương trình tịnh tiến của khối tâm với phương trình quay.', steps: ['Vẽ lực và mômen quanh khối tâm; chọn chiều chuyển động.', 'Viết ΣF=ma, ΣM=Iα và ràng buộc a=αR.', 'Giải hệ để tìm gia tốc, lực ma sát hoặc vận tốc; kiểm tra điều kiện lăn không trượt.'] },
        { type: 'Động lực học quay', thinking: 'Chọn trục quay phù hợp để mômen lực và mômen quán tính đơn giản.', steps: ['Tính cánh tay đòn vuông góc của từng lực.', 'Viết ΣM=Iα theo chiều quay dương đã chọn.', 'Kết hợp phương trình động học góc hoặc công–năng lượng quay.'] },
        { type: 'Bảo toàn mômen động lượng', thinking: 'Xét mômen ngoại lực đối với cùng một trục trong suốt quá trình.', steps: ['Chọn hệ và trục; xác nhận tổng mômen ngoại lực bằng 0/không đáng kể.', 'Viết I₁ω₁=I₂ω₂.', 'Kiểm tra sự đổi chiều/độ lớn ω phù hợp với thay đổi phân bố khối lượng.'] }
      ],
      'adv-c15': [
        { type: 'Quá trình nhiệt động lực học', thinking: 'Bắt đầu bằng việc xác định đại lượng không đổi và quy ước dấu công–nhiệt.', steps: ['Phân loại đẳng nhiệt, đẳng áp, đẳng tích hay đoạn nhiệt.', 'Dùng hệ thức trạng thái phù hợp; đoạn nhiệt thuận nghịch dùng quan hệ Poisson.', 'Tính Q, A, ΔU bằng nguyên lí I và kiểm tra dấu theo nén/giãn.'] },
        { type: 'Chu trình động cơ nhiệt', thinking: 'Trong một chu trình kín, nội năng trở về ban đầu nên tổng ΔU bằng 0.', steps: ['Đọc nhiệt nhận Q₁, nhiệt thải Q₂ và công A theo chu trình.', 'Dùng A=Q₁−Q₂ và H=A/Q₁.', 'Nếu so sánh giới hạn, đổi nhiệt độ nguồn sang kelvin và tính Carnot.'] },
        { type: 'Entropy', thinking: 'Entropy là hàm trạng thái; có thể chọn đường thuận nghịch để tính biến thiên.', steps: ['Xác định hai trạng thái đầu-cuối và quá trình thuận nghịch thay thế.', 'Dùng ΔS=∫δQ_rev/T; với T không đổi có ΔS=Q_rev/T.', 'Kiểm tra chiều quá trình tự diễn biến và điều kiện trao đổi nhiệt.'] }
      ],
      'adv-c16': [
        { type: 'Dựng ảnh qua thấu kính', thinking: 'Dựng tia đặc biệt để nhận dạng thật/ảo trước khi dùng công thức dấu.', steps: ['Vẽ trục chính, quang tâm, tiêu điểm và xác định loại thấu kính.', 'Dựng hai tia đặc biệt, giao điểm cho ảnh; xác định ảnh thật hay ảo, chiều và kích thước.', 'Dùng 1/f=1/d+1/d′ và k=−d′/d theo một quy ước dấu nhất quán.'] },
        { type: 'Hiện tượng quang điện', thinking: 'So sánh năng lượng photon với công thoát; tần số quyết định năng lượng mỗi photon.', steps: ['Đổi λ về đơn vị phù hợp, tính ε=hc/λ.', 'So sánh ε với A để kết luận có quang điện hay không.', 'Nếu xảy ra, dùng Wđ,max=ε−A và liên hệ hiệu điện thế hãm khi cần.'] },
        { type: 'Chuyển mức năng lượng Bohr', thinking: 'Năng lượng photon bằng độ chênh hai mức, không phụ thuộc đường đi giữa các mức.', steps: ['Xác định mức đầu, mức cuối và chiều chuyển mức.', 'Tính |E_i−E_f|.', 'Dùng hf=ΔE hoặc λ=hc/ΔE; phát xạ khi chuyển xuống mức thấp hơn.'] }
      ],
      'adv-c17': [
        { type: 'Tính đại lượng mạch RLC', thinking: 'Dùng giản đồ pha: U_R cùng pha I; U_L và U_C ngược hướng nhau.', steps: ['Tính ω=2πf, Z_L=ωL và Z_C=1/(ωC).', 'Tính Z=√(R²+(Z_L−Z_C)²), rồi I=U/Z.', 'Suy ra pha, điện áp từng phần hoặc công suất từ đại lượng hiệu dụng.'] },
        { type: 'Bài toán cộng hưởng', thinking: 'Cộng hưởng nối tiếp khi cảm kháng bằng dung kháng.', steps: ['Đặt ωL=1/(ωC), giải f hoặc C cần tìm.', 'Dùng Z=R, I=U/R và cosφ=1.', 'Tính công suất cực đại P=U²/R nếu U,R cố định; kiểm tra các đại lượng khác có đổi không.'] },
        { type: 'Dao động điện từ LC', thinking: 'Năng lượng luân phiên giữa điện trường của tụ và từ trường của cuộn cảm.', steps: ['Tính ω₀=1/√(LC), T=2π√(LC), f=1/T.', 'Dùng bảo toàn năng lượng điện từ trong mạch LC lí tưởng.', 'Nếu có R đáng kể, nhận biết dao động tắt dần và không dùng bảo toàn năng lượng điện từ đơn giản.'] }
      ],
      'adv-c18': [
        { type: 'Giãn thời gian và co chiều dài', thinking: 'Luôn xác định hệ nào đo thời gian riêng hoặc chiều dài riêng.', steps: ['Xác định tốc độ tương đối v và tính γ.', 'Giãn thời gian: Δt₀ là thời gian trong hệ hai sự kiện cùng vị trí.', 'Co độ dài: L₀ đo trong hệ vật đứng yên, chỉ co theo phương chuyển động.'] },
        { type: 'Năng lượng tương đối tính', thinking: 'Dùng năng lượng nghỉ làm mốc; không áp dụng công thức cổ điển khi v gần c.', steps: ['Tính γ từ tốc độ v.', 'Tính E=γm₀c² hoặc Wđ=(γ−1)m₀c².', 'Kiểm tra giới hạn v≪c có trở về Wđ≈m₀v²/2 hay không.'] },
        { type: 'So sánh hai hệ quy chiếu', thinking: 'Đại lượng đo được có thể khác giữa các hệ; nêu rõ hệ quy chiếu của mỗi đại lượng.', steps: ['Chỉ ra người quan sát và vật/hệ đang chuyển động tương đối.', 'Xác định đồng hồ hoặc thước nào đo đại lượng riêng.', 'Dùng hệ số Lorentz nhất quán, không trộn thời gian riêng với chiều dài riêng.'] }
      ]
    };

    function renderProblemSolvingGuides(chapterId) {
      const guides = problemSolvingGuides[chapterId] || [];
      return `
        <details class="mt-5 rounded-2xl border border-teal-200 dark:border-teal-900 bg-teal-50/40 dark:bg-teal-950/20">
          <summary class="cursor-pointer px-4 py-3 font-bold text-sm text-teal-900 dark:text-teal-300">Cẩm nang tư duy và quy trình giải (${guides.length} dạng)</summary>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-3 p-4 pt-1">
            ${guides.map(guide => `
              <article class="p-4 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700">
                <h4 class="font-bold text-sm text-blue-950 dark:text-white">${guide.type}</h4>
                <p class="mt-2 text-sm leading-relaxed text-slate-600 dark:text-slate-300"><strong>Tư duy:</strong> ${guide.thinking}</p>
                <ol class="mt-2 list-decimal pl-5 space-y-1 text-sm leading-relaxed text-slate-700 dark:text-slate-300">
                  ${guide.steps.map(step => `<li>${step}</li>`).join('')}
                </ol>
              </article>
            `).join('')}
          </div>
        </details>`;
    }

    function renderFormulaConceptNotes(chapterId) {
      const notes = formulaConceptNotes[chapterId] || [];
      return `
        <section class="space-y-4 pt-5 border-t border-slate-200 dark:border-slate-700">
          <div>
            <h3 class="font-serif font-bold text-lg text-blue-950 dark:text-white">Giải nghĩa công thức và khái niệm</h3>
            <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">Kí hiệu, ý nghĩa vật lí và điều kiện áp dụng.</p>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
            ${notes.map(note => `
              <article class="p-4 rounded-xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-700">
                <h4 class="font-bold text-sm text-teal-800 dark:text-teal-300">${note.concept}</h4>
                <p class="my-2 text-sm font-semibold text-slate-900 dark:text-slate-100">${note.formula}</p>
                <p class="text-sm leading-relaxed text-slate-600 dark:text-slate-300">${note.meaning}</p>
              </article>
            `).join('')}
          </div>
        </section>`;
    }

    const questionBank = {
      mcq: [
        // Lớp 12 - Nhiệt & Khí lí tưởng
        { grade: '12', q: 'Một khối khí lí tưởng thực hiện quá trình đẳng nhiệt từ $p_1 = 2\\text{ atm}, V_1 = 6\\text{ lít}$ đến $V_2 = 3\\text{ lít}$. Áp suất $p_2$ bằng:', opts: ['$4\\text{ atm}$', '$1\\text{ atm}$', '$3\\text{ atm}$', '$6\\text{ atm}$'], ans: 0, sol: 'Định luật Boyle: $p_1 V_1 = p_2 V_2 \\Rightarrow 2 \\times 6 = p_2 \\times 3 \\Rightarrow p_2 = 4\\text{ atm}$.' },
        { grade: '12', q: 'Nhiệt nóng chảy riêng của nước đá là $3,34\\cdot 10^5\\text{ J/kg}$. Nhiệt lượng cần làm nóng chảy hoàn toàn $500\\text{ g}$ nước đá ở $0^\\circ\\text{C}$ là:', opts: ['$167\\text{ kJ}$', '$334\\text{ kJ}$', '$668\\text{ kJ}$', '$16,7\\text{ kJ}$'], ans: 0, sol: '$Q = \\lambda m = 3,34\\cdot 10^5 \\times 0,5 = 167\\text{ kJ}$.' },
        { grade: '12', q: 'Một lượng khí nhận nhiệt lượng $200\\text{ J}$ và bị nén nhận công $120\\text{ J}$. Độ biến thiên nội năng của khí là:', opts: ['$+320\\text{ J}$', '$+80\\text{ J}$', '$-80\\text{ J}$', '$-320\\text{ J}$'], ans: 0, sol: 'Nguyên lí I NĐLH: $\\Delta U = A + Q = +120 + 200 = +320\\text{ J}$.' },
        { grade: '12', q: 'Hệ thức nào sau đây phù hợp với quá trình đẳng áp của một lượng khí lí tưởng xác định?', opts: ['$\\frac{V}{T} = \\text{hằng số}$', '$pV = \\text{hằng số}$', '$\\frac{p}{T} = \\text{hằng số}$', '$VT = \\text{hằng số}$'], ans: 0, sol: 'Theo định luật Charles, trong quá trình đẳng áp thể tích tỉ lệ thuận với nhiệt độ tuyệt đối: $V/T = \\text{const}$.' },
        { grade: '12', q: 'Nhiệt độ của một vật tăng thêm $25^\\circ\\text{C}$ thì theo thang nhiệt độ Kelvin, nhiệt độ của vật tăng thêm:', opts: ['$25\\text{ K}$', '$298\\text{ K}$', '$248\\text{ K}$', '$50\\text{ K}$'], ans: 0, sol: 'Độ chia trên thang Celsius và Kelvin bằng nhau nên $\\Delta T(\\text{K}) = \\Delta t(^\\circ\\text{C}) = 25\\text{ K}$.' },
        { grade: '12', q: 'Khi nhiệt độ tuyệt đối của một khối khí lí tưởng tăng lên $4$ lần thì tốc độ căn quân phương của các phân tử khí sẽ:', opts: ['Tăng lên $2$ lần', 'Tăng lên $4$ lần', 'Tăng lên $16$ lần', 'Giảm đi $2$ lần'], ans: 0, sol: '$v_{\\text{rms}} = \\sqrt{\\frac{3kT}{m}} \\propto \\sqrt{T}$ nên $T$ tăng $4$ lần thì $v_{\\text{rms}}$ tăng $2$ lần.' },
        { grade: '12', q: 'Động năng trung bình của phân tử khí lí tưởng ở nhiệt độ $T = 300\\text{ K}$ ($k = 1,38\\cdot 10^{-23}\\text{ J/K}$) là:', opts: ['$6,21\\cdot 10^{-21}\\text{ J}$', '$4,14\\cdot 10^{-21}\\text{ J}$', '$2,07\\cdot 10^{-21}\\text{ J}$', '$1,38\\cdot 10^{-21}\\text{ J}$'], ans: 0, sol: '$\\overline{E_đ} = \\frac{3}{2}kT = 1,5 \\times 1,38\\cdot 10^{-23} \\times 300 = 6,21\\cdot 10^{-21}\\text{ J}$.' },
        // Lớp 12 - Từ trường & Cảm ứng điện từ
        { grade: '12', q: 'Độ lớn lực từ tác dụng lên đoạn dây dẫn dài $l$ mang dòng điện $I$ đặt vuông góc với cảm ứng từ $B$ là:', opts: ['$F = BIl$', '$F = BI/l$', '$F = Bl/I$', '$F = 0$'], ans: 0, sol: '$F = BIl\\sin 90^\\circ = BIl$.' },
        { grade: '12', q: 'Khung dây diện tích $S = 20\\text{ cm}^2$ đặt trong từ trường đều $B = 0,5\\text{ T}$. Pháp tuyến hợp với $\\vec{B}$ góc $60^\\circ$. Từ thông qua khung là:', opts: ['$5\\cdot 10^{-4}\\text{ Wb}$', '$10^{-3}\\text{ Wb}$', '$8,66\\cdot 10^{-4}\\text{ Wb}$', '$5\\text{ Wb}$'], ans: 0, sol: '$\\Phi = BS\\cos 60^\\circ = 0,5 \\times 20\\cdot 10^{-4} \\times 0,5 = 5\\cdot 10^{-4}\\text{ Wb}$.' },
        { grade: '12', q: 'Một máy biến áp lí tưởng có số vòng dây cuộn sơ cấp $N_1 = 1000$ vòng, thứ cấp $N_2 = 200$ vòng. Đặt vào sơ cấp điện áp hiệu dụng $220\\text{ V}$ thì điện áp hiệu dụng thứ cấp để hở là:', opts: ['$44\\text{ V}$', '$1100\\text{ V}$', '$110\\text{ V}$', '$22\\text{ V}$'], ans: 0, sol: '$U_2 = U_1 \\frac{N_2}{N_1} = 220 \\times \\frac{200}{1000} = 44\\text{ V}$.' },
        { grade: '12', q: 'Hạt nhân $^{235}_{92}\\text{U}$ có số neutron bằng:', opts: ['$143$', '$92$', '$235$', '$327$'], ans: 0, sol: '$N = A - Z = 235 - 92 = 143$.' },
        { grade: '12', q: 'Chất phóng xạ có chu kì bán rã $T = 10\\text{ ngày}$. Sau $30\\text{ ngày}$, phần trăm số hạt nhân ban đầu còn lại là:', opts: ['$12,5\\%$', '$25\\%$', '$87,5\\%$', '$6,25\\%$'], ans: 0, sol: '$\\frac{N}{N_0} = 2^{-30/10} = 2^{-3} = \\frac{1}{8} = 12,5\\%$.' },
        { grade: '12', q: 'Tia phóng xạ nào sau đây có bản chất là dòng các hạt nhân $^{4}_{2}\\text{He}$?', opts: ['Tia $\\alpha$', 'Tia $\\beta^-$', 'Tia $\\beta^+$', 'Tia $\\gamma$'], ans: 0, sol: 'Tia $\\alpha$ là dòng hạt nhân nguyên tử Heli $^{4}_{2}\\text{He}$.' },
        { grade: '12', q: 'Một hạt nhân có độ hụt khối $\\Delta m = 0,0305\\text{ u}$ ($1\\text{ u} = 931,5\\text{ MeV}/c^2$). Năng lượng liên kết của hạt nhân này là:', opts: ['$28,41\\text{ MeV}$', '$7,10\\text{ MeV}$', '$14,20\\text{ MeV}$', '$30,5\\text{ MeV}$'], ans: 0, sol: '$W_{\\text{lk}} = \\Delta m \\cdot c^2 = 0,0305 \\times 931,5 \\approx 28,41\\text{ MeV}$.' },
        { grade: '12', q: 'Đặt điện áp xoay chiều $u = 220\\sqrt{2}\\cos(100\\pi t)\\text{ (V)}$ vào hai đầu đoạn mạch chỉ có tụ điện dung kháng $Z_C = 110\\,\\Omega$. Cường độ dòng điện hiệu dụng là:', opts: ['$2\\text{ A}$', '$2\\sqrt{2}\\text{ A}$', '$0,5\\text{ A}$', '$4\\text{ A}$'], ans: 0, sol: '$I = \\frac{U}{Z_C} = \\frac{220}{110} = 2\\text{ A}$.' },
        { grade: '12', q: 'Trong mạch điện xoay chiều RLC nối tiếp, khi xảy ra hiện tượng cộng hưởng điện thì hệ số công suất $\\cos\\varphi$ bằng:', opts: ['$1$', '$0$', '$0,5$', '$\\sqrt{2}/2$'], ans: 0, sol: 'Khi cộng hưởng $Z_L = Z_C \\Rightarrow \\varphi = 0 \\Rightarrow \\cos\\varphi = 1$.' },
        { grade: '12', q: 'Kim loại làm catốt có công thoát $A = 2,48\\text{ eV}$ ($hc = 1,242\\text{ eV}\\cdot\\mu\\text{m}$). Giới hạn quang điện của kim loại này xấp xỉ:', opts: ['$0,50\\,\\mu\\text{m}$', '$0,40\\,\\mu\\text{m}$', '$0,62\\,\\mu\\text{m}$', '$0,25\\,\\mu\\text{m}$'], ans: 0, sol: '$\\lambda_0 = \\frac{hc}{A} = \\frac{1,242}{2,48} \\approx 0,50\\,\\mu\\text{m}$.' },
        { grade: '12', q: 'Sóng điện từ có tần số $f = 100\\text{ MHz}$ truyền trong chân không ($c = 3\\cdot 10^8\\text{ m/s}$) có bước sóng là:', opts: ['$3\\text{ m}$', '$30\\text{ m}$', '$0,3\\text{ m}$', '$300\\text{ m}$'], ans: 0, sol: '$\\lambda = \\frac{c}{f} = \\frac{3\\cdot 10^8}{10^8} = 3\\text{ m}$.' },
        // Lớp 11 - Dao động, Sóng, Điện trường, Dòng điện
        { grade: '11', q: 'Con lắc lò xo có độ cứng $k = 40\\text{ N/m}$ dao động điều hòa biên độ $A = 5\\text{ cm}$. Cơ năng của con lắc bằng:', opts: ['$0,05\\text{ J}$', '$0,5\\text{ J}$', '$500\\text{ J}$', '$0,1\\text{ J}$'], ans: 0, sol: '$W = \\frac{1}{2}kA^2 = 0,5 \\times 40 \\times 0,05^2 = 0,05\\text{ J}$.' },
        { grade: '11', q: 'Một chất điểm dao động điều hòa với phương trình $x = 6\\cos(4\\pi t + \\pi/3)\\text{ (cm)}$. Tốc độ cực đại của chất điểm là:', opts: ['$24\\pi\\text{ cm/s}$', '$6\\pi\\text{ cm/s}$', '$12\\pi\\text{ cm/s}$', '$96\\pi^2\\text{ cm/s}$'], ans: 0, sol: '$v_{\\text{max}} = \\omega A = 4\\pi \\times 6 = 24\\pi\\text{ cm/s}$.' },
        { grade: '11', q: 'Một con lắc đơn chiều dài $\\ell = 1\\text{ m}$ dao động điều hòa tại nơi có $g = \\pi^2\\text{ m/s}^2$. Chu kì dao động của con lắc là:', opts: ['$2\\text{ s}$', '$1\\text{ s}$', '$0,5\\text{ s}$', '$4\\text{ s}$'], ans: 0, sol: '$T = 2\\pi\\sqrt{\\frac{\\ell}{g}} = 2\\pi\\sqrt{\\frac{1}{\\pi^2}} = 2\\text{ s}$.' },
        { grade: '11', q: 'Sóng cơ truyền với tốc độ $v = 2\\text{ m/s}$ và tần số $f = 10\\text{ Hz}$. Bước sóng là:', opts: ['$20\\text{ cm}$', '$5\\text{ cm}$', '$20\\text{ m}$', '$0,05\\text{ m}$'], ans: 0, sol: '$\\lambda = v/f = 2/10 = 0,2\\text{ m} = 20\\text{ cm}$.' },
        { grade: '11', q: 'Trong thí nghiệm Young về giao thoa ánh sáng, $a = 1\\text{ mm}$, $D = 2\\text{ m}$, $\\lambda = 0,5\\,\\mu\\text{m}$. Khoảng vân $i$ là:', opts: ['$1\\text{ mm}$', '$0,5\\text{ mm}$', '$2\\text{ mm}$', '$0,25\\text{ mm}$'], ans: 0, sol: '$i = \\frac{\\lambda D}{a} = \\frac{0,5 \\times 2}{1} = 1\\text{ mm}$.' },
        { grade: '11', q: 'Tụ điện phẳng có điện dung $C = 20\\,\\mu\\text{F}$ được tích điện dưới hiệu điện thế $U = 50\\text{ V}$. Năng lượng điện trường trong tụ bằng:', opts: ['$0,025\\text{ J}$', '$0,05\\text{ J}$', '$10^{-3}\\text{ J}$', '$25\\text{ J}$'], ans: 0, sol: '$W = \\frac{1}{2}CU^2 = 0,5 \\times 20\\cdot 10^{-6} \\times 50^2 = 0,025\\text{ J}$.' },
        { grade: '11', q: 'Nguồn điện có suất điện động $\\mathscr{E} = 12\\text{ V}$, điện trở trong $r = 1\\,\\Omega$ mắc với điện trở ngoài $R = 5\\,\\Omega$. Cường độ dòng điện mạch chính là:', opts: ['$2\\text{ A}$', '$12\\text{ A}$', '$2,4\\text{ A}$', '$0,5\\text{ A}$'], ans: 0, sol: '$I = \\frac{\\mathscr{E}}{R + r} = \\frac{12}{5 + 1} = 2\\text{ A}$.' },
        { grade: '11', q: 'Khi khoảng cách giữa hai điện tích điểm tăng lên $3$ lần thì lực tương tác tĩnh điện giữa chúng sẽ:', opts: ['Giảm đi $9$ lần', 'Giảm đi $3$ lần', 'Tăng lên $9$ lần', 'Tăng lên $3$ lần'], ans: 0, sol: '$F \\propto 1/r^2$ nên khi $r$ tăng $3$ lần thì $F$ giảm $9$ lần.' },
        // Lớp 10 - Động học, Động lực học, Năng lượng, Động lượng
        { grade: '10', q: 'Một vật được ném ngang từ độ cao $h = 20\\text{ m}$ với vận tốc ban đầu $v_0 = 15\\text{ m/s}$ ($g = 10\\text{ m/s}^2$). Tầm bay xa của vật là:', opts: ['$30\\text{ m}$', '$15\\text{ m}$', '$45\\text{ m}$', '$60\\text{ m}$'], ans: 0, sol: '$t = \\sqrt{2h/g} = 2\\text{ s} \\Rightarrow L = v_0 t = 30\\text{ m}$.' },
        { grade: '10', q: 'Một vật rơi tự do từ độ cao $h = 45\\text{ m}$ xuống đất tại nơi có $g = 10\\text{ m/s}^2$. Tốc độ chạm đất của vật là:', opts: ['$30\\text{ m/s}$', '$45\\text{ m/s}$', '$20\\text{ m/s}$', '$15\\text{ m/s}$'], ans: 0, sol: '$v = \\sqrt{2gh} = \\sqrt{2 \\times 10 \\times 45} = 30\\text{ m/s}$.' },
        { grade: '10', q: 'Dưới tác dụng của hợp lực $F = 20\\text{ N}$, một vật khối lượng $m = 4\\text{ kg}$ thu được gia tốc có độ lớn:', opts: ['$5\\text{ m/s}^2$', '$80\\text{ m/s}^2$', '$0,2\\text{ m/s}^2$', '$16\\text{ m/s}^2$'], ans: 0, sol: '$a = F/m = 20/4 = 5\\text{ m/s}^2$.' },
        { grade: '10', q: 'Một vật khối lượng $2\\text{ kg}$ chuyển động với tốc độ $5\\text{ m/s}$ thì có động lượng bằng:', opts: ['$10\\text{ kg.m/s}$', '$25\\text{ kg.m/s}$', '$2,5\\text{ kg.m/s}$', '$50\\text{ kg.m/s}$'], ans: 0, sol: '$p = mv = 2 \\times 5 = 10\\text{ kg.m/s}$.' },
        { grade: '10', q: 'Một động cơ thực hiện công $15\\text{ kJ}$ trong thời gian $30\\text{ s}$. Công suất trung bình của động cơ là:', opts: ['$500\\text{ W}$', '$450\\text{ W}$', '$2000\\text{ W}$', '$50\\text{ W}$'], ans: 0, sol: '$\\mathscr{P} = \\frac{A}{t} = \\frac{15000}{30} = 500\\text{ W}$.' },
        { grade: '10', q: 'Lò xo có độ cứng $k = 100\\text{ N/m}$ bị giãn đoạn $\\Delta l = 4\\text{ cm}$. Độ lớn lực đàn hồi của lò xo bằng:', opts: ['$4\\text{ N}$', '$400\\text{ N}$', '$25\\text{ N}$', '$0,04\\text{ N}$'], ans: 0, sol: '$F_{\\text{đh}} = k|\\Delta l| = 100 \\times 0,04 = 4\\text{ N}$.' },
        // Tổng hợp / HSG / ĐGTD
        { grade: 'tonghop', q: 'Một vệ tinh nhân tạo chuyển động tròn đều quanh Trái Đất ở độ cao bằng bán kính Trái Đất $R$. Biết gia tốc rơi tự do tại mặt đất là $g_0$. Tốc độ dài của vệ tinh bằng:', opts: ['$\\sqrt{\\frac{g_0 R}{2}}$', '$\\sqrt{g_0 R}$', '$\\sqrt{2 g_0 R}$', '$\\frac{1}{2}\\sqrt{g_0 R}$'], ans: 0, sol: 'Bán kính quỹ đạo $r = 2R \\Rightarrow \\frac{GM}{(2R)^2} = \\frac{v^2}{2R} \\Rightarrow v = \\sqrt{\\frac{g_0 R}{2}}$.' },
        { grade: 'tonghop', q: 'Một khối trụ đặc đồng chất lăn không trượt xuống mặt phẳng nghiêng góc $\\alpha$. Gia tốc khối tâm của khối trụ là:', opts: ['$\\frac{2}{3}g\\sin\\alpha$', '$g\\sin\\alpha$', '$\\frac{1}{2}g\\sin\\alpha$', '$\\frac{5}{7}g\\sin\\alpha$'], ans: 0, sol: '$a = \\frac{g\\sin\\alpha}{1 + I/(mR^2)} = \\frac{g\\sin\\alpha}{1 + 0,5} = \\frac{2}{3}g\\sin\\alpha$.' },
        { grade: 'tonghop', q: 'Một động cơ nhiệt Carnot hoạt động giữa nguồn nóng $327^\\circ\\text{C}$ và nguồn lạnh $27^\\circ\\text{C}$. Hiệu suất cực đại của động cơ là:', opts: ['$50\\%$', '$91,7\\%$', '$25\\%$', '$60\\%$'], ans: 0, sol: '$H = 1 - \\frac{T_2}{T_1} = 1 - \\frac{300}{600} = 50\\%$.' },
        { grade: 'tonghop', q: 'Theo thuyết tương đối hẹp Einstein, một hạt chuyển động với tốc độ $v = 0,6c$ có hệ số Lorentz $\\gamma$ bằng:', opts: ['$1,25$', '$0,8$', '$1,67$', '$2,0$'], ans: 0, sol: '$\\gamma = \\frac{1}{\\sqrt{1 - 0,6^2}} = \\frac{1}{0,8} = 1,25$.' }
      ],
      tf: [
        {
          grade: '12',
          stem: 'Một lượng khí lí tưởng xác định chứa trong một xi-lanh kín có pit-tông di chuyển được. Ban đầu khí có áp suất $p_1 = 10^5\\text{ Pa}$, thể tích $V_1 = 4\\text{ lít}$ và nhiệt độ $T_1 = 300\\text{ K}$.',
          items: [
            { text: 'a) Nếu nén đẳng nhiệt khí đến thể tích $V_2 = 2\\text{ lít}$ thì áp suất khí tăng lên $2\\cdot 10^5\\text{ Pa}$.', ans: true },
            { text: 'b) Trong quá trình nén đẳng nhiệt, nội năng của khối khí lí tưởng tăng lên tỉ lệ thuận với áp suất.', ans: false },
            { text: 'c) Nếu đun nóng đẳng áp khí từ $300\\text{ K}$ lên $450\\text{ K}$ thì thể tích khí đạt $6\\text{ lít}$.', ans: true },
            { text: 'd) Tốc độ căn quân phương của các phân tử khí phụ thuộc trực tiếp vào thể tích bình chứa ở cùng nhiệt độ.', ans: false }
          ],
          sol: 'a) Đúng ($p_1 V_1 = p_2 V_2$). b) Sai (Khí lí tưởng đẳng nhiệt có $\\Delta U = 0$). c) Đúng ($V_2 = V_1 \\frac{450}{300} = 6\\text{ lít}$). d) Sai ($v_{\\text{rms}} = \\sqrt{3kT/m}$ chỉ phụ thuộc $T$ và $m$).'
        },
        {
          grade: '12',
          stem: 'Cho một khung dây dẫn phẳng kín hình vuông cạnh $a = 10\\text{ cm}$ gồm $N = 50$ vòng dây đặt trong từ trường đều có vectơ cảm ứng từ $\\vec{B}$ vuông góc với mặt phẳng khung dây. Trong khoảng thời gian $\\Delta t = 0,2\\text{ s}$, cảm ứng từ giảm đều từ $0,6\\text{ T}$ về $0$.',
          items: [
            { text: 'a) Diện tích mỗi vòng dây là $S = 0,01\\text{ m}^2$.', ans: true },
            { text: 'b) Độ biến thiên từ thông qua toàn bộ khung dây có độ lớn là $0,3\\text{ Wb}$.', ans: true },
            { text: 'c) Suất điện động cảm ứng xuất hiện trong khung dây có độ lớn là $1,5\\text{ V}$.', ans: true },
            { text: 'd) Theo định luật Lenz, từ trường cảm ứng do dòng điện trong khung sinh ra sẽ ngược chiều với $\\vec{B}$ ban đầu.', ans: false }
          ],
          sol: 'a) Đúng ($0,1^2 = 0,01\\text{ m}^2$). b) Đúng ($|\\Delta\\Phi| = 50 \\times 0,6 \\times 0,01 = 0,3\\text{ Wb}$). c) Đúng ($|e_c| = 0,3 / 0,2 = 1,5\\text{ V}$). d) Sai (Vì $B$ giảm nên $\\vec{B}_c$ cùng chiều $\\vec{B}$ để chống lại sự giảm).'
        },
        {
          grade: '11',
          stem: 'Một con lắc lò xo nằm ngang gồm vật nhỏ khối lượng $m = 200\\text{ g}$ và lò xo nhẹ có độ cứng $k = 80\\text{ N/m}$ dao động điều hòa với biên độ $A = 5\\text{ cm}$.',
          items: [
            { text: 'a) Tần số góc của dao động là $\\omega = 20\\text{ rad/s}$.', ans: true },
            { text: 'b) Cơ năng dao động của con lắc bằng $0,1\\text{ J}$.', ans: true },
            { text: 'c) Tốc độ của vật khi đi qua vị trí cân bằng là $100\\text{ cm/s}$.', ans: true },
            { text: 'd) Khi vật ở vị trí li độ $x = 3\\text{ cm}$, động năng của vật nhỏ hơn thế năng của lò xo.', ans: false }
          ],
          sol: 'a) Đúng ($\\omega = \\sqrt{80/0,2} = 20\\text{ rad/s}$). b) Đúng ($W = 0,5 \\times 80 \\times 0,05^2 = 0,1\\text{ J}$). c) Đúng ($v_{\\text{max}} = 20 \\times 5 = 100\\text{ cm/s}$). d) Sai ($W_t/W = (3/5)^2 = 0,36 < W_đ/W = 0,64$).'
        },
        {
          grade: '10',
          stem: 'Một ô tô khối lượng $m = 1,5\\text{ tấn}$ bắt đầu khởi hành chuyển động thẳng nhanh dần đều trên đường ngang không ma sát, sau $10\\text{ s}$ đạt tốc độ $72\\text{ km/h}$.',
          items: [
            { text: 'a) Tốc độ của ô tô sau $10\\text{ s}$ đổi ra hệ SI là $20\\text{ m/s}$.', ans: true },
            { text: 'b) Gia tốc của ô tô trong giai đoạn này là $2\\text{ m/s}^2$.', ans: true },
            { text: 'c) Quãng đường ô tô đi được trong $10\\text{ s}$ đầu tiên là $200\\text{ m}$.', ans: false },
            { text: 'd) Công của lực kéo động cơ thực hiện trong $10\\text{ s}$ đầu là $300\\text{ kJ}$.', ans: true }
          ],
          sol: 'a) Đúng ($72/3,6 = 20\\text{ m/s}$). b) Đúng ($a = 20/10 = 2\\text{ m/s}^2$). c) Sai ($s = 0,5 \\times 2 \\times 10^2 = 100\\text{ m}$). d) Đúng ($A = \\Delta W_đ = 0,5 \\times 1500 \\times 20^2 = 300\\,000\\text{ J} = 300\\text{ kJ}$).'
        },
        {
          grade: 'tonghop',
          stem: 'Đồng vị phóng xạ $^{210}_{84}\\text{Po}$ phân rã $\\alpha$ tạo thành hạt nhân con X bền với chu kì bán rã $T = 138\\text{ ngày}$. Ban đầu có một mẫu nguyên chất khối lượng $21\\text{ g}$.',
          items: [
            { text: 'a) Hạt nhân con X tạo thành là đồng vị chì $^{206}_{82}\\text{Pb}$.', ans: true },
            { text: 'b) Hằng số phóng xạ của $^{210}_{84}\\text{Po}$ là $\\lambda \\approx 5,81\\cdot 10^{-8}\\text{ s}^{-1}$.', ans: true },
            { text: 'c) Sau $276\\text{ ngày}$, khối lượng $^{210}_{84}\\text{Po}$ còn lại trong mẫu là $5,25\\text{ g}$.', ans: true },
            { text: 'd) Khối lượng hạt nhân con X tạo thành sau $276\\text{ ngày}$ đúng bằng $15,75\\text{ g}$.', ans: false }
          ],
          sol: 'a) Đúng. b) Đúng ($\\ln 2 / (138 \\times 86400)$). c) Đúng ($21 \\times 2^{-2} = 5,25\\text{ g}$). d) Sai ($m_{\\text{Pb}} = 15,75 \\times \\frac{206}{210} = 15,45\\text{ g}$).'
        }
      ],
      short: [
        { grade: '12', q: 'Một ấm điện công suất $1000\\text{ W}$ đun sôi $1,5\\text{ kg}$ nước từ $20^\\circ\\text{C}$ lên $100^\\circ\\text{C}$ ($c = 4200\\text{ J/kg.K}$, hiệu suất $80\\%$). Thời gian đun là bao nhiêu giây?', ans: '630', sol: '$t = \\frac{mc\\Delta T}{H \\cdot P} = \\frac{1,5 \\times 4200 \\times 80}{0,8 \\times 1000} = 630\\text{ s}$.' },
        { grade: '12', q: 'Khối khí trong bình kín ở $27^\\circ\\text{C}$ có áp suất $1,5\\text{ atm}$. Đun nóng đẳng tích đến $127^\\circ\\text{C}$ thì áp suất khí trong bình là bao nhiêu $\\text{atm}$?', ans: '2', sol: '$p_2 = p_1 \\frac{T_2}{T_1} = 1,5 \\times \\frac{400}{300} = 2\\text{ atm}$.' },
        { grade: '12', q: 'Thanh kim loại dài $l = 0,5\\text{ m}$ chuyển động thẳng đều tốc độ $v = 4\\text{ m/s}$ vuông góc với từ trường đều $B = 0,4\\text{ T}$. Độ lớn suất điện động cảm ứng xuất hiện ở hai đầu thanh là bao nhiêu Volt?', ans: '0.8', sol: '$|e_c| = B l v = 0,4 \\times 0,5 \\times 4 = 0,8\\text{ V}$.' },
        { grade: '12', q: 'Mẫu gỗ cổ có độ phóng xạ bằng $12,5\\%$ độ phóng xạ của mẫu gỗ tươi cùng khối lượng ($T = 5730\\text{ năm}$). Tuổi của mẫu gỗ cổ là bao nhiêu năm?', ans: '17190', sol: '$\\frac{H}{H_0} = 2^{-3} \\Rightarrow t = 3 \\times 5730 = 17190\\text{ năm}$.' },
        { grade: '11', q: 'Vật dao động điều hòa chu kì $T = 1,2\\text{ s}$. Thời gian ngắn nhất vật đi từ vị trí cân bằng $x = 0$ đến vị trí $x = A/2$ là bao nhiêu giây?', ans: '0.1', sol: '$\\Delta t = \\frac{T}{12} = \\frac{1,2}{12} = 0,1\\text{ s}$.' },
        { grade: '11', q: 'Trên sợi dây dài $1,2\\text{ m}$ hai đầu cố định đang có sóng dừng với $3$ bó sóng. Bước sóng trên dây là bao nhiêu mét?', ans: '0.8', sol: '$\\ell = 3\\frac{\\lambda}{2} \\Rightarrow \\lambda = \\frac{2 \\times 1,2}{3} = 0,8\\text{ m}$.' },
        { grade: '10', q: 'Ném một vật từ mặt đất với tốc độ $v_0 = 20\\text{ m/s}$ hợp với phương ngang góc $\\alpha = 30^\\circ$ ($g = 10\\text{ m/s}^2$). Độ cao cực đại vật đạt được là bao nhiêu mét?', ans: '5', sol: '$H_{\\text{max}} = \\frac{v_0^2 \\sin^2 30^\\circ}{2g} = \\frac{400 \\times 0,25}{20} = 5\\text{ m}$.' },
        { grade: 'tonghop', q: 'Mạch RLC nối tiếp có $R = 50\\,\\Omega$, $Z_L = 100\\,\\Omega$, $Z_C = 100\\,\\Omega$, điện áp hiệu dụng $U = 100\\text{ V}$. Công suất tiêu thụ của mạch bằng bao nhiêu Watt?', ans: '200', sol: 'Cộng hưởng điện $Z = R = 50\\,\\Omega \\Rightarrow P = \\frac{U^2}{R} = \\frac{100^2}{50} = 200\\text{ W}$.' }
      ]
    };

    // Danh sách đề cũ chưa được xác minh; không dùng để hiển thị hoặc tạo liên kết.
    const examBlueprints = [
      // === NHÓM 1: 36 ĐỀ THPT QUỐC GIA & SỞ GD&ĐT ===
      { category: 'thptqg', grade: '12', title: 'Đề Tham Khảo Tốt Nghiệp THPT 2026 - Môn Vật Lí (Cấu Trúc Mới Bộ GD&ĐT)', duration: 50, tag: 'Minh Họa 2026' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Chính Thức Tốt Nghiệp THPT Quốc Gia 2025 (Mã đề 201)', duration: 50, tag: 'Chính Thức 2025' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Chính Thức Tốt Nghiệp THPT Quốc Gia 2025 (Mã đề 202)', duration: 50, tag: 'Chính Thức 2025' },
      { category: 'thptqg', grade: '12', title: 'Đề Tham Khảo Tốt Nghiệp THPT 2025 - Môn Vật Lí (Bộ GD&ĐT)', duration: 50, tag: 'Minh Họa 2025' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Chính Thức Tốt Nghiệp THPT Quốc Gia 2024 (Mã đề 201)', duration: 50, tag: 'Chính Thức 2024' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Chính Thức Tốt Nghiệp THPT Quốc Gia 2024 (Mã đề 204)', duration: 50, tag: 'Chính Thức 2024' },
      { category: 'thptqg', grade: '12', title: 'Đề Minh Họa Tốt Nghiệp THPT Quốc Gia 2024 - Bộ GD&ĐT', duration: 50, tag: 'Minh Họa 2024' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Chính Thức Tốt Nghiệp THPT Quốc Gia 2023 (Mã đề 201)', duration: 50, tag: 'Chính Thức 2023' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Chính Thức Tốt Nghiệp THPT Quốc Gia 2023 (Mã đề 203)', duration: 50, tag: 'Chính Thức 2023' },
      { category: 'thptqg', grade: '12', title: 'Đề Minh Họa Tốt Nghiệp THPT Quốc Gia 2023 - Bộ GD&ĐT', duration: 50, tag: 'Minh Họa 2023' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Chính Thức Tốt Nghiệp THPT Quốc Gia 2022 (Mã đề 201)', duration: 50, tag: 'Chính Thức 2022' },
      { category: 'thptqg', grade: '12', title: 'Đề Minh Họa Tốt Nghiệp THPT Quốc Gia 2022 - Bộ GD&ĐT', duration: 50, tag: 'Minh Họa 2022' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Chính Thức Tốt Nghiệp THPT Quốc Gia 2021 (Đợt 1)', duration: 50, tag: 'Chính Thức 2021' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Chính Thức Tốt Nghiệp THPT Quốc Gia 2021 (Đợt 2)', duration: 50, tag: 'Chính Thức 2021' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Chính Thức Tốt Nghiệp THPT Quốc Gia 2020 (Đợt 1)', duration: 50, tag: 'Chính Thức 2020' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Chính Thức THPT Quốc Gia 2019 - Bộ GD&ĐT', duration: 50, tag: 'Chính Thức 2019' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Chính Thức THPT Quốc Gia 2018 - Bộ GD&ĐT', duration: 50, tag: 'Chính Thức 2018' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Chính Thức THPT Quốc Gia 2017 - Bộ GD&ĐT', duration: 50, tag: 'Chính Thức 2017' },
      { category: 'thptqg', grade: '12', title: 'Đề Khảo Sát Chất Lượng Lớp 12 Sở GD&ĐT Hà Nội (Lần 1 - 2025)', duration: 50, tag: 'Sở GD Hà Nội' },
      { category: 'thptqg', grade: '12', title: 'Đề Khảo Sát Chất Lượng Lớp 12 Sở GD&ĐT Hà Nội (Lần 2 - 2025)', duration: 50, tag: 'Sở GD Hà Nội' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Thử Tốt Nghiệp THPT Sở GD&ĐT TP. Hồ Chí Minh (2025)', duration: 50, tag: 'Sở GD TP.HCM' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Thử Tốt Nghiệp THPT Liên Trường THPT Nghệ An (Lần 1)', duration: 50, tag: 'Sở GD Nghệ An' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Thử Tốt Nghiệp THPT Liên Trường THPT Nghệ An (Lần 2)', duration: 50, tag: 'Sở GD Nghệ An' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Thử Tốt Nghiệp THPT Sở GD&ĐT Hà Tĩnh (2025)', duration: 50, tag: 'Sở GD Hà Tĩnh' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Thử Tốt Nghiệp THPT Sở GD&ĐT Nam Định (2025)', duration: 50, tag: 'Sở GD Nam Định' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Thử Tốt Nghiệp THPT Sở GD&ĐT Thanh Hóa (2025)', duration: 50, tag: 'Sở GD Thanh Hóa' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Thử Tốt Nghiệp THPT Sở GD&ĐT Hải Phòng (2025)', duration: 50, tag: 'Sở GD Hải Phòng' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Thử Tốt Nghiệp THPT Sở GD&ĐT Bắc Ninh (2025)', duration: 50, tag: 'Sở GD Bắc Ninh' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Thử Tốt Nghiệp THPT Sở GD&ĐT Vĩnh Phúc (2025)', duration: 50, tag: 'Sở GD Vĩnh Phúc' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Thử Tốt Nghiệp THPT Sở GD&ĐT Thái Bình (2025)', duration: 50, tag: 'Sở GD Thái Bình' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Thử Tốt Nghiệp THPT Sở GD&ĐT Hải Dương (2025)', duration: 50, tag: 'Sở GD Hải Dương' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Thử Tốt Nghiệp THPT Sở GD&ĐT Đà Nẵng (2025)', duration: 50, tag: 'Sở GD Đà Nẵng' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Thử Tốt Nghiệp THPT Sở GD&ĐT Thừa Thiên Huế (2025)', duration: 50, tag: 'Sở GD Huế' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Thử Tốt Nghiệp THPT Sở GD&ĐT Bình Dương (2025)', duration: 50, tag: 'Sở GD Bình Dương' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Thử Tốt Nghiệp THPT Sở GD&ĐT Đồng Nai (2025)', duration: 50, tag: 'Sở GD Đồng Nai' },
      { category: 'thptqg', grade: '12', title: 'Đề Thi Thử Tốt Nghiệp THPT Sở GD&ĐT Cần Thơ (2025)', duration: 50, tag: 'Sở GD Cần Thơ' },

      // === NHÓM 2: 36 ĐỀ HỌC KÌ / GIỮA KÌ TRƯỜNG CHUYÊN & TRỌNG ĐIỂM (LỚP 10, 11, 12 KNTT) ===
      { category: 'hocky', grade: '12', title: 'Đề Kiểm Tra Học Kì 1 Vật Lí 12 (KNTT) - THPT Chuyên Hà Nội - Amsterdam', duration: 50, tag: 'Chuyên Ams • 12' },
      { category: 'hocky', grade: '12', title: 'Đề Kiểm Tra Học Kì 2 Vật Lí 12 (KNTT) - THPT Chuyên Hà Nội - Amsterdam', duration: 50, tag: 'Chuyên Ams • 12' },
      { category: 'hocky', grade: '11', title: 'Đề Kiểm Tra Học Kì 1 Vật Lí 11 (KNTT) - THPT Chuyên Hà Nội - Amsterdam', duration: 50, tag: 'Chuyên Ams • 11' },
      { category: 'hocky', grade: '10', title: 'Đề Kiểm Tra Học Kì 1 Vật Lí 10 (KNTT) - THPT Chuyên Hà Nội - Amsterdam', duration: 50, tag: 'Chuyên Ams • 10' },
      { category: 'hocky', grade: '12', title: 'Đề Thi Học Kì 1 Vật Lí 12 (KNTT) - THPT Chuyên Lê Hồng Phong (TP.HCM)', duration: 50, tag: 'Chuyên LHP • 12' },
      { category: 'hocky', grade: '12', title: 'Đề Thi Học Kì 2 Vật Lí 12 (KNTT) - THPT Chuyên Lê Hồng Phong (TP.HCM)', duration: 50, tag: 'Chuyên LHP • 12' },
      { category: 'hocky', grade: '11', title: 'Đề Thi Học Kì 2 Vật Lí 11 (KNTT) - THPT Chuyên Lê Hồng Phong (TP.HCM)', duration: 50, tag: 'Chuyên LHP • 11' },
      { category: 'hocky', grade: '10', title: 'Đề Thi Học Kì 2 Vật Lí 10 (KNTT) - THPT Chuyên Lê Hồng Phong (TP.HCM)', duration: 50, tag: 'Chuyên LHP • 10' },
      { category: 'hocky', grade: '12', title: 'Đề Thi Học Kì 1 Vật Lí 12 - THPT Chuyên Khoa Học Tự Nhiên (ĐHQGHN)', duration: 50, tag: 'Chuyên KHTN • 12' },
      { category: 'hocky', grade: '11', title: 'Đề Thi Học Kì 2 Vật Lí 11 - THPT Chuyên Khoa Học Tự Nhiên (ĐHQGHN)', duration: 50, tag: 'Chuyên KHTN • 11' },
      { category: 'hocky', grade: '10', title: 'Đề Thi Học Kì 1 Vật Lí 10 - THPT Chuyên Khoa Học Tự Nhiên (ĐHQGHN)', duration: 50, tag: 'Chuyên KHTN • 10' },
      { category: 'hocky', grade: '12', title: 'Đề Thi Học Kì 1 Vật Lí 12 (KNTT) - THPT Chuyên Đại Học Sư Phạm Hà Nội', duration: 50, tag: 'Chuyên SP • 12' },
      { category: 'hocky', grade: '11', title: 'Đề Thi Học Kì 1 Vật Lí 11 (KNTT) - THPT Chuyên Đại Học Sư Phạm Hà Nội', duration: 50, tag: 'Chuyên SP • 11' },
      { category: 'hocky', grade: '12', title: 'Đề Thi Học Kì 1 Vật Lí 12 (KNTT) - THPT Chuyên Phan Bội Châu (Nghệ An)', duration: 50, tag: 'Chuyên PBC • 12' },
      { category: 'hocky', grade: '11', title: 'Đề Thi Học Kì 2 Vật Lí 11 (KNTT) - THPT Chuyên Phan Bội Châu (Nghệ An)', duration: 50, tag: 'Chuyên PBC • 11' },
      { category: 'hocky', grade: '12', title: 'Đề Thi Học Kì 1 Vật Lí 12 (KNTT) - THPT Chuyên Lam Sơn (Thanh Hóa)', duration: 50, tag: 'Chuyên Lam Sơn • 12' },
      { category: 'hocky', grade: '10', title: 'Đề Thi Học Kì 1 Vật Lí 10 (KNTT) - THPT Chuyên Lam Sơn (Thanh Hóa)', duration: 50, tag: 'Chuyên Lam Sơn • 10' },
      { category: 'hocky', grade: '12', title: 'Đề Thi Học Kì 1 Vật Lí 12 (KNTT) - THPT Chuyên Quốc Học Huế', duration: 50, tag: 'Quốc Học Huế • 12' },
      { category: 'hocky', grade: '11', title: 'Đề Thi Học Kì 1 Vật Lí 11 (KNTT) - THPT Chuyên Quốc Học Huế', duration: 50, tag: 'Quốc Học Huế • 11' },
      { category: 'hocky', grade: '12', title: 'Đề Thi Học Kì 1 Vật Lí 12 (KNTT) - THPT Chuyên Lê Quý Đôn (Đà Nẵng)', duration: 50, tag: 'Lê Quý Đôn ĐN • 12' },
      { category: 'hocky', grade: '10', title: 'Đề Thi Học Kì 2 Vật Lí 10 (KNTT) - THPT Chuyên Lê Quý Đôn (Đà Nẵng)', duration: 50, tag: 'Lê Quý Đôn ĐN • 10' },
      { category: 'hocky', grade: '12', title: 'Đề Thi Học Kì 1 Vật Lí 12 (KNTT) - THPT Chuyên Hùng Vương (Bình Dương)', duration: 50, tag: 'Hùng Vương BD • 12' },
      { category: 'hocky', grade: '11', title: 'Đề Thi Học Kì 2 Vật Lí 11 (KNTT) - THPT Chuyên Hùng Vương (Bình Dương)', duration: 50, tag: 'Hùng Vương BD • 11' },
      { category: 'hocky', grade: '12', title: 'Đề Thi Học Kì 1 Vật Lí 12 (KNTT) - THPT Chuyên Trần Đại Nghĩa (TP.HCM)', duration: 50, tag: 'Trần Đại Nghĩa • 12' },
      { category: 'hocky', grade: '12', title: 'Đề Thi Học Kì 1 Vật Lí 12 (KNTT) - THPT Nguyễn Thượng Hiền (TP.HCM)', duration: 50, tag: 'Nguyễn Thượng Hiền' },
      { category: 'hocky', grade: '11', title: 'Đề Thi Học Kì 1 Vật Lí 11 (KNTT) - THPT Nguyễn Thượng Hiền (TP.HCM)', duration: 50, tag: 'Nguyễn Thượng Hiền' },
      { category: 'hocky', grade: '12', title: 'Đề Thi Học Kì 1 Vật Lí 12 (KNTT) - THPT Chu Văn An (Hà Nội)', duration: 50, tag: 'Chu Văn An HN' },
      { category: 'hocky', grade: '10', title: 'Đề Thi Học Kì 1 Vật Lí 10 (KNTT) - THPT Chu Văn An (Hà Nội)', duration: 50, tag: 'Chu Văn An HN' },
      { category: 'hocky', grade: '12', title: 'Đề Thi Học Kì 1 Vật Lí 12 (KNTT) - THPT Chuyên Hạ Long (Quảng Ninh)', duration: 50, tag: 'Chuyên Hạ Long' },
      { category: 'hocky', grade: '12', title: 'Đề Thi Học Kì 1 Vật Lí 12 (KNTT) - THPT Chuyên Thái Nguyên', duration: 50, tag: 'Chuyên Thái Nguyên' },
      { category: 'hocky', grade: '11', title: 'Đề Thi Giữa Kì 1 Vật Lí 11 (KNTT) - THPT Chuyên Bắc Giang', duration: 45, tag: 'Giữa Kì 1 • 11' },
      { category: 'hocky', grade: '12', title: 'Đề Thi Giữa Kì 1 Vật Lí 12 (KNTT) - THPT Chuyên Biên Hòa (Hà Nam)', duration: 45, tag: 'Giữa Kì 1 • 12' },
      { category: 'hocky', grade: '12', title: 'Đề Thi Giữa Kì 2 Vật Lí 12 (KNTT) - THPT Chuyên Lê Hồng Phong (Nam Định)', duration: 45, tag: 'Giữa Kì 2 • 12' },
      { category: 'hocky', grade: '10', title: 'Đề Thi Giữa Kì 1 Vật Lí 10 (KNTT) - THPT Chuyên Vĩnh Phúc', duration: 45, tag: 'Giữa Kì 1 • 10' },
      { category: 'hocky', grade: '11', title: 'Đề Thi Giữa Kì 2 Vật Lí 11 (KNTT) - THPT Chuyên Lương Thế Vinh (Đồng Nai)', duration: 45, tag: 'Giữa Kì 2 • 11' },
      { category: 'hocky', grade: '12', title: 'Đề Thi Học Kì 2 Vật Lí 12 (KNTT) - THPT Chuyên Lý Tự Trọng (Cần Thơ)', duration: 50, tag: 'Lý Tự Trọng CT' },

      // === NHÓM 3: 36 ĐỀ ĐGTD, ĐGNL, HSG CÁC CẤP & VẬT LÍ ĐẠI CƯƠNG ===
      { category: 'hsg', grade: 'tonghop', title: 'Đề Thi Đánh Giá Tư Duy (TSA) ĐH Bách Khoa Hà Nội - Tư Duy Khoa Học (Đề 01)', duration: 60, tag: 'ĐGTD Bách Khoa' },
      { category: 'hsg', grade: 'tonghop', title: 'Đề Thi Đánh Giá Tư Duy (TSA) ĐH Bách Khoa Hà Nội - Tư Duy Khoa Học (Đề 02)', duration: 60, tag: 'ĐGTD Bách Khoa' },
      { category: 'hsg', grade: 'tonghop', title: 'Đề Thi Đánh Giá Tư Duy (TSA) ĐH Bách Khoa Hà Nội - Tư Duy Khoa Học (Đề 03)', duration: 60, tag: 'ĐGTD Bách Khoa' },
      { category: 'hsg', grade: 'tonghop', title: 'Đề Thi Đánh Giá Tư Duy (TSA) ĐH Bách Khoa Hà Nội - Tư Duy Khoa Học (Đề 04)', duration: 60, tag: 'ĐGTD Bách Khoa' },
      { category: 'hsg', grade: 'tonghop', title: 'Đề Thi Đánh Giá Năng Lực (HSA) ĐHQG Hà Nội - Phần Khoa Học Vật Lí (Đề 01)', duration: 60, tag: 'HSA ĐHQGHN' },
      { category: 'hsg', grade: 'tonghop', title: 'Đề Thi Đánh Giá Năng Lực (HSA) ĐHQG Hà Nội - Phần Khoa Học Vật Lí (Đề 02)', duration: 60, tag: 'HSA ĐHQGHN' },
      { category: 'hsg', grade: 'tonghop', title: 'Đề Thi Đánh Giá Năng Lực (HSA) ĐHQG Hà Nội - Phần Khoa Học Vật Lí (Đề 03)', duration: 60, tag: 'HSA ĐHQGHN' },
      { category: 'hsg', grade: 'tonghop', title: 'Đề Thi Đánh Giá Năng Lực ĐHQG TP.HCM - Giải Quyết Vấn Đề Vật Lí (Đợt 1)', duration: 60, tag: 'ĐGNL TP.HCM' },
      { category: 'hsg', grade: 'tonghop', title: 'Đề Thi Đánh Giá Năng Lực ĐHQG TP.HCM - Giải Quyết Vấn Đề Vật Lí (Đợt 2)', duration: 60, tag: 'ĐGNL TP.HCM' },
      { category: 'hsg', grade: 'tonghop', title: 'Đề Thi Đánh Giá Năng Lực ĐH Sư Phạm Hà Nội (SPT) - Môn Vật Lí', duration: 60, tag: 'ĐGNL ĐHSP HN' },
      { category: 'hsg', grade: 'tonghop', title: 'Đề Thi Đánh Giá Năng Lực Bộ Công An - Phần Khoa Học Tự Nhiên Vật Lí', duration: 60, tag: 'ĐGNL Bộ Công An' },
      { category: 'hsg', grade: '12', title: 'Đề Thi Chọn Học Sinh Giỏi Quốc Gia (VOPhO) - Vòng 1 (Phần Cơ - Nhiệt)', duration: 90, tag: 'HSG Quốc Gia' },
      { category: 'hsg', grade: '12', title: 'Đề Thi Chọn Học Sinh Giỏi Quốc Gia (VOPhO) - Vòng 2 (Phần Điện - Quang)', duration: 90, tag: 'HSG Quốc Gia' },
      { category: 'hsg', grade: '12', title: 'Đề Thi Chọn Học Sinh Giỏi Vật Lí 12 Thành Phố Hà Nội (2025)', duration: 90, tag: 'HSG TP. Hà Nội' },
      { category: 'hsg', grade: '12', title: 'Đề Thi Chọn Học Sinh Giỏi Vật Lí 12 Thành Phố Hồ Chí Minh (2025)', duration: 90, tag: 'HSG TP.HCM' },
      { category: 'hsg', grade: '12', title: 'Đề Thi Chọn Học Sinh Giỏi Vật Lí 12 Tỉnh Nghệ An (Bảng A)', duration: 90, tag: 'HSG Nghệ An' },
      { category: 'hsg', grade: '12', title: 'Đề Thi Chọn Học Sinh Giỏi Vật Lí 12 Tỉnh Thanh Hóa (2025)', duration: 90, tag: 'HSG Thanh Hóa' },
      { category: 'hsg', grade: '12', title: 'Đề Thi Chọn Học Sinh Giỏi Vật Lí 12 Tỉnh Hà Tĩnh (2025)', duration: 90, tag: 'HSG Hà Tĩnh' },
      { category: 'hsg', grade: '12', title: 'Đề Thi Chọn Học Sinh Giỏi Vật Lí 12 Tỉnh Nam Định (2025)', duration: 90, tag: 'HSG Nam Định' },
      { category: 'hsg', grade: '12', title: 'Đề Thi Chọn Học Sinh Giỏi Vật Lí 12 Thành Phố Hải Phòng (2025)', duration: 90, tag: 'HSG Hải Phòng' },
      { category: 'hsg', grade: '12', title: 'Đề Thi Chọn Học Sinh Giỏi Vật Lí 12 Tỉnh Bắc Ninh (2025)', duration: 90, tag: 'HSG Bắc Ninh' },
      { category: 'hsg', grade: '12', title: 'Đề Thi Chọn Học Sinh Giỏi Vật Lí 12 Tỉnh Vĩnh Phúc (2025)', duration: 90, tag: 'HSG Vĩnh Phúc' },
      { category: 'hsg', grade: '12', title: 'Đề Thi Chọn Học Sinh Giỏi Vật Lí 12 Thành Phố Đà Nẵng (2025)', duration: 90, tag: 'HSG Đà Nẵng' },
      { category: 'hsg', grade: '11', title: 'Đề Thi Olympic Truyền Thống 30/4 - Môn Vật Lí Lớp 11', duration: 90, tag: 'Olympic 30/4 • 11' },
      { category: 'hsg', grade: '10', title: 'Đề Thi Olympic Truyền Thống 30/4 - Môn Vật Lí Lớp 10', duration: 90, tag: 'Olympic 30/4 • 10' },
      { category: 'hsg', grade: '11', title: 'Đề Thi Trại Hè Hùng Vương - Môn Vật Lí Lớp 11 (Các Trường Chuyên)', duration: 90, tag: 'Trại Hè Hùng Vương' },
      { category: 'hsg', grade: '10', title: 'Đề Thi Trại Hè Hùng Vương - Môn Vật Lí Lớp 10 (Các Trường Chuyên)', duration: 90, tag: 'Trại Hè Hùng Vương' },
      { category: 'hsg', grade: '11', title: 'Đề Thi Chọn HSG Duyên Hải & Đồng Bằng Bắc Bộ - Vật Lí 11', duration: 90, tag: 'Duyên Hải Bắc Bộ' },
      { category: 'hsg', grade: '10', title: 'Đề Thi Chọn HSG Duyên Hải & Đồng Bằng Bắc Bộ - Vật Lí 10', duration: 90, tag: 'Duyên Hải Bắc Bộ' },
      { category: 'hsg', grade: 'tonghop', title: 'Đề Thi Olympic Vật Lí Sinh Viên Toàn Quốc - Phần Trắc Nghiệm', duration: 60, tag: 'Olympic Sinh Viên' },
      { category: 'hsg', grade: 'tonghop', title: 'Đề Thi Kết Thúc Học Phần Vật Lí Đại Cương 1 (Cơ - Nhiệt) ĐHBK Hà Nội', duration: 60, tag: 'Vật Lí ĐC 1 • ĐHBK' },
      { category: 'hsg', grade: 'tonghop', title: 'Đề Thi Kết Thúc Học Phần Vật Lí Đại Cương 2 (Điện - Từ) ĐHBK Hà Nội', duration: 60, tag: 'Vật Lí ĐC 2 • ĐHBK' },
      { category: 'hsg', grade: 'tonghop', title: 'Đề Thi Kết Thúc Học Phần Vật Lí Đại Cương 3 (Quang - Lượng Tử) ĐHBK', duration: 60, tag: 'Vật Lí ĐC 3 • ĐHBK' },
      { category: 'hsg', grade: 'tonghop', title: 'Đề Thi Cuối Kì Vật Lí Đại Cương - Trường ĐH Khoa Học Tự Nhiên ĐHQGHN', duration: 60, tag: 'Vật Lí ĐC • KHTN' },
      { category: 'hsg', grade: 'tonghop', title: 'Đề Thi Cuối Kì Vật Lí Đại Cương - Trường ĐH Bách Khoa ĐHQG TP.HCM', duration: 60, tag: 'Vật Lí ĐC • HCMUT' },
      { category: 'hsg', grade: 'tonghop', title: 'Đề Thi Tuyển Chọn Đội Tuyển Olympic Vật Lí Châu Á (APhO) Việt Nam', duration: 90, tag: 'APhO Việt Nam' }
    ];

    const examGroups = [
      { category: 'thptqg', prefix: 'TN', grade: '12', duration: 50, tag: 'Tốt nghiệp', titlePrefix: 'Đề tốt nghiệp THPT môn Vật lí', search: 'đề tốt nghiệp THPT môn Vật lí' },
      { category: 'hocky', prefix: 'HK', grade: '12', duration: 60, tag: 'Học kì', titlePrefix: 'Đề kiểm tra học kì môn Vật lí', search: 'đề thi học kì môn Vật lí' },
      { category: 'dgnl', prefix: 'DGNL', grade: 'tonghop', duration: 60, tag: 'Đánh giá năng lực', titlePrefix: 'Đề đánh giá năng lực tư duy Vật lí', search: 'đề đánh giá năng lực Vật lí' },
      { category: 'ontn', prefix: 'OTTN', grade: '12', duration: 50, tag: 'Ôn thi tốt nghiệp', titlePrefix: 'Đề ôn thi tốt nghiệp THPT môn Vật lí', search: 'đề ôn thi tốt nghiệp THPT Vật lí' }
    ];

    const generatedExams = examGroups.flatMap(group =>
      Array.from({ length: 50 }, (_, index) => {
        const number = index + 1;
        return {
          id: `exam-${group.category}-${String(number).padStart(2, '0')}`,
          code: `${group.prefix}-${String(number).padStart(3, '0')}`,
          category: group.category,
          grade: group.grade,
          title: `${group.titlePrefix} - Mã đề luyện tập ${String(number).padStart(2, '0')}`,
          source: 'Bộ đề luyện tập PhysicaBook',
          search: `${group.search} mã đề ${number}`,
          duration: group.duration,
          questionsCount: 28,
          tag: `${group.tag} • ${String(number).padStart(2, '0')}`
        };
      })
    );

    const examsData = generatedExams.map(exam => ({
      ...exam,
      url: `https://www.google.com/search?q=${encodeURIComponent(`site:thuvienvatly.com ${exam.search}`)}`
    }));

    function buildExamPaper(exam) {
      // Rotate each question pool so a paper does not repeat a question when the pool is large enough.
      const seedBase = [...exam.id].reduce((seed, char) => seed + char.charCodeAt(0), 0) * 17 + 7;
      const pickItems = (pool, count, preferredGrade) => {
        const prioritized = [
          ...pool.filter(item => item.grade === preferredGrade),
          ...pool.filter(item => item.grade !== preferredGrade)
        ];
        const offset = seedBase % prioritized.length;
        return Array.from({ length: count }, (_, i) => prioritized[(offset + i) % prioritized.length]);
      };

      const targetGrade = exam.grade || '12';
      return {
        mcq: pickItems(questionBank.mcq, 18, targetGrade),
        tf: pickItems(questionBank.tf, 4, targetGrade),
        short: pickItems(questionBank.short, 6, targetGrade)
      };
    }

    // -------------------------------------------------------------------------
    // 3. STATE MANAGEMENT & LOCALSTORAGE PERSISTENCE
    // -------------------------------------------------------------------------
    const STORAGE_KEY = 'physicabook_progress_v2';
    let savedData = {};
    try {
      savedData = JSON.parse(localStorage.getItem(STORAGE_KEY) || '{}');
    } catch (e) { savedData = {}; }

    let appState = {
      currentChapterId: savedData.currentChapterId || 'vl12-c1',
      currentSubTab: 'theory',
      gradeFilter: 'all',
      chapterSearch: '',
      answeredQuestions: new Set(),
      completedExams: new Set(savedData.completedExams || []),
      tutorDocuments: [],
      xp: savedData.xp || 1450,
      streak: savedData.streak || 12,
      hearts: savedData.hearts || 5,
      completedChapters: new Set(savedData.completedChapters || ['vl12-c1', 'vl12-c2']),
      activeLab: 'projectile',
      labPlaying: true,
      activeExam: null,
      activeExamPaper: null,
      examSubmitted: false,
      examCategory: 'all',
      examGrade: 'all',
      examSearch: '',
      examPage: 1,
      examsPerPage: 12,
      examTimerInterval: null
    };

    function saveProgress() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify({
          currentChapterId: appState.currentChapterId,
          xp: appState.xp,
          streak: appState.streak,
          hearts: appState.hearts,
          completedChapters: Array.from(appState.completedChapters),
          completedExams: Array.from(appState.completedExams)
        }));
      } catch (e) {}
    }

    function renderMath(el = document.body) {
      if (window.renderMathInElement) {
        renderMathInElement(el, {
          delimiters: [
            { left: '$$', right: '$$', display: true },
            { left: '$', right: '$', display: false }
          ],
          throwOnError: false,
          strict: 'ignore'
        });
      }
    }

    function showToast(title, msg, icon = '⚡') {
      const box = document.getElementById('toastBox');
      document.getElementById('toastTitle').textContent = title;
      document.getElementById('toastMsg').textContent = msg;
      document.getElementById('toastIcon').textContent = icon;
      box.classList.remove('hidden');
      clearTimeout(window.toastTimeout);
      window.toastTimeout = setTimeout(() => box.classList.add('hidden'), 3500);
    }

    function updateGamificationUI() {
      document.getElementById('stat-xp').textContent = appState.xp;
      document.getElementById('stat-streak').textContent = appState.streak;
      document.getElementById('stat-hearts').textContent = appState.hearts;
      const pct = Math.round((appState.completedChapters.size / curriculumData.length) * 100);
      document.getElementById('overallProgressText').textContent = `${pct}% (${appState.completedChapters.size}/${curriculumData.length})`;
      document.getElementById('overallProgressBar').style.width = `${pct}%`;
      saveProgress();
    }

    function toggleDarkMode() {
      const html = document.documentElement;
      html.classList.toggle('dark');
      const isDark = html.classList.contains('dark');
      document.getElementById('themeIcon').className = isDark ? 'fas fa-sun' : 'fas fa-moon';
      showToast(isDark ? 'Chế độ Bảng Đen Vật Lí' : 'Chế độ Trang Sách Giấy Kem', 'Đã cập nhật giao diện đọc sách.', isDark ? '🌙' : '📖');
    }

    function switchMainTab(tabId) {
      ['book', 'lab', 'exams', 'tutor'].forEach(t => {
        const viewEl = document.getElementById(`view-${t}`);
        if (viewEl) viewEl.classList.add('hidden');

        const navBtn = document.getElementById(`nav-${t}`);
        if (navBtn) {
          navBtn.className = 'main-nav-btn px-4 py-2 rounded-xl text-sm font-semibold flex items-center gap-2 text-slate-600 dark:text-slate-300 hover:text-blue-900';
        }
        const mNavBtn = document.getElementById(`m-nav-${t}`);
        if (mNavBtn) {
          mNavBtn.className = 'flex-1 py-1.5 rounded-lg text-xs font-semibold text-slate-600 dark:text-slate-300';
        }
      });

      const activeView = document.getElementById(`view-${tabId}`);
      if (activeView) activeView.classList.remove('hidden');

      const activeNav = document.getElementById(`nav-${tabId}`);
      if (activeNav) {
        activeNav.className = 'main-nav-btn px-4 py-2 rounded-xl text-sm font-bold flex items-center gap-2 bg-white dark:bg-slate-700 text-blue-900 dark:text-white shadow-sm';
      }
      const activeMNav = document.getElementById(`m-nav-${tabId}`);
      if (activeMNav) {
        activeMNav.className = 'flex-1 py-1.5 rounded-lg text-xs font-bold bg-blue-900 text-white';
      }

      if (tabId === 'lab') {
        setTimeout(resizePhysicsCanvas, 50);
      }
    }

    // -------------------------------------------------------------------------
    // 6. EXAM LIBRARY (LOCAL PRACTICE SETS + SOURCE SEARCH + EXAM RUNNER)
    // -------------------------------------------------------------------------
    function getFilteredExams() {
      return examsData.filter(e => {
        const matchCat = appState.examCategory === 'all' || e.category === appState.examCategory;
        const matchGrade = appState.examGrade === 'all' || e.grade === appState.examGrade;
        const matchSearch = !appState.examSearch ||
          e.title.toLowerCase().includes(appState.examSearch.toLowerCase()) ||
          e.tag.toLowerCase().includes(appState.examSearch.toLowerCase()) ||
          e.code.toLowerCase().includes(appState.examSearch.toLowerCase());
        return matchCat && matchGrade && matchSearch;
      });
    }

    function renderExams() {
      const grid = document.getElementById('examGrid');
      const paginationEl = document.getElementById('examPagination');
      const badgeEl = document.getElementById('examCountBadge');
      const filtered = getFilteredExams();

      const totalPages = Math.max(1, Math.ceil(filtered.length / appState.examsPerPage));
      if (appState.examPage > totalPages) appState.examPage = totalPages;
      const startIdx = (appState.examPage - 1) * appState.examsPerPage;
      const pageItems = filtered.slice(startIdx, startIdx + appState.examsPerPage);

      if (badgeEl) {
        badgeEl.textContent = `Hiển thị ${filtered.length} / ${examsData.length} đề (Trang ${appState.examPage}/${totalPages})`;
      }

      if (pageItems.length === 0) {
        grid.innerHTML = `
          <div class="col-span-full p-8 text-center rounded-2xl bg-[#FDFBF7] dark:bg-slate-900 border border-dashed border-slate-300 dark:border-slate-700">
            <p class="font-bold text-slate-700 dark:text-slate-200">Không tìm thấy đề thi phù hợp với bộ lọc hiện tại.</p>
            <button onclick="resetExamFilters()" class="mt-3 px-4 py-2 rounded-xl bg-teal-600 text-white text-xs font-bold">Đặt lại bộ lọc</button>
          </div>
        `;
        paginationEl.innerHTML = '';
        return;
      }

      grid.innerHTML = pageItems.map(exam => `
        <div class="p-5 rounded-2xl bg-[#FDFBF7] dark:bg-slate-900 border border-[#E8E2D5] dark:border-slate-700 flex flex-col justify-between hover:border-teal-500 transition">
          <div>
            <div class="flex items-center justify-between gap-2 mb-2">
              <div class="flex items-center gap-1.5">
                <span class="text-[10px] font-mono font-bold px-2 py-0.5 rounded bg-slate-200 dark:bg-slate-800 text-slate-700 dark:text-slate-300">${exam.code}</span>
                <span class="text-[10px] font-bold px-2.5 py-0.5 rounded-full bg-blue-100 dark:bg-blue-950 text-blue-800 dark:text-blue-300">${exam.tag}</span>
              </div>
              <span class="text-[11px] font-mono text-slate-500"><i class="far fa-clock"></i> ${exam.duration}p</span>
            </div>
            <h3 class="font-bold text-sm sm:text-base text-blue-950 dark:text-white leading-snug mb-2">${exam.title}</h3>
            <p class="text-xs text-slate-500 dark:text-slate-400 mb-4">
              <i class="fas fa-pen-to-square text-teal-600 mr-1"></i> Bộ luyện tập nội bộ • ${exam.questionsCount} câu tham khảo
            </p>
          </div>
          <div class="flex items-center gap-2">
            <button onclick="startOnlineExam('${exam.id}')" class="duo-btn flex-1 py-2.5 rounded-xl bg-blue-900 hover:bg-blue-800 border-blue-950 text-white font-bold text-xs">
              <i class="fas fa-play-circle mr-1"></i> Vào Phòng Thi
            </button>
            <a href="${exam.url}" target="_blank" rel="noopener noreferrer" class="px-3 py-2.5 rounded-xl bg-slate-200 dark:bg-slate-800 text-slate-700 dark:text-slate-300 text-xs font-bold hover:bg-slate-300" title="Tìm đề gốc trên Thư viện Vật lí" aria-label="Tìm đề gốc trên Thư viện Vật lí">
              <i class="fas fa-external-link-alt"></i>
            </a>
          </div>
        </div>
      `).join('');

      // Render Pagination Buttons
      let pagesHtml = '';
      for (let p = 1; p <= totalPages; p++) {
        const isCurrent = p === appState.examPage;
        pagesHtml += `
          <button onclick="goToExamPage(${p})" class="w-8 h-8 rounded-lg text-xs font-bold transition ${
            isCurrent
              ? 'bg-blue-900 text-white shadow'
              : 'bg-slate-100 dark:bg-slate-700 text-slate-700 dark:text-slate-200 hover:bg-teal-100'
          }">${p}</button>
        `;
      }

      paginationEl.innerHTML = `
        <div class="text-xs text-slate-500 dark:text-slate-400">
          Đang xem đề <strong>${startIdx + 1}–${Math.min(startIdx + appState.examsPerPage, filtered.length)}</strong> trong tổng số <strong>${filtered.length}</strong> đề
        </div>
        <div class="flex flex-wrap items-center gap-1.5">
          <button onclick="goToExamPage(${Math.max(1, appState.examPage - 1)})" class="px-3 py-1.5 rounded-lg bg-slate-100 dark:bg-slate-700 text-xs font-bold text-slate-700 dark:text-slate-200 disabled:opacity-40" ${appState.examPage === 1 ? 'disabled' : ''}>
            <i class="fas fa-chevron-left"></i> Trước
          </button>
          ${pagesHtml}
          <button onclick="goToExamPage(${Math.min(totalPages, appState.examPage + 1)})" class="px-3 py-1.5 rounded-lg bg-slate-100 dark:bg-slate-700 text-xs font-bold text-slate-700 dark:text-slate-200 disabled:opacity-40" ${appState.examPage === totalPages ? 'disabled' : ''}>
            Sau <i class="fas fa-chevron-right"></i>
          </button>
        </div>
      `;
    }

    function goToExamPage(page) {
      appState.examPage = page;
      renderExams();
    }

    function resetExamFilters() {
      appState.examCategory = 'all';
      appState.examGrade = 'all';
      appState.examSearch = '';
      appState.examPage = 1;
      document.getElementById('examGradeSelect').value = 'all';
      document.getElementById('examSearchInput').value = '';
      document.querySelectorAll('.exam-filter-btn').forEach((b, idx) => {
        b.className = idx === 0
          ? 'exam-filter-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-teal-600 text-white'
          : 'exam-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-700 text-slate-700 dark:text-slate-200';
      });
      renderExams();
    }

    function filterExams(cat, btnEl) {
      appState.examCategory = cat;
      appState.examPage = 1;
      document.querySelectorAll('.exam-filter-btn').forEach(b => {
        b.className = 'exam-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-700 text-slate-700 dark:text-slate-200';
      });
      if (btnEl) btnEl.className = 'exam-filter-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-teal-600 text-white';
      renderExams();
    }

    function filterExamGrade(grade) {
      appState.examGrade = grade;
      appState.examPage = 1;
      renderExams();
    }

    function searchExams(val) {
      appState.examSearch = val;
      appState.examPage = 1;
      renderExams();
    }

    function scrollToExamQuestion(anchorId) {
      const el = document.getElementById(anchorId);
      if (el) el.scrollIntoView({ behavior: 'smooth', block: 'center' });
    }

    function startOnlineExam(examId) {
      const exam = examsData.find(e => e.id === examId);
      if (!exam) return;
      const paper = buildExamPaper(exam);
      appState.activeExam = exam;
      appState.activeExamPaper = paper;
      appState.examSubmitted = false;
      document.getElementById('submitExamBtn').disabled = false;

      const box = document.getElementById('examRunnerBox');
      box.classList.remove('hidden');
      document.getElementById('runnerTitle').textContent = `${exam.code} — ${exam.title}`;
      document.getElementById('runnerSourceBadge').textContent = `${exam.source} • ${exam.tag}`;
      document.getElementById('examScoreResult').textContent = '';

      // Render Palette (28 questions: 18 MCQ + 4 TF + 6 Short)
      const paletteEl = document.getElementById('examNavPalette');
      let paletteHtml = '';
      for (let i = 0; i < 18; i++) {
        paletteHtml += `<button onclick="scrollToExamQuestion('eq-mcq-${i}')" class="w-7 h-7 rounded-lg bg-blue-50 dark:bg-blue-950/60 border border-blue-200 dark:border-blue-800 text-[11px] font-bold text-blue-900 dark:text-blue-300 hover:bg-blue-900 hover:text-white">${i + 1}</button>`;
      }
      for (let i = 0; i < 4; i++) {
        paletteHtml += `<button onclick="scrollToExamQuestion('eq-tf-${i}')" class="w-7 h-7 rounded-lg bg-teal-50 dark:bg-teal-950/60 border border-teal-200 dark:border-teal-800 text-[11px] font-bold text-teal-800 dark:text-teal-300 hover:bg-teal-700 hover:text-white">${19 + i}</button>`;
      }
      for (let i = 0; i < 6; i++) {
        paletteHtml += `<button onclick="scrollToExamQuestion('eq-short-${i}')" class="w-7 h-7 rounded-lg bg-amber-50 dark:bg-amber-950/60 border border-amber-200 dark:border-amber-800 text-[11px] font-bold text-amber-800 dark:text-amber-300 hover:bg-amber-600 hover:text-white">${23 + i}</button>`;
      }
      paletteEl.innerHTML = paletteHtml;

      const qContainer = document.getElementById('examQuestionsContainer');

      // Part I: 18 MCQ
      const part1Html = `
        <div class="p-3 rounded-xl bg-blue-900 text-white font-bold text-xs sm:text-sm">
          PHẦN I. Câu trắc nghiệm nhiều phương án lựa chọn (18 câu — Mỗi câu 0,25 điểm)
        </div>
        ${paper.mcq.map((item, idx) => `
          <div id="eq-mcq-${idx}" class="p-4 rounded-xl bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 space-y-3">
            <div class="flex items-start justify-between gap-2">
              <p class="text-sm font-semibold"><strong>Câu ${idx + 1}:</strong> ${item.q}</p>
              <button onclick="askAiExamQuestion('mcq', ${idx})" class="text-xs font-bold text-teal-600 dark:text-teal-400 shrink-0 hover:underline"><i class="fas fa-robot"></i> Hỏi AI</button>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
              ${item.opts.map((o, oIdx) => `
                <label class="flex items-center gap-2.5 p-2.5 rounded-lg border border-slate-200 dark:border-slate-700 cursor-pointer hover:bg-slate-50 dark:hover:bg-slate-700/60 text-xs sm:text-sm">
                  <input type="radio" name="exam_mcq_${idx}" value="${oIdx}" class="accent-teal-600" />
                  <span><strong>${String.fromCharCode(65 + oIdx)}.</strong> ${o}</span>
                </label>
              `).join('')}
            </div>
            <div id="exam_mcq_sol_${idx}" class="hidden p-3 rounded-lg bg-teal-50 dark:bg-teal-950/50 text-xs text-teal-900 dark:text-teal-200 border border-teal-300 dark:border-teal-800">
              <strong>Đáp án đúng: ${String.fromCharCode(65 + item.ans)}.</strong> ${item.sol}
            </div>
          </div>
        `).join('')}
      `;

      // Part II: 4 True/False (each 4 sub-items)
      const part2Html = `
        <div class="p-3 rounded-xl bg-teal-700 text-white font-bold text-xs sm:text-sm mt-6">
          PHẦN II. Câu trắc nghiệm đúng sai (4 câu — Mỗi câu 4 ý a, b, c, d — Tối đa 1,0 điểm/câu)
        </div>
        ${paper.tf.map((item, idx) => `
          <div id="eq-tf-${idx}" class="p-4 rounded-xl bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 space-y-3">
            <div class="flex items-start justify-between gap-2">
              <p class="text-sm font-semibold"><strong>Câu ${19 + idx}:</strong> ${item.stem}</p>
              <button onclick="askAiExamQuestion('tf', ${idx})" class="text-xs font-bold text-teal-600 dark:text-teal-400 shrink-0 hover:underline"><i class="fas fa-robot"></i> Hỏi AI</button>
            </div>
            <div class="space-y-2">
              ${item.items.map((sub, sIdx) => `
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 p-2.5 rounded-lg bg-[#FDFBF7] dark:bg-slate-900 border border-slate-200 dark:border-slate-700 text-xs sm:text-sm">
                  <span class="flex-1">${sub.text}</span>
                  <div class="flex items-center gap-3 shrink-0">
                    <label class="inline-flex items-center gap-1 cursor-pointer font-bold text-teal-700 dark:text-teal-400">
                      <input type="radio" name="exam_tf_${idx}_${sIdx}" value="true" class="accent-teal-600" /> Đúng
                    </label>
                    <label class="inline-flex items-center gap-1 cursor-pointer font-bold text-rose-600 dark:text-rose-400">
                      <input type="radio" name="exam_tf_${idx}_${sIdx}" value="false" class="accent-rose-600" /> Sai
                    </label>
                  </div>
                </div>
              `).join('')}
            </div>
            <div id="exam_tf_sol_${idx}" class="hidden p-3 rounded-lg bg-teal-50 dark:bg-teal-950/50 text-xs text-teal-900 dark:text-teal-200 border border-teal-300 dark:border-teal-800">
              <strong>Lời giải chi tiết:</strong> ${item.sol}
            </div>
          </div>
        `).join('')}
      `;

      // Part III: 6 Short Answer
      const part3Html = `
        <div class="p-3 rounded-xl bg-amber-600 text-white font-bold text-xs sm:text-sm mt-6">
          PHẦN III. Câu trắc nghiệm trả lời ngắn (6 câu — Mỗi câu 0,25 điểm)
        </div>
        ${paper.short.map((item, idx) => `
          <div id="eq-short-${idx}" class="p-4 rounded-xl bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 space-y-3">
            <div class="flex items-start justify-between gap-2">
              <p class="text-sm font-semibold"><strong>Câu ${23 + idx}:</strong> ${item.q}</p>
              <button onclick="askAiExamQuestion('short', ${idx})" class="text-xs font-bold text-teal-600 dark:text-teal-400 shrink-0 hover:underline"><i class="fas fa-robot"></i> Hỏi AI</button>
            </div>
            <div class="flex items-center gap-2 max-w-xs">
              <input id="exam_short_in_${idx}" type="text" placeholder="Điền đáp số..." class="w-full px-3.5 py-2 rounded-lg bg-[#FDFBF7] dark:bg-slate-900 border border-slate-300 dark:border-slate-600 font-mono text-sm" />
            </div>
            <div id="exam_short_sol_${idx}" class="hidden p-3 rounded-lg bg-teal-50 dark:bg-teal-950/50 text-xs text-teal-900 dark:text-teal-200 border border-teal-300 dark:border-teal-800">
              <strong>Đáp số chuẩn: ${item.ans}.</strong> ${item.sol}
            </div>
          </div>
        `).join('')}
      `;

      qContainer.innerHTML = part1Html + part2Html + part3Html;

      renderMath(box);
      box.scrollIntoView({ behavior: 'smooth' });

      clearInterval(appState.examTimerInterval);
      let seconds = exam.duration * 60;
      appState.examTimerInterval = setInterval(() => {
        seconds--;
        const m = String(Math.floor(seconds / 60)).padStart(2, '0');
        const s = String(seconds % 60).padStart(2, '0');
        document.getElementById('examTimer').textContent = `${m}:${s}`;
        if (seconds <= 0) submitExam();
      }, 1000);
    }

    function askAiExamQuestion(part, idx) {
      if (!appState.activeExam || !appState.activeExamPaper) return;
      let qText = '';
      if (part === 'mcq') qText = appState.activeExamPaper.mcq[idx].q;
      else if (part === 'tf') qText = appState.activeExamPaper.tf[idx].stem + ' ' + appState.activeExamPaper.tf[idx].items.map(i => i.text).join(' ');
      else if (part === 'short') qText = appState.activeExamPaper.short[idx].q;

      switchMainTab('tutor');
      sendQuickPrompt(`Thầy hướng dẫn em giải chi tiết câu này trong "${appState.activeExam.title}": "${qText}"`);
    }

    function submitExam() {
      if (!appState.activeExam || !appState.activeExamPaper || appState.examSubmitted) return;
      appState.examSubmitted = true;
      clearInterval(appState.examTimerInterval);
      document.querySelectorAll('#examQuestionsContainer input').forEach(input => { input.disabled = true; });
      document.getElementById('submitExamBtn').disabled = true;
      const paper = appState.activeExamPaper;
      let totalScore = 0;

      // 1. Score Part I (18 * 0.25 = 4.5 points)
      paper.mcq.forEach((item, idx) => {
        const checked = document.querySelector(`input[name="exam_mcq_${idx}"]:checked`);
        if (checked && parseInt(checked.value, 10) === item.ans) totalScore += 0.25;
        document.getElementById(`exam_mcq_sol_${idx}`).classList.remove('hidden');
      });

      // 2. Score Part II (4 questions, standard 2025+ scoring: 1->0.1, 2->0.25, 3->0.5, 4->1.0)
      const tfRubric = [0, 0.1, 0.25, 0.5, 1.0];
      paper.tf.forEach((item, idx) => {
        let subCorrect = 0;
        item.items.forEach((sub, sIdx) => {
          const checked = document.querySelector(`input[name="exam_tf_${idx}_${sIdx}"]:checked`);
          if (checked && (checked.value === 'true') === sub.ans) subCorrect++;
        });
        totalScore += tfRubric[subCorrect];
        document.getElementById(`exam_tf_sol_${idx}`).classList.remove('hidden');
      });

      // 3. Score Part III (6 * 0.25 = 1.5 points)
      paper.short.forEach((item, idx) => {
        const val = document.getElementById(`exam_short_in_${idx}`).value.trim().replace(',', '.');
        if (val !== '' && Math.abs(parseFloat(val) - parseFloat(item.ans)) <= 0.05) totalScore += 0.25;
        document.getElementById(`exam_short_sol_${idx}`).classList.remove('hidden');
      });

      const finalScore = totalScore.toFixed(2);
      const earnedXp = appState.completedExams.has(appState.activeExam.id) ? 0 : Math.round(totalScore * 25);
      appState.completedExams.add(appState.activeExam.id);
      appState.xp += earnedXp;
      updateGamificationUI();
      document.getElementById('examScoreResult').textContent = `Điểm số: ${finalScore} / 10,00 điểm (+${earnedXp} XP)`;
      showToast('Đã Nộp Bài Thi!', `Bạn đạt ${finalScore}/10 điểm và nhận +${earnedXp} XP.`, '🏆');
    }

    function closeExamRunner() {
      clearInterval(appState.examTimerInterval);
      document.getElementById('examRunnerBox').classList.add('hidden');
    }

    function renderTOC() {
      const containers = [document.getElementById('tocContainer'), document.getElementById('mobileTocContainer')];
      const query = appState.chapterSearch.trim().toLocaleLowerCase('vi');
      const filtered = curriculumData.filter(c => {
        const matchesGrade = appState.gradeFilter === 'all' || c.grade === appState.gradeFilter;
        const matchesSearch = !query || `${c.title} ${c.subtitle}`.toLocaleLowerCase('vi').includes(query);
        return matchesGrade && matchesSearch;
      });

      containers.forEach(container => {
        if (!container) return;
        container.innerHTML = filtered.map(ch => {
          const isActive = ch.id === appState.currentChapterId;
          const isDone = appState.completedChapters.has(ch.id);
          return `
            <div onclick="selectChapter('${ch.id}')" class="p-3 rounded-2xl border cursor-pointer transition-all ${
              isActive
                ? 'bg-blue-50/90 dark:bg-blue-950/60 border-blue-900 dark:border-teal-400 shadow-sm'
                : 'bg-[#FDFBF7] dark:bg-slate-900/60 border-[#E8E2D5] dark:border-slate-700 hover:border-teal-500'
            }">
              <div class="flex items-start justify-between gap-2">
                <span class="text-[10px] font-bold uppercase tracking-wider px-2 py-0.5 rounded bg-slate-200/80 dark:bg-slate-800 text-slate-700 dark:text-slate-300">${ch.gradeLabel}</span>
                ${isDone 
                  ? '<span class="text-xs font-bold text-teal-600 dark:text-teal-400"><i class="fas fa-check-circle"></i> Đã học</span>' 
                  : '<span class="text-xs font-semibold text-amber-600 dark:text-amber-400"><i class="fas fa-star"></i> +25 XP</span>'}
              </div>
              <h3 class="font-bold text-xs sm:text-sm text-blue-950 dark:text-white mt-1.5 leading-snug">${ch.title}</h3>
            </div>
          `;
        }).join('');
      });
    }

    function filterGrade(grade, btnEl) {
      appState.gradeFilter = grade;
      document.querySelectorAll('.grade-pill').forEach(btn => {
        btn.className = 'grade-pill text-[11px] font-semibold py-1.5 rounded-lg text-slate-600 dark:text-slate-400';
      });
      if (btnEl) {
        btnEl.className = 'grade-pill active-grade text-[11px] font-bold py-1.5 rounded-lg bg-white dark:bg-slate-700 text-blue-900 dark:text-white shadow-sm';
      }
      renderTOC();
    }

    function searchChapters(value) {
      appState.chapterSearch = value;
      document.querySelectorAll('#chapterSearchInput, #mobileChapterSearchInput').forEach(input => {
        if (input.value !== value) input.value = value;
      });
      renderTOC();
    }

    function selectChapter(chapterId) {
      appState.currentChapterId = chapterId;
      saveProgress();
      closeMobileDrawer();
      renderTOC();
      renderChapterContent();
    }

    function switchBookSubTab(subtab) {
      appState.currentSubTab = subtab;
      ['theory', 'methods', 'practice'].forEach(st => {
        document.getElementById(`content-${st}`).classList.add('hidden');
        const btn = document.getElementById(`subtab-${st}`);
        btn.className = 'book-subtab flex items-center gap-2 px-4 py-2 rounded-xl bg-white/15 hover:bg-white/25 text-white font-semibold text-xs sm:text-sm shrink-0';
      });
      document.getElementById(`content-${subtab}`).classList.remove('hidden');
      const activeBtn = document.getElementById(`subtab-${subtab}`);
      activeBtn.className = 'book-subtab flex items-center gap-2 px-4 py-2 rounded-xl bg-white text-blue-950 font-bold text-xs sm:text-sm shrink-0 shadow';
      renderMath(document.getElementById(`content-${subtab}`));
    }

    function renderChapterContent() {
      const ch = curriculumData.find(c => c.id === appState.currentChapterId) || curriculumData[0];
      document.getElementById('chapterGradeBadge').textContent = ch.badge;
      document.getElementById('chapterTitle').textContent = ch.title;
      document.getElementById('chapterSubtitle').textContent = ch.subtitle;

      // 1. Theory
      const theoryEl = document.getElementById('content-theory');
      theoryEl.innerHTML = `
        <div class="flex items-center justify-between border-b border-slate-200 dark:border-slate-700 pb-3">
          <h3 class="font-serif font-bold text-lg sm:text-xl text-blue-950 dark:text-white">📖 Kiến Thức Trọng Tâm & Hệ Thống Công Thức</h3>
          <button onclick="switchBookSubTab('methods')" class="text-xs font-bold text-teal-600 dark:text-teal-400 hover:underline">Xem dạng bài tập →</button>
        </div>
        ${ch.theory}
        ${extendedTheoryData[ch.id] || ''}
        ${renderFormulaConceptNotes(ch.id)}
        <div class="pt-4 flex justify-end">
          <button onclick="switchBookSubTab('practice')" class="duo-btn px-5 py-3 rounded-2xl bg-teal-600 hover:bg-teal-500 border-teal-800 text-white font-bold text-sm">
            Chuyển Sang Luyện Tập Nhận XP <i class="fas fa-arrow-right ml-1"></i>
          </button>
        </div>
      `;

      // 2. Methods
      const methodsEl = document.getElementById('content-methods');
      methodsEl.innerHTML = `
        <div class="border-b border-slate-200 dark:border-slate-700 pb-3">
          <h3 class="font-serif font-bold text-lg sm:text-xl text-blue-950 dark:text-white">📐 Phân Dạng Bài Tập & Phương Pháp Giải Chi Tiết</h3>
          <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">Hệ thống hóa từ mức độ Thông hiểu đến Vận dụng cao (Đề THPTQG & ĐGTD).</p>
        </div>
        <div class="space-y-5">
          ${ch.methods.map(m => `
            <div class="p-5 rounded-2xl bg-[#F8F9FA] dark:bg-slate-900/70 border border-slate-200 dark:border-slate-700 space-y-3">
              <div class="flex flex-wrap items-center justify-between gap-2">
                <h4 class="font-bold text-base text-blue-950 dark:text-teal-300">${m.title}</h4>
                <span class="text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-amber-100 dark:bg-amber-950 text-amber-800 dark:text-amber-300">${m.level}</span>
              </div>
              <div class="p-3 rounded-xl bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-center font-bold">
                ${m.formula}
              </div>
              <div class="text-sm text-slate-800 dark:text-slate-200">
                <strong class="text-blue-900 dark:text-blue-400">Ví dụ minh họa:</strong> ${m.example}
              </div>
              <details class="group" open>
                <summary class="cursor-pointer text-xs font-bold text-teal-700 dark:text-teal-400 select-none">
                  <i class="fas fa-lightbulb mr-1"></i> Lời giải chi tiết từng bước
                </summary>
                <div class="mt-2 p-3.5 rounded-xl bg-teal-50/70 dark:bg-teal-950/30 border border-teal-200 dark:border-teal-800 text-xs sm:text-sm leading-relaxed text-slate-800 dark:text-slate-200">
                  ${m.solution}
                </div>
              </details>
            </div>
          `).join('')}
        </div>
        ${renderProblemSolvingGuides(ch.id)}
      `;

      // 3. Practice (Duolingo Style)
      const practiceEl = document.getElementById('content-practice');
      practiceEl.innerHTML = `
        <div class="flex items-center justify-between border-b border-slate-200 dark:border-slate-700 pb-3">
          <div>
            <h3 class="font-serif font-bold text-lg sm:text-xl text-blue-950 dark:text-white">🎯 Thử Thách Luyện Tập Chuẩn Cấu Trúc Mới</h3>
            <p class="text-xs text-slate-500 dark:text-slate-400">Trắc nghiệm 4 lựa chọn, Đúng/Sai và Trả lời ngắn tính toán.</p>
          </div>
          <span class="px-3 py-1 rounded-full bg-amber-100 text-amber-800 font-bold text-xs">+25 XP / câu đúng</span>
        </div>
        <div class="space-y-6">
          ${ch.quiz.map((q, qIdx) => renderQuizCard(ch.id, q, qIdx)).join('')}
        </div>
      `;

      renderMath(document.getElementById('view-book'));
    }

    function renderQuizCard(chId, q, qIdx) {
      if (q.type === 'mcq') {
        const opts = q.opts || q.options || [];
        return `
          <div id="qcard-${chId}-${qIdx}" class="p-5 rounded-2xl bg-[#FDFBF7] dark:bg-slate-900 border-2 border-[#E8E2D5] dark:border-slate-700 space-y-4">
            <div class="flex items-center justify-between">
              <span class="px-2.5 py-0.5 rounded-lg bg-blue-900 text-white text-xs font-bold">Câu ${qIdx + 1} • Trắc nghiệm</span>
              <button onclick="askAiAboutQuestion('${chId}', ${qIdx})" class="text-xs font-bold text-teal-600 dark:text-teal-400 hover:underline"><i class="fas fa-robot mr-1"></i>Hỏi GS. AI câu này</button>
            </div>
            <p class="text-sm sm:text-base font-medium leading-relaxed">${q.question}</p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              ${opts.map((opt, oIdx) => `
                <button onclick="checkMcqAnswer('${chId}', ${qIdx}, ${oIdx})" class="duo-btn text-left p-3.5 rounded-xl bg-white dark:bg-slate-800 hover:bg-blue-50 dark:hover:bg-slate-700 border-2 border-slate-200 dark:border-slate-600 text-sm font-medium">
                  <strong class="text-blue-900 dark:text-teal-400 mr-2">${String.fromCharCode(65 + oIdx)}.</strong> ${opt}
                </button>
              `).join('')}
            </div>
            <div id="qfeedback-${chId}-${qIdx}" class="hidden p-3.5 rounded-xl text-xs sm:text-sm"></div>
          </div>
        `;
      } else if (q.type === 'tf') {
        return `
          <div id="qcard-${chId}-${qIdx}" class="p-5 rounded-2xl bg-[#FDFBF7] dark:bg-slate-900 border-2 border-[#E8E2D5] dark:border-slate-700 space-y-4">
            <div class="flex items-center justify-between">
              <span class="px-2.5 py-0.5 rounded-lg bg-teal-700 text-white text-xs font-bold">Câu ${qIdx + 1} • Trắc nghiệm Đúng / Sai (2025+)</span>
              <button onclick="askAiAboutQuestion('${chId}', ${qIdx})" class="text-xs font-bold text-teal-600 dark:text-teal-400 hover:underline"><i class="fas fa-robot mr-1"></i>Hỏi GS. AI</button>
            </div>
            <p class="text-sm sm:text-base leading-relaxed">${q.question}</p>
            <div class="flex gap-3">
              <button onclick="checkTfAnswer('${chId}', ${qIdx}, true)" class="duo-btn flex-1 py-3 rounded-xl bg-white dark:bg-slate-800 border-2 border-slate-300 dark:border-slate-600 font-bold text-sm text-teal-700 dark:text-teal-400">
                <i class="fas fa-check mr-1"></i> ĐÚNG
              </button>
              <button onclick="checkTfAnswer('${chId}', ${qIdx}, false)" class="duo-btn flex-1 py-3 rounded-xl bg-white dark:bg-slate-800 border-2 border-slate-300 dark:border-slate-600 font-bold text-sm text-rose-600 dark:text-rose-400">
                <i class="fas fa-times mr-1"></i> SAI
              </button>
            </div>
            <div id="qfeedback-${chId}-${qIdx}" class="hidden p-3.5 rounded-xl text-xs sm:text-sm"></div>
          </div>
        `;
      } else {
        return `
          <div id="qcard-${chId}-${qIdx}" class="p-5 rounded-2xl bg-[#FDFBF7] dark:bg-slate-900 border-2 border-[#E8E2D5] dark:border-slate-700 space-y-4">
            <div class="flex items-center justify-between">
              <span class="px-2.5 py-0.5 rounded-lg bg-amber-600 text-white text-xs font-bold">Câu ${qIdx + 1} • Trả lời ngắn (Tính toán)</span>
              <button onclick="askAiAboutQuestion('${chId}', ${qIdx})" class="text-xs font-bold text-teal-600 dark:text-teal-400 hover:underline"><i class="fas fa-robot mr-1"></i>Hỏi GS. AI</button>
            </div>
            <p class="text-sm sm:text-base leading-relaxed">${q.question}</p>
            <div class="flex flex-col sm:flex-row gap-2">
              <input id="shortInput-${chId}-${qIdx}" type="text" placeholder="Nhập đáp số (VD: 92.3)" class="flex-1 px-4 py-2.5 rounded-xl bg-white dark:bg-slate-800 border-2 border-slate-300 dark:border-slate-600 font-mono text-sm" />
              <button onclick="checkShortAnswer('${chId}', ${qIdx})" class="duo-btn px-5 py-2.5 rounded-xl bg-blue-900 border-blue-950 text-white font-bold text-sm">Kiểm tra</button>
            </div>
            <div id="qfeedback-${chId}-${qIdx}" class="hidden p-3.5 rounded-xl text-xs sm:text-sm"></div>
          </div>
        `;
      }
    }

    function askAiAboutQuestion(chId, qIdx) {
      const ch = curriculumData.find(c => c.id === chId);
      const q = ch.quiz[qIdx];
      const plainQ = q.question.replace(/<[^>]*>?/gm, '');
      switchMainTab('tutor');
      sendQuickPrompt(`Thầy ơi, hãy giải thích thật chi tiết bản chất và hướng dẫn từng bước giải câu hỏi Vật lí sau: "${plainQ}"`);
    }

    function handleQuizResult(chId, qIdx, isCorrect, explanation) {
      const questionKey = `${chId}-${qIdx}`;
      if (appState.answeredQuestions.has(questionKey)) return;
      appState.answeredQuestions.add(questionKey);
      const fb = document.getElementById(`qfeedback-${chId}-${qIdx}`);
      const card = document.getElementById(`qcard-${chId}-${qIdx}`);
      card.querySelectorAll('button[onclick^="checkMcqAnswer"], button[onclick^="checkTfAnswer"], button[onclick^="checkShortAnswer"], input').forEach(control => {
        control.disabled = true;
      });
      fb.classList.remove('hidden');
      if (isCorrect) {
        fb.className = 'p-3.5 rounded-xl text-xs sm:text-sm bg-teal-100/90 dark:bg-teal-950/60 text-teal-900 dark:text-teal-200 border border-teal-400';
        fb.innerHTML = `<strong>🎉 Chính xác (+25 XP)!</strong> ${explanation}`;
        appState.xp += 25;
        appState.completedChapters.add(chId);
        renderTOC();
        showToast('Tuyệt vời! +25 XP', 'Bạn đã nắm vững kiến thức phần này!', '⚡');
      } else {
        fb.className = 'p-3.5 rounded-xl text-xs sm:text-sm bg-rose-100/90 dark:bg-rose-950/60 text-rose-900 dark:text-rose-200 border border-rose-400';
        fb.innerHTML = `<strong>❌ Chưa chính xác (-1 ❤️):</strong> ${explanation}`;
        appState.hearts = Math.max(1, appState.hearts - 1);
        showToast('Cẩn thận nhé!', 'Xem kỹ giải thích vật lí bên dưới.', '❤️');
      }
      updateGamificationUI();
      renderMath(fb);
    }

    function checkMcqAnswer(chId, qIdx, selected) {
      const ch = curriculumData.find(c => c.id === chId);
      const q = ch.quiz[qIdx];
      handleQuizResult(chId, qIdx, selected === q.correct, q.explain);
    }

    function checkTfAnswer(chId, qIdx, val) {
      const ch = curriculumData.find(c => c.id === chId);
      const q = ch.quiz[qIdx];
      handleQuizResult(chId, qIdx, val === q.correctBool, q.explain);
    }

    function checkShortAnswer(chId, qIdx) {
      const ch = curriculumData.find(c => c.id === chId);
      const q = ch.quiz[qIdx];
      const userVal = document.getElementById(`shortInput-${chId}-${qIdx}`).value.trim().replace(',', '.');
      const isOk = Math.abs(parseFloat(userVal) - parseFloat(q.answer)) <= 0.2;
      handleQuizResult(chId, qIdx, isOk, `Đáp số chuẩn: <strong>${q.answer}</strong>. ${q.explain}`);
    }

    function openChapterLab() {
      const ch = curriculumData.find(c => c.id === appState.currentChapterId) || curriculumData[0];
      switchMainTab('lab');
      selectLab(ch.labId || 'projectile');
      requestAnimationFrame(resizePhysicsCanvas);
    }

    function askTutorAboutChapter() {
      const ch = curriculumData.find(c => c.id === appState.currentChapterId) || curriculumData[0];
      switchMainTab('tutor');
      sendQuickPrompt(`Thầy hãy tóm tắt hệ thống tư duy sâu sắc nhất và các bẫy hay gặp trong đề thi THPT Quốc gia của "${ch.title}" (${ch.badge}).`);
    }

    document.getElementById('mobileMenuBtn').addEventListener('click', () => {
      document.getElementById('mobileDrawer').classList.remove('hidden');
    });
    function closeMobileDrawer() {
      document.getElementById('mobileDrawer').classList.add('hidden');
    }

    // -------------------------------------------------------------------------
    // 5. INTERACTIVE HTML5 CANVAS PHYSICS LAB (8 SIMULATIONS)
    // -------------------------------------------------------------------------
    let labTime = 0;
    let labParams = {
      v0: 28, angle: 45, g: 9.8,
      amp: 80, omega: 3.0,
      freq: 2.5, harmonics: 3,
      magSpeed: 2.0, turns: 120,
      temp: 300, vol: 65,
      wavelength: 580, slitDist: 1.0,
      rVal: 60, zlVal: 90, zcVal: 30,
      halfLife: 4.0
    };

    let gasParticles = [];
    function initGasParticles() {
      gasParticles = Array.from({ length: 45 }, () => ({
        x: Math.random() * 250 + 40,
        y: Math.random() * 220 + 60,
        vx: (Math.random() - 0.5) * 4,
        vy: (Math.random() - 0.5) * 4
      }));
    }
    initGasParticles();

    const labConfigs = {
      projectile: {
        title: 'Thí Nghiệm 1: Chuyển Động Ném Xiên',
        desc: 'Quan sát quỹ đạo Parabol, phân tích vectơ vận tốc vx (không đổi) và vy (biến đổi đều).',
        formula: '$$x(t) = (v_0 \\cos\\alpha)t \\qquad y(t) = (v_0 \\sin\\alpha)t - \\frac{1}{2}gt^2 \\qquad L = \\frac{v_0^2 \\sin(2\\alpha)}{g}$$',
        controls: [
          { key: 'v0', label: 'Vận tốc ban đầu v₀ (m/s)', min: 10, max: 45, step: 1, unit: 'm/s' },
          { key: 'angle', label: 'Góc ném α (độ)', min: 15, max: 80, step: 1, unit: '°' },
          { key: 'g', label: 'Gia tốc trọng trường g (m/s²)', min: 1.6, max: 20, step: 0.2, unit: 'm/s²' }
        ]
      },
      oscillation: {
        title: 'Thí Nghiệm 2: Con Lắc Lò Xo & Đồ Thị Dao Động',
        desc: 'Mối liên hệ giữa dao động điều hòa, đồ thị li độ x(t) và chuyển hóa Động năng - Thế năng.',
        formula: '$$x = A\\cos(\\omega t) \\qquad v = -\\omega A\\sin(\\omega t) \\qquad W = W_đ + W_t = \\frac{1}{2}kA^2$$',
        controls: [
          { key: 'amp', label: 'Biên độ dao động A (mm)', min: 30, max: 120, step: 5, unit: 'mm' },
          { key: 'omega', label: 'Tần số góc ω (rad/s)', min: 1, max: 6, step: 0.2, unit: 'rad/s' }
        ]
      },
      wave: {
        title: 'Thí Nghiệm 3: Sóng Dừng Trên Sợi Dây Hai Đầu Cố Định',
        desc: 'Điều chỉnh số bó sóng k để quan sát các điểm Bụng (biên độ cực đại) và Nút (đứng yên).',
        formula: '$$\\ell = k \\frac{\\lambda}{2} \\qquad f_k = k \\frac{v}{2\\ell} \\quad (k = 1, 2, 3...)$$',
        controls: [
          { key: 'harmonics', label: 'Số bó sóng (k)', min: 1, max: 6, step: 1, unit: 'bó' },
          { key: 'freq', label: 'Tốc độ dao động nguồn', min: 1, max: 5, step: 0.2, unit: 'Hz' }
        ]
      },
      em: {
        title: 'Thí Nghiệm 4: Cảm Ứng Điện Từ (Faraday - Lenz)',
        desc: 'Nam châm dao động xuyên qua ống dây làm biến thiên từ thông Φ, sinh ra dòng điện cảm ứng.',
        formula: '$$\\Phi = NBS\\cos\\alpha \\qquad e_c = -\\frac{\\Delta \\Phi}{\\Delta t}$$',
        controls: [
          { key: 'magSpeed', label: 'Tốc độ dịch chuyển nam châm', min: 0.5, max: 5, step: 0.2, unit: 'x' },
          { key: 'turns', label: 'Số vòng dây N', min: 50, max: 300, step: 10, unit: 'vòng' }
        ]
      },
      gas: {
        title: 'Thí Nghiệm 5: Mô Hình Động Học Phân Tử Khí Lí Tưởng',
        desc: 'Thay đổi Nhiệt độ T (tốc độ phân tử) và Thể tích xi-lanh V để quan sát áp suất va chạm lên pit-tông.',
        formula: '$$pV = nRT \\qquad \\overline{E_đ} = \\frac{3}{2}kT \\qquad p = \\frac{1}{3}\\mu m \\overline{v^2}$$',
        controls: [
          { key: 'temp', label: 'Nhiệt độ tuyệt đối T (K)', min: 150, max: 600, step: 10, unit: 'K' },
          { key: 'vol', label: 'Thể tích xi-lanh V (%)', min: 35, max: 95, step: 5, unit: '%' }
        ]
      },
      optics: {
        title: 'Thí Nghiệm 6: Giao Thoa Ánh Sáng Khe Young',
        desc: 'Thay đổi bước sóng λ (380nm Tím → 750nm Đỏ) và khoảng cách hai khe a để quan sát khoảng vân i.',
        formula: '$$i = \\frac{\\lambda D}{a} \\qquad x_s = k \\cdot i \\qquad x_t = \\left(k + \\frac{1}{2}\\right)i$$',
        controls: [
          { key: 'wavelength', label: 'Bước sóng ánh sáng λ (nm)', min: 380, max: 750, step: 10, unit: 'nm' },
          { key: 'slitDist', label: 'Khoảng cách 2 khe a (mm)', min: 0.5, max: 2.5, step: 0.1, unit: 'mm' }
        ]
      },
      rlc: {
        title: 'Thí Nghiệm 7: Mạch Điện Xoay Chiều RLC & Giản Đồ Vectơ Fresnel',
        desc: 'Điều chỉnh R, ZL, ZC để quan sát giản đồ vectơ điện áp quay, độ lệch pha φ và hiện tượng cộng hưởng (ZL = ZC).',
        formula: '$$Z = \\sqrt{R^2 + (Z_L - Z_C)^2} \\qquad \\tan\\varphi = \\frac{Z_L - Z_C}{R} \\qquad \\cos\\varphi = \\frac{R}{Z}$$',
        controls: [
          { key: 'rVal', label: 'Điện trở thuần R (Ω)', min: 20, max: 120, step: 5, unit: 'Ω' },
          { key: 'zlVal', label: 'Cảm kháng ZL (Ω)', min: 10, max: 140, step: 5, unit: 'Ω' },
          { key: 'zcVal', label: 'Dung kháng ZC (Ω)', min: 10, max: 140, step: 5, unit: 'Ω' }
        ]
      },
      radioactive: {
        title: 'Thí Nghiệm 8: Phóng Xạ Hạt Nhân & Đường Cong Phân Rã',
        desc: 'Quan sát sự giảm số hạt nhân mẹ N(t) và sự tăng hạt nhân con theo quy luật hàm mũ qua các chu kì bán rã T.',
        formula: '$$N(t) = N_0 \\cdot 2^{-\\frac{t}{T}} = N_0 e^{-\\lambda t} \\qquad \\Delta N(t) = N_0\\left(1 - 2^{-\\frac{t}{T}}\\right)$$',
        controls: [
          { key: 'halfLife', label: 'Chu kì bán rã T (giây mô phỏng)', min: 1.5, max: 8.0, step: 0.5, unit: 's' }
        ]
      }
    };

    function selectLab(labId) {
      appState.activeLab = labId;
      labTime = 0;
      document.querySelectorAll('.lab-tab-btn').forEach(btn => {
        btn.className = 'lab-tab-btn px-3 py-1.5 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-700 text-slate-700 dark:text-slate-200';
      });
      const activeBtn = document.getElementById(`lab-btn-${labId}`);
      if (activeBtn) activeBtn.className = 'lab-tab-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-blue-900 text-white shadow';

      const cfg = labConfigs[labId];
      document.getElementById('labControlTitle').textContent = cfg.title;
      document.getElementById('labControlDesc').textContent = cfg.desc;
      const formulaBox = document.getElementById('labFormulaBox');
      formulaBox.innerHTML = `<div class="font-bold text-blue-950 dark:text-teal-400 text-xs uppercase mb-1">Công thức vật lí chi phối:</div>${cfg.formula}`;
      renderMath(formulaBox);

      const slidersHtml = cfg.controls.map(ctrl => `
        <div>
          <div class="flex justify-between text-xs font-bold mb-1">
            <span class="text-slate-700 dark:text-slate-300">${ctrl.label}</span>
            <span id="val-${ctrl.key}" class="text-teal-600 dark:text-teal-400 font-mono">${labParams[ctrl.key]} ${ctrl.unit}</span>
          </div>
          <input type="range" min="${ctrl.min}" max="${ctrl.max}" step="${ctrl.step}" value="${labParams[ctrl.key]}"
            oninput="updateLabParam('${ctrl.key}', this.value, '${ctrl.unit}')" class="w-full" />
        </div>
      `).join('');
      document.getElementById('labSlidersContainer').innerHTML = slidersHtml;
    }

    function updateLabParam(key, val, unit) {
      labParams[key] = parseFloat(val);
      document.getElementById(`val-${key}`).textContent = `${val} ${unit}`;
    }

    function toggleLabPlay() {
      appState.labPlaying = !appState.labPlaying;
      const btn = document.getElementById('labPlayBtn');
      btn.innerHTML = appState.labPlaying ? '<i class="fas fa-pause"></i> Tạm Dừng' : '<i class="fas fa-play"></i> Tiếp Tục';
    }

    function resetLab() {
      labTime = 0;
      initGasParticles();
    }

    let labLogicalW = 720;
    let labLogicalH = 420;

    function resizePhysicsCanvas() {
      const container = document.getElementById('canvasContainer');
      const canvas = document.getElementById('physicsCanvas');
      if (!container || !canvas) return;
      const rect = container.getBoundingClientRect();
      const w = Math.max(300, Math.floor(rect.width || container.clientWidth || 720));
      const h = Math.max(320, Math.floor(rect.height || container.clientHeight || 420));
      const dpr = Math.min(window.devicePixelRatio || 1, 2);

      labLogicalW = w;
      labLogicalH = h;
      if (canvas.width !== Math.floor(w * dpr) || canvas.height !== Math.floor(h * dpr)) {
        canvas.width = Math.floor(w * dpr);
        canvas.height = Math.floor(h * dpr);
      }
      const ctx = canvas.getContext('2d');
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }

    function wavelengthToRGB(wl) {
      let r = 0, g = 0, b = 0;
      if (wl >= 380 && wl < 440) { r = -(wl - 440) / (440 - 380); b = 1; }
      else if (wl >= 440 && wl < 490) { g = (wl - 440) / (490 - 440); b = 1; }
      else if (wl >= 490 && wl < 510) { g = 1; b = -(wl - 510) / (510 - 490); }
      else if (wl >= 510 && wl < 580) { r = (wl - 510) / (580 - 510); g = 1; }
      else if (wl >= 580 && wl < 645) { r = 1; g = -(wl - 645) / (645 - 580); }
      else if (wl >= 645 && wl <= 750) { r = 1; }
      return `rgb(${Math.round(r * 255)}, ${Math.round(g * 255)}, ${Math.round(b * 255)})`;
    }

    function drawPhysicsLab() {
      const canvas = document.getElementById('physicsCanvas');
      const viewLab = document.getElementById('view-lab');
      if (!canvas || !viewLab || viewLab.classList.contains('hidden')) {
        requestAnimationFrame(drawPhysicsLab);
        return;
      }

      const container = document.getElementById('canvasContainer');
      if (container) {
        const curW = Math.floor(container.clientWidth);
        const curH = Math.floor(container.clientHeight);
        if (curW > 0 && curH > 0 && (curW !== labLogicalW || curH !== labLogicalH)) {
          resizePhysicsCanvas();
        }
      }

      const ctx = canvas.getContext('2d');
      const W = labLogicalW;
      const H = labLogicalH;
      const telemetry = document.getElementById('labTelemetry');

      ctx.fillStyle = '#090D16';
      ctx.fillRect(0, 0, W, H);
      ctx.strokeStyle = 'rgba(148, 163, 184, 0.1)';
      ctx.lineWidth = 1;
      for (let x = 0; x < W; x += 30) { ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, H); ctx.stroke(); }
      for (let y = 0; y < H; y += 30) { ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(W, y); ctx.stroke(); }

      if (appState.labPlaying) labTime += 0.025;

      // 1. PROJECTILE (Auto-scaled to fit frame cleanly)
      if (appState.activeLab === 'projectile') {
        const rad = (labParams.angle * Math.PI) / 180;
        const vx = labParams.v0 * Math.cos(rad);
        const vy0 = labParams.v0 * Math.sin(rad);
        const totalT = (2 * vy0) / labParams.g;
        const maxRange = Math.max(10, vx * totalT);
        const maxHeight = Math.max(5, (vy0 * vy0) / (2 * labParams.g));

        const padL = 44, padR = 36, padT = 86, padB = 38;
        const availW = Math.max(120, W - padL - padR);
        const availH = Math.max(120, H - padT - padB);
        const scale = Math.min(availW / maxRange, availH / maxHeight);

        const t = labTime % (totalT + 0.8);
        const activeT = Math.min(t, totalT);
        const groundY = H - padB;
        const startX = padL;

        ctx.strokeStyle = '#0D9488'; ctx.lineWidth = 3;
        ctx.beginPath(); ctx.moveTo(20, groundY); ctx.lineTo(W - 20, groundY); ctx.stroke();

        ctx.strokeStyle = 'rgba(245, 158, 11, 0.75)'; ctx.lineWidth = 2; ctx.setLineDash([5, 5]);
        ctx.beginPath();
        for (let st = 0; st <= activeT; st += Math.max(0.015, totalT / 120)) {
          const px = startX + vx * st * scale;
          const py = groundY - (vy0 * st - 0.5 * labParams.g * st * st) * scale;
          if (st === 0) ctx.moveTo(px, py); else ctx.lineTo(px, py);
        }
        ctx.stroke(); ctx.setLineDash([]);

        const curX = startX + vx * activeT * scale;
        const curY = groundY - (vy0 * activeT - 0.5 * labParams.g * activeT * activeT) * scale;
        const curVy = vy0 - labParams.g * activeT;
        const vecScale = Math.min(1.3, 45 / Math.max(15, labParams.v0));

        ctx.strokeStyle = '#38BDF8'; ctx.lineWidth = 2;
        ctx.beginPath(); ctx.moveTo(curX, curY); ctx.lineTo(curX + vx * vecScale, curY); ctx.stroke();
        ctx.strokeStyle = '#F43F5E';
        ctx.beginPath(); ctx.moveTo(curX, curY); ctx.lineTo(curX, curY - curVy * vecScale); ctx.stroke();

        ctx.fillStyle = '#F59E0B';
        ctx.beginPath(); ctx.arc(curX, curY, 8, 0, Math.PI * 2); ctx.fill();

        telemetry.innerHTML = `
          <div>Tầm xa L = <span class="text-amber-400">${maxRange.toFixed(1)} m</span></div>
          <div>Độ cao cực đại H = <span class="text-teal-400">${maxHeight.toFixed(1)} m</span></div>
          <div>Thời gian bay T = <span class="text-sky-400">${totalT.toFixed(2)} s</span></div>
        `;
      }
      // 2. OSCILLATION (Bounded spring & wave graph)
      else if (appState.activeLab === 'oscillation') {
        const centerY = H * 0.36;
        const anchorX = 36;
        const eqX = Math.max(anchorX + 145, W * 0.48);
        const maxDrawAmp = Math.min(labParams.amp, eqX - anchorX - 45, W - eqX - 35);
        const xDraw = maxDrawAmp * Math.cos(labParams.omega * labTime);
        const xReal = labParams.amp * Math.cos(labParams.omega * labTime);
        const massX = eqX + xDraw;

        ctx.strokeStyle = 'rgba(148,163,184,0.35)'; ctx.setLineDash([4, 4]);
        ctx.beginPath(); ctx.moveTo(eqX, centerY - 38); ctx.lineTo(eqX, centerY + 38); ctx.stroke();
        ctx.setLineDash([]);

        ctx.fillStyle = '#475569'; ctx.fillRect(anchorX - 12, centerY - 36, 12, 72);
        ctx.strokeStyle = '#94A3B8'; ctx.lineWidth = 2.5;
        ctx.beginPath();
        for (let i = 0; i <= 16; i++) {
          const sx = anchorX + ((massX - 18 - anchorX) * i) / 16;
          const sy = centerY + (i === 0 || i === 16 ? 0 : (i % 2 === 0 ? -13 : 13));
          if (i === 0) ctx.moveTo(sx, sy); else ctx.lineTo(sx, sy);
        }
        ctx.stroke();

        ctx.fillStyle = '#0D9488';
        ctx.beginPath(); ctx.roundRect(massX - 18, centerY - 20, 36, 40, 8); ctx.fill();

        const graphY = H * 0.76;
        const graphAmp = Math.min(48, H - graphY - 18);
        ctx.strokeStyle = 'rgba(255,255,255,0.2)';
        ctx.beginPath(); ctx.moveTo(32, graphY); ctx.lineTo(W - 32, graphY); ctx.stroke();

        ctx.strokeStyle = '#F59E0B'; ctx.lineWidth = 2.5;
        ctx.beginPath();
        for (let gx = 32; gx < W - 32; gx += 3) {
          const tOffset = (gx - 32) * 0.02;
          const gy = graphY - (graphAmp * (labParams.amp / 120)) * Math.cos(labParams.omega * (labTime - tOffset));
          if (gx === 32) ctx.moveTo(gx, gy); else ctx.lineTo(gx, gy);
        }
        ctx.stroke();

        const v = -labParams.omega * labParams.amp * Math.sin(labParams.omega * labTime);
        telemetry.innerHTML = `
          <div>Li độ x = <span class="text-amber-400">${xReal.toFixed(1)} mm</span></div>
          <div>Vận tốc v = <span class="text-teal-400">${v.toFixed(1)} mm/s</span></div>
          <div>Chu kì T = <span class="text-sky-400">${((2 * Math.PI) / labParams.omega).toFixed(2)} s</span></div>
        `;
      }
      // 3. WAVE
      else if (appState.activeLab === 'wave') {
        const leftX = 40, rightX = W - 40, midY = H * 0.56, len = Math.max(100, rightX - leftX), k = labParams.harmonics;
        const waveAmp = Math.min(72, H * 0.26);
        ctx.strokeStyle = '#14B8A6'; ctx.lineWidth = 3;
        ctx.beginPath();
        for (let px = 0; px <= len; px += 2) {
          const py = midY - waveAmp * Math.sin((k * Math.PI * px) / len) * Math.cos(labParams.freq * 3 * labTime);
          if (px === 0) ctx.moveTo(leftX + px, py); else ctx.lineTo(leftX + px, py);
        }
        ctx.stroke();
        for (let n = 0; n <= k; n++) {
          ctx.fillStyle = '#F43F5E';
          ctx.beginPath(); ctx.arc(leftX + (len * n) / k, midY, 5.5, 0, Math.PI * 2); ctx.fill();
        }
        telemetry.innerHTML = `
          <div>Số bó sóng = <span class="text-amber-400">${k} bó</span></div>
          <div>Số nút sóng = <span class="text-rose-400">${k + 1} nút</span></div>
          <div>Điều kiện: <span class="text-teal-400">ℓ = ${k}λ/2</span></div>
        `;
      }
      // 4. EM INDUCTION (Responsive magnet & coil positions without clipping)
      else if (appState.activeLab === 'em') {
        const coilX = W * 0.68, midY = H * 0.58;
        const magAmplitude = Math.min(75, W * 0.14);
        const magX = W * 0.30 + Math.sin(labTime * labParams.magSpeed) * magAmplitude;
        const dPhi = -Math.cos(labTime * labParams.magSpeed) * labParams.magSpeed * (labParams.turns / 100);

        ctx.strokeStyle = '#F59E0B'; ctx.lineWidth = 3.5;
        for (let i = -4; i <= 4; i++) {
          ctx.beginPath(); ctx.ellipse(coilX + i * 12, midY, 10, 48, 0, 0, Math.PI * 2); ctx.stroke();
        }
        ctx.fillStyle = '#E11D48'; ctx.fillRect(magX - 48, midY - 18, 48, 36);
        ctx.fillStyle = '#2563EB'; ctx.fillRect(magX, midY - 18, 48, 36);
        ctx.fillStyle = '#FFF'; ctx.font = 'bold 15px "Be Vietnam Pro", Inter, sans-serif';
        ctx.fillText('S', magX - 29, midY + 5); ctx.fillText('N', magX + 19, midY + 5);

        const meterX = Math.max(W * 0.68, 250), meterY = 66;
        ctx.fillStyle = '#1E293B'; ctx.beginPath(); ctx.arc(meterX, meterY, 30, 0, Math.PI * 2); ctx.fill();
        ctx.strokeStyle = '#38BDF8'; ctx.lineWidth = 2; ctx.stroke();
        const needleAngle = -Math.PI / 2 + Math.max(-1.1, Math.min(1.1, dPhi * 0.35));
        ctx.strokeStyle = '#F43F5E'; ctx.lineWidth = 3;
        ctx.beginPath(); ctx.moveTo(meterX, meterY);
        ctx.lineTo(meterX + 22 * Math.cos(needleAngle), meterY + 22 * Math.sin(needleAngle)); ctx.stroke();

        telemetry.innerHTML = `
          <div>Suất điện động e_c = <span class="text-amber-400">${(dPhi * 1.8).toFixed(2)} V</span></div>
          <div>Số vòng dây N = <span class="text-teal-400">${labParams.turns} vòng</span></div>
        `;
      }
      // 5. IDEAL GAS (Cleared below telemetry overlay)
      else if (appState.activeLab === 'gas') {
        const boxLeft = 40, boxTop = 86, boxH = Math.max(120, H - 114), maxW = Math.max(160, W - 96);
        const boxW = (maxW * labParams.vol) / 100;
        const speedFactor = Math.sqrt(labParams.temp / 300) * 1.4;

        ctx.strokeStyle = '#94A3B8'; ctx.lineWidth = 4; ctx.strokeRect(boxLeft, boxTop, maxW, boxH);
        ctx.fillStyle = '#0D9488'; ctx.fillRect(boxLeft + boxW, boxTop, 14, boxH);

        gasParticles.forEach(p => {
          if (appState.labPlaying) { p.x += p.vx * speedFactor; p.y += p.vy * speedFactor; }
          if (p.x < boxLeft + 8) { p.x = boxLeft + 8; p.vx = Math.abs(p.vx); }
          if (p.x > boxLeft + boxW - 8) { p.x = boxLeft + boxW - 8; p.vx = -Math.abs(p.vx); }
          if (p.y < boxTop + 8) { p.y = boxTop + 8; p.vy = Math.abs(p.vy); }
          if (p.y > boxTop + boxH - 8) { p.y = boxTop + boxH - 8; p.vy = -Math.abs(p.vy); }

          ctx.fillStyle = labParams.temp > 420 ? '#F43F5E' : '#38BDF8';
          ctx.beginPath(); ctx.arc(p.x, p.y, 4.5, 0, Math.PI * 2); ctx.fill();
        });

        const pressure = ((labParams.temp / 300) * (100 / labParams.vol)).toFixed(2);
        telemetry.innerHTML = `
          <div>Áp suất khí p = <span class="text-amber-400">${pressure} atm</span></div>
          <div>Nhiệt độ T = <span class="text-rose-400">${labParams.temp} K</span></div>
          <div>Thể tích V = <span class="text-teal-400">${labParams.vol}% V₀</span></div>
        `;
      }
      // 6. OPTICS
      else if (appState.activeLab === 'optics') {
        const color = wavelengthToRGB(labParams.wavelength);
        const screenX = W - 75, slitX = Math.min(130, W * 0.25), midY = H * 0.56, dSlit = labParams.slitDist * 20;

        ctx.fillStyle = color; ctx.fillRect(28, midY - 12, 36, 24);
        ctx.strokeStyle = color; ctx.lineWidth = 1.5;
        ctx.beginPath();
        ctx.moveTo(slitX, midY - dSlit); ctx.lineTo(screenX, midY);
        ctx.moveTo(slitX, midY + dSlit); ctx.lineTo(screenX, midY);
        ctx.moveTo(slitX, midY - dSlit); ctx.lineTo(screenX, midY - 55);
        ctx.moveTo(slitX, midY + dSlit); ctx.lineTo(screenX, midY + 55);
        ctx.stroke();

        const fringeSpacing = (labParams.wavelength / 500) * (22 / labParams.slitDist);
        for (let y = 78; y < H - 24; y += 2) {
          const intensity = Math.pow(Math.cos(((y - midY) / fringeSpacing) * Math.PI), 2);
          ctx.fillStyle = color; ctx.globalAlpha = intensity; ctx.fillRect(screenX, y, 26, 2);
        }
        ctx.globalAlpha = 1;

        const iVal = ((labParams.wavelength * 1e-3 * 1.5) / labParams.slitDist).toFixed(2);
        telemetry.innerHTML = `
          <div>Bước sóng λ = <span class="text-amber-400">${labParams.wavelength} nm</span></div>
          <div>Khoảng vân i = <span class="text-teal-400">${iVal} mm</span></div>
        `;
      }
      // 7. RLC FRESNEL VECTOR DIAGRAM (Auto-scaled vectors to fit canvas)
      else if (appState.activeLab === 'rlc') {
        const cx = W * 0.45, cy = H * 0.56;
        const R = labParams.rVal, ZL = labParams.zlVal, ZC = labParams.zcVal;
        const Z = Math.sqrt(R * R + Math.pow(ZL - ZC, 2));
        const cosPhi = R / Z;

        const maxArmY = Math.min(cy - 82, H - cy - 26, 130);
        const maxArmX = Math.min(W - cx - 95, cx - 40, 175);
        const vecScale = Math.min(maxArmX / 120, maxArmY / 140, 1.15);

        ctx.strokeStyle = 'rgba(255,255,255,0.25)'; ctx.lineWidth = 1.5;
        ctx.beginPath(); ctx.moveTo(cx - maxArmX * 0.6, cy); ctx.lineTo(cx + maxArmX, cy); ctx.stroke();
        ctx.beginPath(); ctx.moveTo(cx, cy - maxArmY); ctx.lineTo(cx, cy + maxArmY); ctx.stroke();

        ctx.font = 'bold 12px "Be Vietnam Pro", Inter, sans-serif';

        // Vector UR
        ctx.strokeStyle = '#38BDF8'; ctx.lineWidth = 3;
        ctx.beginPath(); ctx.moveTo(cx, cy); ctx.lineTo(cx + R * vecScale, cy); ctx.stroke();
        ctx.fillStyle = '#38BDF8'; ctx.fillText('UR', cx + R * vecScale + 6, cy + 4);

        // Vector UL
        ctx.strokeStyle = '#F59E0B';
        ctx.beginPath(); ctx.moveTo(cx, cy); ctx.lineTo(cx, cy - ZL * vecScale); ctx.stroke();
        ctx.fillStyle = '#F59E0B'; ctx.fillText('UL', cx - 24, cy - ZL * vecScale + 4);

        // Vector UC
        ctx.strokeStyle = '#A855F7';
        ctx.beginPath(); ctx.moveTo(cx, cy); ctx.lineTo(cx, cy + ZC * vecScale); ctx.stroke();
        ctx.fillStyle = '#A855F7'; ctx.fillText('UC', cx - 24, cy + ZC * vecScale + 6);

        // Resultant U vector
        const uEndX = cx + R * vecScale;
        const uEndY = cy - (ZL - ZC) * vecScale;
        ctx.strokeStyle = '#10B981'; ctx.lineWidth = 3.5;
        ctx.beginPath(); ctx.moveTo(cx, cy); ctx.lineTo(uEndX, uEndY); ctx.stroke();
        ctx.fillStyle = '#10B981'; ctx.fillText('U mạch', uEndX + 8, uEndY + 4);

        telemetry.innerHTML = `
          <div>Tổng trở Z = <span class="text-amber-400">${Z.toFixed(1)} Ω</span></div>
          <div>Hệ số công suất cosφ = <span class="text-teal-400">${cosPhi.toFixed(2)}</span></div>
          <div>Trạng thái: <span class="text-sky-400">${Math.abs(ZL - ZC) < 1 ? 'CỘNG HƯỞNG ĐIỆN!' : (ZL > ZC ? 'Cảm kháng (u sớm pha i)' : 'Dung kháng (u trễ pha i)')}</span></div>
        `;
      }
      // 8. RADIOACTIVE DECAY CURVE (Cleared below telemetry overlay)
      else if (appState.activeLab === 'radioactive') {
        const padL = 52, padB = H - 34, padT = 86, padR = W - 32;
        const plotW = Math.max(120, padR - padL), plotH = Math.max(100, padB - padT);
        const T = labParams.halfLife;
        const maxT = 16;
        const curT = labTime % maxT;

        ctx.strokeStyle = '#94A3B8'; ctx.lineWidth = 2;
        ctx.beginPath(); ctx.moveTo(padL, padT); ctx.lineTo(padL, padB); ctx.lineTo(padR, padB); ctx.stroke();

        ctx.strokeStyle = '#F43F5E'; ctx.lineWidth = 3;
        ctx.beginPath();
        for (let px = 0; px <= plotW; px += 3) {
          const tVal = (px / plotW) * maxT;
          const nRatio = Math.pow(2, -tVal / T);
          const py = padB - nRatio * plotH;
          if (px === 0) ctx.moveTo(padL + px, py); else ctx.lineTo(padL + px, py);
        }
        ctx.stroke();

        const curRatio = Math.pow(2, -curT / T);
        const mx = padL + (curT / maxT) * plotW;
        const my = padB - curRatio * plotH;
        ctx.fillStyle = '#F59E0B';
        ctx.beginPath(); ctx.arc(mx, my, 7, 0, Math.PI * 2); ctx.fill();

        telemetry.innerHTML = `
          <div>Thời gian t = <span class="text-amber-400">${curT.toFixed(1)} s</span></div>
          <div>Còn lại N/N₀ = <span class="text-rose-400">${(curRatio * 100).toFixed(1)}%</span></div>
          <div>Đã phân rã = <span class="text-teal-400">${((1 - curRatio) * 100).toFixed(1)}%</span></div>
        `;
      }

      requestAnimationFrame(drawPhysicsLab);
    }

    // -------------------------------------------------------------------------
    const TUTOR_DOCUMENT_DB = 'physicabook-tutor-documents-v1';
    const TUTOR_DOCUMENT_STORE = 'documents';

    function openTutorDocumentDatabase() {
      return new Promise((resolve, reject) => {
        if (!window.indexedDB) {
          reject(new Error('Trình duyệt không hỗ trợ lưu tài liệu cục bộ.'));
          return;
        }
        const request = indexedDB.open(TUTOR_DOCUMENT_DB, 1);
        request.onupgradeneeded = () => {
          if (!request.result.objectStoreNames.contains(TUTOR_DOCUMENT_STORE)) {
            request.result.createObjectStore(TUTOR_DOCUMENT_STORE, { keyPath: 'id' });
          }
        };
        request.onsuccess = () => resolve(request.result);
        request.onerror = () => reject(request.error || new Error('Không mở được thư viện tài liệu.'));
      });
    }

    async function readTutorDocuments() {
      const database = await openTutorDocumentDatabase();
      return new Promise((resolve, reject) => {
        const request = database.transaction(TUTOR_DOCUMENT_STORE, 'readonly').objectStore(TUTOR_DOCUMENT_STORE).getAll();
        request.onsuccess = () => resolve(request.result || []);
        request.onerror = () => reject(request.error || new Error('Không đọc được thư viện tài liệu.'));
      });
    }

    async function writeTutorDocument(documentRecord) {
      const database = await openTutorDocumentDatabase();
      return new Promise((resolve, reject) => {
        const transaction = database.transaction(TUTOR_DOCUMENT_STORE, 'readwrite');
        transaction.objectStore(TUTOR_DOCUMENT_STORE).put(documentRecord);
        transaction.oncomplete = () => resolve();
        transaction.onerror = () => reject(transaction.error || new Error('Không lưu được tài liệu.'));
      });
    }

    async function deleteTutorDocumentRecord(documentId) {
      const database = await openTutorDocumentDatabase();
      return new Promise((resolve, reject) => {
        const transaction = database.transaction(TUTOR_DOCUMENT_STORE, 'readwrite');
        transaction.objectStore(TUTOR_DOCUMENT_STORE).delete(documentId);
        transaction.oncomplete = () => resolve();
        transaction.onerror = () => reject(transaction.error || new Error('Không xóa được tài liệu.'));
      });
    }

    function setTutorFileStatus(message, isError = false) {
      const status = document.getElementById('tutorFileStatus');
      status.textContent = message;
      status.className = `text-xs mt-2 ${isError ? 'text-rose-700 dark:text-rose-300' : 'text-teal-700 dark:text-teal-300'}`;
    }

    function renderTutorDocumentList() {
      const list = document.getElementById('tutorDocumentList');
      list.replaceChildren();
      appState.tutorDocuments.forEach(documentRecord => {
        const item = document.createElement('span');
        item.className = 'inline-flex items-center gap-2 max-w-full px-2.5 py-1 rounded-lg bg-slate-100 dark:bg-slate-900 text-xs text-slate-700 dark:text-slate-200';
        const name = document.createElement('span');
        name.className = 'truncate max-w-48';
        name.textContent = documentRecord.name;
        const removeButton = document.createElement('button');
        removeButton.type = 'button';
        removeButton.className = 'text-rose-600 dark:text-rose-300 hover:text-rose-800';
        removeButton.title = `Xóa ${documentRecord.name}`;
        removeButton.setAttribute('aria-label', `Xóa tài liệu ${documentRecord.name}`);
        removeButton.innerHTML = '<i class="fas fa-times" aria-hidden="true"></i>';
        removeButton.addEventListener('click', () => removeTutorDocument(documentRecord.id));
        item.append(name, removeButton);
        list.append(item);
      });
      if (appState.tutorDocuments.length) {
        setTutorFileStatus(`${appState.tutorDocuments.length} tài liệu sẵn sàng tra cứu trên thiết bị này.`);
      }
    }

    async function loadTutorDocuments() {
      try {
        appState.tutorDocuments = await readTutorDocuments();
        renderTutorDocumentList();
      } catch (error) {
        setTutorFileStatus('Lưu trữ lâu dài không khả dụng; tài liệu tải lên chỉ dùng trong phiên này.', true);
      }
    }

    async function extractTutorDocument(file) {
      const extension = file.name.split('.').pop().toLowerCase();
      if (['txt', 'md', 'csv'].includes(extension)) return await file.text();
      if (extension !== 'pdf') throw new Error('Định dạng chưa hỗ trợ. Hãy chọn PDF, TXT, Markdown hoặc CSV.');
      if (!window.pdfjsLib) throw new Error('Chưa tải được bộ đọc PDF. Kiểm tra kết nối mạng rồi thử lại.');

      window.pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
      const pdf = await window.pdfjsLib.getDocument({ data: new Uint8Array(await file.arrayBuffer()) }).promise;
      const pageLimit = Math.min(pdf.numPages, 80);
      const pageTexts = [];
      for (let pageNumber = 1; pageNumber <= pageLimit; pageNumber++) {
        const page = await pdf.getPage(pageNumber);
        const content = await page.getTextContent();
        const text = content.items.map(item => item.str || '').join(' ').trim();
        if (text) pageTexts.push(`[Trang ${pageNumber}] ${text}`);
      }
      if (pdf.numPages > pageLimit) pageTexts.push(`[Lưu ý] Chỉ trích xuất ${pageLimit} trang đầu trong tổng số ${pdf.numPages} trang.`);
      return pageTexts.join('\n\n');
    }

    async function handleTutorFileUpload(event) {
      const input = event.currentTarget;
      const files = Array.from(input.files || []);
      if (!files.length) return;
      input.disabled = true;
      let addedCount = 0;
      const errors = [];

      for (const file of files) {
        if (file.size > 10 * 1024 * 1024) {
          errors.push(`${file.name}: vượt quá 10 MB.`);
          continue;
        }
        try {
          const extractedText = (await extractTutorDocument(file)).trim();
          if (!extractedText) throw new Error('Không trích xuất được chữ. PDF dạng ảnh cần OCR trước khi tải lên.');
          const documentRecord = {
            id: `doc-${Date.now()}-${Math.random().toString(36).slice(2, 8)}`,
            name: file.name,
            type: file.type || file.name.split('.').pop().toLowerCase(),
            content: extractedText.slice(0, 200000),
            addedAt: new Date().toISOString()
          };
          try {
            await writeTutorDocument(documentRecord);
          } catch (storageError) {
            setTutorFileStatus('Không lưu được lâu dài; tài liệu vẫn được giữ trong phiên hiện tại.', true);
          }
          appState.tutorDocuments.push(documentRecord);
          addedCount++;
        } catch (error) {
          errors.push(`${file.name}: ${error.message}`);
        }
      }

      input.disabled = false;
      input.value = '';
      renderTutorDocumentList();
      if (errors.length) setTutorFileStatus(errors.join(' '), true);
      else if (addedCount) setTutorFileStatus(`Đã thêm ${addedCount} tài liệu. Hãy hỏi gia sư về nội dung trong tệp.`);
    }

    async function removeTutorDocument(documentId) {
      appState.tutorDocuments = appState.tutorDocuments.filter(documentRecord => documentRecord.id !== documentId);
      try {
        await deleteTutorDocumentRecord(documentId);
      } catch (error) {
        setTutorFileStatus('Đã xóa khỏi phiên hiện tại; trình duyệt không hỗ trợ xóa bản lưu.', true);
      }
      renderTutorDocumentList();
      if (!appState.tutorDocuments.length) setTutorFileStatus('Chưa có tài liệu bổ sung.');
    }

    // -------------------------------------------------------------------------
    // 7. OFFLINE PHYSICS TUTOR
    // -------------------------------------------------------------------------
    function normalizeTutorText(text) {
      return text.toLocaleLowerCase('vi').normalize('NFD').replace(/[\u0300-\u036f]/g, '');
    }

    function findRelevantTutorDocuments(terms) {
      if (!terms.length) return [];
      const chunks = appState.tutorDocuments.flatMap(documentRecord => {
        const segments = documentRecord.content.split(/(?=\[Trang \d+\])/g);
        return segments.flatMap((segment, segmentIndex) => {
          const pageMatch = segment.match(/^\[Trang (\d+)\]/);
          const location = pageMatch ? `Trang ${pageMatch[1]}` : `Phần ${segmentIndex + 1}`;
          const text = segment.replace(/^\[Trang \d+\]\s*/, '').trim();
          const results = [];
          for (let start = 0; start < text.length; start += 700) {
            const excerpt = text.slice(start, start + 850).trim();
            if (excerpt) results.push({ name: documentRecord.name, location, text: excerpt });
          }
          return results;
        });
      });

      return chunks.map(chunk => {
        const searchable = normalizeTutorText(chunk.text);
        const score = terms.filter(term => searchable.includes(term)).length;
        return { ...chunk, score };
      }).filter(chunk => chunk.score >= Math.min(2, terms.length))
        .sort((a, b) => b.score - a.score)
        .slice(0, 3);
    }

    function formatTutorDocumentEvidence(matches) {
      if (!matches.length) return '';
      return `## Trích dẫn từ tài liệu đã tải lên\n${matches.map(match => `**${match.name} · ${match.location}**\n“${match.text}”`).join('\n\n')}\n\nCác đoạn trên là nội dung tìm thấy trong tệp, không phải phần suy diễn của mô hình AI.`;
    }

    function generateLocalTutorReply(userText) {
      const normalized = normalizeTutorText(userText);
      const stopWords = new Set(['mot', 'cac', 'cua', 'cho', 'hoi', 'giup', 'giai', 'tinh', 'tim', 'the', 'nao', 'la', 'voi', 'trong', 'khi', 'em', 'thay', 'va', 'tu', 'tai', 'co', 'bao', 'nhieu', 'biet']);
      const terms = [...new Set((normalized.match(/[a-z0-9]+/g) || []).filter(term => term.length > 1 && !stopWords.has(term)))];
      const documentMatches = findRelevantTutorDocuments(terms);
      const physicsTerms = ['vat li', 'vat ly', 'luc', 'van toc', 'gia toc', 'chuyen dong', 'nhiet', 'con lac', 'dao dong', 'song', 'dien truong', 'dong dien', 'tu truong', 'quang', 'hat nhan', 'phong xa', 'cong suat', 'nang luong', 'khi li tuong', 'ap suat', 'thanh phan', 'm/s', 'newton', 'joule', 'joules', 'ohm', 'vôn', 'volt'];
      if (!documentMatches.length && !physicsTerms.some(term => normalized.includes(normalizeTutorText(term)))) {
        return 'Thầy chỉ hỗ trợ câu hỏi Vật lí và Toán ứng dụng trong Vật lí. Hãy gửi chủ đề hoặc đề bài kèm dữ kiện nhé.';
      }

      const questionEntries = [
        ...curriculumData.flatMap(ch => ch.quiz.map(q => ({ text: q.question, answer: q.type === 'mcq' ? `Đáp án: ${q.options[q.correct]}.` : q.type === 'tf' ? `Kết luận: ${q.correctBool ? 'Đúng' : 'Sai'}.` : `Đáp số: ${q.answer}.`, explanation: q.explain, chapter: ch.title }))),
        ...questionBank.mcq.map(q => ({ text: q.q, answer: `Đáp án: ${q.opts[q.ans]}.`, explanation: q.sol })),
        ...questionBank.short.map(q => ({ text: q.q, answer: `Đáp số: ${q.ans}.`, explanation: q.sol }))
      ];
      const rankedQuestion = questionEntries.map(entry => {
        const searchable = normalizeTutorText(entry.text);
        return { ...entry, score: terms.filter(term => searchable.includes(term)).length };
      }).sort((a, b) => b.score - a.score)[0];

      if (terms.length >= 2 && rankedQuestion?.score >= Math.max(2, Math.ceil(terms.length * 0.35))) {
        const answer = `## Câu hỏi gần nhất trong ngân hàng\n${rankedQuestion.chapter ? `Chủ đề: **${rankedQuestion.chapter}**\n\n` : ''}${rankedQuestion.answer}\n\n${rankedQuestion.explanation}`;
        return `${formatTutorDocumentEvidence(documentMatches)}${documentMatches.length ? '\n\n' : ''}${answer}`;
      }

      const rankedChapter = curriculumData.map(ch => {
        const searchable = normalizeTutorText(`${ch.title} ${ch.subtitle} ${ch.methods.map(method => `${method.title} ${method.example}`).join(' ')}`);
        return { chapter: ch, score: terms.filter(term => searchable.includes(term)).length };
      }).sort((a, b) => b.score - a.score)[0];

      if (!rankedChapter || rankedChapter.score === 0) {
        const limitation = 'Thầy chưa tìm thấy phần lí thuyết hoặc dạng bài khớp trong sách. Hãy hỏi rõ chủ đề, dữ kiện và đại lượng cần tìm; phần trích từ tệp ở trên có thể giúp đối chiếu.';
        return `${formatTutorDocumentEvidence(documentMatches)}${documentMatches.length ? '\n\n' : ''}${limitation}`;
      }

      const chapter = rankedChapter.chapter;
      const method = chapter.methods[0];
      const guides = problemSolvingGuides[chapter.id] || [];
      const rankedGuide = guides.map(guide => {
        const searchable = normalizeTutorText(`${guide.type} ${guide.thinking} ${guide.steps.join(' ')}`);
        return { guide, score: terms.filter(term => searchable.includes(term)).length };
      }).sort((a, b) => b.score - a.score)[0]?.guide;
      const guideText = rankedGuide
        ? `\n\n## Cách tư duy cho dạng ${rankedGuide.type}\n${rankedGuide.thinking}\n${rankedGuide.steps.map((step, index) => `${index + 1}. ${step}`).join('\n')}`
        : '';
      const chapterAnswer = `## Chủ đề phù hợp\n**${chapter.title}**\n${chapter.subtitle}\n\n## Phương pháp trong sách\n${method.title}\n${method.formula}\n\nVí dụ: ${method.example.replace(/<br\s*\/?\s*>/gi, '\n')}\n\nLời giải: ${method.solution.replace(/<br\s*\/?\s*>/gi, '\n')}${guideText}`;
      return `${formatTutorDocumentEvidence(documentMatches)}${documentMatches.length ? '\n\n' : ''}${chapterAnswer}`;
    }

    function formatMarkdownPhysics(text) {
      // Safe basic markdown conversion preserving LaTeX blocks
      let html = text
        .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
        .replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>')
        .replace(/\*(.*?)\*/g, '<em>$1</em>')
        .replace(/^### (.*$)/gim, '<h4 class="font-bold text-blue-900 dark:text-teal-300 mt-2 mb-1">$1</h4>')
        .replace(/^## (.*$)/gim, '<h3 class="font-bold text-base text-blue-950 dark:text-teal-400 mt-3 mb-1">$1</h3>')
        .replace(/\n/g, '<br>');
      return html;
    }

    function appendChatMessage(sender, htmlContent, isTyping = false) {
      const box = document.getElementById('chatMessages');
      const id = 'msg-' + Date.now() + Math.random().toString(36).slice(2, 6);
      const wrapper = document.createElement('div');
      wrapper.id = id;
      wrapper.className = sender === 'user' ? 'flex items-start justify-end gap-3' : 'flex items-start gap-3';

      if (sender === 'user') {
        wrapper.innerHTML = `
          <div class="bg-blue-900 text-white rounded-2xl rounded-tr-none p-3.5 max-w-xl shadow-sm text-sm leading-relaxed">
            ${htmlContent}
          </div>
        `;
      } else {
        wrapper.innerHTML = `
          <div class="w-9 h-9 rounded-xl bg-blue-900 text-white flex items-center justify-center font-bold shrink-0">Φ</div>
          <div class="bg-white dark:bg-slate-800 border border-[#E8E2D5] dark:border-slate-700 rounded-2xl rounded-tl-none p-4 max-w-2xl shadow-sm text-sm leading-relaxed text-slate-800 dark:text-slate-100">
            ${isTyping ? '<div class="py-2 px-4"><div class="dot-flashing"></div></div>' : htmlContent}
          </div>
        `;
      }
      box.appendChild(wrapper);
      box.scrollTop = box.scrollHeight;
      if (!isTyping) renderMath(wrapper);
      return id;
    }

    async function handleChatSubmit(e) {
      e.preventDefault();
      const input = document.getElementById('chatInput');
      const text = input.value.trim();
      if (!text) return;
      input.value = '';
      await sendQuickPrompt(text);
    }

    async function sendQuickPrompt(promptText) {
      const safeUserHtml = promptText.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
      appendChatMessage('user', safeUserHtml);
      const typingId = appendChatMessage('ai', '', true);

      const aiReply = generateLocalTutorReply(promptText);
      const typingEl = document.getElementById(typingId);
      if (typingEl) typingEl.remove();

      appendChatMessage('ai', formatMarkdownPhysics(aiReply));
    }

    function clearChat() {
      const box = document.getElementById('chatMessages');
      box.innerHTML = `
        <div class="flex items-start gap-3">
          <div class="w-9 h-9 rounded-xl bg-blue-900 text-white flex items-center justify-center font-bold shrink-0">Φ</div>
          <div class="bg-white dark:bg-slate-800 border border-[#E8E2D5] dark:border-slate-700 rounded-2xl rounded-tl-none p-4 max-w-2xl shadow-sm text-sm leading-relaxed">
            <p class="font-bold text-blue-950 dark:text-teal-400 mb-1">Đã làm mới phiên làm việc!</p>
            <p>Thầy sẵn sàng giải đáp bài toán Vật lí tiếp theo của em.</p>
          </div>
        </div>
      `;
    }

    // -------------------------------------------------------------------------
    // 8. INITIALIZATION ON WINDOW LOAD
    // -------------------------------------------------------------------------
    window.addEventListener('resize', resizePhysicsCanvas);
    window.onload = function () {
      loadTutorDocuments();
      updateGamificationUI();
      renderTOC();
      renderChapterContent();
      renderExams();
      selectLab('projectile');
      resizePhysicsCanvas();
      const canvasContainer = document.getElementById('canvasContainer');
      if (canvasContainer && window.ResizeObserver) {
        new ResizeObserver(() => resizePhysicsCanvas()).observe(canvasContainer);
      }
      drawPhysicsLab();
      renderMath(document.body);
    };
  </script>
</body>
</html>
