<?php
// get_products.php
require_once 'config.php';

$database = new Database();
$db = $database->getConnection();

$category_id = isset($_GET['category_id']) ? intval($_GET['category_id']) : 0;

if ($category_id > 0) {
    // Ищем по категории
    $query = "SELECT * FROM products WHERE category_id = :cat_id";
    $stmt = $db->prepare($query);
    $stmt->bindParam(':cat_id', $category_id);
} else {
    // Выводим все товары
    $query = "SELECT * FROM products";
    $stmt = $db->prepare($query);
}

$stmt->execute();
$products = $stmt->fetchAll(PDO::FETCH_ASSOC);

if ($products) {
    foreach ($products as $row) {
        
        // --- ВРЕМЕННАЯ ОТЛАДКА (покажет, что пришло из базы) ---
        echo "<p style='color:red; font-size: 14px; margin: 5px;'>Путь из БД: [" . $row['image'] . "]</p>";
        // --------------------------------------------------------

        echo '<div class="product-card">';
        
        // Вывод картинки
        if (!empty($row['image'])) {
            echo '<img src="' . htmlspecialchars($row['image']) . '" alt="' . htmlspecialchars($row['name']) . '" style="width: 100%; height: 200px; object-fit: cover; border-radius: 10px; margin-bottom: 15px;">';
        } else {
            // Заглушка, если картинки нет
            echo '<img src="https://via.placeholder.com/200x200?text=Нет+фото" alt="Нет фото" style="width: 100%; height: 200px; object-fit: cover; border-radius: 10px; margin-bottom: 15px;">';
        }
        
        echo '<h3>' . htmlspecialchars($row['name']) . '</h3>';
        echo '<div class="price">' . htmlspecialchars($row['price']) . ' руб.</div>';
        echo '<a href="product.php?id=' . $row['id'] . '" class="btn">Подробнее</a>';
        echo '</div>';
    }
} else {
    echo "<p>В этой категории товаров нет.</p>";
}
?>
