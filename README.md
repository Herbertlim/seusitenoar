<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" href="style.css">
  <title>Seu Site Cresce Junto Conocso</title>

  
</head>
<body>

  <!-- CABEÇALHO -->
  <header>
    <img src="https://i.postimg.cc/ydnVcyVm/css.avif" alt="Foto de Perfil">
    <h1>Herbert Lima </h1>
    <p>Programador Web | HTML | CSS | JavaScript</p>
    <a href="Curriculo_Herbert_Lima_Cuenca_Final.pdf" class="btn-cv" download>📄 Baixar Currículo</a>
    <nav>
      <a href="#sobre">Sobre</a>
      <a href="#skills">Habilidades</a>
      <a href="#projetos">Projetos</a>
      <a href="#servicos">Serviços</a>
      <a href="#certificados">Certificados</a>
      <a href="#comments">Comentarios</a>
      <a href="#contato">Contato</a>
      <a href="#mapa">localização</a>
       <a href="#landing">profissional</a>
    </nav>
    <h3>Suporte 24hs</h3>
    <p>
  <a href="tel:+5511920915218" style="
    color: #03fc31;
    text-decoration: underline;
    font-weight: bold;
    transition: color 0.3s;
  " onmouseover="this.style.color='#ff4d4d'" onmouseout="this.style.color='#03fc31'">
    Ligue: 11 92091-5218
  </a>
</p>
 
  </header>

  <!-- SOBRE -->
  <section id="sobre" class="sobre">
    <h2>Sobre mim</h2>
    <p>Sou desenvolvedor web apaixonado por criar interfaces modernas, responsivas e funcionais. 
       Trabalho com HTML, CSS, JavaScript e frameworks como React e Node.js.</p>
  </section>

<!-- HABILIDADES -->
<section id="skills">
  <h2>Minhas Habilidades</h2>
  <div class="skills-container">
    <div class="skill-card" style="--bg:url('https://cdn-icons-png.flaticon.com/512/919/919827.png')">
      <img src="https://cdn-icons-png.flaticon.com/512/919/919827.png" alt="Logo HTML5">
      <h3>HTML5</h3>
      <p>Estruturação de páginas web.</p>
    </div>
    <div class="skill-card" style="--bg:url('https://cdn-icons-png.flaticon.com/512/919/919826.png')">
      <img src="https://cdn-icons-png.flaticon.com/512/919/919826.png" alt="Logo CSS3">
      <h3>CSS3</h3>
      <p>Estilização moderna e responsiva.</p>
    </div>
    <div class="skill-card" style="--bg:url('https://cdn-icons-png.flaticon.com/512/5968/5968292.png')">
      <img src="https://cdn-icons-png.flaticon.com/512/5968/5968292.png" alt="Logo JavaScript">
      <h3>JavaScript</h3>
      <p>Interatividade e funcionalidades dinâmicas.</p>
    </div>
    <div class="skill-card" style="--bg:url('https://cdn-icons-png.flaticon.com/512/919/919851.png')">
      <img src="https://cdn-icons-png.flaticon.com/512/919/919851.png" alt="Logo React">
      <h3>React</h3>
      <p>Desenvolvimento de interfaces modernas e reativas.</p>
    </div>
    <div class="skill-card" style="--bg:url('https://cdn-icons-png.flaticon.com/512/5968/5968381.png')">
      <img src="https://cdn-icons-png.flaticon.com/512/5968/5968381.png" alt="Logo Node.js">
      <h3>Node.js</h3>
      <p>Servidor e APIs em JavaScript.</p>
    </div>
    <div class="skill-card" style="--bg:url('https://cdn-icons-png.flaticon.com/512/919/919836.png')">
      <img src="https://cdn-icons-png.flaticon.com/512/919/919836.png" alt="Logo Git">
      <h3>Git</h3>
      <p>Controle de versão e colaboração.</p>
    </div>
    <div class="skill-card" style="--bg:url('https://cdn-icons-png.flaticon.com/512/919/919825.png')">
      <img src="https://cdn-icons-png.flaticon.com/512/919/919825.png" alt="Logo Bootstrap">
      <h3>Bootstrap</h3>
      <p>Framework para layouts responsivos.</p>
    </div>
    <div class="skill-card" style="--bg:url('https://cdn-icons-png.flaticon.com/512/5968/5968540.png')">
      <img src="https://cdn-icons-png.flaticon.com/512/5968/5968540.png" alt="Logo MySQL">
      <h3>MySQL</h3>
      <p>Banco de dados relacional.</p>
    </div>
  </div>
