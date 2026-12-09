<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>PharmaCare Management System</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

<style>
*{box-sizing:border-box}
body{
 margin:0;
 font-family:Arial,sans-serif;
 background:#f3f6fb;
 color:#24344d
}
header{
 background:#1267a5;
 color:white;
 padding:20px;
 text-align:center
}
header h1{margin:0}
#auth{
 max-width:400px;
 margin:45px auto;
 padding:25px;
 background:white;
 border-radius:12px;
 box-shadow:0 4px 15px #0002
}
input,select{
 width:100%;
 padding:12px;
 margin:8px 0;
 border:1px solid #ccd5df;
 border-radius:6px
}
button{
 padding:11px 15px;
 background:#1267a5;
 color:white;
 border:0;
 border-radius:6px;
 cursor:pointer;
 margin:4px
}
button:hover{opacity:.85}
button:disabled{opacity:.6;cursor:wait}
.authForm{display:none}
.authForm.active{display:block}
.link{
 color:#1267a5;
 cursor:pointer;
 text-align:center
}
#app{display:none}
nav{
 background:#104c79;
 display:flex;
 flex-wrap:wrap;
 padding:10px;
 gap:5px
}
nav button{flex:1;min-width:90px}
nav .logout{background:#d94343}
.container{
 max-width:1200px;
 margin:auto;
 padding:20px
}
.page{display:none}
.page.active{display:block}
.card{
 background:white;
 padding:20px;
 margin-bottom:18px;
 border-radius:10px;
 box-shadow:0 2px 8px #0001
}
.stats{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(160px,1fr));
 gap:15px
}
.stat{
 background:#e3f2ff;
 padding:20px;
 border-radius:10px;
 text-align:center
}
.stat h2{color:#1267a5}
table{
 width:100%;
 border-collapse:collapse;
 min-width:650px
}
th,td{
 padding:12px;
 border:1px solid #ddd;
 text-align:left
}
th{background:#1267a5;color:white}
.tableWrap{overflow-x:auto}
.delete{background:#d94343}
.edit{background:#e5a329}
small{color:#64748b}
#status{color:#d94343;text-align:center;padding:8px;font-size:14px}
@media(max-width:600px){
 .container{padding:10px}
 header h1{font-size:22px}
}
</style>
</head>

<body>

<header>
<h1>💊 PharmaCare</h1>
<p>Pharmacy Management System</p>
</header>

<!-- AUTHENTICATION -->

<div id="auth">

<div id="loginForm" class="authForm active">
<h2>Welcome Back!</h2>
<p>Login to your pharmacy account.</p>

<input id="loginUser" placeholder="Username">
<input id="loginPass" type="password" placeholder="Password">

<button id="loginBtn" style="width:100%" onclick="login()">LOGIN</button>

<p class="link" onclick="switchForm('signupForm')">
Don't have an account? Sign Up
</p>
</div>

<div id="signupForm" class="authForm">
<h2>Create Account</h2>

<input id="newUser" placeholder="Username (letters, numbers, . _ -)">
<input id="newPass" type="password" placeholder="Password (minimum 6 characters)">
<input id="confirmPass" type="password" placeholder="Confirm Password">

<button id="signupBtn" style="width:100%" onclick="signup()">CREATE ACCOUNT</button>

<p class="link" onclick="switchForm('loginForm')">
Already have an account? Login
</p>
</div>

</div>

<!-- APPLICATION -->

<div id="app">

<nav>
<button onclick="openPage('dashboard')">Dashboard</button>
<button onclick="openPage('inventory')">Inventory</button>
<button onclick="openPage('sales')">Sales</button>
<button onclick="openPage('history')">History</button>
<button class="logout" onclick="logout()">Logout</button>
</nav>
<div id="status"></div>

<div class="container">

<!-- DASHBOARD -->

<div id="dashboard" class="page active">

<h2>Dashboard</h2>

<div class="stats">

<div class="stat">
<h3>Medicines</h3>
<h2 id="medicineCount">0</h2>
</div>

<div class="stat">
<h3>Total Stock</h3>
<h2 id="stockCount">0</h2>
</div>

<div class="stat">
<h3>Total Sales</h3>
<h2 id="salesCount">₱0.00</h2>
</div>

<div class="stat">
<h3>Low Stock</h3>
<h2 id="lowCount">0</h2>
</div>

<div class="stat">
<h3>Expiring Soon</h3>
<h2 id="expiryCount">0</h2>
</div>

</div>

<div class="card">
<h3>Welcome to PharmaCare!</h3>
<p>Manage your medicine inventory, monitor stocks, and record sales.</p>
</div>

</div>

<!-- INVENTORY -->

<div id="inventory" class="page">

<h2>Medicine Inventory</h2>

<div class="card">
<h3>Add New Medicine</h3>

<input id="medName" placeholder="Medicine Name">
<input id="medCategory" placeholder="Medicine Category">
<input id="medPrice" type="number" min="0" step=".01" placeholder="Price (₱)">
<input id="medStock" type="number" min="0" step="1" placeholder="Quantity">
<label>Expiration Date</label>
<input id="medExpiry" type="date">

<button id="addBtn" onclick="addMedicine()">+ Add Medicine</button>
</div>

<div class="card">
<h3>Medicine Records</h3>

<input id="searchMed" placeholder="Search medicine..." oninput="renderInventory()">

<div class="tableWrap">
<table>
<thead>
<tr>
<th>ID</th>
<th>Medicine</th>
<th>Category</th>
<th>Price</th>
<th>Stock</th>
<th>Expiration</th>
<th>Action</th>
</tr>
</thead>
<tbody id="medicineRows"></tbody>
</table>
</div>
</div>
</div>

<!-- SALES -->

<div id="sales" class="page">

<h2>Sales Management</h2>

<div class="card">
<h3>New Sale</h3>

<label>Select Medicine</label>
<select id="saleMed"></select>

<label>Quantity</label>
<input type="number" id="saleQty" min="1" step="1" placeholder="Enter quantity">

<button id="saleBtn" onclick="makeSale()">Complete Sale</button>
</div>

<div class="card">
<h3>Sales Summary</h3>
<h2 id="salesTotal">₱0.00</h2>
</div>

</div>

<!-- HISTORY -->

<div id="history" class="page">

<h2>Sales History</h2>

<div class="card">
<div class="tableWrap">
<table>
<thead>
<tr>
<th>Date</th>
<th>Medicine</th>
<th>Quantity</th>
<th>Price</th>
<th>Total</th>
</tr>
</thead>
<tbody id="historyRows"></tbody>
</table>
</div>
</div>

</div>

</div>
</div>

<script>
"use strict";

-- Run this in Supabase: SQL Editor > New query > paste > Run
-- Safe to run even if you ran the earlier version of this script.

create table if not exists medicines (
  id bigint generated always as identity primary key,
  user_id uuid default auth.uid() references auth.users(id) on delete cascade,
  name text not null,
  category text not null,
  price numeric(10,2) not null check (price >= 0),
  qty integer not null check (qty >= 0),
  expiry date not null,
  created_at timestamptz not null default now()
);

create table if not exists sales (
  id bigint generated always as identity primary key,
  user_id uuid default auth.uid() references auth.users(id) on delete cascade,
  medicine_id bigint references medicines(id) on delete set null,
  name text not null,
  qty integer not null check (qty > 0),
  total numeric(10,2) not null,
  created_at timestamptz not null default now()
);

-- If the tables came from the earlier script, add the owner column
alter table medicines add column if not exists user_id uuid default auth.uid() references auth.users(id) on delete cascade;
alter table sales add column if not exists user_id uuid default auth.uid() references auth.users(id) on delete cascade;

alter table medicines enable row level security;
alter table sales enable row level security;

-- Each account only sees and changes its own records
drop policy if exists "auth full access medicines" on medicines;
drop policy if exists "auth full access sales" on sales;
drop policy if exists "own medicines" on medicines;
drop policy if exists "own sales" on sales;

create policy "own medicines" on medicines
  for all to authenticated
  using (user_id = auth.uid()) with check (user_id = auth.uid());

create policy "own sales" on sales
  for all to authenticated
  using (user_id = auth.uid()) with check (user_id = auth.uid());

-- Records a sale and reduces stock in one safe step
create or replace function record_sale(p_medicine_id bigint, p_qty integer)
returns void
language plpgsql
as $$
declare
  m medicines%rowtype;
begin
  select * into m from medicines
  where id = p_medicine_id and user_id = auth.uid()
  for update;
  if not found then
    raise exception 'Medicine not found';
  end if;
  if m.expiry < current_date then
    raise exception 'Expired medicine cannot be sold.';
  end if;
  if p_qty < 1 or p_qty > m.qty then
    raise exception 'Not enough stock.';
  end if;
  update medicines set qty = qty - p_qty where id = p_medicine_id;
  insert into sales (medicine_id, name, qty, total)
  values (m.id, m.name, p_qty, m.price * p_qty);
end;
$$;
const SUPABASE_URL = "https://YOUR-PROJECT-ID.supabase.co";
const SUPABASE_ANON_KEY = "YOUR-ANON-PUBLIC-KEY";
// ============================================

const db = supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
const $ = id => document.getElementById(id);

// Supabase signs in with email, so the username is turned into
// a hidden email behind the scenes. Users never see it.
const EMAIL_DOMAIN = "pharmacy.app";
const toEmail = u => u.trim().toLowerCase() + "@" + EMAIL_DOMAIN;
const validUsername = u => /^[a-zA-Z0-9._-]{3,30}$/.test(u);

let medicines = [];
let sales = [];

function setStatus(t){ $("status").textContent = t || ""; }

// ---------- LOGIN AND SIGNUP ----------

function switchForm(id){
 document..authForm {
    display: none;
}

#loginForm {
    display: block;
}

async function signup(){
 let u=$("newUser").value.trim();
 let p=$("newPass").value;
 let c=$("confirmPass").value;

 if(!u||!p||!c){
  alert("Please fill in all fields!");
  return;
 }
 if(!validUsername(u)){
  alert("Username must be 3-30 characters: letters, numbers, . _ -");
  return;
 }
 if(p.length<6){
  alert("Password must have 6 characters or more.");
  return;
 }
 if(p!==c){
  alert("Passwords do not match!");
  return;
 }

 const btn=$("signupBtn");
 btn.disabled=true;
 const {data,error}=await db.auth.signUp({
  email:toEmail(u),
  password:p,
  options:{data:{username:u}}
 });
 btn.disabled=false;

 if(error){
  alert(/already|registered/i.test(error.message)
   ?"Username already exists!":error.message);
  return;
 }

 // Make the user log in after registering, like before
 if(data.session) await db.auth.signOut();

 alert("Account created successfully!");
 $("newUser").value="";
 $("newPass").value="";
 $("confirmPass").value="";
 switchForm("loginForm");
}

async function login(){
 let u=$("loginUser").value.trim();
 let p=$("loginPass").value;

 const btn=$("loginBtn");
 btn.disabled=true;
 const {error}=await db.auth.signInWithPassword({
  email:toEmail(u),
  password:p
 });
 btn.disabled=false;

 if(error){
  alert(/confirm/i.test(error.message)
   ?"Email confirmation is still on in Supabase. Turn it off (see setup notes)."
   :"Incorrect username or password!");
  return;
 }
 $("loginPass").value="";
 await showApp();
}

async function logout(){
 await db.auth.signOut();
 medicines=[]; sales=[];
 $("app").style.display="none";
 $("auth").style.display="block";
 $("loginUser").value="";
 $("loginPass").value="";
 switchForm("loginForm");
}

async function showApp(){
 $("auth").style.display="none";
 $("app").style.display="block";
 await loadData();
}

// ---------- DATA ----------

async function loadData(){
 setStatus("");
 const [m,s]=await Promise.all([
  db.from("medicines").select("*").order("name"),
  db.from("sales").select("*").order("created_at",{ascending:false})
 ]);
 if(m.error||s.error){
  setStatus("Could not load data: "+(m.error||s.error).message);
  return;
 }
 // The database column is "qty"; the page calls it "stock".
 medicines=m.data.map(x=>({
  id:x.id,
  name:x.name,
  category:x.category,
  price:Number(x.price),
  stock:x.qty,
  expiry:x.expiry
 }));
 sales=s.data.map(x=>({
  date:new Date(x.created_at).toLocaleString(),
  medicine:x.name,
  quantity:x.qty,
  price:Number(x.total)/x.qty,
  total:Number(x.total)
 }));
 updateAll();
}

// NAVIGATION

function openPage(id){
 document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
 $(id).classList.add("active");
 updateAll();
}

// INVENTORY

async function addMedicine(){
 let name=$("medName").value.trim();
 let category=$("medCategory").value.trim();
 let price=$("medPrice").value;
 let stock=$("medStock").value;
 let expiry=$("medExpiry").value;

 if(!name||!category||price===""||stock===""||!expiry||
 Number(price)<0||!Number.isFinite(Number(price))||
 !Number.isInteger(Number(stock))||Number(stock)<0){
  alert("Please enter valid medicine information!");
  return;
 }

 const btn=$("addBtn");
 btn.disabled=true;
 const {error}=await db.from("medicines").insert({
  name,category,
  price:Number(price),
  qty:Number(stock),
  expiry
 });
 btn.disabled=false;

 if(error){
  alert("Save failed: "+error.message);
  return;
 }

 ["medName","medCategory","medPrice","medStock","medExpiry"]
 .forEach(id=>$(id).value="");

 await loadData();
 alert("Medicine added successfully!");
}

function renderInventory(){
 let rows=$("medicineRows");
 let q=$("searchMed").value.toLowerCase();
 rows.innerHTML="";

 medicines.filter(m=>
  m.name.toLowerCase().includes(q)||
  m.category.toLowerCase().includes(q)
 ).forEach(m=>{
  let row=document.createElement("tr");

  [m.id,m.name,m.category,"₱"+m.price.toFixed(2),m.stock,m.expiry]
  .forEach(value=>{
   let td=document.createElement("td");
   td.textContent=value;
   row.appendChild(td);
  });

  let action=document.createElement("td");

  let edit=document.createElement("button");
  edit.textContent="Edit";
  edit.className="edit";
  edit.onclick=()=>editMedicine(m.id);

  let del=document.createElement("button");
  del.textContent="Delete";
  del.className="delete";
  del.onclick=()=>deleteMedicine(m.id);

  action.append(edit,del);
  row.appendChild(action);
  rows.appendChild(row);
 });
}

async function editMedicine(id){
 let m=medicines.find(x=>x.id===id);
 if(!m)return;

 let name=prompt("Medicine name:",m.name);
 if(name===null)return;
 let category=prompt("Category:",m.category);
 if(category===null)return;
 let price=prompt("Price:",m.price);
 if(price===null)return;
 let stock=prompt("Quantity:",m.stock);
 if(stock===null)return;
 let expiry=prompt("Expiration (YYYY-MM-DD):",m.expiry);
 if(expiry===null)return;

 if(!name.trim()||!category.trim()||price.trim()===""||
 !Number.isFinite(Number(price))||Number(price)<0||
 stock.trim()===""||!Number.isInteger(Number(stock))||
 Number(stock)<0||!/^\d{4}-\d{2}-\d{2}$/.test(expiry)||
 Number.isNaN(Date.parse(expiry))){
  alert("Invalid details!");
  return;
 }

 const {error}=await db.from("medicines").update({
  name:name.trim(),
  category:category.trim(),
  price:Number(price),
  qty:Number(stock),
  expiry
 }).eq("id",id);

 if(error){
  alert("Update failed: "+error.message);
  return;
 }
 await loadData();
}

async function deleteMedicine(id){
 if(!confirm("Are you sure you want to delete this medicine?"))return;
 const {error}=await db.from("medicines").delete().eq("id",id);
 if(error){
  alert("Delete failed: "+error.message);
  return;
 }
 await loadData();
}

// SALES

function updateSaleOptions(){
 let select=$("saleMed");
 let keep=select.value;
 select.innerHTML="";

 medicines.forEach(m=>{
  let option=document.createElement("option");
  option.value=m.id;
  option.textContent=m.name+" - Stock: "+m.stock;
  select.appendChild(option);
 });
 if(keep) select.value=keep;
}

async function makeSale(){
 let id=Number($("saleMed").value);
 let qty=Number($("saleQty").value);
 let m=medicines.find(x=>x.id===id);

 if(!m||!Number.isInteger(qty)||qty<=0){
  alert("Please select a medicine and valid quantity!");
  return;
 }

 if(qty>m.stock){
  alert("Not enough stock!");
  return;
 }

 let today=new Date();
 today.setHours(0,0,0,0);

 if(new Date(m.expiry+"T00:00:00")<today){
  alert("Expired medicine cannot be sold!");
  return;
 }

 const btn=$("saleBtn");
 btn.disabled=true;
 // The database function re-checks stock and expiry, then lowers
 // the stock and adds the sales record together.
 const {error}=await db.rpc("record_sale",{p_medicine_id:id,p_qty:qty});
 btn.disabled=false;

 if(error){
  alert("Sale failed: "+error.message);
  return;
 }

 let total=m.price*qty;
 $("saleQty").value="";
 await loadData();

 alert("Sale completed! Total: ₱"+total.toFixed(2));
}

// DASHBOARD

function updateAll(){
 renderInventory();
 updateSaleOptions();

 let totalStock=medicines.reduce((a,m)=>a+m.stock,0);
 let totalSales=sales.reduce((a,s)=>a+s.total,0);

 $("medicineCount").textContent=medicines.length;
 $("stockCount").textContent=totalStock;
 $("salesCount").textContent="₱"+totalSales.toFixed(2);
 $("salesTotal").textContent="₱"+totalSales.toFixed(2);

 $("lowCount").textContent=
 medicines.filter(m=>m.stock<=10).length;

 let now=new Date();
 now.setHours(0,0,0,0);
 let limit=new Date(now);
 limit.setDate(limit.getDate()+30);

 $("expiryCount").textContent=
 medicines.filter(m=>{
  let d=new Date(m.expiry+"T00:00:00");
  return d>=now&&d<=limit;
 }).length;

 let rows=$("historyRows");
 rows.innerHTML="";

 sales.forEach(s=>{
  let row=document.createElement("tr");
  [s.date,s.medicine,s.quantity,
   "₱"+s.price.toFixed(2),"₱"+s.total.toFixed(2)]
  .forEach(v=>{
   let td=document.createElement("td");
   td.textContent=v;
   row.appendChild(td);
  });
  rows.appendChild(row);
 });
}

// ---------- START ----------
(async()=>{
 const {data}=await db.auth.getSession();
 if(data.session) showApp();
})();

</script>

</body>
</html>
