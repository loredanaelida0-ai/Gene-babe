index.html  
  
<!DOCTYPE html>  
<html lang="ro">  
<head>  
  <meta charset="UTF-8">  
  <title>Generator Nume Copii</title>  
  <style>  
    body {  
      font-family: Arial, sans-serif;  
      background: linear-gradient(135deg, #4facfe, #00f2fe);  
      color: white;  
      text-align: center;  
      padding: 50px;  
    }  
  
    .container {  
      background: rgba(0,0,0,0.3);  
      padding: 30px;  
      border-radius: 15px;  
      max-width: 400px;  
      margin: auto;  
    }  
  
    h1 {  
      margin-bottom: 20px;  
    }  
  
    select, button {  
      padding: 10px;  
      margin: 10px;  
      border-radius: 8px;  
      border: none;  
      font-size: 16px;  
    }  
  
    button {  
      background: #00ffcc;  
      color: black;  
      cursor: pointer;  
      font-weight: bold;  
    }  
  
    button:hover {  
      background: #00ccaa;  
    }  
  
    #rezultat {  
      font-size: 28px;  
      margin-top: 20px;  
      font-weight: bold;  
    }  
  
    footer {  
      margin-top: 40px;  
      font-size: 14px;  
      opacity: 0.8;  
    }  
  </style>  
</head>  
<body>  
  
<div class="container">  
  <h1>👶 Generator Nume Copii</h1>  
  
  <select id="tip">  
    <option value="random">Random</option>  
    <option value="baiat">Băiat</option>  
    <option value="fata">Fată</option>  
  </select>  
  
  <br>  
  
  <button onclick="genereaza()">Generează</button>  
  
  <div id="rezultat">Apasă butonul</div>  
</div>  
  
<footer>  
  Creat de tine 🚀  
</footer>  
  
<script>  
  const baieti = [  
    "Matei", "Andrei", "David", "Luca", "Noah",  
    "Stefan", "Alexandru", "Eric", "Vlad", "Radu"  
  ];  
  
  const fete = [  
    "Maria", "Elena", "Sofia", "Ana", "Daria",  
    "Bianca", "Irina", "Clara", "Eva", "Maya"  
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
    rezultat.innerText = lista[random];  
  }  
</script>  
  
</body>  
</html>  
