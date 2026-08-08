# reto-articulo-19
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Reto Artículo 19</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #071426, #12345a);
  color: white;
  min-height: 100vh;
}

.container {
  max-width: 900px;
  margin: auto;
  padding: 22px;
}

header {
  text-align: center;
  padding: 20px 0;
}

h1 {
  margin: 0;
  font-size: 45px;
}

.sub {
  opacity: .8;
  margin-top: 10px;
}

.card {
  background: white;
  color: #142033;
  border-radius: 22px;
  padding: 26px;
  margin-top: 18px;
  box-shadow: 0 15px 45px #0005;
}

h2 {
  font-size: 28px;
}

.mode {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}

.mode button {
  flex: 1;
  min-width: 200px;
  padding: 16px;
  border-radius: 13px;
  border: 2px solid #d9e2eb;
  background: white;
  cursor: pointer;
  font-size: 16px;
  font-weight: bold;
}

.mode button:hover {
  border-color: #0d5ea8;
}

.stats {
  display: flex;
  justify-content: space-between;
  margin-bottom: 15px;
}

.pill {
  background: #eaf1f8;
  padding: 8px 13px;
  border-radius: 999px;
  font-weight: bold;
}

.progress {
  height: 10px;
  background: #dbe4ee;
  border-radius: 10px;
  overflow: hidden;
  margin-bottom: 25px;
}

.bar {
  height: 100%;
  background: #0d5ea8;
  transition: .3s;
}

