# LifeeCode Hindi — Episode 24 Research Notes

**Coverage window:** Sunday 29 November – Saturday 5 December 2026 (America/New_York)
**Prepared:** Sunday 6 December 2026 (Run A — Research) · Branch `weekly/2026-12-06`
**Planned release:** Tuesday 8 December 2026, 8:00 AM IST (Run B builds the package)
**Status:** Research only. Nothing published.

**Numbering note:** Hindi 21, 22 and 23 are on unmerged branches (`weekly/2026-11-15`, `-11-22`, `-11-29`), so this is Hindi Episode 24. The creator should confirm.

---

## 1. Topic

**Working title (Devanagari + Roman):**
**अस्पताल का software hack हुआ — आपका data कहाँ गया, और आपको कौन बताएगा?**
*Aspataal ka software hack hua — aapka data kahaan gaya, aur aapko kaun batayega?*

**One-line angle:** This week a Hyderabad hospital-software vendor, Shivam Medisoft, confirmed it had received an extortion demand after a threat actor claimed to be selling data from 264 hospitals — 13.6 million patient registrations, PAN numbers and imaging studies (claims unverified; the company says clinical data is not confirmed). The same week, Delhi Police described a fake Unani-medicine racket that allegedly used a company's stolen customer database to find past buyers and cheat 933 people. Together they show the chain most listeners never see: you give details at a hospital or chemist counter → they sit in a vendor's software → a leak turns them into a targeted scam call. The episode explains who holds your hospital data, what India's data law will require when a breach happens (and what is not yet in force), and a simple rule for spotting scams that use leaked health details.

**Link to this week's English research:** the English Episode 26 deep dive is also a vendor breach (LifeStance, a US mental-health provider, where an extortion group emailed patients directly). Run B may use one line: "America में भी hackers ने सीधे patients को email भेजा" — attributed to the company notice and TechCrunch (see `../en26_november_29_december_5_2026/research_and_duplicate_screen.md` §6, S1–S2).

## 2. Why it fits (Hindi skill Steps 1–2)

| Test | Assessment |
|---|---|
| **Familiarity** | High. Everyone has given name, phone, age and sometimes PAN/Aadhaar at a hospital or lab counter; "doctor sahab" scam calls and WhatsApp medicine ads are familiar. |
| **Interpretation need** | High. Listeners don't know that small and mid-size hospitals run on outside software vendors, who is responsible when that vendor leaks, or what DPDP actually requires — and when. |
| **Audio suitability** | Strong. A story-led conversation: a host's uncle gets a call that knows his hospital visit and offers "special medicine" → the other host traces how the caller could know. Three-step rule; no screens. |
| **Non-repetition** | Hindi 20 (smartwatch BP), 21 (DPDP consent manager), 22 (AI before doctor), 23 (ABHA OTP). **Adjacent to Hindi 21** (DPDP) and **Hindi 23** (scams/OTP). Run B must keep the focus on *breach → targeted scam* and *who must tell you*, not re-explain consent managers or OTPs; one-line callbacks only. **Limitation:** Hindi 11–19 titles are not in the repository; the creator should confirm no recent hospital-breach episode. |

## 3. India context (verified this run)

**Shivam Medisoft — extortion and alleged hospital-data breach (MediaNama, 1 Dec 2026)** [H1]
- "a Hyderabad-based vendor of hospital management software"; says it has operated since 2002 and serves more than 1,000 hospitals across 106 cities.
- Threat actor (X post dated 27 Nov) claims to be "selling 24.5 GB of data" taken in November 2026: 13.6 million patient registrations (names, addresses, phone numbers, dates of birth); about 230,000 PAN numbers; clinical records; around 2 million DICOM imaging studies; data from 264 hospitals. **The claim has not been independently verified.**
- Company confirmed an extortion demand; its review had not confirmed clinical data: "clinical data has not been indicated/confirmed in our findings to date." It reported to CERT-In and law enforcement. It did not answer MediaNama's ten questions.
- No hospital is named. **Run B must not name or guess hospitals.**
- MediaNama notes: CERT-In Directions (28 Apr 2022) require specified incidents to be reported to CERT-In within six hours; when software runs in a hospital, the hospital is generally the Data Fiduciary and the vendor a Data Processor.

**What DPDP says about breaches — and when** [H2][H3]
- DPDP Act 2023 s.8(6) and Rule 7 of the DPDP Rules 2025 (notified 13 Nov 2025): a Data Fiduciary must inform the Data Protection Board and each affected person; initial intimation "without delay" and a detailed report to the Board within 72 hours; notice to individuals through their account or registered contact [H1][H2].
- Penalties up to Rs 200 crore for failure to notify; up to Rs 250 crore for failing reasonable security safeguards [H1].
- **Commencement caveat (important):** the Rules were phased. The Board's establishment took effect immediately; Data Fiduciary obligations take effect after 18 months — **13 May 2027** [H2]. English Episode 23's Global Watch (verified on `weekly/2026-11-15`) also recorded 13 May 2027 as when "people's data rights, breach-notification duties and Board penalties begin". So **today the DPDP duty to tell affected patients is not yet enforceable**; CERT-In reporting (to the government, not to patients) applies now. MediaNama's article presents the DPDP duties without this caveat — **Run B: say "May 2027 से लागू होगा" and verify Rule 7's commencement once more against the MeitY gazette notification.**

