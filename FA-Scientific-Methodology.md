<p dir="rtl" align="right" lang="fa"><a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/wiki">صفحهٔ اصلی ویکی</a> · <a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/wiki/EN-Scientific-Methodology"><bdi dir="ltr">English</bdi></a> · <a href="https://persianmusicscales.github.io/Persian-Music-Scales-App/">اجرای برنامه</a></p>
<hr/>
<h1 align="right" dir="rtl">روش محاسبهٔ فواصل و محدودیت‌های علمی برنامه</h1>
<p align="right" dir="rtl">هدف این بخش توضیح <strong>روش محاسبه و نمایش گام‌ها در خود برنامه</strong> است. این روش جایگزین بررسی ردیف، کوک اجرایی و نظریه‌های گوناگون موسیقی ایرانی نیست. <a href="https://persianmusicscales.github.io/Persian-Music-Scales-App/data/persian-scales.json">داده‌های عددی اصلی</a> به‌صورت جداگانه منتشر شده‌اند.</p>
<h2 align="right" dir="rtl">نمایش فواصل روی دایره</h2>
<p align="right" dir="rtl">برنامه یک اکتاو را برابر ۱۲۰۰ سنت و یک دور دایره را برابر ۳۶۰ درجه در نظر می‌گیرد. بنابراین:</p>
<p align="right" dir="rtl"><strong>زاویهٔ هر نت = فاصلهٔ آن از نت مبنا × ۳۶۰ ÷ ۱۲۰۰</strong></p>
<p align="right" dir="rtl">برای مثال، ۱۰۰ سنت برابر ۳۰ درجه، ۱۵۰ سنت برابر ۴۵ درجه و ۵۰ سنت برابر ۱۵ درجه روی دایره است. این تناسب، نمایش و انتقال الگوهای فواصل را آسان می‌کند.</p>
<h2 align="right" dir="rtl">گام، نت مبنا و انتقال</h2>
<p align="right" dir="rtl">برای هر الگوی گام، فاصلهٔ هفت نت از نت مبنا و فاصله‌های میان نت‌های پیاپی ثبت شده است. با چرخاندن دایره، نت مبنا تغییر می‌کند و فواصل الگوی انتخابی ثابت می‌مانند.</p>
<p align="right" dir="rtl">این <strong>انتقال محاسباتی گام</strong> را نباید با تمام ویژگی‌های انتخاب مایه، مایه‌گردانی یا تغییر فضای دستگاه در یک اجرای واقعی یکسان دانست.</p>
<h2 align="right" dir="rtl">کُرُن و سُری در محاسبات برنامه</h2>
<p align="right" dir="rtl">در شبکهٔ ۲۴ خانه‌ای برنامه، هر خانه ۵۰ سنت است. برای نمایش نت‌های ریزپرده‌ای، علامت کُرُن و سُری با تغییر محاسباتیِ منفی یا مثبت ۵۰ سنت به کار می‌رود. در اجرای موسیقی ایرانی، فواصل همیشه به این اعداد ثابت محدود نیستند.</p>
<h2 align="right" dir="rtl">نمایش نت روی خطوط حامل</h2>
<p align="right" dir="rtl">نت‌نویسی برنامه با توجه به گام انتخابی، نت مبنا و چرخش دایره ساخته می‌شود. در بعضی مایه‌ها و انتقال‌ها، علامت‌های ترکیبی یا <strong>سرکلید محاسبه‌شده</strong> پدید می‌آید که لزوماً صورت رایج نت‌نویسی یک دستگاه نیست.</p>
<p align="right" dir="rtl">برای توضیح جزئیات و منابع نت‌نویسی، <a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/docs/dynamic-persian-notation.md">مستندات مربوط به نمایش نت‌ها</a> را بخوانید.</p>
<h2 align="right" dir="rtl">چرا یک گام برای شناخت دستگاه کافی نیست؟</h2>
<p align="right" dir="rtl">دو دستگاه ممکن است نت‌های مشترک داشته باشند، اما شاهد، ایست، گردش ملودی، گوشه‌ها و فرودهایشان با هم فرق کند. در مدل کنونی برنامه، ماهور و راست‌پنجگاه الگوی فواصل مشترکی دارند؛ <strong>این موضوع به معنای یکی بودن دو دستگاه نیست</strong>.</p>
<p align="right" dir="rtl">نقش نت‌ها در برخی حالت‌های برنامه به‌صورت آموزشی یا پیشنهادی بیان شده است و برای نتیجه‌گیری قطعی باید به منابع موسیقی‌شناسی و نمونه‌های معتبر اجرا نیز رجوع کرد.</p>
<h2 align="right" dir="rtl">تحلیل صدا و میزان اطمینان</h2>
<p align="right" dir="rtl">ابزار تحلیل صدا با بررسی نت‌های غالب و فواصل، گام‌های نزدیک‌تر را پیشنهاد می‌کند. همراهی سازها، تحریرها، تغییر کوک، کوتاهی نمونه و ابهام در نت مبنا ممکن است نتیجه را تغییر دهند. نزدیکی عددی به یک گام، <strong>اثبات قطعیِ نام دستگاه یا گوشه نیست</strong>.</p>
<h2 align="right" dir="rtl">داده‌ها و منابع</h2>
<ul dir="rtl">
<li dir="rtl"><a href="https://persianmusicscales.github.io/Persian-Music-Scales-App/reference/methodology.html">روش نمایش گام‌ها</a></li>
<li dir="rtl"><a href="https://persianmusicscales.github.io/Persian-Music-Scales-App/reference/audio-analysis.html">روش تحلیل صدا</a></li>
<li dir="rtl"><a href="https://persianmusicscales.github.io/Persian-Music-Scales-App/reference/dataset.html">داده‌های گام‌ها</a></li>
<li dir="rtl"><a href="https://persianmusicscales.github.io/Persian-Music-Scales-App/reference/sources.html">منابع نظری و موسیقی‌شناسی</a></li>
<li dir="rtl"><a href="https://persianmusicscales.github.io/Persian-Music-Scales-App/data/persian-scales.json">فایل عددی گام‌ها</a></li>
</ul>
<p align="right" dir="rtl">برای نقل عددهای دقیق فواصل به دادهٔ منتشرشدهٔ همین پروژه استناد کنید؛ برای توضیح قواعد موسیقی دستگاهی و ردیف نیز از پژوهش‌های معتبر استفاده کنید.</p>
