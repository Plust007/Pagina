
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PLUST | Official</title>

<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700;900&family=Rajdhani:wght@400;600;700&display=swap" rel="stylesheet">

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    background: #050505;
    color: white;
    font-family: 'Rajdhani', sans-serif;
    overflow-x: hidden;
}

/* FUNDO */

body::before {
    content: "";
    position: fixed;
    inset: 0;
    z-index: -2;
    background:
    radial-gradient(circle at center, #300707 0%, transparent 55%),
    linear-gradient(135deg,#050505,#100303,#050505);
}

.grid {
    position: fixed;
    inset: 0;
    z-index: -1;
    pointer-events: none;
    background-image:
    linear-gradient(rgba(255,0,0,.035) 1px,transparent 1px),
    linear-gradient(90deg,rgba(255,0,0,.035) 1px,transparent 1px);
    background-size: 40px 40px;
}

/* CENTRALIZAÇÃO */

.container {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 35px 15px;
}

.profile {
    width: 100%;
    max-width: 430px;
    padding: 35px 25px;
    text-align: center;
    background: rgba(10,10,10,.92);
    border: 1px solid rgba(255,0,0,.25);
    border-radius: 18px;
    box-shadow: 0 0 45px rgba(255,0,0,.12);
    animation: entrada 1s ease;
}

@keyframes entrada {
    from { opacity: 0; transform: translateY(25px); }
    to { opacity: 1; transform: translateY(0); }
}

/* FOTO DE PERFIL */

.avatar {
    width: 155px;
    height: 155px;
    margin: 0 auto 22px;
    padding: 4px;
    border-radius: 50%;
    background: linear-gradient(135deg,#ff0000,#650000,#ff5555);
    box-shadow: 0 0 15px red, 0 0 35px rgba(255,0,0,.4);
    animation: pulsar 3s infinite;
}

.avatar img {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 50%;
    background: #151515;
}

@keyframes pulsar {
    50% {
        box-shadow: 0 0 30px red, 0 0 55px rgba(255,0,0,.5);
    }
}

/* NOME COM GLITTER */

h1 {
    font-family: 'Orbitron', sans-serif;
    font-size: 45px;
    font-weight: 900;
    letter-spacing: 7px;

    background: linear-gradient(
        110deg,
        #790000,
        #ff2222,
        #ffffff,
        #ff3333,
        #ffffff,
        #a00000,
        #ff5555
    );

    background-size: 300% auto;
    color: transparent;
    background-clip: text;
    -webkit-background-clip: text;

    filter: drop-shadow(0 0 8px red);
    animation: glitter 3s linear infinite;
}

@keyframes glitter {
    to { background-position: 300% center; }
}

.subtitle {
    color: #888;
    font-size: 12px;
    letter-spacing: 4px;
    margin-top: 8px;
}

.line {
    width: 90px;
    height: 2px;
    background: #ff1717;
    margin: 22px auto;
    box-shadow: 0 0 12px red;
}

.description {
    color: #aaa;
    font-size: 17px;
    margin-bottom: 25px;
}

/* BOTÕES NEON */

.buttons {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 11px;
}

.btn {
    display: block;
    position: relative;
    width: 75%;
    max-width: 260px;

    padding: 11px;
    text-decoration: none;

    font-family: 'Orbitron', sans-serif;
    font-size: 10px;
    font-weight: bold;
    letter-spacing: 2px;

    color: #ff3838;
    background: rgba(35,0,0,.55);

    border: 1px solid #a00000;
    border-radius: 5px;

    box-shadow:
        0 0 5px rgba(255,0,0,.25),
        inset 0 0 5px rgba(255,0,0,.1);

    overflow: hidden;
    transition: .3s ease;
}

.btn:hover {
    color: white;
    background: #a90000;
    border-color: #ff3333;
    transform: translateY(-3px) scale(1.04);

    box-shadow:
        0 0 10px red,
        0 0 25px rgba(255,0,0,.7),
        inset 0 0 10px rgba(255,255,255,.1);
}

.btn::before {
    content: "";
    position: absolute;
    top: 0;
    left: -120%;
    width: 60%;
    height: 100%;
    background: linear-gradient(
        90deg,
        transparent,
        rgba(255,255,255,.4),
        transparent
    );
    transform: skewX(-25deg);
    transition: .6s;
}

.btn:hover::before {
    left: 150%;
}

/* RODAPÉ */

.footer {
    color: #555;
    font-size: 12px;
    letter-spacing: 2px;
    margin-top: 28px;
}

.footer span {
    color: red;
}

/* CELULAR */

@media(max-width:480px) {
    .profile {
        padding: 30px 15px;
    }

    h1 {
        font-size: 36px;
    }

    .avatar {
        width: 135px;
        height: 135px;
    }
}
</style>
</head>

<body>

<div class="grid"></div>

<main class="container">

<section class="profile">

    <!-- COLOQUE O LINK DIRETO DA SUA FOTO DO IMGUR -->
    <div class="avatar">
        <img
        src="https://i.imgur.com/SEU_LINK.jpg"
        alt="Foto de perfil Plust"
        onerror="this.style.opacity='.15'">
    </div>

    <h1>PLUST</h1>

    <p class="subtitle">
        GAMER • CREATOR • DIGITAL WORLD
    </p>

    <div class="line"></div>

    <p class="description">
        Bem-vindo ao meu universo.
        Games, criatividade e tecnologia.
    </p>

    <div class="buttons">

        <a class="btn" href="https://youtube.com/" target="_blank">
            ▶ MEU YOUTUBE
        </a>

        <a class="btn" href="#" target="_blank">
            ◈ MEU DISCORD
        </a>

        <a class="btn" href="#" target="_blank">
            ◎ INSTAGRAM
        </a>

        <a class="btn" href="#" target="_blank">
            ⚡ MEUS PROJETOS
        </a>

    </div>

    <div class="footer">
        © 2026 <span>PLUST</span> — ALL RIGHTS RESERVED
    </div>

</section>

</main>

</body>
</html>
