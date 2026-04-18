<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shooting Game</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>🎯 SHOOTING GAME 🎯</h1>
        
        <div class="info-panel">
            <div class="info-item">
                <label>Score:</label>
                <span id="score">0</span>
            </div>
            <div class="info-item">
                <label>Lives:</label>
                <span id="lives">3</span>
            </div>
            <div class="info-item">
                <label>Level:</label>
                <span id="level">1</span>
            </div>
        </div>

        <div id="gameArea" class="game-area">
            <div id="crosshair" class="crosshair"></div>
        </div>

        <div class="game-modes">
            <button id="modeTargets" class="mode-btn active">Targets Mode</button>
            <button id="modeEnemies" class="mode-btn">Enemies Mode</button>
            <button id="modeGallery" class="mode-btn">Shooting Gallery</button>
        </div>

        <div class="controls">
            <button id="startBtn" class="btn btn-start">START GAME</button>
            <button id="stopBtn" class="btn btn-stop" disabled>STOP GAME</button>
        </div>

        <div id="gameOverModal" class="modal hidden">
            <div class="modal-content">
                <h2>GAME OVER!</h2>
                <p>Final Score: <span id="finalScore">0</span></p>
                <p>Level Reached: <span id="finalLevel">1</span></p>
                <button id="restartBtn" class="btn btn-start">PLAY AGAIN</button>
            </div>
        </div>

        <div id="levelUpModal" class="modal hidden">
            <div class="modal-content level-up">
                <h2>⭐ LEVEL UP! ⭐</h2>
                <p>You reached Level <span id="levelNumber">2</span></p>
                <button id="continueBtn" class="btn btn-start">Continue</button>
            </div>
        </div>
    </div>

    <script src="script.js"></script>
</body>
</html>
