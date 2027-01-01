# LifeeCode Episode 28 — Faceless Video Master Script

**Coverage:** Sunday 13 December – Saturday 19 December 2026 (America/New_York)
**Runtime target:** 10–11 minutes · narration ≈140 wpm
**Format:** Faceless-first. Narration over abstract motion graphics; creator intro/outro may be voice-only.
**Source of truth:** `website_brief_episode28.md`. No claim here goes beyond the brief.
**Title:** "De-identified" Isn't a Promise — When Health AI Can Remember Your Records

---

## 0:00–0:25 — Cold Open

**NARRATION**
Your hospital takes your name off your records. Then it uses them to train an AI model. So here's the question: can that model still give away something about you? Researchers writing in *Science* this week say it can — and that the privacy laws we rely on weren't written for it.

**[VISUAL CUE:]** Deep-navy field. A grid of soft white record tiles; a name-shaped bar on each fades out. The tiles stream in teal into a glowing abstract lattice (the "model"). On "give away", one faint amber thread escapes the lattice and loosely reconnects to a single tile. No real documents, no faces, no hooded hackers.

**[ON-SCREEN TEXT:]** Name removed. Story remembered?

---

## 0:25–1:05 — Intro + Lineup

**NARRATION**
Welcome to LifeeCode. I'm Deveendra Murmu. Every week we ask one question about health technology: what does this mean for your health, your data, and your future?

LifeeCode is general education. It doesn't diagnose, treat, or give individual medical advice — talk to a qualified clinician before making care decisions based on an app, AI tool, wearable, or risk score.

This week, Sunday the thirteenth to Saturday the nineteenth of December. Under the Microscope: why "de-identified" isn't a promise once AI is involved. Then four signals — the first FDA-approved multi-cancer blood test, research that never moves your records, fitness trackers and guilt, and a settlement over a skipped risk check. Global Watch returns to Australia. Then our Privacy Radar.

**[VISUAL CUE:]** LifeeCode wordmark on navy. Medical-information notice card (white on navy, 5 seconds). Lineup builds as five stacked tiles, then a Global Watch tile and a Privacy Radar tile.

**[ON-SCREEN TEXT:]** Your health · Your data · Your future
**[ON-SCREEN TEXT:]** Educational only — not medical advice
**[ON-SCREEN TEXT:]** Week of Dec 13–19, 2026

---

## 1:05–4:50 — Under the Microscope: "De-identified" Isn't a Promise

**NARRATION**
On the seventeenth of December, *Science* published a Policy Forum by Sana Tonekaboni and colleagues at MIT and the Broad Institute. Let's be precise about what that is. It's expert analysis with recommendations — not a new experiment, and not a report that any real patient was harmed.

**[VISUAL CUE:]** Source card slides in from right.
**[ON-SCREEN TEXT:]** *Science* · Policy Forum · 17 Dec 2026 · Expert analysis — not a new study

**NARRATION**
The subject is clinical foundation models: large AI models trained on health records, used for decision support and risk prediction. Before training, records are usually "de-identified" — names and other identifiers removed. The authors argue that isn't enough. These models can reveal sensitive details through their answers, which could let someone be re-identified.

**[VISUAL CUE:]** Definition card: a lattice icon labelled "foundation model"; records flowing in from three hospital-shaped abstract blocks (no logos).
**[ON-SCREEN TEXT:]** Clinical foundation model = large AI trained on health records

**NARRATION**
How could that happen? In their longer technical paper, the authors describe three routes. Memorisation — the model repeats parts of what it was trained on. Extraction — crafted prompts pull out snippets of real data. And membership inference — testing whether your record was in the training set at all. If a model was trained only on people with one disease, proving you were in it reveals the diagnosis.

**[VISUAL CUE:]** Transition 1 — three-panel build. Panel 1: lattice echoing a fragment back. Panel 2: a prompt arrow tugging a strand loose. Panel 3: a single dot lighting up inside a labelled circle ("disease cohort"). Amber highlights only; no red.
**[ON-SCREEN TEXT:]** Memorise · Extract · Infer membership

**NARRATION**
Risk rises when a model is released publicly or can be downloaded, because anyone can probe it again and again. And the law hasn't caught up. HIPAA and GDPR were designed mainly for how data is collected, stored and shared — not for what comes out of an AI's answers. Under HIPAA, records are de-identified if eighteen kinds of identifiers are removed, or an expert finds the risk "very small." How that applies when a model repeats training data is, the authors say, legally uncertain.

