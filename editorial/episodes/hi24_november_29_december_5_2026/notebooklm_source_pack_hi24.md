# LifeeCode Hindi Episode 24 — NotebookLM Source Pack

**Coverage window:** Sunday 29 November – Saturday 5 December 2026 (America/New_York) · **Release:** Tuesday 8 December 2026, 8:00 AM IST

## NotebookLM instruction (paste into "Customize")

> Create a warm, two-host Hindi/Hinglish audio conversation (~8 minutes) for **LifeeCode Hindi**, an educational health-tech podcast for Indian listeners. Speak in natural Hindi, keeping familiar tech terms in English (software, data, leak, hacker, app, WhatsApp, OTP, PAN, CERT-In, DPDP). Topic: who actually holds your hospital data, what this week's news shows about how leaked health details turn into targeted scam calls, who must tell you about a breach, and a three-step rule — **रुकें, ख़ुद call करें, report करें**. Start from a familiar moment (a caller who knows your name, your health problem and what you bought). Use only the facts in this pack. Always call the Shivam Medisoft figures **"hacker का दावा"** — the theft is not confirmed and the company says clinical data has not been confirmed. **Never name or guess any hospital.** Keep the Delhi racket separate: its data came from a medicine company's customer records, not from hospital software; it is a police account, not a court finding. Say clearly that India's DPDP duty to inform affected people **starts 13 May 2027 and is not in force yet**; CERT-In's six-hour reporting goes to the government, not to patients. Do not tell listeners to avoid hospitals or treatment. Do not invent numbers, helplines or rules; the only helpline is 1930 and the portal cybercrime.gov.in. End with the rule: "रुकें, ख़ुद call करें, report करें — आपकी बीमारी का नाम जानने वाला हर caller आपका doctor नहीं है।" Include a calm line that this is educational, not medical or legal advice, and that medicine decisions belong with a qualified doctor, not a phone or WhatsApp "doctor". Do not mention the hosts' names or any brand other than LifeeCode; do not add a sign-off (the creator records the outro).

## Episode Recommendation

> **आपकी hospital file किसके पास है — और leak हुई तो आपको कौन बताएगा?**

इस हफ़्ते दो Indian ख़बरें एक ही कहानी के दो सिरे दिखाती हैं। Hyderabad की hospital-software company Shivam Medisoft ने माना कि उसे extortion का message मिला है, जबकि एक hacker ने 264 hospitals के 1.36 करोड़ patient registrations बेचने का दावा किया। उसी हफ़्ते Delhi Police ने एक नकली Unani-medicine racket के बारे में बताया, जिसने पुलिस के मुताबिक चोरी के customer records से पुराने ख़रीदारों को ढूँढकर 933 लोगों से करीब ₹3 करोड़ ठगे।

Listener के लिए यह "cyber security news" नहीं, रोज़ का अनुभव है: counter पर लिखवाई details, और फिर ऐसा call जो आपकी परेशानी का नाम लेकर बात शुरू करता है। Episode इस अनदेखी chain को समझाता है और एक सीधा rule देता है।

यह Episode 21 (consent manager) और Episode 23 (ABHA OTP) से अलग है: focus *breach → targeted scam* और *आपको बताने की ज़िम्मेदारी* पर है; पुराने episodes का सिर्फ़ एक-एक line में ज़िक्र।

## Why This Matters in India

- लगभग हर व्यक्ति hospital, lab या pharmacy पर नाम, phone, उम्र और कभी-कभी PAN/Aadhaar देता है। ज़्यादातर लोग नहीं जानते कि यह data अक्सर बाहर की software company के system पर रहता है।
- "Doctor साहब" वाले calls और WhatsApp पर medicine ads आम हैं; sensitive परेशानियों में शर्म की वजह से लोग शिकायत भी नहीं करते।
- Confusion: क्या hospital मुझे बताएगा? किस कानून के तहत? कब से? — ज़्यादातर coverage यह नहीं बताती कि DPDP का breach-notice नियम अभी लागू नहीं है।

## India-First Listener Persona

30–55 साल का शहरी या छोटे शहर का व्यक्ति, जो अपने और अपने parents के लिए hospital visits, lab tests और online medicine orders संभालता है। Phone पर बहुत calls आते हैं; उसने "OTP मत बताना" सीख लिया है, लेकिन यह नहीं सोचा कि caller को उसकी बीमारी कैसे पता हो सकती है। वह घबराना नहीं चाहता — बस एक साफ़, याद रखने लायक तरीका चाहता है, जो वह बुज़ुर्गों को भी सिखा सके।

## Core Thesis

