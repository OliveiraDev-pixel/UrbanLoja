# 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Conheça a Loja Urban em Montes Claros. Entre em contato e confira as novidades.">
<title>Loja Urban | Moda e Estilo</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background: #fff;
    color: #171717;
}

header {
    background: #101010;
    color: white;
    padding: 22px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 27px;
    font-weight: bold;
    letter-spacing: 3px;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 24px;
    font-size: 14px;
}

nav a:hover {
    color: #aaa;
}

.hero {
    min-height: 500px;
    background:
    linear-gradient(90deg, rgba(0,0,0,.8), rgba(0,0,0,.2)),
    url("https://images.unsplash.com/photo-1445205170230-053b83016050?w=1600");
    background-size: cover;
    background-position: center;
    display: flex;
    align-items: center;
    padding: 8%;
    color: white;
}

.hero-content {
    max-width: 550px;
}

.hero h1 {
    font-size: clamp(40px, 6vw, 65px);
    margin-bottom: 20px;
    letter-spacing: 2px;
}

.hero p {
    font-size: 18px;
    line-height: 1.6;
    margin-bottom: 30px;
}

.btn {
    display: inline-block;
    padding: 15px 27px;
    background: white;
    color: black;
    text-decoration: none;
    font-weight: bold;
    border-radius: 3px;
    transition: .3s;
}

.btn:hover {
    background: #ccc;
}

section {
    padding: 75px 8%;
}

.section-title {
    text-align: center;
    font-size: 32px;
    margin-bottom: 15px;
}

.section-subtitle {
    text-align: center;
    color: #777;
    margin-bottom: 40px;
}

.products {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
}

.product {
    background: #f5f5f5;
    text-align: center;
    padding-bottom: 22px;
}

.product img {
    width: 100%;
    height: 310px;
    object-fit: cover;
}

.product h3 {
    margin: 18px 0 10px;
}

.product p {
    color: #666;
    margin-bottom: 15px;
}

.product a {
    color: black;
    font-weight: bold;
    text-decoration: none;
    border-bottom: 1px solid black;
}

.about {
    background: #111;
    color: white;
    text-align: center;
}

.about p {
    max-width: 700px;
    margin: 20px auto;
    line-height: 1.8;
    color: #ccc;
}

.contact {
    text-align: center;
}

.contact p {
    margin: 15px 0;
    color: #555;
}

.contact .btn {
    background: #111;
    color: white;
    margin: 10px;
}

footer {
    background: #101010;
    color: white;
    text-align: center;
    padding: 28px 15px;
    line-height: 1.8;
}

footer a {
    color: white;
}

@media (max-width: 700px) {
    header {
        flex-direction: column;
        gap: 20px;
    }

    nav {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        gap: 15px;
    }

    nav a {
        margin: 0;
        font-size: 13px;
    }

    .hero {
        min-height: 430px;
    }

    .products {
        grid-template-columns: 1fr;
    }

    .product img {
        height: 350px;
    }

    section {
        padding: 55px 6%;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">URBAN.</div>

    <nav>
        <a href="#inicio">Início</a>
        <a href="#novidades">Novidades</a>
        <a href="#sobre">Sobre</a>
        <a href="#contato">Contato</a>
    </nav>
</header>

<main>

<section class="hero" id="inicio">
    <div class="hero-content">
        <h1>SEU ESTILO.<br>SUA IDENTIDADE.</h1>

        <p>
            Descubra novas possibilidades para o seu estilo.
            Conheça a Loja Urban e confira nossas novidades.
        </p>

        <a class="btn"
        href="https://wa.me/5538988483153?text=Olá! Gostaria de conhecer as novidades da Loja Urban."
        target="_blank">
            CONHEÇA A LOJA
        </a>
    </div>
</section>

<section id="novidades">

    <h2 class="section-title">Destaques</h2>

    <p class="section-subtitle">
        Confira algumas inspirações de moda e estilo.
    </p>

    <div class="products">

        <div class="product">
            <img src="https://images.unsplash.com/photo-1523398002811-999ca8dec234?w=700"
            alt="Inspiração de moda casual">

            <h3>Estilo Casual</h3>
            <p>Conforto e personalidade.</p>

            <a href="https://wa.me/5538988483153"
            target="_blank">CONSULTAR</a>
        </div>

        <div class="product">
            <img src="https://images.unsplash.com/photo-1483985988355-763728e1935b?w=700"
            alt="Inspiração de roupas modernas">

            <h3>Moda Urbana</h3>
            <p>Estilo para diferentes ocasiões.</p>

            <a href="https://wa.me/5538988483153"
            target="_blank">CONSULTAR</a>
        </div>

        <div class="product">
            <img src="https://images.unsplash.com/photo-1490481651871-ab68de25d43d?w=700"
            alt="Inspiração de tendências de moda">

            <h3>Novidades</h3>
            <p>Entre em contato e confira as opções.</p>

            <a href="https://wa.me/5538988483153"
            target="_blank">CONSULTAR</a>
        </div>

    </div>
</section>

<section class="about" id="sobre">

    <h2 class="section-title">SOBRE A URBAN</h2>

    <p>
        A Loja Urban está localizada em Montes Claros,
        Minas Gerais. Nosso espaço é dedicado à moda
        e ao estilo.

        Entre em contato para conhecer nossos produtos,
        consultar disponibilidade e descobrir novidades.
    </p>

</section>

<section class="contact" id="contato">

    <h2 class="section-title">FALE CONOSCO</h2>

    <p>Quer conhecer nossos produtos? Entre em contato!</p>

    <p><strong>Telefone:</strong> (38) 98848-3153</p>

    <p><strong>Endereço:</strong> Rua da Democracia, 62A,
    Alterosas, Montes Claros - MG</p>

    <p><strong>Horário informado online:</strong><br>
    Segunda a sexta: 09h às 19h<br>
    Sábado: 09h às 18h
    </p>

    <a class="btn"
    href="https://wa.me/5538988483153"
    target="_blank">
        WHATSAPP
    </a>

    <a class="btn"
    href="https://instagram.com/urbanloja_"
    target="_blank">
        INSTAGRAM
    </a>

    <a class="btn"
    href="https://maps.app.goo.gl/zc2V33y5btn9XDCu5?g_st=ic"
    target="_blank">
        COMO CHEGAR
    </a>

</section>

</main>

<footer>
    <h3>URBAN.</h3>
    <p>Moda, estilo e personalidade.</p>
    <p>Montes Claros - MG</p>
    <p>© 2026 Loja Urban</p>
</footer>

</body>
</html>

