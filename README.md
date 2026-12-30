<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Rathinam Campus Tour 3D</title>
<style>
:root{--bg:#fbfaf5;--ink:#17352c;--acc:#d9480f;--line:#cfd8cf}
*{box-sizing:border-box}
body{margin:0;overflow:hidden;font:14px/1.45 system-ui,sans-serif;color:var(--ink)}
canvas{display:block;touch-action:none}
.box{position:fixed;background:var(--bg);border:1px solid var(--line);border-radius:10px;padding:10px;z-index:2}
[hidden]{display:none!important}
button,input,select{font:inherit;color:inherit;background:#fff;border:1px solid var(--line);border-radius:6px;padding:6px 9px}
button{cursor:pointer}button.on{background:var(--ink);color:#fff}
:focus-visible{outline:3px solid var(--acc)}
h1,h2{margin:0 0 6px;font:700 19px Georgia,serif}
.row{display:flex;gap:5px;flex-wrap:wrap;margin-top:6px}
#side{top:10px;left:10px;width:280px;max-height:calc(100% - 20px);overflow:auto}
#side input,#side select{width:100%;margin-top:6px}
#list button{display:block;width:100%;text-align:left;margin-top:4px}
#bar{top:10px;right:10px;max-width:calc(100% - 310px)}#bar .row{margin:0}
#info{right:10px;top:70px;width:300px;max-height:65%;overflow:auto}
#info img{width:100%}
#tour{bottom:12px;left:50%;transform:translateX(-50%);width:min(440px,94%);z-index:3}
#map{position:fixed;right:10px;bottom:10px;background:var(--bg);border:1px solid var(--line);border-radius:10px;width:160px;height:160px}
#pad{left:10px;bottom:10px;display:grid;grid-template-columns:repeat(3,48px);gap:4px}
#pad button{height:44px;touch-action:none;user-select:none}
#load{position:fixed;inset:0;display:grid;place-content:center;background:var(--bg);z-index:9;padding:20px;text-align:center}
#toggle{display:none}
@media(max-width:700px){
#side{top:auto;bottom:0;left:0;width:100%;max-height:45%}
#side.min>:not(#toggle){display:none}#side.min{width:auto}
#toggle{display:block}
#bar{left:10px;max-width:none}
#info{left:10px;right:10px;width:auto;top:110px;max-height:38%}
#map{width:100px;height:100px;top:auto;bottom:60px}
#pad{bottom:60px}}
:root{--bg:#ffffffee;--ink:#0f2e3a;--acc:#e8a10c;--line:#d5dee1}
.box{border:0;border-radius:14px;box-shadow:0 8px 28px #0f2e3a33;backdrop-filter:blur(10px)}
button{font-weight:600}button:hover{border-color:var(--ink)}button:disabled{opacity:.4}
#start{background:var(--acc);border-color:var(--acc)}
h1{font:800 21px system-ui,sans-serif}h2{font:700 17px system-ui,sans-serif}
#list{max-height:30vh;overflow:auto}
</style>
</head>
<body>
<div id="load">Loading the campus…</div>

<div class="box min" id="side">
<button id="toggle">☰ Search and routes</button>
<h1>Rathinam Campus Tour</h1>
<small>Eachanari, Coimbatore. Unofficial. Layout follows the campus map. Sizes and heights are estimates.</small>
<input id="q" placeholder="Search places ( / )" aria-label="Search places">
<div class="row" id="cats"></div>
<div id="list"></div>
<h2 style="margin-top:12px">Find a route</h2>
<select id="from" aria-label="Start"></select><select id="to" aria-label="Destination"></select>
<div class="row"><button id="go">Show route</button><button id="clear">Clear route</button></div>
<ol id="steps"></ol>
</div>

<div class="box" id="bar"><div class="row">
<button data-v="aerial">Aerial / Reset</button><button data-v="entrance">Entrance</button><button data-v="walk">Walk</button><button id="start">Start tour</button><button id="night">Night</button>
</div></div>

<div class="box" id="info" hidden></div>
<div class="box" id="tour" hidden></div>
<div class="box" id="pad" hidden><span></span><button data-k="w">▲</button><span></span><button data-k="a">◀</button><button data-k="s">▼</button><button data-k="d">▶</button></div>
<canvas id="map" width="200" height="200" aria-label="Mini-map"></canvas>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<script>
const $=s=>document.querySelector(s);
// DEMO DATA: edit positions, text, photo and event here.
// id, name, category, x, z, width, depth, height, colour, door [x,z,road1,road2], description, facilities, event
const W=(x,y)=>[(x-780)*.3,(y-230)*.6];
// id, name, category, map px, map py, width, depth, height, colour, facilities
const P=[
['gate','Entrance I (Main Gate)','Play',1500,245,3,16,9,0x8a3b2e,'Entry from Pollachi Road'],
['it1','IT Park I (A1)','Work',1430,265,18,14,15,0xd8b9a8,'Nous, C-Tech, Sysram, Flecther, Logi-Max and VWR companies, Lakshya Lab, ATM centre'],
['it2','IT Park II (A2)','Work',1400,203,14,9,13,0xd8b9a8,'NRI hostel and girls hostel nearby'],
['kpm','KPM School (B2)','Learn',1335,250,18,12,10,0xe4e0d6,'KPM Girls Hostel, store, KPM School, KPM Auditorium, KPM football court'],
['arts','Arts Block (A3)','Learn',1295,172,16,14,16,0xd8dde4,'Food court, Arts seminar hall, Kanchana Bakery, Arts library, help desk, Datapage, fees centre, Rathina Vani 90.8 FM'],
['artsc','Arts & Science College (G1)','Learn',1320,112,18,8,14,0xbfd0e0,'Principal office, A.O. office, controller cell, NSS room, server, IT department, CDF lab, Viscom studio, exam office'],
['courts','Arts courts','Play',1352,142,13,13,.5,0xc2571f,'Volleyball and basketball courts, computer lab, power house, information centre, M-Model company, RO plant'],
['girls','Girls Hostel & Chillis','Live',1500,295,11,11,16,0xe4e0d6,'Girls hostel, Chillis girls hostel, Chillis restaurant, Naturals parlour'],
['temple','Temple','Play',1070,122,8,7,6,0xe0c9a0,'Campus temple'],
['cricket','Cricket practice net','Play',960,128,14,7,.5,0x4f9d4f,'Cricket practice'],
['eng','Engineering College (D2)','Learn',1018,146,22,9,14,0xc9786b,'Seminar hall, principal, chairman and admin offices, physics, chemistry and mechanical labs, workshop, RTC office and fees, controller of examinations, Texas Instruments lab'],
['mech','Labs & Library (D3)','Learn',1035,175,13,18,13,0xc9786b,'Machines, electrical, soil, civil, fluid mechanics and ECE labs, staff room, library'],
['admin','Admin Block','Work',930,146,22,9,14,0xe0d3c0,'Chairman, CEO, HR, transport, administrative and accounts offices, marketing, purchase, maintenance, MBA institution, School of Architecture, ARG, Edu-Dharma, RAISE, KnowledgeQ, ATAL incubation'],
['lt','L&T Skill Centre','Work',868,157,11,8,7,0xcfd3d6,'Skill training'],
['h2','Hostel H2','Live',748,205,14,7,12,0xd9c3b0,'Hostel Zone I'],
['h3','Hostel H3','Live',794,227,14,7,12,0xd9c3b0,'Hostel Zone I'],
['h4','Hostel H4','Live',843,248,14,7,12,0xd9c3b0,'Hostel Zone I'],
['h5','Hostel H5','Live',896,270,14,7,12,0xd9c3b0,'Hostel Zone I'],
['ware','Warehouse (I1)','Work',765,345,34,22,9,0xd9d9d9,'Warehouse and hall'],
['sez','SEZ IT Park (A4)','Work',945,335,28,24,11,0xe8e4da,'Special Economic Zone offices'],
['homes','Rathinam Housing','Live',570,222,6,6,4,0xd9a066,'Rathinam Shelters and housing'],
['school','International School (B1)','Learn',245,203,18,18,14,0xe8c9a0,'RIPS principal and A.O. offices, sports hostel (ICICI), football and basketball grounds, tennis court'],
['pool','Swimming pool','Play',170,265,12,9,.5,0x3fb6e8,'Swimming pool'],
['boys','Boys Hostel (F1)','Live',130,135,13,9,9,0xbfd0e0,'Boys hostel, ICICI skill centre'],
['icici','ICICI Skill Academy (F2)','Work',84,128,8,9,10,0xcfd3d6,'ICICI Skill Training Academy']
].map(([id,name,cat,px,py,w,d,h,col,fac])=>{const[x,z]=W(px,py);return{id,name,cat,x,z,w,d,h,col,fac,desc:name+' on the Rathinam Techzone campus.',photo:''}});
const by=id=>P.find(p=>p.id===id);
const N={},R0={k1:[1470,250],k2:[1300,232],k3:[1240,140],k4:[1095,134],k5:[1068,195],k6:[985,285],k7:[900,375],k8:[850,395],k9:[725,335],k10:[690,255],k11:[690,128],k12:[465,126],k13:[432,260],k14:[300,250],k15:[150,145],g3:[1140,555]};
for(const k in R0)N[k]=W(...R0[k]);
const E='k1-k2 k2-k3 k3-k4 k4-k5 k5-k6 k6-k7 k7-k8 k8-k9 k9-k10 k10-k11 k11-k4 k11-k12 k12-k13 k13-k9 k13-k14 k14-k15 k15-k12 k8-g3'.split(' ').map(s=>s.split('-'));
// each door is the closest point on a road
P.forEach(p=>{let best=1e9;for(const[a,b]of E){const[ax,az]=N[a],[bx,bz]=N[b],t=Math.max(0,Math.min(1,((p.x-ax)*(bx-ax)+(p.z-az)*(bz-az))/((bx-ax)**2+(bz-az)**2))),x=ax+t*(bx-ax),z=az+t*(bz-az),d=Math.hypot(p.x-x,p.z-z);if(d<best){best=d;p.door=[x,z,a,b]}}});
const TOUR=[['gate','Enter from Pollachi Road.'],['it1','IT companies work right beside the colleges.'],['arts','The Arts Block, with the food court and library.'],['artsc','The College of Arts & Science.'],['eng','The College of Engineering & Technology.'],['admin','The main administrative offices.'],['h3','Student hostels in Zone I.'],['sez','The SEZ IT Park.'],['school','The International School campus.'],['icici','The ICICI Skill Academy at the far end.']];

function init(){
const R=new THREE.WebGLRenderer({antialias:true});
R.setPixelRatio(Math.min(devicePixelRatio,1.5));R.setSize(innerWidth,innerHeight);document.body.prepend(R.domElement);
const S=new THREE.Scene(),C=new THREE.PerspectiveCamera(55,innerWidth/innerHeight,.5,1500);
const O=new THREE.OrbitControls(C,R.domElement);O.enableDamping=true;O.maxPolarAngle=1.5;O.minDistance=15;O.maxDistance=600;O.screenSpacePanning=false;
S.background=new THREE.Color(0xd3ab92);S.fog=new THREE.Fog(0xd3ab92,450,1000);
const hemi=new THREE.HemisphereLight(0xffffff,0x6b7f55,.8),sun=new THREE.DirectionalLight(0xfff1d6,.7);sun.position.set(60,120,40);S.add(hemi,sun);
const mat=c=>new THREE.MeshLambertMaterial({color:c});
const add=(g,m,x,y,z)=>{const o=new THREE.Mesh(g,m);o.position.set(x,y,z);S.add(o);return o};
const box=(w,h,d,m,x,y,z)=>add(new THREE.BoxGeometry(w,h,d),m,x,y,z);
box(600,1,600,mat(0x8a5c40),0,-.6,0);
const road=mat(0x6f7478);
const strip=(p,q,w,m,y)=>{const dx=q[0]-p[0],dz=q[1]-p[1];box(w,.3,Math.hypot(dx,dz)+w/2,m,(p[0]+q[0])/2,y,(p[1]+q[1])/2).rotation.y=Math.atan2(dx,dz)};
E.forEach(([a,b])=>strip(N[a],N[b],6,road,0));
P.forEach(p=>strip([p.x,p.z],p.door,2.5,mat(0xd8ccb0),-.02));
const glass=new THREE.MeshLambertMaterial({color:0x35505e,emissive:0x000000}),pick=[];
const label=(text,tint)=>{const c=document.createElement('canvas');c.width=512;c.height=64;const g=c.getContext('2d');g.font='600 32px system-ui,sans-serif';g.textAlign='center';const w=Math.min(500,g.measureText(text).width+36);g.fillStyle='#fff';g.fillRect(256-w/2,4,w,52);g.fillStyle=tint;g.fillRect(256-w/2,50,w,8);g.fillStyle='#0f2e3a';g.fillText(text,256,40);const s=new THREE.Sprite(new THREE.SpriteMaterial({map:new THREE.CanvasTexture(c),depthTest:false,sizeAttenuation:false}));s.scale.set(.32,.04,1);s.userData.px=w;return s};
const walls=[];
const tex=(w,h,lit)=>{const c=document.createElement('canvas');c.width=c.height=64;const g=c.getContext('2d');g.fillStyle=lit?'#000':w;g.fillRect(0,0,64,64);g.fillStyle=lit?'#ffcf6b':h;g.fillRect(12,14,40,36);if(!lit){g.fillStyle='#ffffff55';g.fillRect(31,14,3,36);g.fillRect(12,14,40,4)}const t=new THREE.CanvasTexture(c);t.wrapS=t.wrapT=THREE.RepeatWrapping;return t};
const day=tex('#'+'f2ede3','#2f4f63'),lit=tex('','',true);
function dress(p){
 for(const[len,x,z,r]of[[p.w,0,p.d/2+.05,0],[p.w,0,-p.d/2-.05,Math.PI],[p.d,p.w/2+.05,0,Math.PI/2],[p.d,-p.w/2-.05,0,-Math.PI/2]]){
  const a=day.clone(),b=lit.clone();for(const t of[a,b]){t.repeat.set(Math.round(len/3.5),Math.round(p.h/3.5));t.needsUpdate=true}
  const m=new THREE.MeshLambertMaterial({map:a,color:new THREE.Color(p.col).lerp(new THREE.Color(0xffffff),.35),emissive:0,emissiveMap:b});walls.push(m);
  add(new THREE.PlaneGeometry(len,p.h),m,p.x+x,p.h/2,p.z+z).rotation.y=r}
 const trim=mat(0xf4f1ea);for(const i of[-1,1]){box(p.w+.8,.9,.6,trim,p.x,p.h+.4,p.z+i*p.d/2);box(.6,.9,p.d+.8,trim,p.x+i*p.w/2,p.h+.4,p.z)}
 box(4,2,3,mat(0x9aa4a8),p.x-p.w/4,p.h+1,p.z);box(6,.4,3,mat(p.col),p.x,3.6,p.z-p.d/2-1.5);box(3,3,.2,mat(0x17323f),p.x,1.5,p.z-p.d/2-.15);
}
const tags=[],TINT={Learn:'#1f7a5a',Work:'#c2630f',Live:'#2563a8',Play:'#8b3f96'};
P.forEach(p=>{
 let m;
 if(p.id==='gate'){[-7,7].forEach(i=>box(3,9,2,mat(p.col),p.x,4.5,p.z+i));m=box(3,2,16,mat(p.col),p.x,9,p.z)}
 else if(p.id==='chill'){m=add(new THREE.CylinderGeometry(9,9,.6,32),mat(p.col),p.x,.3,p.z);add(new THREE.TorusGeometry(6,.6,8,32),mat(0xfbfaf5),p.x,.9,p.z).rotation.x=Math.PI/2}
 else m=box(p.w,p.h,p.d,mat(p.col),p.x,p.h/2,p.z);
 if(p.h>3&&p.id!=='gate')dress(p);
 const s=label(p.name,TINT[p.cat]);s.position.set(p.x,Math.max(p.h,6)+5,p.z);S.add(s);tags.push([p,s]);
 m.userData.id=s.userData.id=p.id;pick.push(m,s);p.mesh=m;
});
const line3=(pts,w,c,y)=>pts.slice(1).forEach((q,i)=>strip(W(...pts[i]),W(...q),w,mat(c),y));
line3([[1190,500],[1600,170]],12,0x4a4d52,.05);line3([[0,190],[560,0]],10,0x4a4d52,.05);
line3([[0,178],[330,118],[1100,112],[1560,52]],3,0x6b5a4a,.02);
for(let x=480;x<=672;x+=32)for(let y=150;y<=290;y+=23){if(x===576)continue;const[a,b]=W(x,y);box(6,4,7,mat(0xf0e6d2),a,2,b);box(6.6,.8,7.6,mat(0xa8543a),a,4.3,b)}
const trunk=new THREE.CylinderGeometry(.4,.5,3),leaf=new THREE.SphereGeometry(2,8,6),tm=mat(0x7a5533),lm=mat(0x3f7d45);

for(let n=0,r=7;n<450;n++){r=(r*16807)%2147483647;const x=r%470-235;r=(r*16807)%2147483647;const z=r%290-85;
 const road=E.some(([a,b])=>{const[ax,az]=N[a],[bx,bz]=N[b],t=Math.max(0,Math.min(1,((x-ax)*(bx-ax)+(z-az)*(bz-az))/((bx-ax)**2+(bz-az)**2)));return Math.hypot(x-ax-t*(bx-ax),z-az-t*(bz-az))<7});
 if(road||P.some(p=>Math.abs(x-p.x)<p.w/2+4&&Math.abs(z-p.z)<p.d/2+4))continue;add(trunk,tm,x,1.5,z);add(leaf,lm,x,4,z)}

let fly=null,walk=false,yaw=0,pitch=0,spin=false,step=-1,sel=null,route=null,night=false,cat='All';
const V=(x,y,z)=>new THREE.Vector3(x,y,z);
function go(pos,look){setWalk(false);spin=false;fly={t:0,p0:C.position.clone(),l0:O.target.clone(),p1:pos,l1:look}}
function setWalk(on){if(on===walk)return;walk=on;O.enabled=!on;$('#pad').hidden=!on;$('[data-v=walk]').classList.toggle('on',on);
 if(on){fly=null;spin=false;C.position.set(216,3,9);yaw=Math.PI/2;pitch=0}else{const f=V(0,0,-30).applyAxisAngle(V(0,1,0),yaw);O.target.copy(C.position).add(f);O.target.y=0}}
const views={aerial:()=>go(V(0,250,320),V(0,0,20)),entrance:()=>go(V(285,40,55),V(190,5,0)),walk:()=>setWalk(!walk)};
function select(id,move=true){
 const p=by(id);if(!p)return;if(sel)sel.mesh.material.emissive.setHex(0);sel=p;p.mesh.material.emissive.setHex(0x664400);
 history.replaceState(null,'','#'+id);
 if(move)go(V(p.x+30,Math.max(p.h,8)+28,p.z+45),V(p.x,p.h/2,p.z));
 const i=$('#info');i.hidden=false;$('#side').classList.add('min');
 i.innerHTML=`<button id="x">Close</button><h2>${p.name}</h2><b>${p.cat}</b><p>${p.desc}</p>${p.fac==='Not added yet'?'':`<p>Facilities: ${p.fac}</p>`}${p.event?`<p>📍 ${p.event}</p>`:''}${p.photo?`<img src="${p.photo}" alt="${p.name}">`:''}<div class="row"><button id="pan">360° model view</button><button id="dest">Route here</button><button id="qr">QR link</button></div><div id="code"></div>`;
 $('#x').onclick=close;
 $('#pan').onclick=()=>{go(V(p.x+p.w,p.h+12,p.z+p.d+10),V(p.x,p.h/2,p.z));spin=true};
 $('#dest').onclick=()=>{$('#to').value=id;showRoute()};
 $('#qr').onclick=()=>{$('#code').innerHTML='';window.QRCode?new QRCode($('#code'),{text:location.href,width:128,height:128}):$('#code').textContent=location.href};
}
function close(){$('#info').hidden=true;spin=false;if(sel)sel.mesh.material.emissive.setHex(0);sel=null;history.replaceState(null,'',location.pathname)}

function list(){const q=$('#q').value.toLowerCase();$('#list').innerHTML='';
 P.filter(p=>(cat==='All'||p.cat===cat)&&(p.name+p.desc+p.fac+p.cat).toLowerCase().includes(q)).forEach(p=>{const b=document.createElement('button');b.textContent=p.name;b.onclick=()=>select(p.id);$('#list').append(b)});
 if(!$('#list').children.length)$('#list').textContent='No match. Try another word or choose All.'}
['All',...new Set(P.map(p=>p.cat))].forEach(c=>{const b=document.createElement('button');b.textContent=c;b.className=c==='All'?'on':'';b.onclick=()=>{cat=c;[...$('#cats').children].forEach(x=>x.classList.toggle('on',x===b));list()};$('#cats').append(b)});
$('#q').oninput=list;list();
P.forEach(p=>{$('#from').add(new Option('From: '+p.name,p.id));$('#to').add(new Option('To: '+p.name,p.id))});$('#to').value='eng';

// Dijkstra over the road graph plus the two chosen doors
function path(A,B){
 const pts={...N,S:A.door.slice(0,2),T:B.door.slice(0,2)},edges=[...E];
 for(const[k,p]of[['S',A],['T',B]])edges.push([k,p.door[2]],[k,p.door[3]]);
 if(A.door[2]===B.door[2]&&A.door[3]===B.door[3])edges.push(['S','T']);
 const dist={S:0},prev={},todo=new Set(Object.keys(pts));
 while(todo.size){const u=[...todo].reduce((m,k)=>(dist[k]??1e9)<(dist[m]??1e9)?k:m);todo.delete(u);
  for(const[a,b]of edges){const v=a===u?b:b===u?a:null;if(!v||!todo.has(v))continue;const d=dist[u]+Math.hypot(pts[u][0]-pts[v][0],pts[u][1]-pts[v][1]);if(d<(dist[v]??1e9)){dist[v]=d;prev[v]=u}}}
 const out=[];for(let k='T';k;k=prev[k])out.unshift(pts[k]);
 return[[A.x,A.z],...out,[B.x,B.z]].filter((p,i,a)=>!i||p[0]!==a[i-1][0]||p[1]!==a[i-1][1]);
}
function clearRoute(){if(route){route.g.forEach(m=>{S.remove(m);m.geometry.dispose()});route=null}$('#steps').innerHTML=''}
function showRoute(){
 clearRoute();const A=by($('#from').value),B=by($('#to').value);$('#side').classList.remove('min');
 if(A===B){$('#steps').textContent='Choose two different places.';return}
 const pts=path(A,B),m=new THREE.MeshBasicMaterial({color:0xff3b00}),g=[];
 for(let i=1;i<pts.length;i++){strip(pts[i-1],pts[i],1.8,m,.7);g.push(S.children[S.children.length-1])}
 route={g,pts};
 const head=i=>Math.atan2(pts[i][0]-pts[i-1][0],pts[i][1]-pts[i-1][1]),out=[];
 for(let i=1;i<pts.length;i++){const len=Math.round(Math.hypot(pts[i][0]-pts[i-1][0],pts[i][1]-pts[i-1][1]));
  const turn=i>1?Math.sin(head(i)-head(i-1)):0,word=i===1?'Leave '+A.name:turn>.5?'Turn left':turn<-.5?'Turn right':'Continue';
  out.push(`${word}, about ${len} units`)}
 $('#steps').innerHTML=[...out,'Arrive at '+B.name].map(s=>`<li>${s}</li>`).join('');
 views.aerial();
}
$('#go').onclick=showRoute;$('#clear').onclick=clearRoute;

let timer=0;const stop=()=>{clearInterval(timer);timer=0};
function tour(i){step=i;const[id,text]=TOUR[i];close();select(id);$('#info').hidden=true;
 const t=$('#tour');t.hidden=false;
 t.innerHTML=`<b>Stop ${i+1} of ${TOUR.length}: ${by(id).name}</b><p>${text}</p><div class="row"><button id="prev" ${i?'':'disabled'}>Previous</button><button id="next">${i<TOUR.length-1?'Next':'Finish'}</button><button id="auto">${timer?'Pause':'Auto play'}</button><button id="exit">Exit tour</button></div>`;
 $('#prev').onclick=()=>tour(i-1);$('#next').onclick=()=>i<TOUR.length-1?tour(i+1):endTour();$('#exit').onclick=endTour;
 $('#auto').onclick=()=>{if(timer)stop();else timer=setInterval(()=>step<TOUR.length-1?tour(step+1):endTour(),4500);if(step>=0)tour(step)}}
function endTour(){stop();step=-1;$('#tour').hidden=true;close();views.aerial()}
$('#start').onclick=()=>tour(0);
document.querySelectorAll('[data-v]').forEach(b=>b.onclick=()=>views[b.dataset.v]());
$('#night').onclick=e=>{night=!night;const c=night?0x0b1730:0xd3ab92;S.background.set(c);S.fog.color.set(c);hemi.intensity=night?.25:.8;sun.intensity=night?.1:.7;walls.forEach(m=>m.emissive.setHex(night?0xffffff:0));e.target.textContent=night?'Day':'Night'};
$('#toggle').onclick=()=>$('#side').classList.toggle('min');

const keys={},alias={arrowup:'w',arrowdown:'s',arrowleft:'a',arrowright:'d'};
addEventListener('keydown',e=>{const k=e.key.toLowerCase();
 if(k==='escape'){if(step>=0)endTour();else if(walk)setWalk(false);else close();document.activeElement.blur();return}
 if(/INPUT|SELECT/.test(e.target.tagName))return;
 if(k==='/'){e.preventDefault();$('#side').classList.remove('min');$('#q').focus()}
 keys[alias[k]||k]=true;if(walk&&alias[k])e.preventDefault()});
addEventListener('keyup',e=>{const k=e.key.toLowerCase();keys[alias[k]||k]=false});
addEventListener('blur',()=>Object.keys(keys).forEach(k=>keys[k]=false));
document.querySelectorAll('[data-k]').forEach(b=>{b.onpointerdown=()=>keys[b.dataset.k]=true;b.onpointerup=b.onpointerleave=b.onpointercancel=()=>keys[b.dataset.k]=false});
let down=null,last=null;const el=R.domElement;
el.addEventListener('pointerdown',e=>{down=last=[e.clientX,e.clientY];fly=null;spin=false});
addEventListener('pointermove',e=>{if(walk&&last){yaw-=(e.clientX-last[0])*.005;pitch=Math.max(-1,Math.min(1,pitch-(e.clientY-last[1])*.004));last=[e.clientX,e.clientY]}});
addEventListener('pointercancel',()=>last=down=null);
addEventListener('pointerup',e=>{last=null;if(!down||Math.hypot(e.clientX-down[0],e.clientY-down[1])>6){down=null;return}down=null;if(e.target!==el)return;
 const ray=new THREE.Raycaster();ray.setFromCamera({x:e.clientX/innerWidth*2-1,y:1-e.clientY/innerHeight*2},C);const h=ray.intersectObjects(pick.filter(o=>o.visible))[0];if(h)select(h.object.userData.id)});
addEventListener('resize',()=>{C.aspect=innerWidth/innerHeight;C.updateProjectionMatrix();R.setSize(innerWidth,innerHeight)});

const map=$('#map'),g=map.getContext('2d'),m=([x,z])=>[100+x*.4,80+z*.4];
const line=(pts,c,w)=>{g.strokeStyle=c;g.lineWidth=w;g.beginPath();pts.forEach((p,i)=>g[i?'lineTo':'moveTo'](...m(p)));g.stroke()};
function drawMap(){g.clearRect(0,0,200,200);E.forEach(([a,b])=>line([N[a],N[b]],'#999',4));if(route)line(route.pts,'#ff3b00',4);
 P.forEach(p=>{g.fillStyle=p===sel?'#d9480f':'#17352c';const[x,y]=m([p.x,p.z]);g.fillRect(x-4,y-4,8,8)});
 const d=C.getWorldDirection(V(0,0,0)),[x,y]=m([C.position.x,C.position.z]).map(v=>Math.max(8,Math.min(192,v)));
 g.save();g.translate(x,y);g.rotate(Math.atan2(d.x,-d.z));g.fillStyle='#0969da';g.beginPath();g.moveTo(0,-11);g.lineTo(7,8);g.lineTo(-7,8);g.fill();g.restore();
 g.fillStyle='#000';g.font='bold 14px sans-serif';g.fillText('Campus plan',6,16)}

C.position.set(0,250,320);O.target.set(0,0,20);
if(by(location.hash.slice(1)))select(location.hash.slice(1));
const clock=new THREE.Clock();
R.setAnimationLoop(()=>{const dt=Math.min(clock.getDelta(),.05);
 if(walk){const f=(keys.w?1:0)-(keys.s?1:0),s=(keys.d?1:0)-(keys.a?1:0),v=(keys.shift?35:18)*dt;
  const dx=(-Math.sin(yaw)*f+Math.cos(yaw)*s)*v,dz=(-Math.cos(yaw)*f-Math.sin(yaw)*s)*v;
  const hit=(x,z)=>P.some(p=>p.h>3&&p.id!=='gate'&&Math.abs(x-p.x)<p.w/2+1&&Math.abs(z-p.z)<p.d/2+1)||Math.abs(x)>250||Math.abs(z)>220;
  if(!hit(C.position.x+dx,C.position.z))C.position.x+=dx;if(!hit(C.position.x,C.position.z+dz))C.position.z+=dz;
  C.rotation.set(pitch,yaw,0,'YXZ');
 }else{
  if(fly){fly.t=Math.min(1,fly.t+dt/1.3);const k=fly.t*fly.t*(3-2*fly.t);C.position.lerpVectors(fly.p0,fly.p1,k);O.target.lerpVectors(fly.l0,fly.l1,k);if(fly.t===1)fly=null}
  O.autoRotate=spin&&!fly;O.autoRotateSpeed=4;O.update()}
 const used=[],unit=innerHeight/(2*Math.tan(C.fov*Math.PI/360));
 [...tags].sort((a,b)=>(b[0]===sel)-(a[0]===sel)).forEach(([p,t])=>{const v=t.position.clone().project(C),x=(v.x+1)*innerWidth/2,y=(1-v.y)*innerHeight/2,w=t.userData.px/512*.32*unit;
  t.visible=v.z<1&&!used.some(u=>Math.abs(u[0]-x)<(u[2]+w)/2+4&&Math.abs(u[1]-y)<.04*unit);if(t.visible)used.push([x,y,w])});
 R.render(S,C);drawMap()});
$('#load').hidden=true;
}
try{init()}catch(e){console.error(e);$('#load').hidden=false;$('#load').textContent='The 3D view could not start. Check your internet connection, turn on hardware acceleration or try an up-to-date browser with WebGL.'}
</script>
</body>
</html>
