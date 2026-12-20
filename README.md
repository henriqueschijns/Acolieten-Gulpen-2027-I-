# Acolieten-Gulpen-2027-I-
<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="utf-8">
<title>Acolieten Rooster · H1 2027</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#f6f2ea;--card:#fff;--ink:#241c15;--mute:#7a6d5f;--line:#e5dccd;--gold:#a8741a;--gold2:#d9a441;--ok:#2f7d4f;--okbg:#dff1e5;--no:#b23a3a;--nobg:#f7e2e2;--un:#8a5a0c;--unbg:#f7e7c2;--sp:#f3e6c8}
@media (prefers-color-scheme:dark){:root{--bg:#15110d;--card:#201a14;--ink:#f1e9dc;--mute:#a39583;--line:#372d22;--gold:#e0b050;--gold2:#f0c870;--ok:#6fcf97;--okbg:#1d3326;--no:#eb7a7a;--nobg:#3a2121;--un:#f0c870;--unbg:#3a2f18;--sp:#2e2412}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.45 system-ui,-apple-system,"Segoe UI",sans-serif;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}
.wrap{max-width:760px;margin:0 auto;padding:16px 14px 60px}
header{background:linear-gradient(135deg,#2a1d0e,#5a3d12 60%,#a8741a);color:#fff;border-radius:20px;padding:24px 22px;position:relative;overflow:hidden}
header:after{content:"✠";position:absolute;right:16px;top:-16px;font-size:130px;opacity:.12}
h1{margin:0 0 4px;font:600 26px Georgia,serif}header p{margin:0;opacity:.85;font-size:14px}
.live{display:inline-block;margin-top:10px;font-size:12px;background:rgba(255,255,255,.15);padding:3px 10px;border-radius:20px}
.panel{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:14px;margin-top:12px}
.panel h3{margin:0 0 8px;font-size:14px;color:var(--gold);text-transform:uppercase;letter-spacing:.7px}
.rules{margin:0;padding-left:18px;color:var(--mute);font-size:14px}.rules b{color:var(--ink)}
.me{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
select,input{border:1px solid var(--line);background:var(--bg);color:var(--ink);border-radius:10px;padding:9px 10px;font:inherit}
.btn{border:0;background:linear-gradient(135deg,var(--gold),var(--gold2));color:#fff;padding:9px 14px;border-radius:10px;font:600 14px inherit;cursor:pointer}
.mh{font:600 18px Georgia,serif;color:var(--gold);margin:22px 0 8px;text-transform:capitalize}
.card{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:12px 14px;margin-bottom:10px;border-left:5px solid var(--line)}
.card.sp{border-left-color:var(--gold2);background:linear-gradient(90deg,var(--sp),var(--card) 70%)}
.card.lk{opacity:.7}
.top{display:flex;justify-content:space-between;gap:8px;align-items:flex-start}
.d{font-weight:700}.n{font-size:13px;color:var(--mute)}.sp .n{color:var(--gold);font-weight:600}
.tag{font-size:11px;padding:3px 9px;border-radius:20px;background:var(--line);color:var(--mute);white-space:nowrap}
.tag.w{background:var(--nobg);color:var(--no)}
.p{display:flex;justify-content:space-between;align-items:center;gap:8px;padding:7px 0;border-top:1px dashed var(--line)}
.p .nm{font-weight:600}.p .nm.me{color:var(--gold)}
.seg{display:flex;background:var(--bg);border:1px solid var(--line);border-radius:12px;padding:2px}
.seg button{border:0;background:none;color:var(--mute);font:600 13px inherit;padding:6px 11px;border-radius:10px;cursor:pointer;min-width:42px}
.seg button:disabled{cursor:default;opacity:.35}
.seg button.on.y{background:var(--okbg);color:var(--ok)}.seg button.on.u{background:var(--unbg);color:var(--un)}.seg button.on.x{background:var(--nobg);color:var(--no)}
.seg button.on:disabled{opacity:1}
#toast{position:fixed;left:50%;bottom:calc(20px + env(safe-area-inset-bottom,0px));transform:translateX(-50%);background:#2a1d0e;color:#fff;padding:10px 16px;border-radius:12px;font-size:14px;display:none;max-width:90%;z-index:9}
</style>
</head>
<body>
<div class="wrap">
<header><h1>Acolieten Rooster</h1><p>Eerste halfjaar 2027 · zondagen en bijzondere missen. Schuif jezelf op ✓ aanwezig, ? onzeker of ✕ afwezig.</p><span class="live" id="live">Verbinden…</span></header>
<div class="panel"><h3>Spelregels</h3><ol class="rules">
<li>Je past alleen <b>je eigen</b> beschikbaarheid aan.</li>
<li>Wijzigen kan tot <b>één week voor de mis</b>. Daarna staat hij vast.</li>
<li>Moet het toch nog veranderen? Spreek het onderling af via WhatsApp, bellen, mail of in de app.</li>
<li>Dit is een schatting voor het halfjaar. Pas je beschikbaarheid aan zodra je meer weet.</li>
</ol></div>
<div class="panel"><h3>Wie ben jij?</h3><div class="me"><select id="who"></select><input id="nn" placeholder="Nieuw? Typ je naam" maxlength="20"><button class="btn" id="add">Toevoegen</button></div></div>
<main id="list"></main>
</div>
<div id="toast"></div>
<script>
const API="PLAK_HIER_JE_WEBAPP_URL";   // <-- URL van je Google Apps Script webapp (eindigt op /exec)
const BASE=["Henrique","Maxime"];
const NAMES={"2027-01-03":"Openbaring des Heren","2027-01-10":"Doop van de Heer","2027-03-21":"Palmzondag","2027-03-28":"Pasen","2027-05-16":"Pinksteren","2027-05-23":"Drie-eenheid","2027-05-30":"Sacramentsdag"};
const EXTRA={"2027-02-10":"Aswoensdag","2027-03-25":"Witte Donderdag","2027-03-26":"Goede Vrijdag (viering)","2027-03-27":"Paaswake","2027-05-06":"Hemelvaart"};
const DEFNO=["2027-01-17"],MND=["januari","februari","maart","april","mei","juni"];
const ev=[];
for(let d=new Date(Date.UTC(2027,0,3));d<=new Date(Date.UTC(2027,5,30));d.setUTCDate(d.getUTCDate()+7)){const k=d.toISOString().slice(0,10);ev.push({k,n:NAMES[k]||"Zondag",sp:!!NAMES[k],wk:false})}
for(const k in EXTRA){const w=new Date(k+"T12:00:00Z").getUTCDay();ev.push({k,n:EXTRA[k],sp:true,wk:w>=1&&w<=5})}
ev.sort((a,b)=>a.k<b.k?-1:1);
const $=s=>document.querySelector(s);
const esc=s=>String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const slug=n=>n.normalize("NFD").replace(/[\u0300-\u036f]/g,"").toLowerCase().replace(/[^a-z0-9]/g,"")||"x";
const fmt=(k,o)=>new Date(k+"T12:00:00").toLocaleDateString("nl-NL",o||{weekday:"short",day:"numeric",month:"short"});
const ls={get(k){try{return localStorage.getItem(k)||""}catch(e){return""}},set(k,v){try{localStorage.setItem(k,v)}catch(e){}}};
let st={},extra={},me=ls.get("acme"),busy=0;
const names=()=>{const m={};BASE.concat(Object.values(extra)).forEach(n=>m[slug(n)]=n);return m};
const def=e=>DEFNO.includes(e.k)?"x":e.wk?"u":"y";
const get=(e,s)=>st[e.k+"|"+s]||def(e);
const lockDay=()=>new Date(Date.now()+7*864e5).toLocaleDateString("sv",{timeZone:"Europe/Amsterdam"});
const locked=e=>e.k<=lockDay();
function toast(t){const x=$("#toast");x.textContent=t;x.style.display="block";clearTimeout(toast.t);toast.t=setTimeout(()=>x.style.display="none",4000)}
const live=t=>$("#live").textContent=t;
const ok=()=>API.startsWith("https://");
async function send(o){
 if(!ok()){toast("Nog niet gekoppeld: zie de stappen");return false}
 let c=ls.get("accode");if(!c){c=prompt("Groepscode (vraag ze aan de beheerder):")||"";if(!c)return false;ls.set("accode",c)}
 o.code=c;busy++;
 try{const r=await fetch(API,{method:"POST",headers:{"Content-Type":"text/plain;charset=utf-8"},body:JSON.stringify(o)});const j=await r.json();
  if(!j.ok){toast(j.error=="code"?"Verkeerde groepscode":j.error);if(j.error=="code")ls.set("accode","");busy--;await load();return false}}
 catch(e){toast("Opslaan mislukt. Check je internet.");busy--;await load();return false}
 busy--;await load();return true;
}
function set(e,s,v){st[e.k+"|"+s]=v;render();send({type:"set",date:e.k,person:names()[s],status:v})}
$("#add").onclick=async()=>{const v=$("#nn").value.trim();if(!v)return;const s=slug(v);extra[s]=v;me=s;ls.set("acme",s);$("#nn").value="";who();render();await send({type:"person",person:v})};
function who(){const m=names();$("#who").innerHTML='<option value="">Kies je naam…</option>'+Object.keys(m).map(s=>`<option value="${s}"${s==me?" selected":""}>${esc(m[s])}</option>`).join("")}
$("#who").onchange=e=>{me=e.target.value;ls.set("acme",me);render()};
function render(){
 const m=names(),sl=Object.keys(m);let h="",cur=-1;
 ev.forEach(e=>{
  const mo=+e.k.slice(5,7)-1;if(mo!=cur){cur=mo;h+=`<div class="mh">${MND[mo]}</div>`}
  const lk=locked(e),yes=sl.filter(s=>get(e,s)=="y").length;
  const until=new Date(new Date(e.k+"T12:00:00").getTime()-8*864e5).toISOString().slice(0,10);
  h+=`<div class="card${e.sp?" sp":""}${lk?" lk":""}"><div class="top"><div><div class="d">${esc(fmt(e.k))}</div><div class="n">${esc(e.n)}${e.wk?" · doordeweeks":""}</div></div><div style="text-align:right"><span class="tag">${lk?"🔒 vergrendeld":"open t/m "+esc(fmt(until,{day:"numeric",month:"short"}))}</span>${yes==0?'<div style="margin-top:4px"><span class="tag w">niemand beschikbaar</span></div>':""}</div></div>`;
  sl.forEach(s=>{const v=get(e,s),mine=s==me,en=!lk&&mine;
   const b=(c,t)=>`<button class="${c}${v==t?" on":""}"${en?"":" disabled"} data-e="${e.k}" data-s="${s}" data-v="${t}">${{y:"✓",u:"?",x:"✕"}[t]}</button>`;
   h+=`<div class="p"><span class="nm${mine?" me":""}">${esc(m[s])}${mine?" (jij)":""}</span><div class="seg">${b("y","y")}${b("u","u")}${b("x","x")}</div></div>`});
  h+="</div>"});
 $("#list").innerHTML=h;
}
$("#list").onclick=e=>{const b=e.target.closest("button[data-v]");if(!b||b.disabled)return;set(ev.find(x=>x.k==b.dataset.e),b.dataset.s,b.dataset.v)};
async function load(){
 if(!ok()){live("Nog niet gekoppeld");return}
 if(busy)return;
 try{const r=await fetch(API);const j=await r.json();st={};extra={};
  j.rows.forEach(x=>{if(x.date=="_people")extra[slug(x.person)]=x.person;else st[x.date+"|"+slug(x.person)]=x.status});
  who();render();live("● Live gedeeld")}catch(e){live("Laden mislukt")}
}
who();render();load();setInterval(load,20000);
</script>
</body>
</html>
