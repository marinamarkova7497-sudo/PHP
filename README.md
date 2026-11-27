config.php
<?php
// config.php
session_start();

class Database {
    private $host = "localhost";
    private $db_name = "VISAGE_shop"; // Ваша база
    private $username = "root";       // Ваш логин
    private $password = "";           // Ваш пароль
    public $conn;

    public function getConnection() {
        $this->conn = null;
        try {
            $this->conn = new PDO("mysql:host=" . $this->host . ";dbname=" . $this->db_name . ";charset=utf8", $this->username, $this->password);
            $this->conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
        } catch(PDOException $exception) {
            echo "Ошибка подключения: " . $exception->getMessage();
        }
        return $this->conn;
    }
}
?>
2. Шапка сайта (header.php)
<?php
// header.php
if (session_status() === PHP_SESSION_NONE) {
    session_start();
}
?>
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>VISAGE — Интернет-магазин косметики</title>
    <!-- Подключаем красивый шрифт от Google -->
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-pink: #e83e8c; /* Основной яркий розовый */
            --light-pink: #fdf2f6;   /* Нежный фон */
            --dark-pink: #c92a71;    /* Темный розовый для наведения */
            --text-color: #4a4a4a;   /* Цвет текста */
            --white: #ffffff;
        }

        body { 
            font-family: 'Montserrat', sans-serif; 
            margin: 0; 
            padding: 0; 
            background-color: var(--light-pink); 
            color: var(--text-color); 
            display: flex;
            flex-direction: column;
            min-height: 100vh;
            }

        /* Шапка сайта */
        .menu { 
            background: var(--white); 
            padding: 20px 5%; 
            box-shadow: 0 4px 15px rgba(232, 62, 140, 0.1); /* Розовая тень */
            display: flex; 
            justify-content: space-between; 
            align-items: center; 
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .menu .logo {
            font-size: 24px;
            font-weight: 700;
            color: var(--primary-pink);
            text-transform: uppercase;
            letter-spacing: 2px;
            text-decoration: none;
        }

        .menu-links a { 
            color: var(--text-color); 
            text-decoration: none; 
            margin: 0 15px; 
            font-weight: 600; 
            font-size: 15px;
            transition: color 0.3s ease;
        }
        .menu-links a:hover { 
            color: var(--primary-pink); 
        }

        .user-actions a {
            margin-left: 15px;
            color: var(--primary-pink);
            text-decoration: none;
            font-weight: 600;
            padding: 8px 15px;
            border-radius: 20px;
            border: 1px solid transparent;
            transition: all 0.3s ease;
        }

        .user-actions a:hover {
            border-color: var(--primary-pink);
            background-color: var(--light-pink);
        }

        /* Контейнер для контента */
        .container { 
            width: 85%; 
            max-width: 1200px;
            margin: 40px auto; 
            flex: 1; /* Чтобы подвал прижимался к низу */
        }
        /* Карточки товаров */
        .product-card { 
            background: var(--white); 
            border: none; 
            padding: 25px; 
            margin: 15px; 
            display: inline-block; 
            width: 220px; 
            text-align: center; 
            border-radius: 15px; 
            box-shadow: 0 5px 20px rgba(0,0,0,0.04); 
            vertical-align: top;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(232, 62, 140, 0.15);
        }

        .product-card h3 { 
            color: var(--primary-pink); 
            font-size: 18px; 
            margin-top: 0; 
            margin-bottom: 15px;
            min-height: 44px; /* Чтобы карточки были ровными */
        }
.product-card .price {
            font-size: 18px;
            font-weight: 700;
            color: var(--text-color);
            margin-bottom: 15px;
        }

        /* Кнопки */
        .btn { 
            padding: 12px 25px; 
            background: var(--primary-pink); 
            color: var(--white); 
            border: none; 
            border-radius: 25px; /* Округлые кнопки */
            cursor: pointer; 
            text-decoration: none; 
            display: inline-block; 
            font-weight: 600;
            font-size: 14px;
            transition: background 0.3s ease;
            box-shadow: 0 4px 10px rgba(232, 62, 140, 0.2);
        }

        .btn:hover { 
            background: var(--dark-pink); 
        }
 /* Поля ввода */
        input[type="text"], input[type="email"], input[type="password"] {
            width: 100%;
            padding: 12px;
            margin-top: 5px;
            border: 1px solid #ffd1e0;
            border-radius: 8px;
            box-sizing: border-box;
            font-family: 'Montserrat', sans-serif;
            transition: border-color 0.3s;
        }

        input[type="text"]:focus, input[type="email"]:focus, input[type="password"]:focus {
            outline: none;
            border-color: var(--primary-pink);
        }

        /* Заголовки */
        h1, h2 {
            color: var(--primary-pink);
            font-weight: 700;
        }
    </style>
</head>
<body>
    <header class="menu">
        <div>
            <a href="index.php" class="logo">VISAGE</a>
        </div>
        <div class="menu-links">
            <a href="index.php">Главная</a>
            <a href="catalog.php">Каталог</a>
            <a href="contacts.php">Контакты</a>
        </div>
        <div class="user-actions">
            <?php if(isset($_SESSION['user_id'])): ?>
                <a href="cart.php">Корзина 🛒</a>
                <a href="profile.php">Профиль (<?= htmlspecialchars($_SESSION['user_name']) ?>)</a>
                <a href="logout.php">Выход</a>
            <?php else: ?>
                <a href="login.php">Вход</a>
                <a href="register.php" style="background: var(--primary-pink); color: white;">Регистрация</a>
            <?php endif; ?>
        </div>
      
    </header>
    <main class="container">
    2. Обновленный footer.php
    <?php
// footer.php
?>
    </main> <!-- Закрытие container -->
    <footer style="text-align: center; padding: 25px; background: white; color: #888; font-size: 14px; border-top: 1px solid #fce4ec;">
        &copy; <?= date('Y') ?> <strong style="color: #e83e8c;">VISAGE</strong>. Все права защищены. <br>
        <small>Сделано с любовью к красоте.</small>
    </footer>
</body>
</html>
4. Главная страница (index.php)
<?php
// index.php
require_once 'config.php';
include 'header.php';

$database = new Database();
$db = $database->getConnection();
?>

<h1>Добро пожаловать в интернет-магазин VISAGE!</h1>
<p>Профессиональная косметика и инструменты для идеального макияжа.</p>

<h2>Популярные товары</h2>
<div class="products">
    <?php
    $query = "SELECT * FROM product LIMIT 6";
    $stmt = $db->prepare($query);
    $stmt->execute();
    $products = $stmt->fetchAll(PDO::FETCH_ASSOC);

    if ($products) {
        foreach ($products as $row) {
             echo '<div class="product-card">';
            echo '<h3>' . htmlspecialchars($row['name']) . '</h3>';
            echo '<div class="price">' . htmlspecialchars($row['price']) . ' руб.</div>';
            echo '<a href="product.php?id=' . $row['id'] . '" class="btn">Подробнее</a>';
            echo '</div>';
        }
    } else {
        echo "<p>Товаров пока нет.</p>";
    }
    ?>
</div>
<?php include 'footer.php'; ?>
5. Каталог (catalog.php)
<?php
// catalog.php
require_once 'config.php';
include 'header.php';

$database = new Database();
$db = $database->getConnection();

// Получаем категории
$cat_query = "SELECT * FROM categories";
$cat_stmt = $db->prepare($cat_query);
$cat_stmt->execute();
$categories = $cat_stmt->fetchAll(PDO::FETCH_ASSOC);
?>

<h1>Каталог товаров</h1>

<div style="margin-bottom: 20px;">
    <button class="btn" onclick="loadProducts(0)">Все товары</button>
    <?php foreach ($categories as $cat): ?>
        <button class="btn" onclick="loadProducts(<?= $cat['id'] ?>)"><?= htmlspecialchars($cat['name']) ?></button>
    <?php endforeach; ?>
</div>

<div id="products-container" class="products">
    <!-- Товары загрузятся через AJAX -->
</div>

<script>
 function loadProducts(categoryId = 0) {
        fetch('get_products.php?category_id=' + categoryId)
            .then(response => response.text())
            .then(data => {
                document.getElementById('products-container').innerHTML = data;
            });
    }
    // Загружаем при старте
    window.onload = function() { loadProducts(); };
</script>

<?php include 'footer.php'; ?>
6. AJAX-обработчик (get_products.php)
   <?php
// get_products.php
require_once 'config.php';

$database = new Database();
$db = $database->getConnection();

$category_id = isset($_GET['category_id']) ? intval($_GET['category_id']) : 0;

if ($category_id > 0) {
    $query = "SELECT * FROM product WHERE category_id = :cat_id";
    $stmt = $db->prepare($query);
    $stmt->bindParam(':cat_id', $category_id);
} else {
    $query = "SELECT * FROM product";
    $stmt = $db->prepare($query);
}

$stmt->execute();
$products = $stmt->fetchAll(PDO::FETCH_ASSOC);

if ($products) {
    foreach ($products as $row) {
        echo '<div class="product-card">';
        echo '<h3>' . htmlspecialchars($row['name']) . '</h3>';
        echo '<p>Цена: <strong>' . htmlspecialchars($row['price']) . ' руб.</strong></p>';
        echo '<a href="product.php?id=' . $row['id'] . '" class="btn">Подробнее</a>';
        echo '</div>';
    }
} else {
    echo "<p>В этой категории товаров нет.</p>";
}
?>
7. Карточка товара (product.php)
<?php
// product.php
require_once 'config.php';
include 'header.php';

$database = new Database();
$db = $database->getConnection();

$id = isset($_GET['id']) ? intval($_GET['id']) : 0;

$query = "SELECT * FROM product WHERE id = :id";
$stmt = $db->prepare($query);
$stmt->bindParam(':id', $id);
$stmt->execute();
$product = $stmt->fetch(PDO::FETCH_ASSOC);

if ($product):
?>
    <div style="background: white; padding: 20px; border-radius: 8px;">
        <h1><?= htmlspecialchars($product['name']) ?></h1>
        <p><strong>Цена:</strong> <?= htmlspecialchars($product['price']) ?> руб.</p>
        <p><?= nl2br(htmlspecialchars($product['description'] ?? 'Описание отсутствует.')) ?></p>
        
        <form action="cart.php" method="POST">
            <input type="hidden" name="action" value="add">
            <input type="hidden" name="product_id" value="<?= $product['id'] ?>">
            <button type="submit" class="btn">Добавить в корзину</button>
        </form>
    </div>
<?php else: ?>
    <h2>Товар не найден</h2>
<?php endif; ?>
<?php include 'footer.php'; ?>
8. Регистрация (register.php)
<?php
// register.php
require_once 'config.php';
include 'header.php';

$message = "";

if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $database = new Database();
    $db = $database->getConnection();

    $name = trim($_POST['name']);
    $email = trim($_POST['email']);
    $password = $_POST['password'];
    $confirm_password = $_POST['confirm_password'];

    if ($password !== $confirm_password) {
        $message = "Пароли не совпадают!";
    } else {
        // Проверка уникальности email
        $check = $db->prepare("SELECT id FROM user WHERE email = :email");
        $check->execute([':email' => $email]);
        
        if ($check->rowCount() > 0) {
            $message = "Этот email уже зарегистрирован.";
        } else {
            $hashed_password = password_hash($password, PASSWORD_DEFAULT);
            
            $query = "INSERT INTO user (name, email, password) VALUES (:name, :email, :pass)";
            $stmt = $db->prepare($query);
            try {
                $stmt->execute([':name' => $name, ':email' => $email, ':pass' => $hashed_password]);
                $message = "Регистрация успешна! <a href='login.php'>Войдите</a> в систему.";
            } catch (Exception $e) {
                $message = "Ошибка: " . $e->getMessage();
            }
        }
    }
}
?>

