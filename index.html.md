<!DOCTYPE html>  
<html lang="id">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>Mini Chat PeerJS</title>  
  <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>  
  <style>  
    * { box-sizing: border-box; font-family: Arial, sans-serif; }  
    body {  
      margin: 0;  
      background: #e5ddd5;  
      display: flex;  
      justify-content: center;  
      height: 100vh;  
    }  
    .chat-app {  
      width: 100%;  
      max-width: 480px;  
      background: #efeae2;  
      display: flex;  
      flex-direction: column;  
      height: 100%;  
      box-shadow: 0 4px 20px rgba(0,0,0,0.15);  
    }  
    .chat-header {  
      background: #075e54;  
      color: #fff;  
      padding: 12px 14px;  
    }  
    .header-top {  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
      margin-bottom: 8px;  
      gap: 8px;  
    }  
    .header-actions {  
      display: flex;  
      align-items: center;  
      gap: 6px;  
    }  
    .status-badge {  
      font-size: 11px;  
      background: rgba(255,255,255,0.18);  
      padding: 4px 8px;  
      border-radius: 99px;  
    }  
    .clear-btn {  
      background: rgba(255,255,255,0.16);  
      color: #fff;  
      border: none;  
      padding: 4px 8px;  
      border-radius: 6px;  
      font-size: 11px;  
      cursor: pointer;  
    }  
    .id-box {  
      background: rgba(0,0,0,0.2);  
      padding: 8px 10px;  
      border-radius: 8px;  
      font-size: 12px;  
      margin-bottom: 8px;  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
      gap: 8px;  
    }  
    .my-id {  
      font-weight: bold;  
      color: #a7f3d0;  
      word-break: break-all;  
    }  
    .connect-row {  
      display: flex;  
      gap: 6px;  
    }  
    .connect-row input {  
      flex: 1;  
      padding: 7px 10px;  
      border: none;  
      border-radius: 6px;  
      font-size: 12px;  
      outline: none;  
    }  
    .small-btn {  
      background: #25d366;  
      color: #062e16;  
      border: none;  
      padding: 7px 10px;  
      border-radius: 6px;  
      font-weight: bold;  
      font-size: 12px;  
      cursor: pointer;  
    }  
    .small-btn.disconnect {  
      background: #fca5a5;  
      color: #450a0a;  
    }  
    .copy-btn {  
      background: rgba(255,255,255,0.22);  
      color: #fff;  
      border: none;  
      padding: 4px 8px;  
      border-radius: 5px;  
      font-size: 11px;  
      cursor: pointer;  
      flex-shrink: 0;  
    }  
    .typing-bar {  
      min-height: 18px;  
      padding: 2px 14px 0;  
      font-size: 12px;  
      font-style: italic;  
      color: #075e54;  
    }  
    .chat-messages {  
      flex: 1;  
      padding: 10px 14px 14px;  
      overflow-y: auto;  
      display: flex;  
      flex-direction: column;  
      gap: 8px;  
    }  
    .bubble {  
      max-width: 78%;  
      padding: 8px 12px;  
      border-radius: 10px;  
      font-size: 14px;  
      line-height: 1.4;  
      word-wrap: break-word;  
    }  
    .bubble.me {  
      align-self: flex-end;  
      background: #d9fdd3;  
    }  
    .bubble.them {  
      align-self: flex-start;  
      background: #ffffff;  
    }  
    .bubble.system {  
      align-self: center;  
      background: rgba(255,255,255,0.75);  
      color: #4b5563;  
      font-size: 12px;  
      padding: 5px 10px;  
    }  
    .time {  
      display: block;  
      font-size: 10px;  
      color: #667781;  
      text-align: right;  
      margin-top: 4px;  
    }  
    .chat-input {  
      display: flex;  
      gap: 8px;  
      padding: 10px;  
      background: #f0f2f5;  
    }  
    .chat-input input {  
      flex: 1;  
      padding: 10px 14px;  
      border: none;  
      border-radius: 20px;  
      outline: none;  
      font-size: 14px;  
    }  
    .chat-input button {  
      background: #008069;  
      color: #fff;  
      border: none;  
      padding: 0 16px;  
      border-radius: 20px;  
      cursor: pointer;  
      font-weight: bold;  
    }  
  </style>  
