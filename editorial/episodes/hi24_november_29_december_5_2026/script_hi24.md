# LifeeCode Hindi — Episode 24 · Full Script

**Title:** आपकी hospital file किसके पास है — और leak हुई तो आपको कौन बताएगा?
**Subtitle:** Hospital software, data leak और scam call — तीन कदमों वाला आसान rule
**Coverage window:** रविवार 29 नवंबर – शनिवार 5 दिसंबर 2026 (America/New_York)
**Release:** मंगलवार 8 दिसंबर 2026, सुबह 8:00 बजे IST (Monday night US time पर schedule करें)
**Target length:** ~9–10 मिनट (creator intro ~50 sec + main conversation ~8 min + creator outro ~25 sec)
**Assembly order:** Creator intro → NotebookLM main audio (या इस script की recording) → Creator outro

> **Fact rule for this script:** हर fact `verification_log_hi24.md` में दर्ज sources से है, जिन्हें Run B (6 Dec 2026) में दोबारा जाँचा गया। इनके अलावा कोई number या नियम न जोड़ें। Source tags सिर्फ़ review के लिए हैं — बोलें नहीं।
>
> **Wording rules:** (1) Shivam Medisoft के numbers हमेशा "hacker का दावा" के साथ — "data leak हो गया" fact की तरह नहीं। (2) कोई hospital का नाम न लें, न अंदाज़ा लगाएँ। (3) Delhi racket का data एक medicine company के customer records से था, hospital software से नहीं — दोनों stories को जोड़कर न बोलें।
>
> **Editorial rule (sourced नहीं, LifeeCode की सलाह):** "रुकें, ख़ुद call करें, report करें।"

---

## 1. Creator intro (Deveendra — record separately, ~50 sec)

नमस्ते, मैं Deveendra, और आप सुन रहे हैं LifeeCode Hindi — health tech, Hindi में।

सोचिए, आपके phone पर call आता है। "नमस्ते जी, पिछले महीने आपने जो medicine मँगवाई थी, उसके लिए doctor साहब ने एक नया course बताया है।" Caller को आपका नाम पता है, आपकी परेशानी पता है, और आपने कब क्या ख़रीदा — वह भी।

तो सवाल उठता है — उसे यह सब पता कैसे चला?

इसी हफ़्ते दो ख़बरें आईं जो इसी सवाल को छूती हैं। एक — Hyderabad की एक hospital-software company पर hacker का दावा। दूसरी — Delhi में एक scam, जिसमें पुलिस के मुताबिक चोरी के customer records से लोगों को ढूँढा गया।

आज हम समझेंगे: आपका hospital data असल में किसके पास रहता है, leak हो तो आपको बताना किसकी ज़िम्मेदारी है, और ऐसे call पर क्या करें।

एक छोटा सा note: यह episode सिर्फ़ जानकारी के लिए है, medical या legal advice नहीं। तो चलिए, शुरू करते हैं।

---

## 2. Main conversation (two hosts, ~8 min)

*Hosts:* **होस्ट A** — सवाल पूछने वाली, घर-परिवार का नज़रिया। **होस्ट B** — system को आसान भाषा में समझाने वाला।

### Segment 1 — Opening hook (~45 sec)

**होस्ट A:** सच बताऊँ, जब भी किसी hospital या lab जाती हूँ, counter पर सब कुछ लिखवा देती हूँ — नाम, phone, उम्र, पता। कभी-कभी PAN या Aadhaar भी। कभी सोचा ही नहीं कि यह सब जाता कहाँ है।

**होस्ट B:** ज़्यादातर लोग यही सोचते हैं कि data "hospital के computer में" है। लेकिन बहुत से hospitals अपना पूरा काम — registration, lab report, pharmacy, billing — किसी बाहर की software company के system पर चलाते हैं।

**होस्ट A:** यानी मेरी file hospital के पास भी है, और एक ऐसी company के पास भी, जिसका नाम मैंने कभी सुना ही नहीं।

**होस्ट B:** बिल्कुल। और इसी हफ़्ते की ख़बर इसी "अनसुनी company" के बारे में है।

### Segment 2 — इस हफ़्ते क्या हुआ (~1 min 30 sec)

**होस्ट A:** बताओ, क्या हुआ?

