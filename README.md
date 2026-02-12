# didactic-sniffle
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Advanced Shooter Game</title>
<style>
    body { margin:0; overflow:hidden; background:black; }
    canvas { display:block; margin:auto; }
</style>
</head>
<body>
<canvas id="gameCanvas"></canvas>

<script>
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

let keys = {};
document.addEventListener("keydown", e => keys[e.code] = true);
document.addEventListener("keyup", e => keys[e.code] = false);

let score = 0;
let gameOver = false;

// 🌈 Gradient Background
function drawBackground() {
    let gradient = ctx.createLinearGradient(0, 0, 0, canvas.height);
    gradient.addColorStop(0, "#0f2027");
    gradient.addColorStop(0.5, "#203a43");
    gradient.addColorStop(1, "#2c5364");
    ctx.fillStyle = gradient;
    ctx.fillRect(0, 0, canvas.width, canvas.height);
}

// 🧍 Player with sprite animation
let player = {
    x: canvas.width/2 - 30,
    y: canvas.height - 100,
    width: 60,
    height: 60,
    speed: 7,
    frame: 0
};

function drawPlayer() {
    ctx.save();
    ctx.translate(player.x, player.y);

    // Animate color change for sprite effect
    let colors = ["#00ffff", "#00ccff", "#0099ff"];
    ctx.fillStyle = colors[player.frame % colors.length];

    ctx.shadowColor = "#00ffff";
    ctx.shadowBlur = 20;
    ctx.fillRect(0, 0, player.width, player.height);

    ctx.restore();
    player.frame++;
}

// 🚀 Bullets
let bullets = [];

function shoot() {
    bullets.push({
        x: player.x + player.width/2 - 5,
        y: player.y,
        width: 10,
        height: 20,
        speed: 10
    });
}

function drawBullets() {
    ctx.fillStyle = "yellow";
    ctx.shadowColor = "yellow";
    ctx.shadowBlur = 15;
    bullets.forEach(b => {
        ctx.fillRect(b.x, b.y, b.width, b.height);
    });
}

// 💥 Enemies
let enemies = [];

function spawnEnemy() {
    enemies.push({
        x: Math.random() * (canvas.width - 50),
        y: -50,
        width: 50,
        height: 50,
        speed: 3 + Math.random()*2
    });
}

function drawEnemies() {
    ctx.fillStyle = "red";
    ctx.shadowColor = "red";
    ctx.shadowBlur = 20;
    enemies.forEach(e => {
        ctx.fillRect(e.x, e.y, e.width, e.height);
    });
}

// 💥 Explosion Effect
function explosion(x, y) {
    ctx.fillStyle = "orange";
    ctx.beginPath();
    ctx.arc(x, y, 30, 0, Math.PI*2);
    ctx.fill();
}

function update() {
    if(gameOver) return;

    // Player movement
    if(keys["ArrowLeft"] && player.x > 0) player.x -= player.speed;
    if(keys["ArrowRight"] && player.x + player.width < canvas.width)
        player.x += player.speed;

    // Shooting
    if(keys["Space"]) {
        if(!player.shootingCooldown) {
            shoot();
            player.shootingCooldown = 15;
        }
    }
    if(player.shootingCooldown > 0) player.shootingCooldown--;

    // Move bullets
    bullets.forEach(b => b.y -= b.speed);
    bullets = bullets.filter(b => b.y > 0);

    // Move enemies
    enemies.forEach(e => e.y += e.speed);

    // Collision detection
    enemies.forEach((e, ei) => {
        bullets.forEach((b, bi) => {
            if(
                b.x < e.x + e.width &&
                b.x + b.width > e.x &&
                b.y < e.y + e.height &&
                b.y + b.height > e.y
            ) {
                explosion(e.x + e.width/2, e.y + e.height/2);
                enemies.splice(ei,1);
                bullets.splice(bi,1);
                score += 10;
            }
        });

        // Player collision
        if(
            player.x < e.x + e.width &&
            player.x + player.width > e.x &&
            player.y < e.y + e.height &&
            player.y + player.height > e.y
        ){
            gameOver = true;
        }
    });
}

function drawUI() {
    ctx.shadowBlur = 0;
    ctx.fillStyle = "white";
    ctx.font = "24px Arial";
    ctx.fillText("Score: " + score, 20, 40);

    if(gameOver){
        ctx.font = "60px Arial";
        ctx.fillText("GAME OVER", canvas.width/2 - 180, canvas.height/2);
    }
}

function gameLoop() {
    drawBackground();
    update();
    drawPlayer();
    drawBullets();
    drawEnemies();
    drawUI();
    requestAnimationFrame(gameLoop);
}

setInterval(spawnEnemy, 1000);
gameLoop();
</script>
</body>
</html>
