# Drilon
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Space Game FINAL</title>

<style>
body{
    margin:0;
    font-family:Arial;
    background:black;
    overflow:hidden;
    color:white;
}

canvas{
    display:block;
    margin:auto;
    width:100vw;
    height:60vh;
    border:2px solid #222;
}

.screen{
    position:absolute;
    width:100%;
    height:100%;
    background:linear-gradient(#02020a,#000);
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
}

button{
    padding:10px 15px;
    margin:5px;
    cursor:pointer;
}

#ui{
    position:absolute;
    top:10px;
    left:10px;
    background:rgba(0,0,0,0.6);
    padding:8px;
    font-size:12px;
    display:none;
}

#levels{
    display:grid;
    grid-template-columns:repeat(5,1fr);
    gap:5px;
}

#shopItems{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:8px;
}
</style>
</head>

<body>

<!-- MENU -->
<div id="menu" class="screen">
    <h1>🚀 SPACE GAME</h1>
    <button onclick="startGame()">PLAY</button>
    <button onclick="openShop()">SHOP</button>
    <button onclick="openLevels()">LEVELS</button>
</div>

<!-- SHOP -->
<div id="shop" class="screen" style="display:none;">
    <h2>🛒 SHOP</h2>
    <div id="shopItems"></div>
    <button onclick="backMenu()">BACK</button>
</div>

<!-- LEVELS -->
<div id="levelsScreen" class="screen" style="display:none;">
    <h2>📊 LEVELS</h2>
    <div id="levels"></div>
    <button onclick="backMenu()">BACK</button>
</div>

<!-- GAME OVER -->
<div id="gameOver" class="screen" style="display:none;">
    <h1>GAME OVER</h1>
    <button onclick="restart()">RESTART</button>
</div>

<!-- UI -->
<div id="ui">
💰 <span id="money">0</span> |
🏆 <span id="score">0</span> |
❤️ <span id="hp">100</span>
</div>

<canvas id="game"></canvas>

<script>

const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");

canvas.width=900;
canvas.height=500;

// STATE
let running=false;

let player={x:450,y:420,targetX:450,hp:100};

let bullets=[];
let rocks=[];
let enemies=[];
let particles=[];

let money=0;
let score=0;

let selectedLevel=0;

// LEVELS (FIXED)
const levelNames=[
"Easy 1","Easy 2",
"Normal 1","Normal 2",
"Hard 1","Hard 2",
"Expert 1","Expert 2",
"Master","Final"
];

// 8 SHIPS (NO SCROLL)
let ships=[
 {name:"Scout",color:"#00d9ff",price:0},
 {name:"Fighter",color:"#00ff88",price:30},
 {name:"Blazer",color:"#ffcc00",price:50},
 {name:"Shadow",color:"#ff00ff",price:70},
 {name:"Storm",color:"#00ffff",price:90},
 {name:"Titan",color:"#ff3300",price:120},
 {name:"Ghost",color:"#ffffff",price:150},
 {name:"Ultra",color:"#66ff66",price:200}
];

let owned=[true,false,false,false,false,false,false,false];
let ship=0;

// SHOOT
let shooting=false;
let lastShot=0;

// ---------------- MENU ----------------
function startGame(){
    hideAll();
    document.getElementById("ui").style.display="block";
    running=true;
}

function openShop(){
    hideAll();
    document.getElementById("shop").style.display="flex";
    renderShop();
}

function openLevels(){
    hideAll();
    document.getElementById("levelsScreen").style.display="flex";
    renderLevels();
}

function backMenu(){
    hideAll();
    document.getElementById("menu").style.display="flex";
}

function restart(){
    location.reload();
}

function hideAll(){
    document.querySelectorAll(".screen").forEach(s=>s.style.display="none");
}

// ---------------- SHOP ----------------
function renderShop(){

    let box=document.getElementById("shopItems");
    box.innerHTML="";

    box.style.gridTemplateColumns="repeat(4,1fr)";

    ships.forEach((s,i)=>{

        let d=document.createElement("div");

        d.style.background="#111";
        d.style.border="1px solid #333";
        d.style.padding="6px";
        d.style.textAlign="center";
        d.style.fontSize="11px";

        d.innerHTML=`
            <svg width="40" height="40">
                <polygon points="20,5 5,35 20,25 35,35"
                fill="${s.color}" />
            </svg>
            <div>${s.name}</div>
            <div>$${s.price}</div>
            <button>${owned[i]?"SELECT":"BUY"}</button>
        `;

        d.querySelector("button").onclick=()=>{
            if(owned[i]) ship=i;
            else if(money>=s.price){
                money-=s.price;
                owned[i]=true;
                ship=i;
                updateUI();
                renderShop();
            }
        };

        box.appendChild(d);
    });
}

