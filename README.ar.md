<div align="center">
  <img src="./assets/logo.png" alt="شعار TeleVault" width="112" />
  <h1>TeleVault</h1>
  <p><strong>مدير ملفات سحابي شخصي لأندرويد يعتمد على التخزين اللامحدود لقناة تيليغرام الخاصة بك</strong></p>

  <p>
    <a href="./README.md">English</a> ·
    <strong>العربية</strong>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
    <img src="https://img.shields.io/badge/Java_11-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 11" />
    <img src="https://img.shields.io/badge/Telegram_Bot_API-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Bot API" />
    <img src="https://img.shields.io/badge/Min_SDK_24-0F172A?style=for-the-badge" alt="Min SDK 24" />
  </p>
</div>

---

<div dir="rtl" align="right">

## لقطات من التطبيق

</div>

<p align="center">
  <img src="./assets/1.jpg" width="150" alt="لقطة شاشة 1" />
  <img src="./assets/2.jpeg" width="150" alt="لقطة شاشة 2" />
  <img src="./assets/3.jpg" width="150" alt="لقطة شاشة 3" />
  <img src="./assets/4.jpg" width="150" alt="لقطة شاشة 4" />
</p>

<p align="center">
  <img src="./assets/5.jpg" width="150" alt="لقطة شاشة 5" />
  <img src="./assets/6.jpg" width="150" alt="لقطة شاشة 6" />
  <img src="./assets/7.jpg" width="150" alt="لقطة شاشة 7" />
</p>

---

<div dir="rtl" align="right">

## نظرة عامة

يحوّل تطبيق **TeleVault** قناتك الخاصة على تيليغرام إلى مساحة تخزين سحابية شخصية متكاملة على أندرويد. يتواصل التطبيق مباشرة مع **Telegram Bot API** ويحتفظ بفهرس محلي دائم للملفات (`Documents/TeleVault/televault_files.txt`) يتيح لك رفع الملفات، معاينتها، تصنيفها، مشاركتها، تنزيلها، وحذفها نهائياً دون أي خوادم وسيطة.

---

## المميزات الرئيسية

- **إعداد البوت من داخل التطبيق:** أدخل `BOT_TOKEN` و`CHAT_ID` مباشرة من صفحة الإعدادات مع اختبار فوري للاتصال دون تعديل الكود.
- **دعم 3 لغات:** واجهة مترجمة بالكامل للإنجليزية والعربية والفرنسية مع تبديل فوري من الإعدادات.
- **رفع الملفات وإلغاء التحميل:** رفع الملفات في الخلفية (حتى 50 ميجابايت وفق حد Telegram Bot API) مع تتبع الحالة وإمكانية الإلغاء.
- **معاينة الوسائط المدمجة:** عارض صور بملء الشاشة قابل للتكبير (`PhotoView`)، صور مصغّرة (`Glide`)، وتشغيل مباشر للفيديوهات.
- **لوحة معلومات وتصفية حسب النوع:** إحصائيات لإجمالي الملفات والمساحة المستخدمة مع بطاقات تصفية فورية (`صور`، `فيديوهات`، `PDF`، `أخرى`).
- **التنزيل والمشاركة الأصلية والحذف الدائم:** تنزيل الملفات إلى `Documents/TeleVault/Download`، المشاركة عبر نظام أندرويد (`FileProvider`)، أو الحذف النهائي من القائمة وقناة تيليغرام معاً.
- **فهرس محفوظ بعد إعادة التثبيت:** تُحفظ بيانات الملفات في `Documents/TeleVault/televault_files.txt`.
- **خصوصية كاملة:** تبقى ملفاتك داخل قناتك الخاصة وتحت تحكم البوت الخاص بك فقط.

---

## آلية العمل

1. **الرفع:** يرسل `TelegramUploader` الملفات عبر طلب `multipart/form-data` إلى `/sendDocument`.
2. **الفهرسة:** يحفظ التطبيق معرّفات `file_id` و`message_id` والبيانات الوصفية في `televault_files.txt`.
3. **التنزيل:** يستعلم `TelegramDownloader` عن مسار التنزيل عبر `/getFile` ثم يحفظ الملف على الجهاز.
4. **الحذف:** يستدعي `TelegramDeleter` نقطة `/deleteMessage` لإزالة الملف نهائياً من القناة.

---

## دليل الإعداد السريع

### 1. إنشاء بوت تيليغرام
1. افتح تيليغرام وابحث عن **`@BotFather`**.
2. أرسل الأمر `/newbot` واختر اسماً ومعرّفاً ينتهي بـ `bot`.
3. انسخ رمز **`BOT_TOKEN`** واحتفظ به بأمان.

### 2. إنشاء قناة خاصة
1. أنشئ **قناة خاصة (Private Channel)** في تيليغرام.
2. أضف البوت كـ **مشرف (Administrator)** مع صلاحيات **نشر الرسائل** و**حذف الرسائل**.

### 3. الحصول على `CHAT_ID`
1. أعد توجيه أي رسالة من قناتك الخاصة إلى **`@userinfobot`**.
2. انسخ رقم المعرّف السالب (مثل `-1001234567890`).

### 4. تشغيل وإعداد التطبيق
1. ابنِ التطبيق عبر Android Studio (`./gradlew assembleDebug`) أو حمّل ملف APK من [الإصدارات](https://github.com/abderrahmane-abt/TeleVault/releases).
2. افتح **الإعدادات**، الصق `BOT_TOKEN` و`CHAT_ID`، اضغط **فحص الاتصال** ثم احفظ.

---

## هيكل المشروع

</div>

```text
TeleVault/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── ic_launcher-playstore.png
│       ├── java/com/moorixlabs/televault/
│       │   ├── MainActivity.java            # الشاشة الرئيسية والإحصائيات
│       │   ├── FilteredFilesActivity.java   # تصفح الملفات حسب التصنيف
│       │   ├── ImageViewerActivity.java     # عارض الصور المكبّر
│       │   ├── SettingsActivity.java        # إعدادات البوت واللغة
│       │   ├── TelegramUploader.java        # خدمة الرفع عبر API
│       │   ├── TelegramDownloader.java      # خدمة التنزيل والتشغيل
│       │   ├── TelegramDeleter.java         # خدمة الحذف من القناة
│       │   ├── TelegramTester.java          # اختبار الاتصال بالبوت
│       │   ├── FileAdapter.java             # محوّل القائمة والصور المصغرة
│       │   ├── CloudFile.java               # نموذج بيانات الملف
│       │   ├── FileUtils.java               # إدارة التخزين والمشاركة
│       │   ├── LocaleHelper.java            # إدارة تبديل اللغات
│       │   └── SettingsUtils.java           # حفظ التفضيلات
│       └── res/                             # الواجهات والموارد (EN/AR/FR)
├── assets/                                  # الشعار ولقطات الشاشة
├── build.gradle.kts
├── settings.gradle.kts
└── LICENSE.txt
```

<div dir="rtl" align="right">

---

## التفاصيل التقنية

- **اللغة وحزمة التطوير:** Java 11 · `minSdk 24` · `compileSdk / targetSdk 36`
- **الواجهة والوسائط:** Material Components، `RecyclerView`، `CardView`، Glide (`4.16.0`)، PhotoView
- **الشبكة والصلاحيات:** `HttpURLConnection`، `FileProvider`، ودعم `MANAGE_EXTERNAL_STORAGE` لإصدارات أندرويد 11+

---

## الترخيص

مرخّص تحت رخصة **MIT** — انظر [`LICENSE.txt`](./LICENSE.txt).

</div>
