# abaza-menus

منيوهات [[أباظة إجنسي]] للمطاعم. كل مطعم = فولدر جوه `menus/`، والمنيو ملف HTML واحد مستقل (CSS وبيانات جواه)، مفيش build step.

## الشكل
```
menus/
  awlad-youssef/index.html   <- منيو مطعم شغال
  _template/index.html       <- قالب فاضي للنسخ
index.html                   <- صفحة فهرسة داخلية (noindex)
```

## إضافة مطعم جديد
1. انسخ `menus/_template/index.html` إلى `menus/<slug>/index.html` (slug إنجليزي صغير بدون مسافات).
2. عدّل الاسم، السطر التعريفي، الأقسام والأصناف والأسعار، وصورة الغلاف.
3. غيّر رقم الواتساب والتليفون في آخر الملف.
4. اعمل commit — Cloudflare Pages بيبني لوحده في أقل من دقيقة.

## الروابط
- https://<project>.pages.dev/menus/<slug>/ — رابط مؤقت
- دومين المطعم نفسه (CNAME) — الـ QR يتحط على دومين العميل مش على pages.dev

## الاستضافة
Cloudflare Pages، مبنية من الريبو ده (Framework: None، Build command: فاضي، Output: /).
