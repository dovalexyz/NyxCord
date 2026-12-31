<a id="aviso-versao-0-12-1"></a>

> [!WARNING]
> ⚠️ **संस्करण 0.12.1 के बारे में सूचना** — हम 0.12.1 में एक समस्या की जांच कर रहे हैं। फिलहाल 0.12.1 डाउनलोड या उपयोग न करें। **[0.11.0](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe) और पुराने संस्करणों के डाउनलोड वापस आ गए हैं**। 0.11.0 इंस्टॉल करने के बाद, **सेटिंग्स > ऐप के बारे में** में **ऑटो-अपडेट करें** बंद करके स्वचालित अपडेट बंद कर दें।

<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · **हिन्दी** · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>

<div align="center">

<img src="../../assets/logo.png" alt="NyxCord लोगो" width="180">

# 🌙 NyxCord

**आपके अंदाज़ वाला Discord।**

Windows के लिए नेटिव, हल्का और अनुकूलन योग्य Discord क्लाइंट — कांच और बैंगनी neon वाला अपना इंटरफ़ेस, हर जगह एनिमेशन और सिर्फ़ कुछ दर्जन MB RAM।

[![संस्करण 0.11.0](https://img.shields.io/badge/%E0%A4%B8%E0%A4%82%E0%A4%B8%E0%A5%8D%E0%A4%95%E0%A4%B0%E0%A4%A3-0.11.0-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe)
[![Windows 10/11](https://img.shields.io/badge/Windows%2010%2F11-3D00A8?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe)
[![Rust](https://img.shields.io/badge/Rust-8B3DFF?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![मुफ़्त](https://img.shields.io/badge/%E0%A4%AE%E0%A5%81%E0%A4%AB%E0%A4%BC%E0%A5%8D%E0%A4%A4-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe)

[![⬇️ NyxCord डाउनलोड करें](https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20NyxCord%20%E0%A4%A1%E0%A4%BE%E0%A4%89%E0%A4%A8%E0%A4%B2%E0%A5%8B%E0%A4%A1%20%E0%A4%95%E0%A4%B0%E0%A5%87%E0%A4%82-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe)
[![🌐 आधिकारिक वेबसाइट](https://img.shields.io/badge/%F0%9F%8C%90%20%E0%A4%86%E0%A4%A7%E0%A4%BF%E0%A4%95%E0%A4%BE%E0%A4%B0%E0%A4%BF%E0%A4%95%20%E0%A4%B5%E0%A5%87%E0%A4%AC%E0%A4%B8%E0%A4%BE%E0%A4%87%E0%A4%9F-8B3DFF?style=for-the-badge)](https://dovalexyz.github.io/NyxCord-Website/)
[![💬 Discord सर्वर](https://img.shields.io/badge/%F0%9F%92%AC%20Discord%20%E0%A4%B8%E0%A4%B0%E0%A5%8D%E0%A4%B5%E0%A4%B0-3D00A8?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/cRHD6FtTdC)

</div>

> [!NOTE]
> **⚠️ प्रदर्शन संबंधी सूचना**
>
> NyxCord का वर्तमान संस्करण **rust-glass** के असली कांच प्रभावों के कारण थोड़ा भारी हो सकता है, लेकिन यह फिर भी मूल Discord से हल्का है। जल्द ही — और इसमें ज़्यादा समय नहीं लगेगा — हम **NyxCord Lite** जारी करेंगे, उन लोगों के लिए अधिकतम अनुकूलित संस्करण जो प्रदर्शन को सबसे ऊपर रखते हैं। यह कम सुंदर और स्टाइलिश होगा, लेकिन जितना हो सके उतना हल्का चलने के लिए बनाया गया है।

## 📸 झलकियाँ

🎨 **अपने तरीके से अनुकूलित करें: थीम, रंग और इंटरफ़ेस आपके हाथ में हैं।**

<div align="center">

<h3>होम स्क्रीन</h3>

<img src="../../assets/preview/tela-inicial.png" alt="NyxCord — होम स्क्रीन" width="100%">

<h3>सर्वर</h3>

<img src="../../assets/preview/servidor.png" alt="NyxCord — सर्वर" width="100%">

<h3>सेटिंग्स</h3>

<img src="../../assets/preview/configuracoes.png" alt="NyxCord — सेटिंग्स" width="100%">

<h3>3D ग्रह</h3>

<p><em>🌍 आपके सर्वर एक 3D ग्रह की परिक्रमा करते हैं जिसे आप माउस से घुमाते हैं — किसी सर्वर पर क्लिक करें और नए संदेशों वाले चैनल देखें।</em></p>

<img src="../../assets/preview/planeta-3d.png" alt="NyxCord — 3D ग्रह" width="100%">

<h3>थीम स्टोर</h3>

<p><em>🎨 थीम स्टोर: एक लुक चुनें और एक क्लिक में तुरंत लागू करें — पूरा NyxCord अपना रूप बदल लेता है।</em></p>

<img src="../../assets/preview/loja-de-temas.png" alt="NyxCord — थीम स्टोर" width="100%">

<h3>डिफ़ॉल्ट थीम का उदाहरण</h3>

<img src="../../assets/preview/tema-padrao.png" alt="NyxCord — डिफ़ॉल्ट थीम का उदाहरण" width="100%">

</div>

---


---

> 🪟 **फ़िलहाल Windows 10/11**

## ⬇️ डाउनलोड

**[NyxCord-Setup.exe इंस्टॉलर डाउनलोड करें](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe)**

1. इंस्टॉलर डाउनलोड करें।
2. इसे चलाएं और चरणों का पालन करें — इसमें एक मिनट से कम लगता है।
3. NyxCord खोलें और अपने Discord खाते से लॉग इन करें।

कुछ भी निकालने या कुछ और इंस्टॉल करने की ज़रूरत नहीं है। इंस्टॉलर **32 भाषाओं** में उपलब्ध है और, इंस्टॉल करने के बाद, जब तक 0.12.1 की जांच चल रही है, **सेटिंग्स > ऐप के बारे में** में **ऑटो-अपडेट करें** बंद कर दें।

> ⚠️ NyxCord एक **अनौपचारिक** क्लाइंट है, जिसका Discord Inc. से कोई संबंध नहीं है। अनौपचारिक क्लाइंट Discord की सेवा शर्तों का उल्लंघन कर सकते हैं और खाते पर प्रतिबंध या बैन का कारण बन सकते हैं। अपने जोखिम पर उपयोग करें।

---

## ✨ मुख्य विशेषताएं

| | |
|---|---|
| 🎨 **अपना इंटरफ़ेस** | कांच, बैंगनी neon, गोल कोने और हर जगह एनिमेशन — मूल Discord जैसा नहीं लगता |
| 🪶 **सच में हल्का** | Rust में नेटिव, कुछ दर्जन MB RAM, खाली रहते हुए लगभग कोई प्रोसेसर नहीं |
| 🌍 **32 भाषाएं** | नई सुविधाएं ऐप की सभी भाषाओं में अनुवादित होकर आती हैं |
| 🆓 **मुफ़्त** | ऐप के अंदर कोई शुल्क नहीं; Nitro Discord की आधिकारिक वेबसाइट पर ही रहता है |

---

## 🎨 डिज़ाइन और अनुकूलन

- धुंधलापन वाले **कांच के कैप्सूल**, ऊपर क्षैतिज सर्वर और **ब्राउज़र-शैली के टैब**।
- हल्की, ग्रे, गहरी, Onyx और Violet थीम, रंगीन थीम और ग्रेडिएंट व असली अधिकतम रंग वाला **कस्टम थीम निर्माता**।
- सेटिंग्स और होम स्क्रीन के लिए अलग **पृष्ठभूमि छवि**।
- अपने रंग, RGB मोड और 0 से 200% शक्ति के साथ **किनारों पर neon**।
- सरल पारदर्शिता और धुंधलापन: सिर्फ़ तीन नियंत्रण — पारदर्शिता, पृष्ठभूमि धुंधलापन और कैप्सूल मार्जिन।
- सर्वर आइकन के आकार और **ऐप आइकन के 66 प्रकार**, जिनमें 202 देशों के झंडे शामिल हैं।
- **कस्टम फ़ॉन्ट** और आपकी पसंद का टेक्स्ट रंग।
- **दिखावट और लेआउट** को फ़ाइल में सहेजना और लोड करना, ताकि आप अपना लुक दूसरे PC पर ले जा सकें।
- **लेआउट एडिटर** (`Ctrl+Shift+L`): इंटरफ़ेस के किसी भी हिस्से को लाइव ले जाएं, आकार बदलें और रंग बदलें।

## ⚡ रोज़मर्रा की सुविधाएं

- **तेज़ खाता बदलाव**, अन्य खातों से DM और उल्लेख सूचनाओं के साथ।
- लोगों, चैनलों और कॉल के लिए **पसंदीदा**।
- भेजे गए संदेश **दाईं ओर**, मैसेंजर शैली में।
- **कस्टम Rich Presence** (`Ctrl+Shift+R`): छवि, टेक्स्ट, बटन और समय के साथ अपनी गतिविधि बनाएं।
- नेटिव **Fake Voice** और सिर्फ़ आपकी स्क्रीन पर **Fake Message**।
- अनुकूलन योग्य क्लिक ध्वनि, प्रोसेस व्यूअर और छिपे हुए easter eggs।

## 🌍 भाषाएं

NyxCord **32 भाषाएं** बोलता है, जिनमें ब्राज़ीलियाई पुर्तगाली, अंग्रेज़ी, स्पेनिश, फ्रेंच, जर्मन, जापानी और कोरियाई शामिल हैं — और हर नई सुविधा उसी संस्करण में उन सभी में अनुवादित होकर आती है।

---

## 🚀 संस्करण इतिहास

- **0.12.1** — गतिविधि संगीत प्लेयर (seek, अगला/पिछला, रोकें और लिंक कॉपी करें); उल्लेखों के लिए **महत्वपूर्ण** बुलबुला; बातचीत की समयरेखा और मीडिया; आपके सर्वरों के साथ **3D ग्रह** परिक्रमा में; तुरंत लागू होने वाला **थीम स्टोर**; अटैचमेंट में फ़ोटो एडिटर; आधिकारिक लोगो के साथ कस्टम गतिविधि और बिना ID वाला टेस्ट मोड; लेआउट सिर्फ़ चुने गए नाम से सहेजना; खाली चैट, जवाब देते समय क्रैश, थीम में स्थिर बैंगनी और स्थायी सीधा म्यूट ठीक किए गए; कैप्सूल कार्ड बन गया।
- **0.11.0** — गतिविधि संगीत प्लेयर (seek, अगला/पिछला, रोकें और लिंक कॉपी करें); उल्लेखों के लिए **महत्वपूर्ण** बुलबुला; बातचीत की समयरेखा और मीडिया; आपके सर्वरों के साथ **3D ग्रह** परिक्रमा में; तुरंत लागू होने वाला **थीम स्टोर**; अटैचमेंट में फ़ोटो एडिटर; आधिकारिक लोगो के साथ कस्टम गतिविधि और बिना ID वाला टेस्ट मोड; लेआउट सिर्फ़ चुने गए नाम से सहेजना; खाली चैट, जवाब देते समय क्रैश, थीम में स्थिर बैंगनी और स्थायी सीधा म्यूट ठीक किए गए; कैप्सूल कार्ड बन गया।
- **0.10.0** — Music Workspace पूरी तरह हटाया गया (संगीत अलग ऐप **NyxSong** में जाएगा, जल्द ही); चैट अब उछलता या जमता नहीं; अनुकूलन सच में सहेजे जाते हैं; नई सुविधाओं के पॉप-अप सिर्फ़ एक बार; सरल पारदर्शिता और धुंधलापन (तीन नियंत्रण); अलग exe डाउनलोड करके वैकल्पिक स्वचालित अपडेट (ऐप के बारे में में टॉगल); Windows के साथ शुरू होना।
- **0.9.1** — नया पूर्ण इंटरफ़ेस, नया डिज़ाइन किया गया Music Workspace, Rich Presence पैनल, ऐप से ही अपडेट और 32 भाषाओं में इंस्टॉलर।
- **0.8** — हर जगह RGB neon, Music Workspace, दिखावट और लेआउट सहेजना/लोड करना, दाईं ओर संदेश और 202 देशों के झंडे।
- **0.7** — Fake Voice, Fake Message, कस्टम फ़ॉन्ट और 66 ऐप आइकन।
- **0.6** — लेआउट एडिटर और पूर्ण थीम निर्माता।
- **0.5** — अलग पृष्ठभूमियाँ, RGB neon, तेज़ खाता बदलाव और पसंदीदा।
- **0.4** — थीम, पृष्ठभूमि छवि, समायोज्य धुंधलापन और neon।
- **0.3** — सेटिंग्स में कांच।
- **0.2** — NyxCord का जन्म: नाम, लोगो, ब्राउज़र-शैली के टैब और Violet थीम।

---

<div align="center">

### 🌙 NyxCord — DoVale द्वारा बनाया गया

[🌐 आधिकारिक वेबसाइट](https://dovalexyz.github.io/NyxCord-Website/) · [💬 Discord सर्वर](https://discord.gg/cRHD6FtTdC)

</div>
