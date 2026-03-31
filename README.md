# Meu-programador
Eu te amo vida
<!DOCTYPE html><html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <title>Pra Você 💖</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      color: #fff;
      text-align: center;
    }.container {
  padding: 50px 20px;
}

h1 {
  font-size: 3em;
  margin-bottom: 10px;
}

p {
  font-size: 1.3em;
  max-width: 600px;
  margin: 20px auto;
}

button {
  background-color: #fff;
  color: #ff4b5c;
  border: none;
  padding: 15px 30px;
  font-size: 1em;
  border-radius: 30px;
  cursor: pointer;
  transition: 0.3s;
}

button:hover {
  background-color: #ff4b5c;
  color: #fff;
}

.hidden {
  display: none;
  margin-top: 30px;
}

/* Coração vinho */
.heart {
  position: relative;
  width: 300px;
  height: 270px;
  margin: 40px auto;
  background-color: #5a0f1c;
  transform: rotate(-45deg);
  display: flex;
  align-items: center;
  justify-content: center;
}

.heart::before,
.heart::after {
  content: "";
  position: absolute;
  width: 300px;
  height: 270px;
  background-color: #5a0f1c;
  border-radius: 50%;
}

.heart::before {
  top: -150px;
  left: 0;
}

.heart::after {
  left: 150px;
  top: 0;
}

.heart-text {
  position: absolute;
  transform: rotate(45deg);
  color: #ffffff;
  font-size: 1.4em;
  width: 70%;
}

  </style>
</head>
<body>  <div class="container">
    <h1>Oi, meu amor 💘</h1>
    <p>
      Eu fiz isso aqui só pra te lembrar o quanto você é importante pra mim.
    </p><button onclick="mostrarMensagem()">Clica aqui 💕</button>

<div id="mensagem" class="hidden">
  <div class="heart">
    <div class="heart-text">
      eu te amo Nathan, meu programado
    </div>
  </div>
</div>

  </div>  <script>
    function mostrarMensagem() {
      document.getElementById('mensagem').style.display = 'block';
    }
  </script></body>
</html>
