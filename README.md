<?php
// login.php
require_once 'config.php';
// 1. СНАЧАЛА идет вся логика PHP
$message = "";

if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $database = new Database();
    $db = $database->getConnection();

    $email = trim($_POST['email']);
    $password = $_POST['password'];

    $query = "SELECT * FROM users WHERE email = :email";
    $stmt = $db->prepare($query);
    $stmt->execute([':email' => $email]);
    $user = $stmt->fetch(PDO::FETCH_ASSOC);

    if ($user && password_verify($password, $user['password'])) {
        $_SESSION['user_id'] = $user['id'];
        $_SESSION['user_name'] = $user['name'];
        
        // Переадресация сработает, потому что HTML еще НЕ выведен
        header("Location: index.php");
        exit();
    } else {
        $message = "Неверный email или пароль.";
    }
}

// 2. И ТОЛЬКО ТЕПЕРЬ подключаем HTML-шапку
include 'header.php';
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
