<?php
// logout.php
require_once 'config.php';

// Очищаем все переменные сессии
$_SESSION = array();

// Удаляем куки сессии (если используются)
if (ini_get("session.use_cookies")) {
    $params = session_get_cookie_params();
    setcookie(session_name(), '', time() - 42000,
        $params["path"], $params["domain"],
        $params["secure"], $params["httponly"]
    );
}

// Уничтожаем сессию
session_destroy();

// Перенаправляем пользователя на главную страницу
header("Location: index.php");
exit;
?>
