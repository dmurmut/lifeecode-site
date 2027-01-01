# Research and Duplicate Screen — LifeeCode English Episode 27

**Coverage window:** Sunday 6 December – Saturday 12 December 2026 (America/New_York)
**Prepared:** Sunday 13 December 2026 (Run A — Research)
**Branch:** `weekly/2026-12-13`
**Status:** Research complete for Run C. Nothing published, posted, uploaded or merged.

> **Week note:** A thin week for US regulators (no HHS OCR, ASTP/ONC or CMS action in scope; FTC's press page could not be opened). The week's biggest health-data event was in Australia: an extortion group calling itself "2027 Dataleaks" listed about two dozen victims, most of them Australian health and aged-care providers, and set a ransom deadline for fertility clinic group Monash IVF. In the US the useful material was "the code inside the device": CISA flagged a fixed Bluetooth PIN in a consumer migraine device, and FDA posted a recall for a home sleep-apnea machine whose firmware still contained debug code. Two strong AI papers (Nature, Nature Medicine) gave the progressive side.

---

## 1. Sequential episode baseline

- `main`'s `editorial/archive/episode-index.md` still says "Next episodes: English 23, Hindi 21". **English 23–26 and Hindi 21–24 are complete packages on unmerged branches** (`weekly/2026-11-15`, `-11-22`, `-11-29`, `-12-06`). Following the practice of the last four Run A sessions, this run numbers the new work **English Episode 27** and **Hindi Episode 25**, and the index on this branch carries the English 23–26 and Hindi 21–24 rows forward from `weekly/2026-12-06`.
- Last briefs published on the site: Episode 12 (`brief-data/12.json`) and Episode 22 (`brief-data/22.json`, merged in PR #1).
- **Needs the creator's judgement:** four English episodes (23–26) are now waiting for review. If any is dropped, renumber before Run C writes `brief-data/27.json`. Each open pull request edits `episode-index.md`; expect small merge conflicts there.

## 2. Archive check and explicit limitations

| Source | What was available |
|---|---|
| `client/src/content/lifeecode/pages.ts` (legacy issues 1–3, 5–9, 11) | Titles (Issue 11 also its signal line) |
| `brief-data/12.json`, `brief-data/22.json` | Full briefs |
| `weekly/2026-11-08` … `weekly/2026-12-06` — English 22–26 research screens; Hindi 20–24 notes | Full research (story lists, Global Watch decisions, rejected candidates) |
| `editorial/archive/episode-index.md` (from `weekly/2026-12-06`) | Episode list |

**Limitations:** English 13–21 and Hindi 11–19 were produced in Manus and are not in this repository by title or content, so they could not be screened — the creator should check the five stories against his memory of September–October episodes. Legacy Episodes 1–3, 5–9 and 11 were screened by title only.

**Recent deep dives (for repetition awareness):** Ep 22 transcription-vendor breach; Ep 23 Hims & Hers FTC case; Ep 24 HIPAA Privacy Rule; Ep 25 Boston Scientific vishing breach; Ep 26 LifeStance vendor breach. This week's deep dive is again a breach (see §6 and the "needs judgement" note in §7a).

## 3. Editorial theme and working title

**Theme:** *The code nobody checked.* This week's stories are about what sits inside health technology that patients never see: a phone call that reached a fertility clinic's audit files; a Bluetooth PIN that never changes; debug code left in a breathing machine's firmware; and, on the hopeful side, a proposed "black-box recorder" for medical AI and a trial showing what an AI assistant does to doctors' accuracy — and their confidence.

**Working title (deep dive):** *The Most Private Records There Are: What the Monash IVF Extortion Shows About Fertility Data*
(Alternative: *Embryos Safe, Records Not: Inside the Monash IVF Breach*)

## 4. Progressive-versus-cautionary balance

**2 progressive : 3 cautionary** (meets the 2:3 rule).

| # | Story | Lean |
|---|---|---|
| 1 | Monash IVF data theft and extortion deadline; wider "2027 Dataleaks" spree against Australian health providers (Under the Microscope) | Cautionary |
| 2 | CISA advisory: CEFALY Connected migraine device uses a Bluetooth PIN that never changes; free replacement | Cautionary |
| 3 | MedLog (Nature): an open "universal log" to record what medical AI does after deployment, piloted at four sites | Progressive |
| 4 | RaDaR (Nature Medicine RCT): a reasoning AI helped doctors find rare diagnoses — and made their wrong answers more confident | Progressive (with caution) |
| 5 | FDA recall: Luna G3 APAP sleep-apnea machine — firmware "contained a debug code" that can shut it down | Cautionary |

## 5. Duplicate-screen table (every candidate considered)

| Candidate | Date | Editorial status | Duplicate result | Reason |
|---|---|---|---|---|
| Monash IVF — data accessed via social engineering and website flaw; injunction; extortion deadline | Identified 1–2 Dec; first notices 3–4 Dec; **in window:** 8 Dec update (53 financial records; routes), 10 Dec group's claims and deadline, 11 Dec NSW Supreme Court injunction, deadline 9am AEDT 13 Dec = 5pm ET Sat 12 Dec | **Selected — Under the Microscope** | Breach theme adjacent to Eps 22, 25, 26. Rejected as Global Watch alternate in Ep 26 (primary then blocked) | New: fertility, donor and surrogacy data; court injunction against a hacker; first non-US deep dive in the run. Primary company page opened, with dated statements. Material developments in window. |
| "2027 Dataleaks" spree — Mind Australia, Estia, Regis, 4Cyte and others | Leak posts 6–7 Dec; reporting 9–11 Dec | **Folded into deep dive** (context) | — | Secondary only (Cyber Daily); Mind Australia statement quoted there. One paragraph. |
| CISA ICSA-26-342-01 — CEFALY Connected hard-coded Bluetooth PIN (CVE-2026-3414) | 8 Dec | **Selected — Signal 2** | No match | Consumer, over-the-counter, app-connected wearable neurostimulator. CISA bulletin opened; advisory text read via mirror (cisa.gov page errored). |
| MedLog — "A universal log for medical AI" (Nature, doi 10.1038/s41586-026-11510-7) | 8 Dec | **Selected — Signal 3** | Adjacent to Ep 26 S4 (FDA–ECRI AI surveillance) | Different: an open logging standard, with concrete failures found in pilots. Run C: one-line callback to Ep 26 S4. |
| RaDaR — reasoning LLM for rare-disease diagnosis, RCT (Nature Medicine, doi 10.1038/s41591-026-04765-0) | 9 Dec | **Selected — Signal 4** | No match | RCT; clear progressive result plus an overconfidence safety signal. Nature page blocked; ScienceBlog write-up opened. |
| FDA recall — BMC Medical / React Health Luna G3 APAP firmware correction | 7 Dec | **Selected — Signal 5** | Adjacent to Ep 25 S2 (Tandem pump), Ep 26 S3 (Tablo software) | Different mechanism (leftover debug code), home device, 20,160 US units. FDA page opened. Run C: avoid a "third week of device-software recalls" feel — frame as part of the "code nobody checked" theme. |
| UK MHRA draft PCCP guidance for AI/software devices | 11 Dec | **Global Watch** (see §7) | Follow-up to Ep 25 S4 (MHRA/NICE airlock) | Primary opened; different question (who checks AI after it changes). |
| Australia OAIC — privacy policies must disclose automated decisions (APP 1.7–1.9) | In force 10 Dec; blog 8 Dec | Global Watch alternate | — | Primary opened (research pass). Pairs with deep dive if Run C wants an Australia sidebar. Health named only as an example. |
| EU EHDS draft implementing act — EHR system specifications | Reported 10 Dec | Rejected | — | Secondary only (LexisNexis summary); Commission page not found. |
| JAMA Netw Open — AI chatbot responses to suicide-risk disclosure, consensus statement (e2648346) | 10 Dec | Reserve (progressive) | **Adjacent to Ep 24 S3, Ep 26 S5** (chatbots and mental health) | Third mental-health-chatbot item in four weeks; held back. Used as supporting context for Hindi 25. |
| JAMA Netw Open — LLMs and neonatal parenteral nutrition prescribing (e2648251) | 9 Dec | Reserve (cautionary) | No match | Good "steerable AI" finding (moved away from correct orders 71.7–82.0% when prompted with harmful suggestions), low consumer relevance. Possible one-line contrast in Signal 4. |
| JAMA Netw Open — early- vs late-onset colorectal cancer symptoms via GPT-4o extraction (e2648083) | 9 Dec | Rejected | — | The AI is a research tool; story is clinical, not health tech. |
| JAMA Netw Open — smartphone use and back pain/headache (Japan) | ~10 Dec | Rejected | — | Article page blocked; secondary only; self-reported association. |
| CISA ICSMA-26-344-01 — Mindray TE5/TE7 ultrasound (unsigned cleartext updates, hard-coded credentials) | 10 Dec | Reserve | — | Hospital device; cisa.gov failed; secondary only. Could be one line in Signal 2 ("same flaw class"). |
| FDA final orders — five De Novo types classified (incl. Fitbit body-temperature software, 21 CFR 880.2915; Notal Vision home OCT) | FR 9 Dec | Rejected | — | Housekeeping for 2023–24 authorizations. Primary opened (research pass). |
| FDA AI-enabled (renamed "Super Intelligence-Enabled") device list update | 9 Dec | Rejected (context) | Adjacent to Ep 26 S4 | Total (1,709) secondary only; list update, not news. |
| FDA 2026 Report on Non-Device Software Functions | 10 Dec | Rejected | — | Report PDF blocked; findings unknown. Run C may retry. |
| FDA deputy commissioner on AI post-market monitoring (Nextgov) | 11 Dec | Rejected (context) | — | Speech; no decision. |
| Accumedic (mental-health EMR vendor) breach — NY clinics | HIPAA Journal 11 Dec; notices Aug–Sep | Rejected | Adjacent to Ep 26 | Incident and notices predate window. |
| Stein v. Edward-Elmhurst Health — Meta pixel Wiretap Act appeal argued | 9 Dec | Rejected | — | Court and outcome unconfirmed; secondary excerpts only. |
| Pacific Blue Cross (Canada) cyberattack disruption | Attack 25 Nov | Rejected | — | Follow-up; no data exposure confirmed. |
| CHU de Bordeaux (France) claimed leak | Reported 4 Dec | Rejected | — | Before window; no primary. |
| US breach roundup (Mankato Clinic 21,986; UIC 10,000; Alliance Coal / MedImpact 11,310; Margaret Mary Health 7,532) | 9–10 Dec | Rejected | — | Filler; no single story. |
| MIT — antidepressant use inferred from sleep breathing (Nature Biomed Eng) | Paper 1 Dec; MIT News 9 Dec | Rejected | — | Paper predates window; journal page blocked. Strong privacy idea — keep for a future "what sensors infer" episode. |
| Comestai face-video HbA1c app (JMIR Diabetes e104282) | Online by 4 Dec | Rejected | — | Predates window (reserve from Ep 26 closed). |
| India — NIMHANS study of mental-health chatbot apps (Frontiers in Digital Health) | Paper 30 Nov; coverage 9 Dec | **Used for Hindi Ep 25** | — | India-specific. |
| India — Andhra Pradesh "Sanjeevani" digital health records trial | 10 Dec | Rejected | — | Wire copy only. |
| Canada–India student AI health hackathon | 11 Dec | Rejected | — | Low value. |
| HHS OCR, HHS press room, ASTP/ONC, CMS Health Tech Ecosystem | 6–12 Dec | None usable | — | Negative sweep (§9). |

## 6. Selected main stories — evidence/status lines

| # | Story | Evidence / status line (put near the first claim) | Primary source read |
|---|---|---|---|
| 1 | **Under the Microscope — Monash IVF.** | **Company statements (3, 4, 8, 11 Dec 2026) confirm copied health and treatment data for some people and financial data for 53 patients; the group's 18,395 client and 2,076 donor figures are unverified claims; an interim NSW Supreme Court injunction (11 Dec) bars publication. Whether data was published after the deadline was not confirmed at the time of this run.** | Monash IVF statement page [S1]; Kalkine [S2]; IBTimes SG [S3]; BleepingComputer [S4]; Cyber Daily [S5] |
| 2 | **A migraine device whose Bluetooth PIN never changes.** | **CISA cybersecurity advisory ICSA-26-342-01 (8 Dec 2026); no known public exploitation; manufacturer field action with free replacement.** | CISA bulletin [S6]; advisory text via mirror [S7]; CEFALY 2022 launch release [S8] |
| 3 | **A "flight recorder" for medical AI.** | **Peer-reviewed proposal and pilot (Nature, 8 Dec 2026); four pilot systems; no evidence yet that logging improves patient outcomes.** | HMS release via EurekAlert [S9] |
| 4 | **AI helped doctors spot rare diseases — and made wrong answers more confident.** | **Randomised trial (Nature Medicine, 9 Dec 2026) of 76 physicians on 50 past cases from one Beijing hospital; no patient outcomes; overconfidence finding is exploratory.** | ScienceBlog write-up of the paper [S10] |
| 5 | **Debug code left in a sleep-apnea machine.** | **FDA recall (correction) posted 7 Dec 2026, identified by FDA as the most serious type; no serious injuries or deaths reported as of 1 Oct 2026; users told to keep using the device.** | FDA recall page [S11] |

### Key verified facts by story

**1. Monash IVF (deep dive)** — [S1][S2][S3][S4][S5]
- 3 Dec: Monash IVF was the target of "material unauthorised data access"; clinics and appointments running normally [S1].
- 4 Dec: unauthorised access identified 1–2 Dec through "a successful social engineering attempt and a website vulnerability"; some individuals' "sensitive health and treatment information" accessed and copied; for some, names, contact details, dates of birth, government identifiers (including Medicare numbers), and bank and other financial details; no evidence of publication; embryos, eggs and sperm not affected; OAIC and ACSC notified, ART regulators engaged [S1][S4].
- 8 Dec: 53 patients had financial information affected (mostly bank account details, a small number of credit cards); patient contact began 5 Dec; social engineering affected "clinical auditing files", separate from the main patient, laboratory and treatment systems; a separate website pathway exposed website-enquiry information; stored eggs, sperm, embryos and ovarian tissue safe — cryopreservation tanks are not internet-connected [S1].
- 11 Dec: interim injunction from the Supreme Court of NSW directed at the threat actor; third parties who know of the orders may risk contempt if they publish, access or transmit the data; other affected information still under investigation; helpline 1800 628 533 [S1].
- Group's claims (10 Dec; **unverified**): "2027 Dataleaks"; 18,395 client IDs and 2,076 donor IDs; partner names, pregnancy results, treatment records, genetic and family-linkage information, surrogacy counselling notes, financial records; publication threatened at 9am AEDT Sunday 13 Dec unless an undisclosed ransom is paid [S2][S3]. Researchers have linked the leak site to Silent Ransom Group (per Kalkine; not independently checked) [S2].
- Discrepancy to keep visible: Kalkine says the donor details had "already" been disclosed by the company; Monash IVF's statements as read do not mention donors [S1][S2]. Do not state donor data as confirmed.
- Wider spree: the same group's leak site listed 23 victims, most Australian, including aged-care providers Estia Health and Regis Healthcare and mental-health provider Mind Australia; Mind says it is "urgently investigating the veracity of those claims" (Cyber Daily, 11 Dec) [S5].
- Context (not in window; background only): another Australian IVF provider, Genea, told clients in February 2025 that stolen data had been posted online (SBS, Sept 2025) [S12] — useful for "fertility clinics as targets"; Run C may use one sentence if re-checked.
- **Hidden risk (analysis, not a sourced claim):** fertility records hold information about more than one person — partners, donors, children born from donation. Donor-linkage data can expose family relationships that were meant to stay private. A court injunction limits who can lawfully spread data in Australia but cannot stop a criminal leak site. The phone-based social engineering route echoes Ep 25 (Boston Scientific vishing) — people, not just software, are the attack surface.
- **What readers can do (non-medical):** if you are a Monash IVF patient or donor, use only the official helpline/email, and treat calls or emails that cite your treatment as possible scams; anywhere, ask a clinic whether it holds donor and partner records separately and how long it keeps enquiry-form data; never pay or reply to an extortion message.

**2. CEFALY Connected** — [S6][S7][S8]
- CISA released ICSA-26-342-01 "CEFALY Connected" on 8 Dec 2026, 11:45 AM EST, among nine advisories [S6].
- All versions affected; CVE-2026-3414; CWE-798 hard-coded credentials; the device's 6-digit Bluetooth pairing PIN is unique to each device but "does not change between pairing sessions" [S7].
- Impact: an attacker could "take control of the active connection or impersonate a legitimate device"; an unauthorized person nearby could, under certain conditions, interfere with communication between the device and its app. CVSS v3.1 8.1; v4.0 7.2. Adjacent-network (nearby) access [S7].
- CEFALY (Belgium) began a field action and emailed direct-to-consumer patients on 2 Nov 2026; replacements requested online or by mail through the CEFALY portal [S7].
- No known public exploitation; reported by A.C. Buglione; deployed in North America, Europe and Australia [S7].
- What the device is: FDA-cleared, over-the-counter forehead device that stimulates the trigeminal nerve; syncs over Bluetooth with the "CeCe" app, which logs sessions and migraine attacks and exports reports (company release, Dec 2022) [S8].
- Safeguard: the advisory text does not say health data could be read; describe the risk as control/interference of the connection, not "hackers can steal your migraine data". Run C: retry the cisa.gov page and CEFALY's own field-action page before publishing.

**3. MedLog** — [S9]
- "A universal log for medical AI", Nature, 8 Dec 2026, doi 10.1038/s41586-026-11510-7; led by Harvard Medical School; 54 institutions in 11 countries [S9].
- Open-source protocol, freely available, that logs an AI model's interactions with clinicians, administrators, patients and other AI models [S9].
- Pilots: Bern ICU (early warnings of circulatory/respiratory failure); Hospital for Tropical Diseases, Ho Chi Minh City (tetanus progression from wearable data); UC San Diego (sepsis treatment quality reports); Mount Sinai (missed-appointment prediction) [S9].
- What logs revealed: tetanus alerts so frequent clinicians had alert fatigue; Bern warnings decreased as time since the last blood draw grew even as patients approached circulatory failure; Mount Sinai predictions less accurate in severe weather [S9].
- Quotes: Zitnik — MedLog lets researchers monitor models "in the wild"; Kohane — "just benchmarking the AI before release is not going to give a good sense of what actually happens" [S9].
- Limits: no evidence yet of patient benefit; the release does not describe how logged patient data is protected — **this is the privacy question for Run C** (a log of every AI interaction is itself sensitive data). Funding includes NSF plus industry; some authors at Google DeepMind and Microsoft Research [S9].

**4. RaDaR** — [S10]
- Nature Medicine, 9 Dec 2026, doi 10.1038/s41591-026-04765-0; Tsinghua University and Peking Union Medical College Hospital [S10].
- 84 physicians from 28 hospitals recruited, 76 completed (40 search, 36 RaDaR); paediatrics, internal medicine, neurology; median 4 years' experience; each reviewed five of 50 past cases [S10].
- Unaided accuracy 11.5% vs 13.3%; with help 28.0% (internet search) vs 49.4% (RaDaR); about four minutes per case in both arms [S10].
- Exploratory: of wrong answers, 65.9% were high/very-high confidence with RaDaR vs 27.1% with search [S10].
- Retrospective look at 113 patients: in 61.1%, the eventual diagnosis was in RaDaR's top five a mean 1.9 months before doctors recorded suspicion — old records, not evidence of earlier diagnosis in practice [S10].
- Limits: paper cases from one hospital; social-media recruitment; no outcomes; possible training-data overlap; 32B open model meant to run on hospital computers; no approval or deployment stated [S10].
- Run C: retry the Nature Medicine page for confidence intervals before quoting beyond these figures.

**5. Luna G3 APAP** — [S11]
- FDA page dated 7 Dec 2026: Luna G3 APAP, model LG3600; firmware G3-2.00.76 "contained a debug code"; when high pressure, high respiratory rate and high peak flow occur together it shows "Error" and shuts down; fix G3-2.00.77 [S11].
- 20,160 devices in the US; BMC upgraded them at the importer's warehouse Oct–Dec 2024; up to 196 cannot be confirmed as upgraded [S11].
- FDA: "This device may cause serious injury or death if you continue to use it without following the recommendations below"; none reported as of 1 Oct 2026 [S11].
- Actions: keep using as prescribed, don't stop therapy before a replacement; check the serial number on BMC's site; contact the device provider [S11].
- Safeguard: not a Class I label on the page — say "FDA identified it as the most serious type of recall"; not a cybersecurity issue; don't generalize to other CPAP/APAP brands (and don't confuse with the Philips foam recall).

## 7. Global Watch decision

**Include one Global Watch item: the UK MHRA's draft rules for AI that changes after approval.** On 11 December 2026 the MHRA opened a consultation on draft guidance for Predetermined Change Control Plans (PCCPs) — "an optional way for a manufacturer to describe anticipated modifications to a medical device" and how they will be implemented and monitored. An approved plan would let a manufacturer make changes within the agreed scope without a separate change notification or new conformity assessment each time; changes must stay within the device's intended purpose. It applies in Great Britain (Northern Ireland differs under the Windsor Framework), "is not intended for implementation at this stage", and depends on proposed Medical Devices regulations not yet laid before Parliament. The consultation closes 12 February 2027; patients and patient organisations are invited to respond, and a one-page patient explainer is provided [S13]. Research pass (not re-opened): the UK government had promised this draft "by December 2026" in its response to the National Commission on the regulation of AI in healthcare [S14].

- **Strategic value:** the consumer question behind every AI device — "the tool I trusted can change after it's approved; who checks?" Pairs with MedLog (Signal 3). Follows Ep 25's MHRA/NICE airlock without repeating it.
- **Safeguards:** draft guidance, consultation only; nothing changes for patients yet; "MHRA proposes", not "the UK now allows".
- Alternates tested: Australia OAIC automated-decision disclosure (in force 10 Dec; strong but would make two Australian items); EU EHDS EHR specs (secondary only).

### 7a. Needs the creator's judgement

- **Deep dive choice.** Monash IVF is the best-sourced privacy story of the week, but it is the fourth breach-led deep dive in six episodes. The alternative is to lead with CEFALY Connected (a consumer wearable security flaw — new territory for the show) and move Monash to Signal 2. That swap needs the CISA advisory page opened directly (it errored this run). Run C keeps Monash as the lead unless told otherwise.
- **Monash after the deadline.** Whether the group published data after 5pm ET Saturday 12 Dec was unconfirmed when this run checked (company page as of ~05:00 UTC 13 Dec had no such statement). Run C must re-open [S1] and update the "What happened" section.

## 8. Editorial safeguards (for Run C)

- **Monash IVF:** "the company says" / "the group claims"; never "18,000 patients' records leaked" as fact; donor data unconfirmed; embryos and tissue safe per the company; don't speculate about ransom payment; avoid imagery of embryos, babies, or real clinic branding. Suggested Privacy Rating: **High**.
- **CEFALY:** advisory, not a recall; nearby-attacker condition; no known exploitation; don't claim health data exposure; the device still treats migraines as intended — the action is the replacement request. Suggested: Medium.
- **MedLog:** proposal and pilots; benefits unproven; raise the "the log itself is sensitive data" question as analysis. Suggested: Medium.
- **RaDaR:** "in a trial on past cases"; doctors, not patients; overconfidence exploratory; not available to consumers. Suggested: Low.
- **Luna G3:** "FDA posted a recall/correction"; keep therapy going per FDA; check serial number; no injuries reported. Suggested: Low.
- **Global Watch:** draft, consultation, Great Britain only.
- Medical-information notice required in brief, scripts and metadata. Map ratings to the site's three-level scale in Run C.

## 9. Complete source record

| ID | Source | Date | Claim(s) supported | Opened? |
|---|---|---|---|---|
| S1 | Monash IVF — Statement from Monash IVF — https://www.monashivfgroup.com.au/statement-from-monash-ivf/ | 3, 4, 8, 11 Dec 2026 | All company facts in Story 1 | Yes (this run; stored copy ~05:03 UTC 13 Dec) |
| S2 | Kalkine — "Monash IVF (ASX:MVF): what does a Sunday ransom deadline mean for patient data" — https://kalkine.com.au/news/healthcare/monash-ivf-asxmvf-what-does-a-sunday-ransom-deadline-mean-for-patient-data | 11 Dec 2026 | Group name, claims, deadline, Silent Ransom Group link, donor discrepancy | Yes (secondary) |
| S3 | IBTimes Singapore — "Monash IVF Hackers Threaten to Leak Thousands of Patients' Fertility Records…" — https://www.ibtimes.sg/A000PJh | 10 Dec 2026 | Claims (18,395 / 2,076), data types, deadline | Yes (secondary) |
| S4 | BleepingComputer — "Monash IVF data breach exposes fertility, patient data" — https://bleepingcomputer.com/news/security/monash-ivf-data-breach-exposes-fertility-patient-data | 6 Dec 2026 | Early company statements, no claim at that time | Yes (secondary) |
| S5 | Cyber Daily — "Mind Australia confirms cyber investigation underway…" — https://www.cyberdaily.au/security/14565-mind-australia-confirms-cyber-investigation-underway-in-wake-of-ransomware-claims | 11 Dec 2026 | 23 victims; Estia, Regis, Mind; Mind quote; group's Mind claims | Yes (secondary) |
| S6 | CISA GovDelivery bulletin — "CISA Releases Nine Industrial Control Systems Advisories" — https://content.govdelivery.com/accounts/USDHSCISA/bulletins/4359345 | 8 Dec 2026 | Advisory ID, title, date, cisa.gov URL | Yes (primary) |
| — | CISA — ICSA-26-342-01 CEFALY Connected — https://www.cisa.gov/news-events/ics-advisories/icsa-26-342-01 | 8 Dec 2026 | Primary advisory | **No (site client error) — Run C retry** |
| S7 | defconlevel.com mirror of ICSA-26-342-01 — https://www.defconlevel.com/alert/2026-12-08-cisa-cefaly-connected-icsa-26-342-01 | 8 Dec 2026 | All advisory details in Story 2 | Yes (mirror) |
| S8 | CEFALY Technology via PR Newswire — CEFALY Connected launch — https://www.prnewswire.com/news-releases/cefaly-technology-introduces-bluetooth-enabled-cefaly-connected-migraine-treatment-device-301703360.html | 15 Dec 2022 | What the device and app do; OTC; FDA-cleared | Yes |
| S9 | Harvard Medical School via EurekAlert — MedLog release — https://www.eurekalert.org/news-releases/1155100 | 8 Dec 2026 | All Story 3 facts | Yes |
| — | Nature — doi 10.1038/s41586-026-11510-7 | 8 Dec 2026 | Primary paper | No (nature.com blocked in research pass) — Run C retry |
| S10 | ScienceBlog — "In a randomized trial in Nature Medicine, physicians using a new reasoning language model…" — https://scienceblog.com/in-a-randomized-trial-in-nature-medicine-physicians-using-a-new-reasoning-language-model-for-rare-disease-diagnosis-were-markedly-more-accurate-than-physicians-using-internet-search-alone/ | 10 Dec 2026 | All Story 4 facts | Yes (secondary write-up of the paper) |
| — | Nature Medicine — doi 10.1038/s41591-026-04765-0 | 9 Dec 2026 | Primary paper | **No (blocked) — Run C retry** |
| S11 | FDA — "Positive Airway Pressure Device Correction: BMC Medical and React Health Update Firmware on Luna G3 APAP" — https://www.fda.gov/medical-devices/medical-device-recalls-and-early-alerts/positive-airway-pressure-device-correction-bmc-medical-and-react-health-update-firmware-luna-g3-apap | 7 Dec 2026 | All Story 5 facts | Yes (this run and research pass) |
| S12 | SBS News — "IVF patients demand justice after medical data exposed in cyberattack" (Genea) — https://www.sbs.com.au/news/article/ivf-patients-demand-justice-after-medical-data-exposed-in-cyberattack/ih7slpxfh | 20 Sep 2025 | Background only: Genea breach Feb 2025 | Yes |
| S13 | MHRA — "Draft guidance on predetermined change control plans (PCCPs)" consultation — https://www.gov.uk/government/consultations/draft-guidance-on-predetermined-change-control-plans-pccps | 11 Dec 2026 | All Global Watch facts | Yes |
| S14 | UK Government response to the National Commission on the regulation of AI in healthcare (gov.uk) | 6 Oct 2026, updated 24 Nov | "by December 2026" commitment; other promised measures | Research pass only |
| S15 | OAIC — "Bringing transparency to invisible decisions" — https://www.oaic.gov.au/news/blog/bringing-transparency-to-invisible-decisions | 8 Dec 2026 | GW alternate: APP 1.7–1.9 from 10 Dec | Research pass |
| S16 | JAMA Netw Open — AI chatbot responses to suicide-risk disclosure, consensus (doi 10.1001/jamanetworkopen.2026.48346) | 10 Dec 2026 | Reserve; Hindi context | Research pass |
| S17 | JAMA Netw Open — LLMs and neonatal parenteral nutrition (doi 10.1001/jamanetworkopen.2026.48251) | 9 Dec 2026 | Reserve | Research pass |
| S18 | Federal Register public inspection — Fitbit body temperature sensing software classification — https://public-inspection.federalregister.gov/2026-24984.pdf | 9 Dec 2026 | Rejected candidate | Research pass |
| S19 | Frontiers in Digital Health — NIMHANS mental-health chatbot apps (doi 10.3389/fdgth.2026.1983932) | 30 Nov 2026 | Hindi Ep 25 | Yes (this run) |

**Negative sweep (opened by research passes; nothing in scope in window):** HHS OCR resolution agreements (latest Electrostim; page reviewed 3 Dec); HHS press room (8–10 Dec non-tech); CMS Health Tech Ecosystem (last modified 13 Nov); ASTP/ONC; FDA recalls list (only Luna G3 and a non-software Getinge item in window); EMA, WHO, Singapore, Japan, NHS England.

**Could not be opened / checked this run:** cisa.gov advisory pages (ICSA-26-342-01, ICSMA-26-344-01); FTC press releases (permission not granted — FTC actions in the window may have been missed); FDA non-device software report PDF; nature.com (MedLog, RaDaR, MIT paper); JAMA articles on telehealth and smartphone pain; PubMed; EU "Have Your Say" page for the EHDS draft. None is relied on beyond what is marked.

Research method note: four parallel research passes (US regulation; peer-reviewed studies; privacy/security; international/India) opened source pages; this run then opened S1–S11, S12, S13 and S19 directly. Pages were read through a summarising fetch tool — Run C should re-check exact quotation wording before publishing.

---

## 10. Run C addendum (Monday 14 December 2026)

Re-checks made while writing the package:

- **Monash IVF [S1]** — re-opened at https://monashivf.com/statement-from-monash-ivf (stored copy 00:55 UTC 14 Dec). New statement dated **13 December**: Monash IVF "has become one of several Australian organisations whose stolen data has been published online by cybercriminals"; CEO Dr Victoria Atkinson: "Any publication of our patients' private information is deeply disturbing"; patients to be contacted directly, which "will take further time". No counts and no mention of donors in the 11 or 13 Dec statements. The brief reports publication as the company's statement and does not describe what or how much was published. iTnews (4 Dec) added as a second source for the two entry routes.
- **CEFALY [S6][S7]** — cisa.gov advisory page still could not be opened (no permission in this run); CISA bulletin and the mirror re-read; details unchanged. CEFALY's own field-action page not found. Cited as "CISA via mirror".
- **MedLog [S9]** — EurekAlert release re-read; confirmed it says nothing about protection of the logs. nature.com still not opened.
- **RaDaR [S10]** — Nature Medicine page still not opened. An arXiv preprint (2606.24510, "A specialized reasoning large language model for accelerating rare disease diagnosis: a randomized AI physician assistance trial") gives the same figures: 84 randomised, 76 completed; assisted 28.00% vs 49.44%; absolute difference 21.44 points (95% CI 11.20–31.68); 65.9% vs 27.1% high-confidence wrong answers; trial registration ChiCTR2500115619. The preprint does not state it is the published version, so the brief keeps citing ScienceBlog and does not quote the CI.
- **Luna G3 [S11]** — **correction to §6:** the recall is not new this week. FDA classified it Class I on 19 Aug 2026 (Z-2979-2026) and posted the company announcement on 8 Sep 2026 (company date 7 Sep; https://www.fda.gov/safety/recalls-market-withdrawals-safety-alerts/bmc-medical-co-ltd-recalls-luna-g3-apap-model-lg3600-devices-firmware-g3-20076-configured-g3-a20). The in-window event is FDA's "Medical Device Recalls and Early Alerts" notice, emailed 7 Dec 2026 (FDA GovDelivery bulletin 4357057). The brief says so plainly. **Duplicate risk:** a September Manus episode (13–21, not in the repo) may already have covered this recall — creator to check.
- **MHRA [S13]** — re-opened; details unchanged (published 11 Dec; closes 5:30pm 12 Feb 2027; GB only; not for implementation).
- Genea background [S12] and OAIC [S15] not used.

Privacy ratings mapped to the site scale: Monash high; CEFALY medium; MedLog medium; RaDaR low; Luna G3 low.
