# valrntine-<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Saint Valentin 💖</title>
  <style>
    body {
      font-family: 'Arial', sans-serif;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      text-align: center;
      color: #fff;
    }
    .card {
      background: rgba(255,255,255,0.2);
      padding: 40px;
      border-radius: 20px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.2);
    }
    h1 {
      font-size: 2.5em;
      margin-bottom: 20px;
    }
    button {
      font-size: 1.2em;
      padding: 15px 30px;
      margin: 10px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
    }
    .yes {
      background: #ff4d6d;
      color: white;
    }
    .no {
      background: #fff;
      color: #ff4d6d;
    }
  </style>
</head>
<body>

  <div class="card">
    <h1>Tu veux être ma Valentine ? 💘</h1>
    <button class="yes" onclick="yes()">Oui 😍</button>
    <button class="no" onclick="no()">Non 🙃</button>
  </div>

  <script>
    function yes() {
      document.body.innerHTML = "<h1>Yaaaay 💖 J’ai trop hâte ❤️</h1>";
    }
    function no() {
      alert("Impossible 😌 Réfléchis encore 💕");
    }
  </script>

</body>
</html>
