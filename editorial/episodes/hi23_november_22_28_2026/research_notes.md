# LifeeCode Hindi — Episode 23 Research Notes

**Coverage window:** Sunday 22 November – Saturday 28 November 2026 (America/New_York)
**Prepared:** Sunday 29 November 2026 (Run A — Research) · Branch `weekly/2026-11-29`
**Planned release:** Tuesday 1 December 2026, 8:00 AM IST (Run B builds the package)
**Status:** Research only. Nothing published.

**Numbering note:** Hindi 21 (`weekly/2026-11-15`) and Hindi 22 (`weekly/2026-11-22`) are on unmerged branches, so this is Hindi Episode 23. The creator should confirm.

---

## 1. Topic

**Working title (Devanagari + Roman):**
**ABHA का OTP माँगा गया — दें या न दें?** — health ID, consent और OTP scam से बचने का आसान तरीका
*ABHA ka OTP maanga gaya — dein ya na dein?*

**One-line angle:** This week two Indian reports showed the same friction from opposite sides. In Pune, blood centres say donors are hesitating to register on e-RaktKosh because it now needs ABHA linking — and donors are wary of sharing OTPs amid OTP scams. In Uttar Pradesh, a state review found only about 5% of community health officers were creating ABHA IDs and linking records during eSanjeevani teleconsultations. India has issued around 99 crore ABHA IDs, yet trust at the moment of "OTP बताइए" is shaky. The episode helps listeners understand what an ABHA OTP is for, who may legitimately ask for it, and a simple rule for when to share and when to stop.

**Link to this week's English research:** thematically adjacent to English Episode 25's deep dive (phone-based social engineering — "vishing" — in the Boston Scientific breach). Run B may use one line: "दुनिया की बड़ी medical company भी एक phone call से धोखा खा गई" — attributed to the company's own notice (see `../en25_november_22_28_2026/research_and_duplicate_screen.md` §6, S1).

## 2. Why it fits (Hindi skill Steps 1–2)

| Test | Assessment |
|---|---|
| **Familiarity** | Very high. OTPs are part of daily Indian life (UPI, Aadhaar, deliveries); hospital and clinic registration desks and apps increasingly ask for ABHA; OTP-fraud warnings are familiar to every family WhatsApp group. |
| **Interpretation need** | High. Most people do not know what an ABHA OTP authorises (creating an ID? linking a record? sharing records with a facility?) or how that differs from a bank OTP. |
| **Audio suitability** | Strong. A conversation: one host's mother is asked for an ABHA OTP at a blood-donation camp / hospital counter; the other walks through "कौन माँग रहा है, कहाँ, किस लिए" — a three-question rule. No screens needed. |
| **Non-repetition** | Known Hindi titles: Ep 1 (smartwatch sleep score), Ep 2 (signal vs noise), briefs 8/9/11 (wearables as clinical tools), Ep 20 (smartwatch and high BP), Ep 21 (DPDP consent manager and health data), Ep 22 (asking AI before the doctor). **Adjacent to Ep 21** (consent) — Run B must keep the focus practical (OTP moment, scams, ABHA use) and not re-explain the DPDP law; a one-line callback is fine. **Limitation:** Hindi 11–19 titles are not in the repository; the creator should confirm no recent ABHA episode. |

## 3. India context (verified this run)

**Pune — ABHA requirement on e-RaktKosh slowing donor registration (reported 23–24 Nov 2026)** [H1]
- The Centre requires blood donors' ABHA to be linked with e-RaktKosh (C-DAC's blood-bank information system).
- In August the Drugs Technical Advisory Board recommended compulsory e-RaktKosh registration; CDSCO then asked blood centres to integrate.
- Maharashtra has 422 blood centres, about 55 in Pune.
- Dr Dileep Wani (ISBTI Maharashtra) said donors are wary of sharing OTPs amid OTP scams.
- **Source status:** Elets eHealth report (opened), citing an Indian Express report of 23 Nov that was not found/opened. Say "रिपोर्ट्स के मुताबिक".

**Uttar Pradesh — ABHA linking during eSanjeevani teleconsults (reported 28 Nov 2026)** [H2]
- A state review of eSanjeevani data for 1–20 November found "5%" of community health officers (CHOs) creating ABHA IDs and linking records.
- CHOs who do not improve within a month face cuts to performance incentives; those with zero links must explain; disciplinary action possible. Directions attributed to NHM UP Mission Director Dr Pinky Jowel.
- eSanjeevani has passed 50 crore teleconsultations nationally (per the same report).
- **Source status:** Elets eHealth (opened); ETV Bharat original not found. Attribute.

