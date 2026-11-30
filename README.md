<?php
// header.php
if (session_status() === PHP_SESSION_NONE) {
    session_start();
}
?>
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>VISAGE — Интернет-магазин косметики</title>
    <!-- Подключаем красивый шрифт от Google -->
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-pink: #e83e8c; /* Основной яркий розовый */
            --light-pink: #fdf2f6;   /* Нежный фон */
            --dark-pink: #c92a71;    /* Темный розовый для наведения */
            --text-color: #4a4a4a;   /* Цвет текста */
            --white: #ffffff;
        }

        body { 
            font-family: 'Montserrat', sans-serif; 
            margin: 0; 
            padding: 0; 
            background-color: var(--light-pink); 
            color: var(--text-color); 
            display: flex;
            flex-direction: column;
            min-height: 100vh;
        }

        /* --- ВЕРХНЯЯ ТЕМНАЯ ПАНЕЛЬ --- */
        .top-bar {
            background-color: #2c2c2c;
            color: white;
            display: flex;
            justify-content: space-between;
            padding: 10px 5%;
            font-size: 13px;
            align-items: center;
        }
        .top-bar a { 
            color: #ccc; 
            text-decoration: none; 
            margin-left: 15px; 
            transition: color 0.3s;
        }
        .top-bar a:hover { color: var(--white); }

        /* --- НИЖНЯЯ БЕЛАЯ ПАНЕЛЬ (МЕНЮ) --- */
        .menu { 
            background: var(--white); 
            padding: 15px 5%; 
            box-shadow: 0 4px 15px rgba(232, 62, 140, 0.1);
            display: flex; 
            justify-content: space-between; 
            align-items: center; 
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .menu .logo {
            font-size: 28px;
            font-weight: 700;
            color: var(--primary-pink);
            text-transform: uppercase;
            letter-spacing: 2px;
            text-decoration: none;
        }

        .menu-links a { 
            color: var(--text-color); 
            text-decoration: none; 
            margin: 0 15px; 
            font-weight: 600; 
            font-size: 15px;
            transition: color 0.3s ease;
        }

        .menu-links a:hover { 
            color: var(--primary-pink); 
        }

        /* --- КОНТЕЙНЕР ДЛЯ КОНТЕНТА --- */
        .container { 
            width: 85%; 
            max-width: 1200px;
            margin: 40px auto; 
            flex: 1;
        }

        /* --- СЕТКА ДЛЯ ГЛАВНОЙ СТРАНИЦЫ (ДВЕ КОЛОНКИ) --- */
        .main-layout {
            display: flex;
            gap: 30px;
            margin-top: 20px;
        }

        .sidebar {
            width: 250px;
            flex-shrink: 0;
        }

        .content-area {
            flex-grow: 1;
        }

        /* --- СТИЛИ ДЛЯ САЙДБАРА (ЛЕВОЕ МЕНЮ) --- */
        .category-menu { 
            background: white; 
            border-radius: 10px; 
            padding: 15px; 
            margin-bottom: 20px; 
            box-shadow: 0 2px 5px rgba(0,0,0,0.05); 
        }
        .category-menu h3 { 
            margin-top: 0; 
            color: #7a9ebf; 
            font-size: 16px; 
            text-align: center; 
            margin-bottom: 15px;
        }
        .category-btn {
            display: block;
            background-color: #fdf2f6;
            color: var(--primary-pink);
            text-align: center;
            padding: 10px;
            margin-bottom: 10px;
            border-radius: 5px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s;
            border: 1px solid #fce4ec;
        }
        .category-btn:hover { 
            background-color: var(--primary-pink); 
            color: white;
        }

        .subscribe-box {
            background: #f4f9fc;
            padding: 20px;
            border-radius: 10px;
            text-align: center;
            margin-bottom: 20px;
        }
        .subscribe-box input { 
            width: 90%; 
            padding: 8px; 
            margin: 10px 0; 
            border: 1px solid #ccc; 
            border-radius: 5px; 
            font-family: 'Montserrat', sans-serif;
        }

        /* --- БАННЕР АКЦИИ --- */
        .promo-banner {
            background-color: #f2f8fc;
            border: 2px dashed #b0d4f1;
            color: #7a9ebf;
            text-align: center;
            padding: 60px 20px;
            border-radius: 10px;
            margin-bottom: 20px;
            font-size: 24px;
        }

        /* --- СЕТКА ТОВАРОВ --- */
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 20px;
        }

        .product-card { 
            background: var(--white); 
            border: none; 
            padding: 15px; 
            text-align: center; 
            border-radius: 10px; 
            box-shadow: 0 5px 20px rgba(0,0,0,0.04); 
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(232, 62, 140, 0.15);
        }

        .product-card h3 { 
            color: var(--primary-pink); 
            font-size: 16px; 
            margin-top: 10px; 
            margin-bottom: 10px;
            min-height: 40px;
        }

        .product-image-placeholder {
            background: #f4f9fc;
            height: 180px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #aaa;
            border-radius: 5px;
            margin-bottom: 10px;
        }

        /* --- КНОПКИ --- */
        .btn { 
            padding: 10px 20px; 
            background: var(--primary-pink); 
            color: var(--white); 
            border: none; 
            border-radius: 20px;
            cursor: pointer; 
            text-decoration: none; 
            display: inline-block; 
            font-weight: 600;
            font-size: 14px;
            transition: background 0.3s ease;
            box-shadow: 0 4px 10px rgba(232, 62, 140, 0.2);
            font-family: 'Montserrat', sans-serif;
        }

        .btn:hover { 
            background: var(--dark-pink); 
        }

        /* --- ПОЛЯ ВВОДА --- */
        input[type="text"], input[type="email"], input[type="password"] {
            width: 100%;
            padding: 12px;
            margin-top: 5px;
            border: 1px solid #ffd1e0;
            border-radius: 8px;
            box-sizing: border-box;
            font-family: 'Montserrat', sans-serif;
            transition: border-color 0.3s;
        }

        input[type="text"]:focus, input[type="email"]:focus, input[type="password"]:focus {
            outline: none;
            border-color: var(--primary-pink);
        }

        /* --- ЗАГОЛОВКИ --- */
        h1, h2 {
            color: var(--primary-pink);
            font-weight: 700;
        }
    </style>
