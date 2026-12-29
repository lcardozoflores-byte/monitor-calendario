[Mi calendario 2027 (3) (2).html](https://github.com/user-attachments/files/36975741/Mi.calendario.2027.3.2.html)
<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Mi calendario 2027</title>
<meta name="claude:search" content="Calendario digital interactivo 2027 en español. Se navega entre meses, se elige un día y se agregan o borran eventos con hora y color. Es una agenda mensual sencilla.">
<style>
:root{color-scheme:light;--bg:#eef3f8;--card:#fff;--ink:#142a44;--mute:#5d7088;--line:#d5dfea;--acc:#1763c6;--on:#fff;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){color-scheme:dark;--bg:#0e1724;--card:#172334;--ink:#e8f0fa;--mute:#98abc4;--line:#2b3b52;--acc:#6aaaff;--on:#0e1724}}
:root[data-theme="dark"]{color-scheme:dark;--bg:#0e1724;--card:#172334;--ink:#e8f0fa;--mute:#98abc4;--line:#2b3b52;--acc:#6aaaff;--on:#0e1724}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 system-ui,sans-serif}
main{max-width:900px;margin:auto;padding:16px;display:grid;gap:16px}
header{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
h1{margin:0 auto 0 0;font-size:2rem;text-transform:capitalize}
h2{margin:0 0 8px;font-size:1.1rem}
button,input,select{font:inherit;color:var(--ink);background:var(--card);border:1px solid var(--line);border-radius:8px;padding:8px 12px}
button{cursor:pointer}
:focus-visible{outline:3px solid var(--acc);outline-offset:1px}
.grid{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:4px}
.dow{text-align:center;color:var(--mute);font-size:.85rem}
.day{min-height:72px;padding:4px;display:flex;flex-direction:column;align-items:stretch;gap:2px;text-align:left}
.day.out{opacity:.4}
.day.today b{background:var(--acc);color:var(--on);border-radius:99px;width:1.8em;text-align:center}
.day.sel{border:2px solid var(--acc)}
.tag{font-size:.7rem;border-left:4px solid;padding-left:3px;overflow:hidden;white-space:nowrap}
section{background:var(--card);border-radius:12px;padding:16px}
form{display:flex;flex-wrap:wrap;gap:8px}
#titulo{flex:1;min-width:160px}
ul{list-style:none;padding:0}
li{display:flex;gap:8px;align-items:center;border-left:5px solid;padding:4px 8px;margin-bottom:6px}
li span{flex:1;overflow-wrap:anywhere}
#aviso{color:var(--mute);margin:0;font-size:.9rem}
</style>
</head>
<body>
<main>
<header>
<h1 id="mes" aria-live="polite"></h1>
<button id="prev" aria-label="Mes anterior">‹</button>
<button id="hoy">Inicio</button>
<button id="next" aria-label="Mes siguiente">›</button>
</header>
<div class="grid" id="cal"></div>
<section>
<h2 id="fecha"></h2>
<ul id="lista"></ul>
<form id="form">
<input id="titulo" placeholder="Nuevo evento" aria-label="Nombre del evento" required maxlength="80">
<input id="hora" type="time" aria-label="Hora">
<select id="color" aria-label="Categoría">
<option value="#2f80ed">Trabajo</option>
<option value="#27ae60">Personal</option>
<option value="#f2994a">Estudio</option>
<option value="#eb5757">Importante</option>
</select>
<button type="button" id="add">Agregar</button>
</form>
<p id="aviso"></p>
<button type="button" id="exp">Exportar eventos (HTML)</button>
</section>
</main>
<script>
const $=id=>document.getElementById(id);
let ev={},db=null,listo=false,local=false;
function usarLocal(motivo){
  local=true;listo=false;
  try{ev=JSON.parse(localStorage.getItem('eventos'))||{}}catch(e){ev={}}
  $('aviso').textContent=motivo+' Los eventos que agregues se guardan solo en este dispositivo.';
  pintar();
}
function guardarLocal(){
  try{localStorage.setItem('eventos',JSON.stringify(ev))}
  catch(e){$('aviso').textContent='No se pudo guardar: el evento se perderá al cerrar la página.'}
}
const hoy=new Date();
const inicio=()=>hoy.getFullYear()===2027?new Date(2027,hoy.getMonth(),hoy.getDate()):new Date(2027,0,1);
let sel=inicio();
const key=d=>[d.getFullYear(),d.getMonth()+1,d.getDate()].join('-');
const el=(t,txt,c)=>{const n=document.createElement(t);n.textContent=txt||'';if(c)n.className=c;return n};
const aviso=t=>$('aviso').textContent=t;
async function conectar(){
  aviso('Conectando…');
  const espera=setTimeout(()=>usarLocal('No se pudo conectar con el calendario compartido.'),10000);
  try{db=window.claude?await claude.use('db'):null}catch(e){db=null}
  if(!db){clearTimeout(espera);usarLocal('El calendario compartido no está disponible acá.');return}
  db.collection('eventos').onSnapshot(q=>{
    clearTimeout(espera);local=false;ev={};
    q.docs.forEach(doc=>{const e=doc.data();(ev[e.f]=ev[e.f]||[]).push({...e,id:doc.id})});
    Object.values(ev).forEach(l=>l.sort((a,b)=>String(a.h).localeCompare(String(b.h))));
    listo=true;aviso('Calendario compartido: los cambios los ven todos.');pintar();
  },()=>{clearTimeout(espera);usarLocal('Se cortó la conexión.')});
}
function pintar(){
  const y=sel.getFullYear(),m=sel.getMonth();
  $('mes').textContent=sel.toLocaleDateString('es',{month:'long'})+' '+y;
  const cal=$('cal');cal.textContent='';
  ['Lun','Mar','Mié','Jue','Vie','Sáb','Dom'].forEach(d=>cal.append(el('div',d,'dow')));
  const ini=(new Date(y,m,1).getDay()+6)%7;
  const total=Math.ceil((ini+new Date(y,m+1,0).getDate())/7)*7;
  for(let i=0;i<total;i++){
    const d=new Date(y,m,i-ini+1),k=key(d),list=ev[k]||[];
    const b=el('button','','day'+(d.getMonth()!==m?' out':'')+(k===key(hoy)?' today':'')+(k===key(sel)?' sel':''));
    b.setAttribute('aria-label',d.toLocaleDateString('es',{dateStyle:'full'})+', eventos: '+list.length);
    b.append(el('b',d.getDate()));
    list.slice(0,2).forEach(e=>{const t=el('div',e.t,'tag');t.style.borderColor=e.c;b.append(t)});
    if(list.length>2)b.append(el('small','+'+(list.length-2)));
    b.disabled=d.getFullYear()!==2027;
    b.onclick=()=>{sel=d;pintar()};
    cal.append(b);
  }
  $('prev').disabled=m===0;$('next').disabled=m===11;
  $('fecha').textContent=sel.toLocaleDateString('es',{weekday:'long',day:'numeric',month:'long'});
  const ul=$('lista');ul.textContent='';
  const k=key(sel);
  (ev[k]||[]).forEach((e,i)=>{
    const li=el('li');li.style.borderColor=e.c;
    const x=el('button','Borrar');
    x.onclick=async()=>{if(local){ev[k].splice(i,1);guardarLocal();pintar();return}try{await db.doc('eventos/'+e.id).delete()}catch(err){aviso('No tenés permiso para borrar o falló la conexión.')}};
    li.append(el('span',(e.h?e.h+'  ':'')+e.t),x);ul.append(li);
  });
  if(!ul.children.length)ul.append(el('p','No hay eventos este día. Agregá uno abajo.'));
}
const mover=n=>{sel=new Date(sel.getFullYear(),sel.getMonth()+n,1);pintar()};
$('prev').onclick=()=>mover(-1);
$('next').onclick=()=>mover(1);
$('hoy').onclick=()=>{sel=inicio();pintar()};
const agregar=async()=>{
  const t=$('titulo').value.trim();if(!t){aviso('Escribí el nombre del evento.');$('titulo').focus();return}
  if(local){
    const k=key(sel);(ev[k]=ev[k]||[]).push({t,h:$('hora').value,c:$('color').value});
    $('titulo').value='';$('hora').value='';guardarLocal();pintar();return;
  }
  if(!listo){aviso('Todavía conectando, probá en unos segundos.');return}
  const id=Date.now().toString(36)+Math.random().toString(36).slice(2,8);
  try{
    await db.doc('eventos/'+id).set({f:key(sel),t,h:$('hora').value,c:$('color').value});
    $('titulo').value='';$('hora').value='';
  }catch(err){aviso('No se pudo guardar: pedile al dueño permiso para colaborar.')}
};
$('add').onclick=agregar;
$('form').onsubmit=e=>e.preventDefault();
$('titulo').onkeydown=e=>{if(e.key==='Enter'){e.preventDefault();agregar()}};
const esc=t=>String(t).replace(/[&<>"']/g,c=>'&#'+c.charCodeAt(0)+';');
$('exp').onclick=async()=>{
  const filas=Object.keys(ev).flatMap(k=>{const [y,m,d]=k.split('-').map(Number);return ev[k].map(e=>({n:new Date(y,m-1,d),e}))})
    .sort((a,b)=>a.n-b.n||String(a.e.h).localeCompare(String(b.e.h)));
  if(!filas.length){aviso('Todavía no hay eventos para exportar.');return}
  const data='<!doctype html><meta charset="utf-8"><meta name="viewport" content="width=device-width"><title>Calendario 2027</title><body style="font-family:sans-serif;max-width:700px;margin:auto;padding:16px"><h1>Calendario 2027</h1><table border="1" cellpadding="8" style="border-collapse:collapse;width:100%"><tr><th>Fecha</th><th>Hora</th><th>Evento</th></tr>'
    +filas.map(f=>'<tr><td>'+f.n.toLocaleDateString('es')+'</td><td>'+esc(f.e.h||'')+'</td><td>'+esc(f.e.t)+'</td></tr>').join('')+'</table>';
  const filename='calendario-2027.html';
  try{
    const dl=window.claude?await claude.use('downloads'):null;
    if(dl){await dl.save({filename,data})}
    else if(!window.claude){const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([data],{type:'text/html'}));a.download=filename;a.click()}
    else aviso('La descarga no está disponible en esta vista.');
  }catch(e){aviso('No se completó la descarga.')}
};
pintar();
conectar();
</script>
</body>
</html>
