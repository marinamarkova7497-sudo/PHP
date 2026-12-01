<?php
// cart.php
require_once 'config.php';
include 'header.php';

$message = "";

// Удаление товара
if (isset($_GET['remove'])) {
    $remove_id = intval($_GET['remove']);
    unset($_SESSION['cart'][$remove_id]);
    header("Location: cart.php");
    exit;
}

// Добавление/Уменьшение количества (плюс/минус)
if (isset($_GET['action']) && isset($_GET['id'])) {
    $id = intval($_GET['id']);
    if ($_GET['action'] == 'plus') {
        $_SESSION['cart'][$id]++;
    } elseif ($_GET['action'] == 'minus' && $_SESSION['cart'][$id] > 1) {
        $_SESSION['cart'][$id]--;
    }
    header("Location: cart.php");
    exit;
}

// ОФОРМЛЕНИЕ ЗАКАЗА
if ($_SERVER["REQUEST_METHOD"] == "POST" && isset($_POST['checkout'])) {
    if (!isset($_SESSION['user_id'])) {
        $message = "<p style='color:red;'>Для оформления заказа нужно <a href='login.php'>войти</a>.</p>";
    } elseif (!empty($_SESSION['cart'])) {
        $database = new Database();
        $db = $database->getConnection();
        
        try {
            $db->beginTransaction();
            
            // 1. Считаем общую сумму
            $total_amount = 0;
            foreach ($_SESSION['cart'] as $id => $qty) {
                $stmt = $db->prepare("SELECT price FROM products WHERE id = :id");
                $stmt->execute([':id' => $id]);
                $price = $stmt->fetchColumn();
                $total_amount += ($price * $qty);
            }

            // 2. Создаем заказ (используем колонку total_amount!)
            $query = "INSERT INTO orders (user_id, total_amount, status, created_at) VALUES (:user_id, :total, 'В обработке', NOW())";
            $stmt = $db->prepare($query);
            $stmt->execute([':user_id' => $_SESSION['user_id'], ':total' => $total_amount]);
            
            $order_id = $db->lastInsertId();
            
            // 3. Переносим товары в order_items
            foreach ($_SESSION['cart'] as $prod_id => $qty) {
                $stmt = $db->prepare("SELECT price FROM products WHERE id = :id");
                $stmt->execute([':id' => $prod_id]);
                $price = $stmt->fetchColumn();
                
                $query_item = "INSERT INTO order_items (order_id, product_id, quantity, price) VALUES (:order_id, :prod_id, :qty, :price)";
                $stmt_item = $db->prepare($query_item);
                $stmt_item->execute([
                    ':order_id' => $order_id,
                    ':prod_id' => $prod_id,
                    ':qty' => $qty,
                    ':price' => $price
                ]);
            }
            
            $db->commit();
            unset($_SESSION['cart']); // Очищаем корзину
            $message = "<p style='color:green; font-weight:bold;'>Заказ №{$order_id} успешно оформлен! Вы можете посмотреть его в разделе 'Заказы'.</p>";
            
        } catch (Exception $e) {
            $db->rollBack();
            $message = "<p style='color:red;'>Ошибка при оформлении: " . $e->getMessage() . "</p>";
        }
    }
}
?>

<h1>Корзина</h1>
<?php echo $message; ?>

<?php if (empty($_SESSION['cart'])): ?>
    <p>Корзина пуста. <a href="catalog.php">Перейти в каталог</a></p>
<?php else: ?>
    <table style="width: 100%; border-collapse: collapse; background: white; margin-top: 20px;">
        <tr style="background: #f4f4f4;">
            <th style="padding: 10px; border: 1px solid #ddd;">Товар</th>
            <th style="padding: 10px; border: 1px solid #ddd;">Количество</th>
            <th style="padding: 10px; border: 1px solid #ddd;">Сумма</th>
            <th style="padding: 10px; border: 1px solid #ddd;">Действие</th>
        </tr>
        <?php
        $database = new Database();
        $db = $database->getConnection();
        $total_price = 0;
        
        foreach ($_SESSION['cart'] as $id => $qty) {
            $stmt = $db->prepare("SELECT * FROM products WHERE id = :id");
            $stmt->execute([':id' => $id]);
            $prod = $stmt->fetch(PDO::FETCH_ASSOC);
            
            if($prod) {
                $sum = $prod['price'] * $qty;
                $total_price += $sum;
                
                echo "<tr>";
                echo "<td style='padding: 10px; border: 1px solid #ddd;'>" . htmlspecialchars($prod['name']) . "</td>";
                
                // Кнопки плюс/минус
                echo "<td style='padding: 10px; border: 1px solid #ddd; text-align: center;'>
                        <a href='cart.php?action=minus&id={$id}' style='padding: 2px 8px; background: #eee; text-decoration: none; border-radius: 3px;'>-</a>
                        <span style='margin: 0 10px; font-weight: bold;'>" . $qty . "</span>
                        <a href='cart.php?action=plus&id={$id}' style='padding: 2px 8px; background: #eee; text-decoration: none; border-radius: 3px;'>+</a>
                      </td>";
                
                echo "<td style='padding: 10px; border: 1px solid #ddd;'>" . $sum . " руб.</td>";
                echo "<td style='padding: 10px; border: 1px solid #ddd;'><a href='cart.php?remove=" . $id . "' style='color:red;'>Удалить</a></td>";
                echo "</tr>";
            }
        }
        ?>
    </table>
    <h3 style="text-align: right; margin-top: 20px;">Итого: <?= $total_price ?> руб.</h3>
    
    <?php if(isset($_SESSION['user_id'])): ?>
        <form method="POST" style="text-align: right;">
            <button type="submit" name="checkout" class="btn" style="background: #d9534f; font-size: 16px;">Оформить заказ</button>
        </form>
    <?php else: ?>
        <p style="text-align: right; color: #d9534f;">Для оформления заказа <a href="login.php">авторизуйтесь</a>.</p>
    <?php endif; ?>
