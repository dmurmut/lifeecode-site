# Research and Duplicate Screen — LifeeCode English Episode 28

**Coverage window:** Sunday 13 December – Saturday 19 December 2026 (America/New_York)
**Prepared:** Sunday 20 December 2026 (Run A — Research)
**Branch:** `weekly/2026-12-20`
**Status:** Research complete for Run C. Nothing published, posted, uploaded or merged.

> **Week note:** A pre-holiday week with no FTC, ASTP/ONC or CMS action in scope. The week's most useful privacy signal was not a breach but an argument: a *Science* Policy Forum (17 Dec) from MIT and Harvard-linked authors saying that stripping names from health records is no longer enough once those records train AI models, because models can repeat what they memorised — and that HIPAA and GDPR were not written for that. That gives the show a break from four breach-led deep dives in six weeks. Also in window: FDA's first approval of a multi-cancer detection blood test (Galleri, 15 Dec), a Lancet Digital Health study that ran 167 "virtual trials" across four health systems without pooling patient records (16 Dec), a qualitative study of Fitbit users and guilt (17 Dec), and an HHS OCR ransomware settlement built on a missing risk analysis (17 Dec). Internationally, the "2027 Dataleaks" campaign behind last week's Monash IVF story reached Victorian public hospitals.

---

## 1. Sequential episode baseline

