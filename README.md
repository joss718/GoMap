<!DOCTYPE html>

<html lang="fr">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">

<meta name="theme-color" content="#080d18">

<title>GoMap — Le GPS collectif</title>

<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">

<style>

:root{--blue:#3985ff;--bg:#080d18;--panel:#101a2b;--muted:#91a0b8}

*{box-sizing:border-box}

html,body{height:100%;margin:0}

body{background:var(--bg);color:#fff;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Arial,sans-serif;overflow:hidden}

#map{position:absolute;inset:0;background:#17283a;z-index:0}

.leaflet-control-attribution{font-size:9px!important}

.leaflet-control-zoom{display:none}

.top{position:absolute;z-index:500;top:calc(env(safe-area-inset-top) + 12px);left:16px;right:16px;display:flex;align-items:center;justify-content:space-between;pointer-events:none}

.brand,.avatar{pointer-events:auto}

.brand{display:flex;align-items:center;gap:10px;background:#0b1424ed;border:1px solid #293951;border-radius:18px;padding:10px 14px;box-shadow:0 8px 25px #0005}

.logo{width:34px;height:34px;border-radius:12px;background:linear-gradient(145deg,#56a0ff,#1762e6);display:grid;place-items:center;font-size:19px}

.word{font-size:21px;font-weight:800;letter-spacing:-.7px}.word span{color:#5a9cff}

.tag{font-size:9px;letter-spacing:1.6px;color:#aab8cc;margin-top:2px}

.avatar{width:43px;height:43px;border-radius:50%;border:2px solid #fff;background:#1a2c46;display:grid;place-items:center;font-size:13px;font-weight:700;box-shadow:0 5px 18px #0006}

.search{position:absolute;z-index:500;top:calc(env(safe-area-inset-top) + 78px);left:16px;right:16px;background:#0b1424ed;border:1px solid #293951;border-radius:15px;padding:14px 16px;display:flex;align-items:center;gap:12px;box-shadow:0 8px 25px #0004}

.search .glass{font-size:19px;color:#72aaff}.search span:last-child{font-size:14px;color:#dce6f5}

.map-actions{position:absolute;z-index:500;right:16px;bottom:310px;display:flex;flex-direction:column;gap:10px}

.map-btn{width:46px;height:46px;border:1px solid #34445d;border-radius:15px;background:#0b1424ed;color:white;font-size:20px;box-shadow:0 5px 18px #0005}

.sheet{position:absolute;z-index:500;left:0;right:0;bottom:0;padding:10px 18px calc(env(safe-area-inset-bottom) + 82px);background:linear-gradient(180deg,#101a2bf2,#0b1424);border-top:1px solid #30415b;border-radius:26px 26px 0 0;box-shadow:0 -12px 40px #0005}

.handle{width:38px;height:4px;background:#53647d;border-radius:9px;margin:0 auto 15px}

.row{display:flex;align-items:center;justify-content:space-between}

.eyebrow{font-size:11px;color:#8ea2bf;letter-spacing:1.3px;text-transform:uppercase}

h1{font-size:22px;letter-spacing:-.5px;margin:5px 0 14px}

.count{font-size:12px;color:#b9c7da;background:#1b2b42;padding:7px 10px;border-radius:20px}

.people{display:flex;align-items:center;gap:12px;margin:5px 0 17px}

.person{display:flex;align-items:center;gap:7px;font-size:12px;color:#d5dfed}

.dot{width:10px;height:10px;border-radius:50%;background:#4b98ff;box-shadow:0 0 0 4px #3985ff22}

.dot.green{background:#26d6a0;box-shadow:0 0 0 4px #26d6a022}

.dot.orange{background:#ffb84a;box-shadow:0 0 0 4px #ffb84a22}

.actions{display:grid;grid-template-columns:1fr 1fr;gap:10px}

button.action{border:0;border-radius:14px;padding:15px 8px;font-size:13px;font-weight:700;color:white;background:linear-gradient(135deg,#398cff,#1763e6)}

button.secondary{background:#1b2b42;border:1px solid #34445d}

nav{position:absolute;z-index:600;bottom:0;left:0;right:0;height:calc(68px + env(safe-area-inset-bottom));padding:10px 8px calc(env(safe-area-inset-bottom) + 7px);display:flex;justify-content:space-around;align-items:center;background:#080f1df5;border-top:1px solid #263750}

nav button{background:none;border:0;color:#8294ae;font-size:10px;display:flex;flex-direction:column;align-items:center;gap:4px;min-width:60px}

nav button b{font-size:20px;font-weight:500}

nav button.active{color:#65a3ff}

@media(min-width:700px){.sheet{left:50%;right:auto;width:420px;transform:translateX(-50%);bottom:14px;border-radius:24px;padding-bottom:24px}.map-actions{bottom:330px}nav{display:none}}

</style>

</head>

<body>

<div id="map"></div>

<div class="top">

 <div class="brand"><div class="logo">⌖</div><div><div class="word">Go<span>Map</span></div><div class="tag">LE GPS COLLECTIF</div></div></div>

 <div class="avatar">JC</div>

</div>

<div class="search"><span class="glass">⌕</span><span>Où souhaitez-vous aller ?</span></div>

<div class="map-actions">

 <button class="map-btn" onclick="locate()" aria-label="Ma position">◎</button>

 <button class="map-btn" onclick="zoomIn()" aria-label="Zoom avant">＋</button>

</div>

<section class="sheet">

 <div class="handle"></div>

 <div class="row"><div class="eyebrow">Votre espace de groupe</div><div class="count">● 3 membres</div></div>

 <div class="row"><h1>Sortie entre amis</h1><span style="font-size:20px">👥</span></div>

 <div class="people">

  <div class="person"><i class="dot"></i> Moi</div>

  <div class="person"><i class="dot green"></i> Alex</div>

  <div class="person"><i class="dot orange"></i> Sarah</div>

 </div>

 <div class="actions">

  <button class="action" onclick="createGroup()">＋ Créer un groupe</button>

  <button class="action secondary" onclick="joinGroup()">Rejoindre un groupe</button>

 </div>

</section>

<nav>

 <button class="active"><b>⌖</b>Carte</button>

 <button onclick="createGroup()"><b>♧</b>Groupes</button>

 <button onclick="alert('La navigation sera ajoutée dans la prochaine étape.')"><b>➤</b>Trajet</button>

 <button onclick="alert('Les réglages seront ajoutés prochainement.')"><b>⚙</b>Réglages</button>

</nav>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

<script>

let map,me;

if(window.L){

 map=L.map('map',{zoomControl:false}).setView([48.8566,2.3522],13);

 L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',{maxZoom:19,attribution:'© OpenStreetMap'}).addTo(map);

}

function locate(){

 if(!navigator.geolocation){alert('La géolocalisation n’est pas disponible sur cet appareil.');return}

 navigator.geolocation.getCurrentPosition(p=>{

  const ll=[p.coords.latitude,p.coords.longitude];

  if(map){map.setView(ll,16);if(me)map.removeLayer(me);me=L.circleMarker(ll,{radius:9,color:'#fff',weight:3,fillColor:'#3985ff',fillOpacity:1}).addTo(map).bindPopup('Vous êtes ici');}

 },()=>alert('Autorisez la localisation dans les réglages de votre navigateur.'),{enableHighAccuracy:true,timeout:10000});

}

function zoomIn(){if(map)map.zoomIn()}

function createGroup(){const n=prompt('Nom de ton groupe ?');if(n)alert('Le groupe « '+n+' » sera configuré dans la prochaine étape.')}

function joinGroup(){const c=prompt('Code du groupe ?');if(c)alert('Code saisi : '+c+'. La connexion des groupes sera ajoutée dans la prochaine étape.')}

</script>

</body>

</html>
