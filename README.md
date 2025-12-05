# Mario
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Марио и Луиджи - Платформер</title>
    <style>
        body {
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            background-color: #87CEEB;
            font-family: Arial, sans-serif;
            color: #333;
        }
        
        h1 {
            color: #E52521;
            text-shadow: 2px 2px 0 #FFD700;
            margin-bottom: 10px;
            font-size: 2.5em;
        }
        
        .subtitle {
            color: #1E7F1E;
            text-shadow: 1px 1px 0 #FFD700;
            margin-bottom: 20px;
            font-size: 1.2em;
        }
        
        .game-container {
            position: relative;
            margin-bottom: 20px;
        }
        
        #gameCanvas {
            background-color: #000;
            border: 5px solid #8B4513;
            border-radius: 10px;
            box-shadow: 0 0 20px rgba(0, 0, 0, 0.5);
        }
        
        .controls {
            background-color: #FFD700;
            padding: 15px;
            border-radius: 10px;
            border: 3px solid #8B4513;
            max-width: 800px;
            margin-top: 15px;
        }
        
        .control-section {
            margin-bottom: 15px;
        }
        
        .control-section h3 {
            margin-top: 0;
            color: #E52521;
        }
        
        .keys {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 10px;
        }
        
        .key {
            background-color: #FFF;
            border: 2px solid #333;
            border-radius: 5px;
            padding: 8px 12px;
            font-weight: bold;
            min-width: 40px;
            text-align: center;
            box-shadow: 2px 2px 0 #888;
        }
        
        .character-selector {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin-top: 15px;
        }
        
        .character {
            text-align: center;
            padding: 10px;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .character.selected {
            background-color: rgba(255, 215, 0, 0.5);
            border: 2px solid #8B4513;
        }
        
        .character-name {
            font-weight: bold;
            font-size: 1.2em;
            margin-top: 5px;
        }
        
        .mario-name {
            color: #E52521;
        }
        
        .luigi-name {
            color: #1E7F1E;
        }
        
        .game-info {
            display: flex;
            justify-content: space-between;
            width: 800px;
            margin-bottom: 10px;
            font-weight: bold;
            font-size: 1.1em;
        }
        
        .score {
            color: #FFD700;
            background-color: #8B4513;
            padding: 5px 15px;
            border-radius: 5px;
        }
        
        .lives {
            color: #FFD700;
            background-color: #8B4513;
            padding: 5px 15px;
            border-radius: 5px;
        }
        
        .character-indicator {
            color: #FFD700;
            background-color: #8B4513;
            padding: 5px 15px;
            border-radius: 5px;
        }
        
        button {
            background-color: #E52521;
            color: white;
            border: none;
            padding: 10px 20px;
            font-size: 1.1em;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
            margin-top: 10px;
            transition: background-color 0.3s;
        }
        
        button:hover {
            background-color: #FF0000;
        }
        
        .instructions {
            max-width: 800px;
            background-color: #FFF;
            padding: 15px;
            border-radius: 10px;
            margin-top: 20px;
            border: 3px solid #8B4513;
        }
        
        .instructions h3 {
            color: #E52521;
            margin-top: 0;
        }
        
        .instructions ul {
            padding-left: 20px;
        }
        
        @media (max-width: 850px) {
            #gameCanvas {
                width: 95vw;
                height: auto;
            }
            
            .game-info {
                width: 95vw;
            }
            
            .controls {
                width: 95vw;
            }
            
            .instructions {
                width: 95vw;
            }
        }
    </style>
