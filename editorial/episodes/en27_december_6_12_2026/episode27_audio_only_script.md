# LifeeCode Episode 27 — Audio-Only Script

**Coverage:** Sunday 6 December – Saturday 12 December 2026 (America/New_York)
**Format:** Single narrator, spoken only (no visual cues)
**Target length:** about 11 minutes at 135–145 words per minute (≈1,590 words)
**Source of truth:** `website_brief_episode27.md` — the scripts make no claim broader than the brief.

---

## Opening

Most medical records describe one person. A fertility record can describe four: a patient, a partner, a donor — and a child who may not yet know how they were conceived. This week, records like that were stolen from one of Australia's largest fertility-clinic groups. And after a ransom deadline passed, the company said stolen data had been published online.

Welcome to LifeeCode. I'm Deveendra Murmu. Every week, we ask one question about health technology: what does this mean for your health, your data, and your future?

A quick note before we start. LifeeCode is general education. It doesn't diagnose, treat, or give individual medical advice. Please talk to a qualified clinician before making care decisions based on an app, an AI tool, a wearable, or a risk score.

This episode covers Sunday the sixth to Saturday the twelfth of December, 2026. Under the Microscope: the Monash IVF leak. Then four signals — a migraine device with a Bluetooth PIN that never changes, a flight recorder for medical AI, an AI that made doctors more accurate and more overconfident, and leftover test code in a sleep-apnea machine. Then Global Watch from the UK, and our Privacy Radar.

## Under the Microscope

On the third of December, Monash IVF said it had been the target of "material unauthorised data access." Clinics kept running. The company says the intrusion was found on the first and second of December, and it came in two ways. One was social engineering — tricking a person, rather than breaking the software. The other was a separate flaw in its website.

Let's be careful about what's confirmed, and what's only claimed.

Here's what the company has confirmed. Some people's sensitive health and treatment information was accessed and copied. For some, names, contact details, dates of birth, Medicare numbers, and bank details were involved. Fifty-three patients had financial information affected. The social-engineering route reached what the company calls "clinical auditing files" — separate from its main patient and lab systems. And the company says stored eggs, sperm, embryos, and tissue are safe. Its freezer tanks aren't connected to the internet.

Now the claims. On the tenth, a group calling itself "2027 Dataleaks" said it held more than eighteen thousand client IDs and about two thousand donor IDs — with partner names, pregnancy results, genetic and family links, even surrogacy counselling notes. Those numbers are the attackers' claims. Monash IVF hasn't confirmed them, and its statements don't mention donors.

The group set a deadline: nine a.m. Sunday in Australia. That's five p.m. Saturday on the US East Coast.

On the eleventh, the company won an interim injunction from the Supreme Court of New South Wales. It warns that anyone who knows of the order and spreads the data could risk contempt of court.

Then the deadline passed. On the thirteenth, Australian time, Monash IVF said it had become one of several Australian organisations whose stolen data has been published online. Its chief executive called that "deeply disturbing." Exactly what was published — and how many people are affected — hadn't been confirmed when we recorded this.

And Monash wasn't alone. The same group listed twenty-three victims, mostly Australian, including aged-care providers and a mental-health charity that says it's investigating the claims.

So what's the hidden risk?

First: a fertility record is a family record. Donor and genetic links can reveal relationships that were meant to stay private. And unlike a credit card, you can't cancel your family tree and get a new one.

Second: people are the attack surface. One convincing conversation can undo good software. We saw the same thing with Boston Scientific in Episode twenty-five.

Third: a court order has limits. It makes spreading the data risky in Australia. It can't switch off a criminal website.

So what can you do? If you're a Monash IVF patient or donor, use only the official helpline or email on the company's statement page. Treat any unexpected call or message that mentions your treatment as a possible scam. Don't go looking for leaked files. Never pay or reply to an extortion message. And wherever you're treated, it's fair to ask your clinic: are donor and partner records kept separately — and how long do you keep enquiry-form and audit data?

The bigger picture? Over the next five to ten years, more families will be built with donors, surrogates, and genetic testing — and more of it will live in databases. Expect regulators to treat this data as a special category. And expect the patient's question to change, from "was my record stolen?" to "whose story was in my record — and who will tell them?"

Our Privacy Rating: High.

## This Week's Signals

**Signal two. A Bluetooth PIN that never changes.**

On the eighth, the US cybersecurity agency CISA published an advisory for CEFALY Connected — an over-the-counter forehead device for migraine that pairs with a phone app. Each device has its own six-digit Bluetooth PIN. The problem: that PIN never changes between pairings. CISA says someone nearby could, under certain conditions, interfere with the connection between the device and the app.