</section>

 

  <!-- PROJETOS -->
  <section id="projetos">
    <h2>Projetos Recentes</h2>
    <div class="projetos">
      <div class="card projeto">
        <img src="layout.jpeg" alt="Projeto 1">
        <h3>Projeto advocacia</h3>
        <p>Descrição breve do projeto.</p>
      </div>
      <div class="card projeto">
        <img src="layout-pet-boutique.png" alt="Projeto 2">
        <h3>Projeto petshoop</h3>
        <p>Descrição breve do projeto.</p>
      </div>
       <div class="card projeto">
        <img src="https://i.postimg.cc/4xYLk6nW/loja-faby.jpg" alt="Projeto roupa">
        <h3>Projeto loja lingerie</h3>
        <p>Loja de Roupas e artigos lingerie.</p>
    </div>
  </section>


  <!-- SERVIÇOS -->
  <section id="servicos">
    <h2>Serviços</h2>
    <div class="servicos">
      <div class="card">
        <h3>Criação de Sites</h3>
        <p>Landing pages modernas e responsivas.</p>
      </div>
      <div class="card">
        <h3>E-commerce</h3>
        <p>Loja virtual completa para seu negócio.</p>
      </div>
      <div class="card">
        <h3>Otimização</h3>
        <p>SEO e performance para seu site.</p>
      </div>
    </div>
  </section>


<!-- CERTIFICADOS E CURSOS -->
<section id="certificados">
  <h2>Certificações e Cursos</h2>
  <div class="certificados-container">
    <div class="cert-card">
      <h3>CSS: Position relative e absolute</h3>
    </div>
    <div class="cert-card">
      <h3>CSS: Position fixed</h3>
    </div>
    <div class="cert-card">
      <h3>CSS: Modificando elementos HTML</h3>
    </div>
    <div class="cert-card">
      <h3>CSS: Background - Preenchendo o fundo de um elemento</h3>
    </div>
    <div class="cert-card">
      <h3>CSS: Estilização através de seletores</h3>
    </div>
    <div class="cert-card">
      <h3>HTML: Listas</h3>
    </div>
    <div class="cert-card">
      <h3>CSS: Propriedades</h3>
    </div>
    <div class="cert-card">
      <h3>Curso: CSS Introdução</h3>
    </div>
    <div class="cert-card">
      <h3>HTML: span, iframe e comentários</h3>
    </div>
    <div class="cert-card">
      <h3>HTML: MetaTags</h3>
    </div>
    <div class="cert-card">
      <h3>HTML: Tags básicas</h3>
    </div>
    <div class="cert-card">
      <h3>HTML: Fundamentos</h3>
    </div>
    <div class="cert-card">
      <h3>Programador Front-end: Introdução</h3>
    </div>
     <div class="cert-card">
      <h3>HTML: HTML5</h3>
    </div>
     <div class="cert-card">
      <h3>HTML: CSS3</h3>
    </div>
     <div class="cert-card">
      <h3>HTML: JAVA SCRIPT</h3>
    </div>
  </div>
</section>



<!-- CONTATO -->
<section id="contato">
  <h2>Entre em Contato</h2>
  <form onsubmit="enviarWhatsApp(event)">
    <input type="text" id="nome" placeholder="Seu nome" required>
    <input type="email" id="email" placeholder="Seu email" required>
    <textarea id="mensagem" placeholder="Sua mensagem" rows="5" required></textarea>
    <button type="submit" style="
      background-color: #25D366; 
      color: white; 
      border: none; 
      padding: 12px 20px; 
      border-radius: 8px; 
      font-weight: bold;
      cursor: pointer;
    ">
      Contrate Pelo Whatsapp
    </button>
  </form>
</section>

