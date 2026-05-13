# dani-glowup.github.io
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Glow-Up Sanctuary ✨</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.5.1/dist/confetti.browser.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/js/all.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Quicksand:wght@300;400;600;700&family=Playfair+Display:italic,wght@700&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --accent: #ff8fab;
            --accent-soft: #ffe5ec;
            --bg-gradient: linear-gradient(135deg, #fff5f7 0%, #f0f4ff 100%);
        }

        body {
            font-family: 'Quicksand', sans-serif;
            background: var(--bg-gradient);
            color: #4a4a4a;
            min-height: 100vh;
            overflow-x: hidden;
        }

        .glass {
            background: rgba(255, 255, 255, 0.6);
            backdrop-filter: blur(15px);
            border: 1px solid rgba(255, 255, 255, 0.4);
            border-radius: 30px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.03);
            position: relative;
        }

        .tab-btn {
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            font-weight: 600;
            font-size: 0.85rem;
            opacity: 0.7;
        }

        .tab-btn.tab-active {
            background: white;
            color: var(--accent);
            opacity: 1;
            box-shadow: 0 8px 20px rgba(255, 143, 171, 0.15);
            transform: scale(1.05);
        }

        .tab-content { display: none; }
        .tab-content.active { display: block; animation: slideUp 0.5s ease-out; }

        @keyframes slideUp {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .friend-card {
            background: white;
            border-radius: 25px;
            overflow: hidden;
            transition: transform 0.3s;
            border: 1px solid #fff1f5;
        }
        .friend-card:hover { transform: translateY(-5px); }

        .sticker {
            position: absolute;
            pointer-events: none;
            z-index: 10;
            filter: drop-shadow(2px 2px 0px rgba(0,0,0,0.05));
        }

        .sun-sticker {
            font-size: 3rem;
            animation: float 4s ease-in-out infinite;
        }

        .cloud-sticker {
            font-size: 2.5rem;
            opacity: 0.8;
            animation: float 6s ease-in-out infinite reverse;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-10px) rotate(5deg); }
        }

        .calendar-grid {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            gap: 5px;
        }

        .calendar-day {
            aspect-ratio: 1;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 12px;
            font-size: 0.75rem;
            font-weight: bold;
        }

        .mood-btn {
            font-size: 1.5rem;
            cursor: pointer;
            transition: transform 0.2s;
            filter: grayscale(1);
        }
        .mood-btn.selected { filter: grayscale(0); transform: scale(1.3); }

        .sidebar-scroll::-webkit-scrollbar { width: 0; }
        
        .memory-snippet {
            background: #fff;
            border: 1px solid #eee;
            padding: 10px;
            transform: rotate(-1deg);
            box-shadow: 2px 2px 10px rgba(0,0,0,0.05);
        }

        .glow-title {
            font-family: 'Dancing Script', cursive;
        }

        input[type="file"]::file-selector-button {
            padding: 0.5rem 1rem;
            border-radius: 1rem;
            border: none;
            background: #ffe5ec;
            color: #ff8fab;
            font-weight: bold;
            cursor: pointer;
        }
    </style>
