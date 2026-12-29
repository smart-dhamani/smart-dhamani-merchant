# ضماني الذكي للمنشآت (Smart Dhamani for Establishments)

تطبيق ويب مستقل للتجار والمنشآت التجارية فقط (Mobile-First PWA)، منفصل عن تطبيق الأفراد
«ضماني الذكي» بمستودع وتحديثات مستقلة، ومربوط بنفس مشروع Firebase (`smart-dhamani`)
للتزامن مع المستهلك عبر مستندات `transfers/{code}` (روابط قبول DHM-ISS صالحة 24 ساعة، مرة واحدة).

- ملفات التطبيق: `index.html` + `manifest.json` + `sw.js` + `icon.svg`
  + `icon-192.png` + `icon-512.png` (من الشعار المعتمد، خلفية سوداء)
- الشاشات: الرئيسية، إصدار ضمان، السجل، المطالبات، المنشأة
- النشر: GitHub Pages من فرع `main`
  على `https://smart-dhamani.github.io/smart-dhamani-merchant/`

## المطالبات

تبويب المطالبات يعرض لحظياً (`onSnapshot`) مصدرين مدموجين ومرتبين بالأحدث:

1. مطالبات العملاء المشتركة: مجموعة `merchantClaims` بشرط `merchantId == uid` المنشأة.
   تحديث الحالة/الرد يكتب في `merchantClaims/{id}` الحقول `status` و`merchantReply`
   و`updatedAt` فقط، فيصل التحديث للعميل.
2. المطالبات المسجلة يدوياً من المنشأة: `users/{uid}/merchantClaims` كما كانت.

إحصائية «مطالبات مفتوحة» في الرئيسية تشمل المصدرين (كل ما حالته ليست `closed`).
يتطلب هذا أن تسمح قواعد Firestore للمنشأة بقراءة مطالباتها المشتركة وتحديث
الحقول الثلاثة أعلاه فقط.

## تحويله إلى تطبيق أندرويد (Bubblewrap / TWA)

ملف `twa-manifest.json` جاهز في هذا المستودع:
`packageId` هو `com.smartdhamani.merchant` (مقترح — غيّره قبل أول نشر إن أردت،
لأنه لا يتغير بعد النشر على المتجر)، والمضيف `smart-dhamani.github.io`،
وبداية التطبيق `/smart-dhamani-merchant/`، والألوان `#0A5C36`.

الخطوات (على جهازك، بعد نشر النسخة على GitHub Pages والتأكد أن
`manifest.json` و`icon-512.png` يفتحان من الرابط العام):

1. ثبّت JDK 17 وAndroid SDK، ثم Bubblewrap:
   `npm install -g @bubblewrap/cli` ثم `bubblewrap doctor` للتحقق من البيئة.
2. أنشئ مفتاح التوقيع **خارج المستودع** (المسار في `twa-manifest.json` يشير
   إلى `../smart-dhamani-merchant.keystore` أي بجانب مجلد المشروع لا داخله):

   ```
   keytool -genkeypair -v -keystore ../smart-dhamani-merchant.keystore \
     -alias smart-dhamani-merchant -keyalg RSA -keysize 2048 -validity 10000
   ```

   احفظ المفتاح وكلمات مروره في مكان آمن منفصل وانسخه احتياطياً؛ فقدانه يعني
   عدم القدرة على تحديث التطبيق المنشور. **لا ترفع المفتاح ولا كلمات المرور
   إلى GitHub أبداً** — لا مفاتيح سرية في هذا المستودع.
3. من داخل مجلد المشروع شغّل `bubblewrap build` (يقرأ `twa-manifest.json`
   الجاهز؛ لا تشغّل `bubblewrap init` فوقه حتى لا يستبدله)، وأدخل كلمات مرور
   المفتاح عند الطلب. الناتج: `app-release-signed.apk` للتجربة المباشرة
   و`app-release-bundle.aab` للنشر على Google Play.
   عند كل تحديث ارفع `appVersionCode` و`appVersionName` في `twa-manifest.json`
   قبل البناء.
4. استخرج بصمة SHA-256 لمفتاح التوقيع:

   ```
   keytool -list -v -keystore ../smart-dhamani-merchant.keystore \
     -alias smart-dhamani-merchant
   ```

   وانسخ قيمة `SHA256` كما هي (بفواصل `:`).
5. أنشئ ملف `assetlinks.json` بالمحتوى التالي مع استبدال البصمة:

   ```json
   [{
     "relation": ["delegate_permission/common.handle_all_urls"],
     "target": {
       "namespace": "android_app",
       "package_name": "com.smartdhamani.merchant",
       "sha256_cert_fingerprints": ["AA:BB:...:بصمة SHA-256 كاملة"]
     }
   }]
   ```

   **مكان الملف حاسم:** يجب أن يكون على جذر النطاق
   `https://smart-dhamani.github.io/.well-known/assetlinks.json`
   أي في مستودع آخر هو مستودع النطاق `smart-dhamani.github.io` نفسه
   (مجلد `.well-known` في جذره)، **وليس** داخل مستودع هذا التطبيق
   (`/smart-dhamani-merchant/.well-known/` لن يتحقق منه أندرويد).
   إن وُجد ملف assetlinks قائم لتطبيق آخر على الجذر، ادمج هذا العنصر في
   نفس المصفوفة ولا تستبدل الملف. وإن نشرت عبر Google Play مع Play App
   Signing، أضف بصمة مفتاح توقيع المتجر أيضاً إلى نفس القائمة.
6. تحقق أن رابط `/.well-known/assetlinks.json` يفتح علناً بمحتوى JSON، ثم
   ثبّت الـAPK على الجوال: فتح التطبيق دون شريط عنوان المتصفح يعني نجاح
   التحقق (TWA كامل الشاشة)؛ ظهور الشريط يعني خللاً في البصمة أو مكان الملف.
