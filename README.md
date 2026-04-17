<!DOCTYPE html>
<html lang="ro">
<head>
<meta charset="UTF-8">
<title>Generator Nume Copii</title>

<style>
body {
  margin: 0;
  font-family: 'Segoe UI', sans-serif;
  background: linear-gradient(135deg, #1e1e2f, #3a3a6a);
  color: white;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}

/* CARD */
.container {
  background: rgba(255,255,255,0.05);
  backdrop-filter: blur(15px);
  padding: 40px;
  border-radius: 20px;
  text-align: center;
  width: 320px;
  box-shadow: 0 0 30px rgba(0,0,0,0.5);
}

/* TITLU */
h1 {
  margin-bottom: 20px;
}

/* SELECT */
select {
  padding: 10px;
  border-radius: 10px;
  border: none;
  margin-bottom: 20px;
  width: 100%;
  font-size: 16px;
}

/* BUTON WOW */
button {
  padding: 12px 20px;
  border: none;
  border-radius: 30px;
  background: linear-gradient(45deg, #00ffcc, #00ccff);
  color: black;
  font-weight: bold;
  cursor: pointer;
  transition: 0.3s;
  width: 100%;
  font-size: 16px;
}

button:hover {
  transform: scale(1.05);
  box-shadow: 0 0 20px #00ffcc;
}

/* REZULTAT */
#rezultat {
  margin-top: 30px;
  font-size: 28px;
  font-weight: bold;
  opacity: 0;
  transform: scale(0.5);
  transition: 0.4s;
}

.show {
  opacity: 1 !important;
  transform: scale(1) !important;
}
</style>
</head>

<body>

<div class="container">
  <h1>👶 Nume Baby</h1>

  <select id="tip">
    <option value="random">Random</option>
    <option value="baiat">Băiat</option>
    <option value="fata">Fată</option>
  </select>

  <button onclick="genereaza()">✨ Generează</button>

  <div id="rezultat">...</div>
</div>

<script>
const baieti = [
  "Matei","Andrei","David","Luca","Noah",
  "Eric","Vlad","Radu","Stefan","Alex"
];

const fete = [
  "Maria","Sofia","Ana","Daria","Maya",
  "Eva","Clara","Bianca","Irina","Elena"
];

function genereaza() {
  let tip = document.getElementById("tip").value;
  let rezultat = document.getElementById("rezultat");

  let lista = [];

  if (tip === "baiat") {
    lista = baieti;
  } else if (tip === "fata") {
    lista = fete;
  } else {
    lista = baieti.concat(fete);
  }

  let random = Math.floor(Math.random() * lista.length);

  rezultat.classList.remove("show");

  setTimeout(() => {
    rezultat.innerText = lista[random];
    rezultat.classList.add("show");
  }, 200);
}
</script>

</body> 
</html>
