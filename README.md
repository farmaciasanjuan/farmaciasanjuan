<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Farmacia San Juan</title>
  <style>
    :root{--accent:#00796b;--accent-2:#b2dfdb;--bg:#f7f7f8;--card:#ffffff}
    *{box-sizing:border-box}
    body{font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial; margin:0;background:var(--bg);color:#222}
    header{background:linear-gradient(90deg,var(--accent),#2e7d32);color:white;padding:14px 20px;display:flex;align-items:center;justify-content:space-between}
    .brand{display:flex;gap:12px;align-items:center}
    .logo{width:48px;height:48px;border-radius:8px;background:white;display:flex;align-items:center;justify-content:center;color:var(--accent);font-weight:700}
    nav a{color:rgba(255,255,255,0.95);text-decoration:none;margin-left:12px}
    main{max-width:1100px;margin:20px auto;padding:0 16px}
    .grid{display:grid;grid-template-columns:1fr 320px;gap:20px}

    /* Catalog */
    .controls{display:flex;gap:8px;align-items:center;margin-bottom:12px}
    .search{flex:1}
    input,button,select,textarea{padding:10px;border-radius:8px;border:1px solid #ddd;font-size:15px}
    button{cursor:pointer}
    .cards{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:12px}
    .card{background:var(--card);padding:12px;border-radius:10px;box-shadow:0 1px 4px rgba(0,0,0,0.06);display:flex;flex-direction:column;gap:8px}
    .card img{width:100%;height:140px;object-fit:cover;border-radius:8px}
    .tags{display:flex;gap:6px;flex-wrap:wrap}
    .tag{background:var(--accent-2);padding:4px 8px;border-radius:999px;font-size:12px}
    .price{font-weight:700}

    /* Sidebar */
    aside{position:sticky;top:18px}
    .panel{background:var(--card);padding:12px;border-radius:10px;box-shadow:0 1px 6px rgba(0,0,0,0.06)}
    .cart-item{display:flex;gap:8px;align-items:center;padding:8px 0;border-bottom:1px dashed #eee}

    footer{margin:30px 0;text-align:center;color:#666}

    /* Responsive */
    @media(max-width:880px){.grid{grid-template-columns:1fr}.logo{display:none}}

    /* Modal */
    .modal{position:fixed;inset:0;background:rgba(0,0,0,0.45);display:none;align-items:center;justify-content:center}
    .modal .box{background:white;padding:16px;border-radius:10px;max-width:700px;width:96%}

    /* Admin */
    .admin-area{display:none}
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <div class="logo">FSJ</div>
      <div>
        <div style="font-weight:700">Farmacia San Juan</div>
        <div style="font-size:13px;opacity:0.9">Patente • Genéricos • Productos naturales — Entregas a domicilio</div>
      </div>
    </div>
    <nav>
      <a href="#productos">Productos</a>
      <a href="#nosotros">Nosotros</a>
      <a href="#blog">Blog</a>
      <a href="#contacto">Contacto</a>
      <a href="#admin" id="adminLink">Admin</a>
    </nav>
  </header>

  <main>
    <section class="grid">
      <section>
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
          <h2 id="productos">Catálogo</h2>
          <div><button onclick="openAdmin()">Entrar a administración</button></div>
        </div>

        <div class="controls">
          <input class="search" id="q" placeholder="Buscar por nombre o ingredientes..." oninput="renderProducts()" />
          <select id="filter" onchange="renderProducts()">
            <option value="all">Todas las categorías</option>
            <option value="patente">Patente</option>
            <option value="generico">Genérico</option>
            <option value="natural">Natural</option>
          </select>
          <select id="sort" onchange="renderProducts()">
            <option value="default">Orden por defecto</option>
            <option value="price-asc">Precio ↑</option>
            <option value="price-desc">Precio ↓</option>
          </select>
        </div>

        <div id="productList" class="cards"></div>

        <h3 id="nosotros">Acerca de Farmacia San Juan</h3>
        <div class="panel" style="margin-bottom:12px">
          <p>Farmacia San Juan ofrece medicamentos de patente y genéricos, además de productos naturales y de cuidado personal. Servicio de orientación mínima sobre uso de medicamentos y entregas a domicilio (consulta con el equipo).</p>
        </div>

        <h3 id="blog">Blog / Consejos</h3>
        <div class="panel" id="blogList">
          <!-- sample blog entries -->
          <article style="margin-bottom:8px">
            <strong>Cómo conservar los medicamentos en casa</strong>
            <p style="margin:6px 0 0;font-size:14px;color:#555">Temperatura, humedad y fechas de caducidad: recomendaciones simples para su conservación.</p>
          </article>
          <article>
            <strong>¿Qué diferencia a un genérico de uno de patente?</strong>
            <p style="margin:6px 0 0;font-size:14px;color:#555">Explicamos la equivalencia terapéutica y el ahorro para el paciente.</p>
          </article>
        </div>

        <h3 id="contacto">Contacto</h3>
        <div class="panel">
          <p>Teléfono / WhatsApp: <a id="waLink" href="#">+52 XXXXXXXXXX</a></p>
          <p>Dirección: Calle ejemplo 123, Col. Centro, León, Gto.</p>
          <div style="height:200px;margin-top:8px;overflow:hidden;border-radius:8px">
            <!-- replace SRC with your Google Maps embed -->
            <iframe src="https://www.google.com/maps/embed?pb=!1m18!" style="border:0;width:100%;height:100%" loading="lazy"></iframe>
          </div>
        </div>

      </section>

      <aside>
        <div class="panel">
          <h3>Carrito</h3>
          <div id="cartItems"></div>
          <div style="margin-top:8px;display:flex;justify-content:space-between;align-items:center">
            <strong id="cartTotal">$0.00</strong>
            <button onclick="checkout()">Pagar</button>
          </div>
        </div>

        <div class="panel" style="margin-top:12px">
          <h4>Promociones</h4>
          <p>10% de descuento en productos naturales seleccionados.</p>
        </div>

        <div class="panel" style="margin-top:12px">
          <h4>Atención rápida</h4>
          <p>Abierto Lun-Sab 9:00 - 20:00</p>
          <a id="waBtn" href="#" style="display:inline-block;margin-top:8px;padding:10px;border-radius:8px;text-decoration:none;background:var(--accent);color:white">Chatear por WhatsApp</a>
        </div>
      </aside>
    </section>

    <!-- modal for product detail -->
    <div id="modal" class="modal" onclick="closeModal(event)">
      <div class="box" onclick="event.stopPropagation()">
        <div id="modalContent"></div>
      </div>
    </div>

    <!-- checkout modal -->
    <div id="checkoutModal" class="modal" onclick="closeCheckout(event)">
      <div class="box" onclick="event.stopPropagation()">
        <h3>Finalizar pedido</h3>
        <form id="orderForm" onsubmit="submitOrder(event)">
          <label>Nombre completo<br><input required name="name"></label><br><br>
          <label>Dirección de entrega<br><textarea required name="address"></textarea></label><br><br>
          <label>Teléfono / WhatsApp<br><input required name="phone"></label><br><br>
          <p>Nota: Este formulario envía la orden a la farmacia. Para pagos en línea se requiere integración con pasarelas (Stripe / Conekta) — disponible como mejora.</p>
          <div style="display:flex;gap:8px;justify-content:flex-end">
            <button type="button" onclick="closeCheckout()">Cancelar</button>
            <button type="submit">Enviar pedido</button>
          </div>
        </form>
      </div>
    </div>

    <!-- admin area (hidden by default) -->
    <div class="admin-area panel" id="adminArea" style="margin-top:16px">
      <h3>Administración - Agregar producto</h3>
      <form id="productForm" onsubmit="addProduct(event)">
        <div style="display:flex;gap:8px;flex-wrap:wrap">
          <input name="name" placeholder="Nombre" required>
          <input name="price" placeholder="Precio" type="number" step="0.01" required>
          <select name="category" required>
            <option value="patente">Patente</option>
            <option value="generico">Genérico</option>
            <option value="natural">Natural</option>
          </select>
          <input name="image" placeholder="URL de imagen (opcional)">
        </div>
        <div style="margin-top:8px">
          <textarea name="desc" placeholder="Descripción" style="width:100%"></textarea>
        </div>
        <div style="margin-top:8px;display:flex;gap:8px">
          <button type="submit">Agregar producto</button>
          <button type="button" onclick="exportData()">Exportar catálogo (JSON)</button>
        </div>
      </form>
    </div>

  </main>

  <footer>
    © Farmacia San Juan — Hecho con intención local. Para integrar pagos en línea o envíos automatizados, contacte al desarrollador.
  </footer>

  <script>
    // Sample product data
    const SAMPLE_PRODUCTS = [
      {id:1,name:'Paracetamol 500 mg (Genérico)',price:45.00,category:'generico',image:'https://images.unsplash.com/photo-1582719478250-9e9b4d7f3f2a?auto=format&fit=crop&w=800&q=60',desc:'Analgésico y antipirético.'},
      {id:2,name:"Amoxicilina 500 mg (Patente)",price:120.00,category:'patente',image:'https://images.unsplash.com/photo-1582719478250-9e9b4d7f3f2a?auto=format&fit=crop&w=800&q=60',desc:'Antibiótico para infecciones.'},
      {id:3,name:'Multivitamínico Natural',price:220.00,category:'natural',image:'https://images.unsplash.com/photo-1600180758890-1f7e9b5d39d6?auto=format&fit=crop&w=800&q=60',desc:'Complemento alimenticio.'},
      {id:4,name:'Ibuprofeno 400 mg (Genérico)',price:55.00,category:'generico',image:'https://images.unsplash.com/photo-1582095133179-6d8e1d7b4f3f?auto=format&fit=crop&w=800&q=60',desc:'Antiinflamatorio.'}
    ];

    // localStorage keys
    const KEY_PRODUCTS = 'fsj_products_v1';
    const KEY_CART = 'fsj_cart_v1';

    // initialize storage
    function getProducts(){
      const raw = localStorage.getItem(KEY_PRODUCTS);
      if(!raw){ localStorage.setItem(KEY_PRODUCTS,JSON.stringify(SAMPLE_PRODUCTS)); return SAMPLE_PRODUCTS.slice(); }
      return JSON.parse(raw);
    }
    function saveProducts(p){ localStorage.setItem(KEY_PRODUCTS,JSON.stringify(p)); }

    // cart
    function getCart(){ return JSON.parse(localStorage.getItem(KEY_CART)||'[]'); }
    function saveCart(c){ localStorage.setItem(KEY_CART,JSON.stringify(c)); renderCart(); }

    // render
    function renderProducts(){
      const list = document.getElementById('productList'); list.innerHTML='';
      const q = document.getElementById('q').value.toLowerCase();
      const filter = document.getElementById('filter').value;
      const sort = document.getElementById('sort').value;
      let products = getProducts();
      if(filter!=='all') products = products.filter(p=>p.category===filter);
      if(q) products = products.filter(p=> (p.name+ ' ' + (p.desc||'')).toLowerCase().includes(q));
      if(sort==='price-asc') products.sort((a,b)=>a.price-b.price);
      if(sort==='price-desc') products.sort((a,b)=>b.price-a.price);
      products.forEach(p=>{
        const el = document.createElement('div'); el.className='card';
        el.innerHTML = `
          <img src="${p.image||'https://via.placeholder.com/400x300?text=Producto'}" alt="${p.name}">
          <div style="flex:1">
            <div style="display:flex;justify-content:space-between;align-items:center">
              <div style="font-weight:700">${p.name}</div>
              <div class="price">$${p.price.toFixed(2)}</div>
            </div>
            <div style="font-size:13px;color:#555;margin-top:6px">${p.desc||''}</div>
            <div class="tags" style="margin-top:8px"><div class="tag">${p.category}</div></div>
          </div>
          <div style="display:flex;gap:6px;margin-top:8px">
            <button onclick="openProduct(${p.id})">Ver</button>
            <button onclick="addToCart(${p.id})">Agregar</button>
          </div>`;
        list.appendChild(el);
      });
    }

    function openProduct(id){
      const p = getProducts().find(x=>x.id===id); if(!p) return;
      const modal = document.getElementById('modal');
      document.getElementById('modalContent').innerHTML = `
        <div style="display:flex;gap:12px;align-items:flex-start">
          <img src="${p.image||'https://via.placeholder.com/300'}" style="width:220px;height:180px;object-fit:cover;border-radius:8px">
          <div style="flex:1">
            <h3 style="margin:0">${p.name}</h3>
            <p style="margin:6px 0 8px">${p.desc||''}</p>
            <div style="font-weight:700">$${p.price.toFixed(2)}</div>
            <div style="margin-top:12px"><button onclick="addToCart(${p.id}); closeModal()">Agregar al carrito</button></div>
          </div>
        </div>`;
      modal.style.display='flex';
    }
    function closeModal(e){ if(e) e.stopPropagation(); document.getElementById('modal').style.display='none'; }

    function addToCart(id){
      const cart = getCart(); const prod = getProducts().find(p=>p.id===id); if(!prod) return;
      const existing = cart.find(i=>i.id===id);
      if(existing) existing.qty += 1; else cart.push({id:id,qty:1,name:prod.name,price:prod.price});
      saveCart(cart);
      alert('Producto agregado al carrito');
    }

    function renderCart(){
      const container = document.getElementById('cartItems'); container.innerHTML='';
      const cart = getCart(); let total=0;
      cart.forEach(item=>{
        total += item.qty * item.price;
        const div = document.createElement('div'); div.className='cart-item';
        div.innerHTML = `<div style="flex:1"><strong>${item.name}</strong><div style="font-size:13px;opacity:0.8">${item.qty} x $${item.price.toFixed(2)}</div></div><div><button onclick="changeQty(${item.id},-1)">-</button><button onclick="changeQty(${item.id},1)">+</button><button onclick="removeItem(${item.id})">✕</button></div>`;
        container.appendChild(div);
      });
      document.getElementById('cartTotal').innerText = '$' + total.toFixed(2);
    }
    function changeQty(id,delta){ const cart=getCart(); const it=cart.find(i=>i.id===id); if(!it) return; it.qty += delta; if(it.qty<1) cart.splice(cart.indexOf(it),1); saveCart(cart); }
    function removeItem(id){ const cart=getCart(); const idx = cart.findIndex(i=>i.id===id); if(idx>-1) cart.splice(idx,1); saveCart(cart); }

    // checkout
    function checkout(){ const cart = getCart(); if(cart.length===0){ alert('El carrito está vacío'); return;} document.getElementById('checkoutModal').style.display='flex'; }
    function closeCheckout(e){ if(e) e?.stopPropagation(); document.getElementById('checkoutModal').style.display='none'; }
    function submitOrder(e){ e.preventDefault(); const f = new FormData(e.target); const order = {id:Date.now(),customer:Object.fromEntries(f),items:getCart(),total:document.getElementById('cartTotal').innerText};
      // In a real site: send to server/email/whatsapp
      console.log('Orden enviada',order); localStorage.removeItem(KEY_CART); renderCart(); closeCheckout(); alert('Pedido enviado. Nos comunicaremos pronto para confirmar.'); }

    // admin
    function openAdmin(){
      const pwd = prompt('Ingrese clave de administración:');
      if(pwd==='admin123'){ document.getElementById('adminArea').style.display='block'; document.getElementById('adminLink').href='#admin'; window.location.hash='admin'; }
      else if(pwd) alert('Clave incorrecta');
    }
    function addProduct(e){ e.preventDefault(); const fd = new FormData(e.target); const p = { id: Date.now(), name: fd.get('name'), price: parseFloat(fd.get('price')), category: fd.get('category'), image: fd.get('image'), desc: fd.get('desc') };
      const products = getProducts(); products.unshift(p); saveProducts(products); renderProducts(); e.target.reset(); alert('Producto agregado'); }
    function exportData(){ const products = getProducts(); const blob = new Blob([JSON.stringify(products, null, 2)],{type:'application/json'}); const url = URL.createObjectURL(blob); const a = document.createElement('a'); a.href=url; a.download='catalogo-fsj.json'; a.click(); }

    // init
    document.getElementById('waLink').href = 'https://wa.me/52XXXXXXXXXX';
    document.getElementById('waBtn').href = 'https://wa.me/52XXXXXXXXXX?text=Hola%20Farmacia%20San%20Juan%20,%20tengo%20una%20consulta';
    renderProducts(); renderCart();
  </script>
</body>
</html>
