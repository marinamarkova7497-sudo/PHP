/* --- НОВЫЕ СТИЛИ ДЛЯ МАКЕТА --- */
        .top-bar {
            background-color: #2c2c2c; /* Темная полоса */
            color: white;
            display: flex;
            justify-content: space-between;
            padding: 10px 5%;
            font-size: 14px;
        }
        .top-bar a { color: white; text-decoration: none; margin-left: 15px; }
        .top-bar a:hover { color: #ffd1e0; }

        .main-layout {
            display: flex;
            gap: 30px;
            margin-top: 20px;
        }

        .sidebar {
            width: 250px;
            flex-shrink: 0;
        }

        .content-area {
            flex-grow: 1;
        }

        /* Стили для баннера акций */
        .promo-banner {
            background-color: #f2f8fc;
            border: 2px dashed #b0d4f1;
            color: #7a9ebf;
            text-align: center;
            padding: 60px 20px;
            border-radius: 10px;
            margin-bottom: 20px;
            font-size: 24px;
        }

        /* Стили для левого меню категорий */
        .category-menu { background: white; border-radius: 10px; padding: 15px; margin-bottom: 20px; box-shadow: 0 2px 5px rgba(0,0,0,0.05); }
        .category-menu h3 { margin-top: 0; color: #7a9ebf; font-size: 16px; text-align: center; }
        .category-btn {
            display: block;
            background-color: #5b9bd5;
            color: white;
            text-align: center;
            padding: 10px;
            margin-bottom: 10px;
            border-radius: 5px;
            text-decoration: none;
            font-weight: bold;
        }
        .category-btn:hover { background-color: #4a82b8; }

        /* Блок подписки */
        .subscribe-box {
            background: #f4f9fc;
            padding: 20px;
            border-radius: 10px;
            text-align: center;
            margin-bottom: 20px;
        }
        .subscribe-box input { width: 90%; padding: 8px; margin: 10px 0; border: 1px solid #ccc; border-radius: 5px; }
        
        /* Сетка товаров */
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 20px;
        }
        .product-card {
            background: white;
            border-radius: 10px;
            padding: 15px;
            text-align: center;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
            margin: 0; /* Убираем старые отступы */
        }
        .product-image-placeholder {
            background: #f4f9fc;
            height: 180px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #aaa;
            border-radius: 5px;
            margin-bottom: 10px;
        }
