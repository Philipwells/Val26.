# Val26.
A special lovestory
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>For My Love ❤️</title>

  <style>
    body {
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", sans-serif;
      background: linear-gradient(135deg, #ff758c, #ff7eb3);
      color: white;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      text-align: center;
      overflow: hidden;
    }

    .container {
      max-width: 600px;
      padding: 20px;
      animation: fadeIn 2s ease-in-out;
    }

    h1 {
      font-size: 2.5em;
      margin-bottom: 10px;
    }

    h2 {
      font-weight: normal;
      margin-bottom: 20px;
    }

    p {
      font-size: 1.2em;
      line-height: 1.6;
      margin-bottom: 20px;
    }

    button {
      padding: 12px 25px;
      border: none;
      border-radius: 25px;
      background: white;
      color: #ff4f81;
      font-size: 1em;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover {
      background: #ffe3ec;
      transform: scale(1.05);
    }

    .heart {
      position: absolute;
      bottom: -20px;
      color: #ffdde1;
      font-size: 20px;
      animation: floatUp 5s linear infinite;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(30px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @keyframes floatUp {
      from {
        transform: translateY(0);
        opacity: 1;
      }
      to {
        transform: translateY(-100vh);
        opacity: 0;
      }
    }
  </style>
</head>

<body>

  <div class="container">
    <h1>💖 Boluwatife 💖</h1>
    <h2>From Olawale</h2>

    <p id="message">
      You are my happiness, my peace, and my biggest blessing.
    </p>

    <button onclick="nextMessage()">Click Me ❤️</button>
  </div>

  <script>
    const messages = [
      "You are my happiness, my peace, and my biggest blessing.",
      "Every day with you feels like a beautiful dream.",
      "Your smile lights up my whole world.",
      "I am grateful for your love and your heart.",
      "No matter what happens, I choose you.",
      "I love you today, tomorrow, and forever 💕"
    ];

    let index = 0;

    function nextMessage() {
      index = (index + 1) % messages.length;
      document.getElementById("message").innerText = messages[index];
      createHeart();
    }

    function createHeart() {
      const heart = document.createElement("div");
      heart.classList.add("heart");
      heart.innerHTML = "❤️";

      heart.style.left = Math.random() * 100 + "vw";
      heart.style.fontSize = Math.random() * 20 + 15 + "px";
      heart.style.animationDuration = Math.random() * 3 + 3 + "s";

      document.body.appendChild(heart);

      setTimeout(() => {
        heart.remove();
      }, 5000);
    }
  </script>

</body>
</html>