- `main`'s `editorial/archive/episode-index.md` still says "Next episodes: English 23, Hindi 21". **English 23–27 and Hindi 21–25 are complete packages on unmerged branches** (`weekly/2026-11-15` … `weekly/2026-12-13`). Following the practice of the last five Run A sessions, this run numbers the new work **English Episode 28** and **Hindi Episode 26**, and the index on this branch carries the English 23–27 and Hindi 21–25 rows forward from `weekly/2026-12-13`.
- Last briefs published on the site: Episode 12 (`brief-data/12.json`) and Episode 22 (`brief-data/22.json`, merged in PR #1). `main` holds no other brief JSON.
- **Needs the creator's judgement:** five English episodes (23–27) are now waiting for review. If any is dropped, renumber before Run C writes `brief-data/28.json`. Each open pull request edits `episode-index.md`; expect small merge conflicts there.

## 2. Archive check and explicit limitations

| Source | What was available |
|---|---|
| `client/src/content/lifeecode/pages.ts` (legacy issues 1–3, 5–9, 11) | Titles (Issue 11 also its signal line) |
| `brief-data/12.json`, `brief-data/22.json` | Full briefs |
| `weekly/2026-11-08` … `weekly/2026-12-13` — English 22–27 research screens; Hindi 20–25 notes | Full research (story lists, Global Watch decisions, rejected candidates) |
| `editorial/archive/episode-index.md` (from `weekly/2026-12-13`) | Episode list |

**Limitations:** English 13–21 and Hindi 11–19 were produced in Manus and are not in this repository by title or content, so they could not be screened — the creator should check the five stories against his memory of September–October episodes (multi-cancer blood tests and fitness-tracker motivation are plausible earlier topics). Legacy Episodes 1–3, 5–9 and 11 were screened by title only.

**Recent deep dives (for repetition awareness):** Ep 22 transcription-vendor breach; Ep 23 Hims & Hers FTC case; Ep 24 HIPAA Privacy Rule; Ep 25 Boston Scientific vishing breach; Ep 26 LifeStance vendor breach; Ep 27 Monash IVF. This week's deep dive is deliberately **not** a breach.

## 3. Editorial theme and working title

**Theme:** *What "anonymous" can still reveal.* Health data is increasingly used for things other than your care: training AI, running research, screening the healthy. This week's stories ask what protects people once data leaves the consultation room — an AI model that can echo a de-identified record; a research method that never moves records at all; a blood test that sends a signal about cancer to people who feel well; a fitness tracker whose numbers become a verdict; and a regulator fining a clinic that never mapped the risk to its patients' files.

**Working title (deep dive):** *"De-identified" Isn't a Promise: When Health AI Can Remember Your Records*
(Alternative: *Names Removed, Secrets Kept? Patient Privacy in the Age of Medical AI Models*)

## 4. Progressive-versus-cautionary balance

**2 progressive : 3 cautionary** (meets the 2:3 rule).

| # | Story | Lean |
|---|---|---|
| 1 | *Science* Policy Forum: clinical AI "foundation models" trained on de-identified records can still leak patient details; HIPAA/GDPR not built for it (Under the Microscope) | Cautionary |
| 2 | FDA approves Galleri, the first multi-cancer detection blood test (PMA), adults 50+ | Progressive (with clear limits) |
| 3 | LATTE (Lancet Digital Health): 167 emulated dementia-prevention "trials" across four health systems without pooling patient records | Progressive |
| 4 | Fitbit users and guilt (Critical Public Health): close followers of tracker targets reported pressure, guilt and compulsion | Cautionary |
| 5 | HHS OCR settles with Central Kentucky Radiology ($185,000) after ransomware affecting 166,953 people; no risk analysis | Cautionary |

## 5. Duplicate-screen table (every candidate considered)

| Candidate | Date | Editorial status | Duplicate result | Reason |
|---|---|---|---|---|
| *Science* Policy Forum — "Protecting patient privacy in clinical foundation models" (Tonekaboni et al., doi 10.1126/science.aeh8575) | 17 Dec | **Selected — Under the Microscope** | No match. Thematically adjacent to Ep 24 (HIPAA rule) and Ep 27 S3 (MedLog: logs as sensitive data) | Fresh governance angle; not a breach. Science page not opened (permission timed out); AAAS release, News-Medical repost, the authors' arXiv technical-and-legal paper of the same title, and MIT's January release on the underlying NeurIPS study were opened. |
| FDA approval — GRAIL Galleri multi-cancer detection test (PMA P260005) | 15 Dec | **Selected — Signal 2** | No match in repo (possible Manus-era overlap — creator check) | First FDA-approved MCED; primary opened; strong evidence-literacy story (35% sensitivity; negative result doesn't rule out cancer). |
| LATTE — federated target-trial emulation for dementia prevention (Lancet Digital Health, doi 10.1016/j.landig.2026.101034) | Release 16 Dec | **Selected — Signal 3** | No match | Privacy-preserving research method — direct counterpoint to the deep dive. Release opened; journal page not opened. Associations only. |
| Fitbit users' agency and guilt (Critical Public Health, doi 10.1080/09581596.2026.2770314) | Releases 14 Dec (NTU) and 17 Dec (EurekAlert) | **Selected — Signal 4** | Adjacent to Ep 24 S5 (wearables and exercise guidelines) | Core wearable story; different question (how targets feel, not whether people move more). Qualitative, n=30. Journal page blocked; journal publication date unconfirmed. |
| HHS OCR — Central Kentucky Radiology ransomware settlement | Announced 17 Dec (page metadata 15 Dec) | **Selected — Signal 5** | Adjacent to breach theme (Eps 22, 25–27) | Different: regulator enforcement and the "risk analysis" duty, with a concrete patient-side lesson. Primary opened. Incident is 2024; in-window event is the settlement. |
| Australia "2027 Dataleaks" campaign reaches Victorian public hospitals (Austin, St Vincent's, Bendigo, Albury Wodonga, Latrobe) plus Cabrini, 4Cyte, Estia, Regis, Monash IVF | ABC 17 Dec; Austin disclosure 14 Dec | **Global Watch** (see §7) | Direct follow-up to Ep 27 deep dive | Material new development (public hospitals; Victorian Department of Health statement; Cabrini publication). See §7a. |
| Monash IVF — company confirms data published (13 Dec statement) | 13 Dec | Folded into Global Watch | Ep 27 deep dive | Already added by Run C to Ep 27 (§10 of that screen). One line only. |
| Cabrini Health — administrative patient data published; "core patient records" not accessed | Cyber Daily 16 Dec | Folded into Global Watch | — | Secondary (quotes statement); attacker volumes unverified. |
| ForHealth (Australian GP group) — "some personal information accessed" | 15 Dec | Folded into Global Watch (optional) | — | Secondary only. |
| European Parliament adopts MDR/IVDR simplification position (492–43–104) | 16 Dec | Global Watch alternate | No match | Strategically relevant (software classification), but no Parliament press release found; trade press only (Pharmazeutische Zeitung). Negotiating position, not law. |
| EU EHDS — consultation on the European EHR Exchange Format implementing act | Closes 21 Dec | Rejected | Adjacent to Ep 27 rejected EHDS item | Have Your Say page not opened; consultation opened before window. |
| UK Health Bill (single patient record) — Lords amended print 15 Dec | 15 Dec | Rejected | — | Procedural milestone; watch for Report stage in January. |
| EMA — María Jesús Lamas nominated Executive Director | 16 Dec | Rejected | — | Not health-tech. |
| FDA Early Alert — NxStage VersiHD home-haemodialysis touchscreen registers unintended inputs, changing flow rates | 17 Dec | **Reserve (cautionary)** | **Adjacent to Ep 26 S3** (Tablo home-dialysis software) | Primary opened; strong home-device story, but a second home-dialysis software alert in four weeks. Run C may swap it for Signal 5 if the creator prefers a device story to a settlement. |
| FDA Early Alert — B. Braun paediatric low-volume bloodlines leak (22 serious injuries) | 18 Dec | Rejected | — | Hospital consumable, not health tech. |
| FDA Early Alert — Edwards ECLIPTIS LAA clip removed | 15 Dec | Rejected | — | Implant hardware, not digital. |
| FDA letter to providers — large-volume infusion pumps and sets (Alaris, Ivenix) | 17 Dec | Rejected | — | Hospital devices; no consumer action. |
| FDA — React Health VOCSN ventilator correction | 18 Dec | Rejected | — | Page could not be opened; title only. |
| FDA — classification order for integrated CGM with dexamethasone-containing sensor (FR 17 Dec) | 16–17 Dec | Rejected | — | Federal Register page not opened; likely housekeeping for an earlier authorisation. |
| Outset Tablo — FDA posts the correction as a recall | 18 Dec | Rejected | Ep 26 S3 | Follow-up only. |
| CISA ICSMA-26-351-01 (OFFIS DCMTK DICOM toolkit) and -02 (Oxford Instruments Imaris Viewer) | 17 Dec | Rejected | — | Imaging/lab software; cisa.gov not opened; secondary only. |
| RadNet / DeepHealth — three cyber incidents (SEC 8-K) | 8-K 11 Dec; coverage 17 Dec | Rejected | — | 8-K predates window; no affected count. |
| Praxis EMR claimed by three extortion groups | HIPAA Journal 15 Dec | Rejected | — | Claims unconfirmed by the company. |
| Metrocare Services (Dallas) — website-form skimming, 17,687 people | HIPAA Journal 16 Dec | Reserve | — | Good "what you type into a health website" angle; secondary only; letters ~11 Dec. Possible one line in Signal 5. |
| Apple Health app redesign — "Health Age", AI Insights, 12 camera-based assessments (Apple India newsroom) | 14 Dec | Reserve | — | Company product claims; research pass only. Could be one line of context in Signal 4 ("scores on your wrist") if Run C opens the Apple page. |
| GestaltMatcher — more diverse training data improved facial-analysis accuracy for rare genetic disorders (Nature Genetics) | Release 18 Dec | Reserve (progressive) | Adjacent to Ep 27 S4 (RaDaR rare disease) | Release only; facial images raise their own privacy question. |
| JAMA Netw Open — telehealth adoption by home health agencies and quality scores (doi 10.1001/jamanetworkopen.2026.49767) | 17 Dec | Reserve (progressive) | — | Opened via PMC (research pass); modest, agency-level effects; pre-trends weaken it. |
| PLOS Digital Health — nine chatbots on knee osteoarthritis questions | 14 Dec | Rejected | Adjacent to Ep 23 S4 / chatbot theme | Data from August 2025; models have changed. |
| npj Digital Medicine — how much work AI triage tools safely offload | ~16 Dec | Rejected | — | Date/DOI inferred; secondary only. |
| BMJ Christmas — AI companion toys commentary | ~17 Dec | Rejected | — | Opinion; seasonal; not health data. |
| PNAS Nexus — AI agents at a health-insurance call centre | 15 Dec | Rejected | — | Only loosely health. |
| India — NHA: AI auto-adjudication of Ayushman Bharat claims; ~₹700 crore fraud blocked | 14–16 Dec | **Used for Hindi Ep 26** | — | India-specific. |
| India — MoHFW year-end review (ABHA 98 crore; 131 crore linked records) | 14 Dec | Hindi context | Adjacent to Hindi 21, 23 | — |
| Mental-health chatbot items (medRxiv young adults; Acta Psychologica) | 13 Dec onwards | Rejected | Eps 24 S3, 26 S5; Hindi 25 | Over-covered; preprint not peer reviewed. |
| FTC, state AGs, ASTP/ONC, CMS Health Tech Ecosystem, pixel-tracking courts | 13–19 Dec | None usable | — | Negative sweep (§9). |

## 6. Selected main stories — evidence/status lines

| # | Story | Evidence / status line (put near the first claim) | Primary source read |
|---|---|---|---|
| 1 | **Under the Microscope — "De-identified" isn't a promise.** | **Policy Forum (expert analysis and recommendations) in *Science*, 17 Dec 2026 — not a new experiment and not a finding that any real patient was harmed. It builds on earlier research (including the authors' NeurIPS 2025 study) showing models can memorise patient-specific details.** | AAAS release [S1]; News-Medical repost [S2]; authors' arXiv paper of the same title [S3]; MIT release on the NeurIPS study [S4] |
| 2 | **The first FDA-approved multi-cancer blood test — and what "no signal" doesn't mean.** | **FDA premarket approval (PMA), 15 Dec 2026; prescription only; adults 50+ not already being evaluated for cancer; found about a third of cancers within 12 months in two large studies.** | FDA press release [S5] |
| 3 | **Researching patient records without moving them.** | **Observational target-trial emulation (Lancet Digital Health; release 16 Dec 2026), ~124,000 patients with mild cognitive impairment in four health systems; associations only — not proof any drug prevents dementia.** | Penn Medicine release via EurekAlert [S6] |
| 4 | **When the numbers on your wrist turn into guilt.** | **Qualitative interview study (Critical Public Health), 30 Fitbit users in the UK; describes experiences, does not measure how common they are.** | NTU release via EurekAlert [S7] |
| 5 | **A $185,000 lesson: the check a clinic skipped.** | **HHS OCR resolution agreement announced 17 Dec 2026 — settlement of *potential* HIPAA Security Rule violations, not a court finding or civil money penalty; two-year corrective action plan.** | HHS press release [S8]; OCR agreements list [S9] |

### Key verified facts by story

**1. Clinical AI and de-identified records (deep dive)** — [S1][S2][S3][S4]
- *Science* Policy Forum "Protecting patient privacy in clinical foundation models", doi 10.1126/science.aeh8575, released 17 Dec 2026; Sana Tonekaboni and colleagues (MIT; Broad Institute of MIT and Harvard) [S1][S2].
- Core argument: clinical foundation models (large AI models trained on health records, used for decision support, diagnosis, risk prediction and public-health planning) can "reveal sensitive patient details through their outputs" even after identifying information was removed, which could allow re-identification; protecting privacy "requires more than removing identifying information or restricting data access" [S1][S2].
- Risk framework: judge risk "according to the information needed to elicit a disclosure and the sensitivity of what is revealed", across settings "from models confined to secure hospital systems to publicly accessible tools" [S1][S2].
- Law: HIPAA and GDPR were "largely designed to govern the collection, storage, and sharing of data", not information exposed through AI-generated responses [S1][S2].
- Recommendations: "context-aware assessments that account for realistic disclosure scenarios"; technical and legal safeguards through development and deployment; updated regulation; separate theoretical from realistic risks [S1].
- Detail from the authors' arXiv paper with the same title (Tonekaboni, Stempfle, Ronaghi, Coupette, Cohen, Alsentzer, Ghassemi; **not stated to be the published Science text — use for explanation, attribute to "the authors' longer technical paper"**) [S3]:
  - Mechanisms: memorisation (reproducing training examples), extraction (crafted prompts pulling out real snippets), membership inference (confirming someone's record was in the training data — which can itself reveal a condition, e.g. being in a disease cohort).
  - Public release (web tools, APIs, downloadable model weights) is riskier than hospital-hosted models because it allows repeated probing and redistribution.
  - HIPAA's Safe Harbor (remove 18 identifier types) and Expert Determination ("very small" risk) — how these apply to model leakage is legally uncertain; under GDPR, pseudonymised data stays personal data and model outputs may be personal data.
  - Recommended safeguards: privacy audits (membership-inference and extraction tests, red-teaming); differential privacy; access limits, rate limits, logging and monitoring; output filters are "supplementary, not guarantees"; retraining or unlearning when leaks are found. Quote: "Privacy risk in these systems is continuous rather than categorical."
- Underlying research (MIT News, 5 Jan 2026; NeurIPS 2025, "An Investigation of Memorization Risk in Healthcare Foundation Models") [S4]: the more an attacker already knows about a patient, the more likely a leak; patients with unique or rare conditions are easier to single out; revealing age is less harmful than revealing an HIV diagnosis or alcohol misuse. Ghassemi: if an attacker must already know "the date and value of a dozen laboratory tests", there is "very little risk of harm".
- **Hidden risk (analysis, not a sourced claim):** "de-identified" is a legal status of a dataset, not a guarantee about what a model trained on it will say. People with rare conditions — the ones who most need research — are the easiest to single out.
- **What readers can do (non-medical):** ask a provider or app whether your records are used to train AI and whether you can opt out; prefer services that say how they test models for leaks; be cautious about pasting your own records into public chatbots (that is a separate, user-side risk — label it as such).
- Run C: retry the Science page (search for it, then fetch the result link). Bridge from Ep 27 S3 (MedLog: the log itself is sensitive data) in one line.

**2. Galleri** — [S5]
- 15 Dec 2026: FDA approved Galleri (GRAIL) through premarket approval — "the FDA's most rigorous review process for medical devices" — "the first multi-cancer detection test to receive FDA approval"; prescription blood test for adults 50+ not already being evaluated for suspected cancer; Breakthrough Device designation earlier [S5].
- PATHFINDER 2 (~35,000 adults, US and Canada): detected 35% of cancers within 12 months; specificity 99.85% (0.15% false positives); about 77% of positive results confirmed cancer [S5].
- NHS-Galleri (>140,000 adults, UK): 31.6% of cancers detected; specificity 99.74% [S5].
- Sensitivity varied by cancer type and stage; better for cancers without recommended screening; increased with stage [S5].
- FDA: "A result of 'No Cancer Signal Detected' does not rule out the presence of cancer"; keep routine screening; false positives can cause "unnecessary anxiety" and invasive follow-up; false negatives can give "false reassurance and delay diagnosis" [S5].
- Tarver (CDRH): "For the first time, patients and their doctors have an FDA-approved option that can screen for cancer signals…" [S5].
- Safeguards: no mortality benefit stated on the page — don't say it "saves lives"; not a replacement for mammograms, colonoscopy, etc.; price and insurance coverage not on the page (don't state). **Privacy angle for Run C:** a cancer-signal result is highly sensitive health data; ask who receives it. Run C: open the PMA record P260005 for conditions of approval.

**3. LATTE** — [S6]
- Lancet Digital Health, doi 10.1016/j.landig.2026.101034; Penn Medicine release 16 Dec 2026 [S6].
- Each of four health systems analyses its own records and shares only aggregate statistics; results match a pooled analysis. Lu Li: "we can get the same statistical results of a pooled analysis without actually pooling the patient-level data" [S6].
- ~124,000 patients with mild cognitive impairment; 167 emulated trials of existing drugs [S6].
- Associations with lower risk of progressing to dementia: GLP-1 medicines 54%; methylprednisolone 58%; gabapentin 46%; omeprazole 37%; amlodipine 15% [S6].
- Limits: associations that "may warrant further investigation"; needs more diverse populations; funding NIH and PCORI (40% of study support per release) [S6].
- Safeguards: never "GLP-1 drugs prevent dementia"; no advice to start or switch medicines; the story is the *method* (records stay home). Run C: open the journal page for confidence intervals before quoting more.

**4. Fitbit and guilt** — [S7]
- "Agency in wearable self-tracker use: a post-humanist, practice theory perspective", Critical Public Health, doi 10.1080/09581596.2026.2770314; Dr Sahar Bakr (Nottingham Trent University) with University of Nottingham; release 17 Dec 2026 (NTU 14 Dec per research pass) [S7].
- Interviews and device data from 30 Fitbit users; three groups: **close followers** (tracker as authority — motivation, but also pressure, guilt and compulsive behaviour; one walked around during conversations to reach 10,000 steps); **selective followers** (still guilt or frustration when ignoring or missing targets); **tool users** (questioned data, adapted targets, least negatively affected; one took the Fitbit off on holiday to avoid food guilt) [S7].
- Bakr: "the numbers on your wrist don't tell the whole story" [S7].
- Limits: small qualitative sample; no prevalence; limits and funding not in the release [S7]. Safeguards: not "Fitbits harm mental health"; timely for holiday gifts.

**5. Central Kentucky Radiology** — [S8][S9]
- Announced 17 Dec 2026: $185,000 settlement and two-year corrective action plan monitored by OCR [S8][S9].
- Ransomware 16–18 Oct 2024; breach report filed 13 Jun 2025; 166,953 people; data included names, addresses, dates of birth, Social Security numbers, insurance information and clinical information (radiology images and reports) [S8].
- Alleged: no accurate and thorough risk analysis (HIPAA Security Rule) [S8].
- CAP: new risk analysis; risk management plan updated at least annually; revised policies; workforce training [S8].
- OCR's 24th ransomware enforcement action; 15th under its Risk Analysis Initiative [S8].
- Stannard: "Conducting an accurate and thorough risk analysis is fundamental to effective cybersecurity and Security Rule compliance." [S8].
- Safeguards: "settled potential violations"; no admission language unless the agreement is read; the ~8-month gap between attack and breach report is a fact, but don't call it "late" (OCR's release does not allege a notification violation).
- Patient-side action: if you get a breach letter, take the offered credit monitoring, freeze credit, and watch insurance statements for services you didn't receive.

## 7. Global Watch decision

**Include one Global Watch item: Australia's health-sector extortion campaign widens to Victorian public hospitals.** On 17 December 2026 ABC News reported that the group calling itself "2027 Dataleaks" — the one behind last week's Monash IVF story — had hit public health services Austin Health, St Vincent's Hospital Melbourne, Bendigo Health, Albury Wodonga Health and Latrobe Community Health, as well as private providers Monash IVF, Cabrini Health, 4Cyte Pathology, Estia Health and Regis Healthcare [S10]. The method was social engineering — tricking staff into handing over passwords or access, possibly posing as IT support — and several providers said a single administrative staff account was involved. The Victorian Department of Health said: "These are complex investigations and it can take time to establish what information has been compromised." Cabrini said data linked to its incident had been published but "core records" were not compromised. No services were disrupted. Forensics firm NSB Cyber has linked the group to the Silent Ransom Group (also known as Luna Moth) — a link, not a confirmed identity [S10]. Patient advice reported: be wary of unsolicited calls; hang up and call back on a number you know belongs to the provider [S10].

- **Strategic value:** it shows last week's story was a campaign, not a one-off, and that the weak point is people and phone calls, not exotic hacking — the same route as Ep 25 (Boston Scientific). The practical lesson travels to every country.
- **Safeguards:** attacker data volumes are claims only; "the group says / providers confirm"; no OAIC or federal statement found in window; Monash IVF's 13 Dec confirmation that data was published is already in Ep 27 — one line only.
- Alternate tested: European Parliament's MDR/IVDR simplification position (16 Dec; 492–43–104; trilogue from 13 Jan) — strategically relevant for how health software is classified, but only trade press could be opened [S13].

### 7a. Needs the creator's judgement

- **Global Watch repeats last week's country and campaign.** It is a genuine new development (public hospitals; government statement), but if the creator wants variety, swap to the EU MDR vote (needs the Parliament's press release opened first) or omit Global Watch with the reason "the strongest international signal continues last week's story".
- **Deep-dive evidence type.** The deep dive rests on an expert Policy Forum, not a new study or enforcement action. That is the honest status and the brief must say so plainly. If the creator prefers a harder news peg, the HHS OCR settlement (Signal 5, primary source) can lead instead, with the Policy Forum as Signal 5 — but that would make a fifth breach-led deep dive in seven weeks.
- **Possible Manus-era overlap:** check Galleri / multi-cancer blood tests and fitness-tracker motivation against English 13–21.

