<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>W.S Condimentos</title>
  <style>
    body { margin:0; font-family: Arial; background:#fff8f0; }
    header { background:#8B0000; color:white; padding:20px; text-align:center; }
    nav { background:#a52a2a; display:flex; justify-content:center; gap:20px; padding:10px; }
    nav a { color:white; text-decoration:none; font-weight:bold; }
    .banner { background:#000; color:white; padding:60px 20px; text-align:center; font-size:26px; }
    .container { padding:20px; }
    .products { display:grid; grid-template-columns: repeat(auto-fit,minmax(200px,1fr)); gap:20px; }
    .product { background:white; padding:15px; border-radius:10px; box-shadow:0 2px 5px rgba(0,0,0,0.1); text-align:center; }
    .price { color:#8B0000; font-weight:bold; }
    .btn { background:#25D366; color:white; padding:10px; border:none; border-radius:5px; cursor:pointer; width:100%; }
    footer { background:#8B0000; color:white; text-align:center; padding:15px; }
  </style>
</head>
<body>

<header>
  <h1>W.S Condimentos</h1>
  <p>Peça rápido pelo WhatsApp 👇</p>
</header>

<nav>
  <a href="#">Início</a>
  <a href="#produtos">Produtos</a>
  <a href="#contato">Contato</a>
</nav>

<div class="banner">
  🔥 Temperos frescos e baratos 🔥<br>Compra rápida pelo WhatsApp
</div>

<div class="container" id="produtos">
  <h2>Produtos</h2>
  <div class="products">

    <div class="product">
      <h3>Açafrão</h3>
      <p class="price">R$ 7,00 / 100g</p>
      <button class="btn" onclick="comprar('Açafrão - 100g R$7')">Comprar no WhatsApp</button>
    </div>

    <div class="product">
      <h3>Alho Frito</h3>
      <p class="price">R$ 10,00 / 100g</p>
      <button class="btn" onclick="comprar('Alho Frito - 100g R$10')">Comprar no WhatsApp</button>
    </div>

    <div class="product">
      <h3>Pimenta Calabresa</h3>
      <p class="price">R$ 8,00 / 100g</p>
      <button class="btn" onclick="comprar('Pimenta Calabresa - 100g R$8')">Comprar no WhatsApp</button>
    </div>

    <div class="product">
      <h3>Tempero Completo</h3>
      <p class="price">R$ 9,00 / 100g</p>
      <button class="btn" onclick="comprar('Tempero Completo - 100g R$9')">Comprar no WhatsApp</button>
    </div>

  </div>
</div>

<div class="container" id="contato">
  <h2>Contato</h2>
  <p>📱 WhatsApp: (11) 99999-9999</p>
  <p>📷 Instagram: @wscondimentos</p>
</div>

<footer>
  <p>© 2026 W.S Condimentos</p>
</footer>

<script>
function comprar(produto) {
  let numero = '5511981720617'; // COLOCA SEU WHATSAPP AQUI
  let mensagem = `Olá, quero comprar: ${produto}`;
  let url = `https://wa.me/${numero}?text=${encodeURIComponent(mensagem)}`;
  window.open(url, '_blank');
}
</script>

</body>
</html>
