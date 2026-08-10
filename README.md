<!DOCTYPE html>

<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Página web sobre como aprimorar interfaces digitais e a experiência do usuário.">
    <title>Página Web - Interfaces Digitais</title>

```
<link rel="stylesheet" href="style.css">
```

</head>

<body>

```
<header class="cabecalho">
    <div class="container">
        <h1>Interfaces Digitais</h1>

        <nav>
            <a href="#inicio">Início</a>
            <a href="#ux">UX</a>
            <a href="#tecnologias">Tecnologias</a>
            <a href="#responsividade">Responsividade</a>
            <a href="#referencias">Referências</a>
        </nav>

        <button id="temaBtn" class="tema-btn">
            🌙 Modo escuro
        </button>
    </div>
</header>

<main>

    <!-- Seção inicial -->
    <section id="inicio" class="hero">
        <div class="container hero-conteudo">
            <div>
                <p class="destaque">TECNOLOGIA E DESIGN</p>

                <h2>Página web: aprimorando interfaces digitais</h2>

                <p>
                    Uma boa interface digital deve ser simples, acessível,
                    agradável e fácil de utilizar. O objetivo é proporcionar
                    uma experiência positiva para todos os usuários.
                </p>

                <a href="#ux" class="botao">Conheça mais</a>
            </div>

            <div class="card-visual">
                <span>💻</span>
                <h3>Experiência Digital</h3>
                <p>
                    Design, tecnologia e usabilidade trabalhando juntos.
                </p>
            </div>
        </div>
    </section>

    <!-- UX -->
    <section id="ux" class="secao">
        <div class="container">
            <h2>Experiência do Usuário (UX)</h2>

            <p class="introducao">
                UX significa User Experience, ou Experiência do Usuário.
                Ela está relacionada à maneira como uma pessoa interage
                com um site, aplicativo ou sistema.
            </p>

            <div class="cards">

                <article class="card">
                    <div class="icone">🎯</div>Página web: aprimorando interfaces digitais
                    <h3>Usabilidade</h3>
                    <p>
                        A interface deve ser fácil de entender e utilizar,
                        permitindo que o usuário encontre rapidamente
                        aquilo que procura.
                    </p>
                </article>

                <article class="card">
                    <div class="icone">♿</div>
                    <h3>Acessibilidade</h3>
                    <p>
                        O conteúdo deve ser pensado para que pessoas com
                        diferentes necessidades também possam utilizar
                        a página.
                    </p>
                </article>

                <article class="card">
                    <div class="icone">✨</div>
                    <h3>Design</h3>
                    <p>
                        Cores, fontes, espaçamentos e elementos visuais
                        devem contribuir para uma experiência agradável.
                    </p>
                </article>

            </div>
        </div>
    </section>

    <!-- Tecnologias -->
    <section id="tecnologias" class="secao secao-destaque">
        <div class="container">

            <h2>Estrutura de um projeto web</h2>

            <p class="introducao">
                Um projeto web normalmente utiliza diferentes tecnologias,
                cada uma com uma função específica.
            </p>

            <div class="cards">

                <article class="card tecnologia html">
                    <h3>HTML</h3>
                    <p>
                        O HTML é responsável pela estrutura da página.
                        Ele organiza títulos, textos, imagens, links,
                        botões e outros elementos.
                    </p>
                    <code>&lt;h1&gt;Meu site&lt;/h1&gt;</code>
                </article>

                <article class="card tecnologia css">
                    <h3>CSS</h3>
                    <p>
                        O CSS controla a aparência da página, incluindo
                        cores, fontes, tamanhos, espaçamentos e layouts
                        responsivos.
                    </p>
                    <code>color: #2563eb;</code>
                </article>

                <article class="card tecnologia javascript">
                    <h3>JavaScript</h3>
                    <p>
                        O JavaScript adiciona interatividade à página,
                        permitindo criar ações e comportamentos
                        dinâmicos.
                    </p>
                    <code>button.addEventListener()</code>
                </article>

            </div>
        </div>
    </section>
Aprimore a experiência do usuário (UX) em interfaces digitais;
Estruture arquivos de um projeto web, diferenciando HTML, CSS, JavaScript e suas respectivas funções;
Desenvolva layouts responsivos utilizando Flexbox em CSS;
Implemente funcionalidades interativas com JavaScript, como a troca de temas;
Produza conteúdos digitais de forma colaborativa, considerando autoria e referências.
    <!-- Responsividade -->
    <section id="responsividade" class="secao">
        <div class="container">

            <h2>Layouts responsivos com Flexbox</h2>

            <p class="introducao">
                Um layout responsivo adapta o conteúdo para diferentes
                tamanhos de tela, como computadores, tablets e celulares.
            </p>

            <div class="flex-exemplo">

                <div class="flex-item">
                    <strong>📱</strong>
                    <span>Celular</span>
                </div>

                <div class="flex-item">
                    <strong>💻</strong>
                    <span>Computador</span>
                </div>

                <div class="flex-item">
                    <strong>📲</strong>
                    <span>Tablet</span>
                </div>
Página web: aprimorando interfaces digitais
            </div>

            <div class="explicacao">
                <h3>Por que usar Flexbox?</h3>

                <p>
                    O Flexbox facilita a organização dos elementos em
                    linhas ou colunas e permite que eles se adaptem
                    automaticamente ao espaço disponível.
                </p>
            </div>

        </div>
    </section>

    <!-- Interatividade -->
    <section class="secao interatividade">
        <div class="container">

            <h2>Interatividade com JavaScript</h2>

            <p>
                Clique no botão abaixo para alterar o tema da página.
            </p>

            <button id="temaBtn2" class="botao">
                🌙 Alternar tema
            </button>

            <p id="mensagem" class="mensagem">
                Você está utilizando o tema claro.
            </p>

        </div>
    </section>

    <!-- Referências -->
    <section id="referencias" class="secao referencias">
        <div class="container">

            <h2>Autoria e referências</h2>

            <p>
                Este conteúdo foi desenvolvido para apresentar conceitos
                básicos relacionados à criação e aprimoramento de
                interfaces digitais.
            </p>

            <h3>Referências</h3>

            <ul>
                <li>
                    MDN Web Docs — HTML, CSS e JavaScript.
                </li>
                <li>
                    W3C — Padrões e acessibilidade para a Web.
                </li>
                <li>
                    Material de estudo da disciplina.
                </li>
            </ul>

            <p class="autoria">
                <strong>Autoria:</strong> Seu Nome
            </p>

        </div>
    </section>

</main>

<footer>
    <div class="container">
        <p>
            © 2026 - Página Web: Aprimorando Interfaces Digitais
        </p>
    </div>
</footer>

<script src="script.js"></script>
```

