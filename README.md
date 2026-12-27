[Uploading index.html…]()
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>С Новым годом, Ульяна! 🎄</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(180deg, #0a0a2e 0%, #141442 35%, #1e2a5a 60%, #2a3a6e 80%, #3a4a7e 100%);
            min-height: 100vh;
            overflow-x: hidden;
            color: white;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            position: relative;
        }

        /* ===== ХЛОПЬЯ СНЕГА ===== */
        .snowflake {
            position: fixed;
            top: -10px;
            border-radius: 50%;
            background: radial-gradient(
                circle at 35% 35%,
                rgba(255, 255, 255, 1) 0%,
                rgba(255, 255, 255, 0.9) 25%,
                rgba(240, 248, 255, 0.7) 55%,
                rgba(255, 255, 255, 0) 100%
            );
            filter: blur(1px);
            box-shadow: 0 0 8px rgba(255, 255, 255, 0.6);
            user-select: none;
            pointer-events: none;
            animation: fall linear infinite;
            z-index: 1;
            will-change: transform;
        }

        @keyframes fall {
            0% { transform: translateY(0) translateX(0) rotate(0deg); }
            25% { transform: translateY(25vh) translateX(15px) rotate(90deg); }
            50% { transform: translateY(50vh) translateX(-10px) rotate(180deg); }
            75% { transform: translateY(75vh) translateX(20px) rotate(270deg); }
            100% { transform: translateY(105vh) translateX(-5px) rotate(360deg); }
        }

        /* ===== СНЕЖНАЯ ЗЕМЛЯ И СУГРОБЫ ===== */
        .ground {
            position: fixed;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 34vh;
            z-index: 0;
            pointer-events: none;
            overflow: hidden;
        }

        .ground-base {
            position: absolute;
            bottom: 0;
            left: -5%;
            width: 110%;
            height: 100%;
            background: linear-gradient(
                180deg,
                rgba(240, 248, 255, 0.95) 0%,
                rgba(220, 235, 255, 0.98) 20%,
                rgba(200, 225, 250, 1) 60%,
                rgba(180, 210, 240, 1) 100%
            );
            border-radius: 50% 50% 0 0 / 30% 30% 0 0;
            box-shadow: 0 -10px 40px rgba(180, 220, 255, 0.4);
        }

        .drift {
            position: absolute;
            bottom: 0;
            border-radius: 50% 50% 0 0 / 100% 100% 0 0;
            background: linear-gradient(
                180deg,
                rgba(255, 255, 255, 1) 0%,
                rgba(230, 242, 255, 0.98) 30%,
                rgba(200, 222, 248, 1) 100%
            );
            box-shadow: inset 0 8px 20px rgba(255, 255, 255, 0.8),
                        0 -5px 25px rgba(190, 225, 255, 0.5);
        }

        .drift-1 { left: -8%; width: 45%; height: 70%; bottom: -5%; z-index: 1; }
        .drift-2 { right: -10%; width: 50%; height: 85%; bottom: -8%; z-index: 1; }
        .drift-3 { left: 30%; width: 40%; height: 55%; bottom: -3%; z-index: 2; }

        .drift-small {
            position: absolute;
            bottom: 0;
            border-radius: 50% 50% 0 0 / 100% 100% 0 0;
            background: linear-gradient(
                180deg,
                rgba(255, 255, 255, 1) 0%,
                rgba(235, 245, 255, 1) 50%,
                rgba(210, 230, 250, 1) 100%
            );
            box-shadow: inset 0 5px 12px rgba(255, 255, 255, 0.9),
                        0 -3px 15px rgba(200, 230, 255, 0.6);
        }

        .drift-s1 { left: 5%; width: 25%; height: 35%; bottom: -2%; z-index: 3; }
        .drift-s2 { left: 40%; width: 30%; height: 45%; bottom: -4%; z-index: 3; }
        .drift-s3 { right: 5%; width: 28%; height: 38%; bottom: -2%; z-index: 3; }

        .snow-sparkle {
            position: absolute;
            width: 4px;
            height: 4px;
            background: white;
            border-radius: 50%;
            box-shadow: 0 0 6px rgba(255, 255, 255, 0.9);
            animation: sparkle 3s ease-in-out infinite;
            z-index: 4;
        }

        .snow-sparkle:nth-child(1) { left: 12%; bottom: 40%; animation-delay: 0s; }
        .snow-sparkle:nth-child(2) { left: 28%; bottom: 25%; animation-delay: 0.7s; }
        .snow-sparkle:nth-child(3) { left: 45%; bottom: 50%; animation-delay: 1.4s; }
        .snow-sparkle:nth-child(4) { left: 62%; bottom: 30%; animation-delay: 2.1s; }
        .snow-sparkle:nth-child(5) { left: 78%; bottom: 45%; animation-delay: 0.4s; }
        .snow-sparkle:nth-child(6) { left: 88%; bottom: 20%; animation-delay: 1.8s; }
        .snow-sparkle:nth-child(7) { left: 55%; bottom: 15%; animation-delay: 2.5s; }
        .snow-sparkle:nth-child(8) { left: 20%; bottom: 60%; animation-delay: 1.1s; }

        @keyframes sparkle {
            0%, 100% { opacity: 0.2; transform: scale(0.8); }
            50% { opacity: 1; transform: scale(1.3); }
        }

        /* ===== ЖИВОЙ ФОН ===== */
        .winter-scene {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .house {
            position: absolute;
            bottom: 8%;
            left: 4%;
            width: 150px;
            height: 130px;
            animation: sceneFloat 7s ease-in-out infinite;
            filter: drop-shadow(0 0 25px rgba(255, 200, 100, 0.25));
            z-index: 2;
        }

        .house-body {
            position: absolute;
            bottom: 0;
            left: 10px;
            width: 130px;
            height: 70px;
            background: linear-gradient(180deg, #6b3e26 0%, #4a2a18 100%);
            border-radius: 4px;
            box-shadow: inset 0 0 20px rgba(0,0,0,0.4);
        }

        .house-body::before {
            content: '';
            position: absolute;
            inset: 0;
            background: repeating-linear-gradient(
                90deg,
                transparent 0px,
                transparent 12px,
                rgba(0,0,0,0.15) 12px,
                rgba(0,0,0,0.15) 14px
            );
            border-radius: 4px;
        }

        .house-roof {
            position: absolute;
            bottom: 68px;
            left: 0;
            width: 0;
            height: 0;
            border-left: 75px solid transparent;
            border-right: 75px solid transparent;
            border-bottom: 55px solid #8b1e1e;
            filter: drop-shadow(0 2px 4px rgba(0,0,0,0.4));
        }

        .house-roof::after {
            content: '';
            position: absolute;
            top: 0;
            left: -75px;
            width: 150px;
            height: 55px;
            background: linear-gradient(180deg, rgba(255,255,255,0.9) 0%, rgba(255,255,255,0.1) 40%, transparent 70%);
            clip-path: polygon(50% 0%, 100% 100%, 0% 100%);
            border-radius: 50% 50% 0 0;
        }

        .house-chimney {
            position: absolute;
            bottom: 95px;
            right: 20px;
            width: 18px;
            height: 35px;
            background: linear-gradient(180deg, #7a3b2a, #4a2a18);
            border-radius: 2px;
        }

        .house-chimney::after {
            content: '';
            position: absolute;
            top: 0;
            left: -3px;
            width: 24px;
            height: 8px;
            background: #fff;
            border-radius: 4px;
            box-shadow: 0 0 8px rgba(255,255,255,0.8);
        }

        .smoke {
            position: absolute;
            bottom: 130px;
            right: 22px;
            width: 10px;
            height: 10px;
            background: rgba(255,255,255,0.35);
            border-radius: 50%;
            animation: smokeRise 3s ease-out infinite;
        }

        .smoke:nth-child(2) { animation-delay: 1s; }
        .smoke:nth-child(3) { animation-delay: 2s; }

        @keyframes smokeRise {
            0% { transform: translateY(0) scale(0.6); opacity: 0.5; }
            100% { transform: translateY(-60px) translateX(10px) scale(2.2); opacity: 0; }
        }

        .house-window {
            position: absolute;
            bottom: 25px;
            width: 26px;
            height: 30px;
            background: radial-gradient(circle at 50% 40%, #fff4b0 0%, #ffd34d 40%, #ff9a1a 100%);
            border: 3px solid #3a2010;
            border-radius: 3px;
            animation: windowGlow 2.5s ease-in-out infinite alternate;
            box-shadow: 0 0 18px rgba(255, 200, 80, 0.8);
        }

        .house-window::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 0;
            width: 100%;
            height: 3px;
            background: #3a2010;
            transform: translateY(-50%);
        }

        .house-window::after {
            content: '';
            position: absolute;
            top: 0;
            left: 50%;
            width: 3px;
            height: 100%;
            background: #3a2010;
            transform: translateX(-50%);
        }

        .house-window.left { left: 25px; animation-delay: 0s; }
        .house-window.right { left: 78px; animation-delay: 0.8s; }

        @keyframes windowGlow {
            0% { filter: brightness(0.85); box-shadow: 0 0 12px rgba(255, 200, 80, 0.6); }
            100% { filter: brightness(1.15); box-shadow: 0 0 28px rgba(255, 200, 80, 1); }
        }

        .bg-tree {
            position: absolute;
            bottom: 6%;
            right: 8%;
            width: 90px;
            height: 160px;
            animation: sceneFloat 8s ease-in-out infinite reverse;
            filter: drop-shadow(0 0 18px rgba(60, 180, 60, 0.25));
            z-index: 2;
        }

        .bg-tree-layer {
            position: absolute;
            left: 50%;
            transform: translateX(-50%);
            width: 0;
            height: 0;
            border-left: 32px solid transparent;
            border-right: 32px solid transparent;
            border-bottom: 45px solid #1e6b1e;
        }

        .bg-tree-layer:nth-child(1) { top: 0; border-left-width: 22px; border-right-width: 22px; border-bottom-width: 40px; border-bottom-color: #2d8a2d; }
        .bg-tree-layer:nth-child(2) { top: 30px; border-left-width: 32px; border-right-width: 32px; border-bottom-width: 48px; border-bottom-color: #237a23; }
        .bg-tree-layer:nth-child(3) { top: 68px; border-left-width: 42px; border-right-width: 42px; border-bottom-width: 55px; border-bottom-color: #1a6a1a; }

        .bg-tree-trunk {
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 14px;
            height: 20px;
            background: #6b3a1a;
            border-radius: 0 0 4px 4px;
        }

        .bg-tree-star {
            position: absolute;
            top: -14px;
            left: 50%;
            transform: translateX(-50%);
            font-size: 20px;
            animation: starTwinkle 2s ease-in-out infinite;
        }

        @keyframes starTwinkle {
            0%, 100% { transform: translateX(-50%) scale(1); filter: drop-shadow(0 0 4px gold); }
            50% { transform: translateX(-50%) scale(1.25); filter: drop-shadow(0 0 14px gold); }
        }

        .bg-tree-ornament {
            position: absolute;
            width: 8px;
            height: 8px;
            border-radius: 50%;
            animation: ornamentTwinkle 1.8s ease-in-out infinite alternate;
        }

        .bg-tree-ornament:nth-child(5) { top: 42px; left: 38px; background: #ff4444; box-shadow: 0 0 8px #ff4444; animation-delay: 0s; }
        .bg-tree-ornament:nth-child(6) { top: 55px; right: 38px; background: #ffd700; box-shadow: 0 0 8px #ffd700; animation-delay: 0.6s; }
        .bg-tree-ornament:nth-child(7) { top: 82px; left: 30px; background: #44aaff; box-shadow: 0 0 8px #44aaff; animation-delay: 1.1s; }

        @keyframes ornamentTwinkle {
            0% { opacity: 0.5; transform: scale(0.85); }
            100% { opacity: 1; transform: scale(1.15); }
        }

        .snowman {
            position: absolute;
            bottom: 6%;
            left: 50%;
            transform: translateX(-50%);
            width: 70px;
            height: 120px;
            animation: sceneFloat 6s ease-in-out infinite;
            filter: drop-shadow(0 0 15px rgba(200, 230, 255, 0.35));
            z-index: 2;
        }

        .snowman-part {
            position: absolute;
            left: 50%;
            transform: translateX(-50%);
            border-radius: 50%;
            background: radial-gradient(circle at 35% 30%, #ffffff 0%, #e8f2ff 60%, #c8dcf0 100%);
            box-shadow: inset -4px -4px 8px rgba(160, 190, 220, 0.4);
        }

        .snowman-head { top: 0; width: 36px; height: 36px; }
        .snowman-body { top: 32px; width: 50px; height: 50px; }
        .snowman-bottom { top: 76px; width: 64px; height: 64px; }

        .snowman-eye {
            position: absolute;
            top: 14px;
            width: 4px;
            height: 4px;
            background: #222;
            border-radius: 50%;
        }
        .snowman-eye.left { left: 11px; }
        .snowman-eye.right { right: 11px; }

        .snowman-nose {
            position: absolute;
            top: 19px;
            left: 50%;
            transform: translateX(-50%);
            width: 0;
            height: 0;
            border-left: 4px solid transparent;
            border-right: 4px solid transparent;
            border-top: 9px solid #ff8c1a;
        }

        .snowman-scarf {
            position: absolute;
            top: 31px;
            left: 50%;
            transform: translateX(-50%);
            width: 44px;
            height: 8px;
            background: #d92638;
            border-radius: 4px;
            box-shadow: 0 0 6px rgba(217, 38, 56, 0.6);
        }

        .snowman-scarf::after {
            content: '';
            position: absolute;
            top: 4px;
            right: -2px;
            width: 8px;
            height: 20px;
            background: #d92638;
            border-radius: 4px;
            transform: rotate(8deg);
        }

        .snowman-button {
            position: absolute;
            left: 50%;
            transform: translateX(-50%);
            width: 5px;
            height: 5px;
            background: #333;
            border-radius: 50%;
        }
        .snowman-button.b1 { top: 48px; }
        .snowman-button.b2 { top: 62px; }

        .snowman-arm {
            position: absolute;
            top: 46px;
            width: 30px;
            height: 3px;
            background: #6b3a1a;
            border-radius: 2px;
        }
        .snowman-arm.left { left: -18px; transform: rotate(-25deg); }
        .snowman-arm.right { right: -18px; transform: rotate(25deg); }

        @keyframes sceneFloat {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-10px) rotate(1deg); }
        }

        /* ===== СОСУЛЬКИ ===== */
        .icicles {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100px;
            z-index: 10;
            pointer-events: none;
            overflow: hidden;
        }

        .icicle {
            position: absolute;
            top: 0;
            transform-origin: top center;
            animation: icicleSway 4s ease-in-out infinite;
        }

        .icicle-body {
            width: 100%;
            height: 100%;
            background: linear-gradient(
                to bottom,
                rgba(200, 240, 255, 0.95) 0%,
                rgba(160, 225, 255, 0.85) 30%,
                rgba(120, 205, 245, 0.7) 60%,
                rgba(200, 240, 255, 0.35) 85%,
                rgba(220, 250, 255, 0.15) 100%
            );
            clip-path: polygon(0% 0%, 100% 0%, 50% 100%);
            border-radius: 0 0 50% 50% / 0 0 20% 20%;
            position: relative;
            filter: drop-shadow(0 3px 6px rgba(150, 220, 255, 0.35));
        }

        .icicle-body::after {
            content: '';
            position: absolute;
            top: 5%;
            left: 30%;
            width: 18%;
            height: 55%;
            background: linear-gradient(to bottom, rgba(255, 255, 255, 0.75), rgba(255, 255, 255, 0.05));
            border-radius: 50%;
            transform: rotate(4deg);
            filter: blur(1px);
        }

        @keyframes icicleSway {
            0%, 100% { transform: rotate(-1.2deg); }
            50% { transform: rotate(1.2deg); }
        }

        /* ===== КОНТЕНТ ===== */
        .container {
            text-align: center;
            z-index: 5;
            padding: 110px 20px 40px;
            max-width: 800px;
            position: relative;
        }

        h1 {
            font-size: clamp(2rem, 6vw, 4rem);
            background: linear-gradient(45deg, #ffd700, #ff6b6b, #4ecdc4, #ffd700);
            background-size: 300% 300%;
            -webkit-background-clip: text;
            background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: gradientShift 3s ease infinite;
            margin-bottom: 10px;
            line-height: 1.2;
        }

        @keyframes gradientShift {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .subtitle {
            font-size: clamp(1rem, 2.5vw, 1.4rem);
            color: #a0c4ff;
            margin-bottom: 30px;
            letter-spacing: 2px;
            text-transform: uppercase;
        }

        .countdown {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin: 30px 0;
            flex-wrap: wrap;
        }

        .countdown-item {
            background: rgba(255, 255, 255, 0.08);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.15);
            border-radius: 16px;
            padding: 15px 20px;
            min-width: 80px;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .countdown-item:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(255, 215, 0, 0.3);
        }

        .countdown-number {
            font-size: clamp(1.8rem, 4vw, 2.5rem);
            font-weight: 700;
            color: #ffd700;
            display: block;
            line-height: 1;
        }

        .countdown-label {
            font-size: 0.75rem;
            color: #a0c4ff;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-top: 5px;
            display: block;
        }

        .tree {
            margin: 30px auto;
            position: relative;
            width: 120px;
            height: 200px;
            cursor: pointer;
        }

        .tree-layer {
            position: absolute;
            left: 50%;
            transform: translateX(-50%);
            width: 0;
            height: 0;
            border-left: 50px solid transparent;
            border-right: 50px solid transparent;
            border-bottom: 70px solid #1a8a1a;
            filter: drop-shadow(0 0 10px rgba(0, 255, 0, 0.2));
        }

        .tree-layer:nth-child(1) { top: 0; border-left-width: 35px; border-right-width: 35px; border-bottom-width: 60px; border-bottom-color: #2d9d2d; }
        .tree-layer:nth-child(2) { top: 40px; border-left-width: 50px; border-right-width: 50px; border-bottom-width: 70px; border-bottom-color: #228b22; }
        .tree-layer:nth-child(3) { top: 90px; border-left-width: 65px; border-right-width: 65px; border-bottom-width: 80px; border-bottom-color: #1a7a1a; }

        .tree-trunk {
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 20px;
            height: 25px;
            background: #8b4513;
            border-radius: 0 0 5px 5px;
        }

        .star {
            position: absolute;
            top: -15px;
            left: 50%;
            transform: translateX(-50%);
            font-size: 30px;
            animation: starPulse 1.5s ease-in-out infinite;
            z-index: 2;
        }

        @keyframes starPulse {
            0%, 100% { transform: translateX(-50%) scale(1); filter: drop-shadow(0 0 5px gold); }
            50% { transform: translateX(-50%) scale(1.2); filter: drop-shadow(0 0 15px gold); }
        }

        .ornament {
            position: absolute;
            width: 14px;
            height: 14px;
            border-radius: 50%;
            animation: ornamentGlow 2s ease-in-out infinite alternate;
        }

        .ornament:nth-child(5) { top: 55px; left: 35px; background: #ff4444; box-shadow: 0 0 10px #ff4444; animation-delay: 0s; }
        .ornament:nth-child(6) { top: 70px; right: 35px; background: #ffd700; box-shadow: 0 0 10px #ffd700; animation-delay: 0.5s; }
        .ornament:nth-child(7) { top: 110px; left: 25px; background: #44aaff; box-shadow: 0 0 10px #44aaff; animation-delay: 1s; }
        .ornament:nth-child(8) { top: 130px; right: 25px; background: #ff44ff; box-shadow: 0 0 10px #ff44ff; animation-delay: 0.3s; }
        .ornament:nth-child(9) { top: 95px; left: 50%; background: #ff4444; box-shadow: 0 0 10px #ff4444; animation-delay: 0.8s; }

        @keyframes ornamentGlow {
            0% { opacity: 0.6; transform: scale(0.9); }
            100% { opacity: 1; transform: scale(1.1); }
        }

        .message {
            background: rgba(255, 255, 255, 0.06);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.12);
            border-radius: 20px;
            padding: 30px;
            margin: 20px 0;
            font-size: clamp(1rem, 2vw, 1.2rem);
            line-height: 1.8;
            color: #e0e0ff;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }

        .message p { margin-bottom: 10px; }

        .message .highlight {
            color: #ffd700;
            font-weight: 600;
        }

        .btn {
            display: inline-block;
            margin: 10px 8px 0;
            padding: 15px 40px;
            font-size: 1.1rem;
            font-weight: 600;
            color: #0a0a2e;
            background: linear-gradient(45deg, #ffd700, #ffaa00);
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: transform 0.3s, box-shadow 0.3s;
            text-decoration: none;
            box-shadow: 0 5px 20px rgba(255, 215, 0, 0.4);
            letter-spacing: 1px;
        }

        .btn:hover {
            transform: translateY(-3px) scale(1.03);
            box-shadow: 0 10px 35px rgba(255, 215, 0, 0.6);
        }

        .btn:active {
            transform: translateY(0) scale(0.98);
        }

        .btn-gift {
            background: linear-gradient(45deg, #ff4d6d, #c9184a);
            color: white;
            box-shadow: 0 5px 20px rgba(255, 77, 109, 0.5);
            animation: giftPulse 2s ease-in-out infinite;
        }

        .btn-gift:hover {
            box-shadow: 0 10px 35px rgba(255, 77, 109, 0.8);
        }

        @keyframes giftPulse {
            0%, 100% { box-shadow: 0 5px 20px rgba(255, 77, 109, 0.5); }
            50% { box-shadow: 0 5px 35px rgba(255, 77, 109, 0.9); }
        }

        .gift-message {
            display: none;
            margin: 25px auto 0;
            max-width: 560px;
            padding: 25px 30px;
            background: rgba(255, 77, 109, 0.12);
            border: 1px solid rgba(255, 77, 109, 0.4);
            border-radius: 20px;
            backdrop-filter: blur(10px);
            font-size: clamp(1rem, 2vw, 1.15rem);
            line-height: 1.7;
            color: #ffe0e8;
            position: relative;
            overflow: hidden;
        }

        .gift-message.show {
            display: block;
            animation: giftReveal 0.8s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        @keyframes giftReveal {
            0% { opacity: 0; transform: scale(0.7) translateY(20px); }
            100% { opacity: 1; transform: scale(1) translateY(0); }
        }

        .gift-message .gift-emoji {
            font-size: 2.5rem;
            display: block;
            margin-bottom: 10px;
            animation: giftBounce 1s ease-in-out infinite;
        }

        @keyframes giftBounce {
            0%, 100% { transform: translateY(0) rotate(-5deg); }
            50% { transform: translateY(-10px) rotate(5deg); }
        }

        .gift-message strong {
            color: #ffd700;
        }

        .firework {
            position: fixed;
            pointer-events: none;
            width: 8px;
            height: 8px;
            border-radius: 50%;
            z-index: 100;
            animation: fireworkBurst 1.5s ease-out forwards;
        }

        @keyframes fireworkBurst {
            0% { transform: translate(0, 0) scale(1); opacity: 1; }
            100% { transform: translate(var(--tx), var(--ty)) scale(0); opacity: 0; }
        }

        @media (max-width: 900px) {
            .house { transform: scale(0.8); transform-origin: bottom left; }
            .bg-tree { transform: scale(0.8); transform-origin: bottom right; }
            .snowman { transform: translateX(-50%) scale(0.8); transform-origin: bottom center; }
        }

        @media (max-width: 600px) {
            .countdown-item { padding: 10px 14px; min-width: 60px; }
            .container { padding: 90px 15px 30px; }
            .tree { transform: scale(0.8); }
            .btn { padding: 13px 28px; font-size: 1rem; margin: 8px 5px 0; }
            .icicles { height: 75px; }
            .house { transform: scale(0.65); }
            .bg-tree { transform: scale(0.65); }
            .snowman { transform: translateX(-50%) scale(0.65); }
            .ground { height: 28vh; }
        }

        .fade-in {
            animation: fadeIn 1.5s ease-out;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

    <!-- ===== СНЕЖНАЯ ЗЕМЛЯ И СУГРОБЫ ===== -->
    <div class="ground">
        <div class="ground-base"></div>
        <div class="drift drift-1"></div>
        <div class="drift drift-2"></div>
        <div class="drift drift-3"></div>
        <div class="drift-small drift-s1"></div>
        <div class="drift-small drift-s2"></div>
        <div class="drift-small drift-s3"></div>
        <div class="snow-sparkle"></div>
        <div class="snow-sparkle"></div>
        <div class="snow-sparkle"></div>
        <div class="snow-sparkle"></div>
        <div class="snow-sparkle"></div>
        <div class="snow-sparkle"></div>
        <div class="snow-sparkle"></div>
        <div class="snow-sparkle"></div>
    </div>

    <!-- ===== ЖИВОЙ ФОН ===== -->
    <div class="winter-scene">
        <div class="house">
            <div class="house-chimney"></div>
            <div class="smoke"></div>
            <div class="smoke"></div>
            <div class="smoke"></div>
            <div class="house-roof"></div>
            <div class="house-body"></div>
            <div class="house-window left"></div>
            <div class="house-window right"></div>
        </div>

        <div class="bg-tree">
            <div class="bg-tree-star">⭐</div>
            <div class="bg-tree-layer"></div>
            <div class="bg-tree-layer"></div>
            <div class="bg-tree-layer"></div>
            <div class="bg-tree-ornament"></div>
            <div class="bg-tree-ornament"></div>
            <div class="bg-tree-ornament"></div>
            <div class="bg-tree-trunk"></div>
        </div>

        <div class="snowman">
            <div class="snowman-part snowman-head">
                <div class="snowman-eye left"></div>
                <div class="snowman-eye right"></div>
                <div class="snowman-nose"></div>
            </div>
            <div class="snowman-part snowman-body"></div>
            <div class="snowman-part snowman-bottom"></div>
            <div class="snowman-scarf"></div>
            <div class="snowman-button b1"></div>
            <div class="snowman-button b2"></div>
            <div class="snowman-arm left"></div>
            <div class="snowman-arm right"></div>
        </div>
    </div>

    <!-- ===== СОСУЛЬКИ ===== -->
    <div class="icicles" id="icicles"></div>

    <div class="container fade-in">
        <h1>С Новым годом, Ульяна! 🎄</h1>
        <p class="subtitle">✨ Пусть этот год будет волшебным ✨</p>

        <div class="countdown" id="countdown">
            <div class="countdown-item">
                <span class="countdown-number" id="days">00</span>
                <span class="countdown-label">дней</span>
            </div>
            <div class="countdown-item">
                <span class="countdown-number" id="hours">00</span>
                <span class="countdown-label">часов</span>
            </div>
            <div class="countdown-item">
                <span class="countdown-number" id="minutes">00</span>
                <span class="countdown-label">минут</span>
            </div>
            <div class="countdown-item">
                <span class="countdown-number" id="seconds">00</span>
                <span class="countdown-label">секунд</span>
            </div>
        </div>

        <div class="tree">
            <div class="star">⭐</div>
            <div class="tree-layer"></div>
            <div class="tree-layer"></div>
            <div class="tree-layer"></div>
            <div class="ornament"></div>
            <div class="ornament"></div>
            <div class="ornament"></div>
            <div class="ornament"></div>
            <div class="ornament"></div>
            <div class="tree-trunk"></div>
        </div>

        <div class="message">
            <p>Дорогая <span class="highlight">Ульяна</span>! 🎅</p>
            <p>В этот <span class="highlight">волшебный праздник</span> хочется пожелать тебе всего самого светлого и доброго. Пусть Новый год принесёт <span class="highlight">счастье, здоровье и удачу</span> в твой дом!</p>
            <p>Пусть сбываются мечты, а каждый день дарит <span class="highlight">радость и улыбки</span>. Береги себя и своих близких! 🎁</p>
        </div>

        <div>
            <button class="btn btn-gift" onclick="getGift()">🎁 Получить подарок</button>
        </div>

        <div class="gift-message" id="giftMessage">
            <span class="gift-emoji">🎁</span>
            <p>Ульяна, твой подарок уже упакован и перевязан бантиком! 🎀</p>
            <p>Он будет ждать тебя <strong>31 декабря</strong> — прямо <strong>под дверью</strong>. 🚪✨</p>
            <p>Не забудь заглянуть туда в новогоднюю ночь! 🎄</p>
        </div>
    </div>

    <script>
        function createIcicles() {
            const container = document.getElementById('icicles');
            const count = 26;

            for (let i = 0; i < count; i++) {
                const icicle = document.createElement('div');
                icicle.classList.add('icicle');

                const left = (i / (count - 1)) * 100 + (Math.random() * 3 - 1.5);
                icicle.style.left = left + '%';

                const width = Math.random() * 8 + 6;
                const height = Math.random() * 40 + 20;
                icicle.style.width = width + 'px';
                icicle.style.height = height + 'px';
                icicle.style.marginLeft = -(width / 2) + 'px';

                icicle.style.animationDuration = (Math.random() * 2 + 3) + 's';
                icicle.style.animationDelay = (Math.random() * 3) + 's';

                const body = document.createElement('div');
                body.classList.add('icicle-body');
                icicle.appendChild(body);

                container.appendChild(icicle);
            }
        }

        createIcicles();

        function createSnowflake() {
            const flake = document.createElement('div');
            flake.classList.add('snowflake');

            const size = Math.random() * 8 + 4;
            flake.style.width = size + 'px';
            flake.style.height = size + 'px';

            flake.style.left = Math.random() * 100 + 'vw';
            flake.style.opacity = Math.random() * 0.5 + 0.4;

            flake.style.animationDuration = (Math.random() * 10 + 12) + 's';
            flake.style.animationDelay = Math.random() * 10 + 's';

            document.body.appendChild(flake);

            setTimeout(() => {
                flake.remove();
            }, 30000);
        }

        setInterval(createSnowflake, 350);

        function updateCountdown() {
            const now = new Date();
            const currentYear = now.getFullYear();
            let newYearDate = new Date(currentYear + 1, 0, 1, 0, 0, 0);

            if (now.getMonth() === 0 && now.getDate() === 1 && (now.getHours() > 0 || now.getMinutes() > 0 || now.getSeconds() > 0)) {
                newYearDate = new Date(currentYear + 1, 0, 1, 0, 0, 0);
            }

            const diff = newYearDate - now;

            if (diff <= 0) {
                document.getElementById('days').textContent = '00';
                document.getElementById('hours').textContent = '00';
                document.getElementById('minutes').textContent = '00';
                document.getElementById('seconds').textContent = '00';
                return;
            }

            const days = Math.floor(diff / (1000 * 60 * 60 * 24));
            const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((diff % (1000 * 60)) / 1000);

            document.getElementById('days').textContent = String(days).padStart(2, '0');
            document.getElementById('hours').textContent = String(hours).padStart(2, '0');
            document.getElementById('minutes').textContent = String(minutes).padStart(2, '0');
            document.getElementById('seconds').textContent = String(seconds).padStart(2, '0');
        }

        updateCountdown();
        setInterval(updateCountdown, 1000);

        function launchFireworks() {
            const colors = ['#ff2d2d', '#ffd700', '#2dff2d', '#44aaff', '#ff44ff', '#ff8800', '#2dffff', '#ffffff'];

            for (let i = 0; i < 60; i++) {
                const particle = document.createElement('div');
                particle.classList.add('firework');
                const color = colors[Math.floor(Math.random() * colors.length)];
                particle.style.background = color;
                particle.style.boxShadow = `0 0 6px ${color}`;
                particle.style.left = '50vw';
                particle.style.top = '50vh';

                const angle = Math.random() * Math.PI * 2;
                const distance = Math.random() * 300 + 50;
                particle.style.setProperty('--tx', Math.cos(angle) * distance + 'px');
                particle.style.setProperty('--ty', Math.sin(angle) * distance + 'px');
                particle.style.animationDuration = (Math.random() * 1 + 0.8) + 's';
                particle.style.width = (Math.random() * 6 + 4) + 'px';
                particle.style.height = particle.style.width;

                document.body.appendChild(particle);
                setTimeout(() => particle.remove(), 2000);
            }

            for (let i = 0; i < 30; i++) {
                setTimeout(() => {
                    const particle = document.createElement('div');
                    particle.classList.add('firework');
                    const color = colors[Math.floor(Math.random() * colors.length)];
                    particle.style.background = color;
                    particle.style.boxShadow = `0 0 6px ${color}`;
                    particle.style.left = (Math.random() * 60 + 20) + 'vw';
                    particle.style.top = (Math.random() * 40 + 10) + 'vh';

                    const angle = Math.random() * Math.PI * 2;
                    const distance = Math.random() * 150 + 30;
                    particle.style.setProperty('--tx', Math.cos(angle) * distance + 'px');
                    particle.style.setProperty('--ty', Math.sin(angle) * distance + 'px');
                    particle.style.animationDuration = (Math.random() * 0.8 + 0.6) + 's';

                    document.body.appendChild(particle);
                    setTimeout(() => particle.remove(), 1500);
                }, Math.random() * 500);
            }
        }

        function getGift() {
            const giftMessage = document.getElementById('giftMessage');
            giftMessage.classList.add('show');

            setTimeout(() => {
                giftMessage.scrollIntoView({ behavior: 'smooth', block: 'center' });
            }, 100);

            launchFireworks();
        }

        setTimeout(launchFireworks, 1500);

        document.querySelector('.tree').addEventListener('click', function() {
            launchFireworks();
        });
    </script>
</body>
</html>
