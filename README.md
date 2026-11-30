
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>W7NNON | Technology</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #050505;
    color: #fff;
    font-family: Arial, Helvetica, sans-serif;
    overflow-x: hidden;
}

a {
    color: inherit;
    text-decoration: none;
}

header {
    min-height: 90vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 30px;
    background:
      radial-gradient(ellipse at center, #292929 0%, #080808 65%, #000 100%);
    border-bottom: 1px solid #333;
}

.logo {
    font-size: clamp(55px, 12vw, 110px);
    font-weight: 900;
    letter-spacing: 12px;
    animation: fade 2s ease;
}

.subtitle {
    color: #aaa;
    letter-spacing: 4px;
    margin-top: 15px;
    font-size: 13px;
}

.typing {
    margin-top: 35px;
    font-size: 19px;
    color: #ddd;
    min-height: 25px;
}

.status {
    margin-top: 30px;
    padding: 10px 25px;
    border: 1px solid #777;
    border-radius: 30px;
    font-size: 12px;
    letter-spacing: 3px;
}

section {
    max-width: 1100px;
    margin: auto;
    padding: 85px 25px;
}

.section-title {
    font-size: 27px;
    margin-bottom: 35px;
    letter-spacing: 3px;
    border-left: 4px solid white;
    padding-left: 15px;
}

.about {
    color: #aaa;
    line-height: 1.9;
    font-size: 16px;
}

.projects {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(270px, 1fr));
    gap: 25px;
}