</head>
<body>
    <!-- ВЕРХНЯЯ ТЕМНАЯ ПАНЕЛЬ -->
    <div class="top-bar">
        <div>
            <strong>Интернет-магазин VISAGE</strong>
        </div>
        <div>
            <a href="catalog.php">Товары</a>
            <a href="delivery.php">Доставка</a>
            <a href="cart.php">Корзина 🛒</a>
            <a href="about.php">О сервисе</a>
        </div>
        <div>
            <?php if(isset($_SESSION['user_id'])): ?>
                <a href="profile.php">Профиль (<?= htmlspecialchars($_SESSION['user_name']) ?>)</a>
                <a href="logout.php">Выход</a>
            <?php else: ?>
                <a href="login.php">Войти</a> / <a href="register.php">Регистрация</a>
            <?php endif; ?>
        </div>
    </div>

    <!-- НИЖНЯЯ БЕЛАЯ ПАНЕЛЬ С ЛОГОТИПОМ И МЕНЮ -->
    <header class="menu">
        <div>
            <a href="index.php" class="logo">VISAGE</a>
        </div>
        <div class="menu-links">
            <a href="index.php">Главная</a>
            <a href="catalog.php">Каталог</a>
            <a href="sales.php">Акции</a>
            <a href="contacts.php">Контакты</a>
        </div>
    </header>

    <!-- НАЧАЛО ОСНОВНОГО КОНТЕНТА -->
    <main class="container">
