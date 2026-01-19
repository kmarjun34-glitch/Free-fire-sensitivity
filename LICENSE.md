const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');

const player = {
    x: 50,
    y: 50,
    width: 30,
    height: 30,
    color: 'blue',
    speed: 5
};

const bullets = [];
const enemies = [];

// Enemy creation
for(let i=0; i<5; i++){
    enemies.push({
        x: Math.random() * (canvas.width-30),
        y: Math.random() * (canvas.height-30),
        width: 30,
        height: 30,
        color: 'red'
    });
}

// Movement control
const keys = {};
document.addEventListener('keydown', (e) => { keys[e.key] = true; });
document.addEventListener('keyup', (e) => { keys[e.key] = false; });

// Shooting
document.addEventListener('keydown', (e) => {
    if(e.key === ' '){
        bullets.push({
            x: player.x + player.width/2 - 5,
            y: player.y,
            width: 10,
            height: 10,
            color: 'yellow',
            speed: 7
        });
    }
});

function update() {
    // Player movement
    if(keys['ArrowUp'] && player.y > 0) player.y -= player.speed;
    if(keys['ArrowDown'] && player.y < canvas.height - player.height) player.y += player.speed;
    if(keys['ArrowLeft'] && player.x > 0) player.x -= player.speed;
    if(keys['ArrowRight'] && player.x < canvas.width - player.width) player.x += player.speed;

    // Bullet movement
    bullets.forEach((bullet, index) => {
        bullet.y -= bullet.speed;
        // Remove bullets outside canvas
        if(bullet.y < 0) bullets.splice(index, 1);
    });

    // Collision with enemies
    bullets.forEach((bullet, bIndex) => {
        enemies.forEach((enemy, eIndex) => {
            if(bullet.x < enemy.x + enemy.width &&
               bullet.x + bullet.width > enemy.x &&
               bullet.y < enemy.y + enemy.height &&
               bullet.y + bullet.height > enemy.y){
                // Remove enemy and bullet
                enemies.splice(eIndex, 1);
                bullets.splice(bIndex, 1);
            }
        });
    });
}

function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // Draw player
    ctx.fillStyle = player.color;
    ctx.fillRect(player.x, player.y, player.width, player.height);

    // Draw bullets
    bullets.forEach(bullet => {
        ctx.fillStyle = bullet.color;
        ctx.fillRect(bullet.x, bullet.y, bullet.width, bullet.height);
    });

    // Draw enemies
    enemies.forEach(enemy => {
        ctx.fillStyle = enemy.color;
        ctx.fillRect(enemy.x, enemy.y, enemy.width, enemy.height);
    });
}

function gameLoop() {
    update();
    draw();
    requestAnimationFrame(gameLoop);
}

gameLoop();
