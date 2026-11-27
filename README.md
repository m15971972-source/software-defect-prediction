# پلتفرم پیش‌بینی نقص نرم‌افزار

نسخه اولیه قابل توسعه برای Android، Windows و Linux. رابط کاربری با Flutter و هسته یادگیری ماشین با Python/FastAPI پیاده‌سازی شده است.

## قابلیت‌های پیاده‌سازی‌شده
- API سلامت سرویس و فهرست الگوریتم‌ها
- بررسی فایل CSV، ستون‌ها، مقادیر گمشده و پیش‌نمایش داده
- آموزش مدل‌های Random Forest، Extra Trees، Decision Tree، Gradient Boosting و SVM
- پیش‌پردازش عددی/دسته‌ای در Pipeline و جلوگیری از نشت داده با fit شدن پیش‌پردازش فقط روی داده آموزش
- تقسیم stratified آموزش/آزمون، Accuracy، Precision، Recall، F1، ROC-AUC و ماتریس درهم‌ریختگی
- ذخیره مدل آموزش‌دیده و API پیش‌بینی تک‌نمونه‌ای
- رابط Flutter فارسی با تنظیم نشانی API، بارگذاری CSV، آموزش و داشبورد معیارها

## اجرای Backend
نیازمند Python 3.11 یا جدیدتر:

```bash
cd backend
python -m venv .venv
# Linux/macOS:
source .venv/bin/activate
# Windows PowerShell:
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

مستندات API: http://127.0.0.1:8000/docs

یا با Docker از ریشه پروژه:

```bash
docker compose up --build
```

## اجرای Flutter
Flutter SDK و ابزارهای ساخت پلتفرم مربوطه را نصب کنید:

```bash
cd frontend
flutter pub get
flutter run -d windows   # Windows
flutter run -d linux     # Linux
flutter run -d <android-device-id>
```

ساخت خروجی:

```bash
flutter build apk --release
flutter build windows --release
flutter build linux --release
```

در Android Emulator، برای اتصال به API روی میزبان معمولاً از `http://10.0.2.2:8000` استفاده کنید. در گوشی واقعی، نشانی IP محلی رایانه میزبان را وارد کنید و مطمئن شوید هر دو دستگاه در شبکه قابل دسترس هستند. برای انتشار عمومی، HTTPS، احراز هویت و محدودسازی CORS الزامی است.

## قالب داده
فایل CSV باید یک ستون هدف دودویی (مثلاً `bug`) و یک یا چند ستون ویژگی داشته باشد. مقدار هدف باید دقیقاً دو کلاس داشته باشد، مانند `0/1` یا `false/true`. در صفحه برنامه نام ستون هدف را وارد کنید.

## APIهای اصلی
- `GET /health`
- `GET /models`
- `POST /dataset/inspect` (multipart field: `file`)
- `POST /train?target_column=bug&model_name=random_forest` (multipart field: `file`)
- `POST /predict` با بدنه JSON شامل `features`
- `GET /model/metadata`

نمونه درخواست پیش‌بینی:

```json
{
  "features": {
    "loc": 120,
    "cyclomatic_complexity": 14,
    "num_operators": 32
  }
}
```

## محدودیت‌ها و کارهای ضروری پیش از استفاده عملی/دفاع
این نسخه یک MVP اجرایی و نقطه شروع مهندسی است، نه محصول ممیزی‌شده یا «بدون نقص». هنوز باید روی دیتاست واقعی پروژه آزمایش شود. برای پژوهش معتبر، تفکیک زمانی/نسخه‌ای یا cross-project validation، تنظیم ابرپارامترها، کنترل عدم‌توازن کلاس‌ها، تحلیل هزینه خطا، کالیبراسیون احتمال، explainability (مانند SHAP)، ثبت نسخه داده و مدل، مدیریت کاربران، امنیت، لاگ ممیزی، پشتیبان‌گیری و آزمون‌های یکپارچه اضافه شوند. نتایج فعلی تا زمان اجرای واقعی، هیچ ادعای تجربی ندارند.
