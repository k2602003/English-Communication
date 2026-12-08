<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>キッズ・ダイアログ - レベル別英会話アドベンチャー</title>
    <!-- Tailwind CSS for UI design -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome for beautiful icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts Inter & Noto Sans JP -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700;800&family=Noto+Sans+JP:wght@400;700;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', 'Noto Sans JP', sans-serif;
        }
        /* Custom scrollbar hiding */
        .scrollbar-none::-webkit-scrollbar {
            display: none;
        }
        .scrollbar-none {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        /* Animation for loading dots */
        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-4px); }
        }
        .bounce1 { animation: bounce 0.6s infinite 0s; }
        .bounce2 { animation: bounce 0.6s infinite 0.2s; }
        .bounce3 { animation: bounce 0.6s infinite 0.4s; }
    </style>
</head>
<body class="bg-slate-100 min-h-screen flex flex-col antialiased">

<!-- HEADER SECTION -->
<header class="bg-white border-b border-slate-200 sticky top-0 z-40 px-4 py-3 shadow-sm">
    <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-3">
        <!-- Logo & Title -->
        <div class="flex items-center gap-3">
            <div class="bg-indigo-600 text-white p-2.5 rounded-2xl shadow-md transform rotate-[-2deg]">
                <i class="fa-solid fa-comments-text text-xl"></i>
            </div>
            <div>
                <h1 class="text-lg sm:text-xl font-black text-slate-800 tracking-tight flex items-center gap-1.5">
                    キッズ・ダイアログ <span class="text-xs bg-indigo-100 text-indigo-700 px-2 py-0.5 rounded-full">英会話アドベンチャー</span>
                </h1>
                <p class="text-[10px] text-slate-500 font-bold">楽しくおしゃべりして、えいごがもっと好きになる！</p>
            </div>
        </div>

        <!-- Right Header Status Details -->
        <div class="flex items-center gap-3 ml-auto sm:ml-0">
            <!-- Save Sync Status -->
            <div id="sync-status" class="hidden sm:flex items-center gap-1.5 bg-emerald-50 text-emerald-700 border border-emerald-200 text-[10px] font-bold px-2.5 py-1.5 rounded-full">
                <i class="fa-solid fa-cloud-arrow-up animate-pulse"></i>
                <span>クラウド同期中</span>
            </div>

            <!-- Points Panel -->
            <div class="bg-gradient-to-r from-amber-500 to-orange-500 text-white font-bold px-4 py-2 rounded-full shadow-inner flex items-center gap-2 transform hover:scale-105 transition-all">
                <span class="text-lg">💪</span>
                <span class="text-xs sm:text-sm">英語パワー:</span>
                <span id="points-counter" class="text-lg font-extrabold">0</span>
            </div>

            <!-- Settings Button -->
            <button onclick="toggleSettingsModal()" class="bg-slate-100 hover:bg-slate-200 text-slate-600 p-2.5 rounded-full transition-all">
                <i class="fa-solid fa-gear text-lg"></i>
            </button>
        </div>
    </div>
</header>

