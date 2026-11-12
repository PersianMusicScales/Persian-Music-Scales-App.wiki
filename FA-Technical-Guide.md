<p dir="rtl" align="right" lang="fa"><a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/wiki">صفحهٔ اصلی ویکی</a> · <a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/wiki/EN-Technical-Guide"><bdi dir="ltr">English</bdi></a> · <a href="https://persianmusicscales.github.io/Persian-Music-Scales-App/">اجرای برنامه</a></p>
<hr/>
<h1 align="right" dir="rtl">راهنمای فنی برنامه و مخزن گیت‌هاب</h1>
<p align="right" dir="rtl">«گام‌های موسیقی ایرانی» یک برنامهٔ تحت وب است که در <bdi dir="ltr">GitHub Pages</bdi> منتشر می‌شود. کد رابط کاربری، ابزارهای پخش و تحلیل صدا، داده‌های فواصل و مستندات علمی در مخزن اصلی پروژه نگهداری می‌شوند.</p>
<h2 align="right" dir="rtl">فایل‌های مهم پروژه</h2>
<table dir="rtl">
<thead>
<tr>
<th align="right" dir="rtl">فایل یا پوشه</th>
<th align="right" dir="rtl">کاربرد</th>
</tr>
</thead>
<tbody>
<tr>
<td align="right" dir="rtl"><a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/index.html"><code dir="ltr">index.html</code></a></td>
<td align="right" dir="rtl">صفحهٔ اصلی برنامه و نمایش دایرهٔ گام‌ها</td>
</tr>
<tr>
<td align="right" dir="rtl"><a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/src/index.js"><code dir="ltr">src/index.js</code></a></td>
<td align="right" dir="rtl">انتخاب گام، نمایش نت‌ها و کار با دایره</td>
</tr>
<tr>
<td align="right" dir="rtl"><a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/src/audio-analyzer.js"><code dir="ltr">src/audio-analyzer.js</code></a></td>
<td align="right" dir="rtl">رابط ضبط و تحلیل فایل صوتی</td>
</tr>
<tr>
<td align="right" dir="rtl"><a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/src/audio-analyzer.worker.js"><code dir="ltr">src/audio-analyzer.worker.js</code></a></td>
<td align="right" dir="rtl">محاسبات سنگین صوتی در پردازشگر جداگانه</td>
</tr>
<tr>
<td align="right" dir="rtl"><a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/src/key-signature.js"><code dir="ltr">src/key-signature.js</code></a></td>
<td align="right" dir="rtl">ساخت نمایش نت‌ها روی خطوط حامل</td>
</tr>
<tr>
<td align="right" dir="rtl"><a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/src/modal-roles.js"><code dir="ltr">src/modal-roles.js</code></a></td>
<td align="right" dir="rtl">اطلاعات آموزشی دربارهٔ نقش نت‌ها</td>
</tr>
<tr>
<td align="right" dir="rtl"><a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/data/persian-scales.json"><code dir="ltr">data/persian-scales.json</code></a></td>
<td align="right" dir="rtl">اعداد فواصل و زاویه‌های گام‌ها</td>
</tr>
<tr>
<td align="right" dir="rtl"><a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/tree/main/reference"><code dir="ltr">reference/</code></a></td>
<td align="right" dir="rtl">توضیحات مبانی و روش‌های علمی</td>
</tr>
<tr>
<td align="right" dir="rtl"><a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/manifest.json"><code dir="ltr">manifest.json</code></a></td>
<td align="right" dir="rtl">مشخصات نصب برنامه روی دستگاه</td>
</tr>
<tr>
<td align="right" dir="rtl"><a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/service-worker.js"><code dir="ltr">service-worker.js</code></a></td>
<td align="right" dir="rtl">مدیریت ذخیرهٔ فایل‌ها برای استفادهٔ آفلاین</td>
</tr>
</tbody>
</table>
<h2 align="right" dir="rtl">اجرای برنامه روی رایانهٔ شخصی</h2>
<p align="right" dir="rtl">مخزن را دریافت کنید. سپس در پوشهٔ پروژه، به‌جای بازکردن مستقیم فایل <code dir="ltr">index.html</code>، یک وب‌سرور محلی اجرا کنید:</p>
<pre align="left" dir="ltr"><code class="language-bash" dir="ltr">python -m http.server 4173
</code></pre>
<p align="right" dir="rtl">در مرورگر نشانی <code dir="ltr">http://localhost:4173/index.html</code> را باز کنید. برای دسترسی به میکروفن معمولاً محیط امن مانند <code dir="ltr">HTTPS</code> یا <code dir="ltr">localhost</code> لازم است. آغاز پخش صدا نیز در بسیاری از مرورگرها به کلیک یا لمس کاربر نیاز دارد.</p>
<h2 align="right" dir="rtl">سازگاری مرورگر و نصب روی گوشی</h2>
<p align="right" dir="rtl">کارکرد ضبط، انواع فایل صوتی و امکان نصب به نسخهٔ مرورگر و دستگاه بستگی دارد. برنامه در مرورگرهای جدید طراحی شده است، اما پشتیبانی از همهٔ ویژگی‌ها در همهٔ دستگاه‌ها یکسان نیست. برای استفادهٔ آفلاین، برخی فایل‌ها و کتابخانه‌های بیرونی باید قبلاً بارگذاری و ذخیره شده باشند.</p>
<h2 align="right" dir="rtl">کتابخانه‌های دیگر و حقوق استفاده</h2>
<p align="right" dir="rtl">بخشی از کوک‌یاب از پروژهٔ دارای مجوز <bdi dir="ltr">MIT</bdi> متعلق به <bdi dir="ltr">Qiu Xiang</bdi> استفاده می‌کند. کتابخانه‌های صوتی و رابط کاربری خارجی نیز شرایط مجوز جداگانه دارند. <a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/THIRD_PARTY_NOTICES.md">فهرست اطلاعیه‌های حقوقی</a> را مطالعه کنید.</p>
<h2 align="right" dir="rtl">حریم خصوصی و آمار بازدید</h2>
<p align="right" dir="rtl">فایل‌های صوتی در مرورگر تحلیل می‌شوند. صفحهٔ اصلی برای ثبت آمار بازدید از <bdi dir="ltr">Google Analytics</bdi> استفاده می‌کند. این دو کارکرد مستقل‌اند و موضوع رضایت بازدیدکننده برای آمارگیری باید جداگانه بررسی شود.</p>
<h2 align="right" dir="rtl">آزمون‌ها و گزارش مشکلات</h2>
<p align="right" dir="rtl">مخزن دارای آزمون‌های خودکار مرورگری با ابزار <bdi dir="ltr">Playwright</bdi> است؛ موفقیت در انتشار سایت لزوماً به معنی گذر همهٔ آزمون‌ها نیست. ایرادهای معمولی را در <a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/issues">بخش ثبت مشکلات</a> مطرح کنید. برای گزارش آسیب‌پذیری امنیتی از <a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/security/advisories/new">مسیر گزارش محرمانه</a> استفاده کنید.</p>
<p align="right" dir="rtl"><strong>پیوندهای کاربردی:</strong> <a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/README.md">معرفی پروژه در مخزن</a> · <a href="https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/.github/SECURITY.md">سیاست امنیتی</a></p>
