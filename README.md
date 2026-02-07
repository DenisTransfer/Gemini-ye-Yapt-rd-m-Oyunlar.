<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Retro Araba Yarışı - Pro Edition</title>
    <style>
        :root {
            --road-color: #34495e;
            --grass-color: #27ae60;
            --gold-color: #f1c40f;
            --player-color: #e74c3c;
        }

        body {
            margin: 0; padding: 0; display: flex; align-items: center; justify-content: center; 
            height: 100vh; background-color: #1a1a1a; font-family: 'Segoe UI', sans-serif;
            overflow: hidden; touch-action: none; color: white;
        }

        #game-container {
            position: relative; width: 100vw; max-width: 600px; height: 100vh;
            background-color: var(--road-color); overflow: hidden;
            box-shadow: 0 0 50px rgba(0,0,0,0.5);
        }

        /* Kenar Boşluklarını Kapatan Çimenler */
        .side-grass {
            position: absolute; top: 0; width: 15%; height: 100%;
            background: linear-gradient(90deg, #1b5e20, #2ecc71); z-index: 20;
            border-left: 5px solid #bdc3c7; border-right: 5px solid #bdc3c7;
        }
        .grass-left { left: 0; }
        .grass-right { right: 0; }

        .lane-lines {
            position: absolute; left: 15%; width: 70%; height: 100%; z-index: 1;
            display: flex; justify-content: space-evenly;
        }
        .lane-divider { width: 4px; height: 100%; border-left: 6px dashed rgba(255,255,255,0.3); }

        /* Araba Görselleri (SVG) */
        .car {
            position: absolute; width: 60px; height: 100px; z-index: 30;
            transition: transform 0.1s; pointer-events: none;
        }

        .car-svg { width: 100%; height: 100%; filter: drop-shadow(0 10px 10px rgba(0,0,0,0.5)); }

        #player { bottom: 20px; left: 50%; transform: translateX(-50%); }

        .coin {
            position: absolute; width: 35px; height: 35px; z-index: 25;
            background: radial-gradient(circle, #f1c40f 40%, #d35400 100%);
            border: 2px solid #fff; border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            color: white; font-weight: bold; animation: coinSpin 1s infinite linear;
        }
        @keyframes coinSpin { from { transform: rotateY(0deg); } to { transform: rotateY(360deg); } }

        /* Arayüz */
        #ui-overlay {
            position: absolute; top: 20px; left: 18%; right: 18%; z-index: 100;
            display: none; justify-content: space-between; font-size: 24px; font-weight: bold;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.8); pointer-events: none;
        }

        /* Garaj / Menü */
        #menu-screen {
            position: absolute; inset: 0; background: rgba(0,0,0,0.95);
            z-index: 200; display: flex; flex-direction: column; align-items: center;
            padding: 20px; text-align: center; overflow-y: auto;
        }

        .section-title { color: var(--gold-color); margin: 15px 0; font-size: 28px; }

        .shop-grid {
            display: grid; grid-template-columns: 1fr 1fr; gap: 10px; width: 90%;
            margin-bottom: 20px;
        }

        .color-card {
            background: #2c3e50; padding: 10px; border-radius: 10px;
            display: flex; flex-direction: column; align-items: center; gap: 8px;
            border: 2px solid transparent;
        }
        .color-card.active-border { border-color: var(--gold-color); }
        
        .color-preview { width: 40px; height: 40px; border-radius: 50%; border: 2px solid white; }
        .buy-btn { 
            background: #27ae60; border: none; color: white; padding: 8px 15px; 
            border-radius: 5px; cursor: pointer; width: 100%; font-weight: bold;
            transition: 0.2s;
        }
        .buy-btn:active { transform: scale(0.95); }
        .buy-btn.owned { background: #2980b9; }
        .buy-btn.selected { background: #f1c40f; color: black; }
        .buy-btn.disabled { background: #7f8c8d; cursor: not-allowed; }

        #start-btn {
            background: #e67e22; border: none; color: white; padding: 15px 50px;
            font-size: 30px; border-radius: 50px; cursor: pointer; margin-top: 20px;
            box-shadow: 0 5px 0 #d35400; font-weight: 900;
            transition: 0.2s;
        }
        #start-btn:active { transform: translateY(3px); box-shadow: 0 2px 0 #d35400; }
    </style>
</head>
<body>

    <div id="game-container">
        <div class="side-grass grass-left"></div>
        <div class="side-grass grass-right"></div>
        
        <div class="lane-lines">
            <div class="lane-divider"></div>
            <div class="lane-divider"></div>
            <div class="lane-divider"></div>
        </div>

        <div id="ui-overlay">
            <div>SKOR: <span id="score">0</span></div>
            <div>₺ <span id="balance">0</span></div>
        </div>

        <div id="player" class="car">
            <svg class="car-svg" viewBox="0 0 100 200">
                <rect x="20" y="20" width="60" height="160" rx="15" id="player-body" fill="#e74c3c" />
                <rect x="25" y="45" width="50" height="40" rx="5" fill="#333" opacity="0.6" />
                <rect x="25" y="110" width="50" height="30" rx="5" fill="#333" opacity="0.6" />
                <rect x="10" y="30" width="12" height="30" rx="3" fill="black" />
                <rect x="78" y="30" width="12" height="30" rx="3" fill="black" />
                <rect x="10" y="140" width="12" height="30" rx="3" fill="black" />
                <rect x="78" y="140" width="12" height="30" rx="3" fill="black" />
                <circle cx="35" cy="30" r="5" fill="yellow" />
                <circle cx="65" cy="30" r="5" fill="yellow" />
            </svg>
        </div>

        <div id="menu-screen">
            <h1 style="font-size: 40px; margin: 10px 0;">TURBO RACER</h1>
            <p id="high-score-text">Rekor: 0</p>
            
            <div style="background: rgba(255,255,255,0.1); padding: 15px; border-radius: 10px; margin: 10px; width: 80%;">
                Cüzdan: <span id="menu-balance" style="color:var(--gold-color); font-weight:bold; font-size: 24px;">0</span> ₺
            </div>

            <h2 class="section-title">BOYAHANE (GARAJ)</h2>
            <div class="shop-grid" id="color-shop"></div>

            <button id="start-btn">YARIŞA BAŞLA</button>
        </div>
    </div>

    <script>
        const container = document.getElementById('game-container');
        const player = document.getElementById('player');
        const playerBody = document.getElementById('player-body');
        const scoreEl = document.getElementById('score');
        const balanceEl = document.getElementById('balance');
        const uiOverlay = document.getElementById('ui-overlay');
        const menuBalanceEl = document.getElementById('menu-balance');
        const menuScreen = document.getElementById('menu-screen');
        const colorShop = document.getElementById('color-shop');
        const startBtn = document.getElementById('start-btn');
        const highScoreText = document.getElementById('high-score-text');

        let isRunning = false;
        let score = 0;
        let highScore = 0;
        let gold = 1500; 
        let playerX = 50; 
        let playerTargetX = 50;
        let speed = 7;
        let objects = [];
        let ownedColors = ['#e74c3c'];
        let selectedColor = '#e74c3c';

        const colors = [
            { hex: '#e74c3c', price: 0, name: 'Klasik Kırmızı' },
            { hex: '#3498db', price: 200, name: 'Deniz Mavisi' },
            { hex: '#f1c40f', price: 300, name: 'Altın Sarısı' },
            { hex: '#2ecc71', price: 400, name: 'Zümrüt Yeşili' },
            { hex: '#9b59b6', price: 500, name: 'Asil Mor' },
            { hex: '#ecf0f1', price: 1000, name: 'İnci Beyazı' }
        ];

        function renderShop() {
            colorShop.innerHTML = '';
            colors.forEach(c => {
                const isOwned = ownedColors.includes(c.hex);
                const isSelected = selectedColor === c.hex;
                const canAfford = gold >= c.price;
                
                const card = document.createElement('div');
                card.className = `color-card ${isSelected ? 'active-border' : ''}`;
                
                let btnText = isSelected ? 'SEÇİLİ' : (isOwned ? 'SEÇ' : c.price + ' ₺');
                let btnClass = `buy-btn ${isSelected ? 'selected' : (isOwned ? 'owned' : (canAfford ? '' : 'disabled'))}`;

                card.innerHTML = `
                    <div class="color-preview" style="background:${c.hex}"></div>
                    <div style="font-size:12px; margin-bottom: 5px;">${c.name}</div>
                    <button class="${btnClass}" 
                            onclick="handleColorClick('${c.hex}', ${c.price})">
                        ${btnText}
                    </button>
                `;
                colorShop.appendChild(card);
            });
            menuBalanceEl.innerText = gold;
            balanceEl.innerText = gold;
            highScoreText.innerText = `Rekor: ${highScore}`;
        }

        window.handleColorClick = (hex, price) => {
            if (ownedColors.includes(hex)) {
                selectedColor = hex;
                playerBody.setAttribute('fill', hex);
            } else if (gold >= price) {
                gold -= price;
                ownedColors.push(hex);
                selectedColor = hex;
                playerBody.setAttribute('fill', hex);
            }
            renderShop();
        };

        function createObject() {
            if (!isRunning) return;
            
            const isCoin = Math.random() > 0.65;
            const obj = document.createElement('div');
            const lane = Math.floor(Math.random() * 3); 
            const posX = 26 + (lane * 24); 

            if (isCoin) {
                obj.className = 'coin';
                obj.innerText = '₺';
                obj.dataset.type = 'coin';
            } else {
                obj.className = 'car';
                obj.dataset.type = 'enemy';
                obj.innerHTML = `
                    <svg class="car-svg" viewBox="0 0 100 200">
                        <rect x="20" y="20" width="60" height="160" rx="15" fill="#2c3e50" />
                        <rect x="25" y="45" width="50" height="40" rx="5" fill="#000" opacity="0.4" />
                        <rect x="10" y="30" width="12" height="30" rx="3" fill="black" />
                        <rect x="78" y="30" width="12" height="30" rx="3" fill="black" />
                        <rect x="10" y="140" width="12" height="30" rx="3" fill="black" />
                        <rect x="78" y="140" width="12" height="30" rx="3" fill="black" />
                    </svg>
                `;
            }

            obj.style.left = posX + '%';
            obj.style.top = '-150px';
            container.appendChild(obj);
            objects.push({ el: obj, y: -150, x: posX, type: obj.dataset.type });

            const nextSpawn = Math.max(500, 1500 - (score * 5));
            setTimeout(createObject, nextSpawn);
        }

        function gameLoop() {
            if (!isRunning) return;

            // Oyuncu Hareketi
            playerX += (playerTargetX - playerX) * 0.15;
            player.style.left = playerX + '%';

            // Objeleri Hareket Ettir
            for (let i = objects.length - 1; i >= 0; i--) {
                const o = objects[i];
                o.y += speed + (score / 100); // Giderek hızlanma
                o.el.style.top = o.y + 'px';

                // Hassas Çarpışma Kontrolü
                const pRect = player.getBoundingClientRect();
                const oRect = o.el.getBoundingClientRect();

                // Çarpışma kutularını biraz daraltıyoruz (padding)
                const padding = 8;
                if (pRect.left + padding < oRect.right - padding && 
                    pRect.right - padding > oRect.left + padding &&
                    pRect.top + padding < oRect.bottom - padding && 
                    pRect.bottom - padding > oRect.top + padding) {
                    
                    if (o.type === 'coin') {
                        gold += 25;
                        score += 10;
                        o.el.remove();
                        objects.splice(i, 1);
                        balanceEl.innerText = gold;
                        scoreEl.innerText = score;
                        continue;
                    } else {
                        gameOver();
                        return;
                    }
                }

                // Ekrandan çıkan objeleri sil
                if (o.y > window.innerHeight) {
                    if (o.type === 'enemy') {
                        score += 5;
                        scoreEl.innerText = score;
                    }
                    o.el.remove();
                    objects.splice(i, 1);
                }
            }

            requestAnimationFrame(gameLoop);
        }

        function gameOver() {
            isRunning = false;
            if (score > highScore) highScore = score;
            
            menuScreen.style.display = 'flex';
            uiOverlay.style.display = 'none';
            
            // Ekrandaki tüm objeleri temizle
            objects.forEach(o => o.el.remove());
            objects = [];
            
            renderShop();
        }

        function startLevel() {
            score = 0;
            scoreEl.innerText = "0";
            menuScreen.style.display = 'none';
            uiOverlay.style.display = 'flex';
            isRunning = true;
            playerTargetX = 50;
            playerX = 50;
            
            createObject();
            gameLoop();
        }

        // Kontroller
        window.addEventListener('keydown', e => {
            if (!isRunning) return;
            if ((e.key === 'ArrowLeft' || e.key === 'a') && playerTargetX > 30) playerTargetX -= 24;
            if ((e.key === 'ArrowRight' || e.key === 'd') && playerTargetX < 70) playerTargetX += 24;
        });

        // Mobil Dokunmatik
        window.addEventListener('touchstart', e => {
            if (!isRunning) return;
            const x = e.touches[0].clientX;
            if (x < window.innerWidth / 2) {
                if (playerTargetX > 30) playerTargetX -= 24;
            } else {
                if (playerTargetX < 70) playerTargetX += 24;
            }
        }, { passive: true });

        startBtn.onclick = startLevel;
        
        // İlk açılışta dükkanı yükle
        window.onload = renderShop;
    </script>
</body>
</html>
