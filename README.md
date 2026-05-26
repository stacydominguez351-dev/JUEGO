<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Juego Educativo</title>

<style>
    body{
        margin:0;
        overflow:hidden;
        background:#87CEEB;
        font-family:Arial;
    }

    #game{
        position:relative;
        width:100vw;
        height:100vh;
        overflow:hidden;
    }

    #player{
        width:50px;
        height:50px;
        background:red;
        position:absolute;
        bottom:100px;
        left:100px;
        border-radius:10px;
    }

    .platform{
        position:absolute;
        background:green;
        height:20px;
    }

    #platform1{
        width:300px;
        bottom:50px;
        left:0;
    }

    #platform2{
        width:200px;
        bottom:150px;
        left:400px;
    }

    #questionBox{
        position:absolute;
        top:20px;
        left:20px;
        background:white;
        padding:15px;
        border-radius:10px;
        display:none;
    }

    button{
        padding:10px;
        margin-top:10px;
        cursor:pointer;
    }
</style>
</head>

<body>

<div id="game">

    <div id="player"></div>

    <div class="platform" id="platform1"></div>
    <div class="platform" id="platform2"></div>

    <div id="questionBox">
        <h2>¿Cuánto es 5 + 3?</h2>
        <input type="number" id="answer">
        <button onclick="checkAnswer()">Responder</button>
    </div>

</div>

<script>

const player = document.getElementById("player");

let x = 100;
let y = 100;
let velocityY = 0;
let gravity = 0.5;
let jumping = false;

const keys = {};

document.addEventListener("keydown", (e)=>{
    keys[e.key] = true;

    if(e.key === " " && !jumping){
        velocityY = -12;
        jumping = true;
    }
});

document.addEventListener("keyup", (e)=>{
    keys[e.key] = false;
});

function update(){

    // Movimiento izquierda
    if(keys["ArrowLeft"]){
        x -= 5;
    }

    // Movimiento derecha
    if(keys["ArrowRight"]){
        x += 5;
    }

    // Gravedad
    velocityY += gravity;
    y += velocityY;

    // Piso
    if(y > 100){
        y = 100;
        velocityY = 0;
        jumping = false;
    }

    // Posición del jugador
    player.style.left = x + "px";
    player.style.bottom = y + "px";

    // Pregunta educativa
    if(x > 350){
        document.getElementById("questionBox").style.display = "block";
    }

    requestAnimationFrame(update);
}

update();

function checkAnswer(){

    const answer = document.getElementById("answer").value;

    if(answer == 8){
        alert("¡Correcto! 🎉");
        document.getElementById("questionBox").style.display = "none";
    }else{
        alert("Incorrecto 😢");
    }
}

</script>

</body>
</html>