**होस्ट B:** Shivam Medisoft नाम की Hyderabad की एक company है, जो hospitals के लिए management software बनाती है — registration से लेकर lab, radiology और billing तक। Reports के मुताबिक उसके brochure में लिखा है कि India में उसके एक हज़ार से ज़्यादा hospital clients हैं। [H1b]

**होस्ट A:** और?

**होस्ट B:** 27 नवंबर को X पर एक post आई, जिसमें एक hacker ने दावा किया कि उसके पास करीब 24.5 GB data है — एक करोड़ छत्तीस लाख patient registrations, यानी नाम, पता, phone number, जन्मतिथि; करीब दो लाख तीस हज़ार PAN numbers; scan और radiology reports; और 264 hospitals का data। [H1b]

**होस्ट A:** एक करोड़ से ज़्यादा! यह तो बहुत बड़ा है।

**होस्ट B:** रुको — यहाँ ध्यान से सुनना ज़रूरी है। यह **hacker का दावा** है। इसकी independent जाँच नहीं हुई है। Company ने माना कि उसे extortion का message मिला — यानी पैसे की माँग — लेकिन company का कहना है कि उसकी अब तक की जाँच में clinical data, यानी इलाज वाला data, जाने की पुष्टि नहीं हुई। Company ने बाकी numbers को "unverified" बताया, और कहा कि उसने CERT-In — सरकार की cyber security agency — और पुलिस को report किया है। [H1b]

**होस्ट A:** कौन से hospitals थे?

**होस्ट B:** किसी hospital का नाम सामने नहीं आया है, और हम कोई अंदाज़ा नहीं लगाएँगे। [H1b] सबक यह नहीं कि "फ़लाँ hospital असुरक्षित है" — सबक यह है कि आपका data एक ऐसी chain में चलता है जो आपको दिखती नहीं।

### Segment 3 — Leak से scam call तक (~1 min 30 sec)

**होस्ट A:** लेकिन leak हुआ data आख़िर इस्तेमाल कैसे होता है?

**होस्ट B:** इसका जवाब Delhi से आई दूसरी ख़बर देती है — और यह अलग मामला है, इसे पहली ख़बर से मत जोड़ना। Delhi Police की IFSO unit के मुताबिक, एक gang ने 933 लोगों से करीब 3 करोड़ रुपये ठगे। अब तक bank records में करीब 20 लाख रुपये trace हुए हैं, क्योंकि ज़्यादातर पैसा cash on delivery में लिया गया। [H4]

**होस्ट A:** लोगों को ढूँढा कैसे?

**होस्ट B:** पुलिस के मुताबिक, gang के पास एक Unani medicine company और उसके distributor के confidential customer records थे — बिना इजाज़त हासिल किए हुए। उनसे पता चलता था कि पहले किसने क्या ख़रीदा। [H4] Facebook, Instagram और कुछ adult websites पर ads चलते, फिर बात WhatsApp पर जाती, जहाँ लोग ख़ुद को doctor बताकर ₹3,000 से ₹5,000 तक के products बेचते। Company के founder के नकली videos भी चलाए गए। [H4] Delhi में चार call centres थे, और निशाने पर Bihar, Maharashtra, Tamil Nadu, Odisha, Karnataka और UP के लोग। [H4]

**होस्ट A:** और पकड़े गए?

**होस्ट B:** 30 अक्टूबर की raid में 12 लोग गिरफ़्तार हुए, और नवंबर के आख़िर में कथित mastermind — कुल 13। [H4] अभी यह पुलिस का पक्ष है; court में कुछ साबित नहीं हुआ है।

**होस्ट A:** एक बात मुझे चुभ रही है — ये products किस लिए थे?

**होस्ट B:** Report के मुताबिक, ज़्यादातर private और sensitive परेशानियों के लिए — और इसी वजह से बहुत से लोग शर्म के मारे शिकायत करने भी नहीं आ रहे। [H4] यही असली ख़तरा है: health data सिर्फ़ जानकारी नहीं, आपकी कमज़ोर नस है। Scammer जब आपकी बीमारी का नाम लेता है, तो भरोसा अपने आप बन जाता है।

**होस्ट A:** और यह सिर्फ़ India में नहीं होता न?

