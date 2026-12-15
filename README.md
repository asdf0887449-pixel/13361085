
<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>太空射擊遊戲</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #080d20;
    color: white;
    font-family: Arial, sans-serif;
    text-align: center;
    overflow: hidden;
}

h1 {
    margin: 15px;
    color: #42eaff;
}

#info {
    display: flex;
    justify-content: center;
    gap: 35px;
    margin: 12px;
    font-size: 20px;
}

canvas {
    background: #101a38;
    border: 3px solid #42eaff;
    border-radius: 10px;
    max-width: 95vw;
    max-height: 70vh;
}

button {
    background: #00bfff;
    border: none;
    padding: 12px 28px;
    margin: 12px;
    border-radius: 8px;
    color: white;
    font-size: 18px;
    cursor: pointer;
}

button:hover {
    background: #008fcc;
}

#gameOver {
    display: none;
    position: fixed;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    background: rgba(5, 10, 30, 0.96);
    border: 2px solid #42eaff;
    border-radius: 15px;
    padding: 35px;
    width: 300px;
    z-index: 10;
}

#gameOver h2 {
    color: #ff5252;
    margin-bottom: 15px;
}

#gameOver p {
    font-size: 20px;
    margin-bottom: 10px;
}

#help {
    color: #b9c7e8;
    margin: 8px;
    font-size: 14px;
}
</style>
</head>

<body>

<h1>🚀 太空射擊遊戲</h1>

<div id="info">
    <div>分數：<span id="score">0</span></div>
    <div>生命：<span id="lives">3</span></div>
</div>

<canvas id="game" width="600" height="500"></canvas>

<p id="help">
    操作：← → 或 A、D 移動，空白鍵發射子彈
</p>

<button onclick="restartGame()">重新開始</button>

<div id="gameOver">
    <h2>GAME OVER</h2>
    <p>遊戲結束！</p>
    <p>最終分數：<span id="finalScore">0</span></p>
    <button onclick="restartGame()">再玩一次</button>
</div>

<script>

const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

let score = 0;
let lives = 3;
let gameRunning = true;

let bullets = [];
let enemies = [];
let stars = [];

let keys = {};

let frame = 0;

// 玩家設定
const player = {
    x: 280,
    y: 440,
    width: 40,
    height: 40,
    speed: 6
};

// 背景星星
for (let i = 0; i < 70; i++) {
    stars.push({
        x: Math.random() * 600,
        y: Math.random() * 500,
        speed: Math.random() * 2 + 0.5
    });
}

// 鍵盤控制
document.addEventListener("keydown", function(e) {
    keys[e.key.toLowerCase()] = true;

    if (e.code === "Space") {
        e.preventDefault();
        if (gameRunning) shoot();
    }
});

document.addEventListener("keyup", function(e) {
    keys[e.key.toLowerCase()] = false;
});

// 發射子彈
function shoot() {
    if (bullets.length < 5) {
        bullets.push({
            x: player.x + player.width / 2 - 3,
            y: player.y,
            speed: 8,
            width: 6,
            height: 15
        });
    }
}

// 產生敵人
function createEnemy() {
    enemies.push({
        x: Math.random() * 550,
        y: -40,
        width: 35,
        height: 35,
        speed: 2 + Math.random() * 2
    });
}

// 畫玩家
function drawPlayer() {
    ctx.fillStyle = "#42eaff";

    ctx.beginPath();
    ctx.moveTo(player.x + 20, player.y);
    ctx.lineTo(player.x + 40, player.y + 40);
    ctx.lineTo(player.x + 20, player.y + 30);
    ctx.lineTo(player.x, player.y + 40);
    ctx.closePath();
    ctx.fill();

    ctx.fillStyle = "#ffffff";
    ctx.fillRect(player.x + 17, player.y + 23, 6, 8);
}

