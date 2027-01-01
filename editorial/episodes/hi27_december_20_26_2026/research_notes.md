# LifeeCode Hindi — Episode 27 Research Notes

**Coverage window:** Sunday 20 December – Saturday 26 December 2026 (America/New_York)
**Prepared:** Sunday 27 December 2026 (Run A — Research) · Branch `weekly/2026-12-27`
**Planned release:** Tuesday 29 December 2026, 8:00 AM IST. Run B builds the package.
**Status:** Research only. Nothing published.

**Numbering note:** Hindi 21–26 are on unmerged branches (`weekly/2026-11-15` … `weekly/2026-12-20`), so this is Hindi Episode 27. The creator should confirm.

---

## 1. Topic

**Working title (Devanagari + Roman):**
**दवा के पत्ते पर QR code — scan करने से क्या पता चलता है, और क्या नहीं?**
*Dawa ke patte par QR code — scan karne se kya pata chalta hai, aur kya nahin?*

**One-line angle:**
- 22 December को सरकार ने Rajya Sabha में बताया कि 2026 में rabies vaccine के दो संदिग्ध नकली (spurious) batches पकड़े गए।
- उसी जवाब में बताया गया कि 1 July 2027 से हर vaccine के pack पर barcode या QR code ज़रूरी होगा।
- उसी हफ़्ते CDSCO की November drug alert में सैकड़ों samples "not of standard quality" (NSQ) निकले। इनमें paracetamol, metformin और amoxicillin जैसी आम दवाएँ भी थीं।
- Episode सुनने वालों को यह समझाएगा:
  - दवा के पत्ते पर बना QR code क्या है और उसमें क्या जानकारी होती है;
  - NSQ और spurious में क्या फ़र्क है;
  - QR code अकेले असली होने की गारंटी क्यों नहीं है;
  - और chemist से दवा लेते समय आम आदमी क्या देख सकता है।

**Why this topic this week:**
- यह मुद्दा in-window है: 22 Dec का Rajya Sabha जवाब और CDSCO alert, जिसकी coverage 24 Dec तक आई।
- हर घर से जुड़ा है: हर परिवार chemist से दवा खरीदता है।
- Health-tech का पहलू है: phone से scan होने वाला track-and-trace system।
- Hindi 20–26 से अलग है। उन episodes के विषय थे: BP smartwatch, DPDP consent managers, AI से पहले पूछना, ABHA OTP, hospital-software breach, mental-health chatbots, और Ayushman claims में AI।
- English episode से इसका पुल यह है कि दोनों ही बताते हैं कि भरोसा "basics" पर टिकता है।

## 2. Why it fits (Hindi skill Steps 1–2)

| Test | Assessment |
|---|---|
| **Familiarity** | Very high. Strips of paracetamol, BP and diabetes tablets, and antibiotics are in every Indian home. Popular brands such as Dolo-650 and Allegra were among the top-300 brands required to carry QR codes from Aug 2023; that list is per 2023 reporting and should be re-checked before naming any brand on air. Rabies vaccine is a real worry after a dog bite. |
| **Interpretation need** | High. Listeners don't know what the QR code holds, what "NSQ" means, or why a single failed batch doesn't mean the whole brand is fake. |
| **Audio suitability** | Strong. Story-led: a daughter in Lucknow buys her mother's BP tablets, scans the code, and sees the name, batch and expiry. Then the question: what if someone copied the code? Then a dog-bite case and the rabies vaccine. No screen needed: "पत्ते के पीछे देखिए…". |
| **Non-repetition** | New for the Hindi feed. Hindi 11–19 titles are not in the repository; the creator should confirm there has been no recent fake-medicine episode. |

## 3. Evidence (verified this run)

**Rajya Sabha written replies, 22 Dec 2026** [H1][H2] (PTI, as carried by Amar Ujala and The Hans India; PIB primary not opened)
- Two suspected spurious rabies-vaccine batches were seized in 2026, by Delhi Crime Branch and by West Bengal's State Drugs Controller. Both carried the name of a manufacturer that had not made them [H1].
- A notification of 22 June 2026 added all vaccines to Schedule H2 of the Drugs Rules, 1945, effective **1 July 2027** [H1]:
  - a barcode or QR code must be on the primary pack (or the outer pack if there is no space), readable by a software application for verification;
  - every vaccine batch, Indian or imported, needs clearance from the Central Drugs Laboratory, Kasauli, before sale.
