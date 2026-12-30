<div dir="rtl">

# Aetheria

[English](README.md) | [اردو](README.ur.md) | [हिन्दी](README.hi.md) | **العربية** | [Español](README.es.md)

<img src="public/logo-animated.svg" alt="Aetheria logo" width="120">

[![CI](https://github.com/Abudora-0/Aetheria/actions/workflows/ci.yml/badge.svg)](https://github.com/Abudora-0/Aetheria/actions/workflows/ci.yml)

جدولة وتحليل منشورات التواصل الاجتماعي لصنّاع المحتوى. اكتب المنشور مرة واحدة، وحدد موعده لكل شبكة، ودعه يُنشر في وقته، واعرف أفضل الساعات لك.

**العرض المباشر:** https://aetheriia.vercel.app (سجّل الدخول بـ `demo@aetheria.app` و`aurora`)

## المزايا

- محرر بمعاينة مباشرة لكل شبكة وعدّاد للأحرف وتمييز للوسوم
- قرص من 24 ساعة وعرض أسبوعي تسحب فيه المنشورات إلى يوم آخر
- أوقات نشر مقترحة محسوبة من سجل تفاعلك
- قائمة المنشورات القادمة مع عد تنازلي وإعادة المحاولة والإلغاء
- تحليلات: نمو مرات الظهور بمتوسط 7 أيام، والتفاعل حسب الشبكة، وخريطة حرارية للأوقات 7 × 24، ودرجة انتظام، وتصدير CSV
- اتصال OAuth لكل شبكة، مع رموز مشفرة بـ AES-256-GCM تُجدَّد قبل انتهائها
- دفع عبر Stripe وبوابة العملاء وwebhooks، مع مسار محاكاة للعرض التجريبي

يعمل دون أي إعداد. دون متغيرات بيئة يبدأ في الوضع التجريبي على بيانات 90 يومًا. وعند إضافة بيانات MongoDB أو Stripe أو Cloudinary أو شبكة اجتماعية يصبح ذلك الجزء حقيقيًا.

## التقنيات

Next.js 16 وReact 19 وTypeScript وTailwind CSS 4 وMongoDB مع Mongoose وFramer Motion وd3-scale وd3-shape وjose وbcryptjs وStripe وCloudinary، مستضاف على Vercel.

## التشغيل محليًا

<div dir="ltr">

```bash
git clone https://github.com/Abudora-0/Aetheria.git
cd Aetheria
npm install
cp .env.example .env.local   # optional, everything works without it
npm run dev
```

</div>

افتح http://localhost:3000.

## مزيد من التوثيق (بالإنجليزية)

- [البنية ومسارات التحليل](docs/ARCHITECTURE.md)
- [النشر ومتغيرات البيئة والأوامر](docs/DEPLOYMENT.md)

## خطط قادمة

السلاسل والمنشورات الدوارة، ومساحات عمل للفرق وأدوار، وwebhooks صادرة، وشبكات أكثر (Mastodon وBluesky وThreads ومجتمع YouTube).

## المساهمة والأمان

اقرأ [CONTRIBUTING.md](CONTRIBUTING.md) و[مدونة السلوك](CODE_OF_CONDUCT.md) قبل فتح طلب دمج. أبلغ عن مشكلات الأمان بشكل خاص كما هو موضح في [SECURITY.md](SECURITY.md).

## الترخيص

جميع الحقوق محفوظة. الشيفرة متاحة للقراءة، لكن لا يجوز نسخها أو تعديلها أو إعادة توزيعها أو بيعها دون إذن مكتوب. انظر [LICENSE](LICENSE).

</div>
