<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FINVEXA - Accounting</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial;background:#f1f4fa;color:#182944}
header{background:#142746;color:white;text-align:center;padding:22px}
header h1{color:#51ddc5;letter-spacing:3px;margin:0}
main{max-width:900px;margin:auto;padding:15px}
.card{background:white;padding:20px;margin:15px 0;border-radius:12px;box-shadow:0 3px 12px #0001}
input,select{width:100%;padding:12px;margin:8px 0;border:1px solid #ccd4e1;border-radius:7px}
button{padding:12px;background:#176ac5;color:white;border:0;border-radius:7px;cursor:pointer}
nav{display:flex;gap:7px;flex-wrap:wrap}
nav button{flex:1;min-width:85px}
.hidden{display:none!important}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}
.stat{background:#eaf4ff;padding:15px;border-radius:9px}
.stat strong{display:block;font-size:22px;margin-top:8px}
table{width:100%;border-collapse:collapse}
td,th{text-align:left;padding:10px;border-bottom:1px solid #ddd}
@media(max-width:500px){.grid{grid-template-columns:1fr}}
</style>
</head>
<body>
<header>
<h1>FINVEXA</h1>
<p>Smart Accounting & Business Management</p>
</header>
<main>
<section id="login" class="card">
<h2>Welcome to FINVEXA</h2>
<select id="role">
<option>Admin</option>
<option>Individual</option>
</select>
<input id="username" placeholder="Username">
<input id="password" type="password" placeholder="Password">
<button onclick="login()">Login</button>
<p>Admin: admin / admin123</p>
<p>Individual: user / user123</p>
</section>

<section id="app" class="hidden">
<div class="card">
<h2 id="welcome">Dashboard</h2>
<button onclick="logout()">Logout</button>
</div>
<nav>
<button onclick="tab('dashboard')">Dashboard</button>
<button onclick="tab('sales')">Sales</button>
<button onclick="tab('purchase')">Purchase</button>
<button onclick="tab('expenses')">Expenses</button>
<button onclick="tab('gst')">GST</button>
<button onclick="tab('tds')">TDS</button>
<button onclick="tab('reports')">Reports</button>
</nav>

<div id="dashboard" class="card">
<h2>Dashboard</h2>
<div class="grid">
<div class="stat">Sales<strong id="s">₹0</strong></div>
<div class="stat">Purchase<strong id="p">₹0</strong></div>
<div class="stat">Expenses<strong id="e">₹0</strong></div>
<div class="stat">Balance<strong id="b">₹0</strong></div>
</div>
</div>

<div id="sales" class="card hidden">
<h2>Sales Entry</h2>
<input id="salesName" placeholder="Customer Name">
<input id="salesAmount" type="number" placeholder="Amount">
<button onclick="save('Sales')">Save Sales</button>
</div>

<div id="purchase" class="card hidden">
<h2>Purchase Entry</h2>
<input id="purchaseName" placeholder="Supplier Name">
<input id="purchaseAmount" type="number" placeholder="Amount">
<button onclick="save('Purchase')">Save Purchase</button>
</div>

<div id="expenses" class="card hidden">
<h2>Expense Entry</h2>
<input id="expenseName" placeholder="Expense Details">
<input id="expenseAmount" type="number" placeholder="Amount">
<button onclick="save('Expenses')">Save Expense</button>
</div>

<div id="gst" class="card hidden">
<h2>GST Calculator</h2>
<input id="ga" type="number" placeholder="Taxable Amount">
<select id="gr">
<option value="5">5%</option>
<option value="12">12%</option>
<option value="18">18%</option>
<option value="28">28%</option>
</select>
<button onclick="gst()">Calculate GST</button>
<p id="go"></p>
</div>

<div id="tds" class="card hidden">
<h2>TDS Calculator</h2>
<input id="ta" type="number" placeholder="Payment Amount">
<input id="tr" type="number" placeholder="TDS Rate %">
<button onclick="tds()">Calculate TDS</button>
<p id="to"></p>
</div>

<div id="reports" class="card hidden">
<h2>Reports</h2>
<div style="overflow-x:auto">
<table>
<thead><tr><th>Type</th><th>Name</th><th>Amount</th></tr></thead>
<tbody id="rows"></tbody>
</table>
</div>
<button onclick="csv()">Download CSV</button>
</div>
</section>
</main>
<script>
let data=JSON.parse(localStorage.getItem('finvexa')||'[]');
function login(){
let u=document.getElementById('username').value;
let p=document.getElementById('password').value;
let r=document.getElementById('role').value;
if((r==='Admin'&&u==='admin'&&p==='admin123')||(r==='Individual'&&u==='user'&&p==='user123')){
document.getElementById('login').classList.add('hidden');
document.getElementById('app').classList.remove('hidden');
document.getElementById('welcome').innerText='Welcome '+r;
refresh();
}else alert('Invalid Login');
}
function logout(){
document.getElementById('app').classList.add('hidden');
document.getElementById('login').classList.remove('hidden');
}
function tab(id){
['dashboard','sales','purchase','expenses','gst','tds','reports'].forEach(x=>document.getElementById(x).classList.add('hidden'));
document.getElementById(id).classList.remove('hidden');
if(id==='reports')refresh();
}
function save(type){
let prefix=type==='Sales'?'sales':type==='Purchase'?'purchase':'expense';
let name=document.getElementById(prefix+'Name').value.trim();
let amount=Number(document.getElementById(prefix+'Amount').value);
if(!name||amount<=0||!Number.isFinite(amount)){alert('Enter valid details');return;}
data.push({type,name,amount});
localStorage.setItem('finvexa',JSON.stringify(data));
document.getElementById(prefix+'Name').value='';
document.getElementById(prefix+'Amount').value='';
refresh();
alert('Saved Successfully');
}
function refresh(){
let sum=t=>data.filter(x=>x.type===t).reduce((a,x)=>a+x.amount,0);
let s=sum('Sales'),p=sum('Purchase'),e=sum('Expenses');
document.getElementById('s').innerText='₹'+s.toFixed(2);
document.getElementById('p').innerText='₹'+p.toFixed(2);
document.getElementById('e').innerText='₹'+e.toFixed(2);
document.getElementById('b').innerText='₹'+(s-p-e).toFixed(2);
document.getElementById('rows').innerHTML=data.map(x=>'<tr><td>'+safe(x.type)+'</td><td>'+safe(x.name)+'</td><td>₹'+x.amount.toFixed(2)+'</td></tr>').join('');
}
function safe(s){
return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
}
function gst(){
let a=Number(document.getElementById('ga').value),r=Number(document.getElementById('gr').value);
if(a<0||!Number.isFinite(a)){alert('Enter amount');return;}
let tax=a*r/100;
document.getElementById('go').innerText='GST: ₹'+tax.toFixed(2)+' | Total: ₹'+(a+tax).toFixed(2);
}
function tds(){
let a=Number(document.getElementById('ta').value),r=Number(document.getElementById('tr').value);
if(a<0||r<0||r>100||!Number.isFinite(a)||!Number.isFinite(r)){alert('Enter valid values');return;}
let tax=a*r/100;
document.getElementById('to').innerText='TDS: ₹'+tax.toFixed(2)+' | Net: ₹'+(a-tax).toFixed(2);
}
function csv(){
let lines=[['Type','Name','Amount'],...data.map(x=>[x.type,x.name,x.amount])];
let content=lines.map(row=>row.map(v=>'"'+String(v).replace(/"/g,'""')+'"').join(',')).join('\n');
let a=document.createElement('a');
a.href=URL.createObjectURL(new Blob([content],{type:'text/csv'}));
a.download='FINVEXA_Report.csv';
a.click();
URL.revokeObjectURL(a.href);
}
</script>
</body>
</html>
