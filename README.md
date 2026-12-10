# Kelas-kas.html

<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="utf-8">
<title>Kelas XI IPA 2: Struktur dan Uang Kas</title>
<meta name="claude:search" content="Website kelas untuk melihat dan mengubah struktur organisasi kelas (wali kelas, ketua, bendahara, seksi) serta mencatat uang kas masuk dan keluar. Ada laporan bulanan, grafik, dan status iuran tiap siswa. Mirip aplikasi buku kas kelas atau bagan struktur organisasi sekolah.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@400;600;800&display=swap">
<style>
:root{--bg:#f3f6f2;--card:#fff;--ink:#1b2a28;--mut:#5b6b68;--line:#d8e0dc;--acc:#0e7c66;--accT:#fff;--in:#0e7c66;--out:#c2410c;--soft:#e2f0ea;color-scheme:light dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0f1715;--card:#17211f;--ink:#e8f0ed;--mut:#9ab0aa;--line:#2a3a36;--acc:#3fc3a2;--accT:#06231c;--in:#4cd1ae;--out:#f2905f;--soft:#1e302b}}
:root[data-theme="dark"]{--bg:#0f1715;--card:#17211f;--ink:#e8f0ed;--mut:#9ab0aa;--line:#2a3a36;--acc:#3fc3a2;--accT:#06231c;--in:#4cd1ae;--out:#f2905f;--soft:#1e302b}
*,*::before,*::after{box-sizing:inherit}
html{height:auto}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 "Bricolage Grotesque",system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
.wrap{max-width:760px;margin:0 auto;padding:20px 16px 48px}
h1{font-size:1.7rem;line-height:1.15;margin:0 0 4px;font-weight:800}
h2{font-size:1.15rem;margin:0 0 12px}
.sub{color:var(--mut);margin:0 0 18px}
.saldo{background:var(--acc);color:var(--accT);border-radius:16px;padding:18px 20px;margin-bottom:16px}
.saldo small{opacity:.85}
.saldo b{display:block;font-size:2.4rem;line-height:1.1;font-weight:800;margin:2px 0 8px}
.saldo .io{display:flex;gap:20px;flex-wrap:wrap;font-size:.95rem}
nav{display:flex;gap:6px;background:var(--soft);padding:5px;border-radius:12px;margin-bottom:16px}
nav button{flex:1;border:0;background:none;color:var(--ink);font:inherit;font-weight:600;padding:10px 6px;border-radius:9px;cursor:pointer}
nav button[aria-selected="true"]{background:var(--card);box-shadow:0 1px 2px #0003}
button:focus-visible,input:focus-visible,select:focus-visible{outline:3px solid var(--acc);outline-offset:2px}
section{display:none}section.on{display:block}
.card{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:16px;margin-bottom:16px}
.lv{display:flex;justify-content:center;gap:10px;flex-wrap:wrap;position:relative}
.lv+.lv{margin-top:26px}
.lv+.lv::before{content:"";position:absolute;top:-26px;left:50%;height:26px;border-left:2px solid var(--line)}
.node{font:inherit;color:var(--ink);background:var(--card);border:2px solid var(--line);border-radius:10px;padding:8px 12px;text-align:center;cursor:pointer;min-width:132px}
.node b{display:block;font-size:.9rem}.node span{font-size:.82rem;color:var(--mut)}
.node[aria-pressed="true"]{border-color:var(--acc);background:var(--soft)}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:end}
label{display:flex;flex-direction:column;font-size:.85rem;color:var(--mut);gap:3px;flex:1;min-width:130px}
input,select{font:inherit;color:var(--ink);background:var(--bg);border:1px solid var(--line);border-radius:8px;padding:9px 10px;width:100%}
.btn{font:inherit;font-weight:600;background:var(--acc);color:var(--accT);border:0;border-radius:8px;padding:10px 16px;cursor:pointer}
.btn.ghost{background:none;color:var(--ink);border:1px solid var(--line)}
.chips{display:flex;flex-wrap:wrap;gap:6px;margin-bottom:12px}
.chip{background:var(--soft);border-radius:99px;padding:4px 6px 4px 12px;font-size:.9rem;display:inline-flex;gap:4px;align-items:center}
.chip button{border:0;background:none;color:var(--mut);cursor:pointer;font-size:1rem;padding:0 6px}
.err{color:var(--out);min-height:1.4em;margin:8px 0 0;font-size:.9rem}
.filter{display:flex;gap:6px;margin:4px 0 10px}
.filter button{font:inherit;border:1px solid var(--line);background:none;color:var(--ink);border-radius:99px;padding:5px 14px;cursor:pointer}
.filter button[aria-pressed="true"]{background:var(--acc);color:var(--accT);border-color:var(--acc)}
.tx{display:flex;gap:10px;align-items:center;padding:10px 0;border-top:1px solid var(--line)}
.tx .t{flex:1;min-width:0}.tx .t small{color:var(--mut);display:block}
.tx .a{font-weight:700;white-space:nowrap}
.in{color:var(--in)}.out{color:var(--out)}
.tx button{border:0;background:none;color:var(--mut);cursor:pointer;font:inherit;font-size:.85rem}
.sum{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-bottom:16px}
.sum div{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:10px}
.sum small{color:var(--mut);display:block;font-size:.8rem}.sum b{font-size:1.05rem}
.chart{display:flex;gap:8px;align-items:flex-end;height:150px;overflow-x:auto;padding-bottom:2px}
.col{flex:1;min-width:52px;border:0;background:none;font:inherit;color:var(--ink);cursor:pointer;display:flex;flex-direction:column;align-items:center;justify-content:flex-end;height:100%;border-radius:8px;padding:2px}
.col[aria-pressed="true"]{background:var(--soft)}
.bars{display:flex;gap:3px;align-items:flex-end;flex:1}
.bars i{width:16px;border-radius:4px 4px 0 0;display:block;min-height:2px}
.col small{font-size:.78rem;color:var(--mut)}
.leg{font-size:.85rem;color:var(--mut);margin:8px 0 0}
.bar{height:8px;background:var(--line);border-radius:9px;overflow:hidden;margin:6px 0 4px}
.bar i{display:block;height:100%;background:var(--acc)}
.st{padding:10px 0;border-top:1px solid var(--line);display:flex;gap:10px;align-items:center}
.st .n{flex:1}.tag{font-size:.8rem;border-radius:99px;padding:2px 10px;background:var(--soft)}
.tag.bad{color:var(--out)}
@media(max-width:420px){.sum{grid-template-columns:1fr}.saldo b{font-size:2rem}}
@media(prefers-reduced-motion:no-preference){.node,.btn{transition:transform .12s}.node:active,.btn:active{transform:scale(.97)}}
</style>
</head>
<body>
<div class="wrap">
  <h1>Kelas XI IPA 2</h1>
  <p class="sub">Tahun ajaran 2026/2027. Struktur pengurus dan buku kas kelas.</p>

  <div class="saldo" aria-live="polite">
    <small>Saldo kas sekarang</small>
    <b id="saldo">Rp0</b>
    <div class="io"><span>Total masuk: <strong id="tin"></strong></span><span>Total keluar: <strong id="tout"></strong></span></div>
  </div>

  <nav role="tablist" aria-label="Menu">
    <button role="tab" data-tab="struktur" aria-selected="true">Struktur</button>
    <button role="tab" data-tab="kas" aria-selected="false">Uang kas</button>
    <button role="tab" data-tab="laporan" aria-selected="false">Laporan</button>
  </nav>

  <section id="struktur" class="on">
    <div class="card">
      <h2>Bagan pengurus</h2>
      <div id="tree"></div>
    </div>
    <div class="card" id="editor"></div>
    <div class="card">
      <h2>Daftar siswa (<span id="mc"></span>)</h2>
      <div class="chips" id="members"></div>
      <div class="row">
        <label>Tambah siswa<input id="newm" placeholder="Nama lengkap"></label>
        <button class="btn" id="addm">Tambah</button>
      </div>
    </div>
  </section>

  <section id="kas">
    <div class="card">
      <h2>Catat transaksi</h2>
      <div class="row">
        <label>Jenis<select id="f-k"><option value="in">Uang masuk</option><option value="out">Uang keluar</option></select></label>
        <label>Tanggal<input type="date" id="f-d"></label>
      </div>
      <div class="row" style="margin-top:8px">
        <label style="flex:2">Keterangan<input id="f-t" placeholder="Contoh: Iuran Desember"></label>
        <label>Jumlah (Rp)<input id="f-a" type="number" min="0" step="1000" inputmode="numeric" placeholder="20000"></label>
      </div>
      <div class="row" style="margin-top:8px" id="f-mrow">
        <label>Dari siswa (opsional)<select id="f-m"></select></label>
        <button class="btn" id="f-save">Simpan transaksi</button>
      </div>
      <p class="err" id="f-err" role="alert"></p>
    </div>
    <div class="card">
      <h2>Riwayat</h2>
      <div class="filter" id="filter">
        <button data-f="all" aria-pressed="true">Semua</button>
        <button data-f="in" aria-pressed="false">Masuk</button>
        <button data-f="out" aria-pressed="false">Keluar</button>
      </div>
      <div id="list"></div>
    </div>
  </section>

  <section id="laporan">
    <div class="card">
      <div class="row">
        <label>Bulan laporan<select id="r-m"></select></label>
      </div>
    </div>
    <div class="sum">
      <div><small>Masuk bulan ini</small><b class="in" id="r-in"></b></div>
      <div><small>Keluar bulan ini</small><b class="out" id="r-out"></b></div>
      <div><small>Saldo akhir bulan</small><b id="r-bal"></b></div>
    </div>
    <div class="card">
      <h2>Kas per bulan</h2>
      <div class="chart" id="chart"></div>
      <p class="leg"><span class="in">■</span> masuk &nbsp; <span class="out">■</span> keluar. Ketuk batang untuk memilih bulan.</p>
    </div>
    <div class="card">
      <h2>Status iuran (<span id="iuran"></span> per siswa)</h2>
      <div class="bar"><i id="pbar"></i></div>
      <p class="leg" id="ptxt"></p>
      <div id="status"></div>
    </div>
  </section>
</div>

<script>
const $=s=>document.querySelector(s);
const rp=n=>(n<0?"-":"")+"Rp"+Math.abs(n).toLocaleString("id-ID");
const IURAN=20000;
const MON=["Januari","Februari","Maret","April","Mei","Juni","Juli","Agustus","September","Oktober","November","Desember"];
const esc=s=>String(s).replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const mlabel=k=>MON[+k.slice(5)-1]+" "+k.slice(0,4);

function makeDefault(){
  const members=["Dimas Pratama","Salsabila Putri","Nadia Rahma","Aulia Nurfadilla","Rizky Ramadhan","Bagas Saputra","Citra Lestari","Farhan Maulana","Intan Permata","Yoga Wijaya"];
  const roles=[
    {id:"wali",lv:0,t:"Wali kelas",n:"Bu Ratna Sari, S.Pd.",d:"Membimbing kelas dan menyetujui pengeluaran kas di atas Rp100.000."},
    {id:"ketua",lv:1,t:"Ketua kelas",n:"Dimas Pratama",d:"Memimpin kelas, mewakili kelas dalam rapat OSIS, dan memimpin piket."},
    {id:"wakil",lv:2,t:"Wakil ketua",n:"Salsabila Putri",d:"Menggantikan ketua saat berhalangan dan mengawasi program kerja."},
    {id:"sek",lv:2,t:"Sekretaris",n:"Nadia Rahma",d:"Mencatat absensi, notulen rapat, dan surat-surat kelas."},
    {id:"ben",lv:2,t:"Bendahara",n:"Aulia Nurfadilla",d:"Menagih iuran, mencatat kas masuk dan keluar, dan menyusun laporan tiap bulan."},
    {id:"bersih",lv:3,t:"Seksi kebersihan",n:"Citra Lestari",d:"Mengatur jadwal piket dan menjaga kebersihan ruang kelas."},
    {id:"aman",lv:3,t:"Seksi keamanan",n:"Rizky Ramadhan",d:"Menjaga barang kelas dan mengunci ruangan sepulang sekolah."},
    {id:"alat",lv:3,t:"Seksi perlengkapan",n:"Bagas Saputra",d:"Mengurus spidol, penghapus, dan alat belajar bersama."},
    {id:"seni",lv:3,t:"Seksi acara",n:"Intan Permata",d:"Menyiapkan acara kelas dan kejutan ulang tahun."}
  ];
  const tx=[];let i=1;
  [[9,10],[10,9],[11,9],[12,4]].forEach(([mo,c])=>members.slice(0,c).forEach((n,j)=>tx.push({id:i++,d:`2026-${String(mo).padStart(2,"0")}-0${3+j%4}`,k:"in",t:"Iuran "+MON[mo-1],a:IURAN,m:n})));
  tx.push({id:i++,d:"2026-09-12",k:"out",t:"Spidol dan penghapus papan tulis",a:35000,m:""});
  tx.push({id:i++,d:"2026-10-08",k:"out",t:"Fotokopi soal latihan",a:25000,m:""});
  tx.push({id:i++,d:"2026-10-20",k:"out",t:"Sapu, pel, dan kain lap",a:60000,m:""});
  tx.push({id:i++,d:"2026-11-14",k:"out",t:"Kado ulang tahun Bu Ratna",a:100000,m:""});
  return {roles,members,tx};
}
let S=null;
try{S=JSON.parse(localStorage.getItem("kelas-v1"))}catch(e){}
if(!S||!S.roles||!S.tx)S=makeDefault();
const save=()=>{try{localStorage.setItem("kelas-v1",JSON.stringify(S))}catch(e){}};
let sel="ben",flt="all",armed=null,rep=null;
const today=()=>{const d=new Date();return d.getFullYear()+"-"+String(d.getMonth()+1).padStart(2,"0")+"-"+String(d.getDate()).padStart(2,"0")};
const nextId=()=>S.tx.reduce((m,t)=>Math.max(m,t.id),0)+1;

function renderTree(){
  $("#tree").innerHTML=[0,1,2,3].map(l=>`<div class="lv">${S.roles.filter(r=>r.lv===l).map(r=>`<button class="node" data-role="${r.id}" aria-pressed="${r.id===sel}"><b>${esc(r.t)}</b><span>${esc(r.n)}</span></button>`).join("")}</div>`).join("");
  const r=S.roles.find(x=>x.id===sel);
  $("#editor").innerHTML=`<h2>${esc(r.t)}</h2><p class="sub" style="margin-bottom:12px">${esc(r.d)}</p>
  <div class="row"><label>Dijabat oleh<select id="e-n">${S.members.concat(r.n&&!S.members.includes(r.n)?[r.n]:[]).map(m=>`<option ${m===r.n?"selected":""}>${esc(m)}</option>`).join("")}</select></label>
  <button class="btn" id="e-save">Simpan jabatan</button></div><p class="err" id="e-msg" style="color:var(--in)"></p>`;
}
function renderMembers(){
  $("#mc").textContent=S.members.length;
  $("#members").innerHTML=S.members.map((m,i)=>`<span class="chip">${esc(m)}<button data-rm="${i}" aria-label="Hapus ${esc(m)}">×</button></span>`).join("");
  $("#f-m").innerHTML=`<option value="">Tanpa nama</option>`+S.members.map(m=>`<option>${esc(m)}</option>`).join("");
}
const tot=(k,f)=>S.tx.filter(t=>t.k===k&&(!f||f(t))).reduce((s,t)=>s+t.a,0);
function renderTop(){
  const i=tot("in"),o=tot("out");
  $("#saldo").textContent=rp(i-o);$("#tin").textContent=rp(i);$("#tout").textContent=rp(o);
}
function renderList(){
  const rows=S.tx.filter(t=>flt==="all"||t.k===flt).sort((a,b)=>b.d.localeCompare(a.d)||b.id-a.id);
  $("#list").innerHTML=rows.length?rows.map(t=>`<div class="tx"><div class="t">${esc(t.t)}<small>${t.d.split("-").reverse().join("/")}${t.m?" dari "+esc(t.m):""}</small></div><span class="a ${t.k}">${t.k==="in"?"+":"-"}${rp(t.a)}</span><button data-del="${t.id}">${armed===t.id?"Yakin hapus?":"Hapus"}</button></div>`).join(""):`<p class="sub">Belum ada transaksi. Isi formulir di atas untuk mencatat yang pertama.</p>`;
}
function months(){
  const s=new Set(S.tx.map(t=>t.d.slice(0,7)));s.add(today().slice(0,7));
  return [...s].sort();
}
function renderReport(){
  const ms=months();if(!rep||!ms.includes(rep))rep=ms[ms.length-1];
  $("#r-m").innerHTML=ms.map(m=>`<option value="${m}" ${m===rep?"selected":""}>${mlabel(m)}</option>`).join("");
  const mi=tot("in",t=>t.d.startsWith(rep)),mo=tot("out",t=>t.d.startsWith(rep));
  const bal=tot("in",t=>t.d.slice(0,7)<=rep)-tot("out",t=>t.d.slice(0,7)<=rep);
  $("#r-in").textContent=rp(mi);$("#r-out").textContent=rp(mo);$("#r-bal").textContent=rp(bal);
  const data=ms.map(m=>[m,tot("in",t=>t.d.startsWith(m)),tot("out",t=>t.d.startsWith(m))]);
  const max=Math.max(1,...data.flat().filter(x=>typeof x==="number"));
  $("#chart").innerHTML=data.map(([m,i,o])=>`<button class="col" data-m="${m}" aria-pressed="${m===rep}" aria-label="${mlabel(m)}: masuk ${rp(i)}, keluar ${rp(o)}"><div class="bars"><i style="height:${i/max*100}%;background:var(--in)"></i><i style="height:${o/max*100}%;background:var(--out)"></i></div><small>${MON[+m.slice(5)-1].slice(0,3)}</small></button>`).join("");
  $("#iuran").textContent=rp(IURAN);
  const paid=S.members.map(n=>[n,tot("in",t=>t.m===n&&t.t.startsWith("Iuran")&&t.d.startsWith(rep))]);
  const done=paid.filter(p=>p[1]>=IURAN).length;
  $("#pbar").style.width=(S.members.length?done/S.members.length*100:0)+"%";
  $("#ptxt").textContent=`${done} dari ${S.members.length} siswa sudah lunas bulan ${mlabel(rep)}.`;
  $("#status").innerHTML=paid.map(([n,a])=>`<div class="st"><span class="n">${esc(n)}</span>${a>=IURAN?`<span class="tag">Lunas</span>`:`<span class="tag bad">${a?"Kurang "+rp(IURAN-a):"Belum bayar"}</span><button class="btn ghost" data-pay="${esc(n)}">Catat lunas</button>`}</div>`).join("");
}
function renderAll(){renderTree();renderMembers();renderTop();renderList();renderReport()}

document.addEventListener("click",e=>{
  const b=e.target.closest("button");if(!b)return;
  if(b.dataset.tab){
    document.querySelectorAll("nav button").forEach(x=>x.setAttribute("aria-selected",x===b));
    document.querySelectorAll("section").forEach(s=>s.classList.toggle("on",s.id===b.dataset.tab));
  }else if(b.dataset.role){sel=b.dataset.role;renderTree()}
  else if(b.id==="e-save"){
    S.roles.find(r=>r.id===sel).n=$("#e-n").value;save();renderTree();$("#e-msg").textContent="Jabatan disimpan.";
  }else if(b.dataset.rm!==undefined){
    const n=S.members[+b.dataset.rm];S.members.splice(+b.dataset.rm,1);save();renderMembers();renderReport();
  }else if(b.id==="addm"){
    const v=$("#newm").value.trim();if(!v||S.members.includes(v))return;
    S.members.push(v);$("#newm").value="";save();renderAll();
  }else if(b.dataset.f){
    flt=b.dataset.f;document.querySelectorAll("#filter button").forEach(x=>x.setAttribute("aria-pressed",x===b));renderList();
  }else if(b.dataset.del){
    const id=+b.dataset.del;
    if(armed===id){S.tx=S.tx.filter(t=>t.id!==id);armed=null;save();renderAll()}else{armed=id;renderList()}
  }else if(b.id==="f-save"){
    const t=$("#f-t").value.trim(),a=+$("#f-a").value,d=$("#f-d").value,k=$("#f-k").value;
    if(!d||!t||!(a>0)){$("#f-err").textContent="Lengkapi tanggal, keterangan, dan jumlah lebih dari 0.";return}
    if(k==="out"&&a>tot("in")-tot("out")){$("#f-err").textContent="Saldo kas tidak cukup untuk pengeluaran ini.";return}
    S.tx.push({id:nextId(),d,k,t,a,m:k==="in"?$("#f-m").value:""});
    $("#f-t").value="";$("#f-a").value="";$("#f-err").textContent="";save();renderAll();
  }else if(b.dataset.m){rep=b.dataset.m;renderReport()}
  else if(b.dataset.pay){
    const n=b.dataset.pay,got=tot("in",t=>t.m===n&&t.t.startsWith("Iuran")&&t.d.startsWith(rep));
    const d=rep===today().slice(0,7)?today():rep+"-28";
    S.tx.push({id:nextId(),d,k:"in",t:"Iuran "+MON[+rep.slice(5)-1],a:IURAN-got,m:n});save();renderAll();
  }
});
$("#r-m").addEventListener("change",e=>{rep=e.target.value;renderReport()});
$("#f-k").addEventListener("change",e=>{$("#f-mrow label").style.display=e.target.value==="in"?"":"none"});
$("#f-d").value=today();
renderAll();
</script>
</body>
</html>
