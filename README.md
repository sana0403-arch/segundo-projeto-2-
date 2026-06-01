# segundo-projeto-2-
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Confere Aí - Flashcards 3D</title>
  <style>
    /* Configuração do Layout Geral */
    body {
      background-color: #f4f7f6;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      padding: 40px;
      margin: 0;
    }

    header {
      text-align: center;
      margin-bottom: 40px;
    }

    header h1 {
      color: #2c3e50;
      margin-bottom: 8px;
    }

    header p {
      color: #7f8c8d;
      margin: 0;
    }

    /* Organização com Flexbox */
    .cartoes { 
      display: flex; 
      gap: 24px; /* Espaçamento entre os cards */
      justify-content: center; /* Centraliza os cards na tela */
      flex-wrap: wrap; /* Permite que os cards quebrem de linha se a tela for pequena */
    } 

    /* O Contêiner do Card (Define o tamanho e a perspectiva 3D) */
    .cartao {
      width: 250px;
      height: 350px;
      perspective: 1000px; /* Crucial para o efeito de profundidade 3D */
    }

    /* A Parte Interna que vai girar */
    .cartao-interno { 
      width: 100%;
      height: 100%;
      position: relative; 
      transition: transform 0.8s ease; 
      transform-style: preserve-3d; 
    } 

    /* O efeito do Hover: Gira a parte interna */
    .cartao:hover .cartao-interno { 
      transform: rotateY(180deg); 
    } 

    /* Estilização Comum das Duas Faces */
    .cartao-frente, .cartao-verso { 
      position: absolute; 
      width: 100%;
      height: 100%;
      box-sizing: border-box;
      padding: 24px;
      border-radius: 12px; 
      box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15); 
      backface-visibility: hidden; /* Esconde a face oposta */
      
      /* Centralização do texto dentro do card */
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
    } 

    /* Customização da Frente */
    .cartao-frente { 
      background-color: #ffffff;
      color: #2c3e50;
      border: 2px solid #e0e0e0;
      font-size: 1.2rem;
      font-weight: 600;
    } 

    /* Customização do Verso (Inicia girado em 180deg) */
    .cartao-verso { 
      background-color: #2ecc71;
      color: #ffffff;
      transform: rotateY(180deg); 
      font-size: 1rem;
      line-height: 1.5;
    } 
  </style>
</head>
<body>

  <main>
    <header>
      <h1>Confere Aí</h1>
      <p>Passe o mouse sobre os cards para ver a resposta!</p>
    </header>

    <section class="cartoes"> 
      
      <article class="cartao">
        <div class="cartao-interno">
          <div class="cartao-frente">
            <span>O que é Flexbox?</span>
          </div>
          <div class="cartao-verso">
            <p>É um modelo de layout unidimensional do CSS ideal para alinhar elementos e distribuir espaço em uma tela.</p>
          </div>
        </div>
      </article>

      <article class="cartao">
        <div class="cartao-interno">
          <div class="cartao-frente">
            <span>Para que serve o preserve-3d?</span>
          </div>
          <div class="cartao-verso">
            <p>Indica que os elementos filhos devem ser renderizados no espaço 3D, mantendo o efeito de profundidade.</p>
          </div>
        </div>
      </article>

      <article class="cartao">
        <div class="cartao-interno">
          <div class="cartao-frente">
            <span>O que faz o backface-visibility?</span>
          </div>
          <div class="cartao-verso">
            <p>Esconde a "frente" ou o "verso" de um elemento quando ele estiver virado de costas para o usuário.</p>
          </div>
        </div>
      </article>

    </section>
  </main>

</body>
</html>