> **आपकी health details एक लंबी digital chain में रहती हैं; leak होने पर वे scammer का सबसे भरोसेमंद हथियार बनती हैं — इसलिए details जानने वाले caller पर भरोसा नहीं, verify करें: रुकें, ख़ुद call करें, report करें।**

## What Is India-Specific vs What Is Global

| Layer | What belongs here |
|---|---|
| **India-specific framing** | Shivam Medisoft claim and company statement; Delhi IFSO racket; Pune fake-appointment-app case; CERT-In six-hour rule; DPDP Rules phased timeline; 1930 / cybercrime.gov.in |
| **Global evidence** | LifeStance (US): hackers emailed patients directly after a third-party vendor site was accessed — one line only, to show the pattern is not India-only |

No national data on how often Indian hospital vendors are breached was verified — do not claim a trend.

## Research Summary for NotebookLM

**1. The vendor claim.** Shivam Medisoft is a Hyderabad-based company that makes hospital management software (registration, EMR, lab, radiology, pharmacy, billing); its brochure says it has more than 1,000 hospital clients in India. On 27 November a threat-intelligence account on X posted that a seller claimed about 24.5 GB of data taken in November 2026: 13.6 million patient registrations (names, addresses, phone numbers, dates of birth), about 230,000 PAN numbers, imaging and radiology reports, and data from 264 hospitals. **These are unverified claims.** The company acknowledged an extortion communication, said its review had not indicated or confirmed clinical data, called the other figures unverified, and reported the matter to CERT-In and law enforcement. No hospital has been named. [H1b]

**2. How leaked details become scams (separate case).** Delhi Police's IFSO unit says a gang cheated 933 people of nearly ₹3 crore (about ₹20 lakh traced so far; mostly cash on delivery). Police say confidential customer databases of Atiya Healthcare Pvt Ltd and its distributor were obtained without authorisation and used to find past buyers. Ads ran on Facebook, Instagram and adult sites; chats moved to WhatsApp, where people posing as doctors sold ₹3,000–5,000 products; fake videos of the company's founder were used. Four call centres in Delhi (Mangolpuri, Rani Bagh, Pitampura) targeted people in Bihar, Maharashtra, Tamil Nadu, Odisha, Karnataka and UP. 12 were arrested on 30 October and the alleged mastermind in late November (13 total). Many victims bought products for sensitive concerns, and embarrassment keeps some from complaining. [H4][H4b]

**3. The fake helpline route.** A Pune woman searched online for an eye hospital's number; the person who answered said phone appointments had stopped and asked her to install an app; ₹3.85 lakh was taken from her account (incident in August, reported 30 November). [H5b]

**4. Who must be told — now.** CERT-In's directions of 28 April 2022 require service providers, intermediaries, data centres, body corporates and government organisations to report cyber incidents, including data breaches and leaks, to CERT-In within six hours. This is a report to the government, not to patients. [H6]

**5. Who must tell you — from 2027.** The DPDP Rules were notified in November 2025 with an 18-month phased rollout. When a breach happens, the Data Fiduciary must inform each affected person without delay, in plain language: what happened, the likely impact, steps taken, and whom to contact. The Board must get a detailed report within 72 hours. Penalties: up to ₹200 crore for failing to notify; up to ₹250 crore for failing reasonable security safeguards. **These obligations take effect on 13 May 2027.** [H7][H8]

