<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Hadiah Spesial Buat Kamu!</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #111;
      color: white;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      text-align: center;
      overflow: hidden;
    }
    .container {
      max-width: 400px;
      padding: 20px;
    }
    #loading {
      font-size: 20px;
    }
    #prank {
      display: none;
      font-size: 50px;
      font-weight: bold;
      color: #ff3b3b;
      animation: shake 0.3s infinite;
    }
    .progress {
      width: 100%;
      height: 20px;
      background: #333;
      border-radius: 10px;
      margin: 20px 0;
      overflow: hidden;
    }
    .bar {
      height: 100%;
      width: 0%;
      background: #00ff88;
      transition: width 0.2s;
    }
    @keyframes shake {
      0% { transform: translate(2px, 2px); }
      25% { transform: translate(-2px, -2px); }
      50% { transform: translate(2px, -2px); }
      75% { transform: translate(-2px, 2px); }
      100% { transform: translate(2px, 2px); }
    }
    button {
      padding: 12px 24px;
      font-size: 18px;
      background: #00ff88;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      margin-top: 20px;
    }
  </style>
</head>
<body>
  <div class="container">
    <div id="awal">
      <h1>🎁 Selamat! 🎁</h1>
      <p>Kamu dapat hadiah iPhone 15 Pro Max!</p>
      <p>Klik tombol di bawah untuk klaim hadiahmu</p>
      <button onclick="mulaiPrank()">KLAIM SEKARANG</button>
    </div>

    <div id="loading" style="display:none;">
      <p>Memverifikasi data kamu...</p>
      <div class="progress"><div class="bar" id="bar"></div></div>
      <p id="persen">0%</p>
    </div>

    <div id="prank">
      KENA PRANK 😜<br>
      <span style="font-size:20px; color:white;">Hati-hati ya klik link sembarangan!</span>
    </div>
  </div>

  <script>
    function mulaiPrank() {
      document.getElementById('awal').style.display = 'none';
      document.getElementById('loading').style.display = 'block';
      