</head>  
<body>  
  <div class="chat-app">  
    <div class="chat-header">  
      <div class="header-top">  
        <strong>Teman Ngobrol</strong>  
        <div class="header-actions">  
          <span id="connStatus" class="status-badge">Menyiapkan ID...</span>  
          <button id="clearChatBtn" class="clear-btn" type="button" title="Hapus riwayat">Hapus</button>  
        </div>  
      </div>  
  
      <div class="id-box">  
        <div>ID Kamu: <span id="myIdText" class="my-id">...</span></div>  
        <button id="copyIdBtn" class="copy-btn" type="button">Salin ID</button>  
      </div>  
  
      <div class="connect-row">  
        <input id="friendIdInput" type="text" placeholder="Tempel ID teman di sini..." />  
        <button id="connectBtn" class="small-btn" type="button">Hubungkan</button>  
      </div>  
    </div>  
  
    <div id="typingIndicator" class="typing-bar"></div>  
    <div id="messages" class="chat-messages"></div>  
  
    <form id="chatForm" class="chat-input">  
      <input id="msgInput" type="text" placeholder="Ketik pesan..." autocomplete="off" required />  
      <button type="submit">Kirim</button>  
    </form>  
  </div>  
  
  <script>  
    const STORAGE_KEY = "mini_chat_peerjs_history_v1";  
    const messagesEl = document.getElementById("messages");  
    const chatForm = document.getElementById("chatForm");  
    const msgInput = document.getElementById("msgInput");  
    const myIdText = document.getElementById("myIdText");  
    const copyIdBtn = document.getElementById("copyIdBtn");  
    const friendIdInput = document.getElementById("friendIdInput");  
    const connectBtn = document.getElementById("connectBtn");  
    const connStatus = document.getElementById("connStatus");  
    const typingIndicator = document.getElementById("typingIndicator");  
    const clearChatBtn = document.getElementById("clearChatBtn");  
  
    let chatData = loadHistory();  
    let activeConn = null;  
    let typingTimeout = null;  
    let lastTypingSent = 0;  
    let audioCtx = null;  
  
    function loadHistory() {  
      try {  
        const raw = localStorage.getItem(STORAGE_KEY);  
        return raw ? JSON.parse(raw) : [];  
      } catch {  
        return [];  
      }  
    }  
  
    function saveHistory() {  
      try {  
        localStorage.setItem(STORAGE_KEY, JSON.stringify(chatData.slice(-100)));  
      } catch {}  
    }  
  
    function playNotifSound() {  
      try {  
        const AudioContext = window.AudioContext || window.webkitAudioContext;  
        if (!AudioContext) return;  
        if (!audioCtx) audioCtx = new AudioContext();  
        if (audioCtx.state === "suspended") audioCtx.resume();  
  
        const osc = audioCtx.createOscillator();  
        const gain = audioCtx.createGain();  
        osc.type = "sine";  
        osc.frequency.setValueAtTime(880, audioCtx.currentTime);  
        osc.frequency.exponentialRampToValueAtTime(1174.66, audioCtx.currentTime + 0.12);  
  
        gain.gain.setValueAtTime(0.08, audioCtx.currentTime);  
        gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.16);  
  
        osc.connect(gain);  
        gain.connect(audioCtx.destination);  
        osc.start();  
        osc.stop(audioCtx.currentTime + 0.17);  
      } catch {}  
    }  
  
    const customId = "chat-" + Math.random().toString(36).substring(2, 7);  
    const peer = new Peer(customId);  
  
    function getNow() {  
      const d = new Date();  
      return d.toTimeString().slice(0, 5);  
    }  
  
    function escapeHtml(str) {  
      return str  
        .replace(/&/g, "&amp;")  
        .replace(/</g, "&lt;")  
        .replace(/>/g, "&gt;");  
    }  
  
    function addMessage(sender, text, persist = true) {  
      chatData.push({ sender, text, time: getNow() });  
      if (persist) saveHistory();  
      renderMessages();  
    }  
  
    function renderMessages() {  
      messagesEl.innerHTML = "";  
      chatData.forEach((msg) => {  
        const div = document.createElement("div");  
        div.className = `bubble ${msg.sender}`;  
        if (msg.sender === "system") {  
          div.textContent = msg.text;  
        } else {  
          div.innerHTML = `${escapeHtml(msg.text)}<span class="time">${msg.time}</span>`;  
        }  
        messagesEl.appendChild(div);  
      });  
      messagesEl.scrollTop = messagesEl.scrollHeight;  
    }  
  
    function setConnectedUI(connected) {  
      if (connected) {  
        connStatus.textContent = "Terhubung";  
        connectBtn.textContent = "Putuskan";  
        connectBtn.classList.add("disconnect");  
      } else {  
        connectBtn.textContent = "Hubungkan";  
        connectBtn.classList.remove("disconnect");  
        typingIndicator.textContent = "";  
      }  
    }  
  
    function setupConnection(conn) {  
      if (activeConn && activeConn.open && activeConn.peer !== conn.peer) {  
        activeConn.close();  
      }  
      activeConn = conn;  
  
      conn.on("open", () => {  
        setConnectedUI(true);  
        addMessage("system", `Terhubung dengan ${conn.peer}`, false);  
      });  
  
      conn.on("data", (data) => {  
        if (typeof data === "string") {  
          typingIndicator.textContent = "";  
          addMessage("them", data, true);  
          playNotifSound();  
        } else if (data && data.type === "typing") {  
          typingIndicator.textContent = "Teman sedang mengetik...";  
          clearTimeout(typingTimeout);  
          typingTimeout = setTimeout(() => {  
            typingIndicator.textContent = "";  
          }, 1500);  
        }  
      });  
  
      conn.on("close", () => {  
        if (activeConn === conn) activeConn = null;  
        connStatus.textContent = "Terputus";  
        setConnectedUI(false);  
        addMessage("system", "Koneksi teman terputus.", false);  
      });  
  
      conn.on("error", () => {  
        connStatus.textContent = "Error koneksi";  
        setConnectedUI(false);  
      });  
    }  
  
    peer.on("open", (id) => {  
      myIdText.textContent = id;  
      connStatus.textContent = "Siap terhubung";  
      if (chatData.length === 0) {  
        addMessage("system", "Bagikan ID Kamu ke teman atau masukkan ID teman lalu tekan Hubungkan.", false);  
      } else {  
        renderMessages();  
      }  
    });  
  
    peer.on("connection", (conn) => {  
      setupConnection(conn);  
    });  
  
    peer.on("error", (err) => {  
      connStatus.textContent = "Error koneksi";  
      addMessage("system", "Gagal terhubung: " + err.type, false);  
    });  
  
    copyIdBtn.addEventListener("click", () => {  
      const id = myIdText.textContent;  
      if (!id || id === "...") return;  
      navigator.clipboard?.writeText(id);  
      copyIdBtn.textContent = "Tersalin!";  
      setTimeout(() => (copyIdBtn.textContent = "Salin ID"), 1500);  
    });  
  
    connectBtn.addEventListener("click", () => {  
      if (activeConn && activeConn.open) {  
        activeConn.close();  
        activeConn = null;  
        connStatus.textContent = "Terputus";  
        setConnectedUI(false);  
        return;  
      }  
  
      const targetId = friendIdInput.value.trim();  
      if (!targetId) return;  
      connStatus.textContent = "Menghubungkan...";  
      const conn = peer.connect(targetId);  
      setupConnection(conn);  
    });  
  
    msgInput.addEventListener("input", () => {  
      if (!activeConn || !activeConn.open) return;  
      const now = Date.now();  
      if (now - lastTypingSent > 800) {  
        lastTypingSent = now;  
        activeConn.send({ type: "typing" });  
      }  
    });  
  
    chatForm.addEventListener("submit", (e) => {  
      e.preventDefault();  
      const text = msgInput.value.trim();  
      if (!text) return;  
  
      if (activeConn && activeConn.open) {  
        addMessage("me", text, true);  
        msgInput.value = "";  
        activeConn.send(text);  
      } else {  
        addMessage("system", "Belum terhubung ke teman. Hubungkan ID dulu agar pesan terkirim.", false);  
      }  
    });  
  
    clearChatBtn.addEventListener("click", () => {  
      chatData = [];  
      localStorage.removeItem(STORAGE_KEY);  
      renderMessages();  
    });  
  </script>  
</body>  
</html>  
