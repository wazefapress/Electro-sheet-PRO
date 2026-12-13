# ⚡ ElectroSheet PRO | الموسوعة التفاعلية لبيانات وفحص القطع الإلكترونية
## Interactive Electronic Component Datasheet & Testing Encyclopedia

ملاحظة: تم إضافة قطع smd راجع الملفات المرفقة smd.html و ElectroSheet_SMD_PRO_200_Parts.xlsx و smd-parts.json
و ملف ElectroSheet_PRO_Components_Database.xlsx للقطع THT
<!-- Project Badges -->

[![MIT License](https://img.shields.io/github/license/wazefapress/Electro-sheet-PRO?style=for-the-badge&color=blue)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/wazefapress/Electro-sheet-PRO?style=for-the-badge)](https://github.com/wazefapress/Electro-sheet-PRO/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/wazefapress/Electro-sheet-PRO?style=for-the-badge)](https://github.com/wazefapress/Electro-sheet-PRO/network/members)
[![GitHub Issues](https://img.shields.io/github/issues/wazefapress/Electro-sheet-PRO?style=for-the-badge&color=orange)](https://github.com/wazefapress/Electro-sheet-PRO/issues)
[![Pull Requests](https://img.shields.io/github/issues-pr/wazefapress/Electro-sheet-PRO?style=for-the-badge&color=green)](https://github.com/wazefapress/Electro-sheet-PRO/pulls)
[![Last Commit](https://img.shields.io/github/last-commit/wazefapress/Electro-sheet-PRO?style=for-the-badge)](https://github.com/wazefapress/Electro-sheet-PRO/commits/main)
[![Contributors](https://img.shields.io/github/contributors/wazefapress/Electro-sheet-PRO?style=for-the-badge)](https://github.com/wazefapress/Electro-sheet-PRO/graphs/contributors)

[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen?style=for-the-badge)](CONTRIBUTING.md)
[![Code of Conduct](https://img.shields.io/badge/Code_of_Conduct-Community-blue?style=for-the-badge)](CODE_OF_CONDUCT.md)
[![Security Policy](https://img.shields.io/badge/Security-Policy-red?style=for-the-badge)](SECURITY.md)
[![Support](https://img.shields.io/badge/Support-Available-informational?style=for-the-badge)](SUPPORT.md)

[![Live Demo](https://img.shields.io/badge/Live-Demo-success?style=for-the-badge)](https://wazefapress.github.io/Electro-sheet-PRO/)
[![GitHub Repository](https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge&logo=github)](https://github.com/wazefapress/Electro-sheet-PRO)

[العربية](#-العربية) | [English](#-english)

---
App link
https://wazefapress.github.io/Electro-sheet-PRO/
## 🇸🇦 العربية

**ElectroSheet PRO** هو تطبيق ويب تعليمي وتفاعلي متكامل باللغة العربية (`RTL`)، صُمم خصيصاً لمهندسي الإلكترونيات، وفنيي الصيانة، والطلاب؛ لاستعراض أوراق البيانات الفنية (**Datasheets**)، ومخططات الأطراف التفاعلية (**Interactive Pinout**)، وبروتوكولات **الفحص البارد والحار** بالأفوميتر والأوسيلوسكوب، إلى جانب تحليل أسباب التلف، والبدائل المكافئة، والاختبارات التطبيقية السريعة.

### 🌟 أبرز المميزات
* **مخططات أطراف تفاعلية (`Interactive Pinout SVG`):** رسوم هندسية ديناميكية تدعم مختلف التغليفات (`DIP`، `SOIC`، `TO-220`، `TO-92`) مع شرح فوري لوظيفة كل طرف عند النقر عليه.
* **بروتوكولات الفحص البارد والحار:** خطوات عملية منظمة للفحص بدون تغذية (`Cold Testing` على وضع الدايود والأوم) والفحص تحت الجهد (`Hot Testing`) مع تنبيهات السلامة الهندسية ومقارنة القراءات السليمة والتالفة.
* **جلب ذكي للقطع الخارجية:** إمكانية البحث الفوري والتصفية حسب الفئة، مع آلية جلب وتوليد بيانات فنية منظمة (`JSON Schema`) للقطع غير الموجودة محلياً عبر **Gemini API**.
* **مقارنة هندسية وقائمة مفضلة:** مقارنة ما يصل إلى 3 قطع جنباً إلى جنب في جدول متجاوب، وحفظ القطع المفضلة محلياً عبر `localStorage`.
* **اختبارات تفاعلية ودعم PWA:** اختبارات تطبيقية لكل قطعة لقياس الفهم العملي، مع دعم تثبيت التطبيق (`PWA` عبر `Manifest` و `Service Worker` ديناميكيين)، ومشاركة البيانات، وتبديل الوضع الليلي والنهاري.
* **تحسين محركات البحث (`SEO`):** تضمين وسوم `Meta` و `Open Graph` وبيانات مهيكلة بصيغة `Schema.org (JSON-LD)`.

### 🛠️ التقنيات المستخدمة
* **البنية والواجهة:** `HTML5` (مع دعم كامل للغة العربية واتجاه `RTL`) و `CSS3` (تصميم متجاوب، خلفية تحاكي لوحات `PCB`، وإيماءات سحب باللمس).
* **التنسيق والشبكات:** `Tailwind CSS` عبر CDN مع تخصيص الخطوط والألوان والوضع الليلي (`darkMode: 'class'`).
* **البرمجة والتفاعل:** `Vanilla JavaScript (ES6+)` لإدارة الحالة، البحث والتصفية، توليد رسوم `SVG` التفاعلية، إدارة المفضلة والمقارنة والاختبارات، والمشاركة، وتثبيت `PWA`.
* **البيانات:** تكامل مع ** (`gemini-3-flash-preview`) بصيغة `JSON` منظمة وفق `JSON Schema`، إلى جانب قاعدة بيانات مدمجة تضم قطعاً شائعة مثل `NE555` و `IRF540N` و `L7805CV` و `PC817` و `TL431` و `VIPer22A` و `LM358` و `TLP250` و `MBR20100CT` و `ATmega328P`.
* **الخطوط والأيقونات:** خطوط **Cairo** و **JetBrains Mono** من Google Fonts، وأيقونات **Font Awesome** و **Bootstrap Icons**.

### 🚀 التشغيل والنشر على GitHub Pages
1. ارفع ملف `index.html` إلى مستودع على **GitHub**.
2. فعّل **GitHub Pages** من `Settings > Pages` واختر الفرع الرئيسي.
3. أضف ملف قاعدة بيانات القطع `json` الخاص بك في دالة `fetchPartFrom ` داخل `index.html` لتفعيل الجلب الحي للقطع الجديدة.غير المضافة ال. التطبيق العملي 50 قطعة.
4. القطع المضافة لملف json اكثر من 200 قطعة.

### 👨‍💻 المطور
تطوير وتصميم: **هيثم زيدان (Haytham Zeidan)** — [github.com/wazefapress](https://github.com/wazefapress)

---

## 🇬🇧 English

**ElectroSheet PRO** is an interactive educational web application built in Arabic (`RTL`) for electronics engineers, repair technicians, and students. It provides quick access to component **Datasheets**, **Interactive Pinout Diagrams**, **Cold and Hot Testing** procedures using a multimeter and oscilloscope, common **failure causes**, **equivalents**, and **interactive quizzes**.

### 🌟 Key Features
* **Interactive Pinout Diagrams (`SVG`):** Dynamic pinout visuals supporting multiple packages (`DIP`, `SOIC`, `TO-220`, `TO-92`) with instant pin descriptions when clicking any pin.
* **Cold & Hot Testing Workflows:** Step-by-step unpowered checks (`Cold Testing` in diode and resistance modes) and powered checks (`Hot Testing`) with safety warnings and healthy vs. faulty reading comparisons.
* **Smart External Part Fetching:** Instant search and category filtering, plus structured data generation (`JSON Schema`) via **Gemini API** for parts not yet in the built-in catalog.
* **Component Comparison & Favorites:** Compare up to 3 components side by side in a responsive table and bookmark favorite parts locally using `localStorage`.
* **Interactive Quizzes & PWA Support:** Per-part knowledge checks, installable `PWA` support (dynamic `Manifest` and `Service Worker`), sharing via `Web Share API`, and dark/light theme switching.
* **SEO & Structured Data:** Includes `Meta` tags, `Open Graph` tags, and `Schema.org (JSON-LD)` structured metadata.

### 🛠️ Tech Stack
* **Markup & Styling:** `HTML5` (`RTL` Arabic layout) and `CSS3` (responsive layout, custom `PCB`-inspired grid background, and touch swipe navigation).
* **UI & Layout:** `Tailwind CSS` via CDN with custom fonts, colors, and class-based dark mode.
* **Client-Side Logic:** `Vanilla JavaScript (ES6+)` for state management, filtering, dynamic `SVG` pinouts, favorites, comparison tables, quizzes, sharing, and PWA install prompts.
* **AI & Component Data:** Integrated with **Gemini API** (`gemini-3-flash-preview`) using `responseMimeType: "application/json"` and `responseSchema`, paired with a built-in catalog of common parts including `NE555`, `IRF540N`, `L7805CV`, `PC817`, `TL431`, `VIPer22A`, `LM358`, `TLP250`, `MBR20100CT`, and `ATmega328P`.
* **Fonts & Icons:** **Cairo** and **JetBrains Mono** from Google Fonts, plus **Font Awesome** and **Bootstrap Icons**.

### 🚀 Deployment on GitHub Pages
1. Fork or upload `index.html` to a **GitHub** repository.
2. Enable **GitHub Pages** under `Settings > Pages` and select your main branch.
3. To enable live external part generation database, add your `json`file inside `fetchPartFrom` in `index.html`.other than parts inside the app the 50 parts. parts on json file more than 200.

### 👨‍💻 Author
Developed and designed by **Haytham Zeidan** — [github.com/wazefapress](https://github.com/wazefapress)
```[cite: 1]