## 8. Editorial safeguards (for Run C)

- **Deep dive:** "the authors argue / warn"; "could allow re-identification", never "AI is leaking patient records"; no named product or company accused; distinguish the Science piece [S1–S2] from the authors' longer paper [S3] and the 2025 study [S4]; avoid imagery of real records, hooded hackers or robot doctors. Suggested Privacy Rating: **High** (structural, wide reach).
- **Galleri:** "FDA approved"; always pair with "found about one in three cancers" and "a negative result does not rule out cancer"; no mortality claim; no advice to get or skip the test. Suggested: Medium (sensitive result data).
- **LATTE:** associations; method story; no drug advice. Suggested: Low.
- **Fitbit:** qualitative, 30 people; not a diagnosis of harm. Suggested: Low.
- **Central Kentucky Radiology:** "settled potential violations"; incident in 2024. Suggested: High (SSNs and clinical images exposed).
- **Global Watch:** claims vs confirmations; "linked to", not "is".
- Medical-information notice required in brief, scripts and metadata. Map ratings to the site's three-level scale in Run C.

## 9. Complete source record

| ID | Source | Date | Claim(s) supported | Opened? |
|---|---|---|---|---|
| S1 | AAAS via EurekAlert — "Rethinking patient privacy safeguards in clinical AI models" — https://www.eurekalert.org/news-releases/1155724 | 17 Dec 2026 | Story 1: title, DOI, authors' affiliations, argument, framework, HIPAA/GDPR point, recommendations | Yes (this run) |
| S2 | News-Medical — "Clinical foundation models risk leaking de-identified patient data" — https://www.news-medical.net/news/20261217/Clinical-foundation-models-risk-leaking-de-identified-patient-data.aspx | 17 Dec 2026 | Story 1 corroboration and quotes | Yes (this run) |
| — | *Science* — doi 10.1126/science.aeh8575 — https://www.science.org/doi/10.1126/science.aeh8575 | 17 Dec 2026 | Primary Policy Forum | **No (permission timed out) — Run C retry via search result link** |
| S3 | arXiv — Tonekaboni et al., "Protecting Patient Privacy in Clinical Foundation Models: Technical and Legal Perspectives" — https://arxiv.org/pdf/2608.07705 | 2026 (date not on page) | Story 1 mechanisms, deployment settings, HIPAA/GDPR detail, safeguards, quote | Yes (this run) |
| S4 | MIT News — "MIT scientists investigate memorization risk in the age of clinical AI" — https://news.mit.edu/index%2Ephp/2026/mit-scientists-investigate-memorization-risk-clinical-ai-0105 | 5 Jan 2026 | Story 1 background: NeurIPS 2025 study, attacker knowledge, rare conditions, quotes | Yes (this run) |
| S5 | FDA — "First FDA approval of multi-cancer detection blood test for adults aged 50 and older" — https://www.fda.gov/news-events/press-announcements/first-fda-approval-multi-cancer-detection-blood-test-adults-aged-50-and-older | 15 Dec 2026 | All Story 2 facts | Yes (this run and research pass) |
| S6 | Penn Medicine via EurekAlert — LATTE — https://www.eurekalert.org/news-releases/1156373 | 16 Dec 2026 | All Story 3 facts | Yes (this run) |
| — | Lancet Digital Health — doi 10.1016/j.landig.2026.101034 | Dec 2026 | Primary paper | No — Run C retry |
| S7 | Nottingham Trent University via EurekAlert — Fitbit study — https://www.eurekalert.org/news-releases/1156531 | 17 Dec 2026 | All Story 4 facts | Yes (this run) |
| — | Critical Public Health — doi 10.1080/09581596.2026.2770314 (tandfonline) | — | Primary paper; publication date | No (blocked) — Run C retry |
| S8 | HHS — "HHS OCR settles ransomware investigation of Central Kentucky Radiology, PLLC" — https://www.hhs.gov/press-room/hhs-ocr-settles-ransomware-investigation-of-central-kentucky-radiology-pllc.html | 17 Dec 2026 | All Story 5 facts | Yes (this run and research pass) |
| S9 | HHS OCR — Resolution agreements list — https://www.hhs.gov/hipaa/for-professionals/compliance-enforcement/agreements/ | 17 Dec 2026 | Announcement date | Research pass |
| S10 | ABC News — Victorian health service hacks — https://www.abc.net.au/news/2026-12-17/health-service-hacks-victoria/107509898 | 17 Dec 2026 | All Global Watch facts and quotes | Yes (this run) |
| S11 | Healthcare IT News ANZ — "Major Victoria health services hit by cyberattacks" — https://www.healthcareitnews.com/news/anz/major-victoria-health-services-hit-cyberattacks | 16 Dec 2026 | Global Watch corroboration | Research pass |
| S12 | Cyber Daily — Cabrini (14599) and ForHealth (14590) reports — https://www.cyberdaily.au/security/ | 15–16 Dec 2026 | Cabrini publication; ForHealth statement | Research pass (secondary) |
| S13 | Pharmazeutische Zeitung — "EU-Parlament stimmt mit großer Mehrheit für MDR-Reform" — https://www.pharmazeutische-zeitung.de/eu-parlament-stimmt-mit-grosser-mehrheit-fuer-mdr-reform-172781/ | 16 Dec 2026 | GW alternate: vote count, trilogue timing | Research pass (trade press) |
| S14 | FDA — Early Alert: NxStage VersiHD — https://www.fda.gov/medical-devices/medical-device-recalls-and-early-alerts/early-alert-nxstage-medical-updates-use-instructions-nxstage-versihd | 17 Dec 2026 | Reserve: touchscreen unintended inputs; no serious injuries as of 23 Nov; lock screen after each use | Yes (this run) |
| S15 | HIPAA Journal — Metrocare Services / Allay / Northeastern Health System — https://www.hipaajournal.com/metrocare-services-allay-primary-care-northeastern-health-system-data-breaches/ | 16 Dec 2026 | Reserve: web-form skimming, 17,687 | Research pass |
| S16 | Apple India Newsroom — redesigned Apple Health app — https://apple.com/in/newsroom/2026/12/the-redesigned-apple-health-app-is-now-available | 14 Dec 2026 | Reserve: Health Age, Insights, camera assessments | Research pass |
| S17 | JAMA Netw Open — home health telehealth adoption (PMC13883111; doi 10.1001/jamanetworkopen.2026.49767) | 17 Dec 2026 | Reserve | Research pass |
| S18 | GestaltMatcher via EurekAlert — https://www.eurekalert.org/news-releases/1156736 | 18 Dec 2026 | Reserve | Research pass |
| S19 | PIB — MoHFW "Initiatives & Achievements – 2026" — https://pib.gov.in/PressReleasePage.aspx?PRID=2349453 | 14 Dec 2026 | Hindi Ep 26 | Yes (this run) |

