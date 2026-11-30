if ($products) {
    echo '<div class="products-grid">'; // Открываем сетку
    foreach ($products as $row) {
        echo '<div class="product-card">'; // Карточка товара
        
        // Вывод картинки
        if (!empty($row['image'])) {
            echo '<img src="' . htmlspecialchars($row['image']) . '" alt="..." style="width: 100%; height: 180px; object-fit: contain; margin-bottom: 15px;">';
        } else {
            echo '<div class="product-image-placeholder">Фото товара</div>';
        }
        
        // Название, цена и кнопка
        echo '<h3 style="font-size: 16px; margin: 10px 0;">' . htmlspecialchars($row['name']) . '</h3>';
        echo '<div class="price" style="color: #2c3e50; font-weight: bold; margin-bottom: 15px;">' . htmlspecialchars($row['price']) . ' руб.</div>';
        echo '<a href="product.php?id=' . $row['id'] . '" class="btn" style="width: 100%; box-sizing: border-box;">Подробнее</a>';
        
        echo '</div>'; // Закрываем карточку
    }
    echo '</div>'; // Закрываем сетку
} else {
    echo "<p>В этой категории товаров нет.</p>";
}
