[index.html](https://github.com/user-attachments/files/35687279/index.html)

<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Udah Siap Belum?</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      overflow: hidden;
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: "Trebuchet MS", sans-serif;
      background: linear-gradient(135deg, #ffe0ec, #f9d5ff, #d9eaff);
    }

    .container {
      text-align: center;
      padding: 30px;
      width: 90%;
      max-width: 600px;
    }

    .sticker {
      font-size: 75px;
      margin-bottom: 20px;
      animation: bounce 1.5s infinite;
    }

    h1 {
      color: #743b70;
      font-size: clamp(28px, 6vw, 43px);
      margin-bottom: 35px;
    }

    .buttons {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 20px;
      flex-wrap: wrap;
    }

    button {
      border: none;
      border-radius: 30px;
      padding: 15px 28px;
      font-size: 18px;
      font-weight: bold;
      cursor: pointer;
      transition: transform 0.2s ease;
      box-shadow: 0 5px 12px rgba(0, 0, 0, 0.12);
    }

    button:hover {
      transform: scale(1.08);
    }

    #yesButton {
      color: white;
      background: #ff6b9d;
    }

    #noButton {
      color: #743b70;
      background: white;
    }

    .note {
      margin-top: 30px;
      color: #895b83;
      font-size: 14px;
    }

    @keyframes bounce {
      0%, 100% {
        transform: translateY(0);
      }
      50% {
        transform: translateY(-12px);
      }
    }

    @media (max-width: 480px) {
      .buttons {
        gap: 15px;
      }

      button {
        font-size: 16px;
        padding: 13px 22px;
      }
    }
  </style>
</head>

<body>

  <audio id="backgroundMusic" loop>
    <source src="rollerblade.mp3" type="audio/mpeg">
  </audio>

  <main class="container">
    <div class="sticker">💌</div>

    <h1>Udah siiiapppp belumm?</h1>

    <div class="buttons">
      <button id="yesButton">Sudah! ❤️</button>
      <button id="noButton">Belum nih 🙈</button>
    </div>

    <p class="note"> awas aja kalo pilih jawaban yang salah 👀</p>
  </main>

  <script>
    const yesButton = document.getElementById("yesButton");
    const noButton = document.getElementById("noButton");
    const music = document.getElementById("backgroundMusic");

    // Mengatur volume lagu
    music.volume = 0.5;

    // Mencoba memutar lagu saat website dibuka
    window.addEventListener("load", function () {
      music.play().catch(function () {
        // Browser mungkin meminta interaksi pengguna
        console.log("Klik layar untuk mulai memutar lagu.");
      });
    });

    // Jika autoplay diblokir, lagu mulai setelah interaksi pertama
    document.addEventListener("click", function () {
      if (music.paused) {
        music.play().catch(function () {});
      }
    }, { once: true });

    // Tombol SUDAH langsung menuju Canva
    yesButton.addEventListener("click", function () {
      window.location.href =
        "https://www.canva.com/design/DAHcBqvdNp8/NvN4-iO8Za9fsDsEh2ph-g/edit";
    });

    // Tombol BELUM selalu kabur
    function moveNoButton() {
      const padding = 15;

      const maxX = window.innerWidth - noButton.offsetWidth - padding;
      const maxY = window.innerHeight - noButton.offsetHeight - padding;

      const randomX = Math.max(
        padding,
        Math.random() * maxX
      );

      const randomY = Math.max(
        padding,
        Math.random() * maxY
      );

      noButton.style.position = "fixed";
      noButton.style.left = randomX + "px";
      noButton.style.top = randomY + "px";
      noButton.style.zIndex = "999";
    }

    // Kabur saat kursor mendekat
    noButton.addEventListener("mouseenter", moveNoButton);

    // Kabur saat disentuh di HP
    noButton.addEventListener("touchstart", function (event) {
      event.preventDefault();
      moveNoButton();
    }, { passive: false });

    // Kabur juga jika berhasil diklik
    noButton.addEventListener("click", function (event) {
      event.preventDefault();
      moveNoButton();
    });
  </script>

</body>
</html>
