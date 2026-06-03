<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ruscoin Web3 Multi-Cardroom</title>
    <!-- Основные Web3 библиотеки -->
    <script src="https://cloudflare.com" type="text/javascript"></script>
    <style>
        :root {
            --bg-color: #080a0f;
            --card-bg: #11151d;
            --sidebar-bg: #121722;
            --primary: #0052ff;
            --accent: #ff007a;
            --text: #ffffff;
            --text-muted: #4e5d78;
            --success: #00ffcc;
            --warning: #ffb800;
            --table-green: #0d3a1f;
            --table-border: #2c1a0e;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text);
            font-family: 'Segoe UI', -apple-system, BlinkMacSystemFont, Roboto, sans-serif;
            margin: 0;
            padding: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            background-image: radial-gradient(circle at top right, rgba(0, 82, 255, 0.08), transparent 40%),
                              radial-gradient(circle at bottom left, rgba(255, 0, 122, 0.05), transparent 40%);
        }

        /* АНИМИРОВАННАЯ ЗАСТАВКА С ВАШИМ ЛОГОТИПОМ */
        #preloader {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: #080a0f;
            z-index: 9999;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            transition: opacity 0.8s ease, transform 0.8s ease;
        }
        .preloader-logo {
            width: 220px;
            height: 220px;
            border-radius: 50%;
            box-shadow: 0 0 40px rgba(255, 184, 0, 0.25);
            animation: pulseGlow 2s infinite ease-in-out;
            object-fit: cover;
        }
        .preloader-text {
            margin-top: 25px;
            font-size: 14px;
            font-weight: bold;
            letter-spacing: 3px;
            color: var(--warning);
            text-transform: uppercase;
        }
        @keyframes pulseGlow {
            0% { transform: scale(0.98); box-shadow: 0 0 30px rgba(255, 184, 0, 0.2); }
            50% { transform: scale(1.02); box-shadow: 0 0 60px rgba(255, 184, 0, 0.5); }
            100% { transform: scale(0.98); box-shadow: 0 0 30px rgba(255, 184, 0, 0.2); }
        }

        /* ХЕДЕР */
        .header {
            width: 100%;
            max-width: 1300px;
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-sizing: border-box;
            border-bottom: 1px solid rgba(255,255,255,0.03);
        }
        .brand { display: flex; align-items: center; gap: 12px; }
        .header-logo-img { width: 35px; height: 35px; border-radius: 50%; box-shadow: 0 0 10px rgba(255,184,0,0.3); object-fit: cover; }
        .logo-text { font-size: 22px; font-weight: 900; letter-spacing: 1.5px; color: #fff; }

        .lang-switcher { display: flex; gap: 6px; background: rgba(255,255,255,0.03); padding: 4px; border-radius: 8px; border: 1px solid rgba(255,255,255,0.05); }
        .lang-btn {
            background: transparent; border: none; color: var(--text-muted);
            padding: 6px 14px; border-radius: 6px; cursor: pointer; font-size: 12px; font-weight: bold; transition: 0.2s;
        }
        .lang-btn.active { background: var(--primary); color: #fff; box-shadow: 0 4px 12px rgba(0, 82, 255, 0.3); }

        /* ИГРОВОЙ ИНТЕРФЕЙС */
        .main-container {
            display: flex; gap: 25px; max-width: 1300px; width: 100%; padding: 20px; box-sizing: border-box; flex-wrap: wrap;
        }

        /* КИБЕР-СУКНО ИГРОВОГО СТОЛА */
        .table-area {
            flex: 1; min-width: 700px; background: var(--table-green); border: 8px solid var(--table-border); border-radius: 28px;
            height: 620px; position: relative; box-shadow: inset 0 0 120px rgba(0,0,0,0.95), 0 15px 40px rgba(0,0,0,0.6);
            display: flex; flex-direction: column; justify-content: space-between; padding: 20px; box-sizing: border-box;
        }

        .game-status {
            position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
            background: rgba(8, 10, 15, 0.92); padding: 14px 28px; border-radius: 12px;
            font-weight: bold; color: var(--success); text-align: center; z-index: 10; 
            border: 1px solid rgba(0, 82, 255, 0.3); box-shadow: 0 10px 30px rgba(0,0,0,0.5);
            backdrop-filter: blur(8px); font-size: 14px;
        }

        .top-player-row { display: flex; justify-content: center; gap: 10px; height: 80px; }
        .middle-players-row { display: flex; justify-content: space-between; align-items: center; flex-grow: 1; height: 220px; padding: 0 10px; }
        .side-player { display: flex; flex-direction: column; gap: 8px; width: 80px; align-items: center; }
        .bottom-player-row { display: flex; justify-content: center; gap: 12px; min-height: 120px; align-items: center; }

        .player-label { 
            font-size: 11px; background: rgba(0, 0, 0, 0.7); padding: 4px 10px; border-radius: 20px; 
            font-weight: bold; max-width: 90px; border: 1px solid rgba(255,255,255,0.05); color: #cbd5e1;
        }

        .play-field {
            display: flex; justify-content: center; align-items: center; gap: 20px; width: 340px; height: 180px;
            border: 2px dashed rgba(255,255,255,0.08); border-radius: 20px; margin: 0 auto;
            background: rgba(0,0,0,0.15); box-shadow: inset 0 0 20px rgba(0,0,0,0.4);
        }

        /* СТИЛИЗАЦИЯ КАРТ И РУБАШЕК */
        .crypto-card {
            width: 82px; height: 118px; background: #ffffff; border-radius: 10px; color: #0f172a;
            display: flex; flex-direction: column; justify-content: space-between; padding: 10px;
            box-sizing: border-box; font-weight: 800; cursor: pointer; 
            box-shadow: 0 6px 12px rgba(0,0,0,0.4); 
            transition: transform 0.25s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            border: 2px solid transparent; font-size: 15px;
        }
        .crypto-card:hover { transform: translateY(-12px) scale(1.03); box-shadow: 0 12px 24px rgba(0,0,0,0.5); }
        
        .mini-card-back {
            width: 48px; height: 68px; 
            background: #080a0f url('logo.jpg') center/cover no-repeat;
            border: 1px solid rgba(255, 184, 0, 0.4); border-radius: 6px; 
            box-shadow: 0 3px 6px rgba(0,0,0,0.4);
        }

        .card-suit { font-size: 24px; text-align: center; margin-top: 8px; }

        /* САЙДБАР */
        .sidebar {
            width: 320px; background: var(--sidebar-bg); border-radius: 24px; padding: 24px;
            border: 1px solid rgba(255,255,255,0.03); display: flex; flex-direction: column; 
            justify-content: space-between; box-sizing: border-box;
        }

        .crypto-box { background: var(--card-bg); padding: 14px; border-radius: 14px; margin-bottom: 14px; border: 1px solid rgba(255,255,255,0.02); border-left: 4px solid var(--primary); }
        .label { font-size: 10px; color: #64748b; text-transform: uppercase; margin-bottom: 6px; font-weight: 700; }
        .value { font-size: 16px; font-weight: 700; }

        .address-box { font-size: 10px; word-break: break-all; color: #64748b; background: rgba(0,0,0,0.2); padding: 8px 12px; border-radius: 8px; border: 1px solid rgba(255,255,255,0.03); margin-bottom: 12px; font-family: monospace; }

        button { background: var(--primary); border: none; color: white; padding: 14px; border-radius: 12px; font-weight: 700; cursor: pointer; width: 100%; margin-bottom: 10px; font-size: 14px; transition: all 0.2s; box-shadow: 0 4px 12px rgba(0, 82, 255, 0.2); }
        button:hover { background: #1a66ff; transform: translateY(-1px); }
        .btn-connect { background: linear-gradient(135deg, #ff007a 0%, #cc0062 100%); }
        .btn-action.bito { background: #10b981; }
        .btn-action.vzyat { background: var(--warning); color: #0f172a; }
        button:disabled { background: #1e293b; color: #475569; cursor: not-allowed; box-shadow: none; transform: none; }

        .tournament-card { background: linear-gradient(135deg, #1e1b2e 0%, #141122 100%); border: 1px solid rgba(153, 0, 255, 0.15); border-radius: 16px; padding: 16px; margin-bottom: 14px; }
        .pool-badge { font-size: 15px; font-weight: 900; color: #ffb800; text-align: center; margin: 6px 0 12px 0; background: rgba(255,184,0,0.08); padding: 8px; border-radius: 8px; border: 1px dashed rgba(255,184,0,0.3); }

        .room-settings { background: rgba(0,0,0,0.15); padding: 14px; border-radius: 12px; margin-bottom: 16px; }
        .room-settings input, .room-settings select { width: 100%; padding: 10px; background: var(--bg-color); color: white; border: 1px solid rgba(255,255,255,0.05); border-radius: 8px; margin-top: 6px; margin-bottom: 12px; box-sizing: border-box; font-weight: 600; }
    </style>
</head>
<body>

    <!-- ЭКРАН ЗАСТАВКИ -->
    <div id="preloader">
        <img src="logo.jpg" alt="Ruscoin" class="preloader-logo">
        <div class="preloader-text">Loading Web3 Cardroom...</div>
    </div>

    <!-- ВЕРХНЯЯ ПАНЕЛЬ -->
    <div class="header">
        <div class="brand">
            <img src="logo.jpg" alt="R" class="header-logo-img">
            <div class="logo-text">RUSCOIN</div>
        </div>
        <div class="lang-switcher">
            <button class="lang-btn active" id="btnLangRu">RU</button>
            <button class="lang-btn" id="btnLangEn">EN</button>
        </div>
    </div>

    <div class="main-container">
        <!-- КАРТОЧНЫЙ СТОЛ -->
        <div class="table-area">
