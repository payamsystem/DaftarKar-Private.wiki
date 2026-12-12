<html><body>
<!--StartFragment--><h1><span>پلتفرم‌ها و انتشار</span></h1><p><span>هدف DaftarKar پشتیبانی از شش پلتفرم Web/PWA، Windows، Linux، Android، macOS و iOS است. مشترک بودن کد یا موفقیت Build به‌تنهایی به معنی انتشار رسمی یا آماده بودن نصب برای کاربران نیست.</span></p><h2><span>وضعیت انتشار — 2026-12-12</span></h2>
پلتفرم | وضعیت فعلی | مراحل باقی‌مانده
-- | -- | --
Web/PWA | نسخه web/v1.0.0 منتشر شده است. ZIP مخصوص cPanel در Run #289 اعتبارسنجی شده است. | فعال‌سازی immutability برای Releaseهای آینده و تطبیق SHA استقرار
Windows | نسخه windows/v1.0.0 منتشر و immutable شده است. آزمون نصب، ارتقا و حفظ داده موفق بوده است. | آزمون دستی نهایی و آماده‌سازی MSIX فروشگاهی
Linux | نسخه linux/v1.0.0 منتشر و immutable شده است. AppImage و DEB ساخته شده و Debian smoke test موفق بوده است. | ثبت توزیع و نوع بسته نصب‌شده و آزمون سازگاری توزیع‌های دیگر
Android | APK و آزمون Emulator موفق بوده‌اند. نسخه پیکربندی‌شده 1.1.2 است. | امضای Production و آماده‌سازی بسته فروشگاهی
macOS | DMG آزمایشی تولید می‌شود؛ بدون امضا و Notarization | Developer ID، امضا و Notarization یا مسیر Mac App Store
iOS | Build، نصب و اجرای Simulator موفق است؛ IPA واقعی وجود ندارد. | Signing، Provisioning، ساخت IPA و آزمون دستگاه واقعی

<h2><span>تفاوت Build، CI، Release و نصب</span></h2><ol start="1"><li><p><strong><span>Build:</span></strong><span> تولید فایل خروجی برنامه.</span></p></li><li><p><strong><span>CI:</span></strong><span> بررسی خودکار کد، تست‌ها و بسته‌های تولیدشده.</span></p></li><li><p><strong><span>Release:</span></strong><span> انتشار رسمی فایل‌ها همراه نسخه، اطلاعات منبع و checksum.</span></p></li><li><p><strong><span>نصب واقعی:</span></strong><span> نصب و بررسی برنامه روی دستگاه یا سیستم‌عامل هدف.</span></p></li></ol><p><span>موفقیت هر مرحله به‌تنهایی موفقیت مراحل دیگر را ثابت نمی‌کند.</span></p><h2><span>وضعیت داده و همگام‌سازی</span></h2><p><span>DaftarKar معماری Local-First دارد و داده‌ها به‌صورت محلی نگهداری می‌شوند.</span></p><p><span>همگام‌سازی آنلاین و خودکار بین چند دستگاه هنوز سرویس عملیاتی کامل نیست. تا زمان تکمیل Backend، انتقال داده بین نصب‌ها با Backup/Restore انجام می‌شود.</span></p><h2><span>وضعیت مجوز</span></h2><p><span>PR شماره 25 برای تغییر هویت توسعه‌دهنده به Payam System و پیشنهاد مجوز AGPL-3.0-or-later برای کد متعلق به پروژه باز و Draft است.</span></p><p><span>تا زمان ادغام PR، تغییر پیشنهادی در شاخه </span><code><span>main</span></code><span> اعمال نشده و مجوز فعلی آن همچنان MIT است. مجوزهای قبلی و مجوزهای اجزای شخص ثالث باید مطابق شرایط خود حفظ شوند.</span></p><h2><span>منابع رسمی</span></h2><ul><li><p><a href="https://github.com/payamsystem/DaftarKar-Private/releases"><span>GitHub Releases</span></a></p></li><li><p><a href="https://github.com/payamsystem/DaftarKar-Private/actions"><span>GitHub Actions</span></a></p></li><li><p><a href="https://github.com/payamsystem/DaftarKar-Private/blob/main/daftar/docs/PROJECT_STATUS.md"><span>وضعیت پروژه</span></a></p></li><li><p><a href="https://github.com/payamsystem/DaftarKar-Private/blob/main/daftar/docs/PLATFORM_RELEASE_POLICY.md"><span>سیاست انتشار پلتفرم‌ها</span></a></p></li><li><p><a href="https://github.com/payamsystem/DaftarKar-Private/pull/25"><span>PR شماره 25</span></a></p></li></ul><p><span>آخرین وضعیت باید با Releaseها، SHA منبع و نتایج CI تطبیق داده شود. وجود یک قابلیت در مستندات به معنی عملیاتی بودن آن نیست.</span></p><!--EndFragment-->
</body>
</html># پلتفرم‌ها و انتشار

