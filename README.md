# kidictation-login-page
it is for login the kidictation 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🎨 Ultimate Kid Reader with Login</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/2.16.105/pdf.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/mammoth/1.6.0/mammoth.browser.min.js"></script>
    
    <style>
        body {
            font-family: 'Comic Sans MS', 'Arial', sans-serif;
            background-color: #f0f8ff;
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        /* --- LOGIN PAGE STYLING --- */
        .login-screen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, #FF6B9D, #9C27B0);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 9999;
            transition: opacity 0.5s ease, visibility 0.5s ease;
        }
        /* Class used to hide the login screen with animation */
        .login-screen.hidden {
            opacity: 0;
            visibility: hidden;
            pointer-events: none;
        }
        .login-box {
            background: white;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            text-align: center;
            max-width: 400px;
            width: 90%;
        }
        .login-box h2 {
            color: #9C27B0;
            margin-top: 0;
            font-size: 26px;
        }
        .login-box p {
            color: #666;
            font-size: 14px;
            margin-bottom: 25px;
        }
        .input-group {
            margin-bottom: 20px;
            text-align: left;
        }
        .input-group label {
            display: block;
            font-weight: bold;
            color: #555;
            margin-bottom: 5px;
            font-size: 14px;
        }
        .input-group input {
            width: 100%;
            padding: 12px;
            font-size: 16px;
            border: 2px solid #ccc;
            border-radius: 10px;
            box-sizing: border-box;
            outline: none;
            transition: border-color 0.2s;
        }
        .input-group input:focus {
            border-color: #9C27B0;
        }
        .login-btn {
            width: 100%;
            background-color: #4CAF50;
            color: white;
            font-size: 18px;
            font-weight: bold;
            padding: 12px;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            margin-top: 10px;
            transition: background-color 0.2s;
        }
        .login-btn:hover { background-color: #43A047; }
        .error-msg {
            color: #FF6B6B;
            font-weight: bold;
            margin-top: 15px;
            font-size: 14px;
            display: none;
        }

        /* --- MAIN APP INTERFACE STYLING --- */
        .container {
            max-width: 750px;
            width: 100%;
            background: white;
            border-radius: 20px;
            box-shadow: 0 8px 24px rgba(0,0,0,0.1);
            overflow: hidden;
            margin: 20px;
            display: none; /* Hidden until valid login occurs */
        }
        .container.show { display: block; }
        
        .header {
            background-color: #FF6B9D;
            color: white;
            padding: 20px;
            text-align: center;
            position: relative;
        }
        .header h1 { margin: 0; font-size: 28px; }
        .header p { margin: 5px 0 0; font-size: 14px; }
        
        /* Logout Button inside the app */
        .logout-btn {
            position: absolute;
            top: 20px;
            right: 20px;
            background-color: rgba(255, 255, 255, 0.2);
            font-size: 12px;
            padding: 6px 12px;
            border-radius: 6px;
            border: 1px solid white;
        }
        .logout-btn:hover { background-color: rgba(255, 255, 255, 0.4); }
        
        .main-content { padding: 25px; text-align: left; }
        
        .mode-switcher { display: flex; gap: 10px; margin-bottom: 15px; }
        .mode-btn {
            flex: 1;
            font-size: 15px;
            padding: 10px;
            background-color: #e0e0e0;
            color: #555;
            border-radius: 10px;
            border: 2px solid #ccc;
            cursor: pointer;
        }
        .mode-btn.active { color: white; font-weight: bold; }
        #textModeBtn.active { background-color: #2E7D32; border-color: #1B5E20; }
        #fileModeBtn.active { background-color: #0288D1; border-color: #01579B; }

        .section-box { border-radius: 12px; padding: 15px; margin-bottom: 20px; display: none; }
        .section-box.active { display: block; }
        
        .text-input-theme { background-color: #E8F5E9; border: 2px solid #A5D6A7; }
        .text-input-theme h2 { color: #2E7D32; margin-top: 0; font-size: 18px; }
        
        .file-input-theme { background-color: #E1F5FE; border: 2px solid #81D4FA; text-align: center; }
        .file-input-theme h2 { color: #0288D1; margin-top: 0; font-size: 18px; text-align: left; }
        
        textarea {
            width: 100%;
            height: 90px;
            font-size: 16px;
            padding: 10px;
            border-radius: 8px;
            border: 2px solid #2E7D32;
            box-sizing: border-box;
            resize: vertical;
            font-family: Arial, sans-serif;
        }

        .file-drop-zone {
            border: 3px dashed #0288D1;
            padding: 25px;
            border-radius: 10px;
            background-color: #ffffff;
            cursor: pointer;
            transition: background-color 0.2s;
        }
        .file-drop-zone:hover { background-color: #f1faff; }
        .file-drop-zone p { margin: 5px 0; font-size: 16px; color: #333; font-weight: bold; }
        #fileInput { display: none; }
        #fileNameDisplay { color: #0288D1; font-weight: bold; margin-top: 10px; font-size: 14px; }
        
        .control-section { background-color: #FFF9C4; border: 2px solid #FFF59D; display: block; }
        .control-section h2 { color: #F57F17; margin-top: 0; font-size: 18px; }
        
        .display-section { background-color: #E1BEE7; border: 2px solid #CE93D8; text-align: center; display: block; }
        .display-section h2 { color: #6A1B9A; margin-top: 0; font-size: 18px; text-align: left; }

        .btn-row { display: flex; gap: 10px; margin-bottom: 15px; flex-wrap: wrap; }
        button {
            font-size: 16px;
            font-weight: bold;
            padding: 12px 24px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            color: white;
            transition: transform 0.1s;
        }
        button:active { transform: scale(0.98); }
        #playBtn { background-color: #4CAF50; }
        #audioBtn { background-color: #2196F3; }
        #resetBtn { background-color: #FF6B6B; }
        
        .slider-box { font-weight: bold; color: #F57F17; margin-bottom: 15px; display: flex; align-items: center; gap: 10px; }
        input[type="range"] { flex-grow: 1; accent-color: #F57F17; }
        
        .progress-container { background-color: #ddd; border-radius: 10px; height: 20px; width: 100%; overflow: hidden; position: relative; margin-top: 5px; }
        .progress-bar { background-color: #F57F17; height: 100%; width: 0%; transition: width 0.2s; }
        .progress-text { position: absolute; width: 100%; text-align: center; top: 0; left: 0; font-size: 12px; line-height: 20px; color: black; font-weight: bold; }

        #displayArea { height: 180px; display: flex; align-items: center; justify-content: center; font-size: 56px; font-weight: bold; color: #6A1B9A; word-break: break-word; padding: 10px; }
        .status-msg { text-align: center; color: #FF6B9D; font-style: italic; font-weight: bold; margin-top: 10px; }
    </style>
</head>
<body>

<div id="loginScreen" class="login-screen">
    <div class="login-box">
        <h2>🔑 Welcome Back!</h2>
        <p>Log in to access your Reading & Dictation App 🌟</p>
        
        <div class="input-group">
            <label for="username">👤 Student Username</label>
            <input type="text" id="username" placeholder="Enter student name">
        </div>
        
        <div class="input-group">
            <label for="password">🔒 Secret Password</label>
            <input type="password" id="password" placeholder="Enter password">
        </div>
        
        <button class="login-btn" onclick="checkLogin()">Let's Read! 🚀</button>
        <div id="errorMsg" class="error-msg">❌ Wrong username or password! Try again.</div>
    </div>
</div>

<div id="appContainer" class="container">
    <div class="header">
        <h1>📚 Ultimate Reader for Kids 📚</h1>
        <p id="welcomeGreeting">Hello, Student! Ready to learn? 🌈</p>
        <button class="logout-btn" onclick="handleLogout()">🔒 Logout</button>
    </div>
    
    <div class="main-content">
        <div class="mode-switcher">
            <button id="textModeBtn" class="mode-btn active" onclick="switchMode('text')">✏️ Type Text Mode</button>
            <button id="fileModeBtn" class="mode-btn" onclick="switchMode('file')">📁 Upload Document Mode</button>
        </div>

        <div id="textSection" class="section-box text-input-theme active">
            <h2>✏️ Enter Your Text Here</h2>
            <textarea id="textInput">Apple 🍎 Ball 🎾 Cat 🐱 Dog 🐶 Elephant 🐘</textarea>
        </div>
        
        <div id="fileSection" class="section-box file-input-theme">
            <h2>📁 Upload Your Book / Homework</h2>
            <div class="file-drop-zone" onclick="document.getElementById('fileInput').click()">
                <p>📄 Click to pick a document file</p>
                <p style="font-size: 13px; color: #666;">Supports: PDF (.pdf) or Word (.docx)</p>
                <div id="fileNameDisplay">No file selected yet</div>
            </div>
            <input type="file" id="fileInput" accept=".pdf,.docx" onchange="handleFileSelect(this)">
        </div>
        
        <div class="section-box control-section">
            <h2>🎮 Controls</h2>
            <div class="btn-row">
                <button id="playBtn" onclick="togglePlay()">▶ PLAY</button>
                <button id="audioBtn" onclick="toggleAudio()">🔊 AUDIO: ON</button>
                <button id="resetBtn" onclick="resetReader()">⟲ RESET</button>
            </div>
            
            <div class="slider-box">
                <span>⏱️ Gap:</span>
                <input type="range" id="gapSlider" min="1000" max="4000" value="1500" oninput="updateGapDisplay(this.value)">
                <span id="gapVal">1500ms</span>
            </div>
            
            <div>
                <strong>📊 Progress:</strong>
                <div class="progress-container">
                    <div class="progress-bar" id="progressBar"></div>
                    <div class="progress-text" id="progressText">0/0</div>
                </div>
            </div>
        </div>
        
        <div class="section-box display-section">
            <h2>🌟 Now Reading</h2>
            <div id="displayArea">Ready to read... 📖</div>
        </div>
        
        <div class="status-msg" id="statusLabel">✨ Click PLAY to start reading typed words! ✨</div>
    </div>
</div>

<script>
    // Setup PDF.js worker path
    pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/2.16.105/pdf.worker.min.js';

    // --- LOGIN LOGIC CONFIGURATION ---
    // Change these values to whatever login credentials you want to give your friend!
    const DEMO_USER = "student123";
    const DEMO_PASS = "read123";

    function checkLogin() {
        const userIn = document.getElementById("username").value.trim();
        const passIn = document.getElementById("password").value;
        const errorDiv = document.getElementById("errorMsg");

        if (userIn === DEMO_USER && passIn === DEMO_PASS) {
            errorDiv.style.display = "none";
            
            // Personalize the text inside the header greeting
            document.getElementById("welcomeGreeting").innerText = `Hello, ${userIn}! Ready to learn? 🌈`;
            
            // Hide login, show main app cleanly
            document.getElementById("loginScreen").classList.add("hidden");
            document.getElementById("appContainer").classList.add("show");
        } else {
            errorDiv.style.display = "block";
        }
    }

    function handleLogout() {
        resetReader();
        // Clear login textboxes
        document.getElementById("username").value = "";
        document.getElementById("password").value = "";
        
        // Show login screen overlay back up
        document.getElementById("loginScreen").classList.remove("hidden");
        document.getElementById("appContainer").classList.remove("show");
    }

    // --- APPLICATION CORE CORE ENGINE ---
    let currentMode = "text"; 
    let fileWordsList = [];
    let words = [];
    let currentIndex = 0;
    let isPlaying = false;
    let audioEnabled = true;
    let timerId = null;
    let lastProcessedText = "";
    const synth = window.speechSynthesis;

    function updateGapDisplay(value) {
        document.getElementById("gapVal").innerText = value + "ms";
    }

    function switchMode(mode) {
        if (isPlaying) resetReader();
        currentMode = mode;
        document.getElementById("textModeBtn").classList.remove("active");
        document.getElementById("fileModeBtn").classList.remove("active");
        document.getElementById("textSection").classList.remove("active");
        document.getElementById("fileSection").classList.remove("active");

        if (mode === 'text') {
            document.getElementById("textModeBtn").classList.add("active");
            document.getElementById("textSection").classList.add("active");
            document.getElementById("statusLabel").innerText = "✨ Click PLAY to start reading typed words! ✨";
        } else {
            document.getElementById("fileModeBtn").classList.add("active");
            document.getElementById("fileSection").classList.add("active");
            document.getElementById("statusLabel").innerText = fileWordsList.length > 0 ? "🎉 File ready! Click PLAY to begin." : "✨ Please upload a document file to start! ✨";
        }
        resetReaderStates();
    }

    function handleFileSelect(input) {
        const file = input.files[0];
        if (!file) return;

        document.getElementById("fileNameDisplay").innerText = "⏳ Loading: " + file.name;
        document.getElementById("statusLabel").innerText = "⚙️ Extracting text, please wait...";
        fileWordsList = [];
        const fileExtension = file.name.split('.').pop().toLowerCase();

        if (fileExtension === 'pdf') processPDF(file);
        else if (fileExtension === 'docx') processWord(file);
        else {
            alert("❌ Unsupported file format!");
            resetReader();
        }
    }

    function processPDF(file) {
        const fileReader = new FileReader();
        fileReader.onload = function() {
            const typedarray = new Uint8Array(this.result);
            pdfjsLib.getDocument(typedarray).promise.then(function(pdf) {
                let countPromises = [];
                for (let i = 1; i <= pdf.numPages; i++) {
                    countPromises.push(pdf.getPage(i).then(p => p.getTextContent().then(tc => tc.items.map(item => item.str).join(" "))));
                }
                Promise.all(countPromises).then(pageTexts => finalizeFileText(pageTexts.join(" "), file.name));
            }).catch(() => { alert("Error reading PDF."); resetReader(); });
        };
        fileReader.readAsArrayBuffer(file);
    }

    function processWord(file) {
        const fileReader = new FileReader();
        fileReader.onload = function(e) {
            mammoth.extractRawText({arrayBuffer: e.target.result})
                .then(res => finalizeFileText(res.value, file.name))
                .catch(() => { alert("Error reading Word file."); resetReader(); });
        };
        fileReader.readAsArrayBuffer(file);
    }

    function finalizeFileText(text, filename) {
        fileWordsList = text.trim().split(/\s+/).filter(w => w.length > 0);
        if (fileWordsList.length === 0) {
            document.getElementById("fileNameDisplay").innerText = "⚠️ Empty File";
            return;
        }
        document.getElementById("fileNameDisplay").innerText = "✅ Loaded: " + filename;
        document.getElementById("statusLabel").innerText = "🎉 File uploaded! Click PLAY to begin.";
        resetReaderStates();
    }

    function toggleAudio() {
        audioEnabled = !audioEnabled;
        const audioBtn = document.getElementById("audioBtn");
        audioBtn.innerText = audioEnabled ? "🔊 AUDIO: ON" : "🔇 AUDIO: OFF";
        audioBtn.style.backgroundColor = audioEnabled ? "#2196F3" : "#999999";
        if (!audioEnabled) synth.cancel();
    }

    function togglePlay() {
        const playBtn = document.getElementById("playBtn");
        if (currentMode === "text") {
            const currentInput = document.getElementById("textInput").value.trim();
            if (lastProcessedText !== currentInput) {
                lastProcessedText = currentInput;
                words = currentInput.split(/\s+/).filter(w => w.length > 0);
                currentIndex = 0;
            }
        } else {
            words = fileWordsList;
        }

        if (words.length === 0) {
            alert(currentMode === "text" ? "⚠️ Please type text first!" : "⚠️ Please pick a file first!");
            return;
        }

        isPlaying = !isPlaying;

        if (isPlaying) {
            playBtn.innerText = "⏸ PAUSE";
            playBtn.style.backgroundColor = "#FF9800";
            readNextWord();
        } else {
            playBtn.innerText = "▶ PLAY";
            playBtn.style.backgroundColor = "#4CAF50";
            clearTimeout(timerId);
            synth.cancel();
        }
    }

    function readNextWord() {
        if (!isPlaying) return;
        if (currentIndex >= words.length) {
            const displayArea = document.getElementById("displayArea");
            displayArea.innerText = "🎉 Finished! Great Job! 🎉";
            displayArea.parentElement.style.backgroundColor = "#4CAF50";
            displayArea.style.color = "white";
            document.getElementById("playBtn").innerText = "▶ PLAY";
            document.getElementById("playBtn").style.backgroundColor = "#4CAF50";
            isPlaying = false;
            if (currentMode === "text") lastProcessedText = "";
            return;
        }

        let word = words[currentIndex];
        const displayArea = document.getElementById("displayArea");
        displayArea.innerText = word;
        displayArea.style.color = "white";
        displayArea.parentElement.style.backgroundColor = "#9C27B0";

        currentIndex++;
        updateProgress();

        let cleanWord = word.replace(/[^\x00-\x7F]/g, "").replace(/[^\w\s'-]/gi, ''); 
        if (audioEnabled && cleanWord.trim().length > 0) {
            synth.cancel(); 
            let utterance = new SpeechSynthesisUtterance(cleanWord);
            utterance.rate = 0.85; 
            synth.speak(utterance);
        }

        let gap = document.getElementById("gapSlider").value;
        timerId = setTimeout(readNextWord, gap);
    }

    function updateProgress() {
        const total = words.length;
        const pct = total > 0 ? (currentIndex / total) * 100 :
