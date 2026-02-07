# valentine
#<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Valentine Surprise</title>
  <style>
    body {
      background: linear-gradient(to right, #ff9a9e, #fad0c4);
      font-family: Arial, sans-serif;
      text-align: center;
      overflow: hidden;
    }

    h1 {
      margin-top: 40px;
      font-size: 40px;
      color: #d6336c;
    }

    #typingText {
      font-size: 24px;
      margin-top: 60px;
      color: #6a1b4d;
      height: 30px;
    }

    .buttons {
      margin-top: 40px;
    }

    button {
      padding: 15px 30px;
      font-size: 20px;
      border: none;
      border-radius: 10px;
      cursor: pointer;
    }

    #yesBtn {
      background-color: #ff4d6d;
      color: white;
      margin-right: 20px;
    }

    #noBtn {
      background-color: #6c757d;
      color: white;
      position: absolute;
    }

    #celebrate {
      display: none;
      margin-top: 30px;
    }

    .floating {
      position: absolute;
      animation: floatUp 5s linear infinite;
      font-size: 30px;
    }

    @keyframes floatUp {
      from {
        bottom: 0;
        opacity: 1;
      }
      to {
        bottom: 100%;
        opacity: 0;
      }
    }
  </style>
</head>
<body>

<!-- 🎵 Background Music -->
<audio id="bgMusic" loop>
  <source src="PASTE_NIRA_NIRA_LINK_HERE" type="audio/mpeg">
</audio>

<div id="typingText"></div>

<h1 id="question" style="display:none;">Will you be my Valentine, Magi? 💖</h1>

<div class="buttons" id="buttons" style="display:none;">
  <button id="yesBtn">Yes 💕</button>
  <button id="noBtn">No 🙈</button>
</div>

<div id="celebrate">
  <h2>I Love You Magi 💘</h2>
  <h2>From Kirthick ❤️</h2>
  <img src="https://media.giphy.com/media/MDJ9IbxxvDUQM/giphy.gif" width="300"><br><br>
  <h2>🎈💖🎉💖🎈</h2>
</div>

<script>
  const text = "Magi… I have something to ask you 💕";
  let index = 0;
  const typingDiv = document.getElementById("typingText");
  const question = document.getElementById("question");
  const buttons = document.getElementById("buttons");

  function typeEffect() {
    if (index < text.length) {
      typingDiv.innerHTML += text.charAt(index);
      index++;
      setTimeout(typeEffect, 100);
    } else {
      question.style.display = "block";
      buttons.style.display = "block";
    }
  }

  typeEffect();

  const noBtn = document.getElementById("noBtn");
  const yesBtn = document.getElementById("yesBtn");
  const celebrate = document.getElementById("celebrate");
  const music = document.getElementById("bgMusic");

  noBtn.style.left = "55%";
  noBtn.style.top = "60%";

  noBtn.addEventListener("mouseover", () => {
    const x = Math.random() * (window.innerWidth - 100);
    const y = Math.random() * (window.innerHeight - 100);
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
  });

  yesBtn.addEventListener("click", () => {
    celebrate.style.display = "block";
    music.play();
    launchHearts();

    // 📳 Mobile vibration effect
    if (navigator.vibrate) {
      navigator.vibrate([200, 100, 200, 100, 300]);
    }
  });

  function launchHearts() {
    for (let i = 0; i < 30; i++) {
      const heart = document.createElement("div");
      heart.className = "floating";
      heart.innerHTML = "💖🎈🎉";
      heart.style.left = Math.random() * window.innerWidth + "px";
      heart.style.animationDuration = (Math.random() * 3 + 2) + "s";
      document.body.appendChild(heart);

      setTimeout(() => {
        heart.remove();
      }, 5000);
    }
  }
</script>

</body>
</html>
