<?php if(isset($_SESSION['user_id'])): ?>
        <div style="text-align: right; margin-top: 20px;">
            <!-- Теперь это ссылка на новую страницу -->
            <a href="checkout.php" class="btn" style="background: #d9534f; font-size: 16px; padding: 15px 30px;">Перейти к оформлению</a>
        </div>
    <?php else: ?>
        <p style="text-align: right; color: #d9534f;">Для оформления заказа <a href="login.php">авторизуйтесь</a>.</p>
    <?php endif; ?>
    <?php
// checkout.php
require_once 'config.php';
include 'header.php';

// Если пользователь не вошел или корзина пуста, выкидываем его
if (!isset($_SESSION['user_id'])) {
    header("Location: login.php");
    exit;
}
if (empty($_SESSION['cart'])) {
    header("Location: cart.php");
    exit;
}

$message = "";

// Когда пользователь заполнил форму и нажал "Подтвердить заказ"
if ($_SERVER["REQUEST_METHOD"] == "POST" && isset($_POST['place_order'])) {
    $address = trim($_POST['address']);
    $phone = trim($_POST['phone']);
    $delivery_date = $_POST['delivery_date']; // Дата доставки
    
    if (empty($address) || empty($phone) || empty($delivery_date)) {
        $message = "<p style='color:red;'>Заполните все поля!</p>";
    } else {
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

            // Создаем заказ с адресом и телефоном
            $query = "INSERT INTO orders (user_id, total_amount, status, address, phone) VALUES (:user_id, :total, 'В обработке', :address, :phone)";
            $stmt = $db->prepare($query);
            $stmt->execute([
                ':user_id' => $_SESSION['user_id'], 
                ':total' => $total_amount,
                ':address' => $address,
                ':phone' => $phone
            ]);
            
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
            unset($_SESSION['cart']); // Очищаем корзину
            
            // Показываем сообщение об успехе и ссылку на главную
            echo "<div style='text-align:center; margin-top:50px;'>";
            echo "<h1 style='color:#5cb85c;'>Заказ №{$order_id} успешно оформлен!</h1>";
            echo "<p>Доставка по адресу: {$address} ожидается: {$delivery_date}</p>";
            echo "<a href='index.php' class='btn'>Вернуться на главную</a>";
            echo "</div>";
            
            include 'footer.php';
            exit; // Останавливаем выполнение скрипта, чтобы форма больше не показывалась
            
        } catch (Exception $e) {
            $db->rollBack();
            $message = "<p style='color:red;'>Ошибка: " . $e->getMessage() . "</p>";
        }
    }
}
?>

<div style="max-width: 600px; margin: 0 auto; background: white; padding: 30px; border-radius: 15px; box-shadow: 0 4px 15px rgba(0,0,0,0.05);">
    <h1 style="text-align: center; margin-top: 0;">Оформление заказа</h1>
    <p style="text-align: center; color: #666;">Пожалуйста, укажите данные для доставки</p>
    
    <?php echo $message; ?>

    <form method="POST" action="checkout.php" style="margin-top: 20px;">
        <p>Адрес доставки (город, улица, дом, квартира):<br>
            <input type="text" name="address" required placeholder="Например: г. Москва, ул. Пушкина, д. 1" style="width: 100%;">
        </p>
        <p>Контактный телефон:<br>
            <input type="text" name="phone" required placeholder="+7 (999) 123-45-67" style="width: 100%;">
        </p>
        <p>Желаемая дата доставки:<br>
            <input type="date" name="delivery_date" required style="width: 100%;">
        </p>
        
        <button type="submit" name="place_order" class="btn" style="width: 100%; margin-top: 10px; font-size: 16px;">Подтвердить заказ</button>
    </form>
</div>

<?php include 'footer.php'; ?>