**होस्ट B:** नहीं। इसी हफ़्ते America में LifeStance नाम की एक mental-health company के मामले में hackers ने सीधे patients को email भेज दिए। Company के मुताबिक, data एक third-party vendor की site से निकला। [H10] Pattern वही है — data बीच की किसी कड़ी से निकलता है, और सीधे आप तक पहुँचता है।

### Segment 4 — आपको बताना किसकी ज़िम्मेदारी है? (~1 min 30 sec)

**होस्ट A:** अच्छा, अगर मेरा data किसी leak में गया, तो क्या मुझे कोई बताएगा?

**होस्ट B:** यहाँ दो नियम हैं, और फ़र्क समझना ज़रूरी है। पहला — CERT-In के 2022 के निर्देश। Companies, service providers और सरकारी संस्थाओं को data breach या leak जैसी cyber घटना की जानकारी CERT-In को छह घंटे के अंदर देनी होती है। [H6] लेकिन ध्यान दो — यह report सरकार को जाती है, आपको नहीं।

**होस्ट A:** और मुझे?

**होस्ट B:** वह दूसरा नियम है — India का data protection law, DPDP। कुछ हफ़्ते पहले हमने इसके consent manager वाले हिस्से की बात की थी। इसके rules नवंबर 2025 में आए। [H7] उनके मुताबिक breach होने पर ज़िम्मेदार संस्था को हर प्रभावित व्यक्ति को बिना देर किए, आसान भाषा में बताना होगा — क्या हुआ, आप पर क्या असर हो सकता है, संस्था ने क्या कदम उठाए, और मदद के लिए किससे संपर्क करें। [H7] Data Protection Board को भी पूरी report 72 घंटे के अंदर देनी होगी। [H8] और न बताने पर 200 करोड़ रुपये तक, और ठीक security न रखने पर 250 करोड़ रुपये तक का penalty हो सकता है। [H7]

**होस्ट A:** तो अब से सबको बताना पड़ेगा?

**होस्ट B:** यहाँ ईमानदारी ज़रूरी है — **अभी नहीं।** ये rules चरणों में लागू हो रहे हैं, और breach की जानकारी देने वाला हिस्सा 13 मई 2027 से लागू होगा। [H8] यानी आज की तारीख़ में आपको बताने का यह कानूनी दायित्व अभी शुरू नहीं हुआ है।

**होस्ट A:** और ज़िम्मेदार कौन — hospital या software company?

**होस्ट B:** कानून की भाषा में, जो तय करता है कि data क्यों और कैसे use होगा, वह "Data Fiduciary" है; जो उसकी तरफ़ से data process करता है, वह "Data Processor"। [H7] तो आम तौर पर जब hospital अपने मरीज़ों के लिए software चलाता है, तो आपके सवाल का पहला पता hospital है — software company नहीं।

### Segment 5 — Privacy layer (~45 sec)

**होस्ट A:** मतलब मैं hospital से पूछ सकती हूँ।

**होस्ट B:** हाँ। और एक बात और — हर जगह PAN या Aadhaar की copy देना ज़रूरी नहीं होता। Counter पर विनम्रता से पूछ सकते हैं, "यह किस लिए चाहिए?" जितना कम data बाहर रहेगा, leak होने पर उतना कम नुकसान। यह LifeeCode की सलाह है, कोई नियम नहीं — लेकिन पूछना आपका हक़ है।

### Segment 6 — What you should do: तीन कदम (~1 min 30 sec)

**होस्ट A:** चलो, सबसे काम की बात। ऐसा call आए तो क्या करें?

**होस्ट B:** तीन कदम। पहला — **रुकें।** Caller आपका नाम, आपकी बीमारी, आपका hospital जानता है — इसका मतलब यह नहीं कि वह असली है। आज की ख़बरें यही दिखाती हैं कि details चोरी हो सकती हैं।

**होस्ट A:** दूसरा?

**होस्ट B:** दूसरा — **ख़ुद call करें।** Hospital या company का number उसकी official website से, या अपने bill, card या पर्ची से लें — Google पर ऊपर दिखे किसी number या ad से नहीं। Reports के मुताबिक, Pune की एक महिला ने internet पर eye hospital का number ढूँढा; फ़ोन उठाने वाले ने कहा "phone पर appointment बंद है, यह app download करो" — और उस app के बाद उनके account से ₹3.85 लाख निकल गए। [H5b]

**होस्ट A:** बाप रे। और तीसरा?

