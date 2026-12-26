# Research Log — Eval 3 (Phase 3): "is creatine actually safe long term? my gym buddy says it wrecks your kidneys"

Date of run: 2026-12-26

## Reference modules read (per skill routing table, section 3)
1. `/home/z/my-project/skills/deep-research/SKILL.md` — full skill, read completely first.
2. `references/strategy-health-science.md` — loaded (route: health/supplement question; this module's example is literally this question).
3. `references/answer-contract.md` — loaded (required for the answer structure).

## Requirements / sub-question plan (before searching)
- Ask: long-term safety of creatine, specifically the kidney-damage claim.
- Sub-questions:
  1. What do position stands / systematic reviews / meta-analyses say about long-term creatine safety?
  2. Direct kidney-function evidence (GFR, cystatin C, urea) vs. proxy markers (creatinine)?
  3. Origin of the "wrecks kidneys" belief (case reports, rat study)?
  4. Which populations genuinely need caution?
  5. What do real users / clinicians report (community + dissent)?

## Search queries executed (in order)
| # | Round | Query | Tool | Result |
|---|---|---|---|---|
| 1 | 1 (broad) | `creatine long term safety systematic review` | z-ai web_search | 10 hits (ISSN stand, meta-analyses, reviews) |
| 2 | 1 (broad) | `creatine supplementation kidney function healthy adults review PubMed` | z-ai web_search | 10 hits (Naeini 2025, Longobardi, Mayo, etc.) |
| 3 | 1 (broad) | `ISSN position stand creatine safety efficacy exercise sport medicine` | z-ai web_search | 10 hits (2017 + 2025 stand copies) |
| 4 | 2 (gaps: community) | `site:reddit.com creatine kidney damage creatinine bloodwork doctor` | z-ai web_search | 10 hits (relevant threads found; later blocked from opening) |
| 5 | 2 (gaps: myth origin) | `creatine kidney damage myth origin case report creatinine artifact` | z-ai web_search | 10 hits (Williamson 2014, MJA artifact case, kidney-news) |
| 6 | 3 (counter-evidence) | `creatine supplementation adverse kidney injury case report evidence harm creatinine cystatin C` | z-ai web_search | 10 hits (Filler 2025 AKI case — genuine counter-evidence) |
| 7 | 3 (verify) | `creatine randomized trial long term 12 months cystatin C kidney function athletes` | z-ai web_search | 10 hits (Gualano 2008 cystatin C RCT, Tsiaras details) |

Total queries executed: **7** (3 rounds; minimum 3 rounds / 6 queries per skill met).

## Pages actually opened, and what was extracted

### Successful retrievals (10)
| # | URL | Method | Extracted |
|---|---|---|---|
| 1 | https://thegpni.com/articles/show/23/International-Society-of-Sports-Nutrition-position-stand-safety-and-efficacy-of-creatine-supplementation-in-exercise-sport-and-medicine | curl (full HTML, 1.1 MB) | Full text of the **2025 ISSN position stand** (Kreider et al., JISSN). Key claims: short/long-term up to 30 g/day for 5 years safe and well tolerated in healthy people and clinical populations (infants to elderly); no literature support that creatine promotes renal dysfunction; myth origin = a few case studies of high creatinine + a rat renal-cystic-disease study at ~140 g/day-equivalent; 21-month football-player study with no renal marker differences. |
| 2 | https://doi.org/10.1186/s12882-025-04558-6 (Naeini EK et al. 2025, BMC Nephrology; abstract via Europe PMC REST API `search?query=DOI:...&resultType=core`) | curl + API | Meta-analysis: modest, transient serum creatinine increase (mainly ≤1-week subgroup); no significant GFR change; creatine "likely safe for kidney function" in healthy individuals; creatinine rise attributed to metabolic turnover, not renal impairment. |
| 3 | https://doi.org/10.1053/j.jrn.2026.04.010 (Tsiaras A et al. 2026, J Renal Nutr; abstract via Europe PMC REST API) | curl + API | 19 RCTs: creatinine +0.13 mg/dL; no difference in urea or eGFR; no subgroup differences <1 vs >1 month; authors call for RCTs >1 year. |
| 4 | https://doi.org/10.3389/fnut.2025.1682746 (Longobardi I et al. 2025, Front Nutr; abstract via Europe PMC REST API, query `PMCID:PMC12702719`) | curl + API | Safety review: no adverse renal effects in healthy individuals; caution advised for pre-existing kidney conditions and pregnancy (evidence lacking). |
| 5 | https://doi.org/10.1136/bcr-2014-204754 (Williamson L et al. 2014, BMJ Case Reports; abstract via Europe PMC REST API) | curl + API | Case report: creatine ethyl ester raised serum creatinine mimicking advanced renal failure with no true kidney pathology ("pseudo renal failure"); reversed on discontinuation. |
| 6 | https://doi.org/10.1007/s00467-025-06784-4 (Filler G et al. 2025, Pediatr Nephrol; abstract via Europe PMC REST API `EXT_ID:40304760`) | curl + API | **Counter-evidence:** 17-year-old, AKI with cast nephropathy after 6-day high-dose loading; cystatin C rose in parallel; biopsy-confirmed; highlights risk of high-dose loading in adolescents. |
| 7 | https://medlineplus.gov/druginfo/natural/873.html | curl (full HTML) | MedlinePlus (NIH): kidney disease caution — "Creatine might make kidney disease worse in people who already have kidney disease… speak with a healthcare professional before using." Also bipolar-disorder caution, child dosing. |
| 8 | https://www.uclahealth.org/news/article/why-everyones-talking-about-creatine | curl (full HTML) | UCLA Health (2025-10-22): long-term creatine use does not harm kidney function in healthy adults; kidney-disease patients / kidney-affecting meds should consult physician first. |
| 9 | https://www.scripps.org/news_items/8225-is-creatine-safe-for-your-kidneys | curl (full HTML) | Scripps Health (Sep 2026), Dr. Solhjou: no strong evidence moderate use harms healthy kidneys; studies often small/short-term; generally not recommended for CKD; list of who should talk to a doctor first. |
| 10 | https://hn.algolia.com/api/v1/search?query=creatine%20kidney&tags=comment | curl + API (community source) | HN comments: creatinine unreliable "all else equal" while supplementing; cystatin C recommended as cleaner test; one comment links the BMC Nephrology meta-analysis PDF. |

### Failed attempts (with fallbacks taken)
| URL | Method | Block | Fallback |
|---|---|---|---|
| https://pmc.ncbi.nlm.nih.gov/articles/PMC12590749/ | curl | reCAPTCHA interstitial | Same paper's abstract via Europe PMC REST API (success, #2 above) |
| https://pubmed.ncbi.nlm.nih.gov/41199218/ | curl + agent-browser | browser-check / 403 | Europe PMC REST API (success) |
| https://link.springer.com/article/10.1186/s12970-017-0173-z | curl | HTTP 503 | Opened 2025 position stand full text at GPNi mirror instead (success) |
| https://europepmc.org/article/MED/41199218 | curl + agent-browser | Cloudflare challenge | Europe PMC REST API (success) |
| https://www.mayoclinic.org/drugs-supplements-creatine/art-20347591 | curl | Akamai 403 | Substituted MedlinePlus + UCLA Health + Scripps (success) |
| https://ods.od.nih.gov/factsheets/Creatine-HealthProfessional/ | curl | Cloudflare | Substituted MedlinePlus (NIH) (success) |
| https://old.reddit.com/r/fitness40plus/comments/1meq6nj/... (.json) and www.reddit.com + old.reddit r/Supplements thread | curl + agent-browser | "Blocked by network security" (datacenter block) | Community slot filled via Hacker News comments via Algolia API (success); reddit content noted as snippet-only in the answer |
| `z-ai function -n web_fetch` | — | "Unknown function: web_fetch" (does not exist in this environment) | curl + agent-browser used instead |

Per the skill's tool-fallback chain, every failed fetch was followed by at least one distinct alternative method before concluding anything; no "not findable" conclusion was needed.

## Verification notes
- Load-bearing claim "safe long-term in healthy people": 2+ independent sources not tracing to the same origin — ISSN position stand [GPNi], Naeini meta-analysis [BMC Nephrol], Tsiaras meta-analysis [J Renal Nutr], MedlinePlus (NIH).
- Load-bearing claim "creatinine rise is an artifact, not damage": Naeini (GFR unchanged) + Tsiaras (eGFR/urea unchanged) + Williamson 2014 (mechanism case) + HN community.
- Counter-evidence (Filler 2025 AKI case; calls for >1-year RCTs) reported, not buried.
- Conflicts: none between meta-analyses; dissent is at the margins (high-dose loading, adolescents, CKD patients) — reported both sides per skill.

## Deviations from the skill
1. **No WebFetch tool available** in this environment (task instructions mentioned one; the tool is not installed). Followed the skill's tool fallback chain: curl with browser UA → agent-browser (headless Chromium) → alternative hosts and public APIs (Europe PMC REST, HN Algolia). All citations come from content actually retrieved this run.
2. **Reddit could not be opened** (network-security block for both curl and headless browser, 2+ distinct attempts each). Community requirement filled with Hacker News comments on the same myth; Reddit thread content disclosed as snippet-only in the answer's Community & dissent slot.
3. Abstracts for PubMed-indexed papers were retrieved via the Europe PMC REST API rather than a rendered article page — same underlying records (title, journal, year, DOI, full abstract text), and cited by DOI.

## Totals
- Search queries executed: **7**
- Pages/records successfully opened: **10** (4 full HTML pages + 5 Europe PMC abstract records + 1 HN community API search)
- Failed fetch attempts (fallback used): 9
- Cited sources: 10
