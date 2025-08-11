# regl-olmus-aleynaaaaam
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<title>Aleynam ♥</title>
<style>
    body {
        background: linear-gradient(135deg, #ff9a9e, #fecfef);
        font-family: 'Segoe UI', sans-serif;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
        margin: 0;
        padding: 0;
    }
    .container {
        background: rgba(255, 255, 255, 0.85);
        padding: 30px;
        border-radius: 20px;
        box-shadow: 0 0 20px rgba(0,0,0,0.2);
        max-width: 600px;
        text-align: center;
        position: relative;
    }
    h1 {
        color: #d6336c;
        margin-bottom: 20px;
    }
    p {
        font-size: 1.1rem;
        color: #444;
        line-height: 1.6;
    }
    .heart {
        position: absolute;
        color: #ff4d6d;
        font-size: 24px;
        animation: float 4s infinite ease-in-out;
    }
    .heart:nth-child(1) { top: -10px; left: -10px; }
    .heart:nth-child(2) { top: -10px; right: -10px; animation-delay: 1s; }
    .heart:nth-child(3) { bottom: -10px; left: -10px; animation-delay: 2s; }
    .heart:nth-child(4) { bottom: -10px; right: -10px; animation-delay: 3s; }

    @keyframes float {
        0%, 100% { transform: translateY(0); }
        50% { transform: translateY(-10px); }
    }
</style>
</head>
<body>
    <div class="container">
        <div class="heart">❤️</div>
        <div class="heart">❤️</div>
        <div class="heart">❤️</div>
        <div class="heart">❤️</div>
        <h1>Aleynam</h1>
        <p>
            Aleynam… Sen benim en değerlim, en güzel parçam, hayatımın anlamısın. 
            Şu an karnın ağrıyor, canın yanıyor biliyorum ama bil ki ben buradayım, 
            hep yanında, hep senin destekçinim. İster üzgün ol, ister yorgun, ister hasta… 
            Ne olursa olsun seni sevmekten, sana sarılmaktan, seni korumaktan vazgeçmem.  
            Sen benim hayatımın mucizesisin ve ben, ömrüm boyunca senin destekçin, sırdaşın, 
            en güvenli limanın olacağım. ❤️
        </p>
    </div>
</body>
</html>
