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
