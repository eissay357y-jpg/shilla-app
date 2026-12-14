# تطبيق شِلّة — نسخة بداية

هذا مشروع Flutter مبدئي لتطبيق محادثة جماعية باسم «شِلّة»، بألوان كحلي/ذهبي، ويشمل:
- دخول باسم وكود غرفة (حروف وأرقام).
- محادثة لحظية عبر Firebase Firestore.
- إرسال صور عبر Firebase Storage.
- أزرار الجمل المتفق عليها، وقائمة أسماء الأعضاء في «حطيت عليه».
- إدخال نص حر بحد أقصى 10 كلمات، وخانة «بعد» بحد أقصى 7 أحرف.

## مهم قبل التشغيل
هذا ليس APK جاهزًا بعد. يلزم إعداد مشروع Firebase وربطه بالتطبيق، وإضافة إعدادات Android، ثم بناء APK. لا تضع مفاتيح أو كلمات مرور في الكود العام.

## خطوات التجهيز
1. ثبّت Flutter و Android Studio على كمبيوتر.
2. أنشئ مشروع Firebase من https://console.firebase.google.com
3. فعّل Authentication > Anonymous.
4. أنشئ Cloud Firestore وفعّل Firebase Storage.
5. ثبّت FlutterFire CLI ثم نفّذ:
   - `dart pub global activate flutterfire_cli`
   - `flutterfire configure`
   سيُنشئ ملف `lib/firebase_options.dart` ويضبط المنصات.
6. عدّل `main.dart` ليستخدم `Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform)` وأضف import لملف firebase_options.dart إذا لزم.
7. نفّذ `flutter pub get`.
8. ابنِ APK بالأمر `flutter build apk --release`.
9. ستجد الملف غالبًا في `build/app/outputs/flutter-apk/app-release.apk`.

## ملاحظات مهمة
- هذه نسخة تأسيسية وليست جاهزة للنشر العام.
- حد العشرة أعضاء، صلاحية المشرف، ملفات الصور الشخصية، والإشعارات الفعلية تحتاج استكمال قواعد Firestore/Storage ووظائف موثوقة على الخادم. لا تعتمد على إخفاء الأزرار وحده كحماية.
- الإيقاف الإداري يجب أن يكون مفروضًا من قواعد الخادم/Cloud Functions حتى لا يستطيع العضو تجاوزه.
- لا توجد استضافة سيرفر مضمنة؛ Firebase هو backend سحابي يحتاج أن تنشئه أنت وتربطه.