<script>
function enviarWhatsApp(event) {
  event.preventDefault();
  const nome = document.getElementById('nome').value;
  const email = document.getElementById('email').value;
  const mensagem = document.getElementById('mensagem').value;

  const numero = "5511910453395"; // substitua pelo seu número
  const url = https://wa.me/${numero}?text=Nome:%20${encodeURIComponent(nome)}%0AEmail:%20${encodeURIComponent(email)}%0AMensagem:%20${encodeURIComponent(mensagem)};

  window.open(url, '_blank');
}
</script>

  <!-- ====== COMENTÁRIOS ONLINE ====== -->
  <section id="comments">
    <h2>Comentários</h2>
    <form id="comment-form">
      <input type="text" id="name" placeholder="Seu nome" required>
      <textarea id="comment" placeholder="Seu comentário" required></textarea>
      <button type="submit">Enviar</button>
    </form>

    <div id="comments-container"></div>
  </section>

  <!-- ====== FIREBASE SDK ====== -->
  <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>
  <script>
    // ==== CONFIGURAÇÃO FIREBASE ====
    const firebaseConfig = {
      apiKey: "SUA_API_KEY",
      authDomain: "SEU_PROJETO.firebaseapp.com",
      projectId: "SEU_PROJETO",
      storageBucket: "SEU_PROJETO.appspot.com",
      messagingSenderId: "ID",
      appId: "ID"
    };
    firebase.initializeApp(firebaseConfig);
    const db = firebase.firestore();

    const form = document.getElementById('comment-form');
    const commentsContainer = document.getElementById('comments-container');

    function displayComment(doc) {
      const commentCard = document.createElement('div');
      commentCard.classList.add('comment-card');
      commentCard.innerHTML = <p>${doc.data().comment}</p><h4>- ${doc.data().name}</h4>;
      commentsContainer.prepend(commentCard);
    }

    form.addEventListener('submit', function(e) {
      e.preventDefault();
      const name = document.getElementById('name').value;
      const comment = document.getElementById('comment').value;

      db.collection('comments').add({
        name,
        comment,
        timestamp: firebase.firestore.FieldValue.serverTimestamp()
      }).then(() => form.reset());
    });

    db.collection('comments').orderBy('timestamp','desc')
      .onSnapshot(snapshot => {
        commentsContainer.innerHTML = '';
        snapshot.forEach(doc => displayComment(doc));
      });
  </script>


<section id="mapa">
  <h2>📍 Nossa Localização</h2>
  <iframe 
    src="https://www.google.com/maps/embed?pb=!1m14!1m8!1m3!1d14647.046199554437!2d-46.429164!3d-23.396842000000003!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x94ce89775ac07325%3A0xc5be9d8c8fb26042!2sAv.%20Domenico%20Perella%2C%2062%20-%20Mato%20das%20Cobras%2C%20Guarulhos%20-%20SP%2C%2007161-401!5e0!3m2!1spt-BR!2sbr!4v1758382578760!5m2!1spt-BR!2sbr" 
    width="100%" 
    height="400" 
    style="border:0; border-radius: 12px;" 
    allowfullscreen 
    loading="lazy">
  </iframe>
</section>



