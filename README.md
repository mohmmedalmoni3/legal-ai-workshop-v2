<div dir="rtl">

<p align="center">
  <img src="docs/readme-hero.gif" alt="Legal AI Workshop — animated hero" width="100%">
</p>

<p align="center">
  <a href="#-نظرة-سريعة">نظرة سريعة</a> •
  <a href="#-المزايا">المزايا</a> •
  <a href="#-التقنيات">التقنيات</a> •
  <a href="#-التشغيل-محليًا">التشغيل</a> •
  <a href="#-لوحة-الإدارة">لوحة الإدارة</a> •
  <a href="#-النشر">النشر</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/RTL-Arabic-071525?style=for-the-badge&logo=googletranslate&logoColor=D8A63A">
  <img src="https://img.shields.io/badge/Node.js-20%2B-071525?style=for-the-badge&logo=nodedotjs&logoColor=D8A63A">
  <img src="https://img.shields.io/badge/Express-5-071525?style=for-the-badge&logo=express&logoColor=D8A63A">
  <img src="https://img.shields.io/badge/MongoDB-Atlas-071525?style=for-the-badge&logo=mongodb&logoColor=D8A63A">
</p>

<h1 align="center">⚖️ Legal AI Workshop</h1>

<p align="center">
  <strong>منصة تسجيل احترافية لورشة متخصصة في الذكاء الاصطناعي والقانون</strong><br>
  واجهة عربية RTL تجمع بين الهوية القانونية، الطابع التقني، وتجربة تسجيل واضحة وسريعة.
</p>

---

## ✦ نظرة سريعة

هذا المشروع عبارة عن منصة ويب متكاملة لتسجيل المشاركين في ورشة:

> **«توظيف أدوات الذكاء الاصطناعي في القانون ومكاتب المحاماة والمحاكم»**

تم تصميم الواجهة بأسلوب **Legal Tech Premium** يعتمد على:

- 🟦 **Navy / Midnight Blue** كقاعدة بصرية تعكس الثقة والاحتراف.
- 🟨 **Gold** كلون أساسي للهوية والإبراز والعناصر التفاعلية.
- 🩶 **Cream** لواجهة نموذج التسجيل لرفع القراءة والوضوح.
- 🔵 لمسات **Electric Blue** لإيصال الجانب التقني والذكاء الاصطناعي.
- ✨ حركة خفيفة ومدروسة للـ Hero والـ Logo والـ AI Orb بدل المبالغة في الأنيميشن.

<p align="center">
  <img src="public/logo.png" alt="Step By Step Training & Consulting" width="150">
</p>

---

## ✦ المزايا

<table>
<tr>
<td width="50%">

### 🎯 واجهة التسجيل
- تصميم عربي RTL بالكامل.
- Responsive للموبايل والتابلت والكمبيوتر.
- عرض المقاعد المتبقية بشكل مباشر.
- منع التسجيل عند إغلاق الورشة أو اكتمال المقاعد.
- التحقق من صحة الحقول قبل الإرسال.
- رسائل نجاح وخطأ واضحة.
- منع تكرار البريد الإلكتروني داخل الورشة.

</td>
<td width="50%">

### 🛡️ Backend & Security
- Node.js + Express.
- MongoDB / Mongoose.
- Helmet للحماية.
- CORS قابل للتهيئة.
- Rate Limiting.
- جلسات إدارة موقعة وآمنة.
- حماية endpoints الخاصة بالإدارة.
- المتغيرات السرية محفوظة داخل `.env`.

</td>
</tr>
<tr>
<td>

### 🧑‍💼 لوحة الإدارة
- تسجيل دخول مخصص للأدمن.
- إحصائيات المقاعد والمسجلين.
- شريط تقدم لنسبة التسجيل.
- تعديل الحد الأقصى للمقاعد.
- فتح / إغلاق التسجيل.
- البحث والتصفية في المسجلين.
- إنشاء وحذف حسابات الأدمن.
- تصدير CSV و JSON.

</td>
<td>

### 🎨 Design System
- هوية بصرية Legal × AI.
- تدرجات Midnight Navy.
- Gold accents.
- بطاقات ذات حدود ناعمة.
- Shadows و Glow محسوبة.
- Micro-interactions.
- Animated hero محلي داخل المستودع.
- شعار الجهة ظاهر ضمن الهوية البصرية.

</td>
</tr>
</table>

---

## ✦ الهوية البصرية

<div align="center">

