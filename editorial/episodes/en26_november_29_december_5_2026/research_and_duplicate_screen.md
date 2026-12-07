# Research and Duplicate Screen — LifeeCode English Episode 26

**Coverage window:** Sunday 29 November – Saturday 5 December 2026 (America/New_York)
**Prepared:** Sunday 6 December 2026 (Run A — Research)
**Branch:** `weekly/2026-12-06`
**Status:** Research complete for Run C. Nothing published, posted, uploaded or merged.

> **Week note:** A normal post-Thanksgiving week. FDA posted several recalls and one software-related Early Alert; HHS OCR announced one HIPAA settlement; FTC, ASTP/ONC, CMS and Congress produced nothing in scope that could be verified. The strongest material was a mental-health provider's vendor breach, a Lancet AI-screening trial and an FDA-funded plan to watch AI devices after they reach hospitals.

---

## 1. Sequential episode baseline

- `main`'s `editorial/archive/episode-index.md` still says "Next episodes: English 23, Hindi 21". **English 23, 24 and 25 (and Hindi 21, 22, 23) are complete packages on unmerged branches** (`weekly/2026-11-15`, `weekly/2026-11-22`, `weekly/2026-11-29`; pull requests #2, #3 and #5 open). Following the practice of the last three Run A sessions, this run numbers the new work **English Episode 26** and **Hindi Episode 24**, and the index on this branch carries the English 23–25 and Hindi 21–23 rows forward.
- Last briefs published on the site: Episode 12 (`brief-data/12.json`) and Episode 22 (`brief-data/22.json`, merged in PR #1).
- **Needs the creator's judgement:** three English episodes (23, 24, 25) are now waiting for review. If any is dropped, renumber before Run C writes `brief-data/26.json`. The backlog also means three pull requests will each edit `episode-index.md`; expect small merge conflicts in that file.

## 2. Archive check and explicit limitations

| Source | What was available |
|---|---|
| `client/src/content/lifeecode/pages.ts` (legacy issues 1–3, 5–9, 11) | Titles (Issue 11 also its signal line) |
| `brief-data/12.json`, `brief-data/22.json` | Full briefs |
| `weekly/2026-11-08` … `weekly/2026-11-29` — English 22–25 research screens; Hindi 20–23 notes | Full research (story lists, Global Watch decisions, rejected candidates) |
| `editorial/archive/episode-index.md` (from `weekly/2026-11-29`) | Episode list |

**Limitations:** English 13–21 and Hindi 11–19 were produced in Manus and are not in this repository by title or content, so they could not be screened — the creator should check the five stories against his memory of September–October episodes. Legacy Episodes 1–3, 5–9 and 11 were screened by title only.

## 3. Editorial theme and working title

**Theme:** *Who is watching after launch?* Health technology rarely fails at the moment it is switched on; it fails later, in places patients never see — a marketing vendor's database, a disinfection counter in dialysis software, an AI tool drifting inside a hospital. This week: an extortion group emailed LifeStance mental-health patients a link to their own leaked data, stolen from an unnamed "patient engagement vendor"; the FDA flagged a home-dialysis console whose software miscounts disinfection cycles; the FDA funded ECRI to build public, real-world performance tracking for AI-enabled devices; a Lancet trial showed AI picking which women get extra MRI after a normal mammogram cut late-found cancers; and a US survey found young adults using chatbots for mental-health support were more often depressed or anxious — and no more likely to seek professional help.

**Working title (deep dive):** *The Vendor Knew You Were in Therapy: What the LifeStance Leak Shows About Mental-Health Data*
(Alternative: *Your Therapist's Marketing Vendor Got Hacked — Then the Hackers Emailed You*)

## 4. Progressive-versus-cautionary balance

**2 progressive : 3 cautionary** (meets the 2:3 rule).

| # | Story | Lean |
|---|---|---|
| 1 | LifeStance Health: vendor breach, extortion group emails patients a leak link (Under the Microscope) | Cautionary |
| 2 | ScreenTrustMRI RCT (The Lancet): AI selects women for supplemental MRI after a negative mammogram | Progressive |
| 3 | FDA Early Alert: Outset Medical Tablo home-dialysis console — software v4.10 miscounts disinfection cycles (plus two hardware issues) | Cautionary |
| 4 | FDA (CDRH) contract to ECRI: real-world performance surveillance for AI-enabled devices | Progressive |
| 5 | JAMA Network Open: young adults' chatbot use for mental-health support associated with more symptoms, not more professional help-seeking | Cautionary |

## 5. Duplicate-screen table (every candidate considered)

| Candidate | Date | Editorial status | Duplicate result | Reason |
|---|---|---|---|---|
| LifeStance Health third-party vendor data incident; Redwire extortion emails to patients | Leak claimed 1 Dec; company notice 3 Dec (HIPAA Journal/GovInfoSecurity say first posted 2 Dec) | **Selected — Under the Microscope** | Adjacent to Ep 22 (vendor breach), Ep 25 (Boston Scientific) | New angle: mental-health provider; non-clinical "engagement" data that still reveals therapy; attackers contacted patients directly; company/attacker data-scope discrepancy. Fully in window. |
| ScreenTrustMRI RCT (The Lancet, doi 10.1016/S0140-6736(26)01728-9) | Online 30 Nov | **Selected — Signal 2** | No match | First AI-screening RCT in the archive. Strong design. Journal page blocked; KI release opened. |
| FDA Early Alert — Outset Medical Tablo console correction | FDA 3 Dec (customer letter 10 Nov) | **Selected — Signal 3** | Adjacent to Ep 25 S2 (Tandem pump recall) | Different mechanism (software counting logic + maintenance), home-use device, remote-monitoring mitigation. Primary source. |
| FDA–ECRI AI-device real-world surveillance contract | 3 Dec | **Selected — Signal 4** | Adjacent to Ep 22 S3 (FDA robots paper) | New: post-market monitoring of deployed AI, public dashboards. Source is ECRI's release (reprint); no FDA announcement found — attribute. |
| JAMA Netw Open — chatbot mental-health support in US young adults (doi 10.1001/jamanetworkopen.2026.47599) | Online 30 Nov | **Selected — Signal 5** | **Adjacent to Ep 24 S3** (emotional-support AI, Japan) | Different population (US, 18–24), new finding on professional help-seeking; pairs with the mental-health deep dive. Run C: one-line callback to Ep 24, don't repeat its numbers. |
| CISA ICSMA-26-335-01 — Mirth Connect / BridgeLink / Open Integration Engine default credentials (CVE-2026-128050, CVSS 9.8) | 1 Dec | Reserve (cautionary) | No match | Strong IT relevance, low consumer relevance; cisa.gov page would not load — secondary only. Possible one-line mention in deep dive "systems that move records". |
| CISA ICSMA-26-335-02 — OFFIS DCMTK (imaging, CVSS 9.1) | 1 Dec | Rejected | — | Secondary only; developer audience. |
| HHS OCR settlement — Electrostim Medical Services ($100,000; 542,990 affected; 2023 ransomware) | 3 Dec | Reserve / Privacy Radar context | Adjacent to Ep 22 | Primary (HHS) found by research pass; old incident, small penalty. Usable as one sentence on "risk analysis". |
| Proliance Surgeons breach, 1,689,801 people | Count reported ~30 Nov–2 Dec; letters 9–11 Nov | Rejected | Breach theme | Notification predates window; count from AG listing not opened. |
| Monash IVF (Australia) data incident | 1–4 Dec | Rejected / Global Watch alternate | — | ASX primary blocked; secondary only (iTnews). |
| Danish regions — SMS vendor OnlineCity.io breach | Reported 5 Dec | Rejected | Adjacent to deep dive | Secondary only (Ritzau/Copenhagen Post). Could illustrate "messaging vendors" if confirmed. |
| Monadnock Community Hospital outage (NH) | Ongoing; update 29 Nov | Rejected | — | Primary blocked; incident type unnamed. |
| CloudSEK — Rhysida affiliate server using an AI coding agent | 29 Nov | Rejected (context) | — | Security research; victims unnamed. |
| Smartphone face-video HbA1c app (Comestai), JMIR Diabetes e104282 | Write-up 4 Dec; **paper date unconfirmed** | Reserve (cautionary) | No match | Excellent consumer debunk (sensitivity 55.5%, specificity 47.7%), but journal page could not be opened and the publication date may be before the window. Consider for Ep 27 if date confirms. |
| MIT — AI infers antidepressant use from breathing during sleep (Nature Biomed Eng) | ~2–4 Dec | Rejected | — | Strong privacy angle; journal page and MIT release not opened; only reposts. |
| BETTER trial — video + nurse telecare for pain (JAMA Netw Open) | 1 Dec | Rejected | — | Null primary result; low health-tech novelty. |
| RSNA 2026 — AI disease risk from 3D body shape; CT fat and CKM staging | 30 Nov / 2 Dec | Rejected | — | Conference abstracts; not peer reviewed; partial numbers. |
| MGB — LLMs triage urgent portal messages (npj Digit Med) | Paper 20 Nov | Rejected | — | Outside window. |
| FDA final order — bone-density estimation software (21 CFR 892.1171) | FR 2 Dec | Rejected | — | Low consumer relevance; classification effective 2024. |
| FDA — Medline electric beds Class I (incl. homecare) | 1 Dec | Rejected | — | Safety, not health tech. |
| FDA — other recalls (Arrow, B. Braun, Merit, Compact Medical) | 30 Nov–3 Dec | Rejected | — | Not health tech. |
| Sara Brenner named acting FDA commissioner | 30 Nov | Rejected (context) | — | Leadership, trade-press only. |
| EU Industrial AI Blueprint — health "game changer" | 30 Nov | **Global Watch** (see §7) | No match | Primary opened. |
| NHS England — next Federated Data Platform market engagement | ~2 Dec | Global Watch alternate | — | Secondary (The Register); date of decision unclear. |
| South Korea data-centred hospitals event (45 hospitals) | 1 Dec | Rejected | Adjacent to Ep 25 GW (Korea) | Repeat country/theme; secondary. |
| UK DHSC device-shortage reporting consultation | 2 Dec | Rejected | — | Supply chain, no tech angle. |
| India — Shivam Medisoft hospital-software extortion claim | MediaNama 1 Dec | **Used for Hindi Ep 24** | — | India-specific; unverified claim — better handled in Hindi with care. |
| India — fake Unani medicine racket using stolen customer database (Delhi Police IFSO) | 4 Dec | **Used for Hindi Ep 24** (supporting) | Adjacent to Hindi 23 | India-specific. |
| India — CATCH 2.0 (IndiaAI/NCG); INST cystic-fibrosis sweat patch | 2–3 Dec | Rejected | — | Startup grant / lab stage. |
| FTC, HHS press room, ASTP/ONC, CMS, House E&C, state AGs | 29 Nov–5 Dec | None usable | — | Negative sweep (see §9). |

## 6. Selected main stories — evidence/status lines

| # | Story | Evidence / status line (put near the first claim) | Primary source read |
|---|---|---|---|
| 1 | **Under the Microscope — The Vendor Knew You Were in Therapy.** | **Company notice (3 Dec 2026) confirms a vendor incident and lists limited data; the 2.1 million figure is the attackers' claim; HaveIBeenPwned's 1.7 million email addresses reported by GovInfoSecurity. No regulator filing as of 3 Dec.** | LifeStance notice [S1]; TechCrunch [S2]; GovInfoSecurity [S3] |
| 2 | **AI-picked extra MRI found cancers mammograms missed.** | **Peer-reviewed RCT (The Lancet), Sweden, 1,315 randomised; outcome = delayed detection over 27 months; AI tool is a research tool without regulatory approval.** | Karolinska/EurekAlert release [S4]; Diagnostic Imaging [S5] |
| 3 | **A home-dialysis machine's software miscounted its own cleaning.** | **FDA Early Alert (3 Dec 2026) — potentially high-risk issue under FDA review; not yet classified; on-site correction; no serious injuries or deaths reported as of 10 Nov.** | FDA page [S6] |
| 4 | **Watching AI after it reaches the hospital.** | **Contract award announced by ECRI (3 Dec 2026); FDA/CDRH is the funder; no FDA statement found; contract value, number of hospitals and devices not disclosed.** | ECRI release (reprint) [S7]; MDDI [S8] |
| 5 | **Young adults lean on chatbots for mental-health support.** | **Cross-sectional survey (JAMA Network Open, 30 Nov 2026), 1,500 US adults aged 18–24; associations only.** | JAMA Netw Open full text [S9] |

### Key verified facts by story

**1. LifeStance (deep dive)** — [S1][S2][S3][S10]
- Notice title: "Notice of Third-Party Vendor Data Incident"; "Last updated December 3, 2026, at 9:24 p.m." [S1].
- "one of our external vendors experienced a cybersecurity incident"; the vendor is "one of our external patient engagement vendors" and has no access to LifeStance's electronic health records system [S1]. Press describe it as a "third-party marketing vendor" [S2][S3]. **Vendor unnamed.**
- Data, per current assessment: "patient names, phone numbers, email addresses, and other limited data elements that are still being assessed" [S1].
- Company has "no indication" that SSNs, insurance policy numbers, financial information, or EHR content — "clinical notes from sessions, treatment plans, diagnoses, medications, or billing information" — were involved [S1].
- "LifeStance's own systems were not compromised in any way" [S1]. "The incident does not impact our business operations or our ability to serve patients" [S1].
- No count. No dedicated helpline or credit monitoring on the page. Advice: some patients were contacted by the unauthorized party with links — "do not click any links or download any information"; LifeStance "will never contact you through an unsolicited call, text, or email to ask for sensitive information" [S1].
- Attackers' claims (Redwire, a new group): data on ~2.1 million people — names, emails, phone numbers, referral sources, in some records the patient's mental-health provider, insurance carrier and appointment dates; plus patient reviews and support tickets "some with sensitive details"; says LifeStance did not pay; emails appeared to come from hacked accounts, not LifeStance [S2]. TechCrunch saw a copy of the data and checked part against public records [S2].
- HaveIBeenPwned added the breach citing "1.7 million unique email addresses belonging to patients and staff" (GovInfoSecurity) [S3]. Patient, staff and contractor information affected per GovInfoSecurity; LifeStance's notice mentions patients only [S3].
- As of Thursday 3 Dec, no report to state or federal regulators or the SEC (GovInfoSecurity) [S3].
- LifeStance's site: software used by more than 8,000 providers in the US (TechCrunch) [S2].
- **Hidden risk (analysis, not a sourced claim):** "non-clinical" engagement data — a provider's name, an appointment date, a referral source, a review — reveals that someone is in mental-health care. HIPAA's protections reach a vendor only through its contract with the provider; whether this vendor was a HIPAA business associate is not known. The extortion email itself is a second harm: it turns a breach into direct pressure on patients.
- **What patients can do (non-medical):** don't click links in messages about the leak; check HaveIBeenPwned for your email; watch for targeted phishing that names your therapist or appointment; ask your provider which vendors receive your contact and appointment data.
- Discrepancy to keep visible: company "limited data" vs attackers' list of providers, insurance carriers and appointments. Use "the company says" / "the attackers claim".

**2. ScreenTrustMRI** — [S4][S5]
- "Supplemental MRI screening for breast cancer in women identified as high risk using artificial intelligence in Sweden (ScreenTrustMRI): a randomised controlled trial", The Lancet, online 30 Nov 2026, doi 10.1016/S0140-6736(26)01728-9 [S4].
- 59,810 women with negative screening mammograms; AI (AISmartDensity) flagged 4,555 (7.6%) as high risk; 1,315 randomised to supplemental MRI or mammography alone; 27-month follow-up; Karolinska University Hospital within the Swedish programme [S4].
- Delayed detection (interval cancer, invasive tumour >15 mm, or lymph-node spread) fell "from 26 to five per 1,000 women" in the MRI-offered group; AI-rated low-risk women (not randomised) had just under 3 per 1,000 [S4]. Research pass (Diagnostic Imaging/CASRAI): 4.8 vs 26.1 per 1,000; difference −21.3 per 1,000 (95% CI −34.9 to −7.7); 84% of the MRI arm had the scan [S5] — **Run C: use the release's rounded figures unless the Lancet page is opened.**
- Limits: mortality effect and cost-effectiveness unknown; AI model "a research tool without regulatory approval"; single centre; false-positive/biopsy figures not verified [S4].
- Conflicts: lead researchers Fredrik Strand and Kevin Smith co-founded ClearScanAI [S4]. Funding: Swedish Cancer Society, Swedish Breast Cancer Association, Region Stockholm, MedTechLabs [S4].
- Data angle: an AI score computed from your mammogram decides who is offered more imaging — ask who holds the score and whether you are told.

**3. Tablo Early Alert** — [S6]
- FDA Early Alert, 3 Dec 2026; Outset customer letter 10 Nov 2026 [S6].
- Consoles PN-0003000 and PN-0006000 (incl. PN-0006001, PN-0007001) [S6].
- Three issues: "software version 4.10 does not count heat disinfection cycles that run as part of a chemical disinfection" so ultrafilters may stay in use longer than intended, with no alarm before failure; reverse-osmosis membranes have no established service life (correction adds yearly replacement); an incorrect connector seal "can harden and deform over time," causing internal leaks [S6].
- Risks: bloodstream infection or pyrogenic reaction; delayed or missed treatment; slip hazard. No serious injuries or deaths as of 10 Nov [S6].
- Mitigation: Outset remotely monitors ultrafilter use on all v4.10 consoles and will replace both ultrafilters at or before 120 heat-disinfection cycles or 175 days [S6]. Consoles stay in use; corrections on site; home programmes should inform home patients [S6].
- Not yet classified by FDA. **Do not confuse** with the 2024 Tablo tubing recall.

**4. FDA–ECRI AI surveillance** — [S7][S8]
- FDA CDRH awarded ECRI a contract "to build a real-world performance surveillance system for artificial intelligence (AI)-enabled medical devices" (ECRI release, 3 Dec 2026) [S7].
- ECRI will "analyze 12 months of real-world performance data from AI-enabled devices used in those hospitals", test select devices in its lab, and publish a web-based monitoring tool with performance dashboards and reports, publicly available [S7].
- Clinical AI Advisory Group of US hospitals; recruitment through March 2027 [S7]. FDA has authorized more than 1,600 AI-enabled devices [S7].
- Quotes: ECRI CEO Marcus Schabacker — "AI-enabled devices are entering hospitals faster than anyone can measure how well they work for real patients" [S7].
- Limits: value, hospital count and device list undisclosed; no FDA announcement found; some outlets wrongly say ECRI will monitor all 1,600 devices.

**5. Chatbots and young adults' mental health** — [S9]
- "Generative AI Chatbot Use for Mental Health Support, Symptoms, and Help-Seeking in Young Adults", JAMA Netw Open 2026;9(11):e2647599, online 30 Nov 2026 [S9].
- YouGov panel, 17 May–4 Jun 2026; 1,500 US adults aged 18–24, survey-weighted [S9].
- 34.1% lifetime use for mental-health support; 27.0% past 30 days; 3.6% daily [S9]. (Research pass: 82.6% of users used ChatGPT; top reasons availability 58.4%, feeling less judged 49.6% — Run C re-check before use.)
- Past-30-day use associated with depressive symptoms (aOR 2.29, 95% CI 1.78–2.95) and anxiety (aOR 1.88, 1.46–2.42); daily use and depression aOR 2.93 (1.56–5.49) [S9].
- Past-30-day users more likely to seek help from friends (aOR 1.50) and family (1.63) but not professionals (1.01, 0.75–1.38) [S9].
- Limits: cross-sectional, self-report, no income data, US 18–24 only [S9].
- Safeguard: never "chatbots cause depression"; include a gentle support line.

## 7. Global Watch decision

**Include one Global Watch item: the EU's Industrial AI Blueprint puts health first.** On 30 November 2026 Special Envoy Jim Hagemann Snabe handed Commission President von der Leyen an "initial blueprint presenting recommendations and actions"; "Health, life sciences and pharma" ("Preventive and personalised healthcare") is the first of ten game changers [S11]. Its health dossier proposes, within 12 months, a coalition of healthcare providers and public buyers in willing Member States to "publish a European guide for buying AI tools", with a 2030 target that "proven AI tools are used in daily care in every EU Member State"; and a partnership of health insurers and authorities running early-detection pilots "in at least three Member States" within 24 months [S12]. The Commission will review the recommendations, take stock in March 2027, and is collecting feedback until 22 January 2027 [S11].

- **Strategic value:** Europe's conversation moves from regulating AI (AI Act) to buying, paying for and scaling it in care — a useful counterpoint to Signal 4 (watching AI after deployment).
- **Safeguards:** an envoy's report that "should not be considered as representative of the European Commission's official position" [S12]; nothing is adopted or funded. Do not say "EU plans" — say "an EU adviser recommends".
- Alternates tested: NHS FDP re-procurement (secondary); Monash IVF breach (primary blocked); Danish SMS-vendor breach (secondary); Korea data-hospitals (repeat); UK device-shortage consultation (no tech angle).

## 8. Editorial safeguards (for Run C)

- **LifeStance:** "the company says"; "the attackers claim"; "reported"; never "2.1 million patients' therapy records stolen"; clinical notes not involved per the company; don't name the vendor (unknown) or speculate on HIPAA status; avoid alarm imagery. Suggested Privacy Rating: **High** (mental-health care relationship revealed; direct extortion contact).
- **ScreenTrustMRI:** "trial found"; delayed detection, not deaths; research AI without approval; one Swedish centre; conflicts disclosed. Not personal screening advice — "talk to your screening service".
- **Tablo:** "FDA Early Alert"; "under FDA review"; no injuries reported; consoles stay in use; don't generalise to other dialysis machines; not a cybersecurity issue.
- **ECRI:** "ECRI says / announced"; "FDA-funded"; outputs not yet built; no numbers beyond those listed.
- **Chatbot survey:** "associated with"; direction unknown; gentle support line (e.g. "if you're struggling, talking to someone you trust or a professional can help"); callback to Ep 24 S3 without repeating its figures.
- **Global Watch:** advisory, not Commission policy.
- Medical-information notice required in brief, scripts and metadata.
- Suggested Privacy Radar: LifeStance — High; ScreenTrustMRI — Low-Medium (AI risk score on screening images); Tablo — Low (safety notice; device telemetry used for mitigation); ECRI — Medium (hospital performance data pooled by a third party; patient-level data handling not described); Chatbot survey — Medium-High (sensitive conversations held by consumer AI companies). Map to the site's three-level scale in Run C.

## 9. Complete source record

| ID | Source | Date | Claim(s) supported | Opened? |
|---|---|---|---|---|
| S1 | LifeStance Health — Notice of Third-Party Vendor Data Incident — https://lifestance.com/patient-update | Updated 3 Dec 2026 | Vendor type, data listed/not involved, own systems, advice, no count | Yes (this run and research pass) |
| S2 | TechCrunch — "Hacking group claims data breach at therapy platform LifeStance by mass-emailing patients" — https://techcrunch.com/2026/12/02/hacking-group-claims-data-breach-at-therapy-platform-lifestance-by-mass-emailing-patients/ | 2 Dec 2026 | Redwire claims, emails, verification, LifeStance spokesperson, 8,000 providers | Yes (secondary) |
| S3 | GovInfoSecurity — "Mental Health Firm Third-Party Hack Affects Patients, Staff" — https://www.govinfosecurity.com/mental-health-firm-third-party-hack-affects-patients-staff-a-33597 | 3 Dec 2026 | HIBP 1.7M emails; staff affected; no regulator filings; "marketing vendor" | Yes (secondary) |
| S4 | Karolinska Institutet via EurekAlert — ScreenTrustMRI release — https://www.eurekalert.org/news-releases/1153681 | 30 Nov 2026 | Title, DOI, design, numbers, 26→5 per 1,000, limits, conflicts, funding | Yes |
| S5 | Diagnostic Imaging — ScreenTrustMRI — https://www.diagnosticimaging.com/view/ai-risk-prediction-optimize-use-supplemental-mri-breast-cancer-screening- | 1 Dec 2026 | Exact rates and CI; MRI completion (via research pass) | Research pass (secondary) |
| — | The Lancet — doi 10.1016/S0140-6736(26)01728-9 | 30 Nov 2026 | Primary paper | **No (site error) — Run C retry** |
| S6 | FDA — Early Alert: Outset Medical Tablo console correction — https://www.fda.gov/medical-devices/medical-device-recalls-and-early-alerts/early-alert-outset-medical-issues-correction-tablo-hemodialysis-system-console | 3 Dec 2026 | All Story 3 facts | Yes (this run and research pass) |
| S7 | ECRI release (reprint) — "FDA Awards ECRI Contract to Monitor Real-World Performance of AI-Enabled Medical Devices" — https://signalnewsbinghamton.com/press-releases/154354/fda-awards-ecri-contract-to-monitor-real-world-performance-of-ai-enabled-medical-devices/ | 3 Dec 2026 | All Story 4 facts | Yes |
| S8 | MDDI — ECRI lands FDA contract — https://www.mddionline.com/artificial-intelligence/ecri-lands-fda-contract-to-track-real-world-ai-device-performance | 4 Dec 2026 | Context | Research pass (secondary) |
| S9 | JAMA Network Open — chatbot mental-health support, young adults — https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2857148 (doi 10.1001/jamanetworkopen.2026.47599) | 30 Nov 2026 | All Story 5 facts | Yes (this run and research pass) |
| S10 | Malwarebytes — "Extortion gang emails LifeStance patients a link to leaked data" — https://www.malwarebytes.com/?p=494963 | Dec 2026 | Context only | No (search result only; not cited) |
| S11 | European Commission — Industrial AI Blueprint page — https://commission.europa.eu/topics/artificial-intelligence/industrial-ai-blueprint_en?prefLang=de | 30 Nov 2026 | Handover, status, ten game changers, March 2027 stock-take, 22 Jan 2027 feedback | Yes |
| S12 | Snabe — "Europe's Industrial AI Opportunity, Part B: Action Dossiers" — https://commission.europa.eu/document/download/e4976dca-25f4-4673-af63-fca8d493d55f_en | 30 Nov 2026 | Health actions, timelines, 2030 targets, disclaimer | Yes (first 100k characters) |
| S13 | HHS — "HHS OCR Settles Ransomware Investigation with Electrostim Medical Services" — https://www.hhs.gov/press-room/hhs-ocr-settles-ransomware-investigation-electrostim-medical-services.html | 3 Dec 2026 | Reserve: $100,000; 542,990; risk analysis | Research pass |
| S14 | SecurityOnline — CISA medical advisories (Mirth/BridgeLink/OIE; DCMTK) — https://securityonline.info/cisa-medical-security-advisories-cve-2026-128050/ | 1–2 Dec 2026 | Reserve | Research pass (secondary; cisa.gov failed) |
| S15 | News-Medical — Comestai HbA1c app study — https://www.news-medical.net/news/20261204/Can-your-smartphone-measure-your-blood-sugar-without-a-needle.aspx | 4 Dec 2026 | Reserve (paper date unconfirmed) | Yes (secondary) |
| S16 | MediaNama — Shivam Medisoft extortion — https://www.medianama.com/2026/12/223-shivam-medisoft-extortion-data-breach/ | 1 Dec 2026 | Hindi Ep 24 | Yes |
| S17 | FDA — Medical device recalls and early alerts index — https://www.fda.gov/medical-devices/medical-device-safety/medical-device-recalls-and-early-alerts | 30 Nov–5 Dec | Negative sweep of recalls | Yes |

**Negative sweep (opened by research passes; nothing in scope in window):** FTC press releases; HHS press room; House Energy & Commerce health news; FDA AI-enabled devices page (last updated 22 Sep); ftc.gov/health.

**Could not be opened / checked this run:** The Lancet article page; FDA CDRH "What's New" and press-announcements pages (permission timeouts — FDA guidance or press items in the window may have been missed); CMS newsroom; cisa.gov ICSMA pages; HHS OCR breach portal; Oregon/California AG portals; JMIR Diabetes article page; nature.com (MIT breathing paper); Monash IVF ASX notice; HaveIBeenPwned (permission timeout). None is relied on for a claim beyond what is marked.

Research method note: four parallel research passes (US regulation; peer-reviewed studies; privacy/security; international/India) opened source pages; this run then re-opened S1, S4, S6, S7, S9, S11 and S12 directly and read S2, S3 and S16. Pages were read through a summarising fetch tool — Run C should re-check exact quotation wording before publishing.

---

## Run C verification note (Monday 7 December 2026)

- Re-opened this run: LifeStance notice [S1] (still "Last updated December 3, 2026, at 9:24 p.m."; no count, no helpline); LifeStance PR Newswire statement of 3 Dec (via Finviz; "does not impact the Company's business operations or ability to serve patients"); Karolinska/EurekAlert release [S4] (all Story 2 figures confirmed); Diagnostic Imaging [S5] (26.1 vs 4.8 per 1,000 confirmed; MRI-completion and CI figures **not** on the page, so not used); Rutgers/EurekAlert release on the JAMA study (34% lifetime, 27% past month, friends/family vs professional help confirmed).
- Could not re-open this run (fetch permission unavailable in the unattended session): FDA Early Alert [S6], JAMA full text [S9], ECRI release [S7], Commission pages [S11][S12], The Lancet. Claims from these rest on Run A's direct reading. The JAMA odds ratios (2.29, 1.88) come from Run A's full-text reading; ChatGPT share and reasons were dropped as not re-checked.
- Privacy Radar mapped to the site scale: LifeStance High; ScreenTrustMRI Medium; Tablo Low; FDA–ECRI Medium; chatbots High.
