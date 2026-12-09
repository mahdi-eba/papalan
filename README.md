# پاپالان (Papalan) — نسخهٔ اندروید

بازی وب پاپالان که با Capacitor به اپ اندروید تبدیل می‌شود و APK را GitHub Actions می‌سازد.

## ساخت APK (مرحله به مرحله)
1. در github.com یک مخزن (Repository) تازه بساز، مثلاً `papalan`.
2. همهٔ فایل‌های این پوشه را داخلش آپلود کن (پوشهٔ `.github` هم باید باشد).
3. به تب **Actions** برو. اگر پیام فعال‌سازی دید، دکمهٔ فعال‌سازی را بزن.
4. روی **Build Android APK** و بعد **Run workflow** بزن (با هر push هم خودکار اجرا می‌شود).
5. بعد از ۵ تا ۱۰ دقیقه (تیک سبز) داخل اجرای تمام‌شده پایین صفحه، بخش **Artifacts**، فایل `papalan-apk` را دانلود کن.
6. زیپ را باز کن و `app-debug.apk` را روی گوشی نصب کن (اجازهٔ نصب از منبع ناشناس لازم است).

## آپدیت بازی
فایل `www/index.html` را با نسخهٔ تازهٔ بازی عوض کن و commit کن؛ APK جدید ساخته می‌شود.

## انتشار در Google Play (اختیاری)
1. کلید امضا بساز (فقط یک بار، و فایلش را جایی امن نگه دار):
   `keytool -genkeypair -v -keystore papalan.jks -alias papalan -keyalg RSA -keysize 2048 -validity 10000`
2. فایل را به base64 تبدیل کن: لینوکس/مک `base64 -w0 papalan.jks`، ویندوز `certutil -encode papalan.jks out.txt`.
3. در GitHub: Settings > Secrets and variables > Actions، این ۴ Secret را بساز:
   `KEYSTORE_BASE64` (متن base64)، `KEY_ALIAS` (papalan)، `KEYSTORE_PASSWORD`، `KEY_PASSWORD`.
4. در Actions، **Build signed AAB (Google Play)** را اجرا کن و فایل `papalan-aab` را بگیر.
5. آن را در Google Play Console آپلود کن.

## شناسهٔ اپ
`studio.wingart.papalan` (در `capacitor.config.json` قابل تغییر است؛ بعد از انتشار در Play دیگر عوضش نکن).