</head>
<body>
    <h1>МАРИО И ЛУИДЖИ</h1>
    <div class="subtitle">Платформенная игра в браузере</div>
    
    <div class="game-info">
        <div class="score">Монеты: <span id="coinCount">0</span></div>
        <div class="character-indicator">Играет: <span id="currentCharacter">Марио</span></div>
        <div class="lives">Жизни: <span id="livesCount">3</span></div>
    </div>
    
    <div class="game-container">
        <canvas id="gameCanvas" width="800" height="500"></canvas>
    </div>
    
    <div class="controls">
        <div class="control-section">
            <h3>Управление персонажем</h3>
            <div class="keys">
                <div class="key">←</div>
                <div class="key">→</div>
                <div class="key">Пробел</div>
                <div class="key">A</div>
                <div class="key">D</div>
                <div class="key">W</div>
            </div>
            <div>Стрелки для Марио, WASD для Луиджи. Пробел/Пробел - прыжок</div>
        </div>
        
        <div class="control-section">
            <h3>Выбор персонажа</h3>
            <div class="character-selector">
                <div class="character selected" id="selectMario">
                    <div class="character-name mario-name">Марио</div>
                    <div>Красный, быстрый</div>
                </div>
                <div class="character" id="selectLuigi">
                    <div class="character-name luigi-name">Луиджи</div>
                    <div>Зеленый, выше прыгает</div>
                </div>
            </div>
        </div>
        
        <div style="text-align: center;">
            <button id="startButton">Начать игру</button>
            <button id="resetButton">Сбросить игру</button>
        </div>
    </div>
    
    <div class="instructions">
        <h3>Как играть:</h3>
        <ul>
            <li>Собирайте монеты, чтобы увеличить счет</li>
            <li>Избегайте падения с платформ</li>
            <li>Переключайтесь между Марио и Луиджи для решения разных задач</li>
            <li>Марио быстрее бегает, а Луиджи прыгает выше</li>
            <li>У вас есть 3 жизни, старайтесь не терять их!</li>
        </ul>
    </div>

    <script>
        // Получаем элементы canvas и контекст
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        
        // Элементы интерфейса
        const coinCountElement = document.getElementById('coinCount');
        const livesCountElement = document.getElementById('livesCount');
        const currentCharacterElement = document.getElementById('currentCharacter');
        const startButton = document.getElementById('startButton');
        const resetButton = document.getElementById('resetButton');
        const selectMario = document.getElementById('selectMario');
        const selectLuigi = document.getElementById('selectLuigi');
        
        // Игровые переменные
        let gameRunning = false;
        let score = 0;
        let lives = 3;
        let currentPlayer = 'mario'; // 'mario' или 'luigi'
        
        // Параметры игрока
        const player = {
            x: 50,
            y: 400,
            width: 40,
            height: 60,
            velocityX: 0,
            velocityY: 0,
            speed: 5,
            jumpPower: 15,
            isJumping: false,
            color: '#E52521' // Красный для Марио
        };
        
        // Параметры Луиджи (отличаются от Марио)
        const luigiProperties = {
            speed: 4, // Луиджи медленнее
            jumpPower: 17, // Луиджи прыгает выше
            color: '#1E7F1E' // Зеленый для Луиджи
        };
        
        // Параметры Марио
        const marioProperties = {
            speed: 6, // Марио быстрее
            jumpPower: 15, // Марио прыгает нормально
            color: '#E52521' // Красный для Марио
        };
        
        // Платформы
        const platforms = [
            {x: 0, y: 460, width: 800, height: 40},
            {x: 100, y: 380, width: 150, height: 20},
            {x: 300, y: 320, width: 150, height: 20},
            {x: 500, y: 260, width: 150, height: 20},
            {x: 200, y: 200, width: 150, height: 20},
            {x: 400, y: 140, width: 150, height: 20},
            {x: 600, y: 200, width: 150, height: 20}
        ];
        
        // Монеты
        const coins = [
            {x: 150, y: 340, collected: false},
            {x: 350, y: 280, collected: false},
            {x: 550, y: 220, collected: false},
            {x: 250, y: 160, collected: false},
            {x: 450, y: 100, collected: false},
            {x: 650, y: 160, collected: false}
        ];
        
        // Нажатые клавиши
        const keys = {};
        
        // Обработчики событий клавиатуры
        document.addEventListener('keydown', (e) => {
            keys[e.key] = true;
            // Предотвращаем прокрутку страницы при нажатии пробела
            if (e.key === ' ' || e.key === 'Spacebar') {
                e.preventDefault();
            }
        });
        
        document.addEventListener('keyup', (e) => {
            keys[e.key] = false;
        });
        
        // Обработчики выбора персонажа
        selectMario.addEventListener('click', () => {
            if (!gameRunning) return;
            selectMario.classList.add('selected');
            selectLuigi.classList.remove('selected');
            currentPlayer = 'mario';
            player.speed = marioProperties.speed;
            player.jumpPower = marioProperties.jumpPower;
            player.color = marioProperties.color;
            currentCharacterElement.textContent = 'Марио';
        });
        
        selectLuigi.addEventListener('click', () => {
            if (!gameRunning) return;
            selectMario.classList.remove('selected');
            selectLuigi.classList.add('selected');
            currentPlayer = 'luigi';
            player.speed = luigiProperties.speed;
            player.jumpPower = luigiProperties.jumpPower;
            player.color = luigiProperties.color;
            currentCharacterElement.textContent = 'Луиджи';
        });
        
        // Обработчики кнопок
        startButton.addEventListener('click', startGame);
        resetButton.addEventListener('click', resetGame);
        
        // Функция начала игры
        function startGame() {
            if (!gameRunning) {
                gameRunning = true;
                startButton.textContent = 'Пауза';
                gameLoop();
            } else {
                gameRunning = false;
                startButton.textContent = 'Продолжить';
            }
        }
        
        // Функция сброса игры
        function resetGame() {
            gameRunning = false;
            startButton.textContent = 'Начать игру';
            
            // Сброс игрока
            player.x = 50;
            player.y = 400;
            player.velocityX = 0;
            player.velocityY = 0;
            player.isJumping = false;
            
            // Сброс параметров персонажа
            currentPlayer = 'mario';
            selectMario.classList.add('selected');
            selectLuigi.classList.remove('selected');
            player.speed = marioProperties.speed;
            player.jumpPower = marioProperties.jumpPower;
            player.color = marioProperties.color;
            currentCharacterElement.textContent = 'Марио';
            
            // Сброс счета и жизней
            score = 0;
            lives = 3;
            coinCountElement.textContent = '0';
            livesCountElement.textContent = '3';
            
            // Сброс монет
            coins.forEach(coin => {
                coin.collected = false;
            });
            
            // Отрисовка начального состояния
            draw();
        }
        
        // Основной игровой цикл
        function gameLoop() {
            if (!gameRunning) return;
            
            update();
            draw();
            
            requestAnimationFrame(gameLoop);
        }
        
        // Функция обновления игрового состояния
        function update() {
            // Управление для Марио
            if (currentPlayer === 'mario') {
                if (keys['ArrowLeft'] || keys['a'] || keys['ф']) {
                    player.velocityX = -player.speed;
                } else if (keys['ArrowRight'] || keys['d'] || keys['в']) {
                    player.velocityX = player.speed;
                } else {
                    player.velocityX = 0;
                }
                
                // Прыжок Марио (пробел или стрелка вверх)
                if ((keys[' '] || keys['ArrowUp'] || keys['w'] || keys['ц']) && !player.isJumping) {
                    player.velocityY = -player.jumpPower;
                    player.isJumping = true;
                }
            }
            
            // Управление для Луиджи
            if (currentPlayer === 'luigi') {
                if (keys['a'] || keys['ф'] || keys['ArrowLeft']) {
                    player.velocityX = -player.speed;
                } else if (keys['d'] || keys['в'] || keys['ArrowRight']) {
                    player.velocityX = player.speed;
                } else {
                    player.velocityX = 0;
                }
                
                // Прыжок Луиджи (пробел или W)
                if ((keys[' '] || keys['w'] || keys['ц'] || keys['ArrowUp']) && !player.isJumping) {
                    player.velocityY = -player.jumpPower;
                    player.isJumping = true;
                }
            }
            
            // Применяем гравитацию
            player.velocityY += 0.8;
            
            // Обновляем позицию игрока
            player.x += player.velocityX;
            player.y += player.velocityY;
            
            // Проверка границ экрана по горизонтали
            if (player.x < 0) player.x = 0;
            if (player.x + player.width > canvas.width) player.x = canvas.width - player.width;
            
            // Проверка коллизий с платформами
            player.isJumping = true;
            
            for (let platform of platforms) {
                if (player.x < platform.x + platform.width &&
                    player.x + player.width > platform.x &&
                    player.y + player.height > platform.y &&
                    player.y + player.height < platform.y + platform.height + player.velocityY) {
                    
                    // Игрок приземлился на платформу
                    player.isJumping = false;
                    player.y = platform.y - player.height;
                    player.velocityY = 0;
                }
            }
            
            // Проверка выхода за нижнюю границу (падение)
            if (player.y > canvas.height) {
                loseLife();
            }
            
            // Проверка сбора монет
            for (let coin of coins) {
                if (!coin.collected &&
                    player.x < coin.x + 20 &&
                    player.x + player.width > coin.x &&
                    player.y < coin.y + 20 &&
                    player.y + player.height > coin.y) {
                    
                    coin.collected = true;
                    score += 100;
                    coinCountElement.textContent = score;
                }
            }
            
            // Проверка победы (все монеты собраны)
            const allCoinsCollected = coins.every(coin => coin.collected);
            if (allCoinsCollected) {
                gameRunning = false;
                startButton.textContent = 'Начать заново';
                alert(`Поздравляем! Вы собрали все монеты! Итоговый счет: ${score}`);
            }
        }
        
        // Функция потери жизни
        function loseLife() {
            lives--;
            livesCountElement.textContent = lives;
            
            if (lives <= 0) {
                gameRunning = false;
                startButton.textContent = 'Начать заново';
                alert('Игра окончена! Вы потеряли все жизни.');
            } else {
                // Возвращаем игрока на стартовую позицию
                player.x = 50;
                player.y = 400;
                player.velocityX = 0;
                player.velocityY = 0;
                player.isJumping = false;
            }
        }
        
        // Функция отрисовки игры
        function draw() {
            // Очистка холста
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            // Рисуем фон
            drawBackground();
            
            // Рисуем платформы
            ctx.fillStyle = '#8B4513';
            platforms.forEach(platform => {
                ctx.fillRect(platform.x, platform.y, platform.width, platform.height);
                // Текстура платформы
                ctx.fillStyle = '#A0522D';
                for (let i = 0; i < platform.width; i += 10) {
                    ctx.fillRect(platform.x + i, platform.y, 5, platform.height);
                }
                ctx.fillStyle = '#8B4513';
            });
            
            // Рисуем монеты
            coins.forEach(coin => {
                if (!coin.collected) {
                    ctx.fillStyle = '#FFD700';
                    ctx.beginPath();
                    ctx.arc(coin.x + 10, coin.y + 10, 10, 0, Math.PI * 2);
                    ctx.fill();
                    
                    // Блеск монеты
                    ctx.fillStyle = '#FFF';
                    ctx.beginPath();
                    ctx.arc(coin.x + 13, coin.y + 7, 3, 0, Math.PI * 2);
                    ctx.fill();
                }
            });
            
            // Рисуем игрока
            ctx.fillStyle = player.color;
            ctx.fillRect(player.x, player.y, player.width, player.height);
            
            // Рисуем лицо персонажа
            ctx.fillStyle = '#FFE4C4'; // Цвет кожи
            ctx.fillRect(player.x + 10, player.y + 10, 20, 15);
            
            // Рисуем шляпу (для Марио - красная с буквой M, для Луиджи - зеленая с буквой L)
            ctx.fillStyle = player.color;
            ctx.fillRect(player.x + 5, player.y, player.width - 10, 10);
            
            // Буква на шляпе
            ctx.fillStyle = '#FFF';
            ctx.font = 'bold 12px Arial';
            ctx.textAlign = 'center';
            if (currentPlayer === 'mario') {
                ctx.fillText('M', player.x + player.width/2, player.y + 8);
            } else {
                ctx.fillText('L', player.x + player.width/2, player.y + 8);
            }
            
            // Глаза
            ctx.fillStyle = '#FFF';
            ctx.fillRect(player.x + 12, player.y + 12, 5, 5);
            ctx.fillRect(player.x + 23, player.y + 12, 5, 5);
            
            // Зрачки
            ctx.fillStyle = '#000';
            ctx.fillRect(player.x + 14, player.y + 14, 2, 2);
            ctx.fillRect(player.x + 25, player.y + 14, 2, 2);
            
            // Усы (только у Марио)
            if (currentPlayer === 'mario') {
                ctx.fillStyle = '#000';
                ctx.fillRect(player.x + 8, player.y + 20, 15, 2);
            }
            
            // Ноги
            ctx.fillStyle = player.color;
            ctx.fillRect(player.x + 5, player.y + player.height - 5, 10, 5);
            ctx.fillRect(player.x + player.width - 15, player.y + player.height - 5, 10, 5);
            
            // Руки
            ctx.fillStyle = player.color;
            ctx.fillRect(player.x - 5, player.y + 15, 5, 20);
            ctx.fillRect(player.x + player.width, player.y + 15, 5, 20);
            
            // Рисуем облака на заднем фоне
            drawClouds();
        }
        
        // Функция рисования фона
        function drawBackground() {
            // Небо
            ctx.fillStyle = '#87CEEB';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            
            // Солнце
            ctx.fillStyle = '#FFD700';
            ctx.beginPath();
            ctx.arc(700, 80, 50, 0, Math.PI * 2);
            ctx.fill();
            
            // Горы
            ctx.fillStyle = '#8B7355';
            ctx.beginPath();
            ctx.moveTo(0, 300);
            ctx.lineTo(200, 100);
            ctx.lineTo(400, 300);
            ctx.closePath();
            ctx.fill();
            
            ctx.beginPath();
            ctx.moveTo(300, 300);
            ctx.lineTo(500, 150);
            ctx.lineTo(700, 300);
            ctx.closePath();
            ctx.fill();
            
            // Трава
            ctx.fillStyle = '#228B22';
            ctx.fillRect(0, 460, canvas.width, 40);
            
            // Деревья
            drawTree(150, 430);
            drawTree(400, 430);
            drawTree(650, 430);
        }
        
        // Функция рисования дерева
        function drawTree(x, y) {
            // Ствол
            ctx.fillStyle = '#8B4513';
            ctx.fillRect(x, y, 20, 30);
            
            // Крона
            ctx.fillStyle = '#228B22';
            ctx.beginPath();
            ctx.arc(x + 10, y - 10, 30, 0, Math.PI * 2);
            ctx.fill();
        }
        
        // Функция рисования облаков
        function drawClouds() {
            ctx.fillStyle = '#FFF';
            
            // Облако 1
            ctx.beginPath();
            ctx.arc(100, 80, 20, 0, Math.PI * 2);
            ctx.arc(130, 70, 25, 0, Math.PI * 2);
            ctx.arc(160, 80, 20, 0, Math.PI * 2);
            ctx.arc(130, 90, 20, 0, Math.PI * 2);
            ctx.fill();
            
            // Облако 2
            ctx.beginPath();
            ctx.arc(500, 120, 20, 0, Math.PI * 2);
            ctx.arc(530, 110, 25, 0, Math.PI * 2);
            ctx.arc(560, 120, 20, 0, Math.PI * 2);
            ctx.arc(530, 130, 20, 0, Math.PI * 2);
            ctx.fill();
        }
        
        // Начальная отрисовка
        draw();
    </script>
</body>
</html>
