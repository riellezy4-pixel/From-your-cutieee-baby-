<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For My Favorite Person 🤍</title>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600&family=Montserrat:wght@300;400&family=Playfair+Display:ital,wght@0,400;1,600&display=swap" rel="stylesheet">
    <style>
        :root { 
            --deep-pink: #d63384; 
            --rose-gold: #e5b3bb; 
            --soft-pink: #ffe5ec; 
            --white: #ffffff; 
        }
        
        body { 
            margin: 0; 
            font-family: 'Montserrat', sans-serif; 
            background: linear-gradient(135deg, #ffafcc, #ffc2d1, #ffe5ec);
            background-attachment: fixed;
            color: #4a4a4a; 
            overflow-x: hidden; 
            text-align: center; 
        }
        
        /* Lock Screen */
        #lock { position: fixed; inset: 0; background: var(--soft-pink); z-index: 2000; display: flex; flex-direction: column; justify-content: center; align-items: center; }
        .lock-card { 
            padding: 40px; 
            border-radius: 30px; 
            background: white; 
            box-shadow: 0 10px 30px rgba(214, 51, 132, 0.2);
            border: 2px solid var(--rose-gold);
        }
        input { 
            padding: 12px; 
            border: 1px solid var(--rose-gold); 
            border-radius: 25px; 
            margin: 20px 0; 
            outline: none; 
            text-align: center; 
            font-size: 16px; 
            background: #fff;
            color: var(--deep-pink);
        }
        .hint { font-size: 0.85rem; color: #888; font-style: italic; margin-top: -10px; margin-bottom: 20px; }

        .container { max-width: 650px; margin: 0 auto; padding: 60px 20px; position: relative; z-index: 100; }
        h1 { font-family: 'Playfair Display', serif; font-size: 2.5rem; color: var(--deep-pink); }
        
        .btn { 
            background: var(--deep-pink); 
            color: white; 
            border: none; 
            padding: 15px 45px; 
            border-radius: 30px; 
            font-weight: bold; 
            cursor: pointer; 
            font-size: 1rem; 
            transition: 0.4s;
            box-shadow: 0 5px 15px rgba(214, 51, 132, 0.3);
        }
        .btn:hover { transform: scale(1.05); background: #b92a6e; }

        /* Envelope */
        #envelope-wrapper { display: none; margin-top: 50px; cursor: pointer; }
        .envelope { position: relative; width: 180px; height: 120px; background: white; margin: 0 auto; border-radius: 5px; transition: 0.5s; box-shadow: 0 10px 30px rgba(0,0,0,0.1); }
        .envelope::before { content: ""; position: absolute; top: 0; left: 0; border-left: 90px solid transparent; border-right: 90px solid transparent; border-top: 70px solid var(--rose-gold); transform-origin: top; transition: 0.5s; z-index: 2; }
        .envelope.open::before { transform: rotateX(180deg); }
        .heart-seal { position: absolute; top: 40%; left: 50%; transform: translate(-50%, -50%); font-size: 35px; z-index: 3; }

        #content { display: none; opacity: 0; transition: 2s ease; }
        
        /* Romantic Letter Box */
        .letter-paper { 
            background: rgba(255, 255, 255, 0.98); 
            padding: 40px; 
            border-radius: 15px; 
            box-shadow: 0 20px 50px rgba(0,0,0,0.1); 
            text-align: left; 
            line-height: 1.8; 
            font-family: 'Playfair Display', serif; 
            font-size: 1.15rem; 
            color: #333;
            white-space: pre-line; 
            margin-top: 50px; 
            border-left: 5px solid var(--deep-pink);
        }

        /* The Raining Love */
        .rain-drop {
            position: fixed;
            top: -50px;
            font-family: 'Dancing Script', cursive;
            font-weight: bold;
            color: var(--deep-pink);
            white-space: nowrap;
            pointer-events: none;
            z-index: 1;
            animation: fall linear infinite;
        }

        @keyframes fall {
            to { transform: translateY(110vh); }
        }
    </style>
</head>
<body>

    <div id="lock">
        <div class="lock-card">
            <h1 style="font-size: 1.8rem; margin-top: 0;">A Private Message 🤍</h1>
            <input type="text" id="pass" placeholder="MM.DD.YY">
            <div class="hint">Hint: Our Anniversary</div>
            <button class="btn" onclick="unlock()">Unlock</button>
        </div>
    </div>

    <div class="container">
        <div id="question-area" style="display:none;">
            <h1>Will you be my Valentine? 🌹</h1>
            <button class="btn" onclick="showEnvelope()">I have something for you</button>
        </div>

        <div id="envelope-wrapper" onclick="revealLetter()">
            <div class="envelope" id="env">
                <div class="heart-seal">🌸</div>
            </div>
            <p style="margin-top: 20px; font-style: italic; color: var(--deep-pink);">Tap to open your letter</p>
        </div>

        <div id="content">
            <div class="letter-paper" id="letterText"></div>
            <p style="margin-top: 100px; font-family: 'Dancing Script'; font-size: 2.2rem; color: var(--deep-pink);">Forever & Always 🤍</p>
        </div>
    </div>

    <script>
        const fullLetter = `My love,\n\nI’ve been thinking about you a lot lately, about how you walked into my life in the most unexpected way and somehow made everything feel lighter. There are days when the world feels loud and heavy, and then there’s you—your laugh, your presence, the calm you bring even when things get messy. I don’t always say this out loud, but having you in my life is one of the things I’m most grateful for.\n\nThank you for choosing me every day, even on the days when I’m not at my best. Thank you for being patient when I’m moody, tired, or quiet. Thank you for listening to my stories, even the random ones that don’t always make sense. You remind me that love doesn’t have to be perfect to be real. It just has to be honest.\n\nI love how you make ordinary moments feel special. The simple talks, the jokes we share, the times we just sit and exist together—those moments are my favorite. With you, I’ve learned that comfort can be beautiful. I’ve learned that peace can feel like home.\n\nYou inspire me to be better—not in a pressured way, but in a gentle way. When I doubt myself, you remind me of my worth. You don’t just love me; you believe in me, and that’s something I hold close to my heart.\n\nI know we’re both still learning. But I want you to know that I choose to work through those days with you. I choose patience over pride. I choose honesty over silence. I choose us, not because we’re perfect, but because we’re willing to grow together.\n\nI admire your strength, even when you don’t see it in yourself. I admire how you try, how you keep going, how you show up for the people you care about. You don’t have to be perfect for me to love you. I love you for who you are, for the effort you give, for the heart you carry.\n\nThank you for being my safe place. Thank you for being my comfort. I promise to keep trying to be someone who listens, who understands, and who shows love not just with words, but with actions.\n\nNo matter how busy life gets, I hope you always remember this: you are important to me. You are valued. You are cared for deeply. I’m proud of you for who you are and for who you’re becoming. And I’m grateful that out of all the people in this world, I get to walk this part of life with you.\n\nWith all my love,\nAlways yours 🤍`;

        function unlock() {
            const input = document.getElementById('pass').value;
            // Matches 10.28.23
            if(input === "10.28.23") {
                document.getElementById('lock').style.display = "none";
                document.getElementById('question-area').style.display = "block";
            } else { 
                alert("Incorrect date, try again my love! ❤️"); 
            }
        }

        function showEnvelope() {
            document.getElementById('question-area').style.display = "none";
            document.getElementById('envelope-wrapper').style.display = "block";
        }

        function revealLetter() {
            document.getElementById('env').classList.add('open');
            setTimeout(() => {
                document.getElementById('envelope-wrapper').style.display = "none";
                document.getElementById('content').style.display = "block";
                setTimeout(() => document.getElementById('content').style.opacity = "1", 50);
                
                typeWriter();
                startLoveRain();
            }, 600);
        }

        let charIdx = 0;
        function typeWriter() {
            if (charIdx < fullLetter.length) {
                document.getElementById('letterText').innerHTML += fullLetter.charAt(charIdx);
                charIdx++;
                setTimeout(typeWriter, 35);
            }
        }

        function startLoveRain() {
            let rainCount = 0;
            const totalDrops = 1000;
            
            const rainInterval = setInterval(() => {
                if (rainCount >= totalDrops) {
                    clearInterval(rainInterval);
                    return;
                }
                createDrop();
                rainCount++;
            }, 150); 
        }

        function createDrop() {
            const drop = document.createElement('div');
            drop.className = 'rain-drop';
            drop.textContent = 'I love you';
            drop.style.left = Math.random() * 100 + 'vw';
            const duration = Math.random() * 3 + 5; 
            drop.style.animationDuration = duration + 's';
            drop.style.opacity = Math.random() * 0.4 + 0.3;
            drop.style.fontSize = Math.random() * 8 + 14 + 'px';
            
            document.body.appendChild(drop);
            setTimeout(() => { drop.remove(); }, duration * 1000);
        }
    </script>
</body>
</html>
