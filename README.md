# happy-new-year
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Happy New Year 🤍</title>

  <!-- Google Font -->
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=Great+Vibes&display=swap" rel="stylesheet">

  <style>
    body {
      margin: 0;
      padding: 0;
      background: linear-gradient(135deg, #ffd1dc, #ffffff, #fff1b8);
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      overflow: hidden;
      color: #b08d57;
    }

    .container {
      text-align: center;
      animation: fadeIn 2s ease;
    }

    .credit {
      font-family: 'Playfair Display', serif;
      font-size: 0.9em;
      color: #d4af37;
      letter-spacing: 2px;
      margin-bottom: 15px;
      opacity: 0.8;
    }

    h1 {
      font-family: 'Playfair Display', serif;
      font-size: 3em;
      color: #d4af37;
      letter-spacing: 3px;
    }

    .name {
      font-family: 'Great Vibes', cursive;
      font-size: 3.2em;
      color: #f4a6b8;
      margin-top: 10px;
    }

    .heart {
      font-size: 1.8em;
      margin-top: 5px;
    }

    .year {
      font-family: 'Playfair Display', serif;
      font-size: 4.5em;
      color: #ffffff;
      text-shadow: 0 0 15px #d4af37;
      margin-top: 20px;
    }

    p {
      font-family: 'Playfair Display', serif;
      font-size: 1.1em;
      color: #7a5c3e;
      margin-top: 15px;
    }

    @keyframes fadeIn {
      from {
        opacity: 0;
        transform: translateY(30px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .sparkle {
      position: absolute;
      width: 6px;
      height: 6px;
      background: gold;
      border-radius: 50%;
      animation: sparkle 1.5s infinite;
    }

    @keyframes sparkle {
      0% {
        transform: scale(1);
        opacity: 1;
      }
      100% {
        transform: scale(3);
        opacity: 0;
      }
    }
  </style>
</head>
<body>

  <div class="container">
    <!-- CREDIT -->
    <div class="credit">happy new year<br>- by darnell</div>

    <h1>HAPPY NEW YEAR</h1>

    <div class="name">Alexandra Christabelle</div>
    <div class="heart">🤍</div>

    <div class="year" id="year"></div>

    <p>May this year be filled with love, joy, and beautiful moments ✨</p>
  </div>

  <script>
    const year = new Date().getFullYear();
    document.getElementById("year").innerText = year;

    function sparkle() {
      const s = document.createElement("div");
      s.className = "sparkle";
      s.style.left = Math.random() * window.innerWidth + "px";
      s.style.top = Math.random() * window.innerHeight + "px";
      document.body.appendChild(s);

      setTimeout(() => s.remove(), 1500);
    }

    setInterval(sparkle, 250);
  </script>

</body>
</html>
