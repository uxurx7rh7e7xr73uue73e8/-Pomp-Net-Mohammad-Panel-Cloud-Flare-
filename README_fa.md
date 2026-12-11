<div dir="rtl" align="right">

<div align="center">

<img src="assets/readme/hero.svg" alt="نشان متحرک مداری POMP NET MOHAMMAD" width="100%" />

[![وضعیت ساخت و تست](https://img.shields.io/github/actions/workflow/status/uxurx7rh7e7xr73uue73e8/-Pomp-Net-Mohammad-Panel-Cloud-Flare-/verify.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=BUILD%20%26%20TEST&color=9333ea)](https://github.com/uxurx7rh7e7xr73uue73e8/-Pomp-Net-Mohammad-Panel-Cloud-Flare-/actions/workflows/verify.yml)
[![پلتفرم](https://img.shields.io/badge/PLATFORM-CLOUDFLARE%20WORKERS-f38020?style=for-the-badge&logo=cloudflare&logoColor=white)](#انتشار-روی-cloudflare)
[![مجوز](https://img.shields.io/badge/LICENSE-GPL--3.0-8b5cf6?style=for-the-badge)](LICENSE)

### پنل لبه ابری با هویت اختصاصی POMP NET MOHAMMAD

[🇬🇧 English](README.md) · [مخزن اصلی این نسخه](https://github.com/uxurx7rh7e7xr73uue73e8/-Pomp-Net-Mohammad-Panel-Cloud-Flare-) · [سورس مبدأ](https://github.com/uxurx7rh7e7xr73uue73e8/flash-panel)

<img src="assets/readme/divider.svg" alt="خط جداکننده بنفش متحرک" width="76%" />

</div>

## ✦ هویت و طراحی

رابطی با حال‌وهوای فضای تاریک، مشکی عمیق و بنفش نئونی؛ همراه با نشان اختصاصی مداری، هسته نورانی و حرکت‌های ظریف. نام نمایشی صفحات ورود و پنل **POMP NET MOHAMMAD** است.

نشان متحرک با SVG اختصاصی ساخته شده: حلقه‌های مداری چرخان، هسته صاعقه‌ای درخشان و ستاره‌های چشمک‌زن. اگر کاربر کاهش حرکت را در دستگاه فعال کرده باشد، انیمیشن‌های CSS متوقف می‌شوند.

## ◈ اجزای موجود در مخزن

| بخش | توضیح |
|:--|:--|
| هسته اجرایی | پروژه Cloudflare Workers و handlerهای موجود |
| پنل مدیریت | صفحات، اسکریپت‌ها و رابط مدیریتی پروژه |
| احراز هویت | جریان ورود موجود و پشتیبانی رابط از ورود دومرحله‌ای |
| اشتراک‌ها | مسیرهای اشتراک و منطق تولید پیکربندی موجود |
| نگهداری | تنظیمات، نمایش مصرف، پشتیبان‌گیری و ابزارهای نگهداری |
| هویت بصری | نام POMP NET MOHAMMAD، نشان متحرک و تم بنفش |
| زبان | رابط فارسی و راست‌چین در صفحات برندشده |

این جدول توصیف سورس است؛ به معنی فعال بودن همه پروتکل‌ها یا اتصال‌ها روی یک سرویس عمومی نیست. عملکرد واقعی به Bindingها، Secrets، تنظیمات حساب Cloudflare و تست انتها‌به‌انتها بستگی دارد.

<img src="assets/readme/divider.svg" alt="خط جداکننده بنفش متحرک" width="76%" />

## ⌁ سیستم طراحی

- **رنگ‌ها:** مشکی عمیق، بنفش فضایی و بنفش نئونی.
- **نشان:** هسته صاعقه‌ای با حلقه‌های مداری متحرک.
- **کارت‌ها:** سطوح شیشه‌ای، مرزهای نیمه‌شفاف و درخشش کنترل‌شده.
- **فونت:** استفاده از Vazirmatn داخلی سورس، در بخش‌هایی که از قبل تعبیه شده است.
- **نمایش:** واکنش‌گرا و مناسب صفحه موبایل.
- **حرکت:** انیمیشن SVG و CSS همراه با حالت کاهش حرکت.

## ⚙️ نصب، بررسی و ساخت

پیش‌نیاز: Node.js نسخه 22 یا بالاتر.

```bash
npm ci --legacy-peer-deps
npm run check
npm test
npm run build
```

ورک‌فلو GitHub Actions نصب وابستگی‌ها، بررسی TypeScript، اجرای تست‌های خودکار و Build نهایی را هنگام Push و Pull Request روی شاخه `main` انجام می‌دهد.

## ☁️ انتشار روی Cloudflare

اطلاعات محرمانه حساب Cloudflare، شناسه KV واقعی یا دامنه عمومی تأییدشده داخل این مخزن قرار ندارد. قبل از انتشار باید مقادیر متعلق به حساب خودتان تنظیم شوند.

1. فایل `wrangler.jsonc.example` را بررسی و تنظیم محلی Wrangler را ایجاد کنید.
2. شناسه حساب Cloudflare و Bindingهای KV موردنیاز را تنظیم کنید.
3. دامنه و Route نمونه را با دامنه‌ای که مالک آن هستید جایگزین کنید.
4. رمزها و توکن‌ها را فقط در Wrangler Secrets یا تنظیمات امن Cloudflare ذخیره کنید؛ هرگز آن‌ها را در GitHub Commit نکنید.
5. پس از بررسی تنظیمات، با Wrangler Deploy کنید.
6. صفحه ورود، پنل احراز هویت‌شده، API و لینک‌های اشتراک را روی نسخه زنده آزمایش کنید.

موفقیت CI به‌معنی Deploy روی Cloudflare نیست. دسترسی عمومی، SSL، Route دامنه و اتصال کلاینت باید جداگانه بررسی شوند.

## ⤷ نقشه فایل‌ها

- `src/worker.ts` — نقطه ورود Worker.
- `src/assets/panel/` — HTML، استایل و کد سمت مرورگر پنل.
- `src/assets/login/` — صفحه ورود و کد سمت مرورگر.
- `src/assets/flash-theme.css` — تم POMP که در فرایند Build موجود تزریق می‌شود.
- `assets/readme/` — تصاویر متحرک README.
- `scripts/build.js` — ساخت Worker و پردازش دارایی‌های نهایی.

## © اعتبار و مجوز

این نسخه از سورس پروژه [Flash Panel](https://github.com/uxurx7rh7e7xr73uue73e8/flash-panel) مشتق شده است. اعلان‌های کپی‌رایت، انتساب سازنده اصلی و تعهدات مجوز **GNU GPL-3.0** همچنان معتبر و محفوظ‌اند. برند و تغییرات بصری POMP NET MOHAMMAD جایگزین مجوز یا حقوق سورس مبدأ نمی‌شوند.

متن کامل مجوز در فایل [LICENSE](LICENSE) قرار دارد.

<div align="center">

<img src="assets/readme/divider.svg" alt="خط جداکننده بنفش متحرک" width="76%" />

**POMP NET MOHAMMAD** · قدرت لبه ابری، با هویت بنفش

</div>
