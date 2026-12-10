<div align="center">

<img src="docs/assets/logo.svg" width="110" alt="لوگوی آورالیس" />

# آورالیس — Auralis

**پخش‌کننده موسیقی آندروید؛ آفلاین، محلی و محافظت‌شده از حریم خصوصی.**
زیبا به صورت پیش‌فرض، با پشتیبانی کامل از فارسی و راست‌به‌چپ.

Kotlin · Jetpack Compose · Media3 · Room · Hilt

[![Release](https://img.shields.io/github/v/release/habiib-z/auralis?style=flat-square&color=7C5CFF&label=release)](https://github.com/habiib-z/auralis/releases)
[![CI](https://img.shields.io/github/actions/workflow/status/habiib-z/auralis/android.yml?style=flat-square&label=CI&color=43D98B)](https://github.com/habiib-z/auralis/actions/workflows/android.yml)
[![License](https://img.shields.io/github/license/habiib-z/auralis?style=flat-square&color=32D6E0)](LICENSE)
[![Platform](https://img.shields.io/badge/Android-8.0%2B%20%7C%20API%2026%2B-2979FF?style=flat-square&logo=android)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.0-9B6BFF?style=flat-square&logo=kotlin)](https://kotlinlang.org)
[![Stars](https://img.shields.io/github/stars/habiib-z/auralis?style=flat-square&color=FF6FB5)](https://github.com/habiib-z/auralis/stargazers)

[دانلود APK](https://github.com/habiib-z/auralis/releases/latest) · [Release ها](https://github.com/habiib-z/auralis/releases) · [وب‌سایت](https://habiib-z.github.io/auralis/) · [گزارش باگ](https://github.com/habiib-z/auralis/issues) · [English](README.md)

<img src="docs/assets/banner.png" alt="بنر آورالیس" width="100%" />

</div>

---

آورالیس یک پخش‌کننده موسیقی کاملاً آفلاین برای اندروید است. موسیقی‌هایی که
همین حالا روی دستگاه شما هستند را اسکن می‌کند و یک رابط کاربری مدرن و روان
جلوشان می‌گذارد؛ با متن ترانه هم‌زمان‌شده، اکولایزر واقعی، پلی‌لیست هوشمند،
آمار گوش‌دادن و **هفت سیستم طراحی کامل**. بدون حساب کاربری، بدون آنالیتیکس،
بدون آپلود. کتابخانه موسیقی شما هرگز از گوشی‌تان خارج نمی‌شود.

رابط کاربری به **انگلیسی و فارسی** با چیدمان کامل راست‌به‌چپ عرضه می‌شود و
بخش فارسی با فونت **وزیرمتن** (داخل خود اپ) نمایش داده می‌شود، نه فونت
پیش‌فرض سیستم.

## تصاویر اپلیکیشن

<div align="center">

| پخش‌کننده | کتابخانه |
| :---: | :---: |
| <img src="docs/assets/shot-nowplaying.png" width="270" alt="صفحه پخش" /> | <img src="docs/assets/shot-library.png" width="270" alt="صفحه کتابخانه" /> |
| **متن ترانه** | **آمار گوش‌دادن** |
| <img src="docs/assets/shot-lyrics.png" width="270" alt="صفحه متن ترانه" /> | <img src="docs/assets/shot-stats.png" width="270" alt="صفحه آمار" /> |

<sub>پیش‌نمایش‌های گرافیکی مطابق با هویت بصری واقعی آورالیس؛ هر وقت خواستید می‌توانید با اسکرین‌شات واقعی از گوشی خودتان جایگزین کنید.</sub>

</div>

## امکانات

### آفلاین به صورت طراحی‌شده

بدون حساب کاربری، بدون آنالیتیکس، بدون آپلود پس‌زمینه. کتابخانه، آمار و
تنظیمات شما هرگز دستگاه را ترک نمی‌کنند. تنها درخواست شبکه اختیاری، جست‌وجوی
متن ترانه است که خودتان باید فعالش کنید.

### هفت سیستم طراحی، با تعویض لحظه‌ای

هر تم یک هویت بصری کامل است؛ با رنگ‌ها، زبان گوشه‌ها، تایپوگرافی و شخصیت
حرکتی مخصوص خودش. تعویض تم بدون ری‌استارت، کل اپ را بلافاصله رنگ می‌کند:

| تم | حال‌وهوا | رنگ امضا |
| :--- | :--- | :---: |
| **Aurora** *(پیش‌فرض)* | آبی پرانرژی · سیاه و سفید | انتخاب کاربر |
| **Luxury Gold** | سنگ مرمر مشکی · طلایی شامپاینی | ![D9B45B](https://img.shields.io/badge/D9B45B-D9B45B?style=flat-square) |
| **Scandinavian** | کاغذی · سب مریم‌گلی · آرام | ![52796F](https://img.shields.io/badge/52796F-52796F?style=flat-square) |
| **Dynamic** | Material You · هم‌رنگ کاغذدیواری | ![6C8DFF](https://img.shields.io/badge/6C8DFF-6C8DFF?style=flat-square) |
| **Soft UI** | نئومورفیک نرم و بالشی | ![7C9AFF](https://img.shields.io/badge/7C9AFF-7C9AFF?style=flat-square) |
| **AMOLED** | مشکی خالص · بدون نویز | انتخاب کاربر |
| **Experimental** | شیشه فضایی · گرادیانی | ![7C3AED](https://img.shields.io/badge/7C3AED-7C3AED?style=flat-square) |

و در کنار همه این‌ها، هر رنگی که دوست دارید به عنوان رنگ تاکیدی انتخاب کنید:

`#2979FF` آبی · `#9B6BFF` بنفش · `#7C5CFF` وایولت · `#32D6E0` فیروزه‌ای · `#FF6FB5` صورتی · `#FF9E7A` هلویی · `#43D98B` سبز · `#FFA23A` نارنجی · یا یک رنگ کاملاً سفارشی.

### موتور پخش

- سرویس پیش‌زمینه **Media3 / ExoPlayer**
- کنترل‌های media-session، کاور روی صفحه قفل و نوتیفیکیشن
- **تیل Quick Settings** برای پخش/توقف
- **سه ویجت صفحه اصلی**: کوچک، متوسط و بزرگ
- تایمر خواب و **حلقه A–B**
- سرعت پخش، سیک با نگه‌داشتن، سیک‌بار موجی (waveform)

### متن ترانه

- متن جاسازی‌شده: **ID3v2 USLT** و **Vorbis Comments فایل FLAC**
- فایل‌های محلی **`.lrc`**
- جست‌وجوی آنلاین از **lrclib.net** (فقط با اجازه صریح کاربر)
- هایلایت هم‌زمان خط‌ها، خط ترجمه، نمای متن شناور
- ادیتور متن ترانه و اشتراک‌گذاری به صورت تصویر
- پشتیبانی کامل از **فونت فارسی**

### کتابخانه و سازمان‌دهی

- اسکنر سریع **MediaStore** با استثناکردن پوشه‌ها و اسکن خودکار
- پلی‌لیست‌ها، **پلی‌لیست‌های هوشمند** با ادیتور قوانین، آلبوم، خواننده، ژانر و مود
- مرورگر پوشه‌ها
- **تگ‌ادیتور** برای عنوان / خواننده / آلبوم / کاور
- **انتخاب گروهی**: با نگه‌داشتن روی ترانه‌ها چندتایی انتخاب کنید و یک‌جا پخش،
  شافل، صف، افزودن به پلی‌لیست، علاقه‌مندی، اشتراک‌گذاری یا حذف کنید
- جست‌وجوی فازی و بی‌حساس به اعراب (با متن فارسی هم خوب کار می‌کند)

### آمار

- تاریخچه کامل گوش‌دادن
- نمودار گوش‌دادن روزانه
- صفحه **مرور یک‌سال** (Wrapped)

### کنترل صدا

- **اکولایزر** با پریست
- تقویت بیس و تریبل، بالانس کانال
- نرمال‌سازی بلندی صدا
- **ویژوالایزر** لحظه‌ای (مجوزش فقط وقتی فعالش کنید درخواست می‌شود)

### امکانات دیگر

- **برش زنگ گوشی** — هر ترانه‌ای را به زنگ تماس تبدیل کنید
- **بکاپ و بازیابی** در یک فایل، با رمزنگاری اختیاری بر اساس
  passphrase (PBKDF2-HMAC-SHA256 + AES-GCM)
- **حالت رانندگی** — پخش‌کننده ساده و خوانا برای ماشین
- شورتکات اپ، رنگ داینامیک Material You، UI لبه‌به‌لبه

## دانلود

آخرین APK را از صفحه [**Release ها**](https://github.com/habiib-z/auralis/releases) بگیرید:

| | |
| :--- | :--- |
| آخرین نسخه | [v1.0.0](https://github.com/habiib-z/auralis/releases/latest) |
| حداقل اندروید | ۸٫۰ (API 26) |
| اندروید هدف | ۱۵ (API 35) |
| حجم APK | حدود ۴ مگابایت (R8 + کوچک‌سازی منابع) |
| نام پکیج | `com.auralis.player` |

> APK نسخه‌های منتشرشده با کی‌استور توسعه‌دهنده امضا شده‌اند. هنگام نصب،
> اندروید اجازه نصب از مرورگر را می‌خواهد — برای اپ‌های نصب‌شده خارج از
> استور طبیعی است.

## بیلد از سورس

پیش‌نیازها: **JDK 17** و **Android SDK** (API 35).

```bash
git clone https://github.com/habiib-z/auralis.git
cd auralis
echo "sdk.dir=$HOME/Android/Sdk" > local.properties
./gradlew assembleDebug
```

اجرای تست‌ها و لینت:

```bash
./gradlew test lintDebug
```

هر push روی `main` ورک‌فلو GitHub Actions را اجرا می‌کند
([`.github/workflows/android.yml`](.github/workflows/android.yml)):
تست یونیت، لینت، بیلد debug و release با خروجی‌های قابل دانلود. پوش کردن
تگ نسخه (`v*`) هم به‌صورت خودکار یک GitHub Release منتشر می‌کند.

### امضای نسخه Release

بیلدهای release بدون کی‌استور، unsigned می‌مانند. کی‌استور هرگز داخل ریپو
نمی‌آید و از طریق متغیرهای محیطی یا Gradle properties داده می‌شود:

```bash
AURALIS_KEYSTORE=/path/to/keystore.jks
AURALIS_KEYSTORE_PASSWORD=...
AURALIS_KEY_ALIAS=...
AURALIS_KEY_PASSWORD=...
```

## ساختار پروژه

```
app/src/main/java/com/auralis/player/
├── core/            # فرمترها، جست‌وجوی فازی، نرمال‌سازی متن، شورتکات‌ها
├── data/
│   ├── artwork/     # بارگذاری کاور و استخراج پالت رنگ
│   ├── backup/      # بکاپ و بازیابی رمزنگاری‌شده
│   ├── db/          # دیتابیس Room، DAO ها، Entity ها، پلی‌لیست هوشمند
│   ├── lyrics/      # خط لوله متن ترانه محلی/داخلی/آنلاین
│   ├── prefs/       # تنظیمات با DataStore
│   ├── repository/  # ریپازیتوری موسیقی، پلی‌لیست و آمار
│   ├── ringtone/    # برش زنگ
│   ├── scanner/     # اسکنر MediaStore
│   └── tags/        # تگ‌ادیتور
├── di/              # ماژول‌های Hilt
├── domain/model/    # مدل‌های دامنه (آهنگ، آلبوم، قوانین هوشمند…)
├── playback/        # سرویس Media3، افکت‌ها، ویژوالایزر، A–B، تایمر خواب
├── presentation/    # ViewModel ها (کتابخانه، پخش، جست‌وجو، آمار…)
├── ui/
│   ├── components/  # سیک‌بار موجی، مینی‌پلیر، اسکرولر سریع…
│   ├── i18n/        # رشته‌های انگلیسی + فارسی
│   ├── navigation/  # گراف ناوبری و مقصدها
│   ├── screens/     # خانه، کتابخانه، پلی‌لیست‌ها، آمار، تنظیمات، پخش…
│   └── theme/       # ۷ سیستم طراحی، توکن‌ها، تایپوگرافی، پالت‌ها
└── widget/          # ویجت‌های صفحه اصلی
```

## فناوری‌ها

| لایه | فناوری |
| :--- | :--- |
| زبان | Kotlin 2.0.21 (هدف JVM 17) |
| رابط کاربری | Jetpack Compose (BOM 2024.09.00)، Material 3 |
| تزریق وابستگی | Hilt 2.52 + KSP |
| داده | Room 2.6.1 (اسکیمای خروجی‌گرفته)، DataStore Preferences |
| پخش | Media3 1.4.1 (ExoPlayer + MediaSession) |
| تصویر | Coil 2.6.0، Palette API |
| بیلد | Gradle 8.9، R8 + کوچک‌سازی منابع |
| CI | GitHub Actions — تست، لینت، بیلد، انتشار |
| چندزبانه | انگلیسی + فارسی (RTL)، فونت وزیرمتن داخل اپ |

## مشارکت

مشارکت‌ها خوش‌آمدند. برای تغییرات بزرگ، اول یک Issue باز کنید تا قبل از کدنویسی
درباره طراحی صحبت کنیم. قول «آفلاین-اول» را حفظ کنید: بدون ترکر، بدون
آنالیتیکس، بدون درخواست شبکه اجباری.

1. ریپو را Fork کنید
2. برنچ بسازید: `git checkout -b feature/my-feature`
3. تغییرات را اعمال و جایی که لازم است تست اضافه کنید
4. `./gradlew test lintDebug` باید پاس شود
5. یک Pull Request باز کنید

## سوال‌های پرتکرار

**چرا پخش آنلاین / موسیقی استریم ندارید؟**
آورالیس عمداً آفلاین-اول است: فایل‌هایی که خودتان دارید را پخش می‌کند، با صفر
تلمتری. این دقیقاً فلسفه پروژه است.

**اپ داده‌هایم را کجا ذخیره می‌کند؟**
فقط روی خود دستگاه: یک دیتابیس محلی Room برای پلی‌لیست‌ها، تاریخچه و
تنظیمات، به‌علاوه همان media store که دارید. بکاپ هم یک فایل تکی است که
خودتان خروجی می‌گیرید.

**از اینترنت من استفاده می‌کند؟**
فقط اگر جست‌وجوی آنلاین متن ترانه (lrclib.net) را روشن کنید. بقیه چیزها
کاملاً محلی‌اند.

**رابط کاربری چه زبان‌هایی دارد؟**
انگلیسی و فارسی، با چیدمان کامل RTL و تایپوگرافی فارسی‌محور.

## مجوز

تحت مجوز [MIT](LICENSE) منتشر شده — آزاد برای استفاده، تغییر و انتشار، حتی
داخل پروژه‌های خودتان.

## تشکرها

- [Jetpack Compose](https://developer.android.com/compose) و [Media3](https://developer.android.com/media/media3) — استک مدرن اندروید
- [lrclib.net](https://lrclib.net) — دیتابیس آزاد متن ترانه
- [Vazirmatn](https://github.com/rastikerdar/vazirmatn) — فونت فارسی
- هر مشارکت‌کننده و ستاره‌دهنده‌ای که این پروژه را زنده نگه می‌دارد

---

<div align="center">

**Auralis** — موسیقیِ شما، دستگاهِ شما، قوانینِ شما.

<sub>ساخته‌شده با Kotlin و دقت. اگر خوشتان آمد، یک ستاره خیلی معنی دارد.</sub>

</div>
