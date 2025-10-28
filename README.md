<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Atividade Prática - Acuracidade de Estoque</title>
<style>
body {
  font-family: 'Segoe UI', sans-serif;
  background: #f4f7fb;
  color: #222;
  padding: 20px;
}
h1, h3 {
  text-align: center;
  color: #1a4d8f;
}
.container {
  max-width: 900px;
  margin: auto;
  background: #fff;
  padding: 25px;
  border-radius: 12px;
  box-shadow: 0 0 15px rgba(0,0,0,0.1);
}
button {
  background-color: #1a4d8f;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
}
button:hover { background-color: #163b6b; }
input, td {
  text-align: center;
  padding: 8px;
}
table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 20px;
}
table, th, td { border: 1px solid #ccc; }
th {
  background: #1a4d8f;
  color: white;
}
#timer {
  text-align: center;
  font-weight: bold;
  font-size: 18px;
  color: #c0392b;
}
#resultado, #medalha {
  text-align: center;
  margin-top: 20px;
  font-size: 18px;
}
.medalha { font-size: 24px; }
footer {
  text-align: center;
  margin-top: 40px;
  font-size: 14px;
  color: #666;
}
#ranking {
  margin-top: 30px;
  text-align: center;
}
#ranking table {
  width: 80%;
  margin: auto;
}
</style>

<!-- Firebase -->
<script type="module">
  import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
  import { getDatabase, ref, push, onValue } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-database.js";

  // 🔧 CONFIGURAÇÃO DO FIREBASE (substitua pelos seus dados)
  const firebaseConfig = {
    apiKey: "INSIRA_API_KEY_AQUI",
    authDomain: "INSIRA_AUTH_DOMAIN",
    databaseURL: "INSIRA_DATABASE_URL",
    projectId: "INSIRA_PROJECT_ID",
    storageBucket: "INSIRA_BUCKET",
    messagingSenderId: "INSIRA_SENDER_ID",
    appId: "INSIRA_APP_ID"
  };

  const app = initializeApp(firebaseConfig);
  const db = getDatabase(app);

  // Função para salvar no ranking
  window.salvarRanking = function(nome, media, medalha) {
    if (nome && media) {
      push(ref(db, 'rankingAcuracidade/'), {
        nome: nome,
        media: media,
        medalha: medalha,
        data: new Date().toLocaleString('pt-BR')
      });
    }
  };

  // Função para carregar ranking
  window.carregarRanking = function() {
    const rankingRef = ref(db, 'rankingAcuracidade/');
    onValue(rankingRef, (snapshot) => {
      const dados = [];
      snapshot.forEach((childSnapshot) => {
        dados.push(childSnapshot.val());
      });
      dados.sort((a, b) => b.media - a.media);
      const top5 = dados.slice(0, 5);
      let html = `<table>
        <tr><th>🏅</th><th>Aluno</th><th>Média</th><th>Medalha</th></tr>`;
      top5.forEach((item, i) => {
        html += `<tr><td>${i + 1}</td><td>${item.nome}</td><td>${item.media}%</td><td>${item.medalha}</td></tr>`;
      });
      html += "</table>";
      document.getElementById("ranking").innerHTML = html;
    });
  };
</script>
</head>
<body>
<div class="container">
  <h1>Atividade Prática: Acuracidade de Estoque</h1>
  <h3>Professor: Luiz Eduardo Peixoto</h3>

  <p><strong>Instruções:</strong> Calcule a acuracidade de cada produto com base nas quantidades do sistema e reais.  
  Fórmula: <strong>Acuracidade = (Quantidade Real / Quantidade Sistêmica) × 100</strong><br>
  Digite apenas a acuracidade (%) em cada linha.</p>

  <div style="text-align:center; margin:20px;">
    <label><strong>Digite seu nome:</strong></label><br>
    <input type="text" id="nomeAluno" placeholder="Seu nome aqui">
  </div>

  <div style="text-align:center;">
    <button id="startBtn" onclick="iniciarAtividade()">▶️ Iniciar Atividade</button>
  </div>

  <div id="timer"></div>

  <table id="tabela" style="display:none;">
    <tr>
      <th>Produto</th>
      <th>Quantidade no Sistema</th>
      <th>Quantidade Real</th>
      <th>Acuracidade (%)</th>
    </tr>
    <tr><td>Produto A</td><td>100</td><td>95</td><td><input id="ac1"></td></tr>
    <tr><td>Produto B</td><td>80</td><td>78</td><td><input id="ac2"></td></tr>
    <tr><td>Produto C</td><td>50</td><td>45</td><td><input id="ac3"></td></tr>
    <tr><td>Produto D</td><td>120</td><td>118</td><td><input id="ac4"></td></tr>
    <tr><td>Produto E</td><td>200</td><td>180</td><td><input id="ac5"></td></tr>
    <tr><td>Produto F</td><td>150</td><td>140</td><td><input id="ac6"></td></tr>
    <tr><td>Produto G</td><td>90</td><td>85</td><td><input id="ac7"></td></tr>
    <tr><td>Produto H</td><td>60</td><td>59</td><td><input id="ac8"></td></tr>
  </table>

  <div style="text-align:center; margin-top:15px; display:none;" id="btnFinalizarDiv">
    <button onclick="finalizar()">✅ Finalizar</button>
  </div>

  <div id="resultado"></div>
  <div id="medalha" class="medalha"></div>

  <div id="ranking">
    <h3>🏆 Ranking Global</h3>
    <p>Os 5 melhores desempenhos aparecem aqui em tempo real.</p>
  </div>

  <footer>
    <p>Base: Ballou (2015), SENAI (2018) – Módulo: Recebimento e Expedição</p>
  </footer>
</div>

<script>
let tempoRestante = 600;
let timer;
const corretas = [95,97.5,90,98.3,90,93.3,94.4,98.3]; // acuracidades corretas

function iniciarAtividade() {
  document.getElementById('tabela').style.display = 'table';
  document.getElementById('btnFinalizarDiv').style.display = 'block';
  document.getElementById('startBtn').style.display = 'none';
  tempoRestante = 600;
  timer = setInterval(() => {
    if (tempoRestante > 0) {
      tempoRestante--;
      document.getElementById('timer').innerHTML = "⏱️ Tempo restante: " + tempoRestante + "s";
    } else {
      clearInterval(timer);
      finalizar();
    }
  }, 1000);
}

function finalizar() {
  clearInterval(timer);
  let pontos = 0;
  let total = corretas.length;
  

  for (let i = 1; i <= total; i++) {
    let resposta = parseFloat(document.getElementById("ac"+i).value);
    let certa = corretas[i-1];
    if (!isNaN(resposta)) {
      let erro = Math.abs(resposta - certa);
      if (erro <= 0) pontos++;
    }
  }


  let media = ((pontos / total) * 100).toFixed(1);
  let medalha = "";
  if (media >= 95) medalha = "🥇 Ouro";
  else if (media >= 85) medalha = "🥈 Prata";
  else medalha = "🥉 Bronze";

  document.getElementById("resultado").innerHTML = `<strong>Desempenho:</strong> ${media}% de acertos`;
  document.getElementById("medalha").innerHTML = medalha;

  const nome = document.getElementById("nomeAluno").value || "Anônimo";
  if (window.salvarRanking) window.salvarRanking(nome, media, medalha);
  if (window.carregarRanking) window.carregarRanking();
}
</script>
</body>
</html>
