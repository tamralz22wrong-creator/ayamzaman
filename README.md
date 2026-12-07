# أيام زمان

> **In English:** an Arabic-first (RTL) restaurant and cafe management system: cashier, tables, kitchen orders, menu, stock, reports, staff and settings. This repo is a single static `index.html` demo with sample data stored in the browser (localStorage); the Django + React package is the server version. Live demo: <https://tamralz22wrong-creator.github.io/ayamzaman/>

نظام إدارة مطعم وكافيه بالعربي (RTL): كاشير، طاولات، طلبات المطبخ، منيو، مخزون، تقارير، موظفين وإعدادات.

**تطوير: Tamer Abdelhamed Ali**

## الديمو

https://tamralz22wrong-creator.github.io/ayamzaman/

## اللي جواه

- غلاف تعريفي، ومنه زرار بيفتح البرنامج
- بيانات تجريبية جاهزة: منيو 36 صنف في 6 أقسام، 12 طاولة في 3 مناطق، 6 موظفين، 20 مادة خام، وأسبوع مبيعات
- شاشات: الرئيسية، الكاشير، الطاولات، الطلبات، المنيو، المخزون، التقارير، الموظفين، الإعدادات
- فاتورة بالضريبة والخدمة، وخصم، وطرق دفع: كاش، فيزا، محفظة، إنستاباي

## التشغيل

الموقع ملف واحد `index.html`. ارفعه على أي استضافة ستاتيك، أو افتحه من الجهاز مباشرة، أو:

```bash
python3 -m http.server 8000
```

## ملاحظة

البيانات بتتحفظ في متصفح الجهاز (localStorage) وبتفضل بعد التحديث، لكنها تجريبية للعرض ومش مشتركة بين الأجهزة.
النسخة اللي بتشتغل على سيرفر بقاعدة بيانات حقيقية وتسجيل دخول هي باكدج Django + React.