<!-- LANDING PAGE VISUAL -->
<section id="landing" style="padding: 60px 20px; border-radius: 55px; background-color: #007bff; color: #fff; text-align: center;">
  <h1 style="font-size: 2.2rem; margin-bottom: 20px;">Transforme sua ideia em um site profissional!</h1>
  <p style="max-width: 700px; margin: 0 auto 40px; font-size: 1.1rem; line-height: 1.6;">
    Olá! Sou <strong>Herbert Lima</strong>, desenvolvedor web especializado em <strong>front-end e back-end</strong>.  
    Crio <strong>sites modernos, responsivos e landing pages</strong> que conectam sua marca ao seu público.  
    Com <strong>HTML, CSS, JavaScript, React, Node.js, Git e MySQL</strong>, transformo suas ideias em experiências digitais incríveis.
  </p>

  <!-- Habilidades resumidas com ícones -->
  <div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 15px; margin-bottom: 40px;">
    <div style="background:#fff;color:#007bff;padding:12px 20px;border-radius:10px;display:flex;align-items:center;gap:8px;">
      <img src="https://cdn-icons-png.flaticon.com/512/919/919827.png" alt="HTML5" width="24">
      HTML5
    </div>
    <div style="background:#fff;color:#007bff;padding:12px 20px;border-radius:10px;display:flex;align-items:center;gap:8px;">
      <img src="https://cdn-icons-png.flaticon.com/512/919/919826.png" alt="CSS3" width="24">
      CSS3
    </div>
    <div style="background:#fff;color:#007bff;padding:12px 20px;border-radius:10px;display:flex;align-items:center;gap:8px;">
      <img src="https://cdn-icons-png.flaticon.com/512/5968/5968292.png" alt="JS" width="24">
      JavaScript
    </div>
    <div style="background:#fff;color:#007bff;padding:12px 20px;border-radius:10px;display:flex;align-items:center;gap:8px;">
      <img src="https://cdn-icons-png.flaticon.com/512/919/919851.png" alt="React" width="24">
      React
    </div>
    <div style="background:#fff;color:#007bff;padding:12px 20px;border-radius:10px;display:flex;align-items:center;gap:8px;">
      <img src="https://cdn-icons-png.flaticon.com/512/5968/5968381.png" alt="Node.js" width="24">
      Node.js
    </div>
  </div>

  <!-- Miniaturas de certificados -->
  <div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 20px; margin-bottom: 40px;">
    <div style="background:#fff;color:#007bff;padding:15px 20px;border-radius:10px;min-width:120px;">HTML & CSS</div>
    <div style="background:#fff;color:#007bff;padding:15px 20px;border-radius:10px;min-width:120px;">JavaScript Moderno</div>
    <div style="background:#fff;color:#007bff;padding:15px 20px;border-radius:10px;min-width:120px;">React Avançado</div>
    <div style="background:#fff;color:#007bff;padding:15px 20px;border-radius:10px;min-width:120px;">Front-end</div>
  </div>

  <!-- Botão de ação com animação -->
  <a href="https://wa.me/5511910453395" target="_blank" style="display:inline-block;padding:18px 35px;background:#fff;color:#007bff;font-weight:bold;border-radius:12px;text-decoration:none;transition:all 0.3s;">
    Fale comigo agora
  </a>
</section>









  <!-- RODAPÉ -->
  <footer>
    <div class="social">
        <!-- WhatsApp -->
    <a href="https://wa.me/5511910453395" target="_blank">
      <img src="https://cdn-icons-png.flaticon.com/512/733/733585.png" alt="WhatsApp">
    </a>
      <a href="https://linkedin.com/in/herbert-cuenca-632644370" target="_blank"><img src="https://cdn-icons-png.flaticon.com/512/174/174857.png" alt="LinkedIn"></a>
        
   </a>
    </div>
      <p>© 2025 - <span style="color: #25D366;">Herbert Lima</span> | Todos os direitos reservados</p>
  </footer>







<!-- Splash screen -->
<div id="splash">
  <img src="Soluções Digitais para Seu Negócio.png" alt="Logo">
</div>

<script>
  window.addEventListener('load', () => {
    // Mantém a splash por 2,5 segundos antes de desaparecer
    setTimeout(() => {
      const splash = document.getElementById('splash');
      splash.classList.add('splash-hide'); // adiciona a animação de saída
      // Remove do DOM após a animação
      setTimeout(() => splash.style.display = 'none', 7000);
    }, 7000); // tempo em ms que a splash permanece
  });

 
</script>




<div class="floating-buttons">
  <!-- Dark Mode -->
  <button class="dm-toggle" id="dmToggle" aria-label="Alternar tema">
    <span class="icon-moon"></span>
  </button>

  <!-- Suporte WhatsApp -->
  <button id="suporte-btn" onclick="window.open('https://wa.me/5511910453395?text=Olá!%20Preciso%20de%20suporte?','_blank')">
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 448 512"><path d="M380.9 97.1C339 55.1 283.5 32 224.3 32 100.3 32 0 132.3 0 256c0 45.2 11.6 89 33.7 127.3L0 480l98.4-32.5C136.1 474.4 179.6 480 224.3 480c123.9 0 224.2-100.3 224.2-224 0-59.2-23.1-114.7-67.6-158.9zM224.3 439.6c-40.8 0-80.7-10.9-114.9-31.5l-8.2-4.9-58.2 19.2 19.5-56.7-5.3-8.7c-21.6-35.6-33-76.6-33-118.3 0-114 92.7-206.7 206.7-206.7 55.1 0 106.8 21.5 145.7 60.3 38.9 38.9 60.4 90.7 60.4 145.7.1 114-92.7 206.7-206.7 206.7zm101.8-138.2c-5.6-2.8-33-16.3-38.1-18.1-5.1-1.9-8.8-2.8-12.5 2.8-3.6 5.6-14 18.1-17.1 21.9-3.1 3.8-6.3 4.3-11.9 1.5-5.6-2.8-23.7-8.7-45.2-28-16.7-14.8-27.9-33-31.2-38.6-3.2-5.6-.3-8.6 2.5-11.4 2.6-2.6 5.6-6.9 8.4-10.3 2.8-3.4 3.8-5.6 5.6-9.3 1.9-3.8 .9-7.1-.5-9.9-1.4-2.8-12.5-30.2-17.1-41.4-4.5-10.9-9.1-9.4-12.5-9.6-3.2-.2-6.9-.2-10.6-.2s-9.9 1.4-15.1 6.9c-5.1 5.6-19.4 19-19.4 46.3 0 27.3 19.9 53.7 22.7 57.4 2.8 3.8 39.2 59.8 95 83.9 55.8 24 55.8 16 65.7 15 9.9-1.1 32.7-13.4 37.3-26.3 4.5-12.9 4.5-24 3.2-26.3-1.4-2.3-5-3.8-10.6-6.6z"/></svg>
    Suporte
  </button>
