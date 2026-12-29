# monitor-calendario
[
  {
    "id": "1",
    "titulo": "Reunión de coordinación",
    "fecha": "2026-12-30",
    "hora": "10:00",
    "area": "General",
    "estado": "Programado"
  },
  {
    "id": "2",
    "titulo": "Taller de actualización",
    "fecha": "2027-01-05",
    "hora": "15:00",
    "area": "Capacitación",
    "estado": "Confirmado"
  }
]
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Monitor / Calendario en Vivo</title>
  <style>
    * { box-sizing: border-box; }
    body {
      font-family: system-ui, -apple-system, sans-serif;
      background: #f4f7f9;
      color: #1e293b;
      margin: 0;
      padding: 20px;
    }
    .container { max-width: 760px; margin: auto; }
    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 18px;
    }
    h1 { font-size: 1.35rem; margin: 0; }
    .status { font-size: 0.85rem; color: #64748b; }
    button {
      background: #0d9488;
      color: white;
      border: none;
      padding: 8px 14px;
      border-radius: 6px;
      cursor: pointer;
      font-weight: 600;
    }
    button:hover { background: #0f766e; }
    .grid { display: grid; gap: 12px; }
    .card {
      background: #fff;
      border-left: 5px solid #0d9488;
      padding: 14px 16px;
      border-radius: 8px;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.06);
    }
    .card-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }
    .badge {
      font-size: 0.75rem;
      padding: 3px 8px;
      border-radius: 999px;
      background: #e2e8f0;
      color: #334155;
      font-weight: 600;
    }
    .meta { color: #475569; font-size: 0.9rem; margin-top: 6px; }
    .empty {
      background: #fff;
      padding: 20px;
      border-radius: 8px;
      text-align: center;
      color: #64748b;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div>
        <h1>📅 Monitor de Agenda en Vivo</h1>
        <div id="updated" class="status">Cargando...</div>
      </div>
      <button onclick="cargarEventos()">Actualizar ahora</button>
    </header>

    <div id="calendario" class="grid">
      <div class="empty">Cargando eventos...</div>
    </div>
  </div>

  <script>
    const DATA_URL = './eventos.json';

    async function cargarEventos() {
      const cont = document.getElementById('calendario');
      const upd = document.getElementById('updated');
      try {
        const res = await fetch(`${DATA_URL}?t=${Date.now()}`, { cache: 'no-store' });
        if (!res.ok) throw new Error('Error al leer eventos.json');
        const eventos = await res.json();

        // Ordenar por fecha y hora
        eventos.sort((a, b) => (`${a.fecha} ${a.hora}`).localeCompare(`${b.fecha} ${b.hora}`));

        if (!eventos.length) {
          cont.innerHTML = '<div class="empty">No hay eventos cargados.</div>';
        } else {
          cont.innerHTML = eventos.map(ev => `
            <div class="card">
              <div class="card-top">
                <strong>${ev.titulo}</strong>
                <span class="badge">${ev.estado || 'Programado'}</span>
              </div>
              <div class="meta">
                ${ev.fecha} · ${ev.hora} hs${ev.area ? ' · ' + ev.area : ''}
              </div>
            </div>
          `).join('');
        }

        const ahora = new Date().toLocaleTimeString('es-AR', { hour: '2-digit', minute: '2-digit', second: '2-digit' });
        upd.textContent = `Última sincronización: ${ahora}`;
      } catch (err) {
        upd.textContent = 'Sin conexión: mostrando último estado';
      }
    }[https://TU-USUARIO.github.io/monitor-calendario/](https://TU-USUARIO.github.io/monitor-calendario/)
      

    cargarEventos();
    setInterval(cargarEventos, 30000); // Se actualiza solo cada 30 segundos
  </script>
</body>
</html>