// 畫敵人
function drawEnemies() {
    enemies.forEach(enemy => {
        ctx.fillStyle = "#ff5252";

        ctx.beginPath();
        ctx.arc(
            enemy.x + 17,
            enemy.y + 17,
            17,
            0,
            Math.PI * 2
        );
        ctx.fill();

        ctx.fillStyle = "white";
        ctx.fillRect(enemy.x + 8, enemy.y + 10, 6, 6);
        ctx.fillRect(enemy.x + 22, enemy.y + 10, 6, 6);
    });
}

// 畫子彈
function drawBullets() {
    ctx.fillStyle = "#ffff00";

    bullets.forEach(bullet => {
        ctx.fillRect(
            bullet.x,
            bullet.y,
            bullet.width,
            bullet.height
        );
    });
}

// 背景星星
function drawStars() {
    ctx.fillStyle = "white";

    stars.forEach(star => {
        ctx.fillRect(star.x, star.y, 2, 2);

        star.y += star.speed;

        if (star.y > 500) {
            star.y = 0;
            star.x = Math.random() * 600;
        }
    });
}

// 碰撞判定
function collision(a, b) {
    return (
        a.x < b.x + b.width &&
        a.x + a.width > b.x &&
        a.y < b.y + b.height &&
        a.y + a.height > b.y
    );
}

// 更新玩家
function updatePlayer() {
    if (keys["arrowleft"] || keys["a"]) {
        player.x -= player.speed;
    }

    if (keys["arrowright"] || keys["d"]) {
        player.x += player.speed;
    }

    player.x = Math.max(
        0,
        Math.min(560, player.x)
    );
}

// 更新子彈
function updateBullets() {
    bullets.forEach((bullet, index) => {
        bullet.y -= bullet.speed;

        if (bullet.y < 0) {
            bullets.splice(index, 1);
        }
    });
}

// 更新敵人
function updateEnemies() {
    enemies.forEach((enemy, index) => {
        enemy.y += enemy.speed;

        // 敵人碰到玩家
        if (collision(enemy, player)) {
            enemies.splice(index, 1);
            lives--;
            document.getElementById("lives").textContent = lives;

            if (lives <= 0) {
                endGame();
            }
        }

        // 敵人飛出畫面
        else if (enemy.y > 500) {
            enemies.splice(index, 1);
            lives--;

            document.getElementById("lives").textContent = lives;

            if (lives <= 0) {
                endGame();
            }
        }
    });
}

// 子彈擊中敵人
function checkHit() {
    bullets.forEach((bullet, bIndex) => {
        enemies.forEach((enemy, eIndex) => {

            if (collision(bullet, enemy)) {

                bullets.splice(bIndex, 1);
                enemies.splice(eIndex, 1);

                score += 10;

                document.getElementById("score")
                    .textContent = score;
            }

        });
    });
}

// 遊戲結束
function endGame() {
    gameRunning = false;

    document.getElementById("finalScore")
        .textContent = score;

    document.getElementById("gameOver")
        .style.display = "block";
}

// 遊戲主畫面
function gameLoop() {

    if (!gameRunning) return;

    ctx.clearRect(0, 0, 600, 500);

    drawStars();

    updatePlayer();
    updateBullets();
    updateEnemies();

    checkHit();

    drawPlayer();
    drawBullets();
    drawEnemies();

    frame++;

    // 每 50 個畫面產生一個敵人
    if (frame % 50 === 0) {
        createEnemy();
    }

    requestAnimationFrame(gameLoop);
}

// 重新開始
function restartGame() {

    score = 0;
    lives = 3;
    frame = 0;

    bullets = [];
    enemies = [];

    player.x = 280;

    keys = {};

    document.getElementById("score").textContent = 0;
    document.getElementById("lives").textContent = 3;

    document.getElementById("gameOver")
        .style.display = "none";

    gameRunning = true;

    gameLoop();
}

// 開始遊戲
gameLoop();

</script>

</body>
</html>
