# Sun Beauty Store 🌸✨

متجر Sun Beauty لمنتجات العناية بالبشرة والشعر ومستحضرات التجميل الطبيعية.

---

## 🚀 تشغيل المشروع محلياً (Local Development)

1. تثبيت الحزم:
```bash
npm install
```

2. تشغيل السيرفر المحلي:
```bash
npm run dev
```

3. بناء نسخة الإنتاج:
```bash
npm run build
```

---

## 🌐 النشر التلقائي عبر GitHub Pages (Auto Deploy)

المشروع جاهز ومُعد بملف Workflow تلقائي (`.github/workflows/deploy.yml`):
- بمجرد رفع الكود على GitHub، يتم بناء ونشر الموقع تلقائياً.
- لتفعيل الرابط على GitHub:
  1. ادخل على مستودع GitHub الخاص بك.
  2. اضغط على **Settings** > **Pages**.
  3. في خانة **Source**، اختر **GitHub Actions**.
  4. سيظهر لك رابط الموقع المباشر (مثل `https://<username>.github.io/<repo-name>/`).
