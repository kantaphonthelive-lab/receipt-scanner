<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="utf-8">
<title>สแกนใบเสร็จ</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
:root{--bg:#f6f7f9;--card:#fff;--tx:#1d2430;--mut:#6b7585;--bd:#dde1e8;--pri:#2563eb;--ok:#16a34a;--err:#dc2626}
@media (prefers-color-scheme:dark){:root{--bg:#14171c;--card:#1d222a;--tx:#e8ebf0;--mut:#9aa4b2;--bd:#323946;--pri:#5b8def;--ok:#34c05f;--err:#f26b6b;color-scheme:dark}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.5 "Noto Sans Thai",system-ui,-apple-system,sans-serif}
main{max-width:760px;margin:0 auto;padding:16px}
h1{font-size:1.3rem;margin:4px 0 12px}
.drop{display:block;width:100%;border:2px dashed var(--bd);border-radius:14px;padding:26px 16px;text-align:center;background:var(--card);cursor:pointer;overflow:hidden}
.drop.over{border-color:var(--pri)}
.drop .ic{display:block;font-size:2rem;line-height:1.2}
.drop b{display:block;font-size:1.05rem;margin:4px 0}
.drop span.s{display:block;color:var(--mut);font-size:.9rem}
button{font:inherit;border:1px solid var(--bd);background:var(--card);color:var(--tx);border-radius:10px;padding:8px 14px;cursor:pointer}
button.pri{background:var(--pri);border-color:var(--pri);color:#fff}
button.ok{background:var(--ok);border-color:var(--ok);color:#fff}
button:disabled{opacity:.5}
.card{background:var(--card);border:1px solid var(--bd);border-radius:14px;padding:14px;margin-top:14px}
.card.done{border-color:var(--ok)}
.head{display:flex;gap:12px}
.head img{width:72px;height:96px;object-fit:cover;border-radius:8px;border:1px solid var(--bd);background:var(--bd)}
.meta{flex:1;min-width:0}
.meta input{width:100%;margin-top:4px}
.st{font-size:.85rem;color:var(--mut)}
.st.err{color:var(--err)}
input{font:inherit;color:var(--tx);background:transparent;border:1px solid var(--bd);border-radius:8px;padding:6px 8px;min-width:0}
.items{margin-top:10px;display:grid;gap:10px}
.row{display:grid;grid-template-columns:auto 90px auto 1fr auto;gap:6px;align-items:center;padding:2px}
.row .nm{grid-column:1/-1}
.row.ck{background:color-mix(in srgb,var(--ok) 12%,transparent);border-radius:10px;outline:4px solid color-mix(in srgb,var(--ok) 12%,transparent)}
.row.ck .nm{text-decoration:line-through;opacity:.65}
.cb{width:26px;height:26px;accent-color:var(--ok);margin:0}
.qty{display:flex;align-items:center;gap:4px}
.qty button{padding:4px 11px;font-size:1.1rem}
.qty span{min-width:24px;text-align:center}
.lt{text-align:right;min-width:64px}
.tot{display:flex;justify-content:space-between;margin-top:12px;font-weight:600;gap:8px}
.act{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
.sum{position:sticky;bottom:8px;margin-top:16px;background:var(--card);border:1px solid var(--bd);border-radius:14px;padding:12px;display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap}
.hide{display:none}
.x{color:var(--err)}
</style>
</head>
<body>
<main>
<h1>🧾 โปรแกรมสแกนใบเสร็จ</h1>
<label class="drop" id="drop">
  <span class="ic">📷</span>
  <b>แตะเพื่อเลือกรูปใบเสร็จ</b>
  <span class="s">เลือกได้หลายรูปพร้อมกัน (ไม่ต้องใส่ API key)</span>
  <input id="file" type="file" accept="image/*,.heic,.heif" multiple hidden>
</label>
<div id="msg" class="st err"></div>
<div id="list"></div>
<div class="sum hide" id="sum">
  <div id="sumtxt"></div>
  <button class="pri" id="csv">ดาวน์โหลด CSV (ใบที่ยืนยันแล้ว)</button>
</div>
</main>
<script src="https://cdnjs.cloudflare.com/ajax/libs/heic2any/0.0.4/heic2any.min.js"></script>
<script>
// หากเอาไฟล์นี้ไปเปิดแยกโดเมนหรือแพ็กเป็น APK ให้เปลี่ยนเป็น URL จริงของเซิร์ฟเวอร์ เช่น "https://your-proxy.onrender.com/api/scan-receipt"
const API_URL = "/api/scan-receipt";

const $=s=>document.querySelector(s);
const receipts=[];let nid=1;
const fmt=n=>(Number(n)||0).toLocaleString('th-TH',{minimumFractionDigits:2,maximumFractionDigits:2});

$('#file').onchange=e=>{addFiles(e.target.files);e.target.value=''};
const drop=$('#drop');
['dragover','dragenter'].forEach(ev=>drop.addEventListener(ev,e=>{e.preventDefault();drop.classList.add('over')}));
['dragleave','drop'].forEach(ev=>drop.addEventListener(ev,e=>{e.preventDefault();drop.classList.remove('over')}));
drop.addEventListener('drop',e=>addFiles(e.dataTransfer.files));

async function shrink(file){
  try{
    const bmp=await createImageBitmap(file);
    const s=Math.min(1,1800/Math.max(bmp.width,bmp.height));
    const c=document.createElement('canvas');c.width=bmp.width*s;c.height=bmp.height*s;
    c.getContext('2d').drawImage(bmp,0,0,c.width,c.height);
    return await new Promise(r=>c.toBlob(r,'image/jpeg',.85));
  }catch(e){return file}
}
const isHeic=f=>/hei[cf]/i.test(f.type)||/\.hei[cf]$/i.test(f.name);
async function toJpg(f){
  if(isHeic(f)&&window.heic2any){
    const o=await heic2any({blob:f,toType:'image/jpeg',quality:.9});
    return await shrink(Array.isArray(o)?o[0]:o);
  }
  return await shrink(f);
}
const toB64=b=>new Promise((res,rej)=>{const r=new FileReader();r.onload=()=>res(r.result.split(',')[1]);r.onerror=rej;r.readAsDataURL(b)});

function addFiles(fs){
  [...fs].forEach(async f=>{
    const r={id:nid++,name:f.name.replace(/\.[^.]+$/,'')+'.jpg',url:'',store:'',date:'',items:[],status:'wait',msg:'กำลังแปลงไฟล์เป็น JPG...',done:false};
    receipts.push(r);render();
    let j=f;
    try{j=await toJpg(f)}catch(e){j=f}
    r.blob=j;r.url=URL.createObjectURL(j);r.msg='กำลังอ่านใบเสร็จ...';render();
    scan(r,j);
  });
}

async function scan(r,blob){
  try{
    const imageBase64=await toB64(blob);
    const res=await fetch(API_URL,{
      method:'POST',
      headers:{'content-type':'application/json'},
      body:JSON.stringify({imageBase64,mimeType:'image/jpeg'})
    });
    const j=await res.json();
    if(!res.ok)throw new Error(j.error||('รหัสผิดพลาด '+res.status));
    r.store=j.store||'';r.date=j.date||'';r.total=Number(j.total)||0;
    r.items=(j.items||[]).map(i=>({name:String(i.name||''),price:Number(i.price)||0,qty:Number(i.qty)||1}));
    r.status='ok';r.msg=r.items.length?'อ่านเสร็จแล้ว ตรวจสอบและแก้ไขได้':'ไม่พบรายการสินค้า เพิ่มเองได้';
  }catch(e){r.status='err';r.msg='อ่านไม่สำเร็จ ('+e.message+') — กรอกเองได้'}
  render();
}
const sumOf=r=>r.items.reduce((a,i)=>a+i.price*i.qty,0);
function btn(t,f){const b=document.createElement('button');b.textContent=t;b.onclick=f;return b}
function inp(ph,v,f,r,k){const e=document.createElement('input');e.placeholder=ph;e.value=v;e.dataset.k=k;e.dataset.r=r.id;e.oninput=()=>f(e.value);return e}
function save(name,blob){const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download=name;document.body.append(a);a.click();a.remove()}
function upd(r,c){c.querySelector('.tv').textContent=fmt(sumOf(r))+' บาท';
  c.querySelectorAll('.row').forEach((w,ix)=>{const i=r.items[ix];if(i)w.querySelector('.lt').textContent=fmt(i.price*i.qty)})}

function render(){
  const list=$('#list');
  const focus=document.activeElement;
  const key=focus&&focus.dataset&&focus.dataset.k;
  const fr=focus&&focus.dataset&&focus.dataset.r;
  list.innerHTML='';
  receipts.forEach(r=>{
    const c=document.createElement('div');c.className='card'+(r.done?' done':'');
    const h=document.createElement('div');h.className='head';
    const im=document.createElement('img');if(r.url)im.src=r.url;h.append(im);
    const m=document.createElement('div');m.className='meta';
    const st=document.createElement('div');st.className='st'+(r.status==='err'?' err':'');
    st.textContent=(r.done?'✅ ยืนยันแล้ว — ':'')+r.msg;
    m.append(st,inp('ชื่อร้าน',r.store,v=>r.store=v,r,'s'),inp('วันที่',r.date,v=>r.date=v,r,'d'));
    h.append(m);c.append(h);
    const it=document.createElement('div');it.className='items';
    r.items.forEach((i,ix)=>{
      const w=document.createElement('div');w.className='row'+(i.ok?' ck':'');
      const n=inp('ชื่อสินค้า',i.name,v=>i.name=v,r,'n'+ix);n.className='nm';
      const cb=document.createElement('input');cb.type='checkbox';cb.className='cb';cb.checked=!!i.ok;cb.title='ตรวจแล้ว';
      cb.onchange=()=>{i.ok=cb.checked;render()};
      const p=inp('ราคา',i.price,v=>{i.price=parseFloat(v)||0;upd(r,c)},r,'p'+ix);p.type='number';p.step='0.01';p.inputMode='decimal';
      const q=document.createElement('div');q.className='qty';
      const qs=document.createElement('span');qs.textContent=i.qty;
      q.append(btn('−',()=>{if(i.qty>1){i.qty--;render()}}),qs,btn('+',()=>{i.qty++;render()}));
      const lt=document.createElement('div');lt.className='lt';lt.textContent=fmt(i.price*i.qty);
      const del=btn('🗑',()=>{r.items.splice(ix,1);render()});del.className='x';
      w.append(n,cb,p,q,lt,del);it.append(w);
      if(r.done)w.querySelectorAll('input:not(.cb),button').forEach(e=>e.disabled=true);
    });
    c.append(it);
    const t=document.createElement('div');t.className='tot';
    const l=document.createElement('span');
    l.textContent='รวม ('+r.items.reduce((a,i)=>a+i.qty,0)+' ชิ้น) • ตรวจแล้ว '+r.items.filter(i=>i.ok).length+'/'+r.items.length;
    const tv=document.createElement('span');tv.className='tv';tv.textContent=fmt(sumOf(r))+' บาท';
    t.append(l,tv);c.append(t);
    if(r.total&&Math.abs(r.total-sumOf(r))>0.01){const w=document.createElement('div');w.className='st';w.textContent='ยอดบนใบเสร็จ: '+fmt(r.total)+' (อาจมีส่วนลด/ไม่ตรงกับผลรวมรายการ)';c.append(w)}
    const a=document.createElement('div');a.className='act';
    if(!r.done){
      a.append(btn('+ เพิ่มสินค้า',()=>{r.items.push({name:'',price:0,qty:1});render()}));
      if(r.items.length)a.append(btn('☑ ติ๊กทั้งหมด',()=>{const all=r.items.every(i=>i.ok);r.items.forEach(i=>i.ok=!all);render()}));
      const ok=btn('✔ ถูกต้อง',()=>{r.done=true;r.msg='ตรวจสอบเรียบร้อย';render()});ok.className='ok';a.append(ok);
    }else a.append(btn('แก้ไขอีกครั้ง',()=>{r.done=false;r.msg='กำลังแก้ไข';render()}));
    if(r.blob)a.append(btn('บันทึกรูปเป็น JPG',()=>save(r.name,r.blob)));
    a.append(btn('ลบใบเสร็จ',()=>{receipts.splice(receipts.indexOf(r),1);render()}));
    c.append(a);
    if(r.done)c.querySelectorAll('.meta input').forEach(e=>e.disabled=true);
    list.append(c);
  });
  if(key){const e=list.querySelector('[data-k="'+key+'"][data-r="'+fr+'"]');if(e)e.focus()}
  const dn=receipts.filter(r=>r.done);
  $('#sum').classList.toggle('hide',!receipts.length);
  $('#sumtxt').textContent='ยืนยันแล้ว '+dn.length+'/'+receipts.length+' ใบ • รวม '+fmt(dn.reduce((a,r)=>a+sumOf(r),0))+' บาท';
  $('#csv').disabled=!dn.length;
}
const esc=s=>'"'+String(s).replace(/"/g,'""')+'"';
$('#csv').onclick=()=>{
  const rows=['ร้าน,วันที่,สินค้า,ราคา/ชิ้น,จำนวน,รวม'];
  receipts.filter(r=>r.done).forEach(r=>r.items.forEach(i=>rows.push([esc(r.store),esc(r.date),esc(i.name),i.price,i.qty,(i.price*i.qty).toFixed(2)].join(','))));
  save('receipts.csv',new Blob(['\ufeff'+rows.join('\n')],{type:'text/csv;charset=utf-8'}));
};
</script>
</body>
</html>
