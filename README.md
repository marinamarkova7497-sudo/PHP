<body>
    <!-- ВЕРХНЯЯ ТЕМНАЯ ПАНЕЛЬ (как на макете) -->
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

    <!-- НИЖНЯЯ БЕЛАЯ ПАНЕЛЬ С ЛОГОТИПОМ -->
    <header class="menu" style="justify-content: space-between; padding: 15px 5%;">
        <div>
            <a href="index.php" class="logo" style="font-size: 28px;">VISAGE</a>
        </div>
        <div class="menu-links">
            <a href="index.php">Главная</a>
            <a href="catalog.php">Каталог</a>
            <a href="sales.php">Акции</a>
            <a href="contacts.php">Контакты</a>
        </div>
    </header>

    <main class="container">
