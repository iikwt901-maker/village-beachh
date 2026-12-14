
# village-beachh
illage Beach Game
from flask import Flask, send_from_directory
import os

app = Flask(__name__)

@app.route("/")
def home():
    return send_from_directory(".", "index.html")

@app.route("/health")
def health():
    return {"status": "ok"}

if __name__ == "__main__":
    port = int(os.environ.get("PORT", 10000))
    app.run(host="0.0.0.0", port=port)<!DOCTYPE html>

<html lang="ar" dir="rtl">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>شاطئ القرية</title>

<style>

*{box-sizing:border-box}

body{

 margin:0;

 font-family:Arial,sans-serif;

 color:white;

 text-align:center;

 background:linear-gradient(#62c7ed 0%,#b8e9ed 35%,#168bb1 36%,#07516f 100%);

 min-height:100vh;

}

header{padding:22px;background:#07516fcc}

h1{margin:0;font-size:30px}

.stats{display:flex;justify-content:center;gap:12px;flex-wrap:wrap;padding:15px}

.stat,.panel{background:#063d59cc;padding:14px;border-radius:14px}

.island{

 margin:35px auto 20px;

 width:260px;height:150px;

 background:#e7d18a;

 border-radius:50%;

 box-shadow:0 12px 0 #26965c;

 position:relative;

}

.palm{font-size:65px;position:absolute;top:-48px;left:95px}

.boat{font-size:55px;padding:12px}

.panel{max-width:440px;margin:20px auto;padding:20px}

button{

 border:0;border-radius:10px;padding:13px 20px;

 margin:6px;background:#f5c34c;color:#263746;

 font-size:17px;font-weight:bold;cursor:pointer

}

button:active{transform:scale(.97)}

#message{min-height:25px;color:#ffe28b}

</style>

</head>

<body>

<header>

<h1>🏝️ شاطئ القرية</h1>

<p>مرحباً بك في عالم الصيد والمغامرات</p>

</header>

<div class="stats">

<div class="stat">👤 اللاعب: ALI</div>

<div class="stat">🪙 العملات: <span id="coins">100</span></div>

<div class="stat">🐟 الأسماك: <span id="fish">0</span></div>

</div>

<div class="island">

<div class="palm">🌴</div>

</div>

<div class="boat">🚤</div>

<div class="panel">

<h2>🎣 منطقة الصيد</h2>

<p>استمتع بالصيد في مياه شاطئ القرية</p>

<button onclick="fishNow()">ابدأ الصيد</button>

<p id="message">أهلاً بك في الجزيرة!</p>

</div>

<div class="panel">

<h2>🛶 القوارب</h2>

<p>قاربك الحالي: قارب صغير</p>

<button onclick="buyBoat()">تطوير القارب - 50 عملة</button>

</div>

<script>

let coins=100;

let fish=0;

let upgraded=false;

function fishNow(){

 fish++;

 coins+=10;

 document.getElementById("fish").textContent=fish;

 document.getElementById("coins").textContent=coins;

 document.getElementById("message").textContent="🎉 اصطدت سمكة جديدة! حصلت على 10 عملات.";

}

function buyBoat(){

 if(upgraded){

  document.getElementById("message").textContent="قاربك مطوّر بالفعل!";

  return;

 }

 if(coins<50){

  document.getElementById("message").textContent="تحتاج إلى 50 عملة.";

  return;

 }

 coins-=50;

 upgraded=true;

 document.getElementById("coins").textContent=coins;

 document.querySelector(".boat").textContent="🛥️";

 document.getElementById("message").textContent="مبروك! طوّرت قاربك.";

}

</script>

</body>

</html>

