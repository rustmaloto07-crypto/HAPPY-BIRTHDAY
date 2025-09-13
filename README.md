<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Birthday Letter</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: pink;
      overflow: hidden;
      font-family: Arial, sans-serif;
    }

    .letter {
      background: white;
      padding: 30px;
      border-radius: 15px;
      box-shadow: 0 5px 20px rgba(0,0,0,0.2);
      cursor: pointer;
      text-align: center;
      transition: transform 0.4s ease;
      max-width: 400px;
      z-index: 2;
    }

    .letter.open {
      transform: scale(1.1);
    }

    .message {
      display: none;
      font-size: 18px;
      line-height: 1.5;
    }

    .letter.open .message {
      display: block;
    }

    .letter.open .cover-text {
      display: none;
    }

    /* Hearts */
    .heart {
      position: absolute;
      color: red;
      font-size: 20px;
      animation: floatUp 5s linear infinite;
      opacity: 0.8;
    }

    @keyframes floatUp {
      0% {
        transform: translateY(0) scale(1);
        opacity: 1;
      }
      100% {
        transform: translateY(-100vh) scale(0.5);
        opacity: 0;
      }
    }
  </style>
</head>
<body>
  <div class="letter" id="letter">
    <div class="cover-text">📩 Open Me</div>
    <div class="message">
      Hi Timmie 💕<br>
      Happy bertday daad ma dasma kaw eme 🥰<br>
      Crush takaw gyapon pero nag aayaw na ako ih hehe 😅<br>
      Anyways, pi bertday! 🎉
    </div>
  </div>

  <script>
    const letter = document.getElementById("letter");

    letter.addEventListener("click", () => {
      letter.classList.toggle("open");
    });

    // Create floating hearts
    function createHeart() {
      const heart = document.createElement("div");
      heart.classList.add("heart");
      heart.textContent = "❤";
      document.body.appendChild(heart);

      // Random position
      heart.style.left = Math.random() * 100 + "vw";
      heart.style.fontSize = Math.random() * 20 + 15 + "px";

      // Animation duration random
      heart.style.animationDuration = (Math.random() * 3 + 2) + "s";

      // Remove after animation
      setTimeout(() => {
        heart.remove();
      }, 5000);
    }

    setInterval(createHeart, 300);
  </script>
</body>
</html>
