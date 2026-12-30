<!doctype html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Rathinam Campus Tour 3D</title>
<meta name="claude:search" content="A 3D map of the Rathinam Techzone college campus for prospective students. Search and filter buildings, take a guided tour, show a route from the main gate, and switch between day and night. Unofficial student project with approximate positions.">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);--bg:#fff;--ink:#1c1633;--mut:#655f7a;--a:#5b2a86}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#1d1930;--ink:#f1eefb;--mut:#aaa4c2;--a:#a873e0;color-scheme:dark}}
:root[data-theme=dark]{--bg:#1d1930;--ink:#f1eefb;--mut:#aaa4c2;--a:#a873e0;color-scheme:dark}
*{box-sizing:border-box}html{scroll-padding-top:env(safe-area-inset-top,0px)}html,body{height:100%;margin:0;overflow:hidden}
body{background:var(--bg);color:var(--ink);font:14px system-ui,sans-serif}
#c,#app{position:relative;width:100%;height:100%}#c{position:absolute;inset:0;touch-action:none}
.p{position:absolute;background:var(--bg);border-radius:14px;box-shadow:0 4px 18px #0004;padding:10px;z-index:3}
#side{left:10px;top:10px;width:270px}h1{font-size:18px;margin:0 0 8px;color:var(--a)}
input{width:100%;padding:8px;border-radius:8px;border:1px solid var(--mut);background:var(--bg);color:var(--ink)}
button{font:inherit;border:0;border-radius:8px;padding:7px 10px;background:#8882;color:var(--ink);cursor:pointer}
button.on,.go{background:var(--a);color:#fff}
.row{display:flex;gap:5px;flex-wrap:wrap;margin-top:8px}
#list{max-height:34vh;overflow:auto;margin-top:6px}#list button{display:block;width:100%;text-align:left;background:none}
#bar{left:50%;bottom:10px;transform:translateX(-50%);white-space:nowrap}
#info{right:10px;top:10px;width:290px;display:none}#info h2{margin:0;font-size:17px}#info p{color:var(--mut);margin:6px 0}
#tour{left:50%;bottom:68px;transform:translateX(-50%);width:min(420px,94%);display:none;text-align:center}
.l::before{content:'';display:inline-block;width:8px;height:8px;border-radius:50%;background:var(--d);margin-right:5px}
.l{position:absolute;transform:translate(-50%,-100%);font-size:11px;padding:3px 7px;white-space:nowrap;background:var(--bg);z-index:1;box-shadow:0 2px 6px #0005}
#msg{position:absolute;inset:40% 10% auto;text-align:center;z-index:5}
@media(max-width:700px){#side{width:auto;right:10px}#list{max-height:22vh}#info{top:auto;left:10px;right:10px;width:auto;bottom:64px}#tour{bottom:64px}.l{font-size:10px}}
</style></head><body><div id="app">
<canvas id="c"></canvas><div id="labels"></div><div id="msg">Building the campus…</div>
<div class="p" id="side"><h1>Rathinam Campus 3D</h1><input id="q" placeholder="Search a building or facility" aria-label="Search"><div class="row" id="cats"></div><div id="list"></div></div>
<div class="p" id="info"><h2 id="n"></h2><p id="d"></p><p id="f"></p><button class="go" id="way">Route from main gate</button> <button id="x">Close</button></div>
<div class="p" id="tour"><b id="step"></b><p id="cap"></p><button id="prev">Previous</button> <button class="go" id="next">Next</button> <button id="exit">Exit tour</button></div>
<div class="p" id="bar"><button id="home">Overview</button> <button id="start">Guided tour</button> <button id="night">Night</button> <button id="clear">Clear route</button></div>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
<script>
const $=id=>document.getElementById(id);
try{
const R=new THREE.WebGLRenderer({canvas:$('c'),antialias:true});R.setPixelRatio(Math.min(devicePixelRatio,1.6));R.shadowMap.enabled=true;
const S=new THREE.Scene(),C=new THREE.PerspectiveCamera(48,1,1,3000),O=new THREE.OrbitControls(C,$('c'));
O.maxPolarAngle=1.45;O.minDistance=25;O.maxDistance=800;
const hemi=new THREE.HemisphereLight(0xdcecff,0x8a7a55,.75),sun=new THREE.DirectionalLight(0xfff0d0,.75);
sun.position.set(-150,220,120);sun.castShadow=true;sun.shadow.mapSize.set(2048,2048);Object.assign(sun.shadow.camera,{left:-260,right:260,top:200,bottom:-200,far:700});S.add(hemi,sun);
const X=p=>(p-880)/3,Z=p=>(p-540)/3;
const mat=(c,o)=>new THREE.MeshLambertMaterial(Object.assign({color:c},o));
function box(w,h,d,m,x,y,z,r){const b=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),m);b.position.set(x,y,z);b.rotation.y=r||0;b.castShadow=b.receiveShadow=true;S.add(b);return b}
function line(pts,w,c,y){for(let i=1;i<pts.length;i++){const[a,b]=[pts[i-1],pts[i]],x1=X(a[0]),z1=Z(a[1]),x2=X(b[0]),z2=Z(b[1]),r=-Math.atan2(z2-z1,x2-x1),m=box(Math.hypot(x2-x1,z2-z1)+w*.6,.3,w,mat(c),(x1+x2)/2,y+i*.001,(z1+z2)/2,r);m.castShadow=false}}
box(1400,2,1000,mat(0x6f6a4c),0,-1.2,0);
const area=(a,b,c,d,col,y)=>box((c-a)/3,.3,(d-b)/3,mat(col),X((a+c)/2),y||.05,Z((b+d)/2));
area(1290,240,1560,640,0x8a5f3f);area(455,120,1275,900,0x77735a,.02);area(1092,625,1190,885,0x8a5636,.12);area(760,620,882,700,0x80533a,.12);
const hw=[[650,90],[750,112],[870,150],[1000,162],[1130,142],[1240,120],[1400,60]],nh=[[1228,100],[1262,240],[1280,360],[1272,430],[1268,500],[1250,600],[1225,650],[1212,760],[1225,890],[1240,1050]],rail=[[200,200],[330,340],[520,540],[680,730],[850,1000],[900,1090]];
line(hw,9,0x3b3d42,.2);line(nh,5,0x55585e,.25);line(rail,7,0x3f3a36,.3);line(rail,1,0x8d8378,.6);
const N=[[1272,430],[1015,420],[1012,500],[1012,565],[990,570],[940,575],[800,575],[660,555],[600,520],[530,430],[545,400],[575,280],[570,150],[1070,610],[1180,615],[1225,620],[700,600],[730,650],[790,710],[865,820],[1268,500],[1250,600]];
const E=[[0,1],[1,2],[2,3],[3,4],[4,5],[5,6],[6,7],[7,8],[8,9],[9,10],[10,11],[11,12],[4,13],[13,14],[14,15],[7,16],[16,17],[17,18],[18,19],[0,20],[20,21],[21,15]];
E.forEach(e=>line([N[e[0]],N[e[1]]],4,0x55585e,.25));
const lamp=new THREE.MeshBasicMaterial({color:0xffd98a}),lg=new THREE.SphereGeometry(.9,8,6);
E.map(e=>[N[e[0]],N[e[1]]]).concat(nh.slice(1).map((b,i)=>[nh[i],b])).forEach(([a,b])=>{const n=Math.ceil(Math.hypot(b[0]-a[0],b[1]-a[1])/36);for(let i=0;i<n;i++){const m=new THREE.Mesh(lg,lamp);m.position.set(X(a[0]+(b[0]-a[0])*i/n)+2.6,3,Z(a[1]+(b[1]-a[1])*i/n));S.add(m)}});
function ground(px,py,w,d,c,name){const x=X(px),z=Z(py);box(w,.4,d,mat(c),x,.3,z);const m=mat(0xffffff);[[0,d/2-1,w-2,.4],[0,1-d/2,w-2,.4],[w/2-1,0,.4,d-2],[1-w/2,0,.4,d-2],[0,0,.4,d-2]].forEach(a=>box(a[2],.1,a[3],m,x+a[0],.55,z+a[1]))}
ground(791,408,62,33,0x2f7a35);ground(822,500,122,27,0x3f6e32);ground(1200,485,16,17,0x9a4a3c);
function tex(wall,lit){const c=document.createElement('canvas');c.width=c.height=64;const g=c.getContext('2d');g.fillStyle=wall;g.fillRect(0,0,64,64);g.fillStyle=lit?'#ffd66b':'#35526e';for(let i=0;i<4;i++)g.fillRect(i*16+4,18,9,30);const t=new THREE.CanvasTexture(c);t.wrapS=t.wrapT=THREE.RepeatWrapping;return t}
const night=[];
function building(px,py,w,d,fl,wall,roof,rot,solar){const x=X(px),z=Z(py),h=fl*2.6,g=new THREE.Group();
 const side=len=>{const a=tex(wall),b=tex('#000',1);a.repeat.set(len/6,fl);b.repeat.copy(a.repeat);const m=mat(0xffffff,{map:a,emissiveMap:b,emissive:0xffffff,emissiveIntensity:0});night.push(m);return m};
 const top=mat(roof),sw=side(w),sd=side(d),body=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),[sd,sd,top,top,sw,sw]);body.position.y=h/2;body.castShadow=body.receiveShadow=true;g.add(body);
 const add=(W,H,D,c,a,b,e)=>{const m=new THREE.Mesh(new THREE.BoxGeometry(W,H,D),mat(c));m.position.set(a,b,e);m.castShadow=true;g.add(m)};
 add(w+.6,.7,d+.6,roof,0,h+.2,0);add(4,3,1.5,0x5b2a86,0,1.5,d/2+.5);add(3,2,3,0xdddddd,w/3,h+1.5,0);
 if(solar)for(let i=-w/2+2;i<w/5;i+=3)add(2.2,.3,d-2,0x1d2f57,i,h+.8,0);
 g.position.set(x,0,z);g.rotation.y=rot||0;S.add(g);return g}
/* name, category, px, py, w, d, floors, wall, roof, rotation, solar, description, facilities */
const D=[
['Main Gate','Work',1272,430,0,0,1,'','',0,0,'Position is approximate.','Start point for routes'],
['Library','Learn',660,160,28,14,3,'#eeeae0',0x5d6470,0,0,'Library.','Books, study space'],
['Physiotherapy','Learn',630,215,30,20,4,'#e9e4da',0x8f8f96,-.08,0,'Physiotherapy college.','Classrooms, clinic'],
['KPM School','Learn',530,325,46,14,3,'#f3e3c8',0x8a8f99,-.45,0,'School on campus.','Classrooms'],
['Arts & Science','Learn',500,370,28,16,5,'#f2f0ea',0x3e6fae,-.5,0,'Arts and science college.','Arts, science, computing'],
['Football ground','Play',791,400,0,0,1,'','',0,0,'The marked green field.','Football'],
['Research Hub','Work',625,525,26,10,3,'#e8e2d4',0x9c5b48,-.72,0,'Research and project space.','Research, incubation'],
['IT Park','Work',1085,505,26,42,4,'#dfe6ee',0xc9cbd1,-.04,1,'Companies on campus.','Software companies'],
['Engineering','Learn',765,598,36,11,5,'#e9e4da',0xb5564a,-.6,0,'Engineering college.','Labs, workshop, seminar hall'],
['Fashion Technology','Learn',760,665,42,11,3,'#e7ddea',0x8a8f99,-.72,0,'Fashion design programmes.','Design studios'],
['HCLTech','Work',840,725,26,14,3,'#e4e4ea',0x6d7890,-.75,0,'Technology company on campus.','Office space'],
['Girls Hostel','Live',1027,660,17,36,4,'#f3dfe0',0x9b5c72,-.04,0,'Girls hostel.','Rooms'],
['Bus yard','Play',1143,745,0,0,1,'','',0,0,'Where college buses wait.','Transport']];
const places=D.map(a=>{const p={name:a[0],cat:a[1],x:X(a[2]),z:Z(a[3]),px:a[2],py:a[3],h:a[6]*2.6+3,desc:a[11],fac:a[12]};
 if(a[4]){p.obj=building(a[2],a[3],a[4],a[5],a[6],a[7],a[8],a[9],a[10]);p.obj.traverse(o=>o.userData.p=p)}
 const l=document.createElement('button');l.className='l';l.textContent=p.name;l.onclick=()=>pick(p);l.style.setProperty('--d',{Learn:'#94d67e',Work:'#f5a964',Live:'#84c6f5',Play:'#e3a0e8'}[p.cat]);$('labels').append(l);p.l=l;return p});
/* unnamed blocks and blue sheds: px, py, width, depth, turn (screen pixels) */
[[903,605,45,215,-.09],[900,775,45,75,-.04]].forEach(([x,y,w,d,r])=>building(x,y,w/3,d/3,3,'#e4e0e6',0xaeaab8,r));
building(1150,495,17,32,3,'#e8e8e8',0xbfc2c8,.1);
const shed=(x,y,w,d,r,c)=>box(w/3,6,d/3,mat(c||0x6f84ad),X(x),3,Z(y),r||0);
[[877,180,30,60],[950,293,46,50],[1040,266,50,62],[1065,342,44,86],[1155,292,100,88,-.04],[1105,196,42,44],[1165,188,46,88,.12],[1127,394,62,40],[1197,366,36,42],[1277,673,112,78,-.08],[466,210,36,66]].forEach(a=>shed(...a));
shed(545,805,135,190,-.08,0x767c9c);
for(let i=0;i<10;i++)box(5,2.6,2,mat(0xf5b301),X(i%2?1161:1132),1.6,Z(710+Math.floor(i/2)*24));
/* surrounding houses, kept outside the campus */
for(let i=0;i<420;i++){const px=Math.random()*1900,py=Math.random()*1150;if((px>430&&px<1300&&py<920)||(px>1270&&px<1570&&py>230&&py<650)||Math.abs(py-(px*1.2-50))<130)continue;const h=2+Math.random()*4;box(4+Math.random()*5,h,4+Math.random()*5,mat([0xd9d2c5,0xc9b8a6,0x8fa0bd,0xcf8f7a][i%4]),X(px),h/2,Z(py),Math.random()*.4)}
/* trees along roads */
const tg=new THREE.IcosahedronGeometry(1.8,0),trees=new THREE.InstancedMesh(tg,mat(0xffffff),1400),M=new THREE.Object3D();let n=0;
const tree=(x,z)=>{if(n>1399||places.some(p=>Math.hypot(p.x-x,p.z-z)<12))return;M.position.set(x,2.2,z);M.scale.setScalar(.7+Math.random()*.6);M.updateMatrix();trees.setMatrixAt(n,M.matrix);trees.setColorAt(n++,new THREE.Color().setHSL(.27+Math.random()*.07,.5,.25+Math.random()*.12))};
E.forEach(e=>{const a=N[e[0]],b=N[e[1]],x=X(a[0]),z=Z(a[1]),dx=X(b[0])-x,dz=Z(b[1])-z,L=Math.hypot(dx,dz);for(let s=5;s<L;s+=8)[-4.5,4.5].forEach(o=>tree(x+dx*s/L-dz/L*o,z+dz*s/L+dx/L*o))});
for(let i=0;i<800;i++){const py=300+Math.random()*750,px=(py+50)/1.2+(Math.random()<.5?-1:1)*(25+Math.random()*90);if(px<(py+50)/1.2||px<640)tree(X(px),Z(py))}trees.count=n;trees.castShadow=true;S.add(trees);
/* moving train, cars, parked buses */
const movers=[];const move=(path,m,s,t)=>movers.push({p:path,m,s,t});
for(let i=0;i<7;i++)move(rail,box(10,3.5,3,mat(i?0x2563a8:0xb83227),0,0,0),.012,i*.0185);
for(let i=0;i<14;i++)move(i%2?hw:nh,box(4,1.8,2.2,mat([0xffffff,0xd94141,0x2b2b2b,0xf2b705][i%4]),0,0,0),.04,i/14);
for(let i=0;i<8;i++)box(3,2.6,8,mat(0xf5b301),X(170)+i*5,1.6,Z(245));
function along(path,t){const i=Math.min(path.length-2,Math.floor(t*(path.length-1))),f=t*(path.length-1)-i,a=path[i],b=path[i+1];return[X(a[0]+(b[0]-a[0])*f),Z(a[1]+(b[1]-a[1])*f),-Math.atan2(Z(b[1])-Z(a[1]),X(b[0])-X(a[0]))]}
/* camera, selection, route */
let fly,sel,route=[],cat='All',stop=0;
const go=(pos,at)=>fly={pos:new THREE.Vector3(...pos),at:new THREE.Vector3(...at)};
const focus=p=>go([p.x+28,42,p.z+52],[p.x,4,p.z]);
const glow=(p,v)=>p&&p.obj&&p.obj.children[0].material.forEach(m=>{if(!m.emissiveMap)m.emissive.setHex(v?0x553300:0)});
function pick(p){glow(sel);sel=p;glow(p,1);$('n').textContent=p.name;$('d').textContent=p.desc;$('f').textContent=p.cat+': '+p.fac;$('info').style.display='block';$('list').innerHTML='';$('q').value='';focus(p)}
function close(){glow(sel);sel=null;$('info').style.display='none'}
const clear=()=>{route.forEach(m=>S.remove(m));route=[]};
const d2=(a,b)=>Math.hypot(X(a[0])-X(b[0]),Z(a[1])-Z(b[1]));
$('way').onclick=()=>{if(!sel)return;clear();const t=[sel.px,sel.py],used=new Set(E.flat());let end=0;used.forEach(i=>{if(d2(N[i],t)<d2(N[end],t))end=i});
 const dist=N.map(()=>1e9),prev=[],q=new Set(used);dist[0]=0;while(q.size){let u=[...q].reduce((a,b)=>dist[b]<dist[a]?b:a);q.delete(u);E.forEach(([a,b])=>{const v=a==u?b:b==u?a:null;if(v!=null&&dist[u]+d2(N[u],N[v])<dist[v]){dist[v]=dist[u]+d2(N[u],N[v]);prev[v]=u}})}
 const path=[t];for(let i=end;i!=null;i=prev[i])path.push(N[i]);const before=S.children.length;line(path,2,0xff2d75,1);route=S.children.slice(before);
 $('d').textContent='Follow the pink line from the Main Gate. About '+Math.round((dist[end]+d2(N[end],t))*3/10)*10+' m (rough estimate).';go([0,360,180],[0,0,0])};
const T=[['Main Gate','Start your visit here.'],['IT Park','Companies share the campus with students.'],['Football ground','Open space for sport.'],['Arts & Science','Arts and science college.'],['Library','Books and study space.'],['Research Hub','Research and projects.'],['Engineering','Labs and workshop.'],['Girls Hostel','Stay close to classes.']];
function show(){close();const[name,c]=T[stop];$('tour').style.display='block';$('step').textContent='Stop '+(stop+1)+' of '+T.length+': '+name;$('cap').textContent=c;$('next').textContent=stop<T.length-1?'Next':'Finish';const p=places.find(p=>p.name==name);focus(p)}
const home=()=>go([0,330,175],[0,0,0]),end=()=>{$('tour').style.display='none';home()};
$('start').onclick=()=>{stop=0;clear();show()};$('next').onclick=()=>{++stop<T.length?show():end()};$('prev').onclick=()=>{stop=Math.max(0,stop-1);show()};$('exit').onclick=end;
$('x').onclick=close;$('home').onclick=()=>{close();end()};$('clear').onclick=clear;
function list(){const q=$('q').value.toLowerCase();$('list').innerHTML='';if(!q&&cat=='All')return;places.filter(p=>(cat=='All'||p.cat==cat)&&(p.name+p.fac).toLowerCase().includes(q)).forEach(p=>{const b=document.createElement('button');b.textContent=p.name;b.onclick=()=>pick(p);$('list').append(b)});if(!$('list').children.length)$('list').textContent='No match. Try “library” or “hostel”.'}
['All',...new Set(places.map(p=>p.cat))].forEach(c=>{const b=document.createElement('button');b.textContent=c;if(c=='All')b.className='on';b.onclick=()=>{cat=c;[...$('cats').children].forEach(e=>e.className=e==b?'on':'');list()};$('cats').append(b)});$('q').oninput=list;
let dark=true;const sky=()=>{S.background=new THREE.Color(dark?0x241c2e:0xbfdcf2);S.fog=new THREE.Fog(S.background,500,1100);sun.intensity=dark?.3:.75;hemi.intensity=dark?.45:.75;night.forEach(m=>m.emissiveIntensity=dark?.9:0);$('night').textContent=dark?'Day':'Night'};
$('night').onclick=()=>{dark=!dark;sky()};sky();
let down;$('c').onpointerdown=e=>{down=[e.clientX,e.clientY];fly=null};
$('c').onpointerup=e=>{if(!down||Math.hypot(e.clientX-down[0],e.clientY-down[1])>6)return;const r=$('c').getBoundingClientRect(),ray=new THREE.Raycaster();ray.setFromCamera({x:(e.clientX-r.left)/r.width*2-1,y:1-(e.clientY-r.top)/r.height*2},C);const h=ray.intersectObjects(places.filter(p=>p.obj).map(p=>p.obj),true)[0];if(h)pick(h.object.userData.p)};
addEventListener('keydown',e=>{if(e.key=='Escape'){close();$('tour').style.display='none'}});
const size=()=>{const w=$('app').clientWidth,h=$('app').clientHeight;R.setSize(w,h,false);C.aspect=w/h;C.updateProjectionMatrix()};addEventListener('resize',size);size();
C.position.set(200,400,500);home();$('msg').remove();
const v=new THREE.Vector3(),clock=new THREE.Clock();
(function loop(){requestAnimationFrame(loop);const dt=Math.min(clock.getDelta(),.05);
 if(fly){const k=1-Math.pow(.03,dt);C.position.lerp(fly.pos,k);O.target.lerp(fly.at,k);if(C.position.distanceTo(fly.pos)<1)fly=null}
 O.update();
 movers.forEach(o=>{o.t=(o.t+o.s*dt)%1;const[x,z,r]=along(o.p,o.t);o.m.position.set(x,2.2,z);o.m.rotation.y=r});
 const w=$('app').clientWidth,h=$('app').clientHeight;places.forEach(p=>{v.set(p.x,p.h,p.z);const far=C.position.distanceTo(v)>520;v.project(C);p.l.style.display=v.z<1&&!far?'':'none';p.l.style.left=(v.x+1)*w/2+'px';p.l.style.top=(1-v.y)*h/2+'px'});
 R.render(S,C)})();
}catch(e){$('msg').textContent='The 3D map could not start. Use a recent browser with WebGL turned on and reload.';console.error(e)}
</script></body></html>
