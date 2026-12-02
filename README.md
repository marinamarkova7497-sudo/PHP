<?php
error_reporting(0);
ini_set('display_errors', 0);
header("Content-Type: application/json; charset=utf-8");

// Настройки подключения к ВАШЕЙ базе данных
$host = "localhost";
$user = "root";
$password = "";
$database = "VISAGE_shop"; // Название вашей БД

// Ошибка в формате JSON
try {
    $conn = @mysqli_connect($host, $user, $password, $database);
} catch (mysqli_sql_exception $e) {
    http_response_code(500);
    echo json_encode(["error" => "Ошибка подключения к базе данных"], JSON_UNESCAPED_UNICODE);
    exit;
}

// Проверка HTTP-метода
// REST API поддерживает только GET-запросы. // При использовании любого другого метода возвращается код 400.
if ($_SERVER["REQUEST_METHOD"] != "GET") {
    http_response_code(400);
    echo json_encode(["error" => "Некорректный запрос"], JSON_UNESCAPED_UNICODE);
    exit;
}

// SQL-запрос
// Получение списка товаров с объединением таблиц products и categories.
// Поле category_name формируется объединением названия категории.
$sql = "
SELECT 
    products.id,
    products.name,
    products.price,
    products.description,
    categories.name AS category_name
FROM products
LEFT JOIN categories 
    ON products.category_id = categories.id
ORDER BY products.id
";

// Выполнение SQL-запроса
$result = mysqli_query($conn, $sql);

// Преобразование результата запроса в массив PHP
// MYSQLI_ASSOC означает, что ключами массива будут имена столбцов таблицы.
$data = mysqli_fetch_all($result, MYSQLI_ASSOC);

// Формирование успешного ответа REST API
// Возвращается HTTP-код 200 и массив данных // в формате JSON.
http_response_code(200);
// JSON_UNESCAPED_UNICODE - выводит русские символы без Unicode-кодов.
// JSON_PRETTY_PRINT - форматирует JSON с отступами для удобства чтения.
echo json_encode($data, JSON_UNESCAPED_UNICODE | JSON_PRETTY_PRINT);

// Закрытие соединения с базой данных
mysqli_close($conn);
?>
