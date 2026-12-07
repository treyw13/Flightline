<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FlightAware</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Inter & JetBrains Mono Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@500;700&display=swap" rel="stylesheet">
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            slate: {
              850: '#151e32',
              925: '#0c1220',
              950: '#070b14',
            }
          }
        }
      }
    }
  </script>
  <style>
    /* Custom subtle scrollbars & boarding pass cutouts */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: rgba(148, 163, 184, 0.25); border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: rgba(148, 163, 184, 0.4); }

    .boarding-cutout-left {
      position: absolute;
      left: -12px;
      top: 50%;
      transform: translateY(-50%);
      width: 24px;
      height: 24px;
      border-radius: 9999px;
    }
    .boarding-cutout-right {
      position: absolute;
      right: -12px;
      top: 50%;
      transform: translateY(-50%);
      width: 24px;
      height: 24px;
      border-radius: 9999px;
    }
    @keyframes pulse-ring {
      0% { transform: scale(0.85); opacity: 0.8; }
      70% { transform: scale(1.6); opacity: 0; }
      100% { transform: scale(1.6); opacity: 0; }
    }
    .animate-pulse-ring {
      animation: pulse-ring 2s cubic-bezier(0.24, 0, 0.38, 1) infinite;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100 min-h-screen antialiased selection:bg-indigo-500 selection:text-white transition-colors duration-200">

  <!-- Toast Notification Container -->
  <div id="toast-container" class="fixed top-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

  <!-- Top Navigation Header -->
  <header class="sticky top-0 z-30 backdrop-blur-xl bg-white/80 dark:bg-slate-950/80 border-b border-slate-200/80 dark:border-slate-800/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-3">
      <!-- Brand Logo -->
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-indigo-500 via-blue-600 to-cyan-500 flex items-center justify-center text-white shadow-lg shadow-indigo-500/25">
          <i data-lucide="plane" class="w-5 h-5 -rotate-12"></i>
        </div>
        <div>
          <div class="flex items-center gap-2">
            <span class="font-bold text-lg tracking-tight">FlightAware</span>
            <span class="hidden sm:inline-flex items-center px-2 py-0.5 rounded-full text-[10px] font-semibold uppercase tracking-wider bg-indigo-500/10 text-indigo-600 dark:text-indigo-400 border border-indigo-500/20">Flight Copilot</span>
          </div>
          <p class="text-xs text-slate-500 dark:text-slate-400 hidden sm:block">Smart departure timing & pre-flight readiness</p>
        </div>
      </div>

      <!-- Trip Selector & Actions -->
      <div class="flex items-center gap-2 sm:gap-3">
        <!-- Active Trip Switcher -->
        <div class="relative">
          <select id="trip-selector" aria-label="Select Active Trip" class="appearance-none bg-slate-100 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl pl-3 pr-8 py-2 text-xs sm:text-sm font-medium focus:outline-none focus:ring-2 focus:ring-indigo-500 cursor-pointer max-w-[150px] sm:max-w-[230px] truncate">
          </select>
          <i data-lucide="chevron-down" class="w-4 h-4 text-slate-400 absolute right-2.5 top-1/2 -translate-y-1/2 pointer-events-none"></i>
        </div>

        <!-- Edit Current Trip Button -->
        <button id="btn-edit-trip" title="Edit Current Flight" class="p-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-900 dark:hover:bg-slate-800 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300 transition active:scale-95">
          <i data-lucide="sliders-horizontal" class="w-4 h-4"></i>
        </button>

        <!-- New Trip Button -->
        <button id="btn-new-trip" class="inline-flex items-center gap-1.5 px-3.5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white text-xs sm:text-sm font-semibold shadow-md shadow-indigo-600/25 transition active:scale-95">
          <i data-lucide="plus" class="w-4 h-4"></i>
          <span class="hidden md:inline">New Flight</span>
        </button>

        <!-- Theme Toggle -->
        <button id="btn-theme-toggle" title="Toggle Dark/Light Theme" class="p-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-900 dark:hover:bg-slate-800 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300 transition active:scale-95">
          <i data-lucide="sun" class="w-4 h-4 hidden dark:block"></i>
          <i data-lucide="moon" class="w-4 h-4 block dark:hidden"></i>
        </button>
      </div>
    </div>

    <!-- Mobile Navigation Tabs -->
    <div class="lg:hidden border-t border-slate-200/70 dark:border-slate-800/70 px-4 py-2 flex items-center gap-2 bg-slate-50/90 dark:bg-slate-925/90">
      <button data-mobile-tab="overview" class="mobile-tab-btn flex-1 py-2 px-3 rounded-lg text-xs font-semibold bg-indigo-600 text-white shadow-sm transition">
        Flight & Countdown
      </button>
      <button data-mobile-tab="timeline" class="mobile-tab-btn flex-1 py-2 px-3 rounded-lg text-xs font-semibold text-slate-600 dark:text-slate-400 hover:bg-slate-200/50 dark:hover:bg-slate-800/50 transition">
        Reminders
      </button>
      <button data-mobile-tab="checklist" class="mobile-tab-btn flex-1 py-2 px-3 rounded-lg text-xs font-semibold text-slate-600 dark:text-slate-400 hover:bg-slate-200/50 dark:hover:bg-slate-800/50 transition flex items-center justify-center gap-1.5">
        <span>Checklist</span>
        <span id="mobile-checklist-badge" class="px-1.5 py-0.2 rounded-full text-[10px] bg-slate-200 dark:bg-slate-800 text-slate-700 dark:text-slate-300">0/0</span>
      </button>
    </div>
  </header>

  <!-- Main Dashboard Container -->
  <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

      <!-- LEFT COLUMN (7 cols on desktop): Boarding Pass, Countdown & Departure Calculator -->
      <div id="section-overview" class="lg:col-span-7 space-y-6">

        <!-- Hero Countdown & Smart Leave Banner -->
        <section class="relative overflow-hidden rounded-3xl bg-gradient-to-br from-slate-900 via-indigo-950 to-slate-900 text-white p-6 sm:p-8 shadow-xl border border-indigo-500/20">
          <!-- Subtle Decorative Glow -->
          <div class="absolute -top-24 -right-24 w-64 h-64 bg-indigo-500/20 rounded-full blur-3xl pointer-events-none"></div>
          <div class="absolute -bottom-24 -left-24 w-64 h-64 bg-cyan-500/15 rounded-full blur-3xl pointer-events-none"></div>

          <div class="relative z-10">
            <!-- Top Status Pill + Target Toggle -->
            <div class="flex flex-wrap items-center justify-between gap-3 mb-6">
              <div class="inline-flex items-center gap-2.5 px-3 py-1.5 rounded-full bg-white/10 backdrop-blur-md border border-white/10">
                <span class="relative flex h-2.5 w-2.5">
                  <span class="animate-pulse-ring absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
                  <span id="status-dot" class="relative inline-flex rounded-full h-2.5 w-2.5 bg-emerald-400"></span>
                </span>
                <span id="countdown-label" class="text-xs font-semibold tracking-wide uppercase text-indigo-100">Time Until You Must Leave</span>
              </div>

              <!-- Toggle Countdown Target -->
              <div class="inline-flex p-1 rounded-xl bg-black/30 border border-white/10 text-xs">
                <button id="btn-target-leave" class="px-3 py-1.5 rounded-lg font-medium bg-indigo-500 text-white shadow transition">Leave Home</button>
                <button id="btn-target-flight" class="px-3 py-1.5 rounded-lg font-medium text-slate-300 hover:text-white transition">Takeoff</button>
              </div>
            </div>

            <!-- Live Countdown Digits -->
            <div class="grid grid-cols-4 gap-2 sm:gap-4 mb-6">
              <div class="bg-white/5 backdrop-blur-md border border-white/10 rounded-2xl p-3 sm:p-4 text-center">
                <div id="cd-days" class="font-mono text-2xl sm:text-4xl font-bold tracking-tight text-white">00</div>
                <div class="text-[10px] sm:text-xs uppercase tracking-widest text-indigo-200/70 mt-1">Days</div>
              </div>
              <div class="bg-white/5 backdrop-blur-md border border-white/10 rounded-2xl p-3 sm:p-4 text-center">
                <div id="cd-hours" class="font-mono text-2xl sm:text-4xl font-bold tracking-tight text-white">00</div>
                <div class="text-[10px] sm:text-xs uppercase tracking-widest text-indigo-200/70 mt-1">Hours</div>
              </div>
              <div class="bg-white/5 backdrop-blur-md border border-white/10 rounded-2xl p-3 sm:p-4 text-center">
                <div id="cd-mins" class="font-mono text-2xl sm:text-4xl font-bold tracking-tight text-cyan-300">00</div>
                <div class="text-[10px] sm:text-xs uppercase tracking-widest text-indigo-200/70 mt-1">Mins</div>
              </div>
              <div class="bg-white/5 backdrop-blur-md border border-white/10 rounded-2xl p-3 sm:p-4 text-center">
                <div id="cd-secs" class="font-mono text-2xl sm:text-4xl font-bold tracking-tight text-indigo-300">00</div>
                <div class="text-[10px] sm:text-xs uppercase tracking-widest text-indigo-200/70 mt-1">Secs</div>
              </div>
            </div>

            <!-- Key Action Callout: Leave By Time -->
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pt-4 border-t border-white/10">
              <div class="flex items-center gap-3.5">
                <div class="w-12 h-12 rounded-2xl bg-amber-500/20 border border-amber-400/30 flex items-center justify-center text-amber-300 shrink-0">
                  <i data-lucide="car" class="w-6 h-6"></i>
                </div>
                <div>
                  <p class="text-xs uppercase tracking-wider text-indigo-200/80 font-medium">Recommended Door Departure</p>
                  <div class="flex items-baseline gap-2">
                    <span id="hero-leave-time" class="text-2xl sm:text-3xl font-extrabold text-amber-300 tracking-tight">--:-- --</span>
                    <span id="hero-leave-date" class="text-xs text-indigo-200/80 font-medium">---</span>
                  </div>
                </div>
              </div>

              <button id="btn-test-alert" class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-white/10 hover:bg-white/15 border border-white/15 text-xs font-semibold text-white transition active:scale-95">
                <i data-lucide="bell-ring" class="w-4 h-4 text-amber-300"></i>
                <span>Preview Smart Alert</span>
              </button>
            </div>
          </div>
        </section>

        <!-- Digital Boarding Pass Card -->
        <section class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 shadow-sm overflow-hidden">
          <!-- Card Header Strip -->
          <div class="px-6 py-4 bg-slate-50/80 dark:bg-slate-850/80 border-b border-slate-200/80 dark:border-slate-800 flex items-center justify-between">
            <div class="flex items-center gap-2.5">
              <span class="px-2.5 py-1 rounded-lg bg-indigo-600 text-white font-mono text-xs font-bold tracking-wider" id="bp-flight-number">DL 1420</span>
              <span class="text-sm font-semibold text-slate-700 dark:text-slate-200" id="bp-airline">Delta Air Lines</span>
            </div>
            <div class="flex items-center gap-2 text-xs font-medium text-slate-500 dark:text-slate-400">
              <i data-lucide="calendar" class="w-3.5 h-3.5"></i>
              <span id="bp-date">Dec 12, 2026</span>
            </div>
          </div>

          <!-- Route Display -->
          <div class="p-6 sm:p-8">
            <div class="flex items-center justify-between gap-4">
              <!-- Origin -->
              <div class="text-left">
                <div id="bp-origin-code" class="text-3xl sm:text-5xl font-extrabold tracking-tight text-slate-900 dark:text-white font-mono">RDU</div>
                <div id="bp-origin-city" class="text-xs sm:text-sm text-slate-500 dark:text-slate-400 font-medium mt-1">Raleigh-Durham</div>
              </div>

              <!-- Flight Path Graphic -->
              <div class="flex-1 flex flex-col items-center px-2 sm:px-6">
                <div class="text-[11px] font-mono font-medium text-indigo-600 dark:text-indigo-400 mb-1.5" id="bp-drive-summary">25m drive • 2h buffer</div>
                <div class="w-full flex items-center gap-2">
                  <span class="w-2.5 h-2.5 rounded-full border-2 border-indigo-500 bg-white dark:bg-slate-900"></span>
                  <div class="flex-1 border-t-2 border-dashed border-slate-300 dark:border-slate-700 relative">
                    <i data-lucide="plane" class="w-5 h-5 text-indigo-500 absolute left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 bg-white dark:bg-slate-900 px-0.5"></i>
                  </div>
                  <span class="w-2.5 h-2.5 rounded-full bg-indigo-500"></span>
                </div>
                <div class="text-[11px] text-slate-400 mt-1.5">Direct Itinerary</div>
              </div>

              <!-- Destination -->
              <div class="text-right">
                <div id="bp-dest-code" class="text-3xl sm:text-5xl font-extrabold tracking-tight text-slate-900 dark:text-white font-mono">JFK</div>
                <div id="bp-dest-city" class="text-xs sm:text-sm text-slate-500 dark:text-slate-400 font-medium mt-1">New York</div>
              </div>
            </div>
          </div>

          <!-- Perforated Divider with Boarding Pass Cutouts -->
          <div class="relative flex items-center">
            <div class="boarding-cutout-left bg-slate-50 dark:bg-slate-950 border-r border-slate-200 dark:border-slate-800"></div>
            <div class="w-full border-t-2 border-dashed border-slate-200 dark:border-slate-800 mx-4"></div>
            <div class="boarding-cutout-right bg-slate-50 dark:bg-slate-950 border-l border-slate-200 dark:border-slate-800"></div>
          </div>

          <!-- Boarding Pass Metadata Grid -->
          <div class="p-6 sm:px-8 bg-slate-50/50 dark:bg-slate-900/50 grid grid-cols-2 sm:grid-cols-4 gap-4 sm:gap-6">
            <div>
              <span class="text-[11px] uppercase tracking-wider font-semibold text-slate-400 block">Flight Takeoff</span>
              <span id="bp-departure-time" class="text-lg sm:text-xl font-bold font-mono text-slate-900 dark:text-white mt-0.5 block">08:30 AM</span>
            </div>
            <div>
              <span class="text-[11px] uppercase tracking-wider font-semibold text-slate-400 block">Boarding Starts</span>
              <span id="bp-boarding-time" class="text-lg sm:text-xl font-bold font-mono text-indigo-600 dark:text-indigo-400 mt-0.5 block">07:50 AM</span>
            </div>
            <div>
              <span class="text-[11px] uppercase tracking-wider font-semibold text-slate-400 block">Seat Assignment</span>
              <div class="mt-0.5 inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-lg bg-emerald-500/10 border border-emerald-500/20 text-emerald-700 dark:text-emerald-300 font-mono font-bold text-base sm:text-lg">
                <i data-lucide="armchair" class="w-4 h-4"></i>
                <span id="bp-seat">14A</span>
              </div>
            </div>
            <div>
              <span class="text-[11px] uppercase tracking-wider font-semibold text-slate-400 block">Gate / Group</span>
              <span id="bp-gate-group" class="text-lg sm:text-xl font-bold font-mono text-slate-900 dark:text-white mt-0.5 block">C12 • Grp 2</span>
            </div>
          </div>
        </section>

        <!-- Smart Departure Breakdown Cards -->
        <section class="grid grid-cols-1 sm:grid-cols-3 gap-4">
          <div class="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 shadow-sm">
            <div class="flex items-center justify-between mb-2">
              <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">1. Leave Home</span>
              <span class="p-1.5 rounded-lg bg-amber-500/10 text-amber-600 dark:text-amber-400">
                <i data-lucide="door-open" class="w-4 h-4"></i>
              </span>
            </div>
            <div id="stat-leave-time" class="text-xl font-bold font-mono text-slate-900 dark:text-white">06:05 AM</div>
            <p id="stat-drive-desc" class="text-xs text-slate-500 dark:text-slate-400 mt-1">Includes 25 min drive</p>
          </div>

          <div class="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 shadow-sm">
            <div class="flex items-center justify-between mb-2">
              <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">2. Arrive Airport</span>
              <span class="p-1.5 rounded-lg bg-blue-500/10 text-blue-600 dark:text-blue-400">
                <i data-lucide="building-2" class="w-4 h-4"></i>
              </span>
            </div>
            <div id="stat-arrive-time" class="text-xl font-bold font-mono text-slate-900 dark:text-white">06:30 AM</div>
            <p id="stat-buffer-desc" class="text-xs text-slate-500 dark:text-slate-400 mt-1">120 min TSA & bag buffer</p>
          </div>

          <div class="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 shadow-sm">
            <div class="flex items-center justify-between mb-2">
              <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">3. Gate & Takeoff</span>
              <span class="p-1.5 rounded-lg bg-indigo-500/10 text-indigo-600 dark:text-indigo-400">
                <i data-lucide="plane-takeoff" class="w-4 h-4"></i>
              </span>
            </div>
            <div id="stat-flight-time" class="text-xl font-bold font-mono text-slate-900 dark:text-white">08:30 AM</div>
            <p id="stat-seat-desc" class="text-xs text-slate-500 dark:text-slate-400 mt-1">Seat 14A • Doors close -15m</p>
          </div>
        </section>
      </div>

      <!-- RIGHT COLUMN (5 cols on desktop): Smart Timeline Reminders & Pre-Flight Checklist -->
      <div class="lg:col-span-5 space-y-6">

        <!-- Smart Reminders & Milestone Timeline -->
        <section id="section-timeline" class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 p-6 shadow-sm">
          <div class="flex items-center justify-between mb-5">
            <div>
              <h2 class="text-base font-bold text-slate-900 dark:text-white flex items-center gap-2">
                <i data-lucide="bell" class="w-4 h-4 text-indigo-500"></i>
                <span>Smart Trip Reminders</span>
              </h2>
              <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">Auto-calculated from your flight & drive schedule</p>
            </div>
            <button id="btn-enable-notifs" class="text-xs font-semibold px-2.5 py-1.5 rounded-lg bg-indigo-500/10 hover:bg-indigo-500/20 text-indigo-600 dark:text-indigo-400 transition">
              Alerts Active
            </button>
          </div>

          <div id="reminders-timeline" class="space-y-3">
            <!-- Dynamically rendered milestone items -->
          </div>
        </section>

        <!-- Interactive Pre-Flight & Packing Checklist -->
        <section id="section-checklist" class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 p-6 shadow-sm">
          <div class="flex items-center justify-between mb-3">
            <div>
              <h2 class="text-base font-bold text-slate-900 dark:text-white flex items-center gap-2">
                <i data-lucide="check-square" class="w-4 h-4 text-emerald-500"></i>
                <span>Don't Leave Behind Checklist</span>
              </h2>
              <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">Track essentials before locking the front door</p>
            </div>
            <span id="checklist-progress-text" class="text-xs font-mono font-bold px-2.5 py-1 rounded-lg bg-emerald-500/10 text-emerald-600 dark:text-emerald-400">0 / 0</span>
          </div>

          <!-- Progress Bar -->
          <div class="w-full h-2 bg-slate-100 dark:bg-slate-800 rounded-full overflow-hidden mb-5">
            <div id="checklist-progress-bar" class="h-full bg-gradient-to-r from-indigo-500 to-emerald-500 transition-all duration-300 rounded-full" style="width: 0%"></div>
          </div>

          <!-- Add New Checklist Item Form -->
          <form id="checklist-form" class="flex gap-2 mb-4">
            <input type="text" id="checklist-input" placeholder="Add item (e.g., Passport, AirPods)..." class="flex-1 bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" required />
            <select id="checklist-category" aria-label="Item Category" class="bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-2.5 py-2.5 text-xs font-medium text-slate-600 dark:text-slate-300 focus:outline-none focus:ring-2 focus:ring-indigo-500">
              <option value="Docs">Docs</option>
              <option value="Tech">Tech</option>
              <option value="Clothing">Clothing</option>
              <option value="Personal">Personal</option>
            </select>
            <button type="submit" class="px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white text-sm font-semibold transition active:scale-95 shrink-0">
              Add
            </button>
          </form>

          <!-- Quick-Add Suggested Essentials -->
          <div class="mb-4">
            <div class="text-[11px] font-semibold uppercase tracking-wider text-slate-400 mb-2">Quick-Add Essentials</div>
            <div id="quick-add-chips" class="flex flex-wrap gap-1.5">
              <!-- Rendered dynamically -->
            </div>
          </div>

          <!-- Checklist Items List -->
          <div id="checklist-items" class="space-y-2 max-h-[340px] overflow-y-auto pr-1">
            <!-- Rendered dynamically -->
          </div>

          <!-- Checklist Footer Actions -->
          <div class="mt-4 pt-3 border-t border-slate-100 dark:border-slate-800 flex items-center justify-between text-xs text-slate-400">
            <button id="btn-uncheck-all" class="hover:text-slate-700 dark:hover:text-slate-200 transition">Reset Checks</button>
            <button id="btn-clear-completed" class="hover:text-rose-500 transition">Clear Checked Items</button>
          </div>
        </section>

      </div>
    </div>
  </main>

  <!-- Flight / Trip Setup Modal -->
  <div id="trip-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-950/70 backdrop-blur-sm">
    <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl max-w-xl w-full max-h-[90vh] overflow-y-auto shadow-2xl p-6 sm:p-8">
      <div class="flex items-center justify-between mb-6">
        <div>
          <h3 id="modal-title" class="text-xl font-bold text-slate-900 dark:text-white">Configure Flight Details</h3>
          <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">We'll automatically calculate when you need to leave for the airport.</p>
        </div>
        <button id="btn-close-modal" class="p-2 rounded-xl hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-400 hover:text-slate-700 dark:hover:text-white transition">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <form id="trip-form" class="space-y-4">
        <input type="hidden" id="form-trip-id" />

        <!-- Row 1: Airline & Flight Number -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-1.5">Airline Name</label>
            <input type="text" id="form-airline" placeholder="e.g., Delta Air Lines" required class="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
          <div>
            <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-1.5">Flight Number</label>
            <input type="text" id="form-flight-num" placeholder="e.g., DL 1420" required class="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-3.5 py-2.5 text-sm font-mono uppercase focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
        </div>

        <!-- Row 2: Departure Airport -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
          <div>
            <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-1.5">From Code</label>
            <input type="text" id="form-origin-code" maxlength="4" placeholder="RDU" required class="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-3.5 py-2.5 text-sm font-mono uppercase focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
          <div class="sm:col-span-2">
            <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-1.5">Departure Airport / City</label>
            <input type="text" id="form-origin-city" placeholder="Raleigh-Durham Intl" required class="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
        </div>

        <!-- Row 3: Destination Airport -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
          <div>
            <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-1.5">To Code</label>
            <input type="text" id="form-dest-code" maxlength="4" placeholder="JFK" required class="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-3.5 py-2.5 text-sm font-mono uppercase focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
          <div class="sm:col-span-2">
            <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-1.5">Destination City / Airport</label>
            <input type="text" id="form-dest-city" placeholder="New York (JFK)" required class="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
        </div>

        <!-- Row 4: Flight Date & Departure Time -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-1.5">Flight Date</label>
            <input type="date" id="form-date" required class="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
          <div>
            <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-1.5">Flight Departure Time</label>
            <input type="time" id="form-time" required class="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
        </div>

        <!-- Row 5: Seat, Gate & Boarding Group -->
        <div class="grid grid-cols-3 gap-4">
          <div>
            <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-1.5">Seat #</label>
            <input type="text" id="form-seat" placeholder="14A" class="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-3.5 py-2.5 text-sm font-mono uppercase focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
          <div>
            <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-1.5">Gate</label>
            <input type="text" id="form-gate" placeholder="C12" class="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-3.5 py-2.5 text-sm font-mono uppercase focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
          <div>
            <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-1.5">Group</label>
            <input type="text" id="form-group" placeholder="Grp 2" class="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
        </div>

        <!-- Row 6: Drive Time & Airport Buffer -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2 border-t border-slate-100 dark:border-slate-800">
          <div>
            <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-1.5">Drive Time to Airport (mins)</label>
            <input type="number" id="form-drive-mins" min="5" max="360" value="30" required class="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-3.5 py-2.5 text-sm font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
          <div>
            <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-1.5">Airport Security Buffer</label>
            <select id="form-buffer-mins" class="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
              <option value="90">1.5 Hours (90m - TSA PreCheck)</option>
              <option value="120" selected>2 Hours (120m - Domestic)</option>
              <option value="150">2.5 Hours (150m - Busy Hub)</option>
              <option value="180">3 Hours (180m - International)</option>
            </select>
          </div>
        </div>

        <!-- Modal Footer Buttons -->
        <div class="flex items-center justify-between gap-3 pt-4">
          <button type="button" id="btn-delete-trip" class="px-4 py-2.5 rounded-xl text-xs font-semibold text-rose-600 dark:text-rose-400 hover:bg-rose-500/10 transition hidden">
            Delete Flight
          </button>
          <div class="flex items-center gap-2.5 ml-auto">
            <button type="button" id="btn-cancel-modal" class="px-4 py-2.5 rounded-xl border border-slate-200 dark:border-slate-700 text-xs font-semibold text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
              Cancel
            </button>
            <button type="submit" class="px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-semibold shadow-lg shadow-indigo-600/25 transition active:scale-95">
              Save Flight Plan
            </button>
          </div>
        </div>
      </form>
    </div>
  </div>

  <script>
    /**
     * AeroSync — Smart Flight & Trip Companion
     * Architecture: Single-file state-driven application with localStorage persistence,
     * real-time countdown engine, automatic door-departure calculator, and checklist tracker.
     */

    const STORAGE_KEY = 'aerosync_app_state_v1';

    // Helper: Create a future date string (YYYY-MM-DD) relative to today so first-time users see an active countdown
    function getRelativeDateISO(daysAhead) {
      const d = new Date();
      d.setDate(d.getDate() + daysAhead);
      const year = d.getFullYear();
      const month = String(d.getMonth() + 1).padStart(2, '0');
      const day = String(d.getDate()).padStart(2, '0');
      return `${year}-${month}-${day}`;
    }

    // Default seed state for immediate rich experience
    const DEFAULT_STATE = {
      activeTripId: 'trip-1',
      countdownTarget: 'leave', // 'leave' or 'flight'
      theme: 'dark',
      trips: [
        {
          id: 'trip-1',
          airline: 'Delta Air Lines',
          flightNumber: 'DL 1420',
          originCode: 'RDU',
          originCity: 'Raleigh-Durham',
          destCode: 'JFK',
          destCity: 'New York',
          date: getRelativeDateISO(2),
          time: '14:30',
          seat: '14A',
          gate: 'C12',
          group: 'Grp 2',
          driveMinutes: 25,
          bufferMinutes: 120,
          checklist: [
            { id: 'c1', text: 'Real ID / Passport', category: 'Docs', checked: true },
            { id: 'c2', text: 'Digital Boarding Pass Downloaded', category: 'Docs', checked: true },
            { id: 'c3', text: 'Phone Charger & Power Bank', category: 'Tech', checked: false },
            { id: 'c4', text: 'Noise-Canceling Headphones', category: 'Tech', checked: false },
            { id: 'c5', text: 'Refillable Water Bottle (Empty)', category: 'Personal', checked: false },
            { id: 'c6', text: 'Light Jacket / Hoodie for Plane', category: 'Clothing', checked: false }
          ]
        },
        {
          id: 'trip-2',
          airline: 'United Airlines',
          flightNumber: 'UA 892',
          originCode: 'SFO',
          originCity: 'San Francisco',
          destCode: 'LHR',
          destCity: 'London Heathrow',
          date: getRelativeDateISO(14),
          time: '19:15',
          seat: '22K',
          gate: 'G4',
          group: 'Grp 1',
          driveMinutes: 40,
          bufferMinutes: 180,
          checklist: [
            { id: 'u1', text: 'Passport (6+ Months Validity)', category: 'Docs', checked: false },
            { id: 'u2', text: 'UK Travel Adapter', category: 'Tech', checked: false },
            { id: 'u3', text: 'Neck Pillow & Eye Mask', category: 'Personal', checked: false }
          ]
        }
      ]
    };

    const QUICK_SUGGESTIONS = [
      { text: 'Passport / ID', category: 'Docs' },
      { text: 'Phone Charger', category: 'Tech' },
      { text: 'Headphones', category: 'Tech' },
      { text: 'Medications', category: 'Personal' },
      { text: 'Wallet & Cards', category: 'Docs' },
      { text: 'Sunglasses', category: 'Personal' },
      { text: 'Travel Pillow', category: 'Personal' },
      { text: 'Laptop & Sleeve', category: 'Tech' }
    ];

    let state = loadState();
    let triggeredAlerts = new Set();

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return structuredClone(DEFAULT_STATE);
        const parsed = JSON.parse(raw);
        if (!parsed.trips || parsed.trips.length === 0) return structuredClone(DEFAULT_STATE);
        return parsed;
      } catch (err) {
        console.error('Failed to load state:', err);
        return structuredClone(DEFAULT_STATE);
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (err) {
        console.error('Failed to save state:', err);
      }
    }

    function getActiveTrip() {
      return state.trips.find(t => t.id === state.activeTripId) || state.trips[0];
    }

    // Core Math: Compute Departure, Boarding, Airport Arrival, and Leave Home Timestamps
    function calculateTripSchedule(trip) {
      const [year, month, day] = trip.date.split('-').map(Number);
      const [hours, minutes] = trip.time.split(':').map(Number);

      const departureDate = new Date(year, month - 1, day, hours, minutes, 0, 0);
      const boardingDate = new Date(departureDate.getTime() - 40 * 60000); // 40 mins prior
      const arriveAirportDate = new Date(departureDate.getTime() - trip.bufferMinutes * 60000);
      const leaveHomeDate = new Date(arriveAirportDate.getTime() - trip.driveMinutes * 60000);
      const prepReminderDate = new Date(leaveHomeDate.getTime() - 30 * 60000); // 30 mins before leaving

      return {
        departureDate,
        boardingDate,
        arriveAirportDate,
        leaveHomeDate,
        prepReminderDate
      };
    }

    // Formatting Helpers
    function formatTime(dateObj) {
      return dateObj.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
    }

    function formatShortDate(dateObj) {
      return dateObj.toLocaleDateString([], { weekday: 'short', month: 'short', day: 'numeric' });
    }

    function formatFullDate(dateObj) {
      return dateObj.toLocaleDateString([], { month: 'short', day: 'numeric', year: 'numeric' });
    }

    // Toast Notification System (Replaces alert)
    function showToast(title, message, type = 'info') {
      const container = document.getElementById('toast-container');
      const toast = document.createElement('div');

      const colors = {
        info: 'border-indigo-500/40 bg-slate-900/95 text-white',
        warning: 'border-amber-500/50 bg-slate-900/95 text-white',
        success: 'border-emerald-500/50 bg-slate-900/95 text-white'
      };

      const iconColors = {
        info: 'text-indigo-400',
        warning: 'text-amber-400',
        success: 'text-emerald-400'
      };

      toast.className = `pointer-events-auto flex items-start gap-3 p-4 rounded-2xl border shadow-2xl backdrop-blur-xl transition-all duration-300 transform translate-y-0 opacity-100 ${colors[type] || colors.info}`;
      toast.innerHTML = `
        <div class="mt-0.5 ${iconColors[type] || iconColors.info}">
          <i data-lucide="bell-ring" class="w-5 h-5"></i>
        </div>
        <div class="flex-1 min-w-0">
          <p class="text-xs font-bold tracking-wide uppercase">${title}</p>
          <p class="text-xs text-slate-300 mt-0.5 leading-relaxed">${message}</p>
        </div>
        <button class="text-slate-400 hover:text-white transition" onclick="this.parentElement.remove()">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      `;

      container.appendChild(toast);
      lucide.createIcons({ nodes: [toast] });

      setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-x-4');
        setTimeout(() => toast.remove(), 300);
      }, 5500);
    }

    // Render Theme
    function applyTheme() {
      const html = document.documentElement;
      if (state.theme === 'dark') {
        html.classList.add('dark');
      } else {
        html.classList.remove('dark');
      }
    }

    // Render Trip Dropdown Selector
    function renderTripSelector() {
      const selector = document.getElementById('trip-selector');
      selector.innerHTML = state.trips.map(trip => {
        const selected = trip.id === state.activeTripId ? 'selected' : '';
        return `<option value="${trip.id}" ${selected}>${trip.flightNumber} • ${trip.originCode} → ${trip.destCode}</option>`;
      }).join('');
    }

    // Render Main Dashboard Details
    function renderDashboard() {
      const trip = getActiveTrip();
      if (!trip) return;

      const schedule = calculateTripSchedule(trip);

      // Hero Leave Info
      document.getElementById('hero-leave-time').textContent = formatTime(schedule.leaveHomeDate);
      document.getElementById('hero-leave-date').textContent = formatShortDate(schedule.leaveHomeDate);

      // Boarding Pass Card
      document.getElementById('bp-flight-number').textContent = trip.flightNumber;
      document.getElementById('bp-airline').textContent = trip.airline;
      document.getElementById('bp-date').textContent = formatFullDate(schedule.departureDate);
      document.getElementById('bp-origin-code').textContent = trip.originCode.toUpperCase();
      document.getElementById('bp-origin-city').textContent = trip.originCity;
      document.getElementById('bp-dest-code').textContent = trip.destCode.toUpperCase();
      document.getElementById('bp-dest-city').textContent = trip.destCity;

      const bufferHrs = (trip.bufferMinutes / 60).toFixed(trip.bufferMinutes % 60 === 0 ? 0 : 1);
      document.getElementById('bp-drive-summary').textContent = `${trip.driveMinutes}m drive • ${bufferHrs}h buffer`;

      document.getElementById('bp-departure-time').textContent = formatTime(schedule.departureDate);
      document.getElementById('bp-boarding-time').textContent = formatTime(schedule.boardingDate);
      document.getElementById('bp-seat').textContent = trip.seat || 'TBD';
      document.getElementById('bp-gate-group').textContent = `${trip.gate || 'TBD'} • ${trip.group || 'Standard'}`;

      // Breakdown Cards
      document.getElementById('stat-leave-time').textContent = formatTime(schedule.leaveHomeDate);
      document.getElementById('stat-drive-desc').textContent = `Includes ${trip.driveMinutes} min drive to ${trip.originCode}`;
      document.getElementById('stat-arrive-time').textContent = formatTime(schedule.arriveAirportDate);
      document.getElementById('stat-buffer-desc').textContent = `${trip.bufferMinutes} min TSA & baggage buffer`;
      document.getElementById('stat-flight-time').textContent = formatTime(schedule.departureDate);
      document.getElementById('stat-seat-desc').textContent = `Seat ${trip.seat || 'TBD'} • Boarding ${formatTime(schedule.boardingDate)}`;

      // Countdown Toggle Styling
      const btnLeave = document.getElementById('btn-target-leave');
      const btnFlight = document.getElementById('btn-target-flight');
      if (state.countdownTarget === 'leave') {
        btnLeave.className = 'px-3 py-1.5 rounded-lg font-medium bg-indigo-500 text-white shadow transition';
        btnFlight.className = 'px-3 py-1.5 rounded-lg font-medium text-slate-300 hover:text-white transition';
      } else {
        btnFlight.className = 'px-3 py-1.5 rounded-lg font-medium bg-indigo-500 text-white shadow transition';
        btnLeave.className = 'px-3 py-1.5 rounded-lg font-medium text-slate-300 hover:text-white transition';
      }

      renderTimeline(trip, schedule);
      renderChecklist(trip);
      updateCountdown();
    }

    // Render Smart Reminders Timeline
    function renderTimeline(trip, schedule) {
      const now = new Date();
      const milestones = [
        {
          id: 'm-prep',
          time: schedule.prepReminderDate,
          title: 'Final Bag & ID Check',
          desc: `Verify ${trip.checklist.filter(i => !i.checked).length} remaining checklist items & grab ID`,
          icon: 'shield-check',
          accent: 'text-indigo-500 bg-indigo-500/10'
        },
        {
          id: 'm-leave',
          time: schedule.leaveHomeDate,
          title: 'Leave Home for Airport',
          desc: `${trip.driveMinutes} min drive to ${trip.originCode} (${trip.originCity})`,
          icon: 'car',
          accent: 'text-amber-500 bg-amber-500/10',
          highlight: true
        },
        {
          id: 'm-arrive',
          time: schedule.arriveAirportDate,
          title: `Arrive at ${trip.originCode} Terminal`,
          desc: `Clear security & head toward Gate ${trip.gate || 'TBD'}`,
          icon: 'luggage',
          accent: 'text-blue-500 bg-blue-500/10'
        },
        {
          id: 'm-board',
          time: schedule.boardingDate,
          title: `Boarding Begins (${trip.group || 'General'})`,
          desc: `Have boarding pass ready • Seat ${trip.seat || 'TBD'}`,
          icon: 'ticket',
          accent: 'text-emerald-500 bg-emerald-500/10'
        },
        {
          id: 'm-takeoff',
          time: schedule.departureDate,
          title: `Flight ${trip.flightNumber} Departure`,
          desc: `Wheels up to ${trip.destCity} (${trip.destCode})`,
          icon: 'plane-takeoff',
          accent: 'text-cyan-500 bg-cyan-500/10'
        }
      ];

      const container = document.getElementById('reminders-timeline');
      container.innerHTML = milestones.map(m => {
        const isPast = now > m.time;
        const borderClass = m.highlight && !isPast
          ? 'border-amber-400/60 dark:border-amber-500/40 bg-amber-50/40 dark:bg-amber-500/5'
          : 'border-slate-100 dark:border-slate-800/80 bg-slate-50/50 dark:bg-slate-950/40';

        return `
          <div class="flex items-start gap-3.5 p-3.5 rounded-2xl border ${borderClass} ${isPast ? 'opacity-55' : ''} transition">
            <div class="w-9 h-9 rounded-xl ${m.accent} flex items-center justify-center shrink-0 mt-0.5">
              <i data-lucide="${isPast ? 'check' : m.icon}" class="w-4 h-4"></i>
            </div>
            <div class="flex-1 min-w-0">
              <div class="flex items-center justify-between gap-2">
                <span class="text-xs font-bold text-slate-900 dark:text-slate-100 truncate">${m.title}</span>
                <span class="font-mono text-xs font-bold px-2 py-0.5 rounded-md bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800 text-slate-700 dark:text-slate-300 shrink-0">
                  ${formatTime(m.time)}
                </span>
              </div>
              <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">${m.desc}</p>
            </div>
          </div>
        `;
      }).join('');

      lucide.createIcons({ nodes: [container] });
    }

    // Live Countdown Ticker (Runs every second)
    function updateCountdown() {
      const trip = getActiveTrip();
      if (!trip) return;

      const schedule = calculateTripSchedule(trip);
      const now = new Date();

      let targetDate = state.countdownTarget === 'leave' ? schedule.leaveHomeDate : schedule.departureDate;
      let labelText = state.countdownTarget === 'leave'
        ? `Countdown to Leave Home (${formatTime(schedule.leaveHomeDate)})`
        : `Countdown to Flight Takeoff (${formatTime(schedule.departureDate)})`;

      // Auto-switch to Flight Departure countdown if Leave Home time has already passed
      if (state.countdownTarget === 'leave' && now >= schedule.leaveHomeDate && now < schedule.departureDate) {
        targetDate = schedule.departureDate;
        labelText = `Leave Time Passed — Countdown to Takeoff (${formatTime(schedule.departureDate)})`;
      }

      const diffMs = targetDate - now;
      document.getElementById('countdown-label').textContent = diffMs <= 0 ? 'Flight Departed / In Progress' : labelText;

      if (diffMs <= 0) {
        document.getElementById('cd-days').textContent = '00';
        document.getElementById('cd-hours').textContent = '00';
        document.getElementById('cd-mins').textContent = '00';
        document.getElementById('cd-secs').textContent = '00';
        return;
      }

      const totalSeconds = Math.floor(diffMs / 1000);
      const days = Math.floor(totalSeconds / 86400);
      const hours = Math.floor((totalSeconds % 86400) / 3600);
      const mins = Math.floor((totalSeconds % 3600) / 60);
      const secs = totalSeconds % 60;

      document.getElementById('cd-days').textContent = String(days).padStart(2, '0');
      document.getElementById('cd-hours').textContent = String(hours).padStart(2, '0');
      document.getElementById('cd-mins').textContent = String(mins).padStart(2, '0');
      document.getElementById('cd-secs').textContent = String(secs).padStart(2, '0');

      // Live Threshold Alerts (if user has app open near leave time)
      const minsToLeave = Math.floor((schedule.leaveHomeDate - now) / 60000);
      const alertKey30 = `${trip.id}-30m`;
      const alertKey0 = `${trip.id}-0m`;

      if (minsToLeave === 30 && !triggeredAlerts.has(alertKey30)) {
        triggeredAlerts.add(alertKey30);
        showToast('30 Mins Until Departure', `Wrap up packing! Leave for ${trip.originCode} at ${formatTime(schedule.leaveHomeDate)}.`, 'warning');
      } else if (minsToLeave === 0 && !triggeredAlerts.has(alertKey0)) {
        triggeredAlerts.add(alertKey0);
        showToast('Time to Leave Now!', `Head to ${trip.originCode} for flight ${trip.flightNumber} (Seat ${trip.seat || 'TBD'}).`, 'warning');
      }
    }

    // Render Pre-Flight Checklist & Quick Suggestions
    function renderChecklist(trip) {
      const items = trip.checklist || [];
      const total = items.length;
      const completed = items.filter(i => i.checked).length;
      const pct = total === 0 ? 0 : Math.round((completed / total) * 100);

      document.getElementById('checklist-progress-text').textContent = `${completed} / ${total}`;
      document.getElementById('mobile-checklist-badge').textContent = `${completed}/${total}`;
      document.getElementById('checklist-progress-bar').style.width = `${pct}%`;

      // Quick-Add Suggestion Chips (filter out ones already in list)
      const existingLower = new Set(items.map(i => i.text.toLowerCase()));
      const chipsContainer = document.getElementById('quick-add-chips');
      chipsContainer.innerHTML = QUICK_SUGGESTIONS
        .filter(s => !existingLower.has(s.text.toLowerCase()))
        .slice(0, 6)
        .map(s => `
          <button type="button" data-quick-text="${s.text}" data-quick-cat="${s.category}" class="quick-chip inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-indigo-500/10 dark:bg-slate-800/80 dark:hover:bg-indigo-500/20 text-slate-600 dark:text-slate-300 hover:text-indigo-600 dark:hover:text-indigo-300 text-xs font-medium transition">
            <span>+ ${s.text}</span>
          </button>
        `).join('');

      // Render Checklist Rows
      const listContainer = document.getElementById('checklist-items');
      if (items.length === 0) {
        listContainer.innerHTML = `
          <div class="text-center py-8 px-4 rounded-2xl border border-dashed border-slate-200 dark:border-slate-800">
            <p class="text-xs text-slate-500 dark:text-slate-400">No items yet. Add essentials above so nothing gets left behind!</p>
          </div>
        `;
        return;
      }

      const categoryBadgeColors = {
        Docs: 'bg-amber-500/10 text-amber-600 dark:text-amber-400',
        Tech: 'bg-blue-500/10 text-blue-600 dark:text-blue-400',
        Clothing: 'bg-purple-500/10 text-purple-600 dark:text-purple-400',
        Personal: 'bg-emerald-500/10 text-emerald-600 dark:text-emerald-400'
      };

      // Sort unchecked items first
      const sortedItems = [...items].sort((a, b) => Number(a.checked) - Number(b.checked));

      listContainer.innerHTML = sortedItems.map(item => `
        <div class="group flex items-center justify-between gap-3 p-3 rounded-xl border border-slate-100 dark:border-slate-800/80 bg-slate-50/70 dark:bg-slate-950/50 hover:border-indigo-500/30 transition">
          <label class="flex items-center gap-3 flex-1 cursor-pointer select-none min-w-0">
            <input type="checkbox" data-toggle-id="${item.id}" ${item.checked ? 'checked' : ''} class="w-4 h-4 rounded border-slate-300 dark:border-slate-700 text-indigo-600 focus:ring-indigo-500 cursor-pointer" />
            <span class="text-sm truncate ${item.checked ? 'line-through text-slate-400 dark:text-slate-500' : 'text-slate-800 dark:text-slate-200 font-medium'}">${escapeHTML(item.text)}</span>
          </label>
          <div class="flex items-center gap-2 shrink-0">
            <span class="text-[10px] font-semibold px-2 py-0.5 rounded-md ${categoryBadgeColors[item.category] || categoryBadgeColors.Personal}">${item.category}</span>
            <button type="button" data-delete-item="${item.id}" title="Remove item" class="opacity-60 group-hover:opacity-100 p-1 text-slate-400 hover:text-rose-500 transition">
              <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
            </button>
          </div>
        </div>
      `).join('');

      lucide.createIcons({ nodes: [listContainer] });
    }

    function escapeHTML(str) {
      return str.replace(/[&<>"']/g, m => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[m]));
    }

    // Modal Management (Add / Edit Flight)
    function openTripModal(mode = 'edit') {
      const modal = document.getElementById('trip-modal');
      const deleteBtn = document.getElementById('btn-delete-trip');

      if (mode === 'new') {
        document.getElementById('modal-title').textContent = 'Add New Flight';
        document.getElementById('form-trip-id').value = '';
        document.getElementById('form-airline').value = '';
        document.getElementById('form-flight-num').value = '';
        document.getElementById('form-origin-code').value = '';
        document.getElementById('form-origin-city').value = '';
        document.getElementById('form-dest-code').value = '';
        document.getElementById('form-dest-city').value = '';
        document.getElementById('form-date').value = getRelativeDateISO(3);
        document.getElementById('form-time').value = '10:30';
        document.getElementById('form-seat').value = '';
        document.getElementById('form-gate').value = '';
        document.getElementById('form-group').value = '';
        document.getElementById('form-drive-mins').value = 30;
        document.getElementById('form-buffer-mins').value = '120';
        deleteBtn.classList.add('hidden');
      } else {
        const trip = getActiveTrip();
        document.getElementById('modal-title').textContent = `Edit Flight ${trip.flightNumber}`;
        document.getElementById('form-trip-id').value = trip.id;
        document.getElementById('form-airline').value = trip.airline;
        document.getElementById('form-flight-num').value = trip.flightNumber;
        document.getElementById('form-origin-code').value = trip.originCode;
        document.getElementById('form-origin-city').value = trip.originCity;
        document.getElementById('form-dest-code').value = trip.destCode;
        document.getElementById('form-dest-city').value = trip.destCity;
        document.getElementById('form-date').value = trip.date;
        document.getElementById('form-time').value = trip.time;
        document.getElementById('form-seat').value = trip.seat || '';
        document.getElementById('form-gate').value = trip.gate || '';
        document.getElementById('form-group').value = trip.group || '';
        document.getElementById('form-drive-mins').value = trip.driveMinutes;
        document.getElementById('form-buffer-mins').value = String(trip.bufferMinutes);

        if (state.trips.length > 1) {
          deleteBtn.classList.remove('hidden');
        } else {
          deleteBtn.classList.add('hidden');
        }
      }

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeTripModal() {
      const modal = document.getElementById('trip-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // Event Listeners Setup
    function bindEvents() {
      // Theme Toggle
      document.getElementById('btn-theme-toggle').addEventListener('click', () => {
        state.theme = state.theme === 'dark' ? 'light' : 'dark';
        saveState();
        applyTheme();
      });

      // Trip Selector Switch
      document.getElementById('trip-selector').addEventListener('change', (e) => {
        state.activeTripId = e.target.value;
        saveState();
        renderDashboard();
      });

      // Countdown Target Toggle
      document.getElementById('btn-target-leave').addEventListener('click', () => {
        state.countdownTarget = 'leave';
        saveState();
        renderDashboard();
      });
      document.getElementById('btn-target-flight').addEventListener('click', () => {
        state.countdownTarget = 'flight';
        saveState();
        renderDashboard();
      });

      // Preview Smart Alert Button
      document.getElementById('btn-test-alert').addEventListener('click', () => {
        const trip = getActiveTrip();
        const schedule = calculateTripSchedule(trip);
        const uncheckedCount = trip.checklist.filter(i => !i.checked).length;
        showToast(
          `Flight ${trip.flightNumber} Reminder`,
          `Leave home by ${formatTime(schedule.leaveHomeDate)} (${trip.driveMinutes}m drive). Flight departs at ${formatTime(schedule.departureDate)} • Seat ${trip.seat || 'TBD'}. ${uncheckedCount} checklist item(s) left!`,
          'warning'
        );
      });

      // Modal Open/Close
      document.getElementById('btn-edit-trip').addEventListener('click', () => openTripModal('edit'));
      document.getElementById('btn-new-trip').addEventListener('click', () => openTripModal('new'));
      document.getElementById('btn-close-modal').addEventListener('click', closeTripModal);
      document.getElementById('btn-cancel-modal').addEventListener('click', closeTripModal);

      // Save Flight Form
      document.getElementById('trip-form').addEventListener('submit', (e) => {
        e.preventDefault();
        const id = document.getElementById('form-trip-id').value;
        const tripData = {
          airline: document.getElementById('form-airline').value.trim(),
          flightNumber: document.getElementById('form-flight-num').value.trim().toUpperCase(),
          originCode: document.getElementById('form-origin-code').value.trim().toUpperCase(),
          originCity: document.getElementById('form-origin-city').value.trim(),
          destCode: document.getElementById('form-dest-code').value.trim().toUpperCase(),
          destCity: document.getElementById('form-dest-city').value.trim(),
          date: document.getElementById('form-date').value,
          time: document.getElementById('form-time').value,
          seat: document.getElementById('form-seat').value.trim().toUpperCase(),
          gate: document.getElementById('form-gate').value.trim().toUpperCase(),
          group: document.getElementById('form-group').value.trim(),
          driveMinutes: Math.max(1, parseInt(document.getElementById('form-drive-mins').value, 10) || 30),
          bufferMinutes: parseInt(document.getElementById('form-buffer-mins').value, 10) || 120
        };

        if (id) {
          const idx = state.trips.findIndex(t => t.id === id);
          if (idx !== -1) {
            state.trips[idx] = { ...state.trips[idx], ...tripData };
          }
          showToast('Flight Updated', `${tripData.flightNumber} schedule & departure reminders recalculated.`, 'success');
        } else {
          const newId = 'trip-' + Date.now();
          state.trips.unshift({
            id: newId,
            ...tripData,
            checklist: [
              { id: 'def-1-' + Date.now(), text: 'Government ID / Passport', category: 'Docs', checked: false },
              { id: 'def-2-' + Date.now(), text: 'Boarding Pass Ready', category: 'Docs', checked: false },
              { id: 'def-3-' + Date.now(), text: 'Phone Charger', category: 'Tech', checked: false }
            ]
          });
          state.activeTripId = newId;
          showToast('New Trip Created', `Tracking ${tripData.flightNumber} (${tripData.originCode} → ${tripData.destCode}).`, 'success');
        }

        saveState();
        closeTripModal();
        renderTripSelector();
        renderDashboard();
      });

      // Delete Trip
      document.getElementById('btn-delete-trip').addEventListener('click', () => {
        if (state.trips.length <= 1) return;
        const id = document.getElementById('form-trip-id').value;
        state.trips = state.trips.filter(t => t.id !== id);
        state.activeTripId = state.trips[0].id;
        saveState();
        closeTripModal();
        renderTripSelector();
        renderDashboard();
        showToast('Flight Removed', 'Switched to your next active itinerary.', 'info');
      });

      // Checklist Add Item
      document.getElementById('checklist-form').addEventListener('submit', (e) => {
        e.preventDefault();
        const input = document.getElementById('checklist-input');
        const category = document.getElementById('checklist-category').value;
        const text = input.value.trim();
        if (!text) return;

        const trip = getActiveTrip();
        trip.checklist.unshift({
          id: 'item-' + Date.now(),
          text,
          category,
          checked: false
        });
        input.value = '';
        saveState();
        renderDashboard();
      });

      // Quick-Add Chips Delegation
      document.getElementById('quick-add-chips').addEventListener('click', (e) => {
        const btn = e.target.closest('.quick-chip');
        if (!btn) return;
        const trip = getActiveTrip();
        trip.checklist.unshift({
          id: 'item-' + Date.now(),
          text: btn.dataset.quickText,
          category: btn.dataset.quickCat,
          checked: false
        });
        saveState();
        renderDashboard();
      });

      // Checklist Toggle / Delete Delegation
      document.getElementById('checklist-items').addEventListener('change', (e) => {
        if (e.target.matches('input[type="checkbox"]')) {
          const itemId = e.target.dataset.toggleId;
          const trip = getActiveTrip();
          const item = trip.checklist.find(i => i.id === itemId);
          if (item) {
            item.checked = e.target.checked;
            saveState();
            renderDashboard();
          }
        }
      });

      document.getElementById('checklist-items').addEventListener('click', (e) => {
        const delBtn = e.target.closest('[data-delete-item]');
        if (!delBtn) return;
        const itemId = delBtn.dataset.deleteItem;
        const trip = getActiveTrip();
        trip.checklist = trip.checklist.filter(i => i.id !== itemId);
        saveState();
        renderDashboard();
      });

      // Reset / Clear Checklist
      document.getElementById('btn-uncheck-all').addEventListener('click', () => {
        const trip = getActiveTrip();
        trip.checklist.forEach(i => i.checked = false);
        saveState();
        renderDashboard();
      });

      document.getElementById('btn-clear-completed').addEventListener('click', () => {
        const trip = getActiveTrip();
        trip.checklist = trip.checklist.filter(i => !i.checked);
        saveState();
        renderDashboard();
      });

      // Mobile Tabs Navigation
      document.querySelectorAll('.mobile-tab-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const target = btn.dataset.mobileTab;
          document.querySelectorAll('.mobile-tab-btn').forEach(b => {
            b.className = 'mobile-tab-btn flex-1 py-2 px-3 rounded-lg text-xs font-semibold text-slate-600 dark:text-slate-400 hover:bg-slate-200/50 dark:hover:bg-slate-800/50 transition';
          });
          btn.className = 'mobile-tab-btn flex-1 py-2 px-3 rounded-lg text-xs font-semibold bg-indigo-600 text-white shadow-sm transition';

          if (window.innerWidth < 1024) {
            document.getElementById('section-overview').classList.toggle('hidden', target !== 'overview');
            document.getElementById('section-timeline').classList.toggle('hidden', target !== 'timeline');
            document.getElementById('section-checklist').classList.toggle('hidden', target !== 'checklist');
          }
        });
      });

      // Ensure all sections visible when resizing to desktop
      window.addEventListener('resize', () => {
        if (window.innerWidth >= 1024) {
          document.getElementById('section-overview').classList.remove('hidden');
          document.getElementById('section-timeline').classList.remove('hidden');
          document.getElementById('section-checklist').classList.remove('hidden');
        }
      });
    }

    // Boot Application
    window.addEventListener('DOMContentLoaded', () => {
      applyTheme();
      renderTripSelector();
      renderDashboard();
      bindEvents();
      lucide.createIcons();
      setInterval(updateCountdown, 1000);
    });
  </script>
</body>
</html>
