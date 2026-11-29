<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Facturerapide</title>
<style>
  :root { --bg:#f5f6f8; --card:#fff; --ink:#1b1f24; --muted:#6b7280; --line:#e3e6ea; --accent:#0f766e; }
  * { box-sizing:border-box; }
  body { margin:0; font:16px/1.4 system-ui,-apple-system,Segoe UI,Roboto,sans-serif; background:var(--bg); color:var(--ink); }
  header { background:var(--accent); color:#fff; padding:14px 16px; font-weight:700; font-size:18px; }
  main { max-width:820px; margin:0 auto; padding:16px; }
  .card { background:var(--card); border:1px solid var(--line); border-radius:12px; padding:16px; margin-bottom:16px; }
  h2 { margin:0 0 12px; font-size:15px; text-transform:uppercase; letter-spacing:.04em; color:var(--muted); }
  .grid { display:grid; grid-template-columns:1fr 1fr; gap:12px; }
  @media (max-width:600px){ .grid { grid-template-columns:1fr; } }
  label { display:block; font-size:13px; color:var(--muted); margin-bottom:4px; }
  input, textarea { width:100%; padding:10px; border:1px solid var(--line); border-radius:8px; font:inherit; background:#fff; color:var(--ink); }
  textarea { min-height:70px; resize:vertical; }
  .line { display:grid; grid-template-columns:3fr 1fr 1.3fr 1fr auto; gap:8px; align-items:end; margin-bottom:10px; }
  @media (max-width:600px){ .line { grid-template-columns:1fr 1fr; } .line .desc { grid-column:1/-1; } }
  button { font:inherit; border:0; border-radius:8px; padding:10px 14px; cursor:pointer; background:var(--accent); color:#fff; font-weight:600; }
  button.ghost { background:#e8eef0; color:var(--ink); }
  button.del { background:#fde8e8; color:#b42318; padding:10px 12px; }
  .actions { display:flex; gap:10px; flex-wrap:wrap; }
  .totals { text-align:right; margin-top:12px; }
  .totals div { margin:2px 0; }
  .totals .ttc { font-size:20px; font-weight:700; }

  /* Aperçu / impression */
  #print { display:none; }
  .inv { background:#fff; color:#000; padding:24px; }
  .inv h1 { margin:0 0 4px; font-size:28px; }
  .inv .row { display:flex; justify-content:space-between; gap:24px; margin:16px 0; }
  .inv .box { white-space:pre-line; }
  .inv table { width:100%; border-collapse:collapse; margin-top:16px; }
  .inv th, .inv td { border-bottom:1px solid #ccc; padding:8px 6px; text-align:left; }
  .inv th.n, .inv td.n { text-align:right; }
  .inv .tot { margin-top:16px; margin-left:auto; width:260px; }
  .inv .tot div { display:flex; justify-content:space-between; padding:3px 0; }
  .inv .tot .ttc { font-weight:700; font-size:18px; border-top:2px solid #000; margin-top:4px; padding-top:6px; }
  .inv .note { margin-top:24px; font-size:13px; white-space:pre-line; }
  @media print {
    body { background:#fff; }
    header, main { display:none !important; }
    #print { display:block !important; }
    .inv { padding:0; }
  }
</style>
</head>
<body>
<header>Facturerapide</header>
<main>
  <div class="card">
    <h2>Facture</h2>
    <div class="grid">
      <div><label>Numéro</label><input id="numero"></div>
      <div><label>Date</label><input id="date" type="date"></div>
    </div>
  </div>

  <div class="card">
    <h2>Vendeur (vous)</h2>
    <div class="grid">
      <div><label>Nom / Entreprise</label><input id="v_nom"></div>
      <div><label>SIRET / N° d'identification</label><input id="v_siret"></div>
    </div>
    <div style="margin-top:12px"><label>Adresse, téléphone, e-mail</label><textarea id="v_adr"></textarea></div>
  </div>

  <div class="card">
    <h2>Client</h2>
    <div><label>Nom / Entreprise</label><input id="c_nom"></div>
    <div style="margin-top:12px"><label>Adresse</label><textarea id="c_adr"></textarea></div>
  </div>

  <div class="card">
    <h2>Lignes</h2>
    <div id="lignes"></div>
    <button class="ghost" id="add">+ Ajouter une ligne</button>
    <div class="totals">
      <div>Total HT : <b id="t_ht">0,00</b></div>
      <div>TVA : <b id="t_tva">0,00</b></div>
      <div class="ttc">Total TTC : <span id="t_ttc">0,00</span></div>
    </div>
  </div>

  <div class="card">
    <h2>Notes</h2>
    <textarea id="notes" placeholder="Conditions de paiement, IBAN, mentions légales…"></textarea>
  </div>

  <div class="actions">
    <button id="pdf">Exporter en PDF</button>
    <button class="ghost" id="nouvelle">Nouvelle facture</button>
  </div>
  <p style="color:var(--muted);font-size:13px">Dans la fenêtre d'impression, choisissez « Enregistrer au format PDF ». Vos informations sont gardées sur cet appareil uniquement.</p>
</main>

<section id="print"><div class="inv" id="inv"></div></section>

<script>
const $ = id => document.getElementById(id);
const KEY = 'facturerapide.v1';
const fmt = n => n.toLocaleString('fr-FR', {minimumFractionDigits:2, maximumFractionDigits:2});
const esc = s => String(s).replace(/[&<>"]/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const FIELDS = ['numero','date','v_nom','v_siret','v_adr','c_nom','c_adr','notes'];

let state = load();

function load() {
  try { return JSON.parse(localStorage.getItem(KEY)) || {}; } catch (e) { return {}; }
}
function save() {
  try { localStorage.setItem(KEY, JSON.stringify(state)); } catch (e) {}
}
function today() { return new Date().toISOString().slice(0,10); }
function nextNumber(last) {
  const y = new Date().getFullYear();
  const m = /^(\d{4})-(\d+)$/.exec(last || '');
  const n = m && +m[1] === y ? +m[2] + 1 : 1;
  return y + '-' + String(n).padStart(3, '0');
}

function init() {
  state.lignes = state.lignes && state.lignes.length ? state.lignes : [{d:'', q:1, p:0, t:20}];
  if (!state.numero) state.numero = nextNumber(state.dernier);
  if (!state.date) state.date = today();
  FIELDS.forEach(f => { $(f).value = state[f] || ''; $(f).addEventListener('input', () => { state[f] = $(f).value; save(); }); });
  render();
}

function render() {
  const box = $('lignes');
  box.innerHTML = '';
  state.lignes.forEach((l, i) => {
    const div = document.createElement('div');
    div.className = 'line';
    div.innerHTML =
      '<div class="desc"><label>Description</label><input data-k="d" value="' + esc(l.d) + '"></div>' +
      '<div><label>Qté</label><input data-k="q" type="number" step="any" inputmode="decimal" value="' + l.q + '"></div>' +
      '<div><label>Prix unit. HT</label><input data-k="p" type="number" step="any" inputmode="decimal" value="' + l.p + '"></div>' +
      '<div><label>TVA %</label><input data-k="t" type="number" step="any" inputmode="decimal" value="' + l.t + '"></div>' +
      '<div><button class="del" title="Supprimer">✕</button></div>';
    div.querySelectorAll('input').forEach(inp => inp.addEventListener('input', () => {
      const k = inp.dataset.k;
      l[k] = k === 'd' ? inp.value : (parseFloat(inp.value) || 0);
      save(); totals();
    }));
    div.querySelector('.del').addEventListener('click', () => {
      state.lignes.splice(i, 1);
      if (!state.lignes.length) state.lignes.push({d:'', q:1, p:0, t:20});
      save(); render();
    });
    box.appendChild(div);
  });
  totals();
}

function calc() {
  let ht = 0, tva = 0;
  state.lignes.forEach(l => { const m = l.q * l.p; ht += m; tva += m * l.t / 100; });
  return {ht, tva, ttc: ht + tva};
}
function totals() {
  const t = calc();
  $('t_ht').textContent = fmt(t.ht) + ' €';
  $('t_tva').textContent = fmt(t.tva) + ' €';
  $('t_ttc').textContent = fmt(t.ttc) + ' €';
}

function buildInvoice() {
  const t = calc();
  const d = state.date ? new Date(state.date + 'T00:00:00').toLocaleDateString('fr-FR') : '';
  const rows = state.lignes.filter(l => l.d || l.p).map(l =>
    '<tr><td>' + esc(l.d) + '</td><td class="n">' + l.q + '</td><td class="n">' + fmt(l.p) + ' €</td>' +
    '<td class="n">' + l.t + ' %</td><td class="n">' + fmt(l.q * l.p) + ' €</td></tr>').join('');
  $('inv').innerHTML =
    '<h1>Facture ' + esc(state.numero || '') + '</h1><div>Date : ' + esc(d) + '</div>' +
    '<div class="row"><div class="box"><b>' + esc(state.v_nom || '') + '</b>\n' + esc(state.v_adr || '') +
    (state.v_siret ? '\nSIRET : ' + esc(state.v_siret) : '') + '</div>' +
    '<div class="box"><b>' + esc(state.c_nom || '') + '</b>\n' + esc(state.c_adr || '') + '</div></div>' +
    '<table><thead><tr><th>Description</th><th class="n">Qté</th><th class="n">PU HT</th><th class="n">TVA</th><th class="n">Total HT</th></tr></thead><tbody>' + rows + '</tbody></table>' +
    '<div class="tot"><div><span>Total HT</span><span>' + fmt(t.ht) + ' €</span></div>' +
    '<div><span>TVA</span><span>' + fmt(t.tva) + ' €</span></div>' +
    '<div class="ttc"><span>Total TTC</span><span>' + fmt(t.ttc) + ' €</span></div></div>' +
    (state.notes ? '<div class="note">' + esc(state.notes) + '</div>' : '');
}

$('add').addEventListener('click', () => { state.lignes.push({d:'', q:1, p:0, t:20}); save(); render(); });
$('pdf').addEventListener('click', () => {
  buildInvoice();
  state.dernier = state.numero; save();
  const oldTitle = document.title;
  document.title = 'Facture-' + (state.numero || '');
  window.print();
  document.title = oldTitle;
});
$('nouvelle').addEventListener('click', () => {
  state.numero = nextNumber(state.dernier || state.numero);
  state.date = today();
  state.c_nom = ''; state.c_adr = ''; state.notes = '';
  state.lignes = [{d:'', q:1, p:0, t:20}];
  save();
  FIELDS.forEach(f => { $(f).value = state[f] || ''; });
  render();
});
init();
</script>
</body>
</html>
