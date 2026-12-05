<!DOCTYPE html>  
<html lang="ar" dir="rtl" class="dark">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>داش بورد الأداء التشغيلي والترشح التنفيذي | م. محمد أحمد حسن الشهري</title>  
    <!-- Tailwind CSS -->  
    <script src="https://cdn.tailwindcss.com"></script>  
    <!-- Chart.js -->  
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>  
    <!-- Lucide Icons -->  
    <script src="https://unpkg.com/lucide@latest"></script>  
    <!-- Google Fonts: Readex Pro, IBM Plex Sans Arabic & Plus Jakarta Sans -->  
    <link rel="preconnect" href="https://fonts.googleapis.com">  
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>  
    <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Readex+Pro:wght@500;600;700&display=swap" rel="stylesheet">  
  
    <script>  
        tailwind.config = {  
            darkMode: 'class',  
            theme: {  
                extend: {  
                    fontFamily: {  
                        sans: ['IBM Plex Sans Arabic', 'Plus Jakarta Sans', 'sans-serif'],  
                        display: ['Readex Pro', 'IBM Plex Sans Arabic', 'Plus Jakarta Sans', 'sans-serif'],  
                        en: ['Plus Jakarta Sans', 'IBM Plex Sans Arabic', 'sans-serif'],  
                    },  
                    colors: {  
                        gridnavy: {  
                            950: '#040814',  
                            900: '#0A1226',  
                            800: '#121E3D',  
                            700: '#1D2E59',  
                        },  
                        cyanpulse: {  
                            400: '#38BDF8',  
                            500: '#0EA5E9',  
                            600: '#0284C7',  
                        },  
                        emeraldgrid: {  
                            400: '#34D399',  
                            500: '#10B981',  
                            600: '#059669',  
                        },  
                        warmgold: {  
                            300: '#FCD34D',  
                            400: '#FBBF24',  
                            500: '#F59E0B',  
                            600: '#D97706',  
                        }  
                    }  
                }  
            }  
        };  
    </script>  
  
    <style>  
        html {  
            scroll-behavior: smooth;  
        }  
        body {  
            font-feature-settings: "kern" 1, "liga" 1;  
            transition: background-color 0.3s ease, color 0.3s ease;  
        }  
        h1, h2, h3, .font-display {  
            font-family: 'Readex Pro', 'IBM Plex Sans Arabic', 'Plus Jakarta Sans', sans-serif;  
            letter-spacing: -0.015em;  
        }  
        .tabular-nums {  
            font-variant-numeric: tabular-nums;  
        }  
        .glass-panel {  
            backdrop-filter: blur(18px);  
            -webkit-backdrop-filter: blur(18px);  
        }  
        .blueprint-bg {  
            background-size: 40px 40px;  
            background-image:  
                linear-gradient(to right, rgba(245, 158, 11, 0.035) 1px, transparent 1px),  
                linear-gradient(to bottom, rgba(16, 185, 129, 0.035) 1px, transparent 1px);  
        }  
        .exec-card {  
            box-shadow: 0 10px 30px -12px rgba(2, 6, 23, 0.14), 0 0 0 1px rgba(148, 163, 184, 0.12);  
        }  
        .dark .exec-card {  
            box-shadow: 0 18px 40px -16px rgba(0, 0, 0, 0.65), inset 0 1px 0 0 rgba(255, 255, 255, 0.05);  
        }  
        .no-scrollbar::-webkit-scrollbar {  
            display: none;  
        }  
        .no-scrollbar {  
            -ms-overflow-style: none;  
            scrollbar-width: none;  
        }  
        @media print {  
            .no-print {  
                display: none !important;  
            }  
            body {  
                background: #ffffff !important;  
                color: #0f172a !important;  
            }  
            section {  
                break-inside: avoid;  
                box-shadow: none !important;  
                border: 1px solid #cbd5e1 !important;  
            }  
        }  
    </style>  
