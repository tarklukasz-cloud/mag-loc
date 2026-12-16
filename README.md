[index.html](https://github.com/user-attachments/files/36439577/index.html)
<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>MAG-LOC</title>
<style>
:root{--bg:#e9ecef;--card:#fff;--ink:#16202b;--mute:#5b6773;--line:#cdd3d9;--acc:#0c5f63;--ai:#fff;--warn:#9a4a00;--wb:#fdeed9;--ok:#dff3ea}
@media(prefers-color-scheme:dark){:root{--bg:#10171e;--card:#19222b;--ink:#e8edf2;--mute:#9aa7b4;--line:#2d3844;--acc:#4cc2c4;--ai:#06201f;--warn:#f0b36a;--wb:#332510;--ok:#12332a}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.45 system-ui,sans-serif;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}
.wrap{max-width:640px;margin:0 auto;padding:14px 14px 40px}
h1{font-size:26px;margin:4px 0 0;letter-spacing:.5px}
.st{font-size:14px;color:var(--mute);margin:0 0 12px}.st.w{color:var(--warn);font-weight:600}
.who{display:flex;gap:6px;margin-bottom:12px}
.who button{flex:1;padding:10px 4px;border:2px solid var(--line);background:var(--card);color:var(--ink);font:600 16px system-ui;border-radius:8px;cursor:pointer}
.who button[aria-pressed=true]{background:var(--acc);border-color:var(--acc);color:var(--ai)}
.tabs{display:flex;border-bottom:2px solid var(--line);margin-bottom:14px}
.tab{flex:1;padding:12px 4px;background:none;border:0;border-bottom:4px solid transparent;margin-bottom:-2px;font:600 18px system-ui;color:var(--mute);cursor:pointer}
.tab[aria-selected=true]{color:var(--ink);border-bottom-color:var(--acc)}
.card{background:var(--card);border:1px solid var(--line);border-radius:8px;padding:12px 14px;margin-bottom:10px}
label{display:block;font-weight:500;margin:10px 0 4px}
input{width:100%;padding:12px;font:inherit;font-size:17px;border:2px solid var(--line);border-radius:8px;background:var(--bg);color:var(--ink)}
input:focus,button:focus-visible{outline:3px solid var(--acc);outline-offset:1px}
.btn{padding:11px 16px;font:600 17px system-ui;border-radius:8px;border:2px solid var(--acc);background:var(--acc);color:var(--ai);cursor:pointer}
.btn.sec{background:transparent;color:var(--ink);border-color:var(--line)}
.btn.warn{background:transparent;color:var(--warn);border-color:var(--warn)}
.btn.full{width:100%;margin-top:14px}
.row{display:flex;gap:8px;flex-wrap:wrap;margin-top:10px}.row .btn{flex:1;min-width:110px}
.big{font:700 22px/1.1 system-ui}
.loc{display:inline-block;margin-top:6px;padding:4px 10px;background:var(--ok);border-radius:6px;font-weight:600}
.meta{color:var(--mute);font-size:14px;margin-top:4px}
.panel{margin-top:10px;padding:10px;border:1px dashed var(--line);border-radius:8px}.panel.w{background:var(--wb);border-color:var(--warn)}
.msg{padding:10px 12px;border-radius:8px;background:var(--ok);margin-bottom:10px;font-weight:500}.msg.err{background:var(--wb);color:var(--warn)}
.empty{text-align:center;color:var(--mute);padding:26px 10px}
.h{border-left:4px solid var(--acc);padding-left:10px}.h.use{border-left-color:var(--warn)}
details{margin-top:18px}summary{cursor:pointer;font-weight:600;padding:8px 0}
.foot{color:var(--mute);font-size:13px;margin-top:22px}
</style>
</head>
<body>
<div class="wrap">
 <h1>MAG-LOC</h1>
 <p class="st" id="st">Łączenie…</p>
 <div class="who" id="who" role="group" aria-label="Kto pracuje"></div>
 <div class="tabs" role="tablist" id="tabs"></div>
 <div id="view"></div>
 <p class="foot">Wersja demonstracyjna. Wpisuj tylko fikcyjne numery zleceń.</p>
</div>
<script type="module">
import {initializeApp} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
import {getAuth,signInAnonymously,onAuthStateChanged} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";
import {initializeFirestore,persistentLocalCache,persistentMultipleTabManager,collection,doc,onSnapshot,query,orderBy,limit,writeBatch,getDocs,where} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

const cfg={apiKey:"AIzaSyBmTiaQ8rfVmt941Zkeq1_kh1LKnGGkTVw",authDomain:"mag-loc.firebaseapp.com",projectId:"mag-loc",storageBucket:"mag-loc.firebasestorage.app",messagingSenderId:"377064637421",appId:"1:377064637421:web:3257baea616197dcd29de4"};
const app=initializeApp(cfg);
const db=initializeFirestore(app,{localCache:persistentLocalCache({tabManager:persistentMultipleTabManager()}),experimentalForceLongPolling:true});
const auth=getAuth(app);

const $=s=>document.querySelector(s);
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const nat=(a,b)=>String(a).localeCompare(String(b),'pl',{numeric:true});
const WHO=['LAKIERKA','HAWK','EVA'];
const TABS=[['find','Znajdź'],['add','Dodaj'],['hist','Historia']];
let who='LAKIERKA';try{who=localStorage.getItem('who')||who}catch(e){}
const S={p:[],l:[],tab:'find',q:'',hq:'',move:null,use:null,msg:null,err:null,f:{o:'',j:'',l:''},codes:[],nlv:'',dm:false,hd:null,pp:false,lp:false,auth:false};
let locT='';

const pcol=()=>collection(db,'pallets'),lcol=()=>collection(db,'log');
const fail=e=>{S.err='Zapis nie powiódł się ('+(e.code||'błąd')+').';drawView()};
function logE(b,type,p,from,to){b.set(doc(lcol()),{t:Date.now(),who,type,pid:p.id,order:p.order,js:p.js,from,to})}
function addP(b,o,j,l){const r=doc(pcol()),p={order:o,js:j,loc:l,status:'active',created:Date.now()};b.set(r,p);logE(b,'add',{id:r.id,...p},'',l)}

function stat(){
 const e=$('#st'),off=!navigator.onLine,pend=S.pp||S.lp;
 if(!S.auth){e.textContent='Łączenie…';e.className='st';return}
 e.textContent=(off?'Brak sieci. ':'')+(pend?'Zmiany czekają na wysłanie do wspólnej bazy':'Zsynchronizowano');
 e.className='st'+(off||pend?' w':'');
}
function listen(){
 onSnapshot(pcol(),s=>{S.p=s.docs.map(d=>({id:d.id,...d.data()}));S.pp=s.metadata.hasPendingWrites;stat();if(S.tab==='find')drawList()},e=>{S.err='Błąd odczytu palet ('+e.code+'). Sprawdź reguły bazy.';drawView()});
 onSnapshot(query(lcol(),orderBy('t','desc'),limit(300)),s=>{S.l=s.docs.map(d=>({id:d.id,...d.data()}));S.lp=s.metadata.hasPendingWrites;stat();if(S.tab==='hist')drawHist()},()=>{});
}
onAuthStateChanged(auth,u=>{if(u){if(!S.auth){S.auth=true;listen()}stat()}});
signInAnonymously(auth).catch(e=>{S.err='Nie udało się zalogować ('+e.code+'). Włącz logowanie anonimowe i dodaj domenę tej strony w Firebase.';drawView()});
addEventListener('online',stat);addEventListener('offline',stat);

const hit=(p,q)=>{q=q.trim().toLowerCase();return !q||String(p.order||'').toLowerCase().includes(q)||String(p.js||'').toLowerCase().includes(q)};
const fmt=t=>new Date(t).toLocaleString('pl-PL',{day:'2-digit',month:'2-digit',hour:'2-digit',minute:'2-digit'});
const ident=p=>`<span class="big">${esc(p.order||'bez zlecenia')}</span>${p.js?` <span class="meta">partia ${esc(p.js)}</span>`:''}`;

function drawTop(){
 $('#who').innerHTML=WHO.map(w=>`<button data-act="who" data-v="${w}" aria-pressed="${who===w}">${w}</button>`).join('');
 $('#tabs').innerHTML=TABS.map(t=>`<button class="tab" role="tab" data-act="tab" data-v="${t[0]}" aria-selected="${S.tab===t[0]}">${t[1]}</button>`).join('');
}
function card(p){
 let h=`<div class="card"><div>${ident(p)}</div><div class="loc">Lokalizacja: ${esc(p.loc)}</div>`;
 if(S.move===p.id)h+=`<div class="panel"><label for="nl">Nowa lokalizacja</label><input id="nl" autocomplete="off" placeholder="np. C-02-1" value="${esc(S.nlv)}"><input id="lc" type="file" accept="image/*" capture="environment" hidden><button class="btn sec" style="width:100%;margin-top:8px" data-act="scanloc" data-t="nl">Zeskanuj kod lokalizacji</button><div class="row"><button class="btn" data-act="domove" data-id="${p.id}">Zapisz przesunięcie</button><button class="btn sec" data-act="cancel">Anuluj</button></div></div>`;
 else if(S.use===p.id)h+=`<div class="panel w"><b>Oznaczyć całą paletę jako zużytą?</b><div class="meta">Zniknie z listy aktywnych, ale zostanie w historii.</div><div class="row"><button class="btn warn" data-act="douse" data-id="${p.id}">Tak, zużyta</button><button class="btn sec" data-act="cancel">Anuluj</button></div></div>`;
 else h+=`<div class="row"><button class="btn" data-act="move" data-id="${p.id}">Przesuń paletę</button><button class="btn warn" data-act="use" data-id="${p.id}">Oznacz jako zużytą</button></div>`;
 return h+'</div>';
}
function drawList(){
 const el=$('#list');if(!el)return;
 const had=document.activeElement&&document.activeElement.id==='nl';
 const all=S.p.filter(p=>p.status==='active');
 const act=all.filter(p=>hit(p,S.q)).sort((a,b)=>nat(a.order||'',b.order||'')||nat(a.js||'',b.js||''));
 el.innerHTML=act.length?`<p class="meta">Aktywne palety: ${act.length}${S.q.trim()?` z ${all.length}`:''}</p>`+act.map(card).join(''):`<div class="empty">${all.length?'Brak palet dla tego zapytania.':'Brak aktywnych palet. Dodaj pierwszą w zakładce Dodaj.'}</div>`;
 if(had){const i=$('#nl');if(i){i.focus();i.setSelectionRange(i.value.length,i.value.length)}}
}
const hdel=l=>!l.pid?'':S.hd===l.id?`<div class="panel w"><b>Usunąć tę paletę razem z jej historią?</b><div class="meta">W historii zostanie tylko wpis o usunięciu.</div><div class="row"><button class="btn warn" data-act="hdyes" data-pid="${esc(l.pid)}">Tak, usuń</button><button class="btn sec" data-act="cancel">Anuluj</button></div></div>`:`<div class="row"><button class="btn warn" style="flex:0 0 auto;min-width:0;padding:6px 12px;font-size:15px" data-act="hd" data-id="${esc(l.id)}">Usuń paletę</button></div>`;
function drawHist(){
 const el=$('#hlist');if(!el)return;
 const rows=S.l.filter(l=>hit(l,S.hq));
 el.innerHTML=rows.length?rows.map(l=>{
  const w=l.type==='del'?`Usunięto paletę, ostatnia lokalizacja ${esc(l.from)}`:l.type==='add'?`Dodano, lokalizacja ${esc(l.to)}`:l.type==='move'?`Przesunięto ${esc(l.from)} → ${esc(l.to)}`:`Zużyta, ostatnia lokalizacja ${esc(l.from)}`;
  return `<div class="card h ${l.type==='use'?'use':''}"><b>${esc(l.order||'bez zlecenia')}</b>${l.js?` <span class="meta">partia ${esc(l.js)}</span>`:''}<div>${w}</div><div class="meta">${esc(l.who)} · ${fmt(l.t)}</div>${hdel(l)}</div>`}).join(''):`<div class="empty">Brak wpisów w historii.</div>`;
}
function codesHtml(){return S.codes.length?`<div class="panel"><b>Odczytane kody</b><div class="meta">Wskaż, co oznacza każdy kod.</div>${S.codes.map((c,i)=>`<div style="margin-top:8px"><span class="big" style="font-size:18px">${esc(c)}</span><div class="row"><button class="btn sec" data-act="cd" data-i="${i}" data-k="o">Zlecenie</button><button class="btn sec" data-act="cd" data-i="${i}" data-k="j">Partia (JS)</button></div></div>`).join('')}</div>`:''}
const msgHtml=()=>(S.msg?`<div class="msg" role="status">${esc(S.msg)}</div>`:'')+(S.err?`<div class="msg err" role="alert">${esc(S.err)}</div>`:'');
function drawView(){
 drawTop();
 const v=$('#view');
 if(S.tab==='find'){
  v.innerHTML=msgHtml()+`<label for="q" style="margin-top:0">Numer zlecenia lub partii (JS)</label><input id="q" type="search" autocomplete="off" placeholder="np. 9000000103" value="${esc(S.q)}"><div id="list" style="margin-top:12px"></div>`;drawList();
 }else if(S.tab==='add'){
  v.innerHTML=msgHtml()+`<div class="card"><h2 style="margin:0 0 4px">Dodaj paletę</h2><div class="meta">Dodaje: ${esc(who)}</div>
  <input id="ph" type="file" accept="image/*" capture="environment" hidden><button class="btn sec full" style="margin-top:12px" data-act="shot">Zrób zdjęcie etykiety</button>${codesHtml()}
  <label for="ao">Numer zlecenia</label><input id="ao" autocomplete="off" inputmode="numeric" placeholder="np. 9000000103" value="${esc(S.f.o)}">
  <label for="aj">Numer partii (zaczyna się od JS)</label><input id="aj" autocomplete="off" placeholder="np. JS-01" value="${esc(S.f.j)}">
  <label for="al">Lokalizacja</label><input id="al" autocomplete="off" placeholder="np. K-02-1" value="${esc(S.f.l)}"><input id="lc" type="file" accept="image/*" capture="environment" hidden><button class="btn sec" style="width:100%;margin-top:8px" data-act="scanloc" data-t="al">Zeskanuj kod lokalizacji</button>
  <button class="btn full" data-act="doadd">Dodaj paletę</button></div>`;
 }else{
  v.innerHTML=msgHtml()+`<label for="hq" style="margin-top:0">Szukaj w historii</label><input id="hq" type="search" autocomplete="off" placeholder="zlecenie lub partia" value="${esc(S.hq)}"><div id="hlist" style="margin-top:12px"></div>
  <details><summary>Dane demonstracyjne</summary><div class="row">${S.dm==='load'?'<button class="btn" data-act="demoyes">Tak, dodaj 50 palet</button><button class="btn sec" data-act="cancel">Anuluj</button>':S.dm==='del'?'<button class="btn warn" data-act="delyes">Tak, usuń dane demo</button><button class="btn sec" data-act="cancel">Anuluj</button>':'<button class="btn sec" data-act="demo">Dodaj 50 przykładowych palet</button><button class="btn warn" data-act="del">Usuń dane demo</button>'}</div></details>`;drawHist();
 }
}
const go=t=>{S.tab=t;S.move=S.use=null;S.dm=false;S.hd=null;drawView()};
const note=(m,e)=>{S.msg=e?null:m;S.err=e?m:null};
const isDemo=o=>/^90000001\d\d$/.test(o||'');

function demo(){
 const locs=[];for(let n=1;n<=30;n++)locs.push(`K-${String(n).padStart(2,'0')}-0`);for(let n=1;n<=30;n++)locs.push(`K-02-${n}`);
 let sd=7;const rnd=()=>(sd=(sd*9301+49297)%233280)/233280;
 const shuf=a=>{for(let i=a.length-1;i>0;i--){const j=Math.floor(rnd()*(i+1));[a[i],a[j]]=[a[j],a[i]]}};
 const list=[];for(let o=1;o<=10;o++)for(let b=1;b<=5;b++)list.push([`90000001${String(o).padStart(2,'0')}`,`JS-${String(b).padStart(2,'0')}`]);
 shuf(locs);shuf(list);
 const b=writeBatch(db);list.forEach((x,i)=>addP(b,x[0],x[1],locs[i]));b.commit().catch(fail);
}
function delDemo(){
 const ids=S.p.filter(p=>isDemo(p.order)).map(p=>p.id);
 for(let i=0;i<ids.length;i+=400){const b=writeBatch(db);ids.slice(i,i+400).forEach(id=>b.delete(doc(db,'pallets',id)));b.commit().catch(fail)}
 const lids=S.l.filter(l=>isDemo(l.order)&&l.id).map(l=>l.id);
 for(let i=0;i<lids.length;i+=400){const b=writeBatch(db);lids.slice(i,i+400).forEach(id=>b.delete(doc(db,'log',id)));b.commit().catch(fail)}
}

async function delPallet(pid){
 S.hd=null;
 try{
  const p=S.p.find(x=>x.id===pid);
  const snap=await getDocs(query(lcol(),where('pid','==',pid)));
  const d0=snap.docs[0]?snap.docs[0].data():{};
  const b=writeBatch(db);
  snap.docs.forEach(d=>b.delete(d.ref));
  b.delete(doc(db,'pallets',pid));
  b.set(doc(lcol()),{t:Date.now(),who,type:'del',pid:'',order:p?p.order:(d0.order||''),js:p?p.js:(d0.js||''),from:p?p.loc:(d0.to||d0.from||''),to:''});
  b.commit().catch(fail);
  note('Paleta usunięta.');drawView();
 }catch(e){fail(e)}
}
async function readCode(file){try{if(!('BarcodeDetector' in window))return [];const bm=await createImageBitmap(file);const r=await new BarcodeDetector().detect(bm);return [...new Set(r.map(x=>x.rawValue))]}catch(e){return []}}

document.addEventListener('click',ev=>{
 const b=ev.target.closest('[data-act]');if(!b)return;
 const a=b.dataset.act,id=b.dataset.id;
 if(a==='who'){who=b.dataset.v;try{localStorage.setItem('who',who)}catch(e){}drawView();return}
 if(a==='tab'){S.msg=S.err=null;go(b.dataset.v);return}
 if(a==='shot'){const i=$('#ph');if(i)i.click();return}
 if(a==='scanloc'){locT=b.dataset.t;const i=$('#lc');if(i)i.click();return}
 if(a==='cd'){S.f[b.dataset.k]=S.codes[+b.dataset.i];S.msg=S.err=null;drawView();return}
 if(a==='move'){S.nlv='';S.move=id;S.use=null;S.msg=S.err=null;drawView();const i=$('#nl');if(i)i.focus();return}
 if(a==='use'){S.use=id;S.move=null;S.msg=S.err=null;drawView();return}
 if(a==='cancel'){S.move=S.use=null;S.dm=false;S.hd=null;drawView();return}
 if(a==='domove'){
  const p=S.p.find(x=>x.id===id),loc=($('#nl').value||'').trim();
  if(!p)return;
  if(!loc){note('Wpisz nową lokalizację.',1);drawView();return}
  if(loc===p.loc){note('Nowa lokalizacja jest taka sama jak obecna.',1);drawView();return}
  const w=writeBatch(db);w.update(doc(db,'pallets',id),{loc});logE(w,'move',p,p.loc,loc);w.commit().catch(fail);
  S.move=null;note(`Przesunięto paletę ${p.order||p.js} do ${loc}.`);drawView();return}
 if(a==='douse'){
  const p=S.p.find(x=>x.id===id);if(!p)return;
  const w=writeBatch(db);w.update(doc(db,'pallets',id),{status:'used'});logE(w,'use',p,p.loc,'');w.commit().catch(fail);
  S.use=null;note(`Paleta ${p.order||p.js} oznaczona jako zużyta.`);drawView();return}
 if(a==='doadd'){
  const o=$('#ao').value.trim(),j=$('#aj').value.trim(),l=$('#al').value.trim();
  if(!o&&!j){note('Podaj numer zlecenia lub numer partii (JS).',1);drawView();return}
  if(!l){note('Podaj lokalizację palety.',1);drawView();return}
  const w=writeBatch(db);addP(w,o,j,l);w.commit().catch(fail);
  S.f={o:'',j:'',l:''};S.codes=[];note(`Dodano paletę ${o||j} w lokalizacji ${l}.`);drawView();return}
 if(a==='hd'){S.hd=id;drawHist();return}
 if(a==='hdyes'){delPallet(b.dataset.pid);return}
 if(a==='demo'){S.dm='load';drawView();return}
 if(a==='del'){S.dm='del';drawView();return}
 if(a==='demoyes'){demo();S.dm=false;note('Dodano 50 przykładowych palet w 10 zleceniach.');drawView();return}
 if(a==='delyes'){delDemo();S.dm=false;note('Usunięto dane demonstracyjne.');drawView();return}
});
document.addEventListener('input',ev=>{
 const i=ev.target.id;
 if(i==='q'){S.q=ev.target.value;drawList()}
 if(i==='hq'){S.hq=ev.target.value;drawHist()}
 if(i==='nl')S.nlv=ev.target.value;
 const k={ao:'o',aj:'j',al:'l'}[i];if(k)S.f[k]=ev.target.value;
});
document.addEventListener('change',async ev=>{
 const f=ev.target.files&&ev.target.files[0];if(!f)return;
 if(ev.target.id==='lc'){
  const t=locT;ev.target.value='';
  const c=await readCode(f);
  if(!c.length){note('Nie odczytałem kodu lokalizacji. Wpisz ją ręcznie.',1);drawView();return}
  if(t==='nl')S.nlv=c[0];else S.f.l=c[0];
  note(`Odczytano lokalizację: ${c[0]}.`+(c.length>1?' Na zdjęciu było kilka kodów, użyto pierwszego.':' Sprawdź, czy się zgadza.'));drawView();return}
 if(ev.target.id==='ph'){
  ev.target.value='';
  const code=await readCode(f),rest=[];let jd=0,od=0;
  code.forEach(c=>{if(!jd&&/^JS/i.test(c)){S.f.j=c;jd=1}else if(!od&&/^\d+$/.test(c)){S.f.o=c;od=1}else rest.push(c)});
  S.codes=rest;
  if(code.length)note(`Odczytano kody: ${code.length}.`+(rest.length?' Wskaż poniżej, co oznacza reszta.':' Sprawdź numery przed dodaniem.'));
  else note('Nie odczytałem żadnego kodu kreskowego ani QR. Wpisz numery ręcznie.',1);
  drawView()}
});
drawView();
</script>
</body>
</html>
