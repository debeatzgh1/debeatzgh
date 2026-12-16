Debeatzgh Ultimate Ecosystem
    <style>
        :root {
            --yt-red: #FF0000;
            --spotify-green: #1DB954;
            --cyber-cyan: #00f2ff;
            --deep-pink: #FF1493;
            --bg-dark: #0d1117;
            --glass: rgba(15, 15, 15, 0.9);
        }

        body { 
            margin: 0; 
            font-family: 'Inter', system-ui, -apple-system, sans-serif; 
            background: var(--bg-dark); 
            color: white;
            overflow-x: hidden;
        }

        /* --- GLOBAL TOP BANNER SYSTEM --- */
        .master-banner-container {
            position: fixed;
            top: 15px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 10000;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
        }

        .floating-banner {
            width: 350px;
            height: 42px;
            background: var(--glass);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 50px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 6px 0 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
            transition: 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        /* --- THEMES --- */
        .banner-productivity { border-color: var(--deep-pink); box-shadow: 0 0 15px rgba(255, 20, 147, 0.3); }
        .banner-entertainment { border-color: var(--yt-red); box-shadow: 0 0 15px rgba(255, 0, 0, 0.3); }
        .banner-ui { border-color: var(--cyber-cyan); box-shadow: 0 0 15px rgba(0, 242, 255, 0.3); }

        .banner-text-slider {
            flex: 1;
            height: 20px;
            overflow: hidden;
            margin-right: 10px;
        }

        .slide-inner {
            display: flex;
            flex-direction: column;
            animation: verticalSlide 6s infinite;
        }

        .slide-inner span {
            height: 20px;
            font-size: 0.75rem;
            font-weight: 700;
            display: flex;
            align-items: center;
            gap: 8px;
            white-space: nowrap;
        }

        @keyframes verticalSlide {
            0%, 25% { transform: translateY(0); }
            33%, 58% { transform: translateY(-20px); }
            66%, 91% { transform: translateY(-40px); }
            100% { transform: translateY(0); }
        }

        /* --- BUTTONS --- */
        .action-btn {
            padding: 8px 18px;
            border-radius: 50px;
            border: none;
            color: white;
            font-weight: 700;
            font-size: 0.7rem;
            cursor: pointer;
            text-transform: uppercase;
        }

        /* --- IFRAME OVERLAY --- */
        #master-overlay {
            position: fixed;
            inset: 0;
            background: rgba(0,0,0,0.97);
            z-index: 20000;
            display: none;
            flex-direction: column;
        }

        .overlay-header {
            height: 60px;
            padding: 0 20px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: #111;
            border-bottom: 2px solid #333;
        }

        #master-frame { width: 100%; flex-grow: 1; border: none; background: white; }

        /* --- SMART TOGGLE DOCK --- */
        .mode-dock {
            position: fixed;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: var(--glass);
            padding: 8px;
            border-radius: 20px;
            display: flex;
            gap: 10px;
            border: 1px solid rgba(255,255,255,0.1);
            z-index: 9999;
        }

        .dock-dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            cursor: pointer;
            transition: 0.3s;
        }

        .dot-pink { background: var(--deep-pink); }
        .dot-red { background: var(--yt-red); }
        .dot-cyan { background: var(--cyber-cyan); }
        .dock-dot:hover { transform: scale(1.4); }

    </style>



    <div class="master-banner-container">
        
        <div id="banner-prod" class="floating-banner banner-productivity">
            <div class="banner-text-slider">
                <div class="slide-inner">
                    <span style="color: var(--deep-pink);">🚀 Lifestyle Productivity</span>
                    <span style="color: var(--deep-pink);">💡 Tools & Ideas</span>
                    <span style="color: var(--deep-pink);">📈 All in one place!</span>
                </div>
            </div>
            <button class="action-btn" style="background: var(--deep-pink);" onclick="launch('https://debeatzgh.wordpress.com/paid-partnership-programs/', 'Productivity Hub')">Open Hub</button>
        </div>

        <div id="banner-ent" class="floating-banner banner-entertainment" style="display: none;">
            <div class="banner-text-slider">
                <div class="slide-inner">
                    <span style="color: var(--yt-red);">🎬 Productivity tools And Ai hub</span>
                    <span style="color: var(--yt-red);">🎵 Stream Playlists</span>
                    <span style="color: var(--yt-red);">🔴 Live Updates</span>
                </div>
            </div>
            <button class="action-btn" style="background: var(--yt-red);" onclick="launch('https://debeatzgh.wordpress.com/paid-partnership-programs/', 'productivity hub')">Watch</button>
        </div>

        <div id="banner-ui" class="floating-banner banner-ui" style="display: none;">
            <div class="banner-text-slider">
                <div class="slide-inner">
                    <span style="color: var(--cyber-cyan);">🖥️ Browse UI & Interfaces</span>
                    <span style="color: var(--cyber-cyan);">🎨 Modern Styling</span>
                    <span style="color: var(--cyber-cyan);">📂 Design Systems</span>
                </div>
            </div>
            <button class="action-btn" style="background: var(--cyber-cyan); color: #000;" onclick="launch('https://debeatzgh1.github.io/me-/', 'UI Portfolio')">Explore</button>
        </div>

    </div>

    <div id="master-overlay">
        <div class="overlay-header" id="overlay-header-bar">
            <span id="overlay-title" style="font-weight: bold; text-transform: uppercase; font-size: 0.8rem;">Resource View</span>
            <div style="display:flex; gap: 10px;">
                <button onclick="closeOverlay()" style="background: #444; color: white; border: none; padding: 6px 15px; border-radius: 4px; cursor: pointer;">Close</button>
            </div>
        </div>
        <iframe id="master-frame" src=""></iframe>
    </div>

    <div class="mode-dock">
        <div class="dock-dot dot-pink" title="Productivity Mode" onclick="switchMode('prod')"></div>
        <div class="dock-dot dot-red" title="Entertainment Mode" onclick="switchMode('ent')"></div>
        <div class="dock-dot dot-cyan" title="UI/UX Mode" onclick="switchMode('ui')"></div>
    </div>

    <script>
        const banners = {
            prod: document.getElementById('banner-prod'),
            ent: document.getElementById('banner-ent'),
            ui: document.getElementById('banner-ui')
        };

        const overlay = document.getElementById('master-overlay');
        const frame = document.getElementById('master-frame');
        const header = document.getElementById('overlay-header-bar');

        // Switch Banner Modes
        function switchMode(mode) {
            Object.values(banners).forEach(b => b.style.display = 'none');
            banners[mode].style.display = 'flex';
            // Save preference
            localStorage.setItem('master-mode', mode);
        }

        // Launch Iframe
        function launch(url, title) {
            document.getElementById('overlay-title').innerText = title;
            frame.src = url;
            overlay.style.display = 'flex';
            document.body.style.overflow = 'hidden';

            // Change header color based on active mode
            const activeMode = localStorage.getItem('master-mode');
            const colors = { prod: '#FF1493', ent: '#FF0000', ui: '#00f2ff' };
            header.style.borderBottomColor = colors[activeMode];
        }

        function closeOverlay() {
            overlay.style.display = 'none';
            frame.src = '';
            document.body.style.overflow = 'auto';
        }

        // Load saved mode or default to prod
        window.onload = () => {
            const saved = localStorage.getItem('master-mode') || 'prod';
            switchMode(saved);
        };
    </script>


