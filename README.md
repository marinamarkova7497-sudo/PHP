foreach ($products as $row) {
    echo '<div class="product-card">';
    
    // Проверяем, есть ли картинка в БД (чтобы не было ошибки, если поле пустое)
    if (!empty($row['image'])) {
        echo '<img src="' . htmlspecialchars($row['image']) . '" alt="' . htmlspecialchars($row['name']) . '" style="width: 100%; height: 200px; object-fit: cover; border-radius: 10px; margin-bottom: 15px;">';
    } else {
        // Если фото нет, показываем заглушку
        echo '<img src="https://via.placeholder.com/200x200?text=Нет+фото" alt="Нет фото" style="width: 100%; height: 200px; object-fit: cover; border-radius: 10px; margin-bottom: 15px;">';
    }
    
    echo '<h3>' . htmlspecialchars($row['name']) . '</h3>';
    echo '<div class="price">' . htmlspecialchars($row['price']) . ' руб.</div>';
    echo '<a href="product.php?id=' . $row['id'] . '" class="btn">Подробнее</a>';
    echo '</div>';
}



if (!empty($product['image'])) {
    echo '<img src="' . htmlspecialchars($product['image']) . '" style="max-width: 100%; max-height: 400px; border-radius: 15px; margin-bottom: 20px;">';
}
