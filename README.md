<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Pro Automation Panel</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body { margin:0; font-family:Arial; background:#0f172a; color:white;}
.container{padding:15px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:15px}
.card{background:#1e293b;padding:15px;border-radius:15px}
button{padding:8px;margin:5px;border:none;border-radius:8px;cursor:pointer}
.on{background:#22c55e}
.off{background:#ef4444}
.mute{background:#f59e0b}
.muted{background:#92400e}
select,input{width:100%;margin-top:5px;padding:6px;border-radius:6px}
.meter{height:8px;background:#111;margin-top:5px;border-radius:5px}
.bar{height:100%;width:0%;background:#22c55e}
.ind{width:10px;height:10px;border-radius:50%;background:#555;display:inline-block}
.active{background:#22c55e;box-shadow:0 0 5px #22c55e}
</style>
</head>

<body>
<div class="container">

<h2>Automation Dashboard</h2>

<!-- MASTER AUDIO -->
<div class="card">
<h3>Master Audio Source</h3>
<select onchange="globalSource(this.value)">
<option>BGM</option>
<option>AUX</option>
<option>PROJECTOR</option>
<option>MIC</option>
<option>BLUETOOTH</option>
<option>DJ</option>
<option>HDMI</option>
</select>
</div>

<!-- ZONES -->
<div class="grid" id="zones"></div>

<!-- DISPLAY -->
<div class="card">
<h3>Display Control</h3>
<div class="grid">
<script>
for(let i=1;i<=4;i++){
document.write(`
<div>
<h4>Display ${i}</h4>
<select onchange="display(${i},this.value)">
<option>HDMI</option>
<option>TATA SKY</option>
<option>AVER CAMERA</option>
<option>APPLE TV</option>
</select>
</div>`)
}
</script>
</div>
</div>

</div>

<script>

const API="http://192.168.1.50"; // CHANGE CP4 IP
const sources=["BGM","AUX","PROJECTOR","MIC","BLUETOOTH","DJ","HDMI"];

const container=document.getElementById("zones");

for(let i=1;i<=8;i++){
let div=document.createElement("div");
div.className="card";

div.innerHTML=`
<h3>Zone ${i} <span id="ind${i}" class="ind"></span></h3>

<button class="on" onclick="cmd(${i},'ON')">ON</button>
<button class="off" onclick="cmd(${i},'OFF')">OFF</button>
<button id="m${i}" class="mute" onclick="mute(${i})">MUTE</button>

<input type="range" min="0" max="100" value="50" onchange="vol(${i},this.value)">

<select onchange="src(${i},this.value)">
${sources.map(s=>`<option>${s}</option>`).join("")}
</select>

<div class="meter"><div id="bar${i}" class="bar"></div></div>

<div>Status: <span id="st${i}">--</span></div>
`;

container.appendChild(div);
}

function send(d){
fetch(API+"/control",{method:"POST",headers:{"Content-Type":"application/json"},body:JSON.stringify(d)})
}

function cmd(c,s){send({channel:c,cmd:s})}
function vol(c,v){send({channel:c,cmd:"VOLUME",value:v})}
function src(c,v){send({channel:c,cmd:"SOURCE",value:v})}
function mute(c){send({channel:c,cmd:"MUTE_TOGGLE"})}
function globalSource(v){send({cmd:"GLOBAL_SOURCE",value:v})}
function display(z,v){send({cmd:"DISPLAY_SOURCE",zone:z,value:v})}

function update(){
fetch(API+"/status")
.then(r=>r.json())
.then(d=>{
if(d.channels){
d.channels.forEach((s,i)=>document.getElementById("st"+(i+1)).innerText=s)
}
if(d.active){
d.active.forEach((a,i)=>{
let el=document.getElementById("ind"+(i+1));
a?el.classList.add("active"):el.classList.remove("active")
})
}
if(d.levels){
d.levels.forEach((l,i)=>{
document.getElementById("bar"+(i+1)).style.width=l+"%"
})
}
if(d.mute){
d.mute.forEach((m,i)=>{
let b=document.getElementById("m"+(i+1));
b.innerText=m?"MUTED":"MUTE";
m?b.classList.add("muted"):b.classList.remove("muted")
})
}
})
}

setInterval(update,1000);

</script>

</body>
</html>