**[VISUAL CUE:]** Transition 2 — split screen. Left: a locked teal vault labelled "dataset rules". Right: an open speech bubble from the lattice with a question mark — "model outputs?" — in amber.
**[ON-SCREEN TEXT:]** The law covers the dataset. Not the answer.

**NARRATION**
Who's most exposed? People with rare conditions. The team's earlier NeurIPS study found unique patients are easier to single out, and that the more an attacker already knows, the more likely a leak. But not every leak is equal: revealing an age is not like revealing an HIV diagnosis. As co-author Marzyeh Ghassemi said, if an attacker would already need "the date and value of a dozen laboratory tests from your record," the extra risk may be small.

**[VISUAL CUE:]** A field of identical white dots; one distinct amber dot stands out without a label. Then a simple two-step scale: "age" (low) vs "sensitive diagnosis" (high).
**[ON-SCREEN TEXT:]** Rare = easier to single out

**NARRATION**
The good news: privacy can be tested. The paper lists privacy audits that try to pull data out, red-teaming, differential privacy — adding statistical noise so no single record can be recovered — access limits, logging, and retraining when a leak is found. Output filters help, but aren't guarantees. In the authors' words: "Privacy risk in these systems is continuous rather than categorical."

**[VISUAL CUE:]** Safeguard checklist builds in teal ticks around the lattice.
**[ON-SCREEN TEXT:]** Test the model — don't trust the label

**NARRATION**
What can you do? Ask whether your records — even de-identified — train AI, and whether you can opt out. Prefer services that explain how they test for leaks. Separately, be careful pasting your own results into a public chatbot. And if you have a rare condition, ask research teams how they protect small groups.

**[VISUAL CUE:]** Practical question card, white on navy, four lines appear one by one.
**[ON-SCREEN TEXT:]** Ask: Does my record train AI? · Can I opt out? · How are models tested for leaks?

**NARRATION**
The futurist lens: over the next five to ten years, the question shifts from "was the data de-identified?" to "was the model tested before release — and who checks after?" Privacy rating: High. It's structural — it could apply to any model trained on health records.

**[VISUAL CUE:]** Timeline 2026 → 2036 with a checkpoint marked "model privacy audit". Privacy rating badge: High (red marker).
**[ON-SCREEN TEXT:]** LifeeCode Privacy Rating: HIGH

---

## 4:50–5:55 — Signal 2: The First FDA-Approved Multi-Cancer Blood Test

**NARRATION**
On the fifteenth, the FDA approved Galleri, a blood test from GRAIL — through premarket approval, its most rigorous device review. It's the first multi-cancer detection test to win FDA approval, for adults fifty and older not already being checked for cancer. In a study of about thirty-five thousand people, it found thirty-five percent of cancers within a year — about one in three. About seventy-seven percent of positive results were confirmed. And the FDA says a "No Cancer Signal Detected" result does not rule out cancer. It adds to routine screening; it doesn't replace it. One more question worth asking: who receives a cancer-signal result?

**[VISUAL CUE:]** Abstract blood-drop icon splitting into many faint signal lines; one in three lights teal. A "No signal ≠ no cancer" card in amber.
**[ON-SCREEN TEXT:]** FDA approved · Adults 50+ · Found ~1 in 3 cancers
**[ON-SCREEN TEXT:]** "No signal" does not rule out cancer

---

## 5:55–6:55 — Signal 3: Researching Records Without Moving Them

**NARRATION**
A Penn Medicine-led observational study in The Lancet Digital Health described LATTE. Four health systems each analyse their own records and share only summary numbers — matching the result of pooling everything, without moving patient data. Across almost a hundred and twenty-four thousand people with mild cognitive impairment, some existing medicines were associated with lower risk of dementia. Associated — not proven to prevent it, and not a reason to change any medicine. The story is the method: the records stay home.

**[VISUAL CUE:]** Four separate navy blocks, each with its own teal glow; only small summary arrows travel to a central point. Records never leave the blocks.
**[ON-SCREEN TEXT:]** Observational · Associations only · Records stay put

---

## 6:55–7:55 — Signal 4: When the Numbers on Your Wrist Turn Into Guilt

**NARRATION**
A small qualitative study in Critical Public Health interviewed thirty Fitbit users. Those who treated the tracker as an authority felt motivated — but also pressure, guilt and compulsion. One walked around during conversations to hit ten thousand steps. Those who treated it as a tool, and adapted its targets, were least affected. It's thirty people describing experiences, not a measure of how common this is. But if a tracker is under your tree, the lead researcher's advice is simple: "Missing a target doesn't mean you've failed."

