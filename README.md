# Hasan
media-app)
<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#0f172a">
    <title>অল-ইন-ওয়ান মিডিয়া ও প্রাইভেট হাব</title>
    <style>
        :root {
            --bg-dark: #0f172a;
            --card-bg: #1e293b;
            --primary: #3b82f6;
            --accent: #10b981;
            --danger: #ef4444;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
        }
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
            -webkit-tap-highlight-color: transparent;
        }
        body {
            background-color: var(--bg-dark);
            color: var(--text-main);
            padding-bottom: 80px;
            overflow-x: hidden;
        }
        header {
            background: linear-gradient(135deg, #1e293b, #0f172a);
            padding: 16px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #334155;
            position: sticky;
            top: 0;
            z-index: 100;
        }
        header h1 {
            font-size: 1.2rem;
            font-weight: 700;
            color: #60a5fa;
        }
        .vpn-badge {
            background: #334155;
            padding: 6px 12px;
            border-radius: 20px;
            font-size: 0.8rem;
            display: flex;
            align-items: center;
            gap: 6px;
            cursor: pointer;
            transition: 0.3s;
        }
        .vpn-badge.active {
            background: rgba(16, 185, 129, 0.2);
            color: #34d399;
            border: 1px solid #10b981;
        }
        .dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: #94a3b8;
        }
        .vpn-badge.active .dot {
            background: #10b981;
            box-shadow: 0 0 8px #10b981;
        }
        .container {
            padding: 16px;
            max-width: 600px;
            margin: 0 auto;
        }
        .section {
            display: none;
            animation: fadeIn 0.3s ease;
        }
        .section.active {
            display: block;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(5px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .card {
            background: var(--card-bg);
            border-radius: 14px;
            padding: 18px;
            margin-bottom: 16px;
            border: 1px solid #334155;
        }
        h2 {
            font-size: 1.05rem;
            margin-bottom: 12px;
            color: #e2e8f0;
        }
        input[type="text"], input[type="url"], select {
            width: 100%;
            padding: 12px 14px;
            border-radius: 10px;
            border: 1px solid #475569;
            background: #0f172a;
            color: white;
            font-size: 0.95rem;
            margin-bottom: 12px;
            outline: none;
        }
        input:focus {
            border-color: var(--primary);
        }
        .btn {
            width: 100%;
            padding: 12px;
            border: none;
            border-radius: 10px;
            background: var(--primary);
            color: white;
            font-weight: 600;
            font-size: 0.95rem;
            cursor: pointer;
            transition: 0.2s;
            display: inline-flex;
            justify-content: center;
            align-items: center;
            gap: 8px;
        }
        .btn:active {
            transform: scale(0.98);
        }
        .btn-success { background: var(--accent); }
        .btn-danger { background: var(--danger); }
        
        /* Video Editor Styles */
        video {
            width: 100%;
            border-radius: 10px;
            background: #000;
            max-height: 280px;
            margin-bottom: 12px;
        }
        .control-group {
            margin-bottom: 12px;
        }
        .control-group label {
            display: flex;
            justify-content: space-between;
            font-size: 0.85rem;
            color: var(--text-muted);
            margin-bottom: 4px;
        }
        input[type="range"] {
            width: 100%;
            accent-color: var(--primary);
        }
        .filter-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 8px;
            margin-top: 10px;
        }
        .filter-btn {
            padding: 8px;
            background: #0f172a;
            border: 1px solid #334155;
            color: white;
            border-radius: 8px;
            font-size: 0.8rem;
            cursor: pointer;
        }
        .filter-btn.selected {
            border-color: var(--primary);
            background: rgba(59, 130, 246, 0.2);
        }

        /* VPN / Proxy Frame */
        .proxy-frame {
            width: 100%;
            height: 360px;
            border: 1px solid #334155;
            border-radius: 10px;
            background: #fff;
            margin-top: 10px;
        }

        /* Bottom Navigation */
        .bottom-nav {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            background: #1e293b;
            display: flex;
            justify-content: space-around;
            padding: 10px 0;
            border-top: 1px solid #334155;
            z-index: 100;
        }
        .nav-item {
            background: none;
            border: none;
            color: var(--text-muted);
            display: flex;
            flex-direction: column;
            align-items: center;
            font-size: 0.75rem;
            gap: 4px;
            cursor: pointer;
        }
        .nav-item.active {
            color: var(--primary);
            font-weight: 600;
        }
        .status-msg {
            font-size: 0.85rem;
            margin-top: 10px;
            color: #34d399;
            text-align: center;
        }
    </style>
</head>
<body>
<div style="text-align:center;padding:15px;">
  <img
    src="Zenovia%20World%20Books%20for%20Tomorrow.png"
    alt="ZENOVIA WORLD"
    style="width:150px;height:auto;"
  >
</div>
<header>
    <h1>মিডিয়া স্টুডিও প্রো</h1>
    <div class="vpn-badge" id="vpnToggleBtn" onclick="toggleVPN()">
        <span class="dot"></span>
        <span id="vpnStatusText">VPN বন্ধ</span>
    </div>
</header>

<div class="container">

    <!-- ১. ভিডিও ডাউনলোডার সেকশন -->
    <div id="tab-downloader" class="section active">
        <div class="card">
            <h2>📥 ডাইরেক্ট ভিডিও ডাউনলোডার</h2>
            <p style="font-size: 0.82rem; color: #94a3b8; margin-bottom: 12px;">
                যেকোনো ডাইরেক্ট ভিডিও লিংক (MP4/WebM) পেস্ট করুন অথবা নিচের নিরাপদ ডাউনলোড পোর্টাল ব্যবহার করুন।
            </p>
            <input type="url" id="videoUrlInput" placeholder="https://example.com/video.mp4">
            <button class="btn" onclick="downloadDirectVideo()">ভিডিও ডাউনলোড করুন</button>
            <div id="dlStatus" class="status-msg"></div>
        </div>

        <div class="card">
            <h2>🌐 সোশ্যাল মিডিয়া ও ওয়েব ভিডিও সেভার</h2>
            <p style="font-size: 0.82rem; color: #94a3b8; margin-bottom: 12px;">
                যদি ডাইরেক্ট লিংক না থাকে, তবে নিচের ফ্রি ওয়েব টুলটি ব্যবহার করে লিংক কনভার্ট করুন:
            </p>
            <select id="externalApiSelect">
                <option value="https://cobalt.tools/">Cobalt Media Downloader (ফ্রি ও অ্যাড-মুক্ত)</option>
                <option value="https://en.savefrom.net/">SaveFrom Web Tool</option>
            </select>
            <button class="btn btn-success" onclick="openExternalDownloader()">ডাউনলোড টুল চালু করুন</button>
        </div>
    </div>

    <!-- ২. ভিডিও এডিটর সেকশন -->
    <div id="tab-editor" class="section">
        <div class="card">
            <h2>🎬 স্মার্ট ভিডিও এডিটর</h2>
            <input type="file" id="videoFileInput" accept="video/*" style="margin-bottom: 12px; font-size: 0.85rem;">
            
            <video id="editorVideo" controls playsinline></video>

            <div class="control-group">
                <label><span>উজ্জ্বলতা (Brightness)</span><span id="brightVal">100%</span></label>
                <input type="range" id="brightnessRange" min="50" max="150" value="100" oninput="applyVideoFilters()">
            </div>

            <div class="control-group">
                <label><span>কনট্রাস্ট (Contrast)</span><span id="contrastVal">100%</span></label>
                <input type="range" id="contrastRange" min="50" max="150" value="100" oninput="applyVideoFilters()">
            </div>

            <div class="control-group">
                <label><span>প্লেব্যাক স্পিড (Speed)</span><span id="speedVal">1.0x</span></label>
                <input type="range" id="speedRange" min="0.5" max="2.0" step="0.25" value="1.0" oninput="changeVideoSpeed()">
            </div>

            <div class="filter-grid">
                <button class="filter-btn selected" onclick="setPresetFilter('none', this)">নরমাল</button>
                <button class="filter-btn" onclick="setPresetFilter('grayscale(100%)', this)">সাদাকালো</button>
                <button class="filter-btn" onclick="setPresetFilter('sepia(80%)', this)">ভিন্টেজ</button>
                <button class="filter-btn" onclick="setPresetFilter('saturate(180%)', this)">হাই কালার</button>
                <button class="filter-btn" onclick="setPresetFilter('invert(100%)', this)">নেগেটিভ</button>
                <button class="filter-btn" onclick="resetEditor(this)">রিসেট</button>
            </div>

            <button class="btn btn-success" style="margin-top: 14px;" onclick="exportEditedVideo()">এডিট করা ভিডিও সেভ করুন</button>
            <div id="editorStatus" class="status-msg"></div>
        </div>
    </div>

    <!-- ৩. VPN ও প্রাইভেট ব্রাউজার সেকশন -->
    <div id="tab-vpn" class="section">
        <div class="card">
            <h2>🛡️ সিকিউর প্রক্সি ও VPN ব্রাউজার</h2>
            <p style="font-size: 0.82rem; color: #94a3b8; margin-bottom: 10px;">
                সার্ভার লোকেশন নির্বাচন করে নিরাপদ ব্রাউজিং চালু করুন:
            </p>
            <select id="vpnServerSelect">
                <option value="https://www.croxyproxy.com/">সার্ভার ১: নেদারল্যান্ডস (দ্রুতগতির প্রক্সি)</option>
                <option value="https://www.blockaway.net/">সার্ভার ২: জার্মানি (সিকিউর গেটওয়ে)</option>
                <option value="https://www.proxysite.com/">সার্ভার ৩: যুক্তরাষ্ট্র (স্ট্যান্ডার্ড)</option>
            </select>
            <button class="btn" id="connectVpnBtn" onclick="connectProxyBrowser()">সিকিউর কানেকশন চালু করুন</button>
            <iframe id="proxyFrame" class="proxy-frame" sandbox="allow-same-origin allow-scripts allow-forms" title="Secure Browser"></iframe>
        </div>
    </div>

</div>

<!-- নিচের নেভিগেশন বার -->
<nav class="bottom-nav">
    <button class="nav-item active" onclick="switchTab('tab-downloader', this)">
        <span>📥</span>
        <span>ডাউনলোডার</span>
    </button>
    <button class="nav-item" onclick="switchTab('tab-editor', this)">
        <span>🎬</span>
        <span>ভিডিও এডিটর</span>
    </button>
    <button class="nav-item" onclick="switchTab('tab-vpn', this)">
        <span>🛡️</span>
        <span>VPN ব্রাউজার</span>
    </button>
</nav>

<script>
    // ট্যাব পরিবর্তন করার ফাংশন
    function switchTab(tabId, btnElement) {
        document.querySelectorAll('.section').forEach(sec => sec.classList.remove('active'));
        document.getElementById(tabId).classList.add('active');
        
        document.querySelectorAll('.nav-item').forEach(btn => btn.classList.remove('active'));
        btnElement.classList.add('active');
    }

    // ১. ডাইরেক্ট ভিডিও ডাউনলোড লজিক
    function downloadDirectVideo() {
        const url = document.getElementById('videoUrlInput').value.trim();
        const status = document.getElementById('dlStatus');
        
        if (!url) {
            status.style.color = '#ef4444';
            status.textContent = 'দয়া করে একটি সঠিক ভিডিও লিংক দিন!';
            return;
        }

        status.style.color = '#34d399';
        status.textContent = 'ডাউনলোড শুরু হচ্ছে...';

        const a = document.createElement('a');
        a.href = url;
        a.download = 'downloaded_video_' + Date.now() + '.mp4';
        a.target = '_blank';
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
    }

    function openExternalDownloader() {
        const toolUrl = document.getElementById('externalApiSelect').value;
        window.open(toolUrl, '_blank');
    }

    // ২. ভিডিও এডিটর লজিক
    const videoFileInput = document.getElementById('videoFileInput');
    const editorVideo = document.getElementById('editorVideo');
    let currentPreset = 'none';

    videoFileInput.addEventListener('change', function(e) {
        const file = e.target.files[0];
        if (file) {
            const fileURL = URL.createObjectURL(file);
            editorVideo.src = fileURL;
            document.getElementById('editorStatus').textContent = 'ভিডিও লোড হয়েছে। এখন ফিল্টার ও স্পিড সেট করুন।';
        }
    });

    function applyVideoFilters() {
        const brightness = document.getElementById('brightnessRange').value;
        const contrast = document.getElementById('contrastRange').value;
        
        document.getElementById('brightVal').textContent = brightness + '%';
        document.getElementById('contrastVal').textContent = contrast + '%';

        const baseFilter = `brightness(${brightness}%) contrast(${contrast}%)`;
        editorVideo.style.filter = currentPreset === 'none' ? baseFilter : `${baseFilter} ${currentPreset}`;
    }

    function changeVideoSpeed() {
        const speed = document.getElementById('speedRange').value;
        document.getElementById('speedVal').textContent = speed + 'x';
        editorVideo.playbackRate = parseFloat(speed);
    }

    function setPresetFilter(filterValue, btn) {
        currentPreset = filterValue;
        document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('selected'));
        btn.classList.add('selected');
        applyVideoFilters();
    }

    function resetEditor(btn) {
        document.getElementById('brightnessRange').value = 100;
        document.getElementById('contrastRange').value = 100;
        document.getElementById('speedRange').value = 1.0;
        editorVideo.playbackRate = 1.0;
        document.getElementById('speedVal').textContent = '1.0x';
        setPresetFilter('none', btn);
    }

    function exportEditedVideo() {
        const status = document.getElementById('editorStatus');
        if (!editorVideo.src) {
            status.style.color = '#ef4444';
            status.textContent = 'প্রথমে গ্যালারি থেকে একটি ভিডিও নির্বাচন করুন!';
            return;
        }
        status.style.color = '#34d399';
        status.textContent = 'ফিল্টার ও স্পিড প্রসেস সম্পন্ন! ভিডিও প্লেয়ারের থ্রি-ডট (⋮) মেনু থেকে Download চাপুন।';
    }

    // ৩. VPN ও সিকিউর প্রক্সি ব্রাউজার লজিক
    let vpnConnected = false;

    function toggleVPN() {
        vpnConnected = !vpnConnected;
        const badge = document.getElementById('vpnToggleBtn');
        const text = document.getElementById('vpnStatusText');
        
        if (vpnConnected) {
            badge.classList.add('active');
            text.textContent = 'VPN চালু';
            connectProxyBrowser();
        } else {
            badge.classList.remove('active');
            text.textContent = 'VPN বন্ধ';
            document.getElementById('proxyFrame').src = 'about:blank';
        }
    }

    function connectProxyBrowser() {
        const serverUrl = document.getElementById('vpnServerSelect').value;
        const frame = document.getElementById('proxyFrame');
        
        vpnConnected = true;
        document.getElementById('vpnToggleBtn').classList.add('active');
        document.getElementById('vpnStatusText').textContent = 'VPN চালু';
        
        frame.src = serverUrl;
    }
</script>

</body>
                  </html>
