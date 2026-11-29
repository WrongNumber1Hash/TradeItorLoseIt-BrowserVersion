## version 1

I will now generate the complete, interactive Forex Trading Game (USD/JPY) web application in a single HTML file containing all logic, styling, animations, and game mechanics.

<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Forex Trading Game (USD/JPY)</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;700&family=Plus+Jakarta+Sans:wght@400;600;700;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        dark: {
                            900: '#0b0f19',
                            800: '#111827',
                            700: '#1f2937',
                            600: '#374151'
                        },
                        trading: {
                            green: '#10b981',
                            red: '#ef4444',
                            accent: '#3b82f6',
                            gold: '#f59e0b'
                        }
                    },
                    fontFamily: {
                        sans: ['Plus Jakarta Sans', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    }
                }
            }
        }
    </script>
    <style>
        /* Card Flip Styles */
        .perspective-1000 {
            perspective: 1000px;
        }
        .transform-style-3d {
            transform-style: preserve-3d;
        }
        .backface-hidden {
            backface-visibility: hidden;
        }
        .rotate-y-180 {
            transform: rotateY(180deg);
        }
        
        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #111827;
        }
        ::-webkit-scrollbar-thumb {
            background: #374151;
            border-radius: 3px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #4b5563;
        }

        /* Pulse animations for trading elements */
        @keyframes pulse-glow-green {
            0%, 100% { box-shadow: 0 0 15px rgba(16, 185, 129, 0.2); }
            50% { box-shadow: 0 0 25px rgba(16, 185, 129, 0.5); }
        }
        .glow-green {
            animation: pulse-glow-green 2s infinite;
        }
        
        @keyframes pulse-glow-red {
            0%, 100% { box-shadow: 0 0 15px rgba(239, 68, 68, 0.2); }
            50% { box-shadow: 0 0 25px rgba(239, 68, 68, 0.5); }
        }
        .glow-red {
            animation: pulse-glow-red 2s infinite;
        }
    </style>
