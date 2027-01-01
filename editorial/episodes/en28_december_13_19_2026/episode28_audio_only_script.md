# LifeeCode Episode 28 — Audio-Only Script

**Coverage:** Sunday 13 December – Saturday 19 December 2026 (America/New_York)
**Format:** Single narrator, spoken only (no visual cues)
**Target length:** about 12–13 minutes at 135–145 words per minute (≈1,760 spoken words; trim the deep dive's "What can you do" paragraph to the first two tips for ~11 minutes)
**Source of truth:** `website_brief_episode28.md` — the scripts make no claim broader than the brief.

---

## Opening

Your hospital takes your name off your records. Then it uses them to train an AI model. Here's the question this week: can that model still give away something about you? A group of researchers writing in the journal *Science* says: yes, it can — and the privacy laws we rely on weren't written for it.

Welcome to LifeeCode. I'm Deveendra Murmu. Every week, we ask one question about health technology: what does this mean for your health, your data, and your future?

A quick note before we start. LifeeCode is general education. It doesn't diagnose, treat, or give individual medical advice. Please talk to a qualified clinician before making care decisions based on an app, an AI tool, a wearable, or a risk score.

This episode covers Sunday the thirteenth to Saturday the nineteenth of December, 2026. Under the Microscope: why "de-identified" isn't a promise once AI is involved. Then four signals — the first FDA-approved multi-cancer blood test, a way to research patient records without moving them, fitness trackers and guilt, and a settlement over a risk check a clinic skipped. Then Global Watch from Australia, and our Privacy Radar.

## Under the Microscope

On the seventeenth of December, *Science* published what's called a Policy Forum. That's important, so let me be precise. It's an expert analysis with recommendations. It is not a new experiment. And it doesn't report that any real patient has been harmed. The authors are Sana Tonekaboni and colleagues at MIT and the Broad Institute of MIT and Harvard.

Here's their argument. Hospitals and companies are building what are called clinical foundation models — large AI models trained on health records, used for things like decision support and predicting risk. Before training, the records usually have names and other identifiers removed. They're "de-identified."

The authors argue that's not enough. These models can reveal sensitive details through their answers — even when the training data had no names in it. And that could let someone work out who a record belongs to.

How? In the authors' longer technical paper, they describe three ways. A model can memorise parts of its training records and repeat them. Carefully crafted prompts can sometimes pull out snippets of real data. And there's something called membership inference — testing whether a particular person's record was used in training at all. Think about that one. If a model was trained only on people with a certain disease, just proving you were in the training data reveals you have it.

The authors also say risk goes up when a model is released publicly — open to anyone, or downloadable — because people can probe it again and again.

Now, here's the legal gap. HIPAA in the US and GDPR in Europe were mainly designed to govern how data is collected, stored and shared. Not what comes out of an AI model's answers. Under HIPAA, data counts as de-identified if eighteen kinds of identifiers are removed, or if an expert judges the risk "very small." But the authors say how those rules apply when a model repeats its training data is legally uncertain.

So "de-identified" describes the dataset. It doesn't guarantee what the model will say.

And who's most exposed? People with rare conditions. The team's earlier study, presented at the NeurIPS conference in 2025, found patients with unique conditions are easier to single out — even without names. The same study found the more an attacker already knows about you, the more likely a leak.

But — and this is the balance — not every leak is equal. Revealing someone's age is very different from revealing an HIV diagnosis. As co-author Marzyeh Ghassemi put it, if an attacker would already need "the date and value of a dozen laboratory tests from your record," the extra risk may be small. The authors' point is to separate the theoretical from the realistic.

Here's the opportunity. Privacy can be tested. The technical paper lists safeguards: privacy audits that actively try to pull data out, red-teaming, a technique called differential privacy that adds statistical noise so no one person's record can be recovered, access limits, logging — and retraining or "unlearning" when a leak is found. It says output filters help, but they're not guarantees. In their words: "Privacy risk in these systems is continuous rather than categorical."

So what can you do? Four things. First, when a hospital, insurer or app asks for consent, ask whether your records — even de-identified — are used to train AI, and whether you can opt out. Second, prefer services that explain how they test their models for leaks, not just that the data was "anonymised." Third — and this is a separate risk from the one the authors describe — be careful pasting your own test results into a public chatbot. Leave out names and numbers you don't need to share. And fourth, if you live with a rare condition, it's reasonable to ask research teams how they protect small groups before you agree to share.

The bigger picture? Over the next five to ten years, expect the question to shift — from "was the data de-identified?" to "was the model tested for leaks before release, and who checks after?" Our privacy rating this week: High. Not because of one incident, but because it could apply to any AI model trained on health records.

## This Week's Signals

First signal: a cancer test, and what "no signal" doesn't mean.

On the fifteenth of December, the FDA approved Galleri, a blood test from the company GRAIL. It went through premarket approval — the FDA's most rigorous review route for devices — and it's the first multi-cancer detection test to be FDA approved. It's a prescription test for adults fifty and older who aren't already being checked for suspected cancer.

Now the numbers. In a study of about thirty-five thousand adults in the US and Canada, it found thirty-five percent of the cancers diagnosed within a year. That's about one in three. About seventy-seven percent of positive results were confirmed as cancer. A UK study of more than a hundred and forty thousand people found just under a third of cancers.

And the FDA is clear: a result of "No Cancer Signal Detected" does not rule out cancer. Keep up your routine screening. False positives can cause anxiety and invasive follow-up; false negatives can give false reassurance. One more thought from us: a cancer-signal result is some of the most sensitive data there is. It's fair to ask who receives it. Privacy rating: Medium.

Second signal: researching patient records without moving them.

A Penn Medicine-led team published an observational study in The Lancet Digital Health about a system called LATTE. Four large health systems each analyse their own records and share only summary statistics — and get the same results as if they'd pooled everything. No patient-level data leaves home.

They used it on almost a hundred and twenty-four thousand people with mild cognitive impairment, running a hundred and sixty-seven emulated "trials" of existing medicines. Some were associated with lower risk of progressing to dementia — GLP-1 medicines, for example. But associated is the key word. This is not proof any drug prevents dementia, and it's not a reason to start or change a medicine. The story here is the method — the opposite of this week's deep dive. Privacy rating: Low.

Third signal: when the numbers on your wrist turn into guilt.

A qualitative study in Critical Public Health, led by Dr Sahar Bakr at Nottingham Trent University, interviewed thirty Fitbit users. People who followed the tracker closely — treating it as an authority — described motivation, but also pressure, guilt and compulsive behaviour. One walked around during conversations to reach ten thousand steps. People who treated the tracker as a tool, and adapted its targets, were least affected. One took her Fitbit off on holiday so she wouldn't feel guilty about food.

It's thirty people, describing experiences. It doesn't tell us how common this is. But if a tracker arrives this holiday season, you can set your own targets. As Dr Bakr says: "Missing a target doesn't mean you've failed." Privacy rating: Low.

Fourth signal: a hundred-and-eighty-five-thousand-dollar lesson.

On the seventeenth, the US health department's Office for Civil Rights announced a settlement with Central Kentucky Radiology. It's a settlement of potential HIPAA violations — not a court ruling. Ransomware hit the practice in October 2024, affecting a hundred and sixty-six thousand, nine hundred and fifty-three people. Names, birth dates, Social Security numbers, insurance details — and radiology images and reports.

The regulator says the practice hadn't done an accurate and thorough risk analysis — the basic step of mapping where patient data lives and what threatens it. It paid a hundred and eighty-five thousand dollars and agreed to two years of monitored corrective action. If you ever get a breach letter: take the credit monitoring, consider a credit freeze, and check insurance statements for care you didn't receive. Privacy rating: High.

## Global Watch

Global Watch takes us back to Australia. Last week we covered the Monash IVF leak. This week, the same extortion group — calling itself "2027 Dataleaks" — has been linked to incidents at Victorian public hospitals, including Austin Health and St Vincent's Hospital Melbourne, and private providers like Cabrini Health. Austin Health and St Vincent's reported no disruption to patient care. Cabrini says its incident involved a single staff account, and that core patient records weren't accessed. The attackers' claims about how much they hold are unverified.

The lesson travels everywhere: if a call or message mentions your treatment, hang up, and call your provider back on a number you already know.

## Privacy Radar

Time for this week's Privacy Radar.

AI trained on de-identified records: High. Ask whether your records train AI, and whether models are tested for leaks.

Galleri blood test: Medium. Ask who receives a cancer-signal result, and keep up routine screening.

LATTE research: Low. No action needed — and no medication changes based on this study.

Fitbit and guilt: Low. Set your own targets, and check what your app shares.

Central Kentucky Radiology: High. If you get a breach letter, take the monitoring, consider a credit freeze, and watch your insurance statements.

## Closing

This week's thread is what "anonymous" can still reveal. A model that can echo a record. A test result that says "maybe." A step count that starts to feel like a verdict. And a clinic that never mapped its own risk. Each time, the protection isn't the label — it's whether someone actually checked.

That's LifeeCode: privacy-first, evidence-based health technology. If this was useful, follow the show and share it with someone who'd want to know where their health data goes. I'm Deveendra Murmu. See you next week.

---

### Audio source note (for production — not read aloud)

All facts, figures, and dates come from `website_brief_episode28.md`, which holds the numbered citations. Deep dive: *Science* Policy Forum (17 Dec 2026) via AAAS/EurekAlert and News-Medical; mechanisms and the "continuous rather than categorical" quote are from the authors' arXiv paper (say "the authors' longer technical paper", never "the Science paper"); NeurIPS 2025 findings and the Ghassemi quote from MIT News (5 Jan 2026). Galleri: FDA press release (15 Dec). LATTE: Penn Medicine release (16 Dec) — say "associated with". Fitbit: NTU release (14 Dec). Central Kentucky Radiology: HHS release (17 Dec) — "settlement of potential violations". Global Watch: ABC News (17 Dec), Healthcare IT News ANZ (16 Dec), Cyber Daily (16 Dec). Numbers spoken: "about one in three" = 35% / 31.6%; "just under a third" = 31.6%. Do not add price, mortality benefit, or any drug advice.
