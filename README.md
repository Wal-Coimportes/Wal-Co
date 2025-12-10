<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Walker Store — Escova Secadora Britânia 4 em 1</title>
<meta name="description" content="Escova Secadora Britânia 4 em 1 1300W - Praticidade e estilo. Compre com envio rápido.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#ffffff; --text:#111827; --muted:#6b7280; --accent:#2b6cb0;
    --card:#f8fafc; --radius:12px; --maxw:980px;
  }
  *{box-sizing:border-box}
  body{font-family:Inter,system-ui,Arial,sans-serif;background:var(--bg);color:var(--text);margin:0;padding:32px;display:flex;justify-content:center}
  .wrap{width:100%;max-width:var(--maxw)}
  header{display:flex;justify-content:space-between;align-items:center;margin-bottom:20px}
  .brand{display:flex;gap:12px;align-items:center}
  .logo{width:48px;height:48px;border-radius:10px;background:linear-gradient(135deg,#2b6cb0,#63b3ed);display:flex;align-items:center;justify-content:center;color:white;font-weight:700}
  h1{font-size:20px;margin:0}
  .sub{color:var(--muted);font-size:13px}
  main{display:grid;grid-template-columns:1fr 380px;gap:24px;align-items:start}
  @media(max-width:880px){main{grid-template-columns:1fr} .right{order:2}}
  .card{background:var(--card);padding:18px;border-radius:var(--radius);box-shadow:0 6px 20px rgba(16,24,40,0.06)}
  .gallery{display:flex;gap:8px}
  .gallery img{width:100%;height:auto;border-radius:8px;object-fit:cover}
  .thumbs{display:flex;gap:8px;margin-top:8px}
  .thumbs img{width:72px;height:72px;object-fit:cover;border-radius:8px;cursor:pointer;border:2px solid transparent}
  .thumbs img.active{border-color:var(--accent)}
  .price{font-size:22px;font-weight:700;margin:6px 0}
  .muted{color:var(--muted);font-size:14px}
  .buybtn{display:inline-block;background:var(--accent);color:white;padding:12px 16px;border-radius:10px;text-decoration:none;font-weight:600;border:none;cursor:pointer}
  .buybtn:disabled{opacity:0.6;cursor:not-allowed}
  .specs{margin-top:12px}
  .specs li{margin:6px 0;color:var(--muted)}
  .cart{position:sticky;top:24px}
  .cart .line{display:flex;justify-content:space-between;align-items:center;margin-bottom:10px}
  .qty{display:inline-flex;align-items:center;gap:8px}
  .qty button{padding:6px 8px;border-radius:8px;border:1px solid #e5e7eb;background:white;cursor:pointer}
  .total{font-weight:700;font-size:18px;margin-top:8px}
  footer{margin-top:22px;color:var(--muted);font-size:13px;text-align:center}
  .small{font-size:13px;color:var(--muted);margin-top:12px}
  /* simple modal */
  .modal{position:fixed;inset:0;display:none;align-items:center;justify-content:center;background:rgba(0,0,0,0.4);z-index:60}
  .modal.open{display:flex}
  .modal .mcard{background:white;padding:18px;border-radius:12px;width:92%;max-width:420px}
  .field{display:flex;flex-direction:column;gap:6px;margin-bottom:8px}
  input[type="text"], input[type="email"]{padding:10px;border-radius:8px;border:1px solid #e5e7eb}
  .row{display:flex;gap:8px}
  .note{color:#9ca3af;font-size:13px}
</style>
</head>
<body>
<div class="wrap">
  <header>
    <div class="brand">
      <div class="logo">W</div>
      <div>
        <h1>Walker Store</h1>
        <div class="sub">Produtos selecionados • Entrega rápida</div>
      </div>
    </div>
    <div class="sub">Contato: <strong>WhatsApp</strong></div>
  </header>

  <main>
    <!-- left: product -->
    <section>
      <div class="card">
        <div style="display:flex;gap:18px;flex-direction:column">
          <div class="gallery">
            <img id="mainImg" src="https://via.placeholder.com/800x600?text=Escova+Britânia" alt="Escova Secadora Britânia">
          </div>
          <div class="thumbs">
            <img class="active" src="https://via.placeholder.com/300x300?text=Escova+1" data-src="https://via.placeholder.com/800x600?text=Escova+Britânia">
            <img src="https://via.placeholder.com/300x300?text=Escova+2" data-src="https://via.placeholder.com/800x600?text=Escova+2">
            <img src="https://via.placeholder.com/300x300?text=Escova+3" data-src="https://via.placeholder.com/800x600?text=Escova+3">
          </div>
        </div>

        <h2 style="margin-top:12px">Escova Secadora Britânia Soft 4 Em 1 – 1300W (Rosa)</h2>
        <div class="muted">Leve. Prática. Ideal para uso diário.</div>

        <div class="price" id="price">R$ 149,90</div>
        <div class="small">Frete: calculado no checkout</div>

        <ul class="specs">
          <li>✅ Potência: 1300W</li>
          <li>✅ Funções: Secar / Alisar / Escovar / Modelar</li>
          <li>✅ Cabo giratório e bivolt</li>
        </ul>

        <p style="margin-top:12px">Descrição: A escova secadora Britânia 4 em 1 é ideal para quem busca praticidade e resultado rápido no dia a dia. Produto novo, original e com garantia de fábrica.</p>

        <div style="margin-top:12px">
          <button class="buybtn" id="openCart">Comprar agora</button>
          <a href="#" class="buybtn" style="background:#111827;margin-left:8px;text-decoration:none" id="btnML">Ver no Mercado Livre</a>
        </div>
      </div>

      <div class="card" style="margin-top:14px">
        <h3>Informações importantes</h3>
        <p class="small">Prazo de envio: 1–5 dias úteis (dependendo do endereço). Garantia de fábrica. Trocas e devoluções conforme Política do site.</p>
      </div>
    </section>

    <!-- right: cart -->
    <aside class="right cart">
      <div class="card">
        <h3>Seu pedido</h3>
        <div class="line">
          <div>
            <div style="font-weight:600">Escova Secadora Britânia</div>
            <div class="muted" style="font-size:13px">Rosa • 1300W</div>
          </div>
          <div style="text-align:right">
            <div style="font-weight:700">R$ 149,90</div>
            <div class="muted">un</div>
          </div>
        </div>

        <div class="qty small">
          <div style="margin-bottom:8px">Quantidade</div>
          <div style="display:flex;align-items:center;gap:8px">
            <button id="dec">−</button>
            <div id="qtyVal">1</div>
            <button id="inc">+</button>
          </div>
        </div>

        <div class="total">Total: <span id="total">R$ 149,90</span></div>

        <div style="margin-top:12px">
          <button class="buybtn" id="checkoutBtn">Finalizar compra</button>
        </div>

        <div class="small" style="margin-top:8px">Aceitamos pagamento por boleto, cartão e PIX (configurar Mercado Pago).</div>
      </div>
    </aside>
  </main>

  <footer>
    © <span id="year"></span> Walker Store • Política de troca e devolução disponível
  </footer>
</div>

<!-- modal checkout -->
<div class="modal" id="modal">
  <div class="mcard">
    <h3>Finalizar compra</h3>
    <div class="field">
      <label>Nome completo</label>
      <input id="name" type="text" placeholder="Seu nome">
    </div>
    <div class="field">
      <label>E-mail</label>
      <input id="email" type="email" placeholder="seu@exemplo.com">
    </div>
    <div class="field">
      <label>Endereço (rua, nº, cidade, CEP)</label>
      <input id="address" type="text" placeholder="Rua, nº, cidade - CEP">
    </div>
    <div class="row">
      <button class="buybtn" id="payDummy">Pagar (Simulado)</button>
      <button style="background:#e5e7eb;color:#111827;padding:10px 12px;border-radius:8px;border:none" id="closeModal">Cancelar</button>
    </div>
    <p class="note">No modo real, aqui seria exibido o botão de pagamento Mercado Pago.</p>
  </div>
</div>

<script>
  // simple interactivity
  document.getElementById('year').innerText = new Date().getFullYear();

  // thumbs
  document.querySelectorAll('.thumbs img').forEach(img=>{
    img.addEventListener('click',()=> {
      document.querySelectorAll('.thumbs img').forEach(i=>i.classList.remove('active'));
      img.classList.add('active');
      document.getElementById('mainImg').src = img.dataset.src;
    })
  });

  // qty
  const price = 149.90;
  let qty = 1;
  function updateTotal(){
    const tot = (price * qty);
    document.getElementById('qtyVal').innerText = qty;
    document.getElementById('total').innerText = 'R$ ' + tot.toFixed(2).replace('.',',');
  }
  document.getElementById('inc').addEventListener('click',()=>{qty++; updateTotal()});
  document.getElementById('dec').addEventListener('click',()=>{ if(qty>1) qty--; updateTotal() });

  // open modal
  const modal = document.getElementById('modal');
  document.getElementById('openCart').addEventListener('click',()=> modal.classList.add('open'));
  document.getElementById('closeModal').addEventListener('click',()=> modal.classList.remove('open'));

  // dummy checkout
  document.getElementById('payDummy').addEventListener('click',()=>{
    const name = document.getElementById('name').value.trim();
    const email = document.getElementById('email').value.trim();
    const addr = document.getElementById('address').value.trim();
    if(!name || !email || !addr){ alert('Preencha nome, e-mail e endereço.'); return; }
    modal.classList.remove('open');
    alert('Compra registrada (simulado). Em um site real, aqui integraríamos o Mercado Pago e geraríamos o pedido.');
  });

  // link Mercado Livre (substitua pelo link real do seu anúncio)
  document.getElementById('btnML').href = '#';
</script>
</body>
</html>
