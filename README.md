<?php
// cart.php
require_once 'config.php';

// Вся логика должна быть ДО вывода HTML
$message = "";

// 1. ОБРАБОТКА ДОБАВЛЕНИЯ В КОРЗИНУ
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
    header("Location: cart.php"); // Теперь это работает, так как HTML еще не выведен
    exit;
}

// 3. УДАЛЕНИЕ ТОВАРА
if (isset($_GET['remove'])) {
    $remove_id = intval($_GET['remove']);
    unset($_SESSION['cart'][$remove_id]);
    header("Location: cart.php");
    exit;
}

// 4. ТЕПЕРЬ ПОДКЛЮЧАЕМ ШАПКУ
include 'header.php';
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
        <div style="text-align: right; margin-top: 20px;">
            <a href="checkout.php" class="btn" style="background: #d9534f; font-size: 16px; padding: 15px 30px;">Перейти к оформлению</a>
        </div>
    <?php else: ?>
        <p style="text-align: right; color: #d9534f;">Для оформления заказа <a href="login.php">авторизуйтесь</a>.</p>
    <?php endif; ?>
<?php endif; ?>

<?php include 'footer.php'; ?>
