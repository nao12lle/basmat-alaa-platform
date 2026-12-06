بصمات العطاء — تفعيل المشاركة المشتركة (Firebase)
المنصة الآن تعمل بوضعين:

بدون إعداد: تعمل محلياً على جهازك للتجربة.
بعد إعداد Firebase: تظهر جميع مشاركات الطالبات للجميع فوراً.
الخطوات (5 دقائق)
1) إنشاء مشروع Firebase مجاني
افتحي: https://console.firebase.google.com
سجّلي دخول بحساب Google
اضغطي Add project — الاسم: basmat-alaa
ألغِ تفعيل Google Analytics — Create project
2) تفعيل Firestore
من القائمة: Build > Firestore Database > Create database
اختاري Start in test mode — Enable
3) تفعيل Storage (لرفع الصور والصوت والفيديو)
Build > Storage > Get started
اختاري Start in test mode — Next > Done
4) نسخ بيانات الاتصال
Project settings (⚙️) > Your apps > اضغطي أيقونة الويب </>
اسم التطبيق: basmat-web — Register app
انسخي كائن firebaseConfig الذي يظهر
5) لصق البيانات في المنصة
افتحي ملف 
basmat-alaa-platform-shared.html
 وابحثي عن:

text

const firebaseConfig = {
  apiKey: "ضعي-apiKey-هنا",
  ...
الصقي بياناتك مكانها، واحفظي الملف.

6) النشر والمشاركة
ارفعي الملف على Vercel أو أي استضافة، وشاركي الرابط مع الطالبات.
عند فتح الرابط ستظهر علامة «متصل ✓» بجانب إجمالي المشاركات — معناه أن المشاركة المشتركة تعمل.
أي طالبة تنشر، تظهر فوراً عندك وعند زميلاتها.
ملاحظة أمان
وضع Test Mode يعمل 30 يوماً. قبل انتهائه، من Firestore > Rules و Storage > Rules اضبطي:

text

allow read: if true;
allow write: if true;
(مناسب لمبادرة مدرسية مغلقة الرابط — لا تنشري الرابط علناً.)

استكشاف الأخطاء
لا يظهر «متصل»: تأكدي أنك لصقت كل القيم بدون مسافات، وأن Firestore و Storage مفعّلان.
تعذر النشر: تحققي من Rules أعلاه، ومن أن Storage مفعّل.
الملفات الكبيرة: Storage يدعم الصور والصوت والفيديو — في الوضع المحلي الحد 3 ميجابايت فقط.
