# Para-ti

<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Un secreto para ti ♥</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  padding: 20px;
  background: #faeee6;
  color: #805d5a;
  font-family: Georgia, serif;
}

.page {
  max-width: 1150px;
  min-height: 95vh;
  margin: auto;
  padding: 25px 55px;
  border: 2px solid #edcfc7;
  border-radius: 42px;
  background: #fff7ef;
  position: relative;
  overflow: hidden;
}

.decor {
  position: absolute;
  color: #d9aaa2;
  font-size: 38px;
}

.top-left { top: 25px; left: 25px; }
.top-right { top: 25px; right: 25px; }

.header {
  text-align: center;
  margin-bottom: 35px;
}

.header img {
  width: 155px;
  height: 155px;
  object-fit: contain;
  display: block;
  margin: 0 auto 10px;
}

h1 {
  margin: 0;
  font-size: 43px;
  color: #966365;
  font-weight: bold;
}

.subtitle {
  margin-top: 4px;
  color: #c99b95;
  font-size: 22px;
}

.screen {
  max-width: 750px;
  margin: 0 auto;
  animation: appear .8s ease;
}

.intro {
  font-size: 21px;
  line-height: 1.55;
  margin-bottom: 25px;
}

h3 {
  font-size: 22px;
  margin-bottom: 12px;
}

.clues {
  list-style: none;
  padding: 0;
  margin: 0;
}

.clues li {
  display: flex;
  align-items: center;
  gap: 15px;
  margin: 10px 0;
  font-size: 19px;
  line-height: 1.4;
}

.number {
  min-width: 34px;
  height: 34px;
  border-radius: 50%;
  background: #d9a49b;
  color: white;
  display: flex;
  justify-content: center;
  align-items: center;
  font-weight: bold;
}

.separator {
  display: flex;
  align-items: center;
  gap: 15px;
  margin: 25px 0;
  color: #d9a49b;
  font-size: 23px;
}

.separator::before,
.separator::after {
  content: "";
  height: 2px;
  background: #ecd1c8;
  flex: 1;
}

.input-area {
  text-align: center;
}

.inputs {
  display: flex;
  justify-content: center;
  gap: 10px;
  padding: 15px;
  margin: 15px auto 20px;
  max-width: 500px;
  background: #f9e9e2;
  border: 2px solid #efd0c7;
  border-radius: 15px;
}

.inputs input {
  width: 75px;
  height: 75px;
  border: 2px solid #edcfc7;
  border-radius: 16px;
  background: #fff8f1;
  color: #805d5a;
  font-family: Georgia, serif;
  font-size: 30px;
  text-align: center;
  text-transform: uppercase;
  outline: none;
}

.inputs input:focus {
  border-color: #c98d86;
}

button {
  border: none;
  border-radius: 40px;
  background: #c98d86;
  color: white;
  padding: 16px 55px;
  font-family: Georgia, serif;
  font-size: 19px;
  cursor: pointer;
  transition: .2s;
}

button:hover {
  background: #b97d77;
  transform: scale(1.03);
}

#feedback {
  color: #b36f6b;
  min-height: 25px;
  margin-top: 12px;
  font-size: 16px;
}

.hint {
  text-align: center;
  margin-top: 15px;
  color: #b9827e;
  font-size: 16px;
}

.footer {
  text-align: center;
  color: #b99a92;
  margin-top: 55px;
  font-size: 14px;
}

/* PANTALLA DE SORPRESA */

#surpriseScreen {
  display: none;
  max-width: 600px;
  margin: 25px auto;
  padding: 35px 25px;
  text-align: center;
  background: #fbe9e3;
  border: 2px solid #efd0c7;
  border-radius: 40px;
  animation: appear 1s ease;
}

#surpriseScreen img {
  width: 220px;
  height: 220px;
  object-fit: contain;
  display: block;
  margin: 0 auto 15px;
}

.hearts {
  color: #c98282;
  font-size: 28px;
  letter-spacing: 12px;
}

.love-title {
  color: #a76568;
  font-family: Arial, sans-serif;
  font-size: 53px;
  font-weight: bold;
  letter-spacing: 2px;
  margin: 15px 0;
}

.love-heart {
  font-size: 35px;
  color: #bd777b;
  margin-bottom: 25px;
}

.message {
  font-size: 20px;
  line-height: 1.55;
  margin: 20px auto;
}

.signature {
  font-size: 19px;
  margin-top: 30px;
}