.card {
    background: linear-gradient(145deg, #171717, #080808);
    border: 1px solid #333;
    padding: 30px;
    border-radius: 12px;
    transition: .3s;
}

.card:hover {
    transform: translateY(-8px);
    border-color: #fff;
    box-shadow: 0 10px 35px #ffffff12;
}

.card h3 {
    font-size: 24px;
    margin-bottom: 15px;
}

.card p {
    color: #aaa;
    line-height: 1.7;
}

.tag {
    display: inline-block;
    border: 1px solid #666;
    padding: 6px 10px;
    margin: 15px 5px 0 0;
    font-size: 10px;
    letter-spacing: 1px;
}

.skills {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
}

.skill {
    background: #151515;
    border: 1px solid #444;
    padding: 15px 20px;
    border-radius: 7px;
    color: #ddd;
    transition: .3s;
}

.skill:hover {
    background: white;
    color: black;
}

.stats {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 20px;
}

.stats img {
    max-width: 100%;
    height: auto;
}

.gif {
    display: block;
    width: min(100%, 650px);
    margin: auto;
    border-radius: 12px;
    opacity: .85;
}

.contact {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 15px;
}

.contact a {
    border: 1px solid #777;
    padding: 14px 25px;
    border-radius: 6px;
    transition: .3s;
}

.contact a:hover {
    background: white;
    color: black;
}

footer {
    text-align: center;
    padding: 55px 20px;
    border-top: 1px solid #333;
    color: #888;
    letter-spacing: 2px;
}

@keyframes fade {
    from { opacity: 0; transform: translateY(25px); }
    to { opacity: 1; transform: translateY(0); }
}

@media(max-width:600px) {
    .logo { letter-spacing: 5px; }
    .subtitle { letter-spacing: 2px; }
    section { padding: 60px 20px; }
}
</style>
</head>

<body>

<header>
    <div class="logo">W7NNON</div>

    <div class="subtitle">
        TECHNOLOGY | DEVELOPMENT | AUTOMATION
    </div>

    <div class="typing" id="typing"></div>

    <div class="status">● ONLINE — BUILDING PROJECTS</div>
</header>

<section>
    <h2 class="section-title">◈ SOBRE MIM</h2>

    <p class="about">
        Sou estudante de T.I. e entusiasta de tecnologia,
        desenvolvimento e automação.

        Gosto de explorar novas possibilidades, desenvolver
        ferramentas e transformar ideias em projetos funcionais.

        Meu objetivo é aprender, experimentar e construir
        soluções tecnológicas independentes.
    </p>
</section>

<section>
    <h2 class="section-title">◈ PROJETOS</h2>

    <div class="projects">

        <div class="card">
            <h3>01 / ELYNDRA</h3>
            <p>
                Projeto independente em desenvolvimento.
                Um espaço para criação, experimentação e
                desenvolvimento tecnológico.
            </p>

            <span class="tag">DEVELOPMENT</span>
            <span class="tag">IN PROGRESS</span>
        </div>

        <div class="card">
            <h3>02 / XPLAYER</h3>
            <p>
                Aplicativo multimídia desenvolvido para Xbox 360,
                com proposta de transformar o console em uma
                central de entretenimento.
            </p>

            <br>

            <p>
                🎵 Player musical<br>
                💿 Modo vinil<br>
                📻 Rádios brasileiras<br>
                🎬 Modo cinema<br>
                🎮 Biblioteca de jogos<br>
                🏠 Ambiente 3D explorável<br>
                📺 Reprodução de vídeos
            </p>

            <span class="tag">XBOX 360</span>
            <span class="tag">XEX</span>
            <span class="tag">IN DEVELOPMENT</span>
        </div>

    </div>
</section>

<section>
    <h2 class="section-title">◈ ÁREAS DE INTERESSE</h2>

    <div class="skills">
        <div class="skill">Automação</div>
        <div class="skill">Desenvolvimento Web</div>
        <div class="skill">Tecnologia</div>
        <div class="skill">Xbox 360</div>
        <div class="skill">Videogames</div>
        <div class="skill">Assistência Técnica</div>
        <div class="skill">Sistemas</div>
        <div class="skill">Interfaces</div>
    </div>
</section>

<section>
    <h2 class="section-title">◈ GITHUB STATISTICS</h2>

    <div class="stats">
        <img src="https://github-readme-stats.vercel.app/api?username=weslleyoliveiranunez7-dot&show_icons=true&hide_border=true&bg_color=000000&title_color=FFFFFF&icon_color=FFFFFF&text_color=CCCCCC" alt="GitHub Stats">

        <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=weslleyoliveiranunez7-dot&layout=compact&hide_border=true&bg_color=000000&title_color=FFFFFF&text_color=CCCCCC" alt="Linguagens">

        <img src="https://github-readme-streak-stats.herokuapp.com/?user=weslleyoliveiranunez7-dot&hide_border=true&background=000000&stroke=777777&ring=FFFFFF&fire=FFFFFF&currStreakLabel=FFFFFF" alt="GitHub Streak">

        <img src="https://github-readme-activity-graph.vercel.app/graph?username=weslleyoliveiranunez7-dot&bg_color=000000&color=FFFFFF&line=AAAAAA&point=FFFFFF&hide_border=true" alt="GitHub Activity">
    </div>
</section>

<section>
    <h2 class="section-title">◈ CODING</h2>

    <img
      class="gif"
      src="https://media.giphy.com/media/qgQUggAC3Pfv687qPC/giphy.gif"
      alt="Animação de programação">
</section>

<section>
    <h2 class="section-title">◈ CONTATO</h2>

    <div class="contact">
        <a href="https://github.com/weslleyoliveiranunez7-dot" target="_blank">GITHUB</a>

        <a href="https://www.instagram.com/wesllythe_/" target="_blank">INSTAGRAM</a>
    </div>
</section>

<footer>
    <h2>W7NNON</h2>
    <br>
    <p>BUILDING IDEAS. CREATING TECHNOLOGY.</p>
    <br>
    <small>© 2026 — W7NNON</small>
</footer>

<script>
const phrases = [
    "Desenvolvimento e Tecnologia",
    "Automação e Sistemas",
    "Projetos Independentes",
    "Xbox 360 | XPlayer",
    "Criando o futuro."
];

let phraseIndex = 0;
let charIndex = 0;
let deleting = false;

const typing = document.getElementById("typing");

function typeEffect() {
    const phrase = phrases[phraseIndex];

    typing.textContent = phrase.substring(0, charIndex);

    if (!deleting && charIndex < phrase.length) {
        charIndex++;
        setTimeout(typeEffect, 85);
    } else if (deleting && charIndex > 0) {
        charIndex--;
        setTimeout(typeEffect, 40);
    } else {
        deleting = !deleting;

        if (!deleting) {
            phraseIndex = (phraseIndex + 1) % phrases.length;
        }

        setTimeout(typeEffect, 900);
    }
}

typeEffect();
</script>

</body>
</html>
