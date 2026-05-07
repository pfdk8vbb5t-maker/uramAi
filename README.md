<!DOCTYPE html>
<html lang="mn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>UramAI</title>

    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">

    <style>
        body {
            font-family: Arial;
            background: linear-gradient(135deg, #0f172a, #1e1b4b);
            color: white;
            height: 100vh;
            margin: 0;
            display: flex;
            flex-direction: column;
        }

        .chat {
            flex: 1;
            overflow-y: auto;
            padding: 20px;
        }

        .msg {
            padding: 10px;
            margin: 10px 0;
            border-radius: 10px;
            max-width: 80%;
        }

        .user {
            background: rgba(255,255,255,0.1);
            margin-left: auto;
        }

        .ai {
            background: rgba(139,92,246,0.3);
        }

        .input-box {
            display: flex;
            padding: 10px;
            gap: 10px;
            background: rgba(255,255,255,0.05);
        }

        input {
            flex: 1;
            padding: 10px;
            border-radius: 10px;
            border: none;
            outline: none;
        }

        button {
            padding: 10px 15px;
            border: none;
            border-radius: 10px;
            background: #7c3aed;
            color: white;
            cursor: pointer;
        }
    </style>
</head>

<body>

<div class="chat" id="chat">
    <div class="msg ai">Сайн уу 😊 Би UramAI байна. Юу туслах вэ?</div>
</div>

<div class="input-box">
    <input id="input" placeholder="Мессеж бич..." />
    <button onclick="send()">Илгээх</button>
</div>

<script>
const API_KEY = "YOUR_API_KEY_HERE";

async function send() {
    const input = document.getElementById("input");
    const chat = document.getElementById("chat");

    const text = input.value.trim();
    if (!text) return;

    // user message
    chat.innerHTML += `<div class="msg user">${text}</div>`;
    input.value = "";
    chat.scrollTop = chat.scrollHeight;

    try {
        const res = await fetch(
            `https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=${API_KEY}`,
            {
                method: "POST",
                headers: {"Content-Type":"application/json"},
                body: JSON.stringify({
                    contents: [{
                        parts: [{
                            text: "Чи UramAI нэртэй найрсаг туслах. Монгол хэлээр хариул. Хэрэглэгч: " + text
                        }]
                    }]
                })
            }
        );

        const data = await res.json();

        const reply =
            data?.candidates?.[0]?.content?.parts?.[0]?.text ||
            "Уучлаарай, алдаа гарлаа.";

        chat.innerHTML += `<div class="msg ai">${reply}</div>`;
        chat.scrollTop = chat.scrollHeight;

    } catch (err) {
        chat.innerHTML += `<div class="msg ai">Холболтын алдаа гарлаа 😢</div>`;
    }
}

document.getElementById("input").addEventListener("keypress", e => {
    if (e.key === "Enter") send();
});
</script>

</body>
</html>
