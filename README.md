# جمعية فاتين للتايكواندو - وادي زم (Association Fatine Taekwondo)

مشروع الموقع الرسمي مجمّع ومنظم بشكل سهل للرفع على GitHub Pages:

```
fatine-taekwondo/
├── index.html   (الهيكل + CSS + JS + أيقونات SVG مدمجة + إصلاح التجاوب)
├── README.md    (شرح المشروع وطريقة النشر)
└── img/         (جميع الصور والشعارات - 24 صورة)
```

## الإصلاحات المطبقة:
- دمج **HTML + CSS + JS** في ملف واحد **`index.html`**.
- إصلاح مشكل العرض الزائد في الهاتف (`horizontal overflow`) باش ما تبقاش الصفحة تتحرك لليمين.
- استبدال الأيقونات الخارجية بأيقونات **SVG مدمجة** داخل الكود باش يبانو ديما وبدون مشاكل.
- الحفاظ على جميع الصور داخل مجلد **`img/`** منفصل ومنظم.

## طريقة النشر على GitHub Pages:
1. فك الضغط عن ملف ZIP.
2. أنشئ Repository جديد على GitHub (مثلاً `fatine-taekwondo`) واجعله **Public**.
3. اضغط **Add file → Upload files** وارفع `index.html` و `README.md` ومجلد `img/`.
4. اضغط **Commit changes**.
5. ادخل لـ **Settings → Pages** واختر Branch: `main` ثم `/(root)` واضغط **Save**.