- Prataprao Jadhav (MoS) said the Drugs and Cosmetics Act has no separate legal term for "counterfeit vaccine" (paraphrase) [H1].
- Medical-device serious adverse events reported (Materiovigilance Programme of India) [H1][H2]:
  - 808 (2020) → 2,176 (2025);
  - 1,493 in Jan–Sep 2026;
  - 10,866 in total since 2020;
  - monitoring centres grew from 20 to 775.
- Anupriya Patel (MoS): the rise "should not only be interpreted as an indication of poor medical device quality" [H2].

**QR / barcode framework** [H3][H4][H5] (primary)
- PIB, 25 June 2026 [H3]:
  - Schedule H2 is extended to all vaccines, anti-cancer drugs and NDPS narcotic and psychotropic drugs from **1 July 2027**, and to antimicrobials from **1 July 2028**. It previously covered the top 300 brands only.
  - The code holds nine data elements: unique product ID, generic name, brand, manufacturer name and address, batch number, manufacturing date, expiry date, manufacturing licence number, and excipient details.
  - Quote: "The QR Code shall store information that can be accessed through software applications."
- CDSCO FAQ (21 July 2023) [H4]:
  - the top-300-brand requirement applied from **1 August 2023**, to batches manufactured on or after that date;
  - it lists what the code must contain;
  - it does **not** describe any consumer lookup or authentication service.
- CDSCO "Guidance for Identification and Verification of Spurious Drugs" [H5]:
  - cites G.S.R. 823(E) of 17 Nov 2022 (top 300 brands, from 1 Aug 2023) and G.S.R. 20(E) of 18 Jan 2022 (QR on APIs, from 1 Jan 2023);
  - says to scan the code with a phone and read the information shown;
  - a drug is spurious if, for example, the named manufacturer is "fictitious or does not exist", or the drug imitates another "in a manner likely to deceive".

**CDSCO November 2026 drug alert** [H6] (Medical Dialogues, 24 Dec 2026, secondary)
- The state drug alert flagged **252** samples as not of standard quality.
- Brands named include Cardace (ramipril), Clavam-625, Monocef-O, Gemer and Zavicefta, plus a 0.9% saline injection and paracetamol-containing products.
- The research pass also reported 53 central-lab NSQ samples and 8 spurious samples, announced on Monday 21 Dec (tmv.in and medicaldialogues, secondary). This run did not confirm those numbers. **Run B: open the CDSCO "Latest Alerts" page before stating any count.**
- Companies have sometimes said they did not make batches flagged in such lists (Outlook Business, earlier alert; not opened). **Do not name any brand on air.**

## 4. India context

- What the listener actually sees:
  - a QR or barcode on the strip or carton of many big brands (since Aug 2023);
  - the batch number and expiry printed on the strip;
  - a chemist's bill.
- Many medicines will still have **no QR code** until 2027–28 (vaccines, cancer drugs and narcotics in 2027; antimicrobials in 2028). Smaller brands outside the top 300 may have none at all.
- **Key interpretation for listeners, from the sources:** the rules say what the code must *store*. They describe no central consumer verification service [H3][H4]. So scanning shows printed product details, which can be checked against the strip (batch, expiry, manufacturer). It does not by itself prove the medicine is genuine, because a printed code could in principle be copied.
  - **Run B:** phrase this as "code से जानकारी मिलती है, गारंटी नहीं"; don't claim that fakes routinely copy codes.
  - Some manufacturers run their own verification pages. This was not verified, so do not mention it unless an official source is found.
- NSQ vs spurious:
  - NSQ = a specific batch failed a quality test. The ministry's line that NSQ applies only to the tested batch is from the research pass, not confirmed this run.
  - Spurious = fake or misbranded (for example, a false manufacturer name) [H5].
- Listener scenarios (prompts for Run B, not facts):
  - a mother's monthly BP and diabetes strips;
  - a dog bite in a small town and the rabies vaccine at a private clinic;
  - a cheap "online offer" on a branded medicine.
- **Reporting route — Run B must verify on an official page before scripting:**
  - complaints to the State Drugs Controller or CDSCO;
  - for side effects, the PvPI (Pharmacovigilance Programme of India) helpline, commonly given as 1800-180-3024, and the ADR PvPI app.
  - None of these was verified this run.

**A simple three-point takeaway (for Run B to phrase in Hindi):**
1. दवा का पत्ता पलट कर देखिए: batch number, expiry, manufacturer। QR code हो तो scan करके मिलाइए कि वही जानकारी आती है।
2. QR code जानकारी देता है, पक्की गारंटी नहीं। Licensed chemist से लीजिए और bill ज़रूर लीजिए।
3. शक हो (packing अलग, spelling गलत, बहुत सस्ता offer) या दवा से अजीब असर दिखे, तो दवा मत फेंकिए। Doctor या pharmacist को दिखाइए और official channel पर शिकायत कीजिए।