</div>
<script>
const dmBtn = document.getElementById('dmToggle');

// Carrega preferência salva
if (localStorage.getItem('theme') === 'dark') {
  document.body.classList.add('dark');
}

dmBtn.addEventListener('click', () => {
  document.body.classList.toggle('dark');
  const isDark = document.body.classList.contains('dark');
  localStorage.setItem('theme', isDark ? 'dark' : 'light');
});
</script>


<style>


header h3{
  margin-top: 35px;
  font-size: xx-large;
}

  /* Animação suave no botão */
  #landing a:hover {
    
    background:#0056b3;
    color:#fff;
    transform: scale(1.05);
  }


 /* ====== COMENTÁRIOS ====== */
    #comments {
      background: #eafa9b;
      padding: 50px 20px;
      margin-top: 10px;
      border-radius: 55px;
    }

    #comment-form {
      display: flex;
      flex-direction: column;
      gap: 10px;
      max-width: 600px;
      margin: 0 auto 30px;
    }

    #comment-form input,
    #comment-form textarea {
      padding: 10px;
      border-radius: 10px;
      border: 1px solid #ccc;
      width: 100%;
    }

    #comment-form button {
      padding: 10px;
      border: none;
      background-color: #007bff;
      color: white;
      border-radius: 10px;
      cursor: pointer;
    }

    #comments-container {
      display: flex;
      flex-direction: column;
      gap: 15px;
      max-width: 800px;
      margin: 0 auto;
    }

    .comment-card {
      background: #05f7fb;
      padding: 25px;
      border-radius: 10px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.1);
    }

    .comment-card p {
      font-style: italic;
      color: #555;
      margin-bottom: 10px;
    }

    .comment-card h4 {
      color: #007bff;
      font-size: 0.9rem;
      margin: 0;
    }


body {
  margin: 0;
  font-family: Arial, sans-serif;
  overflow-x: hidden;
}

/* Conteúdo do site */
#main-content {
  padding: 20px;
}

/* Splash screen sobre o site */
#splash {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: url("https://i.postimg.cc/7PsTSq2Q/vista-superior-do-hacker-irreconhecivel-realizando-ataque-cibernetico-a-noite-1098-18706.avif"); /* cor do fundo da splash */
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 9999;
  transition: transform 6s ease, opacity 1s ease;
}

/* Logo do branding */
#splash img {
  max-width: 490px;
  width: 50%;
  animation: zoomFade 6s ease forwards;
}

/* Animação de zoom e fade */
@keyframes zoomFade {
  0% { transform: scale(3); opacity: 0; }
  100% { transform: scale(1); opacity: 1; }
}

/* Splash desaparecendo com slide */
.splash-hide {
  opacity: 8;
  transform: translateY(-100%);
}





#contato {
  background-image: url('https://i.postimg.cc/6Q0GMSwg/vista-superior-do-hacker-irreconhecivel-realizando-ataque-cibernetico-a-noite-1098-18706.avif'); /* substitua pelo caminho da sua imagem */
  background-size: cover;       /* faz a imagem cobrir toda a seção */
  background-position: center;  /* centraliza a imagem */
  background-repeat: no-repeat; /* evita repetição da imagem */
  padding: 60px 20px;           /* dá espaço interno */
  color: rgb(5, 9, 246);                 /* muda a cor do texto para branco se a imagem for escura */
  border-radius: 55px;          /* opcional: cantos arredondados */
  margin-top: 25px;
}

