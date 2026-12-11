<div align="center">

# ✨ Gemini Unlocker

**ابزار سبک و مدرن برای رفع تحریم Google Gemini با رمزنگاری DNS-over-TLS (DoT)**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20(x64)-0078D6?style=for-the-badge&logo=windows)](https://github.com/sshayanmfard-bit/gemini-unlocker/releases)
[![Built With](https://img.shields.io/badge/Built%20With-x86--64%20Assembly-6366F1?style=for-the-badge)](https://github.com/sshayanmfard-bit/gemini-unlocker/releases)
[![Release](https://img.shields.io/badge/Download-Releases-10B981?style=for-the-badge&logo=github)](https://github.com/sshayanmfard-bit/gemini-unlocker/releases)
[![Source](https://img.shields.io/badge/Source-Closed--Source-EF4444?style=for-the-badge)](https://github.com/sshayanmfard-bit/gemini-unlocker)

</div>

---

> [!CAUTION]
> ### ⚠️ هشدار مهم امنیتی و سلب مسئولیت (Security Disclaimer)
> - **هیچ تضمینی برای امنیت این نرم‌افزار وجود ندارد.**
> - **هیچ اطمینانی نسبت به سرور DNS میانی وجود ندارد** و ترافیک/درخواست‌های DNS شما از طریق یک سرور واسط شخص ثالث عبور می‌کند.
> - استفاده از این ابزار کاملاً **با مسئولیت شخصی خودتان** است و توسعه‌دهنده هیچ تعهدی در قبال حریم خصوصی، امنیت یا پایداری سرویس میانی ندارد.
> - **There is NO guarantee for the security of this tool, and NO trust/assurance regarding the intermediate DNS server. Use at your own risk.**

---

## 🎯 معرفی و کاربرد

**Gemini Unlocker** یک ابزار بسیار سبک (~۷۶ کیلوبایت) برای ویندوز ۶۴ بیتی است که به زبان **اسمبلی خالص (x86-64)** نوشته شده و برای **عبور از تحریم‌ها و محدودیت‌های دسترسی به Google Gemini** طراحی شده است.

این برنامه با یک کلیک، تمام درخواست‌های DNS سیستم را از طریق **DNS-over-TLS (DoT)** رمزنگاری می‌کند و با مسدودسازی پورت ۵۳ خروجی در فایروال ویندوز، از **نشت DNS / IP** جلوگیری می‌کند.

---

## ✨ ویژگی‌ها

- 🚀 **رفع تحریم جمنای با یک کلیک** — اتصال سریع به تونل رمزنگاری‌شده DoT
- 🪟 **رابط کاربری شیشه‌ای مدرن** — طراحی Glassmorphic با افکت Acrylic ویندوز ۱۱
- 📡 **نمایش زنده پینگ (Live Ping)** — نمایش تأخیر واقعی اتصال بر حسب میلی‌ثانیه
- 🛡️ **جلوگیری از DNS/IP Leak** — مسدودسازی خودکار ترافیک خروجی پورت ۵۳ (IPv4 و IPv6) هنگام اتصال
- 🧹 **پاک‌سازی خودکار** — با زدن دکمه **DISCONNECT** یا بستن برنامه (**×**)، تنظیمات DNS قبلی سیستم و قوانین فایروال به‌طور کامل به حالت اولیه برمی‌گردند
- ⚡ **فوق‌العاده سبک و بومی** — نوشته‌شده با اسمبلی x86-64 و بدون نیاز به پیش‌نیاز یا کتابخانه جانبی

---

## 📥 دانلود و نحوه استفاده

> [!NOTE]
> این پروژه **متن‌باز (Open-Source) نیست** و سورس‌کد در این مخزن منتشر نمی‌شود. فایل اجرایی فقط در بخش **Releases** قرار دارد.

1. به بخش [**Releases**](https://github.com/sshayanmfard-bit/gemini-unlocker/releases) بروید و فایل `GeminiUnlocker.exe` را دانلود کنید.
2. برنامه را اجرا کنید (نیاز به دسترسی **Administrator** دارد تا بتواند DNS و قوانین فایروال را مدیریت کند).
3. روی دکمه **CONNECT** کلیک کنید تا وضعیت به **PROTECTED** تغییر کند.
4. پس از پایان کار، حتماً روی **DISCONNECT** کلیک کنید یا برنامه را ببندید (**×**) تا تنظیمات شبکه شما به حالت عادی بازگردد.

---

## 📋 نکات مهم

- هنگام استفاده از DNSهای عمومی/اشتراکی، ممکن است برخی سرویس‌ها (مانند گوگل) به دلیل ترافیک بالای IP مشترک، موقتاً پیام بررسی ربات یا ترافیک غیرمعمول نمایش دهند که با قطع اتصال و رفرش صفحه برطرف می‌شود.
- برای اجرای صحیح، دسترسی Administrator الزامی است.