**Delhi fake-medicine racket using a stolen customer database (The420.in, 4 Dec 2026)** [H4]
- Delhi Police IFSO says 933 people were cheated of "nearly Rs 3 crore"; bank records so far trace about Rs 20 lakh (mostly cash on delivery).
- Four call centres (Mangolpuri, Rani Bagh, Pitampura); targets in Bihar, Maharashtra, Tamil Nadu, Odisha, Karnataka, UP.
- Allegedly used confidential customer databases of Atiya Healthcare Pvt Ltd and its distributor, obtained without authorisation, to find past buyers.
- Ads on Facebook, Instagram and adult sites → WhatsApp chats with people posing as doctors; fabricated videos of the company's founder; products Rs 3,000–5,000.
- 12 arrested in a 30 Oct raid; alleged mastermind arrested late November (13 total). Victims hard to reach because the products were for sensitive concerns.
- **Source status:** The420.in (opened); The Hans India report of the same date found by the research pass. Attribute: "पुलिस के मुताबिक".

**Supporting (optional, date just outside window)** [H5]
- Indian Express "The Safe Side" (dated 6 Dec, read via secondary pages only): a Pune woman lost Rs 3.85 lakh after searching online for a hospital's number; the caller made her install an APK that intercepted OTPs. Advice: report to **1930**, download apps only from official stores. **Use only if Run B can open the Indian Express original; otherwise drop.**

**Listener scenarios (prompts for Run B, not facts)**
- A caller says "आपकी report आई है, एक medicine ज़रूरी है" and knows your hospital and visit date.
- A WhatsApp "doctor" offers a private-problem cure after you bought something online.
- You search "XYZ hospital contact number" and the top number asks you to install an app.
- Your hospital sends an SMS saying "our software provider had an incident" — what to ask.

**A simple three-step rule (for Run B to phrase in Hindi):**
1. रुकें — caller आपकी details जानता है, इसका मतलब यह नहीं कि वह असली है।
2. खुद call करें — hospital का number उसकी official website या bill/card से लें, search ad से नहीं।
3. Report करें — 1930 या cybercrime.gov.in; पैसे या app install की माँग पर बात ख़त्म।
(Run B: verify cybercrime.gov.in and 1930 on an official page before scripting.)

## 4. What Run B must verify before scripting (gaps — do not invent)

- Rule 7 / s.8(6) commencement date on the MeitY gazette notification (expected 13 May 2027).
- Whether Shivam Medisoft or any hospital has issued a further statement after 1 Dec; whether CERT-In has commented.
- Indian Express "The Safe Side" original (else drop H5).
- Official 1930 / cybercrime.gov.in reference (MHA/I4C page).
- Do not state the 13.6 million figure without "hacker का दावा"; do not say patient data "leak हो गया" as fact.

## 5. Limits

- The Shivam Medisoft breach is a **claim**; only one outlet (MediaNama) has reported it in depth; the company disputes clinical data exposure.
- The Delhi racket is a police account; no charges have been tested in court.
- No national data on how often Indian hospital vendors are breached was verified.
- Educational content only: no medical advice; no advice to stop using hospital services or apps.

## 6. Sources

| ID | Source | Date | Claims | Opened? |
|---|---|---|---|---|
| H1 | MediaNama — Shivam Medisoft extortion and alleged breach — https://www.medianama.com/2026/12/223-shivam-medisoft-extortion-data-breach/ | 1 Dec 2026 | Company facts, claims, company statement, CERT-In 6 hours, DPDP s.8(6)/Rule 7, penalties, fiduciary/processor | Yes |
| H2 | Khaitan & Co ERGO — "Digital Personal Data Protection Rules" — https://www.khaitanco.com/sites/default/files/2025-11/ERGO%20-%20Digital%20Personal%20%20Data%20Protection%20Rules%20-%2015%20November%202025.pdf | 15 Nov 2025 | Breach-intimation contents/timelines; phased commencement (Board immediate; fiduciary obligations 13 May 2027) | Yes |
| H3 | English Ep 23 research (branch `weekly/2026-11-15`), Global Watch — DPDP Consent Manager registration | 8–14 Nov 2026 | 13 May 2027 start of breach-notification duties | Repo |
| H4 | The420.in — "Delhi Police Bust Fake Unani Medicine Racket, 933 Patients Cheated of Nearly Rs 3 Crore" — https://the420.in/?p=147930 | 4 Dec 2026 | All racket facts | Yes |
| H5 | Indian Express "The Safe Side" — fake hospital helpline/APK (via secondary pages) | 6 Dec 2026 | Optional | No (original blocked) |