<!-- MAIN APP AREA -->
<main class="flex-grow max-w-7xl w-full mx-auto p-4 grid grid-cols-1 lg:grid-cols-12 gap-4">
    
    <!-- LEFT SIDEBAR: CHARACTER SELECT & STUDY MODE -->
    <div class="lg:col-span-3 space-y-4">
        <!-- Character Selector Card -->
        <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
            <h3 class="text-xs font-bold text-slate-400 mb-3 uppercase tracking-wider">いっしょに話すともだち (レベル)</h3>
            <div class="space-y-2.5">
                <!-- Character 1 (Cat - Level 1) -->
                <button id="char-btn-cat" onclick="selectCharacter('cat')" class="w-full text-left p-3.5 rounded-xl border-2 transition-all flex items-center gap-4 hover:shadow-md transform hover:-translate-y-0.5 border-amber-500 bg-amber-50/50">
                    <span class="text-3xl">🐱</span>
                    <div>
                        <div class="font-extrabold text-sm text-slate-800 flex items-center gap-1.5">
                            ひらめきキャット
                            <span class="text-[9px] text-amber-700 bg-amber-100 px-1.5 py-0.5 rounded-md font-black">★☆☆ 初級</span>
                        </div>
                        <p class="text-[10px] text-slate-500 mt-0.5">日本語メインで、簡単な挨拶とクイズ！</p>
                    </div>
                </button>

                <!-- Character 2 (Mimi - Level 2) -->
                <button id="char-btn-mimi" onclick="selectCharacter('mimi')" class="w-full text-left p-3.5 rounded-xl border-2 transition-all flex items-center gap-4 hover:shadow-md transform hover:-translate-y-0.5 border-slate-200 hover:border-pink-300">
                    <span class="text-3xl">🐰</span>
                    <div>
                        <div class="font-extrabold text-sm text-slate-800 flex items-center gap-1.5">
                            うさぎのミミ先生
                            <span class="text-[9px] text-pink-700 bg-pink-100 px-1.5 py-0.5 rounded-md font-black">★★☆ 中級</span>
                        </div>
                        <p class="text-[10px] text-slate-500 mt-0.5">日本語5割、英語5割。日常的なおしゃべり！</p>
                    </div>
                </button>

                <!-- Character 3 (Robo - Level 3) -->
                <button id="char-btn-robo" onclick="selectCharacter('robo')" class="w-full text-left p-3.5 rounded-xl border-2 transition-all flex items-center gap-4 hover:shadow-md transform hover:-translate-y-0.5 border-slate-200 hover:border-indigo-300">
                    <span class="text-3xl">🤖</span>
                    <div>
                        <div class="font-extrabold text-sm text-slate-800 flex items-center gap-1.5">
                            イングリッシュ・ロボ
                            <span class="text-[9px] text-indigo-700 bg-indigo-100 px-1.5 py-0.5 rounded-md font-black">★★★ 上級</span>
                        </div>
                        <p class="text-[10px] text-slate-500 mt-0.5">English Robotとほぼ英語で。将来の夢などを話そう！</p>
                    </div>
                </button>
            </div>
        </div>

        <!-- Mode Selector Card -->
        <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
            <h3 class="text-xs font-bold text-slate-400 mb-3 uppercase tracking-wider">おしゃべりのしかた (モード)</h3>
            <div class="grid grid-cols-2 gap-2">
                <button id="mode-btn-chat" onclick="selectMode('chat')" class="p-3 rounded-xl border text-center transition-all hover:bg-slate-50 text-xs font-bold flex flex-col items-center gap-1.5 border-amber-500 bg-amber-50/50 text-amber-700">
                    <i class="fa-solid fa-comments text-lg"></i>
                    フリートーク
                </button>
                <button id="mode-btn-study" onclick="selectMode('study')" class="p-3 rounded-xl border text-center transition-all hover:bg-slate-50 text-xs font-bold flex flex-col items-center gap-1.5 border-slate-200 text-slate-600">
                    <i class="fa-solid fa-graduation-cap text-lg"></i>
                    なりきり会話
                </button>
                <button id="mode-btn-game" onclick="selectMode('game')" class="p-3 rounded-xl border text-center transition-all hover:bg-slate-50 text-xs font-bold flex flex-col items-center gap-1.5 border-slate-200 text-slate-600">
                    <i class="fa-solid fa-puzzle-piece text-lg"></i>
                    英語クイズ
                </button>
                <button id="mode-btn-advice" onclick="selectMode('advice')" class="p-3 rounded-xl border text-center transition-all hover:bg-slate-50 text-xs font-bold flex flex-col items-center gap-1.5 border-slate-200 text-slate-600">
                    <i class="fa-solid fa-circle-question text-lg"></i>
                    えいごのコツ
                </button>
            </div>
        </div>
    </div>

    <!-- CENTER: CHAT SYSTEM & VOICE ACTION -->
    <div class="lg:col-span-6 flex flex-col bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden h-[600px] sm:h-[650px]">
        <!-- Character Active Header Bar -->
        <div class="bg-slate-50 border-b border-slate-100 p-4 flex items-center justify-between">
            <div class="flex items-center gap-2.5">
                <span id="active-char-avatar" class="text-2xl bg-white p-1.5 rounded-xl shadow-sm border border-slate-100">🐱</span>
                <div>
                    <h2 id="active-char-name" class="font-black text-slate-800 text-sm">ひらめきキャット</h2>
                    <span id="active-mode-tag" class="text-[9px] bg-slate-200/80 text-slate-600 font-bold px-2 py-0.5 rounded-full">フリートーク</span>
                </div>
            </div>
            
            <!-- Quick Clear Button -->
            <button onclick="clearChat()" class="text-xs font-bold text-rose-500 hover:text-rose-600 bg-rose-50 hover:bg-rose-100 px-3 py-1.5 rounded-lg transition-all flex items-center gap-1.5">
                <i class="fa-solid fa-trash-can"></i>
                チャットをクリア
            </button>
        </div>

        <!-- Chat Bubble View Container -->
        <div id="chat-box" class="flex-grow overflow-y-auto p-4 space-y-4 scroll-smooth">
            <!-- Dynamic Bubbles Inserted Here -->
        </div>

        <!-- Voice Recording Indicator Waves -->
        <div id="voice-waves" class="hidden bg-indigo-50 border-t border-indigo-100 px-4 py-3 flex items-center justify-center gap-2">
            <span class="text-indigo-600 text-xs font-black animate-pulse flex items-center gap-1.5">
                <i class="fa-solid fa-waveform"></i>
                こえを聴（き）きとっています... はなしてみてね！
            </span>
            <div class="flex gap-1">
                <span class="w-1.5 h-3 bg-indigo-400 rounded-full animate-bounce"></span>
                <span class="w-1.5 h-4 bg-indigo-500 rounded-full animate-bounce" style="animation-delay: 0.1s"></span>
                <span class="w-1.5 h-3 bg-indigo-400 rounded-full animate-bounce" style="animation-delay: 0.2s"></span>
            </div>
        </div>

        <!-- SUGGESTIONS & PROMPT CHIPS -->
        <div class="bg-slate-50 border-t border-slate-100 px-4 py-2">
            <span class="block text-[9px] text-slate-400 font-bold mb-1"><i class="fa-solid fa-wand-magic-sparkles text-indigo-500"></i> なんて言う？（おたすけ英語表現）</span>
            <div class="overflow-x-auto pb-1.5 scrollbar-none">
                <div id="suggestion-list" class="flex gap-2 min-w-max px-0.5 py-0.5">
                    <!-- Dynamic Suggestion Chips rendered here -->
                </div>
            </div>
        </div>

        <!-- User Entry Action Bar -->
        <form id="chat-input-form" onsubmit="handleSendMessage(event)" class="p-3 border-t border-slate-200 bg-white flex gap-2 items-center">
            <!-- Microphone Input Button -->
            <button type="button" id="mic-btn" onclick="toggleSpeechRecognition()" class="bg-indigo-50 hover:bg-indigo-100 text-indigo-600 w-12 h-12 rounded-xl flex items-center justify-center transition-all flex-shrink-0 border border-indigo-200/50">
                <i id="mic-icon" class="fa-solid fa-microphone text-xl"></i>
            </button>

            <!-- Text Area Input -->
            <input type="text" id="user-input" placeholder="えいごで、または日本語で話しかけてね！" class="flex-grow border border-slate-200 rounded-xl px-4 h-12 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 transition-all">

            <!-- Send Action Trigger -->
            <button type="submit" class="bg-indigo-600 hover:bg-indigo-700 text-white w-12 h-12 rounded-xl flex items-center justify-center transition-all flex-shrink-0 shadow-md">
                <i class="fa-solid fa-paper-plane text-lg"></i>
            </button>
        </form>
    </div>

    <!-- RIGHT SIDEBAR: WORD NOTEBOOK & ACTIVE MISSIONS -->
    <div class="lg:col-span-3 space-y-4">
        <!-- Missions Dashboard Card -->
        <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
            <h3 class="text-xs font-bold text-slate-400 mb-3 uppercase tracking-wider">きょうの英会話ミッション</h3>
            <div id="missions-container" class="space-y-2.5">
                <!-- Javascript will render dynamic daily missions here -->
            </div>
        </div>

        <!-- Learning Word Discovery Notebook -->
        <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm flex flex-col h-[300px]">
            <h3 class="text-xs font-bold text-slate-400 mb-3 uppercase tracking-wider">きょうのえいごノート (単語学習)</h3>
            <div id="words-log-container" class="flex-grow overflow-y-auto space-y-2.5 scrollbar-none">
                <!-- Word Log Cards dynamically built here -->
                <div id="no-words-placeholder" class="text-center py-8 text-slate-400 text-xs">
                    <i class="fa-solid fa-book-open text-3xl opacity-30 mb-2 block"></i>
                    おしゃべりの中にでてきた英単語がここにストックされるよ！
                </div>
            </div>
        </div>
    </div>
</main>

<!-- AUDIO PLAYER FOR GEMINI PREMIUM VOICE GENERATOR -->
<audio id="gemini-audio-player" class="hidden"></audio>

<!-- SETTINGS & CLOUD MIGRATE MODAL -->
<div id="settings-modal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm hidden flex items-center justify-center p-4 z-50">
    <div class="bg-white rounded-2xl max-w-md w-full shadow-2xl overflow-hidden border border-slate-100 transform scale-95 transition-all">
        <!-- Header -->
        <div class="bg-gradient-to-r from-indigo-500 to-purple-600 p-4 text-white flex justify-between items-center">
            <h4 class="font-extrabold flex items-center gap-2">
                <i class="fa-solid fa-sliders"></i>
                アプリの設定 (せってい)
            </h4>
            <button onclick="toggleSettingsModal()" class="text-white/80 hover:text-white"><i class="fa-solid fa-xmark text-lg"></i></button>
        </div>
        <!-- Content -->
        <div class="p-6 space-y-4">
            <!-- Save Code Migration Section -->
            <div class="bg-indigo-50/50 p-4 rounded-xl border border-indigo-100">
                <h5 class="text-xs font-bold text-slate-700 mb-1.5 flex items-center gap-1.5">
                    <i class="fa-solid fa-cloud text-indigo-500"></i>
                    セーブデータの引き継ぎ (ひきつぎ)
                </h5>
                <p class="text-[10px] text-slate-500 mb-3">別のパソコンやスマホにデータを移すことができるよ！</p>
                <div class="space-y-3">
                    <div>
                        <span class="block text-[10px] text-slate-400 font-bold">きみのセーブコード:</span>
                        <div class="flex gap-1.5 mt-1">
                            <input type="text" id="save-code-display" readonly class="bg-white border border-slate-200 rounded-lg px-2.5 py-1.5 text-xs font-mono flex-grow focus:outline-none" value="読み込み中...">
                            <button onclick="copySaveCode()" class="bg-slate-200 hover:bg-slate-300 text-slate-700 text-[10px] font-bold px-3 py-1.5 rounded-lg transition-all">コピー</button>
                        </div>
                    </div>
                    <div class="border-t border-dashed border-slate-200 my-2 pt-2">
                        <span class="block text-[10px] text-slate-400 font-bold">ほかの端末のデータを読み込む:</span>
                        <div class="flex gap-1.5 mt-1">
                            <input type="text" id="load-code-input" placeholder="セーブコードを入力してね" class="bg-white border border-slate-200 rounded-lg px-2.5 py-1.5 text-xs font-mono flex-grow focus:outline-none">
                            <button onclick="loadFromCloudCode()" class="bg-indigo-600 hover:bg-indigo-700 text-white text-[10px] font-bold px-3 py-1.5 rounded-lg transition-all">読み込む</button>
                        </div>
                    </div>
                </div>
            </div>

            <!-- API Configuration -->
            <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Gemini APIキー</label>
                <input type="password" id="api-key-input" placeholder="AIキーを入力 (空白時はデモ用キー自動連携)" class="w-full border border-slate-200 rounded-xl px-3 py-2 text-xs focus:outline-none focus:ring-2 focus:ring-indigo-500">
                <p class="text-[9px] text-slate-400 mt-1">※ Canvas連携環境では空欄のままでもAIをお使いいただけます。</p>
            </div>

            <!-- Speech Engine Selector -->
            <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">読み上げの設定 (音声)</label>
                <div class="flex items-center justify-between bg-slate-50 p-2.5 rounded-xl border border-slate-100">
                    <span class="text-xs font-bold text-slate-600">おしゃべりを自動で読み上げる</span>
                    <label class="relative inline-flex items-center cursor-pointer">
                        <input type="checkbox" id="tts-toggle" checked onchange="toggleTTS()" class="sr-only peer">
                        <div class="w-9 h-5 bg-slate-300 rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-4 after:w-4 after:transition-all peer-checked:bg-indigo-600"></div>
                        <span id="tts-status" class="text-xs font-bold text-indigo-600 ml-2">ON</span>
                    </label>
                </div>
                <div class="grid grid-cols-2 gap-2 mt-2">
                    <div>
                        <span class="block text-[10px] text-slate-400 font-bold mb-0.5">音声の種類:</span>
                        <select id="voice-engine" onchange="changeVoiceEngine()" class="w-full border border-slate-200 rounded-lg p-1.5 text-xs">
                            <option value="browser">標準ブラウザ音声</option>
                            <option value="gemini">Gemini Premium AIボイス</option>
                        </select>
                    </div>
                    <div>
                        <span class="block text-[10px] text-slate-400 font-bold mb-0.5">早さ (スピード):</span>
                        <select id="speech-rate" onchange="updateSpeechSettings()" class="w-full border border-slate-200 rounded-lg p-1.5 text-xs">
                            <option value="0.7">ゆっくり (0.7x)</option>
                            <option value="1.0" selected>普通 (1.0x)</option>
                            <option value="1.3">早め (1.3x)</option>
                        </select>
                    </div>
                </div>
            </div>

            <!-- Bottom Confirmation Panel -->
            <div class="flex gap-2 pt-2">
                <button onclick="toggleSettingsModal()" class="flex-grow bg-slate-100 hover:bg-slate-200 text-slate-600 font-bold text-xs py-2.5 rounded-xl transition-all">キャンセル</button>
                <button onclick="saveSettings()" class="flex-grow bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-xs py-2.5 rounded-xl shadow-md transition-all">保存して閉じる</button>
            </div>
        </div>
    </div>