.questionType {
  color: #0d5ea8;
  font-size: 13px;
  font-weight: bold;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.answers {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

.answer {
  border: 2px solid #d9e2eb;
  background: #f7f9fb;
  border-radius: 14px;
  padding: 15px;
  text-align: left;
  font-size: 16px;
  cursor: pointer;
}

.answer:hover {
  border-color: #0d5ea8;
}

.answer.correct {
  background: #dff6e8;
  border-color: #159447;
}

.answer.wrong {
  background: #ffe3e3;
  border-color: #d73737;
}

.feedback {
  min-height: 45px;
  margin-top: 18px;
  font-weight: bold;
}

.next,
.restart {
  border: 0;
  border-radius: 13px;
  padding: 13px 20px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  background: #0d5ea8;
  color: white;
}

.next {
  display: none;
}

.restart {
  background: #142033;
}

.result {
  text-align: center;
}

.score {
  font-size: 65px;
  font-weight: 900;
  color: #0d5ea8;
}

.small {
  color: #5b6877;
  font-size: 13px;
  line-height: 1.5;
}

@media(max-width:650px) {
  .answers {
    grid-template-columns: 1fr;
  }

  .card {
    padding: 19px;
  }

  h1 {
    font-size: 34px;
  }
}
</style>
</head>

<body>

<div class="container">

<header>
<h1>⚖️ Reto Artículo 19</h1>
<div class="sub">
Aprende delitos, bienes jurídicos y sanciones jugando.
</div>
</header>

<div id="app"></div>

</div>

<script>

const data = [

{
delito:"Abuso o violencia sexual contra menores",
bien:"Libertad e integridad sexual, desarrollo de niñas, niños y adolescentes.",
sancion:"Prisión de 8 a 30 años y de 500 a 1,000 días multa."
},

{
delito:"Delincuencia organizada",
bien:"Seguridad pública, paz social y orden público.",
sancion:"Prisión de 5 a 40 años, de 500 a 5,000 días multa y decomiso de bienes."
},

{
delito:"Homicidio doloso",
bien:"Vida.",
sancion:"Prisión de 8 a 50 años y de 300 a 1,000 días multa."
},

{
delito:"Feminicidio",
bien:"Vida, igualdad y derecho de las mujeres a una vida libre de violencia.",
sancion:"Prisión de 40 a 60 años y de 500 a 1,000 días multa."
},

{
delito:"Violación",
bien:"Libertad e integridad sexual.",
sancion:"Prisión de 6 a 15 años."
},

{
delito:"Secuestro",
bien:"Libertad personal.",
sancion:"Prisión de 40 a 80 años y de 500 a 1,000 días multa."
},

{
delito:"Trata de personas",
bien:"Libertad, dignidad e integridad de las personas.",
sancion:"Prisión de 10 a 45 años y de 800 a 3,000 días multa."
},

{
delito:"Robo de casa habitación",
bien:"Patrimonio y seguridad del domicilio.",
sancion:"Prisión de 2 a 10 años y de 50 a 500 días multa."
},

{
delito:"Uso de programas sociales con fines electorales",
bien:"Democracia, legalidad y equidad electoral.",
sancion:"Prisión de 2 a 6 años y de 300 a 500 días multa."
},

{
delito:"Corrupción",
bien:"Correcto funcionamiento de la administración pública y patrimonio del Estado.",
sancion:"Enriquecimiento ilícito: prisión de 3 meses a 14 años. Ejercicio abusivo de funciones: prisión de 2 a 14 años y de 300 a 1,000 días multa."
},

{
delito:"Robo al transporte de carga",
bien:"Patrimonio y seguridad en las vías de comunicación y transporte.",
sancion:"Prisión de 5 a 15 años y de 500 a 1,000 días multa."
},

{
delito:"Delitos en materia de hidrocarburos, petrolíferos o petroquímicos",
bien:"Patrimonio de la Nación, economía y seguridad energética.",
sancion:"Prisión de 5 a 30 años y de 5,000 a 50,000 días multa, además de decomiso de bienes."
},

{
delito:"Desaparición forzada de personas",
bien:"Libertad personal, integridad, vida y acceso a la justicia.",
sancion:"Prisión de 20 a 40 años y de 1,000 a 2,000 días multa."
},

{
delito:"Desaparición cometida por particulares",
bien:"Libertad personal, integridad y vida.",
sancion:"Prisión de 20 a 40 años y de 1,000 a 2,000 días multa."
},

{
delito:"Delitos cometidos con medios violentos",
bien:"Seguridad pública, vida e integridad física.",
sancion:"Prisión de 10 a 50 años y de 500 a 1,000 días multa, dependiendo del delito específico."
},

{
delito:"Delitos en materia de armas de fuego y explosivos de uso exclusivo del Ejército",
bien:"Seguridad nacional y seguridad pública.",
sancion:"Prisión de 10 a 30 años y de 1,000 a 3,000 días multa."
},

{
delito:"Delitos graves contra la seguridad de la Nación",
bien:"Seguridad nacional.",
sancion:"Prisión de 5 a 30 años y de 500 a 5,000 días multa."
},

{
delito:"Libre desarrollo de la personalidad",
bien:"Libre desarrollo de la personalidad.",
sancion:"Prisión de 1 a 3 años y de 100 a 300 días multa."
},

{
delito:"Salud",
bien:"Salud pública.",
sancion:"Prisión de 1 a 9 años y de 100 a 300 días multa."
}

];


let mode = "";
let questions = [];
let index = 0;
let score = 0;
let answered = false;

const app = document.getElementById("app");


function shuffle(array) {
  return [...array].sort(() => Math.random() - 0.5);
}


function startGame(selectedMode) {

  mode = selectedMode;

  score = 0;
  index = 0;
  answered = false;

  questions = shuffle(data).slice(0,10);

  showQuestion();
}


function home() {

app.innerHTML = `

<div class="card">

<h2>🎮 Elige cómo quieres jugar</h2>

<div class="mode">

<button onclick="startGame('bien')">
🛡️ ¿Qué bien jurídico protege?
</button>

<button onclick="startGame('sancion')">
📜 ¿Cuál es la sanción?
</button>

<button onclick="startGame('delito')">
🔎 ¿Qué delito es?
</button>

</div>

<p class="small">
10 preguntas por partida · 1 punto por respuesta correcta.
</p>

</div>

`;

}


function showQuestion() {

answered = false;

const q = questions[index];

let question = "";
let options = [];
let correct = "";


if(mode === "bien") {

question =
`¿Qué bien jurídico tutela <b>${q.delito}</b>?`;

correct = q.bien;

options = shuffle([
q.bien,
...shuffle(
data.filter(x => x !== q)
).slice(0,3).map(x => x.bien)
]);

}


else if(mode === "sancion") {

question =
`¿Cuál es la sanción indicada para <b>${q.delito}</b>?`;

correct = q.sancion;

options = shuffle([
q.sancion,
...shuffle(
data.filter(x => x !== q)
).slice(0,3).map(x => x.sancion)
]);

}


else {

question =
`¿Qué delito corresponde a este bien jurídico?
<br><br>
<span style="font-weight:400">${q.bien}</span>`;

correct = q.delito;

options = shuffle([
q.delito,
...shuffle(
data.filter(x => x !== q)
).slice(0,3).map(x => x.delito)
]);

}


app.innerHTML = `

<div class="card">

<div class="stats">

<span class="pill">
Pregunta ${index + 1}/10
</span>

<span class="pill">
Puntos: ${score}
</span>

</div>


<div class="progress">

<div class="bar"
style="width:${index * 10}%">
</div>

</div>


<div class="questionType">

${
mode === "bien"
? "Bien jurídico"
: mode === "sancion"
? "Sanción"
: "Identificación"
}

</div>


<h2>
${question}
</h2>


<div class="answers">

${options.map(option => `

<button
class="answer"
onclick="checkAnswer(this, ${JSON.stringify(option)}, ${JSON.stringify(correct)})">

${option}

</button>

`).join("")}

</div>


<div id="feedback" class="feedback"></div>


<button
id="next"
class="next"
onclick="nextQuestion()">

Siguiente →

</button>


</div>

`;

}


function checkAnswer(button, selected, correct) {

if(answered) return;

answered = true;


document.querySelectorAll(".answer")
.forEach(btn => {

if(btn.textContent.trim() === correct) {

btn.classList.add("correct");

}

});


if(selected === correct) {

score++;

button.classList.add("correct");

document.getElementById("feedback")
.textContent = "✅ ¡Correcto!";

}

else {

button.classList.add("wrong");

document.getElementById("feedback")
.textContent =
"❌ Incorrecto. La respuesta correcta está marcada en verde.";

}


document.getElementById("next")
.style.display = "inline-block";

}


function nextQuestion() {

index++;

if(index < 10) {

showQuestion();

}

else {

finishGame();

}

}


function finishGame() {

const percentage = score * 10;

let message;


if(percentage === 100) {

message = "🏆 ¡Perfecto!";

}

else if(percentage >= 80) {

message = "🔥 ¡Excelente!";

}

else if(percentage >= 60) {

message = "👏 ¡Buen trabajo!";

}

else {

message = "📚 Sigue practicando.";

}


app.innerHTML = `

<div class="card result">

<h2>${message}</h2>

<div class="score">
${score}/10
</div>

<p>
Obtuviste ${percentage}% de aciertos.
</p>

<button
class="restart"
onclick="home()">

Volver al menú

</button>

</div>

`;

}


home();

</script>

</body>
</html>
