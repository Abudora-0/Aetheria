# Aetheria

[English](README.md) | [اردو](README.ur.md) | **हिन्दी** | [العربية](README.ar.md) | [Español](README.es.md)

<img src="public/logo-animated.svg" alt="Aetheria logo" width="120">

[![CI](https://github.com/Abudora-0/Aetheria/actions/workflows/ci.yml/badge.svg)](https://github.com/Abudora-0/Aetheria/actions/workflows/ci.yml)

कंटेंट क्रिएटर के लिए सोशल मीडिया शेड्यूलिंग और एनालिटिक्स। पोस्ट एक बार लिखें, हर नेटवर्क के लिए समय तय करें, वह अपने आप समय पर प्रकाशित हो, और जानें कि आपके लिए कौन से घंटे सबसे अच्छे हैं।

**लाइव डेमो:** https://aetheriia.vercel.app (`demo@aetheria.app` और `aurora` से साइन इन करें)

## सुविधाएँ

- हर नेटवर्क के लाइव प्रीव्यू, अक्षर गिनती और हैशटैग हाइलाइट वाला कंपोज़र
- 24 घंटे का डायल और हफ़्ते का व्यू, जहाँ पोस्ट को खींचकर दूसरे दिन पर रख सकते हैं
- आपके अपने एंगेजमेंट इतिहास से निकाले गए पोस्ट करने के सुझाए गए समय
- आने वाली पोस्ट की कतार, उलटी गिनती, दोबारा कोशिश और रद्द करने के साथ
- एनालिटिक्स: 7 दिन के औसत के साथ इम्प्रेशन वृद्धि, नेटवर्क के हिसाब से एंगेजमेंट, 7 x 24 समय हीटमैप, नियमितता स्कोर और CSV एक्सपोर्ट
- हर नेटवर्क के लिए OAuth कनेक्शन, टोकन AES-256-GCM से एन्क्रिप्ट और समय से पहले रीफ़्रेश
- Stripe चेकआउट, कस्टमर पोर्टल और वेबहुक, डेमो के लिए नकली भुगतान रास्ते के साथ

बिना किसी कॉन्फ़िगरेशन के चलता है। एनवायरनमेंट वेरिएबल न हों तो 90 दिन के नमूना डेटा के साथ डेमो मोड में शुरू होता है। MongoDB, Stripe, Cloudinary या किसी सोशल नेटवर्क की जानकारी जोड़ने पर वह हिस्सा असली हो जाता है।

## किससे बना है

Next.js 16, React 19, TypeScript, Tailwind CSS 4, Mongoose के साथ MongoDB, Framer Motion, d3-scale और d3-shape, jose, bcryptjs, Stripe और Cloudinary, Vercel पर होस्ट किया गया।

## अपने कंप्यूटर पर चलाएँ

```bash
git clone https://github.com/Abudora-0/Aetheria.git
cd Aetheria
npm install
cp .env.example .env.local   # optional, everything works without it
npm run dev
```

http://localhost:3000 खोलें।

## और दस्तावेज़ (अंग्रेज़ी में)

- [आर्किटेक्चर और एनालिटिक्स पाइपलाइन](docs/ARCHITECTURE.md)
- [डिप्लॉयमेंट, एनवायरनमेंट वेरिएबल और स्क्रिप्ट](docs/DEPLOYMENT.md)

## आगे की योजना

थ्रेड और कैरोसेल, टीम वर्कस्पेस और भूमिकाएँ, बाहर जाने वाले वेबहुक, और ज़्यादा नेटवर्क (Mastodon, Bluesky, Threads, YouTube Community)।

## योगदान और सुरक्षा

पुल रिक्वेस्ट खोलने से पहले [CONTRIBUTING.md](CONTRIBUTING.md) और [आचार संहिता](CODE_OF_CONDUCT.md) पढ़ लें। सुरक्षा से जुड़ी समस्याएँ निजी तौर पर बताएँ, तरीका [SECURITY.md](SECURITY.md) में लिखा है।

## लाइसेंस

सर्वाधिकार सुरक्षित। कोड पढ़ने के लिए सार्वजनिक है, लेकिन लिखित अनुमति के बिना आप इसे कॉपी, बदल, दोबारा वितरित या बेच नहीं सकते। देखें [LICENSE](LICENSE)।