| اللون | الاستخدام | Hex |
|:---:|:---|:---:|
| 🟦 | Midnight Navy | `#061426` |
| 🟦 | Deep Navy | `#0B2038` |
| 🟨 | Gold | `#D8A63A` |
| 🟨 | Gold Highlight | `#F0C35E` |
| 🩶 | Cream | `#F6F2E8` |
| 🔵 | AI Blue | `#75C8FF` |
| ⬜ | Main Text | `#F5F8FC` |

</div>

> **ملاحظة تصميمية:** تم استخدام الـ Gold كـ accent وليس كخلفية رئيسية، حتى تبقى الواجهة فاخرة وهادئة ولا تتحول إلى تصميم مزدحم.

---

## ✦ بنية المشروع

```text
legal-ai-workshop-v2/
│
├── 📁 public/
│   ├── index.html          # صفحة التسجيل
│   ├── styles.css          # الهوية البصرية + Responsive + Animations
│   ├── app.js              # منطق التسجيل والـ API
│   ├── logo.png            # شعار الجهة
│   ├── admin.html          # لوحة الإدارة
│   ├── admin.css           # تصميم لوحة الإدارة
│   └── admin.js            # منطق لوحة الإدارة
│
├── 📁 docs/
│   └── readme-hero.gif     # Hero Animation الخاصة بالـ README
│
├── server.js               # Express API + MongoDB
├── package.json            # Dependencies & Scripts
├── .env.example            # قالب المتغيرات السرية
├── .gitignore
├── MONGODB_SETUP.md         # إعداد MongoDB Atlas
├── DEPLOY_RENDER.md         # دليل النشر على Render
└── README.md
```

---

## ✦ التقنيات

<div align="center">

**Frontend**

`HTML5` · `CSS3` · `Vanilla JavaScript` · `Responsive RTL`

**Backend**

`Node.js 20+` · `Express 5` · `Mongoose`

**Database**

`MongoDB Atlas`

**Security**

`Helmet` · `CORS` · `Rate Limiting` · `Signed Sessions`

</div>

---

## ✦ التشغيل محليًا

### 1. المتطلبات

- Node.js **20+**
- MongoDB Atlas أو MongoDB متوافق.
- npm.

### 2. تثبيت المشروع

```bash
npm install
```

### 3. إنشاء ملف البيئة

```bash
cp .env.example .env
```

على Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

ثم أضف القيم الحقيقية إلى `.env`:

```env
PORT=3000
MONGODB_URI=mongodb+srv://...
WORKSHOP_ID=ai-law-2026
WORKSHOP_TITLE=توظيف أدوات الذكاء الاصطناعي في القانون ومكاتب المحاماة والمحاكم
WORKSHOP_CAPACITY=100
CORS_ORIGIN=
ADMIN_USERNAME=your_admin
ADMIN_PASSWORD=your_strong_password
ADMIN_SECRET=your_long_random_secret
```

### 4. تشغيل التطبيق

```bash
npm start
```

أو أثناء التطوير:

```bash
npm run dev
```

ثم افتح:

```text
http://localhost:3000
```

> ⚠️ لا ترفع `.env` إلى GitHub. الملف موجود ضمن `.gitignore`.

---

## ✦ لوحة الإدارة

لوحة الإدارة متاحة عبر:

```text
/admin.html
```

وتوفر:

```text
┌──────────────────────────────────────────────┐
│                 DASHBOARD                    │
├────────────┬────────────┬───────────┬────────┤
│ المقاعد    │ المسجلون   │ المتبقي   │ الحالة │
├────────────┴────────────┴───────────┴────────┤
│              نسبة التسجيل                    │
│ ███████████████████░░░░░░░░░░░░              │
├──────────────────────────────────────────────┤
│ إعدادات الورشة                               │
│ تعديل المقاعد  •  فتح/إغلاق التسجيل          │
├──────────────────────────────────────────────┤
│ إدارة الأدمن                                 │
├──────────────────────────────────────────────┤
│ المسجلون • بحث • فلترة • CSV • JSON          │
└──────────────────────────────────────────────┘
```

---

## ✦ API

