<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday, My Love! ❤️</title>
    <style>
        /* Reset & Base */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Dancing Script', cursive, sans-serif;
            background: linear-gradient(-45deg, #ff9a9e, #fad0c4, #fad0c4, #a18cd1, #fbc2eb);
            background-size: 400% 400%;
            animation: gradientBG 15s ease infinite;
            height: 100vh;
            overflow: hidden;
            color: #fff;
            text-align: center;
            padding: 20px;
        }

        @keyframes gradientBG {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        /* Container */
        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 40px 20px;
            position: relative;
            z-index: 2;
        }

        /* Header */
        h1 {
            font-size: 4.5rem;
            margin-bottom: 20px;
            text-shadow: 0 0 10px rgba(255,105,180,0.8);
            animation: glow 2s ease-in-out infinite alternate;
        }

        @keyframes glow {
            from { text-shadow: 0 0 10px #ff69b4, 0 0 20px #ff1493; }
            to { text-shadow: 0 0 20px #ff69b4, 0 0 30px #ff1493, 0 0 40px #ff69b4; }
        }

        /* Love Message */
        .message {
            font-size: 1.8rem;
            line-height: 1.6;
            margin: 30px 0;
            background: rgba(255, 255, 255, 0.15);
            padding: 25px;
            border-radius: 20px;
            backdrop-filter: blur(10px);
            box-shadow: 0 8px 32px rgba(0,0,0,0.1);
        }

        .heart {
            color: #ff1744;
            font-size: 2rem;
            display: inline-block;
            animation: heartbeat 1.5s ease infinite;
        }

        @keyframes heartbeat {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.3); }
        }

        /* Balloons */
        .balloon {
            position: absolute;
            bottom: -100px;
            font-size: 3rem;
            animation: float 6s ease-in-out infinite;
            opacity: 0.9;
        }

        .balloon:nth-child(1) { left: 10%; animation-delay: 0s; }
        .balloon:nth-child(2) { left: 25%; animation-delay: 1s; color: #ff1744; }
        .balloon:nth-child(3) { left: 40%; animation-delay: 2s; color: #ff9800; }
        .balloon:nth-child(4) { left: 60%; animation-delay: 0.5s; color: #4caf50; }
        .balloon:nth-child(5) { left: 80%; animation-delay: 1.5s; color: #2196f3; }

        @keyframes float {
            0% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-1000px) rotate(10deg); }
            100% { transform: translateY(-1000px) rotate(-10deg); opacity: 0; }
        }

        /* Confetti */
        .confetti {
            position: absolute;
            width: 10px;
            height: 10px;
            background: #ff0;
            animation: confetti-fall linear infinite;
        }

        @keyframes confetti-fall {
            0% { transform: translateY(-100vh) rotate(0deg); opacity: 1; }
            100% { transform: translateY(100vh) rotate(720deg); opacity: 0; }
        }

        /* Footer */
        footer {
            margin-top: 50px;
            font-size: 1.2rem;
            opacity: 0.8;
        }

        /* Google Font */
        @import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&display=swap');
    </style>
</head>
<body>

    <div class="container">
        <h1>Happy Birthday, My Love! 🎉</h1>
        
        <div class="message">
            <p>To the most beautiful soul I've ever known,</p>
            <p>Today is all about <strong>YOU</strong> — the light of my life, my heartbeat, my everything. ❤️</p>
            <p>Every moment with you feels like magic. You make ordinary days extraordinary just by being <em>you</em>.</p>
            <p>May this year bring you endless joy, love that overflows, and dreams that come true — because you deserve the universe and more.</p>
            <p class="heart">❤️</p>
            <p>I love you more than words can ever express.<br>Happy Birthday, my forever Valentine. 🥂</p>
            <p><strong>Forever yours,</strong><br>[Your Name]</p>
        </div>

        <footer>Made with all my love, just for you. 💕</footer>
    </div>

    <!-- Floating Balloons -->
    <div class="balloon">🎈</div>
    <div class="balloon">🎈</div>
    <div class="balloon">🎈</div>
    <div class="balloon">🎈</div>
    <div class="balloon">🎈</div>

    <!-- JavaScript for Confetti & Balloons -->
    <script>
        // Create confetti
        function createConfetti() {
            const confetti = document.createElement('div');
            confetti.classList.add('confetti');
            confetti.style.left = Math.random() * 100 + 'vw';
            confetti.style.backgroundColor = ['#ff1744', '#ff9800', '#4caf50', '#2196f3', '#e91e63'][Math.floor(Math.random() * 5)];
            confetti.style.animationDuration = (Math.random() * 3 + 2) + 's';
            document.body.appendChild(confetti);

            setTimeout(() => {
                confetti.remove();
            }, 5000);
        }

        // Generate confetti every 300ms
        setInterval(createConfetti, 300);

        // Reset balloons periodically
        setInterval(() => {
            document.querySelectorAll('.balloon').forEach(b => {
                b.style.animation = 'none';
                setTimeout(() => {
                    b.style.animation = 'float 6s ease-in-out infinite';
                }, 10);
            });
        }, 7000);
    </script>

</body>
</html>
