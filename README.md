<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Mods HOLA</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <header>
    <img src="logo.png" alt="Mods HOLA" width="120">
    <h1>Mods HOLA</h1>
    <p>Descargá mods fácil y rápido</p>
  </header>

  <input type="text" id="buscador" placeholder="Buscar mod...">

  <div id="mods"></div>

  <script src="script.js"></script>
</body>
</html>body {
  background: #0d0d0d;
  color: #fff;
  font-family: Arial, sans-serif;
  text-align: center;
}

header img {
  margin-top: 20px;
}

input {
  padding: 10px;
  width: 80%;
  margin: 20px;
}

.mod {
  border: 1px solid #444;
  margin: 10px;
  padding: 10px;
}

a {
  color: #00ff99;
}[
  {
    "nombre": "OptiFine",
    "juego": "Minecraft",
    "version": "1.20",
    "link": "https://ejemplo.com/optifine.jar"
  },
  {
    "nombre": "Shader Cool",
    "juego": "Minecraft",
    "version": "1.20",
    "link": "https://ejemplo.com/shader.zip"
  }
]fetch("mods.json")
  .then(r => r.json())
  .then(mods => {
    const cont = document.getElementById("mods");
    const buscador = document.getElementById("buscador");

    function mostrar(lista) {
      cont.innerHTML = "";
      lista.forEach(m => {
        cont.innerHTML += `
          <div class="mod">
            <h3>${m.nombre}</h3>
            <p>${m.juego} ${m.version}</p>
            <a href="${m.link}" target="_blank">Descargar</a>
          </div>
        `;
      });
    }

    mostrar(mods);

    buscador.addEventListener("input", () => {
      const texto = buscador.value.toLowerCase();
      mostrar(mods.filter(m =>
        m.nombre.toLowerCase().includes(texto) ||
        m.juego.toLowerCase().includes(texto)
      ));
    });
  });
