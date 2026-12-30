<div dir="rtl">

# Aetheria

[English](README.md) | **اردو** | [हिन्दी](README.hi.md) | [العربية](README.ar.md) | [Español](README.es.md)

<img src="public/logo-animated.svg" alt="Aetheria logo" width="120">

[![CI](https://github.com/Abudora-0/Aetheria/actions/workflows/ci.yml/badge.svg)](https://github.com/Abudora-0/Aetheria/actions/workflows/ci.yml)

کانٹینٹ کریئیٹرز کے لیے سوشل میڈیا شیڈولنگ اور اینالیٹکس۔ پوسٹ ایک بار لکھیں، ہر نیٹ ورک کے لیے وقت طے کریں، وہ خود وقت پر شائع ہو، اور جانیں کہ آپ کے لیے کون سے اوقات سب سے اچھے ہیں۔

**لائیو ڈیمو:** https://aetheriia.vercel.app (`demo@aetheria.app` اور `aurora` سے سائن اِن کریں)

## خصوصیات

- ہر نیٹ ورک کے لائیو پریویو، حروف کی گنتی اور ہیش ٹیگ ہائی لائٹ والا کمپوزر
- 24 گھنٹے کا ڈائل اور ہفتے کا ویو، جہاں پوسٹ گھسیٹ کر دوسرے دن پر رکھ سکتے ہیں
- آپ کی اپنی انگیجمنٹ کی تاریخ سے نکالے گئے پوسٹ کرنے کے تجویز کردہ اوقات
- آنے والی پوسٹس کی قطار، الٹی گنتی، دوبارہ کوشش اور منسوخی کے ساتھ
- اینالیٹکس: 7 دن کی اوسط کے ساتھ امپریشنز میں اضافہ، نیٹ ورک کے حساب سے انگیجمنٹ، 7 x 24 وقت کا ہیٹ میپ، باقاعدگی سکور اور CSV ایکسپورٹ
- ہر نیٹ ورک کے لیے OAuth کنکشن، ٹوکن AES-256-GCM سے انکرپٹ اور ختم ہونے سے پہلے ریفریش
- Stripe چیک آؤٹ، کسٹمر پورٹل اور ویب ہکس، ڈیمو کے لیے مصنوعی ادائیگی راستے کے ساتھ

بغیر کسی کنفیگریشن کے چلتا ہے۔ انوائرنمنٹ ویری ایبلز نہ ہوں تو 90 دن کے نمونہ ڈیٹا کے ساتھ ڈیمو موڈ میں شروع ہوتا ہے۔ MongoDB، Stripe، Cloudinary یا کسی سوشل نیٹ ورک کی تفصیلات دینے پر وہ حصہ اصلی ہو جاتا ہے۔

## کن چیزوں سے بنا ہے

Next.js 16، React 19، TypeScript، Tailwind CSS 4، Mongoose کے ساتھ MongoDB، Framer Motion، d3-scale اور d3-shape، jose، bcryptjs، Stripe اور Cloudinary، Vercel پر ہوسٹ کیا گیا۔

## اپنے کمپیوٹر پر چلائیں

<div dir="ltr">

```bash
git clone https://github.com/Abudora-0/Aetheria.git
cd Aetheria
npm install
cp .env.example .env.local   # optional, everything works without it
npm run dev
```

</div>

http://localhost:3000 کھولیں۔

## مزید دستاویزات (انگریزی میں)

- [آرکیٹیکچر اور اینالیٹکس پائپ لائنز](docs/ARCHITECTURE.md)
- [ڈیپلائمنٹ، انوائرنمنٹ ویری ایبلز اور سکرپٹس](docs/DEPLOYMENT.md)

## آئندہ کا منصوبہ

تھریڈز اور کیروسل، ٹیم ورک سپیس اور کردار، باہر جانے والے ویب ہکس، اور مزید نیٹ ورکس (Mastodon، Bluesky، Threads، YouTube Community)۔

## تعاون اور سیکیورٹی

پل ریکویسٹ کھولنے سے پہلے [CONTRIBUTING.md](CONTRIBUTING.md) اور [ضابطۂ اخلاق](CODE_OF_CONDUCT.md) پڑھ لیں۔ سیکیورٹی کے مسائل نجی طور پر بتائیں، طریقہ [SECURITY.md](SECURITY.md) میں لکھا ہے۔

## لائسنس

جملہ حقوق محفوظ ہیں۔ کوڈ پڑھنے کے لیے عوامی ہے، لیکن تحریری اجازت کے بغیر آپ اسے کاپی، تبدیل، دوبارہ تقسیم یا فروخت نہیں کر سکتے۔ دیکھیں [LICENSE](LICENSE)۔

</div>
