# Behind-the-Frontrooms
Site oficial de Behind the frontrooms,se divertia nesse novo mundo!
<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <title>Comics da Sofia</title>
  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      margin: 0;
      background-color: #f9f9f9;
      color: #333;
    }
    header {
      background-color: #6c63ff;
      color: white;
      padding: 20px;
      text-align: center;
    }
    nav {
      display: flex;
      justify-content: center;
      background-color: #eee;
    }
    nav a {
      padding: 15px;
      text-decoration: none;
      color: #333;
    }
    nav a:hover {
      background-color: #ddd;
    }
    section {
      padding: 20px;
    }
    .comic-gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 15px;
    }
    .comic-gallery img {
      width: 100%;
      border-radius: 8px;
    }
    footer {
      text-align: center;
      padding: 20px;
      background-color: #6c63ff;
      color: white;
    }
  </style>
</head>
<body>

<header>
  <h1>Comics da Sofia</h1>
  <p>Bem-vindo ao meu mundo ilustrado!</p>
</header>

<nav>
  <a href="#home">Início</a>
  <a href="#comics">Comics</a>
  <a href="#contato">Contato</a>
</nav>

<section id="home">
  <h2>Sobre mim</h2>
  <p>Sou Sofia, uma artista apaixonada por contar histórias através de quadrinhos. Aqui você encontra minhas criações!</p>
</section>

<section id="comics">
  <h2>Galeria de Comics</h2>
  <div class="comic-gallery">
    <img src="comic1.jpg" alt="Comic 1">
    <img src="comic2.jpg" alt="Comic 2">
    <img src="comic3.jpg" alt="Comic 3">
    <!-- Adicione mais imagens conforme quiser -->
  </div>
</section>

<section id="contato">
  <h2>Fale comigo</h2>
  <form>
    <label>Nome:</label><br>
    <input type="text" name="nome"><br><br>
    <label>Email:</label><br>
    <input type="email" name="email"><br><br>
    <label>Mensagem:</label><br>
    <textarea name="mensagem" rows="5" cols="30"></textarea><br><br>
    <button type="submit">Enviar</button>
  </form>
</section>

<footer>
  <p>© 2025 Sofia Comics. Todos os direitos reservados.</p>
</footer>

</body>
</html>
