# Research and Duplicate Screen — LifeeCode English Episode 25

**Coverage window:** Sunday 22 November – Saturday 28 November 2026 (America/New_York)
**Prepared:** Sunday 29 November 2026 (Run A — Research)
**Branch:** `weekly/2026-11-29`
**Status:** Research complete for Run C. Nothing published, posted, uploaded or merged.

> **Week note:** Thanksgiving week. Congress was in recess (23–27 Nov), FDA posted no digital-health guidance or consumer-device clearances, and no FTC, HHS OCR, ONC or CMS digital-health action was found in the window. The slate below is built from what could be verified; it is thinner than usual and says so.

---

## 1. Sequential episode baseline

- `main`'s `editorial/archive/episode-index.md` still says "Next episodes: English 23, Hindi 21", because **`weekly/2026-11-15` (English 23 / Hindi 21) and `weekly/2026-11-22` (English 24 / Hindi 22) have not been merged into `main`.** Both hold complete packages with open pull requests. Following the practice of the last two Run A sessions, this run numbers the new work **English Episode 25** and **Hindi Episode 23**, and the index on this branch carries the English 23–24 and Hindi 21–22 rows forward.
- Last briefs published on the site: Episode 12 (`brief-data/12.json`) and Episode 22 (`brief-data/22.json`, merged in PR #1).
- **Needs the creator's judgement:** two English episodes (23, 24) are waiting for review. If either is dropped, renumber before Run C writes `brief-data/25.json`.

## 2. Archive check and explicit limitations

| Source | What was available |
|---|---|
| `client/src/content/lifeecode/pages.ts` (legacy issues 1–3, 5–9, 11) | Titles (Issue 11 also its signal line) |
| `brief-data/12.json`, `brief-data/22.json` | Full briefs |
| `weekly/2026-11-15` — English 23 research screen, Hindi 21 notes | Full research |
| `weekly/2026-11-22` — English 24 research screen, Hindi 22 notes | Full research |
| `editorial/archive/episode-index.md` (from `weekly/2026-11-22`) | Episode list |

**Limitations:** English 13–21 and Hindi 11–19 were produced in Manus and are not in this repository by title or content, so they could not be screened — the creator should check the five stories against his memory of September–October episodes. Legacy Episodes 1–3, 5–9 and 11 were screened by title only.

## 3. Editorial theme and working title

**Theme:** *When the device is fine but the data isn't — and when the alarm itself is the problem.* A heart-device maker discloses that a phone-call scam let attackers download records that can tie patients to their implanted devices, while stressing the devices and remote monitoring were untouched. The FDA flags a connected insulin pump whose false alarms pause insulin — 1,248 serious injuries reported. A Shanghai trial shows connected home BP cuffs plus telemedicine nudged blood pressure down modestly. The UK opens a regulator sandbox for mental-health AI. And a new EU report finds only 28% of Europeans accessed their health records online.

**Working title (deep dive):** *The Breach That Knows Your Device: What Boston Scientific's Phone-Scam Breach Means for Implant Patients*
(Alternative: *Your Pacemaker Wasn't Hacked — Your Paperwork Was*)

## 4. Progressive-versus-cautionary balance

**3 progressive : 2 cautionary** (meets the rule).

| # | Story | Lean |
|---|---|---|
| 1 | Boston Scientific vishing breach: device serial numbers and treatment-relationship data (Under the Microscope) | Cautionary |
| 2 | FDA: Tandem Mobi insulin pump recall — false occlusion alarms suspend insulin | Cautionary |
| 3 | SIMPLE RCT: home BP self-monitoring + telemedicine + simplified pills (JAMA Netw Open) | Progressive (modest) |
| 4 | UK MHRA + NICE launch "AI in Mental Health Airlock" sandbox | Progressive |
| 5 | Health at a Glance: Europe 2026 — online record access 28% (2024) vs 10% (2020) | Progressive (with equity caveat) |

## 5. Duplicate-screen table (every candidate considered)

| Candidate | Date | Editorial status | Duplicate result | Reason |
|---|---|---|---|---|
| Boston Scientific data incident (vishing, May 2026); 117,789 per Texas AG via BleepingComputer | Incident 7–12 May; reported 27 Nov | **Selected — Under the Microscope** | Adjacent to Ep 22 (vendor breach), Ep 24 S4 (SBC clinic breach) | First device-maker breach in the archive; new angle — device serial numbers as identity-linking health data; social engineering not software flaw; separate from device safety. In-window element is the public count/report (27 Nov), not the incident. |
| FDA — Tandem Mobi insulin pump recall (false-positive occlusion alarms) | FDA page 25 Nov | **Selected — Signal 2** | No match | No insulin-pump or connected-device recall in recent episodes. Primary source. Recall began Sept; the FDA notice and serial-number list are new. |
| SIMPLE RCT (Shanghai), JAMA Netw Open e2645941 | Online 25 Nov | **Selected — Signal 3** | Loosely adjacent to Ep 22 S2 / Hindi 20 (smartwatch BP) | Different technology (validated cuff + telemedicine), RCT design. Use Hindi 20's "cuff still matters" as a callback. |
| UK MHRA/NICE AI in Mental Health Airlock | 23 Nov | **Selected — Signal 4** | Adjacent to Ep 24 S3 (emotional-support AI, Japan), Ep 24 GW alt (MHRA women's health) | New: a regulator building a test route for mental-health AI. Callback to Ep 24 S3. |
| Health at a Glance: Europe 2026 (EC/OECD) digital chapter | 25 Nov | **Selected — Signal 5** | Adjacent to Ep 24 deep dive (US records to apps) | European counterpoint: rights exist, use is low and unequal. Only one verified figure. |
| South Korea MOHW/KHIS health & medical data guideline revision (pseudonymised data; generative-AI limits) | 26 Nov | **Global Watch** (see §7) | No match | Strategically distinct: a government rule on putting patient data into consumer chatbots. Primary release not found. |
| South Korea MFDS ban on AI-generated "fake doctor" ads | 27 Nov | Reserve / Global Watch alternate | Adjacent to Ep 23 S4 (drug ads sway chatbots) | Secondary only (Seoul Economic Daily); consumer-protection rather than data. |
| Colla Health breach (336,438; Metabase zero-day) | Letters 16 Nov; count reported 24 Nov | Rejected — reserve cautionary | Breach theme | Notice predates window; count secondary (HIPAA Journal citing Oregon AG). |
| Prism Medical Products breach (~1.33M) | Disclosures 30 Oct–17 Nov | Rejected | Breach theme | Outside window. |
| Bausch Health / MedCom Solutions breaches | Filed ~24–25 Nov / notice 13 Nov | Rejected | Breach theme | No count; thin facts / outside window. |
| CHU Guadeloupe suspected ransomware | Reported 25 Nov | Rejected (possible Global Watch alt) | No match | Secondary only (The Record); attribution unconfirmed. Patient-safety value; no data angle confirmed. |
| OpenAI ChatGPT Health privacy notice (health-referencing chats may train models) | Updated 19 Nov | Rejected — outside window | Adjacent to Ep 24 rejected Gemini retention item | Strong consumer value; effective 19 Nov, before window. Consider for a later explainer. |
| "Workplace AI Use in Health Care…" (JAMA Health Forum) | 25 Nov | Rejected | — | Abstract not opened. |
| TEACH tele-ICU cluster RCT (JAMA) | 25 Nov | Rejected | — | Results page not found or opened. |
| Students using AI for mental-health support (JMIR Mental Health, Bath) | 23 Nov | Rejected | Strong overlap with Ep 24 S3 | Journal page not opened; single university, 9.1% response. |
| PNAS synthetic mammograms / trial data | 23 Nov | Rejected | — | Journal page not opened; no numbers. |
| Race adjustment in clinical algorithms; LVAD decision aid (JAMA Netw Open) | 23–24 Nov | Rejected | — | Not opened. |
| Smart-ring sleep regularity (Fortune 27 Nov) | Paper 12 Nov | Rejected | **Duplicate** of Ep 23 S5 | Outside window and covered. |
| REM sleep / 95,000 wearable users (PLOS Med) | Sept 2026 | Rejected | — | Outside window. |
| PulseAI smartwatch ECG 510(k) | Decision 27 Oct | Rejected | — | Outside window. |
| EU EUDAMED device-registration transition ends | 28 Nov | Rejected | — | Compliance milestone; low consumer relevance. |
| Singapore enhanced HealthHub launch | 25 Nov | Rejected | Follow-up to Ep 24 GW alt | Primary opened, low novelty; one-line callback possible. |
| India: TANUH AI oral-cancer screening in 9 states (Health Secretary review) | 27 Nov | Hindi alternate | — | Secondary (ANI-based); no accuracy data. |
| India: ABHA OTP hesitancy on e-RaktKosh (Pune); UP CHO ABHA linking 5% | 23–28 Nov | **Used for Hindi Ep 23** | Adjacent to Hindi 21 | India-specific, better for Hindi. |
| PCI on AI prescribing / online pharmacies | ~28–29 Nov | Rejected | Adjacent to Hindi 22 | Date borderline; commentary. |
| CMS CY2028 MA/Part D proposed rule (e-prior auth) | ~20 Nov | Rejected | — | Outside window; not verified on cms.gov. |
| FDA CDRH / FTC / OCR / CISA ICSMA sweep | 22–28 Nov | None usable | — | CDRH "What's New" and FDA press list opened: only Tandem relevant. FTC health page: no action after 29 Oct. CISA ICSMA listing returned stale content — a medical advisory in the window cannot be fully excluded. |

## 6. Selected main stories — evidence/status lines

| # | Story | Evidence / status line (put near the first claim) | Primary source read |
|---|---|---|---|
| 1 | **Under the Microscope — The Breach That Knows Your Device.** Attackers used phone-based social engineering to reach Boston Scientific's cloud business apps and download data that may include patients' names, dates of birth and device serial numbers. | **Company disclosure (incident web page + notification letters); incident May 2026; affected count 117,789 reported by BleepingComputer from the Texas AG portal (27 Nov) — regulator entry not opened.** | Company data-incident page [S1]; BleepingComputer [S2] |
| 2 | **A connected insulin pump's false alarms can pause insulin.** | **FDA recall notice (FDA: "the most serious type"), 25 Nov 2026; company-reported injury count.** | FDA recall page [S3] |
| 3 | **Home BP cuffs + telemedicine + simpler pills lowered blood pressure a little.** | **Peer-reviewed RCT (JAMA Network Open), 364 adults, four Shanghai centres, 6 months; modest effect; control-rate difference not significant.** | PMC full text [S5] |
| 4 | **UK regulators open a test route for mental-health AI.** | **Regulator programme launch (MHRA + NICE); applications open; no product approved; up to five organisations.** | gov.uk release [S6] |
| 5 | **Europeans have digital record rights — few use them.** | **Official EC/OECD report (Health at a Glance: Europe 2026); Eurostat-type survey figure, ages 16–74, previous three months.** | EC report page [S7]; EC newsletter [S8] |

### Key verified facts by story

**1. Boston Scientific (deep dive)** — [S1][S2]
- Company page: attackers "gained access to certain cloud-based IT business applications through social engineering (vishing) tactics" — tricking people into giving log-in credentials [S1].
- "Downloaded data between May 7 and May 12, 2026"; company "became aware … on May 12, 2026" [S1].
- Data "may include name, contact information, date of birth, medical device information such as serial number"; for "a limited number of individuals" also passport number, Social Security number or financial account information [S1].
- Not included: "data from remote monitoring systems (such as the LATITUDE Patient Management System)", clinical case management/workflow applications, or "patient medical record systems" [S1].
- "No impact to the operation, performance, remote monitoring or safety of Boston Scientific products or medical devices" [S1].
- Support "may include" call-centre support, credit monitoring and identity-theft protection depending on data affected [S1]. Page is undated, gives no count or mailing date; says the incident is separate from one reported in August 2026 [S1].
- BleepingComputer, 27 Nov 2026: 117,789 people per the Texas AG portal; lists name, address, SSN, government ID, medical information, health-insurance information, date of birth [S2]. **Discrepancy:** the company page does not list medical-record or insurance data; BleepingComputer's text contains a garbled date ("data breach occurred on November 5"). **Run C: attribute the count ("according to the Texas attorney general's breach list, as reported by BleepingComputer"), use the company's own data-type list, and re-try the Texas AG portal.**
- **Hidden risk (analysis, not a sourced claim):** a device serial number plus name and date of birth links a person to a specific implanted device, which reveals a heart condition and could make targeted "device recall" or "billing" phone scams more convincing. Note the ~6-month gap between discovery (12 May) and public reporting (late November) — state it as a gap between dates, not as a legal violation (notification deadlines were not checked).
- **What patients can do:** read any letter carefully and verify by calling the number on the manufacturer's official website or the clinic, not the caller; the company never needs your password by phone; device follow-up through your clinic is unchanged per the company.

**2. Tandem Mobi recall** — [S3][S4]
- FDA page published 25 Nov 2026: "All Tandem Mobi Insulin Pumps with Interoperable Technology"; pumps needing replacement listed by serial number [S3].
- "Certain Tandem Mobi insulin pumps may generate false-positive occlusion alarms and incorrectly suspend insulin delivery"; can "increase the risk of elevated blood glucose levels"; severe hyperglycemia "may require medical intervention or hospitalization" [S3].
- "As of October 28, 2026, Tandem Diabetes has reported 1,248 serious injuries and no deaths associated with this issue" [S3].
- "The FDA has identified this recall as the most serious type" [S3]. Customer letters sent 23 Sep 2026 [S3].
- Actions: listed pumps — request replacement; all users — keep responding to alarms, turn on app push notifications, monitor glucose, keep a backup insulin method; non-listed pumps can continue in use with instructions [S3].
- Context (secondary): >80,000 pumps; earlier press reported 230 adverse events as of 29 Oct (MedTech Dive [S4]). **Use the FDA figure; do not reconcile the counts.** Cause details (drive-module friction) are secondary — attribute or omit.
- Do not mix with the separate April 2026 Mobi software correction.

**3. SIMPLE trial** — [S5]
- "Simplified Regimen for Hypertension Management With Telemedicine and Blood Pressure Self-Monitoring: A Randomized Clinical Trial", JAMA Netw Open 2026;9(11):e2645941, doi 10.1001/jamanetworkopen.2026.45941, online 25 Nov 2026.
- Open-label RCT, four Shanghai centres, enrolment 2021–2023 (ChiCTR2000037217); 364 randomized (180 intervention, 184 usual care).
- Intervention: home BP monitor with automatic upload, biweekly telemedicine review, stepwise single-pill combinations, free monthly drug delivery.
- 6 months: office systolic difference −3.9 mm Hg (95% CI −7.5 to −0.3; P = .03); diastolic −3.1 mm Hg (95% CI −5.6 to −0.7); BP control 73.3% vs 67.4% (P = .27, not significant); discontinuation for adverse events 8.3% vs 0.5% (P < .001).
- Limits: 6 months; bundled intervention; open label; available-case analysis; free devices/drugs in urban Shanghai; monitors supplied by a device company (authors report no conflicts).
- Data angle: readings flow automatically to a clinical team — ask who stores uploads and for how long.

**4. UK AI in Mental Health Airlock** — [S6]
- gov.uk, 23 Nov 2026: "a new regulatory sandbox" expanding the MHRA AI Airlock, run by MHRA and NICE (HTA Lab), part of phase two of a Wellcome-funded programme.
- "Up to five organisations will be selected"; "Applications close on 22 January 2027, at 17:00."
- "More than one in three adults (37%) have used an AI chatbot to support their mental health or wellbeing" — Mental Health UK/Censuswide poll, 2,000 UK adults, 27 Oct–3 Nov 2025.
- Mind's Sarah Hughes quoted: "The public are at risk of harm if AI regulation isn't fit for purpose" (wording from research pass; Run C re-check before quoting).
- Safeguard: a sandbox tests how regulation should work; it approves nothing.

**5. Health at a Glance: Europe 2026** — [S7][S8]
- Published 25 Nov 2026 by the European Commission and OECD [S7][S8].
- "28% of people aged 16-74 had accessed their records online in the previous three months in 2024, compared to 10% in 2020"; slow uptake among "older people and those with lower levels of education" [S8].
- Chapter asks whether "more than 10 years of investment have led to wider use, fairer access and better care, and how ready health systems are to use AI"; EHDS reuse provisions from March 2029 [S7].
- **Gap:** full report/OECD page not opened; no AI-readiness numbers verified. Run C uses only the figures above.

## 7. Global Watch decision

**Include one Global Watch item (conditional): South Korea limits generative AI use with medical data.** On 26 November the Ministry of Health and Welfare and the Korea Health Information Service fully revised the health and medical data guidelines [S9]:
- Medical data "cannot be entered into general subscription-based services"; secure enterprise or closed-cloud AI services are allowed only on domestic servers, with entered data blocked from storage and training [S9]. The 3 Nov draft coverage named consumer ChatGPT, Gemini and Claude tiers as unusable [S10].
- Pseudonymised-data review eased: standardised data meeting safety criteria can be exempt from review; risk-tiered review (one staff reviewer for low, two or more incl. a board member for medium, full board for high); documents "fall to 10 from 23" [S9] (draft described 3/7/9 by tier [S10]).
- **Strategic value:** a national government drawing a hard line on clinicians pasting patient data into consumer chatbots — distinct from anything in recent episodes and directly relevant to the archive's AI-in-care thread.
- **Safeguards / limits:** primary MOHW release **not found**; facts come from Seoul Economic Daily (26 Nov) and Dailymedi draft coverage (4 Nov). No effective date stated. Attribute: "according to Korean press reports of the ministry's announcement." **Run C should try once more for the MOHW/korea.kr release; if it cannot be found, the creator may prefer to omit Global Watch** with the reason: "the strongest international signal could not be confirmed against a government source."
- Alternates tested: Korea MFDS ban on AI "fake doctor" ads (secondary only); CHU Guadeloupe ransomware (secondary, unconfirmed); Singapore HealthHub (low novelty); EUDAMED deadline (compliance only).

## 8. Editorial safeguards (for Run C)

- **Boston Scientific:** "the company says"; "phone-based scam (vishing)"; "may include"; never "pacemakers hacked" or "medical records stolen"; device and remote-monitoring safety unaffected per the company; count attributed; avoid implant/X-ray fear imagery. Privacy Rating: **Medium-High** (identity-linking device data; limited SSNs).
- **Tandem:** "FDA says"; "the company reported 1,248 serious injuries"; no deaths; never generalise to other pumps or CGMs; not personal advice — "follow the FDA notice and talk to your diabetes care team". Privacy Radar: Low data risk, high safety relevance; action = check serial number via FDA/Tandem notice.
- **SIMPLE:** "modestly lowered"; control rate "not significantly different"; more people stopped for side effects; Shanghai, 6 months; not a smartwatch study.
- **Airlock:** sandbox, not approval; 37% is a 2025 UK poll. Gentle support line for anyone struggling.
- **Health at a Glance:** EU figure, ages 16–74, three months; avoid comparing directly to US numbers.
- **Korea (if used):** attributed to press reports; no effective date; do not say "Korea bans ChatGPT".
- Medical-information notice required in brief, scripts and metadata.
- Suggested Privacy Radar: Boston Scientific — Medium-High; Tandem — Low (safety notice, not a data event); SIMPLE — Low-Medium (home readings uploaded to clinic platform); Airlock — Medium (sensitive conversations in mental-health AI); Health at a Glance — Low-Medium.

## 9. Complete source record

| ID | Source | Date | Claim(s) supported | Opened? |
|---|---|---|---|---|
| S1 | Boston Scientific — Data incident notice — https://www.bostonscientific.com/en-US/data-incident.html | Undated (incident May 2026) | Method, dates, data types, exclusions, device-safety statement, support | Yes (twice, independent passes) |
| S2 | BleepingComputer — "New Boston Scientific data breach exposes personal, medical info" — https://bleepingcomputer.com/news/security/new-boston-scientific-data-breach-exposes-personal-medical-info | 27 Nov 2026 | 117,789 count (citing Texas AG); data types per AG listing | Yes (secondary, twice) |
| — | Texas AG data security breach reports — https://oag.my.site.com/datasecuritybreachreport/apex/DataSecurityReportsPage | — | Primary for the count | **No (timed out) — Run C retry** |
| S3 | FDA — "Insulin Pump Recall: Tandem Diabetes Removes Tandem Mobi Insulin Pumps" — https://www.fda.gov/medical-devices/medical-device-recalls-and-early-alerts/insulin-pump-recall-tandem-diabetes-removes-tandem-mobi-insulin-pumps | 25 Nov 2026 | All Story 2 facts | Yes (twice) |
| S4 | MedTech Dive — Tandem recall — https://www.medtechdive.com/news/tandem-recalls-mobi-insulin-pump-reports-230-adverse-events/874386/ | 11 Nov 2026 | Context: >80,000 pumps; earlier event count; cause | Yes (secondary) |
| S5 | JAMA Netw Open (PMC full text) — SIMPLE trial — https://pmc.ncbi.nlm.nih.gov/articles/PMC13810246 (doi 10.1001/jamanetworkopen.2026.45941) | 25 Nov 2026 | All Story 3 facts | Yes (twice) |
| S6 | GOV.UK — "AI in Mental Health Airlock to support safe innovation" — https://www.gov.uk/government/news/ai-in-mental-health-airlock-to-support-safe-innovation | 23 Nov 2026 | All Story 4 facts | Yes (twice) |
| S7 | European Commission — Health at a Glance: Europe 2026 — https://health.ec.europa.eu/state-health-eu/health-glance-europe/health-glance-europe-2026_en | 25 Nov 2026 | Release date; digital chapter scope; EHDS 2029 | Yes |
| S8 | EC SANTE newsletter — https://ec.europa.eu/newsroom/sante/newsletter-archives/81812 | 25 Nov 2026 | 28% vs 10%; uptake gaps | Yes (twice) |
| S9 | Seoul Economic Daily — "Korea eases rules on pseudonymized medical data research" — https://en.sedaily.com/business/2026/11/26/korea-eases-rules-on-pseudonymized-medical-data-research | 26 Nov 2026 | Global Watch facts | Yes (secondary, twice) |
| S10 | Dailymedi — draft guideline coverage — https://dailymedi.com/news/news_view.php?wr_id=942171 | 4 Nov 2026 | Draft details; named consumer AI services | Yes (secondary) |
| S11 | Seoul Economic Daily — AI "fake doctor" ad ban — https://en.sedaily.com/business/2026/11/27/korea-bans-ai-generated-fake-doctors-in-health-product-ads | 27 Nov 2026 | GW alternate | Yes (secondary) |
| S12 | HIPAA Journal — Colla Health / Bausch / OPN — https://www.hipaajournal.com/colla-health-bausch-health-opn-healthcare-data-breaches/ | 24 Nov 2026 | Rejected reserve | Yes (secondary) |
| S13 | The Record — Guadeloupe hospital ransomware — https://therecord.media/guadeloupe-ransomware-hospital-cyber | 25 Nov 2026 | GW alternate | Yes (secondary) |
| S14 | OpenAI — Health Privacy Notice — https://openai.com/policies/health-privacy-policy/ | Updated 19 Nov 2026 | Rejected (outside window) | Yes |
| S15 | MOH Singapore — enhanced HealthHub speech — https://www.moh.gov.sg/newsroom/speech-by-mr-ong-ye-kung--minister-for-health-and-coordinating-minister-for-social-policies--at-the-launch-of-the-enhanced-healthhub--25-november-2026-/ | 25 Nov 2026 | Rejected (low novelty) | Yes |
| S16 | HPRA — EUDAMED mandatory modules — https://www.hpra.ie/news-events/news/article/mandatory-use-of-eudamed-modules-for-medical-devices | — | Rejected | Yes |
| S17 | EurekAlert — Bath students & AI mental-health support — https://www.eurekalert.org/news-releases/1153013 | 23 Nov 2026 | Rejected | Yes (release only) |
| S18 | FDA CDRH What's New — https://www.fda.gov/medical-devices/medical-devices-news-and-events/cdrh-new-news-and-updates ; FDA press announcements — https://www.fda.gov/news-events/fda-newsroom/press-announcements | 22–28 Nov | Negative sweep | Yes |

**Could not be opened / checked this run:** Texas and California AG breach portals; Boston Scientific California sample letter (DocumentCloud); MOHW/korea.kr primary release; JAMA pages for TEACH and Workplace AI; JMIR Mental Health article; CISA ICSMA listing (stale cache); HHS OCR newsroom listing; OECD report page; nature.com, ai.nejm.org and thelancet.com listings. None is relied on for a claim beyond what is marked.

Research method note: four parallel research passes (US regulation; peer-reviewed studies; privacy/security; international/India) opened source pages; a separate verification pass re-opened S1, S2, S3, S5, S6, S7, S8 and S9 and recorded discrepancies (Boston Scientific data types; Korea document counts). Web pages were read through a summarising fetch tool — Run C should re-check exact quotation wording before publishing.

## 10. Run C verification note (Monday 30 November 2026)

- Run C attempted to re-open S1, S2, S3, S5, S6, S7 and S8 and the Texas AG portal for exact wording. **Every page fetch was refused in this unattended session** (the fetch tool's permission request timed out), so no source was re-opened in Run C. The package relies on Run A's two independent reads of each source recorded above. Direct quotations were limited to short phrases Run A recorded verbatim (Boston Scientific: "gained access to certain cloud-based IT business applications", "no impact"); the Mind quote in S6 was **not** used because it was flagged for re-checking.
- Texas AG portal: still not opened; the 117,789 count stays attributed to BleepingComputer.
- Korea MOHW primary release: a Korean-language search found no ministry or korea.kr release, but did surface several additional Korean outlets dated 26 November reporting the same revision (e.g. Financial News, Asia Economy, Kukmin Ilbo/Kuki News, Hit News, AI Times, Korean Hospital Association's 병원신문). Their headlines are consistent with S9 (no consumer subscription AI for medical data; domestic servers required; risk-tiered pseudonymised-data review). They were not opened, so they are not cited. Global Watch was **included**, attributed to press reports, with the alternative omission note left for the creator (see the pull request).
- Privacy ratings were mapped to the site's three-level scale: Boston Scientific High (research suggested Medium-High); SIMPLE Medium (Low-Medium); Health at a Glance Low (Low-Medium).
