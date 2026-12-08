<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>NIBLOU MARKET</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Alexandria:wght@300;400;500;600;700;800&display=swap');
:root{--bg:#080d0b;--panel:#111a15;--panel2:#17231b;--green:#38d879;--muted:#9aaba0;--line:#26372c;--red:#ff6868;--yellow:#f2c45b}
*{box-sizing:border-box}
body{margin:0;background:radial-gradient(circle at 80% 0%,#14271b 0,transparent 35%),var(--bg);color:#f3fff6;font-family:'Alexandria',sans-serif;min-height:100vh}
header{padding:18px 5%;display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid var(--line);background:#080d0be8;position:sticky;top:0;z-index:3;backdrop-filter:blur(12px)}
.logo{font-weight:800;letter-spacing:1px;color:var(--green);font-size:20px}
.logo span{color:white}
button,.btn{border:0;border-radius:12px;padding:12px 17px;font-family:inherit;font-weight:700;cursor:pointer;transition:.2s}
button:hover{transform:translateY(-1px);filter:brightness(1.08)}
.primary{background:var(--green);color:#062010}.secondary{background:#203127;color:#eaffef;border:1px solid #34513d}.danger{background:#482323;color:#ffdede}.small{padding:8px 12px;font-size:12px}
main{width:min(1100px,92%);margin:34px auto 70px}
.hero{padding:35px 0 25px}.eyebrow{color:var(--green);font-size:12px;font-weight:700}
h1{font-size:clamp(27px,5vw,44px);line-height:1.5;margin:9px 0}
.sub{color:var(--muted);line-height:2;max-width:680px;font-size:14px}
.toolbar{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;margin:22px 0}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(245px,1fr));gap:16px}
.card,.panel{background:linear-gradient(145deg,var(--panel2),var(--panel));border:1px solid var(--line);border-radius:18px;overflow:hidden}
.card{padding:18px}.card h3{margin:10px 0;font-size:17px}.card p{color:var(--muted);font-size:13px;line-height:1.9;white-space:pre-wrap}
.tag{display:inline-block;color:var(--green);background:#153222;border:1px solid #28583a;border-radius:30px;padding:5px 10px;font-size:11px}
.price{font-weight:800;color:#eaffef;margin-top:14px}
.empty{border:1px dashed #35513e;border-radius:18px;padding:35px;text-align:center;color:var(--muted);line-height:2}
.panel{padding:22px;margin:20px 0}
.panel h2{margin-top:0;font-size:20px}
label{display:block;font-size:13px;color:#c8d9cd;margin:13px 0 7px}
input,textarea,select{width:100%;padding:13px 14px;border-radius:11px;border:1px solid #304538;background:#09110c;color:white;font-family:inherit;outline:none}
input:focus,textarea:focus,select:focus{border-color:var(--green)}
textarea{min-height:110px;resize:vertical}
.formgrid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:15px}
.hidden{display:none!important}
.tabs{display:flex;gap:8px;flex-wrap:wrap;margin:15px 0}
.notice{font-size:12px;color:var(--muted);line-height:1.9;margin-top:12px}
.status{font-size:11px;padding:5px 9px;border-radius:20px;display:inline-block}
.pending{background:#3a3018;color:var(--yellow)}.approved{background:#153c27;color:#6df0a0}.rejected{background:#422020;color:#ff9999}
.item{padding:16px 0;border-bottom:1px solid var(--line)}.item:last-child{border:0}
.itemtop{display:flex;justify-content:space-between;gap:10px;align-items:center;flex-wrap:wrap}
footer{text-align:center;color:#718078;padding:30px 10px;border-top:1px solid var(--line);font-size:11px}
#toast{position:fixed;bottom:20px;left:50%;transform:translateX(-50%);background:#203629;border:1px solid #3d7650;padding:12px 18px;border-radius:12px;display:none;z-index:10;font-size:13px;max-width:90%;text-align:center}
@media(max-width:600px){header{padding:14px 4%}.formgrid{grid-template-columns:1fr}.hero{padding-top:22px}.panel{padding:16px}}
</style>
</head>
<body>
<header>
  <div class="logo">NIBLOU <span>MARKET</span></div>
  <button class="secondary small" id="adminBtn" onclick="toggleAdmin()">دخول المشرف</button>
</header>
<main>
  <section class="hero">
    <div class="eyebrow">سوق الخدمات الرقمية</div>
    <h1>اعرض أعمالك الرقمية<br><span style="color:var(--green)">وابدأ رحلتك معنا</span></h1>
    <p class="sub">منصة لعرض الخدمات البرمجية والتطبيقات والمنتجات الرقمية. كل عمل جديد يخضع لمراجعة المشرف قبل نشره في المتجر.</p>
  </section>

  <section id="submitPanel" class="panel">
    <h2>＋ انشر عملك</h2>
    <form id="workForm">
      <div class="formgrid">
        <div><label for="title">اسم العمل</label><input id="title" maxlength="70" required placeholder="مثال: تصميم موقع متجر"></div>
        <div><label for="category">القسم</label><select id="category" required><option value="">اختر القسم</option><option>تصميم مواقع</option><option>تطبيقات</option><option>برمجيات</option><option>ألعاب</option><option>تصميم</option><option>منتجات رقمية</option><option>أخرى</option></select></div>
      </div>
      <label for="description">وصف العمل</label><textarea id="description" maxlength="700" required placeholder="اشرح خدمتك وما الذي سيحصل عليه العميل..."></textarea>
      <div class="formgrid">
        <div><label for="price">السعر (اختياري)</label><input id="price" maxlength="30" placeholder="مثال: 2000 دج"></div>
        <div><label for="contact">وسيلة التواصل</label><input id="contact" maxlength="100" required placeholder="اسم المستخدم أو وسيلة التواصل"></div>
      </div>
      <div class="actions"><button class="primary" type="submit">إرسال للمراجعة</button></div>
      <div class="notice">بعد الإرسال سيظهر عملك بحالة «قيد المراجعة»، ولن يظهر في المتجر إلا بعد موافقة المشرف.</div>
    </form>
  </section>

  <div class="toolbar">
    <div><h2 style="margin:0">الأعمال المنشورة</h2><div class="notice">الأعمال التي تمت الموافقة عليها فقط</div></div>
    <span class="tag" id="count">0 عمل</span>
  </div>
  <section id="store" class="grid"></section>

  <section id="adminPanel" class="panel hidden">
    <div class="itemtop"><h2>لوحة تحكم المشرف</h2><button class="danger small" onclick="logout()">تسجيل الخروج</button></div>
    <div class="tabs">
      <button class="secondary small" onclick="showAdminTab('pending')">طلبات الانتظار</button>
      <button class="secondary small" onclick="showAdminTab('approved')">الأعمال المقبولة</button>
      <button class="secondary small" onclick="showAdminTab('rejected')">المرفوضة</button>
    </div>
    <div id="adminList"></div>
    <p class="notice">تنبيه: هذه نسخة HTML محلية للتجربة. كلمة السر والبيانات محفوظة داخل المتصفح وليست نظام حماية حقيقيًا. عند إطلاق المتجر للناس تحتاج إلى خادم وقاعدة بيانات وتسجيل دخول آمن للمشرف.</p>
  </section>
</main>
<footer>NIBLOU MARKET · منصة الخدمات الرقمية</footer>
<div id="toast"></div>
<script>
const ADMIN_PASSWORD = "ada";
const STORAGE_KEY = "niblou_market_works_v1";
let works = loadWorks();
let isAdmin = false;
let currentTab = "pending";

function loadWorks(){
  try { const data=JSON.parse(localStorage.getItem(STORAGE_KEY)||"[]"); return Array.isArray(data)?data:[]; }
  catch(e){ return []; }
}
function saveWorks(){ localStorage.setItem(STORAGE_KEY,JSON.stringify(works)); }
function toast(msg){
  const el=document.getElementById("toast"); el.textContent=msg; el.style.display="block";
  clearTimeout(window.toastTimer); window.toastTimer=setTimeout(()=>el.style.display="none",2800);
}
function escapeHTML(value){
  return String(value??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}
function renderStore(){
  const approved=works.filter(w=>w.status==="approved");
  document.getElementById("count").textContent=approved.length+" عمل";
  const store=document.getElementById("store");
  if(!approved.length){store.innerHTML='<div class="empty" style="grid-column:1/-1">لا توجد أعمال منشورة حاليًا.<br>كن أول من يضيف عملًا إلى المتجر!</div>';return;}
  store.innerHTML=approved.map(w=>`
    <article class="card">
      <span class="tag">${escapeHTML(w.category)}</span>
      <h3>${escapeHTML(w.title)}</h3>
      <p>${escapeHTML(w.description)}</p>
      ${w.price?`<div class="price">${escapeHTML(w.price)}</div>`:""}
      <div class="notice">للتواصل: ${escapeHTML(w.contact)}</div>
    </article>`).join("");
}
function toggleAdmin(){
  if(isAdmin){document.getElementById("adminPanel").classList.toggle("hidden");return;}
  const pass=prompt("أدخل كلمة سر المشرف:");
  if(pass===null)return;
  if(pass!==ADMIN_PASSWORD){toast("كلمة السر غير صحيحة");return;}
  isAdmin=true;
  document.getElementById("adminPanel").classList.remove("hidden");
  document.getElementById("adminBtn").textContent="لوحة المشرف";
  showAdminTab("pending");
  document.getElementById("adminPanel").scrollIntoView({behavior:"smooth"});
}
function logout(){
  isAdmin=false;
  document.getElementById("adminPanel").classList.add("hidden");
  document.getElementById("adminBtn").textContent="دخول المشرف";
  toast("تم تسجيل الخروج");
}
function showAdminTab(tab){if(!isAdmin)return;currentTab=tab;renderAdmin();}
function renderAdmin(){
  const list=document.getElementById("adminList");
  const filtered=works.filter(w=>w.status===currentTab);
  if(!filtered.length){list.innerHTML='<div class="empty">لا توجد أعمال في هذا القسم.</div>';return;}
  list.innerHTML=filtered.map(w=>`
    <div class="item">
      <div class="itemtop">
        <strong>${escapeHTML(w.title)}</strong>
        <span class="status ${w.status}">${w.status==="pending"?"قيد المراجعة":w.status==="approved"?"مقبول":"مرفوض"}</span>
      </div>
      <div class="notice">${escapeHTML(w.category)} · ${escapeHTML(w.price||"دون سعر محدد")} · التواصل: ${escapeHTML(w.contact)}</div>
      <p style="color:#c2d2c7;font-size:13px;line-height:1.9">${escapeHTML(w.description)}</p>
      <div class="actions">
        ${w.status!=="approved"?`<button class="primary small" onclick="changeStatus('${w.id}','approved')">موافقة ونشر</button>`:""}
        ${w.status!=="rejected"?`<button class="danger small" onclick="changeStatus('${w.id}','rejected')">رفض</button>`:""}
        <button class="secondary small" onclick="removeWork('${w.id}')">حذف</button>
      </div>
    </div>`).join("");
}
function changeStatus(id,status){
  if(!isAdmin)return;
  const w=works.find(x=>x.id===id);if(!w)return;
  w.status=status;saveWorks();renderAdmin();renderStore();
  toast(status==="approved"?"تمت الموافقة ونشر العمل":"تم رفض العمل");
}
function removeWork(id){
  if(!isAdmin||!confirm("هل تريد حذف هذا العمل نهائيًا؟"))return;
  works=works.filter(w=>w.id!==id);saveWorks();renderAdmin();renderStore();toast("تم حذف العمل");
}
document.getElementById("workForm").addEventListener("submit",e=>{
  e.preventDefault();
  const work={
    id:Date.now().toString(36)+Math.random().toString(36).slice(2,7),
    title:document.getElementById("title").value.trim(),
    category:document.getElementById("category").value,
    description:document.getElementById("description").value.trim(),
    price:document.getElementById("price").value.trim(),
    contact:document.getElementById("contact").value.trim(),
    status:"pending",createdAt:new Date().toISOString()
  };
  if(!work.title||!work.category||!work.description||!work.contact){toast("يرجى ملء الحقول المطلوبة");return;}
  works.unshift(work);saveWorks();e.target.reset();
  toast("تم إرسال عملك للمشرف للمراجعة");
  if(isAdmin&&currentTab==="pending")renderAdmin();
});
renderStore();
</script>
</body>
</html>
