# nenga-nazo

<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>2027 年賀状謎解き</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  background: #f5eee0;
  color: #38251d;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", serif;
  text-align: center;
}
header { padding: 25px 12px 8px; }
h1 { color: #9c2929; font-size: 25px; margin: 5px; }
.subtitle { font-size: 12px; letter-spacing: 3px; }
main { max-width: 480px; margin: auto; padding: 12px; }
.scene {
  height: 300px;
  perspective: 1000px;
  display: flex;
  align-items: center;
  justify-content: center;
  touch-action: pan-y;
  margin: 12px 0;
}
.card3d {
  width: 210px;
  height: 280px;
  position: relative;
  transform-style: preserve-3d;
  transition: transform .65s ease;
  cursor: grab;
}
.card3d.flipped { transform: rotateY(180deg); }
.face {
  position: absolute;
  inset: 0;
  border: 7px double #b18a45;
  border-radius: 8px;
  backface-visibility: hidden;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 15px;
  overflow: hidden;
}
.front {
  background: linear-gradient(145deg,#fffdf4,#ead9b6);
}
.back {
  background: #fffaf0;
  transform: rotateY(180deg);
}
.red { color: #a52c2c; }
.circle {
  width: 115px;
  height: 115px;
  border: 2px solid #a52c2c;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-size: 48px;
  color: #a52c2c;
  margin: 15px;
}
.front small { letter-spacing: 4px; }
.front strong { font-size: 25px; }
.back strong { font-size: 22px; }
.controls {
  display: flex;
  justify-content: center;
  gap: 10px;
  flex-wrap: wrap;
}
button {
  border: 0;
  border-radius: 7px;
  background: #8f2929;
  color: white;
  padding: 12px 18px;
  font-size: 14px;
  cursor: pointer;
}
button:active { opacity: .75; }
.hint { font-size: 12px; color: #806c57; }
.panel {
  background: #fffdf7;
  border: 1px solid #d8c6a3;
  border-radius: 12px;
  padding: 18px;
  margin-top: 20px;
}
.tabs {
  display: grid;
  grid-template-columns: repeat(4,1fr);
  gap: 6px;
}
.tabs button {
  padding: 11px 2px;
  background: #d8c8aa;
  color: #493629;
}
.tabs button.active { background: #8f2929; color: white; }
.question {
  min-height: 115px;
  line-height: 2;
  font-size: 17px;
  display: grid;
  place-items: center;
}
input {
  width: 100%;
  padding: 13px;
  border: 1px solid #bca987;
  border-radius: 7px;
  font-size: 17px;
  text-align: center;
  margin: 10px 0;
  background: white;
}
.result { min-height: 28px; font-weight: bold; color: #267447; }
.final {
  margin-top: 18px;
  padding: 16px;
  background: #f4e8cf;
  border-radius: 10px;
}
.hidden { display: none; }
footer { padding: 25px; font-size: 11px; color: #806c57; }
</style>
</head>
<body>

<header>
  <div class="subtitle">謹 賀 新 年</div>
  <h1>2027 年賀状謎解き</h1>
  <div>あけましておめでとうございます</div>
</header>

<main>
  <div class="scene" id="scene">
    <div class="card3d" id="card">
      <div class="face front">
        <small>HAPPY NEW YEAR</small>
        <div class="circle">未</div>
        <strong>迎春</strong>
        <p class="red">二〇二七年 元旦</p>
        <small>謎を解いてみよう</small>
      </div>
      <div class="face back">
        <strong class="red">謎解き年賀状</strong>
        <p>新しい一年の始まり。</p>
        <p>4つの謎を解いて<br>最後の答えを見つけよう。</p>
        <div style="font-size:35px">🎍</div>
        <small>下の問題に挑戦！</small>
      </div>
    </div>
  </div>

  <div class="controls">
    <button id="flip">年賀状を裏返す ↻</button>
  </div>
  <p class="hint">年賀状を指で左右に動かしてみてください</p>

  <section class="panel">
    <h2 class="red">謎解きに挑戦！</h2>
    <div class="tabs">
      <button class="active" data-q="0">Aの謎</button>
      <button data-q="1">Bの謎</button>
      <button data-q="2">Cの謎</button>
      <button data-q="3">Dの謎</button>
    </div>

    <div class="question" id="question"></div>
    <input id="answer" placeholder="答えをひらがなで入力" autocomplete="off">
    <button id="check">答え合わせ</button>
    <div class="result" id="result" aria-live="polite"></div>
    <p class="hint" id="progress">正解した謎：0 / 4</p>

    <div class="final hidden" id="final">
      <h2 class="red">最後の謎！</h2>
      <p>2027年は何年？<br>
      西暦4桁を入力してください。</p>
      <input id="finalAnswer" inputmode="numeric" placeholder="西暦4桁">
      <button id="finalCheck">最終回答を送信</button>
      <div class="result" id="finalResult"></div>
    </div>

    <div class="hidden" id="clear">
      <h2 class="red">🎊 おめでとうございます！ 🎊</h2>
      <p>すべての謎を解き明かしました！</p>
      <p>2027年が素敵な一年になりますように。</p>
    </div>
  </section>

  <button id="reset" style="margin-top:18px;background:#776653">
    最初からやり直す
  </button>
</main>

<footer>2027 NEW YEAR PUZZLE</footer>

<script>
const puzzles = [
  {
    question: "お正月に食べる、黒くて甘い豆。<br>さて、何でしょう？",
    answers: ["くろまめ"]
  },
  {
    question: "お正月に門の前に飾る、<br>松と竹を使った飾りは？",
    answers: ["かどまつ"]
  },
  {
    question: "お正月の空に、糸をつけて<br>高く飛ばす遊び道具は？",
    answers: ["たこ"]
  },
  {
    question: "新しい年になって、<br>初めて見る夢のことを何という？",
    answers: ["はつゆめ"]
  }
];

let current = 0;
let solved = [false,false,false,false];

const card = document.getElementById("card");
const question = document.getElementById("question");
const answer = document.getElementById("answer");
const result = document.getElementById("result");

function showQuestion() {
  question.innerHTML = puzzles[current].question;
  answer.value = "";
  result.textContent = solved[current] ? "✓ 正解済み！" : "";
  document.querySelectorAll(".tabs button").forEach((b,i)=>{
    b.classList.toggle("active",i===current);
  });
  updateProgress();
}

function updateProgress() {
  const count = solved.filter(Boolean).length;
  document.getElementById("progress").textContent =
    "正解した謎：" + count + " / 4";
  if(count === 4) {
    document.getElementById("final").classList.remove("hidden");
  }
}

document.querySelectorAll(".tabs button").forEach(button=>{
  button.addEventListener("click",()=>{
    current = Number(button.dataset.q);
    showQuestion();
  });
});

document.getElementById("check").addEventListener("click",()=>{
  const value = answer.value.trim().replace(/\s/g,"");
  if(!value) {
    result.textContent = "答えを入力してください。";
    return;
  }
  if(puzzles[current].answers.includes(value)) {
    solved[current] = true;
    result.textContent = "🎉 正解です！";
    updateProgress();
  } else {
    result.textContent = "もう一度考えてみよう！";
  }
});

document.getElementById("flip").addEventListener("click",()=>{
  card.classList.toggle("flipped");
});

// スワイプ・ドラッグで回転
let startX = 0;
let dragging = false;
let rotation = 0;

card.addEventListener("pointerdown",e=>{
  startX = e.clientX;
  dragging = true;
  card.setPointerCapture(e.pointerId);
});
card.addEventListener("pointerup",e=>{
  if(!dragging) return;
  const dx = e.clientX - startX;
  dragging = false;
  if(Math.abs(dx)>35) {
    card.classList.toggle("flipped", dx < 0);
  }
});

document.getElementById("finalCheck").addEventListener("click",()=>{
  const value = document.getElementById("finalAnswer").value.trim();
  const message = document.getElementById("finalResult");
  if(value === "2027") {
    message.textContent = "正解！おめでとうございます！";
    document.getElementById("clear").classList.remove("hidden");
  } else {
    message.textContent = "もう一度考えてみてね！";
  }
});

document.getElementById("reset").addEventListener("click",()=>{
  solved = [false,false,false,false];
  current = 0;
  card.classList.remove("flipped");
  document.getElementById("final").classList.add("hidden");
  document.getElementById("clear").classList.add("hidden");
  document.getElementById("finalAnswer").value = "";
  document.getElementById("finalResult").textContent = "";
  showQuestion();
});

showQuestion();
</script>
</body>
</html>
