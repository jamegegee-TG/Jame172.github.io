<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>กระดานจำลองการซุ่มโจมตี 2D PRO — 50 สมรภูมิยุทธวิธี</title>
    <meta name="description" content="กระดานจำลองการซุ่มโจมตีและแก้การซุ่มโจมตี 2D สำหรับหมู่ปืนเล็ก 11 นาย พร้อม 50 สมรภูมิยุทธวิธี ระบบวาดลูกศรเคลื่อนที่ และ AI ข้าศึกอัจฉริยะ">
    <meta name="theme-color" content="#090e14">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='14' fill='%23090e14'/%3E%3Ccircle cx='32' cy='32' r='18' fill='none' stroke='%2310b981' stroke-width='4'/%3E%3Cline x1='32' y1='6' x2='32' y2='20' stroke='%2310b981' stroke-width='4' stroke-linecap='round'/%3E%3Cline x1='32' y1='44' x2='32' y2='58' stroke='%2310b981' stroke-width='4' stroke-linecap='round'/%3E%3Cline x1='6' y1='32' x2='20' y2='32' stroke='%2310b981' stroke-width='4' stroke-linecap='round'/%3E%3Cline x1='44' y1='32' x2='58' y2='32' stroke='%2310b981' stroke-width='4' stroke-linecap='round'/%3E%3Ccircle cx='32' cy='32' r='4' fill='%23ef4444'/%3E%3C/svg%3E">
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@500;700&family=Prompt:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        html, body {
            height: 100dvh;
            overscroll-behavior: none;
        }
        body {
            font-family: 'Prompt', sans-serif;
            background-color: #090e14;
            color: #e2e8f0;
            overflow: hidden;
            user-select: none;
            -webkit-user-select: none;
            -webkit-tap-highlight-color: transparent;
        }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        .safe-bottom { padding-bottom: env(safe-area-inset-bottom, 0px); }
        .font-mono-tech { font-family: 'JetBrains Mono', monospace; }
        .glass {
            background: rgba(11, 18, 26, 0.88);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(148, 163, 184, 0.18);
            box-shadow: 0 8px 28px rgba(0,0,0,0.55);
        }
        ::-webkit-scrollbar { width: 5px; height: 5px; }
        ::-webkit-scrollbar-track { background: #090e14; }
        ::-webkit-scrollbar-thumb { background: #263547; border-radius: 4px; }
        canvas { touch-action: none; }
        .pulse-danger { animation: pulseDanger 1s infinite; }
        @keyframes pulseDanger {
            0%, 100% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0.75); }
            50% { box-shadow: 0 0 0 9px rgba(239, 68, 68, 0); }
        }
        .rank-stamp { animation: stampIn 0.45s cubic-bezier(0.22, 1, 0.36, 1) forwards; }
        @keyframes stampIn {
            0% { transform: scale(2.4) rotate(-18deg); opacity: 0; }
            70% { transform: scale(0.92) rotate(-6deg); opacity: 1; }
            100% { transform: scale(1) rotate(-8deg); opacity: 1; }
        }
        input[type=range] {
            -webkit-appearance: none; background: #1e293b; height: 5px; border-radius: 4px;
        }
        input[type=range]::-webkit-slider-thumb {
            -webkit-appearance: none; width: 14px; height: 14px; border-radius: 50%;
            background: #10b981; cursor: pointer; border: 2px solid #090e14;
        }
        .tool-active {
            background: rgba(16, 185, 129, 0.22) !important;
            border-color: #10b981 !important;
            color: #6ee7b7 !important;
            box-shadow: 0 0 12px rgba(16, 185, 129, 0.3);
        }
        .cmd-btn:not(:disabled):active { transform: scale(0.95); }
    </style>
