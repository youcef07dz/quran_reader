# Quran Reader

A minimal, offline Quran reader that runs entirely in the browser from a single HTML file.

## English

**Quran Reader** is a lightweight web app (`index.html`) for reading the Quran page by page. It has no build step, no dependencies, and no server — just open the file in any browser.

### Features
- **Page-by-page reading** of 569 pre-rendered pages (`src/koran-0001.webp` … `src/koran-0569.webp`).
- **Swipe / tap navigation** — swipe left/right or use the on-screen tap zones; arrow keys also work.
- **Chapters sidebar** — swipe down (or press ↓) to open a list of all 114 surahs with search by Arabic name, English name, or page number.
- **Night mode** — invert colors for comfortable night reading (toggle button, saved in `localStorage`).
- **Page counter** and **last-page memory** — your position is restored on the next visit.
- **Wrap-around** — turning past the last page loops back to the first.
- **Responsive** — works on phones and desktops.

### Usage
1. Place the page images in a `src/` folder as `koran-0001.webp`, `koran-0002.webp`, … up to `koran-0569.webp`.
2. Open `index.html` in a browser (or serve the folder with any static server).
3. Swipe or tap to navigate; swipe down for chapters; tap ☾ for night mode.

---

# قارئ القرآن

قارئ للقرآن الكريم يعمل بالكامل داخل المتصفح من ملف HTML واحد، بدون اتصال بالإنترنت.

## العربية

**قارئ القرآن** تطبيق ويب بسيط (`index.html`) لقراءة القرآن صفحةً بصفحة. لا يحتاج إلى أي خطوات بناء أو اعتماديات أو خادم — يكفي فتح الملف في أي متصفح.

### المميزات
- **القراءة صفحةً بصفحة** لـ 569 صفحة جاهزة مسبقًا (`src/koran-0001.webp` … `src/koran-0569.webp`).
- **التنقل بالسحب أو النقر** — اسحب لليسار/اليمين أو استخدم مناطق النقر على الشاشة، كما تعمل مفاتيح الأسهم.
- **قائمة السور** — اسحب للأسفل (أو اضغط ↓) لفتح قائمة السور الـ 114 مع بحث بالاسم العربي أو الإنجليزي أو رقم الصفحة.
- **الوضع الليلي** — عكس الألوان للقراءة المريحة ليلًا (زر التبديل، يُحفظ في `localStorage`).
- **عدّاد الصفحات** و**تذكّر موضعك** — يُستأنف مكانك عند الزيارة التالية.
- **دورة مستمرة** — تجاوز آخر صفحة يعود إلى الأولى.
- **متجاوب** — يعمل على الهواتف وأجهزة سطح المكتب.

### طريقة الاستخدام
1. ضع صور الصفحات في مجلد `src/` بالأسماء `koran-0001.webp` و`koran-0002.webp` … حتى `koran-0569.webp`.
2. افتح `index.html` في المتصفح (أو استضف المجلد بأي خادم ملفات ثابت).
3. اسحب أو انقر للتنقل؛ اسحب للأسفل لعرض السور؛ اضغط ☾ للوضع الليلي.
