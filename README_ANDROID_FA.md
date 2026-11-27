# پلتفرم اندرویدی پیش‌بینی نقص نرم‌افزار

این بسته فقط برای ساخت نسخه Android تنظیم شده است. کد رابط کاربری Flutter و هسته پژوهشی Python/FastAPI حفظ شده‌اند.

## قابلیت‌های موجود در سورس
- داشبورد فارسی
- بارگذاری فایل CSV از دستگاه
- آموزش پنج مدل: Random Forest، Extra Trees، Decision Tree، Gradient Boosting و SVM
- معیارهای Accuracy، Precision، Recall، F1 و ROC-AUC
- ماتریس درهم‌ریختگی و نمودار معیارها
- API برای بررسی دیتاست، آموزش، پیش‌بینی و دریافت فراداده مدل

## ساخت APK
نیازمندی‌ها: Flutter stable، Android SDK، Android SDK Platform و Java 17.

### Linux / macOS
```bash
cd frontend
./build_android_release.sh
```

### Windows PowerShell
```powershell
cd frontend
.\build_android_release.ps1
```

خروجی:
`frontend/build/app/outputs/flutter-apk/app-release.apk`

## ساخت خودکار با GitHub Actions
1. محتوای این بسته را در یک مخزن GitHub بارگذاری کنید.
2. به زبانه Actions بروید.
3. گردش‌کار `Build Android APK` را اجرا کنید (یا روی شاخه main پوش کنید).
4. پس از موفقیت، فایل APK را از بخش Artifacts همان اجرای workflow دریافت کنید.

این محیط فعلی فاقد Flutter SDK و Android SDK است و دسترسی شبکه برای دریافت آن‌ها ندارد؛ بنابراین APK نهایی در همین اجرا کامپایل نشده است. گردش‌کار GitHub برای ساخت APK واقعی اضافه شده است.

## اتصال به Backend
Backend در پوشه `backend` قرار دارد و باید روی یک سرور/رایانه در دسترس اجرا شود:
```bash
cd backend
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

در شبیه‌ساز Android، نشانی پیش‌فرض `http://10.0.2.2:8000` است. در گوشی واقعی، از تنظیمات برنامه، IP رایانه/سروری را وارد کنید که Backend روی آن اجرا شده است؛ برای نمونه `http://192.168.1.20:8000` (این فقط نمونه است).

## محدودیت‌های مهم
- این نسخه یک MVP پژوهشی است، نه محصول ممیزی‌شده و تضمین‌شده بدون نقص.
- برای کارکرد آموزش و پیش‌بینی، Backend باید در دسترس باشد؛ مدل یادگیری ماشین داخل APK اجرا نمی‌شود.
- استفاده از HTTP ساده فقط برای شبکه آزمایشگاهی است. برای انتشار عمومی باید HTTPS، احراز هویت، کنترل دسترسی، محدودسازی CORS و مدیریت امن مدل‌ها پیاده‌سازی شود.
- قبل از استفاده پژوهشی، مدل‌ها باید با داده واقعی و پروتکل ارزیابی معتبر آزمایش شوند.
