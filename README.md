<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Henry Caster - Torneos Free Fire</title>
  <!-- Fuente estilo grafiti desde Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Permanent+Marker&family=Press+Start+2P&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Press Start 2P', cursive;
      background: #0a0a0a;
      color: #fff;
      margin: 0;
      padding: 0;
    }
    header {
      background: linear-gradient(90deg, #ff00ff, #00ffff);
      padding: 30px;
      text-align: center;
    }
    header h1 {
      font-family: 'Permanent Marker', cursive;
      font-size: 3em;
      color: #fff;
      text-shadow: 2px 2px #000;
    }
    nav {
      background: #111;
      padding: 15px;
      text-align: center;
    }
    nav a {
      color: #00ffff;
      margin: 0 20px;
      text-decoration: none;
      font-weight: bold;
      transition: 0.3s;
    }
    nav a:hover {
      color: #ff00ff;
    }
    section {
      padding: 40px;
      text-align: center;
    }
    .torneo {
      background: #1a1a1a;
      margin: 20px auto;
      padding: 20px;
      border-radius: 12px;
      max-width: 600px;
      box-shadow: 0 0 15px #ff00ff;
    }
    .torneo h2 {
      font-family: 'Permanent Marker', cursive;
      color: #00ffff;
    }
    form {
      margin-top: 20px;
    }
    input, button {
      padding: 12px;
      margin: 8px;
      border: none;
      border-radius: 5px;
      font-family: 'Press Start 2P', cursive;
    }
    input {
      width: 250px;
    }
    button {
      background: #ff00ff;
      color: #fff;
      cursor: pointer;
      transition: 0.3s;
    }
    button:hover {
      background: #00ffff;
      color: #000;
    }
    footer {
      background: #111;
      text-align: center;
      padding: 20px;
      margin-top: 30px;
      font-size: 0.9em;
      color: #888;
    }
  </style>
</head>
<body>
  <header>
    <h1>Henry Caster</h1>
    <p>Torneos Free Fire</p>
  </header>
  <nav>
    <a href="#torneos">Torneos</a>
    <a href="#inscripcion">Inscripción</a>
    <a href="#contacto">Contacto</a>
  </nav>
  <section id="torneos">
    <h2>Próximos Torneos</h2>
    <div class="torneo">
      <h2>Torneo Abril 2026</h2>
      <p>Fecha: 25 de abril, 2026</p>
      <p>Premio: 1000 diamantes</p>
    </div>
    <div class="torneo">
      <h2>Torneo Mayo 2026</h2>
      <p>Fecha: 10 de mayo, 2026</p>
      <p>Premio: Pase Élite</p>
    </div>
  </section>
  <section id="inscripcion">
    <h2>Inscríbete Aquí</h2>
    <form>
      <input type="text" placeholder="Nombre del jugador" required>
      <input type="text" placeholder="ID de Free Fire" required>
      <input type="email" placeholder="Correo electrónico" required>
      <button type="submit">Inscribirme</button>
    </form>
  </section>
  <section id="contacto">
    <h2>Contacto</h2>
    <p>Correo: henrycaster@torneos.com</p>
    <p>WhatsApp: +503 7000 0000</p>
  </section>
  <footer>
    <p>&copy; 2026 Henry Caster - Torneos Free Fire</p>
  </footer>
</body>
</html>

