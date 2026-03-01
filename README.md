<html lang="te">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For Nani & Nithya</title>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --heart-red: #ff0045;
            --deep-space: #050505;
            --nebula-purple: #240046;
        }
        body, html { margin: 0; padding: 0; height: 100%; font-family: 'Poppins', sans-serif; overflow: hidden; background: var(--deep-space); }
        
        .page { display: none; height: 100vh; width: 100vw; flex-direction: column; align-items: center; justify-content: center; position: absolute; text-align: center; }
        .active { display: flex; animation: zoomFade 1s ease-out forwards; }
        @keyframes zoomFade { from { opacity: 0; transform: scale(1.2); } to { opacity: 1; transform: scale(1); } }

        /* --- CATCHY PAGE 1: NEBULA GALAXY + CRYSTAL REVOLVING HEART --- */
        #page1 { 
            background: radial-gradient(circle at center, var(--nebula-purple) 0%, var(--deep-space) 100%);
            cursor: pointer;
        }

        /* Animated Nebula Clouds */
        .nebula {
            position: absolute; width: 100%; height: 100%;
            background: url('https://www.transparenttextures.com/patterns/stardust.png');
            opacity: 0.3; animation: drift 60s linear infinite;
        }
        @keyframes drift { from { background-position: 0 0; } to { background-position: 1000px 1000px; } }

        /* Rain of Hearts */
        .falling-heart {
            position: absolute; color: var(--heart-red);
            top: -50px; user-select: none; pointer-events: none;
            animation: fall linear forwards; filter: drop-shadow(0 0 5px var(--heart-red));
        }
        @keyframes fall { to { transform: translateY(110vh) rotate(360deg); } }

        /* The Big Catchy Heart */
        .heart-container {
            position: relative; width: 220px; height: 220px;
            animation: rotate3D 5s infinite linear;
            filter: drop-shadow(0 0 40px var(--heart-red));
        }
        @keyframes rotate3D {
            0% { transform: rotateY(0deg) scale(1); }
            50% { transform: rotateY(180deg) scale(1.1); }
            100% { transform: rotateY(360deg) scale(1); }
        }
        .main-heart {
            position: absolute; width: 150px; height: 150px;
            background: var(--heart-red); transform: rotate(45deg);
            top: 35px; left: 35px;
        }
        .main-heart::before, .main-heart::after {
            content: ""; position: absolute; width: 150px; height: 150px;
            background: var(--heart-red); border-radius: 50%;
        }
        .main-heart::before { left: -75px; }
        .main-heart::after { top: -75px; }

        .typing-title {
            font-family: 'Dancing Script', cursive; font-size: 42px;
            color: white; margin-top: 120px;
            letter-spacing: 2px;
            text-shadow: 0 0 20px var(--heart-red);
            border-right: 3px solid white;
            white-space: nowrap; overflow: hidden;
            width: 0; animation: typing 3s steps(15) forwards, blink 0.5s step-end infinite alternate;
        }
        @keyframes typing { from { width: 0; } to { width: 280px; } }
        @keyframes blink { from { border-color: transparent; } to { border-color: white; } }

        /* --- PAGE 2 & 3 & 4 STYLING --- */
        #page2 { background: #fffafb; color: #333; }
        .card { background: white; padding: 40px; border-radius: 30px; box-shadow: 0 20px 50px rgba(0,0,0,0.1); border: 2px solid var(--heart-red); }
        
        #page3 { background: #111; color: white; }
        .gift { font-size: 160px; cursor: pointer; animation: wobble 2s infinite; }
        @keyframes wobble { 0%, 100% { transform: rotate(0); } 25% { transform: rotate(-10deg); } 75% { transform: rotate(10deg); } }

        #page4 { background: linear-gradient(135deg, #ff9d00 0%, #ff5e00 100%); color: white; }
        .temple { font-size: 150px; filter: drop-shadow(0 0 20px gold); }
        .bell { font-size: 100px; cursor: pointer; transition: 0.2s; }
        .bell:active { transform: scale(1.2); }
        .blessing-msg {
            background: rgba(255, 255, 255, 0.95); padding: 25px; border-radius: 20px;
            color: #d00000; font-weight: bold; font-size: 24px; margin-top: 30px;
            display: none; border: 4px solid #ffba08; box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        .btn { background: var(--heart-red); color: white; border: none; padding: 18px 45px; border-radius: 50px; font-size: 20px; cursor: pointer; margin-top: 30px; font-weight: bold; box-shadow: 0 5px 15px rgba(255,0,69,0.4); }
    </style>
</head>
<body onload="startCatchyPage()">

    <div id="page1" class="page active" onclick="nextPage(2)">
        <div class="nebula"></div>
        <div id="stars-container"></div>
        <div class="heart-container">
            <div class="main-heart"></div>
        </div>
        <div class="typing-title">Nani & Nithya</div>
        <p style="color: white; opacity: 0.6; margin-top: 20px; font-size: 14px; letter-spacing: 4px;">TAP TO UNLOCK LOVE</p>
    </div>

    <div id="page2" class="page">
        <div class="card">
            <h1 style="color: var(--heart-red); font-family: 'Dancing Script'; font-size: 50px; margin: 0;">Happy Anniversary!</h1>
            <p style="font-size: 22px; margin: 10px 0;"><b>Nani & Nithya</b></p>
            <p>To a couple that makes marriage look easy and love look beautiful.</p>
            <button class="btn" onclick="nextPage(3)">See Your Gift 🎁</button>
        </div>
    </div>

    <div id="page3" class="page">
        <div class="gift" onclick="explodeGift()">🎁</div>
        <h2 id="gift-text">Something special for you...</h2>
        <button id="gift-btn" class="btn" style="display:none;" onclick="nextPage(4)">Seek Blessings 🪔</button>
    </div>

    <div id="page4" class="page">
        <div class="temple">🛕</div>
        <div class="bell" id="templeBell" onclick="ringBell()">🔔</div>
        <p style="font-weight: bold; font-size: 18px;">Ring the bell to receive blessings!</p>
        <div id="finalWish" class="blessing-msg">
            నాని & నిత్య వివాహ వార్షికోత్సవ శుభాకాంక్షలు!<br>
            మీరు కలకాలం చల్లగా ఉండాలని కోరుకుంటున్నాను. 🙏
        </div>
    </div>

    <script>
        function startCatchyPage() {
            // Create Twinkling Stars
            const container = document.getElementById('stars-container');
            for(let i=0; i<120; i++) {
                let star = document.createElement('div');
                star.style.position = 'absolute';
                star.style.background = 'white';
                star.style.borderRadius = '50%';
                star.style.width = star.style.height = Math.random() * 3 + 'px';
                star.style.left = Math.random() * 100 + 'vw';
                star.style.top = Math.random() * 100 + 'vh';
                star.style.opacity = Math.random();
                star.style.animation = `blink ${Math.random()*2+1}s infinite alternate`;
                container.appendChild(star);
            }
            // Start Heart Rain
            setInterval(createHeartRain, 400);
        }

        function createHeartRain() {
            const h = document.createElement('div');
            h.className = 'falling-heart';
            h.innerHTML = '❤️';
            h.style.left = Math.random() * 100 + 'vw';
            h.style.fontSize = Math.random() * 25 + 10 + 'px';
            h.style.animationDuration = Math.random() * 3 + 3 + 's';
            document.getElementById('page1').appendChild(h);
            setTimeout(() => h.remove(), 6000);
        }

        function nextPage(n) {
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            document.getElementById('page' + n).classList.add('active');
        }

        function explodeGift() {
            document.querySelector('.gift').innerHTML = '💖';
            document.getElementById('gift-text').innerText = "Wishing you the best!";
            document.getElementById('gift-btn').style.display = 'block';
            // Glitter burst
            for(let i=0; i<60; i++) {
                let g = document.createElement('div');
                g.style.position = 'fixed';
                g.style.left = '50%'; g.style.top = '50%';
                g.style.width = '6px'; g.style.height = '6px';
                g.style.background = ['#ff0045', 'gold', 'white', '#00f2ff'][Math.floor(Math.random()*4)];
                g.style.borderRadius = '50%';
                document.body.appendChild(g);
                g.animate([
                    { transform: 'translate(0,0)', opacity: 1 },
                    { transform: `translate(${(Math.random()-0.5)*1000}px, ${(Math.random()-0.5)*1000}px)`, opacity: 0 }
                ], { duration: 2000, fill: 'forwards' });
                setTimeout(() => g.remove(), 2000);
            }
        }

        function ringBell() {
            const bell = document.getElementById('templeBell');
            bell.style.transform = "rotate(20deg)";
            setTimeout(() => { bell.style.transform = "rotate(-20deg)"; }, 150);
            setTimeout(() => { bell.style.transform = "rotate(0deg)"; }, 300);
            document.getElementById('finalWish').style.display = 'block';
        }
    </script>
</body>
</html>