<!-- DeBeatzGH Live Workspace Embed Component -->
<div class="dbz-embed-container" style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; margin: 20px auto; max-width: 1000px; border-radius: 16px; overflow: hidden; box-shadow: 0 10px 30px rgba(0,0,0,0.08); border: 1px solid #e2e8f0; background: #ffffff;">
    
    <!-- Control Header -->
    <div style="background: #f8fafc; padding: 12px 20px; border-b: 1px solid #e2e8f0; display: flex; justify-content: space-between; items-center: center; flex-wrap: wrap; gap: 10px;">
        <div style="display: flex; items-center: center; gap: 8px;">
            <span style="width: 10px; height: 10px; border-radius: 50%; background: #ef4444; display: inline-block;"></span>
            <span style="width: 10px; height: 10px; border-radius: 50%; background: #eab308; display: inline-block;"></span>
            <span style="width: 10px; height: 10px; border-radius: 50%; background: #22c55e; display: inline-block;"></span>
            <span style="font-size: 13px; font-weight: 600; color: #475569; margin-left: 10px;">Workspace Viewport | </span>
        </div>
        <div>
            <a href="https://debeatzgh.wordpress.com/?page_id=1511" target="_blank" style="font-size: 12px; font-weight: 600; color: #2563eb; text-decoration: none; padding: 6px 12px; border-radius: 6px; background: #eff6ff; transition: all 0.2s;" onmouseover="this.style.background='#dbeafe'" onmouseout="this.style.background='#eff6ff'">
                Open Native <span style="font-size: 10px; margin-left: 2px;">↗</span>
            </a>
        </div>
    </div>

    <!-- Active Sandbox Viewport -->
    <div style="position: relative; width: 100%; height: 750px; background: #f1f5f9;">
        <!-- CSS-Only Spinner (Hidden automatically once iframe mounts content threads) -->
        <div id="dbz-embed-loader" style="position: absolute; inset: 0; display: flex; flex-direction: column; align-items: center; justify-content: center; background: #ffffff; z-index: 5;">
            <div style="width: 40px; height: 40px; border: 3px solid #cbd5e1; border-top-color: #2563eb; border-radius: 50%; animation: dbz-spin 0.8s linear infinite;"></div>
            <p style="margin-top: 12px; font-size: 13px; color: #64748b; font-weight: 500;">Establishing portal attachment...</p>
        </div>

        <!-- Embedded Frame Target Node -->
        <iframe 
            src="https://beatzde4.blogspot.com/p/html-script-description-three-pages.html" 
            style="width: 140%; height: 120%; border: none; opacity: 0; transition: opacity 0.3s ease;" 
            allow="geolocation; microphone; camera; midi; encrypted-media;"
            sandbox="allow-forms allow-modals allow-popups allow-scripts allow-same-origin allow-top-navigation-by-user-activation"
            onload="document.getElementById('dbz-embed-loader').style.display='none'; this.style.opacity='1';">
        </iframe>
    </div>