**National scale (context, outside window)** [H3]
- On 21 Nov 2026 the Union Health Secretary cited "around 99 crore ABHA IDs" and "about 100 crore health records linked" (ThePrint/PTI, opened by the research pass). Use as "सरकार के मुताबिक करीब 99 करोड़ ABHA IDs".

**Global hook (optional)** [H4]
- Boston Scientific's own notice says attackers used "social engineering (vishing)" — tricking people by phone into giving log-in credentials — to download data in May 2026. Use only to illustrate that phone tricks work on anyone.

**Listener scenarios (prompts for Run B, not facts)**
- A blood-donation camp volunteer asks for "ABHA OTP" to register you.
- A hospital counter or diagnostic lab asks you to scan a QR / give an OTP to link your report.
- An unknown caller says "आपका ABHA card update करना है, OTP बताइए".
- A parent's phone gets an OTP and they do not know what it was for.
- An ASHA/CHO at the Ayushman Arogya Mandir creates an ID during a teleconsult.

## 4. What Run B must verify before scripting (gaps — do not invent)

1. **What an ABHA OTP actually authorises** (ID creation via Aadhaar/mobile OTP; linking records; consent to share records with a facility) — verify on the official ABDM/NHA pages (abdm.gov.in, abha.abdm.gov.in) or the ABHA app's help pages. This run did not open them.
2. **Whether ABHA is mandatory** for blood donation or treatment — the reports say the Centre "requires" linking for e-RaktKosh; do not generalise to all care. If unverified, say "कुछ जगहों पर माँगा जा रहा है".
3. **Official fraud guidance** — use only a verified government source (e.g., NHA, CERT-In, cybercrime.gov.in / helpline 1930) for any "report it here" line.
4. **ABHA app move to Aarogya Setu** — mentioned by the research pass (from 31 Oct) but not verified; omit unless confirmed.

## 5. Safe framing for the script

- Core rule (editorial, not a sourced claim): **"OTP उसी को, जो आपके सामने है, आपकी इच्छा से, आपके काम के लिए — phone पर किसी अनजान को कभी नहीं।"**
- Do not say ABHA is unsafe or that the system was breached — no breach is reported. The point is trust and scam-awareness.
- Present the UP figure as a state-review finding about health-worker linking, not proof that ABHA "fails".
- Educational only; no individual medical advice. Fixed disclaimer per `references/disclaimer_standard.md`.

## 6. Sources

| ID | Source | Date | Claim(s) | Opened? |
|---|---|---|---|---|
| H1 | Elets eHealth — ABHA–e-RaktKosh blood donors (Pune) — https://ehealth.eletsonline.com/2026/11/abha-eraktkosh-blood-donors/ | 24 Nov 2026 | Pune donor hesitancy; DTAB/CDSCO; 422/55 centres; OTP wariness | Yes (secondary) |
| H2 | Elets eHealth — UP CHO ABHA incentive cut — https://ehealth.eletsonline.com/2026/11/up-abha-cho-incentive-cut/ | 28 Nov 2026 | 5% CHOs linking; incentive cuts; 50 crore eSanjeevani | Yes (secondary) |
| H3 | ThePrint/PTI — Health Secretary on ABHA scale (21 Nov 2026) | 21 Nov 2026 | ~99 crore ABHA IDs; ~100 crore records linked | Yes (by research pass; URL to be re-located by Run B) |
| H4 | Boston Scientific — Data incident — https://www.bostonscientific.com/en-US/data-incident.html | May 2026 incident | Vishing example | Yes |
| — | Indian Express (Pune), ETV Bharat (UP) originals | 23 / 28 Nov | Originals | Not found |

**Limits:** both in-window India facts come from one specialist trade outlet (Elets eHealth) summarising other reports; no PIB/NHA release was found for either. Alternates considered: TANUH AI oral-cancer screening in nine states (27 Nov; ANI-based, no accuracy data) and AI "fake doctor" ads (Korea ban 27 Nov; no Indian primary source gathered). If Run B cannot verify the ABHA OTP mechanics in §4, switch to the TANUH alternate rather than guess.
