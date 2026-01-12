<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>Crash 1x Final Demo</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#0b0f1a;color:#fff;font-family:Arial}
.green{color:#00ff88}
.red{color:#ff5555}

.top{background:#0e1628;padding:8px;display:flex;gap:6px;overflow-x:auto}
.top span{padding:5px 10px;border-radius:6px;background:#141c33;font-size:13px}

.header{background:#0e1628;padding:10px 15px;display:flex;justify-content:space-between}
.logo{color:#2bbcff;font-weight:bold;font-size:20px}

.main{display:grid;grid-template-columns:2fr 1fr;gap:10px;padding:10px}

.game{background:#0e1628;border-radius:10px;padding:10px;text-align:center}
#multiplier{font-size:64px;color:#00ffcc}
canvas{background:#0b0f1a;border-radius:8px;margin-top:10px}

.controls,.panel{
 background:#0e1628;border-radius:10px;padding:10px;margin-top:10px
}
.controls input,.controls button{
 width:100%;padding:8px;margin:4px 0;font-size:16px;border-radius:6px;border:none;cursor:pointer
}
.controls button{background:#2bbcff;color:#000;font-weight:bold}
.cash{background:#00ff88}

.row{
 display:flex;justify-content:space-between;
 font-size:13px;border-bottom:1px solid #222;padding:3px 0
}
</style>
</head>

<body>

<div class="top" id="historyTop"></div>

<div class="header">
 <div class="logo">1x Crash</div>
 <div>
   الرصيد: <span id="balance">100</span> ج |
   الصافي: <span id="net" class="green">0</span> ج
 </div>
</div>

<div class="main">

<div class="game">
 <div id="multiplier">1.00x</div>
 <canvas id="chart" width="400" height="200"></canvas>
</div>

<div>
 <div class="controls">
  <input type="number" id="bet" value="10" placeholder="الرهان">
  <input type="number" id="auto" value="2" step="0.1" placeholder="كاش أوت تلقائي">
  <button onclick="start()">Place Bet</button>
  <button class="cash" onclick="cash()">Cash Out</button>
  <button onclick="resetBalance()" style="background:#ff5555;color:#fff;">Reset Balance</button>
 </div>

 <div class="panel">
  <h4>👥 لاعبين وهميين</h4>
  <div id="players"></div>
 </div>

 <div class="panel">
  <h4>📊 تسجيل الأرباح / الخسائر</h4>
  <div id="log"></div>
 </div>
</div>

</div>

<script>
// الرصيد والصافي
let balance=100, net=0;
let bet=0, m=1, crash=0;
let run=false, cashed=false, timer;
let ctx=document.getElementById("chart").getContext("2d");
let x=0;

// أسماء اللاعبين الوهميين
const names=["Ali","Omar","Mina","Kareem","Hassan","Youssef","Adel","Samy"];

// توليد رقم Crash عشوائي لكل جولة (محدش يعرفه)
function rndCrash(){ return (Math.random()*6+1).toFixed(2); }

function start(){
 if(run) return;
 bet=+betInp.value;
 if(bet>balance) return alert("الرصيد مش كفاية");

 balance-=bet;
 update();

 m=1; x=0; cashed=false;
 crash=rndCrash(); // الرقم العشوائي لكل جولة
	run=true;
 ctx.clearRect(0,0,400,200);

	timer=setInterval(step,60);
}

function step(){
 m+=0.02;
 mult.innerText=m.toFixed(2)+"x";
 draw();
 fakePlayers();

	if(!cashed && m>=autoInp.value) cash();
	if(m>=crash) end();
}

function cash(){
 if(!run||cashed) return;
 cashed=true;

 let win=+(bet*m).toFixed(2);
 balance+=win;
 net+=win-bet;

 addLog("ربح", win-bet, m);
 update();
}

function end(){
 clearInterval(timer);
 run=false;
 mult.innerText=crash+"x 💥";

	if(!cashed){
   net-=bet;
   addLog("خسارة", -bet, crash);
   update();
 }

	addHist(crash);
}

function resetBalance(){
 balance=100;
 net=0;
 update();
 log.innerHTML="";
 alert("تم إعادة ضبط الرصيد والصافي!");
}

function update(){
 bal.innerText=balance.toFixed(2);
 netSpan.innerText=net.toFixed(2);
 netSpan.className = net>=0 ? "green" : "red";
}

function draw(){
 ctx.strokeStyle="#00ffcc";
 ctx.beginPath();
 ctx.moveTo(x,200);
 ctx.lineTo(x,200-m*30);
 ctx.stroke();
 x+=4;
}

function fakePlayers(){
 // ترتيب اللاعبين حسب الرقم العشوائي
 let arr=[];
 for(let i=0;i<5;i++){
   let n=names[Math.random()*names.length|0];
   let a=(Math.random()*50+5).toFixed(0);
   let o=(Math.random()*m).toFixed(2);
   arr.push({n,a,o});
 }
	// ترتيب اللاعبين حسب المضاعف
	arr.sort((a,b)=>b.o-a.o);
	players.innerHTML="";
	arr.forEach(p=>{
		players.innerHTML+=
		`<div class="row">
		 <span>${p.n}</span>
		 <span>${p.a} ج</span>
		 <span class="green">${p.o}x</span>
		</div>`;
	});
}

function addLog(type, amount, at){
 let c=amount>=0?"green":"red";
 log.innerHTML=
 `<div class="row ${c}">
   <span>${type}</span>
   <span>${amount.toFixed(2)} ج</span>
   <span>${at}x</span>
 </div>` + log.innerHTML;
}

function addHist(v){
 let c=v>=2?"green":"red";
 historyTop.innerHTML+=`<span class="${c}">${v}x</span>`;
}

// العناصر
const mult=document.getElementById("multiplier"),
betInp=document.getElementById("bet"),
autoInp=document.getElementById("auto"),
bal=document.getElementById("balance"),
netSpan=document.getElementById("net"),
log=document.getElementById("log"),
players=document.getElementById("players"),
historyTop=document.getElementById("historyTop");
</script>

</body>
</html>
