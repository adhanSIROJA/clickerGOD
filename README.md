# clickerGOD
for clicker game wow
DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GODclickker</title>
<style>
*{
    box-sizing:border-box;
    user-select:none;
    -webkit-tap-highlight-color:transparent;
    outline:none;
}
body{
    margin:0;
    font-family:Arial, sans-serif;
    background:linear-gradient(135deg,#ff6ec4,#7873f5,#4facfe);
    background-size:400% 400%;
    animation:bgMove 15s infinite alternate;
    color:white;
    text-align:center;
}
@keyframes bgMove{
    0%{background-position:left;}
    100%{background-position:right;}
}
.container{
    max-width:600px;
    margin:auto;
    padding:20px;
}
.coin-display{
    font-size:30px;
    margin:15px 0;
    text-shadow:0 0 15px gold;
}
.click-btn{
    font-size:90px;
    cursor:pointer;
    transition:transform 0.08s ease;
    display:inline-block;
    filter:drop-shadow(0 0 15px cyan);
}
.click-btn:active{
    transform:scale(1.25);
}
.shop{
    margin-top:30px;
    text-align:left;
}
.upgrade{
    background:rgba(0,0,0,0.3);
    backdrop-filter:blur(8px);
    padding:15px;
    margin-bottom:15px;
    border-radius:15px;
    box-shadow:0 0 20px rgba(0,0,0,0.4);
}
button{
    background:linear-gradient(90deg,#00f2fe,#4facfe);
    border:none;
    padding:8px 15px;
    border-radius:10px;
    color:white;
    cursor:pointer;
    font-weight:bold;
}
.hidden{display:none;}
input{
    padding:10px;
    border-radius:10px;
    border:none;
    font-size:16px;
}
.login-box{
    margin-top:120px;
}
.floating{
    position:absolute;
    font-size:18px;
    animation:floatUp 1s forwards;
    text-shadow:0 0 8px yellow;
}
@keyframes floatUp{
    0%{opacity:1;transform:translateY(0);}
    100%{opacity:0;transform:translateY(-60px);}
}
</style>
</head>
<body>

<div class="container">

<div id="login" class="login-box">
    <h1>Masukkan Nama</h1>
    <input type="text" id="username" placeholder="Nama kamu">
    <button onclick="startGame()">Masuk</button>
</div>

<div id="game" class="hidden">
    <h1>GOD CLICK⚜
    </h1>
    <div id="playerName"></div>

    <div class="coin-display">
        💰 <span id="coins">0</span>
    </div>

    <div class="click-btn" id="clickBtn">🖱</div>

    <div class="shop">
        <h2>prabowo suka nyawit</h2>

        <div class="upgrade">
            <h3>🕐➕ Per Second</h3>
            <p>Level: <span id="psLevel">0</span></p>
            <p>+<span id="psValue">0</span> / second</p>
            <p>Harga: <span id="psCost">100</span> 💰</p>
            <button onclick="buyPerSecond()">Beli</button>
        </div>

        <div class="upgrade">
            <h3>🕹+ Per Click</h3>
            <p>Level: <span id="pcLevel">0</span></p>
            <p>+<span id="pcValue">1</span> / click</p>
            <p>Harga: <span id="pcCost">10</span> 💰</p>
            <button onclick="buyPerClick()">Beli</button>
        </div>
    </div>
</div>
</div>

<script>
let coins=0,perClick=1,perSecond=0;
let psLevel=0,pcLevel=0;
let psCost=100,pcCost=10;
let holdInterval=null;

function formatNumber(num){
    if(num<1e15){
        if(num>=1e12)return(num/1e12).toFixed(1)+"T";
        if(num>=1e9)return(num/1e9).toFixed(1)+"B";
        if(num>=1e6)return(num/1e6).toFixed(1)+"M";
        if(num>=1e3)return(num/1e3).toFixed(1)+"K";
        return Math.floor(num);
    }
    return num.toExponential(2);
}

function updateUI(){
    document.getElementById("coins").innerText=formatNumber(coins);
    document.getElementById("psLevel").innerText=psLevel;
    document.getElementById("pcLevel").innerText=pcLevel;
    document.getElementById("psValue").innerText=Math.floor(perSecond);
    document.getElementById("pcValue").innerText=Math.floor(perClick);
    document.getElementById("psCost").innerText=formatNumber(psCost);
    document.getElementById("pcCost").innerText=formatNumber(pcCost);
}

function addClick(x,y){
    coins+=perClick;
    showFloating(x,y,"+"+formatNumber(perClick));
    updateUI();
}

function showFloating(x,y,text){
    const span=document.createElement("span");
    span.className="floating";
    span.style.left=x+"px";
    span.style.top=y+"px";
    span.innerText=text;
    document.body.appendChild(span);
    setTimeout(()=>span.remove(),1000);
}

function buyPerSecond(){
    if(coins>=psCost){
        coins-=psCost;
        psLevel++;
        perSecond+=5+(psLevel*0.5);
        psCost*=1.8;
        updateUI();
    }
}

function buyPerClick(){
    if(coins>=pcCost){
        coins-=pcCost;
        pcLevel++;
        perClick+=2+(pcLevel*0.3);
        pcCost*=2;
        updateUI();
    }
}

setInterval(()=>{
    coins+=perSecond;
    updateUI();
},1000);

const clickBtn=document.getElementById("clickBtn");
clickBtn.addEventListener("mousedown",(e)=>{
    addClick(e.clientX,e.clientY);
    holdInterval=setInterval(()=>{
        coins+=perClick;
        updateUI();
    },70);
});
clickBtn.addEventListener("mouseup",()=>clearInterval(holdInterval));
clickBtn.addEventListener("mouseleave",()=>clearInterval(holdInterval));

function startGame(){
    const name=document.getElementById("username").value.trim();
    if(name==="")return alert("Masukkan nama dulu");
    document.getElementById("login").classList.add("hidden");
    document.getElementById("game").classList.remove("hidden");
    document.getElementById("playerName").innerText="Player: "+name;
}

/* ===== SAVE SYSTEM + OFFLINE PROGRESS ===== */

function saveGame(){
    const data={
        coins,perClick,perSecond,
        psLevel,pcLevel,
        psCost,pcCost,
        lastTime:Date.now()
    };
    localStorage.setItem("emojiClickerSave",JSON.stringify(data));
}

function loadGame(){
    const saved=localStorage.getItem("emojiClickerSave");
    if(saved){
        const data=JSON.parse(saved);

        coins=data.coins||0;
        perClick=data.perClick||1;
        perSecond=data.perSecond||0;
        psLevel=data.psLevel||0;
        pcLevel=data.pcLevel||0;
        psCost=data.psCost||100;
        pcCost=data.pcCost||10;

        const now=Date.now();
        const diff=Math.floor((now-data.lastTime)/1000);
        if(diff>0){
            coins+=diff*perSecond;
        }
    }
}

setInterval(saveGame,5000);
window.addEventListener("beforeunload",saveGame);

loadGame();
updateUI();
</script>

</body>
</html>
