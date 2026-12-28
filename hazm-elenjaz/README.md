# حزم الإنجاز — فواتير المطاعم

- الإرسال العام: index.html (كتابة فقط، المرسل يشوف رقم مرجعي بس)
- الأدمن: admin.html (بريد وكلمة مرور، الأرقام هنا بس)

## خطوات Firebase Console المطلوبة مرة واحدة (مشروع amu-shrimbo)
1. Firestore Database ← Rules: الصق محتوى firestore.rules كاملًا (مدمج مع قواعد المنيوهات الحالية) واضغط Publish.
2. Authentication ← Sign-in method: فعّل Email/Password لو مش مفعلة.
3. Authentication ← Users: أنشئ مستخدم الأدمن ببريد شاهينو وكلمة مرور يختارها هو.
4. Authentication ← Settings ← Authorized domains: ضيف abdullahshahino23-lgtm.github.io لو مش موجود.
5. Google Cloud Console ← APIs & Services ← Credentials ← مفتاح الويب: ضيف abdullahshahino23-lgtm.github.io/* في HTTP referrers لو مش موجود، من غير حذف أي referrer حالي.
6. افتح admin.html وسجل دخول، ضيف المطاعم، وبعدين ابعت رابط الإرسال.