</head>
<body class="h-[100dvh] w-screen flex flex-col overflow-hidden">

    <!-- ==================== COMPACT TOP HUD ==================== -->
    <header class="h-12 sm:h-14 shrink-0 bg-[#0c141d] border-b border-slate-800 px-2 sm:px-3 flex items-center justify-between gap-1.5 sm:gap-2 z-30">
        <!-- Left: Brand + 50-Level Selector -->
        <div class="flex items-center gap-1.5 sm:gap-2 min-w-0">
            <div class="w-8 h-8 sm:w-9 sm:h-9 rounded-xl bg-emerald-500/20 border border-emerald-500/40 flex items-center justify-center text-emerald-400 shrink-0">
                <i class="fa-solid fa-crosshairs text-sm sm:text-base"></i>
            </div>
            <div class="hidden xl:block leading-tight">
                <div class="text-sm font-bold text-white">ซุ่มโจมตี 2D <span class="text-emerald-400 font-mono-tech">PRO</span></div>
                <div class="text-[10px] text-slate-400">50 สมรภูมิยุทธวิธี • Smart AI</div>
            </div>
            <button onclick="openMissionModal()" class="ml-0.5 sm:ml-1 flex items-center gap-1.5 sm:gap-2 px-2 sm:px-3 py-1 sm:py-1.5 rounded-xl bg-slate-900 hover:bg-slate-800 border border-emerald-500/45 transition max-w-[155px] sm:max-w-xs">
                <span id="hdr-code" class="font-mono-tech text-[10px] sm:text-[11px] font-bold px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300 shrink-0">L01</span>
                <span id="hdr-name" class="text-[11px] sm:text-sm font-semibold text-white truncate">ตัวแอลคลาสสิก</span>
                <span class="text-[10px] text-emerald-400 font-mono-tech hidden sm:inline">(1–50)</span>
                <i class="fa-solid fa-chevron-down text-[10px] text-emerald-400 shrink-0"></i>
            </button>
        </div>

        <!-- Center: Live Battle Scoreboard -->
        <div class="hidden md:flex items-center gap-2.5 bg-[#070b10] px-3 py-1 rounded-xl border border-slate-800 text-xs">
            <div class="flex items-center gap-1.5 text-emerald-400 font-semibold" title="กำลังพลฝ่ายเราที่เหลือ">
                <i class="fa-solid fa-shield-halved"></i>
                <span id="hud-friendly" class="font-mono-tech text-white">11/11</span>
            </div>
            <span class="text-slate-700">|</span>
            <div class="flex items-center gap-1.5 text-red-400 font-semibold" title="ข้าศึกที่ถูกทำลาย">
                <i class="fa-solid fa-skull"></i>
                <span id="hud-enemy" class="font-mono-tech text-white">0/10</span>
            </div>
            <span class="text-slate-700">|</span>
            <span id="hud-ai-state" class="px-2 py-0.5 rounded-md bg-amber-500/15 text-amber-300 font-medium text-[11px]">AI: ลาดตระเวน</span>
            <span id="hud-wave" class="hidden px-2 py-0.5 rounded-md bg-purple-500/20 text-purple-300 font-mono-tech text-[10px]">W1/2</span>
        </div>

        <!-- Right: Roster, Optical Mode, Speed, Sound, Sidebar -->
        <div class="flex items-center gap-1.5 shrink-0">
            <button onclick="openRosterModal()" class="px-2.5 py-1.5 rounded-lg bg-red-950/60 hover:bg-red-900/80 border border-red-500/45 text-red-200 text-xs font-semibold flex items-center gap-1.5 transition" title="ทำเนียบกำลังพล & ระบบตัดยอดจริง">
                <i class="fa-solid fa-users-viewfinder text-red-400"></i>
                <span class="hidden sm:inline">กำลังพล</span>
                <span id="hdr-roster-cnt" class="font-mono-tech text-[11px] px-1.5 py-0.5 rounded bg-black/40 text-emerald-300">11/11</span>
            </button>
            <div class="hidden sm:flex items-center bg-[#070b10] p-0.5 rounded-lg border border-slate-800 text-[10px]">
                <button onclick="setOptical('DAY')" id="opt-DAY" class="px-2 py-1 rounded-md font-semibold bg-emerald-600 text-white">DAY</button>
                <button onclick="setOptical('DARK')" id="opt-DARK" class="px-2 py-1 rounded-md font-semibold text-slate-400 hover:text-white">DARK</button>
                <button onclick="setOptical('NVG')" id="opt-NVG" class="px-2 py-1 rounded-md font-semibold text-slate-400 hover:text-emerald-300">NVG</button>
                <button onclick="setOptical('FLIR')" id="opt-FLIR" class="px-2 py-1 rounded-md font-semibold text-slate-400 hover:text-amber-300">FLIR</button>
            </div>
            <button onclick="cycleSpeed()" id="btn-speed" class="px-2 py-1.5 rounded-lg bg-slate-900 hover:bg-slate-800 border border-slate-700 font-mono-tech text-[11px] text-cyan-300 font-bold" title="ความเร็ว">1.0x</button>
            <button onclick="toggleAudio()" class="w-8 h-8 rounded-lg bg-slate-900 hover:bg-slate-800 border border-slate-700 text-slate-300 flex items-center justify-center" title="เปิด/ปิดเสียง">
                <i id="icon-audio" class="fa-solid fa-volume-high text-xs"></i>
            </button>
            <button onclick="toggleFullscreen()" class="w-8 h-8 rounded-lg bg-slate-900 hover:bg-slate-800 border border-slate-700 text-slate-300 flex items-center justify-center" title="เต็มจอ">
                <i id="icon-fs" class="fa-solid fa-expand text-xs"></i>
            </button>
            <button onclick="toggleSidebar()" class="px-2.5 py-1.5 rounded-lg bg-slate-900 hover:bg-slate-800 border border-slate-700 text-slate-200 text-xs font-semibold flex items-center gap-1" title="แผงยุทธวิธี">
                <i class="fa-solid fa-sliders text-emerald-400"></i>
                <span class="hidden sm:inline">แผงยุทธวิธี</span>
            </button>
        </div>
    </header>

    <!-- ==================== MAIN WORKSPACE ==================== -->
    <div class="flex-1 flex min-h-0 relative overflow-hidden">
        <main class="flex-1 flex flex-col relative min-w-0 bg-[#070b10] overflow-hidden">
            <div class="absolute top-2 left-2 right-2 sm:top-2.5 sm:left-3 sm:right-3 z-20 pointer-events-none flex flex-col sm:flex-row items-start sm:items-center justify-between gap-1.5 sm:gap-2">
                <!-- Mobile-Only Live Battle Scoreboard Pill -->
                <div class="flex md:hidden items-center justify-between w-full gap-2 pointer-events-auto">
                    <div class="glass rounded-lg px-2.5 py-1 flex items-center gap-2 text-[11px]">
                        <span class="text-emerald-400 font-semibold"><i class="fa-solid fa-shield-halved mr-1"></i><span id="hud-friendly-m" class="font-mono-tech text-white">11/11</span></span>
                        <span class="text-slate-700">|</span>
                        <span class="text-red-400 font-semibold"><i class="fa-solid fa-skull mr-1"></i><span id="hud-enemy-m" class="font-mono-tech text-white">0/10</span></span>
                    </div>
                    <span id="hud-ai-state-m" class="glass px-2 py-1 rounded-lg text-amber-300 font-medium text-[10px] truncate max-w-[48%]">AI: ลาดตระเวน</span>
                </div>
                <div id="radio-box" class="pointer-events-auto glass rounded-xl px-2.5 sm:px-3.5 py-1 sm:py-1.5 max-w-2xl flex items-center gap-2 border-emerald-500/35">
                    <span id="radio-dot" class="w-2 h-2 sm:w-2.5 sm:h-2.5 rounded-full bg-emerald-400 animate-pulse shrink-0"></span>
                    <div class="text-[11px] sm:text-xs leading-snug line-clamp-2 sm:line-clamp-none">
                        <span id="radio-tag" class="font-mono-tech text-[9px] sm:text-[10px] font-bold px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300 mr-1">PLAN</span>
                        <span id="radio-msg" class="text-slate-100 font-medium">แตะโหมด ลากลูกศรเคลื่อนที่ แล้วแตะบนแผนที่เพื่อวางเส้นทางรุก จากนั้นกด เริ่มการรบ!</span>
                    </div>
                </div>
                <div id="frat-badge" class="hidden pointer-events-auto bg-red-950/95 border border-red-500 text-red-100 px-3 py-1 rounded-xl text-[11px] sm:text-xs font-bold flex items-center gap-2 pulse-danger">
                    <i class="fa-solid fa-triangle-exclamation text-red-400"></i>
                    <span>⚠ เสี่ยงยิงกันเอง! ปรับมุมยิงหรือเปิด Auto Shift</span>
                </div>
            </div>

            <!-- Canvas Container -->
            <div id="canvas-wrap" class="flex-1 relative w-full h-full">
                <canvas id="simCanvas" class="w-full h-full block"></canvas>
            </div>

            <!-- Bottom Tactical Command Dock (Mobile Optimized) -->
            <div class="absolute bottom-2 sm:bottom-2.5 left-1/2 -translate-x-1/2 z-20 w-[98%] sm:w-[97%] max-w-5xl safe-bottom">
                <div class="glass rounded-2xl p-1.5 sm:p-2 flex flex-col gap-1.5">
                    <!-- Row 1: Planning & Arrow-Path Tools (Horizontal scroll on mobile) -->
                    <div class="flex items-center justify-between gap-1.5 pb-1.5 border-b border-slate-800/80 overflow-x-auto no-scrollbar">
                        <div class="flex items-center gap-1 flex-nowrap shrink-0">
                            <button id="tool-MOVE" onclick="setTool('MOVE')" class="tool-active shrink-0 px-2.5 py-1.5 sm:py-1 rounded-lg bg-slate-900 border border-slate-700 text-slate-300 text-[11px] font-semibold flex items-center gap-1 transition">
                                <i class="fa-solid fa-up-down-left-right"></i><span><span class="hidden sm:inline">[Q] </span>จัดวาง</span>
                            </button>
                            <button id="tool-ARROW" onclick="setTool('ARROW')" class="shrink-0 px-2.5 py-1.5 sm:py-1 rounded-lg bg-slate-900 border border-slate-700 text-slate-300 text-[11px] font-semibold flex items-center gap-1 transition hover:border-cyan-500/60">
                                <i class="fa-solid fa-route text-cyan-400"></i><span><span class="hidden sm:inline">[W] </span>ลูกศร</span>
                            </button>
                            <button id="tool-CLAYMORE" onclick="setTool('CLAYMORE')" class="shrink-0 px-2.5 py-1.5 sm:py-1 rounded-lg bg-slate-900 border border-slate-700 text-slate-300 text-[11px] font-semibold flex items-center gap-1 transition hover:border-orange-500/60">
                                <i class="fa-solid fa-bomb text-orange-400"></i><span><span class="hidden sm:inline">[E] </span>เคลย์มอร์</span>
                            </button>
                            <span class="text-slate-700 mx-0.5">|</span>
                            <button id="grp-ALL" onclick="selectGroup('ALL')" class="shrink-0 px-2 py-1.5 sm:py-1 rounded-lg bg-slate-900 hover:bg-slate-800 border border-slate-700 text-slate-200 text-[10px] font-semibold transition">ทั้งหมู่</button>
                            <button id="grp-assault" onclick="selectGroup('assault')" class="shrink-0 px-2 py-1.5 sm:py-1 rounded-lg bg-emerald-950/60 hover:bg-emerald-900 border border-emerald-500/40 text-emerald-300 text-[10px] font-semibold transition">โจมตี</button>
                            <button id="grp-support" onclick="selectGroup('support')" class="shrink-0 px-2 py-1.5 sm:py-1 rounded-lg bg-amber-950/60 hover:bg-amber-900 border border-amber-500/40 text-amber-300 text-[10px] font-semibold transition">สนับสนุน</button>
                            <button id="grp-security" onclick="selectGroup('security')" class="shrink-0 px-2 py-1.5 sm:py-1 rounded-lg bg-purple-950/60 hover:bg-purple-900 border border-purple-500/40 text-purple-300 text-[10px] font-semibold transition">รปภ.</button>
                            <button onclick="clearSelectedPath()" class="shrink-0 px-2 py-1.5 sm:py-1 rounded-lg bg-slate-900 hover:bg-red-950/70 border border-slate-700 hover:border-red-500/50 text-slate-300 hover:text-red-300 text-[11px] font-medium flex items-center gap-1 transition" title="ล้างเส้นทางลูกศรของหน่วย/กลุ่มที่เลือก">
                                <i class="fa-solid fa-eraser"></i><span class="hidden sm:inline">ล้างเส้นทาง</span>
                            </button>
                            <button onclick="applyAutoPlanHint()" class="shrink-0 px-2.5 py-1.5 sm:py-1 rounded-lg bg-indigo-950/70 hover:bg-indigo-900 border border-indigo-500/45 text-indigo-200 text-[11px] font-semibold flex items-center gap-1 transition">
                                <i class="fa-solid fa-wand-magic-sparkles text-indigo-400"></i><span>แผนแนะนำ</span>
                            </button>
                        </div>
                        <div class="flex items-center gap-1.5 shrink-0">
                            <div class="flex items-center bg-[#070b10] p-0.5 rounded-lg border border-slate-800 text-[10px]">
                                <button id="mode-auto" onclick="setControlMode('AUTO')" class="px-2 py-1 sm:py-0.5 rounded-md font-semibold bg-emerald-600 text-white transition">Auto</button>
                                <button id="mode-manual" onclick="setControlMode('MANUAL')" class="px-2 py-1 sm:py-0.5 rounded-md font-semibold text-slate-400 hover:text-white transition">Manual</button>
                            </div>
                            <span id="sim-clock" class="font-mono-tech text-[10px] sm:text-[11px] text-slate-400 px-1">T+00.0s</span>
                        </div>
                    </div>

                    <!-- Row 2: Play/Reset + 5 Tactical Combat Orders -->
                    <div class="flex items-center justify-between gap-1.5">
                        <div class="flex items-center gap-1 shrink-0">
                            <button id="btn-play" onclick="togglePlay()" class="px-3 sm:px-4 py-2 sm:py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-xs flex items-center gap-1.5 shadow-lg shadow-emerald-900/50 transition active:scale-95">
                                <i id="icon-play" class="fa-solid fa-play"></i>
                                <span id="text-play">เริ่มรบ</span>
                            </button>
                            <button onclick="resetSim()" class="px-2.5 py-2 sm:py-1.5 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-200 text-xs font-semibold flex items-center gap-1 transition" title="รีเซ็ตด่าน">
                                <i class="fa-solid fa-rotate-left"></i><span class="hidden sm:inline">รีเซ็ต</span>
                            </button>
                        </div>

                        <div class="grid grid-cols-5 gap-1 flex-1 max-w-2xl">
                            <button id="cmd-1" onclick="triggerCmd(1)" class="cmd-btn relative px-1 py-2 sm:py-1.5 rounded-xl bg-orange-950/75 hover:bg-orange-900 border border-orange-500/45 text-orange-200 flex flex-col sm:flex-row items-center justify-center gap-0.5 sm:gap-1 text-[9px] sm:text-[11px] font-semibold transition disabled:opacity-40">
                                <span class="hidden sm:inline font-mono-tech text-[9px] text-orange-400">[1]</span>
                                <i class="fa-solid fa-burst text-orange-400 text-xs sm:text-[11px]"></i>
                                <span id="lbl-cmd-1" class="truncate max-w-full">เคลย์มอร์</span>
                            </button>
                            <button id="cmd-2" onclick="triggerCmd(2)" class="cmd-btn relative px-1 py-2 sm:py-1.5 rounded-xl bg-red-950/75 hover:bg-red-900 border border-red-500/45 text-red-200 flex flex-col sm:flex-row items-center justify-center gap-0.5 sm:gap-1 text-[9px] sm:text-[11px] font-semibold transition">
                                <span class="hidden sm:inline font-mono-tech text-[9px] text-red-400">[2]</span>
                                <i class="fa-solid fa-fire text-red-400 text-xs sm:text-[11px]"></i>
                                <span id="lbl-cmd-2" class="truncate max-w-full">เปิดยิง</span>
                            </button>
                            <button id="cmd-3" onclick="triggerCmd(3)" class="cmd-btn relative px-1 py-2 sm:py-1.5 rounded-xl bg-amber-950/75 hover:bg-amber-900 border border-amber-500/45 text-amber-200 flex flex-col sm:flex-row items-center justify-center gap-0.5 sm:gap-1 text-[9px] sm:text-[11px] font-semibold transition disabled:opacity-40">
                                <span class="hidden sm:inline font-mono-tech text-[9px] text-amber-400">[3]</span>
                                <i class="fa-solid fa-arrows-turn-right text-amber-400 text-xs sm:text-[11px]"></i>
                                <span id="lbl-cmd-3" class="truncate max-w-full">ย้ายแนว</span>
                            </button>
                            <button id="cmd-4" onclick="triggerCmd(4)" class="cmd-btn relative px-1 py-2 sm:py-1.5 rounded-xl bg-cyan-950/80 hover:bg-cyan-900 border border-cyan-400/60 text-cyan-100 flex flex-col sm:flex-row items-center justify-center gap-0.5 sm:gap-1 text-[9px] sm:text-[11px] font-bold transition shadow-sm shadow-cyan-900/40">
                                <span class="hidden sm:inline font-mono-tech text-[9px] text-cyan-300">[4/G]</span>
                                <i class="fa-solid fa-person-running text-cyan-300 text-xs sm:text-[11px]"></i>
                                <span id="lbl-cmd-4" class="truncate max-w-full">GO!</span>
                            </button>
                            <button id="cmd-5" onclick="triggerCmd(5)" class="cmd-btn relative px-1 py-2 sm:py-1.5 rounded-xl bg-slate-800/85 hover:bg-slate-700 border border-slate-500/45 text-slate-200 flex flex-col sm:flex-row items-center justify-center gap-0.5 sm:gap-1 text-[9px] sm:text-[11px] font-semibold transition disabled:opacity-40">
                                <span class="hidden sm:inline font-mono-tech text-[9px] text-slate-400">[5]</span>
                                <i class="fa-solid fa-smog text-slate-300 text-xs sm:text-[11px]"></i>
                                <span class="truncate max-w-full">ควัน</span>
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </main>

        <!-- MOBILE SIDEBAR BACKDROP -->
        <div id="sidebar-backdrop" onclick="toggleSidebar()" class="hidden fixed inset-0 bg-black/60 backdrop-blur-xs z-30 lg:hidden"></div>

        <!-- COLLAPSIBLE RIGHT TACTICAL PANEL (Drawer on Mobile, Docked on Desktop) -->
        <aside id="sidebar" class="fixed lg:static inset-y-0 right-0 w-[86vw] max-w-[340px] lg:w-80 xl:w-[335px] shrink-0 bg-[#0c141d] border-l border-slate-800 overflow-y-auto z-40 lg:z-20 hidden lg:block shadow-2xl lg:shadow-none">
            <div class="lg:hidden sticky top-0 z-10 bg-[#0c141d]/95 backdrop-blur px-3 py-2.5 border-b border-slate-800 flex items-center justify-between">
                <span class="text-xs font-bold text-emerald-400"><i class="fa-solid fa-sliders mr-1.5"></i>แผงยุทธวิธี & กำลังพล</span>
                <button onclick="toggleSidebar()" class="w-7 h-7 rounded-lg bg-slate-800 text-slate-200 flex items-center justify-center">
                    <i class="fa-solid fa-xmark text-xs"></i>
                </button>
            </div>
            <div class="p-3 space-y-2.5">
                <!-- Mission Brief -->
                <div class="glass rounded-xl p-3">
                    <div class="flex items-center justify-between mb-1">
                        <span id="side-camp" class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300">บทที่ 1: พื้นฐาน</span>
                        <span id="side-stars" class="text-amber-400 text-xs">★☆☆☆☆</span>
                    </div>
                    <h2 id="side-title" class="text-sm font-bold text-white">ด่าน 1: ตัวแอลคลาสสิก</h2>
                    <p id="side-desc" class="text-[11px] text-slate-300 mt-1 leading-relaxed"></p>
                    <div id="side-tags" class="flex flex-wrap gap-1 mt-2"></div>
                </div>

                <!-- Live Squad Roster & Permadeath Panel -->
                <div class="glass rounded-xl p-3 border-red-500/30">
                    <div class="flex items-center justify-between mb-2">
                        <h3 class="text-[11px] font-bold text-red-400"><i class="fa-solid fa-id-badge mr-1"></i>หมู่ปืนเล็ก 11 นาย (<span id="side-roster-cnt" class="font-mono-tech text-white">11/11</span>)</h3>
                        <button onclick="togglePermadeath()" id="btn-perma-badge" class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-red-500/20 border border-red-500/45 text-red-300 hover:bg-red-500/30 transition">
                            ตัดยอดจริง: เปิด
                        </button>
                    </div>
                    <div id="side-roster-list" class="space-y-2"></div>
                </div>

                <!-- Selected Unit & Arrow-Path Inspector -->
                <div class="glass rounded-xl p-3 border-cyan-500/30">
                    <div class="flex items-center justify-between mb-2">
                        <h3 class="text-[11px] font-bold text-cyan-400"><i class="fa-solid fa-route mr-1"></i>หน่วยที่เลือก & แผนเคลื่อนที่</h3>
                        <span id="insp-name" class="text-[10px] px-2 py-0.5 rounded bg-slate-800 text-cyan-200 truncate max-w-[135px]">คลิกหน่วยบนแผนที่</span>
                    </div>
                    <div id="insp-body" class="space-y-2 text-[11px] text-slate-400">
                        คลิกหน่วยฝ่ายเราเพื่อปรับมุมยิง หรือกด <b class="text-cyan-300">[W] ลากลูกศรเคลื่อนที่</b> (หรือคลิกขวาบนแผนที่) เพื่อวางเส้นทางเคลื่อนที่
                    </div>
                </div>

                <!-- Safety & Display Toggles -->
                <div class="glass rounded-xl p-3 space-y-2">
                    <h3 class="text-[11px] font-bold text-amber-400"><i class="fa-solid fa-shield-halved mr-1"></i>ความปลอดภัย & การแสดงผล</h3>
                    <label class="flex items-start justify-between gap-2 p-2 rounded-lg bg-slate-900/80 border border-slate-800 cursor-pointer">
                        <div>
                            <div class="text-[11px] font-semibold text-emerald-300">ย้ายแนวอัตโนมัติ (Auto Shift/Lift)</div>
                            <div class="text-[10px] text-slate-400">หยุด/ย้ายแนวยิงอัตโนมัติเมื่อฝ่ายเดียวกันเคลื่อนผ่าน</div>
                        </div>
                        <input type="checkbox" id="chk-autoshift" checked onchange="evaluateSafety(); render();" class="mt-0.5 w-4 h-4 accent-emerald-500 cursor-pointer shrink-0">
                    </label>
                    <div class="grid grid-cols-2 gap-1.5 text-[11px] pt-0.5">
                        <label class="flex items-center gap-1.5 cursor-pointer text-slate-300">
                            <input type="checkbox" id="lyr-sectors" checked onchange="render()" class="accent-emerald-500"> เขตการยิง
                        </label>
                        <label class="flex items-center gap-1.5 cursor-pointer text-slate-300">
                            <input type="checkbox" id="lyr-enemy-ai" checked onchange="render()" class="accent-red-500"> แนวเคลื่อนที่ข้าศึก
                        </label>
                        <label class="flex items-center gap-1.5 cursor-pointer text-slate-300">
                            <input type="checkbox" id="lyr-nato" checked onchange="render()" class="accent-emerald-500"> ป้ายชื่อหน่วย
                        </label>
                    </div>
                </div>

                <!-- Live 4-Item Tactical Checklist -->
                <div class="glass rounded-xl p-3">
                    <div class="flex items-center justify-between mb-1.5">
                        <h3 class="text-[11px] font-bold text-emerald-400"><i class="fa-solid fa-clipboard-check mr-1"></i>ตรวจสอบแผน (Live)</h3>
                        <span id="chk-score" class="font-mono-tech text-[11px] font-bold px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-300">4/4</span>
                    </div>
                    <div id="chk-items" class="space-y-1 text-[11px]"></div>
                </div>
            </div>
        </aside>
    </div>

    <!-- ==================== 50 MISSIONS SELECTOR MODAL ==================== -->
    <div id="mission-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-md flex items-center justify-center p-3 sm:p-5">
        <div class="glass rounded-2xl max-w-5xl w-full max-h-[92vh] flex flex-col overflow-hidden border-emerald-500/35">
            <div class="px-5 py-3.5 bg-slate-900/95 border-b border-slate-800 flex items-center justify-between">
                <div>
                    <h2 class="text-base sm:text-lg font-bold text-white"><i class="fa-solid fa-map-location-dot text-emerald-400 mr-2"></i>เลือกสมรภูมิยุทธวิธี (50 ด่าน — ง่ายไปหายาก)</h2>
                    <p id="modal-progress" class="text-[11px] text-slate-400">ผ่านแล้ว 0 / 50 ด่าน • เลือกเล่นได้ทันทีทุกสมรภูมิ</p>
                </div>
                <button onclick="closeMissionModal()" class="w-8 h-8 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 flex items-center justify-center">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <!-- 5 Campaign Tabs -->
            <div id="campaign-tabs" class="px-4 pt-3 pb-2 bg-slate-950/60 border-b border-slate-800 flex gap-1.5 overflow-x-auto shrink-0"></div>
            <!-- 10 Levels Grid for Active Campaign -->
            <div id="mission-grid" class="p-4 grid grid-cols-1 md:grid-cols-2 gap-2.5 overflow-y-auto"></div>
        </div>
    </div>

    <!-- ==================== SQUAD ROSTER & MEMORIAL MODAL ==================== -->
    <div id="roster-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-md flex items-center justify-center p-3 sm:p-5">
        <div class="glass rounded-2xl max-w-2xl w-full max-h-[90vh] flex flex-col overflow-hidden border-red-500/35">
            <div class="px-5 py-3.5 bg-slate-900/95 border-b border-slate-800 flex items-center justify-between">
                <div>
                    <h2 class="text-base sm:text-lg font-bold text-white"><i class="fa-solid fa-users-viewfinder text-red-400 mr-2"></i>ทำเนียบกำลังพล & ระบบตัดยอดจริง (Permadeath)</h2>
                    <p id="roster-modal-sub" class="text-[11px] text-slate-400">กำลังพลที่เสียชีวิตในภารกิจจะถูกตัดยอดถาวรในด่านถัดไป</p>
                </div>
                <button onclick="closeRosterModal()" class="w-8 h-8 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 flex items-center justify-center">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div class="p-4 overflow-y-auto space-y-4">
                <div class="flex flex-wrap items-center justify-between gap-2 p-3 rounded-xl bg-slate-900/90 border border-slate-800">
                    <label class="flex items-center gap-2.5 cursor-pointer">
                        <input type="checkbox" id="chk-permadeath" checked onchange="togglePermadeath(this.checked)" class="w-4 h-4 accent-red-500 cursor-pointer">
                        <div>
                            <div class="text-xs font-bold text-red-300">เปิดใช้งานระบบตัดยอดกำลังพลถาวร (Permadeath)</div>
                            <div class="text-[10px] text-slate-400">หากทหารเสียชีวิต (KIA) เมื่อจบด่านจะไม่เกิดใหม่ในด่านถัดไป</div>
                        </div>
                    </label>
                    <button onclick="recruitFreshSquad(false)" class="px-3 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-semibold flex items-center gap-1.5 shadow">
                        <i class="fa-solid fa-user-plus"></i><span>เบิกกำลังพลใหม่เต็มอัตรา (11/11)</span>
                    </button>
                </div>

                <div>
                    <h3 class="text-xs font-bold text-emerald-400 mb-2"><i class="fa-solid fa-shield-halved mr-1"></i>กำลังพลพร้อมรบ (Active Duty)</h3>
                    <div id="roster-active-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-2"></div>
                </div>

                <div>
                    <h3 class="text-xs font-bold text-red-400 mb-2"><i class="fa-solid fa-cross mr-1"></i>ทำเนียบผู้เสียสละ (KIA — ตัดยอดถาวร)</h3>
                    <div id="roster-kia-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-2"></div>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== AFTER-ACTION REVIEW (AAR) MODAL ==================== -->
    <div id="aar-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-md flex items-center justify-center p-4">
        <div class="glass rounded-2xl max-w-lg w-full max-h-[92vh] overflow-y-auto border-slate-700">
            <div class="px-5 py-4 bg-slate-900/95 border-b border-slate-800 flex items-center justify-between">
                <div>
                    <div id="aar-status" class="text-[11px] font-mono-tech uppercase tracking-widest text-emerald-400 font-bold">MISSION ACCOMPLISHED</div>
                    <h3 id="aar-title" class="text-lg font-bold text-white">สรุปผลการปะทะ</h3>
                    <p id="aar-sub" class="text-xs text-slate-300"></p>
                </div>
                <div id="aar-stamp" class="rank-stamp w-16 h-16 rounded-2xl border-4 border-emerald-400 bg-emerald-500/15 flex flex-col items-center justify-center">
                    <span class="text-[9px] font-mono-tech text-emerald-300 leading-none">RANK</span>
                    <span id="aar-rank" class="text-3xl font-mono-tech font-extrabold text-emerald-300 leading-none">S</span>
                </div>
            </div>
            <div class="p-5 space-y-3.5">
                <div class="grid grid-cols-2 gap-2.5 text-xs">
                    <div class="p-2.5 rounded-xl bg-slate-900/80 border border-slate-800">
                        <div class="text-[10px] text-slate-400">ข้าศึกถูกทำลาย</div>
                        <div id="aar-enemy" class="text-base font-mono-tech font-bold text-emerald-400 mt-0.5">0/0</div>
                    </div>
                    <div class="p-2.5 rounded-xl bg-slate-900/80 border border-slate-800">
                        <div class="text-[10px] text-slate-400">ความสูญเสียฝ่ายเรา</div>
                        <div id="aar-friend" class="text-base font-mono-tech font-bold text-cyan-400 mt-0.5">0 นาย</div>
                    </div>
                    <div class="p-2.5 rounded-xl bg-slate-900/80 border border-slate-800">
                        <div class="text-[10px] text-slate-400">เหตุยิงกันเอง (Fratricide)</div>
                        <div id="aar-frat" class="text-base font-mono-tech font-bold text-emerald-400 mt-0.5">0 ครั้ง</div>
                    </div>
                    <div class="p-2.5 rounded-xl bg-slate-900/80 border border-slate-800">
                        <div class="text-[10px] text-slate-400">คะแนนสุทธิ (+โบนัสยุทธวิธี)</div>
                        <div id="aar-score" class="text-base font-mono-tech font-bold text-amber-400 mt-0.5">100 / 100</div>
                    </div>
                </div>

                <!-- Casualty / Permadeath Report -->
                <div id="aar-casualty-box" class="p-3 rounded-xl bg-red-950/30 border border-red-500/35">
                    <div class="flex items-center justify-between mb-1.5">
                        <div class="text-[11px] font-bold text-red-300"><i class="fa-solid fa-clipboard-user mr-1"></i>รายงานตัดยอดกำลังพล (Casualty Report)</div>
                        <span id="aar-remain-badge" class="font-mono-tech text-[10px] px-2 py-0.5 rounded bg-slate-900 text-emerald-300">คงเหลือ 11/11 นาย</span>
                    </div>
                    <div id="aar-casualties" class="space-y-1 text-xs"></div>
                </div>

                <div class="p-3 rounded-xl bg-slate-950/75 border border-slate-800">
                    <div class="text-[11px] font-bold text-cyan-400 mb-1"><i class="fa-solid fa-chalkboard-user mr-1"></i>บทวิเคราะห์ทางยุทธวิธี</div>
                    <ul id="aar-tips" class="text-xs text-slate-300 space-y-1 list-disc pl-4 leading-relaxed"></ul>
                </div>

                <!-- Normal Actions -->
                <div id="aar-actions-normal" class="flex items-center justify-end gap-2">
                    <button onclick="closeAAR(); retryMission();" class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs font-semibold">
                        <i class="fa-solid fa-rotate-left mr-1"></i>เล่นด่านนี้ซ้ำ
                    </button>
                    <button id="btn-next" onclick="nextMission()" class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-semibold shadow-lg">
                        ไปด่านถัดไป <i class="fa-solid fa-arrow-right ml-1"></i>
                    </button>
                </div>

                <!-- Squad Wiped Out (0/11) Actions -->
                <div id="aar-actions-wiped" class="hidden flex-col sm:flex-row items-stretch sm:items-center justify-end gap-2 pt-1">
                    <button onclick="recruitFreshSquad(false); closeAAR();" class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold shadow-lg flex items-center justify-center gap-1.5">
                        <i class="fa-solid fa-user-plus"></i><span>เบิกกำลังพลชุดใหม่ (11/11) ลุยด่านเดิม</span>
                    </button>
                    <button onclick="recruitFreshSquad(true); closeAAR();" class="px-4 py-2 rounded-xl bg-red-700 hover:bg-red-600 text-white text-xs font-bold flex items-center justify-center gap-1.5">
                        <i class="fa-solid fa-skull-crossbones"></i><span>เริ่มแคมเปญใหม่ด่าน 1 (Ironman)</span>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== WEB GAME TITLE SCREEN OVERLAY ==================== -->
    <div id="title-screen" class="fixed inset-0 z-50 bg-[#070b10]/95 backdrop-blur-md flex items-center justify-center p-4 transition-opacity duration-300">
        <div class="relative max-w-2xl w-full glass rounded-3xl p-6 sm:p-8 border-emerald-500/40 overflow-hidden">
            <div class="absolute -top-24 -right-24 w-64 h-64 rounded-full bg-emerald-500/10 blur-3xl pointer-events-none"></div>
            <div class="absolute -bottom-24 -left-24 w-64 h-64 rounded-full bg-cyan-500/10 blur-3xl pointer-events-none"></div>

            <div class="relative z-10 text-center space-y-5">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-500/15 border border-emerald-500/40 text-emerald-300 text-[11px] font-mono-tech font-bold">
                    <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                    WEB EDITION • 11-MAN INFANTRY SQUAD
                </div>

                <div>
                    <h1 class="text-2xl sm:text-4xl font-extrabold text-white tracking-tight">
                        กระดานจำลองการซุ่มโจมตี <span class="text-emerald-400">2D PRO</span>
                    </h1>
                    <p class="text-xs sm:text-sm text-slate-300 mt-2">
                        50 สมรภูมิยุทธวิธี • บัญชาการหมู่ปืนเล็ก 11 นาย • วาดลูกศรเคลื่อนที่ • ตัดยอดกำลังพลถาวร
                    </p>
                </div>

                <div class="grid grid-cols-3 gap-2.5 text-center">
                    <div class="p-3 rounded-2xl bg-slate-900/85 border border-slate-800">
                        <div class="text-[10px] text-slate-400">ความคืบหน้า</div>
                        <div id="title-cleared" class="text-base sm:text-lg font-mono-tech font-bold text-emerald-400 mt-0.5">0 / 50</div>
                    </div>
                    <div class="p-3 rounded-2xl bg-slate-900/85 border border-slate-800">
                        <div class="text-[10px] text-slate-400">หมู่ปืนเล็กพร้อมรบ</div>
                        <div id="title-roster" class="text-base sm:text-lg font-mono-tech font-bold text-cyan-300 mt-0.5">11 / 11</div>
                    </div>
                    <div class="p-3 rounded-2xl bg-slate-900/85 border border-slate-800">
                        <div class="text-[10px] text-slate-400">โหมดการเล่น</div>
                        <div class="text-xs sm:text-sm font-bold text-red-400 mt-1">ตัดยอดจริง (KIA)</div>
                    </div>
                </div>

                <div class="flex flex-col sm:flex-row items-stretch sm:items-center justify-center gap-2.5 pt-1">
                    <button onclick="startFromTitle(false)" class="px-6 py-3 rounded-2xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-sm flex items-center justify-center gap-2 shadow-lg shadow-emerald-900/50 transition active:scale-95">
                        <i class="fa-solid fa-play"></i>
                        <span>เข้าสู่สมรภูมิทันที</span>
                    </button>
                    <button onclick="startFromTitle(true)" class="px-5 py-3 rounded-2xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-100 font-semibold text-sm flex items-center justify-center gap-2 transition">
                        <i class="fa-solid fa-map-location-dot text-emerald-400"></i>
                        <span>เลือกด่าน (1–50)</span>
                    </button>
                    <button onclick="toggleFullscreen()" class="px-4 py-3 rounded-2xl bg-slate-900 hover:bg-slate-800 border border-cyan-500/40 text-cyan-300 font-semibold text-sm flex items-center justify-center gap-2 transition">
                        <i class="fa-solid fa-expand"></i>
                        <span>เต็มจอ</span>
                    </button>
                </div>

                <div class="grid grid-cols-2 sm:grid-cols-4 gap-1.5 pt-2 border-t border-slate-800/80 text-[10px] text-slate-400">
                    <div class="p-1.5 rounded-lg bg-slate-900/60"><span class="text-emerald-300 font-mono-tech font-bold">[Q]</span> จัดวาง / ปรับมุมยิง</div>
                    <div class="p-1.5 rounded-lg bg-slate-900/60"><span class="text-cyan-300 font-mono-tech font-bold">[W]</span> ลากลูกศรเคลื่อนที่</div>
                    <div class="p-1.5 rounded-lg bg-slate-900/60"><span class="text-amber-300 font-mono-tech font-bold">[1–5]</span> สั่งการรบ / Shift Fire</div>
                    <div class="p-1.5 rounded-lg bg-slate-900/60"><span class="text-white font-mono-tech font-bold">[Space]</span> เริ่ม / หยุดการรบ</div>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== 2D TACTICAL ENGINE (50 LEVELS + ARROW PATH + SMART AI) ==================== -->
    <script>
        const W = 1200, H = 720;
        const canvas = document.getElementById('simCanvas');
        const ctx = canvas.getContext('2d');
        const terrainCanvas = document.createElement('canvas');
        terrainCanvas.width = W; terrainCanvas.height = H;
        const tCtx = terrainCanvas.getContext('2d');

        let scale = 1, offX = 0, offY = 0;

        // ==================== 5 CAMPAIGNS & 50 PROGRESSIVE LEVELS GENERATOR ====================
        const CAMPAIGNS = [
            { id: 0, title: 'บทที่ 1: พื้นฐานการซุ่มโจมตี', short: 'บทที่ 1 (1–10)', icon: 'fa-tree', color: 'emerald' },
            { id: 1, title: 'บทที่ 2: ป่าทึบและลำน้ำ', short: 'บทที่ 2 (11–20)', icon: 'fa-water', color: 'cyan' },
            { id: 2, title: 'บทที่ 3: ยานเกราะและรบในเมือง', short: 'บทที่ 3 (21–30)', icon: 'fa-city', color: 'amber' },
            { id: 3, title: 'บทที่ 4: กลางคืนและแก้การซุ่ม', short: 'บทที่ 4 (31–40)', icon: 'fa-moon', color: 'indigo' },
            { id: 4, title: 'บทที่ 5: สมรภูมิระดับนายพล', short: 'บทที่ 5 (41–50)', icon: 'fa-crown', color: 'red' }
        ];

        const LEVEL_NAMES = [
            // Campaign 1 (1-10)
            'ตัวแอลคลาสสิก (L-Shape)', 'แนวตรงริมทางลูกรัง', 'กับดักตัววี (V-Shape)', 'กล่องสังหารเคลย์มอร์', 'โค้งหักศอกหุบเขา',
            'ลาดตระเวนสองชุด', 'แนวซุ่มซ้อนปีก', 'ทางแคบหินผา', 'สกัดชุดรุกเร็ว', 'บอสลาดตระเวนหนัก (Boss)',
            // Campaign 2 (11-20)
            'เลียบลำธารใส', 'ลุยข้ามท่าน้ำตื้น', 'สะพานไม้กลางป่า', 'หุบเขาลำน้ำเชี่ยว', 'ป่าทึบตัวเอส (S-Curve)',
            'หนองน้ำโอบปีก', 'เกาะกลางลำน้ำ', 'ซุ่มโจมตีสองฝั่งน้ำ', 'ทางด่านป่าดิบ', 'ยุทธการข้ามแม่น้ำใหญ่ (Boss)',
            // Campaign 3 (21-30)
            'ถนนหลวงสกัดรถบรรทุก', 'ขบวนเกราะ APC คู่', 'ตรอกเมืองร้าง CQB', 'สี่แยกตึกคอนกรีต', 'คุ้มกันรถ VIP เมืองเก่า',
            'ซุ่มสไนเปอร์ดาดฟ้า', 'ขบวนส่งกำลังบำรุง', 'ด่านตรวจเมืองแตก', 'ปะทะยานเกราะหนัก', 'ปิดตายเมืองหลวง (Boss)',
            // Campaign 4 (31-40)
            'ราตรีเงียบสงัด (NVG)', 'ข้ามลำน้ำกลางคืน', 'แก้การซุ่มระยะใกล้ <50ม.', 'ฝ่าวงล้อมกลางป่า', 'แก้การซุ่มระยะไกล >50ม.',
            'ถอนตัวสลับเป็นขั้น', 'ซุ่มโจมตีไร้แสงจันทร์', 'ตีโอบกลางคืน (FLIR)', 'แก้การซุ่มในเมืองมืด', 'ยุทธการรัตติกาลเดือด (Boss)',
            // Campaign 5 (41-50)
            'คลื่นกำลังเสริม 2 ระลอก', 'ข้าศึกโอบปีกสองด้าน', 'ม่านควันมรณะ', 'ช่องแคบเสี่ยงยิงกันเอง', 'ขบวนเกราะ+สไนเปอร์',
            'สมรภูมิสะพานเหล็ก', 'เมืองร้างกำลังเสริม', 'ตีโต้กลางดงกระสุน', 'ปราการเหล็กสองชั้น', 'ยุทธการปิดฉากสมรภูมิ (Final Boss)'
        ];

        function generate50Levels() {
            const list = [];
            for (let i = 0; i < 50; i++) {
                const lv = i + 1;
                const camp = Math.floor(i / 10);
                const sub = i % 10; // 0..9
                const diff = i / 49; // 0.0 -> 1.0
                const stars = Math.min(5, Math.max(1, Math.ceil((lv / 10))));
                const isBoss = (sub === 9);

                // Determine mission mode
                let type = 'AMBUSH';
                if (camp === 3 && (sub === 2 || sub === 3 || sub === 8)) type = 'COUNTER_NEAR';
                if (camp === 3 && (sub === 4 || sub === 5)) type = 'COUNTER_FAR';

                // Theme & Optical
                const themes = ['forest', 'creek', 'urban', 'night', 'canyon'];
                let theme = themes[camp];
                if (camp === 2 && (sub === 0 || sub === 1 || sub === 6)) theme = 'highway';
                if (camp === 4 && sub % 2 === 1) theme = 'urban';
                const autoNVG = (camp === 3 && sub !== 2 && sub !== 4);

                // Road geometry
                let road = [{x:20,y:355},{x:1180,y:355}];
                let roadType = (camp === 2 || theme === 'highway' || theme === 'urban') ? 'asphalt' : 'dirt';
                if (sub % 4 === 0 && type === 'AMBUSH') road = [{x:20,y:360},{x:720,y:360},{x:910,y:215},{x:1180,y:105}];
                else if (sub % 4 === 2 && type === 'AMBUSH') road = [{x:20,y:420},{x:380,y:420},{x:590,y:300},{x:860,y:300},{x:1180,y:210}];
                else if (sub % 4 === 3 && type === 'AMBUSH') road = [{x:20,y:360},{x:630,y:360},{x:1180,y:180}];

                // Rivers & Bridges
                const rivers = [], bridges = [];
                if (camp === 1 || (camp === 3 && sub === 1) || (camp === 4 && sub === 5)) {
                    if (sub % 2 === 0) rivers.push({x:0,y:135,w:1200,h:90,horiz:true});
                    else {
                        rivers.push({x:430,y:0,w:290,h:720,horiz:false});
                        if (sub === 2 || sub === 9 || camp === 4) bridges.push({x:415,y:318,w:320,h:74});
                    }
                }

                // Obstacles (Cover & LOS blockers)
                const obstacles = [];
                if (theme === 'urban' || camp === 2 || camp === 4) {
                    obstacles.push({x:230,y:185,w:95,h:75,kind:'bldg'}, {x:520,y:175,w:115,h:80,kind:'bldg'}, {x:835,y:185,w:95,h:75,kind:'bldg'});
                    if (sub >= 2) obstacles.push({x:280,y:445,w:80,h:65,kind:'bldg'}, {x:620,y:450,w:85,h:65,kind:'bldg'});
                } else {
                    const rockCount = 2 + (sub % 4);
                    const rockSpots = [
                        {x:250,y:230,w:62,h:46,kind:'rock'}, {x:540,y:215,w:68,h:48,kind:'rock'},
                        {x:810,y:235,w:64,h:46,kind:'rock'}, {x:310,y:455,w:56,h:40,kind:'rock'},
                        {x:720,y:460,w:60,h:42,kind:'rock'}
                    ];
                    for (let r = 0; r < rockCount; r++) obstacles.push(rockSpots[r]);
                }
                if (type === 'COUNTER_FAR') {
                    obstacles.push({x:410,y:435,w:72,h:22,kind:'sandbag'}, {x:660,y:435,w:72,h:22,kind:'sandbag'});
                }

                // Kill Zone
                const kz = { x: 310, y: 300, w: 450, h: 105 };
                const loa = { x1: 300, x2: 770, y: type === 'COUNTER_FAR' ? 455 : 220 };
                const orp = { x: 560, y: type === 'COUNTER_NEAR' ? 130 : 645 };

                // Friendly Squads
                const hasRPG = (camp === 2 || camp === 4 || isBoss);
                let squads = [];
                if (type === 'COUNTER_NEAR' || type === 'COUNTER_FAR') {
                    squads = [
                        {id:'a1',role:'assault',weapon:'rifle',name:'ชุดลาดตระเวน 1',count:3,x:365,y:360,angle:-90,spread:68,range:320},
                        {id:'a2',role:'assault',weapon:'rifle',name:'ชุดลาดตระเวน 2',count:3,x:495,y:368,angle:-90,spread:68,range:320},
                        {id:'sup',role:'support',weapon:'mg',name:'ปืนกลเบา (BOF)',count:3,x:625,y:362,angle:-90,spread:62,range:380,shiftAngle:-55},
                        {id:'a3',role:'security',weapon:'sniper',name:'ชุดระวังหลัง',count:3,x:760,y:368,angle:-90,spread:66,range:360}
                    ];
                } else {
                    squads = [
                        {id:'a1',role:'assault',weapon:'rifle',name:'ส่วนโจมตี 1',count:4,x:395,y:490,angle:-90,spread:68,range:330},
                        {id:'a2',role:'assault',weapon:hasRPG?'rpg':'rifle',name:hasRPG?'ชุดโจมตี/RPG':'ส่วนโจมตี 2',count:4,x:560,y:490,angle:-90,spread:68,range:340},
                        {id:'sup',role:'support',weapon:'mg',name:'ส่วนสนับสนุน (MG)',count:3,x:835,y:375,angle:175,spread:55,range:470,shiftAngle:-130},
                        {id:'sl',role:'security',weapon:lv>=15?'sniper':'rifle',name:'ระวังป้องกันซ้าย',count:2,x:185,y:455,angle:-125,spread:58,range:lv>=15?410:270},
                        {id:'sr',role:'security',weapon:'rifle',name:'ระวังป้องกันขวา',count:2,x:960,y:285,angle:-45,spread:58,range:280},
                        {id:'cl1',role:'claymore',weapon:'claymore',name:'เคลย์มอร์ 1',count:1,x:475,y:410,angle:-90,spread:78,range:135}
                    ];
                    if (lv >= 4) squads.push({id:'cl2',role:'claymore',weapon:'claymore',name:'เคลย์มอร์ 2',count:1,x:645,y:410,angle:-90,spread:78,range:135});
                }

                // Enemy Scaling (1 -> 50) balanced for 11-man Royal Thai Army Infantry Squad
                const baseCount = 9 + Math.floor(lv * 0.28) + (isBoss ? 4 : 0);
                const apcCount = (camp === 2 || camp === 4 || isBoss) ? (lv >= 35 ? 2 : 1) : 0;
                const waves = (camp === 4 || isBoss) ? 2 : 1;
                const enemyCfg = {
                    count: Math.min(24, baseCount),
                    apcCount,
                    waves,
                    hp: Math.round(80 + diff * 60),
                    speed: Math.round(58 + diff * 26),
                    acc: 0.45 + diff * 0.42,      // Enemy accuracy scaling
                    aiSmart: 0.35 + diff * 0.65,  // AI flank/cover aggressiveness
                    hasSmoke: lv >= 18
                };

                const descParts = [];
                if (type === 'COUNTER_NEAR') descParts.push('ถูกซุ่มระยะประชิด! วางลูกศรตีฝ่าแนวข้าศึกและปล่อยควันพราง');
                else if (type === 'COUNTER_FAR') descParts.push('ถูกซุ่มระยะไกล! ตั้งฐานยิงกดและวางลูกศรถอนตัวกลับ ORP');
                else descParts.push(`ซุ่มโจมตีข้าศึก ${enemyCfg.count} นาย` + (apcCount ? ` พร้อมยานเกราะ ${apcCount} คัน` : ''));
                if (waves > 1) descParts.push('มีกำลังเสริมระลอก 2 โอบเข้าตี!');
                if (enemyCfg.hasSmoke) descParts.push('ข้าศึกใช้ควันพรางและหาที่กำบังอัจฉริยะ');

                list.push({
                    id: i, lv, code: `L${String(lv).padStart(2,'0')}`,
                    name: LEVEL_NAMES[i], camp, stars, isBoss, type, theme, autoNVG,
                    road, roadType, rivers, bridges, obstacles, kz, loa, orp,
                    squads, enemyCfg, desc: descParts.join(' • ')
                });
            }
            return list;
        }
        const MISSIONS = generate50Levels();

        // ==================== PERSISTENT 11-MAN ROYAL THAI ARMY INFANTRY SQUAD (PERMADEATH) ====================
        const DEFAULT_ROSTER = [
            // ส่วนโจมตี (Assault Element - 5 นาย)
            { id: 'p1',  code: 'ผบ.หมู่',  unit: 'บก.หมู่', name: 'ส.อ. พยัคฆ์', title: 'ผบ.หมู่ (ปลย. + วิทยุสนาม)', role: 'assault',  weapon: 'radio', color: '#10b981', alive: true, kills: 0, missions: 0, kiaLevel: null, kiaName: '' },
            { id: 'p2',  code: 'หน.ชย.ก',  unit: 'ชย.ก',   name: 'ส.ท. กล้า',   title: 'หน.ชุดยิง ก (ปลย.)',          role: 'assault',  weapon: 'rifle', color: '#10b981', alive: true, kills: 0, missions: 0, kiaLevel: null, kiaName: '' },
            { id: 'p3',  code: 'ค.ล.ก',    unit: 'ชย.ก',   name: 'พลฯ เดช',     title: 'พลยิงลูกระเบิด ก (M203)',     role: 'assault',  weapon: 'm203',  color: '#10b981', alive: true, kills: 0, missions: 0, kiaLevel: null, kiaName: '' },
            { id: 'p4',  code: 'ปล.ก1',    unit: 'ชย.ก',   name: 'พลฯ หาญ',     title: 'พลปืนเล็ก ก1 (ปลย.)',         role: 'assault',  weapon: 'rifle', color: '#10b981', alive: true, kills: 0, missions: 0, kiaLevel: null, kiaName: '' },
            { id: 'p5',  code: 'ปล.ก2',    unit: 'ชย.ก',   name: 'พลฯ ศึก',     title: 'พลปืนเล็ก ก2 (ปลย.)',         role: 'assault',  weapon: 'rifle', color: '#10b981', alive: true, kills: 0, missions: 0, kiaLevel: null, kiaName: '' },
            // ส่วนสนับสนุน (Support Element - 4 นาย)
            { id: 'p6',  code: 'หน.ชย.ข',  unit: 'ชย.ข',   name: 'ส.ท. เหล็ก',  title: 'หน.ชุดยิง ข (คุมฐานยิง)',      role: 'support',  weapon: 'rifle', color: '#f59e0b', alive: true, kills: 0, missions: 0, kiaLevel: null, kiaName: '' },
            { id: 'p7',  code: 'ปลก.ก',    unit: 'ชย.ก',   name: 'พลฯ อัคคี',   title: 'พลปืนเล็กกล ก (M249 SAW)',    role: 'support',  weapon: 'mg',    color: '#f59e0b', alive: true, kills: 0, missions: 0, kiaLevel: null, kiaName: '' },
            { id: 'p8',  code: 'ปลก.ข',    unit: 'ชย.ข',   name: 'พลฯ วายุ',    title: 'พลปืนเล็กกล ข (M249 SAW)',    role: 'support',  weapon: 'mg',    color: '#f59e0b', alive: true, kills: 0, missions: 0, kiaLevel: null, kiaName: '' },
            { id: 'p9',  code: 'ค.ล.ข',    unit: 'ชย.ข',   name: 'พลฯ ก้อง',    title: 'พลยิงลูกระเบิด ข (M203)',     role: 'support',  weapon: 'm203',  color: '#f59e0b', alive: true, kills: 0, missions: 0, kiaLevel: null, kiaName: '' },
            // ส่วนระวังป้องกัน (Security Element - 2 นาย)
            { id: 'p10', code: 'รปภ.ซ้าย', unit: 'ชย.ข',   name: 'พลฯ คม',      title: 'ปล.ข1 / ระวังป้องกันปีกซ้าย', role: 'security', weapon: 'sniper', color: '#c084fc', alive: true, kills: 0, missions: 0, kiaLevel: null, kiaName: '' },
            { id: 'p11', code: 'รปภ.ขวา',  unit: 'ชย.ข',   name: 'พลฯ เอก',     title: 'ปล.ข2 / ระวังป้องกันปีกขวา',  role: 'security', weapon: 'sniper', color: '#c084fc', alive: true, kills: 0, missions: 0, kiaLevel: null, kiaName: '' }
        ];

        function loadRosterFromStorage() {
            try {
                const raw = localStorage.getItem('ambush50_roster_11_v1');
                if (raw) {
                    const parsed = JSON.parse(raw);
                    if (Array.isArray(parsed) && parsed.length === 11) return parsed;
                }
            } catch {}
            return JSON.parse(JSON.stringify(DEFAULT_ROSTER));
        }

        function saveRosterToStorage() {
            try { localStorage.setItem('ambush50_roster_11_v1', JSON.stringify(S.roster)); } catch {}
        }

        // ==================== GLOBAL STATE ====================
        const S = {
            mIdx: 0,
            modalCamp: 0,
            optical: 'DAY',     // DAY | DARK | NVG | FLIR
            tool: 'MOVE',       // MOVE | ARROW | CLAYMORE
            ctrlMode: 'AUTO',   // AUTO | MANUAL
            playing: false,
            speed: 1.0,
            simT: 0,
            audio: true,
            permadeath: true,
            roster: loadRosterFromStorage(),
            missionStartRoster: null,
            selId: null,
            selGroup: null,     // null | 'ALL' | 'assault' | 'support' | 'security'
            dragSquad: null,
            dragAim: null,
            waveSpawned: 1,
            cmd: { clm: false, fire: false, shift: false, go: false, smoke: false },
            metrics: { fratHits: 0, clmHits: 0, usedArrow: false },
            squads: [],
            soldiers: [],
            enemies: [],
            trees: [],
            bullets: [],
            flashes: [],
            casings: [],
            particles: [],
            smokes: [],
            shockwaves: [],
            callouts: [],
            shake: 0,
            waterOffset: 0,
            safety: { kzPct: 100, zeroFrat: true, flanksOk: true, shiftOk: true, dangerIds: new Set() }
        };

        // ==================== WEB AUDIO API ====================
        let aCtx = null;
        function playSFX(type) {
            if (!S.audio) return;
            try {
                if (!aCtx) aCtx = new (window.AudioContext || window.webkitAudioContext)();
                if (aCtx.state === 'suspended') aCtx.resume();
                const t = aCtx.currentTime;
                const osc = aCtx.createOscillator(), g = aCtx.createGain();
                if (type === 'rifle') {
                    osc.type = 'sawtooth'; osc.frequency.setValueAtTime(380 + Math.random()*130, t);
                    osc.frequency.exponentialRampToValueAtTime(55, t + 0.045);
                    g.gain.setValueAtTime(0.04, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.05);
                    osc.connect(g); g.connect(aCtx.destination); osc.start(t); osc.stop(t + 0.055);
                } else if (type === 'mg') {
                    osc.type = 'square'; osc.frequency.setValueAtTime(160 + Math.random()*35, t);
                    osc.frequency.exponentialRampToValueAtTime(40, t + 0.06);
                    g.gain.setValueAtTime(0.045, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.065);
                    osc.connect(g); g.connect(aCtx.destination); osc.start(t); osc.stop(t + 0.07);
                } else if (type === 'rpg') {
                    osc.type = 'sawtooth'; osc.frequency.setValueAtTime(220, t);
                    osc.frequency.exponentialRampToValueAtTime(65, t + 0.25);
                    g.gain.setValueAtTime(0.09, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.27);
                    osc.connect(g); g.connect(aCtx.destination); osc.start(t); osc.stop(t + 0.28);
                } else if (type === 'enemy') {
                    osc.type = 'sawtooth'; osc.frequency.setValueAtTime(240 + Math.random()*55, t);
                    osc.frequency.exponentialRampToValueAtTime(50, t + 0.05);
                    g.gain.setValueAtTime(0.032, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.055);
                    osc.connect(g); g.connect(aCtx.destination); osc.start(t); osc.stop(t + 0.06);
                } else if (type === 'boom') {
                    osc.type = 'triangle'; osc.frequency.setValueAtTime(125, t);
                    osc.frequency.exponentialRampToValueAtTime(20, t + 0.45);
                    g.gain.setValueAtTime(0.32, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.48);
                    osc.connect(g); g.connect(aCtx.destination); osc.start(t); osc.stop(t + 0.5);
                } else if (type === 'smoke') {
                    osc.type = 'sine'; osc.frequency.setValueAtTime(850, t); osc.frequency.linearRampToValueAtTime(280, t + 0.25);
                    g.gain.setValueAtTime(0.04, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.28);
                    osc.connect(g); g.connect(aCtx.destination); osc.start(t); osc.stop(t + 0.3);
                } else if (type === 'click') {
                    osc.type = 'sine'; osc.frequency.setValueAtTime(980, t);
                    g.gain.setValueAtTime(0.04, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.05);
                    osc.connect(g); g.connect(aCtx.destination); osc.start(t); osc.stop(t + 0.055);
                } else if (type === 'radio') {
                    osc.type = 'sine'; osc.frequency.setValueAtTime(1350, t); osc.frequency.setValueAtTime(1750, t + 0.05);
                    g.gain.setValueAtTime(0.045, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.12);
                    osc.connect(g); g.connect(aCtx.destination); osc.start(t); osc.stop(t + 0.13);
                } else if (type === 'alarm') {
                    osc.type = 'sawtooth'; osc.frequency.setValueAtTime(720, t); osc.frequency.setValueAtTime(460, t + 0.12);
                    g.gain.setValueAtTime(0.09, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.26);
                    osc.connect(g); g.connect(aCtx.destination); osc.start(t); osc.stop(t + 0.28);
                } else if (type === 'kia') {
                    osc.type = 'sawtooth'; osc.frequency.setValueAtTime(320, t); osc.frequency.exponentialRampToValueAtTime(95, t + 0.45);
                    g.gain.setValueAtTime(0.14, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.48);
                    osc.connect(g); g.connect(aCtx.destination); osc.start(t); osc.stop(t + 0.5);
                }
            } catch {}
        }

        // ==================== MATH & COLLISION HELPERS ====================
        const d2r = d => d * Math.PI / 180;
        const r2d = r => r * 180 / Math.PI;
        const normA = a => { let r = a % 360; if (r > 180) r -= 360; if (r < -180) r += 360; return r; };
        const diffA = (a, b) => Math.abs(normA(a - b));
        function inSector(px, py, ux, uy, ang, spr, rng) {
            const d = Math.hypot(px - ux, py - uy);
            if (d < 8 || d > rng) return false;
            return diffA(r2d(Math.atan2(py - uy, px - ux)), ang) <= spr / 2;
        }
        function ptInRect(px, py, r) { return px >= r.x && px <= r.x + r.w && py >= r.y && py <= r.y + r.h; }
        function hitObstacle(x, y) {
            const m = MISSIONS[S.mIdx];
            for (const o of m.obstacles) { if (ptInRect(x, y, o)) return o; }
            return null;
        }
        function hasLOS(x1, y1, x2, y2) {
            const steps = 10;
            for (let i = 1; i < steps; i++) {
                const t = i / steps;
                if (hitObstacle(x1 + (x2 - x1) * t, y1 + (y2 - y1) * t)) return false;
            }
            return true;
        }
        function isNearCover(x, y) {
            const m = MISSIONS[S.mIdx];
            for (const o of m.obstacles) {
                if (x >= o.x - 24 && x <= o.x + o.w + 24 && y >= o.y - 24 && y <= o.y + o.h + 24) return true;
            }
            return false;
        }

        // ==================== OFFSCREEN 2D TERRAIN PRE-RENDERER ====================
        function bakeTerrain() {
            const m = MISSIONS[S.mIdx];
            let seed = (m.id + 1) * 7919;
            const rnd = () => { seed = (seed * 16807) % 2147483647; return (seed - 1) / 2147483646; };

            const bgMap = {
                forest: '#294426', creek: '#2c4a28', canyon: '#494031', highway: '#264025',
                night: '#132218', urban: '#363b42'
            };
            tCtx.fillStyle = bgMap[m.theme] || '#294426';
            tCtx.fillRect(0, 0, W, H);

            // Organic ground patches
            for (let i = 0; i < 240; i++) {
                const px = rnd() * W, py = rnd() * H, r = 18 + rnd() * 55;
                tCtx.fillStyle = rnd() > 0.5 ? 'rgba(255,255,255,0.03)' : 'rgba(0,0,0,0.06)';
                tCtx.beginPath(); tCtx.ellipse(px, py, r, r * (0.5 + rnd()*0.5), rnd()*3, 0, Math.PI*2); tCtx.fill();
            }

            // Road
            tCtx.save();
            tCtx.lineCap = 'round'; tCtx.lineJoin = 'round';
            tCtx.strokeStyle = m.roadType === 'asphalt' ? '#23282e' : '#4a3d2b';
            tCtx.lineWidth = 54;
            tCtx.beginPath(); m.road.forEach((p,i) => i===0 ? tCtx.moveTo(p.x,p.y) : tCtx.lineTo(p.x,p.y)); tCtx.stroke();
            tCtx.strokeStyle = m.roadType === 'asphalt' ? '#3a414b' : '#69563c';
            tCtx.lineWidth = 42;
            tCtx.stroke();
            if (m.roadType === 'asphalt') {
                tCtx.setLineDash([18, 16]); tCtx.strokeStyle = '#e5c158'; tCtx.lineWidth = 2.5; tCtx.stroke();
            } else {
                tCtx.strokeStyle = 'rgba(45, 32, 18, 0.35)'; tCtx.lineWidth = 18; tCtx.stroke();
            }
            tCtx.restore();

            // Obstacles
            m.obstacles.forEach(o => {
                tCtx.save();
                tCtx.fillStyle = 'rgba(0,0,0,0.38)';
                tCtx.fillRect(o.x + 6, o.y + 7, o.w, o.h);
                if (o.kind === 'bldg') {
                    tCtx.fillStyle = '#4e5864'; tCtx.fillRect(o.x, o.y, o.w, o.h);
                    tCtx.fillStyle = '#606c7a'; tCtx.fillRect(o.x+6, o.y+6, o.w-12, o.h-12);
                    tCtx.strokeStyle = '#94a3b8'; tCtx.lineWidth = 2; tCtx.strokeRect(o.x, o.y, o.w, o.h);
                } else if (o.kind === 'rock') {
                    tCtx.fillStyle = '#6b6459';
                    tCtx.beginPath(); tCtx.roundRect(o.x, o.y, o.w, o.h, 14); tCtx.fill();
                    tCtx.fillStyle = '#857d70';
                    tCtx.beginPath(); tCtx.roundRect(o.x+5, o.y+4, o.w-14, o.h-14, 10); tCtx.fill();
                } else if (o.kind === 'sandbag') {
                    tCtx.fillStyle = '#9c8662';
                    for (let sx = o.x; sx < o.x + o.w - 8; sx += 14) {
                        tCtx.beginPath(); tCtx.roundRect(sx, o.y, 13, 10, 4); tCtx.fill();
                        tCtx.beginPath(); tCtx.roundRect(sx+4, o.y+9, 13, 10, 4); tCtx.fill();
                    }
                }
                tCtx.restore();
            });

            // Swaying 2D Trees
            S.trees = [];
            const treeCount = m.theme === 'urban' ? 20 : 58;
            for (let i = 0; i < treeCount; i++) {
                const tx = 30 + rnd() * (W - 60), ty = 30 + rnd() * (H - 60);
                if (tx > m.kz.x - 25 && tx < m.kz.x + m.kz.w + 25 && ty > m.kz.y - 25 && ty < m.kz.y + m.kz.h + 25) continue;
                if (m.rivers.some(r => ptInRect(tx, ty, {x:r.x-15,y:r.y-15,w:r.w+30,h:r.h+30}))) continue;
                if (m.obstacles.some(o => ptInRect(tx, ty, {x:o.x-20,y:o.y-20,w:o.w+40,h:o.h+40}))) continue;
                if (Math.abs(ty - 355) < 44) continue;
                S.trees.push({ x: tx, y: ty, r: 15 + rnd() * 13, phase: rnd() * 6.28, shade: rnd() });
            }
        }

        // ==================== MISSION & ENTITY INITIALIZATION ====================
        function loadMission(idx) {
            S.mIdx = idx;
            const m = MISSIONS[idx];
            S.modalCamp = m.camp;
            if (m.autoNVG) setOptical('NVG'); else if (S.optical === 'NVG') setOptical('DAY');

            document.getElementById('hdr-code').textContent = m.code;
            document.getElementById('hdr-name').textContent = m.name.split(' (')[0];
            document.getElementById('side-camp').textContent = CAMPAIGNS[m.camp].short;
            document.getElementById('side-title').textContent = `ด่าน ${m.lv}: ${m.name}`;
            document.getElementById('side-desc').textContent = m.desc;
            document.getElementById('side-stars').textContent = '★'.repeat(m.stars) + '☆'.repeat(5 - m.stars);

            // Build controllable squads ONLY for living soldiers in persistent 11-man roster + Claymores
            const isC = m.type.startsWith('COUNTER');
            const posMap = isC ? {
                // Counter-Ambush formation (11 soldiers along road)
                p1:  { x: 470, y: 365, angle: -90, spread: 68, range: 340 },
                p2:  { x: 350, y: 360, angle: -90, spread: 68, range: 335 },
                p3:  { x: 410, y: 372, angle: -90, spread: 68, range: 355 },
                p4:  { x: 295, y: 365, angle: -90, spread: 68, range: 330 },
                p5:  { x: 530, y: 360, angle: -90, spread: 68, range: 330 },
                p6:  { x: 650, y: 368, angle: -90, spread: 64, range: 350, shiftAngle: -55 },
                p7:  { x: 590, y: 362, angle: -90, spread: 62, range: 410, shiftAngle: -55 },
                p8:  { x: 710, y: 362, angle: -90, spread: 62, range: 410, shiftAngle: -50 },
                p9:  { x: 770, y: 370, angle: -90, spread: 66, range: 360, shiftAngle: -50 },
                p10: { x: 225, y: 368, angle: -100, spread: 62, range: 400 },
                p11: { x: 835, y: 368, angle: -80,  spread: 62, range: 400 }
            } : {
                // L-Shaped / Linear Ambush Formation (Assault 5 south, Support 4 east flank, Security 2 flanks)
                p1:  { x: 495, y: 520, angle: -90, spread: 70, range: 345 }, // ผบ.หมู่ (Center Assault)
                p2:  { x: 425, y: 490, angle: -90, spread: 68, range: 335 }, // หน.ชย.ก
                p3:  { x: 565, y: 490, angle: -90, spread: 68, range: 360 }, // ค.ล.ก (M203)
                p4:  { x: 355, y: 495, angle: -90, spread: 68, range: 335 }, // ปล.ก1
                p5:  { x: 635, y: 495, angle: -90, spread: 68, range: 335 }, // ปล.ก2
                p6:  { x: 855, y: 425, angle: 165, spread: 58, range: 380, shiftAngle: -130 }, // หน.ชย.ข
                p7:  { x: 835, y: 355, angle: 175, spread: 56, range: 480, shiftAngle: -130 }, // ปลก.ก (M249)
                p8:  { x: 840, y: 392, angle: 172, spread: 56, range: 480, shiftAngle: -128 }, // ปลก.ข (M249)
                p9:  { x: 825, y: 462, angle: 155, spread: 60, range: 400, shiftAngle: -125 }, // ค.ล.ข (M203)
                p10: { x: 180, y: 455, angle: -125, spread: 58, range: 420 }, // รปภ.ซ้าย
                p11: { x: 965, y: 280, angle: -45,  spread: 58, range: 420 }  // รปภ.ขวา
            };

            S.squads = [];
            S.roster.forEach(r => {
                if (!r.alive) return; // PERMANENTLY CUT (KIA) — Do not spawn!
                const p = posMap[r.id];
                S.squads.push({
                    id: r.id, rosterId: r.id, code: r.code, role: r.role, weapon: r.weapon, name: `${r.code} ${r.name}`,
                    count: 1, x: p.x, y: p.y, origX: p.x, origY: p.y,
                    angle: p.angle, curAngle: p.angle, spread: p.spread, range: p.range,
                    shiftAngle: p.shiftAngle, detonated: false,
                    waypoints: [], moveTrigger: r.role === 'assault' ? 'AFTER_FIRE' : 'ON_GO', wpIdx: 0, moving: false
                });
            });
            // Add mission Claymores
            m.squads.filter(q => q.role === 'claymore').forEach(cl => {
                S.squads.push({ ...cl, origX: cl.x, origY: cl.y, curAngle: cl.angle, detonated: false, waypoints: [], moveTrigger: 'ON_GO', wpIdx: 0, moving: false });
            });

            S.selId = S.squads[0]?.id || null;
            S.selGroup = null;
            updateGroupBtns();
            resetSim();
            closeMissionModal();

            const aliveCnt = S.roster.filter(r => r.alive).length;
            if (aliveCnt === 0) {
                setRadio('WIPED OUT', 'กำลังพลหมดหมู่ (0/11)! กรุณาเบิกกำลังพลชุดใหม่ในหน้าต่าง "กำลังพล" เพื่อรบต่อ', true);
                openRosterModal();
            } else {
                setRadio('READY', `ด่าน ${m.lv}: ${m.name} (หมู่ปืนเล็กพร้อมรบ ${aliveCnt}/11 นาย) — เลือกกลุ่มหรือกด [W] ลากลูกศร แล้วกด "เริ่มการรบ"!`);
            }
        }

        function buildSoldiersFromSquads() {
            S.soldiers = [];
            S.squads.forEach(sq => {
                if (sq.role === 'claymore') return;
                const r = S.roster.find(x => x.id === sq.rosterId);
                const bonusHp = r ? Math.min(30, r.missions * 4) : 0;
                S.soldiers.push({
                    id: sq.id, squadId: sq.id, rosterId: sq.rosterId, code: sq.code, name: sq.name, role: sq.role,
                    weapon: sq.weapon, ox: 0, oy: 0, x: sq.x, y: sq.y,
                    angle: sq.curAngle, hp: 115 + bonusHp, maxHp: 115 + bonusHp, suppression: 0, alive: true,
                    missionKills: 0, diedThisMission: false,
                    cd: Math.random() * 0.25, recoil: 0, walkPhase: Math.random() * 6, hitFlash: 0
                });
            });
        }

        function buildEnemies(isWave2 = false) {
            const m = MISSIONS[S.mIdx];
            const cfg = m.enemyCfg;
            if (!isWave2) S.enemies = [];
            const isC = m.type.startsWith('COUNTER');

            if (isWave2) {
                const waveCnt = Math.max(4, Math.floor(cfg.count * 0.5));
                for (let i = 0; i < waveCnt; i++) {
                    const isVeh = m.isBoss && i === 0;
                    const ey = 175 + (i % 4) * 95 + (Math.random() - 0.5) * 20;
                    const ex = W - 35 - Math.floor(i / 4) * 42;
                    S.enemies.push({
                        id: `ew2_${i}`, isVeh, x: ex, y: ey, dist: 0, laneOff: 0,
                        angle: 180, turretAngle: 180,
                        hp: isVeh ? Math.round(cfg.hp * 2.8) : cfg.hp,
                        maxHp: isVeh ? Math.round(cfg.hp * 2.8) : cfg.hp,
                        suppression: 0, alive: true, state: 'FLANK', targetPos: null,
                        aiTimer: 0.2 + Math.random() * 0.4, cd: 0.5 + Math.random() * 0.4,
                        recoil: 0, walkPhase: Math.random() * 6, hitFlash: 0, smokeUsed: false, fromRight: true
                    });
                }
                return;
            }

            if (isC) {
                // Counter-Ambush: enemies start entrenched north of the Kill Zone
                for (let i = 0; i < cfg.count; i++) {
                    const isVeh = i < cfg.apcCount;
                    const ex = m.kz.x + 25 + (i / Math.max(1, cfg.count - 1)) * (m.kz.w + 40);
                    const ey = 145 + (i % 3) * 26 + (Math.random() - 0.5) * 14;
                    S.enemies.push({
                        id: `e_${i}`, isVeh, x: Math.min(W - 45, ex), y: ey, dist: 0, laneOff: 0,
                        angle: 90, turretAngle: 90,
                        hp: isVeh ? Math.round(cfg.hp * 2.6) : cfg.hp,
                        maxHp: isVeh ? Math.round(cfg.hp * 2.6) : cfg.hp,
                        suppression: 0, alive: true, state: 'SUPPRESS', targetPos: null,
                        aiTimer: 0.5 + Math.random() * 0.6, cd: 0.35 + Math.random() * 0.5,
                        recoil: 0, walkPhase: Math.random() * 6, hitFlash: 0, smokeUsed: false, fromRight: false
                    });
                }
            } else {
                // Ambush: enemy column marches along the road into the Kill Zone
                for (let i = 0; i < cfg.count; i++) {
                    const isVeh = (cfg.apcCount >= 1 && i === 0) || (cfg.apcCount >= 2 && i === cfg.count - 1);
                    const dist = 135 - i * (isVeh ? 56 : 36);
                    const laneOff = isVeh ? 0 : ((i % 2 === 0 ? -1 : 1) * (9 + (i % 3) * 3));
                    const pt = roadPoint(m.road, dist);
                    S.enemies.push({
                        id: `e_${i}`, isVeh, x: pt.x, y: pt.y + laneOff, dist, laneOff,
                        angle: pt.ang, turretAngle: pt.ang,
                        hp: isVeh ? Math.round(cfg.hp * 2.8) : cfg.hp,
                        maxHp: isVeh ? Math.round(cfg.hp * 2.8) : cfg.hp,
                        suppression: 0, alive: true, state: 'PATROL', targetPos: null,
                        aiTimer: 0.3 + Math.random() * 0.5, cd: 0.45 + Math.random() * 0.45,
                        recoil: 0, walkPhase: Math.random() * 6, hitFlash: 0, smokeUsed: false, fromRight: false
                    });
                }
            }
        }

        function resetSim() {
            const m = MISSIONS[S.mIdx];
            const isC = m.type.startsWith('COUNTER');
            S.playing = false;
            S.simT = 0;
            S.waveSpawned = 1;
            S.cmd = { clm: false, fire: false, shift: false, go: false, smoke: false };
            S.metrics = { fratHits: 0, clmHits: 0, usedArrow: false };
            S.missionStartRoster = JSON.parse(JSON.stringify(S.roster));
            S.bullets = []; S.flashes = []; S.casings = []; S.particles = [];
            S.smokes = []; S.shockwaves = []; S.callouts = []; S.shake = 0;

            S.squads.forEach(sq => {
                sq.x = sq.origX; sq.y = sq.origY; sq.curAngle = sq.angle;
                sq.detonated = false; sq.wpIdx = 0; sq.moving = false;
            });

            // Render mission metadata tags
            const tags = [];
            tags.push(isC ? (m.type === 'COUNTER_NEAR' ? 'แก้ซุ่มระยะใกล้' : 'แก้ซุ่มระยะไกล') : 'ซุ่มโจมตี');
            tags.push(`ข้าศึก ${m.enemyCfg.count} นาย`);
            if (m.enemyCfg.apcCount > 0) tags.push(`ยานเกราะ ${m.enemyCfg.apcCount} คัน`);
            if (m.enemyCfg.waves > 1) tags.push(`กำลังเสริม ${m.enemyCfg.waves} ระลอก`);
            if (m.autoNVG) tags.push('กลางคืน (NVG)');
            const tagsEl = document.getElementById('side-tags');
            if (tagsEl) {
                tagsEl.innerHTML = tags.map(t => `<span class="text-[10px] px-2 py-0.5 rounded bg-slate-800 border border-slate-700 text-slate-300">${t}</span>`).join('');
            }

            const waveEl = document.getElementById('hud-wave');
            if (waveEl) {
                waveEl.classList.toggle('hidden', m.enemyCfg.waves <= 1);
                waveEl.textContent = `W1/${m.enemyCfg.waves}`;
            }
            document.getElementById('lbl-cmd-1').textContent = isC ? 'ขว้างระเบิด' : 'เคลย์มอร์';
            document.getElementById('sim-clock').textContent = 'T+00.0s';
            document.getElementById('hud-ai-state').textContent = isC ? 'AI: 🔥 ซุ่มยิง!' : 'AI: ลาดตระเวน';

            bakeTerrain();
            buildSoldiersFromSquads();
            buildEnemies(false);
            updateCmdBtns();
            updatePlayBtn();
            updateInspector();
            evaluateSafety();
            updateHUD();
            render();
        }

        function applyAutoPlanHint() {
            const m = MISSIONS[S.mIdx];
            S.squads.forEach((sq, idx) => {
                if (sq.role === 'claymore') return;
                sq.waypoints = []; sq.wpIdx = 0; sq.moving = false;
                if (m.type === 'COUNTER_NEAR') {
                    // Charge straight through the ambush line
                    sq.moveTrigger = 'AFTER_FIRE';
                    sq.waypoints.push({ x: sq.x, y: 245 }, { x: sq.x + (idx % 2 === 0 ? -15 : 15), y: 155 });
                } else if (m.type === 'COUNTER_FAR') {
                    // Support lays base of fire, others bound back to ORP
                    if (sq.role === 'support') {
                        sq.moveTrigger = 'ON_GO';
                        sq.waypoints.push({ x: sq.x, y: 460 }, { x: m.orp.x + 40, y: m.orp.y });
                    } else {
                        sq.moveTrigger = 'AFTER_FIRE';
                        sq.waypoints.push({ x: sq.x, y: 490 }, { x: m.orp.x + (idx - 4) * 18, y: m.orp.y });
                    }
                } else {
                    // Classic L-Shape / Linear Ambush maneuver plan
                    if (sq.role === 'assault') {
                        sq.moveTrigger = 'AFTER_FIRE';
                        sq.waypoints.push({ x: sq.x, y: m.kz.y + 40 }, { x: sq.x, y: m.loa.y });
                    } else if (sq.role === 'support') {
                        sq.moveTrigger = 'ON_GO';
                        sq.waypoints.push({ x: Math.min(W - 60, sq.x + 35), y: Math.max(120, sq.y - 65) });
                    } else if (sq.role === 'security') {
                        sq.moveTrigger = 'ON_GO';
                        sq.waypoints.push({ x: sq.x, y: Math.max(140, sq.y - 55) });
                    }
                }
            });
            S.metrics.usedArrow = true;
            playSFX('radio');
            updateInspector(); evaluateSafety(); render();
            setRadio('AUTO-PLAN', 'สร้างแผนลูกศรเคลื่อนที่แนะนำแล้ว! คุณสามารถปรับแต่งเพิ่มหรือกด "เริ่มการรบ" ได้เลย');
        }

        // ==================== COMMAND ACTIONS [1]-[5] ====================
        function triggerCmd(n) {
            if (!S.playing) togglePlay();
            const m = MISSIONS[S.mIdx];
            const isC = m.type.startsWith('COUNTER');

            if (n === 1 && !S.cmd.clm) {
                S.cmd.clm = true;
                playSFX('boom');
                S.shake = 10;
                if (isC) {
                    S.enemies.filter(e => e.alive).slice(0, 2).forEach(e => {
                        spawnBoom(e.x, e.y, 70, '#f97316');
                        e.hp -= 55;
                        e.suppression = 100;
                        if (e.hp <= 0) e.alive = false;
                    });
                    addCallout(m.kz.x + m.kz.w / 2, 230, 'FRAG OUT!', '#f97316');
                    setRadio('FRAG OUT!', 'ขว้างระเบิดมือสังหารใส่แนวซุ่มข้าศึก!');
                } else {
                    let hits = 0;
                    S.squads.filter(q => q.role === 'claymore').forEach(c => {
                        if (c.detonated) return;
                        c.detonated = true;
                        spawnClaymoreVFX(c.x, c.y, c.angle, c.range);
                        S.enemies.forEach(e => {
                            if (e.alive && inSector(e.x, e.y, c.x, c.y, c.angle, c.spread + 25, c.range + 35)) {
                                e.hp -= e.isVeh ? 110 : 105;
                                e.suppression = 100;
                                hits++;
                                if (e.hp <= 0) {
                                    e.alive = false;
                                    if (e.isVeh) spawnBoom(e.x, e.y, 85, '#ef4444');
                                }
                            }
                        });
                    });
                    S.metrics.clmHits += hits;
                    if (!S.cmd.fire) S.cmd.fire = true;
                    addCallout(m.kz.x + m.kz.w / 2, m.kz.y + 30, `CLAYMORE! (${hits} โดน)`, '#f97316');
                    setRadio('AMBUSH INITIATED!', `จุดระเบิดเคลย์มอร์สำเร็จ (โดนข้าศึก ${hits} เป้าหมาย) — ทุกหน่วยเปิดฉากยิง!`);
                }
            } else if (n === 2 && !S.cmd.fire) {
                S.cmd.fire = true;
                playSFX('radio');
                addCallout(m.kz.x + m.kz.w / 2, m.kz.y - 18, 'เปิดฉากยิง!', '#ef4444');
                setRadio('OPEN FIRE!', 'เปิดฉากยิง! ทุกหน่วยระดมยิงเข้าสู่พื้นที่สังหารและยิงกดดันข้าศึก!');
            } else if (n === 3 && !S.cmd.shift) {
                S.cmd.shift = true;
                playSFX('radio');
                S.squads.filter(q => q.role === 'support').forEach(sup => {
                    addCallout(sup.x, sup.y - 22, 'SHIFT FIRE!', '#f59e0b');
                });
                setRadio('SHIFT FIRE', 'ส่วนสนับสนุนย้ายแนวการยิง (Shift Fire) เพื่อป้องกันกระสุนข้ามแนวฝ่ายเดียวกัน!');
            } else if (n === 4) {
                S.cmd.go = true;
                playSFX('radio');
                if (document.getElementById('chk-autoshift')?.checked && !S.cmd.shift) {
                    S.cmd.shift = true;
                }
                S.squads.forEach(sq => {
                    if (sq.role !== 'claymore' && sq.waypoints.length > 0 && sq.wpIdx < sq.waypoints.length) {
                        sq.moving = true;
                    }
                });
                addCallout(m.kz.x + m.kz.w / 2, m.loa.y + 16, 'เคลื่อนที่ GO!', '#38bdf8');
                setRadio('EXECUTE MOVE', 'สั่งเคลื่อนที่ตามแนวลูกศร (GO!) เข้ากวาดล้าง/ยึดที่หมาย!');
            } else if (n === 5 && !S.cmd.smoke) {
                S.cmd.smoke = true;
                playSFX('smoke');
                const sy = isC ? 285 : m.kz.y + m.kz.h * 0.45;
                [m.kz.x + m.kz.w * 0.25, m.kz.x + m.kz.w * 0.5, m.kz.x + m.kz.w * 0.75].forEach(sx => {
                    S.smokes.push({ x: sx, y: sy, r: 16, maxR: 82, a: 0.78 });
                });
                addCallout(m.kz.x + m.kz.w / 2, sy - 20, 'SMOKE OUT!', '#cbd5e1');
                setRadio('SMOKE SCREEN', 'ปล่อยม่านควันพรางสายตาข้าศึก ลดความแม่นยำการยิงตอบโต้!');
            }
            updateCmdBtns();
        }

        function updateCmdBtns() {
            const setDis = (id, dis) => {
                const el = document.getElementById(id);
                if (el) el.disabled = !!dis;
            };
            setDis('cmd-1', S.cmd.clm);
            setDis('cmd-2', S.cmd.fire);
            setDis('cmd-3', S.cmd.shift);
            setDis('cmd-5', S.cmd.smoke);
        }

        // ==================== SMART ENEMY TACTICAL AI ====================
        function evaluateEnemyAI(e, m) {
            const aliveF = S.soldiers.filter(s => s.alive);
            if (aliveF.length === 0) {
                e.state = 'SUPPRESS';
                e.targetPos = null;
                return;
            }

            let nearF = aliveF[0], minFD = Infinity, visibleThreats = 0;
            aliveF.forEach(f => {
                const d = Math.hypot(f.x - e.x, f.y - e.y);
                if (d < minFD) { minFD = d; nearF = f; }
                if (d < 380 && hasLOS(e.x, e.y, f.x, f.y)) visibleThreats++;
            });

            let nearAllies = 0, nearAPC = false;
            S.enemies.forEach(other => {
                if (!other.alive || other.id === e.id) return;
                const d = Math.hypot(other.x - e.x, other.y - e.y);
                if (d < 160) nearAllies++;
                if (other.isVeh && d < 220) nearAPC = true;
            });

            // Calculate local tactical advantage score
            const hpRatio = e.hp / e.maxHp;
            const adv = (nearAllies * 0.9 + (nearAPC ? 2.2 : 0)) - (visibleThreats * 0.85) - (e.suppression / 45) - (hpRatio < 0.45 ? 1.6 : 0);

            // DISADVANTAGE -> Seek Hard Cover, Pop Smoke, or Fighting Retreat
            if (adv < -0.4 || e.suppression > 55 || hpRatio < 0.4) {
                // Pop enemy smoke in higher levels if outnumbered
                if (m.enemyCfg.hasSmoke && !e.smokeUsed && hpRatio < 0.65 && Math.random() < 0.35) {
                    e.smokeUsed = true;
                    S.smokes.push({ x: e.x, y: e.y, r: 14, maxR: 68, a: 0.72 });
                    addCallout(e.x, e.y - 18, '💨 ควันข้าศึก!', '#cbd5e1');
                    playSFX('smoke');
                }

                // Find best obstacle cover on the opposite side from nearF
                let bestCover = null, bestDist = 260;
                m.obstacles.forEach(o => {
                    const cx = o.x + o.w / 2, cy = o.y + o.h / 2;
                    const d = Math.hypot(cx - e.x, cy - e.y);
                    if (d < bestDist) {
                        const angAway = Math.atan2(cy - nearF.y, cx - nearF.x);
                        const tx = Math.max(40, Math.min(W - 40, cx + Math.cos(angAway) * (o.w / 2 + 18)));
                        const ty = Math.max(40, Math.min(H - 40, cy + Math.sin(angAway) * (o.h / 2 + 18)));
                        if (!hitObstacle(tx, ty)) { bestDist = d; bestCover = { x: tx, y: ty }; }
                    }
                });

                if (bestCover && hpRatio >= 0.25) {
                    e.state = 'COVER';
                    e.targetPos = bestCover;
                } else {
                    // Fighting Retreat away from threat
                    e.state = 'RETREAT';
                    const angAway = Math.atan2(e.y - nearF.y, e.x - nearF.x) + (Math.random() - 0.5) * 0.5;
                    e.targetPos = {
                        x: Math.max(50, Math.min(W - 50, e.x + Math.cos(angAway) * 140)),
                        y: Math.max(50, Math.min(H - 50, e.y + Math.sin(angAway) * 140))
                    };
                }
            }
            // ADVANTAGE -> Flank or Bounding Overwatch (Suppress + Assault)
            else if (adv >= 0.25 || m.enemyCfg.aiSmart > 0.65) {
                if (Math.random() < 0.55) {
                    e.state = 'FLANK';
                    const angToF = Math.atan2(nearF.y - e.y, nearF.x - e.x);
                    const side = (parseInt(e.id.replace(/\D/g, ''), 10) % 2 === 0) ? 1 : -1;
                    const flankAng = angToF + side * 1.15;
                    e.targetPos = {
                        x: Math.max(50, Math.min(W - 50, nearF.x - Math.cos(flankAng) * 115)),
                        y: Math.max(50, Math.min(H - 50, nearF.y - Math.sin(flankAng) * 115))
                    };
                } else {
                    e.state = 'SUPPRESS';
                    e.targetPos = null; // Hold ground and lay suppressive fire
                }
            } else {
                e.state = 'SUPPRESS';
                e.targetPos = null;
            }
        }

        // ==================== MAIN SIMULATION LOOP ====================
        function roadPoint(road, dist) {
            if (dist <= 0) return { x: road[0].x + dist, y: road[0].y, ang: 0 };
            let acc = 0;
            for (let i = 0; i < road.length - 1; i++) {
                const dx = road[i + 1].x - road[i].x, dy = road[i + 1].y - road[i].y;
                const len = Math.hypot(dx, dy);
                if (acc + len >= dist) {
                    const t = (dist - acc) / len;
                    return { x: road[i].x + dx * t, y: road[i].y + dy * t, ang: r2d(Math.atan2(dy, dx)) };
                }
                acc += len;
            }
            const last = road[road.length - 1];
            return { x: last.x, y: last.y, ang: 0 };
        }

        function updateSim(dt) {
            if (!S.playing) return;
            const step = dt * S.speed;
            S.simT += step;
            S.waterOffset = (S.waterOffset + step * 35) % 40;
            document.getElementById('sim-clock').textContent = `T+${S.simT.toFixed(1).padStart(4, '0')}s`;

            const m = MISSIONS[S.mIdx];
            const isC = m.type.startsWith('COUNTER');
            const autoShift = document.getElementById('chk-autoshift').checked;

            // Wave 2 Reinforcements for high-level / Boss missions
            if (m.enemyCfg.waves > 1 && S.waveSpawned === 1 && S.simT > 9.0) {
                S.waveSpawned = 2;
                buildEnemies(true);
                document.getElementById('hud-wave').textContent = `W2/${m.enemyCfg.waves}`;
                playSFX('alarm');
                setRadio('REINFORCEMENTS!', 'เตือนภัย! กำลังเสริมข้าศึกระลอก 2 โอบเข้ามาจากทางขวา! ลากลูกศรปรับแนวรับทันที!', true);
            }

            // AUTO MODE triggers
            const enemiesInKZ = S.enemies.filter(e => e.alive && e.x >= m.kz.x + 20 && e.x <= m.kz.x + m.kz.w - 10).length;
            if (S.ctrlMode === 'AUTO') {
                if (isC) {
                    if (S.simT > 0.5 && !S.cmd.fire) triggerCmd(2);
                    if (S.simT > 2.2 && !S.cmd.smoke) triggerCmd(5);
                    if (S.simT > 3.8 && !S.cmd.go) triggerCmd(4);
                } else {
                    if ((enemiesInKZ >= 2 || S.simT > 4.6) && !S.cmd.clm) triggerCmd(1);
                    if (S.simT > 4.2 && !S.cmd.fire && enemiesInKZ >= 1) triggerCmd(2);
                    if (S.cmd.fire && S.simT > 8.2 && !S.cmd.shift && autoShift) triggerCmd(3);
                    if (S.cmd.fire && S.simT > 9.5 && !S.cmd.go) triggerCmd(4);
                }
            }

            // Friendly Squad Arrow-Path Movement
            S.squads.forEach(sq => {
                if (sq.role === 'claymore') return;
                // Check execution trigger
                if (sq.waypoints.length > 0 && !sq.moving) {
                    if (sq.moveTrigger === 'IMMEDIATE' && S.simT > 0.1) sq.moving = true;
                    else if (sq.moveTrigger === 'AFTER_FIRE' && S.cmd.fire && S.simT > 5.5) sq.moving = true;
                    else if (sq.moveTrigger === 'ON_GO' && S.cmd.go) sq.moving = true;
                }
                if (sq.moving && sq.wpIdx < sq.waypoints.length) {
                    const wp = sq.waypoints[sq.wpIdx];
                    const dx = wp.x - sq.x, dy = wp.y - sq.y;
                    const dist = Math.hypot(dx, dy);
                    if (dist < 8) {
                        sq.wpIdx++;
                        if (sq.wpIdx >= sq.waypoints.length) sq.moving = false;
                    } else {
                        const spd = sq.role === 'support' ? 58 : 78;
                        const nx = sq.x + (dx / dist) * spd * step;
                        const ny = sq.y + (dy / dist) * spd * step;
                        if (!hitObstacle(nx, ny)) { sq.x = nx; sq.y = ny; }
                        else sq.wpIdx++;
                    }
                } else if (!sq.moving && sq.waypoints.length === 0 && S.cmd.go) {
                    // Fallback classic assault if no arrow was drawn
                    if (m.type === 'COUNTER_NEAR') sq.y += (180 - sq.y) * Math.min(1, step * 1.2);
                    else if (m.type === 'COUNTER_FAR' && sq.role !== 'support') sq.y += (m.orp.y - sq.y) * Math.min(1, step * 1.1);
                    else if (sq.role === 'assault') sq.y += (m.loa.y - sq.y) * Math.min(1, step * 1.2);
                }
            });

            // Support Shift Fire rotation (applies to all Support element units)
            S.squads.filter(q => q.role === 'support').forEach(sup => {
                if (S.cmd.shift && sup.shiftAngle !== undefined) {
                    sup.curAngle += normA(sup.shiftAngle - sup.curAngle) * Math.min(1, step * 4);
                }
            });

            // Check if ผบ.หมู่ (Squad Leader with Radio) is alive for command aura buff
            const slSol = S.soldiers.find(s => s.alive && s.weapon === 'radio');

            // Friendly Soldiers Sync & Firing (with Auto-Shift Fratricide Protection)
            S.soldiers.forEach(sol => {
                if (!sol.alive) return;
                const sq = S.squads.find(q => q.id === sol.squadId);
                if (!sq) return;
                const tx = sq.x + sol.ox, ty = sq.y + sol.oy;
                const moveDist = Math.hypot(tx - sol.x, ty - sol.y);
                if (moveDist > 1.5) {
                    sol.x += (tx - sol.x) * Math.min(1, step * 5.5);
                    sol.y += (ty - sol.y) * Math.min(1, step * 5.5);
                    sol.walkPhase += step * 11;
                }
                sol.recoil = Math.max(0, sol.recoil - step * 14);
                sol.hitFlash = Math.max(0, sol.hitFlash - step);
                const slBuff = (slSol && Math.hypot(slSol.x - sol.x, slSol.y - sol.y) <= 220) ? 1.45 : 1.0;
                sol.suppression = Math.max(0, sol.suppression - step * 18 * slBuff);

                sol.cd -= step;
                if (S.cmd.fire && sol.cd <= 0) {
                    let best = null, bestD = 9999;
                    S.enemies.forEach(e => {
                        if (!e.alive) return;
                        const d = Math.hypot(e.x - sol.x, e.y - sol.y);
                        const arc = sq.moving ? 120 : Math.max(55, sq.spread / 2 + 18);
                        if (d <= sq.range + 70 && diffA(r2d(Math.atan2(e.y - sol.y, e.x - sol.x)), sq.curAngle) <= arc && hasLOS(sol.x, sol.y, e.x, e.y)) {
                            if (d < bestD) { bestD = d; best = e; }
                        }
                    });
                    if (!best) return;

                    const aimAng = r2d(Math.atan2(best.y - sol.y, best.x - sol.x));
                    // Auto Shift/Lift Fire check: don't shoot through friendly units if Auto Shift is ON!
                    if (autoShift) {
                        const blockedByAlly = S.soldiers.some(ally => {
                            if (!ally.alive || ally.squadId === sol.squadId) return false;
                            const dA = Math.hypot(ally.x - sol.x, ally.y - sol.y);
                            return dA < bestD && diffA(r2d(Math.atan2(ally.y - sol.y, ally.x - sol.x)), aimAng) < 12;
                        });
                        if (blockedByAlly) return;
                    }

                    sol.angle = aimAng;
                    sol.recoil = 3.5;
                    const isM203 = sol.weapon === 'm203';
                    const isMG = sol.weapon === 'mg';
                    const isSniper = sol.weapon === 'sniper';
                    sol.cd = isM203 ? 1.9 + Math.random() * 0.35 : isMG ? 0.11 + Math.random() * 0.05 : isSniper ? 0.75 : 0.28 + Math.random() * 0.14;
                    const spread = ((sol.suppression > 50 ? 12 : 4) * (isSniper ? 0.25 : 1)) / slBuff;
                    fireBullet(sol.x, sol.y, aimAng + (Math.random() - 0.5) * spread, 'FRIEND',
                        isM203 ? 72 : isSniper ? 38 : isMG ? 15 : 14,
                        isM203 ? '#f97316' : isMG ? '#fb923c' : '#fde047', sol.squadId, isM203);
                    playSFX(isM203 ? 'rpg' : isMG ? 'mg' : 'rifle');
                }
            });

            // ENEMIES: Dynamic Smart AI Movement & Return Fire
            const stateCounts = { COVER: 0, FLANK: 0, RETREAT: 0, SUPPRESS: 0 };
            S.enemies.forEach(e => {
                if (!e.alive) return;
                e.recoil = Math.max(0, e.recoil - step * 14);
                e.hitFlash = Math.max(0, e.hitFlash - step);
                e.suppression = Math.max(0, e.suppression - step * 16);

                if (!S.cmd.fire && !isC && !e.fromRight) {
                    // Normal patrol along road
                    e.dist += m.enemyCfg.speed * step;
                    const pt = roadPoint(m.road, e.dist);
                    e.x = pt.x; e.y = pt.y + e.laneOff;
                    e.angle = pt.ang; e.turretAngle = pt.ang;
                    e.walkPhase += m.enemyCfg.speed * step * 0.14;
                    return;
                }

                // Combat AI Evaluation
                e.aiTimer -= step;
                if (e.aiTimer <= 0) {
                    e.aiTimer = 0.65 + Math.random() * 0.5;
                    evaluateEnemyAI(e, m);
                }
                if (stateCounts[e.state] !== undefined) stateCounts[e.state]++;

                // Execute AI Movement (Cover / Flank / Retreat)
                if (e.targetPos) {
                    const dx = e.targetPos.x - e.x, dy = e.targetPos.y - e.y;
                    const d = Math.hypot(dx, dy);
                    if (d > 8) {
                        const spd = (e.isVeh ? 42 : e.state === 'RETREAT' ? 76 : 64) * (e.suppression > 70 ? 0.6 : 1);
                        const nx = e.x + (dx / d) * spd * step;
                        const ny = e.y + (dy / d) * spd * step;
                        if (!hitObstacle(nx, ny)) {
                            e.x = nx; e.y = ny;
                            e.walkPhase += spd * step * 0.15;
                            if (e.isVeh) e.angle = r2d(Math.atan2(dy, dx));
                        } else {
                            e.targetPos = null;
                        }
                    } else {
                        e.targetPos = null;
                    }
                }

                // Enemy Return Fire
                e.cd -= step;
                if (e.cd <= 0) {
                    const aliveF = S.soldiers.filter(s => s.alive);
                    if (aliveF.length === 0) return;
                    let tg = null, minD = 9999;
                    aliveF.forEach(f => {
                        const d = Math.hypot(f.x - e.x, f.y - e.y);
                        if (d < minD && d < 460 && hasLOS(e.x, e.y, f.x, f.y)) { minD = d; tg = f; }
                    });
                    if (!tg) return;
                    const inSmoke = S.smokes.some(sm => Math.hypot(sm.x - e.x, sm.y - e.y) < sm.r + 30);
                    const spread = (inSmoke ? 28 : 14) * (1.25 - m.enemyCfg.acc) + (e.suppression * 0.15);
                    const aim = r2d(Math.atan2(tg.y - e.y, tg.x - e.x)) + (Math.random() - 0.5) * spread;
                    if (e.isVeh) e.turretAngle = aim; else e.angle = aim;
                    e.recoil = 3;
                    e.cd = e.isVeh ? 0.25 + Math.random()*0.12 : 0.48 + Math.random()*0.38;
                    fireBullet(e.x, e.y, aim, 'ENEMY', e.isVeh ? 16 : 9 + m.lv*0.08, '#ef4444', e.id, false);
                    playSFX('enemy');
                }
            });

            // Update Dominant Enemy AI State Badge
            if (S.cmd.fire || isC) {
                const top = Object.entries(stateCounts).sort((a,b) => b[1]-a[1])[0];
                const lblMap = { COVER: 'AI: 🛡️ หาที่กำบัง', FLANK: 'AI: ⚡ กำลังโอบตี!', RETREAT: 'AI: 💨 ถอนตัว', SUPPRESS: 'AI: 🔥 ยิงกดดัน' };
                if (top && top[1] > 0) {
                    document.getElementById('hud-ai-state').textContent = lblMap[top[0]];
                    const mEl = document.getElementById('hud-ai-state-m');
                    if (mEl) mEl.textContent = lblMap[top[0]];
                }
            }

            // Update Bullets & Collisions
            for (let i = S.bullets.length - 1; i >= 0; i--) {
                const b = S.bullets[i];
                b.px = b.x; b.py = b.y; b.x += b.vx * step; b.y += b.vy * step; b.life -= step;
                if (b.isRPG) S.particles.push({x:b.x,y:b.y,vx:0,vy:0,r:3,color:'#cbd5e1',life:0.25,maxL:0.25});

                if (hitObstacle(b.x, b.y)) {
                    spawnSparks(b.x, b.y, '#fde047', 5);
                    if (b.isRPG) { spawnBoom(b.x, b.y, 55, '#f97316'); playSFX('boom'); }
                    S.bullets.splice(i, 1); continue;
                }

                let hit = false;
                if (b.team === 'FRIEND') {
                    for (const e of S.enemies) {
                        if (!e.alive) continue;
                        const rad = e.isVeh ? 22 : 12;
                        if (Math.hypot(e.x - b.x, e.y - b.y) <= rad) {
                            const coverBonus = (!e.isVeh && isNearCover(e.x, e.y)) ? 0.55 : 1.0;
                            e.hp -= b.dmg * coverBonus; e.hitFlash = 0.14; e.suppression = Math.min(100, e.suppression + 26); hit = true;
                            spawnSparks(b.x, b.y, e.isVeh ? '#fb923c' : '#ef4444', 4);
                            if (b.isRPG) {
                                // M203 40mm Explosive Splash Damage (AoE)
                                spawnBoom(b.x, b.y, 68, '#f97316'); playSFX('boom'); S.shake = 7;
                                S.enemies.forEach(ae => {
                                    if (ae.alive && ae.id !== e.id && Math.hypot(ae.x - b.x, ae.y - b.y) <= 68) {
                                        ae.hp -= 42; ae.suppression = 100; ae.hitFlash = 0.16;
                                        if (ae.hp <= 0) {
                                            ae.alive = false;
                                            const killer = S.soldiers.find(s => s.id === b.ownerId);
                                            if (killer) killer.missionKills++;
                                        }
                                    }
                                });
                            }
                            if (e.hp <= 0) {
                                e.alive = false;
                                const killer = S.soldiers.find(s => s.id === b.ownerId);
                                if (killer) killer.missionKills++;
                                if (e.isVeh) { spawnBoom(e.x, e.y, 90, '#ef4444'); playSFX('boom'); S.shake = 11; }
                            }
                            break;
                        }
                    }
                    // Fratricide check
                    if (!hit && !autoShift) {
                        for (const f of S.soldiers) {
                            if (!f.alive || f.squadId === b.ownerId) continue;
                            if (Math.hypot(f.x - b.x, f.y - b.y) <= 11) {
                                f.hp -= 22; f.hitFlash = 0.25; hit = true; S.metrics.fratHits++;
                                playSFX('alarm'); addCallout(f.x, f.y - 18, '⚠ ยิงกันเอง!', '#ef4444');
                                if (f.hp <= 0) handleFriendlyKIA(f);
                                break;
                            }
                        }
                    }
                } else {
                    for (const f of S.soldiers) {
                        if (!f.alive) continue;
                        if (Math.hypot(f.x - b.x, f.y - b.y) <= 11) {
                            const coverBonus = isNearCover(f.x, f.y) ? 0.55 : 1.0;
                            f.hp -= b.dmg * coverBonus; f.hitFlash = 0.2; f.suppression = Math.min(100, f.suppression + 18); hit = true;
                            spawnSparks(b.x, b.y, '#ef4444', 3);
                            if (f.hp <= 0) handleFriendlyKIA(f);
                            break;
                        }
                    }
                }
                if (hit || b.life <= 0 || b.x < 0 || b.x > W || b.y < 0 || b.y > H) S.bullets.splice(i, 1);
            }

            // Update VFX
            if (S.shake > 0) S.shake = Math.max(0, S.shake - step * 30);
            S.flashes.forEach(f => f.life -= step); S.flashes = S.flashes.filter(f => f.life > 0);
            S.casings.forEach(c => { c.x += c.vx*step; c.y += c.vy*step; c.vx *= 0.9; c.vy *= 0.9; c.life -= step; });
            S.casings = S.casings.filter(c => c.life > 0);
            S.particles.forEach(p => { p.x += p.vx*step; p.y += p.vy*step; p.vx *= 0.92; p.vy *= 0.92; p.life -= step; });
            S.particles = S.particles.filter(p => p.life > 0);
            S.shockwaves.forEach(sw => { sw.r += 260*step; sw.a = Math.max(0, 1 - sw.r/sw.maxR); });
            S.shockwaves = S.shockwaves.filter(sw => sw.a > 0.02);
            S.smokes.forEach(sm => { if (sm.r < sm.maxR) sm.r += 38*step; });
            S.callouts.forEach(c => { c.y -= 20*step; c.life -= step; });
            S.callouts = S.callouts.filter(c => c.life > 0);

            updateHUD();

            const aliveE = S.enemies.filter(e => e.alive).length;
            const aliveF = S.soldiers.filter(s => s.alive).length;
            const allWavesDone = S.waveSpawned >= m.enemyCfg.waves;
            if (aliveF === 0 || (aliveE === 0 && allWavesDone && S.simT > 4) || S.simT >= 26) {
                S.playing = false; updatePlayBtn(); showAAR();
            }
        }

        function handleFriendlyKIA(f) {
            if (!f.alive) return;
            f.hp = 0; f.alive = false; f.diedThisMission = true;
            S.shake = 7;
            playSFX('kia');
            addCallout(f.x, f.y - 20, `☠ KIA ตัดยอด! ${f.name}`, '#ef4444');
            setRadio('KIA ALERT!', `${f.name} เสียชีวิตในสมรภูมิ! ${S.permadeath ? '(จะถูกตัดยอดถาวรในด่านถัดไป)' : ''}`, true);
            updateRosterUI();
        }

        function fireBullet(x, y, angDeg, team, dmg, color, ownerId, isRPG) {
            const rad = d2r(angDeg), spd = isRPG ? 440 : 690;
            const mx = x + Math.cos(rad) * 14, my = y + Math.sin(rad) * 14;
            S.bullets.push({ x: mx, y: my, px: mx, py: my, vx: Math.cos(rad)*spd, vy: Math.sin(rad)*spd, team, dmg, color, ownerId, isRPG, life: 1.0 });
            S.flashes.push({ x: mx, y: my, ang: rad, life: 0.06, color });
            if (!isRPG) {
                const ej = rad + Math.PI/2 + (Math.random()-0.5)*0.5;
                S.casings.push({ x, y, vx: Math.cos(ej)*45, vy: Math.sin(ej)*45, life: 0.65 });
            }
        }
        function spawnSparks(x, y, color, n) {
            for (let i = 0; i < n; i++) {
                const a = Math.random()*6.28, sp = 40 + Math.random()*110;
                S.particles.push({ x, y, vx: Math.cos(a)*sp, vy: Math.sin(a)*sp, r: 2+Math.random()*2, color, life: 0.3, maxL: 0.3 });
            }
        }
        function spawnBoom(x, y, maxR, color) {
            S.shockwaves.push({ x, y, r: 8, maxR, color, a: 1 });
            for (let i = 0; i < 32; i++) {
                const a = Math.random()*6.28, sp = 40 + Math.random()*180;
                S.particles.push({ x, y, vx: Math.cos(a)*sp, vy: Math.sin(a)*sp, r: 3+Math.random()*4, color: Math.random()>0.4?color:'#fef08a', life: 0.65, maxL: 0.65 });
            }
        }
        function spawnClaymoreVFX(x, y, ang, rng) {
            S.shockwaves.push({ x, y, r: 8, maxR: rng, color: '#f97316', a: 1 });
            for (let i = 0; i < 38; i++) {
                const a = d2r(ang + (Math.random()-0.5)*75), sp = 100 + Math.random()*250;
                S.particles.push({ x, y, vx: Math.cos(a)*sp, vy: Math.sin(a)*sp, r: 2.5+Math.random()*3.5, color: Math.random()>0.35?'#fb923c':'#fef08a', life: 0.55, maxL: 0.55 });
            }
        }
        function addCallout(x, y, text, color) { S.callouts.push({ x, y, text, color, life: 1.8 }); }

        // ==================== 2D CANVAS RENDERER ====================
        function render() {
            const rect = canvas.getBoundingClientRect();
            ctx.fillStyle = '#070b10'; ctx.fillRect(0, 0, rect.width, rect.height);

            ctx.save();
            const sx = S.shake ? (Math.random()-0.5)*S.shake : 0;
            const sy = S.shake ? (Math.random()-0.5)*S.shake : 0;
            ctx.translate(offX + sx, offY + sy);
            ctx.scale(scale, scale);

            // 1. Pre-rendered 2D Terrain
            ctx.drawImage(terrainCanvas, 0, 0);
            const m = MISSIONS[S.mIdx];

            // 2. Animated Rivers & Bridges
            m.rivers.forEach(r => {
                ctx.fillStyle = '#1b5e8a'; ctx.fillRect(r.x, r.y, r.w, r.h);
                ctx.strokeStyle = 'rgba(186, 230, 253, 0.28)'; ctx.lineWidth = 2;
                if (r.horiz) {
                    for (let y = r.y + 16; y < r.y + r.h - 10; y += 22)
                        for (let x = -40 + S.waterOffset; x < W; x += 65) { ctx.beginPath(); ctx.moveTo(x, y); ctx.lineTo(x + 28, y); ctx.stroke(); }
                } else {
                    for (let x = r.x + 18; x < r.x + r.w - 10; x += 26)
                        for (let y = -40 + S.waterOffset; y < H; y += 60) { ctx.beginPath(); ctx.moveTo(x, y); ctx.lineTo(x, y + 26); ctx.stroke(); }
                }
            });
            m.bridges.forEach(b => {
                ctx.fillStyle = '#475569'; ctx.fillRect(b.x, b.y, b.w, b.h);
                ctx.strokeStyle = '#cbd5e1'; ctx.lineWidth = 3; ctx.strokeRect(b.x, b.y, b.w, b.h);
            });

            // 3. Kill Zone, LOA & ORP
            ctx.save();
            ctx.fillStyle = 'rgba(239, 68, 68, 0.11)'; ctx.strokeStyle = 'rgba(239, 68, 68, 0.8)';
            ctx.lineWidth = 2; ctx.setLineDash([8, 6]);
            ctx.fillRect(m.kz.x, m.kz.y, m.kz.w, m.kz.h); ctx.strokeRect(m.kz.x, m.kz.y, m.kz.w, m.kz.h);
            ctx.setLineDash([]); ctx.fillStyle = '#fca5a5'; ctx.font = 'bold 12px Prompt'; ctx.textAlign = 'center';
            ctx.fillText('พื้นที่สังหาร (KILL ZONE)', m.kz.x + m.kz.w/2, m.kz.y - 8);

            ctx.strokeStyle = 'rgba(34, 211, 238, 0.6)'; ctx.setLineDash([10, 6]);
            ctx.beginPath(); ctx.moveTo(m.loa.x1, m.loa.y); ctx.lineTo(m.loa.x2, m.loa.y); ctx.stroke();
            ctx.fillStyle = '#67e8f9'; ctx.font = '600 11px Prompt'; ctx.textAlign = 'left';
            ctx.fillText('แนวจำกัดการรุก (LOA)', m.loa.x1, m.loa.y - 6);

            ctx.setLineDash([]); ctx.fillStyle = 'rgba(16, 185, 129, 0.15)'; ctx.strokeStyle = '#10b981';
            ctx.beginPath(); ctx.arc(m.orp.x, m.orp.y, 24, 0, 6.28); ctx.fill(); ctx.stroke();
            ctx.fillStyle = '#6ee7b7'; ctx.textAlign = 'center'; ctx.fillText('ORP', m.orp.x, m.orp.y + 4);
            ctx.restore();

            // 4. Firing Sectors & Friendly Arrow-Path Routes
            drawSectors();
            drawArrowPaths();

            // 5. Optional Enemy AI Tactical Intent Lines
            if (document.getElementById('lyr-enemy-ai').checked) {
                S.enemies.forEach(e => {
                    if (!e.alive || !e.targetPos) return;
                    ctx.save();
                    ctx.strokeStyle = e.state === 'FLANK' ? 'rgba(251, 146, 60, 0.55)' : e.state === 'COVER' ? 'rgba(148, 163, 184, 0.45)' : 'rgba(239, 68, 68, 0.45)';
                    ctx.lineWidth = 1.6; ctx.setLineDash([4, 4]);
                    ctx.beginPath(); ctx.moveTo(e.x, e.y); ctx.lineTo(e.targetPos.x, e.targetPos.y); ctx.stroke();
                    ctx.restore();
                });
            }

            // 6. Claymores & Support M249 Sandbags
            S.squads.forEach(sq => {
                if (sq.role === 'claymore' && !sq.detonated) {
                    ctx.save(); ctx.translate(sq.x, sq.y); ctx.rotate(d2r(sq.angle + 90));
                    ctx.fillStyle = '#15803d'; ctx.strokeStyle = '#052e16'; ctx.lineWidth = 2;
                    ctx.beginPath(); ctx.roundRect(-10, -4, 20, 8, 3); ctx.fill(); ctx.stroke();
                    ctx.fillStyle = '#f97316'; ctx.fillRect(-6, -2, 12, 2);
                    ctx.restore();
                } else if (sq.weapon === 'mg' && !sq.moving) {
                    ctx.save(); ctx.translate(sq.x, sq.y); ctx.rotate(d2r(sq.curAngle));
                    ctx.strokeStyle = '#a89068'; ctx.lineWidth = 6; ctx.lineCap = 'round';
                    ctx.beginPath(); ctx.arc(0, 0, 20, -0.8, 0.8); ctx.stroke();
                    ctx.restore();
                }
            });

            // 7. Casings, Fallen, Living 2D Soldiers & Vehicles
            ctx.fillStyle = '#fbbf24'; S.casings.forEach(c => ctx.fillRect(c.x, c.y, 2.5, 1.5));
            S.enemies.filter(e => !e.alive).forEach(e => e.isVeh ? drawVehicle2D(e) : drawSoldier2D(e, false));
            S.soldiers.filter(s => !s.alive).forEach(s => drawSoldier2D(s, true));
            S.enemies.filter(e => e.alive).forEach(e => e.isVeh ? drawVehicle2D(e) : drawSoldier2D(e, false));
            S.soldiers.filter(s => s.alive).forEach(s => drawSoldier2D(s, true));

            // Selection Ring & Squad Labels
            S.squads.forEach(sq => {
                const isSelected = sq.id === S.selId || (S.selGroup && (S.selGroup === 'ALL' ? sq.role !== 'claymore' : sq.role === S.selGroup));
                if (isSelected) {
                    ctx.save();
                    ctx.strokeStyle = '#38bdf8'; ctx.lineWidth = 2; ctx.setLineDash([5, 4]);
                    ctx.beginPath(); ctx.arc(sq.x, sq.y, 24, 0, 6.28); ctx.stroke();
                    ctx.restore();
                }
                if (document.getElementById('lyr-nato').checked) {
                    const tag = sq.code || sq.name;
                    ctx.save();
                    ctx.font = '600 9.5px Prompt'; ctx.textAlign = 'center';
                    const tw = Math.max(44, ctx.measureText(tag).width + 10);
                    ctx.fillStyle = 'rgba(0,0,0,0.72)'; ctx.fillRect(sq.x - tw/2, sq.y + 15, tw, 13);
                    ctx.fillStyle = isSelected ? '#38bdf8' : '#e2e8f0';
                    ctx.fillText(tag, sq.x, sq.y + 24.5);
                    ctx.restore();
                }
            });

            // 8. Swaying 2D Trees
            S.trees.forEach(tr => {
                const sway = Math.sin(S.simT * 1.6 + tr.phase) * 1.5;
                ctx.fillStyle = 'rgba(0,0,0,0.28)'; ctx.beginPath(); ctx.arc(tr.x + 5, tr.y + 6, tr.r, 0, 6.28); ctx.fill();
                ctx.fillStyle = tr.shade > 0.5 ? '#1e4620' : '#265327'; ctx.beginPath(); ctx.arc(tr.x + sway, tr.y, tr.r, 0, 6.28); ctx.fill();
                ctx.fillStyle = '#336b32'; ctx.beginPath(); ctx.arc(tr.x + sway - 3, tr.y - 3, tr.r * 0.65, 0, 6.28); ctx.fill();
            });

            // 9. Bullets, Flashes, Shockwaves, Particles, Smokes, Callouts
            S.flashes.forEach(f => {
                ctx.save(); ctx.translate(f.x, f.y); ctx.rotate(f.ang);
                ctx.fillStyle = '#fef08a'; ctx.beginPath(); ctx.moveTo(0,-3); ctx.lineTo(13,0); ctx.lineTo(0,3); ctx.lineTo(4,0); ctx.fill();
                ctx.restore();
            });
            S.bullets.forEach(b => {
                ctx.save(); ctx.strokeStyle = S.optical === 'FLIR' ? '#ffffff' : b.color;
                ctx.lineWidth = b.isRPG ? 4 : b.team === 'FRIEND' ? 2.5 : 2.1;
                ctx.beginPath(); ctx.moveTo(b.px, b.py); ctx.lineTo(b.x, b.y); ctx.stroke(); ctx.restore();
            });
            S.shockwaves.forEach(sw => {
                ctx.save(); ctx.strokeStyle = sw.color; ctx.globalAlpha = sw.a; ctx.lineWidth = 3.5;
                ctx.beginPath(); ctx.arc(sw.x, sw.y, sw.r, 0, 6.28); ctx.stroke(); ctx.restore();
            });
            S.particles.forEach(p => {
                ctx.save(); ctx.fillStyle = p.color; ctx.globalAlpha = p.life / p.maxL;
                ctx.beginPath(); ctx.arc(p.x, p.y, p.r, 0, 6.28); ctx.fill(); ctx.restore();
            });
            S.smokes.forEach(sm => {
                const g = ctx.createRadialGradient(sm.x, sm.y, 4, sm.x, sm.y, sm.r);
                g.addColorStop(0, `rgba(226,232,240,${sm.a})`); g.addColorStop(1, 'rgba(148,163,184,0)');
                ctx.fillStyle = g; ctx.beginPath(); ctx.arc(sm.x, sm.y, sm.r, 0, 6.28); ctx.fill();
            });
            S.callouts.forEach(c => {
                ctx.save(); ctx.globalAlpha = Math.min(1, c.life);
                ctx.font = 'bold 12px Prompt'; ctx.textAlign = 'center';
                ctx.fillStyle = '#000'; ctx.fillText(c.text, c.x+1, c.y+1);
                ctx.fillStyle = c.color; ctx.fillText(c.text, c.x, c.y); ctx.restore();
            });

            // 10. Optical Filters (DARK / NVG / FLIR)
            if (S.optical === 'DARK') {
                ctx.fillStyle = 'rgba(5, 12, 24, 0.35)'; ctx.fillRect(0, 0, W, H);
            } else if (S.optical === 'NVG') {
                ctx.fillStyle = 'rgba(16, 185, 129, 0.22)'; ctx.fillRect(0, 0, W, H);
                const vg = ctx.createRadialGradient(W/2, H/2, 260, W/2, H/2, 660);
                vg.addColorStop(0, 'rgba(0,0,0,0)'); vg.addColorStop(1, 'rgba(0,18,8,0.72)');
                ctx.fillStyle = vg; ctx.fillRect(0, 0, W, H);
            } else if (S.optical === 'FLIR') {
                ctx.fillStyle = 'rgba(12, 18, 32, 0.48)'; ctx.fillRect(0, 0, W, H);
            }
            ctx.restore();
        }

        // Draw Tactical Movement Arrow Paths with Chevrons, Numbered Waypoints & Arrowhead
        function drawArrowPaths() {
            S.squads.forEach(sq => {
                if (sq.role === 'claymore' || sq.waypoints.length === 0) return;
                const isSel = sq.id === S.selId;
                const col = isSel ? '#38bdf8' : '#10b981';
                ctx.save();
                ctx.strokeStyle = col;
                ctx.lineWidth = isSel ? 3.5 : 2.5;
                ctx.setLineDash([10, 6]);
                ctx.beginPath();
                ctx.moveTo(sq.x, sq.y);
                sq.waypoints.forEach(wp => ctx.lineTo(wp.x, wp.y));
                ctx.stroke();
                ctx.setLineDash([]);

                // Draw Waypoint circles & final Arrowhead
                let px = sq.x, py = sq.y;
                sq.waypoints.forEach((wp, idx) => {
                    const ang = Math.atan2(wp.y - py, wp.x - px);
                    const isLast = idx === sq.waypoints.length - 1;
                    if (isLast) {
                        // Sharp Arrowhead
                        ctx.save(); ctx.translate(wp.x, wp.y); ctx.rotate(ang);
                        ctx.fillStyle = col;
                        ctx.beginPath(); ctx.moveTo(4, 0); ctx.lineTo(-12, -7); ctx.lineTo(-8, 0); ctx.lineTo(-12, 7); ctx.closePath(); ctx.fill();
                        ctx.restore();
                    }
                    // Numbered waypoint badge
                    ctx.fillStyle = '#090e14'; ctx.strokeStyle = col; ctx.lineWidth = 2;
                    ctx.beginPath(); ctx.arc(wp.x, wp.y, 9, 0, 6.28); ctx.fill(); ctx.stroke();
                    ctx.fillStyle = '#ffffff'; ctx.font = 'bold 10px JetBrains Mono'; ctx.textAlign = 'center';
                    ctx.fillText(String(idx + 1), wp.x, wp.y + 3.5);
                    px = wp.x; py = wp.y;
                });
                ctx.restore();
            });
        }

        function drawSoldier2D(s, isFriendly) {
            ctx.save(); ctx.translate(s.x, s.y);
            if (!s.alive) {
                ctx.globalAlpha = 0.55; ctx.rotate(d2r(s.angle + 75));
                ctx.fillStyle = isFriendly ? '#2f5233' : '#52493f';
                ctx.beginPath(); ctx.roundRect(-8, -4, 16, 8, 3); ctx.fill();
                ctx.fillStyle = isFriendly ? '#1e3a20' : '#991b1b';
                ctx.beginPath(); ctx.arc(-6, 0, 4.5, 0, 6.28); ctx.fill();
                ctx.restore();
                if (isFriendly) {
                    ctx.save();
                    ctx.strokeStyle = '#ef4444'; ctx.lineWidth = 2.5;
                    ctx.beginPath(); ctx.moveTo(s.x-7, s.y-7); ctx.lineTo(s.x+7, s.y+7);
                    ctx.moveTo(s.x+7, s.y-7); ctx.lineTo(s.x-7, s.y+7); ctx.stroke();
                    ctx.restore();
                }
                return;
            }
            ctx.fillStyle = 'rgba(0,0,0,0.35)'; ctx.beginPath(); ctx.ellipse(2, 4, 10, 7, 0, 0, 6.28); ctx.fill();
            ctx.rotate(d2r(s.angle));
            const rec = -s.recoil, leg = Math.sin(s.walkPhase) * 3.5;

            ctx.fillStyle = '#1c1917';
            ctx.beginPath(); ctx.ellipse(leg, -5, 4, 2.5, 0, 0, 6.28); ctx.fill();
            ctx.beginPath(); ctx.ellipse(-leg, 5, 4, 2.5, 0, 0, 6.28); ctx.fill();

            ctx.fillStyle = isFriendly ? '#365314' : '#44403c';
            ctx.beginPath(); ctx.roundRect(-10, -5, 5, 10, 2); ctx.fill();

            ctx.fillStyle = s.hitFlash > 0 ? '#ffffff' : isFriendly ? '#3f6212' : '#57534e';
            ctx.strokeStyle = '#0f172a'; ctx.lineWidth = 1.4;
            ctx.beginPath(); ctx.roundRect(-5, -8, 10, 16, 4); ctx.fill(); ctx.stroke();

            ctx.fillStyle = '#1e293b';
            if (s.weapon === 'mg') {
                ctx.fillRect(2 + rec, -2.5, 18, 4.5);
                ctx.fillStyle = '#f59e0b'; ctx.fillRect(5 + rec, 1.5, 4, 4);
            } else if (s.weapon === 'm203') {
                ctx.fillStyle = '#1e293b'; ctx.fillRect(2 + rec, -1.6, 15, 3);
                ctx.fillStyle = '#f97316'; ctx.fillRect(5 + rec, 1.2, 9, 2.6);
            } else if (s.weapon === 'sniper') {
                ctx.fillRect(2 + rec, -1.2, 20, 2.4);
            } else {
                ctx.fillRect(2 + rec, -1.5, 14, 3);
            }

            // Radio antenna on Squad Leader (ผบ.หมู่)
            if (s.weapon === 'radio') {
                ctx.strokeStyle = '#38bdf8'; ctx.lineWidth = 1.4;
                ctx.beginPath(); ctx.moveTo(-8, -3); ctx.lineTo(-17, -11); ctx.stroke();
                ctx.fillStyle = '#38bdf8'; ctx.beginPath(); ctx.arc(-17, -11, 2, 0, 6.28); ctx.fill();
            }

            ctx.fillStyle = isFriendly ? '#166534' : '#3f3f46';
            ctx.beginPath(); ctx.arc(0, 0, 5.5, 0, 6.28); ctx.fill(); ctx.stroke();
            ctx.strokeStyle = isFriendly ? '#84cc16' : '#ef4444'; ctx.lineWidth = 1.8;
            ctx.beginPath(); ctx.arc(0, 0, 4.2, -1.1, 1.1); ctx.stroke();
            ctx.restore();

            // Floating Enemy Tactical AI State Icon
            if (!isFriendly && S.cmd.fire && s.state !== 'PATROL') {
                const iconMap = { COVER: '🛡️', FLANK: '⚡', RETREAT: '💨', SUPPRESS: '🔥' };
                const ic = iconMap[s.state];
                if (ic) {
                    ctx.font = '11px Prompt'; ctx.textAlign = 'center';
                    ctx.fillText(ic, s.x, s.y - 16);
                }
            }
            // HP bar
            if (s.hp < s.maxHp) {
                ctx.fillStyle = 'rgba(0,0,0,0.7)'; ctx.fillRect(s.x - 10, s.y - 14, 20, 3.2);
                ctx.fillStyle = isFriendly ? '#22c55e' : '#ef4444';
                ctx.fillRect(s.x - 10, s.y - 14, 20 * (s.hp / s.maxHp), 3.2);
            }
        }

        function drawVehicle2D(v) {
            ctx.save(); ctx.translate(v.x, v.y); ctx.rotate(d2r(v.angle));
            ctx.fillStyle = 'rgba(0,0,0,0.4)'; ctx.fillRect(-24, -12, 50, 28);
            ctx.fillStyle = '#0f172a';
            [-16, 0, 14].forEach(wx => { ctx.fillRect(wx-4, -16, 8, 4); ctx.fillRect(wx-4, 12, 8, 4); });
            ctx.fillStyle = !v.alive ? '#1f2937' : '#4b5563';
            ctx.strokeStyle = '#0f172a'; ctx.lineWidth = 2;
            ctx.beginPath(); ctx.roundRect(-24, -13, 48, 26, 5); ctx.fill(); ctx.stroke();
            if (v.alive) {
                ctx.fillStyle = '#93c5fd'; ctx.fillRect(11, -9, 6, 18);
                ctx.fillStyle = '#fef08a'; ctx.fillRect(22, -10, 3, 5); ctx.fillRect(22, 5, 3, 5);
            }
            ctx.restore();
            if (v.alive) {
                ctx.save(); ctx.translate(v.x, v.y); ctx.rotate(d2r(v.turretAngle || v.angle));
                ctx.fillStyle = '#334155'; ctx.strokeStyle = '#0f172a'; ctx.lineWidth = 1.5;
                ctx.beginPath(); ctx.arc(0, 0, 8, 0, 6.28); ctx.fill(); ctx.stroke();
                ctx.fillStyle = '#0f172a'; ctx.fillRect(4, -2, 18, 4);
                ctx.restore();
                ctx.fillStyle = 'rgba(0,0,0,0.75)'; ctx.fillRect(v.x - 18, v.y - 22, 36, 4.5);
                ctx.fillStyle = '#f97316'; ctx.fillRect(v.x - 18, v.y - 22, 36 * (v.hp / v.maxHp), 4.5);
            }
        }

        function drawSectors() {
            const show = document.getElementById('lyr-sectors').checked;
            S.squads.forEach(sq => {
                if (sq.role === 'claymore' && sq.detonated) return;
                const danger = S.safety.dangerIds.has(sq.id);
                if (show) {
                    const col = sq.role === 'support' ? '#f59e0b' : sq.role === 'claymore' ? '#f97316' : sq.role === 'security' ? '#c084fc' : '#38bdf8';
                    ctx.save();
                    ctx.beginPath(); ctx.moveTo(sq.x, sq.y);
                    ctx.arc(sq.x, sq.y, sq.range, d2r(sq.curAngle - sq.spread/2), d2r(sq.curAngle + sq.spread/2));
                    ctx.closePath();
                    ctx.fillStyle = danger ? 'rgba(239,68,68,0.26)' : col + '18';
                    ctx.strokeStyle = danger ? '#ef4444' : col + '75';
                    ctx.lineWidth = danger ? 2.2 : 1.1;
                    ctx.fill(); ctx.stroke(); ctx.restore();
                }
                if (S.tool === 'MOVE' || S.tool === 'CLAYMORE') {
                    const hd = Math.min(sq.range * 0.5, 105);
                    const hx = sq.x + Math.cos(d2r(sq.curAngle)) * hd, hy = sq.y + Math.sin(d2r(sq.curAngle)) * hd;
                    ctx.save();
                    ctx.strokeStyle = 'rgba(255,255,255,0.38)'; ctx.lineWidth = 1.4;
                    ctx.beginPath(); ctx.moveTo(sq.x, sq.y); ctx.lineTo(hx, hy); ctx.stroke();
                    ctx.fillStyle = sq.id === S.selId ? '#fde047' : '#ffffff';
                    ctx.strokeStyle = '#0f172a'; ctx.lineWidth = 2;
                    ctx.beginPath(); ctx.arc(hx, hy, 5.5, 0, 6.28); ctx.fill(); ctx.stroke();
                    ctx.restore();
                }
            });
        }

        // ==================== SAFETY CHECKER & INTERACTION (MOVE + ARROW PATH + LIVE RTS) ====================
        function evaluateSafety() {
            const m = MISSIONS[S.mIdx], kz = m.kz;
            const autoShift = document.getElementById('chk-autoshift')?.checked ?? true;
            const activeSquads = S.squads.filter(q => q.role !== 'claymore');

            // 1. Kill Zone coverage sampling (5x3 grid)
            let covered = 0, totalPts = 15;
            for (let gx = 0; gx < 5; gx++) {
                for (let gy = 0; gy < 3; gy++) {
                    const px = kz.x + ((gx + 0.5) / 5) * kz.w;
                    const py = kz.y + ((gy + 0.5) / 3) * kz.h;
                    if (activeSquads.some(sq => inSector(px, py, sq.x, sq.y, sq.curAngle, sq.spread, sq.range))) covered++;
                }
            }
            const kzPct = Math.round((covered / totalPts) * 100);

            // 2. Fratricide sector overlap check
            const dangerIds = new Set();
            if (!autoShift) {
                activeSquads.forEach(shooter => {
                    activeSquads.forEach(ally => {
                        if (shooter.id === ally.id) return;
                        if (inSector(ally.x, ally.y, shooter.x, shooter.y, shooter.curAngle, shooter.spread * 0.85, shooter.range)) {
                            dangerIds.add(shooter.id);
                        }
                    });
                });
            }
            const zeroFrat = dangerIds.size === 0;

            // 3. Flank security check
            const hasSec = activeSquads.some(q => q.role === 'security');
            const flanksOk = hasSec || activeSquads.length >= 2;

            // 4. Shift fire / safety control readiness
            const shiftOk = autoShift || activeSquads.some(q => q.role === 'support' && q.shiftAngle !== undefined);

            S.safety = { kzPct, zeroFrat, flanksOk, shiftOk, dangerIds };

            const fratBadge = document.getElementById('frat-badge');
            if (fratBadge) fratBadge.classList.toggle('hidden', zeroFrat);

            const checks = [
                { ok: kzPct >= 60, text: `ครอบคลุมพื้นที่สังหาร (${kzPct}%)` },
                { ok: zeroFrat,    text: zeroFrat ? 'ไม่พบแนวกระสุนข้ามฝ่ายเดียวกัน' : `พบความเสี่ยงยิงกันเอง (${dangerIds.size} จุด)` },
                { ok: flanksOk,    text: flanksOk ? 'วางกำลังระวังป้องกันปีกครบถ้วน' : 'ขาดกำลังระวังป้องกันปีก' },
                { ok: shiftOk,     text: autoShift ? 'เปิดระบบย้ายแนวอัตโนมัติ (Auto Shift)' : 'พร้อมสั่งย้ายแนวด้วยมือ [3]' }
            ];
            const passCnt = checks.filter(c => c.ok).length;
            const scoreEl = document.getElementById('chk-score');
            if (scoreEl) {
                scoreEl.textContent = `${passCnt}/4`;
                scoreEl.className = passCnt === 4
                    ? 'font-mono-tech text-[11px] font-bold px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-300'
                    : 'font-mono-tech text-[11px] font-bold px-2 py-0.5 rounded bg-amber-500/20 text-amber-300';
            }
            const itemsEl = document.getElementById('chk-items');
            if (itemsEl) {
                itemsEl.innerHTML = checks.map(c => `
                    <div class="flex items-center gap-1.5 ${c.ok ? 'text-slate-300' : 'text-red-300'}">
                        <i class="fa-solid ${c.ok ? 'fa-circle-check text-emerald-400' : 'fa-circle-exclamation text-red-400'}"></i>
                        <span>${c.text}</span>
                    </div>`).join('');
            }
        }

        function s2w(cx, cy) {
            const r = canvas.getBoundingClientRect();
            return { x: (cx - r.left - offX) / scale, y: (cy - r.top - offY) / scale };
        }

        function selectGroup(grp) {
            S.selGroup = (S.selGroup === grp) ? null : grp;
            if (S.selGroup) {
                const first = S.squads.find(q => q.role !== 'claymore' && (grp === 'ALL' || q.role === grp));
                if (first) S.selId = first.id;
                const names = { ALL: 'ทั้งหมู่ (11 นาย)', assault: 'ส่วนโจมตี (5 นาย)', support: 'ส่วนสนับสนุน (4 นาย)', security: 'ส่วนระวังป้องกัน (2 นาย)' };
                setRadio('GROUP SELECT', `เลือกกลุ่ม: ${names[grp]} — กด [W] หรือคลิกขวาเพื่อวาดลูกศรเคลื่อนที่เป็นรูปขบวน!`);
            }
            updateGroupBtns(); updateInspector(); render();
        }
        function updateGroupBtns() {
            ['ALL', 'assault', 'support', 'security'].forEach(g => {
                const el = document.getElementById('grp-' + g);
                if (el) el.classList.toggle('ring-2', S.selGroup === g);
                if (el) el.classList.toggle('ring-cyan-400', S.selGroup === g);
            });
        }

        function addWaypointToSelected(x, y) {
            const wx = Math.max(35, Math.min(W - 35, x)), wy = Math.max(35, Math.min(H - 35, y));
            if (S.selGroup) {
                const grpUnits = S.squads.filter(q => q.role !== 'claymore' && (S.selGroup === 'ALL' || q.role === S.selGroup));
                if (grpUnits.length === 0) return;
                const avgX = grpUnits.reduce((a, b) => a + b.x, 0) / grpUnits.length;
                const avgY = grpUnits.reduce((a, b) => a + b.y, 0) / grpUnits.length;
                grpUnits.forEach(sq => {
                    const ox = Math.max(-95, Math.min(95, (sq.x - avgX) * 0.72));
                    const oy = Math.max(-75, Math.min(75, (sq.y - avgY) * 0.72));
                    if (sq.waypoints.length >= 6) sq.waypoints.shift();
                    sq.waypoints.push({ x: Math.max(35, Math.min(W-35, wx + ox)), y: Math.max(35, Math.min(H-35, wy + oy)) });
                    if (S.playing) sq.moving = true;
                });
            } else {
                const sq = S.squads.find(q => q.id === S.selId && q.role !== 'claymore');
                if (!sq) return;
                if (sq.waypoints.length >= 6) sq.waypoints.shift();
                sq.waypoints.push({ x: wx, y: wy });
                if (S.playing) sq.moving = true; // Live RTS immediate execution!
            }
            S.metrics.usedArrow = true;
            playSFX('click');
            updateInspector(); evaluateSafety(); render();
        }
        function onDown(cx, cy, btn = 0, isTouch = false) {
            const p = s2w(cx, cy);
            const squadHitR = isTouch ? 34 : 24;
            const aimHitR = isTouch ? 30 : 18;

            // Right-click: quick add movement arrow waypoint for selected unit/group!
            if (btn === 2) { addWaypointToSelected(p.x, p.y); return; }

            // Check clicking on a squad
            for (const q of S.squads) {
                if (Math.hypot(p.x - q.x, p.y - q.y) <= squadHitR) {
                    S.selId = q.id;
                    S.selGroup = null;
                    updateGroupBtns();
                    if ((S.tool === 'MOVE' || (S.tool === 'CLAYMORE' && q.role === 'claymore')) && !S.playing && S.simT === 0) {
                        S.dragSquad = q;
                    }
                    playSFX('click'); updateInspector(); render(); return;
                }
            }

            // If in ARROW mode, clicking empty map adds a movement waypoint!
            if (S.tool === 'ARROW') {
                addWaypointToSelected(p.x, p.y);
                return;
            }

            // Check dragging aim handle
            if (!S.playing && S.simT === 0) {
                for (const q of S.squads) {
                    const hd = Math.min(q.range * 0.5, 105);
                    if (Math.hypot(p.x - (q.x + Math.cos(d2r(q.curAngle))*hd), p.y - (q.y + Math.sin(d2r(q.curAngle))*hd)) <= aimHitR) {
                        S.dragAim = q; S.selId = q.id; updateInspector(); render(); return;
                    }
                }
            }
        }
        function onMove(cx, cy) {
            if (!S.dragSquad && !S.dragAim) return;
            const p = s2w(cx, cy);
            if (S.dragSquad) {
                S.dragSquad.x = Math.max(35, Math.min(W-35, p.x));
                S.dragSquad.y = Math.max(35, Math.min(H-35, p.y));
                S.dragSquad.origX = S.dragSquad.x; S.dragSquad.origY = S.dragSquad.y;
                buildSoldiersFromSquads(); evaluateSafety(); render();
            } else if (S.dragAim) {
                const a = r2d(Math.atan2(p.y - S.dragAim.y, p.x - S.dragAim.x));
                S.dragAim.angle = a; S.dragAim.curAngle = a;
                buildSoldiersFromSquads(); updateInspector(); evaluateSafety(); render();
            }
        }
        function onUp() { S.dragSquad = null; S.dragAim = null; }

        canvas.addEventListener('contextmenu', e => e.preventDefault());
        canvas.addEventListener('mousedown', e => onDown(e.clientX, e.clientY, e.button, false));
        window.addEventListener('mousemove', e => onMove(e.clientX, e.clientY));
        window.addEventListener('mouseup', onUp);
        canvas.addEventListener('touchstart', e => {
            if (e.touches.length === 1) {
                onDown(e.touches[0].clientX, e.touches[0].clientY, 0, true);
            }
        }, {passive: true});
        window.addEventListener('touchmove', e => {
            if (e.touches.length === 1 && (S.dragSquad || S.dragAim)) {
                e.preventDefault();
                onMove(e.touches[0].clientX, e.touches[0].clientY);
            }
        }, {passive: false});
        window.addEventListener('touchend', onUp);

        window.addEventListener('keydown', e => {
            if (e.target.tagName === 'INPUT') return;
            const k = e.key.toLowerCase();
            if (k === 'q') setTool('MOVE');
            else if (k === 'w') setTool('ARROW');
            else if (k === 'e') setTool('CLAYMORE');
            else if (k === 'g') triggerCmd(4);
            else if (e.key >= '1' && e.key <= '5') triggerCmd(Number(e.key));
            else if (e.code === 'Space') { e.preventDefault(); togglePlay(); }
        });

        // ==================== UI CONTROLS & MODALS ====================
        function setTool(t) {
            S.tool = t;
            ['MOVE', 'ARROW', 'CLAYMORE'].forEach(id => {
                document.getElementById('tool-' + id).classList.toggle('tool-active', id === t);
            });
            canvas.style.cursor = t === 'ARROW' ? 'cell' : 'crosshair';
            if (t === 'ARROW') setRadio('ARROW PLAN', 'คลิกเลือกหน่วยฝ่ายเรา แล้วคลิกจุดบนแผนที่เพื่อวาดลูกศรเคลื่อนที่ (ทำได้ทั้งก่อนและระหว่างรบ!)');
            render();
        }
        function clearSelectedPath() {
            if (S.selGroup) {
                S.squads.forEach(sq => {
                    if (sq.role !== 'claymore' && (S.selGroup === 'ALL' || sq.role === S.selGroup)) {
                        sq.waypoints = []; sq.wpIdx = 0; sq.moving = false;
                    }
                });
            } else {
                const sq = S.squads.find(q => q.id === S.selId);
                if (sq) { sq.waypoints = []; sq.wpIdx = 0; sq.moving = false; }
            }
            updateInspector(); evaluateSafety(); render();
        }
        function setTrigger(id, trig) {
            if (S.selGroup) {
                S.squads.forEach(sq => {
                    if (sq.role !== 'claymore' && (S.selGroup === 'ALL' || sq.role === S.selGroup)) sq.moveTrigger = trig;
                });
            } else {
                const sq = S.squads.find(q => q.id === id);
                if (sq) sq.moveTrigger = trig;
            }
            updateInspector();
        }
        function updateHUD() {
            const fAlive = S.soldiers.filter(s => s.alive).length;
            const eDead = S.enemies.filter(e => !e.alive).length;
            document.getElementById('hud-friendly').textContent = `${fAlive}/${S.roster.length}`;
            document.getElementById('hud-enemy').textContent = `${eDead}/${S.enemies.length}`;
            const fm = document.getElementById('hud-friendly-m');
            const em = document.getElementById('hud-enemy-m');
            if (fm) fm.textContent = `${fAlive}/${S.roster.length}`;
            if (em) em.textContent = `${eDead}/${S.enemies.length}`;
            updateRosterUI();
        }

        function updateRosterUI() {
            const tot = S.roster.length;
            const aliveRoster = S.roster.filter(r => r.alive).length;
            const curAlive = S.soldiers.filter(s => s.alive).length;
            const displayCnt = S.playing || S.simT > 0 ? curAlive : aliveRoster;
            document.getElementById('hdr-roster-cnt').textContent = `${displayCnt}/${tot}`;
            document.getElementById('side-roster-cnt').textContent = `${displayCnt}/${tot}`;

            const badge = document.getElementById('btn-perma-badge');
            badge.textContent = S.permadeath ? 'ตัดยอดจริง: เปิด' : 'ตัดยอดจริง: ปิด';
            badge.className = S.permadeath
                ? 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-red-500/20 border border-red-500/45 text-red-300 hover:bg-red-500/30 transition'
                : 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-slate-800 border border-slate-600 text-slate-400 hover:text-white transition';

            const listEl = document.getElementById('side-roster-list');
            if (!listEl) return;
            const groups = [
                { role: 'assault',  title: 'ส่วนโจมตี (5 นาย)',          cls: 'text-emerald-400' },
                { role: 'support',  title: 'ส่วนสนับสนุน (4 นาย)',       cls: 'text-amber-400' },
                { role: 'security', title: 'ส่วนระวังป้องกัน (2 นาย)',   cls: 'text-purple-400' }
            ];
            listEl.innerHTML = groups.map(g => {
                const members = S.roster.filter(r => r.role === g.role);
                return `
                    <div>
                        <div class="text-[10px] font-bold ${g.cls} mb-1 flex items-center justify-between">
                            <span>${g.title}</span>
                            <button onclick="selectGroup('${g.role}')" class="text-[9px] px-1.5 py-0.5 rounded bg-slate-800 hover:bg-slate-700 text-slate-300">เลือกกลุ่ม</button>
                        </div>
                        <div class="space-y-1">
                            ${members.map(r => {
                                const sol = S.soldiers.find(s => s.rosterId === r.id);
                                const isDead = !r.alive || (sol && !sol.alive);
                                const hpPct = (!isDead && sol) ? Math.max(0, Math.round((sol.hp / sol.maxHp) * 100)) : 0;
                                const isSel = S.selId === r.id || (S.selGroup && (S.selGroup === 'ALL' || S.selGroup === r.role));
                                return `
                                    <div onclick="${!isDead ? `S.selId='${r.id}'; S.selGroup=null; updateGroupBtns(); updateInspector(); render();` : ''}"
                                         class="p-1.5 rounded-lg border transition flex items-center justify-between gap-1.5 ${isDead ? 'bg-red-950/35 border-red-900/60 opacity-75' : isSel ? 'bg-cyan-950/50 border-cyan-400 cursor-pointer' : 'bg-slate-900/75 border-slate-800 hover:border-slate-600 cursor-pointer'}">
                                        <div class="min-w-0 flex-1">
                                            <div class="flex items-center gap-1">
                                                <span class="w-1.5 h-1.5 rounded-full shrink-0" style="background:${isDead ? '#ef4444' : r.color}"></span>
                                                <span class="text-[9.5px] font-mono-tech px-1 rounded bg-slate-800 text-slate-300 shrink-0">${r.code}</span>
                                                <span class="text-[11px] font-semibold truncate ${isDead ? 'text-red-300 line-through' : 'text-slate-100'}">${r.name}</span>
                                            </div>
                                            <div class="text-[9.5px] text-slate-400 truncate mt-0.5">${isDead ? `☠ ตัดยอดแล้ว (ด่าน ${r.kiaLevel || MISSIONS[S.mIdx].lv})` : r.title}</div>
                                        </div>
                                        <div class="shrink-0 text-right">
                                            ${isDead
                                                ? '<span class="text-[9.5px] font-mono-tech font-bold px-1.5 py-0.5 rounded bg-red-500/20 text-red-400">KIA</span>'
                                                : `<div class="w-10 h-1.5 bg-slate-800 rounded-full overflow-hidden"><div class="h-full bg-emerald-400" style="width:${hpPct}%"></div></div><div class="text-[9px] font-mono-tech text-slate-400 mt-0.5">${hpPct}%</div>`
                                            }
                                        </div>
                                    </div>`;
                            }).join('')}
                        </div>
                    </div>`;
            }).join('');
        }
        function toggleSidebar() {
            const sb = document.getElementById('sidebar');
            const bd = document.getElementById('sidebar-backdrop');
            sb.classList.toggle('hidden');
            if (bd) bd.classList.toggle('hidden', sb.classList.contains('hidden'));
            setTimeout(resizeCanvas, 60);
        }
        function togglePlay() { S.playing = !S.playing; updatePlayBtn(); if (S.playing && S.simT === 0) playSFX('radio'); }
        function updatePlayBtn() {
            document.getElementById('icon-play').className = S.playing ? 'fa-solid fa-pause' : 'fa-solid fa-play';
            document.getElementById('text-play').textContent = S.playing ? 'หยุด' : 'เริ่มรบ';
        }

        function togglePermadeath(val) {
            S.permadeath = (typeof val === 'boolean') ? val : !S.permadeath;
            const chk = document.getElementById('chk-permadeath');
            if (chk) chk.checked = S.permadeath;
            updateRosterUI();
        }

        function openRosterModal() {
            const chk = document.getElementById('chk-permadeath');
            if (chk) chk.checked = S.permadeath;
            const active = S.roster.filter(r => r.alive);
            const kia = S.roster.filter(r => !r.alive);
            document.getElementById('roster-modal-sub').textContent = `หมู่ปืนเล็กพร้อมรบ ${active.length}/11 นาย • เสียชีวิต (ตัดยอดแล้ว) ${kia.length} นาย`;
            document.getElementById('roster-active-grid').innerHTML = active.length ? active.map(r => `
                <div class="p-2.5 rounded-xl bg-slate-900/90 border border-emerald-500/30 flex items-center justify-between">
                    <div>
                        <div class="text-xs font-bold text-white"><span class="text-emerald-400 font-mono-tech mr-1">[${r.code}]</span>${r.name}</div>
                        <div class="text-[10px] text-slate-400">${r.unit} • ${r.title}</div>
                        <div class="text-[10px] text-amber-300 font-mono-tech mt-1">★ รอด ${r.missions} ภารกิจ • ยิงข้าศึก ${r.kills}</div>
                    </div>
                    <span class="px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-300 text-[10px] font-bold">พร้อมรบ</span>
                </div>`).join('') : '<div class="col-span-2 text-xs text-red-400 p-3 rounded-xl bg-red-950/40 border border-red-500/30 text-center">ไม่มีกำลังพลเหลืออยู่ — กด "เบิกกำลังพลใหม่เต็มอัตรา (11/11)"</div>';

            document.getElementById('roster-kia-grid').innerHTML = kia.length ? kia.map(r => `
                <div class="p-2.5 rounded-xl bg-red-950/35 border border-red-500/30 flex items-center justify-between">
                    <div>
                        <div class="text-xs font-bold text-red-200 line-through">${r.name}</div>
                        <div class="text-[10px] text-red-400">เสียชีวิตที่ด่าน ${r.kiaLevel || '-'} (${r.kiaName || 'สมรภูมิ'})</div>
                        <div class="text-[10px] text-slate-400 font-mono-tech mt-0.5">รอดมา ${r.missions} ภารกิจ • ยิงข้าศึก ${r.kills}</div>
                    </div>
                    <span class="px-2 py-0.5 rounded bg-red-500/25 text-red-300 text-[10px] font-mono-tech font-bold">KIA</span>
                </div>`).join('') : '<div class="col-span-2 text-xs text-slate-500 p-2.5 rounded-xl bg-slate-900/50 border border-slate-800 text-center">ยังไม่มีกำลังพลเสียชีวิตในแคมเปญนี้</div>';

            document.getElementById('roster-modal').classList.remove('hidden');
        }
        function closeRosterModal() { document.getElementById('roster-modal').classList.add('hidden'); }

        function recruitFreshSquad(resetToLevel1 = false) {
            S.roster = JSON.parse(JSON.stringify(DEFAULT_ROSTER));
            saveRosterToStorage();
            closeRosterModal();
            loadMission(resetToLevel1 ? 0 : S.mIdx);
            playSFX('radio');
            setRadio('REINFORCED', resetToLevel1 ? 'เริ่มแคมเปญใหม่ด่าน 1 ด้วยหมู่ปืนเล็กเต็มอัตรา 11/11 นาย!' : 'เบิกกำลังพลหมู่ปืนเล็กชุดใหม่เต็มอัตรา 11/11 นายพร้อมรบแล้ว!');
        }

        function retryMission() {
            if (S.missionStartRoster) {
                S.roster = JSON.parse(JSON.stringify(S.missionStartRoster));
                saveRosterToStorage();
            }
            loadMission(S.mIdx);
        }
        function updateInspector() {
            const q = S.squads.find(x => x.id === S.selId);
            if (!q) return;
            document.getElementById('insp-name').textContent = q.name;
            const trigBtns = q.role !== 'claymore' ? `
                <div class="pt-1.5 border-t border-slate-800">
                    <div class="text-[10px] text-cyan-300 font-semibold mb-1">จังหวะเริ่มเคลื่อนที่ตามลูกศร (${q.waypoints.length} จุด):</div>
                    <div class="grid grid-cols-3 gap-1 text-[10px]">
                        <button onclick="setTrigger('${q.id}','IMMEDIATE')" class="py-1 px-1 rounded-lg border ${q.moveTrigger==='IMMEDIATE'?'bg-cyan-600 border-cyan-400 text-white font-bold':'bg-slate-900 border-slate-700 text-slate-400'}">ทันทีที่เริ่ม</button>
                        <button onclick="setTrigger('${q.id}','AFTER_FIRE')" class="py-1 px-1 rounded-lg border ${q.moveTrigger==='AFTER_FIRE'?'bg-cyan-600 border-cyan-400 text-white font-bold':'bg-slate-900 border-slate-700 text-slate-400'}">หลังเปิดยิง</button>
                        <button onclick="setTrigger('${q.id}','ON_GO')" class="py-1 px-1 rounded-lg border ${q.moveTrigger==='ON_GO'?'bg-cyan-600 border-cyan-400 text-white font-bold':'bg-slate-900 border-slate-700 text-slate-400'}">รอคำสั่ง GO!</button>
                    </div>
                </div>` : '';
            document.getElementById('insp-body').innerHTML = `
                <div><div class="flex justify-between mb-1"><span>ทิศทางยิง</span><span class="font-mono-tech text-emerald-300">${Math.round(q.curAngle)}°</span></div>
                <input type="range" min="-180" max="180" value="${Math.round(q.curAngle)}" oninput="setSqProp('${q.id}','angle',this.value)" class="w-full"></div>
                <div><div class="flex justify-between mb-1"><span>ความกว้างเขตยิง</span><span class="font-mono-tech text-emerald-300">${Math.round(q.spread)}°</span></div>
                <input type="range" min="25" max="90" value="${Math.round(q.spread)}" oninput="setSqProp('${q.id}','spread',this.value)" class="w-full"></div>
                ${trigBtns}`;
        }
        function setSqProp(id, prop, val) {
            const q = S.squads.find(x => x.id === id); if (!q) return;
            q[prop] = Number(val); if (prop === 'angle') q.curAngle = Number(val);
            buildSoldiersFromSquads(); updateInspector(); evaluateSafety(); render();
        }
        function setOptical(mode) {
            S.optical = mode;
            ['DAY','DARK','NVG','FLIR'].forEach(m => {
                const el = document.getElementById('opt-'+m);
                if (el) el.className = m === mode ? 'px-2 py-1 rounded-md font-semibold bg-emerald-600 text-white' : 'px-2 py-1 rounded-md font-semibold text-slate-400 hover:text-white';
            });
            render();
        }
        function setControlMode(m) {
            S.ctrlMode = m;
            document.getElementById('mode-auto').className = m === 'AUTO' ? 'px-2 py-0.5 rounded-md font-semibold bg-emerald-600 text-white transition' : 'px-2 py-0.5 rounded-md font-semibold text-slate-400 hover:text-white transition';
            document.getElementById('mode-manual').className = m === 'MANUAL' ? 'px-2 py-0.5 rounded-md font-semibold bg-cyan-600 text-white transition' : 'px-2 py-0.5 rounded-md font-semibold text-slate-400 hover:text-white transition';
        }
        function cycleSpeed() {
            const spds = [0.5, 1.0, 1.5];
            S.speed = spds[(spds.indexOf(S.speed) + 1) % spds.length];
            document.getElementById('btn-speed').textContent = S.speed.toFixed(1) + 'x';
        }
        function toggleAudio() {
            S.audio = !S.audio;
            document.getElementById('icon-audio').className = S.audio ? 'fa-solid fa-volume-high text-xs' : 'fa-solid fa-volume-xmark text-xs text-slate-500';
        }
        function toggleFullscreen() {
            try {
                if (!document.fullscreenElement) {
                    document.documentElement.requestFullscreen?.();
                } else {
                    document.exitFullscreen?.();
                }
            } catch {}
        }
        document.addEventListener('fullscreenchange', () => {
            const ic = document.getElementById('icon-fs');
            if (ic) ic.className = document.fullscreenElement ? 'fa-solid fa-compress text-xs' : 'fa-solid fa-expand text-xs';
            setTimeout(resizeCanvas, 80);
        });
        function updateTitleStats() {
            const rks = getRanks();
            const cleared = Object.values(rks).filter(r => r !== 'F').length;
            const aliveCnt = S.roster.filter(r => r.alive).length;
            const elC = document.getElementById('title-cleared');
            const elR = document.getElementById('title-roster');
            if (elC) elC.textContent = `${cleared} / 50`;
            if (elR) elR.textContent = `${aliveCnt} / ${S.roster.length}`;
        }
        function startFromTitle(openSelector = false) {
            const ts = document.getElementById('title-screen');
            if (ts) {
                ts.classList.add('opacity-0', 'pointer-events-none');
                setTimeout(() => ts.classList.add('hidden'), 280);
            }
            playSFX('radio');
            resizeCanvas();
            if (openSelector) openMissionModal();
        }
        function setRadio(tag, msg, danger = false) {
            document.getElementById('radio-tag').textContent = tag;
            document.getElementById('radio-msg').textContent = msg;
            document.getElementById('radio-box').className = danger
                ? 'pointer-events-auto bg-red-950/95 border border-red-500 rounded-xl px-3.5 py-1.5 max-w-2xl flex items-center gap-2.5 pulse-danger'
                : 'pointer-events-auto glass rounded-xl px-3.5 py-1.5 max-w-2xl flex items-center gap-2.5 border-emerald-500/35';
        }

        function getRanks() { try { return JSON.parse(localStorage.getItem('ambush50_ranks') || '{}'); } catch { return {}; } }
        function saveRank(code, rk) {
            const ord = {S:5,A:4,B:3,C:2,F:1}, rks = getRanks();
            if (!rks[code] || ord[rk] > ord[rks[code]]) { rks[code] = rk; try { localStorage.setItem('ambush50_ranks', JSON.stringify(rks)); } catch {} }
        }
        function openMissionModal() {
            const rks = getRanks();
            const cleared = Object.values(rks).filter(r => r !== 'F').length;
            document.getElementById('modal-progress').textContent = `ผ่านแล้ว ${cleared} / 50 ด่าน • เลือกเล่นได้ทันทีทุกสมรภูมิ`;
            renderCampaignTabs();
            renderMissionGrid(S.modalCamp);
            document.getElementById('mission-modal').classList.remove('hidden');
        }
        function renderCampaignTabs() {
            document.getElementById('campaign-tabs').innerHTML = CAMPAIGNS.map(c => `
                <button onclick="S.modalCamp=${c.id}; renderCampaignTabs(); renderMissionGrid(${c.id});"
                    class="px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap border transition flex items-center gap-1.5 ${S.modalCamp===c.id ? 'bg-emerald-600 border-emerald-400 text-white' : 'bg-slate-900 border-slate-800 text-slate-400 hover:text-white'}">
                    <i class="fa-solid ${c.icon}"></i><span>${c.short}</span>
                </button>`).join('');
        }
        function renderMissionGrid(campId) {
            const rks = getRanks();
            const items = MISSIONS.filter(m => m.camp === campId);
            document.getElementById('mission-grid').innerHTML = items.map(m => `
                <button onclick="loadMission(${m.id})" class="text-left p-3 rounded-xl border transition flex items-start gap-3 ${m.id===S.mIdx?'bg-emerald-950/60 border-emerald-400':'bg-slate-900/80 border-slate-800 hover:border-slate-600'}">
                    <div class="w-10 h-10 rounded-xl ${m.isBoss?'bg-red-500/20 border-red-500/40 text-red-400':'bg-emerald-500/15 border-emerald-500/30 text-emerald-400'} border flex items-center justify-center shrink-0 font-mono-tech font-bold text-xs">${m.code}</div>
                    <div class="flex-1 min-w-0">
                        <div class="flex justify-between items-center">
                            <span class="text-xs font-bold text-white truncate">ด่าน ${m.lv}: ${m.name}</span>
                            <span class="text-amber-400 text-[10px] shrink-0 ml-1">${'★'.repeat(m.stars)}</span>
                        </div>
                        <p class="text-[11px] text-slate-400 line-clamp-2 mt-0.5">${m.desc}</p>
                    </div>
                    ${rks[m.code] ? `<div class="w-7 h-7 rounded-lg bg-amber-500/20 border border-amber-400/50 text-amber-300 font-mono-tech font-bold text-xs flex items-center justify-center shrink-0">${rks[m.code]}</div>` : ''}
                </button>`).join('');
        }
        function closeMissionModal() { document.getElementById('mission-modal').classList.add('hidden'); }

        function showAAR() {
            const m = MISSIONS[S.mIdx];
            const deadE = S.enemies.filter(e => !e.alive).length, totE = S.enemies.length;
            const deadF = S.soldiers.filter(s => !s.alive).length, totF = S.soldiers.length;
            const frat = S.metrics.fratHits;
            let score = Math.round((deadE/Math.max(1,totE))*65 + ((totF-deadF)/Math.max(1,totF))*35) - frat*18;
            if (S.metrics.usedArrow) score += 6;
            if (S.ctrlMode === 'MANUAL' && frat === 0) score = Math.round(score * 1.15);
            score = Math.max(0, Math.min(100, score));
            const win = deadF < totF && (deadE / Math.max(1,totE)) >= 0.6;
            const rk = !win || (frat > 0 && score < 55) ? 'F' : score >= 90 ? 'S' : score >= 75 ? 'A' : score >= 60 ? 'B' : score >= 45 ? 'C' : 'F';
            saveRank(m.code, rk);

            // Apply Permadeath & Veteran stats on Victory (or if Squad Wiped Out)
            const kiaList = [], survList = [];
            S.soldiers.forEach(sol => {
                const r = S.roster.find(x => x.id === sol.rosterId);
                if (!r) return;
                if (!sol.alive) {
                    kiaList.push(r.name);
                    if (S.permadeath && (win || deadF === totF)) {
                        r.alive = false; r.kiaLevel = m.lv; r.kiaName = m.name.split(' (')[0];
                    }
                } else {
                    survList.push(`${r.name} (${sol.missionKills} ข้าศึก)`);
                    if (win) { r.missions++; r.kills += sol.missionKills; }
                }
            });
            if (S.permadeath && (win || deadF === totF)) saveRosterToStorage();
            updateRosterUI();

            const remainTotal = S.roster.filter(r => r.alive).length;
            const wipedOut = (remainTotal === 0) || (deadF === totF && S.permadeath);

            document.getElementById('aar-status').textContent = wipedOut ? 'SQUAD WIPED OUT (0/11)' : win ? 'MISSION ACCOMPLISHED' : 'MISSION FAILED';
            document.getElementById('aar-status').className = wipedOut ? 'text-[11px] font-mono-tech uppercase tracking-widest text-red-400 font-bold' : win ? 'text-[11px] font-mono-tech uppercase tracking-widest text-emerald-400 font-bold' : 'text-[11px] font-mono-tech uppercase tracking-widest text-amber-400 font-bold';
            document.getElementById('aar-title').textContent = wipedOut ? 'หมู่ปืนเล็กถูกทำลายทั้งหมด!' : win ? 'ภารกิจสำเร็จ!' : 'ภารกิจล้มเหลว';
            document.getElementById('aar-sub').textContent = `ด่าน ${m.lv}: ${m.name}`;
            document.getElementById('aar-rank').textContent = wipedOut ? 'F' : rk;
            document.getElementById('aar-enemy').textContent = `${deadE} / ${totE}`;
            document.getElementById('aar-friend').textContent = `${deadF} นาย`;
            document.getElementById('aar-frat').textContent = `${frat} ครั้ง`;
            document.getElementById('aar-score').textContent = `${score} / 100`;
            document.getElementById('aar-remain-badge').textContent = `คงเหลือ ${remainTotal}/11 นาย`;

            // Render Casualty Report
            let casHTML = '';
            if (kiaList.length > 0) {
                casHTML += `<div class="text-red-300 font-semibold">☠ ตัดยอดถาวร (KIA ${kiaList.length} นาย): <span class="text-red-200 font-normal">${kiaList.join(', ')}</span></div>`;
            } else {
                casHTML += `<div class="text-emerald-300 font-semibold">✓ ไม่มีกำลังพลเสียชีวิตในภารกิจนี้!</div>`;
            }
            if (survList.length > 0) {
                casHTML += `<div class="text-slate-300">🛡️ รอดชีวิตไปด่านถัดไป: <span class="text-emerald-200">${survList.join(', ')}</span></div>`;
            }
            document.getElementById('aar-casualties').innerHTML = casHTML;

            const tips = [];
            if (frat > 0) tips.push('เกิดเหตุยิงกันเอง! เปิด Auto Shift/Lift Fire หรือกด [3] ย้ายแนวก่อนเคลื่อนที่');
            if (kiaList.length > 0 && S.permadeath) tips.push(`เสียกำลังพล ${kiaList.length} นาย! ด่านถัดไปคุณจะเหลือนักรบเพียง ${remainTotal} นาย ควรใช้ลูกศรหลบหลังที่กำบังและเคลย์มอร์ให้คุ้มค่า`);
            if (!S.metrics.usedArrow) tips.push('ลองใช้โหมด [W] ลากลูกศรเคลื่อนที่ เพื่อวางแผนโอบตีข้าศึกที่หลบหลังที่กำบัง (+โบนัสคะแนน)');
            if (tips.length === 0) tips.push('การประสานการยิง การควบคุมเส้นทางลูกศร และการรักษากำลังพลทำได้อย่างยอดเยี่ยม!');
            document.getElementById('aar-tips').innerHTML = tips.map(t => `<li>${t}</li>`).join('');

            document.getElementById('aar-actions-normal').classList.toggle('hidden', wipedOut);
            document.getElementById('aar-actions-wiped').classList.toggle('hidden', !wipedOut);
            document.getElementById('aar-actions-wiped').classList.toggle('flex', wipedOut);
            document.getElementById('btn-next').style.display = (!wipedOut && win && S.mIdx < MISSIONS.length - 1) ? 'inline-flex' : 'none';
            document.getElementById('aar-modal').classList.remove('hidden');
        }
        function closeAAR() { document.getElementById('aar-modal').classList.add('hidden'); }
        function nextMission() { closeAAR(); if (S.mIdx < MISSIONS.length - 1) loadMission(S.mIdx + 1); }

        // ==================== RESIZE & 60FPS LOOP ====================
        function resizeCanvas() {
            const w = document.getElementById('canvas-wrap'), r = w.getBoundingClientRect();
            const dpr = window.devicePixelRatio || 1;
            canvas.width = r.width * dpr; canvas.height = r.height * dpr;
            ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
            scale = Math.min(r.width / W, r.height / H);
            offX = (r.width - W * scale) / 2; offY = (r.height - H * scale) / 2;
            render();
        }
        let lastTS = 0;
        function loop(ts) {
            if (!lastTS) lastTS = ts;
            const dt = Math.min(0.05, (ts - lastTS) / 1000);
            lastTS = ts;
            if (S.playing) updateSim(dt);
            else S.waterOffset = (S.waterOffset + dt * 25) % 40;
            render();
            requestAnimationFrame(loop);
        }
        window.onload = () => {
            resizeCanvas();
            window.addEventListener('resize', resizeCanvas);
            window.addEventListener('orientationchange', () => setTimeout(resizeCanvas, 180));
            const params = new URLSearchParams(window.location.search);
            const lvParam = parseInt(params.get('level'), 10);
            const startIdx = (!isNaN(lvParam) && lvParam >= 1 && lvParam <= MISSIONS.length) ? lvParam - 1 : 0;
            loadMission(startIdx);
            updateTitleStats();
            requestAnimationFrame(loop);
        };
    </script>
</body>
</html>
