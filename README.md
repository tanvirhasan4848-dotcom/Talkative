```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Talkative — Social, Calls, Live, Chat & 7-Gateway Wallet</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] },
                    colors: {
                        navy: { 950: '#040914', 900: '#0b162c', 800: '#112240', 700: '#1d3557', 600: '#274675' }
                    }
                }
            }
        };
    </script>
    <style>
        body { font-family: 'Inter', sans-serif; background-color: #f1f5f9; -webkit-tap-highlight-color: transparent; }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        .chat-wallpaper { background-color: #e8eef5; background-image: radial-gradient(#cbd5e1 1px, transparent 1px); background-size: 20px 20px; }
        .dark .chat-wallpaper { background-color: #0b162c; background-image: radial-gradient(#1d3557 1px, transparent 1px); }
        @keyframes fadeInUp { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        .animate-fade-in-up { animation: fadeInUp 0.22s ease-out forwards; }
        @keyframes pulseLive { 0%, 100% { opacity: 1; } 50% { opacity: 0.35; } }
        .animate-live-pulse { animation: pulseLive 1.3s ease-in-out infinite; }
        .gw-active { border-color: #2563eb !important; background-color: #eff6ff !important; box-shadow: 0 0 0 2px rgba(37,99,235,0.25); }
        .dark .gw-active { background-color: rgba(37,99,235,0.22) !important; border-color: #60a5fa !important; }
        .nav-mob-active { color: #0b162c; font-weight: 700; }
        .dark .nav-mob-active { color: #60a5fa; }
        .nav-mob-active .mob-pill { background-color: #dbeafe; }
        .dark .nav-mob-active .mob-pill { background-color: #1e3a8a; }

        @media print {
            body * { visibility: hidden !important; }
            #receipt-modal.print-target, #receipt-modal.print-target * { visibility: visible !important; }
            #receipt-modal.print-target { position: fixed !important; inset: 0 !important; background: #fff !important; display: flex !important; align-items: flex-start !important; justify-content: center !important; padding: 2rem !important; z-index: 9999 !important; }
            #fx-print-sheet.print-target, #fx-print-sheet.print-target * { visibility: visible !important; }
            #fx-print-sheet.print-target { position: fixed !important; inset: 0 !important; background: #fff !important; color: #0f172a !important; display: block !important; padding: 2rem !important; z-index: 9999 !important; }
            .no-print { display: none !important; }
        }
    </style>
</head>
<body class="text-slate-800 dark:text-slate-100 dark:bg-navy-950 antialiased overflow-x-hidden transition-colors duration-200">

    <!-- ===================================================================== -->
    <!-- 1. AUTH SCREEN (MINIMAL HEADER: ONLY 'Talkative' ABOVE TABS)        -->
    <!-- ===================================================================== -->
    <div id="auth-screen" class="min-h-screen flex flex-col justify-between bg-gradient-to-br from-navy-950 via-navy-900 to-blue-900 text-white p-4 sm:p-6">
        <div class="max-w-md w-full mx-auto flex justify-end">
            <button onclick="toggleDarkMode()" class="px-3 py-1.5 rounded-full bg-white/10 hover:bg-white/20 border border-white/15 text-xs font-semibold">
                <i class="fa-solid fa-circle-half-stroke mr-1"></i>Theme
            </button>
        </div>

        <div class="max-w-md w-full mx-auto my-auto bg-white dark:bg-navy-900 text-slate-800 dark:text-slate-100 rounded-3xl p-6 sm:p-8 shadow-2xl border border-slate-200/80 dark:border-navy-700 animate-fade-in-up">
            <!-- Minimal Header: ONLY Talkative -->
            <div class="text-center mb-6">
                <h1 class="text-3xl font-extrabold tracking-tight text-navy-900 dark:text-white">Talkative</h1>
            </div>

            <div class="grid grid-cols-2 bg-slate-100 dark:bg-navy-800 p-1 rounded-xl mb-5 text-xs font-bold">
                <button id="auth-tab-login" onclick="switchAuthMode('login')" class="py-2.5 rounded-lg bg-white dark:bg-navy-700 text-navy-900 dark:text-white shadow-sm">Login</button>
                <button id="auth-tab-signup" onclick="switchAuthMode('signup')" class="py-2.5 rounded-lg text-slate-500 dark:text-slate-400">Register</button>
            </div>

            <div class="space-y-3">
                <div id="auth-signup-fields" class="hidden space-y-3">
                    <div>
                        <label class="block text-xs font-bold text-slate-600 dark:text-slate-300 mb-1">Full Name</label>
                        <input id="auth-name" type="text" placeholder="Your full name" class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-3.5 py-2 text-sm outline-none focus:border-blue-500">
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div>
                            <label class="block text-xs font-bold text-slate-600 dark:text-slate-300 mb-1">Date of Birth</label>
                            <input id="auth-dob" type="date" class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-3.5 py-2 text-sm outline-none focus:border-blue-500">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-slate-600 dark:text-slate-300 mb-1">Address</label>
                            <input id="auth-address" type="text" placeholder="City, Country" class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-3.5 py-2 text-sm outline-none focus:border-blue-500">
                        </div>
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-bold text-slate-600 dark:text-slate-300 mb-1">Email or Phone</label>
                    <input id="auth-identifier" type="text" placeholder="you@example.com or +880 1XXX-XXXXXX" class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-3.5 py-2.5 text-sm outline-none focus:border-blue-500">
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div id="auth-pw-wrap" class="sm:col-span-2">
                        <label class="block text-xs font-bold text-slate-600 dark:text-slate-300 mb-1">Password</label>
                        <input id="auth-password" type="password" placeholder="Password" onkeypress="if(event.key==='Enter') handlePersonalAuth()" class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-3.5 py-2.5 text-sm outline-none focus:border-blue-500">
                    </div>
                    <div id="auth-confirm-wrap" class="hidden">
                        <label class="block text-xs font-bold text-slate-600 dark:text-slate-300 mb-1">Confirm Password</label>
                        <input id="auth-confirm-password" type="password" placeholder="Confirm password" onkeypress="if(event.key==='Enter') handlePersonalAuth()" class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-3.5 py-2.5 text-sm outline-none focus:border-blue-500">
                    </div>
                </div>

                <p id="auth-error" class="hidden text-xs font-semibold text-rose-600 bg-rose-50 dark:bg-rose-950/40 px-3 py-2 rounded-lg"></p>

                <button onclick="handlePersonalAuth()" id="auth-submit-btn" class="w-full bg-navy-900 dark:bg-blue-600 hover:opacity-95 text-white py-3 rounded-xl font-bold text-sm shadow-lg transition">
                    Login
                </button>
            </div>

            <div class="relative my-5 text-center">
                <div class="border-t border-slate-200 dark:border-navy-700"></div>
                <span class="bg-white dark:bg-navy-900 px-3 text-[11px] font-semibold text-slate-400 relative -top-2.5">OR</span>
            </div>

            <button onclick="enterOpenCollaborationHub()" class="w-full bg-emerald-500 hover:bg-emerald-400 text-navy-950 py-3 rounded-xl font-bold text-sm shadow-md transition flex items-center justify-center space-x-2">
                <i class="fa-solid fa-users"></i><span>Open Public Collaboration Hub</span>
            </button>

            <!-- Forgot Password / ID Recovery at bottom of Login & Registration -->
            <div class="mt-4 text-center">
                <button onclick="openRecoveryModal()" class="text-xs font-bold text-blue-600 dark:text-blue-400 hover:underline">
                    Forgot Password or ID?
                </button>
            </div>
        </div>

        <footer class="max-w-md w-full mx-auto flex items-center justify-between text-[11px] text-blue-200/60 pt-4">
            <span>FREE — $0.00 Upload / Download / Post / Live</span>
            <button onclick="openAdminModal()" class="hover:text-white flex items-center space-x-1"><i class="fa-solid fa-lock text-[10px]"></i><span>Admin Portal</span></button>
        </footer>
    </div>

    <!-- ===================================================================== -->
    <!-- 2. MAIN APPLICATION SHELL                                             -->
    <!-- ===================================================================== -->
    <div id="main-app" class="hidden min-h-screen flex flex-col md:flex-row">
        <aside class="hidden md:flex md:flex-col md:w-64 lg:w-72 bg-navy-900 text-white fixed inset-y-0 left-0 z-30 shadow-2xl">
            <div class="p-5 flex items-center space-x-3 border-b border-navy-800">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-blue-500 via-indigo-500 to-emerald-400 flex items-center justify-center shadow-lg">
                    <i class="fa-solid fa-comments-dollar text-white text-lg"></i>
                </div>
                <div class="min-w-0">
                    <h1 class="text-xl font-extrabold tracking-tight leading-none">Talkative</h1>
                    <p id="workspace-badge" class="text-[11px] text-emerald-400 font-semibold mt-1 truncate">Open Collaboration Hub</p>
                </div>
            </div>

            <nav class="flex-1 px-4 py-4 space-y-1 overflow-y-auto">
                <button onclick="switchTab('feed')" id="side-tab-feed" class="w-full flex items-center space-x-3.5 px-4 py-3 rounded-xl text-left font-medium bg-navy-700 text-white shadow-md"><i class="fa-solid fa-house text-base w-6 text-center text-blue-300"></i><span>Social Feed</span></button>
                <button onclick="switchTab('reels')" id="side-tab-reels" class="w-full flex items-center space-x-3.5 px-4 py-3 rounded-xl text-left font-medium text-slate-300 hover:bg-navy-800 hover:text-white"><i class="fa-solid fa-clapperboard text-base w-6 text-center text-pink-400"></i><span>Stories & Reels</span></button>
                <button onclick="switchTab('live')" id="side-tab-live" class="w-full flex items-center justify-between px-4 py-3 rounded-xl text-left font-medium text-slate-300 hover:bg-navy-800 hover:text-white"><div class="flex items-center space-x-3.5"><i class="fa-solid fa-tower-broadcast text-base w-6 text-center text-rose-400"></i><span>Live & Video</span></div><span id="sidebar-live-dot" class="hidden w-2.5 h-2.5 rounded-full bg-rose-500 animate-live-pulse"></span></button>
                <button onclick="switchTab('chats')" id="side-tab-chats" class="w-full flex items-center justify-between px-4 py-3 rounded-xl text-left font-medium text-slate-300 hover:bg-navy-800 hover:text-white"><div class="flex items-center space-x-3.5"><i class="fa-brands fa-whatsapp text-lg w-6 text-center text-emerald-400"></i><span>Messenger</span></div><span id="sidebar-unread-badge" class="bg-emerald-500 text-white text-xs font-bold px-2 py-0.5 rounded-full">2</span></button>
                <button onclick="switchTab('wallet')" id="side-tab-wallet" class="w-full flex items-center space-x-3.5 px-4 py-3 rounded-xl text-left font-medium text-slate-300 hover:bg-navy-800 hover:text-white"><i class="fa-solid fa-wallet text-base w-6 text-center text-amber-300"></i><span>7-Gateway Wallet</span></button>
                <button onclick="switchTab('converter')" id="side-tab-converter" class="w-full flex items-center space-x-3.5 px-4 py-3 rounded-xl text-left font-medium text-slate-300 hover:bg-navy-800 hover:text-white"><i class="fa-solid fa-earth-americas text-base w-6 text-center text-cyan-300"></i><span>Currency FX</span></button>
                <button onclick="switchTab('profile')" id="side-tab-profile" class="w-full flex items-center space-x-3.5 px-4 py-3 rounded-xl text-left font-medium text-slate-300 hover:bg-navy-800 hover:text-white"><i class="fa-solid fa-user-circle text-base w-6 text-center text-sky-300"></i><span>Profile</span></button>
            </nav>

            <div class="p-4 m-4 rounded-2xl bg-gradient-to-br from-navy-800 to-navy-950 border border-navy-700/80 space-y-2">
                <div class="flex items-center justify-between">
                    <span class="text-xs text-slate-400 font-medium">Wallet Balance</span>
                    <button onclick="toggleDisplayCurrency()" class="text-[10px] font-bold bg-navy-700 hover:bg-navy-600 text-blue-200 px-2 py-0.5 rounded-md">USD / BDT</button>
                </div>
                <p id="sidebar-balance" class="text-2xl font-bold text-white tracking-tight">$2,480.00</p>
                <button onclick="openTxModal('Send Money')" class="w-full bg-emerald-500 hover:bg-emerald-400 text-navy-950 font-bold text-xs py-2 rounded-xl transition"><i class="fa-solid fa-paper-plane mr-1.5"></i>Quick Send</button>
                <button onclick="logoutUser()" class="w-full text-[11px] text-slate-400 hover:text-rose-400 pt-1"><i class="fa-solid fa-right-from-bracket mr-1"></i>Sign Out</button>
            </div>
        </aside>

        <div class="flex-1 md:ml-64 lg:ml-72 flex flex-col min-h-screen pb-20 md:pb-6">
            <header class="sticky top-0 z-20 bg-white/95 dark:bg-navy-900/95 backdrop-blur-md border-b border-slate-200 dark:border-navy-800 px-4 lg:px-6 py-3 flex items-center justify-between shadow-sm">
                <div class="flex items-center space-x-2.5 md:hidden">
                    <div class="w-8 h-8 rounded-lg bg-gradient-to-br from-blue-500 to-emerald-400 flex items-center justify-center"><i class="fa-solid fa-comments-dollar text-white text-sm"></i></div>
                    <h1 class="text-base font-extrabold">Talkative</h1>
                </div>
                <div class="hidden md:flex items-center space-x-2">
                    <h2 id="desktop-header-title" class="text-xl font-bold">Social Feed</h2>
                    <span class="hidden lg:inline-flex items-center px-2 py-0.5 rounded-full bg-emerald-50 dark:bg-emerald-950/50 text-emerald-700 dark:text-emerald-300 border border-emerald-200 dark:border-emerald-800 text-[10px] font-bold">FREE — $0.00 Upload / Download / Post / Live</span>
                </div>

                <div class="hidden sm:flex items-center bg-slate-100 dark:bg-navy-800 border border-slate-200 dark:border-navy-700 rounded-full px-4 py-1.5 w-48 lg:w-64">
                    <i class="fa-solid fa-magnifying-glass text-slate-400 text-xs mr-2"></i>
                    <input oninput="renderFeed(this.value.toLowerCase())" type="text" placeholder="Search posts..." class="bg-transparent text-xs outline-none w-full dark:text-white">
                </div>

                <div class="flex items-center space-x-2">
                    <button onclick="toggleDarkMode()" class="w-9 h-9 rounded-full bg-slate-100 dark:bg-navy-800 flex items-center justify-center text-amber-500"><i class="fa-solid fa-circle-half-stroke"></i></button>
                    <span id="header-user-id-badge" class="hidden sm:inline-flex items-center px-2.5 py-1 rounded-full bg-blue-50 dark:bg-navy-800 text-blue-700 dark:text-blue-300 border border-blue-200 dark:border-navy-700 text-[11px] font-mono font-bold">TLK-GUEST</span>
                    <button onclick="switchTab('wallet')" class="flex items-center space-x-1.5 bg-navy-900 dark:bg-blue-600 text-white px-3 py-1.5 rounded-full text-xs font-bold"><i class="fa-solid fa-wallet text-emerald-400 dark:text-white"></i><span id="header-balance">$2,480.00</span></button>
                    <button onclick="switchTab('profile')" id="header-avatar" class="w-9 h-9 rounded-full bg-blue-600 text-white font-bold text-xs flex items-center justify-center">OH</button>
                </div>
            </header>

            <!-- TAB: SOCIAL FEED -->
            <section id="tab-feed" class="flex-1 max-w-2xl w-full mx-auto px-3 sm:px-4 py-5 space-y-5">
                <div class="bg-white dark:bg-navy-900 rounded-2xl p-4 shadow-sm border border-slate-200/80 dark:border-navy-800">
                    <div class="flex items-center justify-between mb-3">
                        <h3 class="text-sm font-bold">Stories</h3>
                        <button onclick="switchTab('reels')" class="text-xs font-semibold text-blue-600 dark:text-blue-400 hover:underline">View Reels →</button>
                    </div>
                    <div id="stories-bar" class="flex space-x-3 overflow-x-auto no-scrollbar pb-1"></div>
                </div>

                <div class="bg-white dark:bg-navy-900 rounded-2xl p-4 shadow-sm border border-slate-200/80 dark:border-navy-800">
                    <div class="flex space-x-3">
                        <div id="composer-avatar" class="w-10 h-10 rounded-full bg-navy-900 dark:bg-blue-600 text-white font-bold text-xs flex items-center justify-center flex-shrink-0">OH</div>
                        <div class="flex-1 space-y-2">
                            <textarea id="post-text-input" rows="2" placeholder="Share original-resolution photos, video, audio, links, polls, docs, or locations..." class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-200 dark:border-navy-700 rounded-xl p-3 text-sm outline-none focus:border-blue-500 resize-none dark:text-white"></textarea>
                            <div id="composer-attachment-panel" class="hidden bg-slate-50 dark:bg-navy-800 border border-slate-200 dark:border-navy-700 rounded-xl p-3 text-xs space-y-2"></div>
                        </div>
                    </div>
                    <div class="flex flex-wrap items-center justify-between gap-2 mt-3 pt-3 border-t border-slate-100 dark:border-navy-800">
                        <div class="flex flex-wrap gap-1">
                            <button onclick="toggleComposerAttachment('media')" class="px-2.5 py-1.5 rounded-lg hover:bg-slate-100 dark:hover:bg-navy-800 text-xs font-semibold"><i class="fa-solid fa-photo-film text-emerald-500 mr-1"></i>Raw Media</button>
                            <button onclick="toggleComposerAttachment('link')" class="px-2.5 py-1.5 rounded-lg hover:bg-slate-100 dark:hover:bg-navy-800 text-xs font-semibold"><i class="fa-solid fa-link text-blue-500 mr-1"></i>Link</button>
                            <button onclick="toggleComposerAttachment('poll')" class="px-2.5 py-1.5 rounded-lg hover:bg-slate-100 dark:hover:bg-navy-800 text-xs font-semibold"><i class="fa-solid fa-square-poll-horizontal text-purple-500 mr-1"></i>Poll</button>
                            <button onclick="toggleComposerAttachment('doc')" class="px-2.5 py-1.5 rounded-lg hover:bg-slate-100 dark:hover:bg-navy-800 text-xs font-semibold"><i class="fa-solid fa-file-lines text-amber-500 mr-1"></i>Doc</button>
                            <button onclick="toggleComposerAttachment('location')" class="px-2.5 py-1.5 rounded-lg hover:bg-slate-100 dark:hover:bg-navy-800 text-xs font-semibold"><i class="fa-solid fa-location-dot text-rose-500 mr-1"></i>Location</button>
                        </div>
                        <button onclick="publishPost()" class="bg-navy-900 dark:bg-blue-600 text-white px-5 py-2 rounded-xl text-xs font-bold shadow">Post</button>
                    </div>
                    <p class="mt-2 text-[11px] font-semibold text-emerald-600 dark:text-emerald-400">FREE — $0.00 Upload / Download / Post • Original HQ preserved</p>
                </div>

                <div id="feed-container" class="space-y-5"></div>
            </section>

            <!-- TAB: STORIES & REELS -->
            <section id="tab-reels" class="hidden flex-1 max-w-5xl w-full mx-auto px-3 sm:px-4 py-5 space-y-6">
                <div class="bg-gradient-to-r from-navy-900 via-indigo-900 to-blue-800 rounded-3xl p-6 text-white flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 shadow-lg">
                    <div>
                        <h2 class="text-2xl font-extrabold">Stories & Reels</h2>
                        <p class="text-sm text-blue-200 mt-1">Original HQ stories and reels • FREE — $0.00 Upload / Download / Post</p>
                    </div>
                    <div class="flex gap-2">
                        <button onclick="document.getElementById('create-story-modal').classList.remove('hidden')" class="bg-white/15 hover:bg-white/25 border border-white/25 px-4 py-2.5 rounded-xl text-xs font-bold"><i class="fa-solid fa-plus mr-1"></i>Story</button>
                        <button onclick="document.getElementById('create-reel-modal').classList.remove('hidden')" class="bg-emerald-500 hover:bg-emerald-400 text-navy-950 px-4 py-2.5 rounded-xl text-xs font-bold"><i class="fa-solid fa-video mr-1"></i>Reel</button>
                    </div>
                </div>
                <div id="reels-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5"></div>
            </section>

            <!-- TAB: LIVE & VIDEO VAULT -->
            <section id="tab-live" class="hidden flex-1 max-w-6xl w-full mx-auto px-3 sm:px-4 py-5 space-y-6">
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
                    <div class="lg:col-span-2 bg-white dark:bg-navy-900 rounded-3xl p-4 sm:p-5 shadow-sm border border-slate-200 dark:border-navy-800 space-y-4">
                        <div class="flex flex-wrap items-center justify-between gap-2">
                            <div class="flex items-center space-x-2">
                                <span id="live-status-badge" class="inline-flex items-center space-x-1.5 px-3 py-1 rounded-full bg-slate-100 dark:bg-navy-800 text-xs font-bold"><span class="w-2 h-2 rounded-full bg-slate-400"></span><span>OFFLINE</span></span>
                                <span id="live-timer-display" class="font-mono text-xs sm:text-sm font-extrabold bg-slate-100 dark:bg-navy-800 px-3 py-1 rounded-full">00:00:00 / 05:00:00</span>
                            </div>
                            <span class="px-2.5 py-1 rounded-full bg-emerald-50 dark:bg-emerald-950/40 text-emerald-700 dark:text-emerald-300 text-[10px] font-extrabold">FREE — $0.00 Live</span>
                        </div>

                        <div class="relative rounded-2xl overflow-hidden bg-navy-950 aspect-video flex items-center justify-center border border-navy-800">
                            <video id="live-camera-video" autoplay playsinline muted class="hidden w-full h-full object-cover"></video>
                            <div id="live-fallback-ui" class="text-center p-6 space-y-2 text-slate-300">
                                <div class="w-16 h-16 mx-auto rounded-2xl bg-navy-800 flex items-center justify-center text-2xl text-rose-400"><i class="fa-solid fa-tower-broadcast"></i></div>
                                <h3 class="text-base font-bold text-white">Talkative Live Studio (Max 5 Hours)</h3>
                                <p class="text-xs text-slate-400 max-w-sm mx-auto">Auto-saves on end. Choose <strong>Public</strong> or <strong>Hidden</strong> freely.</p>
                            </div>
                            <div id="live-overlay-tag" class="hidden absolute top-3 left-3 bg-rose-600 text-white px-2.5 py-1 rounded-lg text-[11px] font-extrabold flex items-center space-x-1.5"><span class="w-2 h-2 rounded-full bg-white animate-live-pulse"></span><span>LIVE HQ</span></div>
                        </div>

                        <div class="flex flex-col sm:flex-row gap-2.5">
                            <input id="live-title-input" type="text" placeholder="Live stream title..." class="flex-1 bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-3.5 py-2.5 text-sm outline-none dark:text-white">
                            <select id="live-initial-vis" class="bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-3 py-2.5 text-sm outline-none dark:text-white">
                                <option value="Public">Public on Save</option>
                                <option value="Hidden">Hidden on Save</option>
                            </select>
                            <button onclick="toggleCameraPreview()" class="px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-navy-800 text-xs font-bold"><i class="fa-solid fa-video mr-1 text-blue-600"></i>Camera</button>
                            <button onclick="startOrStopLive()" id="btn-live-action" class="px-5 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-500 text-white text-xs font-extrabold shadow"><i class="fa-solid fa-circle-dot mr-1.5"></i>Go Live (FREE — $0.00)</button>
                        </div>
                    </div>

                    <div class="bg-white dark:bg-navy-900 rounded-3xl p-4 shadow-sm border border-slate-200 dark:border-navy-800 flex flex-col h-[360px] lg:h-auto">
                        <div class="flex items-center justify-between pb-3 border-b border-slate-100 dark:border-navy-800">
                            <h3 class="text-sm font-bold">Live Chat</h3>
                            <span class="text-[10px] font-bold bg-emerald-50 dark:bg-emerald-950/40 text-emerald-600 px-2 py-0.5 rounded-full">FREE — $0.00</span>
                        </div>
                        <div id="live-chat-messages" class="flex-1 overflow-y-auto py-3 space-y-2 text-xs">
                            <div class="bg-slate-50 dark:bg-navy-800 p-2.5 rounded-xl"><span class="font-bold text-blue-600">System:</span> 5-hour live broadcast ready.</div>
                        </div>
                        <div class="pt-2 border-t border-slate-100 dark:border-navy-800 flex space-x-1.5">
                            <input id="live-chat-input" type="text" onkeypress="if(event.key==='Enter') sendLiveChat()" placeholder="Send live message..." class="flex-1 bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-3 py-2 text-xs outline-none dark:text-white">
                            <button onclick="sendLiveChat()" class="px-3.5 py-2 rounded-xl bg-navy-900 dark:bg-blue-600 text-white text-xs font-bold"><i class="fa-solid fa-paper-plane"></i></button>
                        </div>
                    </div>
                </div>

                <!-- 2+ Hour Video Vault -->
                <div class="bg-white dark:bg-navy-900 rounded-3xl p-5 sm:p-6 shadow-sm border border-slate-200 dark:border-navy-800 space-y-3">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <div>
                            <h3 class="text-base sm:text-lg font-bold">2+ Hour Video Vault (Original Bitrate)</h3>
                            <p class="text-xs text-slate-500">Upload, download, share, or transact long-form videos.</p>
                        </div>
                        <span class="text-[11px] font-bold bg-emerald-50 dark:bg-emerald-950/40 text-emerald-700 dark:text-emerald-300 border border-emerald-200 dark:border-emerald-800 px-3 py-1 rounded-full">FREE — $0.00 Upload / Download / Post</span>
                    </div>
                    <div class="grid grid-cols-1 md:grid-cols-12 gap-3">
                        <input id="vid-title" type="text" placeholder="Video title" class="md:col-span-4 bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-3.5 py-2.5 text-sm outline-none dark:text-white">
                        <input id="vid-duration" type="number" min="0.5" step="0.5" value="2.5" class="md:col-span-2 bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-3.5 py-2.5 text-sm outline-none dark:text-white">
                        <select id="vid-visibility" class="md:col-span-2 bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-3 py-2.5 text-sm outline-none dark:text-white">
                            <option value="Public">Public</option>
                            <option value="Hidden">Hidden</option>
                        </select>
                        <input id="vid-price" type="number" min="0" step="1" value="5" class="md:col-span-2 bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-3.5 py-2.5 text-sm outline-none dark:text-white">
                        <button onclick="uploadLongFormVideo()" class="md:col-span-2 bg-navy-900 dark:bg-blue-600 text-white rounded-xl py-2.5 px-4 text-xs font-bold shadow"><i class="fa-solid fa-cloud-arrow-up mr-1"></i>Save</button>
                    </div>
                    <label class="inline-flex items-center space-x-2 cursor-pointer bg-slate-50 dark:bg-navy-800 border border-dashed border-slate-300 dark:border-navy-700 px-3 py-2 rounded-xl text-xs text-slate-600 dark:text-slate-300">
                        <i class="fa-solid fa-file-video text-blue-500"></i>
                        <span id="vid-file-label">Attach original video file (no compression)</span>
                        <input id="vid-file-input" type="file" accept="video/*" class="hidden" onchange="onVideoFilePicked(event)">
                    </label>
                    <div id="saved-videos-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 pt-2"></div>
                </div>
            </section>

            <!-- TAB: WHATSAPP-STYLE MESSENGER WITH AUDIO & VIDEO CALLS -->
            <section id="tab-chats" class="hidden flex-1 max-w-6xl w-full mx-auto px-0 sm:px-4 sm:py-5 h-[calc(100vh-128px)] md:h-[calc(100vh-88px)]">
                <div class="bg-white dark:bg-navy-900 sm:rounded-2xl shadow-sm border border-slate-200 dark:border-navy-800 h-full flex overflow-hidden">
                    <div id="chat-contacts-panel" class="w-full md:w-80 border-r border-slate-200 dark:border-navy-800 flex flex-col">
                        <div class="p-4 border-b border-slate-100 dark:border-navy-800">
                            <h3 class="text-lg font-bold mb-2">Messenger</h3>
                            <input id="chat-search-input" oninput="renderContacts()" type="text" placeholder="Search accounts..." class="w-full bg-slate-100 dark:bg-navy-800 rounded-xl px-3 py-2 text-xs outline-none dark:text-white">
                        </div>
                        <div id="contacts-list" class="flex-1 overflow-y-auto divide-y divide-slate-100 dark:divide-navy-800"></div>
                    </div>

                    <div id="chat-window-panel" class="hidden md:flex flex-1 flex-col relative">
                        <div class="px-4 py-3 border-b border-slate-200 dark:border-navy-800 bg-slate-50 dark:bg-navy-800 flex items-center justify-between gap-2">
                            <div class="flex items-center space-x-3 min-w-0">
                                <button onclick="closeMobileChat()" class="md:hidden p-1"><i class="fa-solid fa-arrow-left"></i></button>
                                <img id="active-chat-avatar" src="https://placehold.co/100x100/10b981/ffffff?text=MC" class="w-10 h-10 rounded-full object-cover">
                                <div class="min-w-0">
                                    <h4 id="active-chat-name" class="font-bold text-sm truncate">Maya Chen</h4>
                                    <p id="active-chat-status" class="text-[11px] text-emerald-500 font-medium truncate">Online • Original HQ</p>
                                </div>
                            </div>
                            <div class="flex items-center space-x-1.5">
                                <button onclick="startAccountCall('audio')" title="Audio Call" class="w-9 h-9 rounded-full bg-emerald-50 dark:bg-emerald-950/50 text-emerald-600 hover:bg-emerald-100 flex items-center justify-center"><i class="fa-solid fa-phone"></i></button>
                                <button onclick="startAccountCall('video')" title="Video Call" class="w-9 h-9 rounded-full bg-blue-50 dark:bg-blue-950/50 text-blue-600 hover:bg-blue-100 flex items-center justify-center"><i class="fa-solid fa-video"></i></button>
                                <button onclick="quickPayFromChat()" class="bg-navy-900 dark:bg-blue-600 text-white px-3 py-1.5 rounded-full text-xs font-bold"><i class="fa-solid fa-paper-plane mr-1"></i>Pay</button>
                            </div>
                        </div>

                        <div id="chat-messages-container" class="flex-1 overflow-y-auto p-4 space-y-3 chat-wallpaper"></div>

                        <div id="chat-attach-menu" class="hidden absolute bottom-16 left-3 bg-white dark:bg-navy-800 border border-slate-200 dark:border-navy-700 rounded-2xl shadow-xl p-2 grid grid-cols-2 gap-1.5 z-20 w-56">
                            <label class="p-2 rounded-xl hover:bg-slate-100 dark:hover:bg-navy-700 text-xs font-semibold cursor-pointer"><i class="fa-solid fa-image text-emerald-500 mr-1.5"></i>Raw Photo<input type="file" accept="image/*" class="hidden" onchange="sendRawChatFile(event,'image')"></label>
                            <label class="p-2 rounded-xl hover:bg-slate-100 dark:hover:bg-navy-700 text-xs font-semibold cursor-pointer"><i class="fa-solid fa-film text-blue-500 mr-1.5"></i>Raw Video<input type="file" accept="video/*" class="hidden" onchange="sendRawChatFile(event,'video')"></label>
                            <label class="p-2 rounded-xl hover:bg-slate-100 dark:hover:bg-navy-700 text-xs font-semibold cursor-pointer"><i class="fa-solid fa-file-audio text-purple-500 mr-1.5"></i>HQ Audio<input type="file" accept="audio/*" class="hidden" onchange="sendRawChatFile(event,'audio')"></label>
                            <label class="p-2 rounded-xl hover:bg-slate-100 dark:hover:bg-navy-700 text-xs font-semibold cursor-pointer"><i class="fa-solid fa-file-lines text-amber-500 mr-1.5"></i>Raw File<input type="file" class="hidden" onchange="sendRawChatFile(event,'file')"></label>
                        </div>

                        <div class="p-3 bg-slate-50 dark:bg-navy-800 border-t border-slate-200 dark:border-navy-700 flex items-center space-x-1.5">
                            <button onclick="document.getElementById('chat-attach-menu').classList.toggle('hidden')" class="w-9 h-9 rounded-full hover:bg-slate-200 dark:hover:bg-navy-700 flex items-center justify-center"><i class="fa-solid fa-paperclip"></i></button>
                            <input id="chat-message-input" type="text" onkeypress="if(event.key==='Enter') sendMessage()" placeholder="Type a message..." class="flex-1 bg-white dark:bg-navy-900 border border-slate-300 dark:border-navy-700 rounded-full px-4 py-2 text-sm outline-none dark:text-white">
                            <button onclick="sendMessage()" class="w-10 h-10 rounded-full bg-navy-900 dark:bg-blue-600 text-white flex items-center justify-center"><i class="fa-solid fa-paper-plane text-sm"></i></button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- TAB: 7-GATEWAY WALLET -->
            <section id="tab-wallet" class="hidden flex-1 max-w-5xl w-full mx-auto px-3 sm:px-4 py-5 space-y-6">
                <div class="bg-gradient-to-br from-navy-950 via-navy-900 to-blue-900 rounded-3xl p-6 sm:p-8 text-white shadow-xl">
                    <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
                        <div>
                            <p class="text-blue-200 text-xs font-semibold uppercase tracking-wider mb-1">Total Wallet Balance</p>
                            <h2 id="wallet-main-balance" class="text-3xl sm:text-5xl font-extrabold tracking-tight">$2,480.00</h2>
                            <p id="wallet-alt-balance" class="text-sm text-emerald-300 mt-1 font-medium">≈ ৳ 297,600.00 BDT</p>
                        </div>
                        <button onclick="toggleDisplayCurrency()" class="self-start bg-white/15 hover:bg-white/25 border border-white/20 px-3.5 py-2 rounded-xl text-xs font-bold">Switch USD / BDT</button>
                    </div>
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 mt-6 pt-6 border-t border-white/15">
                        <button onclick="openTxModal('Send Money')" class="bg-emerald-500 hover:bg-emerald-400 text-navy-950 rounded-2xl p-3 font-bold text-xs shadow"><i class="fa-solid fa-paper-plane block text-lg mb-1"></i>Send Money</button>
                        <button onclick="openTxModal('Add Money')" class="bg-white/10 hover:bg-white/20 border border-white/15 rounded-2xl p-3 font-semibold text-xs"><i class="fa-solid fa-circle-plus text-sky-300 block text-lg mb-1"></i>Add Money</button>
                        <button onclick="openTxModal('Cash Out')" class="bg-white/10 hover:bg-white/20 border border-white/15 rounded-2xl p-3 font-semibold text-xs"><i class="fa-solid fa-money-bill-transfer text-amber-300 block text-lg mb-1"></i>Cash Out</button>
                        <button onclick="openTxModal('Pay Bill')" class="bg-white/10 hover:bg-white/20 border border-white/15 rounded-2xl p-3 font-semibold text-xs"><i class="fa-solid fa-file-invoice-dollar text-pink-300 block text-lg mb-1"></i>Pay Bill</button>
                    </div>
                </div>

                <div class="bg-white dark:bg-navy-900 rounded-3xl p-5 shadow-sm border border-slate-200 dark:border-navy-800">
                    <h3 class="text-base font-bold mb-4">7 Supported Gateways</h3>
                    <div id="wallet-gateways-grid" class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-7 gap-2.5"></div>
                </div>

                <div class="bg-white dark:bg-navy-900 rounded-3xl p-5 shadow-sm border border-slate-200 dark:border-navy-800">
                    <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 mb-4">
                        <h3 class="text-base font-bold">Transactions <span class="text-xs font-normal text-slate-400">(Click for Printable Receipt)</span></h3>
                        <input id="tx-search" oninput="renderTransactions()" type="text" placeholder="Search ID, gateway..." class="bg-slate-100 dark:bg-navy-800 border border-slate-200 dark:border-navy-700 rounded-full px-3.5 py-1.5 text-xs outline-none dark:text-white sm:w-60">
                    </div>
                    <div id="transactions-list" class="divide-y divide-slate-100 dark:divide-navy-800"></div>
                </div>
            </section>

            <!-- TAB: GLOBAL CURRENCY CONVERTER -->
            <section id="tab-converter" class="hidden flex-1 max-w-3xl w-full mx-auto px-3 sm:px-4 py-6 space-y-5">
                <div class="bg-white dark:bg-navy-900 rounded-3xl p-6 sm:p-8 shadow-sm border border-slate-200 dark:border-navy-800 space-y-5">
                    <div class="flex items-center justify-between gap-3">
                        <div>
                            <h2 class="text-xl font-extrabold">Global Currency Converter</h2>
                            <p class="text-xs text-slate-500">All major world currencies • Fee preview • Printable summary</p>
                        </div>
                        <button onclick="printFxSummary()" class="px-3.5 py-2 rounded-xl bg-navy-900 dark:bg-blue-600 text-white text-xs font-bold shadow"><i class="fa-solid fa-print mr-1.5"></i>Print Summary</button>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div><label class="block text-xs font-bold mb-1">Amount</label><input id="conv-amount" oninput="runConversion()" type="number" value="100" min="0" step="any" class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-2xl px-4 py-3 text-lg font-extrabold outline-none dark:text-white"></div>
                        <div><label class="block text-xs font-bold mb-1">Fee %</label><input id="conv-fee-pct" oninput="runConversion()" type="number" value="1.5" min="0" max="20" step="0.1" class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-2xl px-4 py-3 text-lg font-bold outline-none dark:text-white"></div>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-11 gap-3 items-center">
                        <div class="sm:col-span-5"><select id="conv-from" onchange="runConversion()" class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-2xl px-3.5 py-3 text-sm font-semibold outline-none dark:text-white"></select></div>
                        <div class="sm:col-span-1 flex justify-center"><button onclick="swapCurrencies()" class="w-10 h-10 rounded-full bg-navy-900 dark:bg-blue-600 text-white flex items-center justify-center"><i class="fa-solid fa-right-left"></i></button></div>
                        <div class="sm:col-span-5"><select id="conv-to" onchange="runConversion()" class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-2xl px-3.5 py-3 text-sm font-semibold outline-none dark:text-white"></select></div>
                    </div>
                    <div class="p-6 rounded-2xl bg-gradient-to-br from-navy-900 to-blue-800 text-white shadow-lg flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
                        <div><p class="text-xs text-blue-200 uppercase">Converted</p><p id="conv-result" class="text-3xl font-extrabold">12,000.00 BDT</p></div>
                        <div class="sm:text-right"><p id="conv-rate-info" class="text-sm font-bold text-emerald-300">1 USD = 120.00 BDT</p><p id="conv-fee-info" class="text-xs text-blue-100">Est. Fee: 1.50 USD</p></div>
                    </div>
                </div>
            </section>

            <!-- TAB: PROFILE -->
            <section id="tab-profile" class="hidden flex-1 max-w-3xl w-full mx-auto px-3 sm:px-4 py-5 space-y-5">
                <div class="bg-white dark:bg-navy-900 rounded-3xl overflow-hidden shadow-sm border border-slate-200 dark:border-navy-800">
                    <div class="h-28 bg-gradient-to-r from-navy-950 via-blue-800 to-emerald-600"></div>
                    <div class="px-6 pb-6">
                        <div class="flex flex-col sm:flex-row sm:items-end justify-between -mt-10 gap-3">
                            <div class="flex items-end space-x-4">
                                <div id="profile-avatar-big" class="w-20 h-20 rounded-2xl bg-navy-900 text-white text-2xl font-extrabold flex items-center justify-center border-4 border-white dark:border-navy-900 shadow-md">OH</div>
                                <div class="pb-1">
                                    <h2 id="profile-name" class="text-xl font-bold">Open Guest</h2>
                                    <p id="profile-identifier" class="text-xs text-slate-500">Open Public Collaboration Hub</p>
                                    <span id="profile-user-id-badge" class="inline-flex items-center mt-1 px-2.5 py-0.5 rounded-full bg-blue-50 dark:bg-navy-800 text-blue-700 dark:text-blue-300 text-[11px] font-mono font-bold">TLK-GUEST</span>
                                </div>
                            </div>
                            <button onclick="logoutUser()" class="bg-rose-50 dark:bg-rose-950/40 text-rose-600 px-4 py-2 rounded-xl text-xs font-bold self-start sm:self-auto"><i class="fa-solid fa-right-from-bracket mr-1"></i>Sign Out</button>
                        </div>
                        <div class="mt-4 grid grid-cols-1 sm:grid-cols-2 gap-2.5 text-xs bg-slate-50 dark:bg-navy-800 p-3.5 rounded-2xl">
                            <div><span class="text-slate-400 block">Date of Birth</span><span id="profile-dob" class="font-semibold">—</span></div>
                            <div><span class="text-slate-400 block">Address</span><span id="profile-address" class="font-semibold">—</span></div>
                        </div>
                    </div>
                </div>
            </section>
        </div>

        <nav class="md:hidden fixed bottom-0 inset-x-0 bg-white dark:bg-navy-900 border-t border-slate-200 dark:border-navy-800 px-1 py-1.5 flex justify-around items-center z-40">
            <button onclick="switchTab('feed')" id="mob-tab-feed" class="flex flex-col items-center space-y-0.5 px-2 py-1 nav-mob-active"><div class="mob-pill px-2.5 py-0.5 rounded-full"><i class="fa-solid fa-house text-sm"></i></div><span class="text-[10px]">Feed</span></button>
            <button onclick="switchTab('reels')" id="mob-tab-reels" class="flex flex-col items-center space-y-0.5 px-2 py-1 text-slate-500"><div class="mob-pill px-2.5 py-0.5 rounded-full"><i class="fa-solid fa-clapperboard text-sm"></i></div><span class="text-[10px]">Reels</span></button>
            <button onclick="switchTab('live')" id="mob-tab-live" class="flex flex-col items-center space-y-0.5 px-2 py-1 text-slate-500"><div class="mob-pill px-2.5 py-0.5 rounded-full"><i class="fa-solid fa-tower-broadcast text-sm"></i></div><span class="text-[10px]">Live</span></button>
            <button onclick="switchTab('chats')" id="mob-tab-chats" class="relative flex flex-col items-center space-y-0.5 px-2 py-1 text-slate-500"><div class="mob-pill px-2.5 py-0.5 rounded-full"><i class="fa-brands fa-whatsapp text-base"></i></div><span id="mob-unread-badge" class="absolute top-0 right-1 bg-emerald-500 text-white text-[9px] font-bold px-1 rounded-full">2</span><span class="text-[10px]">Chats</span></button>
            <button onclick="switchTab('wallet')" id="mob-tab-wallet" class="flex flex-col items-center space-y-0.5 px-2 py-1 text-slate-500"><div class="mob-pill px-2.5 py-0.5 rounded-full"><i class="fa-solid fa-wallet text-sm"></i></div><span class="text-[10px]">Wallet</span></button>
            <button onclick="switchTab('converter')" id="mob-tab-converter" class="flex flex-col items-center space-y-0.5 px-2 py-1 text-slate-500"><div class="mob-pill px-2.5 py-0.5 rounded-full"><i class="fa-solid fa-earth-americas text-sm"></i></div><span class="text-[10px]">FX</span></button>
        </nav>
    </div>

    <!-- ===================================================================== -->
    <!-- 3. ACCOUNT-TO-ACCOUNT AUDIO & VIDEO CALL MODAL (WEBRTC + FALLBACK)    -->
    <!-- ===================================================================== -->
    <div id="call-modal" class="hidden fixed inset-0 z-50 bg-navy-950/95 backdrop-blur-md flex flex-col justify-between p-4 sm:p-6 text-white">
        <div class="flex items-center justify-between">
            <div class="flex items-center space-x-2 text-xs font-bold bg-white/10 px-3 py-1.5 rounded-full">
                <span id="call-type-icon" class="text-emerald-400"><i class="fa-solid fa-video"></i></span>
                <span id="call-mode-label">Account Video Call</span>
            </div>
            <span id="call-timer" class="font-mono text-sm font-extrabold bg-white/10 px-3.5 py-1.5 rounded-full">00:00</span>
        </div>

        <div class="relative flex-1 my-4 rounded-3xl overflow-hidden bg-navy-900 border border-navy-700 flex items-center justify-center">
            <video id="call-remote-video" autoplay playsinline class="hidden w-full h-full object-cover"></video>
            <div id="call-avatar-stage" class="text-center space-y-3 p-6">
                <img id="call-peer-avatar" src="https://placehold.co/150x150/10b981/ffffff?text=MC" class="w-28 h-28 mx-auto rounded-full border-4 border-emerald-400 shadow-2xl object-cover">
                <h3 id="call-peer-name" class="text-2xl font-extrabold">Maya Chen</h3>
                <p id="call-status-text" class="text-sm text-emerald-300 font-semibold animate-live-pulse">Ringing account...</p>
            </div>
            <video id="call-local-pip" autoplay playsinline muted class="hidden absolute bottom-4 right-4 w-28 sm:w-40 aspect-video rounded-2xl border-2 border-white/40 object-cover shadow-2xl bg-black"></video>
        </div>

        <div class="flex items-center justify-center gap-3 sm:gap-4">
            <button onclick="toggleCallMute()" id="btn-call-mute" class="w-12 h-12 rounded-full bg-white/15 hover:bg-white/25 flex items-center justify-center text-lg"><i class="fa-solid fa-microphone"></i></button>
            <button onclick="toggleCallCamera()" id="btn-call-cam" class="w-12 h-12 rounded-full bg-white/15 hover:bg-white/25 flex items-center justify-center text-lg"><i class="fa-solid fa-video"></i></button>
            <button onclick="toggleCallSpeaker()" id="btn-call-spk" class="w-12 h-12 rounded-full bg-white/15 hover:bg-white/25 flex items-center justify-center text-lg"><i class="fa-solid fa-volume-high"></i></button>
            <button onclick="toggleScreenShareSim()" id="btn-call-share" class="w-12 h-12 rounded-full bg-white/15 hover:bg-white/25 flex items-center justify-center text-lg"><i class="fa-solid fa-desktop"></i></button>
            <button onclick="endAccountCall()" class="w-14 h-14 rounded-full bg-rose-600 hover:bg-rose-500 flex items-center justify-center text-xl shadow-lg"><i class="fa-solid fa-phone-slash"></i></button>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- 4. FORGOT PASSWORD & ID RECOVERY MODAL                                -->
    <!-- ===================================================================== -->
    <div id="recovery-modal" class="hidden fixed inset-0 z-50 bg-navy-950/75 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white dark:bg-navy-900 rounded-3xl max-w-sm w-full p-6 shadow-2xl border border-slate-200 dark:border-navy-700 animate-fade-in-up space-y-3">
            <div class="flex justify-between items-center">
                <h3 class="text-lg font-extrabold">Recover ID &amp; Password</h3>
                <button onclick="closeRecoveryModal()" class="w-8 h-8 rounded-full bg-slate-100 dark:bg-navy-800 flex items-center justify-center"><i class="fa-solid fa-xmark"></i></button>
            </div>
            <p class="text-xs text-slate-500">Verify your registered Email/Phone and Date of Birth to recover your <code class="font-mono">TLK-XXXXX</code> ID and set a new password.</p>
            <input id="rec-contact" type="text" placeholder="Registered Email or Phone" class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-3.5 py-2.5 text-sm outline-none dark:text-white">
            <input id="rec-dob" type="date" class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-3.5 py-2.5 text-sm outline-none dark:text-white">
            <input id="rec-new-pw" type="password" placeholder="New Password" class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-3.5 py-2.5 text-sm outline-none dark:text-white">
            <input id="rec-confirm-pw" type="password" placeholder="Confirm New Password" class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-3.5 py-2.5 text-sm outline-none dark:text-white">
            <p id="rec-msg" class="hidden text-xs font-semibold px-3 py-2 rounded-lg"></p>
            <button onclick="submitAccountRecovery()" class="w-full bg-blue-600 hover:bg-blue-500 text-white py-3 rounded-xl font-bold text-sm">Recover ID &amp; Update Password</button>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- 5. HIDDEN ADMIN PORTAL (SAFE PLACEHOLDER CREDENTIALS)                -->
    <!-- ===================================================================== -->
    <div id="admin-login-modal" class="hidden fixed inset-0 z-50 bg-navy-950/80 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white dark:bg-navy-900 rounded-3xl max-w-sm w-full p-6 shadow-2xl border border-slate-200 dark:border-navy-700 space-y-4">
            <div class="flex justify-between items-center">
                <h3 class="text-lg font-extrabold"><i class="fa-solid fa-shield-halved text-blue-600 mr-2"></i>Admin Portal</h3>
                <button onclick="closeAdminModal()" class="w-8 h-8 rounded-full bg-slate-100 dark:bg-navy-800 flex items-center justify-center"><i class="fa-solid fa-xmark"></i></button>
            </div>
            <p class="text-[11px] bg-blue-50 dark:bg-navy-800 text-blue-700 dark:text-blue-300 p-2.5 rounded-xl">
                Placeholder Demo: <code class="font-mono">admin@example.com</code> / <code class="font-mono">AdminDemo2026!</code>
            </p>
            <input id="admin-id-input" type="text" placeholder="Admin email or phone" class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-4 py-2.5 text-sm outline-none dark:text-white">
            <input id="admin-pw-input" type="password" placeholder="Admin password" onkeypress="if(event.key==='Enter') loginAdmin()" class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-4 py-2.5 text-sm outline-none dark:text-white">
            <p id="admin-error" class="hidden text-xs font-semibold text-rose-600"></p>
            <button onclick="loginAdmin()" class="w-full bg-navy-900 dark:bg-blue-600 text-white py-3 rounded-xl font-bold text-sm">Enter Admin</button>
        </div>
    </div>

    <div id="admin-dashboard" class="hidden min-h-screen bg-slate-100 dark:bg-navy-950">
        <header class="bg-navy-950 text-white px-4 sm:px-8 py-4 flex items-center justify-between">
            <h1 class="text-lg font-extrabold"><i class="fa-solid fa-shield-halved text-emerald-400 mr-2"></i>Talkative Admin</h1>
            <button onclick="exitAdminDashboard()" class="bg-white/10 hover:bg-rose-600 px-4 py-2 rounded-xl text-xs font-bold">Exit Admin</button>
        </header>
        <main class="max-w-6xl mx-auto p-4 sm:p-8 space-y-6">
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                <div class="bg-white dark:bg-navy-900 p-5 rounded-2xl border border-slate-200 dark:border-navy-800"><p class="text-xs text-slate-500">Registered Users</p><p id="admin-total-users-kpi" class="text-2xl font-extrabold mt-1">0</p></div>
                <div class="bg-white dark:bg-navy-900 p-5 rounded-2xl border border-slate-200 dark:border-navy-800"><p class="text-xs text-slate-500">Active Gateways</p><p id="admin-active-gw-count" class="text-2xl font-extrabold text-blue-600 mt-1">7 / 7</p></div>
                <div class="bg-white dark:bg-navy-900 p-5 rounded-2xl border border-slate-200 dark:border-navy-800"><p class="text-xs text-slate-500">Pricing</p><p class="text-2xl font-extrabold text-emerald-600 mt-1">$0.00 Free</p></div>
            </div>
            <div class="bg-white dark:bg-navy-900 p-6 rounded-3xl border border-slate-200 dark:border-navy-800 space-y-3">
                <h2 class="text-base font-bold">Gateway Controls</h2>
                <div id="admin-gateway-toggles" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-2.5"></div>
            </div>
            <div class="bg-white dark:bg-navy-900 p-6 rounded-3xl border border-slate-200 dark:border-navy-800 space-y-3">
                <h2 class="text-base font-bold">User Directory</h2>
                <div class="overflow-x-auto">
                    <table class="w-full text-left text-xs">
                        <thead><tr class="border-b border-slate-200 dark:border-navy-700 text-slate-500 uppercase text-[10px]"><th class="py-2 px-3">ID</th><th class="py-2 px-3">Name</th><th class="py-2 px-3">Contact</th><th class="py-2 px-3">DOB / Address</th><th class="py-2 px-3">Balance</th><th class="py-2 px-3">Status</th><th class="py-2 px-3 text-right">Action</th></tr></thead>
                        <tbody id="admin-user-directory-body" class="divide-y divide-slate-100 dark:divide-navy-800"></tbody>
                    </table>
                </div>
            </div>
        </main>
    </div>

    <!-- ===================================================================== -->
    <!-- 6. TRANSACTION, RECEIPT, FX PRINT, STORY & REEL MODALS                -->
    <!-- ===================================================================== -->
    <div id="transaction-modal" class="hidden fixed inset-0 z-50 bg-navy-950/60 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white dark:bg-navy-900 rounded-3xl max-w-md w-full p-6 shadow-2xl max-h-[92vh] overflow-y-auto">
            <div class="flex justify-between items-center mb-4">
                <h3 id="tx-modal-title" class="text-xl font-extrabold">Send Money</h3>
                <button onclick="closeTxModal()" class="w-8 h-8 rounded-full bg-slate-100 dark:bg-navy-800 flex items-center justify-center"><i class="fa-solid fa-xmark"></i></button>
            </div>
            <div class="grid grid-cols-4 gap-1 bg-slate-100 dark:bg-navy-800 p-1 rounded-xl mb-4 text-[11px] font-bold">
                <button onclick="setTxAction('Send Money')" id="tx-act-send" class="py-1.5 rounded-lg bg-white dark:bg-navy-700 shadow-sm">Send</button>
                <button onclick="setTxAction('Add Money')" id="tx-act-add" class="py-1.5 rounded-lg text-slate-500">Add</button>
                <button onclick="setTxAction('Cash Out')" id="tx-act-out" class="py-1.5 rounded-lg text-slate-500">Cash Out</button>
                <button onclick="setTxAction('Pay Bill')" id="tx-act-bill" class="py-1.5 rounded-lg text-slate-500">Pay Bill</button>
            </div>
            <div id="modal-gateway-grid" class="grid grid-cols-3 sm:grid-cols-4 gap-2 mb-4"></div>
            <div class="space-y-3">
                <input id="tx-recipient-input" type="text" placeholder="Recipient (Phone / Email / UPI / Binance ID)" class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-4 py-2.5 text-sm outline-none dark:text-white">
                <input id="tx-amount-input" oninput="updateFeePreview()" type="number" min="0.01" step="0.01" placeholder="Amount (USD $)" class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-4 py-2.5 text-sm font-bold outline-none dark:text-white">
                <div class="bg-slate-50 dark:bg-navy-800 rounded-2xl p-3 text-xs space-y-1 border border-slate-200 dark:border-navy-700">
                    <div class="flex justify-between"><span class="text-slate-500">Gateway Fee:</span><span id="tx-fee-preview" class="font-bold">$0.00</span></div>
                    <div class="flex justify-between border-t border-slate-200 dark:border-navy-700 pt-1"><span class="font-bold">Total Debit:</span><span id="tx-total-preview" class="font-extrabold text-blue-600">$0.00</span></div>
                </div>
            </div>
            <button onclick="confirmTransaction()" class="w-full mt-5 bg-navy-900 dark:bg-blue-600 text-white py-3.5 rounded-xl font-bold text-sm shadow-lg"><i class="fa-solid fa-lock text-emerald-400 mr-1.5"></i>Confirm &amp; Print Receipt</button>
        </div>
    </div>

    <div id="receipt-modal" class="hidden fixed inset-0 z-50 bg-navy-950/70 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white dark:bg-navy-900 rounded-3xl max-w-sm w-full p-6 shadow-2xl text-center">
            <div class="w-14 h-14 mx-auto rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center text-2xl mb-3"><i class="fa-solid fa-check"></i></div>
            <h3 class="text-xl font-extrabold">Talkative Receipt</h3>
            <div class="bg-slate-50 dark:bg-navy-800 rounded-2xl p-4 my-4 text-left space-y-2 text-xs border border-slate-200 dark:border-navy-700">
                <div class="flex justify-between"><span class="text-slate-500">Action:</span><span id="rec-action" class="font-bold">Send Money</span></div>
                <div class="flex justify-between"><span class="text-slate-500">Gateway:</span><span id="rec-gateway" class="font-bold text-blue-600">bKash</span></div>
                <div class="flex justify-between"><span class="text-slate-500">Recipient:</span><span id="rec-recipient" class="font-semibold truncate max-w-[160px]">—</span></div>
                <div class="flex justify-between"><span class="text-slate-500">Amount:</span><span id="rec-amount" class="font-bold">$0.00</span></div>
                <div class="flex justify-between"><span class="text-slate-500">Fee:</span><span id="rec-fee" class="font-semibold">$0.00</span></div>
                <div class="flex justify-between pt-2 border-t border-slate-200 dark:border-navy-700 text-sm"><span class="font-bold">Total:</span><span id="rec-total" class="font-extrabold text-emerald-600">$0.00</span></div>
                <div class="flex justify-between pt-1 text-[11px]"><span class="text-slate-500">Ref ID:</span><span id="rec-id" class="font-mono font-bold">TK-000000</span></div>
                <div class="flex justify-between text-[11px]"><span class="text-slate-500">Date:</span><span id="rec-date">—</span></div>
            </div>
            <div class="no-print grid grid-cols-2 gap-2.5">
                <button onclick="printReceipt()" class="bg-blue-600 text-white py-2.5 rounded-xl font-bold text-xs"><i class="fa-solid fa-print mr-1.5"></i>Print</button>
                <button onclick="document.getElementById('receipt-modal').classList.add('hidden')" class="bg-navy-900 dark:bg-navy-700 text-white py-2.5 rounded-xl font-bold text-xs">Close</button>
            </div>
        </div>
    </div>

    <div id="fx-print-sheet" class="hidden max-w-xl mx-auto bg-white text-slate-900 p-8 rounded-2xl border">
        <h2 class="text-2xl font-extrabold mb-1">Talkative FX Conversion Summary</h2>
        <p id="fx-print-meta" class="text-xs text-slate-500 mb-4"></p>
        <div id="fx-print-body" class="space-y-2 text-sm"></div>
    </div>

    <div id="create-story-modal" class="hidden fixed inset-0 z-50 bg-navy-950/60 flex items-center justify-center p-4">
        <div class="bg-white dark:bg-navy-900 rounded-3xl max-w-sm w-full p-5 space-y-3 shadow-2xl">
            <h3 class="font-extrabold text-lg">Create Story</h3>
            <input id="story-caption-input" type="text" placeholder="Story caption..." class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-3.5 py-2.5 text-sm outline-none dark:text-white">
            <div class="flex justify-end space-x-2">
                <button onclick="document.getElementById('create-story-modal').classList.add('hidden')" class="px-4 py-2 rounded-xl bg-slate-100 dark:bg-navy-800 text-xs font-bold">Cancel</button>
                <button onclick="publishStory()" class="px-4 py-2 rounded-xl bg-blue-600 text-white text-xs font-bold">Publish</button>
            </div>
        </div>
    </div>

    <div id="create-reel-modal" class="hidden fixed inset-0 z-50 bg-navy-950/60 flex items-center justify-center p-4">
        <div class="bg-white dark:bg-navy-900 rounded-3xl max-w-sm w-full p-5 space-y-3 shadow-2xl">
            <h3 class="font-extrabold text-lg">Create Reel</h3>
            <input id="reel-caption-input" type="text" placeholder="Reel caption..." class="w-full bg-slate-50 dark:bg-navy-800 border border-slate-300 dark:border-navy-700 rounded-xl px-3.5 py-2.5 text-sm outline-none dark:text-white">
            <div class="flex justify-end space-x-2">
                <button onclick="document.getElementById('create-reel-modal').classList.add('hidden')" class="px-4 py-2 rounded-xl bg-slate-100 dark:bg-navy-800 text-xs font-bold">Cancel</button>
                <button onclick="publishReel()" class="px-4 py-2 rounded-xl bg-emerald-500 text-navy-950 text-xs font-bold">Publish</button>
            </div>
        </div>
    </div>

    <div id="toast" class="hidden fixed top-20 right-4 z-50 bg-navy-900 text-white px-4 py-3 rounded-2xl shadow-xl text-xs font-semibold flex items-center space-x-2 border border-navy-700 max-w-xs">
        <i class="fa-solid fa-circle-check text-emerald-400"></i><span id="toast-text">Notification</span>
    </div>

    <script>
        // ==================== STATE ====================
        const USD_TO_BDT = 120;
        const MAX_LIVE_SECONDS = 5 * 3600;
        let balanceUSD = 2480.00, showBDT = false, authMode = 'login', currentUser = null;
        let activeChatId = 1, currentTxAction = 'Send Money', currentGateway = 'bKash';
        let activeComposerType = null, rawComposerFile = null;
        let isLiveActive = false, liveSeconds = 0, liveInterval = null, liveStreamObj = null;
        let savedVideos = [], pickedVideoFile = null;

        // WebRTC Call State
        let callStream = null, callTimerInterval = null, callSeconds = 0;
        let callMuted = false, callCamOff = false, callSpeakerOn = true, callSharing = false, activeCallType = 'video';

        const gateways = [
            { id: 'bKash', label: 'bKash', bg: 'bg-pink-600', icon: 'bK', isText: true, pct: 0.0185, fixed: 0, feeLabel: '1.85%', enabled: true },
            { id: 'PayPal', label: 'PayPal', bg: 'bg-blue-700', icon: 'fa-brands fa-paypal', isText: false, pct: 0.029, fixed: 0.30, feeLabel: '2.9%+$0.30', enabled: true },
            { id: 'Google Wallet', label: 'Google Wallet', bg: 'bg-slate-900', icon: 'fa-brands fa-google-wallet', isText: false, pct: 0, fixed: 0, feeLabel: '0%', enabled: true },
            { id: 'Binance', label: 'Binance', bg: 'bg-amber-500', icon: 'BN', isText: true, pct: 0.001, fixed: 0, feeLabel: '0.1%', enabled: true },
            { id: 'WeChat Pay', label: 'WeChat Pay', bg: 'bg-green-600', icon: 'fa-brands fa-weixin', isText: false, pct: 0.006, fixed: 0, feeLabel: '0.6%', enabled: true },
            { id: 'UPI', label: 'UPI', bg: 'bg-orange-600', icon: 'UPI', isText: true, pct: 0, fixed: 0, feeLabel: '0%', enabled: true },
            { id: 'Visa Card', label: 'Visa Card', bg: 'bg-indigo-900', icon: 'fa-brands fa-cc-visa', isText: false, pct: 0.015, fixed: 0, feeLabel: '1.5%', enabled: true }
        ];

        const currencies = {
            USD: { name: 'US Dollar', rate: 1 }, BDT: { name: 'Bangladeshi Taka', rate: 120 }, EUR: { name: 'Euro', rate: 0.92 },
            GBP: { name: 'British Pound', rate: 0.79 }, INR: { name: 'Indian Rupee', rate: 84.5 }, CNY: { name: 'Chinese Yuan', rate: 7.25 },
            JPY: { name: 'Japanese Yen', rate: 154 }, AUD: { name: 'Australian Dollar', rate: 1.54 }, CAD: { name: 'Canadian Dollar', rate: 1.40 },
            SGD: { name: 'Singapore Dollar', rate: 1.34 }, MYR: { name: 'Malaysian Ringgit', rate: 4.46 }, AED: { name: 'UAE Dirham', rate: 3.67 },
            SAR: { name: 'Saudi Riyal', rate: 3.75 }, QAR: { name: 'Qatari Riyal', rate: 3.64 }, KWD: { name: 'Kuwaiti Dinar', rate: 0.31 },
            OMR: { name: 'Omani Rial', rate: 0.38 }, CHF: { name: 'Swiss Franc', rate: 0.88 }, KRW: { name: 'South Korean Won', rate: 1390 },
            THB: { name: 'Thai Baht', rate: 34.4 }, IDR: { name: 'Indonesian Rupiah', rate: 15850 }, PHP: { name: 'Philippine Peso', rate: 58.6 },
            VND: { name: 'Vietnamese Dong', rate: 25300 }, PKR: { name: 'Pakistani Rupee', rate: 278 }, LKR: { name: 'Sri Lankan Rupee', rate: 292 },
            NPR: { name: 'Nepalese Rupee', rate: 135 }, TRY: { name: 'Turkish Lira', rate: 34.6 }, BRL: { name: 'Brazilian Real', rate: 5.80 },
            MXN: { name: 'Mexican Peso', rate: 20.3 }, ZAR: { name: 'South African Rand', rate: 18.1 }, NGN: { name: 'Nigerian Naira', rate: 1650 },
            EGP: { name: 'Egyptian Pound', rate: 49.5 }, NZD: { name: 'New Zealand Dollar', rate: 1.70 }
        };

        let stories = [
            { id: 1, author: 'Maya', avatar: 'https://placehold.co/100x100/10b981/ffffff?text=MC', bg: 'from-blue-600 to-emerald-400', text: 'Original HQ stories & 5h Live!' },
            { id: 2, author: 'Liam', avatar: 'https://placehold.co/100x100/4f46e5/ffffff?text=LP', bg: 'from-indigo-500 to-pink-500', text: 'Audio/Video calls + 7 gateways.' }
        ];
        let reels = [
            { id: 1, author: 'Maya Chen', caption: 'Zero-fee original HQ reels', bg: 'from-navy-900 via-blue-800 to-emerald-700', likes: 94, liked: false, views: '1.2K' },
            { id: 2, author: 'Liam Patel', caption: '5-Hour Live Vault with Public/Hidden toggle', bg: 'from-indigo-900 via-purple-800 to-pink-700', likes: 67, liked: true, views: '820' }
        ];
        let posts = [
            { id: 1, author: 'Maya Chen', avatar: 'https://placehold.co/100x100/10b981/ffffff?text=MC', time: '10 mins ago', content: 'Welcome to Talkative! Register with Name, DOB, Address & Password (no NID/Passport), or use the Open Public Collaboration Hub.', mediaUrl: '', mediaType: '', mediaName: '', mediaSize: '', link: '', doc: '', location: 'Global Hub', poll: null, likes: 24, liked: false }
        ];
        let chats = [
            { id: 1, name: 'Maya Chen', handle: '+880 1712-000001', avatar: 'https://placehold.co/100x100/10b981/ffffff?text=MC', status: 'Online • Audio & Video Ready', unread: 1, lastTime: '10:42 AM', messages: [{ sender: 'them', text: 'Hey! Try the audio/video call buttons above or send raw media.', time: '10:42 AM' }] },
            { id: 2, name: 'Liam Patel', handle: 'liam@example.com', avatar: 'https://placehold.co/100x100/4f46e5/ffffff?text=LP', status: 'Online', unread: 1, lastTime: '09:15 AM', messages: [{ sender: 'them', text: 'Quick Pay works right inside this chat.', time: '09:15 AM' }] }
        ];
        let transactions = [];

        // ==================== HELPERS ====================
        const fmtUSD = n => '$' + n.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
        const fmtBDT = n => '৳ ' + Math.round(n * USD_TO_BDT).toLocaleString('en-IN') + '.00';
        const fmtBytes = b => b < 1024 ? b + ' B' : b < 1048576 ? (b / 1024).toFixed(1) + ' KB' : (b / 1048576).toFixed(2) + ' MB';

        function updateBalanceUI() {
            const p = showBDT ? fmtBDT(balanceUSD) : fmtUSD(balanceUSD);
            const s = showBDT ? '≈ ' + fmtUSD(balanceUSD) + ' USD' : '≈ ' + fmtBDT(balanceUSD) + ' BDT';
            document.getElementById('sidebar-balance').textContent = p;
            document.getElementById('header-balance').textContent = p;
            document.getElementById('wallet-main-balance').textContent = p;
            document.getElementById('wallet-alt-balance').textContent = s;
        }
        function toggleDisplayCurrency() { showBDT = !showBDT; updateBalanceUI(); renderTransactions(); }
        function toggleDarkMode() { document.documentElement.classList.toggle('dark'); }
        let toastTimer;
        function showToast(msg) {
            const t = document.getElementById('toast'); document.getElementById('toast-text').textContent = msg;
            t.classList.remove('hidden'); clearTimeout(toastTimer); toastTimer = setTimeout(() => t.classList.add('hidden'), 2800);
        }

        function switchTab(tab) {
            const tabs = ['feed', 'reels', 'live', 'chats', 'wallet', 'converter', 'profile'];
            const titles = { feed: 'Social Feed', reels: 'Stories & Reels', live: 'Live & Video Vault', chats: 'Messenger', wallet: '7-Gateway Wallet', converter: 'Currency FX', profile: 'Profile' };
            document.getElementById('desktop-header-title').textContent = titles[tab];
            tabs.forEach(t => {
                document.getElementById(`tab-${t}`).classList.toggle('hidden', t !== tab);
                const s = document.getElementById(`side-tab-${t}`);
                if (s) s.className = t === tab ? 'w-full flex items-center justify-between px-4 py-3 rounded-xl text-left font-medium bg-navy-700 text-white shadow-md' : 'w-full flex items-center justify-between px-4 py-3 rounded-xl text-left font-medium text-slate-300 hover:bg-navy-800 hover:text-white';
                const m = document.getElementById(`mob-tab-${t}`);
                if (m) { m.classList.toggle('nav-mob-active', t === tab); m.classList.toggle('text-slate-500', t !== tab); }
            });
        }

        // ==================== AUTH & ISOLATED LOCALSTORAGE ====================
        function getUsers() { try { const r = JSON.parse(localStorage.getItem('talkative_users') || '[]'); return Array.isArray(r) ? r : []; } catch (e) { return []; } }
        function saveUsers(u) { localStorage.setItem('talkative_users', JSON.stringify(u)); }
        function nextUserId(users) {
            const max = users.reduce((m, u) => { const n = parseInt((u.userId || '').replace('TLK-', ''), 10); return !isNaN(n) && n > m ? n : m; }, 10000);
            return 'TLK-' + (max + 1);
        }
        function switchAuthMode(mode) {
            authMode = mode; const isSignup = mode === 'signup';
            document.getElementById('auth-signup-fields').classList.toggle('hidden', !isSignup);
            document.getElementById('auth-confirm-wrap').classList.toggle('hidden', !isSignup);
            document.getElementById('auth-pw-wrap').className = isSignup ? '' : 'sm:col-span-2';
            document.getElementById('auth-submit-btn').textContent = isSignup ? 'Register' : 'Login';
            document.getElementById('auth-tab-login').className = !isSignup ? 'py-2.5 rounded-lg bg-white dark:bg-navy-700 text-navy-900 dark:text-white shadow-sm' : 'py-2.5 rounded-lg text-slate-500';
            document.getElementById('auth-tab-signup').className = isSignup ? 'py-2.5 rounded-lg bg-white dark:bg-navy-700 text-navy-900 dark:text-white shadow-sm' : 'py-2.5 rounded-lg text-slate-500';
            document.getElementById('auth-error').classList.add('hidden');
        }
        function handlePersonalAuth() {
            const id = document.getElementById('auth-identifier').value.trim();
            const pw = document.getElementById('auth-password').value;
            const err = document.getElementById('auth-error'); err.classList.add('hidden');
            const users = getUsers();
            if (authMode === 'signup') {
                const name = document.getElementById('auth-name').value.trim();
                const dob = document.getElementById('auth-dob').value.trim();
                const address = document.getElementById('auth-address').value.trim();
                const confirmPw = document.getElementById('auth-confirm-password').value;
                if (!name || !dob || !address || !id || !pw || !confirmPw) { err.textContent = 'Fill all registration fields.'; return err.classList.remove('hidden'); }
                if (pw !== confirmPw) { err.textContent = 'Passwords do not match.'; return err.classList.remove('hidden'); }
                if (users.some(u => u.identifier.toLowerCase() === id.toLowerCase())) { err.textContent = 'Account already exists.'; return err.classList.remove('hidden'); }
                const u = { userId: nextUserId(users), name, dob, address, identifier: id, password: pw, status: 'Active', balanceUSD: 1000.00 };
                users.push(u); saveUsers(users); launchUser(u, 'Personal Space');
            } else {
                const f = users.find(u => u.identifier.toLowerCase() === id.toLowerCase());
                if (!f || f.password !== pw) { err.textContent = 'Invalid credentials.'; return err.classList.remove('hidden'); }
                if (f.status === 'Suspended') { err.textContent = 'Account suspended.'; return err.classList.remove('hidden'); }
                launchUser(f, 'Personal Space');
            }
        }
        function enterOpenCollaborationHub() { launchUser({ userId: 'TLK-GUEST', name: 'Open Guest', identifier: 'Open Public Collaboration Hub', dob: '—', address: 'Global Hub' }, 'Open Collaboration Hub'); }
        function loadUserState(userId) {
            if (userId === 'TLK-GUEST') { balanceUSD = 2480.00; transactions = []; savedVideos = []; return; }
            const u = getUsers().find(x => x.userId === userId);
            balanceUSD = u && typeof u.balanceUSD === 'number' ? u.balanceUSD : 1000.00;
            try { transactions = JSON.parse(localStorage.getItem(`talkative_tx_${userId}`) || '[]'); } catch (e) { transactions = []; }
            try { savedVideos = JSON.parse(localStorage.getItem(`talkative_videos_${userId}`) || '[]'); } catch (e) { savedVideos = []; }
        }
        function persistUserState() {
            if (!currentUser || currentUser.userId === 'TLK-GUEST') return;
            const users = getUsers(); const i = users.findIndex(x => x.userId === currentUser.userId);
            if (i !== -1) { users[i].balanceUSD = balanceUSD; saveUsers(users); }
            localStorage.setItem(`talkative_tx_${currentUser.userId}`, JSON.stringify(transactions));
            localStorage.setItem(`talkative_videos_${currentUser.userId}`, JSON.stringify(savedVideos));
        }
        function launchUser(user, modeLabel) {
            currentUser = { ...user, modeLabel }; loadUserState(user.userId);
            updateBalanceUI(); renderTransactions(); renderSavedVideos();
            const initials = (user.name || 'TK').split(' ').map(s => s[0]).join('').toUpperCase().slice(0, 2);
            document.getElementById('auth-screen').classList.add('hidden'); document.getElementById('main-app').classList.remove('hidden');
            document.getElementById('workspace-badge').textContent = `${modeLabel} • ${user.userId}`;
            document.getElementById('header-user-id-badge').textContent = user.userId;
            document.getElementById('profile-user-id-badge').textContent = user.userId;
            document.getElementById('profile-name').textContent = user.name;
            document.getElementById('profile-identifier').textContent = user.identifier;
            document.getElementById('profile-dob').textContent = user.dob || '—';
            document.getElementById('profile-address').textContent = user.address || '—';
            ['header-avatar', 'composer-avatar', 'profile-avatar-big'].forEach(id => document.getElementById(id).textContent = initials);
        }
        function logoutUser() {
            endAccountCall(); if (isLiveActive) startOrStopLive();
            if (liveStreamObj) { liveStreamObj.getTracks().forEach(t => t.stop()); liveStreamObj = null; }
            currentUser = null; document.getElementById('main-app').classList.add('hidden'); document.getElementById('auth-screen').classList.remove('hidden');
        }

        // ==================== FORGOT PASSWORD & ID RECOVERY ====================
        function openRecoveryModal() { document.getElementById('rec-msg').classList.add('hidden'); document.getElementById('recovery-modal').classList.remove('hidden'); }
        function closeRecoveryModal() { document.getElementById('recovery-modal').classList.add('hidden'); }
        function submitAccountRecovery() {
            const contact = document.getElementById('rec-contact').value.trim().toLowerCase();
            const dob = document.getElementById('rec-dob').value.trim();
            const pw = document.getElementById('rec-new-pw').value;
            const cpw = document.getElementById('rec-confirm-pw').value;
            const msg = document.getElementById('rec-msg'); msg.classList.remove('hidden');
            if (!contact || !dob || !pw || pw !== cpw) { msg.className = 'text-xs font-semibold px-3 py-2 rounded-lg bg-rose-50 text-rose-600'; msg.textContent = 'Check fields and matching passwords.'; return; }
            const users = getUsers(); const i = users.findIndex(u => u.identifier.toLowerCase() === contact && u.dob === dob);
            if (i === -1) { msg.className = 'text-xs font-semibold px-3 py-2 rounded-lg bg-rose-50 text-rose-600'; msg.textContent = 'No account matched contact + DOB.'; return; }
            users[i].password = pw; saveUsers(users);
            msg.className = 'text-xs font-semibold px-3 py-2 rounded-lg bg-emerald-50 text-emerald-700';
            msg.textContent = `Recovered ID: ${users[i].userId}. Password updated!`;
        }

        // ==================== ADMIN PORTAL ====================
        function openAdminModal() { document.getElementById('admin-login-modal').classList.remove('hidden'); }
        function closeAdminModal() { document.getElementById('admin-login-modal').classList.add('hidden'); }
        function loginAdmin() {
            const id = document.getElementById('admin-id-input').value.trim(), pw = document.getElementById('admin-pw-input').value;
            if ((id === 'admin@example.com' || id === '+000-000-0000') && pw === 'AdminDemo2026!') {
                closeAdminModal(); document.getElementById('auth-screen').classList.add('hidden'); document.getElementById('admin-dashboard').classList.remove('hidden'); renderAdmin();
            } else { const e = document.getElementById('admin-error'); e.textContent = 'Invalid demo credentials.'; e.classList.remove('hidden'); }
        }
        function exitAdminDashboard() { document.getElementById('admin-dashboard').classList.add('hidden'); document.getElementById('auth-screen').classList.remove('hidden'); }
        function renderAdmin() {
            const users = getUsers();
            document.getElementById('admin-total-users-kpi').textContent = users.length;
            document.getElementById('admin-active-gw-count').textContent = `${gateways.filter(g => g.enabled).length} / ${gateways.length}`;
            document.getElementById('admin-gateway-toggles').innerHTML = gateways.map((g, i) => `<div class="flex items-center justify-between p-3 bg-slate-50 dark:bg-navy-800 rounded-2xl"><span class="text-sm font-bold">${g.label}</span><button onclick="gateways[${i}].enabled=!gateways[${i}].enabled;renderAdmin();renderGatewayGrids();" class="px-3 py-1 rounded-full text-xs font-bold ${g.enabled ? 'bg-emerald-500 text-navy-950' : 'bg-slate-300 text-slate-700'}">${g.enabled ? 'ON' : 'OFF'}</button></div>`).join('');
            document.getElementById('admin-user-directory-body').innerHTML = users.length ? users.map((u, i) => `<tr><td class="py-2.5 px-3 font-mono font-bold text-blue-600">${u.userId}</td><td class="py-2.5 px-3 font-semibold">${u.name}</td><td class="py-2.5 px-3">${u.identifier}</td><td class="py-2.5 px-3">${u.dob} • ${u.address}</td><td class="py-2.5 px-3 font-bold text-emerald-600">${fmtUSD(u.balanceUSD || 0)}</td><td class="py-2.5 px-3">${u.status}</td><td class="py-2.5 px-3 text-right"><button onclick="const u=getUsers();u[${i}].status=u[${i}].status==='Active'?'Suspended':'Active';saveUsers(u);renderAdmin();" class="px-2.5 py-1 rounded-lg bg-slate-100 dark:bg-navy-800 text-[10px] font-bold">Toggle</button></td></tr>`).join('') : `<tr><td colspan="7" class="py-6 text-center text-slate-400">No users registered yet.</td></tr>`;
        }

        // ==================== WEBRTC AUDIO & VIDEO CALLS ====================
        async function startAccountCall(type) {
            const c = chats.find(x => x.id === activeChatId); if (!c) return;
            activeCallType = type; callMuted = false; callCamOff = (type === 'audio'); callSpeakerOn = true; callSharing = false; callSeconds = 0;
            document.getElementById('call-peer-name').textContent = c.name;
            document.getElementById('call-peer-avatar').src = c.avatar;
            document.getElementById('call-mode-label').textContent = type === 'video' ? 'Account Video Call' : 'Account Audio Call';
            document.getElementById('call-type-icon').innerHTML = type === 'video' ? '<i class="fa-solid fa-video"></i>' : '<i class="fa-solid fa-phone"></i>';
            document.getElementById('call-status-text').textContent = 'Ringing account...';
            document.getElementById('call-timer').textContent = '00:00';
            document.getElementById('call-modal').classList.remove('hidden');

            const remoteVid = document.getElementById('call-remote-video');
            const localPip = document.getElementById('call-local-pip');
            const stage = document.getElementById('call-avatar-stage');
            remoteVid.classList.add('hidden'); localPip.classList.add('hidden'); stage.classList.remove('hidden');

            try {
                callStream = await navigator.mediaDevices.getUserMedia({ audio: true, video: type === 'video' });
                if (type === 'video') { localPip.srcObject = callStream; localPip.classList.remove('hidden'); }
            } catch (e) { callStream = null; }

            setTimeout(() => {
                if (document.getElementById('call-modal').classList.contains('hidden')) return;
                document.getElementById('call-status-text').textContent = 'Connected (HQ)';
                if (type === 'video' && callStream) { remoteVid.srcObject = callStream; remoteVid.classList.remove('hidden'); stage.classList.add('hidden'); }
                callTimerInterval = setInterval(() => {
                    callSeconds++;
                    const m = String(Math.floor(callSeconds / 60)).padStart(2, '0');
                    const s = String(callSeconds % 60).padStart(2, '0');
                    document.getElementById('call-timer').textContent = `${m}:${s}`;
                }, 1000);
            }, 1200);
        }
        function toggleCallMute() {
            callMuted = !callMuted;
            if (callStream) callStream.getAudioTracks().forEach(t => t.enabled = !callMuted);
            document.getElementById('btn-call-mute').classList.toggle('bg-rose-600', callMuted);
            showToast(callMuted ? 'Microphone muted' : 'Microphone unmuted');
        }
        function toggleCallCamera() {
            callCamOff = !callCamOff;
            if (callStream) callStream.getVideoTracks().forEach(t => t.enabled = !callCamOff);
            document.getElementById('call-local-pip').classList.toggle('hidden', callCamOff);
            document.getElementById('btn-call-cam').classList.toggle('bg-rose-600', callCamOff);
            showToast(callCamOff ? 'Camera off' : 'Camera on');
        }
        function toggleCallSpeaker() {
            callSpeakerOn = !callSpeakerOn;
            document.getElementById('btn-call-spk').classList.toggle('bg-blue-600', !callSpeakerOn);
            showToast(callSpeakerOn ? 'Speaker output active' : 'Earpiece mode');
        }
        function toggleScreenShareSim() {
            callSharing = !callSharing;
            document.getElementById('btn-call-share').classList.toggle('bg-emerald-500', callSharing);
            showToast(callSharing ? 'Screen share simulation active' : 'Screen share stopped');
        }
        function endAccountCall() {
            clearInterval(callTimerInterval); callTimerInterval = null;
            if (callStream) { callStream.getTracks().forEach(t => t.stop()); callStream = null; }
            document.getElementById('call-modal').classList.add('hidden');
        }

        // ==================== FEED, STORIES, REELS & CHATS ====================
        function renderStories() {
            document.getElementById('stories-bar').innerHTML = `<div onclick="document.getElementById('create-story-modal').classList.remove('hidden')" class="flex-shrink-0 w-16 text-center cursor-pointer"><div class="w-14 h-14 mx-auto rounded-2xl border-2 border-dashed border-blue-500 flex items-center justify-center"><i class="fa-solid fa-plus text-blue-600"></i></div><p class="text-[11px] font-medium mt-1">Create</p></div>` + stories.map(s => `<div onclick="showToast('${s.author}: ${s.text}')" class="flex-shrink-0 w-16 text-center cursor-pointer"><div class="w-14 h-14 mx-auto rounded-2xl p-0.5 bg-gradient-to-tr ${s.bg}"><img src="${s.avatar}" class="w-full h-full object-cover rounded-[14px] border-2 border-white"></div><p class="text-[11px] font-medium mt-1 truncate">${s.author}</p></div>`).join('');
        }
        function publishStory() { const t = document.getElementById('story-caption-input').value.trim(); if (!t) return; stories.unshift({ id: Date.now(), author: currentUser?.name || 'You', avatar: 'https://placehold.co/100x100/0b162c/ffffff?text=U', bg: 'from-blue-600 to-emerald-500', text: t }); document.getElementById('story-caption-input').value = ''; document.getElementById('create-story-modal').classList.add('hidden'); renderStories(); }
        function renderReels() {
            document.getElementById('reels-grid').innerHTML = reels.map(r => `<div class="h-72 rounded-3xl p-5 bg-gradient-to-br ${r.bg} text-white flex flex-col justify-between shadow-lg"><div class="flex justify-between text-xs"><span class="bg-black/30 px-2.5 py-1 rounded-full">${r.views} views</span><span class="bg-emerald-500 text-navy-950 px-2 py-0.5 rounded-full text-[10px] font-extrabold">FREE • $0.00</span></div><div class="text-center"><button onclick="showToast('Playing Reel HQ')" class="w-12 h-12 rounded-full bg-white/25 text-xl"><i class="fa-solid fa-play ml-0.5"></i></button></div><div class="flex items-end justify-between"><div><p class="font-bold text-sm">${r.author}</p><p class="text-xs text-white/90">${r.caption}</p><button onclick="r=reels.find(x=>x.id===${r.id});r.liked=!r.liked;r.likes+=r.liked?1:-1;renderReels();" class="mt-2 text-xs font-bold ${r.liked ? 'text-rose-400' : ''}"><i class="fa-solid fa-heart mr-1"></i>${r.likes}</button></div><button onclick="downloadReel(${r.id})" class="px-2.5 py-1.5 rounded-xl bg-white/15 text-[11px] font-bold"><i class="fa-solid fa-download mr-1"></i>Save</button></div></div>`).join('');
        }
        function downloadReel(id) { const r = reels.find(x => x.id === id); if (!r) return; const a = document.createElement('a'); a.href = URL.createObjectURL(new Blob([`Talkative Reel (FREE - $0.00)\n${r.author}: ${r.caption}`], { type: 'text/plain' })); a.download = `reel_${id}.txt`; a.click(); }
        function publishReel() { const c = document.getElementById('reel-caption-input').value.trim(); if (!c) return; reels.unshift({ id: Date.now(), author: currentUser?.name || 'You', caption: c, bg: 'from-blue-700 to-emerald-600', likes: 0, liked: false, views: '1' }); document.getElementById('reel-caption-input').value = ''; document.getElementById('create-reel-modal').classList.add('hidden'); renderReels(); }

        function toggleComposerAttachment(type) {
            const p = document.getElementById('composer-attachment-panel');
            if (activeComposerType === type) { activeComposerType = null; rawComposerFile = null; p.classList.add('hidden'); return; }
            activeComposerType = type; p.classList.remove('hidden');
            const map = {
                media: `<label class="inline-flex items-center space-x-2 cursor-pointer font-semibold text-blue-600"><i class="fa-solid fa-upload"></i><span>Select Raw Photo / Video / Audio</span><input type="file" accept="image/*,video/*,audio/*" class="hidden" onchange="onRawComposerFile(event)"></label><div id="raw-comp-meta" class="text-slate-500"></div>`,
                link: `<input id="comp-link" type="text" placeholder="https://..." class="w-full p-2 rounded-lg border dark:bg-navy-900">`,
                doc: `<input id="comp-doc" type="text" placeholder="Document name..." class="w-full p-2 rounded-lg border dark:bg-navy-900">`,
                location: `<input id="comp-loc" type="text" placeholder="Location..." class="w-full p-2 rounded-lg border dark:bg-navy-900">`,
                poll: `<div class="space-y-1.5"><input id="comp-p1" type="text" placeholder="Option 1" class="w-full p-1.5 rounded-lg border dark:bg-navy-900"><input id="comp-p2" type="text" placeholder="Option 2" class="w-full p-1.5 rounded-lg border dark:bg-navy-900"></div>`
            };
            p.innerHTML = map[type];
        }
        function onRawComposerFile(e) { const f = e.target.files[0]; if (!f) return; rawComposerFile = f; document.getElementById('raw-comp-meta').textContent = `${f.name} • ${fmtBytes(f.size)} (Original HQ)`; }
        function publishPost() {
            const txt = document.getElementById('post-text-input').value.trim(); if (!txt && !activeComposerType) return;
            const post = { id: Date.now(), author: currentUser?.name || 'Guest', avatar: 'https://placehold.co/100x100/0b162c/ffffff?text=U', time: 'Just now', content: txt, mediaUrl: '', mediaType: '', mediaName: '', mediaSize: '', link: '', doc: '', location: '', poll: null, likes: 0, liked: false };
            if (activeComposerType === 'media' && rawComposerFile) { post.mediaUrl = URL.createObjectURL(rawComposerFile); post.mediaType = rawComposerFile.type.startsWith('video/') ? 'video' : rawComposerFile.type.startsWith('audio/') ? 'audio' : 'image'; post.mediaName = rawComposerFile.name; post.mediaSize = fmtBytes(rawComposerFile.size); }
            if (activeComposerType === 'link') post.link = document.getElementById('comp-link')?.value || '';
            if (activeComposerType === 'doc') post.doc = document.getElementById('comp-doc')?.value || '';
            if (activeComposerType === 'location') post.location = document.getElementById('comp-loc')?.value || '';
            if (activeComposerType === 'poll') post.poll = { options: [{ text: document.getElementById('comp-p1')?.value || 'Yes', votes: 0 }, { text: document.getElementById('comp-p2')?.value || 'No', votes: 0 }] };
            posts.unshift(post); document.getElementById('post-text-input').value = ''; document.getElementById('composer-attachment-panel').classList.add('hidden'); activeComposerType = null; rawComposerFile = null; renderFeed();
        }
        function renderFeed(q = '') {
            const list = q ? posts.filter(p => (p.content || '').toLowerCase().includes(q) || p.author.toLowerCase().includes(q)) : posts;
            document.getElementById('feed-container').innerHTML = list.map(p => `<article class="bg-white dark:bg-navy-900 rounded-2xl shadow-sm border border-slate-200 dark:border-navy-800 overflow-hidden animate-fade-in-up"><div class="p-4 flex justify-between items-center"><div class="flex items-center space-x-3"><img src="${p.avatar}" class="w-10 h-10 rounded-full"><div><h4 class="font-bold text-sm">${p.author}</h4><p class="text-[11px] text-slate-500">${p.time} ${p.location ? `• ${p.location}` : ''}</p></div></div><span class="px-2 py-0.5 rounded-full bg-emerald-50 dark:bg-emerald-950/40 text-emerald-700 dark:text-emerald-300 text-[10px] font-bold">FREE • $0.00</span></div>${p.content ? `<p class="px-4 pb-3 text-sm">${p.content}</p>` : ''}${p.mediaUrl && p.mediaType === 'image' ? `<img src="${p.mediaUrl}" class="w-full max-h-[420px] object-contain bg-slate-950">` : ''}${p.mediaUrl && p.mediaType === 'video' ? `<video src="${p.mediaUrl}" controls class="w-full max-h-[420px] bg-black"></video>` : ''}${p.mediaUrl && p.mediaType === 'audio' ? `<div class="mx-4 mb-3"><audio src="${p.mediaUrl}" controls class="w-full"></audio></div>` : ''}${p.mediaUrl ? `<div class="px-4 py-2 bg-slate-50 dark:bg-navy-800/70 flex justify-between text-[11px]"><span>${p.mediaName} (${p.mediaSize})</span><a href="${p.mediaUrl}" download="${p.mediaName}" class="text-blue-600 font-bold">Download Original</a></div>` : ''}${p.link ? `<div class="mx-4 mb-3 p-2.5 bg-blue-50 dark:bg-navy-800 rounded-xl text-xs font-semibold text-blue-600">${p.link}</div>` : ''}${p.doc ? `<div class="mx-4 mb-3 p-2.5 bg-amber-50 dark:bg-navy-800 rounded-xl text-xs font-semibold text-amber-700">${p.doc}</div>` : ''}${p.poll ? `<div class="mx-4 mb-3 space-y-1.5">${p.poll.options.map((o, i) => `<button onclick="posts.find(x=>x.id===${p.id}).poll.options[${i}].votes++;renderFeed();" class="w-full flex justify-between px-3 py-2 bg-slate-50 dark:bg-navy-800 rounded-xl border text-xs font-semibold"><span>${o.text}</span><span class="text-blue-600">${o.votes}</span></button>`).join('')}</div>` : ''}<div class="grid grid-cols-3 border-t border-slate-100 dark:border-navy-800 text-xs font-semibold"><button onclick="p=posts.find(x=>x.id===${p.id});p.liked=!p.liked;p.likes+=p.liked?1:-1;renderFeed();" class="py-2.5 ${p.liked ? 'text-blue-600' : 'text-slate-500'}"><i class="fa-solid fa-thumbs-up mr-1"></i>${p.likes}</button><button onclick="showToast('Comment saved')" class="py-2.5 text-slate-500"><i class="fa-regular fa-comment mr-1"></i>Comment</button><button onclick="showToast('Shared')" class="py-2.5 text-slate-500"><i class="fa-solid fa-share mr-1"></i>Share</button></div></article>`).join('');
        }

        function renderContacts() {
            const q = (document.getElementById('chat-search-input')?.value || '').toLowerCase();
            document.getElementById('contacts-list').innerHTML = chats.filter(c => c.name.toLowerCase().includes(q)).map(c => `<div onclick="openChat(${c.id})" class="p-3.5 flex items-center space-x-3 cursor-pointer hover:bg-slate-50 dark:hover:bg-navy-800 ${c.id === activeChatId ? 'bg-blue-50/70 dark:bg-navy-800 border-l-4 border-blue-600' : ''}"><img src="${c.avatar}" class="w-11 h-11 rounded-full"><div class="flex-1 min-w-0"><div class="flex justify-between"><h4 class="font-bold text-sm truncate">${c.name}</h4><span class="text-[10px] text-slate-400">${c.lastTime}</span></div><p class="text-xs text-slate-500 truncate">${c.messages[c.messages.length - 1].text}</p></div></div>`).join('');
            const total = chats.reduce((s, c) => s + c.unread, 0);
            ['sidebar-unread-badge', 'mob-unread-badge'].forEach(id => { const el = document.getElementById(id); el.textContent = total; el.classList.toggle('hidden', total === 0); });
        }
        function openChat(id) {
            activeChatId = id; const c = chats.find(x => x.id === id); c.unread = 0;
            document.getElementById('active-chat-name').textContent = c.name; document.getElementById('active-chat-avatar').src = c.avatar;
            renderContacts(); renderMessages();
            if (window.innerWidth < 768) { document.getElementById('chat-contacts-panel').classList.add('hidden'); document.getElementById('chat-window-panel').classList.remove('hidden'); document.getElementById('chat-window-panel').classList.add('flex'); }
        }
        function closeMobileChat() { document.getElementById('chat-window-panel').classList.add('hidden'); document.getElementById('chat-contacts-panel').classList.remove('hidden'); }
        function renderMessages() {
            const c = chats.find(x => x.id === activeChatId); const a = document.getElementById('chat-messages-container');
            a.innerHTML = c.messages.map(m => `<div class="flex ${m.sender === 'me' ? 'justify-end' : 'justify-start'}"><div class="max-w-[80%] rounded-2xl px-4 py-2.5 text-sm shadow-sm ${m.sender === 'me' ? 'bg-navy-900 dark:bg-blue-600 text-white' : 'bg-white dark:bg-navy-800'}"><p>${m.text}</p>${m.fileUrl && m.fileKind === 'image' ? `<img src="${m.fileUrl}" class="mt-2 max-h-48 rounded-xl object-contain bg-black">` : ''}${m.fileUrl && m.fileKind === 'video' ? `<video src="${m.fileUrl}" controls class="mt-2 max-h-48 rounded-xl bg-black"></video>` : ''}${m.fileUrl && m.fileKind === 'audio' ? `<audio src="${m.fileUrl}" controls class="mt-2 w-full"></audio>` : ''}${m.fileUrl ? `<a href="${m.fileUrl}" download="${m.fileName}" class="mt-1.5 inline-block text-[11px] underline font-semibold">Download Original (${m.fileSize}) • $0.00</a>` : ''}<p class="text-[10px] opacity-70 text-right mt-1">${m.time}</p></div></div>`).join('');
            a.scrollTop = a.scrollHeight;
        }
        function sendRawChatFile(e, kind) {
            const f = e.target.files[0]; if (!f) return; document.getElementById('chat-attach-menu').classList.add('hidden');
            const c = chats.find(x => x.id === activeChatId);
            c.messages.push({ sender: 'me', text: `📦 ${f.name}`, fileUrl: URL.createObjectURL(f), fileKind: kind, fileName: f.name, fileSize: fmtBytes(f.size), time: 'Just now' });
            renderMessages(); renderContacts();
        }
        function sendMessage() {
            const inp = document.getElementById('chat-message-input'); if (!inp.value.trim()) return;
            const c = chats.find(x => x.id === activeChatId); c.messages.push({ sender: 'me', text: inp.value.trim(), time: 'Just now' }); inp.value = '';
            renderMessages(); renderContacts();
            setTimeout(() => { c.messages.push({ sender: 'them', text: 'Got it 👍', time: 'Just now' }); renderMessages(); renderContacts(); }, 800);
        }
        function quickPayFromChat() { const c = chats.find(x => x.id === activeChatId); openTxModal('Send Money', 'bKash', `${c.name} (${c.handle})`); }

        // ==================== LIVE STUDIO & VIDEO VAULT ====================
        const fmtHMS = sec => `${String(Math.floor(sec/3600)).padStart(2,'0')}:${String(Math.floor((sec%3600)/60)).padStart(2,'0')}:${String(sec%60).padStart(2,'0')}`;
        async function toggleCameraPreview() {
            const v = document.getElementById('live-camera-video'), f = document.getElementById('live-fallback-ui');
            if (liveStreamObj) { liveStreamObj.getTracks().forEach(t => t.stop()); liveStreamObj = null; v.classList.add('hidden'); f.classList.remove('hidden'); return; }
            try { liveStreamObj = await navigator.mediaDevices.getUserMedia({ video: true, audio: false }); v.srcObject = liveStreamObj; v.classList.remove('hidden'); f.classList.add('hidden'); } catch (e) { showToast('Camera unavailable — fallback active.'); }
        }
        function startOrStopLive() {
            const badge = document.getElementById('live-status-badge'), btn = document.getElementById('btn-live-action'), ov = document.getElementById('live-overlay-tag'), dot = document.getElementById('sidebar-live-dot');
            if (!isLiveActive) {
                isLiveActive = true; liveSeconds = 0;
                badge.className = 'inline-flex items-center space-x-1.5 px-3 py-1 rounded-full bg-rose-100 text-rose-700 text-xs font-extrabold';
                badge.innerHTML = '<span class="w-2 h-2 rounded-full bg-rose-600 animate-live-pulse"></span><span>LIVE</span>';
                btn.innerHTML = '<i class="fa-solid fa-stop mr-1.5"></i>End & Save'; ov.classList.remove('hidden'); dot.classList.remove('hidden');
                liveInterval = setInterval(() => { liveSeconds++; document.getElementById('live-timer-display').textContent = `${fmtHMS(liveSeconds)} / 05:00:00`; if (liveSeconds >= MAX_LIVE_SECONDS) startOrStopLive(); }, 1000);
            } else {
                isLiveActive = false; clearInterval(liveInterval);
                badge.className = 'inline-flex items-center space-x-1.5 px-3 py-1 rounded-full bg-slate-100 dark:bg-navy-800 text-xs font-bold';
                badge.innerHTML = '<span class="w-2 h-2 rounded-full bg-slate-400"></span><span>OFFLINE</span>';
                btn.innerHTML = '<i class="fa-solid fa-circle-dot mr-1.5"></i>Go Live (FREE — $0.00)'; ov.classList.add('hidden'); dot.classList.add('hidden');
                const title = document.getElementById('live-title-input').value.trim() || `Live (${new Date().toLocaleTimeString()})`;
                const vis = document.getElementById('live-initial-vis').value;
                savedVideos.unshift({ id: 'VID-' + Math.floor(10000 + Math.random() * 90000), title, type: 'Live Replay', duration: fmtHMS(liveSeconds), isLongForm: liveSeconds >= 7200, visibility: vis, price: 5, date: new Date().toLocaleString() });
                persistUserState(); renderSavedVideos(); document.getElementById('live-timer-display').textContent = '00:00:00 / 05:00:00';
            }
        }
        function sendLiveChat() { const inp = document.getElementById('live-chat-input'); if (!inp.value.trim()) return; const box = document.getElementById('live-chat-messages'); box.innerHTML += `<div class="bg-blue-50 dark:bg-navy-800 p-2.5 rounded-xl"><span class="font-bold text-blue-600">${currentUser?.name || 'You'}:</span> ${inp.value.trim()}</div>`; inp.value = ''; box.scrollTop = box.scrollHeight; }
        function onVideoFilePicked(e) { pickedVideoFile = e.target.files[0]; if (pickedVideoFile) document.getElementById('vid-file-label').textContent = `${pickedVideoFile.name} (${fmtBytes(pickedVideoFile.size)})`; }
        function uploadLongFormVideo() {
            const title = document.getElementById('vid-title').value.trim(); if (!title) return;
            const hrs = parseFloat(document.getElementById('vid-duration').value) || 0;
            savedVideos.unshift({ id: 'VID-' + Math.floor(10000 + Math.random() * 90000), title, type: hrs >= 2 ? '2h+ Video' : 'Video', duration: fmtHMS(Math.round(hrs * 3600)), isLongForm: hrs >= 2, visibility: document.getElementById('vid-visibility').value, price: parseFloat(document.getElementById('vid-price').value) || 0, blobUrl: pickedVideoFile ? URL.createObjectURL(pickedVideoFile) : '', fileName: pickedVideoFile?.name || `${title}.mp4`, date: new Date().toLocaleString() });
            persistUserState(); renderSavedVideos(); document.getElementById('vid-title').value = ''; pickedVideoFile = null;
        }
        function renderSavedVideos() {
            const g = document.getElementById('saved-videos-grid');
            if (!savedVideos.length) { g.innerHTML = `<div class="col-span-full text-center py-6 text-xs text-slate-400 border border-dashed rounded-2xl">No saved videos yet.</div>`; return; }
            g.innerHTML = savedVideos.map(v => `<div class="rounded-2xl border border-slate-200 dark:border-navy-700 bg-slate-50 dark:bg-navy-800 overflow-hidden"><div class="h-24 bg-gradient-to-br from-navy-900 to-blue-800 p-3 flex flex-col justify-between text-white"><div class="flex justify-between"><span class="px-2 py-0.5 rounded-full text-[10px] font-bold ${v.visibility === 'Public' ? 'bg-emerald-500 text-navy-950' : 'bg-slate-700'}">${v.visibility}</span><span class="font-mono text-xs font-bold">${v.duration}</span></div><span class="text-[10px] text-blue-200">${v.type}</span></div><div class="p-3 space-y-2"><h4 class="text-sm font-bold truncate">${v.title}</h4><div class="grid grid-cols-2 gap-1.5 text-[11px] font-bold"><button onclick="v=savedVideos.find(x=>x.id==='${v.id}');v.visibility=v.visibility==='Public'?'Hidden':'Public';persistUserState();renderSavedVideos();" class="py-1.5 rounded-lg bg-white dark:bg-navy-900 border">${v.visibility === 'Public' ? 'Hide' : 'Publish'}</button><button onclick="v=savedVideos.find(x=>x.id==='${v.id}');const a=document.createElement('a');a.href=v.blobUrl||URL.createObjectURL(new Blob([v.title]));a.download=v.fileName||'video.txt';a.click();" class="py-1.5 rounded-lg bg-white dark:bg-navy-900 border">Download</button></div></div></div>`).join('');
        }

        // ==================== WALLET, RECEIPTS & FX ====================
        function renderGatewayGrids() {
            const active = gateways.filter(g => g.enabled);
            document.getElementById('wallet-gateways-grid').innerHTML = active.map(g => `<button onclick="openTxModal('Send Money','${g.id}')" class="p-3 rounded-2xl border-2 border-slate-100 dark:border-navy-800 hover:border-blue-500 bg-slate-50 dark:bg-navy-800 text-center"><div class="w-9 h-9 mx-auto rounded-xl ${g.bg} text-white flex items-center justify-center text-xs font-extrabold mb-1.5">${g.isText ? g.icon : `<i class="${g.icon}"></i>`}</div><p class="text-xs font-bold truncate">${g.label}</p><p class="text-[10px] text-emerald-600 font-semibold">${g.feeLabel}</p></button>`).join('');
            document.getElementById('modal-gateway-grid').innerHTML = active.map(g => `<button onclick="selectGateway('${g.id}')" id="mgw-${g.id.replace(/\s+/g,'')}" class="mgw-btn border-2 border-slate-200 dark:border-navy-700 rounded-xl p-2 flex items-center space-x-1.5 ${g.id === currentGateway ? 'gw-active' : ''}"><span class="w-5 h-5 rounded ${g.bg} text-white text-[9px] font-bold flex items-center justify-center">${g.isText ? g.icon : `<i class="${g.icon}"></i>`}</span><span class="text-[11px] font-bold truncate">${g.label}</span></button>`).join('');
        }
        function openTxModal(action = 'Send Money', gw = null, rec = '') { document.getElementById('transaction-modal').classList.remove('hidden'); setTxAction(action); if (gw) selectGateway(gw); document.getElementById('tx-recipient-input').value = rec; updateFeePreview(); }
        function closeTxModal() { document.getElementById('transaction-modal').classList.add('hidden'); }
        function setTxAction(action) { currentTxAction = action; document.getElementById('tx-modal-title').textContent = action; const m = { 'Send Money': 'tx-act-send', 'Add Money': 'tx-act-add', 'Cash Out': 'tx-act-out', 'Pay Bill': 'tx-act-bill' }; Object.values(m).forEach(id => document.getElementById(id).className = 'py-1.5 rounded-lg text-slate-500'); document.getElementById(m[action]).className = 'py-1.5 rounded-lg bg-white dark:bg-navy-700 shadow-sm'; }
        function selectGateway(id) { currentGateway = id; document.querySelectorAll('.mgw-btn').forEach(b => b.classList.remove('gw-active')); const el = document.getElementById('mgw-' + id.replace(/\s+/g, '')); if (el) el.classList.add('gw-active'); updateFeePreview(); }
        function updateFeePreview() { const amt = parseFloat(document.getElementById('tx-amount-input').value) || 0; const g = gateways.find(x => x.id === currentGateway) || gateways[0]; const fee = amt > 0 ? (amt * g.pct + g.fixed) : 0; document.getElementById('tx-fee-preview').textContent = `${fmtUSD(fee)} (${g.feeLabel})`; document.getElementById('tx-total-preview').textContent = fmtUSD(amt + fee); }
        function confirmTransaction() {
            const rec = document.getElementById('tx-recipient-input').value.trim(), amt = parseFloat(document.getElementById('tx-amount-input').value);
            if (!rec || !amt || amt <= 0) return showToast('Enter recipient and amount.');
            const g = gateways.find(x => x.id === currentGateway) || gateways[0]; const fee = amt * g.pct + g.fixed, total = amt + fee, isCredit = currentTxAction === 'Add Money';
            if (!isCredit && total > balanceUSD) return showToast('Insufficient balance.');
            balanceUSD = isCredit ? balanceUSD + amt : balanceUSD - total;
            const id = 'TK-' + Math.floor(100000 + Math.random() * 900000);
            transactions.unshift({ id, type: currentTxAction, gateway: currentGateway, recipient: rec, amount: amt, fee, isCredit, date: new Date().toLocaleString() });
            persistUserState(); updateBalanceUI(); renderTransactions(); closeTxModal(); openReceipt(id); document.getElementById('tx-amount-input').value = '';
        }
        function openReceipt(id) {
            const t = transactions.find(x => x.id === id); if (!t) return;
            document.getElementById('rec-action').textContent = t.type; document.getElementById('rec-gateway').textContent = t.gateway; document.getElementById('rec-recipient').textContent = t.recipient;
            document.getElementById('rec-amount').textContent = fmtUSD(t.amount); document.getElementById('rec-fee').textContent = fmtUSD(t.fee || 0);
            document.getElementById('rec-total').textContent = fmtUSD(t.isCredit ? t.amount : t.amount + (t.fee || 0)); document.getElementById('rec-id').textContent = t.id; document.getElementById('rec-date').textContent = t.date;
            document.getElementById('receipt-modal').classList.remove('hidden');
        }
        function printReceipt() { const m = document.getElementById('receipt-modal'); m.classList.add('print-target'); window.print(); m.classList.remove('print-target'); }
        function renderTransactions() {
            const q = (document.getElementById('tx-search')?.value || '').toLowerCase();
            const list = transactions.filter(t => !q || t.id.toLowerCase().includes(q) || t.gateway.toLowerCase().includes(q) || t.recipient.toLowerCase().includes(q));
            document.getElementById('transactions-list').innerHTML = list.length ? list.map(t => {
                const g = gateways.find(x => x.id === t.gateway) || gateways[0];
                return `<div onclick="openReceipt('${t.id}')" class="py-3.5 flex items-center justify-between cursor-pointer hover:bg-slate-50 dark:hover:bg-navy-800/60 px-2 rounded-xl"><div class="flex items-center space-x-3 min-w-0"><div class="w-10 h-10 rounded-xl ${g.bg} text-white flex items-center justify-center text-xs font-extrabold">${g.isText ? g.icon : `<i class="${g.icon}"></i>`}</div><div class="min-w-0"><p class="text-sm font-bold truncate">${t.type} • ${t.recipient}</p><p class="text-xs text-slate-500">${t.gateway} • ${t.date}</p></div></div><p class="text-sm font-extrabold ${t.isCredit ? 'text-emerald-600' : ''}">${t.isCredit ? '+' : '-'}${showBDT ? fmtBDT(t.amount) : fmtUSD(t.amount)}</p></div>`;
            }).join('') : `<p class="text-xs text-slate-400 text-center py-6">No transactions yet.</p>`;
        }

        function initConverter() { const opts = Object.entries(currencies).map(([c, info]) => `<option value="${c}">${c} — ${info.name}</option>`).join(''); document.getElementById('conv-from').innerHTML = opts; document.getElementById('conv-to').innerHTML = opts; document.getElementById('conv-from').value = 'USD'; document.getElementById('conv-to').value = 'BDT'; runConversion(); }
        function runConversion() { const amt = parseFloat(document.getElementById('conv-amount').value) || 0, feePct = parseFloat(document.getElementById('conv-fee-pct').value) || 0, from = document.getElementById('conv-from').value, to = document.getElementById('conv-to').value; const rate = (1 / currencies[from].rate) * currencies[to].rate; document.getElementById('conv-result').textContent = `${(amt * rate).toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 })} ${to}`; document.getElementById('conv-rate-info').textContent = `1 ${from} = ${rate.toFixed(4)} ${to}`; document.getElementById('conv-fee-info').textContent = `Est. Fee: ${(amt * feePct / 100).toFixed(2)} ${from}`; }
        function swapCurrencies() { const f = document.getElementById('conv-from'), t = document.getElementById('conv-to'); const tmp = f.value; f.value = t.value; t.value = tmp; runConversion(); }
        function printFxSummary() { const s = document.getElementById('fx-print-sheet'); document.getElementById('fx-print-meta').textContent = `${new Date().toLocaleString()} • ${currentUser?.userId || 'TLK-GUEST'}`; document.getElementById('fx-print-body').innerHTML = `<p><strong>Input:</strong> ${document.getElementById('conv-amount').value} ${document.getElementById('conv-from').value}</p><p><strong>Output:</strong> ${document.getElementById('conv-result').textContent}</p><p><strong>Rate:</strong> ${document.getElementById('conv-rate-info').textContent}</p><p><strong>Fee:</strong> ${document.getElementById('conv-fee-info').textContent}</p>`; s.classList.add('print-target'); window.print(); s.classList.remove('print-target'); }

        window.onload = function() {
            updateBalanceUI(); renderStories(); renderReels(); renderFeed();
            renderContacts(); renderMessages(); renderGatewayGrids(); renderTransactions();
            renderSavedVideos(); initConverter();
        };
    </script>
</body>
</html>
```
