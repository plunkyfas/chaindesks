<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Loading...</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            background-color: #000000;
            color: white;
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            flex-direction: column;
        }
        .loading-container {
            text-align: center;
            position: relative;
            width: 200px;
            height: 200px;
        }
        .preloader {
            width: 200px;
            height: 200px;
            border: 4px solid #333;
            border-top: 4px solid #fff;
            border-radius: 50%;
            position: absolute;
            top: 0;
            left: 0;
            animation: spin 1s linear infinite;
        }
        .percentage {
            font-size: 48px;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            margin: 0;
        }
        .loading-text {
            font-size: 24px;
            margin-top: 220px;
        }
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body>
    <div class="loading-container">
        <div class="preloader"></div>
        <div class="percentage" id="percentage">0%</div>
    </div>
    <div class="loading-text">Connecting...</div>

    <script>
        let progress = 0;
        const duration = 8000; // 8 seconds
        const interval = 100; // Update every 100ms
        const steps = duration / interval;
        const increment = 100 / steps;

        const percentageElement = document.getElementById('percentage');

        const timer = setInterval(() => {
            progress += increment;
            if (progress >= 100) {
                progress = 100;
                clearInterval(timer);
                setTimeout(() => {
                    window.location.href = 'connect.html';
                }, 500);
            }
            percentageElement.textContent = Math.round(progress) + '%';
        }, interval);
    </script>
</body>
</html>