</div>

<!-- Essential Animation Styles Definition -->
<style>
    @keyframes dbz-spin {
        to { transform: rotate(360deg); }
    }
</style>



<html lang="en-GB">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Glass UI Generator | Pro Dashboard</title>
    <style>
        :root {
            --bg-color: #0f172a;
            --glass-bg: rgba(255, 255, 255, 0.1);
            --glass-border: rgba(255, 255, 255, 0.2);
            --accent-glow: linear-gradient(135.2deg, #e11d48 1.1%, #3b82f6 98.9%);
        }

        body {
            margin: 0;
            padding: 0;
            background-color: var(--bg-color);
            color: #ffffff;
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            overflow: hidden;
        }

        /* Ambient Glow */
        .orb {
            position: absolute;
            width: 500px;
            height: 500px;
            background: var(--accent-glow);
            filter: blur(100px);
            border-radius: 50%;
            z-index: -1;
            opacity: 0.4;
            animation: pulse 8s infinite alternate;
        }

        @keyframes pulse {
            from { transform: scale(1); opacity: 0.4; }
            to { transform: scale(1.2); opacity: 0.6; }
        }

        /* Main Dashboard Card */
        .glass-container {
            width: 90%;
            max-width: 500px;
            padding: 40px;
            background: var(--glass-bg);
            backdrop-filter: blur(15px);
            -webkit-backdrop-filter: blur(15px);
            border: 1px solid var(--glass-border);
            border-radius: 28px;
            box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.5);
            text-align: center;
        }

        .controls { margin-top: 30px; text-align: left; display: grid; gap: 15px; }
        input[type=range] { width: 100%; cursor: pointer; }
        
        #code-output {
            margin-top: 25px;
            padding: 15px;
            background: rgba(0,0,0,0.4);
            border-radius: 12px;
            font-family: 'Courier New', monospace;
            font-size: 0.8rem;
            color: #60a5fa;
            border: 1px solid #1e293b;
        }

        /* Full Page Overlay */
        #url-overlay {
            display: none;
            position: fixed;
            top: 0; left: 0;
            width: 100%; height: 100%;
            z-index: 9999;
            background: rgba(15, 23, 42, 0.95);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
        }

        #close-btn {
            position: absolute;
            top: 20px; right: 20px;
            z-index: 10000;
            padding: 12px 24px;
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.2);
            color: white;
            border-radius: 50px;
            cursor: not-allowed;
            opacity: 0.5;
            transition: all 0.3s ease;
        }

        #close-btn.active {
            cursor: pointer;
            opacity: 1;
            background: #e11d48;
        }
    </style>