</body>
</html>
/* =========================
CONFIGURAÇÕES GERAIS
========================= */

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  }

html {
scroll-behavior: smooth;
}

body {
font-family: Arial, Helvetica, sans-serif;
line-height: 1.6;
background-color: #f5f7fb;
color: #1e293b;
transition: background-color 0.3s, color 0.3s;
}

.container {
width: 90%;
max-width: 1100px;
margin: 0 auto;
}

a {
text-decoration: none;
color: inherit;
}

/* =========================
CABEÇALHO
========================= */

.cabecalho {
background-color: #2563eb;
color: white;
padding: 20px 0;
position: sticky;
top: 0;
z-index: 1000;
}

.cabecalho .container {
display: flex;
align-items: center;
justify-content: space-between;
gap: 20px;
}

.cabecalho h1 {
font-size: 24px;
}

nav {
display: flex;
gap: 18px;
}

nav a {
color: white;
font-weight: bold;
transition: 0.3s;
}

nav a:hover {
color: #bfdbfe;
}

.tema-btn {
background-color: white;
color: #2563eb;
border: none;
padding: 10px 14px;
border-radius: 8px;
cursor: pointer;
font-weight: bold;
}

/* =========================
HERO
========================= */

.hero {
padding: 90px 0;
background: linear-gradient(135deg, #dbeafe, #eff6ff);
}

.hero-conteudo {
display: flex;
align-items: center;
justify-content: space-between;
gap: 50px;
}

.hero-conteudo > div {
flex: 1;
}

.destaque {
color: #2563eb;
font-weight: bold;
letter-spacing: 2px;
margin-bottom: 10px;
}

.hero h2 {
font-size: 46px;
line-height: 1.15;
margin-bottom: 20px;
}

.hero p {
font-size: 18px;
margin-bottom: 25px;
}

.botao {
display: inline-block;
background-color: #2563eb;
color: white;
border: none;
padding: 13px 22px;
border-radius: 8px;
font-size: 16px;
font-weight: bold;
cursor: pointer;
transition: 0.3s;
}

.botao:hover {
background-color: #1d4ed8;
transform: translateY(-2px);
}

.card-visual {
background-color: white;
padding: 40px;
border-radius: 20px;
text-align: center;
box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
}

.card-visual span {
font-size: 70px;
}

/* =========================
SEÇÕES
========================= */

.secao {
padding: 80px 0;
}

.secao h2 {
text-align: center;
font-size: 34px;
margin-bottom: 20px;
}

.introducao {
text-align: center;
max-width: 750px;
margin: 0 auto 40px;
}

/* =========================
CARDS
========================= */

.cards {
display: flex;
justify-content: center;
align-items: stretch;
gap: 25px;
flex-wrap: wrap;
}

.card {
flex: 1 1 280px;
background-color: white;
padding: 30px;
border-radius: 15px;
box-shadow: 0 5px 20px rgba(0, 0, 0, 0.08);
transition: 0.3s;
}

.card:hover {
transform: translateY(-5px);
}

.card h3 {
margin: 15px 0;
color: #2563eb;
}

.icone {
font-size: 40px;
}

.secao-destaque {
background-color: #eaf2ff;
}

.tecnologia {
border-top: 5px solid #2563eb;
}

.tecnologia.html {
border-color: #f97316;
}

.tecnologia.css {
border-color: #3b82f6;
}

.tecnologia.javascript {
border-color: #eab308;
}

code {
display: block;
background-color: #0f172a;
color: #22c55e;
padding: 12px;
border-radius: 6px;
margin-top: 20px;
overflow-x: auto;
}

/* =========================
FLEXBOX
========================= */

.flex-exemplo {
display: flex;
justify-content: space-around;
align-items: center;
gap: 20px;
flex-wrap: wrap;
margin: 40px 0;
}

.flex-item {
flex: 1 1 200px;
display: flex;
flex-direction: column;
align-items: center;
gap: 10px;
padding: 30px;
background-color: #2563eb;
color: white;
border-radius: 15px;
font-size: 20px;
}

.flex-item strong {
font-size: 45px;
}

.explicacao {
max-width: 700px;
margin: 0 auto;
padding: 25px;
border-left: 5px solid #2563eb;
background-color: white;
}

/* =========================
INTERATIVIDADE
========================= */

.interatividade {
text-align: center;
background-color: #dbeafe;
}

.mensagem {
margin-top: 20px;
font-weight: bold;
}

/* =========================
REFERÊNCIAS
========================= */

.referencias {
background-color: white;
}

.referencias ul {
max-width: 700px;
margin: 20px auto;
padding-left: 25px;
}

.referencias li {
margin-bottom: 10px;
}

.autoria {
margin-top: 30px;
}

/* =========================
RODAPÉ
========================= */

footer {
background-color: #0f172a;
color: white;
text-align: center;
padding: 25px 0;
}

/* =========================
MODO ESCURO
========================= */

body.modo-escuro {
background-color: #0f172a;
color: #e2e8f0;
}

body.modo-escuro .hero {
background: linear-gradient(135deg, #172554, #0f172a);
}

body.modo-escuro .card,
body.modo-escuro .card-visual,
body.modo-escuro .explicacao,
body.modo-escuro .referencias {
background-color: #1e293b;
color: #e2e8f0;
}

body.modo-escuro .secao-destaque,
body.modo-escuro .interatividade {
background-color: #172554;
}

body.modo-escuro .tema-btn {
background-color: #0f172a;
color: white;
}

/* =========================
RESPONSIVIDADE
========================= */

@media (max-width: 800px) {

```
.cabecalho .container {
    flex-direction: column;
}

nav {
    flex-wrap: wrap;
    justify-content: center;
}

.hero-conteudo {
    flex-direction: column;
    text-align: center;
}

.hero h2 {
    font-size: 36px;
}

.cards {
    flex-direction: column;
}

.card {
    width: 100%;
}
```

}

@media (max-width: 500px) {

```
.hero {
    padding: 60px 0;
}

.hero h2 {
    font-size: 30px;
}

.secao {
    padding: 55px 0;
}

.secao h2 {
    font-size: 28px;
}

nav {
    flex-direction: column;
    align-items: center;
    gap: 8px;
}
```

}
/* =========================
CONFIGURAÇÕES GERAIS
========================= */

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  }

html {
scroll-behavior: smooth;
}

body {
font-family: Arial, Helvetica, sans-serif;
line-height: 1.6;
background-color: #f5f7fb;
color: #1e293b;
transition: background-color 0.3s, color 0.3s;
}

.container {
width: 90%;
max-width: 1100px;
margin: 0 auto;
}

a {
text-decoration: none;
color: inherit;
}

/* =========================
CABEÇALHO
========================= */

.cabecalho {
background-color: #2563eb;
color: white;
padding: 20px 0;
position: sticky;
top: 0;
z-index: 1000;
}

.cabecalho .container {
display: flex;
align-items: center;
justify-content: space-between;
gap: 20px;
}

.cabecalho h1 {
font-size: 24px;
}

nav {
display: flex;
gap: 18px;
}

nav a {
color: white;
font-weight: bold;
transition: 0.3s;
}

nav a:hover {
color: #bfdbfe;
}

.tema-btn {
background-color: white;
color: #2563eb;
border: none;
padding: 10px 14px;
border-radius: 8px;
cursor: pointer;
font-weight: bold;
}

/* =========================
HERO
========================= */

.hero {
padding: 90px 0;
background: linear-gradient(135deg, #dbeafe, #eff6ff);
}

.hero-conteudo {
display: flex;
align-items: center;
justify-content: space-between;
gap: 50px;
}

.hero-conteudo > div {
flex: 1;
}

.destaque {
color: #2563eb;
font-weight: bold;
letter-spacing: 2px;
margin-bottom: 10px;
}

.hero h2 {
font-size: 46px;
line-height: 1.15;
margin-bottom: 20px;
}

.hero p {
font-size: 18px;
margin-bottom: 25px;
}

.botao {
display: inline-block;
background-color: #2563eb;
color: white;
border: none;
padding: 13px 22px;
border-radius: 8px;
font-size: 16px;
font-weight: bold;
cursor: pointer;
transition: 0.3s;
}

.botao:hover {
background-color: #1d4ed8;
transform: translateY(-2px);
}

.card-visual {
background-color: white;
padding: 40px;
border-radius: 20px;
text-align: center;
box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
}

.card-visual span {
font-size: 70px;
}

/* =========================
SEÇÕES
========================= */

.secao {
padding: 80px 0;
}

.secao h2 {
text-align: center;
font-size: 34px;
margin-bottom: 20px;
}

.introducao {
text-align: center;
max-width: 750px;
margin: 0 auto 40px;
}

/* =========================
CARDS
========================= */

.cards {
display: flex;
justify-content: center;
align-items: stretch;
gap: 25px;
flex-wrap: wrap;
}

.card {
flex: 1 1 280px;
background-color: white;
padding: 30px;
border-radius: 15px;
box-shadow: 0 5px 20px rgba(0, 0, 0, 0.08);
transition: 0.3s;
}

.card:hover {
transform: translateY(-5px);
}

.card h3 {
margin: 15px 0;
color: #2563eb;
}

.icone {
font-size: 40px;
}

.secao-destaque {
background-color: #eaf2ff;
}

.tecnologia {
border-top: 5px solid #2563eb;
}

.tecnologia.html {
border-color: #f97316;
}

.tecnologia.css {
border-color: #3b82f6;
}

.tecnologia.javascript {
border-color: #eab308;
}

code {
display: block;
background-color: #0f172a;
color: #22c55e;
padding: 12px;
border-radius: 6px;
margin-top: 20px;
overflow-x: auto;
}

/* =========================
FLEXBOX
========================= */

.flex-exemplo {
display: flex;
justify-content: space-around;
align-items: center;
gap: 20px;
flex-wrap: wrap;
margin: 40px 0;
}

.flex-item {
flex: 1 1 200px;
display: flex;
flex-direction: column;
align-items: center;
gap: 10px;
padding: 30px;
background-color: #2563eb;
color: white;
border-radius: 15px;
font-size: 20px;
}

.flex-item strong {
font-size: 45px;
}

.explicacao {
max-width: 700px;
margin: 0 auto;
padding: 25px;
border-left: 5px solid #2563eb;
background-color: white;
}

/* =========================
INTERATIVIDADE
========================= */

.interatividade {
text-align: center;
background-color: #dbeafe;
}

.mensagem {
margin-top: 20px;
font-weight: bold;
}

/* =========================
REFERÊNCIAS
========================= */

.referencias {
background-color: white;
}

.referencias ul {
max-width: 700px;
margin: 20px auto;
padding-left: 25px;
}

.referencias li {
margin-bottom: 10px;
}

.autoria {
margin-top: 30px;
}

/* =========================
RODAPÉ
========================= */

footer {
background-color: #0f172a;
color: white;
text-align: center;
padding: 25px 0;
}

/* =========================
MODO ESCURO
========================= */

body.modo-escuro {
background-color: #0f172a;
color: #e2e8f0;
}

body.modo-escuro .hero {
background: linear-gradient(135deg, #172554, #0f172a);
}

body.modo-escuro .card,
body.modo-escuro .card-visual,
body.modo-escuro .explicacao,
body.modo-escuro .referencias {
background-color: #1e293b;
color: #e2e8f0;
}

body.modo-escuro .secao-destaque,
body.modo-escuro .interatividade {
background-color: #172554;
}

body.modo-escuro .tema-btn {
background-color: #0f172a;
color: white;
}

/* =========================
RESPONSIVIDADE
========================= */

@media (max-width: 800px) {

```
.cabecalho .container {
    flex-direction: column;
}

nav {
    flex-wrap: wrap;
    justify-content: center;
}

.hero-conteudo {
    flex-direction: column;
    text-align: center;
}

.hero h2 {
    font-size: 36px;
}

.cards {
    flex-direction: column;
}

.card {
    width: 100%;
}
```

}

@media (max-width: 500px) {

```
.hero {
    padding: 60px 0;
}

.hero h2 {
    font-size: 30px;
}

.secao {
    padding: 55px 0;
}

.secao h2 {
    font-size: 28px;
}

nav {
    flex-direction: column;
    align-items: center;
    gap: 8px;
}
```

}
