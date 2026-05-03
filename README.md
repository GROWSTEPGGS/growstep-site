[index.html](https://github.com/user-attachments/files/27321342/index.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>GROWSTEP™</title>

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&display=swap" rel="stylesheet">

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Inter', sans-serif;
    background: #0a0a0a;
    color: white;
    overflow-x: hidden;
}

/* NAV */
nav {
    position: fixed;
    width: 100%;
    padding: 20px 10%;
    display: flex;
    justify-content: space-between;
    backdrop-filter: blur(10px);
    z-index: 1000;
}

nav h2 {
    font-weight: 800;
}

/* HERO */
.hero {
    height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 0 10%;
}

.hero h1 {
    font-size: 80px;
    line-height: 1;
}

.hero p {
    margin-top: 20px;
    font-size: 20px;
    color: #aaa;
    max-width: 500px;
}

.btn {
    margin-top: 30px;
    padding: 15px 30px;
    background: linear-gradient(90deg, #2ecc71, #00ffae);
    border: none;
    font-weight: bold;
    cursor: pointer;
    border-radius: 10px;
}

/* IMAGE HERO */
.hero-img {
    position: absolute;
    right: 5%;
    bottom: 0;
    width: 500px;
    transform: translateY(50px);
    opacity: 0;
    transition: 1s;
}

.hero-img.show {
    transform: translateY(0);
    opacity: 1;
}

/* SECTIONS */
section {
    padding: 120px 10%;
}

h2 {
    font-size: 40px;
    margin-bottom: 20px;
}

.grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 30px;
}

.card {
    background: #141414;
    padding: 30px;
    border-radius: 20px;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-10px);
    background: #1f1f1f;
}

/* PRODUCT */
.product img {
    width: 100%;
    border-radius: 20px;
    margin-bottom: 15px;
}

/* SCROLL ANIMATION */
.hidden {
    opacity: 0;
    transform: translateY(40px);
    transition: 0.8s;
}

.show {
    opacity: 1;
    transform: translateY(0);
}

/* CTA */
.cta {
    text-align: center;
}

.cta h2 {
    font-size: 50px;
}

/* FOOTER */
footer {
    text-align: center;
    padding: 40px;
    color: #777;
}
</style>
</head>

<body>

<nav>
    <h2>GROWSTEP™</h2>
</nav>

<!-- HERO -->
<section class="hero">
    <h1>Não compre tamanho.</h1>
    <h1>Invista em crescimento.</h1>

    <p>O primeiro tênis infantil que acompanha o desenvolvimento do seu filho.</p>

    <button class="btn">Comprar agora</button>

    <img src="tenis-hero.png" class="hero-img" id="heroImg">
</section>

<!-- PROBLEMA -->
<section class="hidden">
    <h2>O sistema atual está quebrado</h2>
    <p>Crianças crescem rápido. O mercado não acompanha.</p>
    <p>Resultado: desperdício, custo alto e frustração.</p>
</section>

<!-- SOLUÇÃO -->
<section class="hidden">
    <h2>GROWSTEP muda tudo</h2>

    <div class="grid">
        <div class="card">
            <h3>Expansão inteligente</h3>
            <p>Até 5 tamanhos em um único tênis</p>
        </div>

        <div class="card">
            <h3>Durabilidade extrema</h3>
            <p>Até 3 anos de uso</p>
        </div>

        <div class="card">
            <h3>Sustentável</h3>
            <p>Redução de até 70% no descarte</p>
        </div>
    </div>
</section>

<!-- PRODUTOS -->
<section class="hidden">
    <h2>Escolha o seu estilo</h2>

    <div class="grid">

        <div class="product card">
            <img src="school.png">
            <h3>School</h3>
            <p>Minimalista e confiável</p>
        </div>

        <div class="product card">
            <img src="casual.png">
            <h3>Play</h3>
            <p>Expressivo e moderno</p>
        </div>

        <div class="product card">
            <img src="active.png">
            <h3>Active</h3>
            <p>Performance e resistência</p>
        </div>

    </div>
</section>

<!-- TECNOLOGIA -->
<section class="hidden">
    <h2>Tecnologia visível</h2>
    <p>O sistema de expansão faz parte do design.</p>
</section>

<!-- CTA FINAL -->
<section class="cta hidden">
    <h2>O futuro do calçado infantil começa aqui</h2>
    <button class="btn">Quero meu GROWSTEP</button>
</section>

<footer>
    © 2026 GROWSTEP™ — Cresce com você
</footer>

<script>
const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
        if(entry.isIntersecting){
            entry.target.classList.add("show");
        }
    });
});

document.querySelectorAll(".hidden").forEach(el => observer.observe(el));

// HERO IMAGE ANIMATION
window.onload = () => {
    document.getElementById("heroImg").classList.add("show");
};
</script>

</body>
</html>
