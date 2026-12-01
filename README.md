# استودیو موسیقی پس‌زمینه فارسی

این پروژه نسخه اندرویدی وب‌اپ «استودیو موسیقی پس‌زمینه» است. برنامه به‌صورت محلی در WebView اجرا می‌شود و برای تولید موسیقی، پیش‌نمایش و ساخت خروجی MP3 به سرور نیاز ندارد.

## ساخت APK

پس از نصب Node.js، Java 21 و Android SDK، متغیرهای `ANDROID_HOME` و `ANDROID_SDK_ROOT` را تنظیم کنید و دستورات زیر را اجرا کنید:

```bash
npm install
npm run build:android
```

فایل نصب debug در مسیر زیر ایجاد می‌شود:

```text
android/app/build/outputs/apk/debug/app-debug.apk
```

برای نصب با ADB:

```bash
adb install -r android/app/build/outputs/apk/debug/app-debug.apk
```

این APK برای نصب مستقیم و تست شخصی است. برای انتشار در Google Play باید یک کلید امضای release بسازید و AAB تولید کنید.

## نکات فنی

سبک‌های چینی، ژاپنی و خاورمیانه‌ای با گام‌های شرقی و صدادهی متناسب به برنامه اضافه شده‌اند.

منطق برنامه در `www/index.html` قرار دارد و کدگذار `lamejs` به‌صورت محلی در `www/vendor/lame.min.js` ذخیره شده است. دانلود خروجی با Blob و لینک استاندارد انجام می‌شود تا در Android WebView نیز کار کند.
