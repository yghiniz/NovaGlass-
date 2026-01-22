<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>NovaGlass Para-brisas</title>
<style>
body { margin:0; font-family: Arial, Helvetica, sans-serif; background:#f5f5f5; color:#333; }
header {
background: linear-gradient(90deg, #8b0000, #d10000);
color: #fff;
padding: 20px;
text-align: center;
}
nav { margin-top:10px; }
nav a {
color: #fff;
margin: 0 12px;
text-decoration: none;
font-weight: bold;
font-size: 15px;
}
nav a:hover { text-decoration:underline; }
    .insta-link {
      background: #fff;
      color: #c13584;
      padding: 6px 14px;
      border-radius: 20px;
      margin-left: 10px;
    }
    .insta-link:hover {
      background: #f2f2f2;
      text-decoration: none;
    }
.container { max-width:1100px; margin:auto; padding:40px 20px; }
.hero { text-align:center; margin-bottom:60px; }
.btn { display:inline-block; margin-top:25px; padding:15px 30px; background:#25d366; color:#fff; text-decoration:none; border-radius:30px; font-weight:bold; }
.services { display:grid; grid-template-columns:repeat(auto-fit,minmax(250px,1fr)); gap:20px; margin-bottom:60px; }
.card { background:#fff; padding:25px; border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1); }
.why { background:#fff; padding:40px; border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1); margin-bottom:60px; }
footer { background:#111; color:#fff; text-align:center; padding:20px; font-size:14px; }
.floating-whatsapp {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: #25d366;
  color: #fff;
  padding: 14px 18px;
  border-radius: 50px;
  font-weight: bold;
  text-decoration: none;
  box-shadow: 0 4px 10px rgba(0,0,0,0.3);
  z-index: 999;
}
.floating-whatsapp img {
  width: 20px;
  vertical-align: middle;
  margin-right: 8px;
}
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 15px;
  margin-bottom: 60px;
}
.gallery img {
  width: 100%;
  border-radius: 10px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.2);
}
.map {
  margin: 60px 0;
}
</style>
</head>
<body>

  <header>
    <img src="imagens/Logo.png" alt="NovaGlass" style="max-width:980px; margin-bottom:05px;">
    <h1>NovaGlass</h1>
    <p>Manutenção, instalação e troca de para-brisas automotivos</p>
    <nav>
      <a href="#inicio">Início</a>
      <a href="#servicos">Nossos Serviços</a>
      <a href="#quem-somos">Quem Somos</a>
      <a href="#contato">Contato</a>
      <a href="https://www.instagram.com/novaglassacessorios" target="_blank" class="insta-link">
        <img src="https://cdn-icons-png.flaticon.com/512/174/174855.png" alt="Instagram" style="width:18px; vertical-align:middle; margin-right:6px;">
        Instagram
      </a>
    </nav>
  </header>

  <div class="container" id="inicio">

    <section class="hero">
      <h2>Troca de Para-brisa Onde Você Estiver</h2>
      <p>
        Realizamos a troca do seu para-brisa com rapidez, segurança e comodidade.
        Atendemos no local, sem você precisar sair de casa.
      </p>
      <img src="imagens/Imagem 1.jpg" alt="Troca de para-brisa" style="width:70%; max-width:600px; border-radius:12px; margin:25px auto; display:block;">
      <a class="btn" href="https://wa.me/5585996236369" target="_blank">Falar no WhatsApp</a>
    </section>

    <section class="services" id="servicos">
      <div class="card">
        <img src="imagens/Amarok.jpg" alt="Antes e depois troca de para-brisa" style="width:100%; border-radius:8px; margin-bottom:10px;">
        <h3>Troca de Para-brisas</h3>
        <p>Antes e depois da troca de para-brisa, com serviço profissional e garantia.</p>
      </div>
      <div class="card">
        <img src="imagens/Caminhão.jpg" alt="Troca de para-brisa em caminhão" style="width:100%; border-radius:8px; margin-bottom:10px;">
        <h3>Atendimento em Caminhões</h3>
        <p>Especialistas em troca de para-brisas para caminhões e veículos pesados.</p>
      </div>
      <div class="card">
        <img src="imagens/Troca Vigia.jpg" alt="Troca de vidro vigia" style="width:100%; border-radius:8px; margin-bottom:10px;">
        <h3>Vidros Laterais e Vigia</h3>
        <p>Troca completa de vidros laterais e vigia com encaixe perfeito.</p>
      </div>
    </section>

    <section class="gallery">
      <img src="imagens/Imagem 1.jpg" alt="Serviço NovaGlass">
      <img src="imagens/Amarok.jpg" alt="Serviço NovaGlass">
      <img src="imagens/Caminhão.jpg" alt="Serviço NovaGlass">
      <img src="imagens/Troca Vigia.jpg" alt="Serviço NovaGlass">
    </section>

    <section class="why" id="quem-somos">
      <h2>Quem Somos</h2>
      <p>
        A <strong>NovaGlass Para-brisas</strong> é uma empresa especializada em serviços automotivos desde 2024, mas com conhecimentos técnicos a mais de 10 anos,
        atuando com compromisso, qualidade e segurança. Nosso objetivo é garantir a proteção do
        seu veículo e a satisfação total de nossos clientes.
      </p>
      <ul>
        <li>Atendimento rápido e eficiente</li>
        <li>Profissionais experientes</li>
        <li>Materiais certificados</li>
        <li>Excelente custo-benefício</li>
      </ul>
    </section>

    <section class="map">
      <h2>Onde Estamos</h2>
      <iframe src="https://www.google.com/maps?q=Fortaleza%20CE&output=embed" width="100%" height="300" style="border:0; border-radius:12px;" allowfullscreen="" loading="lazy"></iframe>
    </section>

    <section class="cta" id="contato">
      <h2>Solicite um orçamento</h2>
      <p>Entre em contato agora mesmo e deixe seu veículo seguro novamente.</p>
      <a class="btn" href="https://wa.me/5585996236369" target="_blank">Solicitar Orçamento</a>
    </section>

  </div>

  <footer>
    <p>© 2024 NovaGlass Para-brisas — Todos os direitos reservados</p>
  </footer>

  <a class="floating-whatsapp" href="https://wa.me/5585996236369" target="_blank">
    <img src="https://cdn-icons-png.flaticon.com/512/733/733585.png" alt="WhatsApp"> WhatsApp
  </a>

</body>
</html>
