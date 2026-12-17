# Gimin-

**وسيط Gemini** · SupportCaro

تضم هذه الخدمة نقطة اتصال واحدة داخل [gemini-proxy](gemini-proxy/). إعدادات الاستضافة والحزمة موجودة داخل المجلد نفسه.

## خريطة الخدمة

- [معالج الطلبات](gemini-proxy/api/gemini.js)
- [تعريف الحزمة](gemini-proxy/package.json)
- [توجيه طلبات Vercel](gemini-proxy/vercel.json)

## الصيانة

يعتمد النشر على موقع الملفات داخل `gemini-proxy/`. حافظ على جذر الخدمة والمسارات المعرّفة في إعدادات Vercel عند تحديث المعالج. تُدار بيانات الاعتماد من بيئة الاستضافة.