</head>
<body class="p-3 md:p-10">

    <!-- Floating UI Decorations -->
    <div class="sticker sun-sticker top-5 right-10">😎☀️</div>
    <div class="sticker cloud-sticker top-20 right-40">☁️</div>
    <div class="sticker cloud-sticker top-10 left-20">☁️</div>
    <div class="sticker hidden lg:block" style="bottom: 50px; left: 20px; font-size: 2rem;">✨</div>
    <div class="sticker hidden lg:block" style="top: 200px; left: 50px; font-size: 1.5rem;">🌸</div>
    <div class="sticker" style="bottom: 100px; right: 40px; font-size: 1.5rem;">⭐</div>
    <div class="sticker" style="top: 300px; left: 20px; font-size: 1.2rem;">💖</div>

    <div class="max-w-7xl mx-auto flex flex-col lg:flex-row gap-8 relative z-20">
        
        <!-- SIDEBAR -->
        <aside class="lg:w-72 flex flex-col gap-6">
            <div class="text-center lg:text-left px-4">
                <h1 class="text-5xl glow-title text-pink-500 mb-2">Sanctuary</h1>
                <div class="flex items-center gap-2 justify-center lg:justify-start">
                    <span class="text-2xl">☁️</span>
                    <p class="text-[10px] uppercase tracking-[0.2em] text-pink-300 font-black">Elite Bloom Phase</p>
                    <span class="text-2xl">☁️</span>
                </div>
            </div>

            <nav class="glass p-3 flex flex-row lg:flex-col gap-1 overflow-x-auto sidebar-scroll sticky top-10">
                <button onclick="showTab('dashboard')" id="btn-dashboard" class="tab-btn flex-1 lg:flex-none p-3 rounded-2xl flex items-center gap-3 tab-active">
                    <i class="fas fa-house-heart w-5"></i> <span>Home</span>
                </button>
                <button onclick="showTab('friends')" id="btn-friends" class="tab-btn flex-1 lg:flex-none p-3 rounded-2xl flex items-center gap-3">
                    <i class="fas fa-users-viewfinder w-5"></i> <span>The Circle</span>
                </button>
                <button onclick="showTab('running')" id="btn-running" class="tab-btn flex-1 lg:flex-none p-3 rounded-2xl flex items-center gap-3">
                    <i class="fas fa-person-running w-5"></i> <span>Running</span>
                </button>
                <button onclick="showTab('habits')" id="btn-habits" class="tab-btn flex-1 lg:flex-none p-3 rounded-2xl flex items-center gap-3">
                    <i class="fas fa-wand-magic-sparkles w-5"></i> <span>Habits</span>
                </button>
                <button onclick="showTab('diary')" id="btn-diary" class="tab-btn flex-1 lg:flex-none p-3 rounded-2xl flex items-center gap-3">
                    <i class="fas fa-feather-pointed w-5"></i> <span>Diary</span>
                </button>
                <button onclick="showTab('hub')" id="btn-hub" class="tab-btn flex-1 lg:flex-none p-3 rounded-2xl flex items-center gap-3">
                    <i class="fas fa-language w-5"></i> <span>English</span>
                </button>
                <button onclick="showTab('watchlist')" id="btn-watchlist" class="tab-btn flex-1 lg:flex-none p-3 rounded-2xl flex items-center gap-3">
                    <i class="fas fa-popcorn w-5"></i> <span>Watchlist</span>
                </button>
                <button onclick="showTab('secrets')" id="btn-secrets" class="tab-btn flex-1 lg:flex-none p-3 rounded-2xl flex items-center gap-3">
                    <i class="fas fa-lock-heart w-5"></i> <span>Secrets</span>
                </button>
            </nav>

            <div class="hidden lg:block glass p-6 mt-auto">
                <p class="text-xs italic text-pink-400 font-bold mb-2">✨ Daily Reminder</p>
                <p class="text-sm text-gray-500 font-serif" id="daily-quote">"Your potential is endless. Go do what you were created to do."</p>
            </div>
        </aside>

        <!-- MAIN -->
        <main class="flex-1 min-h-[80vh]">
            
            <!-- Dashboard -->
            <div id="dashboard" class="tab-content active">
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <div class="md:col-span-2 glass p-8 overflow-hidden">
                        <div class="sticker" style="top:-10px; right:10px; font-size:2rem">⭐</div>
                        <h2 class="text-2xl font-bold mb-6 text-gray-700">Journey Progress</h2>
                        <div class="relative pt-1">
                            <div class="overflow-hidden h-4 mb-4 text-xs flex rounded-full bg-pink-100">
                                <div id="main-progress" class="shadow-none flex flex-col text-center whitespace-nowrap text-white justify-center bg-pink-400 transition-all duration-1000" style="width: 0%"></div>
                            </div>
                            <div class="flex justify-between text-[10px] text-gray-400 font-bold uppercase tracking-widest">
                                <span>Day 1</span>
                                <span id="progress-percent">0% complete</span>
                                <span>Day 128</span>
                            </div>
                        </div>
                        <div class="mt-8 grid grid-cols-2 gap-4">
                            <div class="bg-white/40 p-4 rounded-3xl text-center border border-white">
                                <span class="block text-4xl font-bold text-pink-500" id="days-left">0</span>
                                <span class="text-[10px] text-gray-400 uppercase font-black">Days to Bloom</span>
                            </div>
                            <div class="bg-white/40 p-4 rounded-3xl text-center border border-white">
                                <span class="block text-4xl font-bold text-blue-400" id="streak-total">0</span>
                                <span class="text-[10px] text-gray-400 uppercase font-black">Ritual Streak</span>
                            </div>
                        </div>
                    </div>

                    <!-- Calendar Widget -->
                    <div class="glass p-6">
                        <h3 class="text-center font-bold text-pink-400 mb-4 text-sm" id="calendar-month">May 2026</h3>
                        <div class="calendar-grid" id="calendar-body">
                            <!-- Days generated in JS -->
                        </div>
                    </div>

                    <div class="md:col-span-3 glass p-8 flex flex-col md:flex-row items-center gap-8 bg-gradient-to-r from-pink-50 to-transparent">
                        <div class="w-24 h-24 bg-white rounded-full flex items-center justify-center text-pink-400 text-4xl shadow-inner relative">
                            <i class="fas fa-crown"></i>
                            <div class="absolute -top-2 -right-2 text-2xl">✨</div>
                        </div>
                        <div>
                            <h3 class="font-black text-xl text-gray-700">Master Goal</h3>
                            <p class="text-gray-500 mt-1 max-w-md">Become the most confident, fluent, and radiant version of yourself by the time the sun sets on September 20th. 🌅</p>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Running Tab -->
            <div id="running" class="tab-content">
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <div class="md:col-span-2 glass p-8">
                        <h2 class="text-2xl font-bold mb-6">Running Tracker 👟</h2>
                        <div class="flex gap-4 mb-8">
                            <input type="number" id="run-km" placeholder="KMs" class="flex-1 p-4 rounded-2xl outline-none border-none bg-white">
                            <button onclick="logRun()" class="bg-pink-400 text-white px-8 rounded-2xl font-bold hover:bg-pink-500 shadow-lg">Log Run</button>
                        </div>
                        <div class="space-y-4 max-h-[400px] overflow-y-auto pr-2" id="run-history">
                            <!-- Runs -->
                        </div>
                    </div>
                    <div class="glass p-8 flex flex-col items-center justify-center text-center">
                        <div class="text-5xl mb-4">🏃‍♀️</div>
                        <span class="text-4xl font-black text-pink-500" id="total-km">0.0</span>
                        <span class="text-[10px] uppercase font-bold text-gray-400">Total Kilometers</span>
                        <div class="w-full h-2 bg-pink-100 rounded-full mt-6">
                            <div id="run-progress-bar" class="h-full bg-pink-400 rounded-full transition-all" style="width: 0%"></div>
                        </div>
                        <p class="text-[10px] text-gray-400 mt-2">Target: 200 KM</p>
                    </div>
                </div>
            </div>

            <!-- Circle / Friends -->
            <div id="friends" class="tab-content">
                <div class="flex justify-between items-end mb-8 px-4">
                    <div>
                        <h2 class="text-3xl font-bold text-gray-800">The Inner Circle 💖</h2>
                        <p class="text-gray-400 text-sm italic">"Keep only those who make your soul glow."</p>
                    </div>
                    <button onclick="openModal('friend-modal')" class="bg-pink-400 text-white px-6 py-2 rounded-full font-bold shadow-lg hover:scale-105 transition-all">Add Soulmate</button>
                </div>
                <div id="friends-list" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-6">
                    <!-- Friends injected here -->
                </div>
            </div>

            <!-- Habits -->
            <div id="habits" class="tab-content">
                <div class="glass p-8">
                    <div class="sticker" style="top:20px; left:-10px; font-size:2rem">🌈</div>
                    <h2 class="text-2xl font-bold mb-8">Daily Glow Rituals 🔥</h2>
                    <div id="habit-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <!-- Habits -->
                    </div>
                </div>
            </div>

            <!-- Diary -->
            <div id="diary" class="tab-content">
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                    <div class="lg:col-span-2 glass p-8">
                        <h2 class="text-2xl font-bold mb-6">Dear Diary... ✒️</h2>
                        <div class="flex gap-4 mb-6">
                            <span class="mood-btn" onclick="setMood('happy')" data-mood="happy">😊</span>
                            <span class="mood-btn" onclick="setMood('neutral')" data-mood="neutral">😐</span>
                            <span class="mood-btn" onclick="setMood('sad')" data-mood="sad">😢</span>
                            <span class="mood-btn" onclick="setMood('tired')" data-mood="tired">😴</span>
                            <span class="mood-btn" onclick="setMood('love')" data-mood="love">🥰</span>
                        </div>
                        <textarea id="diary-body" class="w-full h-80 bg-white/50 rounded-3xl p-6 outline-none border-none focus:ring-2 ring-pink-100 mb-4 text-lg" placeholder="Write your heart out..."></textarea>
                        <button onclick="saveDiary()" class="w-full bg-pink-400 text-white py-4 rounded-2xl font-bold hover:shadow-xl transition-all">Archive Memory ✨</button>
                    </div>
                    <div class="glass p-6">
                        <h3 class="font-bold text-gray-500 mb-4 uppercase text-xs tracking-widest">Memory Wall</h3>
                        <div id="memory-wall" class="space-y-4">
                            <!-- Memory snippets -->
                        </div>
                    </div>
                </div>
            </div>

            <!-- English Hub -->
            <div id="hub" class="tab-content">
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div class="glass p-8 bg-indigo-50/50">
                        <h3 class="font-bold text-indigo-900 mb-4 text-xl">Vocabulary Forge 📖</h3>
                        <div class="space-y-3 mb-6">
                            <input type="text" id="new-word" placeholder="Word" class="w-full p-3 rounded-xl border-none outline-none">
                            <input type="text" id="word-def" placeholder="Definition/Meaning" class="w-full p-3 rounded-xl border-none outline-none">
                            <button onclick="addWord()" class="w-full bg-indigo-600 text-white p-3 rounded-xl font-bold shadow-lg">Add to Bank</button>
                        </div>
                        <div id="word-bank" class="space-y-2 max-h-60 overflow-y-auto pr-2"></div>
                    </div>
                    <div class="glass p-8">
                        <h3 class="font-bold text-gray-700 mb-4 text-xl">Speaking Confidence</h3>
                        <div class="sticker" style="bottom: 20px; right: 20px;">🗣️</div>
                        <input type="range" id="conf-range" class="w-full accent-pink-400 mb-4" min="0" max="10" step="1">
                        <div class="flex justify-between text-xs text-gray-400 font-bold">
                            <span>SHY 🙊</span>
                            <span>ELITE 🗣️</span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Watchlist -->
            <div id="watchlist" class="tab-content">
                <div class="glass p-8">
                    <h2 class="text-2xl font-bold mb-6 text-yellow-600">The Movie Shelf 🍿</h2>
                    <div class="flex gap-2 mb-8">
                        <input type="text" id="movie-name" placeholder="Movie title..." class="flex-1 p-4 rounded-2xl border-none outline-none bg-white/50">
                        <button onclick="addMovie()" class="bg-yellow-400 text-white px-8 rounded-2xl font-bold hover:bg-yellow-500 shadow-md">Track</button>
                    </div>
                    <div id="movie-list" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
                        <!-- Movies -->
                    </div>
                </div>
            </div>

            <!-- Secrets -->
            <div id="secrets" class="tab-content">
                <div class="max-w-md mx-auto glass p-10 text-center">
                    <div class="w-16 h-16 bg-red-50 text-red-400 rounded-full flex items-center justify-center mx-auto mb-6 text-2xl animate-pulse">
                        <i class="fas fa-heart"></i>
                    </div>
                    <h2 class="text-2xl font-bold mb-2">Secret Heartbeats</h2>
                    <p class="text-sm text-gray-400 mb-8">Locked for your eyes only. Shhh! 🤫</p>
                    <div id="secret-list" class="space-y-3 mb-8"></div>
                    <button onclick="addSecret()" class="bg-red-400 text-white w-full py-4 rounded-2xl font-bold shadow-lg">New Heartbeat</button>
                </div>
            </div>

        </main>
    </div>

    <!-- MODAL: ADD FRIEND -->
    <div id="friend-modal" class="fixed inset-0 z-[300] hidden bg-pink-200/20 backdrop-blur-md flex items-center justify-center p-4">
        <div class="bg-white p-8 rounded-[40px] shadow-2xl max-w-md w-full border border-pink-50 relative">
            <div class="sticker" style="top:-20px; right:-10px; font-size:2rem">⭐</div>
            <div class="flex justify-between items-center mb-6">
                <h3 class="text-xl font-bold text-gray-800">New Friend Profile</h3>
                <button onclick="closeModal('friend-modal')" class="text-gray-400"><i class="fas fa-times"></i></button>
            </div>
            <div class="space-y-4">
                <div class="flex flex-col items-center mb-4">
                    <label class="w-24 h-24 bg-pink-50 rounded-full flex flex-col items-center justify-center cursor-pointer border-2 border-dashed border-pink-200 relative overflow-hidden group">
                        <img id="img-preview" class="absolute inset-0 w-full h-full object-cover hidden">
                        <i class="fas fa-camera text-pink-200 group-hover:scale-110 transition-transform"></i>
                        <span class="text-[8px] text-pink-300 font-bold mt-1">Photo</span>
                        <input type="file" id="f-img" class="hidden" accept="image/*" onchange="previewImage(this)">
                    </label>
                </div>
                <div class="flex gap-4">
                    <div class="flex-1">
                        <label class="text-[10px] font-bold text-gray-400 uppercase ml-2 block">Name</label>
                        <input type="text" id="f-name" class="w-full p-3 bg-gray-50 rounded-2xl outline-none border-none">
                    </div>
                    <div>
                        <label class="text-[10px] font-bold text-gray-400 uppercase ml-2 block">Gender</label>
                        <select id="f-gender" class="w-full p-3 bg-gray-50 rounded-2xl outline-none border-none">
                            <option value="female">Girl ✨</option>
                            <option value="male">Boy ⚡</option>
                            <option value="other">Other 🌈</option>
                        </select>
                    </div>
                </div>
                <div>
                    <label class="text-[10px] font-bold text-gray-400 uppercase ml-2 block">How we met</label>
                    <input type="text" id="f-met" class="w-full p-3 bg-gray-50 rounded-2xl outline-none border-none" placeholder="Where did destiny happen?">
                </div>
                <div class="flex gap-4">
                    <div class="flex-1">
                        <label class="text-[10px] font-bold text-gray-400 uppercase ml-2 block">Age</label>
                        <input type="number" id="f-age" class="w-full p-3 bg-gray-50 rounded-2xl outline-none border-none">
                    </div>
                    <div class="flex-1">
                        <label class="text-[10px] font-bold text-gray-400 uppercase ml-2 block">Birthday</label>
                        <input type="text" id="f-bday" class="w-full p-3 bg-gray-50 rounded-2xl outline-none border-none" placeholder="Oct 12">
                    </div>
                </div>
                <button onclick="saveFriend()" class="w-full bg-pink-400 text-white p-4 rounded-2xl font-bold mt-4 shadow-lg shadow-pink-100">Create Profile ✨</button>
            </div>
        </div>
    </div>

    <!-- Alert Modal -->
    <div id="alert-modal" class="fixed inset-0 z-[400] hidden flex items-center justify-center p-4">
        <div class="bg-white p-6 rounded-3xl shadow-2xl text-center max-w-xs w-full">
            <p id="alert-msg" class="font-bold text-gray-700"></p>
            <button onclick="closeModal('alert-modal')" class="mt-4 bg-pink-400 text-white px-8 py-2 rounded-xl">Got it!</button>
        </div>
    </div>

    <script>
        const START_DATE = new Date('2026-05-15').getTime();
        const END_DATE = new Date('2026-09-20').getTime();
        const STORAGE_KEY = 'glowup_sanctuary_full_v6';

        let state = {
            friends: [],
            runs: [],
            habits: [
                { id: 1, name: "Spoken English Practice", icon: "fa-microphone", streak: 0, done: false },
                { id: 2, name: "Morning Skincare Ritual", icon: "fa-magic", streak: 0, done: false },
                { id: 3, name: "Reading (20 mins)", icon: "fa-book-open", streak: 0, done: false },
                { id: 4, name: "Healthy Movement", icon: "fa-heartbeat", streak: 0, done: false }
            ],
            memories: [],
            wordBank: [],
            movies: [],
            secrets: [],
            currentMood: 'neutral',
            lastVisit: new Date().toDateString(),
            tempImg: null
        };

        function init() {
            const saved = localStorage.getItem(STORAGE_KEY);
            if (saved) state = JSON.parse(saved);
            
            if (state.lastVisit !== new Date().toDateString()) {
                state.habits.forEach(h => h.done = false);
                state.lastVisit = new Date().toDateString();
            }

            renderAll();
            setInterval(updateProgress, 1000);
        }

        function save() { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); }

        function renderAll() {
            renderCalendar();
            renderFriends();
            renderHabits();
            renderWords();
            renderMovies();
            renderSecrets();
            renderMemories();
            renderRuns();
            updateProgress();
        }

        function showTab(id) {
            document.querySelectorAll('.tab-content').forEach(t => t.classList.remove('active'));
            document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('tab-active'));
            document.getElementById(id).classList.add('active');
            document.getElementById('btn-' + id).classList.add('tab-active');
        }

        function updateProgress() {
            const now = new Date().getTime();
            const total = END_DATE - START_DATE;
            const elapsed = now - START_DATE;
            const progress = Math.max(0, Math.min(100, (elapsed / total) * 100));
            
            const progressBar = document.getElementById('main-progress');
            if(progressBar) progressBar.style.width = progress + '%';
            
            const progPercent = document.getElementById('progress-percent');
            if(progPercent) progPercent.innerText = progress.toFixed(1) + '% complete';
            
            const diff = END_DATE - now;
            const days = Math.ceil(diff / (1000 * 60 * 60 * 24));
            const daysEl = document.getElementById('days-left');
            if(daysEl) daysEl.innerText = Math.max(0, days);
            
            const totalStreak = state.habits.reduce((acc, curr) => acc + curr.streak, 0);
            const streakEl = document.getElementById('streak-total');
            if(streakEl) streakEl.innerText = totalStreak;
        }

        // --- CALENDAR ---
        function renderCalendar() {
            const calBody = document.getElementById('calendar-body');
            const now = new Date();
            const daysInMonth = new Date(now.getFullYear(), now.getMonth() + 1, 0).getDate();
            const currentDay = now.getDate();
            
            let html = '';
            for (let i = 1; i <= daysInMonth; i++) {
                const isToday = i === currentDay;
                html += `
                    <div class="calendar-day ${isToday ? 'bg-pink-400 text-white shadow-lg' : 'bg-pink-50 text-pink-300'}">
                        ${i}
                    </div>
                `;
            }
            calBody.innerHTML = html;
        }

        // --- FRIENDS & IMAGE ---
        function previewImage(input) {
            if (input.files && input.files[0]) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    state.tempImg = e.target.result;
                    const prev = document.getElementById('img-preview');
                    prev.src = e.target.result;
                    prev.classList.remove('hidden');
                };
                reader.readAsDataURL(input.files[0]);
            }
        }

        function saveFriend() {
            const friend = {
                id: Date.now(),
                name: document.getElementById('f-name').value,
                gender: document.getElementById('f-gender').value,
                met: document.getElementById('f-met').value,
                age: document.getElementById('f-age').value,
                bday: document.getElementById('f-bday').value,
                image: state.tempImg
            };
            if (!friend.name) return;
            state.friends.push(friend);
            state.tempImg = null;
            save(); renderFriends(); closeModal('friend-modal');
            ['f-name','f-met','f-age','f-bday','f-img'].forEach(i => document.getElementById(i).value = '');
            document.getElementById('img-preview').classList.add('hidden');
        }

        function renderFriends() {
            const list = document.getElementById('friends-list');
            list.innerHTML = state.friends.map(f => `
                <div class="friend-card shadow-sm group">
                    <div class="h-40 bg-pink-100 relative overflow-hidden">
                        ${f.image ? `<img src="${f.image}" class="w-full h-full object-cover">` : `<div class="w-full h-full flex items-center justify-center text-4xl text-pink-200"><i class="fas fa-user"></i></div>`}
                        <button onclick="deleteFriend(${f.id})" class="absolute top-2 right-2 w-8 h-8 bg-black/20 text-white rounded-full opacity-0 group-hover:opacity-100 transition-opacity"><i class="fas fa-times"></i></button>
                    </div>
                    <div class="p-5">
                        <div class="flex justify-between items-start mb-2">
                            <h4 class="font-bold text-gray-800">${f.name}</h4>
                            <span class="text-[10px] bg-pink-50 text-pink-400 px-2 py-0.5 rounded-full font-bold uppercase">${f.gender}</span>
                        </div>
                        <p class="text-[10px] text-gray-400 mb-4"><i class="fas fa-location-dot mr-1"></i>Met at ${f.met || 'Somewhere Magical'}</p>
                        <div class="flex gap-2">
                            <div class="flex-1 bg-gray-50 p-2 rounded-xl text-center">
                                <span class="block text-[8px] uppercase text-gray-300">Age</span>
                                <span class="text-xs font-bold">${f.age || '?'}</span>
                            </div>
                            <div class="flex-1 bg-gray-50 p-2 rounded-xl text-center">
                                <span class="block text-[8px] uppercase text-gray-300">B-Day</span>
                                <span class="text-xs font-bold">${f.bday || '?'}</span>
                            </div>
                        </div>
                    </div>
                </div>
            `).join('');
        }
        function deleteFriend(id) { state.friends = state.friends.filter(f => f.id !== id); save(); renderFriends(); }

        // --- RUNNING ---
        function logRun() {
            const km = parseFloat(document.getElementById('run-km').value);
            if (!km) return;
            state.runs.unshift({ id: Date.now(), km: km, date: new Date().toLocaleDateString() });
            save(); renderRuns();
            document.getElementById('run-km').value = '';
            confetti({ particleCount: 50, spread: 70, origin: { y: 0.6 }, colors: ['#ff8fab'] });
        }

        function renderRuns() {
            const total = state.runs.reduce((acc, r) => acc + r.km, 0);
            document.getElementById('total-km').innerText = total.toFixed(1);
            document.getElementById('run-progress-bar').style.width = Math.min(100, (total / 200) * 100) + '%';
            
            document.getElementById('run-history').innerHTML = state.runs.map(r => `
                <div class="bg-white/50 p-4 rounded-2xl flex justify-between items-center border border-white">
                    <div class="flex items-center gap-4">
                        <div class="w-10 h-10 rounded-full bg-pink-100 flex items-center justify-center text-pink-400"><i class="fas fa-bolt"></i></div>
                        <div>
                            <p class="font-bold text-gray-700">${r.km} Kilometers</p>
                            <p class="text-[10px] text-gray-400 font-bold uppercase">${r.date}</p>
                        </div>
                    </div>
                    <button onclick="deleteRun(${r.id})" class="text-gray-300 hover:text-red-400"><i class="fas fa-trash-alt"></i></button>
                </div>
            `).join('');
        }
        function deleteRun(id) { state.runs = state.runs.filter(r => r.id !== id); save(); renderRuns(); }

        // --- HABITS ---
        function renderHabits() {
            document.getElementById('habit-grid').innerHTML = state.habits.map(h => `
                <div onclick="toggleHabit(${h.id})" class="p-6 rounded-3xl border-2 cursor-pointer transition-all flex items-center gap-5 ${h.done ? 'bg-pink-400 text-white border-pink-400' : 'bg-white border-gray-50'}">
                    <div class="w-12 h-12 rounded-full flex items-center justify-center bg-white/20">
                        <i class="fas ${h.icon}"></i>
                    </div>
                    <div class="flex-1">
                        <h4 class="font-bold text-sm">${h.name}</h4>
                        <p class="text-[10px] opacity-70">${h.streak} Day Streak</p>
                    </div>
                    ${h.done ? '<i class="fas fa-check-circle text-xl"></i>' : ''}
                </div>
            `).join('');
        }
        function toggleHabit(id) {
            const h = state.habits.find(x => x.id === id);
            h.done = !h.done;
            h.streak = h.done ? h.streak + 1 : Math.max(0, h.streak - 1);
            if (h.done) confetti({ particleCount: 30, colors: ['#ff8fab'] });
            save(); renderHabits(); updateProgress();
        }

        // --- DIARY ---
        function setMood(m) {
            state.currentMood = m;
            document.querySelectorAll('.mood-btn').forEach(btn => btn.classList.toggle('selected', btn.dataset.mood === m));
        }
        function saveDiary() {
            const body = document.getElementById('diary-body').value;
            if (!body) return;
            state.memories.unshift({ id: Date.now(), text: body, mood: state.currentMood, date: new Date().toLocaleDateString() });
            save(); renderMemories();
            document.getElementById('diary-body').value = '';
            showSimpleAlert("Memory Locked Away ✨");
        }
        function renderMemories() {
            const moods = { happy: '😊', neutral: '😐', sad: '😢', tired: '😴', love: '🥰' };
            document.getElementById('memory-wall').innerHTML = state.memories.slice(0,5).map(m => `
                <div class="memory-snippet">
                    <div class="flex justify-between items-start mb-2">
                        <span class="text-[10px] font-bold text-gray-300 uppercase">${m.date}</span>
                        <span>${moods[m.mood] || '😊'}</span>
                    </div>
                    <p class="text-[10px] text-gray-600 line-clamp-3 leading-relaxed">${m.text}</p>
                </div>
            `).join('');
        }

        // --- OTHERS ---
        function addWord() {
            const w = document.getElementById('new-word').value;
            const d = document.getElementById('word-def').value;
            if (!w) return;
            state.wordBank.unshift({ id: Date.now(), word: w, def: d });
            save(); renderWords();
            document.getElementById('new-word').value = ''; document.getElementById('word-def').value = '';
        }
        function renderWords() {
            document.getElementById('word-bank').innerHTML = state.wordBank.map(w => `
                <div class="bg-white p-3 rounded-xl shadow-sm border-l-4 border-indigo-400">
                    <p class="font-bold text-indigo-900">${w.word}</p>
                    <p class="text-[10px] text-gray-500 italic">${w.def}</p>
                </div>
            `).join('');
        }
        function addMovie() {
            const n = document.getElementById('movie-name').value;
            if (!n) return;
            state.movies.push({ id: Date.now(), name: n });
            save(); renderMovies();
            document.getElementById('movie-name').value = '';
        }
        function renderMovies() {
            document.getElementById('movie-list').innerHTML = state.movies.map(m => `
                <div class="bg-white p-4 rounded-2xl flex justify-between items-center shadow-sm border border-yellow-50">
                    <span class="text-sm font-bold text-gray-700">🎬 ${m.name}</span>
                    <button onclick="state.movies = state.movies.filter(x=>x.id!==${m.id}); save(); renderMovies();" class="text-gray-200"><i class="fas fa-trash text-xs"></i></button>
                </div>
            `).join('');
        }
        function addSecret() {
            const s = prompt("Who is the secret heartbeat? (Only you will see this)");
            if (s) { state.secrets.push({ id: Date.now(), name: s }); save(); renderSecrets(); }
        }
        function renderSecrets() {
            document.getElementById('secret-list').innerHTML = state.secrets.map(s => `
                <div class="bg-white/60 p-4 rounded-2xl flex justify-between font-bold text-red-400 shadow-sm border border-red-50">
                    <span>💖 ${s.name}</span>
                    <button onclick="state.secrets = state.secrets.filter(x=>x.id!==${s.id}); save(); renderSecrets();">🗑️</button>
                </div>
            `).join('');
        }

        // --- SYSTEM ---
        function openModal(id) { document.getElementById(id).classList.remove('hidden'); }
        function closeModal(id) { document.getElementById(id).classList.add('hidden'); }
        function showSimpleAlert(m) {
            document.getElementById('alert-msg').innerText = m;
            openModal('alert-modal');
        }

        window.onload = init;
    </script>
</body>
</html>
