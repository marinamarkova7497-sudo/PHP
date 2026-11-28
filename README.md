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
                    
                    // Картинка (проверяем, есть ли она, иначе заглушка)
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
