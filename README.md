<div>
            <?php if(isset($_SESSION['user_id'])): ?>
                <!-- Выводим имя как обычный текст (без ссылки) -->
                <span style="color: #fff; margin-right: 15px; font-weight: 600;">
                    Вы вошли как: <?= htmlspecialchars($_SESSION['user_name']) ?>
                </span>
                
                <a href="logout.php">Выход</a>
            <?php else: ?>
                <a href="login.php">Войти</a> / <a href="register.php">Регистрация</a>
            <?php endif; ?>
        </div>