| Method | Endpoint | الاستخدام |
|:---:|:---|:---|
| `GET` | `/api/health` | فحص حالة الخادم |
| `GET` | `/api/workshop` | بيانات الورشة والمقاعد |
| `POST` | `/api/register` | إنشاء تسجيل جديد |
| `POST` | `/api/admin/login` | تسجيل دخول الأدمن |
| `POST` | `/api/admin/logout` | تسجيل خروج الأدمن |
| `GET` | `/api/admin/summary` | إحصائيات لوحة الإدارة |
| `PATCH` | `/api/admin/workshop` | تعديل إعدادات الورشة |
| `GET` | `/api/admin/registrations` | جلب التسجيلات |
| `GET` | `/api/admin/registrations.csv` | تصدير CSV |
| `GET` | `/api/admin/registrations.json` | تصدير JSON |

---

## ✦ الحماية والاعتمادية

المشروع لا يعتمد على الواجهة فقط في التحقق؛ الـ Backend يعيد التحقق من البيانات قبل التخزين.

يشمل ذلك:

- التحقق من الحقول والأنواع والأطوال.
- منع تجاوز سعة الورشة.
- منع البريد المكرر.
- Rate limiting على الطلبات.
- Helmet.
- CORS configurable.
- حماية عمليات الإدارة.
- عدم تخزين أسرار الاتصال داخل الكود.
- منع حذف حساب الأدمن الحالي أو الأدمن الأساسي المعرّف في البيئة.

---

## ✦ النشر على Render

المشروع مجهز للنشر كـ **Node.js Web Service**.

الإعدادات الأساسية:

```text
Runtime:       Node
Build Command: npm install
Start Command: npm start
Health Check:  /api/health
```

أهم Environment Variables:

```env
MONGODB_URI=...
WORKSHOP_ID=ai-law-2026
WORKSHOP_TITLE=...
WORKSHOP_CAPACITY=100
CORS_ORIGIN=https://your-app.onrender.com
ADMIN_USERNAME=...
ADMIN_PASSWORD=...
ADMIN_SECRET=...
NODE_VERSION=20
```

للتفاصيل الكاملة راجع:

- [`MONGODB_SETUP.md`](MONGODB_SETUP.md)
- [`DEPLOY_RENDER.md`](DEPLOY_RENDER.md)

---

## ✦ تجربة التصميم والـ Animation

الـ Hero الحالي يستخدم:

```text
Midnight Navy
      ↓
Radial Blue Glow
      ↓
Gold Accent
      ↓
AI Blue Highlight
      ↓
Cream Registration Card
```

والـ UI يحتوي على Micro-interactions مثل:

- حركة Floating للشعار.
- Glow متغير حول الشعار.
- Shine sweep على الشعار.
- حركة Gradient في الـ Hero.
- Glow للنصوص المهمة.
- Hover transitions للأزرار.
- Animated AI Orb.
- انتقالات ناعمة للـ Progress Bar.

كما تمت إضافة:

```text
docs/readme-hero.gif
```

ليظهر المشروع بشكل متحرك وأنيق مباشرة داخل GitHub README.

---

## ✦ تحسينات مقترحة مستقبلًا

- 📅 إضافة التاريخ والوقت والمكان الحقيقي للورشة.
- 🗺️ إضافة رابط Google Maps.
- 📧 إرسال رسالة تأكيد تلقائية بعد التسجيل.
- 🎟️ توليد QR / Registration Ticket.
- 📱 إرسال WhatsApp confirmation.
- 🧩 إضافة CAPTCHA.
- 📊 رسوم إحصائية متقدمة داخل لوحة الإدارة.
- 🌓 دعم Light / Dark Mode اختياري.
- 🌐 دعم أكثر من لغة.
- 🔐 2FA لحسابات الإدارة.

---

## ✦ ملاحظة مهمة

المشروع يحتوي على بيانات وتجهيزات خاصة بالبيئة المحلية، لذلك قبل النشر:

1. غيّر كلمات المرور التجريبية.
2. أنشئ `ADMIN_SECRET` عشوائيًا وقويًا.
3. تأكد أن `.env` غير مرفوع.
4. استخدم MongoDB Atlas بإعدادات وصول مناسبة.
5. راجع سياسة الخصوصية وشروط التسجيل قبل استخدام النموذج فعليًا.

---

<div align="center">

### ⚖️ LEGAL × AI

**Technology should assist legal professionals — responsibly.**

<br>

<sub>Built with Node.js • Express • MongoDB • Vanilla JS</sub>

<br><br>

<a href="DEPLOY_RENDER.md">🚀 Deployment</a>
&nbsp; • &nbsp;
<a href="MONGODB_SETUP.md">🗄️ MongoDB Setup</a>
&nbsp; • &nbsp;
<a href="public/index.html">🎨 Frontend</a>

</div>

</div>