</div>

<!-- Script Module containing Firebase integration and App state logic -->
<script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { getFirestore, doc, getDoc, setDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    // Global config mapping for Canvas and Live deployments
    const appId = typeof __app_id !== 'undefined' ? __app_id : 'kids-dialogue-app';
    const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {
        apiKey: "dummy-preview-key",
        authDomain: "dummy-auth.firebaseapp.com",
        projectId: "dummy-project",
        storageBucket: "dummy.appspot.com",
        messagingSenderId: "123456",
        appId: "1:123456:web:abcdef"
    };

    let app, db, auth;
    let isCloudEnabled = false;
    let currentUserId = null;

    // --- APP STATE & INITIALIZATION ---
    let state = {
        character: 'cat', // Default to level 1 'cat'
        mode: 'chat', // chat, study, game, advice
        points: 0,
        words: [],
        apiKey: '', 
        ttsEnabled: true,
        voiceEngine: 'browser', 
        speechRate: 1.0,
        speechPitch: 1.0,
        history: {
            robo: [],
            mimi: [],
            cat: []
        },
        missions: {
            m1: false,
            m2: false,
            m3: false
        },
        missionDate: "" // 日付変更チェック用
    };

    // --- DAILY MISSION TEMPLATE POOLS ---
    const MISSION_TEMPLATES = {
        cat: [
            { id: "cat_hello", text: "Hello や Hi で、おともだちに元気にあいさつしよう", keyword: ["hello", "hi", "ハロー"] },
            { id: "cat_apple", text: "apple や banana などのくだものの名前を言って教えてあげよう", keyword: ["apple", "banana", "melon", "grape", "orange", "lemon", "peach", "strawberry", "pineapple", "watermelon", "cherry"] },
            { id: "cat_thank", text: "おともだちに Thank you と言ってみよう", keyword: ["thank you", "thanks", "ありがとう"] },
            { id: "cat_color", text: "red や blue などの色の名前を言ってみよう", keyword: ["red", "blue", "yellow", "green", "black", "white", "pink", "purple", "brown", "color"] },
            { id: "cat_animal", text: "cat や dog などのどうぶつの名前を言ってみよう", keyword: ["cat", "dog", "bear", "fox", "frog", "lion", "panda", "rabbit", "monkey", "koala", "elephant"] }
        ],
        mimi: [
            { id: "mimi_like", text: "like（好き）を使って、好きな食べものやスポーツを伝えてみよう", keyword: ["like", "favorite"] },
            { id: "mimi_weather", text: "sunny や rainy など、今日の天気を英語でおともだちに伝えよう", keyword: ["sunny", "cloudy", "rainy", "snowy", "hot", "cold", "fine", "weather"] },
            { id: "mimi_sport", text: "soccer や tennis などのスポーツの名前を英語で言ってみよう", keyword: ["soccer", "baseball", "basketball", "tennis", "volleyball", "badminton", "dodgeball", "swimming", "run"] },
            { id: "mimi_day", text: "Monday や Friday など、好きな曜日を英語で言ってみよう", keyword: ["monday", "tuesday", "wednesday", "thursday", "friday", "saturday", "sunday"] },
            { id: "mimi_food", text: "curry や egg などの食べものの名前を英語で言ってみよう", keyword: ["curry", "egg", "bread", "milk", "salad", "soup", "hamburger", "pizza", "spaghetti", "sandwich"] }
        ],
        robo: [
            { id: "robo_dream", text: "dream（夢）を使って、きみの将来の夢について英語で話してみよう", keyword: ["dream", "want to be", "future"] },
            { id: "robo_job", text: "doctor や teacher などの職業（お仕事）の名前を英語で話してみよう", keyword: ["doctor", "teacher", "astronaut", "baker", "carpenter", "dentist", "farmer", "singer", "pilot", "nurse", "zookeeper"] },
            { id: "robo_yesterday", text: "yesterday（昨日）などを使って、思い出を英語で話してみよう", keyword: ["yesterday", "last", "went", "saw", "ate", "played", "enjoyed", "made", "watched"] },
            { id: "robo_subject", text: "math や science など、学校の好きな教科を英語でおともだちに話そう", keyword: ["math", "science", "english", "music", "japanese", "social studies", "art", "subject"] },
            { id: "robo_country", text: "Japan や Australia などの国名について英語でおともだちと話してみよう", keyword: ["japan", "australia", "china", "brazil", "canada", "egypt", "france", "india", "italy", "korea", "spain", "usa", "uk"] }
        ]
    };

    // Quick prompts depending on combination of [character][mode] (Optimized for elementary school dialogue)
    const SUGGESTIONS = {
        cat: {
            chat: ["Hello! (こんにちは！)", "I'm good! (元気だよ！)", "I like cats. (ねこが好きだよ)"],
            study: ["英語で『りんご』は？", "『ありがとう』を英語で！", "自己紹介（じこしょうかい）の練習をしたいにゃ！"],
            game: ["くだものの名前クイズして！", "どうぶつの名前クイズして！", "ABCのクイズをだして！"],
            advice: ["どうしたら英語を覚えられる？", "はずかしがらずに話すには？", "えいごのゲームを教えてにゃ！"]
        },
        mimi: {
            chat: ["I like sushi. (お寿司が好きです)", "My favorite color is blue. (青色が好きです)", "I'm happy! (うれしいです！)"],
            study: ["Let's play shopping! (お買い物ごっこをしよう！)", "How do you invite a friend? (お友達を誘うフレーズは？)", "Let's practice school words! (学校の英語を練習しよう！)"],
            game: ["Give me an English quiz! (英語クイズを出して！)", "Can you quiz me on weekdays? (曜日のクイズを出して！)", "Spelling quiz, please! (スペルのクイズを出して！)"],
            advice: ["How can I practice pronunciation? (発音をよくするには？)", "I want to remember words! (単語を覚えるコツは？)", "How can I study at home? (おうちで英語をやるには？)"]
        },
        robo: {
            chat: ["My dream is to travel to space.", "I like using computer games.", "Tell me about your school!"],
            study: ["Let's talk about space.", "Let's introduce Japan.", "Let's practice a dream interview."],
            game: ["Give me an English riddle!", "Let's play a word game!", "Give me a textbook word quiz!"],
            advice: ["How can I speak English well?", "How can I study English?", "Can you tell me some good tips?"]
        }
    };

    // Set Character Prompts for Gemini system instructions (English-optimized for 5th/6th graders)
    const SYSTEM_INSTRUCTIONS = {
        cat: "あなたは『ひらめきキャット』です。難易度は【初級（レベル★☆☆）】です。英語初心者の小学生向けに、日本語を9割、簡単な英語（Hello, Apple, Thank youなど）を1割混ぜて、元気にお話ししてください。会話のキャッチボールを続けるために、必ず小学生へ向けた簡単な質問（「きみは何色が好きだにゃ？」など）を1つ含めてください。英語を話すときは、直後に必ず（日本語訳）をセットで書いてください（例：Hello!（こんにちは！））。リアクションは非常にシンプルな英語（Nice! や Great! など）にとどめ、文章全体は2文〜3文以内でとても短く簡潔に返答してください。語尾に「〜にゃ！」「〜だにゃん」をつけてください。",
        mimi: "あなたは『うさぎのミミ先生』です。難易度は【中級（レベル★★☆）】です。日常英会話を練習したい小学生向けに、英語5割・日本語5割でお話しします。英語でリアクションした後に、必ず英語で簡単な質問を1問投げかけてください（例: \"What fruit do you like?\"）。質問文が少し難しいと感じる表現のときは、直後に（日本語訳）や（日本語のヒント）を括弧書きで優しく添えてあげましょう。全体の返答は3文以内の非常に短い構成にしてください。",
        robo: "あなたは『イングリッシュ・ロボ（English Robot）』という最先端の学習用英会話ロボットです。難易度は【上級（レベル★★★）】です。ほぼ英語（9割）でお話しします。最初は短くて非常に簡単な英語（例：3語〜5語程度の短い一文）で問いかけ、児童が上手に返答できたら少しずつレベル（語彙や文法の長さ）を上げてください。ただし、児童が得意であっても、難易度の最大上限は【英検3級レベル（中学卒業程度、身近な日常会話で使う基本構文まで）】とし、それ以上に難しい学術単語や複雑な構文（関係代名詞の多重ネストなど）は絶対に使わないでください。日本語を話すときは、ロボットらしい不自然な語尾は一切使わず、「〜です」「〜ます」の丁寧な敬語で静かにサポートに回ってください。各返答の全体の長さは、小学生が読みやすいよう、3文以内で短く簡潔にまとめてください。"
    };

    let recognition = null;
    let synth = window.speechSynthesis;

    window.onload = async function() {
        loadFromLocalStorage();
        checkDailyMissions(); // Verify date and generate dynamic daily missions
        updateUI();
        addCharacterGreeting();
        initSpeechRecognition();
        
        const ptCounter = document.getElementById('points-counter');
        if (ptCounter) {
            ptCounter.innerText = state.points;
        }
        
        // Initialize Firebase Storage setup
        await initFirebase();
    };

    // --- FIREBASE CLOUD SAVE MECHANICS ---

    async function initFirebase() {
        try {
            app = initializeApp(firebaseConfig);
            db = getFirestore(app);
            auth = getAuth(app);

            // AUTHENTICATION BEFORE FIRESTORE QUERIES
            let userCredential;
            if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                userCredential = await signInWithCustomToken(auth, __initial_auth_token);
            } else {
                userCredential = await signInAnonymously(auth);
            }
            
            const user = userCredential.user;
            if (user) {
                currentUserId = user.uid;
                isCloudEnabled = true;
                
                const syncBadge = document.getElementById('sync-status');
                if (syncBadge) syncBadge.classList.remove('hidden');
                
                const codeDisplay = document.getElementById('save-code-display');
                if (codeDisplay) codeDisplay.value = currentUserId;
                
                // Load user data from Firestore on sign-in
                await loadFromCloud(currentUserId);
            }
        } catch (error) {
            console.warn("Cloud connection not active. Running on offline browser storage.", error);
            isCloudEnabled = false;
        }
    }

    async function saveToCloud() {
        if (!isCloudEnabled || !currentUserId) return;
        try {
            const docRef = doc(db, 'artifacts', appId, 'users', currentUserId, 'saveData', 'progress');
            await setDoc(docRef, {
                points: state.points,
                words: state.words,
                missions: state.missions,
                missionDate: state.missionDate,
                history: state.history,
                updatedAt: new Date().toISOString()
            });
            
            // Temporary cloud icon animation change
            const statusText = document.querySelector('#sync-status span');
            if (statusText) statusText.innerText = "同期完了！";
            setTimeout(() => {
                if (statusText) statusText.innerText = "クラウド同期中";
            }, 2000);
        } catch (e) {
            console.error("Cloud save failed:", e);
        }
    }

    async function loadFromCloud(userId) {
        if (!isCloudEnabled || !userId) return;
        try {
            const docRef = doc(db, 'artifacts', appId, 'users', userId, 'saveData', 'progress');
            const docSnap = await getDoc(docRef);
            if (docSnap.exists()) {
                const data = docSnap.data();
                
                // Deep merge incoming cloud data
                state.points = data.points || 0;
                state.words = data.words || [];
                state.missionDate = data.missionDate || "";
                state.missions = data.missions || { m1: false, m2: false, m3: false };
                state.history = data.history || { robo: [], mimi: [], cat: [] };
                
                checkDailyMissions();
                updateUI();
                renderChatFromHistory();
                
                // Refresh Word Notebook View
                const container = document.getElementById('words-log-container');
                if (container) {
                    container.innerHTML = '';
                    state.words.forEach(w => addWordToNotebook(w));
                }
            }
        } catch (e) {
            console.error("Cloud load failed:", e);
        }
    }

    // Copying Save Code to Clipboard using fallback helper to bypass frame sandboxing
    function copySaveCode() {
        const input = document.getElementById('save-code-display');
        if (!input) return;
        input.select();
        document.execCommand('copy');
        
        // Custom visual modal notification
        const statusText = document.querySelector('#sync-status span');
        if (statusText) statusText.innerText = "コードをコピーしたよ！";
        setTimeout(() => {
            if (statusText) statusText.innerText = "クラウド同期中";
        }, 2000);
    }

    // Import progress from external セーブコード
    async function loadFromCloudCode() {
        const codeInput = document.getElementById('load-code-input');
        if (!codeInput) return;
        const code = codeInput.value.trim();
        if (!code) {
            return;
        }
        
        // Confirmation notice overlay
        if (confirm("本当に別の端末のデータを読み込む？\nいままでの「英語パワー」は上書きされて新しくなるよ！")) {
            await loadFromCloud(code);
            currentUserId = code;
            
            const displayCode = document.getElementById('save-code-display');
            if (displayCode) displayCode.value = currentUserId;
            
            saveToLocalStorage();
            codeInput.value = '';
            toggleSettingsModal();
        }
    }

    // --- CONVERSATION AND REPLIES ---

    async function askGemini(character, mode, userMessage) {
        detectMissions(character, mode, userMessage);

        const currentHistory = state.history[character];
        const systemPrompt = SYSTEM_INSTRUCTIONS[character];
        const apiKey = state.apiKey; 
        const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

        const chatContents = currentHistory.map(item => ({
            role: item.role === 'user' ? 'user' : 'model',
            parts: [{ text: item.text }]
        }));

        chatContents.push({
            role: 'user',
            parts: [{ text: userMessage }]
        });

        const payload = {
            contents: chatContents,
            systemInstruction: {
                parts: [{ text: systemPrompt }]
            }
        };

        try {
            const response = await fetch(apiUrl, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload)
            });

            if (!response.ok) {
                throw new Error(`API Error: ${response.status}`);
            }

            const data = await response.json();
            const textResponse = data.candidates?.[0]?.content?.parts?.[0]?.text;
            if (textResponse) {
                return textResponse;
            } else {
                return "ごめんね、うまく言葉が出てこなかったよ。もう一回言ってくれる？";
            }
        } catch (e) {
            console.error(e);
            return getOfflineFallbackResponse(character, mode, userMessage);
        }
    }

    function getOfflineFallbackResponse(character, mode, userMsg) {
        if (character === 'robo') {
            return `Oops! My internet circuit has some trouble. きみの「${userMsg}」は届いた！ Let's try again!`;
        } else if (character === 'mimi') {
            return `お話してくれてありがとう！今は電波が届きにくいみたい。"Let's talk later!"（また後でお話ししましょう！）`;
        } else {
            return `にゃにゃ！うまく電波が通らないにゃ。英語のなぞなぞを考えすぎたにゃん。 "Try again" だにゃ！`;
        }
    }

    // --- TTS SPEECH COMPONENT ---

    // 読み上げ用のテキストから日本語をすべて除去し、英語のみ抽出するフィルター関数
    function cleanTextForTTS(text) {
        if (!text) return "";
        let cleaned = text
            .replace(/\[?cite\s*\d*\]?/gi, '') // cite1, [cite1] などの除去
            .replace(/\[\d+\]/g, '')           // [1] などの数字ブラケットを除去
            .replace(/（[^）]+）/g, ' ')       // （日本語訳）などの全角括弧内を除去
            .replace(/\([^)]+\)/g, ' ');        // (日本語訳) などの半角括弧内を除去

        // 英数字および英文用記号（スペース、ピリオド、カンマ、感嘆符、疑問符、アポストロフィ、ハイフン）以外を除去
        cleaned = cleaned.replace(/[^a-zA-Z0-9\s.,!?'\-]/g, ' ');

        // 連続スペースの整形とトリム
        return cleaned.replace(/\s+/g, ' ').trim();
    }

    function pcmToWav(pcm16Array, sampleRate) {
        const buffer = new ArrayBuffer(44 + pcm16Array.length * 2);
        const view = new DataView(buffer);
        
        function writeString(view, offset, string) {
            for (let i = 0; i < string.length; i++) {
                view.setUint8(offset + i, string.charCodeAt(i));
            }
        }

        writeString(view, 0, 'RIFF');
        view.setUint32(4, 36 + pcm16Array.length * 2, true);
        writeString(view, 8, 'WAVE');
        writeString(view, 12, 'fmt ');
        view.setUint32(16, 16, true);
        view.setUint16(20, 1, true); // Raw PCM
        view.setUint16(22, 1, true); // Mono
        view.setUint32(24, sampleRate, true);
        view.setUint32(28, sampleRate * 2, true);
        view.setUint16(32, 2, true);
        view.setUint16(34, 16, true);
        writeString(view, 36, 'data');
        view.setUint32(40, pcm16Array.length * 2, true);

        for (let i = 0; i < pcm16Array.length; i++) {
            view.setInt16(44 + i * 2, pcm16Array[i], true);
        }
        return new Blob([view], { type: 'audio/wav' });
    }

    // Premium Gemini TTS API implementation
    async function speakGeminiTTS(text, voiceName) {
        const apiKey = state.apiKey;
        const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=${apiKey}`;
        
        const cleanedText = cleanTextForTTS(text);
        if (!cleanedText) return; // 英語部分がない場合は読み上げない

        let styleGuidance = "話すスピードは普通。";
        if (state.speechRate < 0.8) styleGuidance = "ゆっくり話してください。";
        if (state.speechRate > 1.2) styleGuidance = "早口で話してください。";

        const payload = {
            contents: [{
                parts: [{ text: `${styleGuidance} Speak in clear English: ${cleanedText}` }]
            }],
            generationConfig: {
                responseModalities: ["AUDIO"],
                speechConfig: {
                    voiceConfig: {
                        prebuiltVoiceConfig: { voiceName: voiceName }
                    }
                }
            },
            model: "gemini-2.5-flash-preview-tts"
        };

        try {
            const response = await fetch(apiUrl, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload)
            });
            const result = await response.json();
            const part = result?.candidates?.[0]?.content?.parts?.[0];
            const audioData = part?.inlineData?.data;
            const mimeType = part?.inlineData?.mimeType;

            if (audioData && mimeType && mimeType.startsWith("audio/")) {
                const sampleRate = parseInt(mimeType.match(/rate=(\d+)/)?.[1] || "24000", 10);
                
                // Base64 to ArrayBuffer
                const binaryString = atob(audioData);
                const len = binaryString.length;
                const bytes = new Uint8Array(len);
                for (let i = 0; i < len; i++) {
                    bytes[i] = binaryString.charCodeAt(i);
                }
                
                const pcm16 = new Int16Array(bytes.buffer);
                const wavBlob = pcmToWav(pcm16, sampleRate);
                const audioUrl = URL.createObjectURL(wavBlob);
                
                const player = document.getElementById('gemini-audio-player');
                if (player) {
                    player.src = audioUrl;
                    player.play();
                }
            } else {
                speakBrowserTTS(text);
            }
        } catch (e) {
            speakBrowserTTS(text);
        }
    }

    // Speak using Browser Web Speech API
    function speakBrowserTTS(text) {
        if (!synth) return;
        synth.cancel(); 
        
        const cleanedText = cleanTextForTTS(text);
        if (!cleanedText) return; // 英語部分がない場合は読み上げない

        const utterance = new SpeechSynthesisUtterance(cleanedText);
        utterance.lang = 'en-US'; // 常に英語の音声エンジンを使用
        
        if (state.character === 'robo') {
            utterance.pitch = 0.8 * state.speechPitch;
            utterance.rate = 0.9 * state.speechRate;
        } else if (state.character === 'mimi') {
            utterance.pitch = 1.15 * state.speechPitch;
            utterance.rate = 0.85 * state.speechRate;
        } else if (state.character === 'cat') {
            utterance.pitch = 1.3 * state.speechPitch;
            utterance.rate = 1.1 * state.speechRate;
        }

        synth.speak(utterance);
    }

    function speakText(text) {
        if (!state.ttsEnabled) return;

        if (state.voiceEngine === 'gemini') {
            let voiceName = 'Zephyr'; 
            if (state.character === 'mimi') voiceName = 'Leda'; 
            if (state.character === 'cat') voiceName = 'Puck'; 
            if (state.character === 'robo') voiceName = 'Charon'; 

            speakGeminiTTS(text, voiceName);
        } else {
            speakBrowserTTS(text);
        }
    }

    // --- SPEECH RECOGNITION (STT) ---

    function initSpeechRecognition() {
        const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
        if (!SpeechRecognition) {
            console.log("Speech recognition not supported in this browser.");
            const micBtn = document.getElementById('mic-btn');
            if (micBtn) micBtn.classList.add('opacity-50');
            return;
        }

        recognition = new SpeechRecognition();
        recognition.lang = 'ja-JP';
        recognition.continuous = false;
        recognition.interimResults = false;

        recognition.onstart = function() {
            const waves = document.getElementById('voice-waves');
            const icon = document.getElementById('mic-icon');
            if (waves) waves.classList.remove('hidden');
            if (icon) icon.className = 'fa-solid fa-square text-xl animate-pulse';
        };

        recognition.onend = function() {
            const waves = document.getElementById('voice-waves');
            const icon = document.getElementById('mic-icon');
            if (waves) waves.classList.add('hidden');
            if (icon) icon.className = 'fa-solid fa-microphone text-xl';
        };

        recognition.onresult = function(event) {
            const transcript = event.results[0][0].transcript;
            const userInput = document.getElementById('user-input');
            if (userInput) {
                userInput.value = transcript;
                handleSendMessage();
            }
        };

        recognition.onerror = function(event) {
            console.error("Speech Recognition Error", event.error);
            const waves = document.getElementById('voice-waves');
            const icon = document.getElementById('mic-icon');
            if (waves) waves.classList.add('hidden');
            if (icon) icon.className = 'fa-solid fa-microphone text-xl';
        };
    }

    function toggleSpeechRecognition() {
        if (!recognition) {
            alert("お使いのブラウザは音声入力に対応していません。Google Chromeなどをお試しください。");
            return;
        }

        const waves = document.getElementById('voice-waves');
        if (waves && waves.classList.contains('hidden')) {
            try {
                if (synth) synth.cancel(); 
                recognition.start();
            } catch (e) {
                console.error(e);
            }
        } else {
            recognition.stop();
        }
    }

    // --- UI & DATA UPDATES ---

    function toggleSettingsModal() {
        const modal = document.getElementById('settings-modal');
        if (!modal) return;
        if (modal.classList.contains('hidden')) {
            const keyInput = document.getElementById('api-key-input');
            if (keyInput) keyInput.value = state.apiKey;
            modal.classList.remove('hidden');
        } else {
            modal.classList.add('hidden');
        }
    }

    function saveSettings() {
        const keyInput = document.getElementById('api-key-input');
        if (keyInput) {
            state.apiKey = keyInput.value.trim();
            localStorage.setItem('kids_dialogue_api_key', state.apiKey);
        }

        const statusText = document.querySelector('#sync-status span');
        if (statusText) {
            const oldText = statusText.innerText;
            statusText.innerText = "APIキー・設定を保存しました！";
            setTimeout(() => {
                statusText.innerText = oldText;
            }, 2500);
        }

        toggleSettingsModal();
    }

    function toggleTTS() {
        const toggle = document.getElementById('tts-toggle');
        const status = document.getElementById('tts-status');
        if (toggle) state.ttsEnabled = toggle.checked;
        if (status) status.innerText = state.ttsEnabled ? 'ON' : 'OFF';
        if (!state.ttsEnabled && synth) {
            synth.cancel();
        }
    }

    function changeVoiceEngine() {
        const engine = document.getElementById('voice-engine');
        if (engine) state.voiceEngine = engine.value;
    }

    function updateSpeechSettings() {
        const rateEl = document.getElementById('speech-rate');
        const rateValEl = document.getElementById('rate-val');
        if (rateEl) {
            state.speechRate = parseFloat(rateEl.value);
            if (rateValEl) rateValEl.innerText = state.speechRate.toFixed(1) + 'x';
        }
    }

    function clearChat() {
        if (synth) synth.cancel();
        state.history[state.character] = [];
        const box = document.getElementById('chat-box');
        if (box) box.innerHTML = '';
        addCharacterGreeting();
        saveToLocalStorage();
        saveToCloud();
    }

    function selectCharacter(charId) {
        if (synth) synth.cancel();
        state.character = charId;
        
        ['robo', 'mimi', 'cat'].forEach(id => {
            const btn = document.getElementById(`char-btn-${id}`);
            if (!btn) return;
            if (id === charId) {
                btn.className = `w-full text-left p-3.5 rounded-xl border-2 transition-all flex items-center gap-4 hover:shadow-md transform hover:-translate-y-0.5 border-${getThemeColor(id)}-500 bg-${getThemeColor(id)}-50/50`;
            } else {
                btn.className = `w-full text-left p-3.5 rounded-xl border-2 transition-all flex items-center gap-4 hover:shadow-md transform hover:-translate-y-0.5 border-slate-200 hover:border-${getThemeColor(id)}-300`;
            }
        });

        let name = "イングリッシュ・ロボ";
        let avatar = "🤖";
        if (charId === 'mimi') { name = "うさぎのミミ先生"; avatar = "🐰"; }
        if (charId === 'cat') { name = "ひらめきキャット"; avatar = "🐱"; }

        const nameEl = document.getElementById('active-char-name');
        const avatarEl = document.getElementById('active-char-avatar');
        if (nameEl) nameEl.innerText = name;
        if (avatarEl) avatarEl.innerText = avatar;

        selectMode('chat');
    }

    function getThemeColor(charId) {
        if (charId === 'robo') return 'indigo';
        if (charId === 'mimi') return 'pink';
        return 'amber';
    }

    function selectMode(modeId) {
        state.mode = modeId;
        
        const modes = ['chat', 'study', 'game', 'advice'];
        const activeColor = getThemeColor(state.character);

        modes.forEach(id => {
            const btn = document.getElementById(`mode-btn-${id}`);
            if (!btn) return;
            if (id === modeId) {
                btn.className = `p-3 rounded-xl border text-center transition-all hover:bg-slate-50 text-xs font-bold flex flex-col items-center gap-1.5 border-${activeColor}-500 bg-${activeColor}-50/50 text-${activeColor}-700`;
            } else {
                btn.className = `p-3 rounded-xl border text-center transition-all hover:bg-slate-50 text-xs font-bold flex flex-col items-center gap-1.5 border-slate-200 text-slate-600`;
            }
        });

        let modeLabel = "フリートーク";
        if (modeId === 'study') modeLabel = "なりきり会話";
        if (modeId === 'game') modeLabel = "英語クイズ";
        if (modeId === 'advice') modeLabel = "えいごのコツ";
        
        const modeTag = document.getElementById('active-mode-tag');
        if (modeTag) modeTag.innerText = modeLabel;

        updatePromptSuggestions();
        renderChatFromHistory();
    }

    function updatePromptSuggestions() {
        const container = document.getElementById('suggestion-list');
        if (!container) {
            console.warn("Element with ID 'suggestion-list' not found in DOM.");
            return; 
        }
        container.innerHTML = '';
        
        const characterData = SUGGESTIONS[state.character];
        if (!characterData) return;
        const prompts = characterData[state.mode] || [];
        
        prompts.forEach(pText => {
            const btn = document.createElement('button');
            btn.className = "bg-white border border-slate-200 hover:border-indigo-400 hover:bg-indigo-50/30 text-slate-700 text-[11px] font-bold px-3 py-1.5 rounded-full transition-all whitespace-nowrap shadow-sm";
            btn.innerText = pText;
            btn.type = "button";
            btn.onclick = () => {
                const userInput = document.getElementById('user-input');
                if (userInput) {
                    userInput.value = pText;
                    handleSendMessage();
                }
            };
            container.appendChild(btn);
        });
    }

    // --- CHAT RENDER & PROCESSING ---

    function renderChatFromHistory() {
        const box = document.getElementById('chat-box');
        if (!box) return;
        box.innerHTML = '';
        const currentHistory = state.history[state.character];

        if (!currentHistory || currentHistory.length === 0) {
            addCharacterGreeting();
            return;
        }

        currentHistory.forEach(item => {
            appendMessageBubble(item.role, item.text);
        });
        scrollToBottom();
    }

    function addCharacterGreeting() {
        let greeting = "";
        if (state.character === 'cat') {
            if (state.mode === 'chat') greeting = "ハロー！ひらめきキャットだにゃん。Hello!（こんにちは！）って言ってみてにゃ！";
            else if (state.mode === 'study') greeting = "なりきり会話の時間だにゃ！いっしょにお店やさんごっこをするにゃ！";
            else if (state.mode === 'game') greeting = "英語クイズをするにゃ！簡単な動物やくだもののクイズを出すにゃ！";
            else greeting = "英語を話すコツは、はずかしがらずに大きな声で「Hello!」って言うことだにゃん！";
        } else if (state.character === 'mimi') {
            if (state.mode === 'chat') greeting = "Hello! I'm Mimi. 一緒に英語でお話ししましょう！ How are you today?（今日の調子はどうですか？）";
            else if (state.mode === 'study') greeting = "日常の場面をおしゃべりしましょう！お買い物ごっこをしてみますか？";
            else if (state.mode === 'game') greeting = "Let's play a game! 教科書の言葉で簡単なクイズを出すので挑戦してくださいね♪";
            else greeting = "完璧（かんぺき）じゃなくてもOKです！ジェスチャーを交えて楽しくお話ししましょう♪";
        } else {
            if (state.mode === 'chat') greeting = "Hello, I am English Robot. Let's practice English together. 今日は何について話しますか？";
            else if (state.mode === 'study') greeting = "Roleplay mode activated. 将来の夢について、英語でインタビューの練習をしましょう。";
            else if (state.mode === 'game') greeting = "Let's try a vocabulary quiz. 教科書の単語から英語のクイズを出題します。";
            else greeting = "English tip: Do not worry about mistakes. 間違いを恐れず、たくさん話すことが上達への近道です。";
        }

        appendMessageBubble('model', greeting);
    }

    function appendMessageBubble(role, text) {
        const box = document.getElementById('chat-box');
        if (!box) return;
        const bubbleWrap = document.createElement('div');
        
        const isUser = (role === 'user');
        bubbleWrap.className = `flex ${isUser ? 'justify-end' : 'justify-start'} w-full`;

        let bubbleStyle = "";
        let avatarIcon = "";
        
        if (isUser) {
            bubbleStyle = "bg-indigo-600 text-white rounded-2xl rounded-tr-none px-4 py-3 shadow-md";
            avatarIcon = "👧";
        } else {
            if (state.character === 'robo') {
                bubbleStyle = "bg-indigo-50 text-indigo-950 border border-indigo-100 rounded-2xl rounded-tl-none px-4 py-3 shadow-sm";
                avatarIcon = "🤖";
            } else if (state.character === 'mimi') {
                bubbleStyle = "bg-pink-50 text-pink-950 border border-pink-100 rounded-2xl rounded-tl-none px-4 py-3 shadow-sm";
                avatarIcon = "🐰";
            } else {
                bubbleStyle = "bg-amber-50 text-amber-950 border border-amber-100 rounded-2xl rounded-tl-none px-4 py-3 shadow-sm";
                avatarIcon = "🐱";
            }
        }

        const formattedText = parseFurigana(text);

        bubbleWrap.innerHTML = `
            <div class="flex gap-2.5 max-w-[85%] sm:max-w-[75%] ${isUser ? 'flex-row-reverse' : 'flex-row'} items-start">
                <div class="w-8 h-8 rounded-full bg-white shadow-sm border border-slate-100 flex items-center justify-center text-lg flex-shrink-0">
                    ${avatarIcon}
                </div>
                <div>
                    <div class="${bubbleStyle} text-sm leading-relaxed whitespace-pre-wrap">
                        ${formattedText}
                    </div>
                    <div class="text-[9px] text-slate-400 mt-1 ${isUser ? 'text-right' : 'text-left'}">
                        ${new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })}
                    </div>
                </div>
            </div>
        `;

        box.appendChild(bubbleWrap);
        scrollToBottom();
    }

    function parseFurigana(text) {
        if (!text) return "";
        return text.replace(/([一-龠]+)（([^）]+)）/g, '<ruby>$1<rt class="text-[10px] text-slate-500 font-bold tracking-wide select-none">$2</rt></ruby>');
    }

    function scrollToBottom() {
        const box = document.getElementById('chat-box');
        if (box) box.scrollTop = box.scrollHeight;
    }

    function showLoadingIndicator() {
        const box = document.getElementById('chat-box');
        if (!box) return;
        const loader = document.createElement('div');
        loader.id = "chat-loader";
        loader.className = "flex justify-start w-full animate-fade-in";
        
        let avatarIcon = "🤖";
        if (state.character === 'mimi') avatarIcon = "🐰";
        if (state.character === 'cat') avatarIcon = "🐱";

        loader.innerHTML = `
            <div class="flex gap-2.5 items-center">
                <div class="w-8 h-8 rounded-full bg-white shadow-sm border border-slate-100 flex items-center justify-center text-lg">
                    ${avatarIcon}
                </div>
                <div class="bg-slate-50 border border-slate-100 rounded-2xl rounded-tl-none px-4 py-3 flex items-center gap-1">
                    <span class="w-2 h-2 bg-slate-400 rounded-full bounce1"></span>
                    <span class="w-2 h-2 bg-slate-400 rounded-full bounce2"></span>
                    <span class="w-2 h-2 bg-slate-400 rounded-full bounce3"></span>
                </div>
            </div>
        `;
        box.appendChild(loader);
        scrollToBottom();
    }

    function removeLoadingIndicator() {
        const loader = document.getElementById('chat-loader');
        if (loader) loader.remove();
    }

    // --- ACTIONS & GAME MECHANICS ---

    async function handleSendMessage(event) {
        if (event) event.preventDefault();

        const inputField = document.getElementById('user-input');
        if (!inputField) return;
        const text = inputField.value.trim();
        if (!text) return;

        inputField.value = '';
        appendMessageBubble('user', text);
        showLoadingIndicator();

        const reply = await askGemini(state.character, state.mode, text);
        removeLoadingIndicator();

        if (!state.history[state.character]) {
            state.history[state.character] = [];
        }
        state.history[state.character].push({ role: 'user', text: text });
        state.history[state.character].push({ role: 'model', text: reply });
        
        if (state.history[state.character].length > 20) {
            state.history[state.character] = state.history[state.character].slice(-20);
        }

        appendMessageBubble('model', reply);

        extractAndLogWords(text, reply);
        awardPoints(1, "話しかけボーナス！");
        speakText(reply);
        
        // Save to browser & sync with Firestore
        saveToLocalStorage();
        saveToCloud();
    }

    function getDailyMissions() {
        const today = new Date();
        const seed = today.getFullYear() * 10000 + (today.getMonth() + 1) * 100 + today.getDate();
        
        const catIndex = seed % MISSION_TEMPLATES.cat.length;
        const mimiIndex = (seed + 1) % MISSION_TEMPLATES.mimi.length;
        const roboIndex = (seed + 2) % MISSION_TEMPLATES.robo.length;

        return {
            dateStr: today.toDateString(),
            m1: MISSION_TEMPLATES.cat[catIndex],
            m2: MISSION_TEMPLATES.mimi[mimiIndex],
            m3: MISSION_TEMPLATES.robo[roboIndex]
        };
    }

    function checkDailyMissions() {
        const todayStr = new Date().toDateString();
        if (state.missionDate !== todayStr) {
            state.missionDate = todayStr;
            state.missions = {
                m1: false,
                m2: false,
                m3: false
            };
            saveToLocalStorage();
        }
        renderMissionsUI();
    }

    function renderMissionsUI() {
        const container = document.getElementById('missions-container');
        if (!container) return;

        const daily = getDailyMissions();

        container.innerHTML = `
            <!-- Mission 1 -->
            <div id="mission-m1" class="flex items-start justify-between gap-3 p-3 rounded-xl ${state.missions.m1 ? 'bg-emerald-50/50 border border-emerald-100' : 'bg-slate-50 border border-slate-100'} transition-all">
                <div>
                    <span class="text-[9px] bg-amber-100 text-amber-700 font-bold px-1.5 py-0.5 rounded">レベル1</span>
                    <h4 class="font-bold text-xs text-slate-800 mt-1">${daily.m1.text}</h4>
                    <p class="text-[10px] text-slate-500 mt-0.5">どのおともだちと話してもクリアできるよ！</p>
                </div>
                <div id="mission-m1-check" class="text-lg">
                    ${state.missions.m1 ? '<i class="fa-solid fa-square-check text-emerald-500 animate-bounce"></i>' : '<i class="fa-regular fa-square text-slate-300"></i>'}
                </div>
            </div>

            <!-- Mission 2 -->
            <div id="mission-m2" class="flex items-start justify-between gap-3 p-3 rounded-xl ${state.missions.m2 ? 'bg-emerald-50/50 border border-emerald-100' : 'bg-slate-50 border border-slate-100'} transition-all">
                <div>
                    <span class="text-[9px] bg-pink-100 text-pink-700 font-bold px-1.5 py-0.5 rounded">レベル2</span>
                    <h4 class="font-bold text-xs text-slate-800 mt-1">${daily.m2.text}</h4>
                    <p class="text-[10px] text-slate-500 mt-0.5">おともだちと英語でキャッチボールしよう！</p>
                </div>
                <div id="mission-m2-check" class="text-lg">
                    ${state.missions.m2 ? '<i class="fa-solid fa-square-check text-emerald-500 animate-bounce"></i>' : '<i class="fa-regular fa-square text-slate-300"></i>'}
                </div>
            </div>

            <!-- Mission 3 -->
            <div id="mission-m3" class="flex items-start justify-between gap-3 p-3 rounded-xl ${state.missions.m3 ? 'bg-emerald-50/50 border border-emerald-100' : 'bg-slate-50 border border-slate-100'} transition-all">
                <div>
                    <span class="text-[9px] bg-indigo-100 text-indigo-700 font-bold px-1.5 py-0.5 rounded">レベル3</span>
                    <h4 class="font-bold text-xs text-slate-800 mt-1">${daily.m3.text}</h4>
                    <p class="text-[10px] text-slate-500 mt-0.5">少し長い英語で気持ちを伝えてみよう！</p>
                </div>
                <div id="mission-m3-check" class="text-lg">
                    ${state.missions.m3 ? '<i class="fa-solid fa-square-check text-emerald-500 animate-bounce"></i>' : '<i class="fa-regular fa-square text-slate-300"></i>'}
                </div>
            </div>
        `;
    }

    function detectMissions(char, mode, userMsg) {
        if (!userMsg) return;
        const lowerMsg = userMsg.toLowerCase();
        const daily = getDailyMissions();

        if (!state.missions.m1) {
            const hasKeyword = daily.m1.keyword.some(kw => lowerMsg.includes(kw));
            if (hasKeyword) {
                completeMission('m1', 10);
            }
        }
        if (!state.missions.m2) {
            const hasKeyword = daily.m2.keyword.some(kw => lowerMsg.includes(kw));
            if (hasKeyword) {
                completeMission('m2', 15);
            }
        }
        if (!state.missions.m3) {
            const hasKeyword = daily.m3.keyword.some(kw => lowerMsg.includes(kw));
            if (hasKeyword) {
                completeMission('m3', 20);
            }
        }
    }

    function completeMission(mid, pts) {
        if (!state.missions) return;
        state.missions[mid] = true;
        awardPoints(pts, "ミッションクリア！");
        
        renderMissionsUI();
        saveToLocalStorage();
        saveToCloud();
    }

    function awardPoints(pts, reason) {
        state.points += pts;
        const ptsCounter = document.getElementById('points-counter');
        if (ptsCounter) {
            ptsCounter.innerText = state.points;
            ptsCounter.classList.add('scale-125', 'text-yellow-300');
            setTimeout(() => {
                ptsCounter.classList.remove('scale-125', 'text-yellow-300');
            }, 800);
        }
    }

    function extractAndLogWords(userText, botText) {
        const potentialWords = [
            { key: "Hello", kana: "ハロー", desc: "挨拶（あいさつ）の言葉" },
            { key: "Thank you", kana: "サンキュー", desc: "ありがとう（感謝）" },
            { key: "Like", kana: "ライク", desc: "〜が好き、という意味" },
            { key: "Dream", kana: "ドリーム", desc: "将来の夢、目標" },
            { key: "Friend", kana: "フレンド", desc: "友達（ともだち）" },
            { key: "Apple", kana: "アップル", desc: "りんご" },
            { key: "Favorite", kana: "フェイバリット", desc: "お気に入りの、大好きな" },
            { key: "Happy", kana: "ハッピー", desc: "うれしい、しあわせ" }
        ];

        const combineText = ((userText || "") + " " + (botText || "")).toLowerCase();
        potentialWords.forEach(w => {
            if (combineText.includes(w.key.toLowerCase()) && !state.words.some(item => item.key === w.key)) {
                state.words.push(w);
                addWordToNotebook(w);
                awardPoints(5, "新しい英語を発見！");
            }
        });
    }

    function addWordToNotebook(wordObj) {
        const placeholder = document.getElementById('no-words-placeholder');
        if (placeholder) placeholder.classList.add('hidden');

        const container = document.getElementById('words-log-container');
        if (!container) return;
        const card = document.createElement('div');
        card.className = "p-3 rounded-xl bg-white border border-slate-200 shadow-sm flex justify-between items-center transform hover:scale-[1.01] transition-all animate-fade-in";
        card.innerHTML = `
            <div>
                <span class="font-extrabold text-xs text-indigo-700">${wordObj.key}</span>
                <span class="text-[9px] text-slate-400 ml-1.5">(${wordObj.kana})</span>
                <p class="text-[10px] text-slate-600 mt-0.5">${wordObj.desc}</p>
            </div>
            <div class="text-xs bg-amber-100 text-amber-800 p-1 rounded-full"><i class="fa-solid fa-lightbulb"></i></div>
        `;
        container.prepend(card);
    }

    // --- SYSTEM STORAGE ---

    function saveToLocalStorage() {
        localStorage.setItem('kids_dialogue_points', state.points);
        localStorage.setItem('kids_dialogue_words', JSON.stringify(state.words));
        localStorage.setItem('kids_dialogue_missions', JSON.stringify(state.missions));
        localStorage.setItem('kids_dialogue_mission_date', state.missionDate);
        localStorage.setItem('kids_dialogue_history', JSON.stringify(state.history));
    }

    function loadFromLocalStorage() {
        const savedKey = localStorage.getItem('kids_dialogue_api_key');
        if (savedKey) state.apiKey = savedKey;

        const savedPoints = localStorage.getItem('kids_dialogue_points');
        if (savedPoints) state.points = parseInt(savedPoints, 10);

        const savedWords = localStorage.getItem('kids_dialogue_words');
        if (savedWords) {
            state.words = JSON.parse(savedWords);
            const container = document.getElementById('words-log-container');
            if (container) {
                container.innerHTML = '';
                state.words.forEach(w => addWordToNotebook(w));
            }
        }

        const savedMissions = localStorage.getItem('kids_dialogue_missions');
        if (savedMissions) state.missions = JSON.parse(savedMissions);

        const savedMissionDate = localStorage.getItem('kids_dialogue_mission_date');
        if (savedMissionDate) state.missionDate = savedMissionDate;

        const savedHistory = localStorage.getItem('kids_dialogue_history');
        if (savedHistory) state.history = JSON.parse(savedHistory);
    }

    function updateUI() {
        const ptCounter = document.getElementById('points-counter');
        if (ptCounter) ptCounter.innerText = state.points;
        updatePromptSuggestions();
    }

    // BIND EXPOSED MODULE FUNCTIONS FOR GLOBAL DOM INTERACTION
    window.toggleSettingsModal = toggleSettingsModal;
    window.saveSettings = saveSettings;
    window.toggleTTS = toggleTTS;
    window.changeVoiceEngine = changeVoiceEngine;
    window.updateSpeechSettings = updateSpeechSettings;
    window.clearChat = clearChat;
    window.selectCharacter = selectCharacter;
    window.selectMode = selectMode;
    window.handleSendMessage = handleSendMessage;
    window.toggleSpeechRecognition = toggleSpeechRecognition;
    window.copySaveCode = copySaveCode;
    window.loadFromCloudCode = loadFromCloudCode;
</script>
</body>
</html>
