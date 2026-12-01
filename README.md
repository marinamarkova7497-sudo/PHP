<form action="cart.php" method="POST" style="margin-top: 20px;">
    <input type="hidden" name="action" value="add">
    <input type="hidden" name="product_id" value="<?= $product['id'] ?>">
    <button type="submit" class="btn" style="font-size: 16px; padding: 15px 30px;">Добавить в корзину</button>
</form>
<?php
// cart.php
require_once 'config.php';
include 'header.php';

$message = "";

// 1. ОБРАБОТКА ДОБАВЛЕНИЯ В КОРЗИНУ (из product.php)
if ($_SERVER["REQUEST_METHOD"] == "POST" && isset($_POST['action']) && $_POST['action'] == 'add') {
    $product_id = intval($_POST['product_id']);
    if ($product_id > 0) {
        $_SESSION['cart'][$product_id] = ($_SESSION['cart'][$product_id] ?? 0) + 1;
        $message = "<p style='color:green; font-weight:bold;'>Товар успешно добавлен в корзину!</p>";
    }
}

// 2. ОБРАБОТКА КНОПОК ПЛЮС/МИНУС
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

// 3. УДАЛЕНИЕ ТОВАРА
if (isset($_GET['remove'])) {
    $remove_id = intval($_GET['remove']);
    unset($_SESSION['cart'][$remove_id]);
    header("Location: cart.php");
    exit;
}

// 4. ОФОРМЛЕНИЕ ЗАКАЗА
if ($_SERVER["REQUEST_METHOD"] == "POST" && isset($_POST['checkout'])) {
    if (!isset($_SESSION['user_id'])) {
        $message = "<p style='color:red;'>Для оформления заказа нужно <a href='login.php'>войти</a>.</p>";
    } elseif (!empty($_SESSION['cart'])) {
        $database = new Database();
        $db = $database->getConnection();
        
        try {
            $db->beginTransaction();
            
            // Считаем общую сумму
            $total_amount = 0;
            foreach ($_SESSION['cart'] as $id => $qty) {
                $stmt = $db->prepare("SELECT price FROM products WHERE id = :id");
                $stmt->execute([':id' => $id]);
                $price = $stmt->fetchColumn();
                $total_amount += ($price * $qty);
            }

            // Создаем заказ
            $query = "INSERT INTO orders (user_id, total_amount, status) VALUES (:user_id, :total, 'В обработке')";
            $stmt = $db->prepare($query);
            $stmt->execute([':user_id' => $_SESSION['user_id'], ':total' => $total_amount]);
            
            $order_id = $db->lastInsertId();
            
            // Переносим товары в order_items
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
            unset($_SESSION['cart']);
            $message = "<p style='color:green; font-weight:bold;'>Заказ №{$order_id} успешно оформлен!</p>";
            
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