</head>  
<body class="bg-slate-50 text-slate-900 dark:bg-gridnavy-950 dark:text-slate-100 blueprint-bg min-h-screen antialiased selection:bg-warmgold-500 selection:text-slate-950">  
  
    <!-- Toast Notification Container -->  
    <div id="toast-container" class="fixed bottom-5 left-5 z-50 flex flex-col gap-2 pointer-events-none"></div>  
  
    <!-- Top Executive Command Header -->  
    <header class="sticky top-0 z-40 border-b border-slate-200/80 dark:border-slate-800/80 bg-white/90 dark:bg-gridnavy-900/90 glass-panel no-print">  
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3">  
            <div class="flex items-center justify-between gap-3">  
                <div class="flex items-center gap-3 min-w-0">  
                    <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-warmgold-400 via-amber-500 to-gridnavy-800 flex items-center justify-center text-slate-950 shadow-lg shadow-warmgold-500/20 border border-warmgold-300/50 shrink-0">  
                        <i data-lucide="gauge" class="w-5 h-5 text-slate-950"></i>  
                    </div>  
                    <div class="min-w-0">  
                        <div class="flex items-center gap-2 flex-wrap">  
                            <span class="font-display text-xs sm:text-sm font-bold text-slate-900 dark:text-white truncate" data-i18n="nav_brand">داش بورد الأداء التشغيلي والترشح التنفيذي | العمليات والصيانة</span>  
                            <span class="hidden sm:inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-emeraldgrid-500/15 text-emeraldgrid-700 dark:text-emeraldgrid-300 border border-emeraldgrid-500/30">  
                                <span class="w-1.5 h-1.5 rounded-full bg-emeraldgrid-500 animate-pulse"></span>  
                                <span data-i18n="nav_status">نشط • جاهز للتنفيذ الميداني</span>  
                            </span>  
                        </div>  
                        <p class="text-[11px] text-slate-500 dark:text-slate-400 hidden md:block truncate" data-i18n="nav_sub">الشركة السعودية للطاقة • مسار هندسي وميداني متكامل منذ 2011</p>  
                    </div>  
                </div>  
  
                <!-- Desktop Section Quick Navigation -->  
                <nav class="hidden xl:flex items-center gap-1 bg-slate-100/90 dark:bg-gridnavy-800/90 p-1 rounded-xl border border-slate-200/80 dark:border-slate-700/80 text-xs font-bold">  
                    <a href="#sec-nomination" class="nav-link px-2.5 py-1.5 rounded-lg hover:bg-white dark:hover:bg-gridnavy-700 text-slate-700 dark:text-slate-200 transition-colors" data-i18n="nav_nom">بيانات الترشح</a>  
                    <a href="#sec-qualifications" class="nav-link px-2.5 py-1.5 rounded-lg hover:bg-white dark:hover:bg-gridnavy-700 text-slate-700 dark:text-slate-200 transition-colors" data-i18n="nav_qual">المؤهلات</a>  
                    <a href="#sec-experience" class="nav-link px-2.5 py-1.5 rounded-lg hover:bg-white dark:hover:bg-gridnavy-700 text-slate-700 dark:text-slate-200 transition-colors" data-i18n="nav_exp">الخبرات والأقسام</a>  
                    <a href="#sec-vision" class="nav-link px-2.5 py-1.5 rounded-lg hover:bg-white dark:hover:bg-gridnavy-700 text-slate-700 dark:text-slate-200 transition-colors" data-i18n="nav_vision">الرسالة والرؤية</a>  
                    <a href="#sec-improvements" class="nav-link px-2.5 py-1.5 rounded-lg hover:bg-white dark:hover:bg-gridnavy-700 text-slate-700 dark:text-slate-200 transition-colors" data-i18n="nav_imp">الداش بورد والتحسين</a>  
                    <a href="#sec-skills" class="nav-link px-2.5 py-1.5 rounded-lg hover:bg-white dark:hover:bg-gridnavy-700 text-slate-700 dark:text-slate-200 transition-colors" data-i18n="nav_skills">القدرات واللغات</a>  
                </nav>  
  
                <div class="flex items-center gap-2 shrink-0">  
                    <button onclick="openBriefModal()" class="hidden sm:flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-bold bg-emeraldgrid-500/15 hover:bg-emeraldgrid-500/25 text-emeraldgrid-700 dark:text-emeraldgrid-300 border border-emeraldgrid-500/30 transition-all cursor-pointer">  
                        <i data-lucide="presentation" class="w-4 h-4"></i>  
                        <span data-i18n="btn_brief">ملخص اللجنة</span>  
                    </button>  
  
                    <button onclick="toggleLanguage()" class="flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-bold bg-slate-100 hover:bg-slate-200 dark:bg-gridnavy-800 dark:hover:bg-gridnavy-700 text-slate-800 dark:text-slate-100 border border-slate-200 dark:border-slate-700 transition-all cursor-pointer">  
                        <i data-lucide="globe" class="w-4 h-4 text-warmgold-500"></i>  
                        <span id="lang-btn-text">EN</span>  
                    </button>  
  
                    <button onclick="toggleTheme()" aria-label="Toggle Theme" class="p-2 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-gridnavy-800 dark:hover:bg-gridnavy-700 text-slate-700 dark:text-warmgold-400 border border-slate-200 dark:border-slate-700 transition-all cursor-pointer">  
                        <i id="theme-icon" data-lucide="sun" class="w-4 h-4"></i>  
                    </button>  
  
                    <button onclick="window.print()" class="flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-bold bg-gradient-to-r from-warmgold-400 via-warmgold-500 to-amber-500 hover:from-warmgold-300 hover:to-warmgold-500 text-slate-950 shadow-md shadow-warmgold-500/25 transition-all cursor-pointer">  
                        <i data-lucide="printer" class="w-4 h-4"></i>  
                        <span class="hidden sm:inline" data-i18n="btn_print">طباعة / PDF</span>  
                    </button>  
                </div>  
            </div>  
  
            <!-- Mobile / Tablet Anchor Strip -->  
            <div class="flex xl:hidden items-center gap-2 overflow-x-auto no-scrollbar pt-2.5 mt-2.5 border-t border-slate-200/60 dark:border-slate-800/60 text-xs font-bold">  
                <a href="#sec-nomination" class="shrink-0 px-3 py-1 rounded-lg bg-slate-100 dark:bg-gridnavy-800 text-slate-700 dark:text-slate-200" data-i18n="nav_nom">بيانات الترشح</a>  
                <a href="#sec-qualifications" class="shrink-0 px-3 py-1 rounded-lg bg-slate-100 dark:bg-gridnavy-800 text-slate-700 dark:text-slate-200" data-i18n="nav_qual">المؤهلات</a>  
                <a href="#sec-experience" class="shrink-0 px-3 py-1 rounded-lg bg-slate-100 dark:bg-gridnavy-800 text-slate-700 dark:text-slate-200" data-i18n="nav_exp">الخبرات والأقسام</a>  
                <a href="#sec-vision" class="shrink-0 px-3 py-1 rounded-lg bg-slate-100 dark:bg-gridnavy-800 text-slate-700 dark:text-slate-200" data-i18n="nav_vision">الرسالة والرؤية</a>  
                <a href="#sec-improvements" class="shrink-0 px-3 py-1 rounded-lg bg-slate-100 dark:bg-gridnavy-800 text-slate-700 dark:text-slate-200" data-i18n="nav_imp">الداش بورد والتحسين</a>  
                <a href="#sec-skills" class="shrink-0 px-3 py-1 rounded-lg bg-slate-100 dark:bg-gridnavy-800 text-slate-700 dark:text-slate-200" data-i18n="nav_skills">القدرات واللغات</a>  
            </div>  
        </div>  
    </header>  
  
    <!-- Main Content Container -->  
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8 space-y-8">  
  
        <!-- HERO & EXECUTIVE NOMINATION PITCH -->  
        <section id="sec-nomination" class="scroll-mt-24 relative overflow-hidden rounded-3xl bg-gradient-to-br from-gridnavy-900 via-gridnavy-800 to-gridnavy-950 text-white p-6 sm:p-8 lg:p-10 shadow-2xl border border-slate-700/70">  
            <div class="absolute -top-32 -right-24 w-[28rem] h-[28rem] bg-warmgold-500/15 rounded-full blur-3xl pointer-events-none"></div>  
            <div class="absolute -bottom-32 -left-24 w-[28rem] h-[28rem] bg-emeraldgrid-500/15 rounded-full blur-3xl pointer-events-none"></div>  
            <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[34rem] h-[18rem] bg-cyanpulse-500/8 rounded-full blur-3xl pointer-events-none"></div>  
  
            <div class="relative z-10 space-y-7">  
                <div class="flex flex-col lg:flex-row lg:items-start justify-between gap-6 border-b border-white/10 pb-7">  
                    <div class="space-y-3.5 max-w-3xl">  
                        <div class="inline-flex flex-wrap items-center gap-2 px-3.5 py-1.5 rounded-full bg-gradient-to-r from-warmgold-500/20 to-emeraldgrid-500/15 border border-warmgold-400/40 text-warmgold-300 text-xs sm:text-sm font-bold tracking-wide">  
                            <i data-lucide="award" class="w-4 h-4 text-warmgold-400"></i>  
                            <span data-i18n="hero_target_badge">مرشح قسم العمليات والصيانة | Operations & Maintenance Section Candidate</span>  
                        </div>  
  
                        <h1 class="font-display text-3xl sm:text-4xl lg:text-5xl font-bold tracking-tight text-white leading-[1.18]" data-i18n="hero_name">  
                            محمد أحمد حسن الشهري  
                        </h1>  
  
                        <p class="text-sm sm:text-base font-semibold text-emeraldgrid-300 flex items-center gap-2 leading-relaxed">  
                            <i data-lucide="shield-check" class="w-4 h-4 text-emeraldgrid-400 shrink-0"></i>  
                            <span data-i18n="hero_specialty">مهندس كهربائي | أنظمة القوى الكهربائية، موثوقية الشبكات، وإدارة الأصول الميدانية</span>  
                        </p>  
  
                        <!-- Strategic Framework Directly After Candidate Name -->  
                        <div id="hero-strategic-framework" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-2">  
                            <div class="p-3 rounded-xl bg-white/[0.06] border border-warmgold-400/25">  
                                <p class="text-xs sm:text-[13px] text-slate-100 leading-relaxed" data-i18n="fw_vision">  
                                    • <strong class="text-warmgold-300">الرؤية (Vision):</strong> صورة مستقبلية طموحة لما تطمح المنظمة للوصول إليه على المدى البعيد، وتجيب عن: «إلى أين نتجه؟».  
                                </p>  
                            </div>  
                            <div class="p-3 rounded-xl bg-white/[0.06] border border-emeraldgrid-400/25">  
                                <p class="text-xs sm:text-[13px] text-slate-100 leading-relaxed" data-i18n="fw_mission">  
                                    • <strong class="text-emeraldgrid-300">الرسالة (Mission):</strong> سبب وجود المنظمة ونشاطها الحالي وما تقدمه للمستفيدين، وتجيب عن: «ماذا نفعل ولمن؟».  
                                </p>  
                            </div>  
                            <div class="p-3 rounded-xl bg-white/[0.06] border border-cyanpulse-400/25">  
                                <p class="text-xs sm:text-[13px] text-slate-100 leading-relaxed" data-i18n="fw_values">  
                                    • <strong class="text-cyanpulse-300">القيم (Values):</strong> المبادئ والمعتقدات التي تحكم سلوك أفراد المنظمة وقراراتهم اليومية.  
                                </p>  
                            </div>  
                            <div class="p-3 rounded-xl bg-white/[0.06] border border-amber-400/25">  
                                <p class="text-xs sm:text-[13px] text-slate-100 leading-relaxed" data-i18n="fw_goals">  
                                    • <strong class="text-amber-300">الأهداف (Goals):</strong> النتائج المحددة والقابلة للقياس التي تترجم الرؤية والرسالة إلى خطوات عملية.  
                                </p>  
                            </div>  
                        </div>  
  
                        <!-- Executive Quick Identity Strip -->  
                        <div class="flex flex-wrap items-center gap-2 pt-1 text-xs font-semibold text-slate-300">  
                            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-lg bg-white/[0.06] border border-white/10">  
                                <i data-lucide="clock-4" class="w-3.5 h-3.5 text-warmgold-400"></i>  
                                <span data-i18n="hero_exp_pill">خبرة متواصلة 2011 – الآن (15+ سنة)</span>  
                            </span>  
                            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-lg bg-white/[0.06] border border-white/10">  
                                <i data-lucide="graduation-cap" class="w-3.5 h-3.5 text-emeraldgrid-400"></i>  
                                <span data-i18n="hero_deg_pill">ماجستير هندسة كهربائية + ماجستير إدارة هندسية</span>  
                            </span>  
                        </div>  
                    </div>  
  
                    <div class="flex flex-col sm:flex-row lg:flex-col gap-2.5 shrink-0 lg:w-80">  
                        <div class="flex items-center gap-2.5 px-3.5 py-2.5 rounded-xl bg-white/[0.06] border border-white/10 text-xs sm:text-sm text-slate-200">  
                            <i data-lucide="map-pin" class="w-4 h-4 text-warmgold-400 shrink-0"></i>  
                            <span data-i18n="contact_loc">المملكة العربية السعودية</span>  
                            <span class="mx-1 text-white/20">|</span>  
                            <span class="text-emeraldgrid-300 font-bold" data-i18n="org_short">الشركة السعودية للطاقة</span>  
                        </div>  
  
                        <div class="flex items-center justify-between gap-3 px-3.5 py-2 rounded-xl bg-white/[0.06] border border-white/10 text-xs sm:text-sm text-slate-200">  
                            <a href="tel:+966553696605" class="flex items-center gap-2.5 hover:text-warmgold-300 transition-colors">  
                                <i data-lucide="phone" class="w-4 h-4 text-emeraldgrid-400 shrink-0"></i>  
                                <span dir="ltr" class="font-semibold tabular-nums">+966 55 369 6605</span>  
                            </a>  
                            <button onclick="copyText('+966 55 369 6605', 'phone')" class="p-1.5 rounded-lg bg-white/10 hover:bg-warmgold-500 hover:text-slate-950 text-slate-200 transition-colors cursor-pointer no-print" title="Copy Phone">  
                                <i data-lucide="copy" class="w-3.5 h-3.5"></i>  
                            </button>  
                        </div>  
  
                        <div class="flex items-center justify-between gap-3 px-3.5 py-2 rounded-xl bg-white/[0.06] border border-white/10 text-xs sm:text-sm text-slate-200">  
                            <a href="mailto:mohammed.a.alshehri@hotmail.com" class="flex items-center gap-2.5 hover:text-warmgold-300 transition-colors min-w-0">  
                                <i data-lucide="mail" class="w-4 h-4 text-cyanpulse-400 shrink-0"></i>  
                                <span dir="ltr" class="font-medium truncate">mohammed.a.alshehri@hotmail.com</span>  
                            </a>  
                            <button onclick="copyText('mohammed.a.alshehri@hotmail.com', 'email')" class="p-1.5 rounded-lg bg-white/10 hover:bg-warmgold-500 hover:text-slate-950 text-slate-200 transition-colors shrink-0 cursor-pointer no-print" title="Copy Email">  
                                <i data-lucide="copy" class="w-3.5 h-3.5"></i>  
                            </button>  
                        </div>  
  
                        <a href="https://mohammedalshehri007.github.io/Magarda/" target="_blank" rel="noopener noreferrer" class="flex items-center justify-between gap-2.5 px-4 py-2.5 rounded-xl bg-gradient-to-r from-warmgold-400 via-warmgold-500 to-amber-500 hover:from-warmgold-300 hover:to-warmgold-500 text-slate-950 text-xs sm:text-sm font-bold shadow-lg shadow-warmgold-500/25 transition-all group">  
                            <span class="flex items-center gap-2 truncate">  
                                <i data-lucide="layout-dashboard" class="w-4 h-4 text-slate-950 shrink-0"></i>  
                                <span class="truncate" data-i18n="hero_dashboard_btn">داش بورد الأداء التشغيلي المباشر</span>  
                            </span>  
                            <i data-lucide="external-link" class="w-3.5 h-3.5 text-slate-950 group-hover:translate-x-0.5 transition-transform shrink-0"></i>  
                        </a>  
                    </div>  
                </div>  
  
                <!-- Executive Statement & Strategic Alignment -->  
                <div class="relative rounded-2xl bg-gradient-to-bl from-white/[0.08] via-white/[0.04] to-transparent border-r-4 border-r-warmgold-400 border border-white/10 p-5 sm:p-7 backdrop-blur-md space-y-4">  
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">  
                        <div class="flex items-center gap-2.5">  
                            <div class="w-9 h-9 rounded-xl bg-warmgold-500/20 border border-warmgold-400/35 flex items-center justify-center text-warmgold-300">  
                                <i data-lucide="file-badge-2" class="w-4 h-4"></i>  
                            </div>  
                            <h2 class="font-display text-sm sm:text-base font-bold text-warmgold-300" data-i18n="pitch_title">  
                                البيانات التقديمية للترشح (ملخص الجاهزية لقسم العمليات والصيانة)  
                            </h2>  
                        </div>  
                        <span class="self-start sm:self-auto text-[11px] font-bold px-3 py-1 rounded-full bg-emeraldgrid-500/15 text-emeraldgrid-300 border border-emeraldgrid-500/30" data-i18n="pitch_tag">لجنة التقييم والاختيار</span>  
                    </div>  
  
                    <p class="text-sm sm:text-[15px] text-slate-100 leading-[1.85]" data-i18n="pitch_body">  
                        أتقدم بملفي المهني والهندسي للترشح في <strong>قسم العمليات والصيانة</strong> مستنداً إلى مسيرة عملية متواصلة تمتد لأكثر من <strong>15 عاماً (2011 – الآن)</strong> داخل <strong>الشركة السعودية للطاقة</strong>. بدأت مسيرتي من الميدان في أعمال التشغيل الفني والصيانة الوقائية والتصحيحية، وتدرجت عبر محطات فنية وهندسية شاملة غطّت كامل دورة حياة الشبكة الكهربائية: بدءاً من التشغيل الميداني وضمان استمرارية الخدمة، مروراً بضمان الجودة الفنية ومتابعة تنفيذ مشاريع البنية التحتية، وصولاً إلى أعمال الوقاية وأتمتة الشبكات الذكية وتخطيط وتحسين الشبكات. يدعم هذه الخبرة العملية تأهيل أكاديمي مزدوج يجمع بين <strong>ماجستير الهندسة الكهربائية</strong> و<strong>ماجستير الإدارة الهندسية (قيد الإنجاز)</strong>، مما يمنحني القدرة على ربط التحليل الهندسي الدقيق بالتنفيذ الميداني الآمن لرفع موثوقية الأصول وتقليص زمن الانقطاعات.  
                    </p>  
  
                    <div class="pt-4 border-t border-white/10 flex flex-col lg:flex-row lg:items-center justify-between gap-4">  
                        <p class="text-xs sm:text-sm text-emeraldgrid-200 leading-[1.8]" data-i18n="pitch_strategic_add">  
                            سأعمل على تنفيذ <strong>إعادة دراسة شاملة للشبكات</strong> لتحسين توزيع الأحمال ورفع الاعتمادية، وأسعى للتميز عبر <strong>أتمتة كافة الأعمال وعكسها لحظياً</strong> بما يتوافق مع <strong>دليل الشركة ومستهدفاتها</strong>، مع التركيز المباشر على <strong>تحسين الموثوقية ورفع كفاءة الشبكة وتحقيق رضا العملاء وتقليل الشكاوى</strong>، و<strong>تقليل الفاقد والتكاليف التشغيلية</strong>، والالتزام بـ <strong>المعايير المضمونة</strong>، و<strong>تقليل الانقطاعات والبلاغات</strong> و<strong>رفع المستهدفات</strong>.  
                        </p>  
                        <a href="https://mohammedalshehri007.github.io/Magarda/" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-white/10 hover:bg-white/15 border border-warmgold-400/40 text-warmgold-300 text-xs font-bold transition-all shrink-0">  
                            <i data-lucide="bar-chart-2" class="w-4 h-4 text-warmgold-400"></i>  
                            <span data-i18n="dashboard_link_label">استعراض منصة الداش بورد الشاملة (الأداء التشغيلي)</span>  
                            <i data-lucide="arrow-up-left" class="w-3.5 h-3.5"></i>  
                        </a>  
                    </div>  
                </div>  
  
                <div>  
                    <div class="flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-slate-300 mb-3.5">  
                        <i data-lucide="sparkles" class="w-4 h-4 text-warmgold-400"></i>  
                        <span data-i18n="pillars_heading">مرتكزات التميز والقيمة المضافة للترشح</span>  
                    </div>  
                    <div id="nomination-pillars-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>  
                </div>  
            </div>  
        </section>  
  
        <!-- SECTION 01: المؤهلات الأكاديمية -->  
        <section id="sec-qualifications" class="scroll-mt-24 bg-white dark:bg-gridnavy-900 rounded-3xl p-6 sm:p-8 exec-card border border-slate-200/80 dark:border-slate-800/90">  
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-6">  
                <div>  
                    <div class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-warmgold-600 dark:text-warmgold-400 mb-1">  
                        <span class="w-2 h-2 rounded-full bg-warmgold-500"></span>  
                        <span data-i18n="sec1_kicker">01 • التأهيل العلمي والأكاديمي</span>  
                    </div>  
                    <h2 class="text-xl sm:text-2xl font-bold text-slate-900 dark:text-white flex items-center gap-2.5">  
                        <i data-lucide="graduation-cap" class="w-6 h-6 text-warmgold-500"></i>  
                        <span data-i18n="sec1_title">المؤهلات الأكاديمية والتأهيل الهندسي</span>  
                    </h2>  
                </div>  
                <span class="self-start sm:self-center text-xs font-bold px-3.5 py-1.5 rounded-xl bg-warmgold-500/10 text-warmgold-700 dark:text-warmgold-300 border border-warmgold-500/25" data-i18n="sec1_badge">  
                    تأهيل مزدوج: الهندسة الكهربائية + الإدارة الهندسية  
                </span>  
            </div>  
  
            <div id="qualifications-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-4"></div>  
        </section>  
  
        <!-- SECTION 02: الخبرات والأقسام (2011 – الآن) -->  
        <section id="sec-experience" class="scroll-mt-24 bg-white dark:bg-gridnavy-900 rounded-3xl p-6 sm:p-8 exec-card border border-slate-200/80 dark:border-slate-800/90">  
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">  
                <div>  
                    <div class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-emeraldgrid-600 dark:text-emeraldgrid-400 mb-1">  
                        <span class="w-2 h-2 rounded-full bg-emeraldgrid-500"></span>  
                        <span data-i18n="sec5_kicker">02 • السجل العملي والميداني (2011 – الآن)</span>  
                    </div>  
                    <h2 class="text-xl sm:text-2xl font-bold text-slate-900 dark:text-white flex items-center gap-2.5">  
                        <i data-lucide="wrench" class="w-6 h-6 text-emeraldgrid-500"></i>  
                        <span data-i18n="sec5_title">الخبرات والأقسام والمراكز</span>  
                    </h2>  
                    <p class="text-xs sm:text-sm text-slate-500 dark:text-slate-400 mt-1" data-i18n="sec5_sub">  
                        الشركة السعودية للطاقة — تسلسل زمني للأقسام والمراكز من 2011 إلى الآن  
                    </p>  
                </div>  
  
                <div class="flex flex-wrap gap-1.5 bg-slate-100 dark:bg-gridnavy-950 p-1.5 rounded-xl border border-slate-200 dark:border-slate-800 no-print">  
                    <button onclick="filterWorks('all')" id="work-filter-all" class="work-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-warmgold-500 text-slate-950 shadow-sm transition-all cursor-pointer" data-i18n="wf_all">الكل (7)</button>  
                    <button onclick="filterWorks('ops')" id="work-filter-ops" class="work-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white transition-all cursor-pointer" data-i18n="wf_ops">العمليات والصيانة والمراكز</button>  
                    <button onclick="filterWorks('projects')" id="work-filter-projects" class="work-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white transition-all cursor-pointer" data-i18n="wf_proj">التخطيط والإنشاءات والأتمتة والتحسين</button>  
                </div>  
            </div>  
  
            <div id="experience-timeline" class="relative border-s-2 border-emeraldgrid-500/30 dark:border-emeraldgrid-500/25 ms-3 space-y-5"></div>  
        </section>  
  
        <!-- SECTION 03: الرسالة والرؤية -->  
        <section id="sec-vision" class="scroll-mt-24 grid grid-cols-1 lg:grid-cols-2 gap-6">  
            <div class="relative overflow-hidden bg-white dark:bg-gridnavy-900 rounded-3xl p-6 sm:p-8 exec-card border border-slate-200/80 dark:border-slate-800/90 hover:border-emeraldgrid-500/50 transition-all group">  
                <div class="absolute top-0 end-0 w-36 h-36 bg-emeraldgrid-500/5 rounded-bl-full pointer-events-none"></div>  
                <div class="flex items-center gap-3.5 mb-4">  
                    <div class="w-12 h-12 rounded-2xl bg-emeraldgrid-500/10 text-emeraldgrid-600 dark:text-emeraldgrid-400 flex items-center justify-center border border-emeraldgrid-500/20 group-hover:scale-105 transition-transform">  
                        <i data-lucide="compass" class="w-6 h-6"></i>  
                    </div>  
                    <div>  
                        <span class="text-xs font-bold uppercase tracking-wider text-emeraldgrid-600 dark:text-emeraldgrid-400" data-i18n="mission_kicker">03 • الالتزام التشغيلي والميداني</span>  
                        <h2 class="text-xl sm:text-2xl font-bold text-slate-900 dark:text-white" data-i18n="mission_title">الرسالة المهنية (Mission)</h2>  
                    </div>  
                </div>  
                <p class="text-sm sm:text-[15px] text-slate-700 dark:text-slate-300 leading-[1.85]" data-i18n="mission_text">  
                    تنفيذ إعادة دراسة شاملة للشبكات ورفع جاهزية الأصول الكهربائية، وأتمتة كافة الأعمال وعكس بياناتها ومؤشراتها عبر لوحة متابعة الأداء التشغيلي التفاعلية (https://mohammedalshehri007.github.io/Magarda/) بما يتوافق مع دليل الشركة ومستهدفاتها، لتقليل الفاقد والتكاليف التشغيلية، والالتزام بالمعايير المضمونة، وتحسين الموثوقية ورفع كفاءة الشبكة وتحقيق رضا العملاء وتقليل الشكاوى والانقطاعات والبلاغات ورفع المستهدفات وفق معايير السلامة (Zero-Harm HSE).  
                </p>  
            </div>  
  
            <div class="relative overflow-hidden bg-white dark:bg-gridnavy-900 rounded-3xl p-6 sm:p-8 exec-card border border-slate-200/80 dark:border-slate-800/90 hover:border-warmgold-500/50 transition-all group">  
                <div class="absolute top-0 end-0 w-36 h-36 bg-warmgold-500/5 rounded-bl-full pointer-events-none"></div>  
                <div class="flex items-center gap-3.5 mb-4">  
                    <div class="w-12 h-12 rounded-2xl bg-warmgold-500/10 text-warmgold-600 dark:text-warmgold-400 flex items-center justify-center border border-warmgold-500/20 group-hover:scale-105 transition-transform">  
                        <i data-lucide="eye" class="w-6 h-6"></i>  
                    </div>  
                    <div>  
                        <span class="text-xs font-bold uppercase tracking-wider text-warmgold-600 dark:text-warmgold-400" data-i18n="vision_kicker">03 • التوجه المستقبلي للقسم</span>  
                        <h2 class="text-xl sm:text-2xl font-bold text-slate-900 dark:text-white" data-i18n="vision_title">الرؤية المهنية (Vision)</h2>  
                    </div>  
                </div>  
                <p class="text-sm sm:text-[15px] text-slate-700 dark:text-slate-300 leading-[1.85]" data-i18n="vision_text">  
                    الارتقاء بمنظومة العمليات والصيانة نحو الريادة في موثوقية الشبكات واستدامة الأصول، عبر أتمتة الأعمال وعكسها بدقة في الأداء التشغيلي وفق دليل الشركة ومستهدفاتها، لتحقيق أقل معدل للانقطاعات والفاقد والتكاليف التشغيلية والبلاغات والشكاوى، وأعلى مستويات تحسين الموثوقية ورفع كفاءة الشبكة والالتزام بالمعايير المضمونة ورضا العملاء.  
                </p>  
            </div>  
        </section>  
  
        <!-- SECTION 04: الداش بورد التفاعلي والخطط التحسينية -->  
        <section id="sec-improvements" class="scroll-mt-24 space-y-6">  
            <div class="bg-white dark:bg-gridnavy-900 rounded-3xl p-6 sm:p-8 exec-card border border-slate-200/80 dark:border-slate-800/90 space-y-6">  
                <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4 border-b border-slate-200/80 dark:border-slate-800 pb-5">  
                    <div>  
                        <div class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-cyanpulse-600 dark:text-cyanpulse-400 mb-1">  
                            <span class="w-2 h-2 rounded-full bg-cyanpulse-500 animate-pulse"></span>  
                            <span data-i18n="cmd_kicker">04 • غرفة متابعة الأداء التشغيلي التفاعلية (O&M Dashboard) • تحديث مباشر 2026-12-05</span>  
                        </div>  
                        <h2 class="text-xl sm:text-2xl font-bold text-slate-900 dark:text-white flex items-center gap-2.5">  
                            <i data-lucide="activity" class="w-6 h-6 text-warmgold-500"></i>  
                            <span data-i18n="cmd_title">لوحة قياس الأثر التشغيلي والخطط التحسينية</span>  
                        </h2>  
                        <p class="text-xs sm:text-sm text-slate-500 dark:text-slate-400 mt-1" data-i18n="cmd_sub">  
                            تبديل المرحلة الزمنية يحدّث المؤشرات والرسوم البيانية لحظياً لعكس الأداء التشغيلي وفق دليل الشركة ومستهدفاتها  
                        </p>  
                    </div>  
  
                    <div class="inline-flex items-center gap-1.5 bg-slate-100 dark:bg-gridnavy-950 p-1.5 rounded-2xl border border-slate-200 dark:border-slate-800 self-start lg:self-auto no-print">  
                        <button onclick="setScenario('baseline')" id="scen-baseline" class="scen-btn px-3.5 py-2 rounded-xl text-xs font-bold text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white transition-all cursor-pointer" data-i18n="scen_base">الوضع الأساسي</button>  
                        <button onclick="setScenario('day30')" id="scen-day30" class="scen-btn px-3.5 py-2 rounded-xl text-xs font-bold text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white transition-all cursor-pointer" data-i18n="scen_30">مرحلة 30 يوماً</button>  
                        <button onclick="setScenario('day90')" id="scen-day90" class="scen-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-warmgold-500 text-slate-950 shadow-sm transition-all cursor-pointer" data-i18n="scen_90">مستهدف 90 يوماً</button>  
                    </div>  
                </div>  
  
                <div id="kpi-command-cards" class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4"></div>  
            </div>  
  
            <div class="bg-white dark:bg-gridnavy-900 rounded-3xl p-6 sm:p-8 exec-card border border-slate-200/80 dark:border-slate-800/90">  
                <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-4 mb-6">  
                    <div>  
                        <div class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-emeraldgrid-600 dark:text-emeraldgrid-400 mb-1">  
                            <span class="w-2 h-2 rounded-full bg-emeraldgrid-500"></span>  
                            <span data-i18n="sec3_kicker">مبادرات التطوير التشغيلي</span>  
                        </div>  
                        <h3 class="text-lg sm:text-xl font-bold text-slate-900 dark:text-white flex items-center gap-2">  
                            <i data-lucide="sliders" class="w-5 h-5 text-warmgold-500"></i>  
                            <span data-i18n="sec3_title">الخطط التحسينية المقترحة لقسم العمليات والصيانة</span>  
                        </h3>  
                        <p class="text-xs sm:text-sm text-slate-500 dark:text-slate-400 mt-1" data-i18n="sec3_sub">  
                            أربعة محاور عمل تطبيقية لإعادة دراسة الشبكات، وأتمتة الأعمال وعكسها في الأداء التشغيلي، وخفض الفاقد والتكاليف والانقطاعات والبلاغات، وتحسين الموثوقية وكفاءة الشبكة ورضا العملاء وتقليل الشكاوى ورفع المستهدفات  
                        </p>  
                    </div>  
  
                    <div class="flex flex-wrap gap-1.5 bg-slate-100 dark:bg-gridnavy-950 p-1.5 rounded-xl border border-slate-200 dark:border-slate-800 no-print">  
                        <button onclick="selectImprovementTab('all')" id="imp-tab-all" class="imp-tab px-3 py-1.5 rounded-lg text-xs font-bold bg-warmgold-500 text-slate-950 shadow-sm transition-all cursor-pointer" data-i18n="tab_all_pillars">جميع المحاور (4)</button>  
                        <button onclick="selectImprovementTab(0)" id="imp-tab-0" class="imp-tab px-3 py-1.5 rounded-lg text-xs font-bold text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white transition-all cursor-pointer" data-i18n="tab_p1">إعادة الدراسة والفاقد</button>  
                        <button onclick="selectImprovementTab(1)" id="imp-tab-1" class="imp-tab px-3 py-1.5 rounded-lg text-xs font-bold text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white transition-all cursor-pointer" data-i18n="tab_p2">الأتمتة والأداء التشغيلي</button>  
                        <button onclick="selectImprovementTab(2)" id="imp-tab-2" class="imp-tab px-3 py-1.5 rounded-lg text-xs font-bold text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white transition-all cursor-pointer" data-i18n="tab_p3">المعايير والانقطاعات</button>  
                        <button onclick="selectImprovementTab(3)" id="imp-tab-3" class="imp-tab px-3 py-1.5 rounded-lg text-xs font-bold text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white transition-all cursor-pointer" data-i18n="tab_p4">الموثوقية والعملاء</button>  
                    </div>  
                </div>  
  
                <div id="improvements-grid" class="grid grid-cols-1 md:grid-cols-2 gap-5"></div>  
            </div>  
  
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">  
                <div class="lg:col-span-5 bg-white dark:bg-gridnavy-900 rounded-3xl p-6 sm:p-8 exec-card border border-slate-200/80 dark:border-slate-800/90 flex flex-col justify-between">  
                    <div class="mb-4">  
                        <span class="text-xs font-bold uppercase tracking-wider text-emeraldgrid-600 dark:text-emeraldgrid-400" data-i18n="chart_dist_kicker">التوزيع الزمني للخبرات</span>  
                        <h3 class="text-lg font-bold text-slate-900 dark:text-white flex items-center gap-2 mt-1">  
                            <i data-lucide="pie-chart" class="w-5 h-5 text-emeraldgrid-500"></i>  
                            <span data-i18n="chart_dist_title">توزيع سنوات الخبرة حسب المجال الفني</span>  
                        </h3>  
                        <p class="text-xs text-slate-500 dark:text-slate-400 mt-1" data-i18n="chart_dist_sub">توزيع السنوات من 2011 إلى الآن حسب الأقسام والمراكز</p>  
                    </div>  
                    <div class="relative h-64 w-full">  
                        <canvas id="domainDistributionChart"></canvas>  
                    </div>  
                </div>  
  
                <div class="lg:col-span-7 bg-white dark:bg-gridnavy-900 rounded-3xl p-6 sm:p-8 exec-card border border-slate-200/80 dark:border-slate-800/90 flex flex-col justify-between">  
                    <div class="mb-4">  
                        <span class="text-xs font-bold uppercase tracking-wider text-warmgold-600 dark:text-warmgold-400" data-i18n="sec6_kicker">الأثر التشغيلي المستهدف</span>  
                        <h3 class="text-lg font-bold text-slate-900 dark:text-white flex items-center gap-2 mt-1">  
                            <i data-lucide="bar-chart-3" class="w-5 h-5 text-warmgold-500"></i>  
                            <span id="kpi-chart-heading" data-i18n="sec6_chart_title">مؤشرات التحسن المستهدفة للأداء التشغيلي (مستهدف 90 يوماً)</span>  
                        </h3>  
                        <p class="text-xs text-slate-500 dark:text-slate-400 mt-1" data-i18n="sec6_chart_sub">الالتزام بالمعايير المضمونة، الأتمتة ورفع المستهدفات، تحسين الموثوقية وكفاءة الشبكة ورضا العملاء، وخفض الفاقد والتكاليف والانقطاعات والبلاغات والشكاوى</p>  
                    </div>  
                    <div class="relative h-64 w-full">  
                        <canvas id="kpiImpactChart"></canvas>  
                    </div>  
                </div>  
            </div>  
        </section>  
  
        <!-- SECTION 06: القدرات الرقمية واللغات -->  
        <section id="sec-skills" class="scroll-mt-24 bg-white dark:bg-gridnavy-900 rounded-3xl p-6 sm:p-8 exec-card border border-slate-200/80 dark:border-slate-800/90">  
            <div class="mb-6">  
                <div class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-emeraldgrid-600 dark:text-emeraldgrid-400 mb-1">  
                    <span class="w-2 h-2 rounded-full bg-emeraldgrid-500"></span>  
                    <span data-i18n="sec6_num_kicker">06 • الأدوات الهندسية والتحليلية واللغات</span>  
                </div>  
                <h2 class="text-xl sm:text-2xl font-bold text-slate-900 dark:text-white flex items-center gap-2.5">  
                    <i data-lucide="cpu" class="w-6 h-6 text-emeraldgrid-500"></i>  
                    <span data-i18n="tools_heading">القدرات الرقمية والأنظمة الهندسية واللغات</span>  
                </h2>  
            </div>  
  
            <div class="mb-6 p-4 sm:p-5 rounded-2xl bg-gradient-to-l from-warmgold-500/12 via-emeraldgrid-500/10 to-cyanpulse-500/10 border border-warmgold-500/30 flex flex-col md:flex-row md:items-center justify-between gap-4">  
                <div class="flex items-start gap-3.5">  
                    <div class="w-11 h-11 rounded-xl bg-warmgold-500 text-slate-950 flex items-center justify-center shrink-0 shadow-md shadow-warmgold-500/20">  
                        <i data-lucide="monitor-check" class="w-5 h-5"></i>  
                    </div>  
                    <div>  
                        <h3 class="text-sm sm:text-base font-bold text-slate-900 dark:text-white" data-i18n="dashboard_card_title">  
                            منصة الداش بورد التفاعلية لعرض البيانات والمؤشرات (الأداء التشغيلي)  
                        </h3>  
                        <p class="text-xs sm:text-sm text-slate-600 dark:text-slate-300 mt-0.5 leading-relaxed" data-i18n="dashboard_card_desc">  
                            تضم كافة البيانات والمؤشرات التشغيلية وتحليلات الشبكة لعكس الأعمال المؤتمتة لحظياً وفق دليل الشركة ومستهدفاتها لدعم اتخاذ القرار ومتابعة المعايير المضمونة ورضا العملاء.  
                        </p>  
                    </div>  
                </div>  
                <a href="https://mohammedalshehri007.github.io/Magarda/" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-gridnavy-900 dark:bg-warmgold-500 text-white dark:text-slate-950 hover:opacity-95 text-xs font-bold transition-all shrink-0">  
                    <span data-i18n="dashboard_visit_btn">فتح داش بورد الأداء التشغيلي</span>  
                    <i data-lucide="external-link" class="w-4 h-4"></i>  
                </a>  
            </div>  
  
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">  
                <div id="digital-tools-list" class="lg:col-span-8 grid grid-cols-1 sm:grid-cols-2 gap-4"></div>  
  
                <div class="lg:col-span-4 space-y-4 bg-slate-50/90 dark:bg-gridnavy-950/70 p-5 rounded-2xl border border-slate-200/80 dark:border-slate-800">  
                    <h3 class="text-xs font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400" data-i18n="lang_heading">اللغات ومهارات التواصل الفني</h3>  
                    <div class="space-y-3">  
                        <div class="p-3.5 rounded-xl bg-white dark:bg-gridnavy-900 border border-slate-200/80 dark:border-slate-800 flex items-center justify-between">  
                            <div>  
                                <p class="text-sm font-bold text-slate-900 dark:text-white" data-i18n="lang_ar_name">اللغة العربية</p>  
                                <p class="text-xs font-semibold text-emeraldgrid-600 dark:text-emeraldgrid-400" data-i18n="lang_ar_desc">اللغة الأم (Native)</p>  
                            </div>  
                            <span class="text-xs font-bold px-2.5 py-1 rounded-lg bg-emeraldgrid-500/10 text-emeraldgrid-600 dark:text-emeraldgrid-400 tabular-nums">100%</span>  
                        </div>  
  
                        <div class="p-3.5 rounded-xl bg-white dark:bg-gridnavy-900 border border-slate-200/80 dark:border-slate-800 flex items-center justify-between">  
                            <div>  
                                <p class="text-sm font-bold text-slate-900 dark:text-white" data-i18n="lang_en_name">اللغة الإنجليزية</p>  
                                <p class="text-xs font-semibold text-warmgold-600 dark:text-warmgold-400" data-i18n="lang_en_desc">متقدم (Advanced)</p>  
                            </div>  
                            <span class="text-xs font-bold px-2.5 py-1 rounded-lg bg-warmgold-500/10 text-warmgold-600 dark:text-warmgold-400 tabular-nums">C1</span>  
                        </div>  
                    </div>  
                </div>  
            </div>  
        </section>  
  
    </main>  
  
    <!-- Committee Executive Brief Modal -->  
    <div id="brief-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-950/75 backdrop-blur-sm no-print" onclick="if(event.target === this) closeBriefModal()">  
        <div class="w-full max-w-2xl rounded-3xl bg-white dark:bg-gridnavy-900 border border-slate-200 dark:border-slate-800 shadow-2xl p-6 sm:p-8 space-y-5">  
            <div class="flex items-center justify-between border-b border-slate-200 dark:border-slate-800 pb-4">  
                <div class="flex items-center gap-2.5">  
                    <div class="w-9 h-9 rounded-xl bg-warmgold-500/15 text-warmgold-500 flex items-center justify-center">  
                        <i data-lucide="presentation" class="w-5 h-5"></i>  
                    </div>  
                    <div>  
                        <h3 class="text-base sm:text-lg font-bold text-slate-900 dark:text-white" data-i18n="modal_title">ملخص تنفيذي سريع للجنة التقييم</h3>  
                        <p class="text-xs text-slate-500 dark:text-slate-400" data-i18n="modal_sub">م. محمد أحمد حسن الشهري • قسم العمليات والصيانة</p>  
                    </div>  
                </div>  
                <button onclick="closeBriefModal()" class="p-2 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-gridnavy-800 dark:hover:bg-gridnavy-700 text-slate-600 dark:text-slate-300 cursor-pointer">  
                    <i data-lucide="x" class="w-4 h-4"></i>  
                </button>  
            </div>  
            <div id="modal-points" class="space-y-3 text-xs sm:text-sm text-slate-700 dark:text-slate-300 leading-[1.8] tabular-nums"></div>  
            <div class="flex items-center justify-end gap-2 pt-3 border-t border-slate-200 dark:border-slate-800">  
                <button onclick="closeBriefModal()" class="px-4 py-2 rounded-xl text-xs font-bold bg-warmgold-500 text-slate-950 hover:bg-warmgold-400 cursor-pointer" data-i18n="modal_close">إغلاق</button>  
            </div>  
        </div>  
    </div>  
  
    <!-- Footer -->  
    <footer class="border-t border-slate-200 dark:border-slate-800 mt-12 py-6 bg-white/60 dark:bg-gridnavy-900/60">  
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-slate-500 dark:text-slate-400">  
            <p class="font-semibold" data-i18n="footer_copy">© 2026 محمد أحمد حسن الشهري — داش بورد الأداء التشغيلي وملف الترشح التنفيذي لقسم العمليات والصيانة (محدّث 2026-12-05)</p>  
            <p data-i18n="footer_domain">أنظمة القوى الكهربائية • العمليات والصيانة • المملكة العربية السعودية</p>  
        </div>  
    </footer>  
  
    <script>  
        let currentLang = 'ar';  
        let selectedImpTab = 'all';  
        let selectedWorkFilter = 'all';  
        let currentScenario = 'day90';  
        let domainChart = null;  
        let kpiChart = null;  
  
        const dictionary = {  
            ar: {  
                nav_brand: "داش بورد الأداء التشغيلي والترشح التنفيذي | العمليات والصيانة",  
                nav_status: "نشط • جاهز للتنفيذ الميداني",  
                nav_sub: "الشركة السعودية للطاقة • مسار هندسي وميداني متكامل منذ 2011",  
                nav_nom: "بيانات الترشح",  
                nav_qual: "المؤهلات",  
                nav_exp: "الخبرات والأقسام",  
                nav_vision: "الرسالة والرؤية",  
                nav_imp: "الداش بورد والتحسين",  
                nav_skills: "القدرات واللغات",  
                btn_brief: "ملخص اللجنة",  
                btn_print: "طباعة / PDF",  
                hero_target_badge: "مرشح قسم العمليات والصيانة | Operations & Maintenance Section Candidate",  
                hero_name: "محمد أحمد حسن الشهري",  
                fw_vision: "• <strong>الرؤية (Vision):</strong> صورة مستقبلية طموحة لما تطمح المنظمة للوصول إليه على المدى البعيد، وتجيب عن: «إلى أين نتجه؟».",  
                fw_mission: "• <strong>الرسالة (Mission):</strong> سبب وجود المنظمة ونشاطها الحالي وما تقدمه للمستفيدين، وتجيب عن: «ماذا نفعل ولمن؟».",  
                fw_values: "• <strong>القيم (Values):</strong> المبادئ والمعتقدات التي تحكم سلوك أفراد المنظمة وقراراتهم اليومية.",  
                fw_goals: "• <strong>الأهداف (Goals):</strong> النتائج المحددة والقابلة للقياس التي تترجم الرؤية والرسالة إلى خطوات عملية.",  
                hero_specialty: "مهندس كهربائي | أنظمة القوى الكهربائية، موثوقية الشبكات، وإدارة الأصول الميدانية",  
                hero_exp_pill: "خبرة متواصلة 2011 – الآن (15+ سنة)",  
                hero_deg_pill: "ماجستير هندسة كهربائية + ماجستير إدارة هندسية",  
                hero_dashboard_btn: "داش بورد الأداء التشغيلي المباشر",  
                dashboard_link_label: "استعراض منصة الداش بورد الشاملة (الأداء التشغيلي)",  
                dashboard_card_title: "منصة الداش بورد التفاعلية لعرض البيانات والمؤشرات (الأداء التشغيلي)",  
                dashboard_card_desc: "تضم كافة البيانات والمؤشرات التشغيلية وتحليلات الشبكة لعكس الأعمال المؤتمتة لحظياً وفق دليل الشركة ومستهدفاتها لدعم اتخاذ القرار ومتابعة المعايير المضمونة ورضا العملاء.",  
                dashboard_visit_btn: "فتح داش بورد الأداء التشغيلي",  
                contact_loc: "المملكة العربية السعودية",  
                org_short: "الشركة السعودية للطاقة",  
                pitch_title: "البيانات التقديمية للترشح (ملخص الجاهزية لقسم العمليات والصيانة)",  
                pitch_tag: "لجنة التقييم والاختيار",  
                pitch_body: "أتقدم بملفي المهني والهندسي للترشح في <strong>قسم العمليات والصيانة</strong> مستنداً إلى مسيرة عملية متواصلة تمتد لأكثر من <strong>15 عاماً (2011 – الآن)</strong> داخل <strong>الشركة السعودية للطاقة</strong>. بدأت مسيرتي من الميدان في أعمال التشغيل الفني والصيانة الوقائية والتصحيحية، وتدرجت عبر محطات فنية وهندسية شاملة غطّت كامل دورة حياة الشبكة الكهربائية: بدءاً من التشغيل الميداني وضمان استمرارية الخدمة، مروراً بضمان الجودة الفنية ومتابعة تنفيذ مشاريع البنية التحتية، وصولاً إلى أعمال الوقاية وأتمتة الشبكات الذكية وتخطيط وتحسين الشبكات. يدعم هذه الخبرة العملية تأهيل أكاديمي مزدوج يجمع بين <strong>ماجستير الهندسة الكهربائية</strong> و<strong>ماجستير الإدارة الهندسية (قيد الإنجاز)</strong>، مما يمنحني القدرة على ربط التحليل الهندسي الدقيق بالتنفيذ الميداني الآمن لرفع موثوقية الأصول وتقليص زمن الانقطاعات.",  
                pitch_strategic_add: "سأعمل على تنفيذ <strong>إعادة دراسة شاملة للشبكات</strong> لتحسين توزيع الأحمال ورفع الاعتمادية، وأسعى للتميز عبر <strong>أتمتة كافة الأعمال وعكسها لحظياً</strong> بما يتوافق مع <strong>دليل الشركة ومستهدفاتها</strong>، مع التركيز المباشر على <strong>تحسين الموثوقية ورفع كفاءة الشبكة وتحقيق رضا العملاء وتقليل الشكاوى</strong>، و<strong>تقليل الفاقد والتكاليف التشغيلية</strong>، والالتزام بـ <strong>المعايير المضمونة</strong>، و<strong>تقليل الانقطاعات والبلاغات</strong> و<strong>رفع المستهدفات</strong>.",  
                pillars_heading: "مرتكزات التميز والقيمة المضافة للترشح",  
                sec1_kicker: "01 • التأهيل العلمي والأكاديمي",  
                sec1_title: "المؤهلات الأكاديمية والتأهيل الهندسي",  
                sec1_badge: "تأهيل مزدوج: الهندسة الكهربائية + الإدارة الهندسية",  
                mission_kicker: "03 • الالتزام التشغيلي والميداني",  
                mission_title: "الرسالة المهنية (Mission)",  
                mission_text: "تنفيذ إعادة دراسة شاملة للشبكات ورفع جاهزية الأصول الكهربائية، وأتمتة كافة الأعمال وعكس بياناتها ومؤشراتها عبر لوحة متابعة الأداء التشغيلي التفاعلية (https://mohammedalshehri007.github.io/Magarda/) بما يتوافق مع دليل الشركة ومستهدفاتها، لتقليل الفاقد والتكاليف التشغيلية، والالتزام بالمعايير المضمونة، وتحسين الموثوقية ورفع كفاءة الشبكة وتحقيق رضا العملاء وتقليل الشكاوى والانقطاعات والبلاغات ورفع المستهدفات وفق معايير السلامة (Zero-Harm HSE).",  
                vision_kicker: "03 • التوجه المستقبلي للقسم",  
                vision_title: "الرؤية المهنية (Vision)",  
                vision_text: "الارتقاء بمنظومة العمليات والصيانة نحو الريادة في موثوقية الشبكات واستدامة الأصول، عبر أتمتة الأعمال وعكسها بدقة في الأداء التشغيلي وفق دليل الشركة ومستهدفاتها، لتحقيق أقل معدل للانقطاعات والفاقد والتكاليف التشغيلية والبلاغات والشكاوى، وأعلى مستويات تحسين الموثوقية ورفع كفاءة الشبكة والالتزام بالمعايير المضمونة ورضا العملاء.",  
                sec5_kicker: "02 • السجل العملي والميداني (2011 – الآن)",  
                sec5_title: "الخبرات والأقسام والمراكز",  
                sec5_sub: "الشركة السعودية للطاقة — تسلسل زمني للأقسام والمراكز من 2011 إلى الآن",  
                wf_all: "الكل (7)",  
                wf_ops: "العمليات والصيانة والمراكز",  
                wf_proj: "التخطيط والإنشاءات والأتمتة والتحسين",  
                cmd_kicker: "04 • غرفة متابعة الأداء التشغيلي التفاعلية (O&M Dashboard) • تحديث مباشر 2026-12-05",  
                cmd_title: "لوحة قياس الأثر التشغيلي والخطط التحسينية",  
                cmd_sub: "تبديل المرحلة الزمنية يحدّث المؤشرات والرسوم البيانية لحظياً لعكس الأداء التشغيلي وفق دليل الشركة ومستهدفاتها",  
                scen_base: "الوضع الأساسي",  
                scen_30: "مرحلة 30 يوماً",  
                scen_90: "مستهدف 90 يوماً",  
                sec3_kicker: "مبادرات التطوير التشغيلي",  
                sec3_title: "الخطط التحسينية المقترحة لقسم العمليات والصيانة",  
                sec3_sub: "أربعة محاور عمل تطبيقية لإعادة دراسة الشبكات، وأتمتة الأعمال وعكسها في الأداء التشغيلي، وخفض الفاقد والتكاليف والانقطاعات والبلاغات، وتحسين الموثوقية وكفاءة الشبكة ورضا العملاء وتقليل الشكاوى ورفع المستهدفات",  
                tab_all_pillars: "جميع المحاور (4)",  
                tab_p1: "إعادة الدراسة والفاقد",  
                tab_p2: "الأتمتة والأداء التشغيلي",  
                tab_p3: "المعايير والانقطاعات",  
                tab_p4: "الموثوقية والعملاء",  
                chart_dist_kicker: "التوزيع الزمني للخبرات",  
                chart_dist_title: "توزيع سنوات الخبرة حسب المجال الفني",  
                chart_dist_sub: "توزيع السنوات من 2011 إلى الآن حسب الأقسام والمراكز",  
                sec6_kicker: "الأثر التشغيلي المستهدف",  
                sec6_chart_title: "مؤشرات التحسن المستهدفة للأداء التشغيلي (مستهدف 90 يوماً)",  
                sec6_chart_sub: "الالتزام بالمعايير المضمونة، الأتمتة ورفع المستهدفات، تحسين الموثوقية وكفاءة الشبكة ورضا العملاء، وخفض الفاقد والتكاليف والانقطاعات والبلاغات والشكاوى",  
                sec6_num_kicker: "06 • الأدوات الهندسية والتحليلية واللغات",  
                tools_heading: "القدرات الرقمية والأنظمة الهندسية واللغات",  
                lang_heading: "اللغات ومهارات التواصل الفني",  
                lang_ar_name: "اللغة العربية",  
                lang_ar_desc: "اللغة الأم (Native)",  
                lang_en_name: "اللغة الإنجليزية",  
                lang_en_desc: "متقدم (Advanced)",  
                modal_title: "ملخص تنفيذي سريع للجنة التقييم",  
                modal_sub: "م. محمد أحمد حسن الشهري • قسم العمليات والصيانة",  
                modal_close: "إغلاق",  
                footer_copy: "© 2026 محمد أحمد حسن الشهري — داش بورد الأداء التشغيلي وملف الترشح التنفيذي لقسم العمليات والصيانة (محدّث 2026-12-05)",  
                footer_domain: "أنظمة القوى الكهربائية • العمليات والصيانة • المملكة العربية السعودية",  
                copied_phone: "تم نسخ رقم الجوال بنجاح!",  
                copied_email: "تم نسخ البريد الإلكتروني بنجاح!"  
            },  
            en: {  
                nav_brand: "Operational Performance & Executive Candidacy Dashboard | O&M",  
                nav_status: "Active • Field-Ready Candidate",  
                nav_sub: "Saudi Power • Integrated Field & Engineering Track Since 2011",  
                nav_nom: "Candidacy Brief",  
                nav_qual: "Qualifications",  
                nav_exp: "Departments & Track",  
                nav_vision: "Mission & Vision",  
                nav_imp: "Dashboard & Plans",  
                nav_skills: "Digital & Languages",  
                btn_brief: "Committee Brief",  
                btn_print: "Print / PDF",  
                hero_target_badge: "Operations & Maintenance Section Candidate | مرشح قسم العمليات والصيانة",  
                hero_name: "Mohammed Ahmed Hassan Alshehri",  
                fw_vision: "• <strong>Vision:</strong> An ambitious future picture of what the organization aspires to achieve long-term, answering: “Where are we heading?”",  
                fw_mission: "• <strong>Mission:</strong> The organization’s reason for being, current activity, and value delivered to stakeholders, answering: “What do we do and for whom?”",  
                fw_values: "• <strong>Values:</strong> The principles and beliefs that govern organizational behavior and daily decisions.",  
                fw_goals: "• <strong>Goals:</strong> Specific, measurable outcomes that translate vision and mission into practical steps.",  
                hero_specialty: "Electrical Engineer | Power Systems, Grid Reliability & Field Asset Management",  
                hero_exp_pill: "Continuous Track 2011 – Present (15+ Yrs)",  
                hero_deg_pill: "M.Sc. Electrical Eng. + M.Sc. Eng. Management",  
                hero_dashboard_btn: "Live Operational Performance Dashboard",  
                dashboard_link_label: "Explore Comprehensive Live Dashboard (Operational Performance)",  
                dashboard_card_title: "Interactive Live Data & KPI Dashboard (Operational Performance)",  
                dashboard_card_desc: "Houses comprehensive operational data and network analytics to reflect automated workflows in real time aligned with the company manual and strategic targets, supporting decision-making, Guaranteed Standards compliance, and customer satisfaction.",  
                dashboard_visit_btn: "Open Operational Performance Dashboard",  
                contact_loc: "Saudi Arabia",  
                org_short: "Saudi Power",  
                pitch_title: "Executive Candidacy Brief (Operations & Maintenance Readiness)",  
                pitch_tag: "Selection & Evaluation Committee",  
                pitch_body: "I submit my engineering and field portfolio for the <strong>Operations & Maintenance Section</strong> backed by over <strong>15 years of continuous, hands-on progression (2011 – Present)</strong> at <strong>Saudi Power</strong>. Starting directly in the field across technical operations and preventive/corrective maintenance, my track record spans the full electrical network lifecycle—from field operations and service continuity, to project technical quality assurance and infrastructure execution follow-up, through protection & smart-grid automation and network planning & enhancement. This operational depth is reinforced by dual academic credentials in <strong>M.Sc. Electrical Engineering</strong> and <strong>M.Sc. Engineering Management (In Progress)</strong>, enabling me to bridge rigorous engineering analytics with safe, high-reliability field execution.",  
                pitch_strategic_add: "I will conduct a comprehensive <strong>re-study of the electrical networks</strong> to optimize load distribution and reliability, and pursue excellence by <strong>automating workflows and reflecting them in real time</strong> aligned with the <strong>company manual and strategic targets</strong>—focusing directly on <strong>improving reliability, raising grid efficiency, achieving customer satisfaction, and reducing complaints</strong>, <strong>reducing losses and operational costs (OPEX)</strong>, upholding <strong>Guaranteed Standards</strong>, and <strong>reducing outages and fault reports while raising target KPIs</strong>.",  
                pillars_heading: "Core Candidacy Value Propositions",  
                sec1_kicker: "01 • Academic & Engineering Foundation",  
                sec1_title: "Academic Qualifications",  
                sec1_badge: "Dual Track: Electrical Engineering + Engineering Management",  
                mission_kicker: "03 • Field & Operational Commitment",  
                mission_title: "Professional Mission",  
                mission_text: "Executing comprehensive network re-studies and elevating electrical asset readiness, automating workflows and reflecting data and KPIs through the interactive Operational Performance dashboard (https://mohammedalshehri007.github.io/Magarda/) aligned with the company manual and strategic targets to cut losses and OPEX, meet Guaranteed Standards, improve reliability, raise grid efficiency, achieve customer satisfaction, reduce complaints, outages, and fault reports, and raise target KPIs under Zero-Harm HSE.",  
                vision_kicker: "03 • Future Section Direction",  
                vision_title: "Professional Vision",  
                vision_text: "Advancing the Operations & Maintenance section toward benchmark grid reliability and asset sustainability by automating workflows and reflecting Operational Performance aligned with the company manual and strategic targets—achieving minimal outages, losses, OPEX, fault reports, and complaints alongside top-tier reliability, grid efficiency, Guaranteed Standards compliance, and customer satisfaction.",  
                sec5_kicker: "02 • Technical & Field Track Record (2011 – Present)",  
                sec5_title: "Departments, Centers & Experience",  
                sec5_sub: "Saudi Power — Chronological departments and centers from 2011 to present",  
                wf_all: "All (7)",  
                wf_ops: "Operations, Maint. & Centers",  
                wf_proj: "Planning, Const., Auto. & Opt.",  
                cmd_kicker: "04 • Interactive Operational Performance Command Center • Live Sync 2026-12-05",  
                cmd_title: "Operational Impact & Improvement Dashboard",  
                cmd_sub: "Switching phases dynamically updates KPIs and charts to reflect Operational Performance aligned with the company manual and targets",  
                scen_base: "Baseline",  
                scen_30: "30-Day Phase",  
                scen_90: "90-Day Target",  
                sec3_kicker: "Operational Enhancement Initiatives",  
                sec3_title: "Proposed Improvement Plans for Operations & Maintenance",  
                sec3_sub: "Four practical pillars covering network re-studies, workflow automation & live Operational Performance reflection, loss/OPEX/outage/report reduction, and improving reliability, grid efficiency, customer satisfaction, complaint reduction & target uplift",  
                tab_all_pillars: "All Pillars (4)",  
                tab_p1: "Re-Study & Losses",  
                tab_p2: "Automation & Performance",  
                tab_p3: "Standards & Outages",  
                tab_p4: "Reliability & Customers",  
                chart_dist_kicker: "Domain Experience Breakdown",  
                chart_dist_title: "Experience Distribution by Technical Domain",  
                chart_dist_sub: "Years distribution from 2011 to present across departments and centers",  
                sec6_kicker: "Projected Operational Impact",  
                sec6_chart_title: "Target Operational Performance Improvements (90-Day Target)",  
                sec6_chart_sub: "Guaranteed Standards adherence, automation & target uplift, reliability, grid efficiency & customer satisfaction, and reduction of losses, OPEX, outages, reports & complaints",  
                sec6_num_kicker: "06 • Engineering, Analytical Tools & Languages",  
                tools_heading: "Digital Capabilities & Languages",  
                lang_heading: "Languages & Technical Communication",  
                lang_ar_name: "Arabic",  
                lang_ar_desc: "Native Proficiency",  
                lang_en_name: "English",  
                lang_en_desc: "Advanced Proficiency",  
                modal_title: "Quick Executive Summary for Evaluation Committee",  
                modal_sub: "Eng. Mohammed Ahmed Hassan Alshehri • Operations & Maintenance Section",  
                modal_close: "Close",  
                footer_copy: "© 2026 Mohammed Ahmed Hassan Alshehri — Operational Performance & Executive Candidacy Dashboard for Operations & Maintenance (Updated 2026-12-05)",  
                footer_domain: "Power Systems • Operations & Maintenance • Saudi Arabia",  
                copied_phone: "Phone number copied to clipboard!",  
                copied_email: "Email address copied to clipboard!"  
            }  
        };  
  
        const nominationPillarsData = [  
            {  
                metric: "360°",  
                unitAr: "دراسة",  
                unitEn: "Re-Study",  
                titleAr: "إعادة دراسة الشبكات وخفض الفاقد",  
                titleEn: "Network Re-Study & Loss Reduction",  
                descAr: "إعادة دراسة الأحمال وتدعيم الشبكة لتقليل الفاقد والتكاليف التشغيلية والانقطاعات.",  
                descEn: "Re-evaluating loads and grid reinforcement to reduce losses, OPEX, and outages.",  
                icon: "git-branch",  
                accent: "text-warmgold-300",  
                badgeBg: "bg-warmgold-500/15 border-warmgold-400/30"  
            },  
            {  
                metric: "LIVE",  
                unitAr: "أتمتة",  
                unitEn: "Sync",  
                titleAr: "أتمتة الأعمال وعكسها في الأداء التشغيلي",  
                titleEn: "Automation & Operational Performance Sync",  
                descAr: "أتمتة الأعمال وعكس البيانات في الأداء التشغيلي وفق دليل الشركة ومستهدفاتها.",  
                descEn: "Automating workflows and reflecting live KPIs in Operational Performance aligned with manual & targets.",  
                icon: "layout-dashboard",  
                accent: "text-emeraldgrid-300",  
                badgeBg: "bg-emeraldgrid-500/15 border-emeraldgrid-400/30"  
            },  
            {  
                metric: "SLA+",  
                unitAr: "معايير",  
                unitEn: "Standards",  
                titleAr: "الالتزام بالمعايير المضمونة وخفض البلاغات",  
                titleEn: "Guaranteed Standards & Fewer Reports",  
                descAr: "الالتزام بالمعايير المضمونة وسرعة الاستجابة لتقليل الانقطاعات والبلاغات ورفع المستهدفات.",  
                descEn: "Upholding Guaranteed Standards and rapid response to cut outages and reports while raising targets.",  
                icon: "shield-check",  
                accent: "text-cyanpulse-300",  
                badgeBg: "bg-cyanpulse-500/15 border-cyanpulse-400/30"  
            },  
            {  
                metric: "REL+",  
                unitAr: "كفاءة",  
                unitEn: "Grid Eff.",  
                titleAr: "تحسين الموثوقية ورفع كفاءة الشبكة ورضا العملاء",  
                titleEn: "Reliability, Grid Efficiency & Satisfaction",  
                descAr: "الالتزام بتحسين الموثوقية ورفع كفاءة الشبكة وتحقيق رضا العملاء وتقليل الشكاوى.",  
                descEn: "Committed to improving reliability, raising grid efficiency, achieving customer satisfaction, and reducing complaints.",  
                icon: "zap",  
                accent: "text-amber-300",  
                badgeBg: "bg-amber-500/15 border-amber-400/30"  
            }  
        ];  
  
        const kpiCommandData = {  
            baseline: {  
                labelAr: "الوضع الأساسي",  
                labelEn: "Baseline",  
                chartTitleAr: "خط الأساس التشغيلي قبل تنفيذ مبادرات التحسين (%)",  
                chartTitleEn: "Operational Baseline Prior to Improvement Initiatives (%)",  
                cards: [  
                    { code: "OUT-0", val: "0%", pct: 15, titleAr: "خفض الانقطاعات والبلاغات", titleEn: "Outage & Report Reduction", subAr: "نقطة المرجع الابتدائية قبل التحسين", subEn: "Initial reference before improvements", color: "text-cyanpulse-600 dark:text-cyanpulse-400", bar: "bg-cyanpulse-500" },  
                    { code: "LOSS-0", val: "0%", pct: 15, titleAr: "خفض الفاقد والتكاليف التشغيلية", titleEn: "Loss & OPEX Reduction", subAr: "قبل إعادة دراسة الأحمال والأصول", subEn: "Before load & asset re-study", color: "text-emeraldgrid-600 dark:text-emeraldgrid-400", bar: "bg-emeraldgrid-500" },  
                    { code: "AUTO-0", val: "40%", pct: 40, titleAr: "الأتمتة والعكس اللحظي", titleEn: "Automation & Live Sync", subAr: "جاهزية ربط المؤشرات بالأداء التشغيلي", subEn: "Initial live KPI sync readiness", color: "text-indigo-600 dark:text-indigo-400", bar: "bg-indigo-500" },  
                    { code: "REL-0", val: "72%", pct: 72, titleAr: "الموثوقية وكفاءة الشبكة ورضا العملاء", titleEn: "Reliability, Efficiency & Satisfaction", subAr: "الأساس قبل رفع الكفاءة وتقليل الشكاوى", subEn: "Baseline before efficiency & complaint cut", color: "text-warmgold-600 dark:text-warmgold-400", bar: "bg-warmgold-500" }  
                ],  
                chartValues: [72, 40, 0, 0]  
            },  
            day30: {  
                labelAr: "مرحلة 30 يوماً",  
                labelEn: "30-Day Phase",  
                chartTitleAr: "مؤشرات التحسن المرحلي بنهاية 30 يوماً (%)",  
                chartTitleEn: "Interim Improvement KPIs at Day 30 (%)",  
                cards: [  
                    { code: "OUT-30", val: "-10%", pct: 45, titleAr: "خفض الانقطاعات والبلاغات", titleEn: "Outage & Report Reduction", subAr: "معالجة الاختناقات العاجلة والمعايير المضمونة", subEn: "Addressing urgent bottlenecks & standards", color: "text-cyanpulse-600 dark:text-cyanpulse-400", bar: "bg-cyanpulse-500" },  
                    { code: "LOSS-30", val: "-7%", pct: 40, titleAr: "خفض الفاقد والتكاليف التشغيلية", titleEn: "Loss & OPEX Reduction", subAr: "مخرجات المرحلة الأولى لإعادة دراسة الشبكات", subEn: "First-wave network re-study findings", color: "text-emeraldgrid-600 dark:text-emeraldgrid-400", bar: "bg-emeraldgrid-500" },  
                    { code: "AUTO-30", val: "70%", pct: 70, titleAr: "الأتمتة والعكس اللحظي", titleEn: "Automation & Live Sync", subAr: "تفعيل عكس المؤشرات في الأداء التشغيلي", subEn: "Enabling Operational Performance KPI sync", color: "text-indigo-600 dark:text-indigo-400", bar: "bg-indigo-500" },  
                    { code: "REL-30", val: "84%", pct: 84, titleAr: "الموثوقية وكفاءة الشبكة ورضا العملاء", titleEn: "Reliability, Efficiency & Satisfaction", subAr: "تحسين الموثوقية وتقليل الشكاوى تدريجياً", subEn: "Improving reliability & lowering complaints", color: "text-warmgold-600 dark:text-warmgold-400", bar: "bg-warmgold-500" }  
                ],  
                chartValues: [84, 70, 7, 10]  
            },  
            day90: {  
                labelAr: "مستهدف 90 يوماً",  
                labelEn: "90-Day Target",  
                chartTitleAr: "مؤشرات التحسن المستهدفة للأداء التشغيلي (مستهدف 90 يوماً)",  
                chartTitleEn: "Target Operational Performance Improvements (90-Day Target)",  
                cards: [  
                    { code: "OUT-90", val: "-25%", pct: 85, titleAr: "خفض الانقطاعات والبلاغات", titleEn: "Outage & Report Reduction", subAr: "الالتزام بالمعايير المضمونة وسرعة الاستجابة", subEn: "Guaranteed Standards & rapid response", color: "text-cyanpulse-600 dark:text-cyanpulse-400", bar: "bg-cyanpulse-500" },  
                    { code: "LOSS-90", val: "-18%", pct: 78, titleAr: "خفض الفاقد والتكاليف التشغيلية", titleEn: "Loss & OPEX Reduction", subAr: "تحسين توزيع الأحمال وكفاءة الأصول", subEn: "Load balancing & asset efficiency", color: "text-emeraldgrid-600 dark:text-emeraldgrid-400", bar: "bg-emeraldgrid-500" },  
                    { code: "AUTO-90", val: "100%", pct: 100, titleAr: "الأتمتة والعكس اللحظي", titleEn: "Automation & Live Sync", subAr: "عكس كافة الأعمال وفق دليل الشركة ومستهدفاتها", subEn: "Full alignment with company manual & targets", color: "text-indigo-600 dark:text-indigo-400", bar: "bg-indigo-500" },  
                    { code: "REL-90", val: "+95%", pct: 95, titleAr: "الموثوقية وكفاءة الشبكة ورضا العملاء", titleEn: "Reliability, Efficiency & Satisfaction", subAr: "تحقيق رضا العملاء وتقليل الشكاوى ورفع الأهداف", subEn: "Customer satisfaction, fewer complaints & higher KPIs", color: "text-warmgold-600 dark:text-warmgold-400", bar: "bg-warmgold-500" }  
                ],  
                chartValues: [95, 98, 18, 25]  
            }  
        };  
  
        const qualificationsData = [  
            {  
                yearAr: "قيد الإنجاز",  
                yearEn: "In Progress",  
                degreeAr: "ماجستير العلوم في الإدارة الهندسية",  
                degreeEn: "M.Sc. in Engineering Management",  
                instAr: "دراسات عليا متقدمة",  
                instEn: "Postgraduate Studies",  
                status: "active",  
                icon: "trending-up"  
            },  
            {  
                yearAr: "2024",  
                yearEn: "2024",  
                degreeAr: "ماجستير الهندسة الكهربائية",  
                degreeEn: "M.Sc. Electrical Engineering - King Khalid University",  
                instAr: "جامعة الملك خالد",  
                instEn: "King Khalid University",  
                status: "completed",  
                icon: "award"  
            },  
            {  
                yearAr: "2019",  
                yearEn: "2019",  
                degreeAr: "بكالوريوس العلوم الإدارية",  
                degreeEn: "B.Sc. Administrative Sciences - King Abdulaziz University",  
                instAr: "جامعة الملك عبدالعزيز",  
                instEn: "King Abdulaziz University",  
                status: "completed",  
                icon: "briefcase"  
            },  
            {  
                yearAr: "2016",  
                yearEn: "2016",  
                degreeAr: "بكالوريوس الهندسة الكهربائية",  
                degreeEn: "B.Sc. Electrical Engineering Technical College",  
                instAr: "الكلية التقنية",  
                instEn: "Technical College",  
                status: "completed",  
                icon: "zap"  
            },  
            {  
                yearAr: "2011",  
                yearEn: "2011",  
                degreeAr: "دبلوم تقني في الهندسة الكهربائية",  
                degreeEn: "Technical Diploma, Electrical Engineering - Electricity Company Institute",  
                instAr: "معهد شركة الكهرباء",  
                instEn: "Electricity Company Institute",  
                status: "completed",  
                icon: "cpu"  
            }  
        ];  
  
        const workExperienceData = [  
            {  
                periodAr: "2025 إلى الآن",  
                periodEn: "2025 – Present",  
                titleAr: "قسم تخطيط وتحسين الشبكات",  
                titleEn: "Grid Planning & Optimization Section",  
                descAr: "إعادة دراسة الشبكات، تحليل الأحمال، تقليل الفاقد والتكاليف التشغيلية، وتحسين الموثوقية ورفع كفاءة الشبكة.",  
                descEn: "Network re-studies, load analysis, reducing losses and OPEX, and improving reliability and grid efficiency.",  
                domain: "projects",  
                tagAr: "تخطيط وتحسين الشبكات",  
                tagEn: "Grid Planning & Optimization",  
                active: true  
            },  
            {  
                periodAr: "2022 إلى 2024",  
                periodEn: "2022 – 2024",  
                titleAr: "قسم التخطيط والإنشاءات والمشاريع وأتمتة الشبكات",  
                titleEn: "Planning, Construction, Projects & Grid Automation Section",  
                descAr: "تخطيط البنية التحتية ومتابعة الإنشاءات والمشاريع، وأنظمة الوقاية وأتمتة الشبكات وعكس المؤشرات.",  
                descEn: "Infrastructure planning, construction and project follow-up, protection systems, grid automation, and KPI tracking.",  
                domain: "projects",  
                tagAr: "التخطيط والإنشاءات والأتمتة",  
                tagEn: "Planning, Construction & Automation",  
                active: false  
            },  
            {  
                periodAr: "2019 إلى 2021",  
                periodEn: "2019 – 2021",  
                titleAr: "قسم العمليات والصيانة",  
                titleEn: "Operations & Maintenance Section",  
                descAr: "أعمال العمليات والصيانة الميدانية، تحسين الجودة الفنية، وضمان جاهزية الأصول واستمرارية الخدمة.",  
                descEn: "Field operations and maintenance, technical quality improvement, and asset readiness and service continuity.",  
                domain: "ops",  
                tagAr: "العمليات والصيانة",  
                tagEn: "Operations & Maintenance",  
                active: false  
            },  
            {  
                periodAr: "2017 إلى 2018",  
                periodEn: "2017 – 2018",  
                titleAr: "إدارة خدمات المشتركين والعمليات والصيانة والتخطيط والإنشاءات",  
                titleEn: "Management of Subscriber Services, Operations, Maintenance, Planning & Construction",  
                descAr: "إدارة وتنسيق أعمال خدمات المشتركين والعمليات والصيانة والتخطيط والإنشاءات.",  
                descEn: "Managing and coordinating subscriber services, operations, maintenance, planning, and construction.",  
                domain: "ops",  
                tagAr: "إدارة متكاملة",  
                tagEn: "Integrated Management",  
                active: false  
            },  
            {  
                periodAr: "2015 و 2016",  
                periodEn: "2015 & 2016",  
                titleAr: "قسم التخطيط والإنشاءات",  
                titleEn: "Planning & Construction Section",  
                descAr: "متابعة أعمال التخطيط والإنشاءات، مراجعة الجودة الفنية، ومعالجة الملاحظات الهندسية للمشاريع.",  
                descEn: "Planning and construction follow-up, technical quality reviews, and resolving project engineering observations.",  
                domain: "projects",  
                tagAr: "التخطيط والإنشاءات",  
                tagEn: "Planning & Construction",  
                active: false  
            },  
            {  
                periodAr: "2013 و 2014",  
                periodEn: "2013 & 2014",  
                titleAr: "قسم الصيانة",  
                titleEn: "Maintenance Section",  
                descAr: "تنفيذ برامج الصيانة الوقائية والتصحيحية وضمان جاهزية المعدات الميدانية.",  
                descEn: "Executing preventive and corrective maintenance programs and ensuring field equipment readiness.",  
                domain: "ops",  
                tagAr: "قسم الصيانة",  
                tagEn: "Maintenance Section",  
                active: false  
            },  
            {  
                periodAr: "2011 و 2012",  
                periodEn: "2011 & 2012",  
                titleAr: "قسم العمليات",  
                titleEn: "Operations Section",  
                descAr: "أعمال التشغيل الميداني واستمرارية الخدمة والفحوصات التشغيلية للمعدات الكهربائية.",  
                descEn: "Field operations, service continuity, and operational inspections of electrical equipment.",  
                domain: "ops",  
                tagAr: "قسم العمليات",  
                tagEn: "Operations Section",  
                active: false  
            }  
        ];  
  
        const improvementsData = [  
            {  
                num: "01",  
                titleAr: "إعادة دراسة الشبكات وتقليل الفاقد والتكاليف التشغيلية",  
                titleEn: "Network Re-Study, Loss Reduction & Lower Operational Costs",  
                badgeAr: "محور إعادة الدراسة والفاقد",  
                badgeEn: "Re-Study & Loss Reduction Pillar",  
                icon: "git-branch",  
                pointsAr: [  
                    "تنفيذ إعادة دراسة شاملة للشبكات والمغذيات والأحمال لتحديد الاختناقات وتحسين التوازن الكهربائي وتقليل الفاقد.",  
                    "تحسين كفاءة استخدام الأصول والمعدات وقطع الغيار لخفض التكاليف التشغيلية دون المساس بجودة الأداء.",  
                    "الانتقال من الصيانة التقليدية إلى الصيانة التنبؤية (CBM) للمعدات الحرجة للحد من الأعطال المفاجئة."  
                ],  
                pointsEn: [  
                    "Conducting comprehensive network, feeder, and load re-studies to resolve bottlenecks, balance phases, and cut losses.",  
                    "Optimizing asset utilization, equipment readiness, and spare parts to reduce OPEX without compromising performance.",  
                    "Shifting from reactive work to Condition-Based Maintenance (CBM) on critical assets to prevent sudden failures."  
                ]  
            },  
            {  
                num: "02",  
                titleAr: "أتمتة كافة الأعمال وعكسها في الأداء التشغيلي وفق دليل الشركة ومستهدفاتها",  
                titleEn: "End-to-End Automation & Live Operational Performance Reflection",  
                badgeAr: "محور الأتمتة والأداء التشغيلي",  
                badgeEn: "Automation & Operational Performance Pillar",  
                icon: "layout-dashboard",  
                pointsAr: [  
                    "أتمتة إجراءات متابعة الأعمال الميدانية والصيانة والبلاغات وعكس نتائجها ومؤشراتها لحظياً بما يتوافق مع دليل الشركة ومستهدفاتها.",  
                    "توظيف منصة الأداء التشغيلي التفاعلية (https://mohammedalshehri007.github.io/Magarda/) لعرض كافة البيانات والمؤشرات بوضوح ودقة لدعم القرار.",  
                    "ربط بيانات SCADA ونظم المعلومات الجغرافية (GIS) لتسريع تشخيص الأعطال وتحديد مواقعها بدقة."  
                ],  
                pointsEn: [  
                    "Automating field, maintenance, and fault report workflows and reflecting KPIs in real time aligned with the company manual and targets.",  
                    "Leveraging the interactive Operational Performance dashboard (https://mohammedalshehri007.github.io/Magarda/) to display comprehensive data and analytics for swift decisions.",  
                    "Integrating SCADA telemetry and GIS asset mapping to speed up fault diagnosis and pinpoint exact locations."  
                ]  
            },  
            {  
                num: "03",  
                titleAr: "الالتزام بالمعايير المضمونة وتقليل الانقطاعات والبلاغات",  
                titleEn: "Guaranteed Standards Compliance & Cutting Outages and Reports",  
                badgeAr: "محور المعايير وخفض البلاغات",  
                badgeEn: "Standards & Outage Reduction Pillar",  
                icon: "shield-check",  
                pointsAr: [  
                    "الالتزام الصارم بالمعايير المضمونة وزمن استعادة الخدمة للحد من الانقطاعات وتقليص البلاغات المتكررة.",  
                    "تفعيل تحليل الأسباب الجذرية (RCA) لكل انقطاع أو بلاغ ومعالجة جذور المشكلة لمنع تكرارها.",  
                    "تطبيق قوائم الفحص الفني ومعايير السلامة (HSE) لضمان جودة التنفيذ الميداني ومنع الحوادث."  
                ],  
                pointsEn: [  
                    "Strict adherence to Guaranteed Standards and restoration timelines to reduce outages and cut recurring fault reports.",  
                    "Applying Root Cause Analysis (RCA) to every outage or report to eliminate underlying causes permanently.",  
                    "Enforcing technical quality checklists and HSE safety standards to ensure safe, high-grade field execution."  
                ]  
            },  
            {  
                num: "04",  
                titleAr: "تحسين الموثوقية ورفع كفاءة الشبكة وتحقيق رضا العملاء وتقليل الشكاوى ورفع المستهدفات",  
                titleEn: "Improving Reliability, Raising Grid Efficiency, Achieving Customer Satisfaction, Cutting Complaints & Raising Targets",  
                badgeAr: "محور الموثوقية والكفاءة ورضا العملاء",  
                badgeEn: "Reliability, Efficiency & Customer Satisfaction Pillar",  
                icon: "zap",  
                pointsAr: [  
                    "الالتزام بتحسين الموثوقية ورفع كفاءة الشبكة عبر التدعيم الهندسي وموازنة الأحمال وجاهزية الأصول الميدانية.",  
                    "تحقيق رضا العملاء وتقليل الشكاوى عبر استقرار التغذية والالتزام بالمعايير المضمونة وسرعة معالجة الملاحظات.",  
                    "تحديث المستهدفات التشغيلية دورياً ورفع سقف الأداء بما ينسجم مع دليل الشركة ومستهدفاتها ومعايير السلامة."  
                ],  
                pointsEn: [  
                    "Improving reliability and raising grid efficiency through engineering reinforcement, load balancing, and field asset readiness.",  
                    "Achieving customer satisfaction and reducing complaints via supply stability, Guaranteed Standards adherence, and timely issue resolution.",  
                    "Reviewing and raising operational targets periodically to align with the company manual, strategic goals, and safety standards."  
                ]  
            }  
        ];  
  
        const digitalToolsData = [  
            { nameAr: "منصة الأداء التشغيلي وعكس المؤشرات", nameEn: "Operational Performance & Live KPI Dashboard", pct: 96, tagAr: "عكس لحظي وأتمتة", tagEn: "Live Sync & KPIs" },  
            { nameAr: "SCADA ومفاهيم الشبكات الذكية", nameEn: "SCADA & Smart Grid Concepts", pct: 95, tagAr: "أتمتة ومراقبة", tagEn: "Grid Control" },  
            { nameAr: "نظم المعلومات الجغرافية (GIS) وتحليل البيانات", nameEn: "GIS & Data Analysis", pct: 94, tagAr: "إعادة دراسة الشبكات", tagEn: "Network & Data Analytics" },  
            { nameAr: "Power BI وتحليل المؤشرات", nameEn: "Power BI & KPI Analytics", pct: 92, tagAr: "الموثوقية والأداء", tagEn: "Reliability & KPI Analytics" },  
            { nameAr: "مراجعة المخططات الهندسية، AutoCAD وMATLAB", nameEn: "Engineering Drawing Review, AutoCAD & MATLAB", pct: 91, tagAr: "دراسات فنية ومطابقة", tagEn: "Engineering Studies" },  
            { nameAr: "Excel المتقدم وإعداد التقارير التشغيلية", nameEn: "Advanced Excel & Operational Reporting", pct: 95, tagAr: "ضبط التكاليف والمستهدفات", tagEn: "OPEX & Target Tracking" }  
        ];  
  
        function renderNominationPillars() {  
            const container = document.getElementById('nomination-pillars-grid');  
            container.innerHTML = nominationPillarsData.map(p => `  
                <div class="p-4 sm:p-5 rounded-2xl bg-white/[0.05] hover:bg-white/[0.09] border border-white/10 hover:border-warmgold-400/35 transition-all">  
                    <div class="flex items-center justify-between mb-2.5">  
                        <div class="flex items-baseline gap-1.5 tabular-nums">  
                            <span class="font-display text-lg sm:text-xl font-bold ${p.accent}">${p.metric}</span>  
                            <span class="text-xs font-bold text-slate-300">${currentLang === 'ar' ? p.unitAr : p.unitEn}</span>  
                        </div>  
                        <div class="w-8 h-8 rounded-lg ${p.badgeBg} border flex items-center justify-center ${p.accent}">  
                            <i data-lucide="${p.icon}" class="w-4 h-4"></i>  
                        </div>  
                    </div>  
                    <h3 class="text-xs sm:text-sm font-bold text-white mb-1 leading-snug">${currentLang === 'ar' ? p.titleAr : p.titleEn}</h3>  
                    <p class="text-[11px] sm:text-xs text-slate-300 leading-relaxed">${currentLang === 'ar' ? p.descAr : p.descEn}</p>  
                </div>  
            `).join('');  
        }  
  
        function renderKpiCommandCards() {  
            const container = document.getElementById('kpi-command-cards');  
            const scenario = kpiCommandData[currentScenario];  
            container.innerHTML = scenario.cards.map(c => `  
                <div class="p-4 sm:p-5 rounded-2xl bg-slate-50/90 dark:bg-gridnavy-950/80 border border-slate-200/80 dark:border-slate-800 flex flex-col justify-between space-y-3">  
                    <div>  
                        <div class="flex items-center justify-between gap-2 mb-2">  
                            <span class="text-[11px] font-bold px-2 py-0.5 rounded-md bg-slate-200/80 dark:bg-gridnavy-800 text-slate-700 dark:text-slate-300 tabular-nums">${c.code}</span>  
                            <span class="font-display text-xl font-extrabold ${c.color} tabular-nums">${c.val}</span>  
                        </div>  
                        <h3 class="text-sm font-bold text-slate-900 dark:text-white mb-1">${currentLang === 'ar' ? c.titleAr : c.titleEn}</h3>  
                        <p class="text-xs text-slate-500 dark:text-slate-400 leading-relaxed">${currentLang === 'ar' ? c.subAr : c.subEn}</p>  
                    </div>  
                    <div class="w-full h-2 rounded-full bg-slate-200 dark:bg-gridnavy-800 overflow-hidden">  
                        <div class="h-full rounded-full ${c.bar} transition-all duration-500" style="width: ${c.pct}%"></div>  
                    </div>  
                </div>  
            `).join('');  
  
            const headingEl = document.getElementById('kpi-chart-heading');  
            if (headingEl) {  
                headingEl.textContent = currentLang === 'ar' ? scenario.chartTitleAr : scenario.chartTitleEn;  
            }  
        }  
  
        function setScenario(scen) {  
            currentScenario = scen;  
            document.querySelectorAll('.scen-btn').forEach(btn => {  
                btn.classList.remove('bg-warmgold-500', 'text-slate-950', 'shadow-sm');  
                btn.classList.add('text-slate-600', 'dark:text-slate-400');  
            });  
            const active = document.getElementById(`scen-${scen}`);  
            if (active) {  
                active.classList.add('bg-warmgold-500', 'text-slate-950', 'shadow-sm');  
                active.classList.remove('text-slate-600', 'dark:text-slate-400');  
            }  
            renderKpiCommandCards();  
            initCharts();  
            lucide.createIcons();  
            const label = currentLang === 'ar' ? kpiCommandData[scen].labelAr : kpiCommandData[scen].labelEn;  
            showToast(currentLang === 'ar' ? `تم تحديث الداش بورد إلى: ${label}` : `Dashboard updated to: ${label}`);  
        }  
  
        function renderQualifications() {  
            const container = document.getElementById('qualifications-grid');  
            container.innerHTML = qualificationsData.map(q => {  
                const isInProgress = q.status === 'active';  
                return `  
                    <div class="relative flex flex-col justify-between p-4 sm:p-5 rounded-2xl border transition-all hover:-translate-y-0.5 ${  
                        isInProgress  
                        ? 'bg-gradient-to-b from-warmgold-500/12 to-transparent border-warmgold-500/45 dark:border-warmgold-400/45'  
                        : 'bg-slate-50/85 dark:bg-gridnavy-950/75 border-slate-200/80 dark:border-slate-800 hover:border-emeraldgrid-500/40'  
                    }">  
                        <div>  
                            <div class="flex items-center justify-between gap-2 mb-3">  
                                <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-[11px] font-bold tabular-nums ${  
                                    isInProgress  
                                    ? 'bg-warmgold-500/20 text-warmgold-700 dark:text-warmgold-300'  
                                    : 'bg-emeraldgrid-500/10 text-emeraldgrid-700 dark:text-emeraldgrid-400'  
                                }">  
                                    ${isInProgress ? '<span class="w-1.5 h-1.5 rounded-full bg-warmgold-500 animate-pulse"></span>' : ''}  
                                    ${currentLang === 'ar' ? q.yearAr : q.yearEn}  
                                </span>  
                                <i data-lucide="${q.icon}" class="w-4 h-4 ${isInProgress ? 'text-warmgold-500' : 'text-emeraldgrid-500'}"></i>  
                            </div>  
                            <h3 class="text-sm font-bold text-slate-900 dark:text-white leading-snug mb-1.5">  
                                ${currentLang === 'ar' ? q.degreeAr : q.degreeEn}  
                            </h3>  
                        </div>  
                        <p class="text-xs font-medium text-slate-500 dark:text-slate-400 pt-2 border-t border-slate-200/60 dark:border-slate-800/60">  
                            ${currentLang === 'ar' ? q.instAr : q.instEn}  
                        </p>  
                    </div>  
                `;  
            }).join('');  
        }  
  
        function renderWorkExperience() {  
            const container = document.getElementById('experience-timeline');  
            const filtered = selectedWorkFilter === 'all'  
                ? workExperienceData  
                : workExperienceData.filter(w => w.domain === selectedWorkFilter);  
  
            container.innerHTML = filtered.map(item => `  
                <div class="relative ps-6 group">  
                    <span class="absolute -start-[9px] top-2 w-4 h-4 rounded-full border-2 border-white dark:border-gridnavy-900 ${  
                        item.active ? 'bg-warmgold-500 ring-4 ring-warmgold-500/20' : 'bg-emeraldgrid-500'  
                    }"></span>  
  
                    <div class="p-4 sm:p-5 rounded-2xl bg-slate-50/90 dark:bg-gridnavy-950/75 border border-slate-200/80 dark:border-slate-800 group-hover:border-warmgold-500/40 transition-all">  
                        <div class="flex flex-wrap items-center justify-between gap-2 mb-2">  
                            <span class="inline-flex items-center gap-1.5 text-xs font-bold px-2.5 py-0.5 rounded-lg tabular-nums ${  
                                item.active  
                                ? 'bg-warmgold-500/15 text-warmgold-700 dark:text-warmgold-300'  
                                : 'bg-slate-200/80 dark:bg-gridnavy-800 text-slate-700 dark:text-slate-300'  
                            }">  
                                <i data-lucide="calendar" class="w-3.5 h-3.5"></i>  
                                ${currentLang === 'ar' ? item.periodAr : item.periodEn}  
                            </span>  
  
                            <span class="text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-emeraldgrid-500/10 text-emeraldgrid-700 dark:text-emeraldgrid-400">  
                                ${currentLang === 'ar' ? item.tagAr : item.tagEn}  
                            </span>  
                        </div>  
  
                        <h3 class="text-sm sm:text-base font-bold text-slate-900 dark:text-white mb-1.5">  
                            ${currentLang === 'ar' ? item.titleAr : item.titleEn}  
                        </h3>  
  
                        <p class="text-xs sm:text-sm text-slate-600 dark:text-slate-300 leading-relaxed">  
                            ${currentLang === 'ar' ? item.descAr : item.descEn}  
                        </p>  
                    </div>  
                </div>  
            `).join('');  
        }  
  
        function renderImprovements() {  
            const container = document.getElementById('improvements-grid');  
            const itemsToRender = selectedImpTab === 'all'  
                ? improvementsData  
                : [improvementsData[selectedImpTab]];  
  
            container.innerHTML = itemsToRender.map(item => {  
                const points = currentLang === 'ar' ? item.pointsAr : item.pointsEn;  
                return `  
                    <div class="p-5 sm:p-6 rounded-2xl bg-slate-50/90 dark:bg-gridnavy-950/75 border border-slate-200/80 dark:border-slate-800 hover:border-warmgold-500/40 transition-all flex flex-col justify-between space-y-4">  
                        <div>  
                            <div class="flex items-center justify-between gap-2 mb-3">  
                                <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-xs font-bold bg-warmgold-500/10 text-warmgold-700 dark:text-warmgold-300">  
                                    <i data-lucide="${item.icon}" class="w-3.5 h-3.5"></i>  
                                    ${currentLang === 'ar' ? item.badgeAr : item.badgeEn}  
                                </span>  
                                <span class="text-xs font-bold text-slate-400 dark:text-slate-500 tabular-nums">#${item.num}</span>  
                            </div>  
                            <h3 class="text-base sm:text-lg font-bold text-slate-900 dark:text-white mb-3">  
                                ${currentLang === 'ar' ? item.titleAr : item.titleEn}  
                            </h3>  
                            <ul class="space-y-2.5">  
                                ${points.map(pt => `  
                                    <li class="flex items-start gap-2.5 text-xs sm:text-sm text-slate-700 dark:text-slate-300 leading-relaxed">  
                                        <i data-lucide="check-circle-2" class="w-4 h-4 text-emeraldgrid-500 shrink-0 mt-0.5"></i>  
                                        <span>${pt}</span>  
                                    </li>  
                                `).join('')}  
                            </ul>  
                        </div>  
                    </div>  
                `;  
            }).join('');  
        }  
  
        function renderDigitalTools() {  
            const container = document.getElementById('digital-tools-list');  
            container.innerHTML = digitalToolsData.map(tool => `  
                <div class="p-3.5 rounded-2xl bg-slate-50/90 dark:bg-gridnavy-950/75 border border-slate-200/80 dark:border-slate-800 space-y-2">  
                    <div class="flex items-center justify-between text-xs gap-2">  
                        <span class="font-bold text-slate-800 dark:text-slate-200">${currentLang === 'ar' ? tool.nameAr : tool.nameEn}</span>  
                        <span class="shrink-0 font-bold text-warmgold-700 dark:text-warmgold-400">${currentLang === 'ar' ? tool.tagAr : tool.tagEn}</span>  
                    </div>  
                    <div class="w-full h-2 rounded-full bg-slate-200 dark:bg-gridnavy-900 overflow-hidden">  
                        <div class="h-full rounded-full bg-gradient-to-r from-warmgold-500 to-emeraldgrid-400" style="width: ${tool.pct}%"></div>  
                    </div>  
                </div>  
            `).join('');  
        }  
  
        function renderModalPoints() {  
            const container = document.getElementById('modal-points');  
            const pts = currentLang === 'ar' ? [  
                "<strong>المؤهلات والخبرات:</strong> ماجستير الهندسة الكهربائية وماجستير الإدارة الهندسية (قيد الإنجاز)، مع تدرج منذ 2011 في الشركة السعودية للطاقة عبر أقسام العمليات، الصيانة، التخطيط والإنشاءات، مركز المجاردة، المشاريع وأتمتة الشبكات، وتخطيط وتحسين الشبكات.",  
                "<strong>إعادة الدراسة والأتمتة:</strong> إعادة دراسة الشبكات لتحسين توزيع الأحمال وخفض الفاقد والتكاليف التشغيلية، وأتمتة الأعمال وعكسها لحظياً وفق دليل الشركة ومستهدفاتها.",  
                "<strong>الموثوقية والكفاءة ورضا العملاء:</strong> الالتزام بالمعايير المضمونة وخفض الانقطاعات والبلاغات، مع الالتزام بتحسين الموثوقية ورفع كفاءة الشبكة وتحقيق رضا العملاء وتقليل الشكاوى ورفع المستهدفات."  
            ] : [  
                "<strong>Qualifications & Track Record:</strong> M.Sc. Electrical Engineering and M.Sc. Engineering Management (in progress), paired with progression since 2011 at Saudi Power across Operations, Maintenance, Planning & Construction, Al-Majaridah Center, Planning/Construction/Projects/Automation, and Grid Planning & Optimization.",  
                "<strong>Re-Study & Automation:</strong> Re-studying electrical networks to optimize loads and cut losses/OPEX, while automating workflows and reflecting KPIs in real time aligned with the company manual and targets.",  
                "<strong>Reliability, Efficiency & Satisfaction:</strong> Upholding Guaranteed Standards and reducing outages and reports, while improving reliability, raising grid efficiency, achieving customer satisfaction, reducing complaints, and raising targets."  
            ];  
            container.innerHTML = pts.map(p => `<div class="p-3.5 rounded-xl bg-slate-50 dark:bg-gridnavy-950 border border-slate-200/80 dark:border-slate-800">${p}</div>`).join('');  
        }  
  
        function openBriefModal() {  
            renderModalPoints();  
            const modal = document.getElementById('brief-modal');  
            modal.classList.remove('hidden');  
            modal.classList.add('flex');  
            lucide.createIcons();  
        }  
  
        function closeBriefModal() {  
            const modal = document.getElementById('brief-modal');  
            modal.classList.add('hidden');  
            modal.classList.remove('flex');  
        }  
  
        function initCharts() {  
            const isDark = document.documentElement.classList.contains('dark');  
            const labelColor = isDark ? '#CBD5E1' : '#334155';  
            const gridColor = isDark ? 'rgba(148, 163, 184, 0.14)' : 'rgba(15, 23, 42, 0.08)';  
            const fontFamily = currentLang === 'ar' ? 'IBM Plex Sans Arabic' : 'Plus Jakarta Sans';  
  
            if (domainChart) domainChart.destroy();  
            const distCtx = document.getElementById('domainDistributionChart').getContext('2d');  
            const distLabels = currentLang === 'ar'  
                ? ['العمليات والصيانة ومركز المجاردة', 'التخطيط والإنشاءات والتحسين', 'المشاريع وأتمتة الشبكات']  
                : ['Operations, Maint. & Center', 'Planning, Const. & Optimization', 'Projects & Grid Automation'];  
  
            domainChart = new Chart(distCtx, {  
                type: 'doughnut',  
                data: {  
                    labels: distLabels,  
                    datasets: [{  
                        data: [7, 6, 3],  
                        backgroundColor: ['#10B981', '#F59E0B', '#0EA5E9'],  
                        borderColor: isDark ? '#0A1226' : '#FFFFFF',  
                        borderWidth: 3  
                    }]  
                },  
                options: {  
                    responsive: true,  
                    maintainAspectRatio: false,  
                    cutout: '64%',  
                    plugins: {  
                        legend: {  
                            position: 'bottom',  
                            labels: {  
                                color: labelColor,  
                                padding: 12,  
                                font: { family: fontFamily, size: 11, weight: '600' }  
                            }  
                        }  
                    }  
                }  
            });  
  
            if (kpiChart) kpiChart.destroy();  
            const kpiCtx = document.getElementById('kpiImpactChart').getContext('2d');  
            const kpiLabels = currentLang === 'ar'  
                ? ['الموثوقية والكفاءة ورضا العملاء (%)', 'الأتمتة والمعايير (%)', 'خفض الفاقد والتكاليف (%)', 'خفض الانقطاعات والبلاغات (%)']  
                : ['Reliability, Efficiency & Satisfaction (%)', 'Automation & Standards (%)', 'Loss & OPEX Cut (%)', 'Outages & Reports Cut (%)'];  
  
            const activeValues = kpiCommandData[currentScenario].chartValues;  
  
            kpiChart = new Chart(kpiCtx, {  
                type: 'bar',  
                data: {  
                    labels: kpiLabels,  
                    datasets: [  
                        {  
                            label: currentLang === 'ar' ? kpiCommandData[currentScenario].labelAr : kpiCommandData[currentScenario].labelEn,  
                            data: activeValues,  
                            backgroundColor: ['#10B981', '#0EA5E9', '#F59E0B', '#6366F1'],  
                            borderRadius: 8,  
                            barThickness: 26  
                        }  
                    ]  
                },  
                options: {  
                    responsive: true,  
                    maintainAspectRatio: false,  
                    scales: {  
                        y: {  
                            beginAtZero: true,  
                            max: 110,  
                            grid: { color: gridColor },  
                            ticks: { color: labelColor, font: { family: fontFamily, size: 11 } }  
                        },  
                        x: {  
                            grid: { display: false },  
                            ticks: { color: labelColor, font: { family: fontFamily, size: 11, weight: '600' } }  
                        }  
                    },  
                    plugins: {  
                        legend: { display: false }  
                    }  
                }  
            });  
        }  
  
        function selectImprovementTab(tabIndex) {  
            selectedImpTab = tabIndex;  
            document.querySelectorAll('.imp-tab').forEach(btn => {  
                btn.classList.remove('bg-warmgold-500', 'text-slate-950', 'shadow-sm');  
                btn.classList.add('text-slate-600', 'dark:text-slate-400');  
            });  
            const activeTab = document.getElementById(`imp-tab-${tabIndex}`);  
            activeTab.classList.add('bg-warmgold-500', 'text-slate-950', 'shadow-sm');  
            activeTab.classList.remove('text-slate-600', 'dark:text-slate-400');  
  
            renderImprovements();  
            lucide.createIcons();  
        }  
  
        function filterWorks(domain) {  
            selectedWorkFilter = domain;  
            document.querySelectorAll('.work-filter-btn').forEach(btn => {  
                btn.classList.remove('bg-warmgold-500', 'text-slate-950', 'shadow-sm');  
                btn.classList.add('text-slate-600', 'dark:text-slate-400');  
            });  
            const activeBtn = document.getElementById(`work-filter-${domain}`);  
            activeBtn.classList.add('bg-warmgold-500', 'text-slate-950', 'shadow-sm');  
            activeBtn.classList.remove('text-slate-600', 'dark:text-slate-400');  
  
            renderWorkExperience();  
            lucide.createIcons();  
        }  
  
        function toggleLanguage() {  
            currentLang = currentLang === 'ar' ? 'en' : 'ar';  
            const html = document.documentElement;  
            html.setAttribute('lang', currentLang);  
            html.setAttribute('dir', currentLang === 'ar' ? 'rtl' : 'ltr');  
  
            document.getElementById('lang-btn-text').textContent = currentLang === 'ar' ? 'EN' : 'العربية';  
  
            document.querySelectorAll('[data-i18n]').forEach(el => {  
                const key = el.getAttribute('data-i18n');  
                if (dictionary[currentLang][key]) {  
                    if (key === 'pitch_body' || key === 'pitch_strategic_add' || key.startsWith('fw_')) {  
                        el.innerHTML = dictionary[currentLang][key];  
                    } else {  
                        el.textContent = dictionary[currentLang][key];  
                    }  
                }  
            });  
  
            renderNominationPillars();  
            renderKpiCommandCards();  
            renderQualifications();  
            renderWorkExperience();  
            renderImprovements();  
            renderDigitalTools();  
            renderModalPoints();  
            initCharts();  
            lucide.createIcons();  
        }  
  
        function toggleTheme() {  
            const html = document.documentElement;  
            html.classList.toggle('dark');  
            const isDark = html.classList.contains('dark');  
            document.getElementById('theme-icon').setAttribute('data-lucide', isDark ? 'sun' : 'moon');  
            initCharts();  
            lucide.createIcons();  
        }  
  
        function copyText(text, type) {  
            const tempInput = document.createElement('textarea');  
            tempInput.value = text;  
            tempInput.style.position = 'fixed';  
            tempInput.style.opacity = '0';  
            document.body.appendChild(tempInput);  
            tempInput.select();  
            try {  
                document.execCommand('copy');  
                const msg = type === 'phone' ? dictionary[currentLang].copied_phone : dictionary[currentLang].copied_email;  
                showToast(msg);  
            } catch (e) {  
                console.error(e);  
            }  
            document.body.removeChild(tempInput);  
        }  
  
        function showToast(message) {  
            const container = document.getElementById('toast-container');  
            const toast = document.createElement('div');  
            toast.className = 'flex items-center gap-2 px-4 py-3 rounded-xl bg-gridnavy-900 dark:bg-warmgold-500 text-white dark:text-slate-950 text-xs font-bold shadow-xl border border-white/10 transition-all duration-300';  
            toast.innerHTML = `<i data-lucide="check-circle" class="w-4 h-4 text-emeraldgrid-400 dark:text-slate-950"></i><span>${message}</span>`;  
            container.appendChild(toast);  
            lucide.createIcons();  
  
            setTimeout(() => {  
                toast.style.opacity = '0';  
                toast.style.transform = 'translateY(8px)';  
                setTimeout(() => toast.remove(), 300);  
            }, 2800);  
        }  
  
        function highlightActiveNav() {  
            const sections = document.querySelectorAll('main section[id]');  
            const navLinks = document.querySelectorAll('.nav-link');  
            let currentId = '';  
            sections.forEach(sec => {  
                const rect = sec.getBoundingClientRect();  
                if (rect.top <= 160 && rect.bottom >= 120) {  
                    currentId = sec.id;  
                }  
            });  
            navLinks.forEach(link => {  
                const href = link.getAttribute('href');  
                if (href === '#' + currentId) {  
                    link.classList.add('bg-white', 'dark:bg-gridnavy-700', 'text-warmgold-600', 'dark:text-warmgold-300', 'shadow-sm');  
                } else {  
                    link.classList.remove('bg-white', 'dark:bg-gridnavy-700', 'text-warmgold-600', 'dark:text-warmgold-300', 'shadow-sm');  
                }  
            });  
        }  
  
        window.addEventListener('scroll', highlightActiveNav, { passive: true });  
        document.addEventListener('keydown', e => {  
            if (e.key === 'Escape') closeBriefModal();  
        });  
  
        highlightActiveNav();  
        window.addEventListener('DOMContentLoaded', () => {  
            renderNominationPillars();  
            renderKpiCommandCards();  
            renderQualifications();  
            renderWorkExperience();  
            renderImprovements();  
            renderDigitalTools();  
            renderModalPoints();  
            initCharts();  
            lucide.createIcons();  
        });  
    </script>  
</body>  
</html>  
