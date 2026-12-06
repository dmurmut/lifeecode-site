# LifeeCode Hindi — Episode 24 · Verification Log

**Run:** B (Hindi package), Sunday 6 December 2026 · Branch `weekly/2026-12-06`
**Coverage window:** Sunday 29 November – Saturday 5 December 2026 (America/New_York)

Sources were re-opened in this run (6 Dec 2026) through a fetch tool that summarises pages and caps quotations, so quotes are short. **Two research-note sources could not be opened in this run** (MediaNama [H1] and the Khaitan ERGO PDF [H2]: the fetch permission request went unanswered in this unattended run). Their claims were re-checked against other sources where possible; anything that rested only on them was dropped from the script.

## Claims used in the script

| # | Claim as used | Source | Status |
|---|---|---|---|
| 1 | Shivam Medisoft is a Hyderabad-based hospital-software company (NeoSoft HMS: registration, EMR, lab, radiology, pharmacy, billing); its brochure says 1,000+ hospital clients in India | [H1b] CyberDelegate, 2 Dec 2026 | Verified (secondary, citing MediaNama). "Since 2002" and "106 cities" from the research notes were **not** re-verified — dropped |
| 2 | X post dated 27 Nov by a threat-intelligence account: seller claims ~24.5 GB taken in Nov 2026; 13.6 million patient registrations (names, addresses, phone numbers, DOB); ~230,000 PAN numbers; imaging data and radiology reports; 264 hospitals | [H1b] | Verified as a **claim**. Script always says "hacker का दावा". "~2 million DICOM studies" not in the re-opened source — script says only "scan/imaging data" |
| 3 | Company acknowledged an extortion communication; its review had not indicated or confirmed clinical data; reported to CERT-In and law enforcement; called other figures unverified; did not answer MediaNama's ten questions | [H1b] | Verified |
| 4 | No hospital named; no confirmed account of how access occurred; theft not confirmed | [H1b] | Verified (absence). Script names no hospital |
| 5 | No further company/CERT-In statement found after 2 Dec | search, 6 Dec | Checked — none found |
| 6 | CERT-In directions (28 Apr 2022): service providers, intermediaries, data centres, body corporates and government organisations must report cyber incidents, including data breaches/leaks, to CERT-In within six hours | [H6] Hunton | Verified. This is a report to the government, not to patients |
| 7 | DPDP Rules notified Nov 2025 with an 18-month phased rollout | [H7] PIB (says 14 Nov); [H8] SCC Online (says 13 Nov) | Verified. Script says "नवंबर 2025" to avoid the 13/14 mismatch |
| 8 | Rules 5–16 (incl. breach intimation) take effect 13 May 2027 | [H8]; consistent with [H2] via research notes and [H3] | Verified via SCC Online schedule. **MeitY gazette itself not opened** — creator may wish to confirm |
| 9 | Breach: fiduciary must inform affected people without delay, in plain language — what happened, likely impact, steps taken, contact for help | [H7] | Verified |
| 10 | Board: initial intimation, detailed report within 72 hours | [H8] | Verified |
| 11 | Penalties up to ₹200 crore (failure to notify Board/people); up to ₹250 crore (failure of reasonable security safeguards) | [H7] | Verified |
| 12 | Data Fiduciary = decides why/how data is processed; Data Processor = processes on its behalf | [H7] | Verified definitions. **The line "hospital पहला, software company दूसरी" is LifeeCode's plain-language application, not a quoted legal finding** — flagged in the script as "आम तौर पर" |
| 13 | Delhi Police IFSO (with Special Cell): 933 people allegedly cheated of nearly ₹3 crore; ~₹20 lakh traced so far; mostly cash on delivery | [H4] the420.in, 4 Dec 2026 | Verified |
| 14 | Four call centres (Mangolpuri, Rani Bagh, Pitampura); targets in Bihar, Maharashtra, Tamil Nadu, Odisha, Karnataka, UP | [H4] | Verified |
| 15 | Confidential customer databases of Atiya Healthcare Pvt Ltd and its distributor allegedly obtained without authorisation, used to find past buyers | [H4]; [H4b] 17 Nov | Verified. Police have not said who supplied the data [H4b] |
| 16 | Ads on Facebook, Instagram, adult sites → WhatsApp; people posing as doctors; fabricated videos of the founder; ₹3,000–5,000 products | [H4] | Verified |
| 17 | 12 arrested in 30 Oct raid; alleged mastermind arrested late Nov (13 total) | [H4] | Verified |
| 18 | Victims hesitant: sensitive health concerns, embarrassment and stigma | [H4] | Verified |
| 19 | Pune: woman searched online for an eye hospital's number, caller said phone appointments closed, asked her to install an app; ₹3.85 lakh lost (incident in August; reported 30 Nov) | [H5b] the420.in, 30 Nov 2026 | Verified. Replaces the unopened Indian Express [H5]. Source does **not** say APK or OTP interception — script says only "app" |
| 20 | 1930 cybercrime helpline; portal cybercrime.gov.in; I4C under MHA | [H9] PIB, 7 Oct 2025 | Verified (PIB frames 1930 around online financial fraud) |
| 21 | LifeStance (US): hacking group emailed patients directly; company says a third-party (marketing vendor) site was accessed | [H10] TechCrunch, 2 Dec 2026 | Verified |