</head>
<body class="bg-dark-900 text-slate-100 font-sans min-h-screen flex flex-col selection:bg-trading-accent selection:text-white">

    <!-- Top Navigation Header -->
    <header class="bg-dark-800/80 backdrop-blur border-b border-dark-700 sticky top-0 z-30 px-4 lg:px-8 py-3">
        <div class="max-w-7xl mx-auto flex items-center justify-between">
            <div class="flex items-center space-x-3">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-tr from-trading-accent to-blue-600 flex items-center justify-center shadow-lg shadow-blue-500/20">
                    <i class="fa-solid me-0 fa-chart-line text-xl text-white"></i>
                </div>
                <div>
                    <h1 class="text-lg font-bold tracking-tight leading-none text-white flex items-center gap-2">
                        FOREX TRADER <span class="text-xs font-semibold px-2 py-0.5 rounded bg-blue-500/20 text-blue-400 border border-blue-500/30">USD/JPY</span>
                    </h1>
                    <p class="text-xs text-slate-400 font-mono mt-0.5">Macroeconomic FX Leverage Simulator</p>
                </div>
            </div>

            <!-- Top Controls & Info -->
            <div class="flex items-center space-x-3">
                <button id="btn-rules" class="px-3 py-1.5 rounded-lg bg-dark-700 hover:bg-dark-600 text-xs font-medium text-slate-300 transition flex items-center gap-1.5 border border-slate-700/50">
                    <i class="fa-solid fa-book-open text-trading-accent"></i>
                    <span>Rules</span>
                </button>
                <button id="btn-history" class="px-3 py-1.5 rounded-lg bg-dark-700 hover:bg-dark-600 text-xs font-medium text-slate-300 transition flex items-center gap-1.5 border border-slate-700/50">
                    <i class="fa-solid fa-list-check text-trading-gold"></i>
                    <span>Log</span>
                </button>
                <button id="btn-restart-game" class="px-3 py-1.5 rounded-lg bg-red-500/10 hover:bg-red-500/20 text-xs font-medium text-red-400 border border-red-500/30 transition">
                    <i class="fa-solid fa-rotate-right mr-1"></i> Reset
                </button>
            </div>
        </div>
    </header>

    <!-- Main Game Container -->
    <main class="flex-1 max-w-7xl w-full mx-auto p-4 lg:p-6 grid grid-cols-1 lg:grid-cols-12 gap-6">

        <!-- LEFT COLUMN: Market Dashboard & Card Deck (7 Cols) -->
        <div class="lg:col-span-7 flex flex-col space-y-6">

            <!-- Season & Round Info Header -->
            <div class="bg-dark-800 rounded-2xl p-5 border border-dark-700 shadow-xl flex flex-col sm:flex-row items-center justify-between gap-4">
                <div class="flex items-center gap-4 w-full sm:w-auto justify-between">
                    <div>
                        <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Current Season</span>
                        <div class="text-2xl font-black font-mono text-white flex items-center gap-2">
                            Day <span id="current-day" class="text-trading-accent">1</span> <span class="text-slate-500 text-base font-normal">/ 22</span>
                        </div>
                    </div>
                    <div class="h-10 w-px bg-dark-700 hidden sm:block"></div>
                    <div>
                        <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Market Status</span>
                        <div id="day-type-badge" class="flex items-center gap-1.5 mt-0.5">
                            <span class="px-2.5 py-1 rounded-md text-xs font-bold bg-slate-700 text-slate-200 border border-slate-600 flex items-center gap-1">
                                <i class="fa-solid fa-calendar-day"></i> Standard Day
                            </span>
                        </div>
                    </div>
                </div>

                <!-- Catalyst Indicator Banner -->
                <div id="catalyst-indicator" class="w-full sm:w-auto px-4 py-2.5 rounded-xl bg-slate-900/80 border border-dark-700 flex items-center justify-center gap-3">
                    <div class="text-right">
                        <div class="text-[10px] font-mono text-slate-400 uppercase">Catalyst Boost</div>
                        <div id="catalyst-bonus-text" class="text-xs font-bold text-slate-400">+0 Pips (None)</div>
                    </div>
                    <div id="catalyst-icon" class="w-8 h-8 rounded-lg bg-dark-700 flex items-center justify-center text-slate-500">
                        <i class="fa-solid fa-bolt text-sm"></i>
                    </div>
                </div>
            </div>

            <!-- Card Drawing Arena -->
            <div class="bg-dark-800 rounded-2xl p-6 border border-dark-700 shadow-xl flex flex-col items-center justify-center min-h-[320px] relative overflow-hidden">
                <div class="absolute inset-0 bg-gradient-to-b from-blue-500/5 to-transparent pointer-events-none"></div>

                <div id="phase-instruction" class="text-sm font-semibold text-slate-400 mb-6 flex items-center gap-2 bg-dark-900/80 px-4 py-1.5 rounded-full border border-dark-700">
                    <i class="fa-solid fa-circle-info text-trading-accent"></i>
                    <span>Phase 1: Configure & Place Your Order Below</span>
                </div>

                <!-- Cards Arena Grid -->
                <div class="grid grid-cols-2 gap-6 sm:gap-12 w-full max-w-md">
                    
                    <!-- Event Card Component -->
                    <div class="flex flex-col items-center">
                        <span class="text-xs font-bold text-slate-400 uppercase tracking-wider mb-2 flex items-center gap-1">
                            <i class="fa-solid fa-globe text-indigo-400"></i> Event Card
                        </span>
                        <div id="event-card-container" class="w-32 h-44 sm:w-36 sm:h-52 perspective-1000">
                            <div id="event-card" class="w-full h-full relative transform-style-3d transition-transform duration-700 rounded-xl shadow-2xl border-2 border-slate-700">
                                <!-- Card Front (Hidden default back) -->
                                <div class="absolute inset-0 w-full h-full rounded-xl bg-gradient-to-br from-indigo-900 to-slate-900 border-2 border-indigo-500/30 flex flex-col items-center justify-center p-3 text-center backface-hidden">
                                    <i class="fa-solid fa-shield-halved text-3xl text-indigo-400/50 mb-2"></i>
                                    <span class="text-[11px] font-mono font-bold text-indigo-300/70 uppercase">Macro Event</span>
                                    <span class="text-[9px] text-slate-500 mt-1">Pending Draw...</span>
                                </div>
                                <!-- Card Back (Revealed Outcome) -->
                                <div id="event-card-back" class="absolute inset-0 w-full h-full rounded-xl bg-slate-900 border-2 border-slate-600 flex flex-col justify-between p-3 rotate-y-180 backface-hidden">
                                    <div class="flex justify-between items-start">
                                        <span id="event-card-rank" class="font-black text-lg">J</span>
                                        <span id="event-card-suit-icon" class="text-base">♥️</span>
                                    </div>
                                    <div class="text-center my-auto">
                                        <div id="event-country-badge" class="text-[9px] font-bold uppercase tracking-wider px-1.5 py-0.5 rounded bg-slate-800 text-slate-300 mb-1 inline-block">USA</div>
                                        <div id="event-card-title" class="text-[11px] font-bold leading-tight text-white">Interest Rates</div>
                                        <div id="event-card-modifier" class="text-xs font-black text-trading-gold mt-1">+100 Pips</div>
                                    </div>
                                    <div class="flex justify-between items-end rotate-180">
                                        <span id="event-card-rank-sub" class="font-black text-lg">J</span>
                                        <span id="event-card-suit-icon-sub" class="text-base">♥️</span>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Money Card Component -->
                    <div class="flex flex-col items-center">
                        <span class="text-xs font-bold text-slate-400 uppercase tracking-wider mb-2 flex items-center gap-1">
                            <i class="fa-solid fa-coins text-emerald-400"></i> Money Card
                        </span>
                        <div id="money-card-container" class="w-32 h-44 sm:w-36 sm:h-52 perspective-1000">
                            <div id="money-card" class="w-full h-full relative transform-style-3d transition-transform duration-700 rounded-xl shadow-2xl border-2 border-slate-700">
                                <!-- Card Front -->
                                <div class="absolute inset-0 w-full h-full rounded-xl bg-gradient-to-br from-emerald-900 to-slate-900 border-2 border-emerald-500/30 flex flex-col items-center justify-center p-3 text-center backface-hidden">
                                    <i class="fa-solid fa-vault text-3xl text-emerald-400/50 mb-2"></i>
                                    <span class="text-[11px] font-mono font-bold text-emerald-300/70 uppercase">Base Vector</span>
                                    <span class="text-[9px] text-slate-500 mt-1">Pending Draw...</span>
                                </div>
                                <!-- Card Back -->
                                <div id="money-card-back" class="absolute inset-0 w-full h-full rounded-xl bg-slate-900 border-2 border-slate-600 flex flex-col justify-between p-3 rotate-y-180 backface-hidden">
                                    <div class="flex justify-between items-start">
                                        <span id="money-card-rank" class="font-black text-lg">7</span>
                                        <span id="money-card-suit-icon" class="text-base">♦️</span>
                                    </div>
                                    <div class="text-center my-auto">
                                        <div id="money-card-direction" class="text-[10px] font-extrabold uppercase tracking-wider px-2 py-0.5 rounded bg-red-500/20 text-red-400 border border-red-500/30 mb-1 inline-block">USD Strong</div>
                                        <div id="money-card-pips" class="text-sm font-black text-white">700 Pips</div>
                                    </div>
                                    <div class="flex justify-between items-end rotate-180">
                                        <span id="money-card-rank-sub" class="font-black text-lg">7</span>
                                        <span id="money-card-suit-icon-sub" class="text-base">♦️</span>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Result Banner (Hidden initially) -->
                <div id="market-result-banner" class="mt-6 w-full max-w-lg p-3 rounded-xl bg-dark-900/90 border border-dark-700 hidden text-center flex-col items-center justify-center">
                    <div class="text-[11px] font-mono uppercase text-slate-400">Round Outcome</div>
                    <div id="result-summary-text" class="text-sm font-bold text-white mt-0.5">---</div>
                    <div id="result-pips-text" class="text-xs font-mono font-semibold text-trading-accent mt-0.5">0 Pips Total Movement</div>
                </div>
            </div>

            <!-- Live Calendar Schedule Tracker (22 Days preview) -->
            <div class="bg-dark-800 rounded-2xl p-4 border border-dark-700 shadow-xl">
                <div class="flex items-center justify-between mb-3">
                    <span class="text-xs font-bold text-slate-300 uppercase tracking-wider flex items-center gap-1.5">
                        <i class="fa-solid fa-calendar-days text-trading-accent"></i> 22-Day Market Schedule
                    </span>
                    <span class="text-[11px] text-slate-400 font-mono">💥 = Catalyst Day (+100 pips)</span>
                </div>
                <div id="calendar-grid" class="grid grid-cols-11 gap-1.5 text-center">
                    <!-- Populated dynamically via JS -->
                </div>
            </div>

        </div>

        <!-- RIGHT COLUMN: User Control & Bot State (5 Cols) -->
        <div class="lg:col-span-5 flex flex-col space-y-6">

            <!-- Scoreboard: Player vs Bot -->
            <div class="grid grid-cols-2 gap-4">
                <!-- Human Player Card -->
                <div class="bg-dark-800 rounded-2xl p-4 border border-dark-700 shadow-xl relative overflow-hidden">
                    <div class="absolute top-0 right-0 w-16 h-16 bg-blue-500/10 rounded-bl-full pointer-events-none"></div>
                    <div class="flex items-center gap-2 mb-2">
                        <div class="w-6 h-6 rounded-full bg-blue-500/20 text-blue-400 flex items-center justify-center text-xs font-bold">
                            <i class="fa-solid fa-user"></i>
                        </div>
                        <span class="text-xs font-bold text-slate-300">You (Human)</span>
                    </div>
                    <div class="text-2xl font-black font-mono text-white" id="player-networth">$100.00</div>
                    <div class="flex items-center justify-between text-[11px] text-slate-400 mt-2 pt-2 border-t border-dark-700">
                        <span>Available Cash:</span>
                        <span class="font-mono font-semibold text-slate-200" id="player-cash">$100.00</span>
                    </div>
                </div>

                <!-- AI Bot Card -->
                <div class="bg-dark-800 rounded-2xl p-4 border border-dark-700 shadow-xl relative overflow-hidden">
                    <div class="absolute top-0 right-0 w-16 h-16 bg-purple-500/10 rounded-bl-full pointer-events-none"></div>
                    <div class="flex items-center gap-2 mb-2">
                        <div class="w-6 h-6 rounded-full bg-purple-500/20 text-purple-400 flex items-center justify-center text-xs font-bold">
                            <i class="fa-solid fa-robot"></i>
                        </div>
                        <span class="text-xs font-bold text-slate-300">GenAI Bot</span>
                    </div>
                    <div class="text-2xl font-black font-mono text-white" id="bot-networth">$100.00</div>
                    <div class="flex items-center justify-between text-[11px] text-slate-400 mt-2 pt-2 border-t border-dark-700">
                        <span>Position State:</span>
                        <span class="font-mono font-semibold text-slate-200" id="bot-status-text">Ready</span>
                    </div>
                </div>
            </div>

            <!-- Position Carrying Warning Banner (If holding position) -->
            <div id="carrying-position-card" class="bg-amber-500/10 border border-amber-500/30 rounded-2xl p-4 hidden">
                <div class="flex items-start gap-3">
                    <i class="fa-solid fa-triangle-exclamation text-amber-400 text-lg mt-0.5"></i>
                    <div class="text-xs">
                        <span class="font-bold text-amber-300">Active Rollover Position Locked!</span>
                        <p class="text-slate-300 mt-1 leading-relaxed">
                            You are carrying over a position of <span id="carried-dir-text" class="font-bold">LONG USD</span> ($<span id="carried-size-text">0</span> position size) with an unrealized loss of $<span id="carried-loss-text">0.00</span>.
                        </p>
                    </div>
                </div>
            </div>

            <!-- Order Placement Form Panel -->
            <div class="bg-dark-800 rounded-2xl p-5 border border-dark-700 shadow-xl flex-1 flex flex-col justify-between">
                <div>
                    <div class="flex items-center justify-between mb-4 pb-3 border-b border-dark-700">
                        <span class="text-sm font-bold text-white flex items-center gap-2">
                            <i class="fa-solid fa-sliders text-trading-accent"></i> Order Desk
                        </span>
                        <span class="text-[11px] text-slate-400 font-mono">Leverage: <strong class="text-trading-accent">25x</strong></span>
                    </div>

                    <!-- Open Order Parameters (If no active carried position) -->
                    <div id="order-form-controls" class="space-y-4">
                        <!-- Direction Selection -->
                        <div>
                            <label class="block text-xs font-bold text-slate-400 uppercase tracking-wider mb-2">1. Select Pair Direction</label>
                            <div class="grid grid-cols-2 gap-3">
                                <button type="button" id="btn-select-usd" class="py-2.5 px-3 rounded-xl border-2 border-slate-700 bg-dark-900 hover:border-red-500/50 text-slate-300 font-bold text-xs flex items-center justify-center gap-2 transition">
                                    <span class="w-3 h-3 rounded-full bg-red-500"></span> Long USD (Red 🔴)
                                </button>
                                <button type="button" id="btn-select-jpy" class="py-2.5 px-3 rounded-xl border-2 border-slate-700 bg-dark-900 hover:border-slate-500 text-slate-300 font-bold text-xs flex items-center justify-center gap-2 transition">
                                    <span class="w-3 h-3 rounded-full bg-slate-100"></span> Long JPY (Black ⬛)
                                </button>
                            </div>
                        </div>

                        <!-- 3-Pile Capital Allocator -->
                        <div class="space-y-3 pt-2">
                            <label class="block text-xs font-bold text-slate-400 uppercase tracking-wider">2. Capital Allocation (3 Piles)</label>

                            <!-- Bet Pile Input -->
                            <div class="bg-dark-900 p-3 rounded-xl border border-dark-700">
                                <div class="flex justify-between items-center text-xs mb-1">
                                    <span class="text-slate-300 font-semibold flex items-center gap-1">
                                        <i class="fa-solid fa-dice-d6 text-trading-accent"></i> Bet (Principal Collateral)
                                    </span>
                                    <span class="font-mono text-trading-accent font-bold" id="bet-display-val">$5.00</span>
                                </div>
                                <input type="range" id="input-bet-range" min="1" max="100" step="1" value="5" class="w-full accent-blue-500 cursor-pointer">
                                <div class="flex justify-between text-[10px] text-slate-500 font-mono mt-1">
                                    <span>$1 ($25 Exposure)</span>
                                    <span id="exposure-val" class="text-slate-300 font-bold">Total Exposure: $125.00</span>
                                </div>
                            </div>

                            <!-- Collateral Buffer Input -->
                            <div class="bg-dark-900 p-3 rounded-xl border border-dark-700">
                                <div class="flex justify-between items-center text-xs mb-1">
                                    <span class="text-slate-300 font-semibold flex items-center gap-1">
                                        <i class="fa-solid fa-shield-halved text-emerald-400"></i> Collateral Buffer (Margin Cushion)
                                    </span>
                                    <span class="font-mono text-emerald-400 font-bold" id="collateral-display-val">$15.00</span>
                                </div>
                                <input type="range" id="input-collateral-range" min="0" max="100" step="1" value="15" class="w-full accent-emerald-500 cursor-pointer">
                                <div class="text-[10px] text-slate-500 mt-1">Absorbs negative pip swings before liquidation occurs.</div>
                            </div>

                            <!-- Uninvested Cash Summary -->
                            <div class="flex justify-between items-center px-3 py-2 bg-dark-900/50 rounded-lg text-xs font-mono border border-dark-700/50">
                                <span class="text-slate-400">Uninvested Safe Reserve:</span>
                                <span class="font-bold text-white" id="reserve-display-val">$80.00</span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Submit / Execute Trade Button -->
                <div class="mt-6">
                    <button id="btn-execute-round" disabled class="w-full py-3.5 px-4 rounded-xl font-bold text-sm text-white bg-trading-accent hover:bg-blue-600 disabled:opacity-50 disabled:cursor-not-allowed shadow-lg shadow-blue-500/20 transition flex items-center justify-center gap-2">
                        <i class="fa-solid fa-play"></i>
                        <span>Confirm Order & Execute Round</span>
                    </button>
                </div>
            </div>

        </div>

    </main>

    <!-- Modal: Settlement & Rollover Options -->
    <div id="modal-settlement" class="fixed inset-0 bg-dark-900/80 backdrop-blur-md z-50 flex items-center justify-center p-4 hidden">
        <div class="bg-dark-800 border border-dark-700 rounded-2xl max-w-md w-full p-6 shadow-2xl relative">
            <h3 id="modal-settlement-title" class="text-lg font-bold text-white mb-1 flex items-center gap-2">
                <i class="fa-solid fa-circle-exclamation text-amber-400"></i> Position Loss Settlement
            </h3>
            <p id="modal-settlement-desc" class="text-xs text-slate-300 mb-4 leading-relaxed">
                Your trade experienced an adverse move. Loss is within your Collateral Buffer limit. Choose how to handle your position:
            </p>

            <div class="bg-dark-900 p-3.5 rounded-xl border border-dark-700 mb-5 font-mono text-xs space-y-1.5">
                <div class="flex justify-between"><span class="text-slate-400">Unrealized Loss:</span><span id="settle-loss-amt" class="text-red-400 font-bold">-$0.00</span></div>
                <div class="flex justify-between"><span class="text-slate-400">Collateral Buffer:</span><span id="settle-buffer-amt" class="text-emerald-400 font-bold">$0.00</span></div>
            </div>

            <div class="space-y-3">
                <!-- Option A: Close Position -->
                <button id="btn-settle-close" class="w-full py-3 px-4 rounded-xl bg-dark-700 hover:bg-dark-600 text-slate-200 text-xs font-bold border border-slate-600 flex items-center justify-between transition">
                    <div class="text-left">
                        <div class="text-white">Option A: Settle & Close Position</div>
                        <div class="text-[10px] text-slate-400 font-normal">Deduct loss from Collateral, release remaining funds. No fee.</div>
                    </div>
                    <i class="fa-solid fa-check text-slate-400"></i>
                </button>

                <!-- Option B: Carry Over -->
                <button id="btn-settle-rollover" class="w-full py-3 px-4 rounded-xl bg-amber-500/10 hover:bg-amber-500/20 border border-amber-500/30 text-amber-300 text-xs font-bold flex items-center justify-between transition">
                    <div class="text-left">
                        <div class="text-amber-200">Option B: Roll Over Position ($5 Fee)</div>
                        <div class="text-[10px] text-amber-400/80 font-normal">Pay $5 carrying fee. Hold position into next day to recover.</div>
                    </div>
                    <i class="fa-solid fa-arrows-rotate text-amber-400"></i>
                </button>
            </div>
        </div>
    </div>

    <!-- Modal: Rules Cheat Sheet -->
    <div id="modal-rules" class="fixed inset-0 bg-dark-900/80 backdrop-blur-md z-50 flex items-center justify-center p-4 hidden">
        <div class="bg-dark-800 border border-dark-700 rounded-2xl max-w-xl w-full p-6 shadow-2xl relative max-h-[85vh] overflow-y-auto">
            <button id="btn-close-rules" class="absolute top-4 right-4 text-slate-400 hover:text-white text-lg">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <h3 class="text-lg font-bold text-white mb-4 flex items-center gap-2">
                <i class="fa-solid fa-book-open text-trading-accent"></i> Forex Trading Rules (USD/JPY)
            </h3>

            <div class="space-y-4 text-xs text-slate-300 leading-relaxed">
                <div class="bg-dark-900 p-3 rounded-xl border border-dark-700">
                    <h4 class="font-bold text-white text-sm mb-1">1. Deck & Market Mechanics</h4>
                    <p>• <strong>Money Cards (2-10):</strong> Set base direction & pips. Red = USD Stronger 🔴, Black = JPY Stronger ⬛. (1 point = 100 pips).</p>
                    <p class="mt-1">• <strong>Event Cards (J, Q, K, A):</strong> Adds volatility. Jack (+100), Queen (+200), King (+300), Ace (+400 pips). Suit sets country (Red = USA, Black = Japan).</p>
                    <p class="mt-1">• <strong>Catalyst Days (8/22 Days):</strong> High volatility days add an extra +1 point (+100 pips) to total outcome.</p>
                </div>

                <div class="bg-dark-900 p-3 rounded-xl border border-dark-700">
                    <h4 class="font-bold text-white text-sm mb-1">2. 3-Pile Capital Allocation</h4>
                    <p>• <strong>Bet:</strong> Collateral used for trade position (25x leverage). $1 bet = $25 market position.</p>
                    <p class="mt-1">• <strong>Collateral Buffer:</strong> Dedicated shock absorber cash against adverse pip moves.</p>
                    <p class="mt-1">• <strong>Uninvested Reserve:</strong> Safe liquid cash untouched by current market moves.</p>
                </div>

                <div class="bg-dark-900 p-3 rounded-xl border border-dark-700">
                    <h4 class="font-bold text-white text-sm mb-1">3. Liquidation & Rollover</h4>
                    <p>• <strong>Liquidation:</strong> If adverse loss exceeds your Collateral Buffer, you forfeit your entire Bet + Collateral Buffer to the bank!</p>
                    <p class="mt-1">• <strong>Rollover ($5 Fee):</strong> If loss is within Collateral Buffer, pay $5 cash fee to lock position and carry it into next day.</p>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal: Trade Log History -->
    <div id="modal-history" class="fixed inset-0 bg-dark-900/80 backdrop-blur-md z-50 flex items-center justify-center p-4 hidden">
        <div class="bg-dark-800 border border-dark-700 rounded-2xl max-w-2xl w-full p-6 shadow-2xl relative max-h-[85vh] flex flex-col">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-lg font-bold text-white flex items-center gap-2">
                    <i class="fa-solid fa-list-check text-trading-gold"></i> Season Trading History Log
                </h3>
                <button id="btn-close-history" class="text-slate-400 hover:text-white text-lg">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div id="history-list-container" class="overflow-y-auto flex-1 space-y-2 pr-1">
                <p class="text-xs text-slate-500 text-center py-6">No trades executed yet in this season.</p>
            </div>
        </div>
    </div>

    <!-- Modal: Game Over / Season Summary -->
    <div id="modal-gameover" class="fixed inset-0 bg-dark-900/90 backdrop-blur-md z-50 flex items-center justify-center p-4 hidden">
        <div class="bg-dark-800 border border-dark-700 rounded-2xl max-w-md w-full p-6 shadow-2xl text-center relative">
            <div id="gameover-icon" class="w-16 h-16 rounded-full bg-trading-gold/20 text-trading-gold flex items-center justify-center text-3xl mx-auto mb-4">
                <i class="fa-solid fa-trophy"></i>
            </div>
            <h2 id="gameover-title" class="text-2xl font-black text-white mb-1">Season Completed!</h2>
            <p id="gameover-subtitle" class="text-xs text-slate-400 mb-6">22 Trading Days Finished</p>

            <div class="bg-dark-900 p-4 rounded-xl border border-dark-700 space-y-3 font-mono text-xs mb-6">
                <div class="flex justify-between items-center">
                    <span class="text-slate-400">Your Final Net Worth:</span>
                    <span id="go-player-net" class="text-white font-bold text-sm">$0.00</span>
                </div>
                <div class="flex justify-between items-center">
                    <span class="text-slate-400">GenAI Bot Net Worth:</span>
                    <span id="go-bot-net" class="text-slate-300 font-bold">$0.00</span>
                </div>
                <div class="pt-2 border-t border-dark-700 flex justify-between items-center text-sm">
                    <span class="text-slate-300">Winner:</span>
                    <span id="go-winner-badge" class="font-extrabold text-trading-green">YOU WIN!</span>
                </div>
            </div>

            <button id="btn-play-again" class="w-full py-3.5 px-4 rounded-xl font-bold text-sm text-white bg-trading-accent hover:bg-blue-600 shadow-lg shadow-blue-500/20 transition">
                Start New 22-Day Season
            </button>
        </div>
    </div>

    <!-- JavaScript Game Engine -->
    <script>
        // Game Constants & Configuration
        const MAX_DAYS = 22;
        const CATALYST_DAYS = [2, 4, 6, 8, 10, 12, 14, 16]; // High Volatility Days
        const LEVERAGE = 25;
        const ROLLOVER_FEE = 5;

        // Card Decks Definitions
        const EVENT_CARDS_DEF = [
            { rank: 'J', title: 'Interest Rates Rising', mod: 1, pips: 100 },
            { rank: 'Q', title: 'Bank Cyberattack', mod: 2, pips: 200 },
            { rank: 'K', title: 'Inflation & Deficit', mod: 3, pips: 300 },
            { rank: 'A', title: 'Natural Disaster', mod: 4, pips: 400 }
        ];

        const SUITS = [
            { icon: '♥️', color: 'red', country: 'USA', dir: 'USD' },
            { icon: '♦️', color: 'red', country: 'USA', dir: 'USD' },
            { icon: '♠️', color: 'black', country: 'JAPAN', dir: 'JPY' },
            { icon: '♣️', color: 'black', country: 'JAPAN', dir: 'JPY' }
        ];

        // State Engine
        let gameState = {
            currentDay: 1,
            player: {
                cash: 100,
                netWorth: 100,
                activePosition: null, // { dir: 'USD'|'JPY', bet: 0, exposure: 0, collateral: 0, lossCarried: 0 }
            },
            bot: {
                cash: 100,
                netWorth: 100,
                activePosition: null
            },
            history: [],
            pendingSelection: {
                direction: null, // 'USD' or 'JPY'
                bet: 5,
                collateral: 15
            }
        };

        // DOM Elements References
        const dom = {
            currentDay: document.getElementById('current-day'),
            dayTypeBadge: document.getElementById('day-type-badge'),
            catalystBonusText: document.getElementById('catalyst-bonus-text'),
            catalystIcon: document.getElementById('catalyst-icon'),
            calendarGrid: document.getElementById('calendar-grid'),
            
            playerNetworth: document.getElementById('player-networth'),
            playerCash: document.getElementById('player-cash'),
            botNetworth: document.getElementById('bot-networth'),
            botStatusText: document.getElementById('bot-status-text'),

            btnSelectUsd: document.getElementById('btn-select-usd'),
            btnSelectJpy: document.getElementById('btn-select-jpy'),
            inputBetRange: document.getElementById('input-bet-range'),
            betDisplayVal: document.getElementById('bet-display-val'),
            exposureVal: document.getElementById('exposure-val'),
            inputCollateralRange: document.getElementById('input-collateral-range'),
            collateralDisplayVal: document.getElementById('collateral-display-val'),
            reserveDisplayVal: document.getElementById('reserve-display-val'),
            btnExecuteRound: document.getElementById('btn-execute-round'),

            eventCard: document.getElementById('event-card'),
            eventCardBack: document.getElementById('event-card-back'),
            moneyCard: document.getElementById('money-card'),
            moneyCardBack: document.getElementById('money-card-back'),
            
            phaseInstruction: document.getElementById('phase-instruction'),
            marketResultBanner: document.getElementById('market-result-banner'),
            resultSummaryText: document.getElementById('result-summary-text'),
            resultPipsText: document.getElementById('result-pips-text'),

            carryingPositionCard: document.getElementById('carrying-position-card'),
            carriedDirText: document.getElementById('carried-dir-text'),
            carriedSizeText: document.getElementById('carried-size-text'),
            carriedLossText: document.getElementById('carried-loss-text'),
            orderFormControls: document.getElementById('order-form-controls'),

            // Modals
            modalSettlement: document.getElementById('modal-settlement'),
            modalRules: document.getElementById('modal-rules'),
            modalHistory: document.getElementById('modal-history'),
            modalGameover: document.getElementById('modal-gameover'),
            historyListContainer: document.getElementById('history-list-container')
        };

        // Initialization
        window.addEventListener('DOMContentLoaded', () => {
            initCalendar();
            setupEventListeners();
            updateUI();
        });

        // Setup 22-Day Calendar Grid
        function initCalendar() {
            dom.calendarGrid.innerHTML = '';
            for (let i = 1; i <= MAX_DAYS; i++) {
                const isCatalyst = CATALYST_DAYS.includes(i);
                const dayEl = document.createElement('div');
                dayEl.id = `cal-day-${i}`;
                dayEl.className = `p-1.5 rounded-lg border text-[10px] font-mono flex flex-col items-center justify-center transition-all ${
                    isCatalyst 
                        ? 'bg-amber-500/10 border-amber-500/30 text-amber-300 font-bold' 
                        : 'bg-dark-900 border-dark-700 text-slate-400'
                }`;
                dayEl.innerHTML = `
                    <span>D${i}</span>
                    <span class="text-[9px]">${isCatalyst ? '💥' : '•'}</span>
                `;
                dom.calendarGrid.appendChild(dayEl);
            }
        }

        // Attach Event Listeners
        function setupEventListeners() {
            // Direction Selectors
            dom.btnSelectUsd.addEventListener('click', () => setDirection('USD'));
            dom.btnSelectJpy.addEventListener('click', () => setDirection('JPY'));

            // Input Ranges
            dom.inputBetRange.addEventListener('input', (e) => {
                gameState.pendingSelection.bet = parseInt(e.target.value) || 1;
                adjustAllocations('bet');
            });

            dom.inputCollateralRange.addEventListener('input', (e) => {
                gameState.pendingSelection.collateral = parseInt(e.target.value) || 0;
                adjustAllocations('collateral');
            });

            // Execute Round Button
            dom.btnExecuteRound.addEventListener('click', executeRound);

            // Modal Toggles
            document.getElementById('btn-rules').addEventListener('click', () => dom.modalRules.classList.remove('hidden'));
            document.getElementById('btn-close-rules').addEventListener('click', () => dom.modalRules.classList.add('hidden'));
            
            document.getElementById('btn-history').addEventListener('click', () => {
                renderHistoryLog();
                dom.modalHistory.classList.remove('hidden');
            });
            document.getElementById('btn-close-history').addEventListener('click', () => dom.modalHistory.classList.add('hidden'));

            document.getElementById('btn-restart-game').addEventListener('click', resetGame);
            document.getElementById('btn-play-again').addEventListener('click', () => {
                dom.modalGameover.classList.add('hidden');
                resetGame();
            });
        }

        // Handle Direction Selection
        function setDirection(dir) {
            gameState.pendingSelection.direction = dir;
            if (dir === 'USD') {
                dom.btnSelectUsd.classList.add('border-red-500', 'bg-red-500/10', 'text-white');
                dom.btnSelectUsd.classList.remove('border-slate-700', 'bg-dark-900', 'text-slate-300');
                dom.btnSelectJpy.classList.remove('border-slate-100', 'bg-slate-100/10', 'text-white');
                dom.btnSelectJpy.classList.add('border-slate-700', 'bg-dark-900', 'text-slate-300');
            } else {
                dom.btnSelectJpy.classList.add('border-slate-100', 'bg-slate-100/10', 'text-white');
                dom.btnSelectJpy.classList.remove('border-slate-700', 'bg-dark-900', 'text-slate-300');
                dom.btnSelectUsd.classList.remove('border-red-500', 'bg-red-500/10', 'text-white');
                dom.btnSelectUsd.classList.add('border-slate-700', 'bg-dark-900', 'text-slate-300');
            }
            validateOrderForm();
        }

        // Balance 3-Pile Allocations dynamically
        function adjustAllocations(changedField) {
            const availCash = gameState.player.cash;
            let bet = gameState.pendingSelection.bet;
            let collateral = gameState.pendingSelection.collateral;

            if (bet + collateral > availCash) {
                if (changedField === 'bet') {
                    collateral = Math.max(0, availCash - bet);
                    gameState.pendingSelection.collateral = collateral;
                    dom.inputCollateralRange.value = collateral;
                } else {
                    bet = Math.max(1, availCash - collateral);
                    gameState.pendingSelection.bet = bet;
                    dom.inputBetRange.value = bet;
                }
            }

            updateAllocationDisplays();
            validateOrderForm();
        }

        // Update Slider and Text Displays
        function updateAllocationDisplays() {
            const bet = gameState.pendingSelection.bet;
            const collateral = gameState.pendingSelection.collateral;
            const reserve = Math.max(0, gameState.player.cash - bet - collateral);
            const exposure = bet * LEVERAGE;

            dom.betDisplayVal.textContent = `$${bet.toFixed(2)}`;
            dom.exposureVal.textContent = `Total Exposure: $${exposure.toFixed(2)}`;
            dom.collateralDisplayVal.textContent = `$${collateral.toFixed(2)}`;
            dom.reserveDisplayVal.textContent = `$${reserve.toFixed(2)}`;
            
            dom.inputBetRange.max = Math.max(1, gameState.player.cash);
            dom.inputCollateralRange.max = Math.max(0, gameState.player.cash - bet);
        }

        // Validate if ready to submit
        function validateOrderForm() {
            if (gameState.player.activePosition) {
                dom.btnExecuteRound.disabled = false;
                return;
            }
            const isValid = gameState.pendingSelection.direction !== null && 
                            (gameState.pendingSelection.bet + gameState.pendingSelection.collateral <= gameState.player.cash);
            dom.btnExecuteRound.disabled = !isValid;
        }

        // Core Round Execution Logic
        function executeRound() {
            dom.btnExecuteRound.disabled = true;

            // 1. Establish Positions
            let playerPos = gameState.player.activePosition;
            if (!playerPos) {
                const bet = gameState.pendingSelection.bet;
                const collateral = gameState.pendingSelection.collateral;
                playerPos = {
                    dir: gameState.pendingSelection.direction,
                    bet: bet,
                    exposure: bet * LEVERAGE,
                    collateral: collateral,
                    lossCarried: 0
                };
                gameState.player.activePosition = playerPos;
            }

            // AI Bot Decides Position
            const botPos = getBotDecision();
            gameState.bot.activePosition = botPos;

            // 2. Draw Cards & Determine Outcome
            const isCatalyst = CATALYST_DAYS.includes(gameState.currentDay);
            const eventCard = drawEventCard();
            const moneyCard = drawMoneyCard();

            // Total Movement Calculation
            const basePoints = moneyCard.rankValue;
            const eventMod = eventCard.def.mod;
            const catalystMod = isCatalyst ? 1 : 0;
            const totalPoints = basePoints + eventMod + catalystMod;
            const totalPips = totalPoints * 100;
            const marketDir = moneyCard.suit.dir; // USD or JPY

            // 3. Trigger Flip Animations
            animateCardFlip(eventCard, moneyCard, () => {
                // Settle Round Results after cards flip
                settleRound(marketDir, totalPoints, totalPips, eventCard, moneyCard, isCatalyst);
            });
        }

        // Generate Bot Trade Decision
        function getBotDecision() {
            if (gameState.bot.activePosition) {
                return gameState.bot.activePosition; // Hold active carried position
            }
            const botCash = gameState.bot.cash;
            const isCatalyst = CATALYST_DAYS.includes(gameState.currentDay);

            // Bot strategy: More aggressive on Catalyst Days
            const dir = Math.random() > 0.5 ? 'USD' : 'JPY';
            const betPct = isCatalyst ? 0.3 : 0.15;
            const bet = Math.max(1, Math.floor(botCash * betPct));
            const collateral = Math.max(2, Math.floor(botCash * 0.2));

            return {
                dir: dir,
                bet: bet,
                exposure: bet * LEVERAGE,
                collateral: collateral,
                lossCarried: 0
            };
        }

        // Draw Cards Logic
        function drawEventCard() {
            const def = EVENT_CARDS_DEF[Math.floor(Math.random() * EVENT_CARDS_DEF.length)];
            const suit = SUITS[Math.floor(Math.random() * SUITS.length)];
            return { def, suit };
        }

        function drawMoneyCard() {
            const rankValue = Math.floor(Math.random() * 9) + 2; // 2 to 10
            const suit = SUITS[Math.floor(Math.random() * SUITS.length)];
            return { rankValue, suit };
        }

        // Flip Animations
        function animateCardFlip(eventCard, moneyCard, callback) {
            // Render Event Back
            const evColor = eventCard.suit.color === 'red' ? 'text-red-500' : 'text-slate-100';
            dom.eventCardBack.querySelectorAll('#event-card-rank, #event-card-rank-sub').forEach(el => {
                el.textContent = eventCard.def.rank;
                el.className = `font-black text-lg ${evColor}`;
            });
            dom.eventCardBack.querySelectorAll('#event-card-suit-icon, #event-card-suit-icon-sub').forEach(el => el.textContent = eventCard.suit.icon);
            document.getElementById('event-country-badge').textContent = eventCard.suit.country;
            document.getElementById('event-card-title').textContent = eventCard.def.title;
            document.getElementById('event-card-modifier').textContent = `+${eventCard.def.pips} Pips`;

            // Render Money Back
            const mColor = moneyCard.suit.color === 'red' ? 'text-red-500' : 'text-slate-100';
            dom.moneyCardBack.querySelectorAll('#money-card-rank, #money-card-rank-sub').forEach(el => {
                el.textContent = moneyCard.rankValue;
                el.className = `font-black text-lg ${mColor}`;
            });
            dom.moneyCardBack.querySelectorAll('#money-card-suit-icon, #money-card-suit-icon-sub').forEach(el => el.textContent = moneyCard.suit.icon);
            
            const moneyDirBadge = document.getElementById('money-card-direction');
            if (moneyCard.suit.dir === 'USD') {
                moneyDirBadge.textContent = 'USD Strong';
                moneyDirBadge.className = 'text-[10px] font-extrabold uppercase px-2 py-0.5 rounded bg-red-500/20 text-red-400 border border-red-500/30 mb-1 inline-block';
            } else {
                moneyDirBadge.textContent = 'JPY Strong';
                moneyDirBadge.className = 'text-[10px] font-extrabold uppercase px-2 py-0.5 rounded bg-slate-700 text-slate-200 border border-slate-600 mb-1 inline-block';
            }
            document.getElementById('money-card-pips').textContent = `${moneyCard.rankValue * 100} Pips`;

            // Trigger CSS rotate
            dom.eventCard.classList.add('rotate-y-180');
            setTimeout(() => {
                dom.moneyCard.classList.add('rotate-y-180');
                setTimeout(callback, 800);
            }, 400);
        }

        // Settle Round Calculations
        function settleRound(marketDir, totalPoints, totalPips, eventCard, moneyCard, isCatalyst) {
            // Calculate Player PnL
            const playerPos = gameState.player.activePosition;
            const playerPnL = calculatePnL(playerPos, marketDir, totalPoints);

            // Calculate Bot PnL
            const botPos = gameState.bot.activePosition;
            const botPnL = calculatePnL(botPos, marketDir, totalPoints);

            // Process Bot Settlement
            processBotSettlement(botPnL);

            // Display Outcome Banner
            dom.marketResultBanner.classList.remove('hidden');
            dom.marketResultBanner.classList.add('flex');
            dom.resultSummaryText.textContent = `${marketDir === 'USD' ? '🔴 USD Strengthened' : '⬛ JPY Strengthened'} (+${totalPoints} Points)`;
            dom.resultPipsText.textContent = `${totalPips.toLocaleString()} Total Pip Movement`;

            // Log entry
            const logEntry = {
                day: gameState.currentDay,
                marketDir,
                totalPips,
                playerDir: playerPos.dir,
                playerPnL: playerPnL.pnl,
                botPnL: botPnL.pnl
            };
            gameState.history.unshift(logEntry);

            // Process Player Settlement Options
            if (playerPnL.status === 'WIN') {
                gameState.player.cash += playerPos.bet + playerPnL.pnl;
                gameState.player.activePosition = null;
                finishRound();
            } else if (playerPnL.status === 'LIQUIDATION') {
                // Loss > Buffer -> Wipe Bet & Collateral
                gameState.player.cash -= (playerPos.bet + playerPos.collateral);
                gameState.player.cash = Math.max(0, gameState.player.cash);
                gameState.player.activePosition = null;
                showNotification('🚨 LIQUIDATION! Loss exceeded your Collateral Buffer. Bet & Collateral forfeited!');
                finishRound();
            } else {
                // Loss <= Collateral Buffer -> Give Choice Modal (Close vs Rollover)
                promptSettlementOptions(playerPnL, playerPos);
            }
        }

        // PnL Calculation Helper
        function calculatePnL(pos, marketDir, totalPoints) {
            const isCorrect = pos.dir === marketDir;
            // 1 Point = 1% move on leveraged exposure
            const pnlAmount = pos.exposure * (totalPoints * 0.01);

            if (isCorrect) {
                const netPnL = pnlAmount - pos.lossCarried;
                return { status: netPnL >= 0 ? 'WIN' : 'LOSS_BUFFER', pnl: netPnL, lossAmt: 0 };
            } else {
                const totalLoss = pnlAmount + pos.lossCarried;
                if (totalLoss > pos.collateral) {
                    return { status: 'LIQUIDATION', pnl: -totalLoss, lossAmt: totalLoss };
                } else {
                    return { status: 'LOSS_BUFFER', pnl: -totalLoss, lossAmt: totalLoss };
                }
            }
        }

        // Process Bot Decisions on Losses
        function processBotSettlement(botPnL) {
            const pos = gameState.bot.activePosition;
            if (botPnL.status === 'WIN') {
                gameState.bot.cash += pos.bet + botPnL.pnl;
                gameState.bot.activePosition = null;
                dom.botStatusText.textContent = 'Profit Taken';
            } else if (botPnL.status === 'LIQUIDATION') {
                gameState.bot.cash -= (pos.bet + pos.collateral);
                gameState.bot.cash = Math.max(0, gameState.bot.cash);
                gameState.bot.activePosition = null;
                dom.botStatusText.textContent = 'Liquidated!';
            } else {
                // Bot decision: 50% chance to rollover if enough cash
                if (gameState.bot.cash >= ROLLOVER_FEE + 10) {
                    gameState.bot.cash -= ROLLOVER_FEE;
                    pos.lossCarried = botPnL.lossAmt;
                    dom.botStatusText.textContent = `Carrying -$${botPnL.lossAmt.toFixed(2)}`;
                } else {
                    gameState.bot.cash -= botPnL.lossAmt;
                    gameState.bot.activePosition = null;
                    dom.botStatusText.textContent = 'Loss Settled';
                }
            }
        }

        // Prompt User for Option A vs Option B
        function promptSettlementOptions(playerPnL, pos) {
            document.getElementById('settle-loss-amt').textContent = `-$${playerPnL.lossAmt.toFixed(2)}`;
            document.getElementById('settle-buffer-amt').textContent = `$${pos.collateral.toFixed(2)}`;
            
            dom.modalSettlement.classList.remove('hidden');

            const handleClose = () => {
                dom.modalSettlement.classList.add('hidden');
                gameState.player.cash -= playerPnL.lossAmt;
                gameState.player.activePosition = null;
                cleanupModalListeners();
                finishRound();
            };

            const handleRollover = () => {
                if (gameState.player.cash < ROLLOVER_FEE) {
                    alert('Not enough cash reserve to pay the $5 carrying fee!');
                    return;
                }
                dom.modalSettlement.classList.add('hidden');
                gameState.player.cash -= ROLLOVER_FEE;
                pos.lossCarried = playerPnL.lossAmt;
                cleanupModalListeners();
                finishRound();
            };

            function cleanupModalListeners() {
                document.getElementById('btn-settle-close').removeEventListener('click', handleClose);
                document.getElementById('btn-settle-rollover').removeEventListener('click', handleRollover);
            }

            document.getElementById('btn-settle-close').addEventListener('click', handleClose);
            document.getElementById('btn-settle-rollover').addEventListener('click', handleRollover);
        }

        // Finalize Round State & Advance Calendar
        function finishRound() {
            updateUI();

            // Check Bankruptcy Game Over
            if (gameState.player.cash <= 0) {
                triggerGameOver('Bankruptcy! You ran out of trading capital.');
                return;
            }

            // Check Season Completion
            if (gameState.currentDay >= MAX_DAYS) {
                triggerGameOver('22-Day Season Complete!');
                return;
            }

            // Prepare next day
            setTimeout(() => {
                gameState.currentDay++;
                resetCardsUI();
                updateUI();
            }, 1800);
        }

        // Reset Card Flip UI for next round
        function resetCardsUI() {
            dom.eventCard.classList.remove('rotate-y-180');
            dom.moneyCard.classList.remove('rotate-y-180');
            dom.marketResultBanner.classList.add('hidden');
            dom.marketResultBanner.classList.remove('flex');
            dom.phaseInstruction.innerHTML = `<i class="fa-solid fa-circle-info text-trading-accent"></i> Phase 1: Configure & Place Your Order Below`;
        }

        // Render Trading History Log
        function renderHistoryLog() {
            if (gameState.history.length === 0) {
                dom.historyListContainer.innerHTML = '<p class="text-xs text-slate-500 text-center py-6">No trades executed yet in this season.</p>';
                return;
            }
            dom.historyListContainer.innerHTML = gameState.history.map(item => `
                <div class="bg-dark-900 p-3 rounded-xl border border-dark-700 flex items-center justify-between text-xs">
                    <div>
                        <span class="font-bold text-slate-300">Day ${item.day}:</span>
                        <span class="${item.marketDir === 'USD' ? 'text-red-400' : 'text-slate-200'} font-semibold ml-1">
                            ${item.marketDir} +${item.totalPips} pips
                        </span>
                    </div>
                    <div class="flex items-center gap-4 font-mono">
                        <span>You: <strong class="${item.playerPnL >= 0 ? 'text-emerald-400' : 'text-red-400'}">${item.playerPnL >= 0 ? '+' : ''}$${item.playerPnL.toFixed(2)}</strong></span>
                        <span>Bot: <strong class="${item.botPnL >= 0 ? 'text-emerald-400' : 'text-red-400'}">${item.botPnL >= 0 ? '+' : ''}$${item.botPnL.toFixed(2)}</strong></span>
                    </div>
                </div>
            `).join('');
        }

        // Game Over Trigger
        function triggerGameOver(reason) {
            document.getElementById('gameover-subtitle').textContent = reason;
            document.getElementById('go-player-net').textContent = `$${gameState.player.cash.toFixed(2)}`;
            document.getElementById('go-bot-net').textContent = `$${gameState.bot.cash.toFixed(2)}`;

            const winnerBadge = document.getElementById('go-winner-badge');
            if (gameState.player.cash > gameState.bot.cash) {
                winnerBadge.textContent = 'YOU WIN! 🏆';
                winnerBadge.className = 'font-extrabold text-emerald-400 text-base';
            } else if (gameState.player.cash < gameState.bot.cash) {
                winnerBadge.textContent = 'GENAI BOT WINS 🤖';
                winnerBadge.className = 'font-extrabold text-red-400 text-base';
            } else {
                winnerBadge.textContent = 'TIE GAME 🤝';
                winnerBadge.className = 'font-extrabold text-amber-400 text-base';
            }

            dom.modalGameover.classList.remove('hidden');
        }

        // Reset Entire Game
        function resetGame() {
            gameState = {
                currentDay: 1,
                player: { cash: 100, netWorth: 100, activePosition: null },
                bot: { cash: 100, netWorth: 100, activePosition: null },
                history: [],
                pendingSelection: { direction: null, bet: 5, collateral: 15 }
            };
            setDirection(null);
            resetCardsUI();
            initCalendar();
            updateUI();
        }

        // Update All UI Elements State
        function updateUI() {
            dom.currentDay.textContent = gameState.currentDay;
            
            // Highlight Current Calendar Day
            document.querySelectorAll('[id^="cal-day-"]').forEach(el => el.classList.remove('ring-2', 'ring-blue-500'));
            const currentCalEl = document.getElementById(`cal-day-${gameState.currentDay}`);
            if (currentCalEl) currentCalEl.classList.add('ring-2', 'ring-blue-500');

            // Catalyst Indicator
            const isCatalyst = CATALYST_DAYS.includes(gameState.currentDay);
            if (isCatalyst) {
                dom.dayTypeBadge.innerHTML = `<span class="px-2.5 py-1 rounded-md text-xs font-bold bg-amber-500/20 text-amber-400 border border-amber-500/30 flex items-center gap-1">💥 Catalyst Day</span>`;
                dom.catalystBonusText.textContent = '+100 Pips (Active)';
                dom.catalystBonusText.className = 'text-xs font-bold text-amber-400';
                dom.catalystIcon.className = 'w-8 h-8 rounded-lg bg-amber-500/20 text-amber-400 flex items-center justify-center';
            } else {
                dom.dayTypeBadge.innerHTML = `<span class="px-2.5 py-1 rounded-md text-xs font-bold bg-slate-700 text-slate-200 border border-slate-600 flex items-center gap-1"><i class="fa-solid fa-calendar-day"></i> Standard Day</span>`;
                dom.catalystBonusText.textContent = '+0 Pips (None)';
                dom.catalystBonusText.className = 'text-xs font-bold text-slate-400';
                dom.catalystIcon.className = 'w-8 h-8 rounded-lg bg-dark-700 text-slate-500 flex items-center justify-center';
            }

            // Balances
            dom.playerNetworth.textContent = `$${gameState.player.cash.toFixed(2)}`;
            dom.playerCash.textContent = `$${gameState.player.cash.toFixed(2)}`;
            dom.botNetworth.textContent = `$${gameState.bot.cash.toFixed(2)}`;

            // Carried Position Lock UI
            const activePos = gameState.player.activePosition;
            if (activePos) {
                dom.carryingPositionCard.classList.remove('hidden');
                dom.orderFormControls.classList.add('opacity-40', 'pointer-events-none');
                dom.carriedDirText.textContent = `LONG ${activePos.dir}`;
                dom.carriedSizeText.textContent = (activePos.bet * LEVERAGE).toFixed(2);
                dom.carriedLossText.textContent = activePos.lossCarried.toFixed(2);
                dom.btnExecuteRound.disabled = false;
            } else {
                dom.carryingPositionCard.classList.add('hidden');
                dom.orderFormControls.classList.remove('opacity-40', 'pointer-events-none');
                adjustAllocations();
            }
        }

        // Simple notification banner
        function showNotification(msg) {
            const toast = document.createElement('div');
            toast.className = 'fixed bottom-5 right-5 z-50 bg-red-500 text-white font-bold text-xs px-4 py-3 rounded-xl shadow-2xl border border-red-400 flex items-center gap-2 animate-bounce';
            toast.innerHTML = `<i class="fa-solid fa-triangle-exclamation"></i> ${msg}`;
            document.body.appendChild(toast);
            setTimeout(() => toast.remove(), 4000);
        }
    </script>
</body>
</html>