**[VISUAL CUE:]** Abstract wristband ring (no brand) filling with a step arc; the arc turns amber when short of the goal, then the goal line itself slides to a new, user-set position in teal.
**[ON-SCREEN TEXT:]** Qualitative · 30 people · Set your own targets

---

## 7:55–8:55 — Signal 5: A $185,000 Lesson

**NARRATION**
The US health department's civil-rights office settled with Central Kentucky Radiology after ransomware in October 2024 affected nearly a hundred and sixty-seven thousand people — including Social Security numbers and radiology images. It's a settlement of potential violations, not a court ruling. The regulator says the practice never did an accurate, thorough risk analysis. It paid a hundred and eighty-five thousand dollars and accepted two years of monitored fixes. If you get a breach letter: take the monitoring, consider a credit freeze, and check your insurance statements.

**[VISUAL CUE:]** An unmapped floor plan of abstract rooms in grey; a teal scanning line maps it room by room — the "risk analysis" that didn't happen. Figures appear as clean data cards.
**[ON-SCREEN TEXT:]** HHS OCR settlement · $185,000 · 166,953 people · No risk analysis (alleged)

---

## 8:55–9:35 — Global Watch: Australia

**NARRATION**
Global Watch returns to Australia. The extortion group behind last week's Monash IVF leak has now been linked to incidents at Victorian public hospitals, including Austin Health and St Vincent's Melbourne, and private providers like Cabrini Health. Those hospitals reported no disruption to care. Cabrini says a single staff account was involved and core patient records weren't accessed. The attackers' data claims are unverified. The lesson travels: if a call mentions your treatment, hang up and call back on a number you already know.

**[VISUAL CUE:]** Minimal outline map of Victoria (no hospital logos); small amber markers appear one by one, linked by a thin line back to last week's marker.
**[ON-SCREEN TEXT:]** Global Watch · Australia · Claims unverified

---

## 9:35–10:20 — Privacy Radar

**NARRATION**
This week's Privacy Radar. AI trained on de-identified records: High — ask whether your records train AI and how models are tested. Galleri: Medium — ask who receives a result, and keep routine screening. LATTE: Low — no action, and no medication changes. Fitbit and guilt: Low — set your own targets and check what the app shares. Central Kentucky Radiology: High — if you get a breach letter, take the monitoring, consider a freeze, and watch your statements.

**[VISUAL CUE:]** Five-row radar table builds row by row; risk chips in red (High), amber (Medium), teal (Low).
**[ON-SCREEN TEXT:]** Privacy Radar · Dec 13–19, 2026

---

## 10:20–10:50 — Closing

**NARRATION**
This week's thread is what "anonymous" can still reveal. A model that can echo a record. A test that says "maybe." A step count that turns into a verdict. A clinic that never mapped its own risk. Each time, the protection isn't the label — it's whether someone checked.

That's LifeeCode: privacy-first, evidence-based health technology. Follow the show and share it with someone who'd want to know where their health data goes. I'm Deveendra Murmu. See you next week.

**[VISUAL CUE:]** The four episode icons (lattice, signal lines, step ring, floor plan) line up; each amber question mark resolves to a teal check. LifeeCode end card.

**[ON-SCREEN TEXT:]** The label isn't the protection
**[ON-SCREEN TEXT:]** LifeeCode · Privacy-first · Evidence-based

---

## Source and evidence safeguards (production — not narrated)

- **Deep dive:** *Science* Policy Forum = expert analysis, not a study; no patient harm reported; "the authors argue / warn"; "could allow re-identification" — never "AI is leaking records". Mechanisms and the closing quote come from the authors' arXiv paper ("longer technical paper"), not the *Science* text. NeurIPS findings and the Ghassemi quote from MIT News (Jan 2026). No product or company accused. The chatbot-pasting tip is a separate, user-side risk — keep it labelled "separately".
- **Galleri:** "FDA approved" (PMA); always pair with ~1 in 3 cancers found and "no signal does not rule out cancer"; no mortality claim, no price, no advice to get or skip the test.
- **LATTE:** observational; "associated with"; no drug advice; method story.
- **Fitbit:** qualitative, n=30; experiences, not prevalence; not "trackers harm mental health". No Fitbit logo or device imagery.
- **Central Kentucky Radiology:** settlement of potential violations; incident 2024; do not call the breach report "late".
- **Global Watch:** "linked to"; attacker volumes unverified; only Austin Health and St Vincent's are on record as "no disruption".
- Medical-information notice appears in the intro (on-screen and spoken).
