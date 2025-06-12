<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Quiz Educação Ambiental</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #90EE90; /* verde escuro e agradável */
      color: white;
      margin: 0;
      padding: 0;
      min-height: 100vh;
    }

    #grupo-nome {
      position: fixed;
      top: 15px;
      right: 20px;
      background-color: rgba(0, 0, 0, 0.5);
      padding: 8px 12px;
      border-radius: 10px;
      font-size: 14px;
      color: white;
      font-weight: bold;
      user-select: none;
    }

    .container {
      max-width: 600px;
      margin: 100px auto;
      background-color: rgba(0, 0, 0, 0.5);
      padding: 20px;
      border-radius: 15px;
      text-align: center;
    }

    button {
      background-color: #4CAF50;
      color: white;
      padding: 10px 20px;
      margin-top: 15px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      font-size: 16px;
      user-select: none;
      transition: background-color 0.3s ease;
    }

    button:hover {
      background-color: #45a049;
    }

    .options {
      margin-top: 20px;
    }

    .options button {
      display: block;
      width: 100%;
      margin: 8px 0;
      text-align: left;
      padding-left: 15px;
    }

    #result {
      font-weight: bold;
      font-size: 18px;
      margin-top: 20px;
    }
  </style>
</head>
<body>
  <div id="grupo-nome">Educação Ambiental 1° E</div>

  <div class="container">
    <h2 id="question">Sejam bem-vindos! Este é o quiz do nosso grupo de Educação Ambiental.</h2>
    <div class="options" id="options"></div>
    <button onclick="nextQuestion()">Começar</button>
    <div id="result"></div>
  </div>

  <script>
    const quiz = [
      {
        question: "O que é cultura?",
        options: [
          "Valores e tradições",
          "Leis",
          "Habilidades"
        ],
        answer: 0
      },
      {
        question: "O que a Educação ambiental faz?",
        options: [
          "Ignora meio ambiente",
          "Promove consciência ecológica",
          "Consumo excessivo"
        ],
        answer: 1
      },
      {
        question: "O que é etnocentrismo?",
        options: [
          "Respeitar outras culturas",
          "Igualar culturas",
          "Julgar outras culturas"
        ],
        answer: 2
      },
      {
        question: "Relativismo cultural faz?",
        options: [
          "Valoriza diversidade",
          "Impõe cultura",
          "Ignora culturas"
        ],
        answer: 0
      },
      {
        question: "Educação ambiental nas escolas faz?",
        options: [
          "Forma consumistas",
          "Forma cidadãos conscientes",
          "Ignora meio ambiente"
        ],
        answer: 1
      },

      // Mantendo 5 perguntas antigas:
      {
        question: "O que é a coleta seletiva?",
        options: [
          "Separar o lixo comum do reciclável",
          "Coletar lixo apenas aos domingos",
          "Evitar o uso de sacolas plásticas",
          "Jogar lixo em qualquer lugar"
        ],
        answer: 0
      },
      {
        question: "Qual dos seguintes materiais é reciclável?",
        options: [
          "Restos de comida",
          "Plástico",
          "Bituca de cigarro",
          "Papel higiênico usado"
        ],
        answer: 1
      },
      {
        question: "Qual é o principal gás responsável pelo aquecimento global?",
        options: [
          "Oxigênio",
          "Hidrogênio",
          "Gás Carbônico (CO2)",
          "Hélio"
        ],
        answer: 2
      },
      {
        question: "Qual é a principal causa do desmatamento?",
        options: [
          "Construção de parques",
          "Expansão agrícola e pecuária",
          "Turismo sustentável",
          "Reciclagem de papel"
        ],
        answer: 1
      },
      {
        question: "Por que é importante preservar as florestas?",
        options: [
          "Para aumentar a poluição",
          "Para proteger habitats e combater mudanças climáticas",
          "Para construir mais cidades",
          "Para cortar madeira sem limites"
        ],
        answer: 1
      }
    ];

    let currentQuestion = -1;
    let score = 0;

    function nextQuestion() {
      currentQuestion++;
      if (currentQuestion < quiz.length) {
        showQuestion();
      } else {
        document.getElementById("question").textContent = "Fim do quiz!";
        document.getElementById("options").innerHTML = "";
        document.getElementById("result").textContent = "Sua pontuação: " + score + " de " + quiz.length;
      }
    }

    function showQuestion() {
      const q = quiz[currentQuestion];
      document.getElementById("question").textContent = q.question;
      const optionsDiv = document.getElementById("options");
      optionsDiv.innerHTML = "";
      q.options.forEach((opt, i) => {
        const btn = document.createElement("button");
        btn.textContent = opt;
        btn.onclick = () => checkAnswer(i);
        optionsDiv.appendChild(btn);
      });
      document.getElementById("result").textContent = "";
    }

    function checkAnswer(i) {
      if (i === quiz[currentQuestion].answer) {
        score++;
        alert("Correto!");
      } else {
        alert("Errado!");
      }
      nextQuestion();
    }
  </script>
</body>
</html>