**Negative sweep (opened by research passes; nothing in scope in window):** FTC press releases (no December health-privacy action found); state AG pages (latest health-data items Nov or earlier); HHS OCR (only Central Kentucky Radiology); ASTP/ONC (HTI-5 was October); CMS Health Tech Ecosystem; FDA safety communications (latest June 2026); pixel-tracking rulings (latest Aug 2026); MHRA, NICE, ICO, Singapore, Japan, Korea, France, Gulf regulators; Germany ePA.

**Could not be opened / checked this run:** science.org (deep-dive primary); Lancet Digital Health and tandfonline article pages; cisa.gov ICSMA pages; FDA VOCSN ventilator page; Federal Register CGM classification; HHS breach portal; HIPAA Journal RevSpring article ("2.2 million" headline, date unknown — worth a manual check); European Parliament post-vote press release; EU Have Your Say page; nature.com and jacc.org listings. None is relied on beyond what is marked.

Research method note: four parallel research passes (US regulation and security; peer-reviewed studies; international; India) opened source pages; this run then opened S1–S8, S10, S14 and S19 directly. Pages were read through a summarising fetch tool — Run C should re-check exact quotation wording before publishing.

---

## 10. Run C addendum (Monday 21 December 2026)

Re-checks made while writing the package (pages read through a summarising fetch tool; quotes used in the brief were confirmed as exact excerpts):