@keyframes appear {
  from {
    opacity: 0;
    transform: translateY(15px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 600px) {
  body {
    padding: 10px;
  }

  .page {
    padding: 25px 18px;
    border-radius: 28px;
  }

  h1 {
    font-size: 32px;
  }

  .header img {
    width: 125px;
    height: 125px;
  }

  .intro {
    font-size: 18px;
  }

  .clues li {
    font-size: 16px;
    gap: 10px;
  }

  .inputs {
    gap: 5px;
    padding: 10px;
  }

  .inputs input {
    width: 52px;
    height: 60px;
    font-size: 23px;
  }

  button {
    padding: 14px 38px;
  }

  #surpriseScreen img {
    width: 180px;
    height: 180px;
  }

  .love-title {
    font-size: 42px;
  }

  .message {
    font-size: 18px;
  }
}
</style>
</head>

<body>

<div class="page">

  <div class="decor top-left">♡</div>
  <div class="decor top-right">♡</div>

  <!-- ENCABEZADO: GATITO DEL INICIO -->
  <header class="header">
    <img
      src="https://i.ibb.co/p65ydJDb/231-sin-t-tulo-20261224133207.png"
      alt="Gatito del inicio"
    >

    <h1>Un secreto para ti ♥</h1>
    <div class="subtitle">Confidencial</div>
  </header>

  <!-- PRIMERA INTERFAZ: ACERTIJO -->
  <main id="puzzleScreen" class="screen">

    <div class="intro">
      Encontraste una caja cerrada con cinco espacios.
      Dentro hay un mensaje, pero para abrirla necesitas
      descubrir el código.
    </div>

    <h3>El dueño dejó estas pistas:</h3>

    <ul class="clues">
      <li>
        <span class="number">1</span>
        Soy la letra que aparece después de la S en el abecedario.
      </li>

      <li>
        <span class="number">2</span>
        Soy la letra que abre la palabra «estrella».
      </li>

      <li>
        <span class="number">3</span>
        Soy la primera vocal de «ardilla».
      </li>

      <li>
        <span class="number">4</span>
        Soy la primera letra de «murciélago».
      </li>

      <li>
        <span class="number">5</span>
        Soy la vocal que se repite en «oso».
      </li>
    </ul>

    <div class="separator">♥</div>

    <div class="input-area">
      <h3>Introduce las cinco letras:</h3>

      <div class="inputs">
        <input maxlength="1" aria-label="Primera letra">
        <input maxlength="1" aria-label="Segunda letra">
        <input maxlength="1" aria-label="Tercera letra">
        <input maxlength="1" aria-label="Cuarta letra">
        <input maxlength="1" aria-label="Quinta letra">
      </div>

      <button type="button" onclick="unlock()">
        Abrir caja&nbsp; →
      </button>

      <div id="feedback"></div>
    </div>

    <div class="hint">
      ♧ Pista: No hay xd
    </div>

  </main>

  <!-- SEGUNDA INTERFAZ: GATITO CON CORAZÓN -->
  <section id="surpriseScreen">

    <div class="hearts">♥　♥　♥</div>

    <img
      src="https://i.ibb.co/ZRjdFcZY/Gato-1.png"
      alt="Gatito con corazón"
    >

    <div class="love-title">TE AMO</div>

    <div class="love-heart">♥</div>

    <div class="message">
      ¡Lo descubriste!<br>
      Ese es el mensaje que queria decirte, una persona especial se merece algo igual de especial.
    </div>

    <div class="signature">
      Y sí, es para ti. ♥
    </div>

  </section>

  <footer class="footer">
    ———　Hecho con cariño　———
  </footer>

</div>

<script>
const boxes = document.querySelectorAll(".inputs input");

// Pasar automáticamente a la siguiente casilla
boxes.forEach((box, index) => {
  box.addEventListener("input", () => {
    box.value = box.value.toUpperCase().slice(0, 1);

    if (box.value && index < boxes.length - 1) {
      boxes[index + 1].focus();
    }
  });

  box.addEventListener("keydown", (event) => {
    if (event.key === "Backspace" && !box.value && index > 0) {
      boxes[index - 1].focus();
    }

    if (event.key === "Enter") {
      unlock();
    }
  });
});

// Desbloquear la sorpresa
function unlock() {
  const answer = Array.from(boxes)
    .map(box => box.value.trim().toUpperCase())
    .join("");

  const feedback = document.getElementById("feedback");
  const puzzle = document.getElementById("puzzleScreen");
  const surprise = document.getElementById("surpriseScreen");

  if (answer === "TEAMO") {
    puzzle.style.display = "none";
    surprise.style.display = "block";

    // Ocultar el encabezado del inicio
    document.querySelector(".header").style.display = "none";

    window.scrollTo({
      top: 0,
      behavior: "smooth"
    });

    feedback.textContent = "";
  } else {
    feedback.textContent =
      "Mmm... ese no es el código. ¡Inténtalo otra vez! ";

    boxes.forEach(box => box.value = "");
    boxes[0].focus();
  }
}
</script>

</body>
</html>
