<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<title>ألعاب الأطفال</title>
<style>
  body{margin:0;font-family:Arial;text-align:center;background:linear-gradient(180deg,#87ceeb,#fff7ae);overflow:hidden}
  h1{color:#ff4081;font-size:45px;animation:bounce 1s infinite alternate}
  @keyframes bounce{from{transform:translateY(0)}to{transform:translateY(-15px)}}
  #score{font-size:28px;font-weight:bold;color:#333}
  button{background:#ff4081;color:white;border:0;padding:15px 35px;font-size:22px;border-radius:30px;cursor:pointer;transition:.3s}
  button:hover{transform:scale(1.15) rotate(-2deg);background:#7c4dff}
  .balloon{position:absolute;bottom:-120px;width:80px;height:100px;border-radius:50%;cursor:pointer;animation:fly linear forwards}
  .balloon:after{content:"🎈";font-size:85px}
  @keyframes fly{to{transform:translateY(-120vh) rotate(20deg)}}
  .cloud{position:absolute;font-size:70px;animation:move 18s linear infinite}
  @keyframes move{from{right:-120px}to{right:110vw}}
</style>
</head>
<body>
  <div class="cloud" style="top:20px">☁️</div>
  <div class="cloud" style="top:110px;animation-delay:6s">☁️</div>

  <h1>🎮 ألعاب الأطفال 🎈</h1>
  <p id="score">النقط: 0</p>
  <button onclick="start()">ابدأ اللعب</button>

<script>
let score = 0, timer;

function start(){
  score = 0;
  document.getElementById('score').textContent = 'النقط: 0';
  clearInterval(timer);
  timer = setInterval(makeBalloon, 800);
  setTimeout(() => clearInterval(timer), 30000);
}

function makeBalloon(){
  const b = document.createElement('div');
  b.className = 'balloon';
  b.style.left = Math.random() * 90 + 'vw';
  b.style.animationDuration = (3 + Math.random() * 3) + 's';
  b.onclick = () => {
    score += 10;
    document.getElementById('score').textContent = 'النقط: ' + score;
    b.textContent = '💥';
    setTimeout(() => b.remove(), 200);
  };
  document.body.appendChild(b);
  setTimeout(() => b.remove(), 6500);
}
</script>
</body>
</html>
