[صفحهٔ اصلی ویکی](https://github.com/PersianMusicScales/Persian-Music-Scales-App/wiki) · [English](https://github.com/PersianMusicScales/Persian-Music-Scales-App/wiki/EN-Technical-Guide) | **فارسی** · [اجرای برنامه](https://persianmusicscales.github.io/Persian-Music-Scales-App/)

---

# راهنمای فنی

پروژهٔ مقیاس‌های موسیقی ایرانی به‌صورت یک برنامهٔ مرورگری در GitHub Pages منتشر می‌شود. رابط اصلی، داده‌های مقیاس، متن‌های پژوهشی، ابزارهای صوتی و فایل‌های نصب وب‌اپلیکیشن در مخزن اصلی قرار دارند.

## فایل‌ها و بخش‌های مهم

| فایل یا پوشه | کاربرد |
| --- | --- |
| [`index.html`](https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/index.html) | صفحهٔ اصلی نمایش مقیاس‌ها |
| [`src/index.js`](https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/src/index.js) | منطق رابط دایره‌ای |
| [`src/audio-analyzer.js`](https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/src/audio-analyzer.js) | کنترل‌های تحلیل صدا |
| [`src/audio-analyzer.worker.js`](https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/src/audio-analyzer.worker.js) | محاسبات تحلیل در رشتهٔ پردازشی جداگانه |
| [`src/key-signature.js`](https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/src/key-signature.js) | ساخت نت‌نویسی محاسباتی |
| [`src/modal-roles.js`](https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/src/modal-roles.js) | داده‌های نقش نت‌ها در زمینه‌های مدال |
| [`data/persian-scales.json`](https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/data/persian-scales.json) | مدل‌های عددی منتشرشده |
| [`reference/`](https://github.com/PersianMusicScales/Persian-Music-Scales-App/tree/main/reference) | مرجع نظری و روش‌شناسی |
| [`manifest.json`](https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/manifest.json) | مشخصات و آیکون‌های برنامهٔ نصب‌شونده |
| [`service-worker.js`](https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/service-worker.js) | ذخیره‌سازی فایل‌ها و رفتار آفلاین |

## اجرای محلی برنامه

مخزن را دریافت کنید و به‌جای بازکردن مستقیم فایل HTML، یک وب‌سرور محلی اجرا کنید. مثلاً در پوشهٔ پروژه:

```bash
python -m http.server 4173
```

سپس نشانی `http://localhost:4173/index.html` را در مرورگر باز کنید. دسترسی میکروفن تحت کنترل مرورگر است و معمولاً به HTTPS یا محیط localhost قابل اعتماد نیاز دارد. پخش صدا نیز ممکن است ابتدا به لمس کاربر نیاز داشته باشد.

## سازگاری مرورگر و نصب برنامه

برنامه برای مرورگرهای جدید رایانه و تلفن همراه طراحی شده است. پشتیبانی از قالب‌های صوتی، دسترسی میکروفن، امکانات ضبط و پیام نصب در دستگاه‌های مختلف یکسان نیست. نصب وب‌اپلیکیشن هم تضمین نمی‌کند که همهٔ کتابخانه‌های خارجی یا فایل نمونه برای کار آفلاین از قبل ذخیره شده باشند.

## کتابخانه‌های خارجی و مجوزها

بخشی از کد کوک‌یاب از پروژهٔ دارای مجوز MIT متعلق به Qiu Xiang اقتباس شده و نام او در اطلاعیهٔ حقوق شخص ثالث ثبت شده است. کوک‌یاب همچنین کتابخانه‌های جاوااسکریپت خارجی بارگذاری می‌کند. برای شرایط صحیح استفاده از کد، [اطلاعیهٔ مجوزهای شخص ثالث](https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/THIRD_PARTY_NOTICES.md) را بخوانید.

## حریم خصوصی و آمار بازدید

تحلیل فایل صوتی در مرورگر انجام می‌شود. صفحهٔ اصلی به‌شکل جداگانه از Google Analytics برای آمار بازدید استفاده می‌کند. موضوع رضایت کاربر و الزامات حریم خصوصی باید مستقل از پردازش میکروفن بررسی شود.

## آزمون و گزارش امنیتی

مخزن دارای آزمون مرورگری Playwright و امکانات امنیتی GitHub است. انتشار موفق در GitHub Pages الزاماً به معنی موفقیت همهٔ آزمون‌ها نیست. آسیب‌پذیری‌های امنیتی احتمالی را از [مسیر محرمانهٔ گزارش امنیتی](https://github.com/PersianMusicScales/Persian-Music-Scales-App/security/advisories/new) مطرح کنید، نه در یک Issue عمومی.

**پیوندها:** [README](https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/README.md) · [مخزن پروژه](https://github.com/PersianMusicScales/Persian-Music-Scales-App) · [سیاست امنیتی](https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/.github/SECURITY.md)