**6. Hospital or vendor?** A Data Fiduciary decides why and how data is processed; a Data Processor processes it on the fiduciary's behalf. In plain terms, when a hospital uses software for its patients, the patient's first point of contact is usually the hospital. (LifeeCode's plain-language application of the definitions.) [H7]

**7. Global echo.** In the US, an extortion group emailed LifeStance patients directly; the company said data was accessed via a third-party site. [H10]

## Recommended Episode Structure

| Segment | Purpose | Listener effect |
|---|---|---|
| **Opening hook** | A caller who knows your illness and purchase | Recognition |
| **Why this matters in India** | Hospitals run on outside software; the week's vendor claim | Relevance |
| **The hidden risk** | Leaked details → targeted scam (Delhi case) | Curiosity, concern |
| **The evidence / rules** | CERT-In now; DPDP notice from May 2027; fiduciary vs processor | Credibility |
| **What you should do** | रुकें, ख़ुद call करें, report करें; questions to ask the hospital | Action |
| **The futurist lens** | Longer digital chains; habits as the strongest lock | Memorability |

## NotebookLM-Friendly Narrative Brief

जब हम hospital जाते हैं, तो सोचते हैं कि हमारी file hospital के पास है। असल में वह अक्सर एक software company के system में भी होती है, जिसका नाम हमने कभी नहीं सुना। इसी हफ़्ते Hyderabad की ऐसी ही एक company, Shivam Medisoft, ने माना कि उससे पैसे माँगे गए हैं, जबकि एक hacker ने 264 hospitals का data बेचने का दावा किया। यह दावा अभी साबित नहीं हुआ है, और company का कहना है कि इलाज वाला data जाने की पुष्टि नहीं हुई।

लेकिन leak हुआ data काम कैसे आता है, यह Delhi की ख़बर दिखाती है। पुलिस के मुताबिक एक gang ने एक medicine company के चोरी हुए customer records से पुराने ख़रीदार ढूँढे, ख़ुद को doctor बताकर WhatsApp पर products बेचे, और 933 लोगों को ठगा। जब caller आपकी परेशानी का नाम लेता है, तो भरोसा अपने आप बन जाता है — और sensitive मामलों में लोग शर्म से शिकायत भी नहीं करते।

तो leak होने पर आपको बताएगा कौन? आज की तारीख़ में companies को CERT-In को छह घंटे में बताना होता है — लेकिन यह सरकार को है, आपको नहीं। DPDP कानून के rules कहते हैं कि प्रभावित लोगों को आसान भाषा में बताया जाए — क्या हुआ, क्या असर, क्या कदम, किससे संपर्क — लेकिन यह हिस्सा 13 मई 2027 से लागू होगा। तब तक सबसे मज़बूत सुरक्षा हमारी आदत है: रुकें, ख़ुद call करें, report करें।

## Suggested Practical Advice Section

1. **रुकें** — caller आपकी details जानता है, इसका मतलब यह नहीं कि वह असली है।
2. **ख़ुद call करें** — hospital का number official website, bill या card से लें; search result या ad से नहीं।
3. **Report करें** — पैसे, app install या OTP की माँग पर बात ख़त्म; 1930 या cybercrime.gov.in।
4. Counter पर PAN/Aadhaar की copy माँगी जाए तो विनम्रता से पूछें — "यह किस लिए?" (LifeeCode की सलाह)
5. Hospital से breach का message आए, तो पूछें: कौन-सी जानकारी गई, क्या कदम उठाए, मुझे क्या करना है, किससे संपर्क करूँ।
6. घर के बुज़ुर्गों को सिखाएँ: बीमारी का नाम लेकर कुछ बेचने वाला call — रखो और परिवार को बताओ।
7. Leak के डर से इलाज या hospital जाना न छोड़ें।

## Suggested Intro Hook

"नमस्ते जी, पिछले महीने आपने जो medicine मँगवाई थी, उसके लिए doctor साहब ने नया course बताया है।" Caller को आपका नाम पता है, परेशानी पता है, और यह भी कि आपने कब क्या ख़रीदा। सवाल है — उसे यह सब पता कैसे चला?

## References

- [H1b] CyberDelegate — "The risk behind hospital software: Shivam Medisoft investigates alleged patient data theft" (2 Dec 2026; cites MediaNama, 1 Dec 2026): https://www.cyberdelegate.com/the-risk-behind-hospital-software-shivam-medisoft-investigates-alleged-patient-data-theft/
- [H4] The420.in — "Delhi Police Bust Fake Unani Medicine Racket, 933 Patients Cheated of Nearly Rs 3 Crore" (4 Dec 2026): https://the420.in/?p=147930
- [H4b] The420.in — "Call Center Agents Posed as Doctors Using Stolen Healthcare Data, 12 Arrested" (17 Nov 2026): https://the420.in/?p=143349
- [H5b] The420.in — "Doctor Appointment Scam: One Download Costs Woman Lakhs" (30 Nov 2026): https://the420.in/?p=146841
- [H6] Hunton — "India to Require Cybersecurity Incident Reporting Within Six Hours" (2 May 2022): https://www.hunton.com/privacy-and-cybersecurity-law-blog/2022/05/02/india-to-require-cybersecurity-incident-reporting-within-six-hours/
- [H7] PIB — DPDP Rules 2025 backgrounder (17 Nov 2025): https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf
- [H8] SCC Online — "MeitY notified Digital Personal Data Protection Rules 2025" (14 Nov 2025): https://www.scconline.com/blog/post/2025/11/14/meity-notified-digital-personal-data-protection-rules-2025/
- [H9] PIB — "Curbing Cyber Frauds in Digital India" (7 Oct 2025): https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/oct/doc2025107659501.pdf
- [H10] TechCrunch — "Hacking group claims data breach at therapy platform LifeStance by mass-emailing patients" (2 Dec 2026): https://techcrunch.com/2026/12/02/hacking-group-claims-data-breach-at-therapy-platform-lifestance-by-mass-emailing-patients/

Upload these pages (or this pack alone) to NotebookLM. Do **not** upload the MediaNama article unless the creator has re-read it himself; its DPDP section omits the 2027 commencement caveat.
