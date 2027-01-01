# LifeeCode Hindi — Episode 23 · Verification Log

**Run:** B (Hindi package), Sunday 29 November 2026 · Branch `weekly/2026-11-29`
**Coverage window:** Sunday 22 – Saturday 28 November 2026 (America/New_York)

All sources below were re-opened in this run (29 Nov 2026) unless marked otherwise. Several pages were read through a fetch tool that caps quotations, so quotes are short.

## Claims used in the script

| # | Claim as used | Source | Status |
|---|---|---|---|
| 1 | ~99 crore ABHA IDs created; ~100 crore health records linked (Union Health Secretary, 21 Nov 2026) | [H3] ThePrint/PTI; corroborated by Elets eHealth NCG VISHWAS report (24 Nov) | Verified — quote: "With around 99 crore ABHA IDs created and about 100 crore health records linked" |
| 2 | Pune: donors asked to link ABHA with e-RaktKosh; DTAB in August recommended compulsory donor registration on e-RaktKosh for licensed blood centres; CDSCO asked centres to integrate | [H1] | Verified (secondary; Elets citing Indian Express 23 Nov). Elets: integration "makes an ABHA ID a practical requirement" |
| 3 | DTAB recommended amending Drugs Rules, 1945 to authenticate donors via ABHA/ABDM ID or Aadhaar-linked OTP | [H5] | Verified — recommendation, not a notified rule. DTAB minutes PDF (94th meeting, 27 Aug 2026) not opened |
| 4 | Maharashtra 422 blood centres, ~55 in Pune | [H1] | Verified |
| 5 | Dr Dileep Wani, President, ISBTI Maharashtra: many donors wary of sharing the OTP because of rising OTP scams | [H1] | Verified |
| 6 | Report does not say whether donors without ABHA are turned away | [H1] | Verified (absence) — script says so |
| 7 | UP: review of eSanjeevani data 1–20 Nov 2026; only ~5% of CHOs creating ABHA IDs and linking to EHRs | [H2] | Verified (secondary; Elets citing ETV Bharat 28 Nov) |
| 8 | CHOs not improving within one month may face cut in performance-based incentive; directions by NHM UP Mission Director Dr Pinky Jowel | [H2] | Verified |
| 9 | ABHA can be created with Aadhaar or other KYC documents (DL, PAN); authentication includes Aadhaar biometric or OTP to linked mobile | [H6] §2, §4.2 | Verified — guideline dated 24 Oct 2022; may be dated |
| 10 | Scan and Share: patient scans facility QR with ABHA app to share name, age, gender, ABHA number for registration; no OTP in the manual; user taps "share" | [H7], [H8] | Verified |
| 11 | Facilities (HIUs) need patient consent via the consent manager; app lets user control who, what and how long; consent can be revoked | [H6] §3.1, §3.2; [H7] | Verified |
| 12 | Records shared only after validating patient's consent | [H6] §4.1 | Verified |
| 13 | ABHA creation "completely voluntary"; HIPs will not force patients; continue normal registration and care if patient declines | [H6] §4.1, §4.2 | Verified — 2022 guideline; does not cover the new blood-donation rule |
| 14 | National Cybercrime Helpline 1930; portal cybercrime.gov.in | [H10] | Verified (DFS page). Note: DFS frames it around financial cyber fraud |
| 15 | No ABHA breach reported in these stories | [H1], [H2] | Verified (absence) |

## Not used / not verified

- [H4] Boston Scientific data-incident page ("vishing" example): **could not be opened this run** (fetch permission not answered). The optional global hook was dropped.
- ABHA app move to Aarogya Setu (from research notes): not verified — omitted.
- Who sends the ABHA creation OTP (UIDAI vs NHA): not stated in the opened documents — script avoids naming the sender.
- Official "never share your OTP" guidance from NHA: not found in opened documents — the three-question rule is presented as LifeeCode's editorial advice.
- [H9] PIB backgrounder (6 Jul 2026: "over 104 crore health records linked to over 93 crore ABHA accounts") was opened but not used; the script uses the newer 21 Nov figure.

## Sources

| ID | Source | URL | Date |
|---|---|---|---|
| H1 | Elets eHealth — ABHA Mandate on e-RaktKosh Slows Blood Donor Registration in Pune | https://ehealth.eletsonline.com/2026/11/abha-eraktkosh-blood-donors/ | 24 Nov 2026 |
| H2 | Elets eHealth — UP ABHA Push: Only 5% of CHOs Linking Records, Incentives at Risk | https://ehealth.eletsonline.com/2026/11/up-abha-cho-incentive-cut/ | 28 Nov 2026 |
| H3 | ThePrint/PTI — India should leverage digital infrastructure for sharing of health records… | https://theprint.in/india/india-should-leverage-digital-infrastructure-for-sharing-of-health-records-cancer-screening-data-official/3105370/ | 21 Nov 2026 |
| H3b | Elets eHealth — NCG VISHWAS launch (corroboration) | https://ehealth.eletsonline.com/2026/11/ncg-vishwas-abha-cancer-records/ | 24 Nov 2026 |
| H4 | Boston Scientific — Data incident (not re-opened) | https://www.bostonscientific.com/en-US/data-incident.html | — |
| H5 | Arogya Legal — Blood donor authentication, e-RaktKosh registration proposed as amendments to Drugs Rules, 1945 | https://www.arogyalegal.com/news/blood-donor-authentication-e-raktkosh-registration-proposed-as-an-amendments-to | 24 Sep 2026 |
| H6 | NHA/ABDM — Guidelines for HIPs and HIUs | https://abdm.gov.in:8081/uploads/HIP_HIU_Guidelines_f85df336ec.pdf | 24 Oct 2022 |
| H7 | ABDM — ABHA App overview | https://abdm.gov.in:8081/uploads/ABHA_App_8413f7c295.pdf | undated |
| H8 | ABDM — Scan and Share Onboarding Manual | https://abdm.gov.in/strapicms/uploads/ABDM_Scan_and_Share_Onboarding_Manual_18_01_2023_1_0600fe7747.pdf | 18 Jan 2023 |
| H9 | PIB backgrounder on ABDM (not used) | https://static.pib.gov.in/WriteReadData/specificdocs/documents/2026/jul/doc202676912801.pdf | 6 Jul 2026 |
| H10 | Department of Financial Services — cyber fraud reporting | https://financialservices.gov.in/beta/page/csft | accessed 29 Nov 2026 |

## Limits

- Both in-window India stories (Pune, UP) rest on one specialist trade outlet (Elets eHealth) summarising Indian Express and ETV Bharat; the originals were not opened. The script attributes them ("reports के मुताबिक").
- The official ABHA guidance opened is from 2022–2023 and may not reflect every current app flow.