<h2>Регистрация</h2>
<?php if($message) echo "<p style='color:red;'>$message</p>"; ?>

<form method="POST" action="register.php" style="background: white; padding: 20px; border-radius: 8px; max-width: 400px;">
    <p>Ваше Имя:<br><input type="text" name="name" required style="width: 100%;"></p>
    <p>Email:<br><input type="email" name="email" required style="width: 100%;"></p>
    <p>Пароль:<br><input type="password" name="password" required style="width: 100%;"></p>
    <p>Подтвердите пароль:<br><input type="password" name="confirm_password" required style="width: 100%;"></p>
    <button type="submit" class="btn">Зарегистрироваться</button>
</form>

<?php include 'footer.php'; ?>
9. Авторизация (login.php)
<?php
// login.php
require_once 'config.php';
include 'header.php';

$message = "";

if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $database = new Database();
    $db = $database->getConnection();

    $email = trim($_POST['email']);
    $password = $_POST['password'];

    $query = "SELECT * FROM user WHERE email = :email";
    $stmt = $db->prepare($query);
    $stmt->execute([':email' => $email]);
    $user = $stmt->fetch(PDO::FETCH_ASSOC);

    if ($user && password_verify($password, $user['password'])) {
        $_SESSION['user_id'] = $user['id'];
        $_SESSION['user_name'] = $user['name'];
        
        header("Location: index.php");
        exit();
    } else {
        $message = "Неверный email или пароль.";
    }
}
?>
<h2>Вход</h2>
<?php if($message) echo "<p style='color:red;'>$message</p>"; ?>

