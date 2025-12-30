<?php
if (isset($_GET['uid']) && isset($_GET['region'])) {
    $uid = $_GET['uid'];
    $region = $_GET['region'];
    $api = "https://your-visit-api-link-here/$region/$uid";
    header("Content-Type: application/json");
    echo file_get_contents($api);
    exit();
}
?>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Free Fire Visit Bot</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@500&display=swap');

    body {
      font-family: 'Orbitron', sans-serif;
      background: linear-gradient(90deg, #00ff90, #00cfff);
      color: #fff;
      text-align: center;
      padding: 40px 20px;
    }

    form {
      background: linear-gradient(135deg, #013220, #00695c);
      padding: 30px;
      border-radius: 20px;
      display: inline-block;
      box-shadow: 0 0 20px #0ff;
      max-width: 90%;
    }

    .title-row {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 10px;
      margin-bottom: 20px;
    }

    .title-row img {
      width: 40px;
      height: auto;
      filter: drop-shadow(0 0 10px #8b5cf6);
    }

    h1 {
      font-size: 2.2em;
      color: #c084fc;
      text-shadow: 0 0 10px #8b5cf6;
    }

    label {
      display: block;
      margin-top: 15px;
      font-size: 16px;
      color: #72ff72;
    }

    input, select {
      padding: 15px;
      margin: 10px auto;
      font-size: 18px;
      border: 2px solid #ff00ff;
      border-radius: 12px;
      background: #000;
      color: #0ff;
      width: 250px;
      box-shadow: 0 0 12px #ff00ff;
      display: block;
    }

    button {
      background: linear-gradient(to right, #ff00ff, #00f0ff);
      color: #fff;
      padding: 15px 30px;
      margin-top: 20px;
      font-size: 18px;
      border: none;
      border-radius: 12px;
      cursor: pointer;
      font-weight: bold;
      box-shadow: 0 0 20px #0ff;
    }

    button:hover {
      box-shadow: 0 0 40px #0ff, 0 0 60px #ff00ff;
    }

    .response {
      margin-top: 30px;
      background-color: rgba(0, 0, 0, 0.8);
      padding: 25px;
      border-radius: 12px;
      box-shadow: 0 0 25px #0ff;
      display: none;
      color: #0ff;
      font-size: 1.1em;
    }

    .bottom-buttons {
      margin-top: 30px;
    }

    .bottom-buttons a {
      margin: 10px;
      padding: 10px 20px;
      display: inline-block;
      background: #0ff;
      color: #000;
      border-radius: 10px;
      text-decoration: none;
      font-weight: bold;
      box-shadow: 0 0 10px #0ff;
    }
  </style>
</head>
<body>

  <form id="likeForm">
    <div class="title-row">
      <img src="icon.png" alt="icon" />
      <h1>Free Fire Like Bot</h1>
      <img src="icon.png" alt="icon" />
    </div>

    <label for="uid">🎮 Player UID:</label>
    <input type="text" id="uid" placeholder="Enter your UID" required />

    <label for="region">🌍 Server Region:</label>
    <select id="region">
      <option value="ind">🇮🇳 INDIA</option>
      <option value="us">🇺🇸 USA</option>
      <option value="br">🇧🇷 BRAZIL</option>
      <option value="th">🇹🇭 THAILAND</option>
    </select>

    <button type="submit">✨ MAGIC VISIT BUTTON ✨</button>
  </form>

  <div class="response" id="responseBox"></div>

  <div class="bottom-buttons">
    <a href="https://t.me/TEAM_JENIL" target="_blank">📢 Telegram Creator</a>
    <a href="#">👨‍💻</a>
  </div>

  <script>
    document.getElementById("likeForm").addEventListener("submit", async function (e) {
      e.preventDefault();

      const uid = document.getElementById("uid").value;
      const region = document.getElementById("region").value;
      const apiUrl = `?uid=${uid}&region=${region}`; // same file as PHP handler

      const responseBox = document.getElementById("responseBox");
      responseBox.style.display = "block";
      responseBox.innerHTML = "<b>⏳ Please wait...</b>";

      try {
        const res = await fetch(apiUrl);
        const data = await res.json();

        if (data && data.nickname) {
          responseBox.innerHTML = `
            <b>✅ Visit Sent Successfully!</b><br /><br />
            👤 <b>Name:</b> ${data.nickname}<br />
            🌍 <b>Region:</b> ${data.region}<br />
            🎯 <b>Level:</b> ${data.level}<br />
            👍 <b>Likes:</b> ${data.likes}<br />
            🚀 <b>Success:</b> ${data.success}<br />
            ❌ <b>Fail:</b> ${data.fail}
          `;
        } else {
          responseBox.innerHTML = "❌ Invalid response from server.";
        }
      } catch (error) {
        responseBox.innerHTML = "❌ Error contacting API.";
        console.error(error);
      }
    });
  </script>
</body>
</html>