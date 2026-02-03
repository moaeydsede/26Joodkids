# Good Kids VIP (GAS + GitHub Pages)

واجهة VIP + سلة احترافية + إرسال الطلب تلقائيًا على واتساب  
**الفكرة:**  
- الـ Frontend على GitHub Pages (ملف `web/index.html`)  
- الـ Backend على Google Apps Script (ملف `gas/Code.gs`) ويقدم API للمنتجات + يستقبل الطلبات

---

## 1) إعداد Google Apps Script (الـ Backend)

1. افتح Google Apps Script وأنشئ مشروع جديد.
2. انسخ محتوى `gas/Code.gs` وضعه في ملف `Code.gs`.
3. عدّل الثوابت داخل `CONFIG`:
   - `FOLDER_ID` : فولدر الصور على Drive
   - `SHEET_ID`  : ملف Google Sheet لتسجيل الطلبات
   - `WHATSAPP`  : رقم الواتساب (كود الدولة + الرقم)

4. Deploy → **New deployment** → type: **Web app**
   - Execute as: **Me**
   - Who has access: **Anyone**
5. انسخ **Web app URL** (يكون مثل: `https://script.google.com/macros/s/XXXXX/exec`)

> ملاحظة: يجب أن تكون صور الـ Drive قابلة للعرض (Shared / Anyone with the link) كي تظهر على GitHub Pages.

---

## 2) إعداد GitHub Pages (الـ Frontend)

1. ارفع محتوى مجلد `web/` على مستودع GitHub.
2. افتح `web/index.html` وعدّل المتغير:
   - `API_BASE = "PUT_YOUR_GAS_WEB_APP_URL_HERE"` → ضع رابط نشر GAS الذي نسخته.
3. (اختياري) عدّل:
   - `LOGO_ID` لملف اللوجو من Drive
   - روابط `SOCIAL` (واتساب/انستجرام/فيسبوك/خريطة/اتصال)
4. من إعدادات الريبو: Settings → Pages
   - Source: Deploy from a branch
   - Branch: `main` / `docs` حسب تنظيمك
   - Folder: `/ (root)` أو `/docs` حسب مكان الملفات

---

## المميزات
- تقسيم الأقسام تلقائيًا (حسب أول رقم/حرف من اسم الصورة)
- بحث سريع (جزء من الاسم أو الرقم)
- سلة Drawer احترافية + Badge عدّاد
- Stepper (+ / -) لتغيير الكمية
- صورة مصغرة داخل السلة + تكبير عند الضغط
- إرسال الطلب إلى Google Sheet + فتح واتساب برسالة جاهزة

---

## ملاحظات مهمة
- إذا واجهت مشكلة صور لا تظهر: تأكد من مشاركة الصور في Drive (Anyone with the link).
- إذا واجهت مشكلة CORS/Permissions: تأكد أن الـ Web App Access = Anyone.

