<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>貪吃蛇 - AI競技</title>
    <style>
        *{margin:0;padding:0;box-sizing:border-box}
        body{font-family:'Microsoft JhengHei',sans-serif;background:linear-gradient(135deg,#0f0c29,#302b63,#24243e);color:white;display:flex;justify-content:center;align-items:center;min-height:100vh}
        .game-container{text-align:center;background:rgba(0,0,0,0.85);padding:20px;border-radius:15px;box-shadow:0 0 30px rgba(0,255,100,0.5);border:2px solid #00ff88}
        h1{margin-bottom:15px;color:#00ff88;text-shadow:0 0 10px #00ff88}
        .controls{margin-bottom:12px;font-size:15px;opacity:0.9}
        .info{display:flex;justify-content:center;gap:25px;margin-bottom:12px;flex-wrap:wrap}
        .score,.length,.level,.ai-count{font-size:18px}
        .score{color:#ffd700}.length{color:#88ffcc}.level{color:#ffcc66}.ai-count{color:#ff6666}
        .color-picker{margin:12px 0 20px;display:flex;justify-content:center;gap:10px;flex-wrap:wrap}
        .color-btn{width:40px;height:40px;border-radius:50%;border:3px solid white;cursor:pointer;transition:all 0.3s}
        .color-btn.active{border:4px solid #ffd700;transform:scale(1.15)}
        canvas{background:#111;border:3px solid #00ff88;border-radius:8px;image-rendering:pixelated;box-shadow:0 0 25px rgba(0,255,136,0.6)}
        .game-over{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);background:rgba(0,0,0,0.95);padding:30px 50px;border-radius:15px;border:3px solid #ff4444;display:none;flex-direction:column;align-items:center}
        button{margin-top:15px;padding:12px 30px;font-size:18px;background:#00ff88;color:#111;border:none;border-radius:8px;cursor:pointer;font-weight:bold}
        button:hover{background:#00cc6a;transform:scale(1.05)}
    </style>
</head>
<body>
    <div class="game-container">
        <h1>🐍 貪吃蛇 - AI 競技模式</h1>
        <div class="controls">↑↓←→ 或 WASD 移動　｜　空格鍵 暫停/繼續</div>
        <div class="info">
            <div class="score">分數: <span id="score">0</span></div>
            <div class="length">長度: <span id="length">1</span></div>
            <div class="level">等級: <span id="level">1</span></div>
            <div class="ai-count">敵人數量: <span id="aiCount">0</span></div>
        </div>
        <div class="color-picker">
            <div class="color-btn active" data-color="#00ff88" style="background:#00ff88" title="綠色"></div>
            <div class="color-btn" data-color="#ff3366" style="background:#ff3366" title="紅色"></div>
            <div class="color-btn" data-color="#4488ff" style="background:#4488ff" title="藍色"></div>
            <div class="color-btn" data-color="#ffffff" style="background:#ffffff" title="白色"></div>
            <div class="color-btn" data-color="#ffaa33" style="background:#ffaa33" title="橘色"></div>
        </div>
        <canvas id="gameCanvas" width="600" height="600"></canvas>
    </div>

    <div id="gameOverScreen" class="game-over">
        <h2>遊戲結束！</h2>
        <p id="endReason" style="margin:10px 0;color:#ff6666"></p>
        <p>最終分數: <span id="finalScore">0</span></p>
        <button onclick="restartGame()">重新開始</button>
    </div>

    <script>
        // 完整遊戲程式碼（與之前相同，已優化）
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const scoreElement = document.getElementById('score');
        const lengthElement = document.getElementById('length');
        const levelElement = document.getElementById('level');
        const aiCountElement = document.getElementById('aiCount');
        const gameOverScreen = document.getElementById('gameOverScreen');
        const finalScoreElement = document.getElementById('finalScore');
        const endReasonElement = document.getElementById('endReason');

        const gridSize = 20;
        const tileCount = canvas.width / gridSize;
        
        let snake = [{x: 10, y: 10}];
        let foods = [];
        let dx = 1, dy = 0;
        let score = 0;
        let gameSpeed = 160;
        let isPaused = false;
        let gameOverFlag = false;
        let snakeColor = "#00ff88";
        let currentLevel = 1;
        let aiSnakes = [];
        const aiColors = ["#ff00ff", "#00ffff", "#ffff00", "#ff8800", "#88ff00"];

        document.querySelectorAll('.color-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.color-btn').forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
                snakeColor = btn.dataset.color;
            });
        });

        function getMaxFoods() {
            const l = snake.length;
            if (l < 8) return 10;
            if (l < 15) return 8;
            if (l < 25) return 6;
            if (l < 40) return 4;
            return 2;
        }

        function generateFoods() {
            const target = getMaxFoods();
            while (foods.length < target) {
                let food, attempts = 0;
                do {
                    food = {x: Math.floor(Math.random()*tileCount), y: Math.floor(Math.random()*tileCount)};
                    attempts++;
                } while ((snake.some(s=>s.x===food.x&&s.y===food.y) || foods.some(f=>f.x===food.x&&f.y===food.y) || aiSnakes.some(ai=>ai.body.some(b=>b.x===food.x&&b.y===food.y))) && attempts < 50);
                if (attempts < 50) foods.push(food);
            }
        }

        function createAISnake() {
            return {body: [{x: Math.floor(Math.random()*(tileCount-10))+5, y: Math.floor(Math.random()*(tileCount-10))+5}], dx:1, dy:0, color: aiColors[aiSnakes.length % aiColors.length]};
        }

        function updateAI(ai) {
            if (!ai.body.length) return;
            const head = ai.body[0];
            let bestDir = {dx: ai.dx, dy: ai.dy};
            let minDist = Infinity;
            const dirs = [{dx:1,dy:0},{dx:-1,dy:0},{dx:0,dy:1},{dx:0,dy:-1}];
            let closest = null, cDist = Infinity;
            foods.forEach(f => {
                const d = Math.abs(head.x-f.x) + Math.abs(head.y-f.y);
                if (d < cDist) { cDist = d; closest = f; }
            });
            if (closest) {
                for (let dir of dirs) {
                    if (dir.dx === -ai.dx && dir.dy === -ai.dy) continue;
                    const nx = head.x + dir.dx, ny = head.y + dir.dy;
                    if (nx<0||nx>=tileCount||ny<0||ny>=tileCount) continue;
                    if (ai.body.some((s,i)=>i>0&&s.x===nx&&s.y===ny)) continue;
                    const dist = Math.abs(nx-closest.x) + Math.abs(ny-closest.y);
                    if (dist < minDist) { minDist = dist; bestDir = dir; }
                }
            }
            ai.dx = bestDir.dx; ai.dy = bestDir.dy;
            const newHead = {x: head.x + ai.dx, y: head.y + ai.dy};
            ai.body.unshift(newHead);
            let ate = false;
            for (let i=foods.length-1; i>=0; i--) {
                if (newHead.x === foods[i].x && newHead.y === foods[i].y) {
                    foods.splice(i,1); ate = true; break;
                }
            }
            if (!ate) ai.body.pop();
        }

        function updateLevelAndAI() {
            const newLevel = Math.floor(score / 100) + 1;
            if (newLevel !== currentLevel && newLevel <= 12) {
                currentLevel = newLevel;
                levelElement.textContent = currentLevel;
                gameSpeed = Math.max(45, 160 - (currentLevel-1)*13);
                clearInterval(gameInterval);
                gameInterval = setInterval(drawGame, gameSpeed);
            }
            let targetAI = score > 100 ? Math.floor((score - 100)/50) + 1 : 0;
            while (aiSnakes.length < targetAI) aiSnakes.push(createAISnake());
            aiCountElement.textContent = aiSnakes.length;
        }

        function drawGame() {
            ctx.fillStyle = '#111';
            ctx.fillRect(0,0,canvas.width,canvas.height);

            if (!isPaused && !gameOverFlag) {
                const head = {x: snake[0].x + dx, y: snake[0].y + dy};
                snake.unshift(head);
                let ate = false;
                for (let i=foods.length-1;i>=0;i--) {
                    if (head.x===foods[i].x && head.y===foods[i].y) {
                        score += 10; foods.splice(i,1); ate=true; break;
                    }
                }
                if (!ate) snake.pop();
                aiSnakes.forEach(updateAI);
                scoreElement.textContent = score;
                lengthElement.textContent = snake.length;
                updateLevelAndAI();
                generateFoods();
            }

            // 玩家
            snake.forEach((s,i) => {
                ctx.fillStyle = i===0 ? snakeColor : adjustColor(snakeColor,-35);
                ctx.fillRect(s.x*gridSize+1, s.y*gridSize+1, gridSize-2, gridSize-2);
                if (i===0) drawEyes(s, dx, dy);
            });
            // AI
            aiSnakes.forEach(ai => {
                ai.body.forEach((s,i) => {
                    ctx.fillStyle = i===0 ? ai.color : adjustColor(ai.color,-40);
                    ctx.fillRect(s.x*gridSize+1, s.y*gridSize+1, gridSize-2, gridSize-2);
                });
            });
            // 食物
            ctx.fillStyle = '#ff3366';
            foods.forEach(f => {
                ctx.beginPath();
                ctx.arc(f.x*gridSize + gridSize/2, f.y*gridSize + gridSize/2, gridSize/2-3, 0, Math.PI*2);
                ctx.fill();
            });

            checkCollision();
        }

        function drawEyes(s, dx, dy) {
            ctx.fillStyle = '#111';
            const e = gridSize/5;
            if (dx===1) { ctx.fillRect(s.x*gridSize+12,s.y*gridSize+5,e,e); ctx.fillRect(s.x*gridSize+12,s.y*gridSize+12,e,e); }
            else if (dx===-1) { ctx.fillRect(s.x*gridSize+5,s.y*gridSize+5,e,e); ctx.fillRect(s.x*gridSize+5,s.y*gridSize+12,e,e); }
            else if (dy===-1) { ctx.fillRect(s.x*gridSize+5,s.y*gridSize+5,e,e); ctx.fillRect(s.x*gridSize+12,s.y*gridSize+5,e,e); }
            else { ctx.fillRect(s.x*gridSize+5,s.y*gridSize+12,e,e); ctx.fillRect(s.x*gridSize+12,s.y*gridSize+12,e,e); }
        }

        function adjustColor(hex, p) {
            let r=parseInt(hex.substr(1,2),16),g=parseInt(hex.substr(3,2),16),b=parseInt(hex.substr(5,2),16);
            r=Math.min(255,Math.max(0,r+p)); g=Math.min(255,Math.max(0,g+p)); b=Math.min(255,Math.max(0,b+p));
            return `#${r.toString(16).padStart(2,'0')}${g.toString(16).padStart(2,'0')}${b.toString(16).padStart(2,'0')}`;
        }

        function checkCollision() {
            const h = snake[0];
            if (h.x<0||h.x>=tileCount||h.y<0||h.y>=tileCount) return endGame("撞到牆壁！");
            for (let i=1;i<snake.length;i++) if (h.x===snake[i].x && h.y===snake[i].y) return endGame("撞到自己！");
            for (let ai of aiSnakes) for (let seg of ai.body) if (h.x===seg.x && h.y===seg.y) return endGame("被 AI 吃掉了！");
        }

        function endGame(reason) {
            gameOverFlag = true;
            clearInterval(gameInterval);
            finalScoreElement.textContent = score;
            endReasonElement.textContent = reason;
            gameOverScreen.style.display = 'flex';
        }

        function restartGame() {
            snake = [{x:10,y:10}]; dx=1; dy=0; score=0; gameSpeed=160; currentLevel=1; aiSnakes=[];
            scoreElement.textContent='0'; lengthElement.textContent='1'; levelElement.textContent='1'; aiCountElement.textContent='0';
            gameOverFlag=false; isPaused=false; gameOverScreen.style.display='none';
            foods=[]; generateFoods();
            clearInterval(gameInterval); gameInterval = setInterval(drawGame, gameSpeed);
        }

        function changeDirection(e) {
            if (gameOverFlag) return;
            switch(e.key){
                case 'ArrowUp': case 'w': case 'W': if(dy!==1){dx=0;dy=-1} break;
                case 'ArrowDown': case 's': case 'S': if(dy!==-1){dx=0;dy=1} break;
                case 'ArrowLeft': case 'a': case 'A': if(dx!==1){dx=-1;dy=0} break;
                case 'ArrowRight': case 'd': case 'D': if(dx!==-1){dx=1;dy=0} break;
                case ' ': e.preventDefault(); isPaused=!isPaused; break;
            }
        }

        let gameInterval;
        function initGame() {
            generateFoods();
            document.addEventListener('keydown', changeDirection);
            gameInterval = setInterval(drawGame, gameSpeed);
        }
        window.onload = initGame;
    </script>
</body>
</html>