## 5. Editorial safeguards for Run B

- Attribute Rajya Sabha facts as "सरकार ने Rajya Sabha में लिखित जवाब में बताया". The source is PTI via Amar Ujala and The Hans India; try to open the PIB or Sansad primary.
- Say "संदिग्ध नकली (suspected spurious) batches", and don't name the manufacturer.
- Do not advise stopping any medicine. Say "अपनी दवा अपने आप बंद न करें; doctor से बात करें".
- Do not say "बाज़ार की X% दवाएँ नकली हैं". No such figure is sourced here.
- Device adverse events: one line at most, with the minister's caveat that more reports reflect better monitoring as well as problems. Optional bridge: "अगर glucometer या BP machine गलत reading दे…". The reporting route must be verified first.
- Educational content only. This is not medical or legal advice.

## 6. Limits

- No primary PIB or Sansad text was opened for the 22 Dec replies; PTI copies only.
- The November CDSCO alert counts come from trade press; the official alert page was not opened.
- No official source describes a consumer QR-verification service.
- There is no independent data on how common counterfeit medicines are in Indian retail.

## 7. Sources

| ID | Source | Date | Claims | Opened? |
|---|---|---|---|---|
| H1 | Amar Ujala (PTI) — medical device safety; two spurious rabies-vaccine batches; QR rule from 2027 — https://www.amarujala.com/india-news/medical-device-safety-concerns-rise-two-spurious-rabies-vaccine-batches-seized-qr-code-rule-from-2027-2026-12-22 | 22 Dec 2026 | Rabies batches; vaccines in Schedule H2 from 1 Jul 2027; CDL Kasauli; device SAE figures; Jadhav paraphrase | Yes (this run) |
| H2 | The Hans India (PTI) — "Serious adverse events linked to medical devices rose from 808 in 2020 to 2,176 in 2025" — https://www.thehansindia.com/news/cities/new-delhi/serious-adverse-events-linked-to-medical-devices-rose-from-808-in-2020-to-2176-in-2025-govt-1154471 | 22 Dec 2026 | Device SAE figures; 775 centres; Patel quote | Yes (this run) |
| H3 | PIB — "Union Health Ministry Expands QR Code-Based Drug Traceability Framework to Vaccines, Antimicrobials and Anti-Cancer Medicines" — https://pib.gov.in/PressReleasePage.aspx?PRID=2277691 | 25 Jun 2026 | Scope; dates; nine data elements; software-readable quote | Yes (this run) |
| H4 | CDSCO — FAQs on QR code (21.07.2023) — https://cdsco.gov.in/opencms/resources/UploadCDSCOWeb/2018/UploadPublic_NoticesFiles/Final%20FAQs%20on%20QR%20code%2021.07.2023.pdf | 21 Jul 2023 | 1 Aug 2023 start; contents; no consumer lookup described | Yes (this run) |
| H5 | CDSCO — Guidance for Identification and Verification of Spurious Drugs — https://cdsco.gov.in/opencms/export/sites/CDSCO_WEB/Pdf-documents/Guidance-for-Identification-and-Verification-of-Spurious-Drugs.pdf | undated (cites 2022 rules) | GSR numbers; phone scan; spurious definitions | Yes (this run) |
| H6 | Medical Dialogues — "State drug alert: paracetamol, ramipril, albendazole batches fail November quality tests" — https://medicaldialogues.in/news/industry/pharma/state-drug-alert-paracetamol-ramipril-albendazole-batches-fail-november-quality-tests-185969 | 24 Dec 2026 | 252 state-alert NSQ samples; drugs named | Yes (this run, first part of page) |
| H7 | CDSCO — Latest Alerts — https://cdsco.gov.in/opencms/opencms/en/Latest-Alerts | — | Official alert list | No — Run B |

**Alternate topics if the creator prefers:**
- **"Ayushman card" के नाम पर नकली APK — phone में app डालते ही OTP और bank details चोरी.** Ashoknagar (MP) police advisory, 26 Dec, via Patrika (secondary); cyber helpline 1930. Very audio-friendly, but close to Hindi 23 (ABHA OTP) and based on a local, secondary report.
- **PM-JAY में मदद कहाँ मिले — 14555, Ayushman Sarathi WhatsApp chatbot, Ayushman App.** PIB Rajya Sabha reply, 22 Dec, PRID 2353019 (opened by research pass). Practical, but follows directly on Hindi 26.