#contato form input,
#contato form textarea,
#contato form button {
  background-color: rgba(255, 255, 255, 0.8); /* fundo semitransparente para destacar */
  border: none;
  border-radius: 8px;
  padding: 12px;
  margin-bottom: 12px;
  width: 100%;
}

#contato form button {
  background-color: #25D366;
  color: white;
  font-weight: bold;
  cursor: pointer;
  transition: 0.3s;
 
}

#contato form button:hover {
  background-color: #1ebe57;
  
}







/* Contêiner fixo para botões flutuantes */
.floating-buttons {
  position: fixed;
   right: 3px;
  bottom: 10px;
  display: flex;
  flex-direction: column;
  gap: 15px; /* espaço entre os botões */
  z-index: 9999;
}

/* Botão Dark Mode */
.dm-toggle {
  width: 56px;
  height: 56px;
  border-radius: 50%;
  border: none;
  background: rgba(255,255,255,0.15);
  backdrop-filter: blur(6px);
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  box-shadow: 0 8px 20px rgba(0,0,0,0.25);
  transition: transform 0.2s, background 0.3s;
}

.dm-toggle:hover {
  transform: translateY(-5px) scale(1.05);
}

.dm-toggle .icon-moon {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: linear-gradient(to right, #f5f5f5 50%, #121212 50%);
  border: 2px solid #333;
  transition: all 0.3s;
}

body.dark .dm-toggle .icon-moon {
  background: linear-gradient(to right, #121212 50%, #f5f5f5 50%);
  border-color: #f5f5f5;
}

/* Botão Suporte WhatsApp */
#suporte-btn {
  background-color: #25D366; /* verde WhatsApp */
  color: white;
  border: none;
  border-radius: 50px;
  padding: 12px 18px;
  font-weight: bold;
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  box-shadow: 0 8px 20px rgba(0,0,0,0.25);
  transition: transform 0.2s, box-shadow 0.2s;
}

#suporte-btn:hover {
  transform: translateY(-5px) scale(1.05);
  box-shadow: 0 12px 35px rgba(2, 48, 252, 0.35);
}