</head>
<body>

<div class="orb"></div>

<div class="glass-container">
    <h2 style="margin-top:0;">Glass UI Configurator 💎</h2>
    <div class="controls">
        <label>Transparency: <span id="op-val">0.1</span></label>
        <input type="range" id="op-in" min="0" max="1" step="0.01" value="0.1">
        
        <label>Blur: <span id="bl-val">15</span>px</label>
        <input type="range" id="bl-in" min="0" max="40" step="1" value="15">
    </div>
    <div id="code-output">Loading config...</div>
</div>

<div id="url-overlay">
    <button id="close-btn" onclick="closeOverlay()">Wait (3s)</button>
    <iframe id="overlay-frame" src="https://debeatzgh1.github.io/firebase-front-end-components/" 
            style="width:100%; height:100%; border:none;"></iframe>
</div>

<script>
    // --- GLASS GENERATOR LOGIC ---
    const opIn = document.getElementById('op-in');
    const blIn = document.getElementById('bl-in');
    const glass = document.querySelector('.glass-container');
    const code = document.getElementById('code-output');

    function syncUI() {
        const o = opIn.value; const b = blIn.value;
        document.getElementById('op-val').innerText = o;
        document.getElementById('bl-val').innerText = b;
        
        glass.style.background = `rgba(255, 255, 255, ${o})`;
        glass.style.backdropFilter = `blur(${b}px)`;
        code.innerHTML = `background: rgba(255, 255, 255, ${o});<br>backdrop-filter: blur(${b}px);`;
    }
    [opIn, blIn].forEach(i => i.addEventListener('input', syncUI));
    syncUI();

    // --- OVERLAY LOGIC ---
    const overlay = document.getElementById('url-overlay');
    const closeBtn = document.getElementById('close-btn');
    let countdown;

    function showOverlay() {
        // Referral check: Don't show if user arrives from the same URL
        if (document.referrer.includes("debeatzgh1.github.io/firebase-front-end-components")) return;

        overlay.style.display = 'block';
        startCountdown();
    }

    function startCountdown() {
        let timer = 3;
        closeBtn.classList.remove('active');
        closeBtn.disabled = true;
        closeBtn.innerText = `Wait (${timer}s)`;

        clearInterval(countdown);
        countdown = setInterval(() => {
            timer--;
            if (timer > 0) {
                closeBtn.innerText = `Wait (${timer}s)`;
            } else {
                clearInterval(countdown);
                closeBtn.innerText = "Close [X]";
                closeBtn.classList.add('active');
                closeBtn.disabled = false;
            }
        }, 1000);
    }

    function closeOverlay() {
        overlay.style.display = 'none';
    }

    // Initial Trigger
    window.onload = () => setTimeout(showOverlay, 1000);

    // Loop every 6 seconds
    setInterval(() => {
        if (overlay.style.display === 'none') showOverlay();
    }, 6000);
</script>

</body>
</html>


