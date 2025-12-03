<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Mercatus Globalis — Shop</title>
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&display=swap" rel="stylesheet">
<style>
  :root{
    --blue-1:#0a4cff;
    --blue-2:#0036d6;
    --green-1:#00c873;
    --muted:#596671;
    --card:#ffffff;
  }
  *{box-sizing:border-box}
  html,body{height:100%;margin:0;font-family:Inter,system-ui,Segoe UI,Roboto,Arial;color:#052028;background:linear-gradient(180deg,var(--blue-1),#0df3a0)}
  .wrap{max-width:980px;margin:0 auto;min-height:100vh;padding-bottom:96px}
  header{display:flex;align-items:center;gap:12px;padding:12px 16px;position:sticky;top:0;z-index:80;background:linear-gradient(90deg,rgba(3,12,50,0.15),rgba(0,0,0,0.06));backdrop-filter:blur(6px)}
  .brand{display:flex;align-items:center;gap:10px}
  .logoMark{width:44px;height:44px;border-radius:10px;background:linear-gradient(135deg,var(--blue-2),var(--green-1));display:flex;align-items:center;justify-content:center;color:#fff;font-weight:800;font-size:18px}
  .brand h1{color:#fff;font-size:18px;margin:0;letter-spacing:0.2px}
  .search{flex:1}
  .search input{width:100%;padding:8px 12px;border-radius:999px;border:0;font-size:14px}
  /* category bar */
  .cats{display:flex;gap:10px;overflow-x:auto;padding:12px 16px}
  .cat{flex:0 0 auto;padding:8px 14px;background:rgba(255,255,255,0.95);color:#07252a;border-radius:999px;font-weight:700;cursor:pointer;white-space:nowrap;border:0;box-shadow:0 6px 18px rgba(10,20,40,0.06)}
  .cat.active{box-shadow:0 12px 30px rgba(3,18,70,0.18);transform:translateY(-3px)}
  /* grid */
  main{padding:14px}
  .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(170px,1fr));gap:14px}
  .card{background:var(--card);border-radius:12px;padding:12px;display:flex;flex-direction:column;gap:8px;box-shadow:0 10px 30px rgba(3,12,34,0.06);min-height:260px}
  .card img{width:100%;height:140px;object-fit:cover;border-radius:8px}
  .title{font-weight:700;font-size:15px;color:#07252a}
  .desc{font-size:13px;color:var(--muted);min-height:40px}
  .meta{display:flex;justify-content:space-between;align-items:center;gap:8px}
  .price{font-weight:800;color:var(--green-1);font-size:16px}
  .material{font-size:12px;color:var(--muted)}
  .actions{display:flex;gap:8px;margin-top:auto}
  .btn{flex:1;padding:10px;border-radius:10px;border:0;font-weight:800;cursor:pointer}
  .orderBtn{background:linear-gradient(90deg,var(--blue-2),var(--blue-1));color:#fff}
  .waBtn{background:#fff;border:1px solid #eee}
  /* Floating CTA */
  .fab{position:fixed;right:16px;bottom:16px;background:linear-gradient(90deg,var(--green-1),#00e07a);color:#063;padding:12px 14px;border-radius:999px;font-weight:800;box-shadow:0 16px 40px rgba(2,6,23,0.25);cursor:pointer}
  footer{padding:18px;text-align:center;color:#042029;font-weight:700}
  /* modal */
  .modal{position:fixed;inset:0;display:none;align-items:center;justify-content:center;background:rgba(2,6,23,0.5);z-index:200;padding:16px}
  .modal.show{display:flex}
  .box{width:100%;max-width:520px;background:#fff;padding:18px;border-radius:12px;box-shadow:0 30px 90px rgba(2,6,23,0.35)}
  .box h3{margin:0 0 8px 0;color:#07252a}
  .row{display:flex;gap:8px}
  .field{margin:8px 0}
  .field input,.field select,.field textarea{width:100%;padding:10px;border-radius:8px;border:1px solid #e6e9ee;font-size:14px}
  .closeBtn{float:right;background:#ff5b5b;color:#fff;padding:6px 8px;border:0;border-radius:8px;cursor:pointer}
  @media (max-width:480px){
    .grid{grid-template-columns:repeat(2,1fr)}
    .card{min-height:240px}
    .logoMark{width:36px;height:36px;font-size:16px}
  }
</style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="brand">
        <div class="logoMark">MG</div>
        <h1>Mercatus Globalis</h1>
      </div>

      <div class="search">
        <input id="search" placeholder="Search products or description..." />
      </div>
    </header>

    <!-- categories -->
    <div class="cats" id="cats"></div>

    <!-- product grid -->
    <main>
      <div id="grid" class="grid">Loading products…</div>
    </main>

    <div class="fab" onclick="openContact()">Contact / Orders</div>

    <footer>© Mercatus Globalis</footer>
  </div>

  <!-- Order modal -->
  <div id="modal" class="modal" aria-hidden="true">
    <div class="box" role="dialog" aria-modal="true">
      <button class="closeBtn" onclick="closeModal()">Close</button>
      <h3 id="modalTitle">Order</h3>

      <div class="field">
        <label style="font-weight:700;font-size:13px;color:#333">Product</label>
        <div id="modalProduct" style="padding:8px 10px;background:#fbfbfb;border-radius:8px;border:1px solid #f0f0f0"></div>
      </div>

      <div class="field">
        <label style="font-weight:700;font-size:13px;color:#333">Size</label>
        <select id="f_size"><option value="">Select size</option></select>
      </div>

      <div class="field"><input id="f_name" placeholder="Full Name" /></div>
      <div class="field"><input id="f_phone" placeholder="Phone Number" inputmode="tel" /></div>
      <div class="field"><input id="f_state" placeholder="State" /></div>
      <div class="field"><input id="f_city" placeholder="City" /></div>
      <div class="field"><input id="f_village" placeholder="Village" /></div>
      <div class="field"><input id="f_pin" placeholder="Pincode" inputmode="numeric" /></div>

      <div class="field">
        <label style="font-weight:700;font-size:13px;color:#333">Payment Method</label>
        <select id="f_payment">
          <option>Online Payment</option>
          <option>Cash on Delivery</option>
        </select>
      </div>

      <div style="margin-top:12px;display:flex;gap:8px">
        <button class="btn orderBtn" onclick="sendWhatsAppOrder()">Send on WhatsApp</button>
        <button class="btn" style="background:#f5f7f8;border:1px solid #eee" onclick="closeModal()">Cancel</button>
      </div>
    </div>
  </div>

<script>
/* ----------------- CONFIG ----------------- */
const SHEET_ID = "1mdwssLvXos6BG-ajTUlIbwzguTHjD7LP3jRiDITMbIY";
const SHEET_GID = "0";
const SHEET_URL = `https://docs.google.com/spreadsheets/d/${SHEET_ID}/gviz/tq?tqx=out:json&gid=${SHEET_GID}`;
const WH_NUMBER = "919332307996"; // your WhatsApp number (no +)
const CATEGORY_ORDER = ["Top","T-Shirts","Pants","Jeans","Hoodies","Jackets","Shoes","Gadgets","Other-Accessories"];
/* ------------------------------------------ */

let products = [];
let activeCategory = "Top";
let activeProduct = null;

/* Fetch products from Google Sheet (gviz JSON) */
fetch(SHEET_URL)
  .then(r => r.text())
  .then(t => {
    const json = JSON.parse(t.substring(47, t.length - 2));
    const rows = json.table.rows || [];
    products = rows.map(r => {
      const c = r.c || [];
      return {
        id: (c[0] && c[0].v) ? slugify(c[0].v) + "_" + Math.random().toString(36).slice(2,8) : Math.random().toString(36).slice(2,8),
        name: (c[0] && c[0].v) ? c[0].v : "Untitled",
        price: (c[1] && c[1].v) ? c[1].v : "0",
        material: (c[2] && c[2].v) ? c[2].v : "",
        desc: (c[3] && c[3].v) ? c[3].v : "",
        category: (c[4] && c[4].v) ? c[4].v : "Other-Accessories",
        sizeRaw: (c[5] && c[5].v) ? c[5].v : "", // can be "S,M,L,XL" or "Free size"
        img: (c[6] && c[6].v) ? c[6].v : ""
      };
    });
    renderCategories();
    renderProducts();
    attachSearch();
  })
  .catch(err => {
    console.error(err);
    document.getElementById('grid').innerHTML = '<div style="grid-column:1/-1;padding:20px;border-radius:12px;background:rgba(255,255,255,0.9);color:#07252a">Failed to load products. Make sure the sheet is public (Anyone with link can view).</div>';
  });

/* Render categories */
function renderCategories(){
  const wrap = document.getElementById('cats');
  const catsSet = new Set(products.map(p => p.category));
  const final = [];
  // add ordered categories if present
  CATEGORY_ORDER.forEach(k => { if(catsSet.has(k)) final.push(k); });
  // add other categories not in order
  products.forEach(p => { if(!final.includes(p.category)) final.push(p.category); });
  // ensure Top exists
  if(!final.includes("Top")) final.unshift("Top");

  wrap.innerHTML = final.map(c => `<button class="cat ${c===activeCategory?'active':''}" data-cat="${escapeHtml(c)}" onclick="selectCat('${escapeJs(c)}', this)">${escapeHtml(c)}</button>`).join('');
}

/* Category select */
function selectCat(cat, el){
  activeCategory = cat;
  document.querySelectorAll('.cat').forEach(b=>b.classList.remove('active'));
  el.classList.add('active');
  renderProducts();
}

/* Search */
function attachSearch(){
  const q = document.getElementById('search');
  let t = null;
  q.addEventListener('input', ()=>{ clearTimeout(t); t = setTimeout(renderProducts, 220); });
}

/* Render product grid */
function renderProducts(){
  const grid = document.getElementById('grid');
  const q = (document.getElementById('search').value || "").toLowerCase().trim();
  let filtered = products.slice();

  if(activeCategory && activeCategory !== "Top"){
    filtered = filtered.filter(p => (p.category || "").toLowerCase() === activeCategory.toLowerCase());
  }

  if(q){
    filtered = filtered.filter(p => {
      return (p.name||"").toLowerCase().includes(q) || (p.desc||"").toLowerCase().includes(q) || (p.material||"").toLowerCase().includes(q);
    });
  }

  if(!filtered.length){
    grid.innerHTML = `<div style="grid-column:1/-1;padding:20px;border-radius:12px;background:rgba(255,255,255,0.9);color:#07252a">No products found</div>`;
    return;
  }

  grid.innerHTML = filtered.map(p => `
    <div class="card">
      <img src="${escapeAttr(p.img) || 'https://via.placeholder.com/640x480?text=No+Image'}" alt="${escapeHtml(p.name)}" />
      <div class="title">${escapeHtml(p.name)}</div>
      <div class="desc">${escapeHtml(truncate(p.desc,110))}</div>
      <div class="meta">
        <div>
          <div class="price">₹${escapeHtml(p.price)}</div>
          <div class="material">${escapeHtml(p.material)}</div>
        </div>
      </div>
      <div style="margin-top:8px"><small style="color:var(--muted)">Sizes: ${escapeHtml(p.sizeRaw || '—')}</small></div>
      <div class="actions">
        <button class="btn orderBtn" onclick="openModal('${escapeJs(p.id)}')">Order</button>
        <button class="btn waBtn" onclick="quickWhats('${escapeJs(p.name)}','${escapeJs(p.price)}')">WhatsApp</button>
      </div>
    </div>
  `).join('');
}

/* open modal and populate fields including size options */
function openModal(productId){
  const p = products.find(x => x.id === productId);
  if(!p) return;
  activeProduct = p;

  // modal UI
  document.getElementById('modalTitle').innerText = `Order: ${p.name}`;
  document.getElementById('modalProduct').innerText = `${p.name} — ₹${p.price}`;

  // populate size select
  const sel = document.getElementById('f_size');
  sel.innerHTML = ''; // clear
  const sizes = parseSizes(p.sizeRaw);
  if(sizes.length){
    const def = document.createElement('option'); def.value = ""; def.textContent = "Select size"; sel.appendChild(def);
    sizes.forEach(s => {
      const o = document.createElement('option'); o.value = s; o.textContent = s; sel.appendChild(o);
    });
  } else {
    const o = document.createElement('option'); o.value = "—"; o.textContent = "—"; sel.appendChild(o);
  }

  // clear other fields
  document.getElementById('f_name').value = "";
  document.getElementById('f_phone').value = "";
  document.getElementById('f_state').value = "";
  document.getElementById('f_city').value = "";
  document.getElementById('f_village').value = "";
  document.getElementById('f_pin').value = "";
  document.getElementById('f_payment').value = "Online Payment";

  // show modal
  document.getElementById('modal').classList.add('show');
}

function closeModal(){ document.getElementById('modal').classList.remove('show'); }

/* parse sizes: supports "S,M,L,XL" or "Free" or single value */
function parseSizes(raw){
  if(!raw) return [];
  // if contains commas
  if(raw.indexOf(',') !== -1){
    return raw.split(',').map(s => s.trim()).filter(Boolean);
  }
  // if contains slash or pipe
  if(raw.indexOf('/') !== -1) return raw.split('/').map(s=>s.trim()).filter(Boolean);
  if(raw.indexOf('|') !== -1) return raw.split('|').map(s=>s.trim()).filter(Boolean);
  // single word like "Free size" or "M"
  return [raw.trim()];
}

/* Compose and send whatsapp message (from modal) - exact alert format */
function sendWhatsAppOrder(){
  const name = document.getElementById('f_name').value.trim() || "—";
  const size = document.getElementById('f_size').value.trim() || "—";
  const phone = document.getElementById('f_phone').value.trim() || "—";
  const state = document.getElementById('f_state').value.trim() || "—";
  const city = document.getElementById('f_city').value.trim() || "—";
  const village = document.getElementById('f_village').value.trim() || "—";
  const pin = document.getElementById('f_pin').value.trim() || "—";
  const payment = document.getElementById('f_payment').value.trim() || "—";

  const product = activeProduct ? activeProduct.name : "—";
  // price from product object (if available)
  const price = activeProduct && activeProduct.price ? activeProduct.price : "—";

  // message exactly in the format you asked
  const lines = [
    "🚨‼️ Alert Mercatus Globalis new Order requests",
    "Order Request:",
    `Product: ${product}`,
    `Price: ${price}`,
    `Size: ${size}`,
    `Name: ${name}`,
    `Phone: ${phone}`,
    `State: ${state}`,
    `City: ${city}`,
    `Village: ${village}`,
    `Pincode: ${pin}`,
    `Payment Method: ${payment}`
  ];
  const full = lines.join("\n");
  const url = `https://wa.me/${WH_NUMBER}?text=${encodeURIComponent(full)}`;
  window.open(url, '_blank');
}

/* Quick one-click WhatsApp (no form) */
function quickWhats(productName, price){
  const lines = [
    "🚨‼️ Alert Mercatus Globalis new Order requests",
    "Order Request:",
    `Product: ${productName}`,
    `Price: ${price}`,
    `Size: —`,
    `Name: —`,
    `Phone: —`,
    `State: —`,
    `City: —`,
    `Village: —`,
    `Pincode: —`,
    `Payment Method: —`
  ];
  const full = lines.join("\n");
  window.open(`https://wa.me/${WH_NUMBER}?text=${encodeURIComponent(full)}`, '_blank');
}

/* contact CTA */
function openContact(){ window.open(`https://wa.me/${WH_NUMBER}?text=${encodeURIComponent('Hello Mercatus Globalis - I have a query / order')}`, '_blank'); }

/* helpers */
function escapeHtml(s){ if(!s && s!==0) return ""; return String(s).replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;"); }
function escapeAttr(s){ if(!s && s!==0) return ""; return String(s).replace(/"/g,'&quot;').replace(/'/g,"&#39;"); }
function escapeJs(s){ return (s||"").replace(/'/g,"\\'").replace(/"/g,'\\"'); }
function truncate(s,n){ if(!s) return ""; return s.length>n? s.slice(0,n-1)+'…':s; }
function slugify(s){ return String(s||'').toLowerCase().replace(/\s+/g,'-').replace(/[^a-z0-9\-]/g,''); }
</script>
</body>
</html>
