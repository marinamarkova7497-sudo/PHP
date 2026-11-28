<div class="top-bar">
        <div>
            <strong>Интернет-магазин VISAGE</strong>
        </div>
        <div>
            <a href="#">Товары</a>
            <a href="#">Доставка</a>
            <a href="cart.php">Корзина 🛒</a>
            <a href="#">О сервисе</a>
        </div>
        <div>
            <?php if(isset($_SESSION['user_id'])): ?>
                <a href="profile.php">Профиль</a>
                <a href="logout.php">Выход</a>
            <?php else: ?>
                <a href="login.php">Войти / Регистрация</a>
            <?php endif; ?>
        </div>
    </div>

    <!-- Ниже идет ваш старый <div class="menu"> с логотипом и розовыми кнопками -->
