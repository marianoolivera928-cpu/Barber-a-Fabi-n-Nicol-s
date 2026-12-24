<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Barbería Fabián Nicolás | José C. Paz</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Anton&family=JetBrains+Mono:wght@400;500;700&family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #09090b;
      --surface: #111114;
      --surface-2: #18181c;
      --bone: #f5f2eb;
      --muted: #a1a1aa;
      --border: #27272a;
      --accent: #d97706;
      --accent-dark: #92400e;
      --red: #dc2626;
      --green: #22c55e;
      --font-display: 'Anton', sans-serif;
      --font-sans: 'Space Grotesk', sans-serif;
      --font-mono: 'JetBrains Mono', monospace;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      background: var(--bg);
      color: var(--bone);
      font-family: var(--font-sans);
      line-height: 1.5;
      overflow-x: hidden;
    }

    a { color: inherit; text-decoration: none; }
    button { font-family: inherit; }

    .container {
      width: min(1180px, 92%);
      margin: 0 auto;
    }

    .top-rule {
      height: 4px;
      width: 100%;
      background: linear-gradient(90deg, var(--accent), var(--bone) 55%, var(--surface-2));
    }

    header {
      position: sticky;
      top: 0;
      z-index: 40;
      background: rgba(9, 9, 11, 0.92);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border);
    }
    .nav {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 14px 0;
      gap: 16px;
    }
    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }
    .brand-mark {
      width: 40px;
      height: 40px;
      border-radius: 50%;
      background: var(--bone);
      color: var(--bg);
      display: grid;
      place-items: center;
      font-family: var(--font-display);
      font-size: 1.05rem;
      border: 2px solid var(--accent);
      flex-shrink: 0;
    }
    .brand-text {
      font-family: var(--font-display);
      font-size: 1.25rem;
      letter-spacing: 0.8px;
      line-height: 1;
    }
    .brand-sub {
      font-family: var(--font-mono);
      font-size: 0.65rem;
      color: var(--muted);
      letter-spacing: 1.4px;
      text-transform: uppercase;
    }
    .nav-links {
      display: flex;
      gap: 24px;
      font-family: var(--font-mono);
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 1px;
      color: var(--muted);
    }
    .nav-links a:hover { color: var(--bone); }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 12px 22px;
      font-family: var(--font-mono);
      font-size: 0.78rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 1px;
      border: 1px solid var(--border);
      cursor: pointer;
      transition: 0.18s ease;
    }
    .btn-primary {
      background: var(--bone);
      color: var(--bg);
      border-color: var(--bone);
    }
    .btn-primary:hover {
      background: var(--accent);
      color: var(--bg);
      border-color: var(--accent);
    }
    .btn-accent {
      background: var(--accent);
      color: var(--bg);
      border-color: var(--accent);
    }
    .btn-accent:hover { background: var(--accent-dark); color: var(--bone); }
    .btn-red { background: var(--red); color: var(--bone); border-color: var(--red); }
    .btn-outline { background: transparent; color: var(--bone); border-color: var(--border); }
    .btn-outline:hover { border-color: var(--bone); }
    .btn-sm { padding: 8px 14px; font-size: 0.72rem; }

    .hero {
      padding: 64px 0 56px;
    }
    .hero-grid {
      display: grid;
      grid-template-columns: 1.25fr 0.75fr;
      gap: 40px;
      align-items: center;
    }
    .hero-grid > div,
    .hero-panel {
      min-width: 0;
    }
    .kicker {
      font-family: var(--font-mono);
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 2px;
      color: var(--accent);
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .kicker::before { content: ''; width: 24px; height: 1px; background: var(--accent); }
    .hero h1 {
      font-family: var(--font-display);
      font-size: clamp(3rem, 6.8vw, 5.8rem);
      line-height: 0.94;
      text-transform: uppercase;
      margin-bottom: 22px;
    }
    .hero h1 span {
      color: transparent;
      -webkit-text-stroke: 1.5px var(--bone);
    }
    .hero p {
      color: var(--muted);
      font-size: 1.02rem;
      max-width: 520px;
      margin-bottom: 28px;
    }
    .hero-actions { display: flex; flex-wrap: wrap; gap: 12px; }

    .hero-panel {
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 28px;
    }
    .status-bar {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-family: var(--font-mono);
      font-size: 0.72rem;
      text-transform: uppercase;
      letter-spacing: 1px;
      padding: 6px 10px;
      border: 1px solid var(--border);
      margin-bottom: 20px;
    }
    .dot { width: 8px; height: 8px; border-radius: 50%; background: var(--green); }
    .dot.closed { background: var(--red); }
    .meta-list { display: grid; gap: 14px; border-top: 1px solid var(--border); padding-top: 18px; }
    .meta-item {
      display: flex;
      justify-content: space-between;
      gap: 12px;
      font-size: 0.88rem;
      border-bottom: 1px dashed var(--border);
      padding-bottom: 10px;
    }
    .meta-item:last-child { border-bottom: none; padding-bottom: 0; }
    .meta-label {
      font-family: var(--font-mono);
      font-size: 0.72rem;
      text-transform: uppercase;
      color: var(--muted);
    }

    .marquee {
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
      background: var(--surface);
      overflow: hidden;
      white-space: nowrap;
      padding: 12px 0;
    }
    .marquee-track {
      display: inline-block;
      animation: marquee 24s linear infinite;
      font-family: var(--font-display);
      font-size: 1.2rem;
      letter-spacing: 2px;
      text-transform: uppercase;
    }
    .marquee-track span { margin: 0 22px; }
    .marquee-track .sep { color: var(--accent); }
    @keyframes marquee {
      from { transform: translateX(0); }
      to { transform: translateX(-50%); }
    }

    section { padding: 72px 0; border-bottom: 1px solid var(--border); }
    .sec-head {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      gap: 20px;
      margin-bottom: 36px;
      flex-wrap: wrap;
    }
    .sec-num {
      font-family: var(--font-mono);
      font-size: 0.74rem;
      color: var(--accent);
      letter-spacing: 1.8px;
      text-transform: uppercase;
      margin-bottom: 6px;
    }
    .sec-head h2 {
      font-family: var(--font-display);
      font-size: clamp(2.2rem, 4.5vw, 3.6rem);
      line-height: 0.96;
      text-transform: uppercase;
    }

    .filters { display: flex; gap: 8px; flex-wrap: wrap; }
    .filter-btn {
      padding: 7px 14px;
      font-family: var(--font-mono);
      font-size: 0.72rem;
      text-transform: uppercase;
      letter-spacing: 1px;
      background: transparent;
      color: var(--muted);
      border: 1px solid var(--border);
      cursor: pointer;
    }
    .filter-btn.active {
      background: var(--bone);
      color: var(--bg);
      border-color: var(--bone);
      font-weight: 700;
    }

    .ledger { border-top: 1px solid var(--border); }
    .ledger-row {
      display: grid;
      grid-template-columns: 1fr auto;
      gap: 20px;
      align-items: center;
      padding: 20px 0;
      border-bottom: 1px solid var(--border);
    }
    .ledger-title-line { display: flex; align-items: baseline; gap: 12px; }
    .ledger-title { font-family: var(--font-display); font-size: 1.5rem; text-transform: uppercase; }
    .ledger-dots { flex: 1; border-bottom: 1px dashed #3f3f46; min-width: 24px; }
    .ledger-price { font-family: var(--font-mono); font-size: 1.15rem; font-weight: 700; }
    .ledger-desc { color: var(--muted); font-size: 0.88rem; margin-top: 4px; }
    .ledger-cat { font-family: var(--font-mono); font-size: 0.65rem; color: var(--accent); text-transform: uppercase; letter-spacing: 1.2px; }

    .reviews-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 18px; }
    .review-card {
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 24px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 18px;
    }
    .review-stars { color: var(--accent); font-family: var(--font-mono); font-size: 0.85rem; letter-spacing: 2px; }
    .review-meta { font-family: var(--font-mono); font-size: 0.72rem; color: var(--muted); text-transform: uppercase; border-top: 1px solid var(--border); padding-top: 12px; }

    .info-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; }
    .info-box { background: var(--surface); border: 1px solid var(--border); padding: 28px; display: grid; gap: 16px; }
    .info-box h3 { font-family: var(--font-display); font-size: 1.7rem; text-transform: uppercase; }
    .hours-line {
      display: flex;
      justify-content: space-between;
      font-family: var(--font-mono);
      font-size: 0.84rem;
      padding: 10px 0;
      border-bottom: 1px dashed var(--border);
    }
    .hours-line:last-child { border-bottom: none; }

    footer { padding: 36px 0; font-family: var(--font-mono); font-size: 0.76rem; color: var(--muted); }
    .footer-inner { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 16px; }
    #footerSecretTrigger { display: flex; align-items: center; gap: 12px; cursor: pointer; user-select: none; }

    #toast {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: var(--bone);
      color: var(--bg);
      font-family: var(--font-mono);
      font-size: 0.78rem;
      font-weight: 700;
      padding: 12px 18px;
      border-left: 4px solid var(--accent);
      z-index: 200;
      opacity: 0;
      pointer-events: none;
      transform: translateY(10px);
      transition: 0.22s ease;
    }
    #toast.show { opacity: 1; transform: translateY(0); }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.84);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 100;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      width: min(560px, 100%);
      max-height: 90vh;
      overflow-y: auto;
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 24px;
      display: grid;
      gap: 14px;
    }
    .modal-lg { width: min(760px, 100%); }
    .modal-head { display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid var(--border); padding-bottom: 12px; }
    .modal-head h3 { font-family: var(--font-display); font-size: 1.5rem; text-transform: uppercase; }
    .close-btn { background: transparent; border: none; color: var(--muted); font-size: 1.6rem; cursor: pointer; line-height: 1; }
    label { display: block; font-family: var(--font-mono); font-size: 0.72rem; text-transform: uppercase; letter-spacing: 0.8px; color: var(--muted); margin-bottom: 6px; }
    input, select { width: 100%; padding: 10px 12px; background: var(--bg); color: var(--bone); border: 1px solid var(--border); font-family: var(--font-sans); font-size: 0.92rem; }
    .row-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    .slots-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(74px, 1fr)); gap: 8px; max-height: 190px; overflow-y: auto; }
    .slot { padding: 8px 6px; font-family: var(--font-mono); font-size: 0.78rem; background: var(--surface-2); color: var(--bone); border: 1px solid var(--border); cursor: pointer; }
    .slot.selected { background: var(--accent); border-color: var(--accent); color: var(--bg); font-weight: 700; }
    .slot:disabled { opacity: 0.3; cursor: not-allowed; text-decoration: line-through; }
    .tabs { display: flex; gap: 8px; flex-wrap: wrap; border-bottom: 1px solid var(--border); padding-bottom: 12px; }
    .admin-item { background: var(--bg); border: 1px solid var(--border); padding: 12px; display: flex; justify-content: space-between; align-items: center; gap: 12px; flex-wrap: wrap; font-size: 0.88rem; }

    @media (max-width: 860px) {
      .hero-grid, .reviews-grid, .info-grid, .row-2 { grid-template-columns: 1fr; }
      .nav-links { display: none; }
      .ledger-row { grid-template-columns: 1fr; gap: 12px; }
    }
  </style>
