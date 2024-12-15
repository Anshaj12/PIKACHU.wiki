<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flappy Bird Game</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #70c5ce;
            overflow: hidden;
        }

        canvas {
            display: block;
            margin: 0 auto;
            background: url('https://i.postimg.cc/wtqCVJsF/background.png') no-repeat center center / cover;
            border: 2px solid #000;
        }

        .game-over {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            text-align: center;
            background-color: rgba(0, 0, 0, 0.7);
            color: #fff;
            padding: 20px;
            border-radius: 10px;
            display: none;
        }

        .start-message {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            text-align: center;
            background-color: rgba(0, 0, 0, 0.5);
            color: #fff;
            padding: 15px;
            border-radius: 8px;
            font-size: 18px;
            display: none;
        }
    </style>
</head>
<body>
    <canvas id="gameCanvas" width="360" height="640"></canvas>
    <div class="game-over" id="gameOver">
        <h1>Game Over</h1>
        <p>Score: <span id="finalScore">0</span></p>
        <button onclick="restartGame()">Restart</button>
    </div>
    <div class="start-message" id="startMessage">
        <p>Tap any key to start</p>
        <p>Press SPACEBAR to play</p>
    </div>

    <script>
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const gameOverDiv = document.getElementById('gameOver');
        const startMessageDiv = document.getElementById('startMessage');
        const finalScoreSpan = document.getElementById('finalScore');

        let bird = { x: 50, y: 150, width: 30, height: 30, gravity: 1.5, lift: -15, velocity: 0 };
        let pipes = [];
        let frame = 0;
        let score = 0;
        let gameRunning = false;
        let pipeSpeed = 2;

        const birdImage = new Image();
        birdImage.src = 'https://i.postimg.cc/7GcjwWtQ/bird.png';

        const pipeImage = new Image();
        pipeImage.src = 'https://i.postimg.cc/dkxcD136/pipe.png';

        function drawBird() {
            ctx.drawImage(birdImage, bird.x, bird.y, bird.width, bird.height);
        }

        function drawPipe(pipe) {
            ctx.drawImage(pipeImage, pipe.x, 0, pipe.width, pipe.top);
            ctx.drawImage(pipeImage, pipe.x, canvas.height - pipe.bottom, pipe.width, pipe.bottom);
        }

        function updatePipes() {
            if (frame % 100 === 0) {
                const gap = 150;
                const topHeight = Math.random() * (canvas.height - gap - 100);
                pipes.push({ x: canvas.width, width: 50, top: topHeight, bottom: canvas.height - topHeight - gap });
            }

            pipes = pipes.filter(pipe => pipe.x + pipe.width > 0);

            pipes.forEach(pipe => {
                pipe.x -= pipeSpeed;
                drawPipe(pipe);

                if (bird.x < pipe.x + pipe.width && bird.x + bird.width > pipe.x &&
                    (bird.y < pipe.top || bird.y + bird.height > canvas.height - pipe.bottom)) {
                    endGame();
                }

                if (pipe.x + pipe.width === bird.x) {
                    score++;
                    if (score % 5 === 0) {
                        pipeSpeed += 0.2; // Gradually increase speed every 5 points
                    }
                }
            });
        }

        function drawScore() {
            ctx.fillStyle = 'black';
            ctx.font = '20px Arial';
            ctx.fillText(`Score: ${score}`, 10, 30);
        }

        function updateBird() {
            bird.velocity += bird.gravity;
            bird.y += bird.velocity;

            if (bird.y + bird.height >= canvas.height || bird.y <= 0) {
                endGame();
            }
        }

        function endGame() {
            gameRunning = false;
            gameOverDiv.style.display = 'block';
            finalScoreSpan.textContent = score;
        }

        function restartGame() {
            bird.y = 150;
            bird.velocity = 0;
            pipes = [];
            frame = 0;
            score = 0;
            pipeSpeed = 2;
            gameRunning = true;
            gameOverDiv.style.display = 'none';
            animate();
        }

        function animate() {
            if (!gameRunning) return;

            ctx.clearRect(0, 0, canvas.width, canvas.height);

            drawBird();
            updateBird();
            updatePipes();
            drawScore();

            frame++;
            requestAnimationFrame(animate);
        }

        function startGame() {
            startMessageDiv.style.display = 'none';
            gameRunning = true;
            animate();
        }

        document.addEventListener('keydown', (e) => {
            if (!gameRunning) {
                startGame();
            } else if (e.code === 'Space' || e.code === 'ArrowUp') {
                bird.velocity = bird.lift;
            }
        });

        document.addEventListener('click', () => {
            if (!gameRunning) {
                startGame();
            }
        });

        // Show start message initially
        startMessageDiv.style.display = 'block';
    </script>
</body>
</html>





