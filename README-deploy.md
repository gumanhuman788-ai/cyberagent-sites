# CyberAgent Landing Pages — Netlify Deployment

## ما هو جاهز
- **index.html** — صفحة هبوط محاكية (محرّكة — بحث الويب)
- **drive-share.html** — مشاركة ملف Drive
- **telegram-verify.html** — تحقق Telegram
- **netlify.toml** — إعدادات النشر مع redirects (/drive، /telegram)
- **cyberagent-sites.zip** — حزمة جاهزة للرفع (8.4 KB)

## طريقة النشر (اختر واحدة)

### 1. السحب والإفلات (الأسرع)
1. افتح https://app.netlify.com/
2. سجّل الدخول (Google أو GitHub)
3. اسحب ملف `cyberagent-sites.zip` أو المجلد بالكامل إلى منطقة "Deploys"
4. انتظر ~30 ثانية حتى يكتمل النشر
5. ستحصل على رابط مثل: `https://your-site-name.netlify.app`

### 2. GitHub + استضافة تلقائية
```bash
git init
git add .
git commit -m "Add landing pages"
git remote add origin https://github.com/YOUR_USERNAME/cyberagent-sites.git
git push -u origin main
```
ثم اربط المستودع بـ Netlify من لوحة التحكم.

### 3. Netlify CLI (من الطرفية)
```bash
npm install -g netlify-cli
netlify login
netlify deploy --prod --dir=.
```

## الروابط المتوقعة بعد النشر
- الصفحة الرئيسية: `https://your-site.netlify.app/`
- مشاركة Drive: `https://your-site.netlify.app/drive`
- تحقق Telegram: `https://your-site.netlify.app/telegram`

## الاختبار بعد النشر
```bash
curl -I https://your-site.netlify.app/
curl -I https://your-site.netlify.app/drive
curl -I https://your-site.netlify.app/telegram
```
يجب أن تُرجع جميعها HTTP 200.

## الملاحظات
- جميع الصفحات RTL بالعربية
- متجاوبة مع الجوال (viewport meta tag)
- لا تحتوي شعارات Google المقلَّدة (استخدمنا اسم محايد "محرّكة")
