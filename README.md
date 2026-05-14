<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For Fahma ❤️</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            background-color: #1a1a2e;
            color: white;
            font-family: 'Arial', sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            overflow: hidden;
            text-align: center;
        }
        .container {
            z-index: 10;
        }
        h1 {
            color: #ff4b4b;
            font-size: 3rem;
            margin-bottom: 20px;
        }
        p {
            font-size: 1.2rem;
            line-height: 1.6;
            margin-bottom: 30px;
            display: none; /* Initially hidden */
        }
        button {
            padding: 15px 30px;
            font-size: 1.2rem;
            color: white;
            background-color: #ff4b4b;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(255, 75, 75, 0.4);
            transition: 0.3s;
        }
        button:hover {
            background-color: #ff1c1c;
            transform: scale(1.05);
        }
        /* Floating Hearts Animation */
        .heart {
            position: absolute;
            color: #ff4b4b;
            font-size: 1.5rem;
            animation: floatUp 4s infinite ease-in;
            opacity: 0.6;
        }
        @keyframes floatUp {
            0% { transform: translateY(100vh) scale(0); opacity: 1; }
            100% { transform: translateY(-10vh) scale(1.5); opacity: 0; }
        }
    </style>
</head>
<body>

    <!-- Floating hearts background -->
    <div class="heart" style="left: 10%; animation-duration: 5s;">❤️</div>
    <div class="heart" style="left: 30%; animation-duration: 3.5s;">💖</div>
    <div class="heart" style="left: 50%; animation-duration: 4.5s;">❤️</div>
    <div class="heart" style="left: 70%; animation-duration: 3s;">💗</div>
    <div class="heart" style="left: 90%; animation-duration: 4s;">❤️</div>

    <div class="container">
        <h1>Hi Fahma ❤️</h1>
        <button id="revealBtn">Click Here for a Surprise</button>
        <p id="secretMessage">
            You are the most special person in my life.<br>
            Every moment with you is a beautiful memory.<br>
            Just wanted to do something different to make you smile!<br><br>
            <strong>Love you! ❤️</strong>
        </p>
    </div>

    <script>
        document.getElementById('revealBtn').addEventListener('click', function() {
            document.getElementById('secretMessage').style.display = 'block';
            this.style.display = 'none'; // Hide the button after clicking
        });
    </script>

</body>
</html>
