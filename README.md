<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Pesquisa por Turmas</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    body { font-family: sans-serif; background: #f9f9f9; text-align: center; padding: 20px; }
    h2 { margin-bottom: 10px; }
    canvas { max-width: 700px; margin: 20px auto; display: block; }
    .btns { display: flex; flex-wrap: wrap; gap: 8px; justify-content: center; margin-top: 10px; }
    button { padding: 8px 12px; border: none; border-radius: 6px; cursor: pointer; font-size: 14px; transition: 0.2s; }
    .turma { background: #90caf9; }
    .opcao { background: #e0e0e0; }
    .cadastro { margin: 20px auto; text-align: left; max-width: 500px; }
    input, textarea { width: 100%; padding: 8px; margin: 5px 0; border: 1px solid #ccc; border-radius: 4px; }
    table { margin: 20px auto; border-collapse: collapse; width: 80%; }
    th, td { border: 1px solid #ccc; padding: 6px; text-align: center; }
    th { background: #eee; }
  </style>
</head>
<body>

<h2 id="etapaTitulo">Cadastrar Pergunta</h2>

<div id="cadastroQuestao" class="cadastro">
  <label>Pergunta:</label>
  <textarea id="perguntaInput" rows="2"></textarea>

  <label>Alternativa A:</label>
  <input id="altA" type="text">

  <label>Alternativa B:</label>
  <input id="altB" type="text">

  <label>Alternativa C:</label>
  <input id="altC" type="text">

  <label>Alternativa D:</label>
  <input id="altD" type="text">

  <button onclick="iniciarPesquisa()">Iniciar Pesquisa</button>
</div>

<div id="selecionarTurma" class="btns" style="display:none;">
  <button class="turma" onclick="escolherTurma('100')">Turma 100</button>
  <button class="turma" onclick="escolherTurma('101')">Turma 101</button>
  <button class="turma" onclick="escolherTurma('102')">Turma 102</button>
  <button class="turma" onclick="escolherTurma('103')">Turma 103</button>
</div>

<div id="selecionarAlternativa" class="btns" style="display:none;">
  <button class="opcao" onclick="registrarResposta('A')">A</button>
  <button class="opcao" onclick="registrarResposta('B')">B</button>
  <button class="opcao" onclick="registrarResposta('C')">C</button>
  <button class="opcao" onclick="registrarResposta('D')">D</button>
</div>

<h3 id="perguntaAtual"></h3>
<ul id="alternativasLista"></ul>

<canvas id="grafico"></canvas>

<h3>Resumo de Votos</h3>
<table>
  <thead>
    <tr>
      <th>Turma</th>
      <th>A</th>
      <th>B</th>
      <th>C</th>
      <th>D</th>
    </tr>
  </thead>
  <tbody id="tabelaResumo">
    <tr><td>100</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
    <tr><td>101</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
    <tr><td>102</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
    <tr><td>103</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
  </tbody>
</table>

<script>
let turmaSelecionada = null;
let perguntaTexto = "";
let alternativas = {};

const respostasPorTurma = {
  '100': [0,0,0,0],
  '101': [0,0,0,0],
  '102': [0,0,0,0],
  '103': [0,0,0,0]
};

const dados = {
  labels: ['A', 'B', 'C', 'D'],
  datasets: [
    { label: 'Turma 100', data: [0,0,0,0], backgroundColor: ['#4285F4','#DB4437','#F4B400','#0F9D58'] },
    { label: 'Turma 101', data: [0,0,0,0], backgroundColor: ['#8AB4F8','#F28B82','#FDD663','#81C995'] },
    { label: 'Turma 102', data: [0,0,0,0], backgroundColor: ['#174EA6','#A50E0E','#E37400','#0D652D'] },
    { label: 'Turma 103', data: [0,0,0,0], backgroundColor: ['#AECBFA','#F6AEA9','#FFE599','#B7E1CD'] }
  ]
};

const ctx = document.getElementById('grafico').getContext('2d');
const grafico = new Chart(ctx, { type: 'doughnut', data: dados, options: { responsive: true, plugins:{ legend:{position:'bottom'} } } });

function iniciarPesquisa() {
  perguntaTexto = document.getElementById("perguntaInput").value;
  alternativas = {
    A: document.getElementById("altA").value,
    B: document.getElementById("altB").value,
    C: document.getElementById("altC").value,
    D: document.getElementById("altD").value
  };
  document.getElementById("perguntaAtual").innerText = perguntaTexto;
  document.getElementById("alternativasLista").innerHTML = `
    <li>A) ${alternativas.A}</li>
    <li>B) ${alternativas.B}</li>
    <li>C) ${alternativas.C}</li>
    <li>D) ${alternativas.D}</li>
  `;
  document.getElementById("cadastroQuestao").style.display = "none";
  document.getElementById("selecionarTurma").style.display = "flex";
}

function escolherTurma(turma) {
  turmaSelecionada = turma;
  document.getElementById("etapaTitulo").innerText = `Turma ${turma} selecione a alternativa`;
  document.getElementById("selecionarTurma").style.display = "none";
  document.getElementById("selecionarAlternativa").style.display = "flex";
}

function registrarResposta(opcao) {
  const index = {A:0,B:1,C:2,D:3}[opcao];
  respostasPorTurma[turmaSelecionada][index]++;

  atualizarPorcentagens();
  atualizarTabela();

  document.getElementById("selecionarAlternativa").style.display = "none";
  document.getElementById("selecionarTurma").style.display = "flex";
  turmaSelecionada = null;
}

function atualizarPorcentagens() {
  // Atualiza os datasets em %
  for (let i=0;i<4;i++){
    const turmaKey = ['100','101','102','103'][i];
    const soma = respostasPorTurma[turmaKey].reduce((a,b)=>a+b,0);
    if(soma===0){
      dados.datasets[i].data = [0,0,0,0];
    }else{
      dados.datasets[i].data = respostasPorTurma[turmaKey].map(v=>((v/soma)*100).toFixed(1));
    }
  }
  grafico.update();
}

function atualizarTabela() {
  const tbody = document.getElementById("tabelaResumo");
  tbody.innerHTML = "";
  for (const turma in respostasPorTurma){
    const [a,b,c,d] = respostasPorTurma[turma];
    tbody.innerHTML += `<tr><td>${turma}</td><td>${a}</td><td>${b}</td><td>${c}</td><td>${d}</td></tr>`;
  }
}
</script>

</body>
</html>
