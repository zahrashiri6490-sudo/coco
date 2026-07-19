# coco
coco menu
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <style>
        body { font-family: 'Tahoma', sans-serif; background-color: #fdfaf6; margin: 0; padding: 20px; }
        .container { max-width: 800px; margin: auto; }
        
        /* استایل دسته‌بندی‌ها */
        .categories { display: flex; gap: 10px; justify-content: center; margin: 20px 0; }
        .cat-item { padding: 10px 20px; background: white; border: 1px solid #ddd; border-radius: 20px; cursor: pointer; transition: 0.3s; }
        .cat-item:hover { background: #6f4e37; color: white; }

        /* استایل کارت‌های محصول */
        .grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 20px; }
        .card { background: white; padding: 15px; border-radius: 15px; box-shadow: 0 4px 6px rgba(0,0,0,0.05); transition: 0.3s; }
        .card:hover { transform: scale(1.03); box-shadow: 0 8px 12px rgba(0,0,0,0.1); }
        .card img { width: 100%; border-radius: 10px; }
        
        /* فوتر */
        .footer { background: #332720; color: white; padding: 20px; margin-top: 30px; border-radius: 10px; }
    </style>
</head>
<body>

<div class="container">
    <!-- هدر -->
    <h1 style="text-align: center;">کافه کوکو</h1>

    <!-- دسته‌بندی‌ها -->
    <div class="categories">
        <div class="cat-item">نوشیدنی گرم</div>
        <div class="cat-item">نوشیدنی سرد</div>
        <div class="cat-item">کیک</div>
    </div>

    <!-- لیست محصولات -->
    <div class="grid">
        <div class="card">
            <img src="coffee.jpg" alt="اسپرسو">
            <h3>اسپرسو</h3>
            <p>۹۵,۰۰۰ تومان</p>
        </div>
        <!-- بقیه کارت‌ها را به همین شکل تکرار کنید -->
    </div>

    <div class="footer">
        <p>📍 آدرس: خیابان ولیعصر...</p>
        <p>📞 ۰۱۲ ۳۴۵ ۶۷۸۹</p>
    </div>
</div>

</body>
</html>
