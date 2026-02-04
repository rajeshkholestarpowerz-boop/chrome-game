<!DOCTYPE html>
<html>
<head>
<title>Chrome Simple Game</title>
<style>
  body { background:#1e1e1e; text-align:center; }
  canvas { background:#fff; margin-top:20px; }
</style>
</head>

<body>
<h2 style="color:white">Jump Game – Press SPACE to jump</h2>
<canvas id="game" width="600" height="200"></canvas>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

// player
let player = {
  x: 50,
  y: 150,
  width: 30,
  height: 30,
  dy: 0,
  gravity: 0.6,
  jumpPower: -12,
  onGround: true
};

// obstacle
let box = {
  x: 600,
  y: 160,
  width: 25,
  height: 25,
  speed: 6
};

let score = 0;
let gameOver = false;

// controls
document.addEventListener("keydown", function(e) {
  if (e.code === "Space" && player.onGround) {
    player.dy = player.jumpPower;
    player.onGround = false;
  }
});

function update() {
  if (gameOver) return;

  // player physics
  player.dy += player.gravity;
  player.y += player.dy;

  if (player.y >= 150) {
    player.y = 150;
    player.onGround = true;
  }

  // move obstacle
  box.x -= box.speed;
  if (box.x < -30) {
    box.x = 600;
    score++;
    box.speed += 0.2;
  }

  // collision
  if (
    player.x < box.x + box.width &&
    player.x + player.width > box.x &&
    player.y < box.y + box.height &&
    player.y + player.height > box.y
  ) {
    gameOver = true;
    alert("Game Over! Score: " + score);
    location.reload();
  }
}

function draw() {
  ctx.clearRect(0,0,600,200);

  // ground
  ctx.fillStyle = "#444";
  ctx.fillRect(0,180,600,20);

  // player
  ctx.fillStyle = "blue";
  ctx.fillRect(player.x, player.y, player.width, player.height);

  // obstacle
  ctx.fillStyle = "red";
  ctx.fillRect(box.x, box.y, box.width, box.height);

  // score
  ctx.fillStyle = "black";
  ctx.font = "16px Arial";
  ctx.fillText("Score: " + score, 10, 20);
}

function loop() {
  update();
  draw();
  requestAnimationFrame(loop);
}

loop();
</script>

</body>
</html>
