سيزل — المنيو ولوحة التحكم المتصلان بقاعدة البيانات

الملفات:
- index.html: المنيو العام، يعرض الأصناف المتاحة من public.menu_products.
- admin.html: لوحة التحكم، تتطلب تسجيل دخول المدير في Supabase Auth.
- wrangler.jsonc: إعداد Cloudflare Workers Static Assets للمستودع الحالي.

إعداد Cloudflare Workers Builds:
- Build command: اتركه فارغًا.
- Deploy command: npx wrangler deploy
- Root directory: /

مهم:
1) ارفع الملفات الثلاثة إلى جذر مستودع GitHub sizzel-menu-new (استبدل index.html الحالي، وأضف admin.html وwrangler.jsonc).
2) بعد اكتمال الربط/النشر، المنيو يكون على رابط العامل، ولوحة التحكم على /admin.html.
3) لوحة التحكم تحتاج حساب مدير مسجلًا في Supabase Auth وسياسات RLS تسمح للمدير بالتعديل. لا تضع service_role أو Secret key داخل ملفات الموقع.
4) المفتاح الموجود في ملفات الواجهة هو Publishable key مخصص للواجهة العامة، وليس Secret key.
5) صور الأصناف تحتاج Storage bucket باسم Sizzel وسياسة رفع مناسبة؛ يمكن إدارة الأصناف نصيًا حتى لو لم يتم إعداد الصور.
6) تأكد أن أعمدة جدول menu_products تشمل: id, name, price, category, description, image_url, is_available, created_at.

لم يتم النشر إلى Cloudflare تلقائيًا؛ هذه الحزمة جاهزة للرفع إلى المستودع.
