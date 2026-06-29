<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Asystent AI (BI)</title>
    <style>
        /* ---------- RESET I PODSTAWY ---------- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
            background: #0d0d0d;
            color: #e5e5e5;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        /* ---------- KONTENER ---------- */
        .chat-container {
            width: 100%;
            max-width: 820px;
            height: 96vh;
            max-height: 900px;
            background: #1a1a1a;
            border-radius: 24px;
            display: flex;
            flex-direction: column;
            overflow: hidden;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.8);
            border: 1px solid #2a2a2a;
        }

        /* ---------- HEADER ---------- */
        .chat-header {
            padding: 18px 24px;
            border-bottom: 1px solid #2a2a2a;
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-shrink: 0;
        }

        .chat-header-left {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .chat-header .logo {
            width: 32px;
            height: 32px;
            background: linear-gradient(135deg, #6c63ff, #3b82f6);
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 14px;
            color: #fff;
        }

        .chat-header h1 {
            font-size: 18px;
            font-weight: 600;
            letter-spacing: -0.3px;
            color: #f0f0f0;
        }

        .chat-header .status {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 13px;
            color: #888;
        }

        .chat-header .status-dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: #22c55e;
            display: inline-block;
        }

        .header-actions {
            display: flex;
            gap: 6px;
        }

        .header-actions button {
            background: none;
            border: none;
            color: #888;
            font-size: 18px;
            cursor: pointer;
            padding: 4px 8px;
            border-radius: 6px;
            transition: 0.2s;
        }

        .header-actions button:hover {
            background: #2a2a2a;
            color: #fff;
        }

        /* ---------- MESSAGES ---------- */
        .messages {
            flex: 1;
            overflow-y: auto;
            padding: 20px 24px 12px;
            display: flex;
            flex-direction: column;
            gap: 20px;
            scroll-behavior: smooth;
        }

        .messages::-webkit-scrollbar {
            width: 5px;
        }
        .messages::-webkit-scrollbar-track {
            background: transparent;
        }
        .messages::-webkit-scrollbar-thumb {
            background: #333;
            border-radius: 10px;
        }

        /* ---------- WIADOMOŚCI ---------- */
        .message {
            display: flex;
            gap: 14px;
            max-width: 92%;
            animation: fadeIn 0.3s ease;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(8px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .message.user {
            align-self: flex-end;
            flex-direction: row-reverse;
        }

        .message.assistant {
            align-self: flex-start;
        }

        .message .avatar {
            width: 32px;
            height: 32px;
            border-radius: 50%;
            flex-shrink: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 14px;
            font-weight: 600;
        }

        .message.user .avatar {
            background: #2a2a2a;
            color: #fff;
            border: 1px solid #3a3a3a;
        }

        .message.assistant .avatar {
            background: linear-gradient(135deg, #6c63ff, #3b82f6);
            color: #fff;
        }

        .message .bubble {
            background: #242424;
            padding: 12px 16px;
            border-radius: 16px;
            line-height: 1.65;
            font-size: 15px;
            color: #e5e5e5;
            word-break: break-word;
            border: 1px solid #2a2a2a;
        }

        .message.user .bubble {
            background: #2a2a2a;
            border-color: #3a3a3a;
        }

        .message .bubble .source {
            display: block;
            margin-top: 10px;
            font-size: 12px;
            color: #6b7280;
            border-top: 1px solid #2a2a2a;
            padding-top: 10px;
        }

        .message .bubble .source a {
            color: #6c63ff;
            text-decoration: none;
        }

        .message .bubble .source a:hover {
            text-decoration: underline;
        }

        /* ---------- DISCLAIMER ---------- */
        .disclaimer {
            font-size: 12px;
            color: #6b7280;
            text-align: center;
            padding: 8px 16px 4px;
            border-top: 1px solid #2a2a2a;
            background: #1a1a1a;
            flex-shrink: 0;
            line-height: 1.5;
        }

        .disclaimer span {
            opacity: 0.7;
        }

        /* ---------- TYPING INDICATOR ---------- */
        .typing-indicator {
            display: none;
            align-self: flex-start;
            gap: 14px;
            padding: 4px 0;
        }

        .typing-indicator.visible {
            display: flex;
        }

        .typing-indicator .avatar {
            width: 32px;
            height: 32px;
            border-radius: 50%;
            background: linear-gradient(135deg, #6c63ff, #3b82f6);
            display: flex;
            align-items: center;
            justify-content: center;
            color: #fff;
            font-size: 14px;
            flex-shrink: 0;
        }

        .typing-dots {
            display: flex;
            gap: 5px;
            background: #242424;
            padding: 14px 20px;
            border-radius: 16px;
            border: 1px solid #2a2a2a;
        }

        .typing-dots span {
            width: 8px;
            height: 8px;
            background: #555;
            border-radius: 50%;
            animation: blink 1.4s infinite both;
        }

        .typing-dots span:nth-child(2) {
            animation-delay: 0.2s;
        }
        .typing-dots span:nth-child(3) {
            animation-delay: 0.4s;
        }

        @keyframes blink {
            0%,
            80%,
            100% {
                opacity: 0.2;
                transform: scale(0.8);
            }
            40% {
                opacity: 1;
                transform: scale(1.1);
            }
        }

        /* ---------- INPUT ---------- */
        .input-area {
            padding: 16px 24px 12px;
            border-top: 1px solid #2a2a2a;
            flex-shrink: 0;
            background: #1a1a1a;
        }

        .input-wrapper {
            display: flex;
            gap: 12px;
            background: #242424;
            border-radius: 16px;
            padding: 6px 6px 6px 18px;
            border: 1px solid #2a2a2a;
            transition: border-color 0.2s;
        }

        .input-wrapper:focus-within {
            border-color: #6c63ff;
        }

        .input-wrapper input {
            flex: 1;
            background: transparent;
            border: none;
            outline: none;
            color: #e5e5e5;
            font-size: 15px;
            padding: 10px 0;
            font-family: inherit;
        }

        .input-wrapper input::placeholder {
            color: #555;
        }

        .input-wrapper button {
            background: #6c63ff;
            border: none;
            color: #fff;
            width: 44px;
            height: 44px;
            border-radius: 12px;
            font-size: 20px;
            cursor: pointer;
            transition: 0.2s;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .input-wrapper button:hover {
            background: #7b72ff;
            transform: scale(1.02);
        }

        .input-wrapper button:disabled {
            opacity: 0.4;
            cursor: not-allowed;
            transform: none;
        }

        .input-footer {
            display: flex;
            justify-content: space-between;
            margin-top: 10px;
            font-size: 12px;
            color: #555;
        }

        .input-footer button {
            background: none;
            border: none;
            color: #e5e5e5;
            cursor: pointer;
            font-size: 12px;
            padding: 4px 12px;
            border-radius: 6px;
            transition: 0.2s;
            background: #2a2a2a;
            border: 1px solid #3a3a3a;
        }

        .input-footer button:hover {
            background: #3a3a3a;
            border-color: #4a4a4a;
            color: #fff;
            transform: scale(1.02);
        }

        .input-footer button:active {
            transform: scale(0.96);
        }

        /* ---------- RESPONSYWNOSC ---------- */
        @media (max-width: 600px) {
            .chat-container {
                border-radius: 0;
                height: 100vh;
                max-height: none;
            }
            .messages {
                padding: 16px;
            }
            .input-area {
                padding: 12px 16px 12px;
            }
            .message {
                max-width: 98%;
            }
        }
    </style>
</head>
<body>

    <div class="chat-container">

        <!-- HEADER -->
        <header class="chat-header">
            <div class="chat-header-left">
                <div class="logo">AI</div>
                <h1>Asystent AI (BI)</h1>
                <div class="status">
                    <span class="status-dot"></span>
                    online
                </div>
            </div>
            <div class="header-actions">
                <button id="newChatBtn" title="Nowa rozmowa">➕</button>
            </div>
        </header>

        <!-- MESSAGES -->
        <div class="messages" id="messages">
            <!-- Wiadomości będą dodawane tutaj przez JS -->
        </div>

        <!-- TYPING INDICATOR -->
        <div class="typing-indicator" id="typingIndicator">
            <div class="avatar">AI</div>
            <div class="typing-dots">
                <span></span><span></span><span></span>
            </div>
        </div>

        <!-- INPUT -->
        <div class="input-area">
            <div class="input-wrapper">
                <input type="text" id="userInput" placeholder="Zadaj pytanie..." autofocus />
                <button id="sendBtn" title="Wyślij">➤</button>
            </div>
            <div class="input-footer">
                <span style="color:white; font-size:11px;">AI może popełniać błędy. Sprawdzaj ważne informacje.</span>
                <button id="clearBtn">🗑️ Wyczyść historię</button>
            </div>
        </div>

        <!-- DISCLAIMER -->
        <div class="disclaimer">
            <span>⚠️ AI może halucynować. Zawsze weryfikuj krytyczne informacje.</span>
        </div>

    </div>

    <script>
        // ================================================================
        // KONFIGURACJA
        // ================================================================
        const API_URL = 'http://localhost:5000/api/ask'; // <- TWÓJ ENDPOINT .NET
        // Na razie symulacja odpowiedzi (dla testu offline)
        const USE_MOCK = true; // ustaw na false, gdy backend gotowy

        // ================================================================
        // STAN
        // ================================================================
        const messagesContainer = document.getElementById('messages');
        const userInput = document.getElementById('userInput');
        const sendBtn = document.getElementById('sendBtn');
        const clearBtn = document.getElementById('clearBtn');
        const newChatBtn = document.getElementById('newChatBtn');
        const typingIndicator = document.getElementById('typingIndicator');

        let isProcessing = false;

        // ================================================================
        // POMOCNICZE
        // ================================================================
        function scrollToBottom() {
            messagesContainer.scrollTop = messagesContainer.scrollHeight;
        }

        function addMessage(role, content, source = null) {
            const div = document.createElement('div');
            div.className = `message ${role}`;

            const avatar = document.createElement('div');
            avatar.className = 'avatar';
            avatar.textContent = role === 'user' ? '👤' : 'AI';

            const bubble = document.createElement('div');
            bubble.className = 'bubble';
            bubble.innerHTML = content.replace(/\n/g, '<br>');

            if (source) {
                const src = document.createElement('div');
                src.className = 'source';
                src.innerHTML = `📎 Źródło: <a href="#" onclick="return false;">${source}</a>`;
                bubble.appendChild(src);
            }

            div.appendChild(avatar);
            div.appendChild(bubble);
            messagesContainer.appendChild(div);
            scrollToBottom();
        }

        function addWelcomeMessage() {
            const welcome = `Witaj! 👋\n\nJestem Asystentem AI (BI). Postaram się udzielić odpowiedzi na podstawie dostępnej wiedzy.`;
            addMessage('assistant', welcome);
        }

        // ================================================================
        // TYPING INDICATOR
        // ================================================================
        function showTyping() {
            typingIndicator.classList.add('visible');
            scrollToBottom();
        }

        function hideTyping() {
            typingIndicator.classList.remove('visible');
        }

        // ================================================================
        // WYSYŁANIE PYTANIA
        // ================================================================
        async function sendMessage() {
            const question = userInput.value.trim();
            if (!question || isProcessing) return;

            // Dodaj pytanie użytkownika
            addMessage('user', question);
            userInput.value = '';
            userInput.focus();

            isProcessing = true;
            sendBtn.disabled = true;

            // Pokaż animację pisania
            showTyping();

            try {
                let answer, source;

                if (USE_MOCK) {
                    // 🔹 SYMULACJA (do testów offline)
                    await new Promise(resolve => setTimeout(resolve, 1200 + Math.random() * 800));
                    answer = `To jest symulowana odpowiedź na pytanie: "${question}".\n\nGdy podłączysz backend .NET, tutaj pojawi się prawdziwa odpowiedź z Twojej bazy wiedzy.`;
                    source = 'symulacja_dokumentu.pdf';
                } else {
                    // 🔹 PRAWDZIWE ZAPYTANIE DO BACKENDU
                    const response = await fetch(API_URL, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify({ question: question })
                    });

                    if (!response.ok) {
                        throw new Error(`Błąd API: ${response.status}`);
                    }

                    const data = await response.json();
                    answer = data.answer || 'Brak odpowiedzi.';
                    source = data.source || null;
                }

                // Ukryj animację
                hideTyping();

                // Dodaj odpowiedź asystenta
                addMessage('assistant', answer, source);

            } catch (error) {
                hideTyping();
                addMessage('assistant', `❌ Wystąpił błąd: ${error.message}`);
                console.error('Błąd:', error);
            } finally {
                isProcessing = false;
                sendBtn.disabled = false;
                userInput.focus();
            }
        }

        // ================================================================
        // NOWA ROZMOWA / WYCZYŚĆ
        // ================================================================
        function clearChat() {
            messagesContainer.innerHTML = '';
            addWelcomeMessage();
            userInput.value = '';
            userInput.focus();
        }

        // ================================================================
        // EVENTY
        // ================================================================
        sendBtn.addEventListener('click', sendMessage);

        userInput.addEventListener('keydown', (e) => {
            if (e.key === 'Enter' && !e.shiftKey) {
                e.preventDefault();
                sendMessage();
            }
        });

        clearBtn.addEventListener('click', clearChat);
        newChatBtn.addEventListener('click', clearChat);

        // ================================================================
        // START
        // ================================================================
        // Powitanie
        addWelcomeMessage();

        // Focus na polu tekstowym
        userInput.focus();

        // Log w konsoli
        console.log('💬 Asystent AI (BI) uruchomiony!');
        console.log(`🔹 Tryb: ${USE_MOCK ? 'SYMULACJA (offline)' : 'API: ' + API_URL}`);
        console.log('🔹 Aby przełączyć na tryb API, zmień USE_MOCK na false i ustaw poprawny endpoint.');
    </script>

</body>
</html>