// ---------------- LEVELS ----------------
function renderLevels(){

    let box=document.getElementById("levels");
    box.innerHTML="";

    levelNames.forEach((n,i)=>{

        let b=document.createElement("div");

        b.innerText=n;

        b.style.padding="6px";
        b.style.fontSize="10px";
        b.style.border="1px solid #444";
        b.style.textAlign="center";
        b.style.cursor="pointer";

        b.style.background=(i===selectedLevel)?"#00ff88":"#111";
        b.style.color=(i===selectedLevel)?"#000":"#fff";

        b.onclick=()=>{
            selectedLevel=i;
            updateUI();
            renderLevels();
        };

        box.appendChild(b);
    });
}

// ---------------- INPUT ----------------
canvas.addEventListener("mousemove",(e)=>{
    let r=canvas.getBoundingClientRect();
    player.targetX=e.clientX-r.left;
});

canvas.addEventListener("mousedown",()=>shooting=true);
canvas.addEventListener("mouseup",()=>shooting=false);

// ---------------- SPAWN ----------------
function spawnRock(){
    if(!running) return;

    rocks.push({
        x:Math.random()*860,
        y:-20,
        size:15,
        speed:1+selectedLevel*0.2
    });
}
setInterval(spawnRock,500);

function spawnEnemy(){
    if(!running) return;

    enemies.push({
        x:Math.random()*860,
        y:-50,
        speed:1.5
    });
}
setInterval(spawnEnemy,2500);

// ---------------- EXPLOSION ----------------
function boom(x,y,color){
    for(let i=0;i<10;i++){
        particles.push({
            x,y,
            vx:(Math.random()-0.5)*4,
            vy:(Math.random()-0.5)*4,
            life:20,
            color
        });
    }
}

// ---------------- UPDATE ----------------
function update(){

    player.x+=(player.targetX-player.x)*0.35;

    if(shooting && Date.now()-lastShot>120){
        bullets.push({x:player.x,y:player.y});
        lastShot=Date.now();
    }

    bullets.forEach((b,i)=>{
        b.y-=14;
        if(b.y<0) bullets.splice(i,1);
    });

    rocks.forEach((r,ri)=>{
        r.y+=r.speed;

        if(r.y>500){
            player.hp-=10;
            rocks.splice(ri,1);
        }

        bullets.forEach((b,bi)=>{
            if(Math.abs(b.x-r.x)<20 && Math.abs(b.y-r.y)<20){
                boom(r.x,r.y,"gray");
                rocks.splice(ri,1);
                bullets.splice(bi,1);
                money+=5;
                score+=10;
                updateUI();
            }
        });
    });

    enemies.forEach((e,ei)=>{
        e.y+=e.speed;
        e.x+=(player.x-e.x)*0.02;

        if(e.y>500){
            player.hp-=20;
            enemies.splice(ei,1);
        }

        bullets.forEach((b,bi)=>{
            if(Math.abs(b.x-e.x)<20 && Math.abs(b.y-e.y)<20){
                boom(e.x,e.y,"red");
                enemies.splice(ei,1);
                bullets.splice(bi,1);
                score+=25;
                updateUI();
            }
        });
    });

    particles.forEach((p,i)=>{
        p.x+=p.vx;
        p.y+=p.vy;
        p.life--;
        if(p.life<=0) particles.splice(i,1);
    });

    if(player.hp<=0){
        running=false;
        document.getElementById("gameOver").style.display="flex";
    }
}

// ---------------- DRAW ----------------
function draw(){

    let g=ctx.createRadialGradient(450,250,50,450,250,600);
    g.addColorStop(0,"#0a0a2a");
    g.addColorStop(1,"#000");
    ctx.fillStyle=g;
    ctx.fillRect(0,0,900,500);

    for(let i=0;i<80;i++){
        let x=(i*120+performance.now()/50)%900;
        let y=(i*70)%500;
        ctx.fillStyle="white";
        ctx.fillRect(x,y,2,2);
    }

    ctx.fillStyle=ships[ship].color;
    ctx.beginPath();
    ctx.moveTo(player.x,player.y-18);
    ctx.lineTo(player.x-14,player.y+18);
    ctx.lineTo(player.x+14,player.y+18);
    ctx.closePath();
    ctx.fill();

    ctx.fillStyle="yellow";
    bullets.forEach(b=>{
        ctx.fillRect(b.x,b.y,3,10);
    });

    rocks.forEach(r=>{
        ctx.fillStyle="#555";
        ctx.beginPath();
        ctx.arc(r.x,r.y,r.size,0,Math.PI*2);
        ctx.fill();
    });

    enemies.forEach(e=>{
        ctx.fillStyle="red";
        ctx.beginPath();
        ctx.arc(e.x,e.y,12,0,Math.PI*2);
        ctx.fill();
    });

    particles.forEach(p=>{
        ctx.fillStyle=p.color;
        ctx.fillRect(p.x,p.y,2,2);
    });

    ctx.fillStyle="red";
    ctx.fillRect(10,460,player.hp*2,10);
}

// ---------------- UI ----------------
function updateUI(){
    document.getElementById("money").innerText=money;
    document.getElementById("score").innerText=score;
    document.getElementById("hp").innerText=player.hp;
}

// ---------------- LOOP ----------------
function loop(){
    update();
    draw();
    requestAnimationFrame(loop);
}
loop();

</script>

</body>
</html>