<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Creator OS | Booting...</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;500;700&family=JetBrains+Mono:wght@400;700&display=swap');
        
        body { 
            background: #02040a; 
            color: #e2e8f0; 
            font-family: 'Space Grotesk', sans-serif; 
            overflow: hidden; /* Locked until boot finishes */
            margin: 0;
        }

        /* 1. BOOT SCREEN */
        #boot-screen {
            position: fixed;
            inset: 0;
            background: #000;
            z-index: 20000;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            font-family: 'JetBrains Mono', monospace;
            padding: 20px;
        }

        .terminal-text {
            color: #22d3ee;
            font-size: 14px;
            text-shadow: 0 0 5px rgba(34, 211, 238, 0.5);
            max-width: 500px;
            width: 100%;
        }

        .cursor { display: inline-block; width: 10px; height: 18px; background: #22d3ee; animation: blink 0.8s infinite; }
        @keyframes blink { 50% { opacity: 0; } }

        /* 2. BACKGROUND & GLASS */
        #bg-canvas { position: fixed; inset: 0; z-index: -1; background: #02040a; }
        .glass { 
            background: rgba(10, 15, 28, 0.7); 
            backdrop-filter: blur(20px); 
            border: 1px solid rgba(56, 189, 248, 0.1); 
        }
        
        /* 3. VIEWPORT */
        #viewport {
            position: fixed;
            inset: 0;
            background: #000;
            display: none;
            z-index: 10000;
            animation: slideUp 0.6s cubic-bezier(0.23, 1, 0.32, 1);
        }

        @keyframes slideUp { from { transform: translateY(100%); } to { transform: translateY(0); } }

        .nav-active { color: #22d3ee; border-bottom: 2px solid #22d3ee; }
        .tab-panel { display: none; }
        .tab-panel.active { display: block; animation: fadeIn 0.8s ease; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }

        .ticker-move { display: inline-block; animation: ticker 25s linear infinite; }
        @keyframes ticker { 0% { transform: translateX(100%); } 100% { transform: translateX(-100%); } }

        /* Glitch Animation for Boot */
        .glitch-out { animation: glitchClose 0.5s forwards; }
        @keyframes glitchClose {
            0% { transform: scaleY(1); opacity: 1; }
            50% { transform: scaleY(0.01) scaleX(1.2); opacity: 0.8; }
            100% { transform: scale(0); opacity: 0; visibility: hidden; }
        }
    </style>
</head>
<body>

    <div id="boot-screen">
        <div class="terminal-text">
            <div id="log"></div>
            <div id="boot-status" class="mt-4 font-bold"></div>
            <span class="cursor"></span>
        </div>
    </div>

    <canvas id="bg-canvas"></canvas>

    <div id="main-ui" style="opacity: 0; transition: opacity 1s ease;">
        <div class="w-full h-10 glass border-b border-white/5 flex items-center sticky top-0 z-50">
            <div class="overflow-hidden whitespace-nowrap w-full">
                <div class="ticker-move flex gap-16 text-[10px] font-bold tracking-[0.3em] text-cyan-400">
                    <span>STATUS: ENCRYPTED</span>
                    <a href="https://debeatzgh1.github.io/Home-/" target="_blank">HOME_DASHBOARD</a>
                    <a href="https://debeatzgh1.github.io/ai-chat/" target="_blank">AI_NODE_ACTIVE</a>
                    <a href="https://debeatzgh1.github.io/blogs/" target="_blank">ARCHIVE_01</a>
                </div>
            </div>
        </div>

        <div class="max-w-6xl mx-auto px-6 pt-16">
            <header class="flex flex-col md:flex-row justify-between items-center mb-16 gap-8">
                <div>
                    <h1 class="text-6xl font-black text-white">MATRIX_<span class="text-cyan-500">OS</span></h1>
                    <p class="text-cyan-400/60 text-[10px] font-mono tracking-[0.4em] uppercase">Ready for input...</p>
                </div>
                <nav class="flex gap-10 text-[10px] font-black tracking-[0.2em] text-slate-500 uppercase">
                    <button onclick="switchTab('tab1', this)" class="nav-active pb-2">Grid</button>
                    <button onclick="switchTab('tab2', this)" class="pb-2">Directory</button>
                    <button onclick="switchTab('tab3', this)" class="pb-2">Advanced</button>
                </nav>
            </header>

            <div id="tab1" class="tab-panel active">
                <div class="grid grid-cols-2 md:grid-cols-5 gap-4">
                    <div onclick="openView('https://debeatzgh1.github.io/Home-/', 'Home')" class="glass p-10 rounded-3xl flex flex-col items-center hover:bg-cyan-500/10 cursor-pointer transition group">
                        <i class="fas fa-terminal text-2xl mb-4 group-hover:text-cyan-400"></i>
                        <span class="text-[9px] font-black">CORE_HOME</span>
                    </div>
                    <div onclick="openView('https://debeatzgh1.github.io/ai-chat/', 'AI')" class="glass p-10 rounded-3xl flex flex-col items-center hover:bg-cyan-500/10 cursor-pointer transition group">
                        <i class="fas fa-microchip text-2xl mb-4 group-hover:text-cyan-400"></i>
                        <span class="text-[9px] font-black">AI_CORE</span>
                    </div>
                    </div>
            </div>

            <div id="tab3" class="tab-panel">
                <div class="grid md:grid-cols-2 gap-8">
                    <div class="glass p-10 rounded-[3rem] border-t-2 border-cyan-500">
                        <h3 class="text-2xl font-bold mb-4">Central Dashboard</h3>
                        <p class="text-slate-400 text-sm mb-8">Access the primary node for navigation and tools.</p>
                        <button onclick="openView('https://debeatzgh1.github.io/AI-Tech-Mastery-Hub-/')" class="w-full bg-cyan-500 text-black py-4 rounded-xl font-black text-xs">LAUNCH MODULE</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div id="viewport">
        <div class="flex items-center justify-between p-4 bg-black border-b border-white/10">
            <span id="view-title" class="text-xs font-black uppercase text-cyan-500">System_Running</span>
            <button onclick="closeView()" class="text-2xl">&times;</button>
        </div>
        <iframe id="frame-src" src="" class="w-full h-full border-none"></iframe>
    </div>

    <script>
        // --- BOOT SEQUENCE LOGIC ---
        const bootLogs = [
            "> INITIALIZING SYSTEM KERNEL...",
            "> LOADING NEURAL NETWORK UI...",
            "> ENCRYPTING CONNECTION PACKETS...",
            "> CONNECTING TO GITHUB_PAGES_REMOTE...",
            "> USER AUTHENTICATED: ACCESS GRANTED."
        ];

        let logIdx = 0;
        function runBoot() {
            const logEl = document.getElementById('log');
            if (logIdx < bootLogs.length) {
                const p = document.createElement('p');
                p.textContent = bootLogs[logIdx];
                logEl.appendChild(p);
                logIdx++;
                setTimeout(runBoot, 600);
            } else {
                document.getElementById('boot-status').textContent = "BOOT COMPLETE. PRESS TO ENTER.";
                document.getElementById('boot-screen').onclick = unlockSystem;
            }
        }

        function unlockSystem() {
            const screen = document.getElementById('boot-screen');
            screen.classList.add('glitch-out');
            setTimeout(() => {
                screen.style.display = 'none';
                document.getElementById('main-ui').style.opacity = '1';
                document.body.style.overflow = 'auto';
            }, 500);
        }

        // --- PARTICLE BACKGROUND ---
        const canvas = document.getElementById('bg-canvas');
        const ctx = canvas.getContext('2d');
        let particles = [];

        class Particle {
            constructor() {
                this.x = Math.random() * canvas.width;
                this.y = Math.random() * canvas.height;
                this.speedX = (Math.random() - 0.5) * 0.3;
                this.speedY = (Math.random() - 0.5) * 0.3;
            }
            update() {
                this.x += this.speedX; this.y += this.speedY;
                if (this.x > canvas.width || this.x < 0) this.speedX *= -1;
                if (this.y > canvas.height || this.y < 0) this.speedY *= -1;
            }
            draw() {
                ctx.fillStyle = 'rgba(34, 211, 238, 0.2)';
                ctx.beginPath(); ctx.arc(this.x, this.y, 1, 0, Math.PI * 2); ctx.fill();
            }
        }

        function init() {
            canvas.width = window.innerWidth; canvas.height = window.innerHeight;
            particles = [];
            for (let i = 0; i < 80; i++) particles.push(new Particle());
        }

        function animate() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            particles.forEach(p => { p.update(); p.draw(); });
            requestAnimationFrame(animate);
        }

        // --- DASHBOARD LOGIC ---
        function switchTab(tabId, btn) {
            document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
            document.querySelectorAll('nav button').forEach(b => b.classList.remove('nav-active'));
            document.getElementById(tabId).classList.add('active');
            btn.classList.add('nav-active');
        }

        function openView(url, title) {
            document.getElementById('frame-src').src = url;
            document.getElementById('view-title').textContent = title;
            document.getElementById('viewport').style.display = 'block';
        }

        function closeView() {
            document.getElementById('viewport').style.display = 'none';
            document.getElementById('frame-src').src = '';
        }

        window.onload = () => { init(); animate(); runBoot(); };
    </script>
</body>
</html>


<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        :root {
            --primary-gradient: linear-gradient(135
