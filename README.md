<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PandaSushi Noir</title>
<meta name="description" content="Эксклюзивные суши в стиле нуар. Караганда. Доставка и самовывоз.">
<link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>🐼</text></svg>">

<!-- Meta Pixel -->
<script>
!function(f,b,e,v,n,t,s){if(f.fbq)return;n=f.fbq=function(){n.callMethod?n.callMethod.apply(n,arguments):n.queue.push(arguments)};
if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';n.queue=[];
t=b.createElement(e);t.async=!0;t.src=v;s=b.getElementsByTagName(e)[0];s.parentNode.insertBefore(t,s)}(window, document,'script',
'https://connect.facebook.net/en_US/fbevents.js');
fbq('init', '1442238696843587');
fbq('track', 'PageView');
</script>
<noscript><img height="1" width="1" style="display:none" src="https://www.facebook.com/tr?id=1442238696843587&ev=PageView&noscript=1"/></noscript>

<style>
:root {
  --bg: #0a0a0a;
  --fg: #f5f5f5;
  --accent: #25D366;
  --accent-dark: #128C7E;
  --card: #1a1a1a;
  --border: #444;
  --glow: rgba(0, 255, 255, 0.2);
}
*{box-sizing:border-box;margin:0;padding:0;}
body {
  background:#0a0a0a;
  color:var(--fg);
  font-family:'Segoe UI', system-ui, sans-serif;
  line-height:1.6;
  text-align:center;
  min-height:100vh;
  display:flex;
  flex-direction:column;
  align-items:center;
  padding:20px;
  overflow:hidden;
}
canvas#bgCanvas{
  position:fixed;
  top:0; left:0;
  width:100%;
  height:100%;
  z-index:-1;
}
.container { max-width:800px; width:100%; z-index:1; position:relative; }
.logo {
  width:100px; height:100px; margin:30px auto;
  border-radius:50%;
  background-image:url('https://i.ibb.co/k0mQ0pD/pandasushi-logo.png');
  background-size:cover; background-position:center;
  box-shadow:0 0 25px rgba(0,255,255,0.5);
  animation: float 6s ease-in-out infinite, fadeIn 1s ease;
}
@keyframes float {0%,100%{transform:translateY(0);}50%{transform:translateY(-12px);}}
@keyframes fadeIn {from{opacity:0;transform:scale(0.8);}to{opacity:1;transform:scale(1);}}
h1 {font-size:28px;font-weight:800;margin:10px 0;
background: linear-gradient(90deg,#fff,#aaa);
-webkit-background-clip:text;background-clip:text;color:transparent;
text-shadow:0 0 15px var(--glow);}
.subtitle {font-size:18px;opacity:0.9;margin:8px 0 24px;max-width:90%;}
.btn-group {display:flex;flex-wrap:wrap;justify-content:center;gap:12px;margin:20px 0;}
.btn {display:inline-flex;align-items:center;gap:8px;padding:14px 28px;
background: linear-gradient(135deg,var(--accent),var(--accent-dark));
color:white;text-decoration:none;border:none;border-radius:50px;font-weight:bold;font-size:17px;
box-shadow:0 4px 15px rgba(0,0,0,0.4);transition:all 0.3s ease;cursor:pointer;animation:pulse 3s infinite;}
.btn:hover {transform:translateY(-3px) scale(1.02);box-shadow:0 8px 25px rgba(37,211,102,0.6);}
.btn:active {transform:translateY(0);}
@keyframes pulse {0%,100%{box-shadow:0 0 0 0 rgba(37,211,102,0.4);}50%{box-shadow:0 0 0 10px rgba(37,211,102,0);}}
.info {margin:15px 0;font-size:16px;}
.hours {margin-top:8px;font-size:15px;color:#aaa;}
.hours.active {color:#ffcc00;}
.address {margin:25px 0 10px;font-size:16px;color:#ddd;}
.map {width:100%;height:200px;border-radius:12px;border:none;margin:10px 0;box-shadow:0 4px 12px rgba(0,0,0,0.3);}
.admin-trigger {position:fixed;bottom:15px;right:15px;width:42px;height:42px;background:rgba(37,211,102,0.15);border:2px solid var(--accent);border-radius:50%;display:flex;align-items:center;justify-content:center;color:var(--accent);font-weight:bold;font-size:16px;cursor:pointer;transition:all 0.2s;}
.admin-trigger:hover {transform:scale(1.1);}
.admin-panel {position:fixed;bottom:0;left:0;right:0;background:var(--card);border-top:1px solid var(--border);padding:20px;max-height:55vh;overflow-y:auto;display:none;z-index:1000;animation:slideUp 0.3s ease;}
@keyframes slideUp {from{transform:translateY(100%);}to{transform:translateY(0);}}
.stats{text-align:center;margin-bottom:15px;color:#aaa;}
.stats strong{color:var(--accent);}
table{width:100%;border-collapse:collapse;margin-top:10px;}
th,td{padding:10px;text-align:left;border-bottom:1px solid var(--border);}
th{background:rgba(255,255,255,0.05);font-weight:600;}
.actions button{padding:5px 12px;margin-right:6px;background:#333;border:none;border-radius:6px;color:white;cursor:pointer;font-size:13px;}
.actions button:hover{background:#444;}
.actions button.confirmed{background:var(--accent-dark);cursor:default;}
@media (max-width:600px){.logo{width:80px;height:80px;}h1{font-size:24px;}.btn{padding:12px 24px;font-size:16px;}.map{height:160px;}}
</style>
</head>
<body>
<canvas id="bgCanvas"></canvas>
<div class="container">
  <div class="logo" role="img" aria-label="Логотип PandaSushi Noir"></div>
  <h1>PandaSushi Noir</h1>
  <p class="subtitle">Эксклюзивные суши в тёмном стиле. Свежесть. Вкус. Элегантность.</p>

  <div class="btn-group">
    <a id="whatsappBtn" class="btn" href="#" target="_blank" rel="noopener">WhatsApp & Звонок</a>
    <a class="btn" href="tel:+77475110909" style="background: linear-gradient(135deg,#333,#111);">Позвонить</a>
  </div>

  <div class="info">
    <p class="hours" id="hours">🕘 Работаем ежедневно с 10:00 до 00:00 (Караганда)</p>
  </div>

  <div class="address">📍 г. Караганда, ул. Строителей 28/5, блок А</div>

  <iframe src="https://2gis.kz/karaganda/center/73.128266,49.794335/zoom/17" width="100%" height="200" frameborder="0" class="map" allowfullscreen aria-label="Карта 2GIS: Караганда, ул. Строителей 28/5"></iframe>

  <div class="admin-trigger" onclick="toggleAdmin()">A</div>

  <div class="admin-panel" id="adminPanel">
    <div class="stats">Сегодня подтверждено: <strong id="todayCount">0</strong> заказов</div>
    <div id="loginForm">
      <input type="password" id="adminPassword" placeholder="Пароль">
      <button onclick="loginAdmin()">Войти</button>
    </div>
    <div id="adminContent" style="display:none;">
      <table>
        <thead><tr><th>Order ID</th><th>Время</th><th>Статус</th><th>Действие</th></tr></thead>
        <tbody id="ordersTableBody"></tbody>
      </table>
      <button onclick="exportCSV()" style="margin-top:10px;">Экспорт CSV</button>
    </div>
  </div>
</div>

<script>
/* ===== Particles background ===== */
const canvas=document.getElementById('bgCanvas'); const ctx=canvas.getContext('2d'); let w=canvas.width=window.innerWidth; let h=canvas.height=window.innerHeight;
const particles=[]; const particleCount=80;
function random(min,max){return Math.random()*(max-min)+min;}
for(let i=0;i<particleCount;i++){particles.push({x:random(0,w),y:random(0,h),vx:random(-0.3,0.3),vy:random(-0.3,0.3),r:random(1,3)})}
function animate(){ctx.clearRect(0,0,w,h); for(let p of particles){p.x+=p.vx; p.y+=p.vy; if(p.x<0||p.x>w)p.vx*=-1;if(p.y<0||p.y>h)p.vy*=-1; ctx.beginPath(); ctx.arc(p.x,p.y,p.r,0,Math.PI*2); ctx.fillStyle='rgba(37,211,102,0.5)'; ctx.fill();} requestAnimationFrame(animate);}
animate(); window.addEventListener('resize',()=>{w=canvas.width=window.innerWidth; h=canvas.height=window.innerHeight;});

/* ===== Admin & Orders ===== */
const WHATSAPP_NUMBER='77475110909';
const ADMIN_PASSWORD='bekbot';
let orders=JSON.parse(localStorage.getItem('panda_orders')||'[]');
orders=orders.filter(o=>new Date(o.isoTime)>Date.now()-30*24*60*60*1000);
localStorage.setItem('panda_orders',JSON.stringify(orders));

document.getElementById('whatsappBtn').addEventListener('click',function(e){
  e.preventDefault();
  const orderID='ORD-'+Math.random().toString(36).substr(2,9).toUpperCase();
  const now=new Date(); const timestamp=now.toLocaleString('ru-RU',{timeZone:'Asia/Almaty'});
  const isoTime=now.toISOString();
  const message=`Здравствуйте! Хочу заказать суши 🍣\nOrder ID: ${orderID}\nВремя: ${timestamp}`;
  const url=`https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(message)}`;
  this.href=url;
  orders.push({id:orderID,time:timestamp,isoTime,confirmed:false});
  localStorage.setItem('panda_orders',JSON.stringify(orders));
  fbq('track','InitiateCheckout',{value:0,currency:'KZT',order_id:orderID});
});

const hoursEl=document.getElementById('hours'); const hour=new Date().getHours(); if(hour>=23) hoursEl.classList.add('active');
function toggleAdmin(){const p=document.getElementById('adminPanel');p.style.display=p.style.display==='block'?'none':'block';}
function loginAdmin(){const pw=document.getElementById('adminPassword').value;if(pw===ADMIN_PASSWORD){document.getElementById('loginForm').style.display='none';document.getElementById('adminContent').style.display='block';renderOrders();}else{alert('Неверный пароль');}}
function renderOrders(){const today=new Date().toDateString();let confirmedToday=0;const tbody=document.getElementById('ordersTableBody');tbody.innerHTML='';orders.forEach((o,i)=>{if(new Date(o.isoTime).toDateString()===today&&o.confirmed){confirmedToday++;}const tr=document.createElement('tr');tr.innerHTML=`<td>${o.id}</td><td>${o.time}</td><td>${o.confirmed?'✅ Подтверждён':'⏳ Новый'}</td><td class="actions">${o.confirmed?'<button class="confirmed">✓</button>':`<button onclick="confirmOrder(${i})">Подтвердить</button>`}</td>`;tbody.appendChild(tr);});document.getElementById('todayCount').textContent=confirmedToday;}
function confirmOrder(index){if(orders[index]){orders[index].confirmed=true;localStorage.setItem('panda_orders',JSON.stringify(orders));renderOrders();fbq('track','Purchase',{value:1,currency:'KZT',order_id:orders[index].id});}}
function exportCSV(){let csv='Order ID,Время,Подтверждён\n';orders.forEach(o=>{csv+=`${o.id},${o.time},${o.confirmed?'Да':'Нет'}\n`;});const blob=new Blob([csv],{type:'text/csv'});const url=URL.createObjectURL(blob);const a=document.createElement('a');a.href=url;a.download=`orders-${new Date().toISOString().slice(0,10)}.csv`;a.click();}
document.addEventListener('keydown',e=>{if(e.ctrlKey&&e.altKey&&e.key==='A'){toggleAdmin();}});
</script>
</body>
</html>
