ALTER TABLE orders ADD COLUMN address VARCHAR(255) DEFAULT NULL;
ALTER TABLE orders ADD COLUMN phone VARCHAR(50) DEFAULT NULL;
$query = "INSERT INTO orders (user_id, total_amount, status, address, phone) VALUES (:user_id, :total, 'В обработке', :address, :phone)";