#suporte-btn svg {
  width: 24px;
  height: 24px;
  fill: white;
}


    :root {
      --bg: #f5f5f5;
      --text: #333;
      --card: #fff;
      --header: linear-gradient(135deg, #111, #333);
      --footer: #111;
    }

    body.dark {
      --bg: #121212;
      --text: #fc0101;
      --card: #1e1e1e;
      --header: linear-gradient(135deg, #000, #222);
      --footer: #000;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
      transition: background 0.3s, color 0.3s;
    }


    /fundo tela/
    body {
      background-color: #bbffea;
      color: var(--text);
      line-height: 1.6;
    }


    /* ====== HEADER ====== */
    header {
      background-image: url("https://i.postimg.cc/76qH5WyP/imagem-de-close-up-de-programador-trabalhando-em-sua-mesa-no-escritorio-1098-18707.avif");
      color: #fff;
      text-align: center;
      padding: 50px 20px;
      position: relative;
    }

    header img {
      width: 120px;
      height: 120px;
      border-radius: 50%;
      border: 3px solid #00bcd4;
      margin-bottom: 15px;
    }

    header h1 {
      font-size: 2.5rem;
    }

    .btn-cv, .btn-darkmode {
      display: inline-block;
      margin-top: 15px;
      padding: 10px 20px;
      background: #00bcd4;
      color: #fff;
      font-weight: bold;
      border-radius: 8px;
      text-decoration: none;
      transition: 0.3s;
      cursor: pointer;
      border: none;
    }

    .btn-cv:hover, .btn-darkmode:hover {
      background: #0097a7;
    }

    .btn-darkmode {
      position: absolute;
      top: 20px;
      right: 20px;
    }

    nav {
      margin-top: 20px;
    }

    nav a {
      color: #fff;
      margin: 0 12px;
      text-decoration: none;
      font-weight: bold;
      transition: 0.3s;
    }

    nav a:hover {
      color: #05f268;
    }

    /* ====== SEÇÕES ====== */
    section {
      padding: 50px 20px;
      max-width: 1100px;
      margin: auto;
      opacity: 0;
      transform: translateY(30px);
      animation: fadeIn 1s forwards;
    }

    section:nth-of-type(1) { animation-delay: 0.2s; }
    section:nth-of-type(2) { animation-delay: 0.4s; }
    section:nth-of-type(3) { animation-delay: 0.6s; }
    section:nth-of-type(4) { animation-delay: 0.8s; }
    section:nth-of-type(5) { animation-delay: 1s; }
    section:nth-of-type(6) { animation-delay: 1.2s; }
    section:nth-of-type(7) { animation-delay: 1.4s; }

    @keyframes fadeIn {
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    h2 {
      text-align: center;
      margin-bottom: 20px;
      font-size: 1.8rem;
      color: rgb(3, 20, 245);
    }

    .sobre {
      text-align: center;
      font-size: 1.1rem;
      
    }

    .skills, .projetos, .servicos {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }

    .card {
      background: var(--card);
      padding: 20px;
      border-radius: 55px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
      text-align: center;
      transition: transform 0.3s, background 0.3s;
    }

    .card:hover {
      transform: scale(1.05);
    }

    .card img {
      max-width: 60px;
      margin-bottom: 10px;
    }

    .projeto img {
      max-width: 100%;
      border-radius: 8px;
    }

  

    #certificados {
  padding: 50px 20px;
  margin-top: 8PX;
  background-color: #f0f9ac;
  text-align: center;
  border-radius: 35PX;
}

.certificados-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  max-width: 1200px;
  margin: 0 auto;
}

.cert-card {
  background: #65e7f3;
  padding: 20px;
  border-radius: 15px;
  box-shadow: 0 8px 20px rgba(0,0,0,0.1);
  transition: transform 0.3s, box-shadow 0.3s;
  cursor: default;
}

.cert-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 12px 25px rgba(0,0,0,0.15);
}

.cert-card h3 {
  color: #080808;
  font-size: 1rem;
  margin: 0;
}

    form {
      display: flex;
      flex-direction: column;
      max-width: 500px;
      margin: auto;
    }

    form input, form textarea, form button {
      margin: 10px 0;
      padding: 12px;
      border: 1px solid #ccc;
      border-radius: 8px;
      background: var(--card);
      color: var(--text);
    }

    form button {
      background: #00bcd4;
      color: #fff;
      font-weight: bold;
      border: none;
      cursor: pointer;
    }

    form button:hover {
      background: #0097a7;
    }

    /* ====== RODAPÉ ====== */
    footer {
      background: var(--footer);
      color: #fff;
      text-align: center;
      padding: 20px;
      margin-top: 40px;
      border-radius: 350px;
    }

    .social {
      margin: 15px 0;
    }

    .social a {
      display: inline-block;
      margin: 0 10px;
    }

    .social img {
      width: 30px;
      transition: 0.3s;
    }

    .social img:hover {
      transform: scale(1.2);
    }

#mapa {
  text-align: center;
  margin: 40px auto;
  max-width: 900px; /* largura máxima */
  padding: 20px;
  border-radius: 55px;
}

#mapa h2 {
  margin-bottom: 15px;
  font-size: 24px;
  color: #28a745;
}




#skills {
  padding: 50px 20px;
  background-image: url("https://i.postimg.cc/76qH5WyP/imagem-de-close-up-de-programador-trabalhando-em-sua-mesa-no-escritorio-1098-18707.avif");
  text-align: center;
}

#skills h2 {
  font-size: 2rem;
  margin-bottom: 40px;
  color: #fcfffa;
}

.skills-container {

  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
  
}

.skill-card {
  
  padding: 20px;
  border-radius: 150px;
  box-shadow: 0 8px 20px rgba(255, 254, 254, 0.945);
  transition: transform 0.3s, box-shadow 0.3s;
}

.skill-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 12px 25px rgba(249, 247, 247, 0.863);
}

.skill-card img {
  width: 60px;
  height: 60px;
  margin-bottom: 15px;
}

.skill-card h3 {
  margin-bottom: 10px;
  color: #fcfcfc;
}

.skill-card p {
  font-size: 0.95rem;
  color: #fafefb;
}







    </style>

</html>
</body>
