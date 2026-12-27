# insta-app

اتوماسیون ریلز و استوری هالیوودی برای حساب‌های اینستاگرام Truck Part Trading.

- کد و داده‌ی محصول (عکس‌ها، جعبه‌ها، لوگوها، آهنگ‌ها، قالب پوستر) در مخزن `truck-social-bot` می‌ماند. این مخزن هنگام اجرا آن را clone می‌کند.
- `schedule.json`: فهرست حساب‌ها، فیلتر محصول هر حساب، تعداد ریلز و استوری، `paused`.
- `.github/workflows/render-accounts.yml`: ساخت ریلز و استوری هر حساب (روی شاخه‌ی `media`).
- `.github/workflows/publish-accounts.yml`: انتشار روزانه برای حساب‌های `enabled` (با Composio، Secret به نام `ACCOUNTS_JSON`).
- `.github/workflows/check-accounts.yml`: بررسی این‌که هر اتصال به حساب درست می‌خورد.
- `.github/workflows/metricool-queue.yml`: آماده‌سازی و زمان‌بندی Metricool برای `ahad.ronaghi`.
- `state/`: حافظه‌ی عدم‌تکرار هر حساب. `queue.json`: روزهای زمان‌بندی‌شده در Metricool.

کلید و توکن هرگز در این مخزن (که عمومی است) نوشته نمی‌شود؛ فقط در Settings ← Secrets.
