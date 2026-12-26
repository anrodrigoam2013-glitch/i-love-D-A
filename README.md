<?php
$angel = "Ángel";
$darlin = "Darlin";
$cancion = "https://open.spotify.com/search/Guns%20N%27%20Roses%20Patience";
?>

<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ángel & Darlin | Nuestra historia</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #100b0e;
    color: #f4e9e9;
    font-family: Georgia, serif;
    overflow-x: hidden;
}

body::before,
body::after {
    content: "";
    position: fixed;
    width: 300px;
    height: 300px;
    border-radius: 50%;
    filter: blur(100px);
    z-index: -1;
    animation: luces 7s infinite alternate;
}

body::before {
    background: #8d193b;
    top: 10%;
    left: -100px;
}

body::after {
    background: #596344;
    bottom: 5%;
    right: -100px;
}

@keyframes luces {
    from { opacity: .15; transform: scale(.8); }
    to { opacity: .5; transform: scale(1.3); }
}

header {
    text-align: center;
    padding: 100px 20px;
    min-height: 90vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
}

header small {
    letter-spacing: 5px;
    color: #b7a3a4;
}

h1 {
    font-size: clamp(50px, 10vw, 90px);
    margin: 30px 0;
    font-weight: normal;
}

h1 span {
    color: #a52c4c;
}

header p {
    max-width: 550px;
    line-height: 1.8;
    color: #d4c4c6;
}

section {
    max-width: 750px;
    margin: 40px auto;
    padding: 40px 25px;
    background: #24171d;
    border: 1px solid #713347;
    text-align: center;
    border-radius: 8px;
}

h2 {
    font-size: 35px;
    font-weight: normal;
    margin: 20px 0;
}

p {
    line-height: 1.9;
}

a {
    color: white;
    text-decoration: none;
}

.music, .open-letter {
    display: inline-block;
    padding: 15px 25px;
    margin-top: 25px;
    background: #681d36;
    border: 1px solid #bd6079;
    border-radius: 30px;
    cursor: pointer;
    transition: .3s;
}

.music:hover, .open-letter:hover {
    box-shadow: 0 0 25px #b52c53;
    transform: scale(1.04);
}

.heart {
    color: #b52c53;
    font-size: 30px;
    margin: 25px;
    animation: latido 2s infinite;
}

@keyframes latido {
    50% { transform: scale(1.3); }
}

.letter {
    max-height: 0;
    overflow: hidden;
    opacity: 0;
    transition: max-height 1s ease, opacity .8s ease;
}

.letter.active {
    max-height: 650px;
    opacity: 1;
}

.paper {
    background: #eee0d5;
    color: #3c2029;
    padding: 30px;
    margin-top: 25px;
    text-align: left;
    border-radius: 5px;
    box-shadow: 0 0 25px #0008;
}

.paper p {
    margin-bottom: 18px;
    color: #49343a;
}

.signature {
    text-align: right;
    color: #7d203e;
    font-style: italic;
}

footer {
    text-align: center;
    padding: 50px 15px;
    color: #a99a9d;
    letter-spacing: 3px;
    font-size: 12px;
}

@media(max-width:600px) {
    section { margin: 25px 15px; }
}
</style>
</head>

<body>

<header>
    <small>UNA HISTORIA DE DOS</small>

    <h1>
        <?= htmlspecialchars($angel) ?>
        <span>&</span><br>
        <?= htmlspecialchars($darlin) ?>
    </h1>

    <div class="heart">♥</div>

    <p>
        Entre canciones, recuerdos y momentos especiales,
        existe una historia que merece ser contada.
    </p>

    <a class="music"
       href="<?= htmlspecialchars($cancion) ?>"
       target="_blank" rel="noopener">
       ♫ ESCUCHAR PATIENCE
    </a>
</header>

<section>
    <small>CAPÍTULO UNO</small>
    <h2>Nuestra historia</h2>

    <p>
        No necesitamos que todo sea perfecto.
        Lo bonito está en compartir momentos,
        sonrisas y recuerdos que siempre
        tendrán un lugar especial.
    </p>
</section>

<section>
    <small>UNA CARTA PARA TI</small>
    <h2>Algo que quiero decirte...</h2>

    <p>
        Hay palabras que merecen un momento especial.
        Esta carta es para ti, Darlin.
    </p>

    <button class="open-letter" onclick="toggleLetter()">
        ♥ ABRIR MI CARTA ♥
    </button>

    <div class="letter" id="letter">
        <div class="paper">
            <p>Para Darlin:</p>

            <p>
                No sé cómo explicar todo lo que significas
                para mí, pero sí sé que me alegra tenerte
                en mi vida.
            </p>

            <p>
                Entre tantas canciones, momentos y caminos,
                me gusta que exista una historia que podamos
                seguir escribiendo juntos.
            </p>

            <p>
                Quiero que nunca nos falten las ganas de
                escucharnos, apoyarnos, reír y crear nuevos
                recuerdos.
            </p>

            <p>
                Gracias por formar parte de mi historia.
                Esta página es un pequeño detalle para
                recordarte lo mucho que te aprecio.
            </p>

            <p class="signature">
                Con cariño,<br>
                Ángel ♥
            </p>
        </div>
    </div>
</section>

<section>
    <small>NUESTRA BANDA SONORA</small>
    <h2>Patience</h2>

    <p>
        Guns N' Roses<br>
        Una canción para acompañar nuestra historia.
    </p>

    <a class="music"
       href="<?= htmlspecialchars($cancion) ?>"
       target="_blank" rel="noopener">
       ♫ ESCUCHAR EN SPOTIFY
    </a>
</section>

<footer>
    HECHO CON CARIÑO<br><br>
    ÁNGEL & DARLIN ♥
</footer>

<script>
function toggleLetter() {
    const letter = document.getElementById("letter");
    const button = document.querySelector(".open-letter");

    letter.classList.toggle("active");

    button.textContent = letter.classList.contains("active")
        ? "♥ CERRAR MI CARTA ♥"
        : "♥ ABRIR MI CARTA ♥";
}
</script>

</body>
</html>
