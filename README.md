<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Quiz di Geografia 🌍</title>
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;700;900&family=Nunito+Sans:wght@400;600&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --sky: #3a86ff;
    --green: #2ec4b6;
    --sun: #ffbe0b;
    --coral: #ff6b6b;
    --purple: #845ec2;
    --bg: #f0f7ff;
    --card: #ffffff;
    --text: #1a1a2e;
    --muted: #6b7280;
    --correct: #22c55e;
    --wrong: #ef4444;
    --radius: 20px;
  }

  body {
    font-family: 'Nunito', sans-serif;
    background: var(--bg);
    min-height: 100vh;
    display: flex;
    align-items: flex-start;
    justify-content: center;
    padding: 20px;
  }

  .container {
    width: 100%;
    max-width: 680px;
  }

  header {
    text-align: center;
    padding: 28px 0 20px;
  }

  header h1 {
    font-size: 2rem;
    font-weight: 900;
    color: var(--text);
    line-height: 1.2;
  }

  header .subtitle {
    font-size: 1rem;
    color: var(--muted);
    margin-top: 6px;
    font-family: 'Nunito Sans', sans-serif;
  }

  .progress-bar-wrap {
    background: #dde8f8;
    border-radius: 99px;
    height: 12px;
    margin: 16px 0 8px;
    overflow: hidden;
  }

  .progress-bar {
    height: 100%;
    border-radius: 99px;
    background: linear-gradient(90deg, var(--sky), var(--green));
    transition: width 0.5s cubic-bezier(.4,0,.2,1);
  }

  .progress-label {
    text-align: right;
    font-size: 0.85rem;
    color: var(--muted);
    font-family: 'Nunito Sans', sans-serif;
    margin-bottom: 20px;
  }

  /* CARD DOMANDA */
  .question-card {
    background: var(--card);
    border-radius: var(--radius);
    padding: 28px 28px 22px;
    box-shadow: 0 4px 24px rgba(58,134,255,0.08);
    border: 2px solid rgba(58,134,255,0.08);
    transition: all 0.3s;
  }

  .q-category {
    display: inline-block;
    font-size: 0.75rem;
    font-weight: 700;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    padding: 4px 14px;
    border-radius: 99px;
    margin-bottom: 14px;
  }

  .cat-paesaggi { background: #ddf3e4; color: #166534; }
  .cat-acque { background: #dbeafe; color: #1e40af; }
  .cat-orientamento { background: #ede9fe; color: #6d28d9; }

  .q-emoji {
    font-size: 3rem;
    display: block;
    margin-bottom: 12px;
    line-height: 1;
  }

  .q-text {
    font-size: 1.3rem;
    font-weight: 700;
    color: var(--text);
    line-height: 1.4;
    margin-bottom: 22px;
  }

  .answers {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
  }

  .answer-btn {
    background: #f8faff;
    border: 2.5px solid #dde8f8;
    border-radius: 14px;
    padding: 16px 12px;
    font-family: 'Nunito', sans-serif;
    font-size: 1.05rem;
    font-weight: 700;
    color: var(--text);
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 10px;
    transition: all 0.18s;
    text-align: left;
  }

  .answer-btn:hover:not(:disabled) {
    border-color: var(--sky);
    background: #e8f1ff;
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(58,134,255,0.15);
  }

  .answer-btn .a-emoji { font-size: 1.4rem; flex-shrink: 0; }

  .answer-btn.correct {
    border-color: var(--correct);
    background: #f0fdf4;
    color: #166534;
    animation: popIn 0.3s cubic-bezier(.4,0,.2,1);
  }

  .answer-btn.wrong {
    border-color: var(--wrong);
    background: #fff1f2;
    color: #991b1b;
    animation: shake 0.4s;
  }

  @keyframes popIn {
    0% { transform: scale(0.97); }
    60% { transform: scale(1.04); }
    100% { transform: scale(1); }
  }

  @keyframes shake {
    0%,100% { transform: translateX(0); }
    25% { transform: translateX(-6px); }
    75% { transform: translateX(6px); }
  }

  .feedback {
    margin-top: 18px;
    border-radius: 12px;
    padding: 14px 16px;
    font-size: 1rem;
    font-weight: 700;
    display: none;
    align-items: center;
    gap: 10px;
  }

  .feedback.show { display: flex; animation: fadeUp 0.3s; }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(6px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .feedback.correct-fb { background: #f0fdf4; color: #166534; border: 1.5px solid #86efac; }
  .feedback.wrong-fb { background: #fff1f2; color: #991b1b; border: 1.5px solid #fca5a5; }

  .feedback-icon { font-size: 1.5rem; flex-shrink: 0; }

  .next-btn {
    width: 100%;
    margin-top: 16px;
    padding: 16px;
    border: none;
    border-radius: 14px;
    background: linear-gradient(135deg, var(--sky), var(--green));
    color: white;
    font-family: 'Nunito', sans-serif;
    font-size: 1.1rem;
    font-weight: 900;
    cursor: pointer;
    display: none;
    transition: opacity 0.2s, transform 0.2s;
    box-shadow: 0 4px 16px rgba(58,134,255,0.25);
  }

  .next-btn.show { display: block; animation: fadeUp 0.3s; }
  .next-btn:hover { opacity: 0.9; transform: translateY(-1px); }

  /* SCHERMATA RISULTATO */
  .result-screen {
    display: none;
    text-align: center;
    padding: 40px 20px;
  }

  .result-screen.show { display: block; animation: fadeUp 0.5s; }

  .result-emoji { font-size: 5rem; margin-bottom: 16px; display: block; }
  .result-title { font-size: 2rem; font-weight: 900; color: var(--text); margin-bottom: 8px; }
  .result-sub { font-size: 1.1rem; color: var(--muted); margin-bottom: 24px; font-family: 'Nunito Sans', sans-serif; }

  .score-circle {
    width: 120px;
    height: 120px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--sky), var(--green));
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    margin: 0 auto 28px;
    box-shadow: 0 8px 24px rgba(58,134,255,0.3);
  }

  .score-num { font-size: 2.4rem; font-weight: 900; color: white; line-height: 1; }
  .score-of { font-size: 0.85rem; color: rgba(255,255,255,0.85); }

  .stars { font-size: 2rem; margin-bottom: 24px; letter-spacing: 4px; }

  .restart-btn {
    padding: 16px 40px;
    border: none;
    border-radius: 14px;
    background: linear-gradient(135deg, var(--sun), var(--coral));
    color: white;
    font-family: 'Nunito', sans-serif;
    font-size: 1.1rem;
    font-weight: 900;
    cursor: pointer;
    box-shadow: 0 4px 16px rgba(255,190,11,0.3);
    transition: transform 0.2s;
  }

  .restart-btn:hover { transform: translateY(-2px); }

  /* SCHERMATA INIZIO */
  .start-screen {
    text-align: center;
    padding: 20px 0 30px;
  }

  .start-screen h2 { font-size: 1.4rem; font-weight: 900; color: var(--text); margin-bottom: 8px; }
  .start-screen p { font-size: 1rem; color: var(--muted); margin-bottom: 24px; font-family: 'Nunito Sans', sans-serif; line-height: 1.6; }

  .topics {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(130px, 1fr));
    gap: 10px;
    margin-bottom: 28px;
  }

  .topic-pill {
    background: white;
    border: 2px solid #dde8f8;
    border-radius: 12px;
    padding: 12px 8px;
    font-size: 0.9rem;
    font-weight: 700;
    color: var(--text);
    text-align: center;
  }

  .topic-pill .t-icon { font-size: 1.6rem; display: block; margin-bottom: 4px; }

  .start-btn {
    padding: 18px 48px;
    border: none;
    border-radius: 14px;
    background: linear-gradient(135deg, var(--sky), var(--purple));
    color: white;
    font-family: 'Nunito', sans-serif;
    font-size: 1.2rem;
    font-weight: 900;
    cursor: pointer;
    box-shadow: 0 4px 20px rgba(132,94,194,0.3);
    transition: transform 0.2s;
  }

  .start-btn:hover { transform: translateY(-2px); }

  @media (max-width: 480px) {
    .answers { grid-template-columns: 1fr; }
    header h1 { font-size: 1.5rem; }
    .q-text { font-size: 1.1rem; }
  }
</style>
</head>
<body>
<div class="container">
  <header>
    <h1>🌍 Quiz di Geografia</h1>
    <div class="subtitle">Impariamo insieme montagne, acque e orientamento!</div>
  </header>

  <!-- INIZIO -->
  <div class="start-screen" id="startScreen">
    <h2>Cosa impariamo oggi?</h2>
    <p>Rispondi alle domande e guadagna le stelle! Puoi farcela! ⭐</p>
    <div class="topics">
      <div class="topic-pill"><span class="t-icon">⛰️</span>Montagna<br>Collina<br>Pianura</div>
      <div class="topic-pill"><span class="t-icon">💧</span>Mare<br>Lago<br>Fiume</div>
      <div class="topic-pill"><span class="t-icon">🧭</span>Punti<br>Cardinali</div>
      <div class="topic-pill"><span class="t-icon">🌐</span>Lat. e<br>Long.</div>
    </div>
    <button class="start-btn" onclick="startQuiz()">Iniziamo! 🚀</button>
  </div>

  <!-- QUIZ -->
  <div id="quizSection" style="display:none;">
    <div class="progress-bar-wrap">
      <div class="progress-bar" id="progressBar" style="width:0%"></div>
    </div>
    <div class="progress-label" id="progressLabel">Domanda 1 di 12</div>

    <div class="question-card" id="questionCard">
      <span class="q-category" id="qCategory">Categoria</span>
      <span class="q-emoji" id="qEmoji">🏔️</span>
      <div class="q-text" id="qText">Testo della domanda</div>
      <div class="answers" id="answersGrid"></div>
      <div class="feedback" id="feedback">
        <span class="feedback-icon" id="feedbackIcon"></span>
        <span id="feedbackText"></span>
      </div>
      <button class="next-btn" id="nextBtn" onclick="nextQuestion()">Prossima domanda ➡️</button>
    </div>
  </div>

  <!-- RISULTATO -->
  <div class="result-screen" id="resultScreen">
    <span class="result-emoji" id="resultEmoji">🏆</span>
    <div class="result-title" id="resultTitle">Bravissimo!</div>
    <div class="result-sub" id="resultSub">Hai imparato tante cose sulla geografia!</div>
    <div class="score-circle">
      <div class="score-num" id="scoreNum">0</div>
      <div class="score-of" id="scoreOf">su 12</div>
    </div>
    <div class="stars" id="starsDisplay">⭐⭐⭐</div>
    <button class="restart-btn" onclick="restartQuiz()">🔄 Riprova il quiz!</button>
  </div>
</div>

<script>
const domande = [
  {
    categoria: "Paesaggi", catClass: "cat-paesaggi",
    emoji: "⛰️",
    testo: "Dove c'è la neve in cima?",
    risposte: [
      { testo: "⛰️ Montagna", corretto: true },
      { testo: "🌾 Pianura", corretto: false },
      { testo: "🌄 Collina", corretto: false },
      { testo: "🌊 Mare", corretto: false },
    ],
    ok: "Bravo! La montagna è alta e ha la neve in cima! ❄️",
    no: "No! È la MONTAGNA che ha la neve in cima! ⛰️"
  },
  {
    categoria: "Paesaggi", catClass: "cat-paesaggi",
    emoji: "🌾",
    testo: "Quale paesaggio è piatto come un tavolo?",
    risposte: [
      { testo: "🌾 Pianura", corretto: true },
      { testo: "⛰️ Montagna", corretto: false },
      { testo: "🌄 Collina", corretto: false },
      { testo: "🏞️ Lago", corretto: false },
    ],
    ok: "Perfetto! La pianura è piatta e ci si coltiva il grano! 🌾",
    no: "No! È la PIANURA che è piatta! 🌾"
  },
  {
    categoria: "Paesaggi", catClass: "cat-paesaggi",
    emoji: "🌄",
    testo: "La collina è... rispetto alla montagna?",
    risposte: [
      { testo: "📏 Più bassa", corretto: true },
      { testo: "📏 Più alta", corretto: false },
      { testo: "🔄 Uguale", corretto: false },
      { testo: "💧 Piena d'acqua", corretto: false },
    ],
    ok: "Giusto! La collina è meno alta della montagna, ha una forma morbida! 🌄",
    no: "No! La collina è PIÙ BASSA della montagna! 🌄"
  },
  {
    categoria: "Acque", catClass: "cat-acque",
    emoji: "🌊",
    testo: "Quale acqua è SALATA?",
    risposte: [
      { testo: "🌊 Il mare", corretto: true },
      { testo: "🏞️ Il lago", corretto: false },
      { testo: "〰️ Il fiume", corretto: false },
      { testo: "💧 La pioggia", corretto: false },
    ],
    ok: "Sì! Il mare è salato! Non si può bere! 🌊🧂",
    no: "No! È il MARE che è salato! 🌊"
  },
  {
    categoria: "Acque", catClass: "cat-acque",
    emoji: "〰️",
    testo: "Quale acqua scorre sempre?",
    risposte: [
      { testo: "〰️ Il fiume", corretto: true },
      { testo: "🌊 Il mare", corretto: false },
      { testo: "🏞️ Il lago", corretto: false },
      { testo: "❄️ Il ghiacciaio", corretto: false },
    ],
    ok: "Bravo! Il fiume scorre sempre, parte dalla montagna e arriva al mare! 〰️",
    no: "No! È il FIUME che scorre! 〰️"
  },
  {
    categoria: "Acque", catClass: "cat-acque",
    emoji: "🏞️",
    testo: "Il lago è acqua...",
    risposte: [
      { testo: "💧 Dolce e ferma", corretto: true },
      { testo: "🧂 Salata", corretto: false },
      { testo: "〰️ Che scorre sempre", corretto: false },
      { testo: "❄️ Sempre gelata", corretto: false },
    ],
    ok: "Benissimo! Il lago ha acqua dolce e sta quasi ferma! 🏞️",
    no: "No! Il lago ha acqua DOLCE e FERMA! 🏞️"
  },
  {
    categoria: "Acque", catClass: "cat-acque",
    emoji: "〰️",
    testo: "Il fiume nasce...",
    risposte: [
      { testo: "⛰️ In montagna", corretto: true },
      { testo: "🌊 Nel mare", corretto: false },
      { testo: "🌾 In pianura", corretto: false },
      { testo: "🏙️ In città", corretto: false },
    ],
    ok: "Giusto! Il fiume nasce in montagna dalla sorgente! ⛰️→〰️→🌊",
    no: "No! Il fiume nasce IN MONTAGNA! ⛰️"
  },
  {
    categoria: "Orientamento", catClass: "cat-orientamento",
    emoji: "🧭",
    testo: "Quanti sono i punti cardinali?",
    risposte: [
      { testo: "4️⃣ Quattro", corretto: true },
      { testo: "2️⃣ Due", corretto: false },
      { testo: "6️⃣ Sei", corretto: false },
      { testo: "8️⃣ Otto", corretto: false },
    ],
    ok: "Sì! Sono 4: Nord, Sud, Est, Ovest! 🧭",
    no: "No! I punti cardinali sono 4: Nord, Sud, Est, Ovest! 🧭"
  },
  {
    categoria: "Orientamento", catClass: "cat-orientamento",
    emoji: "☀️",
    testo: "Dove sorge (nasce) il sole ogni mattina?",
    risposte: [
      { testo: "➡️ Est", corretto: true },
      { testo: "⬅️ Ovest", corretto: false },
      { testo: "⬆️ Nord", corretto: false },
      { testo: "⬇️ Sud", corretto: false },
    ],
    ok: "Bravissimo! Il sole sorge a EST ogni mattina! 🌅",
    no: "No! Il sole sorge a EST! 🌅"
  },
  {
    categoria: "Orientamento", catClass: "cat-orientamento",
    emoji: "🌇",
    testo: "Dove tramonta (va a dormire) il sole?",
    risposte: [
      { testo: "⬅️ Ovest", corretto: true },
      { testo: "➡️ Est", corretto: false },
      { testo: "⬆️ Nord", corretto: false },
      { testo: "⬇️ Sud", corretto: false },
    ],
    ok: "Perfetto! Il sole tramonta a OVEST! 🌆",
    no: "No! Il sole tramonta a OVEST! 🌆"
  },
  {
    categoria: "Orientamento", catClass: "cat-orientamento",
    emoji: "🌐",
    testo: "Come si chiamano le righe ORIZZONTALI del globo?",
    risposte: [
      { testo: "↔️ Latitudine", corretto: true },
      { testo: "↕️ Longitudine", corretto: false },
      { testo: "🔵 Equatore", corretto: false },
      { testo: "🌐 Meridiani", corretto: false },
    ],
    ok: "Ottimo! La LATITUDINE sono le righe orizzontali! Lat = laterale! ↔️",
    no: "No! Si chiamano LATITUDINE! Sono le righe orizzontali! ↔️"
  },
  {
    categoria: "Orientamento", catClass: "cat-orientamento",
    emoji: "🌐",
    testo: "La N sulla bussola indica...",
    risposte: [
      { testo: "⬆️ Nord", corretto: true },
      { testo: "⬇️ Sud", corretto: false },
      { testo: "➡️ Est", corretto: false },
      { testo: "⬅️ Ovest", corretto: false },
    ],
    ok: "Bravo! N = NORD! Come nella frase: Nonna Sa Evitare Ostacoli! 🧭",
    no: "No! N = NORD! Come in Nonna Sa Evitare Ostacoli! 🧭"
  },
];

let domandeMescolate = [];
let indice = 0;
let punteggio = 0;
let risposto = false;

function shuffle(arr) {
  return [...arr].sort(() => Math.random() - 0.5);
}

function startQuiz() {
  domandeMescolate = shuffle(domande);
  indice = 0;
  punteggio = 0;
  document.getElementById('startScreen').style.display = 'none';
  document.getElementById('quizSection').style.display = 'block';
  mostraDomanda();
}

function mostraDomanda() {
  risposto = false;
  const d = domandeMescolate[indice];
  const tot = domandeMescolate.length;

  document.getElementById('progressBar').style.width = ((indice / tot) * 100) + '%';
  document.getElementById('progressLabel').textContent = `Domanda ${indice + 1} di ${tot}`;

  const cat = document.getElementById('qCategory');
  cat.textContent = d.categoria;
  cat.className = 'q-category ' + d.catClass;
  document.getElementById('qEmoji').textContent = d.emoji;
  document.getElementById('qText').textContent = d.testo;

  const grid = document.getElementById('answersGrid');
  grid.innerHTML = '';
  const risposteMescolate = shuffle(d.risposte);
  risposteMescolate.forEach(r => {
    const btn = document.createElement('button');
    btn.className = 'answer-btn';
    const parts = r.testo.split(' ');
    const emoji = parts[0];
    const resto = parts.slice(1).join(' ');
    btn.innerHTML = `<span class="a-emoji">${emoji}</span><span>${resto}</span>`;
    btn.onclick = () => scegli(btn, r.corretto, d.ok, d.no);
    grid.appendChild(btn);
  });

  const fb = document.getElementById('feedback');
  fb.className = 'feedback';
  fb.style.display = '';
  document.getElementById('nextBtn').className = 'next-btn';
}

function scegli(btn, corretto, msgOk, msgNo) {
  if (risposto) return;
  risposto = true;

  const fb = document.getElementById('feedback');
  const icon = document.getElementById('feedbackIcon');
  const text = document.getElementById('feedbackText');
  const nextBtn = document.getElementById('nextBtn');

  document.querySelectorAll('.answer-btn').forEach(b => b.disabled = true);

  if (corretto) {
    punteggio++;
    btn.classList.add('correct');
    fb.className = 'feedback correct-fb show';
    icon.textContent = '✅';
    text.textContent = msgOk;
  } else {
    btn.classList.add('wrong');
    fb.className = 'feedback wrong-fb show';
    icon.textContent = '❌';
    text.textContent = msgNo;
    // Mostra quella giusta
    document.querySelectorAll('.answer-btn').forEach(b => {
      const spans = b.querySelectorAll('span');
      const testo = spans[0].textContent + ' ' + spans[1].textContent;
      // Non possiamo confrontare facilmente, evidenziamo solo quella schiacciata
    });
  }

  const isUltima = indice === domandeMescolate.length - 1;
  nextBtn.className = 'next-btn show';
  nextBtn.textContent = isUltima ? '🏁 Vedi il risultato!' : 'Prossima domanda ➡️';
}

function nextQuestion() {
  indice++;
  if (indice >= domandeMescolate.length) {
    mostraRisultato();
  } else {
    mostraDomanda();
  }
}

function mostraRisultato() {
  document.getElementById('quizSection').style.display = 'none';
  const rs = document.getElementById('resultScreen');
  rs.className = 'result-screen show';

  const tot = domandeMescolate.length;
  const perc = punteggio / tot;

  document.getElementById('scoreNum').textContent = punteggio;
  document.getElementById('scoreOf').textContent = `su ${tot}`;

  let emoji, titolo, sub, stelle;
  if (perc === 1) {
    emoji = '🏆'; titolo = 'Perfetto! Sei un campione!'; sub = 'Hai risposto bene a TUTTE le domande! Strabiliante!'; stelle = '⭐⭐⭐';
  } else if (perc >= 0.75) {
    emoji = '🎉'; titolo = 'Bravissimo!'; sub = 'Hai imparato tantissimo sulla geografia! Continua così!'; stelle = '⭐⭐⭐';
  } else if (perc >= 0.5) {
    emoji = '👍'; titolo = 'Bravo!'; sub = 'Hai fatto bene! Con un po\' di ripasso diventerai un esperto!'; stelle = '⭐⭐';
  } else {
    emoji = '💪'; titolo = 'Ci riprovi?'; sub = 'Non preoccuparti! Riprova e vedrai che migliorerai!'; stelle = '⭐';
  }

  document.getElementById('resultEmoji').textContent = emoji;
  document.getElementById('resultTitle').textContent = titolo;
  document.getElementById('resultSub').textContent = sub;
  document.getElementById('starsDisplay').textContent = stelle;
}

function restartQuiz() {
  document.getElementById('resultScreen').className = 'result-screen';
  startQuiz();
}
</script>
</body>
</html>
