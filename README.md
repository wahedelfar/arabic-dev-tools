# 🧰 أدوات المطور العربي — Arabic Dev Tools

[![GitHub stars](https://img.shields.io/github/stars/wahedelfar/arabic-dev-tools?style=social)](https://github.com/wahedelfar/arabic-dev-tools/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-gold.svg)](LICENSE)
[![Live](https://img.shields.io/badge/Live-arabic--dev--tools.vercel.app-gold)](https://arabic-dev-tools.vercel.app)

![أدوات المطور العربي — ١٢ أداة مجانية في متصفحك](docs/social-preview.png)

**١٢ أداة عملية مجانية ومفتوحة المصدر — معمولة للعربي من الأول، وبتشتغل كلها في المتصفح من غير سيرفر.**

جرّبها حيّة: **https://arabic-dev-tools.vercel.app**

معظم مواقع الأدوات بتتعامل مع العربي وحش: التاريخ الهجري بيطلع غلط، والنص العربي بيبوظ في Base64، والأرقام العربية بتتكسر. هنا كل أداة متظبطة على العربي (UTF-8، تقويم أم القرى، أرقام مشرقية) — وبياناتك ما بتخرجش من جهازك أصلًا، لأن مفيش سيرفر.

## الأدوات

| الأداة | بتعمل إيه |
|---|---|
| [منسّق JSON](https://arabic-dev-tools.vercel.app/tools/json-formatter/) | تنسيق والتحقق من JSON واكتشاف الأخطاء |
| [محوّل التاريخ](https://arabic-dev-tools.vercel.app/tools/hijri-converter/) | تحويل فوري بين الهجري والميلادي |
| [مولّد QR](https://arabic-dev-tools.vercel.app/tools/qr-generator/) | QR Code لأي رابط أو نص مع تحميل PNG |
| [محوّل الصور](https://arabic-dev-tools.vercel.app/tools/image-converter/) | تحويل لـ WebP وضغط الصور في المتصفح |
| [مولّد كلمات المرور](https://arabic-dev-tools.vercel.app/tools/password-generator/) | كلمات مرور قوية عشوائية وآمنة |
| [حاسبة الزكاة](https://arabic-dev-tools.vercel.app/tools/zakat-calculator/) | زكاة المال والذهب والفضة بالنصاب |
| [عدّاد الكلمات](https://arabic-dev-tools.vercel.app/tools/word-counter/) | كلمات وحروف وجمل ووقت قراءة أي نص |
| [Base64](https://arabic-dev-tools.vercel.app/tools/base64/) | تشفير وفك Base64 بدعم عربي كامل |
| [مولّد UUID](https://arabic-dev-tools.vercel.app/tools/uuid-generator/) | معرّفات فريدة v4 بالجملة |
| [أدوات النص العربي](https://arabic-dev-tools.vercel.app/tools/arabic-text/) | إزالة التشكيل والتطويل وتوحيد الحروف والأرقام |
| [حاسبة العمر](https://arabic-dev-tools.vercel.app/tools/age-calculator/) | عمرك بالميلادي والهجري باليوم والشهر |
| [أدوات الروابط](https://arabic-dev-tools.vercel.app/tools/url-tools/) | ترميز وفك ترميز وتحليل أي URL |

## التشغيل عندك

الموقع ملفات ثابتة (HTML/CSS/JS) من غير أي بناء:

```bash
git clone https://github.com/wahedelfar/arabic-dev-tools.git
cd arabic-dev-tools
npx serve .        # أو أي سيرفر ثابت
```

## المساهمة

أهلًا بأي مساهمة: أداة جديدة، إصلاح خطأ، أو تحسين ترجمة. افتح Issue أو Pull Request — الأدوات الجديدة بتنضاف كصفحة واحدة تحت `tools/<slug>/index.html` بنفس القالب.

## English

**Arabic Dev Tools** — 12 free, open-source, browser-only utilities built Arabic-first: JSON formatter, Hijri↔Gregorian converter (Umm al-Qura), QR generator, WebP image converter/compressor, password & UUID generators, zakat calculator, Arabic text cleaner (diacritics/tatweel/digits), word counter, Base64 (UTF-8 safe), age calculator, and URL tools. No server, no tracking — everything runs locally in your browser.

## الرخصة

MIT — © ORVNZA Studio 2026. مكتبة توليد QR مضمّنة: qrcode-generator (Kazuhiko Arase، MIT).

صُنع بواسطة **ORVNZA Studio** — وشوف كمان [HotGPT](https://hotgpt.pro).
