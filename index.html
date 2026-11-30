<!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Escape Room : Misi Menyelamatkan Diri — Bab 7 Koordinat (SP 7.1)</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@600;700&family=Plus+Jakarta+Sans:wght@500;600;700;800&display=swap" rel="stylesheet">
    <style>
        /* =====================================================================
           TEMA DETEKTIF ANIME MALAM & SUSUN ATUR SATU SKRIN (100dvh, NO SCROLL)
           ===================================================================== */
        :root {
            --bg-night-deep: #060a14;
            --bg-night-mid: #0d162a;
            --panel-glass: rgba(13, 22, 42, 0.93);
            --panel-card: rgba(248, 250, 252, 0.97);
            --ink-light: #f8fafc;
            --ink-muted: #94a3b8;
            --ink-dark: #0f172a;
            --border-dark: #060911;
            --accent-amber: #f59e0b;
            --accent-cyan: #38bdf8;
            --accent-emerald: #10b981;
            --accent-rose: #f43f5e;
            --accent-violet: #a78bfa;
        }

        * {
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100dvh;
            overflow: hidden;
            font-size: clamp(14px, 1.05vw + 10px, 18px);
            font-family: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
            background:
                radial-gradient(circle at 16% 14%, rgba(56, 189, 248, 0.14), transparent 36%),
                radial-gradient(circle at 84% 82%, rgba(245, 158, 11, 0.12), transparent 40%),
                linear-gradient(155deg, #050811 0%, #0b1326 52%, #060a14 100%);
            color: var(--ink-light);
            user-select: none;
        }

        .font-display {
            font-family: 'Fredoka', 'Plus Jakarta Sans', sans-serif;
        }

        .screen-layer {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100dvh;
            overflow: hidden;
            display: none;
            flex-direction: column;
            padding: clamp(8px, 1.3vh, 16px);
            z-index: 10;
        }

        .screen-layer.is-active {
            display: flex;
        }

        .detective-panel {
            background: var(--panel-glass);
            border: 2px solid rgba(148, 163, 184, 0.24);
            border-radius: 16px;
            box-shadow: 0 14px 32px rgba(0, 0, 0, 0.58);
            backdrop-filter: blur(10px);
        }

        .paper-card {
            background: var(--panel-card);
            color: var(--ink-dark);
            border: 2.5px solid var(--border-dark);
            border-radius: 14px;
            box-shadow: 0 5px 0 var(--border-dark);
        }

        .btn-tactical {
            border: 2px solid var(--border-dark);
            border-radius: 11px;
            font-weight: 800;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            transition: transform 0.1s ease, box-shadow 0.1s ease, filter 0.15s ease;
            box-shadow: 0 3px 0 var(--border-dark);
            line-height: 1.15;
        }

        .btn-tactical:hover:not(:disabled) {
            filter: brightness(1.06);
        }

        .btn-tactical:active:not(:disabled) {
            transform: translateY(2px);
            box-shadow: 0 1px 0 var(--border-dark);
        }

        .btn-tactical:disabled {
            opacity: 0.45;
            cursor: not-allowed;
        }

        .btn-amber {
            background: linear-gradient(180deg, #fbbf24 0%, #f59e0b 100%);
            color: #060911;
        }

        .btn-cyan {
            background: linear-gradient(180deg, #38bdf8 0%, #0284c7 100%);
            color: #ffffff;
        }

        .btn-emerald {
            background: linear-gradient(180deg, #34d399 0%, #059669 100%);
            color: #052017;
        }

        .btn-rose {
            background: linear-gradient(180deg, #fb7185 0%, #e11d48 100%);
            color: #ffffff;
        }

        .btn-slate {
            background: linear-gradient(180deg, #334155 0%, #1e293b 100%);
            color: #f8fafc;
            border-color: rgba(148, 163, 184, 0.42);
            box-shadow: 0 3px 0 #050811;
        }

        .stage-chip {
            border: 2px solid rgba(148, 163, 184, 0.35);
            background: rgba(15, 23, 42, 0.9);
            color: #cbd5e1;
            border-radius: 10px;
            padding: 6px 10px;
            font-weight: 800;
            font-size: 11px;
            cursor: pointer;
            transition: all 0.12s ease;
        }

        .stage-chip.is-selected {
            border-color: #fbbf24;
            background: rgba(245, 158, 11, 0.2);
            color: #fde68a;
            box-shadow: 0 0 0 1px rgba(251, 191, 36, 0.35);
        }

        .dir-btn {
            background: linear-gradient(180deg, #1e293b 0%, #0f172a 100%);
            color: #f8fafc;
            border: 2px solid rgba(148, 163, 184, 0.35);
            border-radius: 9px;
            font-size: clamp(12px, 0.9vw + 8px, 15px);
            font-weight: 800;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 4px;
            padding: 7px 4px;
            transition: transform 0.1s ease, border-color 0.12s ease, background 0.12s ease;
        }

        .dir-btn:hover {
            border-color: #38bdf8;
        }

        .dir-btn:active,
        .dir-btn.is-selected {
            transform: translateY(1px);
            border-color: #fbbf24;
            background: linear-gradient(180deg, #334155 0%, #1e293b 100%);
            color: #fde68a;
        }

        .dir-btn.dir-center {
            background: linear-gradient(180deg, #0284c7 0%, #0369a1 100%);
            border-color: rgba(125, 211, 252, 0.6);
            color: #ffffff;
        }

        /* Susun atur susun-letak permainan satu skrin: peta besar dominan + dok soalan/jawapan */
        .gameplay-shell {
            flex: 1;
            min-height: 0;
            width: 100%;
            display: grid;
            grid-template-columns: minmax(0, 1.55fr) minmax(300px, 1fr);
            gap: clamp(8px, 1.2vw, 14px);
            align-items: stretch;
        }

        .map-column {
            min-width: 0;
            min-height: 0;
            height: 100%;
            display: flex;
            flex-direction: column;
            gap: 6px;
        }

        .map-viewport-box {
            flex: 1;
            min-height: 0;
            width: 100%;
            position: relative;
            border-radius: 14px;
            overflow: hidden;
            border: 2px solid rgba(56, 189, 248, 0.36);
            background: #050a14;
            box-shadow: inset 0 0 28px rgba(0, 0, 0, 0.55);
        }

        .coord-canvas {
            display: block;
            width: 100%;
            height: 100%;
            touch-action: none;
            cursor: grab;
        }

        .coord-canvas:active {
            cursor: grabbing;
        }

        .compass-strip {
            display: grid;
            grid-template-columns: repeat(5, minmax(0, 1fr));
            gap: 5px;
            flex-shrink: 0;
        }

        .dock-column {
            min-width: 0;
            min-height: 0;
            height: 100%;
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        /* Mod potret telefon: peta kekal di bahagian atas dengan ketinggian besar yang jelas */
        @media (max-width: 820px) and (orientation: portrait) {
            .gameplay-shell {
                grid-template-columns: minmax(0, 1fr);
                grid-template-rows: minmax(230px, 1.22fr) minmax(0, 1fr);
                gap: 7px;
            }

            .dir-btn {
                padding: 6px 2px;
                font-size: clamp(12px, 2.8vw, 15px);
            }
        }

        /* Mod landskap telefon / skrin pendek: peta utama kekal luas di sebelah kiri */
        @media (max-height: 560px) and (orientation: landscape) {
            .screen-layer {
                padding: 6px 10px;
            }

            .gameplay-shell {
                grid-template-columns: minmax(0, 1.45fr) minmax(260px, 1fr);
                gap: 8px;
            }

            .dir-btn {
                padding: 4px 2px;
                font-size: clamp(11px, 2.1vh, 14px);
            }
        }

        .modal-backdrop {
            position: fixed;
            inset: 0;
            z-index: 60;
            display: none;
            align-items: center;
            justify-content: center;
            padding: 12px;
            background: rgba(2, 6, 17, 0.82);
            backdrop-filter: blur(5px);
        }

        .modal-backdrop.is-open {
            display: flex;
        }

        .modal-card {
            width: min(560px, 100%);
            max-height: 88dvh;
            overflow-y: auto;
            background: #f8fafc;
            color: #0f172a;
            border: 3px solid #060911;
            border-radius: 18px;
            padding: clamp(14px, 2.2vw, 22px);
            box-shadow: 0 10px 0 #060911, 0 24px 48px rgba(0, 0, 0, 0.65);
        }

        .toast-banner {
            position: fixed;
            top: 58px;
            left: 50%;
            transform: translateX(-50%) translateY(-16px);
            z-index: 70;
            background: #0f172a;
            color: #f8fafc;
            border: 2px solid #38bdf8;
            border-radius: 999px;
            padding: 7px 18px;
            font-size: clamp(13px, 1vw + 8px, 16px);
            font-weight: 800;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.2s ease, transform 0.2s ease;
            box-shadow: 0 8px 24px rgba(0, 0, 0, 0.5);
            white-space: nowrap;
        }

        .toast-banner.is-visible {
            opacity: 1;
            transform: translateX(-50%) translateY(0);
        }
    </style>
</head>
<body>
    <div id="toast-banner" class="toast-banner" role="status" aria-live="polite"></div>

    <!-- =====================================================================
         SKRIN 1: HALAMAN UTAMA (NAMA MURID & KELAS + MULA MISI)
         ===================================================================== -->
    <section id="screen-1" class="screen-layer is-active justify-between" aria-label="Halaman Utama Detektif">
        <header class="flex items-center justify-between gap-2 shrink-0">
            <div class="flex items-center gap-2 min-w-0">
                <span class="px-3 py-1 rounded-full text-xs sm:text-sm font-extrabold bg-amber-400/20 text-amber-300 border border-amber-400/40 truncate">
                    TINGKATAN 2 • BAB 7 (SP 7.1)
                </span>
                <span class="hidden sm:inline text-xs sm:text-sm font-semibold text-slate-300 truncate">
                    Jarak dalam Sistem Koordinat Cartes &amp; Sukuan
                </span>
            </div>
            <div class="flex items-center gap-2 shrink-0">
                <button type="button" id="btn-s1-howto" class="btn-tactical btn-slate px-3 py-1.5 text-xs sm:text-sm">
                    📖 Cara Bermain
                </button>
                <button type="button" id="btn-s1-booklet" class="btn-tactical btn-amber px-3 py-1.5 text-xs sm:text-sm">
                    📰 Poster Booklet
                </button>
                <button type="button" id="btn-s1-audio" class="btn-tactical btn-cyan px-3 py-1.5 text-xs sm:text-sm">
                    🔊 BGM + SFX: ON
                </button>
            </div>
        </header>

        <main class="flex-1 min-h-0 grid grid-cols-1 lg:grid-cols-12 gap-3 my-2 items-stretch">
            <!-- Borang Identiti Murid & Mula Misi -->
            <div class="lg:col-span-7 detective-panel p-3 sm:p-5 flex flex-col justify-between min-h-0 overflow-hidden">
                <div>
                    <div class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-md bg-sky-500/15 border border-sky-400/35 text-sky-300 text-xs sm:text-sm font-extrabold tracking-wide mb-1.5">
                        <span>🕵️‍♂️</span>
                        <span>UNIT SIASATAN KOORDINAT • MOD MALAM</span>
                    </div>
                    <h1 class="font-display text-2xl sm:text-4xl xl:text-5xl font-bold text-white leading-tight">
                        Escape Room : <span class="text-amber-400">Misi Menyelamatkan Diri</span>
                    </h1>
                    <p class="text-xs sm:text-base text-slate-200 mt-1.5 leading-snug">
                        Telusuri satah Cartes berkabus dengan objek kehidupan sebenar (rumah, sekolah, sungai, jambatan, hutan, kedai &amp; anjing liar) merentasi skala <span class="text-sky-300 font-bold">7×7</span>, <span class="text-amber-300 font-bold">14×14</span> dan <span class="text-emerald-300 font-bold">20×20</span>.
                    </p>
                </div>

                <div class="bg-slate-900/90 border border-slate-700/80 rounded-xl p-3 sm:p-4 my-2">
                    <div class="text-xs sm:text-sm font-extrabold uppercase tracking-wider text-amber-300 mb-2">
                        📋 Daftar Identiti Murid
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                        <div>
                            <label for="input-student-name" class="block text-xs sm:text-sm font-bold text-slate-200 mb-1">
                                Nama Murid
                            </label>
                            <input
                                type="text"
                                id="input-student-name"
                                maxlength="40"
                                placeholder="Contoh: Aiman Hakim"
                                autocomplete="name"
                                class="w-full px-3 py-2 rounded-lg bg-slate-950 border-2 border-slate-600 focus:border-amber-400 focus:outline-none text-sm sm:text-base font-bold text-white placeholder-slate-500"
                            >
                        </div>
                        <div>
                            <label for="input-student-class" class="block text-xs sm:text-sm font-bold text-slate-200 mb-1">
                                Kelas
                            </label>
                            <input
                                type="text"
                                id="input-student-class"
                                maxlength="24"
                                placeholder="Contoh: 2 Bestari"
                                class="w-full px-3 py-2 rounded-lg bg-slate-950 border-2 border-slate-600 focus:border-sky-400 focus:outline-none text-sm sm:text-base font-bold text-white placeholder-slate-500"
                            >
                        </div>
                    </div>
                    <p id="s1-validation-msg" class="text-xs sm:text-sm font-bold text-rose-400 mt-1.5 min-h-[18px]"></p>
                </div>

                <div class="flex items-center gap-2.5">
                    <button type="button" id="btn-start-mission" onclick="window.handleStartMissionClick && window.handleStartMissionClick(event)" class="btn-tactical btn-amber flex-1 py-2.5 sm:py-3 px-4 text-sm sm:text-lg">
                        <span>🚀</span>
                        <span>MULA MISI</span>
                    </button>
                    <button type="button" id="btn-quick-demo-fill" class="btn-tactical btn-slate py-2.5 sm:py-3 px-3.5 text-xs sm:text-sm">
                        Isi Contoh
                    </button>
                </div>
            </div>

            <!-- Pratinjau Peta Kehidupan Sebenar & Grid Samar -->
            <div class="lg:col-span-5 detective-panel p-3 sm:p-4 flex flex-col justify-between min-h-0 overflow-hidden">
                <div class="flex items-center justify-between text-xs sm:text-sm font-bold text-slate-200 mb-1.5">
                    <span>🗺️ Pratinjau Satah &amp; Objek Realistik</span>
                    <span class="text-emerald-400">3 Aras • 15 Soalan</span>
                </div>
                <div class="flex-1 min-h-0 rounded-xl overflow-hidden border border-slate-700/80 bg-[#050914] flex items-center justify-center">
                    <svg viewBox="0 0 360 190" class="w-full h-full object-contain" aria-hidden="true">
                        <defs>
                            <linearGradient id="introGrass" x1="0" y1="0" x2="1" y2="1">
                                <stop offset="0%" stop-color="#0d241c"/>
                                <stop offset="100%" stop-color="#07151a"/>
                            </linearGradient>
                            <linearGradient id="introRiver" x1="0" y1="0" x2="1" y2="0">
                                <stop offset="0%" stop-color="#0369a1"/>
                                <stop offset="100%" stop-color="#0284c7"/>
                            </linearGradient>
                        </defs>
                        <rect width="360" height="190" fill="url(#introGrass)"/>
                        <g stroke="rgba(226,232,240,0.11)" stroke-width="0.8">
                            <line x1="60" y1="0" x2="60" y2="190"/><line x1="120" y1="0" x2="120" y2="190"/>
                            <line x1="180" y1="0" x2="180" y2="190"/><line x1="240" y1="0" x2="240" y2="190"/>
                            <line x1="300" y1="0" x2="300" y2="190"/>
                            <line x1="0" y1="38" x2="360" y2="38"/><line x1="0" y1="76" x2="360" y2="76"/>
                            <line x1="0" y1="114" x2="360" y2="114"/><line x1="0" y1="152" x2="360" y2="152"/>
                        </g>
                        <line x1="180" y1="4" x2="180" y2="186" stroke="rgba(56,189,248,0.42)" stroke-width="1.3"/>
                        <line x1="4" y1="95" x2="356" y2="95" stroke="rgba(56,189,248,0.42)" stroke-width="1.3"/>
                        <path d="M 35 55 Q 130 55 180 95 T 325 145" fill="none" stroke="#334155" stroke-width="11" stroke-linecap="round"/>
                        <path d="M 35 55 Q 130 55 180 95 T 325 145" fill="none" stroke="#fbbf24" stroke-width="1.2" stroke-dasharray="5 5"/>
                        <path d="M 145 0 Q 160 95 135 190" fill="none" stroke="url(#introRiver)" stroke-width="18"/>
                        <rect x="133" y="88" width="28" height="14" rx="2" fill="#78350f" stroke="#fbbf24" stroke-width="1"/>
                        <rect x="24" y="28" width="44" height="28" rx="3" fill="#d97706" stroke="#060911" stroke-width="1.5"/>
                        <polygon points="20,28 46,14 72,28" fill="#b91c1c" stroke="#060911" stroke-width="1.5"/>
                        <text x="46" y="70" text-anchor="middle" fill="#f8fafc" font-size="11" font-weight="bold">Sekolah</text>
                        <rect x="282" y="122" width="42" height="26" rx="3" fill="#cbd5e1" stroke="#060911" stroke-width="1.5"/>
                        <polygon points="278,122 303,108 328,122" fill="#991b1b" stroke="#060911" stroke-width="1.5"/>
                        <text x="303" y="162" text-anchor="middle" fill="#fde68a" font-size="11" font-weight="bold">Rumah Selamat</text>
                        <rect x="234" y="42" width="4" height="10" fill="#78350f"/>
                        <circle cx="236" cy="36" r="10" fill="#15803d"/>
                        <circle cx="246" cy="40" r="8" fill="#166534"/>
                    </svg>
                </div>
                <div class="grid grid-cols-3 gap-2 mt-2 text-center">
                    <div class="bg-slate-900/90 border border-slate-700/70 rounded-lg py-1.5 px-2">
                        <div class="text-xs text-slate-400 font-bold">ARAS 1</div>
                        <div class="text-xs sm:text-sm font-extrabold text-sky-300">Grid 7×7</div>
                    </div>
                    <div class="bg-slate-900/90 border border-slate-700/70 rounded-lg py-1.5 px-2">
                        <div class="text-xs text-slate-400 font-bold">ARAS 2</div>
                        <div class="text-xs sm:text-sm font-extrabold text-amber-300">Grid 14×14</div>
                    </div>
                    <div class="bg-slate-900/90 border border-slate-700/70 rounded-lg py-1.5 px-2">
                        <div class="text-xs text-slate-400 font-bold">ARAS 3</div>
                        <div class="text-xs sm:text-sm font-extrabold text-emerald-300">Grid 20×20</div>
                    </div>
                </div>
            </div>
        </main>

        <footer class="flex items-center justify-between text-xs sm:text-sm text-slate-300 shrink-0">
            <span>SP 7.1: Jarak d = √[(x₂ − x₁)² + (y₂ − y₁)²] • Sukuan I–IV</span>
            <span>Perpuluhan: 2 tempat perpuluhan</span>
        </footer>
    </section>

    <!-- =====================================================================
         SKRIN 2: PILIH ARAS & PETA KESELURUHAN MISI
         ===================================================================== -->
    <section id="screen-2" class="screen-layer justify-between" aria-label="Pilih Aras dan Peta Keseluruhan">
        <header class="flex items-center justify-between gap-2 shrink-0">
            <div class="flex items-center gap-2 min-w-0">
                <button type="button" id="btn-s2-back" class="btn-tactical btn-slate px-3 py-1.5 text-xs sm:text-sm">
                    ← Skrin 1
                </button>
                <div class="truncate">
                    <span class="font-display text-base sm:text-lg font-bold text-amber-300">Pilih Peta &amp; Aras Misi</span>
                    <span id="s2-student-badge" class="hidden sm:inline-block ml-2 text-xs sm:text-sm text-sky-300 font-bold"></span>
                </div>
            </div>
            <div class="flex items-center gap-2 shrink-0">
                <button type="button" id="btn-s2-howto" class="btn-tactical btn-slate px-3 py-1.5 text-xs sm:text-sm">
                    📖 Cara Bermain
                </button>
                <button type="button" id="btn-s2-booklet" class="btn-tactical btn-amber px-3 py-1.5 text-xs sm:text-sm">
                    📰 Poster Booklet
                </button>
                <button type="button" id="btn-s2-audio" class="btn-tactical btn-cyan px-3 py-1.5 text-xs sm:text-sm">
                    🔊 BGM + SFX: ON
                </button>
            </div>
        </header>

        <main class="flex-1 min-h-0 grid grid-cols-1 lg:grid-cols-12 gap-3 my-2 items-stretch">
            <div class="lg:col-span-8 detective-panel p-2.5 flex flex-col min-h-0">
                <div class="map-viewport-box">
                    <canvas id="canvas-overview" class="coord-canvas"></canvas>
                </div>
            </div>

            <div class="lg:col-span-4 detective-panel p-3 sm:p-4 flex flex-col justify-between min-h-0">
                <div class="space-y-2">
                    <div class="text-xs sm:text-sm font-extrabold uppercase tracking-wider text-sky-300">
                        Pilih Aras Satah Untuk Ditinjau
                    </div>
                    <div class="grid grid-cols-3 gap-1.5">
                        <button type="button" id="pick-stage-0" class="stage-chip is-selected text-xs sm:text-sm">Aras 1 (7×7)</button>
                        <button type="button" id="pick-stage-1" class="stage-chip text-xs sm:text-sm">Aras 2 (14×14)</button>
                        <button type="button" id="pick-stage-2" class="stage-chip text-xs sm:text-sm">Aras 3 (20×20)</button>
                    </div>
                    <div id="s2-stage-desc" class="p-3 rounded-xl bg-slate-900/90 border border-slate-700/80 text-xs sm:text-sm text-slate-200 leading-snug">
                        <div class="font-extrabold text-amber-300 mb-0.5">Aras 1 (7×7): Sekolah, Rumah Ali &amp; Jambatan</div>
                        <div>Latihan sukuan I–IV, jarak asas dan koordinat negatif pada julat −3 hingga +3.</div>
                    </div>
                </div>

                <button type="button" id="btn-s2-next" class="btn-tactical btn-emerald w-full py-2.5 text-sm sm:text-base mt-2">
                    <span>Seterusnya: Formula &amp; Langkah →</span>
                </button>
            </div>
        </main>

        <footer class="flex items-center justify-between text-xs sm:text-sm text-slate-300 shrink-0">
            <span>Seret peta untuk menggerakkan pandangan satah</span>
            <span>Semua 3 aras tersedia untuk latihan berperingkat</span>
        </footer>
    </section>

    <!-- =====================================================================
         SKRIN 3: FORMULA & NOTA LANGKAH PENYELESAIAN (SP 7.1)
         ===================================================================== -->
    <section id="screen-3" class="screen-layer justify-between" aria-label="Formula dan Langkah Penyelesaian">
        <header class="flex items-center justify-between gap-2 shrink-0">
            <div class="flex items-center gap-2">
                <button type="button" id="btn-s3-back" class="btn-tactical btn-slate px-3 py-1.5 text-xs sm:text-sm">
                    ← Pilih Peta
                </button>
                <span class="font-display text-base sm:text-lg font-bold text-amber-300">
                    Formula &amp; Langkah Penyelesaian (SP 7.1)
                </span>
            </div>
            <button type="button" id="btn-s3-audio" class="btn-tactical btn-cyan px-3 py-1.5 text-xs sm:text-sm">
                🔊 BGM + SFX: ON
            </button>
        </header>

        <main class="flex-1 min-h-0 grid grid-cols-1 md:grid-cols-3 gap-2.5 my-2 items-stretch">
            <div class="paper-card p-3.5 flex flex-col justify-between min-h-0">
                <div>
                    <span class="inline-block px-2.5 py-0.5 rounded bg-amber-100 border border-amber-400 text-xs font-extrabold text-amber-900 mb-1">
                        1. FORMULA JARAK
                    </span>
                    <h2 class="font-display text-lg sm:text-xl font-bold text-slate-900">Jarak Dua Titik</h2>
                    <div class="mt-2 p-2.5 rounded-lg bg-slate-900 text-amber-300 font-extrabold text-sm sm:text-base text-center">
                        d = √[(x₂ − x₁)² + (y₂ − y₁)²]
                    </div>
                </div>
                <p class="text-xs sm:text-sm text-slate-700 font-semibold leading-snug mt-1.5">
                    Jawapan perpuluhan mesti ditulis tepat kepada <strong>2 tempat perpuluhan</strong> (contoh: <code>2.83</code>).
                </p>
            </div>

            <div class="paper-card p-3.5 flex flex-col justify-between min-h-0">
                <div>
                    <span class="inline-block px-2.5 py-0.5 rounded bg-sky-100 border border-sky-400 text-xs font-extrabold text-sky-900 mb-1">
                        2. SUKUAN &amp; KOORDINAT NEGATIF
                    </span>
                    <h2 class="font-display text-lg sm:text-xl font-bold text-slate-900">4 Sukuan (Lawan Jam)</h2>
                    <ul class="mt-1.5 space-y-1 text-xs sm:text-sm font-bold text-slate-800">
                        <li>• <strong>Sukuan I</strong>: (+, +) cth. (3, 4)</li>
                        <li>• <strong>Sukuan II</strong>: (−, +) cth. (−2, 5)</li>
                        <li>• <strong>Sukuan III</strong>: (−, −) cth. (−4, −3)</li>
                        <li>• <strong>Sukuan IV</strong>: (+, −) cth. (5, −2)</li>
                    </ul>
                </div>
                <p class="text-xs sm:text-sm text-slate-600 font-semibold mt-1">
                    Cari koordinat baharu `(x, y)` dengan mengemas kini x dan y mengikut arah gerakan &amp; sukuan.
                </p>
            </div>

            <div class="paper-card p-3.5 flex flex-col justify-between min-h-0">
                <div>
                    <span class="inline-block px-2.5 py-0.5 rounded bg-emerald-100 border border-emerald-500 text-xs font-extrabold text-emerald-900 mb-1">
                        3. BIMBINGAN TRY AGAIN!
                    </span>
                    <h2 class="font-display text-lg sm:text-xl font-bold text-slate-900">Bantuan Dua Tahap</h2>
                    <p class="text-xs sm:text-sm text-slate-700 font-semibold leading-snug mt-1.5">
                        <strong>Salah kali ke-1:</strong> Dipaparkan <em>cara penyelesaian sahaja</em> supaya anda berfikir dahulu.
                    </p>
                    <p class="text-xs sm:text-sm text-slate-700 font-semibold leading-snug mt-1">
                        <strong>Salah kali ke-2+:</strong> Dipaparkan <em>cara penyelesaian + jawapan penuh</em> untuk membantu anda meneruskan misi.
                    </p>
                </div>
                <div class="text-xs sm:text-sm font-extrabold text-emerald-800 bg-emerald-50 border border-emerald-300 rounded-lg px-2.5 py-1.5 text-center">
                    Kabus terbuka apabila jawapan disahkan!
                </div>
            </div>
        </main>

        <footer class="flex items-center justify-end shrink-0">
            <button type="button" id="btn-enter-gameplay" class="btn-tactical btn-amber px-6 py-2.5 text-sm sm:text-lg">
                <span>🕵️‍♂️ Masuk ke Satah Permainan →</span>
            </button>
        </footer>
    </section>

    <!-- =====================================================================
         SKRIN 4: PERMAINAN UTAMA (SATU SKRIN PENUH TANPA SCROLL)
         ===================================================================== -->
    <section id="screen-4" class="screen-layer justify-between" aria-label="Satah Koordinat Permainan">
        <header class="flex items-center justify-between gap-1.5 shrink-0 bg-slate-950/85 border border-slate-800 rounded-xl px-2.5 py-1.5">
            <div class="flex items-center gap-2 min-w-0">
                <span id="hud-stage-badge" class="px-2.5 py-0.5 rounded-md bg-amber-400 text-slate-950 text-xs sm:text-sm font-extrabold shrink-0">
                    Aras 1 (7×7)
                </span>
                <span id="hud-student-info" class="text-xs sm:text-sm font-extrabold text-sky-300 truncate">
                    Detektif
                </span>
                <span id="hud-q-progress" class="hidden sm:inline text-xs sm:text-sm font-bold text-slate-300 shrink-0">
                    Soalan 1/5
                </span>
            </div>

            <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
                <div class="px-2.5 py-0.5 rounded-md bg-slate-900 border border-slate-700 text-xs sm:text-sm font-extrabold text-emerald-300">
                    Skor: <span id="hud-score">0</span>
                </div>
                <div class="px-2.5 py-0.5 rounded-md bg-slate-900 border border-slate-700 text-xs sm:text-sm font-extrabold text-amber-300">
                    Pos: <span id="hud-pos">(0, 0)</span>
                </div>
                <button type="button" id="btn-hud-formula" class="btn-tactical btn-slate px-2.5 py-1 text-xs sm:text-sm">
                    📐 Formula
                </button>
                <button type="button" id="btn-hud-hint" class="btn-tactical btn-cyan px-2.5 py-1 text-xs sm:text-sm">
                    💡 Petunjuk
                </button>
                <button type="button" id="btn-hud-audio" class="btn-tactical btn-slate px-2.5 py-1 text-xs sm:text-sm">
                    🔊 ON
                </button>
            </div>
        </header>

        <main class="gameplay-shell my-1.5">
            <div class="map-column">
                <div class="map-viewport-box">
                    <canvas id="canvas-game" class="coord-canvas"></canvas>
                </div>

                <div class="compass-strip" role="group" aria-label="Kawalan Arah Kompas">
                    <button type="button" id="dir-forward" class="dir-btn py-1.5">
                        <span>⬆️</span><span>Depan</span>
                    </button>
                    <button type="button" id="dir-backward" class="dir-btn py-1.5">
                        <span>⬇️</span><span>Belakang</span>
                    </button>
                    <button type="button" id="dir-left" class="dir-btn py-1.5">
                        <span>⬅️</span><span>Kiri</span>
                    </button>
                    <button type="button" id="dir-right" class="dir-btn py-1.5">
                        <span>➡️</span><span>Kanan</span>
                    </button>
                    <button type="button" id="dir-center" class="dir-btn dir-center py-1.5">
                        <span>🎯</span><span>Pusat</span>
                    </button>
                </div>
            </div>

            <div class="dock-column">
                <div class="question-box detective-panel p-3 sm:p-3.5 flex-1 min-h-0 flex flex-col justify-between overflow-hidden">
                    <div class="flex items-center justify-between gap-2 mb-1">
                        <span id="q-type-tag" class="px-2.5 py-0.5 rounded bg-violet-500/20 border border-violet-400/40 text-violet-200 text-xs font-extrabold uppercase">
                            SUKUAN • KOORDINAT NEGATIF
                        </span>
                        <span id="q-target-label" class="text-xs sm:text-sm font-bold text-amber-300 truncate"></span>
                    </div>

                    <p id="q-prompt-text" class="text-sm sm:text-base font-bold text-white leading-snug">
                        Memuatkan soalan...
                    </p>

                    <div id="q-clue-box" class="hidden mt-1.5 p-2 rounded-lg bg-sky-950/90 border border-sky-400/50 text-xs sm:text-sm font-semibold text-sky-200 leading-snug"></div>
                </div>

                <div class="answer-controls-box detective-panel p-2.5 sm:p-3 shrink-0">
                    <label for="answer-input" class="block text-xs sm:text-sm font-extrabold text-slate-200 mb-1">
                        Jawapan Anda:
                    </label>
                    <div class="flex gap-2">
                        <input
                            type="text"
                            id="answer-input"
                            placeholder="Contoh: 2.83 atau (-2, 2) atau Sukuan II"
                            autocomplete="off"
                            class="flex-1 min-w-0 px-3 py-2 rounded-lg bg-slate-950 border-2 border-slate-600 focus:border-amber-400 focus:outline-none text-sm sm:text-base font-extrabold text-white placeholder-slate-500"
                        >
                        <button type="button" id="btn-submit-answer" class="btn-tactical btn-emerald px-4 py-2 text-sm sm:text-base shrink-0">
                            Semak
                        </button>
                    </div>
                </div>
            </div>
        </main>

        <footer class="flex items-center justify-between text-xs sm:text-sm text-slate-300 shrink-0 px-0.5">
            <span class="truncate">Kekunci: Anak Panah / WASD gerak satah • Enter semak jawapan</span>
            <span id="hud-attempt-status" class="text-amber-300 font-bold shrink-0 ml-2">Salah pada soalan ini: 0</span>
        </footer>
    </section>

    <!-- =====================================================================
         SKRIN 5: RUMUSAN TAMAT MISI
         ===================================================================== -->
    <section id="screen-5" class="screen-layer justify-center items-center" aria-label="Rumusan Misi">
        <div class="detective-panel max-w-xl w-full p-5 sm:p-6 text-center space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-500/20 border border-emerald-400/40 text-emerald-300 text-xs sm:text-sm font-extrabold">
                <span>🏆</span>
                <span>MISI SELESAI • KAWASAN SELAMAT DICAPAI</span>
            </div>

            <h2 class="font-display text-2xl sm:text-4xl font-bold text-white">
                Tahniah, <span id="summary-student-name" class="text-amber-400">Detektif</span>!
            </h2>
            <p id="summary-student-class" class="text-sm sm:text-base font-bold text-sky-300"></p>

            <div class="grid grid-cols-3 gap-2.5">
                <div class="bg-slate-900 border border-slate-700 rounded-xl p-3">
                    <div class="text-xs text-slate-400 font-bold">SKOR AKHIR</div>
                    <div id="summary-score" class="font-display text-2xl sm:text-3xl font-bold text-emerald-400 mt-0.5">0</div>
                </div>
                <div class="bg-slate-900 border border-slate-700 rounded-xl p-3">
                    <div class="text-xs text-slate-400 font-bold">ARAS TAMAT</div>
                    <div class="font-display text-2xl sm:text-3xl font-bold text-amber-400 mt-0.5">3 / 3</div>
                </div>
                <div class="bg-slate-900 border border-slate-700 rounded-xl p-3">
                    <div class="text-xs text-slate-400 font-bold">TOPIK</div>
                    <div class="text-xs sm:text-base font-extrabold text-sky-300 mt-1.5">SP 7.1 &amp; Sukuan</div>
                </div>
            </div>
            <p id="summary-sheet-status" class="text-xs sm:text-sm font-bold text-emerald-300"></p>

            <div class="flex flex-col sm:flex-row gap-2.5 pt-1">
                <button type="button" id="btn-replay-same" class="btn-tactical btn-amber flex-1 py-2.5 text-sm sm:text-base">
                    🔄 Main Semula Misi
                </button>
                <button type="button" id="btn-back-home" class="btn-tactical btn-cyan flex-1 py-2.5 text-sm sm:text-base">
                    👤 Tukar Murid / Halaman Utama
                </button>
            </div>
        </div>
    </section>

    <!-- =====================================================================
         MODAL 1: CARA BERMAIN (KAD VISUAL RINGKAS)
         ===================================================================== -->
    <div id="modal-howto" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="howto-title">
        <div class="modal-card">
            <div class="flex items-center justify-between mb-2">
                <h2 id="howto-title" class="font-display text-lg sm:text-xl font-bold text-slate-900">
                    📖 Cara Bermain Misi Detektif
                </h2>
                <button type="button" id="btn-close-howto" class="btn-tactical btn-slate px-2.5 py-1 text-xs sm:text-sm">
                    ✕ Tutup
                </button>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-xs sm:text-sm font-semibold text-slate-800 leading-snug">
                <div class="p-2.5 rounded-xl bg-amber-50 border border-amber-300">
                    <div class="text-lg mb-0.5">🧭</div>
                    <strong>Gerak &amp; Pantau Peta:</strong> Tekan Depan, Belakang, Kiri, Kanan, Pusat atau seret peta untuk baca koordinat &amp; mercu tanda.
                </div>
                <div class="p-2.5 rounded-xl bg-sky-50 border border-sky-300">
                    <div class="text-lg mb-0.5">🌫️</div>
                    <strong>Buka Kabus Misteri:</strong> Jawab soalan jarak (2 t.p.), sukuan atau koordinat baharu untuk membuka kabus di lokasi sasaran.
                </div>
                <div class="p-2.5 rounded-xl bg-emerald-50 border border-emerald-300">
                    <div class="text-lg mb-0.5">1️⃣</div>
                    <strong>Salah Kali Pertama:</strong> Modal <em>Try again!</em> menunjukkan <em>cara penyelesaian sahaja</em> agar anda cuba dahulu.
                </div>
                <div class="p-2.5 rounded-xl bg-rose-50 border border-rose-300">
                    <div class="text-lg mb-0.5">2️⃣</div>
                    <strong>Salah Kali Kedua+:</strong> Modal menunjukkan <em>cara penyelesaian + jawapan penuh</em> supaya anda dapat terus maju.
                </div>
            </div>
        </div>
    </div>

    <!-- =====================================================================
         MODAL 1B: POSTER / BOOKLET PANDUAN CARA BERMAIN (GAYA BROSUR LIPAT)
         ===================================================================== -->
    <div id="modal-booklet" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="booklet-title">
        <div class="modal-card max-w-4xl bg-slate-950 text-slate-100 border-sky-400/60">
            <div class="flex flex-wrap items-center justify-between gap-2 pb-2.5 border-b border-slate-800">
                <div>
                    <span class="inline-block px-2.5 py-0.5 rounded-full bg-amber-400/20 border border-amber-400/50 text-amber-300 text-[11px] font-extrabold uppercase">
                        Poster &amp; Booklet Panduan • Bab 7 (SP 7.1)
                    </span>
                    <h2 id="booklet-title" class="font-display text-lg sm:text-2xl font-bold text-white mt-0.5">
                        Escape Room : Misi Menyelamatkan Diri
                    </h2>
                </div>
                <div class="flex items-center gap-1.5">
                    <button type="button" id="booklet-tab-poster" class="btn-tactical btn-amber px-2.5 py-1 text-xs">
                        Poster Penuh
                    </button>
                    <button type="button" id="booklet-tab-fold1" class="btn-tactical btn-slate px-2.5 py-1 text-xs">
                        Hlm 1: Misi &amp; Satah
                    </button>
                    <button type="button" id="booklet-tab-fold2" class="btn-tactical btn-slate px-2.5 py-1 text-xs">
                        Hlm 2: Sukuan &amp; Jarak
                    </button>
                    <button type="button" id="btn-close-booklet" class="btn-tactical btn-rose px-2.5 py-1 text-xs">
                        ✕ Tutup
                    </button>
                </div>
            </div>

            <!-- Panel Poster 3-Panel Gaya Brosur/Booklet -->
            <div id="booklet-panel-poster" class="grid grid-cols-1 md:grid-cols-3 gap-2.5 mt-3 text-xs sm:text-sm">
                <div class="rounded-xl bg-gradient-to-b from-slate-900 to-slate-900/80 border-2 border-amber-400/50 p-3 flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between text-amber-300 font-extrabold text-xs mb-1">
                            <span>PANEL 01 • PERSIAPAN</span>
                            <span>🕵️‍♂️</span>
                        </div>
                        <h3 class="font-display text-base sm:text-lg font-bold text-white mb-1.5">
                            Daftar &amp; Pilih Satah
                        </h3>
                        <ul class="space-y-1.5 text-slate-200 font-semibold leading-snug">
                            <li><strong>1. Nama &amp; Kelas:</strong> Isi identiti murid pada Skrin 1 lalu tekan <em>Mula Misi</em>.</li>
                            <li><strong>2. Pilih Aras:</strong> Tinjau peta <strong>7×7</strong>, <strong>14×14</strong> atau <strong>20×20</strong> pada Skrin 2.</li>
                            <li><strong>3. Kawalan Peta:</strong> Seret kanvas atau guna <em>Depan, Belakang, Kiri, Kanan, Pusat</em> / WASD.</li>
                        </ul>
                    </div>
                    <div class="mt-2.5 pt-2 border-t border-slate-800 text-[11px] font-extrabold text-sky-300">
                        Kabus terbuka apabila jawapan disahkan!
                    </div>
                </div>

                <div class="rounded-xl bg-gradient-to-b from-slate-900 to-slate-900/80 border-2 border-sky-400/50 p-3 flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between text-sky-300 font-extrabold text-xs mb-1">
                            <span>PANEL 02 • KEMAHIRAN BAB 7</span>
                            <span>🧭</span>
                        </div>
                        <h3 class="font-display text-base sm:text-lg font-bold text-white mb-1.5">
                            4 Sukuan &amp; Jarak SP 7.1
                        </h3>
                        <div class="p-2 rounded-lg bg-slate-950 border border-amber-400/40 text-amber-300 font-extrabold text-center text-xs sm:text-sm mb-1.5">
                            d = √[(x₂ − x₁)² + (y₂ − y₁)²]
                        </div>
                        <ul class="space-y-1 text-slate-200 font-semibold text-xs leading-snug">
                            <li>• <strong>Sukuan I</strong> (+,+) • <strong>Sukuan II</strong> (−,+)</li>
                            <li>• <strong>Sukuan III</strong> (−,−) • <strong>Sukuan IV</strong> (+,−)</li>
                            <li>• <strong>Jarak:</strong> Tulis <strong>2 tempat perpuluhan</strong> (cth: <code>2.83</code>).</li>
                        </ul>
                    </div>
                    <div class="mt-2.5 pt-2 border-t border-slate-800 text-[11px] font-extrabold text-amber-300">
                        Koordinat baharu (x, y) termasuk nilai negatif.
                    </div>
                </div>

                <div class="rounded-xl bg-gradient-to-b from-slate-900 to-slate-900/80 border-2 border-emerald-400/50 p-3 flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between text-emerald-300 font-extrabold text-xs mb-1">
                            <span>PANEL 03 • STRATEGI MENANG</span>
                            <span>🏆</span>
                        </div>
                        <h3 class="font-display text-base sm:text-lg font-bold text-white mb-1.5">
                            Bantuan 2 Tahap &amp; Audio
                        </h3>
                        <ul class="space-y-1.5 text-slate-200 font-semibold leading-snug">
                            <li><strong>Salah Kali ke-1:</strong> Keluar <em>cara penyelesaian sahaja</em> supaya anda cuba fikir dahulu.</li>
                            <li><strong>Salah Kali ke-2+:</strong> Keluar <em>cara penyelesaian + jawapan penuh</em> untuk membantu anda maju.</li>
                            <li><strong>BGM + SFX:</strong> Kawal muzik latar &amp; kesan bunyi bila-bila masa.</li>
                        </ul>
                    </div>
                    <div class="mt-2.5 pt-2 border-t border-slate-800 text-[11px] font-extrabold text-emerald-300">
                        Tamatkan 3 aras untuk capai Rumah Selamat!
                    </div>
                </div>
            </div>

            <!-- Helaian Booklet 1: Misi & Kawalan Satah -->
            <div id="booklet-panel-fold1" class="hidden grid-cols-1 sm:grid-cols-2 gap-3 mt-3 text-xs sm:text-sm">
                <div class="rounded-xl bg-slate-900 border border-slate-700 p-3.5 space-y-2">
                    <div class="text-amber-300 font-extrabold text-xs uppercase">Booklet • Bahagian A</div>
                    <h3 class="font-display text-lg font-bold text-white">Aliran 5 Skrin Misi</h3>
                    <p class="text-slate-200 font-semibold leading-relaxed">
                        1. Daftar <strong>Nama &amp; Kelas</strong> di Halaman Utama.<br>
                        2. Pilih &amp; tinjau satah <strong>7×7</strong>, <strong>14×14</strong>, atau <strong>20×20</strong>.<br>
                        3. Semak formula &amp; langkah penyelesaian SP 7.1.<br>
                        4. Jawab soalan sambil menggerakkan pandangan peta.<br>
                        5. Capai rumusan skor akhir di Skrin 5.
                    </p>
                </div>
                <div class="rounded-xl bg-slate-900 border border-slate-700 p-3.5 space-y-2">
                    <div class="text-sky-300 font-extrabold text-xs uppercase">Booklet • Bahagian B</div>
                    <h3 class="font-display text-lg font-bold text-white">Objek Realistik &amp; Kabus</h3>
                    <p class="text-slate-200 font-semibold leading-relaxed">
                        Peta memaparkan sekolah, rumah, sungai &amp; jambatan, kedai runcit, pokok hutan dan tanda amaran anjing liar di atas grid Cartes samar yang dilindungi kabus misteri sehingga lokasi disahkan.
                    </p>
                </div>
            </div>

            <!-- Helaian Booklet 2: 4 Sukuan & Formula Jarak -->
            <div id="booklet-panel-fold2" class="hidden grid-cols-1 sm:grid-cols-2 gap-3 mt-3 text-xs sm:text-sm">
                <div class="rounded-xl bg-slate-900 border border-slate-700 p-3.5 space-y-2">
                    <div class="text-emerald-300 font-extrabold text-xs uppercase">Booklet • Bahagian C</div>
                    <h3 class="font-display text-lg font-bold text-white">Peta 4 Sukuan (Lawan Jam)</h3>
                    <div class="grid grid-cols-2 gap-2 font-extrabold text-xs">
                        <div class="p-2 rounded bg-slate-950 border border-sky-500/40 text-sky-200">Sukuan II (−, +)<br><span class="text-slate-400 font-semibold">Kiri atas • cth (-2, 5)</span></div>
                        <div class="p-2 rounded bg-slate-950 border border-emerald-500/40 text-emerald-200">Sukuan I (+, +)<br><span class="text-slate-400 font-semibold">Kanan atas • cth (3, 4)</span></div>
                        <div class="p-2 rounded bg-slate-950 border border-amber-500/40 text-amber-200">Sukuan III (−, −)<br><span class="text-slate-400 font-semibold">Kiri bawah • cth (-4, -3)</span></div>
                        <div class="p-2 rounded bg-slate-950 border border-rose-500/40 text-rose-200">Sukuan IV (+, −)<br><span class="text-slate-400 font-semibold">Kanan bawah • cth (5, -2)</span></div>
                    </div>
                </div>
                <div class="rounded-xl bg-slate-900 border border-slate-700 p-3.5 space-y-2">
                    <div class="text-amber-300 font-extrabold text-xs uppercase">Booklet • Bahagian D</div>
                    <h3 class="font-display text-lg font-bold text-white">Tips Jawapan Tepat</h3>
                    <p class="text-slate-200 font-semibold leading-relaxed">
                        • Jarak perpuluhan: bundarkan tepat kepada <strong>2 tempat perpuluhan</strong> (contoh: <code>7.81</code>).<br>
                        • Koordinat baharu: tulis sebagai <code>(x, y)</code> dengan tanda negatif jika berkaitan.<br>
                        • Sukuan: boleh tulis <code>Sukuan II</code> atau <code>II</code>.
                    </p>
                </div>
            </div>
        </div>
    </div>

    <!-- =====================================================================
         MODAL 2: RUJUKAN FORMULA PANTAS
         ===================================================================== -->
    <div id="modal-formula" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="formula-modal-title">
        <div class="modal-card">
            <div class="flex items-center justify-between mb-2">
                <h2 id="formula-modal-title" class="font-display text-lg sm:text-xl font-bold text-slate-900">
                    📐 Rujukan Formula Bab 7 (SP 7.1)
                </h2>
                <button type="button" id="btn-close-formula" class="btn-tactical btn-slate px-2.5 py-1 text-xs sm:text-sm">
                    ✕ Tutup
                </button>
            </div>
            <div class="space-y-2 text-sm sm:text-base font-bold text-slate-800">
                <div class="p-3 rounded-xl bg-slate-900 text-amber-300 text-center">
                    d = √[ (x₂ − x₁)² + (y₂ − y₁)² ]
                </div>
                <p class="text-slate-700 font-semibold text-xs sm:text-sm">
                    • Nilai perpuluhan mesti ditulis dengan tepat <strong>2 tempat perpuluhan</strong> (contoh: <code>7.21</code>).
                </p>
                <p class="text-slate-700 font-semibold text-xs sm:text-sm">
                    • Koordinat ditulis sebagai <code>(x, y)</code> termasuk nilai negatif.
                </p>
                <p class="text-slate-700 font-semibold text-xs sm:text-sm">
                    • Sukuan (Lawan Jam): <strong>Sukuan I</strong> (+,+), <strong>Sukuan II</strong> (−,+), <strong>Sukuan III</strong> (−,−), <strong>Sukuan IV</strong> (+,−).
                </p>
            </div>
        </div>
    </div>

    <!-- =====================================================================
         MODAL 3: TRY AGAIN! (DUA TAHAP: 1ST = CARA SAHAJA, 2ND+ = CARA + JAWAPAN)
         ===================================================================== -->
    <div id="modal-try-again" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="try-again-title">
        <div class="modal-card">
            <div class="flex items-center justify-between gap-2 mb-1.5">
                <span id="try-again-badge" class="px-2.5 py-0.5 rounded-full bg-rose-100 border border-rose-400 text-rose-900 text-xs font-extrabold">
                    PERCUBAAN PERTAMA • CARA PENYELESAIAN SAHAJA
                </span>
                <span id="try-again-count" class="text-xs sm:text-sm font-extrabold text-slate-600"></span>
            </div>

            <h2 id="try-again-title" class="font-display text-lg sm:text-2xl font-bold text-rose-700">
                Try again! — Semak Langkah Anda
            </h2>
            <p id="try-again-lead" class="text-xs sm:text-base font-bold text-slate-700 mt-0.5 mb-2.5">
                Ikuti langkah penyelesaian di bawah dahulu untuk mencuba sekali lagi:
            </p>

            <div id="try-again-steps" class="p-3 rounded-xl bg-amber-50 border-2 border-slate-900 text-xs sm:text-base font-bold text-slate-900 leading-relaxed mb-2.5"></div>

            <div id="try-again-answer-box" class="hidden p-3 rounded-xl bg-emerald-50 border-2 border-emerald-700 text-xs sm:text-base font-extrabold text-emerald-950 leading-snug mb-3"></div>

            <div class="flex flex-col sm:flex-row gap-2">
                <button type="button" id="btn-try-again-retry" class="btn-tactical btn-rose flex-1 py-2 text-xs sm:text-base">
                    Cuba Lagi →
                </button>
                <button type="button" id="btn-try-again-continue" class="hidden btn-tactical btn-emerald flex-1 py-2 text-xs sm:text-base">
                    Faham &amp; Teruskan Misi →
                </button>
            </div>
        </div>
    </div>

    <!-- =====================================================================
         MODAL 4: JAWAPAN TEPAT & PENERANGAN RINGKAS
         ===================================================================== -->
    <div id="modal-correct" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="correct-title">
        <div class="modal-card">
            <span class="inline-block px-2.5 py-0.5 rounded-full bg-emerald-100 border border-emerald-500 text-xs font-extrabold text-emerald-900 mb-1">
                ✓ LOKASI DISAHKAN • KABUS TERBUKA
            </span>
            <h2 id="correct-title" class="font-display text-lg sm:text-2xl font-bold text-emerald-800">
                Hebat! Laluan Selamat Dikesan
            </h2>
            <p id="correct-explanation" class="text-xs sm:text-base font-bold text-slate-800 bg-slate-100 border border-slate-300 rounded-xl p-3 my-2.5 leading-relaxed"></p>
            <button type="button" id="btn-next-step" class="btn-tactical btn-emerald w-full py-2.5 text-sm sm:text-base">
                Teruskan ke Lokasi Seterusnya →
            </button>
        </div>
    </div>

    <script>
        /* =====================================================================
           1. ENJIN BUNYI WEB AUDIO API (BGM MISTERI DETEKTIF + SFX BERASINGAN)
           ===================================================================== */
        const SoundSystem = {
            ctx: null,
            master: null,
            bgmBus: null,
            sfxBus: null,
            enabled: true,
            bgmTimer: null,
            tick: 0,

            init() {
                try {
                    if (!this.ctx) {
                        const AudioContext = window.AudioContext || window.webkitAudioContext;
                        if (!AudioContext) return;
                        this.ctx = new AudioContext();

                        this.master = this.ctx.createGain();
                        this.master.gain.value = 0.85;
                        this.master.connect(this.ctx.destination);

                        this.bgmBus = this.ctx.createGain();
                        this.bgmBus.gain.value = 0.25;
                        this.bgmBus.connect(this.master);

                        this.sfxBus = this.ctx.createGain();
                        this.sfxBus.gain.value = 0.9;
                        this.sfxBus.connect(this.master);
                    }
                    if (this.ctx && this.ctx.state === "suspended" && typeof this.ctx.resume === "function") {
                        this.ctx.resume().catch(() => {});
                    }
                    if (this.enabled) {
                        this.startBgm();
                    }
                } catch (_) {}
            },

            tone(bus, freq, endFreq, dur, type, peak, delay, filterCutoff) {
                try {
                    if (!this.enabled || !this.ctx || !bus || this.ctx.state !== "running") return;
                    const t0 = this.ctx.currentTime + (delay || 0);
                    const osc = this.ctx.createOscillator();
                    const g = this.ctx.createGain();
                    osc.type = type || "triangle";
                    osc.frequency.setValueAtTime(freq, t0);
                    if (endFreq && endFreq !== freq) {
                        osc.frequency.exponentialRampToValueAtTime(Math.max(36, endFreq), t0 + dur);
                    }

                    g.gain.setValueAtTime(0.0001, t0);
                    g.gain.linearRampToValueAtTime(peak, t0 + 0.014);
                    g.gain.exponentialRampToValueAtTime(0.0001, t0 + dur);

                    if (filterCutoff) {
                        const filter = this.ctx.createBiquadFilter();
                        filter.type = "lowpass";
                        filter.frequency.setValueAtTime(filterCutoff, t0);
                        osc.connect(filter);
                        filter.connect(g);
                    } else {
                        osc.connect(g);
                    }
                    g.connect(bus);
                    osc.start(t0);
                    osc.stop(t0 + dur + 0.02);
                } catch (_) {}
            },

            startBgm() {
                try {
                    if (!this.enabled || this.bgmTimer) return;
                    const bassSeq = [
                        146.83, 0, 146.83, 196.00,
                        174.61, 0, 174.61, 220.00,
                        130.81, 0, 130.81, 196.00,
                        164.81, 0, 220.00, 196.00
                    ];
                    const leadSeq = [
                        587.33, 0, 698.46, 880.00,
                        783.99, 0, 659.25, 587.33,
                        523.25, 0, 659.25, 783.99,
                        698.46, 587.33, 523.25, 440.00
                    ];

                    this.bgmTimer = setInterval(() => {
                        try {
                            if (!this.enabled || !this.ctx || this.ctx.state !== "running") return;
                            const inGame = document.getElementById("screen-4")?.classList.contains("is-active");
                            const i = this.tick % 16;

                            if (bassSeq[i] > 0) {
                                this.tone(this.bgmBus, bassSeq[i], null, 0.24, "triangle", inGame ? 0.22 : 0.14, 0, 760);
                            }
                            if (leadSeq[i] > 0) {
                                const mult = inGame ? 1.0 : 0.94;
                                this.tone(this.bgmBus, leadSeq[i] * mult, null, 0.22, "sine", inGame ? 0.12 : 0.08, 0.02, 2200);
                            }
                            if (i % 2 === 0) {
                                this.tone(this.bgmBus, i % 4 === 0 ? 1420 : 1060, null, 0.04, "square", inGame ? 0.03 : 0.018, 0, 3000);
                            }
                            this.tick++;
                        } catch (_) {}
                    }, 260);
                } catch (_) {}
            },

            stopBgm() {
                try {
                    if (this.bgmTimer) {
                        clearInterval(this.bgmTimer);
                        this.bgmTimer = null;
                    }
                } catch (_) {}
            },

            syncButtons() {
                try {
                    const fullText = this.enabled ? "🔊 BGM + SFX: ON" : "🔇 Bisukan (OFF)";
                    const shortText = this.enabled ? "🔊 ON" : "🔇 OFF";
                    ["btn-s1-audio", "btn-s2-audio", "btn-s3-audio"].forEach((id) => {
                        const el = document.getElementById(id);
                        if (el) el.textContent = fullText;
                    });
                    const hudAudio = document.getElementById("btn-hud-audio");
                    if (hudAudio) hudAudio.textContent = shortText;
                } catch (_) {}
            },

            toggle() {
                try {
                    this.enabled = !this.enabled;
                    this.syncButtons();
                    if (this.enabled) {
                        this.init();
                        this.sfxClick(760);
                    } else {
                        this.stopBgm();
                    }
                } catch (_) {}
            },

            sfxClick(freq = 660) {
                try {
                    this.tone(this.sfxBus, freq, freq * 1.25, 0.07, "triangle", 0.2, 0);
                    this.tone(this.sfxBus, freq * 1.5, freq * 1.7, 0.05, "sine", 0.1, 0.025);
                } catch (_) {}
            },

            sfxStep() {
                try {
                    this.tone(this.sfxBus, 230, 350, 0.06, "triangle", 0.15, 0);
                } catch (_) {}
            },

            sfxReveal() {
                try {
                    this.tone(this.sfxBus, 440, 880, 0.22, "sine", 0.14, 0);
                } catch (_) {}
            },

            sfxCorrect() {
                try {
                    [523.25, 659.25, 783.99, 1046.50].forEach((f, idx) => {
                        this.tone(this.sfxBus, f, f * 1.02, 0.24, "triangle", 0.24, idx * 0.075);
                    });
                } catch (_) {}
            },

            sfxWrong(attemptNo) {
                try {
                    if (attemptNo === 1) {
                        this.tone(this.sfxBus, 293.66, 220.00, 0.18, "sawtooth", 0.15, 0);
                        this.tone(this.sfxBus, 220.00, 174.61, 0.22, "triangle", 0.17, 0.14);
                    } else {
                        this.tone(this.sfxBus, 246.94, 185.00, 0.18, "sawtooth", 0.17, 0);
                        this.tone(this.sfxBus, 196.00, 146.83, 0.22, "triangle", 0.19, 0.14);
                        this.tone(this.sfxBus, 329.63, 440.00, 0.22, "sine", 0.14, 0.30);
                    }
                } catch (_) {}
            },

            sfxStageClear() {
                try {
                    [440, 554.37, 659.25, 880, 1108.73].forEach((f, idx) => {
                        this.tone(this.sfxBus, f, f, 0.28, "triangle", 0.24, idx * 0.08);
                    });
                } catch (_) {}
            }
        };

        /* =====================================================================
           2. DATA MISI 3 ARAS (7x7, 14x14, 20x20) & 15 SOALAN PELBAGAI SP 7.1
           ===================================================================== */
        const STAGES = [
            {
                level: 1,
                title: "Aras 1 (7×7)",
                radius: 3,
                descTitle: "Aras 1 (7×7): Sekolah, Rumah Ali & Jambatan",
                descBody: "Latihan 4 sukuan (lawan jam), jarak asas dan koordinat negatif pada julat −3 hingga +3.",
                landmarks: [
                    { name: "Sekolah", x: -2, y: 2, kind: "school" },
                    { name: "Rumah Ali", x: -2, y: -2, kind: "house" },
                    { name: "Sungai & Jambatan", x: 0, y: 1, kind: "bridge" },
                    { name: "Kedai Runcit", x: 2, y: -1, kind: "shop" },
                    { name: "Anjing Liar", x: 1, y: -2, kind: "dog" },
                    { name: "Pos Selamat", x: 2, y: 2, kind: "safehouse" }
                ],
                questions: [
                    {
                        pos: [-2, 2],
                        type: "quadrant",
                        tag: "SUKUAN • KOORDINAT NEGATIF",
                        targetLabel: "Sekolah (-2, 2)",
                        prompt: "Detektif berada di Sekolah pada koordinat (-2, 2). Berada di sukuan manakah koordinat ini?",
                        clue: "Corak tanda ialah (-, +): x negatif (-2) dan y positif (+2).",
                        steps: "1. Perhatikan tanda x = −2 (negatif, di kiri paksi-y).<br>2. Perhatikan tanda y = +2 (positif, di atas paksi-x).<br>3. Mengikut susunan lawan jam, tanda (−, +) ialah Sukuan II.",
                        explain: "Koordinat (-2, 2) mempunyai tanda (−, +) [x < 0, y > 0], maka ia berada pada Sukuan II.",
                        ans: ["sukuanii", "ii", "2", "sukuan2"]
                    },
                    {
                        pos: [-2, -2],
                        type: "distance",
                        tag: "JARAK SP 7.1 • 2 T.P.",
                        targetLabel: "Sekolah (-2, 2) ke Rumah Ali (-2, -2)",
                        prompt: "Hitung jarak lurus dari Sekolah (-2, 2) ke Rumah Ali (-2, -2) (tulis 2 tempat perpuluhan jika perpuluhan).",
                        clue: "x₁ = -2, y₁ = 2 dan x₂ = -2, y₂ = -2.",
                        steps: "1. Guna d = √[(x₂ − x₁)² + (y₂ − y₁)²].<br>2. Bezakan x: (−2 − (−2)) = 0; bezakan y: (−2 − 2) = −4.<br>3. Kuasa duakan dan punca kuasakan untuk mendapat jarak positif.",
                        explain: "Jarak dari (-2, 2) ke (-2, -2) ialah 4.00 unit (atau 4).",
                        ans: ["4", "4.00"]
                    },
                    {
                        pos: [2, -1],
                        type: "coord",
                        tag: "KOORDINAT BAHARU • SUKUAN IV",
                        targetLabel: "Gerak ke Sukuan IV (+, -)",
                        prompt: "Dari Rumah Ali (-2, -2), detektif bergerak 4 unit ke kanan dan 1 unit ke atas ke kawasan Sukuan IV (+, -). Apakah koordinat baharu itu?",
                        clue: "x baharu = -2 + 4 (positif) dan y baharu = -2 + 1 (negatif).",
                        steps: "1. Tambah 4 kepada x: −2 + 4 = +2 (positif).<br>2. Tambah 1 kepada y: −2 + 1 = −1 (negatif).<br>3. Semak koordinat (2, -1) sepadan dengan Sukuan IV (+, −).",
                        explain: "Koordinat baharu ialah (2, -1) yang mempunyai tanda (+, −) pada Sukuan IV.",
                        ans: ["(2,-1)", "2,-1"]
                    },
                    {
                        pos: [0, 1],
                        type: "distance",
                        tag: "JARAK SP 7.1 • 2 T.P.",
                        targetLabel: "Kedai (2, -1) ke Jambatan (0, 1)",
                        prompt: "Hitung jarak dari Kedai Runcit (2, -1) ke Sungai & Jambatan (0, 1) (bundarkan 2 tempat perpuluhan).",
                        clue: "Cari beza x dan beza y antara (2, -1) dan (0, 1).",
                        steps: "1. Kira Δx = 0 − 2 dan Δy = 1 − (−1).<br>2. Gantikan ke dalam √[(Δx)² + (Δy)²].<br>3. Tekan punca kuasa dua dan bundarkan kepada 2 tempat perpuluhan.",
                        explain: "Jarak = √[(0 − 2)² + (1 − (−1))²] = √[4 + 4] = √8 = 2.83 unit.",
                        ans: ["2.83"]
                    },
                    {
                        pos: [2, 2],
                        type: "quadrant",
                        tag: "SUKUAN • POS SELAMAT",
                        targetLabel: "Pos Selamat (2, 2)",
                        prompt: "Pos Selamat terletak pada koordinat (2, 2). Apakah sukuan bagi titik ini?",
                        clue: "Corak tanda ialah (+, +): x positif (+2) dan y positif (+2).",
                        steps: "1. Semak x = +2 (positif, kanan paksi-y).<br>2. Semak y = +2 (positif, atas paksi-x).<br>3. Tanda (+, +) ialah Sukuan I.",
                        explain: "Titik (2, 2) mempunyai tanda (+, +) [x > 0, y > 0], jadi ia berada pada Sukuan I.",
                        ans: ["sukuani", "i", "1", "sukuan1"]
                    }
                ]
            },
            {
                level: 2,
                title: "Aras 2 (14×14)",
                radius: 7,
                descTitle: "Aras 2 (14×14): Jambatan, Hutan Pinus & Kedai",
                descBody: "Tentukan koordinat baharu mengikut sukuan (lawan jam), jarak 2 tempat perpuluhan dan rupa bumi lebih luas.",
                landmarks: [
                    { name: "Sekolah", x: -6, y: 5, kind: "school" },
                    { name: "Sungai & Jambatan", x: -2, y: 1, kind: "bridge" },
                    { name: "Hutan Pinus", x: -5, y: -4, kind: "forest" },
                    { name: "Anjing Liar", x: 1, y: -4, kind: "dog" },
                    { name: "Kedai Runcit", x: 4, y: -3, kind: "shop" },
                    { name: "Rumah Selamat", x: 6, y: 4, kind: "safehouse" }
                ],
                questions: [
                    {
                        pos: [-6, 5],
                        type: "distance",
                        tag: "JARAK SP 7.1 • 2 T.P.",
                        targetLabel: "Asal (0, 0) ke Sekolah (-6, 5)",
                        prompt: "Hitung jarak dari titik asal (0, 0) ke Sekolah (-6, 5) (2 tempat perpuluhan).",
                        clue: "Gunakan d = √[(-6 − 0)² + (5 − 0)²].",
                        steps: "1. Kuasa duakan (−6)² dan (5)².<br>2. Jumlahkan kedua-dua nilai kuasa dua tersebut.<br>3. Cari punca kuasa dua dan bundarkan kepada 2 tempat perpuluhan.",
                        explain: "d = √[36 + 25] = √61 = 7.81 unit.",
                        ans: ["7.81"]
                    },
                    {
                        pos: [-5, -4],
                        type: "quadrant",
                        tag: "SUKUAN • HUTAN PINUS",
                        targetLabel: "Hutan Pinus (-5, -4)",
                        prompt: "Hutan Pinus berada di koordinat (-5, -4). Pada sukuan manakah lokasi ini terletak?",
                        clue: "Corak tanda ialah (-, -): x negatif (-5) dan y negatif (-4).",
                        steps: "1. Semak x = −5 (negatif, di kiri paksi-y).<br>2. Semak y = −4 (negatif, di bawah paksi-x).<br>3. Mengikut urutan lawan jam, tanda (−, −) ialah Sukuan III.",
                        explain: "Koordinat (-5, -4) mempunyai tanda (−, −) [x < 0, y < 0], maka ia berada pada Sukuan III.",
                        ans: ["sukuaniii", "iii", "3", "sukuan3"]
                    },
                    {
                        pos: [4, -3],
                        type: "coord",
                        tag: "KOORDINAT BAHARU • SUKUAN IV",
                        targetLabel: "Kedai Runcit di Sukuan IV (+, -)",
                        prompt: "Dari Hutan Pinus (-5, -4), detektif bergerak 9 unit ke kanan dan 1 unit ke atas ke Sukuan IV (+, -). Apakah koordinat baharu itu?",
                        clue: "x baharu = -5 + 9 (positif) dan y baharu = -4 + 1 (negatif).",
                        steps: "1. Kira nilai x baharu: −5 + 9 = +4 (positif).<br>2. Kira nilai y baharu: −4 + 1 = −3 (negatif).<br>3. Pastikan (4, -3) bertanda (+, −) dalam Sukuan IV.",
                        explain: "Koordinat baharu ialah (4, -3) dengan tanda (+, −) pada Sukuan IV.",
                        ans: ["(4,-3)", "4,-3"]
                    },
                    {
                        pos: [-2, 1],
                        type: "distance",
                        tag: "JARAK SP 7.1 • 2 T.P.",
                        targetLabel: "Kedai (4, -3) ke Jambatan (-2, 1)",
                        prompt: "Hitung jarak dari Kedai Runcit (4, -3) ke Jambatan (-2, 1) (2 tempat perpuluhan).",
                        clue: "Δx = -2 − 4 = -6 dan Δy = 1 − (-3) = 4.",
                        steps: "1. Kira beza koordinat x dan y.<br>2. Kuasa duakan kedua-dua beza dan jumlahkan.<br>3. Ambil punca kuasa dua dan bundarkan kepada 2 tempat perpuluhan.",
                        explain: "d = √[(-6)² + (4)²] = √[36 + 16] = √52 = 7.21 unit.",
                        ans: ["7.21"]
                    },
                    {
                        pos: [6, 4],
                        type: "coord",
                        tag: "KOORDINAT BAHARU • SUKUAN I",
                        targetLabel: "Rumah Selamat di Sukuan I (+, +)",
                        prompt: "Dari Jambatan (-2, 1), detektif bergerak 8 unit ke kanan dan 3 unit ke atas ke Sukuan I (+, +). Apakah koordinat Rumah Selamat?",
                        clue: "x baharu = -2 + 8 (positif) dan y baharu = 1 + 3 (positif).",
                        steps: "1. Tambahkan 8 kepada koordinat x semasa: −2 + 8 = +6.<br>2. Tambahkan 3 kepada koordinat y semasa: 1 + 3 = +4.<br>3. Semak kedua-dua nilai positif (+, +) dalam Sukuan I.",
                        explain: "Koordinat Rumah Selamat ialah (6, 4) dengan tanda (+, +) dalam Sukuan I.",
                        ans: ["(6,4)", "6,4"]
                    }
                ]
            },
            {
                level: 3,
                title: "Aras 3 (20×20)",
                radius: 10,
                descTitle: "Aras 3 (20×20): Hutan Gelap, Jambatan & Rumah Selamat",
                descBody: "Cabaran penuh 4 sukuan (lawan jam), koordinat negatif dan jarak 2 tempat perpuluhan menuju penamat.",
                landmarks: [
                    { name: "Sekolah", x: -8, y: 7, kind: "school" },
                    { name: "Sungai & Jambatan", x: -2, y: 2, kind: "bridge" },
                    { name: "Hutan Gelap", x: -7, y: -6, kind: "forest" },
                    { name: "Anjing Liar", x: 1, y: -5, kind: "dog" },
                    { name: "Kedai Runcit", x: 5, y: -6, kind: "shop" },
                    { name: "Rumah Selamat", x: 8, y: 7, kind: "safehouse" }
                ],
                questions: [
                    {
                        pos: [-8, 7],
                        type: "quadrant",
                        tag: "SUKUAN • KOORDINAT NEGATIF",
                        targetLabel: "Sekolah (-8, 7)",
                        prompt: "Sekolah berada pada koordinat (-8, 7). Berada di sukuan manakah titik ini?",
                        clue: "Corak tanda ialah (-, +): x negatif (-8) dan y positif (+7).",
                        steps: "1. Kenal pasti x = −8 < 0 (negatif, kiri paksi-y).<br>2. Kenal pasti y = +7 > 0 (positif, atas paksi-x).<br>3. Tanda (−, +) ialah Sukuan II.",
                        explain: "Titik (-8, 7) mempunyai tanda (−, +) [x < 0, y > 0], jadi ia berada pada Sukuan II.",
                        ans: ["sukuanii", "ii", "2", "sukuan2"]
                    },
                    {
                        pos: [-7, -6],
                        type: "distance",
                        tag: "JARAK SP 7.1 • 2 T.P.",
                        targetLabel: "Sekolah (-8, 7) ke Hutan Gelap (-7, -6)",
                        prompt: "Hitung jarak lurus dari Sekolah (-8, 7) ke Hutan Gelap (-7, -6) (2 tempat perpuluhan).",
                        clue: "Δx = -7 − (-8) = 1 dan Δy = -6 − 7 = -13.",
                        steps: "1. Kira Δx dan Δy dengan berhati-hati.<br>2. Kira (Δx)² + (Δy)².<br>3. Cari punca kuasa dua dan bundarkan kepada 2 tempat perpuluhan.",
                        explain: "d = √[(1)² + (-13)²] = √[1 + 169] = √170 = 13.04 unit.",
                        ans: ["13.04"]
                    },
                    {
                        pos: [5, -6],
                        type: "coord",
                        tag: "KOORDINAT BAHARU • SUKUAN IV",
                        targetLabel: "Kedai Runcit di Sukuan IV (+, -)",
                        prompt: "Dari Hutan Gelap (-7, -6), detektif bergerak 12 unit ke kanan dan 0 unit mencancang ke Sukuan IV (+, -). Apakah koordinat baharu itu?",
                        clue: "x baharu = -7 + 12 (positif) dan y baharu = -6 (negatif).",
                        steps: "1. Kira −7 + 12 = +5 untuk nilai x baharu (positif).<br>2. Kekalkan nilai y = −6 (negatif).<br>3. Semak titik (5, -6) mempunyai tanda (+, −) pada Sukuan IV.",
                        explain: "Koordinat baharu ialah (5, -6) dengan tanda (+, −) pada Sukuan IV.",
                        ans: ["(5,-6)", "5,-6"]
                    },
                    {
                        pos: [-2, 2],
                        type: "distance",
                        tag: "JARAK SP 7.1 • 2 T.P.",
                        targetLabel: "Kedai (5, -6) ke Jambatan (-2, 2)",
                        prompt: "Hitung jarak dari Kedai Runcit (5, -6) ke Jambatan (-2, 2) (2 tempat perpuluhan).",
                        clue: "Δx = -2 − 5 = -7 dan Δy = 2 − (-6) = 8.",
                        steps: "1. Cari beza koordinat mengufuk (Δx) dan mencancang (Δy).<br>2. Jumlahkan kuasa dua kedua-duanya: (−7)² + (8)².<br>3. Ambil punca kuasa dua dan bundarkan kepada 2 tempat perpuluhan.",
                        explain: "d = √[49 + 64] = √113 = 10.63 unit.",
                        ans: ["10.63"]
                    },
                    {
                        pos: [8, 7],
                        type: "distance",
                        tag: "JARAK SP 7.1 • 2 T.P.",
                        targetLabel: "Jambatan (-2, 2) ke Rumah Selamat (8, 7)",
                        prompt: "Hitung jarak terakhir dari Jambatan (-2, 2) ke Rumah Selamat (8, 7) (2 tempat perpuluhan).",
                        clue: "Δx = 8 − (-2) = 10 dan Δy = 7 − 2 = 5.",
                        steps: "1. Kira Δx = 8 − (−2) dan Δy = 7 − 2.<br>2. Guna formula jarak d = √[(Δx)² + (Δy)²].<br>3. Bundarkan jawapan kepada 2 tempat perpuluhan.",
                        explain: "d = √[(10)² + (5)²] = √[100 + 25] = √125 = 11.18 unit.",
                        ans: ["11.18"]
                    }
                ]
            }
        ];

        /* =====================================================================
           3. KEADAAN PERMAINAN (STATE) & PENGHANTARAN GOOGLE SHEETS BOLEH SUAI
           ===================================================================== */
        const GOOGLE_SHEET_WEBAPP_URL = "https://script.google.com/macros/s/AKfycbyeJGMfpfo659lNQ1pY9mpaoIc4pEUp69AmTIr0Opnp--B0RRAutG5B3jSi1mXtGxo_3A/exec";

        // Konfigurasi medan yang dihantar ke Google Sheets — boleh diubah suai ikut keperluan penilaian guru
        const SHEET_TRACKING_CONFIG = {
            includeStudentIdentity: true,   // nama murid & kelas
            includeScoreAndAccuracy: true,   // skor, jumlah cubaan, salah & kadar ketepatan (%)
            includeHintsUsed: true,         // bilangan petunjuk ditekan
            includeDurationSeconds: true    // tempoh sesi dalam saat
        };

        const state = {
            studentName: "",
            studentClass: "",
            previewStageIdx: 0,
            stageIdx: 0,
            qIdx: 0,
            score: 0,
            totalAttempts: 0,
            hintsUsedCount: 0,
            sessionStartTime: null,
            wrongCountMap: {},
            revealedSet: new Set(["0,0"]),
            pathTrail: [[0, 0]],
            playerPos: { x: 0, y: 0 },
            targetPos: { x: 0, y: 0 },
            camCenter: { x: 0, y: 0 },
            isMoving: false,
            pendingExplanation: null,
            selectedDir: "Depan",
            dragState: { active: false, lastX: 0, lastY: 0, moved: false }
        };

        function getTotalWrongCount() {
            return Object.values(state.wrongCountMap || {}).reduce((sum, n) => sum + Number(n || 0), 0);
        }

        function getAccuracyPercent() {
            const attempts = Number(state.totalAttempts || 0);
            if (attempts <= 0) return 0;
            const correctEst = Math.max(0, attempts - getTotalWrongCount());
            return Math.round((correctEst / attempts) * 100);
        }

        function getElapsedSeconds() {
            if (!state.sessionStartTime) return 0;
            return Math.max(1, Math.round((Date.now() - state.sessionStartTime) / 1000));
        }

        function sendProgressToGoogleSheet(statusLabel = "Tamat Misi", stageOverride = null) {
            const statusEl = document.getElementById("summary-sheet-status");
            if (!GOOGLE_SHEET_WEBAPP_URL || !GOOGLE_SHEET_WEBAPP_URL.startsWith("https://script.google.com/")) {
                if (statusEl) statusEl.textContent = "Pautan Google Sheets belum dikonfigurasikan.";
                return;
            }

            const payload = {
                stage: stageOverride || (currentStage() ? currentStage().title : "Aras 3 (20×20)"),
                status: statusLabel
            };

            if (SHEET_TRACKING_CONFIG.includeStudentIdentity) {
                payload.studentName = state.studentName || "Detektif Muda";
                payload.studentClass = state.studentClass || "Tingkatan 2";
            }

            if (SHEET_TRACKING_CONFIG.includeScoreAndAccuracy) {
                payload.score = Number(state.score || 0);
                payload.totalAttempts = Number(state.totalAttempts || 0);
                payload.wrongAttempts = Number(getTotalWrongCount() || 0);
                payload.accuracyPercent = getAccuracyPercent();
            }

            if (SHEET_TRACKING_CONFIG.includeHintsUsed) {
                payload.hintsUsed = Number(state.hintsUsedCount || 0);
            }

            if (SHEET_TRACKING_CONFIG.includeDurationSeconds) {
                payload.durationSeconds = getElapsedSeconds();
            }

            try {
                fetch(GOOGLE_SHEET_WEBAPP_URL, {
                    method: "POST",
                    mode: "no-cors",
                    headers: { "Content-Type": "text/plain;charset=utf-8" },
                    body: JSON.stringify(payload)
                })
                    .then(() => {
                        if (statusEl) {
                            statusEl.textContent = "✓ Rekod pencapaian murid telah dihantar ke Google Sheets guru.";
                        }
                    })
                    .catch(() => {
                        if (statusEl) {
                            statusEl.textContent = "Rekod dijadualkan dihantar (semak sambungan internet jika perlu).";
                        }
                    });
            } catch (_) {}
        }

        /* =====================================================================
           4. FUNGSI BANTUAN SKRIN, MODAL & PENGESAHAN JAWAPAN
           ===================================================================== */
        function showToast(msg) {
            const el = document.getElementById("toast-banner");
            el.textContent = msg;
            el.classList.add("is-visible");
            clearTimeout(showToast._t);
            showToast._t = setTimeout(() => el.classList.remove("is-visible"), 2200);
        }

        function goToScreen(screenNumber) {
            try {
                document.querySelectorAll(".screen-layer").forEach((sec) => {
                    sec.classList.toggle("is-active", sec.id === `screen-${screenNumber}`);
                });
                const targetSec = document.getElementById(`screen-${screenNumber}`);
                if (targetSec) {
                    targetSec.style.display = "flex";
                }
                document.querySelectorAll(".screen-layer").forEach((sec) => {
                    if (sec.id !== `screen-${screenNumber}`) {
                        sec.style.display = "none";
                    }
                });
                const raf = typeof requestAnimationFrame === "function" ? requestAnimationFrame : (fn) => setTimeout(fn, 16);
                raf(() => {
                    try {
                        resizeAllCanvases();
                        renderAllCanvases();
                    } catch (_) {}
                });
            } catch (_) {}
        }

        function openModal(id) {
            document.getElementById(id)?.classList.add("is-open");
        }

        function closeModal(id) {
            document.getElementById(id)?.classList.remove("is-open");
        }

        function currentStage() {
            return STAGES[state.stageIdx];
        }

        function currentQuestion() {
            return currentStage().questions[state.qIdx];
        }

        function revealAround(cx, cy, radiusOffset = 1) {
            const rLim = currentStage().radius;
            for (let dx = -radiusOffset; dx <= radiusOffset; dx++) {
                for (let dy = -radiusOffset; dy <= radiusOffset; dy++) {
                    if (Math.abs(dx) + Math.abs(dy) <= radiusOffset + 1) {
                        const nx = Math.max(-rLim, Math.min(rLim, cx + dx));
                        const ny = Math.max(-rLim, Math.min(rLim, cy + dy));
                        state.revealedSet.add(`${nx},${ny}`);
                    }
                }
            }
        }

        function isTwoDecimalFormat(str) {
            return /^-?\d+\.\d{2}$/.test(str);
        }

        function buildAnswerCandidates(rawInput, qType) {
            const cleaned = rawInput.trim().toLowerCase().replace(/\s+/g, "");
            if (!cleaned) return [];
            const list = [cleaned];
            if (qType === "coord") {
                const noParen = cleaned.replace(/[()]/g, "");
                list.push(noParen, `(${noParen})`);
            } else if (qType === "quadrant") {
                const compact = cleaned.replace(/^sukuan/, "");
                list.push(compact, `sukuan${compact}`);
            }
            return [...new Set(list)];
        }

        function syncStudentLabels() {
            const n = state.studentName || "Detektif";
            const c = state.studentClass ? `(${state.studentClass})` : "";
            const badge = document.getElementById("s2-student-badge");
            if (badge) badge.textContent = `${n} ${c}`.trim();

            const hudInfo = document.getElementById("hud-student-info");
            if (hudInfo) hudInfo.textContent = `${n} ${c}`.trim();
        }

        function updatePreviewStageSelection(idx) {
            state.previewStageIdx = idx;
            state.stageIdx = idx;
            state.camCenter = { x: 0, y: 0 };

            [0, 1, 2].forEach((i) => {
                const chip = document.getElementById(`pick-stage-${i}`);
                if (chip) chip.classList.toggle("is-selected", i === idx);
            });

            const st = STAGES[idx];
            const descBox = document.getElementById("s2-stage-desc");
            if (descBox) {
                descBox.innerHTML = `<div class="font-extrabold text-amber-300 mb-0.5">${st.descTitle}</div><div>${st.descBody}</div>`;
            }
            resizeAllCanvases();
            renderAllCanvases();
        }

        /* =====================================================================
           5. LUKISAN PETA KEHIDUPAN SEBENAR + GRID KARTES SAMAR + KABUS
           ===================================================================== */
        function drawRealWorldScene(ctx, width, height, stageObj, options = {}) {
            ctx.clearRect(0, 0, width, height);

            const bgGrad = ctx.createLinearGradient(0, 0, width, height);
            bgGrad.addColorStop(0, "#09161a");
            bgGrad.addColorStop(0.5, "#0d1f1d");
            bgGrad.addColorStop(1, "#08121c");
            ctx.fillStyle = bgGrad;
            ctx.fillRect(0, 0, width, height);

            const rLim = stageObj.radius;
            const viewHalfSpan = rLim <= 3 ? rLim : rLim <= 7 ? 5.2 : 6.8;
            const spanUnits = viewHalfSpan * 2;
            const pad = Math.max(20, Math.min(34, Math.min(width, height) * 0.06));
            const plotW = Math.max(120, width - pad * 2);
            const plotH = Math.max(120, height - pad * 2);
            const cellSize = Math.max(22, Math.min(plotW / spanUnits, plotH / spanUnits));

            const cam = options.cam || { x: 0, y: 0 };
            const centerScreenX = width * 0.5;
            const centerScreenY = height * 0.5;

            const toPxX = (wx) => centerScreenX + (wx - cam.x) * cellSize;
            const toPxY = (wy) => centerScreenY - (wy - cam.y) * cellSize;

            const xMinPx = Math.max(4, toPxX(-rLim));
            const xMaxPx = Math.min(width - 4, toPxX(rLim));
            const yTopPx = Math.max(4, toPxY(rLim));
            const yBotPx = Math.min(height - 18, toPxY(-rLim));

            ctx.save();
            ctx.beginPath();
            ctx.rect(xMinPx, yTopPx, Math.max(1, xMaxPx - xMinPx), Math.max(1, yBotPx - yTopPx));
            ctx.clip();

            ctx.fillStyle = "#102820";
            ctx.fillRect(xMinPx, yTopPx, xMaxPx - xMinPx, yBotPx - yTopPx);

            // Sungai mengalir kehidupan sebenar
            ctx.save();
            ctx.strokeStyle = "rgba(14, 116, 144, 0.74)";
            ctx.lineWidth = Math.max(16, cellSize * 0.85);
            ctx.lineCap = "round";
            ctx.beginPath();
            ctx.moveTo(toPxX(-rLim * 0.35), yTopPx - 12);
            ctx.bezierCurveTo(
                toPxX(rLim * 0.15), toPxY(rLim * 0.35),
                toPxX(-rLim * 0.45), toPxY(-rLim * 0.35),
                toPxX(rLim * 0.1), yBotPx + 12
            );
            ctx.stroke();

            ctx.strokeStyle = "rgba(125, 211, 252, 0.38)";
            ctx.lineWidth = 1.6;
            ctx.setLineDash([7, 8]);
            ctx.stroke();
            ctx.restore();

            // Jalan raya berturap dengan garisan tengah putus-putus
            ctx.save();
            ctx.strokeStyle = "#334155";
            ctx.lineWidth = Math.max(12, cellSize * 0.56);
            ctx.lineCap = "round";
            ctx.lineJoin = "round";
            ctx.beginPath();
            ctx.moveTo(toPxX(-rLim * 0.8), toPxY(rLim * 0.6));
            ctx.quadraticCurveTo(toPxX(0), toPxY(0), toPxX(rLim * 0.8), toPxY(-rLim * 0.5));
            ctx.moveTo(toPxX(-rLim * 0.75), toPxY(-rLim * 0.55));
            ctx.quadraticCurveTo(toPxX(rLim * 0.1), toPxY(-rLim * 0.15), toPxX(rLim * 0.75), toPxY(rLim * 0.55));
            ctx.stroke();

            ctx.strokeStyle = "rgba(251, 191, 36, 0.58)";
            ctx.lineWidth = 1.4;
            ctx.setLineDash([6, 6]);
            ctx.stroke();
            ctx.restore();

            // Pokok hutan berlapis
            const treeCoords = [
                [-rLim * 0.65, rLim * 0.25],
                [rLim * 0.55, rLim * 0.65],
                [-rLim * 0.25, -rLim * 0.7],
                [rLim * 0.68, -rLim * 0.15]
            ];
            treeCoords.forEach(([tx, ty]) => {
                const px = toPxX(tx);
                const py = toPxY(ty);
                const trunkW = Math.max(4, cellSize * 0.15);
                const trunkH = Math.max(8, cellSize * 0.34);
                ctx.fillStyle = "#78350f";
                ctx.fillRect(px - trunkW * 0.5, py, trunkW, trunkH);

                ctx.fillStyle = "#15803d";
                ctx.beginPath();
                ctx.arc(px, py - trunkH * 0.35, Math.max(9, cellSize * 0.34), 0, Math.PI * 2);
                ctx.fill();

                ctx.fillStyle = "#22c55e";
                ctx.beginPath();
                ctx.arc(px + cellSize * 0.15, py - trunkH * 0.2, Math.max(6.5, cellSize * 0.24), 0, Math.PI * 2);
                ctx.fill();
            });

            // Grid koordinat Cartes samar dengan sela jelas
            const gridStep = cellSize < 26 ? 2 : 1;
            ctx.strokeStyle = "rgba(226, 232, 240, 0.15)";
            ctx.lineWidth = 1.1;
            for (let gx = -rLim; gx <= rLim; gx += gridStep) {
                const sx = toPxX(gx);
                if (sx >= xMinPx - 2 && sx <= xMaxPx + 2) {
                    ctx.beginPath();
                    ctx.moveTo(sx, yTopPx);
                    ctx.lineTo(sx, yBotPx);
                    ctx.stroke();
                }
            }
            for (let gy = -rLim; gy <= rLim; gy += gridStep) {
                const sy = toPxY(gy);
                if (sy >= yTopPx - 2 && sy <= yBotPx + 2) {
                    ctx.beginPath();
                    ctx.moveTo(xMinPx, sy);
                    ctx.lineTo(xMaxPx, sy);
                    ctx.stroke();
                }
            }

            // Paksi-x dan paksi-y samar
            const axisX = toPxX(0);
            const axisY = toPxY(0);
            ctx.strokeStyle = "rgba(56, 189, 248, 0.52)";
            ctx.lineWidth = 1.8;
            ctx.beginPath();
            ctx.moveTo(axisX, yTopPx);
            ctx.lineTo(axisX, yBotPx);
            ctx.moveTo(xMinPx, axisY);
            ctx.lineTo(xMaxPx, axisY);
            ctx.stroke();

            // Mercu tanda kehidupan sebenar
            stageObj.landmarks.forEach((lm) => {
                const lx = toPxX(lm.x);
                const ly = toPxY(lm.y);
                const size = Math.max(18, Math.min(32, cellSize * 0.78));

                if (lm.kind === "school" || lm.kind === "house" || lm.kind === "safehouse") {
                    const wallColor = lm.kind === "school" ? "#f59e0b" : lm.kind === "safehouse" ? "#34d399" : "#e2e8f0";
                    const roofColor = lm.kind === "school" ? "#dc2626" : lm.kind === "safehouse" ? "#059669" : "#b91c1c";

                    ctx.fillStyle = wallColor;
                    ctx.strokeStyle = "#060911";
                    ctx.lineWidth = 1.8;
                    ctx.fillRect(lx - size * 0.5, ly - size * 0.25, size, size * 0.65);
                    ctx.strokeRect(lx - size * 0.5, ly - size * 0.25, size, size * 0.65);

                    ctx.fillStyle = roofColor;
                    ctx.beginPath();
                    ctx.moveTo(lx - size * 0.62, ly - size * 0.25);
                    ctx.lineTo(lx, ly - size * 0.75);
                    ctx.lineTo(lx + size * 0.62, ly - size * 0.25);
                    ctx.closePath();
                    ctx.fill();
                    ctx.stroke();
                } else if (lm.kind === "bridge") {
                    ctx.fillStyle = "#92400e";
                    ctx.strokeStyle = "#fbbf24";
                    ctx.lineWidth = 1.6;
                    ctx.fillRect(lx - size * 0.6, ly - size * 0.25, size * 1.2, size * 0.5);
                    ctx.strokeRect(lx - size * 0.6, ly - size * 0.25, size * 1.2, size * 0.5);
                } else if (lm.kind === "dog") {
                    ctx.fillStyle = "#f43f5e";
                    ctx.strokeStyle = "#060911";
                    ctx.lineWidth = 1.6;
                    ctx.beginPath();
                    ctx.arc(lx, ly, size * 0.36, 0, Math.PI * 2);
                    ctx.fill();
                    ctx.stroke();
                } else {
                    ctx.fillStyle = "#38bdf8";
                    ctx.strokeStyle = "#060911";
                    ctx.lineWidth = 1.6;
                    ctx.beginPath();
                    ctx.arc(lx, ly, size * 0.42, 0, Math.PI * 2);
                    ctx.fill();
                    ctx.stroke();
                }

                ctx.font = "800 13px 'Plus Jakarta Sans', sans-serif";
                ctx.textAlign = "center";
                ctx.fillStyle = lm.kind === "dog" ? "#fda4af" : "#f8fafc";
                ctx.fillText(`${lm.name} (${lm.x},${lm.y})`, lx, ly + size * 0.86);
            });

            // Jejak laluan detektif
            if (options.trail && options.trail.length > 1) {
                ctx.save();
                ctx.strokeStyle = "#38bdf8";
                ctx.lineWidth = 2.6;
                ctx.setLineDash([5, 4]);
                ctx.beginPath();
                options.trail.forEach(([px, py], idx) => {
                    const sx = toPxX(px);
                    const sy = toPxY(py);
                    if (idx === 0) ctx.moveTo(sx, sy);
                    else ctx.lineTo(sx, sy);
                });
                ctx.stroke();
                ctx.restore();
            }

            // Kabus misteri progresif (Fog-of-War)
            if (options.fogSet) {
                const step = Math.max(1, Math.floor(rLim / 5));
                for (let gx = -rLim; gx <= rLim; gx += step) {
                    for (let gy = -rLim; gy <= rLim; gy += step) {
                        const nearRevealed = [...options.fogSet].some((key) => {
                            const [rx, ry] = key.split(",").map(Number);
                            return Math.hypot(rx - gx, ry - gy) <= Math.max(2.2, rLim * 0.38);
                        });
                        if (!nearRevealed) {
                            ctx.fillStyle = "rgba(5, 9, 20, 0.74)";
                            ctx.fillRect(
                                toPxX(gx) - cellSize * step * 0.5,
                                toPxY(gy) - cellSize * step * 0.5,
                                cellSize * step,
                                cellSize * step
                            );
                        }
                    }
                }
            }

            // Penanda sasaran soalan aktif
            if (options.targetPos) {
                const tx = toPxX(options.targetPos.x);
                const ty = toPxY(options.targetPos.y);
                ctx.save();
                ctx.strokeStyle = "#fbbf24";
                ctx.lineWidth = 2.2;
                ctx.beginPath();
                ctx.arc(tx, ty, Math.max(10, cellSize * 0.44), 0, Math.PI * 2);
                ctx.stroke();
                ctx.restore();
            }

            // Watak Detektif Anime
            if (options.playerPos) {
                const dx = toPxX(options.playerPos.x);
                const dy = toPxY(options.playerPos.y);
                ctx.save();
                ctx.fillStyle = "#38bdf8";
                ctx.strokeStyle = "#060911";
                ctx.lineWidth = 2.2;
                ctx.beginPath();
                ctx.arc(dx, dy, Math.max(8, cellSize * 0.34), 0, Math.PI * 2);
                ctx.fill();
                ctx.stroke();

                ctx.fillStyle = "#fbbf24";
                ctx.beginPath();
                ctx.arc(dx, dy - Math.max(3.5, cellSize * 0.14), Math.max(3.5, cellSize * 0.13), 0, Math.PI * 2);
                ctx.fill();
                ctx.restore();
            }

            ctx.restore();

            ctx.fillStyle = "#e2e8f0";
            ctx.font = "800 13px 'Plus Jakarta Sans', sans-serif";
            ctx.textAlign = "center";
            const leftBoundLabel = Math.max(-rLim, Math.round(cam.x - viewHalfSpan));
            const rightBoundLabel = Math.min(rLim, Math.round(cam.x + viewHalfSpan));
            ctx.fillText(`${leftBoundLabel}`, Math.max(24, xMinPx), height - 5);
            ctx.fillText("0", Math.max(24, Math.min(width - 24, axisX)), height - 5);
            ctx.fillText(`${rightBoundLabel}`, Math.min(width - 24, xMaxPx), height - 5);
        }

        function resizeCanvasToParent(canvas) {
            if (!canvas || !canvas.parentElement) return;
            const rect = canvas.parentElement.getBoundingClientRect();
            const dpr = Math.min(window.devicePixelRatio || 1, 2);
            const w = Math.max(120, Math.floor(rect.width));
            const h = Math.max(120, Math.floor(rect.height));
            if (canvas.width !== Math.floor(w * dpr) || canvas.height !== Math.floor(h * dpr)) {
                canvas.width = Math.floor(w * dpr);
                canvas.height = Math.floor(h * dpr);
            }
            const ctx = canvas.getContext("2d");
            ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        }

        function resizeAllCanvases() {
            resizeCanvasToParent(document.getElementById("canvas-overview"));
            resizeCanvasToParent(document.getElementById("canvas-game"));
        }

        function renderAllCanvases() {
            const cOver = document.getElementById("canvas-overview");
            if (cOver && cOver.width > 0) {
                const dpr = Math.min(window.devicePixelRatio || 1, 2);
                drawRealWorldScene(
                    cOver.getContext("2d"),
                    cOver.width / dpr,
                    cOver.height / dpr,
                    STAGES[state.previewStageIdx] || currentStage(),
                    { cam: state.camCenter }
                );
            }

            const cGame = document.getElementById("canvas-game");
            if (cGame && cGame.width > 0) {
                const dpr = Math.min(window.devicePixelRatio || 1, 2);
                drawRealWorldScene(
                    cGame.getContext("2d"),
                    cGame.width / dpr,
                    cGame.height / dpr,
                    currentStage(),
                    {
                        cam: state.camCenter,
                        playerPos: state.playerPos,
                        targetPos: state.targetPos,
                        fogSet: state.revealedSet,
                        trail: state.pathTrail
                    }
                );
            }
        }

        /* =====================================================================
           6. LOGIK KAWALAN SOALAN, PERGERAKAN & POPUP JAWAPAN SALAH DUA TAHAP
           ===================================================================== */
        function loadQuestionUI() {
            const st = currentStage();
            const q = currentQuestion();
            state.targetPos = { x: q.pos[0], y: q.pos[1] };

            document.getElementById("hud-stage-badge").textContent = st.title;
            document.getElementById("hud-q-progress").textContent = `Soalan ${state.qIdx + 1}/${st.questions.length}`;
            document.getElementById("hud-score").textContent = String(state.score);
            document.getElementById("hud-pos").textContent = `(${state.playerPos.x}, ${state.playerPos.y})`;

            document.getElementById("q-type-tag").textContent = q.tag;
            document.getElementById("q-target-label").textContent = q.targetLabel;
            document.getElementById("q-prompt-text").textContent = q.prompt;

            const clueBox = document.getElementById("q-clue-box");
            clueBox.classList.add("hidden");
            clueBox.textContent = "";

            const inputEl = document.getElementById("answer-input");
            inputEl.value = "";
            inputEl.focus();

            const qKey = `${state.stageIdx}-${state.qIdx}`;
            const wCount = state.wrongCountMap[qKey] || 0;
            document.getElementById("hud-attempt-status").textContent = `Salah pada soalan ini: ${wCount}`;

            renderAllCanvases();
        }

        function startMissionFromStage(stageIndex) {
            state.stageIdx = stageIndex;
            state.qIdx = 0;
            state.isMoving = false;
            state.pendingExplanation = null;
            state.playerPos = { x: 0, y: 0 };
            state.camCenter = { x: 0, y: 0 };
            state.pathTrail = [[0, 0]];
            state.revealedSet = new Set(["0,0"]);
            revealAround(0, 0, 1);

            syncStudentLabels();
            goToScreen(4);
            loadQuestionUI();
        }

        function handleCheckAnswer() {
            if (state.isMoving) return;
            SoundSystem.init();

            const rawField = document.getElementById("answer-input").value;
            const cleaned = rawField.trim().toLowerCase().replace(/\s+/g, "");
            const q = currentQuestion();
            const candidates = buildAnswerCandidates(rawField, q.type);
            const matched = candidates.some((c) => q.ans.includes(c));
            const decimalOk = q.type !== "distance" || isTwoDecimalFormat(cleaned);

            state.totalAttempts++;

            if (matched && decimalOk) {
                SoundSystem.sfxCorrect();
                state.score += 100;
                state.pathTrail.push([q.pos[0], q.pos[1]]);
                state.targetPos = { x: q.pos[0], y: q.pos[1] };
                state.isMoving = true;
                state.pendingExplanation = q.explain;
                SoundSystem.sfxReveal();
            } else {
                const qKey = `${state.stageIdx}-${state.qIdx}`;
                const nextWrong = (state.wrongCountMap[qKey] || 0) + 1;
                state.wrongCountMap[qKey] = nextWrong;
                document.getElementById("hud-attempt-status").textContent = `Salah pada soalan ini: ${nextWrong}`;

                SoundSystem.sfxWrong(nextWrong);

                const badgeEl = document.getElementById("try-again-badge");
                const countEl = document.getElementById("try-again-count");
                const titleEl = document.getElementById("try-again-title");
                const leadEl = document.getElementById("try-again-lead");
                const stepsEl = document.getElementById("try-again-steps");
                const ansBox = document.getElementById("try-again-answer-box");
                const btnContinue = document.getElementById("btn-try-again-continue");

                countEl.textContent = `Cubaan salah ke-${nextWrong}`;

                const decimalTip = q.type === "distance" && cleaned.includes(".") && !isTwoDecimalFormat(cleaned)
                    ? "<br><span class='text-rose-700'>• Nota format: Tulis jawapan perpuluhan dengan tepat 2 tempat perpuluhan (contoh: 2.83).</span>"
                    : "";

                stepsEl.innerHTML = q.steps + decimalTip;

                if (nextWrong === 1) {
                    badgeEl.textContent = "PERCUBAAN PERTAMA • CARA PENYELESAIAN SAHAJA";
                    badgeEl.className = "px-2.5 py-0.5 rounded-full bg-rose-100 border border-rose-400 text-rose-900 text-[11px] font-extrabold";
                    titleEl.textContent = "Try again! — Semak Langkah Penyelesaian";
                    leadEl.textContent = "Jawapan belum tepat. Ikuti langkah penyelesaian di bawah untuk mencuba semula:";
                    ansBox.classList.add("hidden");
                    ansBox.textContent = "";
                    btnContinue.classList.add("hidden");
                } else {
                    badgeEl.textContent = `PERCUBAAN KE-${nextWrong} • CARA PENYELESAIAN & JAWAPAN`;
                    badgeEl.className = "px-2.5 py-0.5 rounded-full bg-amber-100 border border-amber-500 text-amber-950 text-[11px] font-extrabold";
                    titleEl.textContent = "Try again! — Bimbingan Penuh & Jawapan";
                    leadEl.textContent = "Berikut ialah cara penyelesaian lengkap serta jawapan penuh untuk membantu anda:";
                    ansBox.innerHTML = `✅ <strong>Jawapan Penuh:</strong> ${q.explain}`;
                    ansBox.classList.remove("hidden");
                    btnContinue.classList.remove("hidden");
                }

                openModal("modal-try-again");
            }
        }

        function advanceAfterCorrectOrSecondWrong() {
            const q = currentQuestion();
            state.playerPos = { x: q.pos[0], y: q.pos[1] };
            state.camCenter = { x: q.pos[0], y: q.pos[1] };
            revealAround(q.pos[0], q.pos[1], 1);
            state.isMoving = false;
            renderAllCanvases();

            document.getElementById("correct-explanation").textContent = q.explain;
            openModal("modal-correct");
        }

        function handleNextAfterExplanationModal() {
            closeModal("modal-correct");
            const st = currentStage();
            if (state.qIdx + 1 < st.questions.length) {
                state.qIdx++;
                loadQuestionUI();
            } else if (state.stageIdx + 1 < STAGES.length) {
                SoundSystem.sfxStageClear();
                sendProgressToGoogleSheet(`Selesai ${st.title}`, st.title);
                state.stageIdx++;
                state.previewStageIdx = state.stageIdx;
                state.qIdx = 0;
                state.playerPos = { x: 0, y: 0 };
                state.camCenter = { x: 0, y: 0 };
                state.pathTrail = [[0, 0]];
                state.revealedSet = new Set(["0,0"]);
                revealAround(0, 0, 1);
                showToast(`Memasuki ${currentStage().title}!`);
                loadQuestionUI();
            } else {
                SoundSystem.sfxStageClear();
                document.getElementById("summary-student-name").textContent = state.studentName || "Detektif";
                document.getElementById("summary-student-class").textContent = state.studentClass
                    ? `Kelas: ${state.studentClass}`
                    : "Unit Siasatan Koordinat Tingkatan 2";
                document.getElementById("summary-score").textContent = String(state.score);
                const sheetStatus = document.getElementById("summary-sheet-status");
                if (sheetStatus) sheetStatus.textContent = "Menghantar rekod pencapaian ke Google Sheets...";
                sendProgressToGoogleSheet("Tamat Keseluruhan Misi", "Aras 3 (20×20)");
                goToScreen(5);
            }
        }

        function moveCameraByDir(dirLabel) {
            SoundSystem.init();
            SoundSystem.sfxStep();
            state.selectedDir = dirLabel;

            document.querySelectorAll(".dir-btn").forEach((b) => {
                b.classList.toggle("is-selected", b.textContent.includes(dirLabel));
            });

            const rLim = currentStage().radius;
            const stepUnit = Math.max(1, Math.round(rLim * 0.25));

            if (dirLabel === "Depan") {
                state.camCenter.y = Math.min(rLim, state.camCenter.y + stepUnit);
            } else if (dirLabel === "Belakang") {
                state.camCenter.y = Math.max(-rLim, state.camCenter.y - stepUnit);
            } else if (dirLabel === "Kiri") {
                state.camCenter.x = Math.max(-rLim, state.camCenter.x - stepUnit);
            } else if (dirLabel === "Kanan") {
                state.camCenter.x = Math.min(rLim, state.camCenter.x + stepUnit);
            } else if (dirLabel === "Pusat") {
                state.camCenter = { x: state.playerPos.x, y: state.playerPos.y };
            }
            renderAllCanvases();
        }

        function triggerMulaMisiNavigation() {
            try {
                SoundSystem.init();
            } catch (_) {}

            let nameVal = "";
            let classVal = "";
            try {
                const nameEl = document.getElementById("input-student-name");
                const classEl = document.getElementById("input-student-class");
                const errEl = document.getElementById("s1-validation-msg");

                nameVal = nameEl && typeof nameEl.value === "string" ? nameEl.value.trim() : "";
                classVal = classEl && typeof classEl.value === "string" ? classEl.value.trim() : "";

                if (!nameVal && !classVal) {
                    nameVal = "Detektif Muda";
                    classVal = "Tingkatan 2";
                    if (errEl) {
                        errEl.textContent = "Mod pantas aktif: menggunakan identiti lalai (Detektif Muda • Tingkatan 2).";
                    }
                } else {
                    if (!nameVal) nameVal = "Detektif Muda";
                    if (!classVal) classVal = "Tingkatan 2";
                    if (errEl) errEl.textContent = "";
                }
            } catch (_) {
                nameVal = nameVal || "Detektif Muda";
                classVal = classVal || "Tingkatan 2";
            }

            try {
                state.studentName = nameVal;
                state.studentClass = classVal;
                syncStudentLabels();
            } catch (_) {}

            try {
                SoundSystem.sfxClick(820);
            } catch (_) {}

            goToScreen(2);
        }

        window.handleStartMissionClick = function (e) {
            if (e && typeof e.preventDefault === "function") e.preventDefault();
            triggerMulaMisiNavigation();
        };

        let appInitialized = false;
        function initializeApp() {
            if (appInitialized) return;
            appInitialized = true;

            try {
                SoundSystem.syncButtons();
            } catch (_) {}

            ["btn-s1-audio", "btn-s2-audio", "btn-s3-audio", "btn-hud-audio"].forEach((id) => {
                document.getElementById(id)?.addEventListener("click", () => SoundSystem.toggle());
            });

            ["btn-s1-howto", "btn-s2-howto"].forEach((id) => {
                document.getElementById(id)?.addEventListener("click", () => {
                    SoundSystem.init();
                    SoundSystem.sfxClick(700);
                    openModal("modal-howto");
                });
            });
            document.getElementById("btn-close-howto")?.addEventListener("click", () => {
                SoundSystem.sfxClick(560);
                closeModal("modal-howto");
            });

            function switchBookletTab(tabName) {
                const panels = {
                    poster: document.getElementById("booklet-panel-poster"),
                    fold1: document.getElementById("booklet-panel-fold1"),
                    fold2: document.getElementById("booklet-panel-fold2")
                };
                const btns = {
                    poster: document.getElementById("booklet-tab-poster"),
                    fold1: document.getElementById("booklet-tab-fold1"),
                    fold2: document.getElementById("booklet-tab-fold2")
                };
                Object.keys(panels).forEach((k) => {
                    const isActive = k === tabName;
                    panels[k]?.classList.toggle("hidden", !isActive);
                    panels[k]?.classList.toggle("grid", isActive);
                    if (btns[k]) {
                        btns[k].classList.toggle("btn-amber", isActive);
                        btns[k].classList.toggle("btn-slate", !isActive);
                    }
                });
            }

            ["btn-s1-booklet", "btn-s2-booklet"].forEach((id) => {
                document.getElementById(id)?.addEventListener("click", () => {
                    SoundSystem.init();
                    SoundSystem.sfxClick(740);
                    switchBookletTab("poster");
                    openModal("modal-booklet");
                });
            });
            document.getElementById("booklet-tab-poster")?.addEventListener("click", () => {
                SoundSystem.sfxClick(680);
                switchBookletTab("poster");
            });
            document.getElementById("booklet-tab-fold1")?.addEventListener("click", () => {
                SoundSystem.sfxClick(700);
                switchBookletTab("fold1");
            });
            document.getElementById("booklet-tab-fold2")?.addEventListener("click", () => {
                SoundSystem.sfxClick(720);
                switchBookletTab("fold2");
            });
            document.getElementById("btn-close-booklet")?.addEventListener("click", () => {
                SoundSystem.sfxClick(560);
                closeModal("modal-booklet");
            });
            document.getElementById("btn-close-formula")?.addEventListener("click", () => {
                SoundSystem.sfxClick(560);
                closeModal("modal-formula");
            });

            document.getElementById("btn-hud-hint")?.addEventListener("click", () => {
                SoundSystem.init();
                SoundSystem.sfxClick(740);
                state.hintsUsedCount++;
                const box = document.getElementById("q-clue-box");
                box.textContent = `💡 Petunjuk: ${currentQuestion().clue}`;
                box.classList.remove("hidden");
            });

            // Pemilih aras pada Skrin 2
            [0, 1, 2].forEach((idx) => {
                document.getElementById(`pick-stage-${idx}`)?.addEventListener("click", () => {
                    SoundSystem.init();
                    SoundSystem.sfxClick(720 + idx * 40);
                    updatePreviewStageSelection(idx);
                });
            });

            // Skrin 1 -> Nama & Kelas -> Skrin 2
            document.getElementById("btn-quick-demo-fill")?.addEventListener("click", () => {
                SoundSystem.init();
                SoundSystem.sfxClick(680);
                const nameInput = document.getElementById("input-student-name");
                const classInput = document.getElementById("input-student-class");
                const errEl = document.getElementById("s1-validation-msg");
                if (nameInput) nameInput.value = "Aiman Hakim";
                if (classInput) classInput.value = "2 Bestari";
                if (errEl) errEl.textContent = "";
            });

            const startBtn = document.getElementById("btn-start-mission");
            if (startBtn) {
                startBtn.disabled = false;
                startBtn.addEventListener("click", (e) => {
                    e.preventDefault();
                    triggerMulaMisiNavigation();
                });
            }

            // Navigasi Skrin 2 <-> Skrin 3 <-> Skrin 4
            document.getElementById("btn-s2-back")?.addEventListener("click", () => {
                SoundSystem.sfxClick(600);
                goToScreen(1);
            });
            document.getElementById("btn-s2-next")?.addEventListener("click", () => {
                SoundSystem.init();
                SoundSystem.sfxClick(760);
                goToScreen(3);
            });
            document.getElementById("btn-s3-back")?.addEventListener("click", () => {
                SoundSystem.sfxClick(600);
                goToScreen(2);
            });
            document.getElementById("btn-enter-gameplay")?.addEventListener("click", () => {
                SoundSystem.init();
                SoundSystem.sfxClick(860);
                state.score = 0;
                state.totalAttempts = 0;
                state.hintsUsedCount = 0;
                state.sessionStartTime = Date.now();
                state.wrongCountMap = {};
                startMissionFromStage(state.previewStageIdx || 0);
            });

            document.getElementById("dir-forward")?.addEventListener("click", () => moveCameraByDir("Depan"));
            document.getElementById("dir-backward")?.addEventListener("click", () => moveCameraByDir("Belakang"));
            document.getElementById("dir-left")?.addEventListener("click", () => moveCameraByDir("Kiri"));
            document.getElementById("dir-right")?.addEventListener("click", () => moveCameraByDir("Kanan"));
            document.getElementById("dir-center")?.addEventListener("click", () => moveCameraByDir("Pusat"));

            document.getElementById("btn-submit-answer")?.addEventListener("click", handleCheckAnswer);
            document.getElementById("answer-input")?.addEventListener("keydown", (e) => {
                if (e.key === "Enter") {
                    e.preventDefault();
                    handleCheckAnswer();
                }
            });

            document.getElementById("btn-try-again-retry")?.addEventListener("click", () => {
                SoundSystem.sfxClick(680);
                closeModal("modal-try-again");
                document.getElementById("answer-input").focus();
            });

            document.getElementById("btn-try-again-continue")?.addEventListener("click", () => {
                SoundSystem.sfxClick(760);
                closeModal("modal-try-again");
                const q = currentQuestion();
                state.pathTrail.push([q.pos[0], q.pos[1]]);
                state.targetPos = { x: q.pos[0], y: q.pos[1] };
                state.isMoving = true;
                SoundSystem.sfxReveal();
            });

            document.getElementById("btn-next-step")?.addEventListener("click", () => {
                SoundSystem.sfxClick(780);
                handleNextAfterExplanationModal();
            });

            document.getElementById("btn-replay-same")?.addEventListener("click", () => {
                SoundSystem.init();
                SoundSystem.sfxClick(800);
                state.score = 0;
                state.totalAttempts = 0;
                state.hintsUsedCount = 0;
                state.sessionStartTime = Date.now();
                state.wrongCountMap = {};
                startMissionFromStage(0);
            });

            document.getElementById("btn-back-home")?.addEventListener("click", () => {
                SoundSystem.sfxClick(640);
                goToScreen(1);
            });

            window.addEventListener("keydown", (e) => {
                if (!document.getElementById("screen-4")?.classList.contains("is-active")) return;
                if (document.activeElement === document.getElementById("answer-input")) return;
                if (document.querySelector(".modal-backdrop.is-open")) return;

                if (e.key === "ArrowUp" || e.key === "w" || e.key === "W") moveCameraByDir("Depan");
                else if (e.key === "ArrowDown" || e.key === "s" || e.key === "S") moveCameraByDir("Belakang");
                else if (e.key === "ArrowLeft" || e.key === "a" || e.key === "A") moveCameraByDir("Kiri");
                else if (e.key === "ArrowRight" || e.key === "d" || e.key === "D") moveCameraByDir("Kanan");
            });

            function attachCanvasDrag(canvas) {
                if (!canvas) return;

                canvas.addEventListener("pointerdown", (e) => {
                    state.dragState.active = true;
                    state.dragState.lastX = e.clientX;
                    state.dragState.lastY = e.clientY;
                    state.dragState.moved = false;
                });

                window.addEventListener("pointermove", (e) => {
                    if (!state.dragState.active) return;
                    const dx = e.clientX - state.dragState.lastX;
                    const dy = e.clientY - state.dragState.lastY;
                    state.dragState.lastX = e.clientX;
                    state.dragState.lastY = e.clientY;
                    if (Math.hypot(dx, dy) > 2) state.dragState.moved = true;

                    const rLim = (STAGES[state.previewStageIdx] || currentStage()).radius;
                    const scaleFactor = Math.max(0.015, rLim * 0.004);
                    state.camCenter.x = Math.max(-rLim, Math.min(rLim, state.camCenter.x - dx * scaleFactor));
                    state.camCenter.y = Math.max(-rLim, Math.min(rLim, state.camCenter.y + dy * scaleFactor));
                    renderAllCanvases();
                });

                window.addEventListener("pointerup", () => {
                    state.dragState.active = false;
                });
            }

            function animationLoop() {
                try {
                    if (state.isMoving) {
                        const dx = state.targetPos.x - state.playerPos.x;
                        const dy = state.targetPos.y - state.playerPos.y;
                        const dist = Math.hypot(dx, dy);
                        if (dist <= 0.14) {
                            advanceAfterCorrectOrSecondWrong();
                        } else {
                            state.playerPos.x += (dx / dist) * 0.22;
                            state.playerPos.y += (dy / dist) * 0.22;
                            state.camCenter.x = state.playerPos.x;
                            state.camCenter.y = state.playerPos.y;
                            renderAllCanvases();
                        }
                    }
                } catch (_) {}

                if (typeof requestAnimationFrame === "function") {
                    requestAnimationFrame(animationLoop);
                }
            }

            attachCanvasDrag(document.getElementById("canvas-overview"));
            attachCanvasDrag(document.getElementById("canvas-game"));

            window.addEventListener("resize", () => {
                resizeAllCanvases();
                renderAllCanvases();
            });

            try {
                resizeAllCanvases();
                renderAllCanvases();
            } catch (_) {}
            if (typeof requestAnimationFrame === "function") {
                requestAnimationFrame(animationLoop);
            }
        }

        if (document.readyState === "loading") {
            window.addEventListener("DOMContentLoaded", initializeApp);
        } else {
            initializeApp();
        }
    </script>
</body>
</html>