</head>
<body>

  <div class="top-rule"></div>

  <header>
    <div class="container nav">
      <a href="#" class="brand">
        <span class="brand-mark">FN</span>
        <div>
          <div class="brand-text">FABIÁN NICOLÁS</div>
          <div class="brand-sub">Barbería · José C. Paz</div>
        </div>
      </a>
      <nav class="nav-links">
        <a href="#servicios">01 Precios</a>
        <a href="#resenas">02 Reseñas</a>
        <a href="#horarios">03 Ubicación</a>
      </nav>
      <button class="btn btn-primary btn-sm" onclick="openBooking()">Reservar Turno</button>
    </div>
  </header>

  <main>
    <section class="hero" style="border-bottom:none;">
      <div class="container hero-grid">
        <div>
          <div class="kicker">José C. Paz · Labardén 596</div>
          <h1>PRECISIÓN<br><span>DE BARRIO</span><br>EN CADA CORTE.</h1>
          <p>Barbería en Labardén 596 con turno cortado entre semana y corrido los fines de semana. Reservá tu horario en segundos o escribinos por WhatsApp.</p>
          <div class="hero-actions">
            <button class="btn btn-primary" onclick="openBooking()">Reservar Turno Online</button>
            <a class="btn btn-outline" href="#servicios">Ver Carta de Precios</a>
            <a class="btn btn-outline" target="_blank" href="https://wa.me/5491158206056?text=Hola%20Barber%C3%ADa%20Fabi%C3%A1n%20Nicol%C3%A1s!%20Quisiera%20consultar%20por%20un%20turno.">WhatsApp</a>
          </div>
        </div>

        <div class="hero-panel">
          <div id="liveStatus" class="status-bar">
            <span class="dot"></span> Consultando horario...
          </div>
          <div class="meta-list">
            <div class="meta-item">
              <span class="meta-label">Dirección</span>
              <strong>Labardén 596</strong>
            </div>
            <div class="meta-item">
              <span class="meta-label">Localidad</span>
              <strong>B1660HYL José C. Paz</strong>
            </div>
            <div class="meta-item">
              <span class="meta-label">Lun–Jue</span>
              <strong>10–13 / 15–20</strong>
            </div>
            <div class="meta-item">
              <span class="meta-label">Vie–Sáb</span>
              <strong>10:00 – 21:00</strong>
            </div>
            <div class="meta-item">
              <span class="meta-label">Instagram</span>
              <a target="_blank" href="https://instagram.com/barbershop.fn" style="text-decoration:underline;"><strong>@barbershop.fn</strong></a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <div class="marquee" aria-hidden="true">
      <div class="marquee-track">
        <span>FADE & CLÁSICO</span><span class="sep">///</span>
        <span>BARBA A NAVAJA</span><span class="sep">///</span>
        <span>LABARDÉN 596</span><span class="sep">///</span>
        <span>TURNERO CADA 20 MIN</span><span class="sep">///</span>
        <span>FADE & CLÁSICO</span><span class="sep">///</span>
        <span>BARBA A NAVAJA</span><span class="sep">///</span>
        <span>LABARDÉN 596</span><span class="sep">///</span>
        <span>TURNERO CADA 20 MIN</span><span class="sep">///</span>
      </div>
    </div>

    <section id="servicios">
      <div class="container">
        <div class="sec-head">
          <div>
            <div class="sec-num">01 / Carta de Servicios</div>
            <h2>Servicios y Precios</h2>
          </div>
          <div class="filters">
            <button class="filter-btn active" data-filter="Todos">Todos</button>
            <button class="filter-btn" data-filter="Cortes">Cortes</button>
            <button class="filter-btn" data-filter="Barba y Combos">Barba y Combos</button>
            <button class="filter-btn" data-filter="Extras">Extras</button>
          </div>
        </div>
        <div id="servicesLedger" class="ledger"></div>
      </div>
    </section>

    <section id="resenas">
      <div class="container">
        <div class="sec-head">
          <div>
            <div class="sec-num">02 / Palabra del Barrio</div>
            <h2>Lo que dicen los clientes</h2>
          </div>
        </div>
        <div class="reviews-grid">
          <div class="review-card">
            <div class="review-stars">★★★★★</div>
            <p>"Muy buena atención y cortes prolijos. Ideal para sacar turno y no esperar de más."</p>
            <div class="review-meta">Cliente frecuente · José C. Paz</div>
          </div>
          <div class="review-card">
            <div class="review-stars">★★★★★</div>
            <p>"Buen trato y detalle en el degradé. El horario de la tarde viene bárbaro."</p>
            <div class="review-meta">Reseña local</div>
          </div>
          <div class="review-card">
            <div class="review-stars">★★★★★</div>
            <p>"Precios acordes y muy buen ambiente en Labardén."</p>
            <div class="review-meta">Barrio · Labardén</div>
          </div>
        </div>
      </div>
    </section>

    <section id="horarios">
      <div class="container">
        <div class="sec-head">
          <div>
            <div class="sec-num">03 / Cuándo y Dónde</div>
            <h2>Horarios y Ubicación</h2>
          </div>
        </div>
        <div class="info-grid">
          <div class="info-box">
            <h3>Horarios de Atención</h3>
            <div>
              <div class="hours-line"><span>LUNES A JUEVES</span><strong>10–13 / 15–20</strong></div>
              <div class="hours-line"><span>VIERNES Y SÁBADO</span><strong>10:00 — 21:00</strong></div>
              <div class="hours-line"><span>DOMINGO</span><strong>CERRADO</strong></div>
            </div>
            <button class="btn btn-primary btn-sm" onclick="openBooking()">Elegir mi horario</button>
          </div>
          <div class="info-box">
            <h3>Labardén 596</h3>
            <p style="color:var(--muted);">B1660HYL José C. Paz, Provincia de Buenos Aires. Teléfono: 011 5820-6056.</p>
            <div class="hero-actions">
              <a class="btn btn-accent btn-sm" target="_blank" href="https://maps.google.com/?q=Labarden+596,+Jos%C3%A9+C.+Paz">Abrir Maps</a>
              <a class="btn btn-outline btn-sm" target="_blank" href="https://instagram.com/barbershop.fn">@barbershop.fn</a>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container footer-inner">
      <div id="footerSecretTrigger" title="Barbería Fabián Nicolás">
        <span class="brand-mark" style="width:32px;height:32px;font-size:0.8rem;">FN</span>
        <div>
          <strong style="color:var(--bone);">BARBERÍA FABIÁN NICOLÁS</strong><br>
          <span>Labardén 596, José C. Paz</span>
        </div>
      </div>
      <div>
        <a target="_blank" href="https://instagram.com/barbershop.fn">@barbershop.fn</a> · © 2026
      </div>
    </div>
  </footer>

  <div id="toast"></div>

  <div id="bookingModal" class="modal-backdrop">
    <div class="modal">
      <div class="modal-head">
        <h3>Reservar Turno</h3>
        <button class="close-btn" onclick="closeModal('bookingModal')">×</button>
      </div>
      <form id="bookingForm" style="display:grid;gap:14px;">
        <div>
          <label>1. Servicio</label>
          <select id="bookService" required></select>
        </div>
        <div class="row-2">
          <div>
            <label>2. Barbero</label>
            <select id="bookBarber" required></select>
          </div>
          <div>
            <label>3. Día</label>
            <input type="date" id="bookDate" required />
          </div>
        </div>
        <div>
          <label>4. Horario disponible (cada 20 min)</label>
          <div id="slotsContainer" class="slots-grid"></div>
        </div>
        <div class="row-2">
          <div>
            <label>5. Nombre y apellido *</label>
            <input type="text" id="clientName" placeholder="Ej: Matías Pérez" required />
          </div>
          <div>
            <label>WhatsApp / Teléfono *</label>
            <input type="tel" id="clientPhone" placeholder="Ej: 11 1234-5678" required />
          </div>
        </div>
        <button type="submit" class="btn btn-primary">Confirmar y Enviar por WhatsApp</button>
      </form>
    </div>
  </div>

  <div id="pinModal" class="modal-backdrop">
    <div class="modal" style="max-width:360px;">
      <div class="modal-head">
        <h3>Acceso Gestión</h3>
        <button class="close-btn" onclick="closeModal('pinModal')">×</button>
      </div>
      <form id="pinForm" style="display:grid;gap:12px;">
        <div>
          <label>PIN de administrador</label>
          <input type="password" id="pinInput" placeholder="••••" required />
        </div>
        <button type="submit" class="btn btn-primary">Ingresar</button>
      </form>
    </div>
  </div>

  <div id="adminModal" class="modal-backdrop">
    <div class="modal modal-lg">
      <div class="modal-head">
        <div>
          <div class="sec-num" style="margin-bottom:2px;">Gestión Privada · Fabián Nicolás</div>
          <h3>Panel de Administración</h3>
        </div>
        <button class="close-btn" onclick="closeModal('adminModal')">×</button>
      </div>
      <div class="tabs">
        <button class="filter-btn active" data-tab="bookings">1. Turnos</button>
        <button class="filter-btn" data-tab="services">2. Servicios</button>
        <button class="filter-btn" data-tab="barbers">3. Equipo</button>
        <button class="filter-btn" data-tab="settings">4. Contacto & PIN</button>
      </div>
      <div id="adminContent" style="display:grid;gap:12px;"></div>
    </div>
  </div>

  <script>
    const STORAGE_KEY = 'fabian_nicolas_editorial_v1';

    const DEFAULT_STATE = {
      pin: '1234',
      whatsapp: '5491158206056',
      interval: 20,
      services: [
        { id: 's1', name: 'Corte Clásico / Fade', category: 'Cortes', price: 10000, desc: 'Degradé, taper o clásico con terminación prolija.' },
        { id: 's2', name: 'Corte + Barba', category: 'Barba y Combos', price: 14000, desc: 'Corte completo con perfilado y arreglo de barba.' },
        { id: 's3', name: 'Solo Barba', category: 'Barba y Combos', price: 6500, desc: 'Perfilado y rebaje a navaja.' },
        { id: 's4', name: 'Corte + Diseño', category: 'Extras', price: 12000, desc: 'Corte con líneas o diseño personalizado.' },
        { id: 's5', name: 'Perfilado de Cejas', category: 'Extras', price: 3000, desc: 'Limpieza y forma a navaja.' }
      ],
      barbers: [
        { id: 'b1', name: 'Fabián Nicolás', active: true },
        { id: 'b2', name: 'Barbero 2', active: true }
      ],
      bookings: []
    };

    let state = loadState();
    let activeFilter = 'Todos';
    let selectedSlot = '';
    let activeTab = 'bookings';

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        return raw ? { ...DEFAULT_STATE, ...JSON.parse(raw) } : JSON.parse(JSON.stringify(DEFAULT_STATE));
      } catch {
        return JSON.parse(JSON.stringify(DEFAULT_STATE));
      }
    }
    function saveState() { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); }
    function formatARS(num) { return '$' + Number(num || 0).toLocaleString('es-AR'); }

    let toastTimer;
    function showToast(msg) {
      const t = document.getElementById('toast');
      t.textContent = msg;
      t.classList.add('show');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => t.classList.remove('show'), 2800);
    }

    function getRangesForDay(day) {
      if (day === 0) return [];
      if (day >= 1 && day <= 4) return [[10 * 60, 13 * 60], [15 * 60, 20 * 60]];
      return [[10 * 60, 21 * 60]];
    }

    function updateLiveStatus() {
      const now = new Date();
      const day = now.getDay();
      const mins = now.getHours() * 60 + now.getMinutes();
      const ranges = getRangesForDay(day);
      const isOpen = ranges.some(([s, e]) => mins >= s && mins < e);
      document.getElementById('liveStatus').innerHTML = isOpen
        ? '<span class="dot"></span> Abierto ahora'
        : '<span class="dot closed"></span> Cerrado · Lun–Jue 10–13 / 15–20 · Vie–Sáb 10–21';
    }

    function renderServices() {
      const ledger = document.getElementById('servicesLedger');
      const list = activeFilter === 'Todos'
        ? state.services
        : state.services.filter(s => s.category === activeFilter);

      ledger.innerHTML = list.map(s => `
        <div class="ledger-row">
          <div>
            <div class="ledger-cat">${s.category}</div>
            <div class="ledger-title-line">
              <span class="ledger-title">${s.name}</span>
              <span class="ledger-dots"></span>
              <span class="ledger-price">${formatARS(s.price)}</span>
            </div>
            <div class="ledger-desc">${s.desc || ''}</div>
          </div>
          <button class="btn btn-outline btn-sm" onclick="openBooking('${s.id}')">Reservar →</button>
        </div>
      `).join('');
    }

    document.querySelectorAll('.filters .filter-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.filters .filter-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        activeFilter = btn.dataset.filter;
        renderServices();
      });
    });

    function openModal(id) { document.getElementById(id).classList.add('open'); }
    function closeModal(id) { document.getElementById(id).classList.remove('open'); }

    function openBooking(serviceId) {
      const selService = document.getElementById('bookService');
      selService.innerHTML = state.services.map(s =>
        `<option value="${s.id}">${s.name} (${formatARS(s.price)})</option>`
      ).join('');
      if (serviceId) selService.value = serviceId;

      const selBarber = document.getElementById('bookBarber');
      selBarber.innerHTML = state.barbers.filter(b => b.active).map(b =>
        `<option value="${b.id}">${b.name}</option>`
      ).join('');

      const dateInput = document.getElementById('bookDate');
      if (!dateInput.value) {
        const d = new Date();
        if (d.getDay() === 0) d.setDate(d.getDate() + 1);
        dateInput.value = d.toISOString().split('T')[0];
      }
      renderSlots();
      openModal('bookingModal');
    }

    function renderSlots() {
      const container = document.getElementById('slotsContainer');
      const dateStr = document.getElementById('bookDate').value;
      const barberId = document.getElementById('bookBarber').value;
      selectedSlot = '';

      if (!dateStr) { container.innerHTML = ''; return; }
      const d = new Date(dateStr + 'T12:00:00');
      const ranges = getRangesForDay(d.getDay());
      if (!ranges.length) {
        container.innerHTML = '<p style="grid-column:1/-1;color:var(--muted);font-size:0.84rem;">Domingo cerrado. Elegí de lunes a sábado.</p>';
        return;
      }

      let html = '';
      for (const [start, end] of ranges) {
        for (let m = start; m < end; m += state.interval) {
          const time = `${String(Math.floor(m / 60)).padStart(2, '0')}:${String(m % 60).padStart(2, '0')}`;
          const taken = state.bookings.some(b => b.date === dateStr && b.time === time && b.barberId === barberId);
          html += `<button type="button" class="slot" ${taken ? 'disabled' : ''} onclick="selectSlot(this, '${time}')">${time}</button>`;
        }
      }
      container.innerHTML = html;
    }

    function selectSlot(btn, time) {
      document.querySelectorAll('.slot').forEach(s => s.classList.remove('selected'));
      btn.classList.add('selected');
      selectedSlot = time;
    }

    document.getElementById('bookDate').addEventListener('change', renderSlots);
    document.getElementById('bookBarber').addEventListener('change', renderSlots);

    document.getElementById('bookingForm').addEventListener('submit', e => {
      e.preventDefault();
      if (!selectedSlot) { showToast('Elegí un horario disponible'); return; }
      const service = state.services.find(s => s.id === document.getElementById('bookService').value);
      const barber = state.barbers.find(b => b.id === document.getElementById('bookBarber').value);
      const date = document.getElementById('bookDate').value;
      const name = document.getElementById('clientName').value.trim();
      const phone = document.getElementById('clientPhone').value.trim();

      state.bookings.push({
        id: 'bk_' + Date.now(),
        date,
        time: selectedSlot,
        serviceName: service.name,
        price: service.price,
        barberId: barber.id,
        barberName: barber.name,
        name,
        phone
      });
      saveState();

      const msg = `Hola Barbería Fabián Nicolás! Quiero confirmar un turno:\n• Servicio: ${service.name} (${formatARS(service.price)})\n• Barbero: ${barber.name}\n• Día: ${date}\n• Hora: ${selectedSlot}\n• Cliente: ${name} (${phone})`;
      window.open(`https://wa.me/${state.whatsapp}?text=${encodeURIComponent(msg)}`, '_blank');
      closeModal('bookingModal');
      e.target.reset();
      showToast('Turno guardado · Abriendo WhatsApp');
    });

    let tapCount = 0;
    let tapTimer;
    document.getElementById('footerSecretTrigger').addEventListener('click', () => {
      tapCount++;
      clearTimeout(tapTimer);
      tapTimer = setTimeout(() => tapCount = 0, 2200);
      if (tapCount >= 5) { tapCount = 0; openModal('pinModal'); }
    });
    if (window.location.hash === '#admin') openModal('pinModal');
    window.addEventListener('hashchange', () => { if (window.location.hash === '#admin') openModal('pinModal'); });
    document.addEventListener('keydown', e => {
      if ((e.ctrlKey || e.metaKey) && e.shiftKey && e.key.toLowerCase() === 'a') { e.preventDefault(); openModal('pinModal'); }
    });

    document.getElementById('pinForm').addEventListener('submit', e => {
      e.preventDefault();
      if (document.getElementById('pinInput').value === state.pin) {
        document.getElementById('pinInput').value = '';
        closeModal('pinModal');
        renderAdmin();
        openModal('adminModal');
      } else {
        showToast('PIN incorrecto');
      }
    });

    document.querySelectorAll('#adminModal .tabs .filter-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('#adminModal .tabs .filter-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        activeTab = btn.dataset.tab;
        renderAdmin();
      });
    });

    function renderAdmin() {
      const box = document.getElementById('adminContent');
      if (activeTab === 'bookings') {
        if (!state.bookings.length) {
          box.innerHTML = '<p style="color:var(--muted);font-size:0.88rem;">No hay turnos cargados en este dispositivo todavía.</p>';
          return;
        }
        box.innerHTML = state.bookings.map(b => `
          <div class="admin-item">
            <div>
              <strong>${b.date} · ${b.time}</strong> — ${b.serviceName} (${b.barberName})<br>
              <span style="color:var(--muted);font-size:0.8rem;">${b.name} · ${b.phone}</span>
            </div>
            <button class="btn btn-red btn-sm" onclick="deleteBooking('${b.id}')">Borrar</button>
          </div>
        `).join('');
      } else if (activeTab === 'services') {
        box.innerHTML = `
          <details>
            <summary class="btn btn-outline btn-sm" style="width:max-content;">+ Agregar Nuevo Servicio</summary>
            <form onsubmit="addService(event)" style="display:grid;gap:8px;margin-top:10px;padding:12px;border:1px solid var(--border);">
              <input id="newSrvName" placeholder="Nombre del servicio" required />
              <div class="row-2">
                <select id="newSrvCat"><option>Cortes</option><option>Barba y Combos</option><option>Extras</option></select>
                <input id="newSrvPrice" type="number" placeholder="Precio ARS" required />
              </div>
              <input id="newSrvDesc" placeholder="Descripción corta" />
              <button class="btn btn-primary btn-sm" type="submit">Guardar Servicio</button>
            </form>
          </details>
          ${state.services.map(s => `
            <div class="admin-item">
              <div><strong>${s.name}</strong> (${s.category}) — ${formatARS(s.price)}</div>
              <button class="btn btn-red btn-sm" onclick="deleteService('${s.id}')">Eliminar</button>
            </div>
          `).join('')}
        `;
      } else if (activeTab === 'barbers') {
        box.innerHTML = `
          <form onsubmit="addBarber(event)" style="display:flex;gap:8px;">
            <input id="newBarberName" placeholder="Nombre del barbero" required />
            <button class="btn btn-primary btn-sm" type="submit">Agregar</button>
          </form>
          ${state.barbers.map(b => `
            <div class="admin-item">
              <strong>${b.name}</strong>
              <button class="btn btn-red btn-sm" onclick="deleteBarber('${b.id}')">Quitar</button>
            </div>
          `).join('')}
        `;
      } else {
        box.innerHTML = `
          <form onsubmit="saveSettings(event)" style="display:grid;gap:10px;">
            <div><label>WhatsApp (con 549...)</label><input id="setWa" value="${state.whatsapp}" required /></div>
            <div><label>PIN de acceso</label><input id="setPin" value="${state.pin}" required /></div>
            <button class="btn btn-primary btn-sm" type="submit">Guardar Configuración</button>
          </form>
        `;
      }
    }

    function deleteBooking(id) { state.bookings = state.bookings.filter(b => b.id !== id); saveState(); renderAdmin(); showToast('Turno eliminado'); }
    function addService(e) {
      e.preventDefault();
      state.services.push({ id: 's_' + Date.now(), name: document.getElementById('newSrvName').value, category: document.getElementById('newSrvCat').value, price: Number(document.getElementById('newSrvPrice').value), desc: document.getElementById('newSrvDesc').value });
      saveState(); renderServices(); renderAdmin(); showToast('Servicio agregado');
    }
    function deleteService(id) { state.services = state.services.filter(s => s.id !== id); saveState(); renderServices(); renderAdmin(); showToast('Servicio eliminado'); }
    function addBarber(e) { e.preventDefault(); state.barbers.push({ id: 'b_' + Date.now(), name: document.getElementById('newBarberName').value, active: true }); saveState(); renderAdmin(); showToast('Barbero agregado'); }
    function deleteBarber(id) { state.barbers = state.barbers.filter(b => b.id !== id); saveState(); renderAdmin(); showToast('Barbero quitado'); }
    function saveSettings(e) { e.preventDefault(); state.whatsapp = document.getElementById('setWa').value; state.pin = document.getElementById('setPin').value; saveState(); showToast('Configuración guardada'); }

    updateLiveStatus();
    renderServices();
  </script>
</body>
</html>