<form method="POST" action="login.php" style="background: white; padding: 20px; border-radius: 8px; max-width: 400px;">
    <p>Email:<br><input type="email" name="email" required style="width: 100%;"></p>
    <p>Пароль:<br><input type="password" name="password" required style="width: 100%;"></p>
    <button type="submit" class="btn">Войти</button>
</form>
<p>Нет аккаунта? <a href="register.php">Зарегистрируйтесь</a></p>

<?php include 'footer.php'; ?>
10. Корзина (cart.php)
<?php
// cart.php
require_once 'config.php';
include 'header.php';

$message = "";

// Добавление товара
if ($_SERVER["REQUEST_METHOD"] == "POST" && $_POST['action'] == 'add') {
    $product_id = intval($_POST['product_id']);
    $_SESSION['cart'][$product_id] = ($_SESSION['cart'][$product_id] ?? 0) + 1;
    $message = "<p style='color:green;'>Товар добавлен в корзину!</p>";
}

// Удаление товара
if (isset($_GET['remove'])) {
    $remove_id = intval($_GET['remove']);
    unset($_SESSION['cart'][$remove_id]);
}

// Оформление заказа
if ($_SERVER["REQUEST_METHOD"] == "POST" && $_POST['action'] == 'checkout') {
    if (!isset($_SESSION['user_id'])) {
        $message = "<p style='color:red;'>Для оформления заказа нужно <a href='login.php'>войти</a>.</p>";
    } elseif (!empty($_SESSION['cart'])) {
        $database = new Database();
        $db = $database->getConnection();
        
        try {
            $db->beginTransaction();
            // 1. Создаем заказ в таблице orders
            $total_amount = $_POST['total_amount'];
            $query = "INSERT INTO orders (user_id, total_price, status) VALUES (:user_id, :total, 'В обработке')";
            $stmt = $db->prepare($query);
            $stmt->execute([':user_id' => $_SESSION['user_id'], ':total' => $total_amount]);
            
            $order_id = $db->lastInsertId();
            
            // 2. Переносим товары в order_items
            foreach ($_SESSION['cart'] as $prod_id => $qty) {
                // Получаем цену товара
                $stmt = $db->prepare("SELECT price FROM product WHERE id = :id");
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
            $message = "<p style='color:green;'>Заказ №{$order_id} успешно оформлен! Спасибо за покупку.</p>";
             } catch (Exception $e) {
            $db->rollBack();
            $message = "<p style='color:red;'>Ошибка при оформлении заказа: " . $e->getMessage() . "</p>";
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
            <th style="padding: 10px; border: 1px solid #ddd;">Действие</th>
        </tr>
        <?php
        $database = new Database();
        $db = $database->getConnection();
        $total_price = 0;
        
        foreach ($_SESSION['cart'] as $id => $qty) {
            $stmt = $db->prepare("SELECT * FROM product WHERE id = :id");
            $stmt->execute([':id' => $id]);
            $prod = $stmt->fetch(PDO::FETCH_ASSOC);
            if($prod) {
                $sum = $prod['price'] * $qty;
                $total_price += $sum;
                
                echo "<tr>";
                echo "<td style='padding: 10px; border: 1px solid #ddd;'>" . htmlspecialchars($prod['name']) . "</td>";
                echo "<td style='padding: 10px; border: 1px solid #ddd;'>" . $qty . " шт.</td>";
                echo "<td style='padding: 10px; border: 1px solid #ddd;'><a href='cart.php?remove=" . $id . "' style='color:red;'>Удалить</a></td>";
                echo "</tr>";
            }
        }
        ?>
    </table>
    <h3 style="text-align: right; margin-top: 20px;">Итого: <?= $total_price ?> руб.</h3>
    
    <?php if(isset($_SESSION['user_id'])): ?>
        <form method="POST" style="text-align: right;">
            <input type="hidden" name="action" value="checkout">
            <input type="hidden" name="total_amount" value="<?= $total_price ?>">
            <button type="submit" class="btn" style="background: #d9534f; font-size: 16px;">Оформить заказ</button>
        </form>
    <?php else: ?>
        <p style="text-align: right; color: #d9534f;">Для оформления заказа <a href="login.php">авторизуйтесь</a>.</p>
    <?php endif; ?>
<?php endif; ?>

<?php include 'footer.php'; ?>
