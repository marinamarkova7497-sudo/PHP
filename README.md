Индекс 
<?php
// index.php
require_once 'config.php';
include 'header.php';

$database = new Database();
$db = $database->getConnection();

// Получаем категории для левого меню
$cat_stmt = $db->prepare("SELECT * FROM categories");
$cat_stmt->execute();
$categories = $cat_stmt->fetchAll(PDO::FETCH_ASSOC);
?>

<div class="main-layout">
    
    <!-- ЛЕВАЯ КОЛОНКА (Сайдбар) -->
    <aside class="sidebar">
        
        <!-- Меню категорий -->
        <div class="category-menu">
            <h3>Категории</h3>
            <a href="catalog.php" class="category-btn">Все товары</a>
            <?php foreach ($categories as $cat): ?>
                <a href="catalog.php?category_id=<?= $cat['id'] ?>" class="category-btn">
                    <?= htmlspecialchars($cat['name']) ?>
                </a>
            <?php endforeach; ?>
        </div>

        <!-- Блок подписки -->
        <div class="subscribe-box">
            <h4 style="margin-top:0; color:#2c3e50;">Лучшие предложения</h4>
            <p style="font-size: 13px; color: #666;">Хотите узнавать о выгодных предложениях первыми? Подписывайтесь на уведомления!</p>
            <input type="email" placeholder="Ваш email">
            <button class="btn" style="width: 100%; border-radius: 5px;">Подписаться</button>
        </div>

    </aside>

    <!-- ПРАВАЯ КОЛОНКА (Контент) -->
    <div class="content-area">
        
        <!-- Баннер -->
        <div class="promo-banner">
            (Здесь будет ваша акция)
        </div>

        <h2>Популярные товары</h2>
        
        <div class="products-grid">
            <?php
            $query = "SELECT * FROM products LIMIT 8";
            $stmt = $db->prepare($query);
            $stmt->execute();
            $products = $stmt->fetchAll(PDO::FETCH_ASSOC);

            if ($products) {
                foreach ($products as $row) {
                    echo '<div class="product-card">';
                    
                    // Вывод картинки
                    if (!empty($row['image'])) {
                        echo '<img src="' . htmlspecialchars($row['image']) . '" alt="..." style="width: 100%; height: 180px; object-fit: contain; margin-bottom: 15px;">';
                    } else {
                        echo '<div class="product-image-placeholder">Фото товара</div>';
                    }
                    
                    echo '<h3 style="font-size: 16px; margin: 10px 0;">' . htmlspecialchars($row['name']) . '</h3>';
                    echo '<div class="price" style="color: #2c3e50; font-weight: bold; margin-bottom: 15px;">' . htmlspecialchars($row['price']) . ' руб.</div>';
                    echo '<a href="product.php?id=' . $row['id'] . '" class="btn" style="width: 100%; box-sizing: border-box;">В корзину / Подробнее</a>';
                    echo '</div>';
                }
            } else {
                echo "<p>Товаров пока нет.</p>";
            }
            ?>
        </div>
    </div>

</div> <!-- Конец main-layout -->

<?php include 'footer.php'; ?>
Контакт 
<?php
// contacts.php
require_once 'config.php';
include 'header.php';

$message = "";
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    // Здесь в реальном проекте код отправки письма на email
    $message = "<p style='color:green; background: #d4edda; padding: 10px; border-radius: 5px;'>Спасибо! Ваше сообщение отправлено. Мы свяжемся с вами в ближайшее время.</p>";
}
?>