هدف DaftarKar پشتیبانی از شش پلتفرم Web/PWA، Windows، Linux، Android، macOS و iOS است. مشترک بودن کد یا موفقیت Build به‌تنهایی به معنی انتشار رسمی یا آماده بودن نصب برای کاربران نیست.

## وضعیت انتشار — 2026-12-12

| پلتفرم | وضعیت فعلی | مراحل باقی‌مانده |
|---|---|---|
| Web/PWA | نسخه `web/v1.0.0` منتشر شده است. ZIP مخصوص cPanel در Run #289 اعتبارسنجی شده است. | فعال‌سازی immutability برای Releaseهای آینده و تطبیق SHA استقرار |
| Windows | نسخه `windows/v1.0.0` منتشر و immutable شده است. آزمون نصب، ارتقا و حفظ داده موفق بوده است. | آزمون دستی نهایی و آماده‌سازی MSIX فروشگاهی |
| Linux | نسخه `linux/v1.0.0` منتشر و immutable شده است. AppImage و DEB ساخته شده و Debian smoke test موفق بوده است. | ثبت توزیع و نوع بسته نصب‌شده و آزمون سازگاری توزیع‌های دیگر |
| Android | APK و آزمون Emulator موفق بوده‌اند. نسخه پیکربندی‌شده 1.1.2 است. | امضای Production و آماده‌سازی بسته فروشگاهی |
| macOS | DMG آزمایشی تولید می‌شود؛ بدون امضا و Notarization | Developer ID، امضا و Notarization یا مسیر Mac App Store |
| iOS | Build، نصب و اجرای Simulator موفق است؛ IPA واقعی وجود ندارد. | Signing، Provisioning، ساخت IPA و آزمون دستگاه واقعی |

## تفاوت Build، CI، Release و نصب

1. **Build:** تولید فایل خروجی برنامه.
2. **CI:** بررسی خودکار کد، تست‌ها و بسته‌های تولیدشده.
3. **Release:** انتشار رسمی فایل‌ها همراه نسخه، اطلاعات منبع و checksum.
4. **نصب واقعی:** نصب و بررسی برنامه روی دستگاه یا سیستم‌عامل هدف.

موفقیت هر مرحله به‌تنهایی موفقیت مراحل دیگر را ثابت نمی‌کند.

## وضعیت داده و همگام‌سازی

DaftarKar معماری Local-First دارد و داده‌ها به‌صورت محلی نگهداری می‌شوند.

همگام‌سازی آنلاین و خودکار بین چند دستگاه هنوز سرویس عملیاتی کامل نیست. تا زمان تکمیل Backend، انتقال داده بین نصب‌ها با Backup/Restore انجام می‌شود.

## وضعیت مجوز

PR شماره 25 برای تغییر هویت توسعه‌دهنده به Payam System و پیشنهاد مجوز AGPL-3.0-or-later برای کد متعلق به پروژه باز و Draft است.

تا زمان ادغام PR، تغییر پیشنهادی در شاخه `main` اعمال نشده و مجوز فعلی آن همچنان MIT است. مجوزهای قبلی و مجوزهای اجزای شخص ثالث باید مطابق شرایط خود حفظ شوند.

## منابع رسمی

- [[GitHub Releases](https://github.com/payamsystem/DaftarKar-Private/releases)](https://github.com/payamsystem/DaftarKar-Private/releases)
- [[GitHub Actions](https://github.com/payamsystem/DaftarKar-Private/actions)](https://github.com/payamsystem/DaftarKar-Private/actions)
- [[وضعیت پروژه](https://github.com/payamsystem/DaftarKar-Private/blob/main/daftar/docs/PROJECT_STATUS.md)](https://github.com/payamsystem/DaftarKar-Private/blob/main/daftar/docs/PROJECT_STATUS.md)
- [[سیاست انتشار پلتفرم‌ها](https://github.com/payamsystem/DaftarKar-Private/blob/main/daftar/docs/PLATFORM_RELEASE_POLICY.md)](https://github.com/payamsystem/DaftarKar-Private/blob/main/daftar/docs/PLATFORM_RELEASE_POLICY.md)
- [[PR شماره 25](https://github.com/payamsystem/DaftarKar-Private/pull/25)](https://github.com/payamsystem/DaftarKar-Private/pull/25)

آخرین وضعیت باید با Releaseها، SHA منبع و نتایج CI تطبیق داده شود. وجود یک قابلیت در مستندات به معنی عملیاتی بودن آن نیست.