<?php endif; ?>

<?php include 'footer.php'; ?>
<?php
// my_orders.php
require_once 'config.php';
include 'header.php';

if (!isset($_SESSION['user_id'])) {
    header("Location: login.php");
    exit;
}

$database = new Database();
$db = $database->getConnection();
?>

<h1>Мои заказы</h1>

<?php
// Получаем заказы текущего пользователя
$query = "SELECT * FROM orders WHERE user_id = :user_id ORDER BY id DESC";
$stmt = $db->prepare($query);
$stmt->execute([':user_id' => $_SESSION['user_id']]);
$orders = $stmt->fetchAll(PDO::FETCH_ASSOC);

if ($orders) {
    foreach ($orders as $order) {
        echo "<div style='background: white; padding: 20px; margin-bottom: 20px; border-radius: 10px; border: 1px solid #ffd1e0;'>";
        echo "<h3 style='margin-top:0; color:#e83e8c;'>Заказ №" . $order['id'] . " от " . date('d.m.Y H:i', strtotime($order['created_at'])) . "</h3>";
        echo "<p><strong>Статус:</strong> " . htmlspecialchars($order['status']) . " | <strong>Сумма:</strong> " . htmlspecialchars($order['total_amount']) . " руб.</p>";
        
        // Получаем товары этого заказа
        $item_query = "SELECT oi.*, p.name FROM order_items oi JOIN products p ON oi.product_id = p.id WHERE oi.order_id = :order_id";
        $item_stmt = $db->prepare($item_query);
        $item_stmt->execute([':order_id' => $order['id']]);
        $items = $item_stmt->fetchAll(PDO::FETCH_ASSOC);
        
        echo "<table style='width: 100%; border-collapse: collapse; margin-top: 10px;'>";
        echo "<tr style='background:#fdf2f6;'><th style='padding:5px; text-align:left;'>Товар</th><th style='padding:5px; text-align:left;'>Кол-во</th><th style='padding:5px; text-align:left;'>Цена</th></tr>";
        foreach ($items as $item) {
            echo "<tr>";
            echo "<td style='padding:5px; border-bottom: 1px solid #eee;'>" . htmlspecialchars($item['name']) . "</td>";
            echo "<td style='padding:5px; border-bottom: 1px solid #eee;'>" . $item['quantity'] . " шт.</td>";
            echo "<td style='padding:5px; border-bottom: 1px solid #eee;'>" . $item['price'] . " руб.</td>";
            echo "</tr>";
        }
        echo "</table>";
        echo "</div>";
    }
} else {
    echo "<p>У вас пока нет заказов. <a href='catalog.php'>Перейти в каталог</a></p>";
}
?>

<?php include 'footer.php'; ?>
<div>
            <a href="catalog.php">Товары</a>
            <a href="my_orders.php">Заказы</a> <!-- НОВАЯ ССЫЛКА -->
            <a href="delivery.php">Доставка</a>
            <a href="cart.php">Корзина 🛒</a>
            <a href="about.php">О сервисе</a>
        </div>
        <div style="background: white; padding: 30px; border-radius: 15px; box-shadow: 0 4px 15px rgba(0,0,0,0.05); display: flex; gap: 30px;">
    
    <!-- Блок с фото -->
    <div style="flex: 1;">
        <?php if (!empty($product['image'])): ?>
            <img src="<?= htmlspecialchars($product['image']) ?>" 
                 alt="<?= htmlspecialchars($product['name']) ?>" 
                 style="width: 100%; max-width: 400px; height: auto; object-fit: contain; border-radius: 10px; display: block; margin: 0 auto;">
        <?php else: ?>
            <div class="product-image-placeholder" style="height: 300px; font-size: 20px;">Фото товара</div>
        <?php endif; ?>
    </div>

    <!-- Блок с описанием -->
    <div style="flex: 1;">
        <h1><?= htmlspecialchars($product['name']) ?></h1>
        <p style="font-size: 24px; color: #e83e8c; font-weight: bold;"><?= htmlspecialchars($product['price']) ?> руб.</p>
        <p><?= nl2br(htmlspecialchars($product['description'] ?? 'Описание отсутствует.')) ?></p>
        
        <form action="cart.php" method="POST" style="margin-top: 20px;">
            <input type="hidden" name="action" value="add">
            <input type="hidden" name="product_id" value="<?= $product['id'] ?>">
            <button type="submit" class="btn" style="font-size: 16px; padding: 15px 30px;">Добавить в корзину</button>
        </form>
    </div>
</div>