- **Science Policy Forum** — science.org still not opened (no permission in this run, and the page did not appear in search results). The brief cites it by DOI so readers can find it, but every claim rests on the AAAS release [S1, opened in Run A] and News-Medical [S2, re-opened this run: confirms "Policy Forum", DOI, argument, framework, HIPAA/GDPR point and recommendations].
- **arXiv paper [S3]** — re-opened. Authors confirmed; memorisation, extraction and membership inference each discussed; "Unrestricted APIs, downloadable weights, and open fine-tuning interfaces create greater risk"; Safe Harbor (18 identifiers) and Expert Determination ("very small") — application to model leakage legally uncertain; output filtering supplementary; exact sentence "Privacy risk in these systems is continuous rather than categorical" confirmed. The paper does not say it is the Science text — the brief calls it "the authors' longer technical paper".
- **MIT News [S4]** — re-opened; NeurIPS 2025 findings confirmed; Ghassemi excerpt confirmed: "if an attacker has to know the date and value of a dozen laboratory tests from your record".
- **Galleri [S5]** — fda.gov not re-opened this run (permission); FDA's GovDelivery copy of the same release (https://content.govdelivery.com/accounts/USFDA/bulletins/436739f, sent 15 Dec 12:05 EST) re-read: figures, population, PMA wording and the "No Cancer Signal Detected" quote confirmed. **Correction to §6:** the CDRH quote is "Today's approval is a landmark moment for cancer screening" (Michelle Tarver); the wording in §6 did not match, so the brief uses no Tarver quote. AJMC (trade press) adds that GRAIL must run a post-approval study, that false positives were ~10 per 1,000 at 80+ vs ~1 per 1,000 at 50–79, and a self-pay price cut ($949 → $799); none is in the FDA copy, so none is in the brief. PMA record P260005 not opened.
- **LATTE [S6]** — re-opened; facts confirmed. The page does not name the other three health systems. The Lu Li quote is truncated by the tool, so the brief paraphrases it. Lancet page not opened.
- **Fitbit [S7]** — the NTU release (https://www.ntu.ac.uk/news/articles/2026/12/smartwatch-fitness-targets-wellbeing, 14 Dec) was opened and is now the cited source. It quotes Dr Bakr: "Missing a target doesn't mean you've failed." The Run A quote ("the numbers on your wrist don't tell the whole story") was not re-confirmed and is not used. tandfonline still not opened.
- **Central Kentucky Radiology [S8]** — re-opened; all facts confirmed. **Correction to §6:** the Stannard quote returned this run differs from Run A's wording, so the brief quotes neither.
- **Global Watch** — ABC News [S10] not re-opened (permission); Healthcare IT News ANZ [S11] re-opened (16 Dec): Austin Health (disclosed 14 Dec) and St Vincent's Melbourne (8 Dec) — no disruption to operations or care; lists Monash IVF, Cabrini, Albury Wodonga Health, Regis, Estia, 4Cyte, ForHealth, Medmate; no Department of Health quote and no Silent Ransom Group link. Cyber Daily [S12] re-opened: Cabrini statement 11 Dec — "a single staff account", "core patient records have not been accessed", some administrative information involved; attacker download claims unverified. The brief relies on ABC (Run A) only for Bendigo Health and the "tricking staff" description, and omits the Department of Health quote and the Luna Moth link.

Privacy ratings mapped to the site scale: deep dive high; Galleri medium; LATTE low; Fitbit low; Central Kentucky Radiology high.
