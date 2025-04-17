<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <title>Contato - PRIME</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>Fale Conosco</h1>
    <nav>
      <a href="index.html">Início</a>
      <a href="vagas.html">Vagas</a>
      <a href="contato.html">Contato</a>
    </nav>
  </header>
  <main>
    <h2>Envie seu interesse</h2>
    <form action="mailto:seuemail@cooperativaprime.com" method="post" enctype="text/plain">
      <label for="nome">Nome:</label><br>
      <input type="text" id="nome" name="nome" required><br><br>

      <label for="email">E-mail:</label><br>
      <input type="email" id="email" name="email" required><br><br>

      <label for="mensagem">Mensagem:</label><br>
      <textarea id="mensagem" name="mensagem" rows="5" required></textarea><br><br>

      <input type="submit" value="Enviar">
    </form>
  </main>
  <footer>
    <p>&copy; 2025 PRIME - Todos os direitos reservados.</p>
  </footer>
</body>
</html>