## Not used / not verified

- [H1] MediaNama original and [H2] Khaitan ERGO PDF: not re-opened (fetch permission unanswered). Claims carried only where corroborated above.
- [H5] Indian Express "The Safe Side": not opened; dropped. A different, verified report of the same Pune case is used instead [H5b].
- Rule 7 commencement on the MeitY gazette: not opened (see claim 8).
- "Since 2002", "106 cities", "~2 million DICOM studies": dropped.
- Any link between the Shivam Medisoft claim and actual scam calls: none reported — the script keeps the two stories separate and says so.

## Sources

| ID | Source | URL | Date |
|---|---|---|---|
| H1 | MediaNama — Shivam Medisoft extortion and alleged breach (not re-opened) | https://www.medianama.com/2026/12/223-shivam-medisoft-extortion-data-breach/ | 1 Dec 2026 |
| H1b | CyberDelegate — The risk behind hospital software: Shivam Medisoft investigates alleged patient data theft | https://www.cyberdelegate.com/the-risk-behind-hospital-software-shivam-medisoft-investigates-alleged-patient-data-theft/ | 2 Dec 2026 |
| H2 | Khaitan & Co ERGO — DPDP Rules (not re-opened) | https://www.khaitanco.com/sites/default/files/2025-11/ERGO%20-%20Digital%20Personal%20%20Data%20Protection%20Rules%20-%2015%20November%202025.pdf | 15 Nov 2025 |
| H3 | English Ep 23 research, Global Watch (branch `weekly/2026-11-15`) | repo | Nov 2026 |
| H4 | The420.in — Delhi Police bust fake Unani medicine racket, 933 patients cheated | https://the420.in/?p=147930 | 4 Dec 2026 |
| H4b | The420.in — Call centre agents posed as doctors using stolen healthcare data, 12 arrested | https://the420.in/?p=143349 | 17 Nov 2026 |
| H5b | The420.in — Doctor appointment scam: one download costs woman lakhs | https://the420.in/?p=146841 | 30 Nov 2026 |
| H6 | Hunton — India to require cybersecurity incident reporting within six hours | https://www.hunton.com/privacy-and-cybersecurity-law-blog/2022/05/02/india-to-require-cybersecurity-incident-reporting-within-six-hours/ | 2 May 2022 |
| H7 | PIB backgrounder — DPDP Rules 2025 | https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf | 17 Nov 2025 |
| H8 | SCC Online — MeitY notified DPDP Rules 2025 | https://www.scconline.com/blog/post/2025/11/14/meity-notified-digital-personal-data-protection-rules-2025/ | 14 Nov 2025 |
| H9 | PIB — Curbing Cyber Frauds in Digital India | https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/oct/doc2025107659501.pdf | 7 Oct 2025 |
| H10 | TechCrunch — Hacking group claims data breach at therapy platform LifeStance by mass-emailing patients | https://techcrunch.com/2026/12/02/hacking-group-claims-data-breach-at-therapy-platform-lifestance-by-mass-emailing-patients/ | 2 Dec 2026 |

## Limits

- The Shivam Medisoft story is an unverified hacker claim plus a company statement; the re-opened account is a secondary outlet summarising MediaNama.
- The Delhi racket is a police account reported by one outlet; nothing has been tested in court.
- DPDP commencement is verified through a legal publisher and PIB, not the gazette itself.
