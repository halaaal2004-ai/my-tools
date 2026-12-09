
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Calcora - Free online calculators for finance, health, math, shopping and everyday life.">
<title>Calcora | Smart Calculators</title>
<style>
:root {
  --green:#153d32;
  --green2:#245b48;
  --cream:#f6f2e9;
  --white:#fffdf8;
  --gold:#c6a36b;
  --muted:#718078;
}
*{box-sizing:border-box}
body{
 margin:0;background:var(--cream);color:#20352b;
 font-family:Arial,Helvetica,sans-serif;
}
header{
 background:var(--green);color:white;
 padding:18px 7%;display:flex;
 justify-content:space-between;align-items:center;
 position:sticky;top:0;z-index:10;
}
.logo{font-size:27px;font-weight:bold;letter-spacing:1px}
.logo span{color:var(--gold)}
nav a{
 color:white;text-decoration:none;margin-left:22px;
 font-size:14px;
}
.hero{
 padding:75px 8%;text-align:center;
 background:linear-gradient(135deg,#153d32,#28604b);
 color:white;
}
.hero h1{font-size:clamp(38px,6vw,65px);margin:10px}
.hero h1 span{color:#d8b77e}
.hero p{color:#e1e9e1;line-height:1.8}
.search{
 width:min(500px,95%);padding:15px;
 border:0;border-radius:10px;margin-top:20px;
 font-size:16px;outline:none;
}
.container{max-width:1150px;margin:auto;padding:45px 20px}
h2{color:var(--green);font-size:30px}
.categories{display:flex;flex-wrap:wrap;gap:10px;margin:25px 0}
.categories button{
 border:1px solid #d9dfd5;background:white;
 padding:10px 17px;border-radius:30px;
 cursor:pointer;color:var(--green);
}
.categories button.active,.categories button:hover{
 background:var(--green);color:white;
}
.grid{
 display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
 gap:18px;
}
.card{
 background:var(--white);padding:23px;
 border-radius:15px;border:1px solid #e6e4da;
 cursor:pointer;transition:.2s;
}
.card:hover{transform:translateY(-5px);box-shadow:0 10px 30px #173c3015}
.icon{font-size:28px}
.card h3{color:var(--green)}
.card p{color:var(--muted);line-height:1.5;font-size:14px}
.card small{color:var(--gold);font-weight:bold}
.features{
 display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
 gap:25px;margin-top:45px;
}
.feature{background:#e8ede5;padding:22px;border-radius:14px}
footer{background:var(--green);color:white;padding:40px 8%;text-align:center}
footer a{color:#e4d1a9;text-decoration:none;margin:10px}
footer p{color:#c5d3ca;line-height:1.7}
.modal{
 display:none;position:fixed;inset:0;background:#0009;
 z-index:20;justify-content:center;align-items:center;padding:15px;
}
.modal-content{
 background:white;padding:25px;border-radius:18px;
 width:min(450px,100%);max-height:90vh;overflow:auto;
}
.modal-content h2{margin-top:0}
.field{margin:15px 0}
.field label{display:block;margin-bottom:7px;font-weight:bold;color:var(--green)}
.field input,.field select{
 width:100%;padding:12px;border:1px solid #ddd;
 border-radius:8px;font-size:16px;
}
.calculate{
 width:100%;background:var(--green);color:white;
 padding:14px;border:0;border-radius:9px;cursor:pointer;
 font-weight:bold;
}
.result{
 display:none;background:#e8ede5;padding:18px;
 margin-top:18px;border-radius:10px;
 color:var(--green);overflow-wrap:anywhere;
}
.close{float:right;border:0;background:none;font-size:25px;cursor:pointer}
.page{display:none;min-height:60vh}
.page p{line-height:1.9;color:#64746b;max-width:800px}
@media(max-width:600px){
 header{padding:15px 5%}
 nav a{margin-left:9px;font-size:12px}
 .hero{padding:55px 15px}
 .container{padding:30px 15px}
}
</style>
</head>
<body>

<header>
 <div class="logo">✳ Calc<span>ora</span></div>
 <nav>
  <a href="#" onclick="home()">Home</a>
  <a href="#calculators" onclick="home()">Calculators</a>
  <a href="#" onclick="page('about')">About</a>
  <a href="#" onclick="page('contact')">Contact</a>
 </nav>
</header>

<main id="home">
<section class="hero">
 <h1>Make Numbers <span>Simple.</span></h1>
 <p>Smart calculators. Simple answers. All in one place.</p>
 <input class="search" id="search" placeholder="Search for a calculator..." oninput="render()">
</section>

<section class="container" id="calculators">
 <h2>Explore Calculators</h2>
 <p>Find the perfect calculator for your everyday needs.</p>
 <div class="categories" id="categories"></div>
 <div class="grid" id="grid"></div>
 <div class="features">
  <div class="feature"><h3>⚡ Fast Results</h3><p>Get instant calculations.</p></div>
  <div class="feature"><h3>🔒 Simple & Private</h3><p>Calculations run in your browser.</p></div>
  <div class="feature"><h3>♡ Free Forever</h3><p>Useful tools without registration.</p></div>
 </div>
</section>
</main>

<section class="container page" id="page"></section>

<footer>
 <div class="logo">✳ Calc<span>ora</span></div>
 <p>Smart Calculators. Simple Answers.</p>
 <p>
  <a href="#" onclick="home()">Home</a>
  <a href="#" onclick="page('about')">About</a>
  <a href="#" onclick="page('privacy')">Privacy Policy</a>
  <a href="#" onclick="page('contact')">Contact</a>
 </p>
 <p>© 2026 Calcora. All rights reserved.</p>
</footer>

<div class="modal" id="modal">
 <div class="modal-content">
  <button class="close" onclick="closeModal()">×</button>
  <h2 id="modalTitle">Calculator</h2>
  <div id="fields"></div>
  <button class="calculate" onclick="calculate()">Calculate</button>
  <div class="result" id="result"></div>
 </div>
</div>

<script>
const definitions=[
['Basic Calculator','Everyday','➕','Add, subtract, multiply and divide.',['First number','Second number','Operation']],
['Percentage Calculator','Math','%','Calculate percentages.',['Percentage','Number']],
['Discount Calculator','Shopping','🏷️','Calculate discounts and sale prices.',['Original price','Discount percentage']],
['Tip Calculator','Everyday','☕','Calculate tips and split bills.',['Bill amount','Tip percentage','People']],
['BMI Calculator','Health','♡','Calculate body mass index.',['Weight (kg)','Height (cm)']],
['Loan Calculator','Finance','🏦','Estimate monthly loan payments.',['Loan amount','Annual interest (%)','Years']],
['Compound Interest','Finance','📈','Calculate compound interest.',['Principal','Annual rate (%)','Years']],
['Simple Interest','Finance','$','Calculate simple interest.',['Principal','Rate (%)','Years']],
['Age Calculator','Everyday','🎂','Calculate your age.',['Date of birth']],
['Calorie Calculator','Health','🔥','Estimate daily resting calories.',['Weight (kg)','Height (cm)','Age','Sex']],
['Speed Calculator','Math','🚗','Calculate speed from distance and time.',['Distance (km)','Time (hours)']],
['Temperature Converter','Conversions','🌡️','Convert Celsius and Fahrenheit.',['Temperature','From','To']],
['Length Converter','Conversions','↔️','Convert common length units.',['Value','From','To']],
['Area Calculator','Math','▦','Calculate rectangle area.',['Length','Width']],
['Fuel Cost Calculator','Everyday','⛽','Estimate your journey fuel cost.',['Distance (km)','Consumption (L/100km)','Price per liter']],
['Date Difference','Everyday','📅','Calculate days between dates.',['Start date','End date']],
['Profit Margin','Finance','💰','Calculate profit and margin.',['Cost','Revenue']],
['Ratio Simplifier','Math','➗','Simplify a ratio.',['First value','Second value']],
['Square Root','Math','√','Calculate the square root.',['Number']]
];

let category='All', selected=null;
const categories=['All','Everyday','Finance','Health','Math','Conversions','Shopping'];

function render(){
 document.getElementById('categories').innerHTML=categories.map(c=>
 `<button class="${category===c?'active':''}" onclick="setCategory('${c}')">${c}</button>`).join('');
 let q=document.getElementById('search').value.toLowerCase();
 let list=definitions.filter(d=>(category==='All'||d[1]===category)&&d[0].toLowerCase().includes(q));
 document.getElementById('grid').innerHTML=list.map(d=>
 `<div class="card" onclick="openCalc('${d[0]}')">
 <div class="icon">${d[2]}</div><h3>${d[0]}</h3>
 <p>${d[3]}</p><small>OPEN CALCULATOR →</small></div>`).join('');
}
function setCategory(c){category=c;render()}
function openCalc(name){
 selected=definitions.find(d=>d[0]===name);
 document.getElementById('modalTitle').textContent=name;
 document.getElementById('result').style.display='none';
 document.getElementById('fields').innerHTML=selected[4].map((f,i)=>{
 let type=f.includes('date')?'date':(f==='Sex'||f==='From'||f==='To'||f==='Operation')?'select':'number';
 let options=f==='Sex'?['Female','Male']:f==='Operation'?['Add','Subtract','Multiply','Divide']:f==='From'||f==='To'?['Celsius','Fahrenheit','Meters','Kilometers','Miles','Feet','Inches']:[];
 return `<div class="field"><label>${f}</label>${type==='select'?`<select id="f${i}">${options.map(x=>`<option>${x}</option>`).join('')}</select>`:`<input id="f${i}" type="${type}" step="any" placeholder="Enter ${f}">`}</div>`;
 }).join('');
 document.getElementById('modal').style.display='flex';
}
function closeModal(){document.getElementById('modal').style.display='none'}
function calculate(){
 const v=selected[4].map((_,i)=>document.getElementById('f'+i).value);
 const n=v.map(Number);
 let r,note='';
 try{
 switch(selected[0]){
 case 'Basic Calculator':
 r=v[2]==='Add'?n[0]+n[1]:v[2]==='Subtract'?n[0]-n[1]:v[2]==='Multiply'?n[0]*n[1]:n[1]===0?'Cannot divide by zero':n[0]/n[1];break;
 case 'Percentage Calculator':r=n[0]*n[1]/100;break;
 case 'Discount Calculator':r=n[0]*(1-n[1]/100);note='You save '+(n[0]*n[1]/100).toFixed(2);break;
 case 'Tip Calculator':if(n[2]<=0)throw 'People must be greater than zero';r=(n[0]*(1+n[1]/100))/n[2];note='Amount per person';break;
 case 'BMI Calculator':if(n[0]<=0||n[1]<=0)throw 'Enter valid values';r=(n[0]/((n[1]/100)**2)).toFixed(1);note='BMI is a screening measure, not a diagnosis.';break;
 case 'Loan Calculator':if(n[2]<=0||n[0]<0||n[1]<0)throw 'Enter valid loan details';let rate=n[1]/1200,months=n[2]*12;r=rate===0?n[0]/months:n[0]*rate/(1-Math.pow(1+rate,-months));note='Estimated monthly payment';break;
 case 'Compound Interest':if(n[2]<0||n[0]<0||n[1]<0)throw 'Enter valid values';r=n[0]*Math.pow(1+n[1]/100/12,12*n[2]);break;
 case 'Simple Interest':r=n[0]+n[0]*n[1]/100*n[2];break;
 case 'Age Calculator':if(!v[0])throw 'Select your date of birth';let dob=new Date(v[0]),now=new Date();if(dob>now)throw 'Date cannot be in the future';r=now.getFullYear()-dob.getFullYear();if(now.getMonth()<dob.getMonth()||(now.getMonth()===dob.getMonth()&&now.getDate()<dob.getDate()))r--;note='Years old';break;
 case 'Calorie Calculator':if(n[0]<=0||n[1]<=0||n[2]<=0)throw 'Enter valid values';r=10*n[0]+6.25*n[1]-5*n[2]+(v[3]==='Male'?5:-161);note='Estimated resting calories per day, not a dietary prescription';break;
 case 'Speed Calculator':if(n[1]<=0)throw 'Time must be positive';r=n[0]/n[1];note='km/h';break;
 case 'Temperature Converter':let c=v[1]==='Fahrenheit'?(n[0]-32)*5/9:n[0];r=v[2]==='Fahrenheit'?c*9/5+32:c;note=v[2];break;
 case 'Length Converter':let factors={Meters:1,Kilometers:1000,Miles:1609.344,Feet:.3048,Inches:.0254};if(!factors[v[1]]||!factors[v[2]])throw 'Select valid units';r=n[0]*factors[v[1]]/factors[v[2]];note=v[2];break;
 case 'Area Calculator':r=n[0]*n[1];note='Square units';break;
 case 'Fuel Cost Calculator':r=n[0]*n[1]/100*n[2];note='Estimated fuel cost';break;
 case 'Date Difference':if(!v[0]||!v[1])throw 'Select both dates';r=Math.abs(new Date(v[1])-new Date(v[0]))/86400000;note='Days';break;
 case 'Profit Margin':if(n[1]===0)throw 'Revenue cannot be zero';r=((n[1]-n[0])/n[1]*100).toFixed(2);note='Profit margin (%)';break;
 case 'Ratio Simplifier':let a=Math.round(n[0]),b=Math.round(n[1]);let gcd=(x,y)=>y?gcd(y,x%y):Math.abs(x);if(a===0&&b===0)throw 'At least one value must be non-zero';let g=gcd(a,b)||1;r=(a/g)+' : '+(b/g);break;
 case 'Square Root':if(n[0]<0)throw 'Enter a non-negative number';r=Math.sqrt(n[0]);break;
 }
 document.getElementById('result').innerHTML='<strong>Result: '+(typeof r==='number'?Number(r).toLocaleString('en-US',{maximumFractionDigits:4}):r)+'</strong><br>'+note;
 }catch(e){document.getElementById('result').textContent=e}
 document.getElementById('result').style.display='block';
}
function page(type){
 document.getElementById('home').style.display='none';
 let p=document.getElementById('page');p.style.display='block';
 const pages={
 about:'<h2>About Calcora</h2><p>Calcora provides free and easy online calculators for everyday life, finance, health, math and conversions. Our mission is to make calculations simple and accessible to everyone.</p>',
 contact:'<h2>Contact Us</h2><p>We welcome your feedback and suggestions. A contact email or form can be added when the website owner chooses a support address.</p>',
 privacy:'<h2>Privacy Policy</h2><p>Calculations are processed locally in your browser. This website does not intentionally send calculator inputs to a Calcora server. Hosting services may collect technical logs. If analytics or advertising services are added, this policy must be updated to describe their cookies and data practices. Do not enter sensitive personal information.</p>'
 };
 p.innerHTML=pages[type]+'<button class="calculate" onclick="home()">Back to Home</button>';
 window.scrollTo(0,0);
}
function home(){
 document.getElementById('home').style.display='block';
 document.getElementById('page').style.display='none';
 window.scrollTo(0,0);
}
render();
</script>
</body>
</html>