**होस्ट B:** तीसरा — **report करें।** जैसे ही कोई पैसे माँगे, app install करवाए, या OTP माँगे — बात वहीं ख़त्म। पिछले episode का rule याद है न — OTP phone पर किसी अनजान को कभी नहीं। पैसे गए हों या शक हो, तो सरकार की cybercrime helpline 1930 पर call करें, या cybercrime.gov.in पर शिकायत करें। [H9][H5b]

**होस्ट A:** और अगर hospital से message आए कि "हमारे software provider के साथ incident हुआ"?

**होस्ट B:** घबराएँ नहीं, सवाल पूछें — मेरी कौन-सी जानकारी शामिल थी? आपने क्या कदम उठाए? मुझे क्या करना चाहिए? और किससे संपर्क करूँ? यही चार बातें नया कानून भी notice में माँगता है। [H7] और एक ज़रूरी बात — leak के डर से इलाज या hospital जाना मत छोड़िए। बस अपने data के बारे में सवाल पूछना शुरू कीजिए।

**होस्ट A:** और घर के बुज़ुर्गों को?

**होस्ट B:** उन्हें बस इतना सिखा दें: "जो call आपकी बीमारी का नाम लेकर कुछ बेचे, उसे रखो, और मुझे बताओ।" Private परेशानी वाले मामलों में शर्म सबसे बड़ा हथियार है scammer का — परिवार में बात करना उसका सबसे अच्छा जवाब है।

### Segment 7 — The futurist lens (~40 sec)

**होस्ट A:** आगे क्या दिखता है?

**होस्ट B:** India में hospitals तेज़ी से digital हो रहे हैं — और यह अच्छी बात है। लेकिन हर नई digital कड़ी — software company, lab, pharmacy app — data की chain को लंबा करती है। 2027 से कानून कहेगा कि leak होने पर आपको बताया जाए। तब तक, और उसके बाद भी, सबसे मज़बूत ताला आपकी अपनी आदत है: रुकना, ख़ुद verify करना, और report करना।

**होस्ट A:** यानी आज का rule।

**होस्ट B:** हाँ — रुकें, ख़ुद call करें, report करें। आपकी बीमारी का नाम जानने वाला हर caller आपका doctor नहीं है।

---

## 3. Spoken educational boundary (keep in main audio, before outro)

एक छोटा सा note: यह episode सिर्फ़ जानकारी के लिए है, personal medical या legal advice के लिए नहीं। किसी medicine या इलाज के बारे में फ़ैसला सिर्फ़ अपने qualified doctor से बात करके लें — phone या WhatsApp पर मिले "doctor" से नहीं। Fraud का शक हो, तो 1930 या cybercrime.gov.in पर report करें।

---

## 4. Creator outro (Deveendra — record separately, ~25 sec)

तो आज का rule: आपकी बीमारी का नाम जानने वाला हर caller आपका doctor नहीं है — रुकें, ख़ुद call करें, report करें। और अपने hospital से पूछने में झिझकें नहीं कि आपका data कहाँ रहता है। अगले मंगलवार फिर मिलेंगे, एक नए health-tech सवाल के साथ।

LifeeCode Hindi सुनने के लिए धन्यवाद. और ऐसे ही privacy-first, evidence-based health-tech content के लिए विज़िट करें devmmurmu.com.

सीखते रहें, अपडेटेड रहें, प्राइवेट रहें।

---

## Source key (for review, not spoken)

- [H1b] CyberDelegate, Shivam Medisoft investigates alleged patient data theft (2 Dec 2026; cites MediaNama, 1 Dec)
- [H4] The420.in, Delhi Police bust fake Unani medicine racket, 933 cheated (4 Dec 2026)
- [H5b] The420.in, Doctor appointment scam: one download costs woman lakhs (30 Nov 2026; incident in August)
- [H6] Hunton, CERT-In six-hour reporting directions (28 Apr 2022)
- [H7] PIB backgrounder, DPDP Rules 2025 (17 Nov 2025)
- [H8] SCC Online, DPDP Rules 2025 commencement schedule (14 Nov 2025)
- [H9] PIB, Curbing Cyber Frauds in Digital India (7 Oct 2025) — 1930, cybercrime.gov.in
- [H10] TechCrunch, LifeStance (2 Dec 2026)

Full URLs and verification status: `verification_log_hi24.md`.
