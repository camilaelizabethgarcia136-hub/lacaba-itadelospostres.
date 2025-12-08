<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>La Cabañita de los Postres | Dulce Encanto Navideño</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Cursive', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        html {
            scroll-behavior: smooth;
        }
        
        body {
            background: linear-gradient(135deg, #fff5f7 0%, #ffe8f0 50%, #fff0f8 100%);
            color: #7c2d7c;
            line-height: 1.6;
            overflow-x: hidden;
            max-width: 100%;
            position: relative;
        }
        
        .christmas-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -2;
            background: 
                radial-gradient(circle at 20% 80%, rgba(255, 182, 193, 0.1) 0%, transparent 50%),
                radial-gradient(circle at 80% 20%, rgba(200, 107, 250, 0.1) 0%, transparent 50%),
                radial-gradient(circle at 40% 40%, rgba(255, 107, 156, 0.05) 0%, transparent 50%);
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        
        .cabaña-top-section {
            background: linear-gradient(135deg, #ff3366, #ff6699);
            padding: 10px 0;
            text-align: center;
            width: 100%;
            border-bottom: 2px dashed #ffd700;
            position: relative;
            overflow: hidden;
        }
        
        .cabaña-top-logo {
            max-width: 400px;
            margin: 0 auto;
            padding: 5px;
        }
        
        .cabaña-top-logo img {
            width: 100%;
            height: auto;
            max-height: 150px;
            object-fit: contain;
        }
        
        .cobaej-corner {
            position: absolute;
            top: 15px;
            left: 20px;
            z-index: 101;
            max-width: 150px;
        }
        
        .cobaej-corner img {
            width: 100%;
            height: auto;
            max-height: 80px;
            object-fit: contain;
            filter: drop-shadow(2px 2px 4px rgba(0,0,0,0.3));
        }
        
        .cobaej-corner-name {
            color: white;
            font-weight: bold;
            font-size: 1rem;
            text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.3);
            text-align: center;
            margin-top: 5px;
            letter-spacing: 0.5px;
        }
        
        .snowflakes {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: -1;
        }
        
        .snowflake {
            position: absolute;
            background: white;
            border-radius: 50%;
            opacity: 0.8;
            animation: fall linear infinite;
        }
        
        @keyframes fall {
            to {
                transform: translateY(100vh) rotate(360deg);
            }
        }
        
        .christmas-lights {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 10px;
            z-index: 999;
            pointer-events: none;
        }
        
        .light {
            position: absolute;
            width: 15px;
            height: 15px;
            border-radius: 50%;
            animation: twinkle 1.5s infinite alternate;
        }
        
        @keyframes twinkle {
            0%, 100% { opacity: 0.3; transform: scale(0.8); }
            50% { opacity: 1; transform: scale(1.2); }
        }
        
        header {
            background: linear-gradient(135deg, #ff6b9c, #c86bfa, #ff9ec0);
            padding: 10px 0;
            box-shadow: 0 4px 25px rgba(200, 107, 250, 0.4);
            position: sticky;
            top: 0;
            z-index: 100;
            width: 100%;
            border-bottom: 3px solid #ffd700;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }
        
        .logo {
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 10px 0;
            width: 100%;
            position: relative;
        }
        
        .logo h1 {
            font-size: clamp(1.5rem, 4vw, 2rem);
            color: white;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
            text-align: center;
            background: linear-gradient(45deg, #fff, #ffd700);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-weight: bold;
            padding: 0 10px;
        }
        
        .cabin-container {
            position: relative;
            display: inline-block;
            margin-right: 10px;
        }
        
        .cabin {
            font-size: clamp(2rem, 5vw, 2.8rem);
            color: #8B4513;
            position: relative;
            z-index: 2;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
        }
        
        .candy {
            position: absolute;
            font-size: clamp(1rem, 3vw, 1.4rem);
            z-index: 1;
            animation: float 3s infinite ease-in-out;
        }
        
        .candy:nth-child(2) { top: -8px; left: -5px; animation-delay: 0.2s; color: #FF6B9C; }
        .candy:nth-child(3) { top: -5px; right: -8px; animation-delay: 0.4s; color: #C86BFA; }
        .candy:nth-child(4) { bottom: -5px; left: -8px; animation-delay: 0.6s; color: #FFD700; }
        .candy:nth-child(5) { bottom: -8px; right: -5px; animation-delay: 0.8s; color: #FF9EC0; }
        
        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-10px) rotate(10deg); }
        }
        
        nav {
            width: 100%;
            margin-top: 15px;
        }
        
        nav ul {
            display: flex;
            list-style: none;
            justify-content: center;
            flex-wrap: wrap;
            gap: 10px;
            padding: 0 10px;
        }
        
        nav ul li {
            flex: 1;
            min-width: 120px;
            text-align: center;
        }
        
        nav ul li a {
            text-decoration: none;
            color: white;
            font-weight: 700;
            transition: all 0.3s;
            padding: 10px 15px;
            border-radius: 25px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            white-space: nowrap;
            cursor: pointer;
            background: rgba(255, 255, 255, 0.15);
            border: 2px solid rgba(255, 255, 255, 0.3);
            font-size: clamp(0.9rem, 2.5vw, 1.1rem);
        }
        
        nav ul li a:hover {
            background: rgba(255, 255, 255, 0.3);
            transform: translateY(-3px) scale(1.05);
            box-shadow: 0 5px 15px rgba(255, 255, 255, 0.2);
        }
        
        .nav-icon {
            font-size: clamp(1rem, 3vw, 1.3rem);
        }
        
        .whatsapp-buttons {
            position: fixed;
            bottom: 20px;
            right: 20px;
            display: flex;
            flex-direction: column;
            gap: 10px;
            z-index: 100;
        }
        
        .whatsapp-float {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, #25D366, #128C7E);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            box-shadow: 0 8px 25px rgba(37, 211, 102, 0.6);
            transition: all 0.3s;
            animation: pulse 2s infinite, bounce 3s infinite;
            text-decoration: none;
            position: relative;
            border: 3px solid white;
        }
        
        .whatsapp-float.whatsapp-2 {
            background: linear-gradient(135deg, #128C7E, #075E54);
        }
        
        .whatsapp-float:hover {
            transform: scale(1.15) rotate(10deg);
            box-shadow: 0 10px 30px rgba(37, 211, 102, 0.8);
        }
        
        .whatsapp-float.whatsapp-2:hover {
            box-shadow: 0 10px 30px rgba(18, 140, 126, 0.8);
        }
        
        .whatsapp-tooltip {
            position: absolute;
            right: 70px;
            background: white;
            color: #333;
            padding: 8px 12px;
            border-radius: 10px;
            font-size: 0.9rem;
            white-space: nowrap;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
            opacity: 0;
            transition: opacity 0.3s;
            pointer-events: none;
            border-left: 4px solid #25D366;
            display: none;
        }
        
        .whatsapp-float:hover .whatsapp-tooltip {
            opacity: 1;
        }
        
        @keyframes pulse {
            0% { box-shadow: 0 0 0 0 rgba(37, 211, 102, 0.7); }
            70% { box-shadow: 0 0 0 15px rgba(37, 211, 102, 0); }
            100% { box-shadow: 0 0 0 0 rgba(37, 211, 102, 0); }
        }
        
        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-8px); }
        }
        
        .main-content {
            padding: 20px 0;
        }
        
        .products-section {
            margin-bottom: 40px;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 25px;
            font-size: clamp(1.6rem, 4vw, 2.2rem);
            color: #c86bfa;
            position: relative;
            padding-bottom: 12px;
            font-weight: bold;
            text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.1);
        }
        
        .section-title::after {
            content: "";
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background: linear-gradient(to right, #ff6b9c, #ffd700, #c86bfa);
            border-radius: 2px;
        }
        
        .section-title::before {
            content: "🎁";
            position: absolute;
            left: 5%;
            top: 50%;
            transform: translateY(-50%);
            font-size: 1.5rem;
        }
        
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            padding: 0 10px;
        }
        
        .product-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 8px 20px rgba(200, 107, 250, 0.2);
            transition: all 0.4s;
            position: relative;
            cursor: pointer;
            border: 2px solid transparent;
        }
        
        .product-card:hover {
            transform: translateY(-8px) scale(1.02);
            box-shadow: 0 15px 30px rgba(200, 107, 250, 0.3);
            border-color: #ff6b9c;
        }
        
        .product-card::before {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 5px;
            background: linear-gradient(to right, #ff6b9c, #ffd700, #c86bfa);
        }
        
        .product-card::after {
            content: "✨";
            position: absolute;
            top: 8px;
            right: 8px;
            font-size: 1.3rem;
            opacity: 0;
            transition: opacity 0.3s;
        }
        
        .product-card:hover::after {
            opacity: 1;
        }
        
        .product-img {
            height: 180px;
            background: linear-gradient(135deg, #fff0f8, #f8f0ff);
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
        }
        
        .product-img img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }
        
        .product-card:hover .product-img img {
            transform: scale(1.05);
        }
        
        .product-img .icon-fallback {
            font-size: 3rem;
            color: #c86bfa;
        }
        
        .product-img::before {
            content: "";
            position: absolute;
            width: 100%;
            height: 100%;
            background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="100" height="100" viewBox="0 0 100 100"><path d="M20,20 Q40,5 60,20 T100,20" stroke="%23ff9ec0" fill="none" stroke-width="1" opacity="0.3"/></svg>');
            opacity: 0.3;
            z-index: 1;
        }
        
        .product-info {
            padding: 20px;
            padding-bottom: 25px;
        }
        
        .product-info h3 {
            margin-bottom: 15px;
            color: #c86bfa;
            font-size: clamp(1.2rem, 3vw, 1.5rem);
            font-weight: bold;
            text-align: center;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            line-height: 1.3;
        }
        
        .price {
            font-weight: bold;
            color: #ff3366;
            font-size: clamp(1.2rem, 3vw, 1.4rem);
            display: block;
            text-align: center;
            background: linear-gradient(45deg, #ffeff7, #fff);
            padding: 10px 12px;
            border-radius: 8px;
            border: 2px solid #ffd6ec;
            margin-top: 8px;
        }
        
        .about-section {
            background: linear-gradient(135deg, #fff8fb, #f8f4ff);
            padding: 30px 20px;
            border-radius: 20px;
            margin: 40px 0;
            position: relative;
            overflow: hidden;
            border: 3px dashed #ff9ec0;
            box-shadow: 0 10px 25px rgba(255, 107, 156, 0.15);
        }
        
        .about-section::before {
            content: "🎅";
            position: absolute;
            top: 15px;
            left: 15px;
            font-size: 2.5rem;
            opacity: 0.2;
            animation: swing 3s infinite ease-in-out;
        }
        
        .about-section::after {
            content: "🦌";
            position: absolute;
            bottom: 15px;
            right: 15px;
            font-size: 2.5rem;
            opacity: 0.2;
            animation: swing 3s infinite ease-in-out reverse;
        }
        
        .about-content {
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            position: relative;
            z-index: 1;
        }
        
        .about-text h2 {
            margin-bottom: 20px;
            color: #c86bfa;
            font-size: clamp(1.6rem, 4vw, 2.2rem);
            font-weight: bold;
        }
        
        .about-text p {
            margin-bottom: 15px;
            color: #7c2d7c;
            line-height: 1.6;
            font-size: clamp(1rem, 2.5vw, 1.1rem);
            max-width: 800px;
            padding: 0 10px;
        }
        
        .team-members {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
            gap: 20px;
            margin: 25px 0;
            width: 100%;
            max-width: 500px;
        }
        
        .team-member {
            text-align: center;
            cursor: pointer;
            transition: all 0.3s;
            padding: 15px;
            border-radius: 15px;
            background: white;
            box-shadow: 0 5px 15px rgba(200, 107, 250, 0.15);
            border: 2px solid transparent;
        }
        
        .team-member:hover {
            transform: translateY(-5px) scale(1.03);
            border-color: #ff6b9c;
            box-shadow: 0 10px 20px rgba(255, 107, 156, 0.25);
        }
        
        .member-icon {
            font-size: 2.5rem;
            color: #ff6b9c;
            margin-bottom: 10px;
            display: block;
        }
        
        .member-name {
            font-weight: bold;
            color: #c86bfa;
            font-size: 1.1rem;
            margin-bottom: 5px;
        }
        
        .member-role {
            color: #8a4f8a;
            font-size: 0.85rem;
            font-weight: 500;
            background: #fff5f7;
            padding: 3px 8px;
            border-radius: 12px;
            display: inline-block;
        }
        
        .contact-section {
            background: linear-gradient(135deg, #f8f4ff, #fff8fb);
            padding: 30px 20px;
            border-radius: 20px;
            margin: 40px 0;
            border: 3px solid #c86bfa;
            box-shadow: 0 10px 25px rgba(200, 107, 250, 0.2);
        }
        
        .contact-info {
            background: white;
            padding: 25px;
            border-radius: 15px;
            box-shadow: 0 8px 20px rgba(200, 107, 250, 0.15);
            max-width: 550px;
            margin: 0 auto;
            border: 2px solid #ffd6ec;
        }
        
        .contact-item {
            display: flex;
            align-items: flex-start;
            gap: 15px;
            margin-bottom: 20px;
            padding-bottom: 20px;
            border-bottom: 2px dashed #f0d6ff;
        }
        
        .contact-item:last-child {
            border-bottom: none;
        }
        
        .contact-icon {
            width: 45px;
            height: 45px;
            background: linear-gradient(135deg, #ff6b9c, #c86bfa);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.3rem;
            flex-shrink: 0;
            box-shadow: 0 4px 10px rgba(255, 107, 156, 0.3);
        }
        
        .contact-details {
            flex: 1;
        }
        
        .contact-details h4 {
            color: #c86bfa;
            margin-bottom: 8px;
            font-size: 1.2rem;
            font-weight: bold;
        }
        
        .phone-numbers {
            display: flex;
            flex-direction: column;
            gap: 10px;
            margin-top: 12px;
        }
        
        .phone-number {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: rgba(255, 158, 192, 0.1);
            padding: 12px 15px;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s;
            border: 1px solid transparent;
        }
        
        .phone-number:hover {
            background: rgba(255, 158, 192, 0.2);
            transform: translateX(5px);
            border-color: #ff9ec0;
        }
        
        .phone-number span {
            font-weight: 600;
            color: #7c2d7c;
            font-size: 1rem;
        }
        
        .whatsapp-badge {
            background: linear-gradient(135deg, #25D366, #128C7E);
            color: white;
            padding: 5px 10px;
            border-radius: 15px;
            font-size: 0.85rem;
            display: flex;
            align-items: center;
            gap: 5px;
            font-weight: 600;
        }
        
        .whatsapp-options {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            margin-top: 25px;
            justify-content: center;
        }
        
        .whatsapp-btn {
            background: linear-gradient(135deg, #25D366, #128C7E);
            color: white;
            border: none;
            padding: 15px 25px;
            border-radius: 25px;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s;
            font-size: 1.1rem;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            min-width: 200px;
            flex: 1;
            max-width: 300px;
            box-shadow: 0 6px 20px rgba(37, 211, 102, 0.4);
            border: 2px solid white;
        }
        
        .whatsapp-btn.whatsapp-btn-2 {
            background: linear-gradient(135deg, #128C7E, #075E54);
        }
        
        .whatsapp-btn:hover {
            transform: translateY(-4px) scale(1.03);
            box-shadow: 0 8px 25px rgba(37, 211, 102, 0.6);
        }
        
        .whatsapp-btn.whatsapp-btn-2:hover {
            box-shadow: 0 8px 25px rgba(18, 140, 126, 0.6);
        }
        
        footer {
            background: linear-gradient(135deg, #c86bfa, #8a4f8a, #ff6b9c);
            color: white;
            padding: 40px 0 20px;
            margin-top: 50px;
            text-align: center;
            position: relative;
            border-top: 5px solid #ffd700;
        }
        
        footer::before {
            content: "🎄 🎅 🦌";
            position: absolute;
            top: -20px;
            left: 50%;
            transform: translateX(-50%);
            font-size: 1.8rem;
            background: #fff5f7;
            padding: 8px 20px;
            border-radius: 40px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
        }
        
        .footer-content {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 25px;
            margin-bottom: 25px;
        }
        
        .footer-column h3 {
            margin-bottom: 15px;
            color: #ffd6ec;
            font-size: 1.4rem;
            font-weight: bold;
        }
        
        .footer-column p {
            margin-bottom: 15px;
            max-width: 400px;
            font-size: 1rem;
            line-height: 1.5;
            padding: 0 15px;
        }
        
        .copyright {
            padding-top: 25px;
            border-top: 1px solid rgba(255, 255, 255, 0.3);
            color: #ffd6ec;
            font-size: 0.9rem;
            padding: 20px 15px 0;
        }
        
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.8);
            z-index: 1000;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }
        
        .modal-content {
            background: linear-gradient(135deg, #fff8fb, white);
            padding: 30px;
            border-radius: 20px;
            max-width: 500px;
            width: 100%;
            text-align: center;
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.4);
            animation: modalFadeIn 0.3s ease-out;
            border: 3px solid #ff6b9c;
            position: relative;
        }
        
        .modal-content::before {
            content: "🎅";
            position: absolute;
            top: -20px;
            left: -20px;
            font-size: 2.5rem;
            background: white;
            border-radius: 50%;
            padding: 8px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
        }
        
        @keyframes modalFadeIn {
            from {
                opacity: 0;
                transform: translateY(-20px) scale(0.95);
            }
            to {
                opacity: 1;
                transform: translateY(0) scale(1);
            }
        }
        
        .modal h3 {
            color: #c86bfa;
            margin-bottom: 15px;
            font-size: 1.6rem;
            font-weight: bold;
        }
        
        .modal p {
            margin-bottom: 20px;
            color: #7c2d7c;
            font-size: 1rem;
            line-height: 1.4;
        }
        
        .whatsapp-choice {
            margin: 20px 0;
        }
        
        .whatsapp-option {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 15px;
            margin-bottom: 10px;
            border: 2px solid #f0d6ff;
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.3s;
            background: white;
        }
        
        .whatsapp-option:hover {
            border-color: #25D366;
            background-color: rgba(37, 211, 102, 0.05);
            transform: translateX(3px);
        }
        
        .whatsapp-option.selected {
            border-color: #25D366;
            background-color: rgba(37, 211, 102, 0.1);
            transform: translateX(5px);
        }
        
        .whatsapp-option .number {
            font-weight: 700;
            color: #5a2d5a;
            font-size: 1.1rem;
        }
        
        .whatsapp-option .name {
            color: #888;
            font-size: 0.9rem;
        }
        
        .whatsapp-option .check {
            color: #25D366;
            font-size: 1.3rem;
            display: none;
        }
        
        .whatsapp-option.selected .check {
            display: block;
        }
        
        .modal-buttons {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-top: 20px;
        }
        
        .modal-btn {
            padding: 12px 25px;
            border-radius: 12px;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s;
            border: none;
            font-size: 1rem;
            width: 100%;
        }
        
        .modal-confirm {
            background: linear-gradient(135deg, #25D366, #128C7E);
            color: white;
        }
        
        .modal-cancel {
            background: linear-gradient(135deg, #ff9ec0, #ff6b9c);
            color: white;
        }
        
        .modal-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 15px rgba(0, 0, 0, 0.2);
        }
        
        @media (max-width: 992px) {
            .container {
                width: 95%;
                padding: 15px;
            }
            
            .cabaña-top-logo {
                max-width: 350px;
            }
            
            .cobaej-corner {
                max-width: 130px;
                top: 10px;
                left: 15px;
            }
            
            .cobaej-corner img {
                max-height: 70px;
            }
            
            .products-grid {
                grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
                gap: 18px;
            }
            
            .product-img {
                height: 160px;
            }
            
            .whatsapp-btn {
                min-width: 180px;
                padding: 14px 20px;
                font-size: 1rem;
            }
        }
        
        @media (max-width: 768px) {
            .cabaña-top-logo {
                max-width: 300px;
            }
            
            .cobaej-corner {
                max-width: 110px;
                top: 8px;
                left: 10px;
            }
            
            .cobaej-corner img {
                max-height: 60px;
            }
            
            .cobaej-corner-name {
                font-size: 0.9rem;
            }
            
            .logo h1 {
                font-size: 1.4rem;
            }
            
            .cabin {
                margin-right: 5px;
            }
            
            nav ul {
                gap: 8px;
            }
            
            nav ul li {
                min-width: 110px;
            }
            
            nav ul li a {
                padding: 8px 12px;
                font-size: 0.9rem;
            }
            
            .products-grid {
                grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
                gap: 15px;
            }
            
            .product-img {
                height: 150px;
            }
            
            .product-info {
                padding: 15px;
            }
            
            .product-info h3 {
                font-size: 1.1rem;
                min-height: 45px;
            }
            
            .team-members {
                grid-template-columns: repeat(auto-fit, minmax(130px, 1fr));
                gap: 15px;
            }
            
            .whatsapp-buttons {
                bottom: 15px;
                right: 15px;
            }
            
            .whatsapp-float {
                width: 55px;
                height: 55px;
                font-size: 1.6rem;
            }
            
            .whatsapp-tooltip {
                display: none;
            }
        }
        
        @media (max-width: 576px) {
            .cabaña-top-logo {
                max-width: 250px;
                padding: 0;
            }
            
            .cabaña-top-logo img {
                max-height: 120px;
            }
            
            .cobaej-corner {
                position: relative;
                top: 0;
                left: 0;
                max-width: 100px;
                margin: 10px auto;
                position: static;
                text-align: center;
            }
            
            .cobaej-corner-name {
                margin-top: 3px;
            }
            
            .logo {
                flex-direction: column;
                margin: 5px 0;
            }
            
            .cabin-container {
                margin-right: 0;
                margin-bottom: 5px;
            }
            
            .logo h1 {
                font-size: 1.3rem;
                padding: 0;
            }
            
            nav ul {
                flex-direction: column;
                gap: 8px;
            }
            
            nav ul li {
                width: 100%;
                min-width: auto;
            }
            
            nav ul li a {
                padding: 10px;
                justify-content: center;
            }
            
            .products-grid {
                grid-template-columns: 1fr;
                max-width: 300px;
                margin: 0 auto;
            }
            
            .product-card {
                max-width: 100%;
            }
            
            .section-title::before {
                left: 5%;
                font-size: 1.3rem;
            }
            
            .about-section,
            .contact-section {
                padding: 25px 15px;
                margin: 30px 0;
            }
            
            .contact-item {
                flex-direction: column;
                align-items: center;
                text-align: center;
                gap: 10px;
            }
            
            .contact-details h4 {
                font-size: 1.1rem;
            }
            
            .phone-number {
                flex-direction: column;
                gap: 8px;
                text-align: center;
            }
            
            .phone-number span {
                font-size: 0.95rem;
            }
            
            .whatsapp-options {
                flex-direction: column;
                align-items: center;
            }
            
            .whatsapp-btn {
                width: 100%;
                max-width: 280px;
            }
            
            .whatsapp-buttons {
                bottom: 10px;
                right: 10px;
                gap: 8px;
            }
            
            .whatsapp-float {
                width: 50px;
                height: 50px;
                font-size: 1.5rem;
            }
            
            footer::before {
                font-size: 1.5rem;
                padding: 6px 15px;
                top: -15px;
            }
            
            .modal-content {
                padding: 25px 20px;
            }
            
            .modal-content::before {
                top: -15px;
                left: -15px;
                font-size: 2rem;
            }
        }
        
        @media (max-width: 380px) {
            .cabaña-top-logo {
                max-width: 220px;
            }
            
            .logo h1 {
                font-size: 1.2rem;
            }
            
            .cabin {
                font-size: 1.8rem;
            }
            
            .candy {
                font-size: 0.9rem;
            }
            
            .section-title {
                font-size: 1.4rem;
            }
            
            .section-title::before {
                left: 3%;
                font-size: 1.2rem;
            }
            
            .product-img {
                height: 140px;
            }
            
            .product-info h3 {
                font-size: 1rem;
                min-height: 40px;
            }
            
            .price {
                font-size: 1.1rem;
                padding: 8px 10px;
            }
            
            .team-members {
                grid-template-columns: 1fr;
                max-width: 200px;
            }
            
            .whatsapp-btn {
                padding: 12px 15px;
                font-size: 0.95rem;
            }
            
            .footer-column h3 {
                font-size: 1.2rem;
            }
            
            .footer-column p {
                font-size: 0.9rem;
            }
        }
        
        @media (min-width: 1400px) {
            .container {
                max-width: 1300px;
            }
            
            .products-grid {
                grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
                gap: 30px;
            }
            
            .product-img {
                height: 220px;
            }
        }
        
        @media (max-height: 600px) and (orientation: landscape) {
            .cabaña-top-section {
                padding: 5px 0;
            }
            
            .cabaña-top-logo img {
                max-height: 100px;
            }
            
            .cobaej-corner {
                top: 5px;
                left: 5px;
                max-width: 90px;
            }
            
            .cobaej-corner img {
                max-height: 50px;
            }
            
            .main-content {
                padding: 15px 0;
            }
            
            .product-img {
                height: 120px;
            }
        }
    </style>
</head>
<body>
    <div class="christmas-bg"></div>
    
    <div class="snowflakes" id="snowflakes-container"></div>
    
    <div class="christmas-lights" id="lights-container"></div>
    
    <div class="cobaej-corner">
        <img src="Logo COBAEJ.PNG" alt="COBAEJ" onerror="this.style.display='none'; this.parentElement.innerHTML='<div style=\"color: white; font-size: 1.2rem; padding: 5px 0;\"><i class=\"fas fa-school\"></i><br><span style=\"font-size: 0.9rem;\">COBAEJ</span></div>';">
        <div class="cobaej-corner-name">COBAEJ</div>
    </div>
    
    <div class="cabaña-top-section">
        <div class="container">
            <div class="cabaña-top-logo">
                <img src="cabana.jpg" alt="La Cabañita de los Postres" onerror="this.style.display='none'; this.parentElement.innerHTML='<div style=\"color: white; font-size: 2rem; padding: 15px 0;\"><i class=\"fas fa-store\"></i><br><span style=\"font-size: 1.5rem;\">La Cabañita de los Postres</span></div>';">
            </div>
        </div>
    </div>
    
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <div class="cabin-container">
                        <div class="cabin">🏠</div>
                        <div class="candy">🍬</div>
                        <div class="candy">🍭</div>
                        <div class="candy">🍫</div>
                        <div class="candy">🧁</div>
                    </div>
                    <h1>La Cabañita de los Postres</h1>
                </div>
                <nav>
                    <ul>
                        <li><a onclick="showProducts()"><i class="fas fa-home nav-icon"></i> Inicio</a></li>
                        <li><a onclick="showAbout()"><i class="fas fa-users nav-icon"></i> Nosotros</a></li>
                        <li><a onclick="showContact()"><i class="fas fa-phone-alt nav-icon"></i> Contacto</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>
    
    <div class="whatsapp-buttons">
        <a href="https://wa.me/3881063756?text=Hola%20La%20Cabañita%20de%20los%20Postres,%20me%20interesa%20información%20sobre%20sus%20productos" target="_blank" class="whatsapp-float">
            <i class="fab fa-whatsapp"></i>
            <div class="whatsapp-tooltip">Pedir por WhatsApp 1</div>
        </a>
        <a href="https://wa.me/3221317515?text=Hola%20La%20Cabañita%20de%20los%20Postres,%20me%20interesa%20información%20sobre%20sus%20productos" target="_blank" class="whatsapp-float whatsapp-2">
            <i class="fab fa-whatsapp"></i>
            <div class="whatsapp-tooltip">Pedir por WhatsApp 2</div>
        </a>
    </div>

    <div class="container main-content" id="content-area">
        <div class="products-section" id="products-section">
            <h2 class="section-title">Nuestros Postres Destacados</h2>
            <div class="products-grid">
                <div class="product-card" onclick="orderProduct('Huesitos de Rompope (Bolsa con 5)', 25.00)">
                    <div class="product-img">
                        <img src="huesitos.jpg" alt="Huesitos de Rompope" onerror="this.style.display='none'; this.parentElement.innerHTML='<i class=\'fas fa-cookie-bite icon-fallback\'></i>';">
                    </div>
                    <div class="product-info">
                        <h3>Huesitos de Rompope</h3>
                        <span class="price">$25.00</span>
                    </div>
                </div>
                <div class="product-card" onclick="orderProduct('Pastel de Chocolate', 35.00)">
                    <div class="product-img">
                        <img src="choco.jpg" alt="Pastel de Chocolate" onerror="this.style.display='none'; this.parentElement.innerHTML='<i class=\'fas fa-birthday-cake icon-fallback\'></i>';">
                    </div>
                    <div class="product-info">
                        <h3>Pastel de Chocolate</h3>
                        <span class="price">$35.00</span>
                    </div>
                </div>
                <div class="product-card" onclick="orderProduct('Pastel de Vainilla', 35.00)">
                    <div class="product-img">
                        <img src="pastel.jpg" alt="Pastel de Vainilla" onerror="this.style.display='none'; this.parentElement.innerHTML='<i class=\'fas fa-birthday-cake icon-fallback\'></i>';">
                    </div>
                    <div class="product-info">
                        <h3>Pastel de Vainilla</h3>
                        <span class="price">$35.00</span>
                    </div>
                </div>
                <div class="product-card" onclick="orderProduct('Nuegaditos (Bolsa con 5)', 20.00)">
                    <div class="product-img">
                        <img src="Nuegados.jpg" alt="Nuegaditos" onerror="this.style.display='none'; this.parentElement.innerHTML='<i class=\'fas fa-candy-cane icon-fallback\'></i>';">
                    </div>
                    <div class="product-info">
                        <h3>Nuegaditos</h3>
                        <span class="price">$20.00</span>
                    </div>
                </div>
                <div class="product-card" onclick="orderProduct('Donas', 30.00)">
                    <div class="product-img">
                        <img src="donas.jpg" alt="Donas" onerror="this.style.display='none'; this.parentElement.innerHTML='<i class=\'fas fa-donate icon-fallback\'></i>';">
                    </div>
                    <div class="product-info">
                        <h3>Donas</h3>
                        <span class="price">$30.00</span>
                    </div>
                </div>
                <div class="product-card" onclick="orderProduct('Arroz de Leche', 20.00)">
                    <div class="product-img">
                        <img src="arroz.jpg" alt="Arroz de Leche" onerror="this.style.display='none'; this.parentElement.innerHTML='<i class=\'fas fa-mortar-pestle icon-fallback\'></i>';">
                    </div>
                    <div class="product-info">
                        <h3>Arroz de Leche</h3>
                        <span class="price">$20.00</span>
                    </div>
                </div>
                <div class="product-card" onclick="orderProduct('Buñuelos', 12.00)">
                    <div class="product-img">
                        <img src="buñuelos.jpg" alt="Buñuelos" onerror="this.style.display='none'; this.parentElement.innerHTML='<i class=\'fas fa-donut icon-fallback\'></i>';">
                    </div>
                    <div class="product-info">
                        <h3>Buñuelos</h3>
                        <span class="price">$12.00</span>
                    </div>
                </div>
            </div>
            
            <h2 class="section-title" style="margin-top: 50px;">Nuestras Gelatinas</h2>
            <div class="products-grid">
                <div class="product-card" onclick="orderProduct('Gelatina de Rompope', 25.00)">
                    <div class="product-img">
                        <img src="rompope.jpg" alt="Gelatina de Rompope" onerror="this.style.display='none'; this.parentElement.innerHTML='<i class=\'fas fa-wine-glass-alt icon-fallback\'></i>';">
                    </div>
                    <div class="product-info">
                        <h3>Gelatina de Rompope</h3>
                        <span class="price">$25.00</span>
                    </div>
                </div>
                <div class="product-card" onclick="orderProduct('Gelatina de Café', 25.00)">
                    <div class="product-img">
                        <img src="gela.jpg" alt="Gelatina de Café" onerror="this.style.display='none'; this.parentElement.innerHTML='<i class=\'fas fa-coffee icon-fallback\'></i>';">
                    </div>
                    <div class="product-info">
                        <h3>Gelatina de Café</h3>
                        <span class="price">$25.00</span>
                    </div>
                </div>
                <div class="product-card" onclick="orderProduct('Gelatina de Bombones', 25.00)">
                    <div class="product-img">
                        <img src="bombon.jpg" alt="Gelatina de Bombones" onerror="this.style.display='none'; this.parentElement.innerHTML='<i class=\'fas fa-candy icon-fallback\'></i>';">
                    </div>
                    <div class="product-info">
                        <h3>Gelatina de Bombones</h3>
                        <span class="price">$25.00</span>
                    </div>
                </div>
            </div>
            
            <div class="whatsapp-options" style="margin-top: 40px;">
                <button class="whatsapp-btn" onclick="orderWhatsAppSingle('3881063756')">
                    <i class="fab fa-whatsapp"></i> Pedir por WhatsApp 1
                </button>
                <button class="whatsapp-btn whatsapp-btn-2" onclick="orderWhatsAppSingle('3221317515')">
                    <i class="fab fa-whatsapp"></i> Pedir por WhatsApp 2
                </button>
            </div>
        </div>
        
        <div class="about-section" id="about-section" style="display: none;">
            <div class="about-content">
                <div class="about-text">
                    <h2>Sobre La Cabañita de los Postres</h2>
                    <p>Somos tres jóvenes de 17 años con una visión clara: revolucionar el mundo de los postres en Talpa de Allende. En "La Cabañita de los Postres", no solo seguimos recetas, las reinventamos con amor y creatividad.</p>
                    <p>Nuestro objetivo es claro: queremos que pruebes algo nuevo y especial, especialmente en esta temporada navideña. Nos obsesiona la calidad de cada ingrediente y nos emociona crear combinaciones únicas que despierten tus sentidos.</p>
                    <p>Somos <strong>Cami, Yuri y Cata</strong>. Más que socias, somos un equipo que cree en el poder de un buen postre para crear conexiones y momentos inolvidables, especialmente en estas fiestas.</p>
                    
                    <div class="team-members">
                        <div class="team-member" onclick="showTeamMember('Cami')">
                            <div class="member-icon">👩‍🍳</div>
                            <div class="member-name">Cami</div>
                            <div class="member-role">Repostera Creativa</div>
                            <p style="font-size: 0.75rem; color: #8a4f8a; margin-top: 8px;">Especialista en sabores navideños</p>
                        </div>
                        <div class="team-member" onclick="showTeamMember('Yuri')">
                            <div class="member-icon">📞</div>
                            <div class="member-name">Yuri</div>
                            <div class="member-role">Atención al Cliente</div>
                            <p style="font-size: 0.75rem; color: #8a4f8a; margin-top: 8px;">Tu contacto para pedidos navideños</p>
                        </div>
                        <div class="team-member" onclick="showTeamMember('Cata')">
                            <div class="member-icon">🎨</div>
                            <div class="member-name">Cata</div>
                            <div class="member-role">Decoradora</div>
                            <p style="font-size: 0.75rem; color: #8a4f8a; margin-top: 8px;">Crea magia navideña en cada postre</p>
                        </div>
                    </div>
                    
                    <div class="whatsapp-options">
                        <button class="whatsapp-btn" onclick="orderWhatsAppSingle('3881063756')">
                            <i class="fab fa-whatsapp"></i> Contactar por WhatsApp 1
                        </button>
                        <button class="whatsapp-btn whatsapp-btn-2" onclick="orderWhatsAppSingle('3221317515')">
                            <i class="fab fa-whatsapp"></i> Contactar por WhatsApp 2
                        </button>
                    </div>
                </div>
            </div>
        </div>
        
        <div class="contact-section" id="contact-section" style="display: none;">
            <div class="about-content">
                <div class="about-text">
                    <h2 class="section-title">Contacto</h2>
                    <p style="text-align: center; margin-bottom: 25px; font-size: 1.1rem;">Estamos ubicados en Talpa de Allende, Jalisco. ¡Contáctanos para endulzar tu Navidad!</p>
                    
                    <div class="contact-info">
                        <div class="contact-item">
                            <div class="contact-icon">
                                <i class="fas fa-map-marker-alt"></i>
                            </div>
                            <div class="contact-details">
                                <h4>Ubicación</h4>
                                <p>Talpa de Allende, Jalisco</p>
                                <p style="font-size: 0.85rem; color: #8a4f8a; margin-top: 5px;">¡Ven a visitarnos en esta temporada navideña!</p>
                            </div>
                        </div>
                        
                        <div class="contact-item">
                            <div class="contact-icon">
                                <i class="fas fa-phone"></i>
                            </div>
                            <div class="contact-details">
                                <h4>Teléfonos de Contacto</h4>
                                <div class="phone-numbers">
                                    <div class="phone-number" onclick="selectWhatsAppNumber('3881063756')">
                                        <span>388 106 3756</span>
                                        <div class="whatsapp-badge">
                                            <i class="fab fa-whatsapp"></i> WhatsApp 1
                                        </div>
                                    </div>
                                    <div class="phone-number" onclick="selectWhatsAppNumber('3221317515')">
                                        <span>322 131 7515</span>
                                        <div class="whatsapp-badge">
                                            <i class="fab fa-whatsapp"></i> WhatsApp 2
                                        </div>
                                    </div>
                                    <div class="phone-number" onclick="callOrMessage('3881069997')">
                                        <span>388 106 9997</span>
                                        <div class="whatsapp-badge" style="background: linear-gradient(135deg, #ff6b9c, #c86bfa);">
                                            <i class="fas fa-phone"></i> Llamar
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                        
                        <div class="contact-item">
                            <div class="contact-icon">
                                <i class="fas fa-clock"></i>
                            </div>
                            <div class="contact-details">
                                <h4>Horario de Atención Navideño</h4>
                                <p><strong>Jueves a Domingo</strong></p>
                                <p>8:00 am - 8:00 pm (Horario extendido por Navidad)</p>
                                <p style="font-size: 0.85rem; color: #ff3366; margin-top: 5px;">¡Horario especial durante diciembre!</p>
                            </div>
                        </div>
                    </div>
                    
                    <div class="whatsapp-options" style="margin-top: 25px;">
                        <button class="whatsapp-btn" onclick="orderWhatsAppSingle('3881063756')">
                            <i class="fab fa-whatsapp"></i> Contactar por WhatsApp 1
                        </button>
                        <button class="whatsapp-btn whatsapp-btn-2" onclick="orderWhatsAppSingle('3221317515')">
                            <i class="fab fa-whatsapp"></i> Contactar por WhatsApp 2
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>La Cabañita de los Postres</h3>
                    <p>Endulzando momentos especiales en Talpa de Allende. Repostería artesanal con estilo, sabor único y magia navideña. ¡Felices fiestas!</p>
                    <p style="font-size: 0.85rem; margin-top: 12px;">© 2023 La Cabañita de los Postres | ¡Feliz Navidad! 🎄</p>
                </div>
            </div>
            <div class="copyright">
                <p>Diseñado con <i class="fas fa-heart" style="color: #ff9ec0;"></i> para los amantes de lo dulce en esta Navidad</p>
            </div>
        </div>
    </footer>
    
    <div class="modal" id="orderModal">
        <div class="modal-content">
            <h3>Pedir por WhatsApp</h3>
            <p id="modalText">¿Deseas pedir <span id="productName"></span> por $<span id="productPrice"></span>?</p>
            <p>Selecciona el número de WhatsApp al que deseas enviar tu pedido navideño:</p>
            
            <div class="whatsapp-choice">
                <div class="whatsapp-option" onclick="selectNumber('3881063756')" id="option1">
                    <div>
                        <div class="number">388 106 3756</div>
                        <div class="name">WhatsApp 1 (Cami)</div>
                    </div>
                    <div class="check">✓</div>
                </div>
                <div class="whatsapp-option" onclick="selectNumber('3221317515')" id="option2">
                    <div>
                        <div class="number">322 131 7515</div>
                        <div class="name">WhatsApp 2 (Yuri)</div>
                    </div>
                    <div class="check">✓</div>
                </div>
            </div>
            
            <div class="modal-buttons">
                <button class="modal-btn modal-confirm" onclick="confirmOrder()">Enviar Pedido Navideño</button>
                <button class="modal-btn modal-cancel" onclick="closeModal()">Cancelar</button>
            </div>
        </div>
    </div>

    <script>
        let currentProduct = {
            name: '',
            price: 0
        };
        
        let selectedNumber = '3881063756';
        
        document.addEventListener('DOMContentLoaded', function() {
            const snowflakesContainer = document.getElementById('snowflakes-container');
            const lightsContainer = document.getElementById('lights-container');
            
            for (let i = 0; i < 50; i++) {
                const snowflake = document.createElement('div');
                snowflake.className = 'snowflake';
                const size = Math.random() * 5 + 3;
                snowflake.style.width = size + 'px';
                snowflake.style.height = size + 'px';
                snowflake.style.left = Math.random() * 100 + 'vw';
                snowflake.style.opacity = Math.random() * 0.5 + 0.3;
                snowflake.style.animationDuration = Math.random() * 10 + 10 + 's';
                snowflake.style.animationDelay = Math.random() * 5 + 's';
                snowflakesContainer.appendChild(snowflake);
            }
            
            const colors = ['#ff3366', '#ffd700', '#25D366', '#c86bfa', '#ff9ec0', '#ffffff'];
            for (let i = 0; i < 30; i++) {
                const light = document.createElement('div');
                light.className = 'light';
                light.style.left = (i * (100/30)) + '%';
                light.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                light.style.animationDelay = Math.random() * 2 + 's';
                light.style.animationDuration = Math.random() * 1 + 1 + 's';
                lightsContainer.appendChild(light);
            }
            
            showProducts();
            selectNumber('3881063756');
            
            window.addEventListener('resize', handleResize);
            handleResize();
        });
        
        function handleResize() {
            const cobaejCorner = document.querySelector('.cobaej-corner');
            
            if (window.innerWidth <= 576) {
                if (cobaejCorner && !cobaejCorner.classList.contains('mobile-adjusted')) {
                    cobaejCorner.style.position = 'static';
                    cobaejCorner.style.margin = '10px auto';
                    cobaejCorner.style.textAlign = 'center';
                    cobaejCorner.classList.add('mobile-adjusted');
                }
            } else {
                if (cobaejCorner && cobaejCorner.classList.contains('mobile-adjusted')) {
                    cobaejCorner.style.position = 'absolute';
                    cobaejCorner.style.margin = '0';
                    cobaejCorner.style.textAlign = 'left';
                    cobaejCorner.classList.remove('mobile-adjusted');
                }
            }
        }
        
        function showProducts() {
            document.getElementById('products-section').style.display = 'block';
            document.getElementById('about-section').style.display = 'none';
            document.getElementById('contact-section').style.display = 'none';
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }
        
        function showAbout() {
            document.getElementById('products-section').style.display = 'none';
            document.getElementById('about-section').style.display = 'block';
            document.getElementById('contact-section').style.display = 'none';
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }
        
        function showContact() {
            document.getElementById('products-section').style.display = 'none';
            document.getElementById('about-section').style.display = 'none';
            document.getElementById('contact-section').style.display = 'block';
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }
        
        function selectNumber(number) {
            selectedNumber = number;
            document.querySelectorAll('.whatsapp-option').forEach(option => {
                option.classList.remove('selected');
            });
            
            if (number === '3881063756') {
                document.getElementById('option1').classList.add('selected');
            } else {
                document.getElementById('option2').classList.add('selected');
            }
        }
        
        function orderProduct(name, price) {
            currentProduct.name = name;
            currentProduct.price = price;
            document.getElementById('productName').textContent = name;
            document.getElementById('productPrice').textContent = price.toFixed(2);
            document.getElementById('orderModal').style.display = 'flex';
            document.body.style.overflow = 'hidden';
        }
        
        function orderWhatsApp() {
            const message = encodeURIComponent('🎄 Hola La Cabañita de los Postres, me interesa información sobre sus productos navideños y realizar un pedido. ¡Feliz Navidad! 🎅');
            window.open(`https://wa.me/${selectedNumber}?text=${message}`, '_blank');
        }
        
        function orderWhatsAppSingle(number) {
            const message = encodeURIComponent('🎄 Hola La Cabañita de los Postres, me interesa información sobre sus productos navideños y realizar un pedido. ¡Feliz Navidad! 🎅');
            window.open(`https://wa.me/${number}?text=${message}`, '_blank');
        }
        
        function closeModal() {
            document.getElementById('orderModal').style.display = 'none';
            document.body.style.overflow = 'auto';
        }
        
        function confirmOrder() {
            const message = `🎄 Hola La Cabañita de los Postres, me interesa pedir: ${currentProduct.name} por $${currentProduct.price.toFixed(2)}. Por favor, necesito más información para realizar mi pedido navideño. ¡Felices fiestas! 🎅`;
            const encodedMessage = encodeURIComponent(message);
            const whatsappURL = `https://wa.me/${selectedNumber}?text=${encodedMessage}`;
            window.open(whatsappURL, '_blank');
            closeModal();
        }
        
        function selectWhatsAppNumber(number) {
            const message = encodeURIComponent('🎄 Hola La Cabañita de los Postres, me interesa información sobre sus productos navideños. ¡Feliz Navidad! 🎅');
            window.open(`https://wa.me/${number}?text=${message}`, '_blank');
        }
        
        function showTeamMember(name) {
            let message = '';
            switch(name) {
                case 'Cami':
                    message = '🎄 ¡Hola! Soy Cami, la repostera creativa del equipo. Me encanta experimentar con nuevos sabores navideños y crear combinaciones únicas para esta temporada especial. Siempre busco ingredientes de la más alta calidad para nuestros postres. Cada receta es hecha con mucho amor y dedicación, especialmente en Navidad.';
                    break;
                case 'Yuri':
                    message = '🎅 ¡Hola! Soy Yuri, ahora encargada de atención al cliente. Me aseguro de que cada experiencia sea dulce y memorable, especialmente en esta época navideña. Siempre estoy lista para ayudarte con tu pedido y responder cualquier pregunta que tengas sobre nuestros productos festivos.';
                    break;
                case 'Cata':
                    message = '✨ ¡Hola! Soy Cata, ahora la decoradora del equipo. Cada postre es una obra de arte navideña en mis manos. Mi atención al detalle hace que nuestros productos sean visualmente irresistibles para las fiestas. Creo que la presentación es tan importante como el sabor, especialmente en Navidad.';
                    break;
            }
            alert(`${message}\n\n¡Contáctanos para endulzar tu Navidad! 🎁`);
        }
        
        function callOrMessage(phone) {
            if (confirm(`🎄 ¿Deseas contactar al número ${phone}?\n\nElige "Aceptar" para llamar o "Cancelar" para enviar mensaje navideño por WhatsApp.`)) {
                window.location.href = `tel:${phone}`;
            } else {
                const message = encodeURIComponent('🎄 Hola La Cabañita de los Postres, me gustaría obtener más información sobre sus productos navideños. ¡Feliz Navidad! 🎅');
                window.open(`https://wa.me/${phone}?text=${message}`, '_blank');
            }
        }
        
        document.getElementById('orderModal').addEventListener('click', function(e) {
            if (e.target === this) {
                closeModal();
            }
        });
        
        document.addEventListener('keydown', function(e) {
            if (e.key === 'Escape' && document.getElementById('orderModal').style.display === 'flex') {
                closeModal();
            }
        });
    </script>
</body>
</html>
