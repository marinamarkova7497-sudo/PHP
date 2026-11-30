<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Регистрация</title>
</head>
<body>
    
    <h2 style="text-align: center; margin-top: 30px;">Регистрация</h2>
    <?php if($message) echo "<p style='color:red; text-align: center;'>$message</p>"; ?>

    <!-- ВАЖНО: мы добавили onsubmit="return validateForm()" в тег form -->
    <form method="POST" action="register.php" onsubmit="return validateForm()" style="background: white; padding: 20px; border-radius: 8px; max-width: 400px; margin: 0 auto;">
        <p>Ваше Имя:<br><input type="text" name="name" id="name" required style="width: 100%;"></p>
        <p>Email:<br><input type="email" name="email" id="email" required style="width: 100%;"></p>
        <p>Пароль:<br><input type="password" name="password" id="password" required style="width: 100%;"></p>
        <p>Подтвердите пароль:<br><input type="password" name="confirm_password" id="confirm_password" required style="width: 100%;"></p>
        <button type="submit" class="btn" style="width: 100%;">Зарегистрироваться</button>
    </form>

    <!-- ВОТ ЗДЕСЬ НАЧИНАЕТСЯ JAVASCRIPT (сделайте скриншот этого блока для отчета) -->
    <script>
    function validateForm() {
        let name = document.getElementById('name').value.trim();
        let email = document.getElementById('email').value.trim();
        let pass = document.getElementById('password').value;
        let confirmPass = document.getElementById('confirm_password').value;

        if (name === "") {
            alert("Пожалуйста, введите ваше имя.");
            return false;
        }

        if (email.indexOf('@') === -1 || email.indexOf('.') === -1) {
            alert("Введите корректный адрес электронной почты (например, mail@mail.ru).");
            return false;
        }

        if (pass.length < 5) {
            alert("Пароль должен содержать минимум 5 символов.");
            return false;
        }

        if (pass !== confirmPass) {
            alert("Пароли не совпадают! Проверьте раскладку и Caps Lock.");
            return false;
        }

        return true;
    }
    </script>
    <!-- КОНЕЦ JAVASCRIPT -->

<?php include 'footer.php'; ?>