<h1>Контакты</h1>
<div style="display: flex; gap: 20px; margin-top: 20px;">
    <div style="flex: 1;">
        <h3>Наш адрес и телефоны:</h3>
        <p><strong>📍 Адрес:</strong> г. Москва, ул. Красоты, д. 1 (ТЦ "Модный", 1 этаж)</p>
        <p><strong>📞 Телефон:</strong> +7 (999) 123-45-67</p>
        <p><strong>✉️ Email:</strong> info@visage-shop.ru</p>
        <p><strong>🕒 Режим работы:</strong> Ежедневно с 10:00 до 21:00</p>
    </div>

    <div style="flex: 1; background: white; padding: 20px; border-radius: 10px;">
        <h3>Форма обратной связи</h3>
        <?php echo $message; ?>
        <form method="POST" action="contacts.php">
            <p>Ваше имя:<br><input type="text" name="name" required></p>
            <p>Email:<br><input type="email" name="email" required></p>
            <p>Сообщение:<br><textarea name="message" rows="4" required style="width: 100%; border: 1px solid #ffd1e0; border-radius: 8px; padding: 10px;"></textarea></p>
            <button type="submit" class="btn">Отправить</button>
        </form>
    </div>
</div>

<?php include 'footer.php'; ?>
Склез
<?php
// sales.php
require_once 'config.php';
include 'header.php';
?>

<h1>Акции и скидки</h1>
<p>Следите за нашими специальными предложениями и экономьте на покупках!</p>

<div style="background: #ffebf0; border: 2px dashed #e83e8c; border-radius: 15px; padding: 25px; margin-top: 20px; text-align: center;">
    <h2 style="color: #e83e8c; margin-top: 0;">🎉 Скидка 15% на первый заказ!</h2>
    <p>Зарегистрируйтесь на нашем сайте и получите промокод на скидку 15% на любую покупку.</p>
    <a href="register.php" class="btn">Зарегистрироваться</a>
</div>

<div style="background: white; padding: 20px; border-radius: 10px; margin-top: 20px;">
    <h3>Постоянным клиентам:</h3>
    <p>При покупке от 5000 рублей мы дарим миниатюру популярного бренда косметики в подарок!</p>
</div>

<?php include 'footer.php'; ?>
Деливери
<?php
// delivery.php
require_once 'config.php';
include 'header.php';
?>

<h1>Доставка и оплата</h1>
<p>Мы стараемся сделать получение вашего заказа максимально быстрым и удобным.</p>

<div style="display: flex; gap: 20px; margin-top: 20px;">
    <div style="flex: 1; background: white; padding: 20px; border-radius: 10px;">
        <h3>🚚 Способы доставки</h3>
        <ul>
            <li><strong>Курьером по городу:</strong> 300 руб. (бесплатно при заказе от 3000 руб.). Доставка в день заказа или на следующий день.</li>
            <li><strong>Почтой России:</strong> от 250 руб. Срок доставки 3-7 дней в зависимости от региона.</li>
            <li><strong>Самовывоз:</strong> Бесплатно из нашего магазина по адресу: г. Москва, ул. Красоты, д. 1.</li>
        </ul>
    </div>

    <div style="flex: 1; background: white; padding: 20px; border-radius: 10px;">
        <h3>💳 Способы оплаты</h3>
        <ul>
            <li>Наличными при получении;</li>
            <li>Банковской картой курьеру или в магазине;</li>
            <li>Онлайн-оплата картой на сайте (Visa, MasterCard, МИР).</li>
        </ul>
    </div>
</div>

<?php include 'footer.php'; ?>
Абоут
<?php
// about.php
require_once 'config.php';
include 'header.php';
?>

<h1>О магазине VISAGE</h1>
<p>Добро пожаловать в наш интернет-магазин профессиональной косметики!</p>
<p>Мы работаем с 2020 года и предлагаем только оригинальную продукцию ведущих мировых брендов. Наши консультанты помогут подобрать идеальные средства для вашего типа кожи и цвета лица.</p>
<p>Наша миссия — сделать качественную косметику доступной для каждого, чтобы вы чувствовали себя уверенно и красиво каждый день.</p>

<div style="margin-top: 30px; padding: 20px; background: white; border-radius: 10px;">
    <h3>Наши преимущества:</h3>
    <ul>
        <li>100% оригинальная продукция;</li>
        <li>Быстрая доставка по всей стране;</li>
        <li>Профессиональные консультации визажистов;</li>
        <li>Регулярные акции и скидки.</li>
    </ul>
</div>

<?php include 'footer.php'; ?>
