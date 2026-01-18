<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Farmácia Vida+</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, Helvetica, sans-serif;
    }

    body {
      background: #f5f7fa;
      color: #333;
    }

    header {
      background: #0d6efd;
      color: white;
      padding: 15px;
      text-align: center;
    }

    header h1 {
      font-size: 1.8rem;
    }

    header p {
      font-size: 0.9rem;
      opacity: 0.9;
    }

    .hero {
      background: url("https://images.unsplash.com/photo-1580281657521-5b9c1d6c4b9b") center/cover;
      height: 220px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      text-shadow: 1px 1px 4px #000;
      text-align: center;
      padding: 15px;
    }

    .hero h2 {
      font-size: 1.6rem;
    }

    .container {
      padding: 20px;
    }

    .buttons {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 15px;
      margin-bottom: 30px;
    }

    .btn {
      background: white;
      border-radius: 12px;
      padding: 20px;
      text-align: center;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      cursor: pointer;
      transition: 0.3s;
    }

    .btn:hover {
      transform: scale(1.05);
    }

    .btn img {
      width: 50px;
      margin-bottom: 10px;
    }

    .btn span {
      display: block;
      font-weight: bold;
      font-size: 0.95rem;
    }

    .section-title {
      font-size: 1.3rem;
      margin-bottom: 15px;
      border-left: 5px solid #0d6efd;
      padding-left: 10px;
    }

    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 15px;
    }

    .card {
      background: white;
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }

    .card img {
      width: 100%;
      height: 120px;
      object-fit: cover;
    }

    .card div {
      padding: 10px;
    }

    .card h4 {
      font-size: 0.9rem;
      margin-bottom: 5px;
    }

    .card p {
      font-size: 0.8rem;
      color: #666;
    }

    footer {
      background: #0d6efd;
      color: white;
      text-align: center;
      padding: 15px;
      margin-top: 30px;
      font-size: 0.85rem;
    }

    .whatsapp {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: #25d366;
      width: 60px;
      height: 60px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 4px 10px rgba(0,0,0,0.3);
    }

    .whatsapp img {
      width: 35px;
    }
  </style>
</head>

<body>

  <header>
    <h1>Farmácia Vida+</h1>
    <p>Cuidando da sua saúde todos os dias</p>
  </header>

  <section class="hero">
    <h2>Medicamentos, perfumaria e bem-estar em um só lugar</h2>
  </section>

  <main class="container">

    <div class="buttons">
      <div class="btn">
        <img src="https://cdn-icons-png.flaticon.com/512/2966/2966487.png">
        <span>Medicamentos</span>
      </div>

      <div class="btn">
        <img src="https://cdn-icons-png.flaticon.com/512/3050/3050525.png">
        <span>Perfumaria</span>
      </div>

      <div class="btn">
        <img src="https://cdn-icons-png.flaticon.com/512/2966/2966493.png">
        <span>Vitaminas</span>
      </div>

      <div class="btn">
        <img src="https://cdn-icons-png.flaticon.com/512/1046/1046784.png">
        <span>Contato</span>
      </div>
    </div>

    <h3 class="section-title">Produtos em destaque</h3>

    <div class="products">
      <div class="card">
        <img src="https://images.unsplash.com/photo-1584305574647-8c1b4d1b6e7d">
        <div>
          <h4>Analgésicos</h4>
          <p>Alívio rápido da dor</p>
        </div>
      </div>

      <div class="card">
        <img src="https://images.unsplash.com/photo-1607619056574-7b8d0c9c1f1d">
        <div>
          <h4>Vitaminas</h4>
          <p>Fortaleça sua imunidade</p>
        </div>
      </div>

      <div class="card">
        <img src="https://images.unsplash.com/photo-1611078489935-0cb964de46d6">
        <div>
          <h4>Cosméticos</h4>
          <p>Cuidado e beleza</p>
        </div>
      </div>
    </div>

  </main>

  <footer>
    📍 Farmácia Vida+ • ☎ (81) 99999-9999  
    <br>© 2026 - Todos os direitos reservados
  </footer>

  <a class="whatsapp" href="https://wa.me/5581999999999" target="_blank">
    <img src="https://cdn-icons-png.flaticon.com/512/733/733585.png">
  </a>

</body>
</html>