Two important points. CISA says there's no known public exploitation. And this is about the connection — not a report that anyone's migraine data was stolen. The company started a field action in November and is offering free replacements. If you own one, request it. Don't stop a treatment that's helping you without talking to your clinician.

**Signal three. A flight recorder for medical AI.**

Also on the eighth, a Harvard-led team spanning fifty-four institutions published a proposal and pilot in Nature called MedLog — a free, open way to record what a medical AI actually does once it's switched on in a hospital.

And the logs found things nobody expected. In Vietnam, a tetanus tool sent so many alerts that clinicians tuned them out. In a Swiss intensive-care unit, an early-warning tool gave fewer warnings the longer it had been since a blood test — even as patients got sicker. In New York, an appointment model got worse in bad weather.

There's no evidence yet that logging improves patient outcomes. And here's our privacy question: a log of every AI interaction is itself sensitive health data. The announcement doesn't say how those logs are protected. That's worth asking.

**Signal four. More right — and more sure when wrong.**

On the ninth, Nature Medicine published a randomised trial on past cases. Seventy-six doctors in China each worked through rare-disease cases. With internet search, they got the right diagnosis about twenty-eight percent of the time. With a reasoning AI called RaDaR, about forty-nine percent. A big jump.

But there's a catch. In an exploratory analysis, about two in three of the AI group's wrong answers came with high confidence. In the search group, it was about one in four.

These were doctors answering paper cases — not patients, and not outcomes. RaDaR isn't described as approved or in use. If a clinician mentions using AI, it's fair to ask: how sure is it, and what else are we considering?

**Signal five. Test code left in a breathing machine.**

On the seventh, the FDA posted a public notice about a recall it classifies as the most serious type, for the Luna G3 APAP sleep-apnea machine. One firmware version contained leftover debug code — test code — that can make the machine show "Error" and shut down when pressure, breathing rate, and airflow are all high at once.

The company first announced the recall in September. It updated more than twenty thousand US devices back in 2024, but up to one hundred ninety-six can't be confirmed. No serious injuries or deaths had been reported as of October. The FDA says keep using your device as prescribed, check your serial number on the maker's website, and contact your equipment provider. This affects only this model and firmware — and it's a software fault, not hacking.

## Global Watch

Global Watch takes us to the UK. On the eleventh, the medicines regulator, the MHRA, opened a consultation on draft guidance for AI and software devices that change after approval. A manufacturer could agree a plan in advance for what may change, and how it's checked. It's a draft, it covers Great Britain, and nothing changes for patients yet. Patients can respond until the twelfth of February. Put it next to MedLog, and you get the same question from both sides: when an AI tool changes, who checks?

## Privacy Radar

Time for the Privacy Radar.

Monash IVF: High. Use official channels only, ignore and report extortion or scam messages, and don't seek out leaked files.

CEFALY Connected: Medium. Request the free replacement and keep the app updated.

MedLog: Medium. Ask whether AI tools in your care are monitored — and how those logs are protected.

RaDaR: Low. If AI is used in your care, ask how confident the result is.

Luna G3: Low. Check your serial number, keep using your therapy, and call your provider.

## Closing

This week's thread is the code nobody checked. An audit file a caller could reach. A PIN that never changes. Test code left in a machine you sleep with. An AI that's sure when it shouldn't be. None of it is visible from the outside — which is exactly why it's worth asking about.

That's LifeeCode: privacy-first, evidence-based health technology. If this was useful, follow the show and share it with someone who'd want to know what's inside their health tech. I'm Deveendra Murmu. See you next week.

---

### Audio source note (for production — not read aloud)

All facts, figures, and dates come from `website_brief_episode27.md`, which holds the numbered citations. Primary sources: Monash IVF statement page (updates 3–13 Dec 2026); CISA bulletin and advisory ICSA-26-342-01 (via mirror); FDA Luna G3 notice (7 Dec) and company announcement (7 Sep); MHRA consultation (11 Dec). MedLog rests on the Harvard release; RaDaR on a ScienceBlog summary of the paper. Keep: "the attackers claim" for 18,395 / 2,076 (said as "more than eighteen thousand" / "about two thousand"); donor data unconfirmed; "published online" is the company's word — do not add what was published or how many people. "About twenty-eight / forty-nine percent" = 28.0% / 49.4%; "two in three" = 65.9%, "one in four" = 27.1%. If Monash IVF issues a newer statement before recording, update the "Then the deadline passed" paragraph to match.
