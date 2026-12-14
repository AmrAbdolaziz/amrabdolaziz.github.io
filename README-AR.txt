دليل تشغيل الموقع ونشره
======================
1. فك ضغط ZIP، ثم افتح index.html في متصفحك لمعاينة الموقع.
2. أضف أغلفة الكتب إلى covers وملفات PDF إلى pdf. استخدم أسماء إنجليزية بسيطة مثل book-01.pdf و book-01.jpg.
3. افتح books.js باستخدام Notepad. استبدل السجلات التجريبية ببيانات كتبك. مثال للسجل:
{title:'اسم الكتاب',category:'الفكر السياسي',year:'2026',pages:'200',description:'نبذة عن الكتاب',cover:'covers/book-01.jpg',pdf:'pdf/book-01.pdf',demo:false}
ضع السجل داخل مصفوفة BOOKS بين [ و ] وافصل السجلات بفاصلة. احفظ بترميز UTF-8. الأبحاث تضاف بالطريقة نفسها في ARTICLES.
4. لتعديل السيرة افتح about.html في محرر النصوص وعدّل الفقرات. احذف التنبيهات التجريبية بعد اكتمال البيانات.
5. أنشئ حسابا في github.com ثم مستودعا عاما باسم USERNAME.github.io (استبدل USERNAME باسم حسابك). ارفع محتويات المجلد لا ملف ZIP نفسه: index.html يجب أن يكون في جذر المستودع. استخدم Add file > Upload files ثم Commit changes.
6. في Settings > Pages اختر Deploy from a branch ثم main و / (root) ثم Save. افتح رابط الموقع الذي تعرضه GitHub بعد اكتمال النشر.
7. لإضافة كتاب لاحقا، ارفع ملف PDF والغلاف ثم عدل books.js واحفظ التغيير (Commit changes).
8. الملفات العامة متاحة للجميع؛ ارفع فقط ما تملك حق نشره. إذا رفض المتصفح ملفا كبيرا عند رفعه عبر GitHub، استخدم طريقة رفع أخرى ضمن حدود GitHub أو استضافة خارجية (قد لا يكون التحميل مباشرا حينئذ).
مراجع: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
ملحوظة: لم ترفق كتب أو أغلفة حقيقية؛ لا توجد روابط تحميل وهمية، وتظهر أمثلة معلّمة حتى تضيف أول كتاب حقيقي.
