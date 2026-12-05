
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>SSANTOSZX7 — Official Profile</title>
  <meta name="description" content="Perfil oficial SSANTOSZX7. MTA, GTA San Andreas e universo gamer.">
  <meta name="theme-color" content="#080b12">

  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap');

    :root {
      --bg: #080b12;
      --panel: #0d121c;
      --panel-light: #121a27;
      --red: #ef3340;
      --white: #f5f7fb;
      --muted: #9aa5b5;
      --line: rgba(255,255,255,.09);
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      scroll-padding-top: 90px;
    }

    body {
      background: var(--bg);
      color: var(--white);
      font-family: 'Inter', Arial, sans-serif;
      overflow-x: hidden;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .container {
      width: min(1160px, 88%);
      margin: 0 auto;
    }

    /* NAVBAR */

    .navbar {
      height: 82px;
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(8,11,18,.88);
      backdrop-filter: blur(16px);
      border-bottom: 1px solid var(--line);
    }

    .nav-inner {
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .brand {
      font-size: 23px;
      font-weight: 900;
      letter-spacing: -1px;
    }

    .brand span {
      color: var(--red);
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 32px;
    }

    .nav-links a {
      color: #b9c2d0;
      font-size: 12px;
      font-weight: 600;
      letter-spacing: 1px;
      transition: color .2s;
    }

    .nav-links a:hover {
      color: var(--red);
    }

    .nav-status {
      display: flex;
      align-items: center;
      gap: 8px;
      color: #aeb8c7;
      font-size: 11px;
      letter-spacing: 1px;
    }

    .status-dot {
      width: 7px;
      height: 7px;
      background: #55d68b;
      border-radius: 50%;
      box-shadow: 0 0 12px rgba(85,214,139,.6);
    }

    /* HERO */

    .hero {
      min-height: 720px;
      display: flex;
      align-items: center;
      position: relative;
      isolation: isolate;
      overflow: hidden;
      background-color: #080d17;

      background-image:
        linear-gradient(90deg,
          rgba(5,8,14,.96) 0%,
          rgba(5,8,14,.78) 40%,
          rgba(5,8,14,.20) 100%),
        linear-gradient(0deg,
          var(--bg) 0%,
          transparent 32%),
        url("cenario.png");

      background-size: cover;
      background-position: center;
      background-repeat: no-repeat;
    }

    .hero::after {
      content: "";
      position: absolute;
      inset: 0;
      z-index: -1;
      background:
        radial-gradient(circle at 75% 45%,
          rgba(20,105,190,.12),
          transparent 38%);
      pointer-events: none;
    }

    .hero-content {
      max-width: 720px;
      padding: 100px 0 125px;
    }

    .eyebrow {
      display: flex;
      align-items: center;
      gap: 12px;
      color: var(--red);
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 4px;
      text-transform: uppercase;
      margin-bottom: 28px;
    }

    .eyebrow::before {
      content: "";
      width: 32px;
      height: 2px;
      background: var(--red);
    }

    .hero h1 {
      font-size: clamp(52px, 8vw, 100px);
      line-height: .96;
      font-weight: 900;
      letter-spacing: -5px;
      text-transform: uppercase;
    }

    .hero h1 span {
      display: block;
      color: var(--red);
    }

    .hero-description {
      max-width: 510px;
      color: #b5bfce;
      font-size: 15px;
      line-height: 1.9;
      margin-top: 28px;
    }

    .hero-actions {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 14px;
      margin-top: 36px;
    }

    .button {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      min-height: 52px;
      padding: 0 24px;
      border: 1px solid var(--red);
      background: var(--red);
      color: white;
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 1.2px;
      transition: .25s ease;
    }

    .button:hover {
      background: #c92532;
      border-color: #c92532;
      transform: translateY(-3px);
    }

    .button-secondary {
      background: rgba(255,255,255,.04);
      border-color: rgba(255,255,255,.2);
    }

    .button-secondary:hover {
      background: rgba(255,255,255,.1);
      border-color: white;
    }

    .hero-bottom {
      position: absolute;
      left: 0;
      right: 0;
      bottom: 0;
      border-top: 1px solid rgba(255,255,255,.12);
      background: rgba(5,8,13,.45);
    }

    .hero-bottom-inner {
      min-height: 72px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
    }

    .hero-bottom-label {
      color: #a6b0bf;
      font-size: 10px;
      font-weight: 700;
      letter-spacing: 2px;
    }

    .hero-bottom-label span {
      color: var(--red);
    }

    .scroll-label {
      color: #8c97a8;
      font-size: 10px;
      letter-spacing: 2px;
    }

    /* SECTION COMMON */

    .section {
      padding: 110px 0;
    }

    .section-dark {
      background: #0a0e16;
      border-top: 1px solid var(--line);
      border-bottom: 1px solid var(--line);
    }

    .section-heading {
      max-width: 700px;
      margin-bottom: 48px;
    }

    .section-kicker {
      color: var(--red);
      font-size: 10px;
      font-weight: 800;
      letter-spacing: 4px;
      margin-bottom: 16px;
    }

    .section-title {
      font-size: clamp(32px, 5vw, 54px);
      font-weight: 900;
      letter-spacing: -2px;
      line-height: 1.1;
      text-transform: uppercase;
    }

    .section-title span {
      color: var(--red);
    }

    .section-text {
      color: var(--muted);
      font-size: 14px;
      line-height: 1.9;
      margin-top: 20px;
    }

    /* ABOUT */

    .about-grid {
      display: grid;
      grid-template-columns: 1.1fr .9fr;
      gap: 70px;
      align-items: center;
    }

    .about-card {
      padding: 34px;
      background: linear-gradient(145deg, #111925, #0b1018);
      border: 1px solid var(--line);
      position: relative;
    }

    .about-card::before {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      width: 60px;
      height: 3px;
      background: var(--red);
    }

    .about-card-title {
      font-size: 13px;
      font-weight: 800;
      letter-spacing: 2px;
      margin-bottom: 22px;
    }

    .info-row {
      display: flex;
      justify-content: space-between;
      gap: 20px;
      padding: 16px 0;
      border-bottom: 1px solid var(--line);
      font-size: 12px;
    }

    .info-row:last-child {
      border-bottom: none;
    }

    .info-row span:first-child {
      color: #7f8a9b;
    }

    .info-row span:last-child {
      color: #e6eaf1;
      font-weight: 700;
      text-align: right;
    }

    /* PROJECTS */

    .project-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
    }

    .project-card {
      min-height: 270px;
      padding: 32px;
      position: relative;
      background: var(--panel);
      border: 1px solid var(--line);
      overflow: hidden;
      transition: .3s ease;
    }

    .project-card:hover {
      transform: translateY(-7px);
      border-color: rgba(239,51,64,.65);
      background: var(--panel-light);
    }

    .project-number {
      color: var(--red);
      font-size: 10px;
      font-weight: 800;
      letter-spacing: 3px;
    }

    .project-card h3 {
      margin-top: 55px;
      font-size: 22px;
      font-weight: 900;
      text-transform: uppercase;
    }

    .project-card p {
      margin-top: 15px;
      color: var(--muted);
      font-size: 13px;
      line-height: 1.8;
    }

    .project-arrow {
      position: absolute;
      right: 28px;
      top: 28px;
      color: #596474;
      font-size: 22px;
    }

    /* SOCIALS */

    .social-area {
      text-align: center;
    }

    .social-area .section-heading {
      margin: 0 auto 40px;
    }

    .social-area .section-text {
      max-width: 550px;
      margin-left: auto;
      margin-right: auto;
    }

    .social-links {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 12px;
    }

    .social-link {
      min-width: 150px;
      padding: 17px 24px;
      border: 1px solid var(--line);
      background: rgba(255,255,255,.025);
      color: #dce2eb;
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 1.5px;
      transition: .25s;
    }

    .social-link:hover {
      border-color: var(--red);
      background: var(--red);
      color: white;
      transform: translateY(-3px);
    }

    /* FOOTER */

    footer {
      background: #05070b;
      border-top: 1px solid var(--line);
      padding: 30px 0;
    }

    .footer-inner {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 20px;
      flex-wrap: wrap;
    }

    .footer-brand {
      font-size: 13px;
      font-weight: 900;
      letter-spacing: 1px;
    }

    .footer-brand span {
      color: var(--red);
    }

    .footer-copy {
      color: #687384;
      font-size: 10px;
      letter-spacing: 1px;
    }

    /* RESPONSIVE */

    @media (max-width: 900px) {
      .about-grid {
        grid-template-columns: 1fr;
        gap: 35px;
      }

      .project-grid {
        grid-template-columns: 1fr 1fr;
      }

      .hero {
        min-height: 660px;
        background-position: 60% center;
      }

      .hero h1 {
        letter-spacing: -3px;
      }
    }

    @media (max-width: 620px) {
      .container {
        width: 90%;
      }

      .navbar {
        height: auto;
        min-height: 78px;
      }

      .nav-inner {
        padding: 18px 0;
        flex-direction: column;
        gap: 18px;
      }

      .nav-links {
        justify-content: center;
        flex-wrap: wrap;
        gap: 18px;
      }

      .nav-links a {
        font-size: 10px;
      }

      .nav-status {
        display: none;
      }

      .hero {
        min-height: 620px;
        background-position: 62% center;
      }

      .hero-content {
        padding: 75px 0 110px;
      }

      .hero h1 {
        font-size: clamp(48px, 13vw, 72px);
        letter-spacing: -2.5px;
      }

      .hero-description {
        font-size: 13px;
      }

      .hero-actions {
        align-items: stretch;
        flex-direction: column;
      }

      .button {
        width: 100%;
      }

      .hero-bottom-inner {
        min-height: 62px;
      }

      .scroll-label {
        display: none;
      }

      .section {
        padding: 75px 0;
      }

      .project-grid {
        grid-template-columns: 1fr;
      }

      .project-card {
        min-height: 230px;
      }

      .project-card h3 {
        margin-top: 35px;
      }

      .about-card {
        padding: 25px;
      }

      .social-links {
        flex-direction: column;
      }

      .social-link {
        width: 100%;
      }

      .footer-inner {
        justify-content: center;
        text-align: center;
      }
    }
  </style>
</head>

<body>

  <!-- NAVBAR -->
  <header class="navbar">
    <div class="container nav-inner">

      <a href="#inicio" class="brand">
        SSANTOS<span>ZX7</span>
      </a>

      <nav class="nav-links">
        <a href="#inicio">INÍCIO</a>
        <a href="#sobre">SOBRE</a>
        <a href="#projetos">PROJETOS</a>
        <a href="#redes">REDES</a>
      </nav>

      <div class="nav-status">
        <span class="status-dot"></span>
        GAMER PROFILE
      </div>

    </div>
  </header>

  <main>

    <!-- HERO -->
    <section class="hero" id="inicio">
      <div class="container">

        <div class="hero-content">

          <div class="eyebrow">
            MTA · GTA SAN ANDREAS
          </div>

          <h1>
            WELCOME TO
            <span>MY WORLD.</span>
          </h1>

          <p class="hero-description">
            Velocidade, liberdade e uma paixão pelo universo
            gamer. Conheça meu perfil, meus projetos e o
            mundo que representa SSANTOSZX7.
          </p>

          <div class="hero-actions">
            <a href="#projetos" class="button">
              EXPLORAR PROJETOS <span>↗</span>
            </a>

            <a href="#sobre" class="button button-secondary">
              SOBRE MIM
            </a>
          </div>

        </div>

      </div>

      <div class="hero-bottom">
        <div class="container hero-bottom-inner">
          <div class="hero-bottom-label">
            <span>SSANTOSZX7</span> / OFFICIAL PROFILE
          </div>

          <div class="scroll-label">
            SCROLL TO EXPLORE ↓
          </div>
        </div>
      </div>
    </section>

    <!-- SOBRE -->
    <section class="section section-dark" id="sobre">
      <div class="container about-grid">

        <div>
          <div class="section-kicker">01 — ABOUT</div>

          <h2 class="section-title">
            BEHIND THE
            <span>PLAYER.</span>
          </h2>

          <p class="section-text">
            Sou Ssantoszx7, apaixonado por MTA e GTA San Andreas.
            Este espaço foi criado para representar meu estilo,
            minha identidade gamer e os projetos que fazem parte
            dessa jornada.
          </p>
        </div>

        <div class="about-card">
          <div class="about-card-title">PROFILE INFORMATION</div>

          <div class="info-row">
            <span>PLAYER</span>
            <span>SSANTOSZX7</span>
          </div>

          <div class="info-row">
            <span>UNIVERSE</span>
            <span>MTA / GTA SA</span>
          </div>

          <div class="info-row">
            <span>STYLE</span>
            <span>GAMING</span>
          </div>

          <div class="info-row">
            <span>LOCATION</span>
            <span>LOS SANTOS</span>
          </div>
        </div>

      </div>
    </section>

    <!-- PROJETOS -->
    <section class="section" id="projetos">
      <div class="container">

        <div class="section-heading">
          <div class="section-kicker">02 — MY UNIVERSE</div>

          <h2 class="section-title">
            SELECTED
            <span>PROJECTS.</span>
          </h2>

          <p class="section-text">
            Um pouco do universo que faz parte do meu perfil.
          </p>
        </div>

        <div class="project-grid">

          <article class="project-card">
            <div class="project-number">PROJECT / 01</div>
            <div class="project-arrow">↗</div>

            <h3>MTA</h3>

            <p>
              Multiplayer, roleplay, PvP e experiências
              dentro do universo de San Andreas.
            </p>
          </article>

          <article class="project-card">
            <div class="project-number">PROJECT / 02</div>
            <div class="project-arrow">↗</div>

            <h3>GTA SAN ANDREAS</h3>

            <p>
              Carros, cidades, exploração e a atmosfera
              clássica de Los Santos.
            </p>
          </article>

          <article class="project-card">
            <div class="project-number">PROJECT / 03</div>
            <div class="project-arrow">↗</div>

            <h3>PERSONAL BRAND</h3>

            <p>
              Meu espaço digital, identidade visual
              e projetos pessoais.
            </p>
          </article>

        </div>
      </div>
    </section>

    <!-- REDES -->
    <section class="section section-dark social-area" id="redes">
      <div class="container">

        <div class="section-heading">
          <div class="section-kicker">03 — CONNECT</div>

          <h2 class="section-title">
            FIND ME
            <span>ONLINE.</span>
          </h2>

          <p class="section-text">
            Minhas páginas e comunidades.
          </p>
        </div>

        <div class="social-links">
          <!-- Troque # pelo endereço real de cada rede -->
          <a href="#" class="social-link">INSTAGRAM ↗</a>
          <a href="#" class="social-link">TIKTOK ↗</a>
          <a href="#" class="social-link">DISCORD ↗</a>
        </div>

      </div>
    </section>

  </main>

  <!-- FOOTER -->
  <footer>
    <div class="container footer-inner">

      <div class="footer-brand">
        SSANTOS<span>ZX7</span>
      </div>

      <div class="footer-copy">
        © 2026 SSANTOSZX7 — ALL RIGHTS RESERVED.
      </div>

    </div>
  </footer>

</body>
</html>
