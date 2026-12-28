<!doctype html>
<html lang="es"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>La Cocina de Nadia</title>
<meta name="claude:search" content="Web del restaurante La Cocina de Nadia en Rivas Vaciamadrid, con especialidades, carta con precios, teléfono, correo y dirección. Colores vino y crema.">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0);padding-bottom:env(safe-area-inset-bottom,0);--bg:#fbf8f3;--tx:#2a1715;--vino:#4c1118;--crema:#ead9c4;--ac:#7a1f28}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){color-scheme:dark;--bg:#1d1110;--tx:#f3e8da;--ac:#e8b98a}}
:root[data-theme=dark]{color-scheme:dark;--bg:#1d1110;--tx:#f3e8da;--ac:#e8b98a}
*{box-sizing:border-box}html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--tx);font:17px/1.5 Karla,system-ui,sans-serif}
header{background:var(--vino);color:#f6eadb;padding:48px 20px;text-align:center}
h1,h2,summary{font-family:Kalam,cursive}
h1{font-size:clamp(2.6rem,11vw,4.8rem);line-height:1.1;margin:0 0 8px}
a{color:inherit}
.btn{display:inline-block;margin:6px;padding:12px 20px;border:2px solid #ead9c4;border-radius:40px;text-decoration:none;font-weight:700;cursor:pointer}
.btn.p{background:#ead9c4;color:#4c1118}
main{max-width:680px;margin:auto;padding:20px}
h2{color:var(--ac);font-size:2rem;margin:28px 0 8px}
details{margin:10px 0}
summary{background:var(--vino);color:#f6eadb;padding:10px 16px;font-size:1.4rem;cursor:pointer;border-radius:6px}
ul{list-style:none;padding:0 4px;margin:8px 0}
li{display:flex;align-items:baseline;gap:8px;padding:5px 0}
li i{flex:1;border-bottom:2px dotted color-mix(in srgb,var(--tx) 25%,transparent);min-width:12px}
li b{white-space:nowrap}
footer{background:var(--vino);color:#f6eadb;text-align:center;padding:28px 20px;overflow-wrap:anywhere}
table{width:100%;border-collapse:collapse;margin:8px 0}td,th{padding:6px 4px;text-align:right;white-space:nowrap}td:first-child{text-align:left;white-space:normal}
#rf label{display:block;margin:10px 0}
#rf input{display:block;width:100%;padding:10px;font:inherit;border:1px solid #9a7b6a;border-radius:6px;background:var(--bg);color:var(--tx)}
#rb{border-color:var(--vino)}
#rb[disabled]{opacity:.6;cursor:not-allowed}
</style>
<link href="https://fonts.googleapis.com/css2?family=Kalam:wght@700&family=Karla:wght@400;700&display=swap" rel="stylesheet">
</head><body>
<header>
<h1>La Cocina de Nadia</h1>
<p>Comida casera en Rivas Vaciamadrid</p>
<a class="btn p" href="tel:+34910090054">Llamar al 910 090 054</a>
<a class="btn" href="#carta">Ver la carta</a>
<a class="btn" href="#menu">Menú del día</a>
<a class="btn" href="#reservas">Reservar</a>
</header>
<main>
<h2>Lo más típico de la casa</h2>
<p>Nuestro <strong>cocido</strong>, la <strong>oreja</strong>, las <strong>patatas bravas</strong> y el <strong>salmorejo</strong>. Ven a probarlos.</p>
<p><strong>Cocido por encargo.</strong> Llámanos al <a href="tel:+34910090054">910 090 054</a> para preguntar el precio y reservarlo.</p>
<h2 id="menu">Menú del día: 11,50 €</h2>
<p>El salmorejo está todos los días; los demás platos pueden cambiar. Llama para saber los de hoy.</p>
<h3>Primeros</h3><p>Fabada asturiana<br>Alcachofas con jamón<br>Macarrones con chorizo<br>Salmorejo cordobés</p>
<h3>Segundos</h3><p>Callos a la madrileña<br>Ragout de ternera<br>Filete de pollo a la plancha<br>Lubina con ensalada</p>
<p><strong>Incluye bebida</strong> (vino con casera, copa de cerveza, refresco o agua) <strong>y postre o café.</strong></p>
<h2 id="carta">Carta</h2>
<div id="m"></div>
<h2 id="reservas">Reservas</h2>
<p>La forma más rápida es llamar al <a href="tel:+34910090054">910 090 054</a>. También puedes enviar tu solicitud de reserva directamente desde aquí:</p>
<form id="rf" novalidate>
<label>Nombre<input id="rn" name="Nombre" autocomplete="name" required></label>
<label>Teléfono<input id="rt" name="Teléfono" type="tel" autocomplete="tel" required></label>
<label>Día<input id="rd" name="Día" type="date" required></label>
<label>Hora<input id="rh" name="Hora" type="time" required></label>
<label>Personas<input id="rp" name="Personas" type="number" min="1" value="2" required></label>
<label>Comentarios (alergias, cocido de encargo…)<input id="rc" name="Comentarios"></label>
<p id="ra" role="alert"></p>
<p><button class="btn p" id="rb" type="submit">Enviar reserva</button></p>
</form>
<p>La reserva no está confirmada hasta que te respondamos.</p>
<script>
(function(){
const form=document.getElementById('rf');
const btn=document.getElementById('rb');
const msg=document.getElementById('ra');
const endpoint='https://formsubmit.co/ajax/lacocinadenadiarivas@gmail.com';

form.addEventListener('submit',async function(ev){
  ev.preventDefault();
  const v=id=>document.getElementById(id).value.trim();
  const nombre=v('rn'),tel=v('rt'),d=v('rd'),h=v('rh'),personas=v('rp'),comentarios=v('rc');
  let er='';
  if(!nombre||!tel||!d||!h||!personas){
    er='Rellena nombre, teléfono, día, hora y personas.';
  }else{
    const fecha=new Date(d+'T'+h);
    const w=new Date(d+'T12:00').getDay();
    const cierraMedianoche=(w===5||w===6);
    const abre=(w===6)?'10:00':'08:00';
    if(isNaN(fecha.getTime())||fecha<new Date())er='Elige un día y una hora que no hayan pasado.';
    else if(w===0)er='Los domingos cerramos. Elige otro día.';
    else if(h<abre||(!cierraMedianoche&&h>'23:00'))er='A esa hora estamos cerrados. Mira el horario.';
  }
  msg.textContent=er;
  if(er)return;

  btn.disabled=true;
  btn.textContent='Enviando...';
  try{
    const diaFormateado=d.split('-').reverse().join('/');
    const res=await fetch(endpoint,{
      method:'POST',
      headers:{'Content-Type':'application/json','Accept':'application/json'},
      body:JSON.stringify({
        _subject:`Reserva ${diaFormateado} ${h} - ${nombre}`,
        _template:'table',
        Nombre:nombre,
        Teléfono:tel,
        Día:diaFormateado,
        Hora:h,
        Personas:personas,
        Comentarios:comentarios||'Sin comentarios'
      })
    });
    const data=await res.json();
    if(!res.ok||data.success==='false')throw new Error('Error en el envío');
    msg.textContent='Solicitud enviada. Te responderemos para confirmar la reserva.';
    form.reset();
    document.getElementById('rp').value='2';
  }catch(e){
    msg.textContent='No se pudo enviar la reserva ahora. Llama al 910 090 054 o inténtalo de nuevo.';
  }finally{
    btn.disabled=false;
    btn.textContent='Enviar reserva';
  }
});
})();
</script>
<h2>Horario</h2>
<ul><li><span>Lunes a jueves</span><i></i><b>8:00 a 23:00</b></li><li><span>Viernes</span><i></i><b>8:00 a 00:00</b></li><li><span>Sábado</span><i></i><b>10:00 a 00:00</b></li><li><span>Domingo</span><i></i><b>Cerrado</b></li></ul>
<h2>Dónde estamos</h2>
<p>C/ Antonio Muñoz Molina, 1, Local 7 (esquina con Pablo Iglesias)<br>28521 Rivas Vaciamadrid (Madrid)</p>
<p><a href="https://www.google.com/maps/search/?api=1&query=Calle+Antonio+Mu%C3%B1oz+Molina+1+28521+Rivas-Vaciamadrid" target="_blank" rel="noopener">Abrir en Google Maps</a></p>
</main>
<footer>
<p><a href="tel:+34910090054">910 090 054</a><br><a href="mailto:lacocinadenadiarivas@gmail.com">lacocinadenadiarivas@gmail.com</a></p>
</footer>
<script>
const C={
"Raciones":"Parrillada de verduras (2 personas):11|Lacón a la gallega:10|Pincho moruno (2 piezas y patatas fritas):6,50|Oreja plancha:10|Alitas fritas (8 piezas):12|Tiras de pollo a la romana con ali-oli:12|Mollejas de cordero:15|Chorizo a la sidra:10|Tortilla de patatas:11|Croquetas de jamón (8 piezas):12|Ensaladilla rusa:8|Sepia a la plancha:12|Chipirones plancha con ensalada de tomate:17|Chopitos:12|Calamares a la andaluza:11,50|Boquerones en vinagre:10|Gambón a la plancha:20|Pulpo a la gallega o braseado:20|Setas rebozadas, con ali-oli o plancha con jamón:10|Jamón serrano:10|Jamón ibérico:20|Tabla de ibéricos:20|Queso manchego:9|Queso en aceite:13|Patatas (mixtas, bravas, ali-oli o a la abuela):6,50|Huevos rotos con jamón:12|Huevos rotos con morcilla:12",
"Tostas":"Jamón con tomate:3,50|Jamón con tomate y aguacate:5|Salmón con Philadelphia y aguacate:7|Bonito y tomate:3,50|Solomillo con cebolla caramelizada y queso de cabra:8|Quesadillas de jamón y queso:5",
"Sandwiches":"Mixto:4|Mixto vegetal:5|Mixto con huevo:4",
"Bocadillos":"Tortilla de patata:4|Tortilla francesa:4|Beicon:4,50|Panceta:4,50|Lomo:4,50|Jamón serrano:4,50|Jamón ibérico con tomate:7|Jamón york y queso:4,50|Calamares:5|Chorizo frito:4|Lacón:4,50|Oreja:4,50|Queso manchego:4,50|Queso en aceite:6|Morcilla:4,50|Atún con pimientos:4,50|Pollo:6|Pepito de ternera:6|Boquerones en vinagre:4,50|Embutido:4,50|Embutido ibérico:6,50|Pincho de tortilla:2,50",
"Ensaladas":"Mixta para 2 personas:10|Mixta para 1 persona:5|Jamón con tomate:11|Ventresca, pimientos y tomate:14",
"Platos combinados":"Filete de ternera con huevo, patatas y ensalada:8|Lomo con huevo, patatas y ensalada:7,50|Beicon con huevo, patatas y ensalada:8|Panceta con huevo, patatas y ensalada:7,50|Chorizo con huevo, patatas y ensalada:7,50|Huevos con patatas:6",
"Carnes":"Chuletón de buey:25|Entrecot de cebón (400 g):20|Chuletas de cordero lechal:19|Parrillada de carne (chorizo, panceta, chuleta de aguja y morcilla):26|Cachopo de pollo:18,50|Cachopo de ternera:20|Escalope de pollo:8,50|Escalope de ternera:8,50",
"Pescados":"Lubina a la plancha con ensalada:19|Lomo de bacalao con costras de ali-oli:22|Merluza a la marinera o plancha:20",
"Hamburguesas":"Hamburguesa de la casa (lechuga, tomate, queso y beicon):6,80",
"Cervezas y bebidas":"Tercio Mahou:2,60|Alhambra 1925:2,70|Estrella Galicia:2,80|Tercio Coronita:3|Copa:2,50|Jarra de cerveza 1/2 litro:3,50|Refrescos:2,60|Tinto de verano:3",
"Vinos":"Protos:—:18|Cune:—:17|Rioja de la casa:2,50:12|Ribera de la casa:2,50:12|Rueda:2,50:12|Alma:2,60:13"};
const e=p=>p&&p!=='—'?p+' €':p||'Consultar';
document.getElementById('m').innerHTML=Object.entries(C).map(([t,s],n)=>{const r=s.split('|').map(x=>x.split(':'));const body=t==='Vinos'?`<table><tr><th></th><th>Copa</th><th>Botella</th></tr>${r.map(([a,c,b])=>`<tr><td>${a}</td><td>${e(c)}</td><td>${e(b)}</td></tr>`).join('')}</table>`:`<ul>${r.map(([a,p])=>`<li><span>${a}</span><i></i><b>${e(p)}</b></li>`).join('')}</ul>`;return`<details${n?'':' open'}><summary>${t}</summary>${body}</details>`}).join('');
</script>
</body></html>
