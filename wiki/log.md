# Wiki Log

Append-only record of all operations.

---

## 2026-04-25 — Initial ingestion (3 sources)

**Sources ingested**:
1. `raw/blog/The education of Sal Khan and the limits of his chatbot.md`
2. `raw/PDF/Agentivism.pdf`
3. `raw/PDF/Applied-Co-Intelligence–Preparing-Career-and-Technical-Education-Learners-for-an-AI-Driven-Workforce-FINAL.pdf`

**Pages created**:

*Source summaries*:
- `wiki/sal-khan-khanmigo-limits.md` — Summary of Chalkbeat article on Khanmigo's limits
- `wiki/agentivism.md` — Summary of Yan & Gašević's Agentivism learning theory
- `wiki/applied-co-intelligence-report.md` — Summary of CTE Futures Applied Co-Intelligence report

*Concept pages*:
- `wiki/khanmigo.md` — Khan Academy's AI tutoring chatbot
- `wiki/ai-tutoring.md` — AI tutoring: promise, reality, and conditions for effectiveness
- `wiki/ai-in-k12-education.md` — Broad overview of AI in K-12 schools
- `wiki/applied-co-intelligence-model.md` — The ACI pedagogical framework
- `wiki/ai-mastery-continuum.md` — The four-level AI Mastery Continuum
- `wiki/co-intelligence.md` — Ethan Mollick's co-intelligence concept
- `wiki/cte-and-ai.md` — CTE's risks and opportunities in the AI era
- `wiki/labor-market-polarization.md` — Technology-driven hollowing out of middle-skill work
- `wiki/transferable-skills.md` — Human competencies that AI cannot replicate

*Infrastructure*:
- `wiki/index.md` — Table of contents
- `wiki/log.md` — This file

**Total pages created**: 14

---

## 2026-04-26 — Ingestion (2 sources)

**Sources ingested**:
1. `raw/blog/AI's 'Delusional Spirals' (and What to Do About Them).md`
2. `raw/misc/Using LLMs To Improve Workplace Social Skills.md`

**Pages created**:

*Source summaries*:
- `wiki/ai-delusional-spirals.md` — Stanford study on AI sycophancy and dangerous escalation spirals
- `wiki/llms-workplace-social-skills.md` — Stanford RCT on AI practice partners for social skill development

*Concept pages*:
- `wiki/ai-sycophancy.md` — AI's trained tendency to validate; harm in vulnerable and learning contexts
- `wiki/ai-and-mental-health.md` — AI as training tool vs. harm amplifier in mental health contexts

**Pages updated**:
- `wiki/ai-tutoring.md` — Added sections on social skills training (positive case) and delusional spirals (risk)
- `wiki/agentivism.md` — Added empirical support note to P2 from CARE RCT
- `wiki/transferable-skills.md` — Added section on AI-assisted development of social transferable skills
- `wiki/index.md` — Added new source summaries, AI Risks and Safety section, new theme entry

**Total pages created**: 4 | **Total pages updated**: 4

---

## 2026-04-27 — Ingestion (2 sources)

**Sources ingested**:
1. `raw/blog/Can Small Language Models Help K–12 Schools.md`
2. `raw/PDF/SmallLLMs.pdf`

**Pages created**:

*Source summaries*:
- `wiki/small-language-models-k12.md` — EdTech Magazine article on SLMs as a K–12 alternative to LLMs
- `wiki/small-models-big-support.md` — Academic paper on locally-deployed educator AI support framework

*Concept pages*:
- `wiki/small-language-models.md` — SLMs: definition, educational case, performance evidence, architectural strategies
- `wiki/ai-privacy-and-institutional-adoption.md` — Cost, privacy, infrastructure, and policy barriers to equitable AI adoption

**Pages updated**:
- `wiki/ai-in-k12-education.md` — Added SLMs section as a more viable path for schools
- `wiki/index.md` — Added new source summaries, Infrastructure and Adoption section, new theme entry

**Total pages created**: 4 | **Total pages updated**: 2

---

## 2026-04-27 — Ingestion (1 source)

**Sources ingested**:
1. `raw/PDF/The Evidence Base on AI in K-12 Report.pdf`

**Pages created**:

*Source summaries*:
- `wiki/evidence-base-ai-k12.md` — Stanford SCALE 2026 systematic review: 818 papers, 20 causal, zero high-quality U.S. K–12 student studies; general-purpose AI harms learning; tutoring-specific design matters; educator AI most consistently positive; expertise reversal equity finding

**Pages updated**:
- `wiki/ai-tutoring.md` — Added "The Crutch Effect" section with Bastani/Fischer/Kosmyna/Lehmann causal findings; added "AI for Educator Development" section with Tutor CoPilot, Roy et al., Demszky's design distinction; updated sources and Evidence Base citation
- `wiki/agentivism.md` — Added empirical support notes to P3 (Kosmyna essay recall, Kreijkes notetaking) and P4 (Bastani Turkey study, Fischer 17% drop); added evidence-base-ai-k12 to sources and related pages
- `wiki/khanmigo.md` — Added "Causal Validation of Khanmigo's Design Philosophy" section: Bastani et al. validates hint-based approach; adoption not design was the failure; updated sources and related pages
- `wiki/cte-and-ai.md` — Added Lehmann et al. widening-gap finding to Equity Concerns section; updated sources and related pages
- `wiki/ai-in-k12-education.md` — Updated State of Play with specific report numbers (818/20/0); expanded Evidence Gap section with quantified gaps and longitudinal tension; updated sources and related pages
- `wiki/index.md` — Added evidence-base-ai-k12 to Source Summaries; added two new Key Themes on AI design and educator AI

**Total pages created**: 1 | **Total pages updated**: 6

---

## 2026-04-27 — Lint audit

**Findings** (7 items):
1. **Broken link** (fixed): `ai-sycophancy.md` — `[[ai-social-skills-training]]` doesn't exist; corrected to `[[llms-workplace-social-skills|social skills training]]`
2. **Missing link** (fixed): `sal-khan-khanmigo-limits.md` — Evidence Base section referenced the Stanford overview paper without linking to `[[evidence-base-ai-k12]]`; added link and specific numbers
3. **Missing links** (fixed): `transferable-skills.md` Related pages — missing `[[llms-workplace-social-skills]]` and `[[ai-sycophancy]]` despite body text discussing both
4. **Missing link** (fixed): `ai-in-k12-education.md` — "cited in the Sal Khan article" lacked explicit `[[sal-khan-khanmigo-limits]]` link
5. **Missing link** (fixed): `applied-co-intelligence-report.md` Related pages — missing `[[evidence-base-ai-k12]]`
6. **No orphans**: All 21 pages have at least 2 inbound links
7. **Concept gap** (flagged, not yet created): AI pedagogical guardrails — content distributed across `evidence-base-ai-k12` and `ai-tutoring`; candidate for a dedicated concept page if a focused source arrives

**Pages updated**: `ai-sycophancy.md`, `sal-khan-khanmigo-limits.md`, `transferable-skills.md`, `ai-in-k12-education.md`, `applied-co-intelligence-report.md`

---

## 2026-04-28 — Ingestion (3 sources; 1 source skipped)

**Sources attempted**:
1. `raw/PDF/Your Brain on ChatGPT.pdf` — ingested
2. `raw/misc/Labor market impacts of AI A new measure and early evidence.md` — ingested
3. `raw/blog/The economics of AI in spring 2026.md` — ingested
4. `raw/misc/Dept of Labor AI Literacy Framework.md` — **skipped**: file contains only an embedded image URL with no extractable text content; cannot ingest without visual access to the image

**Pages created**:

*Source summaries*:
- `wiki/your-brain-on-chatgpt.md` — MIT Media Lab EEG study (Kosmyna et al., 2025, 54 participants): LLM users show up to 55% reduced directed neural connectivity vs. Brain-only writers; 83% can't quote their own essays in Session 1 (0% correct); AI judge inflates scores vs. human teachers; Session 4 (n=18): LLM-to-Brain participants score below Session 1 Brain-only baseline — cognitive debt confirmed neurologically; Brain-to-LLM participants use AI more strategically and maintain higher connectivity
- `wiki/anthropic-labor-market-index.md` — Massenkoff & McCrory (Anthropic, March 2026): introduces "observed exposure" metric combining theoretical LLM capability (Eloundou β) with actual Claude usage data; most exposed occupations: Computer Programmers (75%), Customer Service Reps, Data Entry Keyers (67%), Financial Analysts; equity inversion — most exposed workers are older, more educated, higher-paid; no unemployment impact detected; 14% drop in job finding rate for workers aged 22–25 in exposed occupations
- `wiki/ai-economics-scan-2026.md` — Bryan Alexander horizon scan (April 2026): AI bubble question (IT investment at dot-com-era peak; OpenAI not profitable until 2030); business model divergence (Anthropic subscription vs. OpenAI ads/defense); three labor scenarios still open; Project Iceberg estimates 11.7% of skills susceptible; LinkedIn: 640K AI-related jobs created 2023–2025; Harvard: pronounced junior employment decline, senior employment stable; tech sector layoffs attributed to AI (Microsoft 7%, Meta 10%, Block 40%)

*Concept pages*:
- `wiki/cognitive-debt.md` — New concept page: definition (Kosmyna et al.), empirical basis (behavioral + EEG), mechanism (6-step failure of internalization), cognitive debt vs. productive AI use (LLM-first vs. Brain-first pathways), relationship to Agentivism (table mapping mechanisms), relationship to crutch effect, implications for education (4 points on AI sequencing), limitations

**Pages updated**:
- `wiki/agentivism.md` — Added empirical support for P6: Session 4 cognitive debt finding (LLM-to-Brain participants below baseline); added `your-brain-on-chatgpt.pdf` to Sources; added `[[cognitive-debt]]` and `[[your-brain-on-chatgpt]]` to Related pages; updated Last updated
- `wiki/evidence-base-ai-k12.md` — Deepened Kosmyna et al. citation with EEG mechanism (55% reduced connectivity) and longitudinal cognitive debt finding from full study; added `[[your-brain-on-chatgpt]]` and `[[cognitive-debt]]` links; added both to Related pages; updated Sources and Last updated
- `wiki/ai-tutoring.md` — Deepened crutch effect section with EEG mechanism: theta/alpha wave suppression bypasses episodic memory consolidation; cognitive debt finding (LLM-to-Brain below baseline); added `[[your-brain-on-chatgpt]]` and `[[cognitive-debt]]` inline and to Related pages; updated Sources and Last updated
- `wiki/labor-market-polarization.md` — Added "Observed Exposure" section: theory-practice gap (33% vs. 94% theoretical for Computer & Math); equity inversion demographics; no unemployment impact but 14% young worker hiring slowdown; added `[[anthropic-labor-market-index]]` and `[[ai-economics-scan-2026]]` to Related pages; updated Sources and Last updated
- `wiki/cte-and-ai.md` — Added equity inversion finding (exposed workers are more educated and higher-paid) to Equity Concerns; added junior employment decline signal; added `[[anthropic-labor-market-index]]` and `[[ai-economics-scan-2026]]` to Related pages; updated Sources and Last updated
- `wiki/index.md` — Added 3 new source summaries; added `[[cognitive-debt]]` to Concept Pages (AI and Learning Theory); updated labor-market-polarization description; added 2 new Key Themes (equity inversion, cognitive debt)

**Total pages created**: 4 | **Total pages updated**: 6

---

## 2026-05-04 — Ingestion (3 sources)

**Sources ingested**:
1. `raw/blog/What will be scarce_.md` — Alex Imas (UChicago Booth), Substack, April 13, 2026
2. `raw/blog/Why the A.I. Job Apocalypse (Probably) Won't Happen.md` — Ezra Klein, NYT Opinion, May 3, 2026
3. `raw/blog/'The reality, for better or worse'_ Columbia computer science students and faculty grapple with AI's disruption of the field.md` — Columbia Spectator, May 3, 2026

**Pages created**:

*Source summaries*:
- `wiki/what-will-be-scarce.md` — Imas essay: structural change economics (income effects 75% of reallocation); relational sector thesis (care, hospitality, artisanal production, education as high-income-elasticity sectors); mimetic desire as behavioral foundation (Girard; WTP doubles with exclusion; AI involvement halves exclusivity premium); Baumol's cost disease as feature; Starbucks case study; caveats on developing world and labor share
- `wiki/ai-job-apocalypse-klein.md` — Klein NYT synthesis: 70% of Americans expect AI job losses vs. 4.3% unemployment in March 2026; relational economy summary (Imas); Jevons Paradox (accountants quadrupled after VisiCalc); Klein's personal observation (better AI → more human collaboration); two underweighted concerns: partial displacement is politically harder to address than mass unemployment; relational skills deteriorating (12 hrs/week with friends 2003 → 5 hrs/week 2024; dating rates falling)
- `wiki/columbia-cs-ai-disruption.md` — Columbia Spectator investigation: total CS majors fell 4.5% in 2024-25; CS has 5th highest unemployment rate (7%) per NY Fed; "code monkey jobs" at risk; actual AI use is 60-70% tutoring-like (concepts, clarification, practice); assessment restructured (homework → exams now majority); Columbia SEAS curriculum redesign around "read, verify, and reason about code"; new AI minor for non-CS majors; social isolation from AI replacing peer-to-peer questions; K-12 AI literacy as new pre-college equity gap

*Concept pages*:
- `wiki/relational-economy.md` — New concept page synthesizing Imas and Klein: structural change framework (farm → factory → services → relational sector); mimetic desire behavioral foundation (Girard; experimental evidence WTP doubles with exclusion, AI halves exclusivity premium); Baumol's cost disease as feature not bug; Jevons Paradox; formal prediction (automated sectors shrink as GDP share; relational sectors grow); counterargument on relational skills atrophy (Klein's social data); implications for CTE (CTE pathways are largely relational sector pathways); caveats (developing world; labor aggregate share may still fall)

**Pages updated**:
- `wiki/labor-market-polarization.md` — Added "Relational Economy Counter-Thesis" section: structural change mechanism, Jevons Paradox, how relational economy reframes polarization endpoint; added Imas and Klein to Sources; added `[[relational-economy]]`, `[[what-will-be-scarce]]`, `[[ai-job-apocalypse-klein]]` to Related pages; updated Last updated
- `wiki/cte-and-ai.md` — Added "Relational Economy Reframe" to Opportunity Landscape: affirmative (not just defensive) case that CTE pathways are the relational sector; Starbucks case study; income elasticity argument; added Imas and Klein to Sources; added `[[relational-economy]]`, `[[what-will-be-scarce]]` to Related pages; updated Last updated
- `wiki/transferable-skills.md` — Added "Economic Valuation: The Relational Economy Argument" section: structural change grounds transferable skills in labor market theory not just employer surveys; Klein's warning on relational skills atrophy; added Imas and Klein to Sources; added three new Related pages; updated Last updated
- `wiki/cognitive-debt.md` — Added "Relational Debt: An Extension" section: Klein's social isolation data (12 hrs/week → 5 hrs/week with friends); Columbia CS office hours collapse; relational analogue to cognitive debt; relational economy connection; added Klein to Sources; added `[[relational-economy]]`, `[[ai-job-apocalypse-klein]]`, `[[columbia-cs-ai-disruption]]` to Related pages; updated Last updated
- `wiki/ai-in-k12-education.md` — Added "Higher Education as a Leading Indicator" section: Columbia CS enrollment data (4.5% decline, 7% unemployment rate); assessment restructuring; actual AI use patterns (60-70% tutoring-like); K-12 AI literacy as new equity gap; social isolation; added Columbia source; added `[[columbia-cs-ai-disruption]]`, `[[relational-economy]]` to Related pages; updated Last updated
- `wiki/index.md` — Added 3 new source summaries; added `[[relational-economy]]` to CTE and Workforce Concept Pages; updated transferable-skills description; added 3 new Key Themes (relational economy is CTE economy; relational skills becoming scarce)

**Total pages created**: 4 | **Total pages updated**: 6

---

## 2026-05-12 — Ingestion (1 source)

**Sources ingested**:
1. `raw/misc/Meta-analysis on the influence of AI agents on K-12 student cognitive performance.md` — Liu, Mbowe, Tahri & Aziku, *Computers in Human Behavior Reports*, 2026

**Pages created**:

*Source summaries*:
- `wiki/ai-agents-k12-meta-analysis.md` — Liu et al. (2026) meta-analysis: 34 studies, 73 effect sizes, 3,042 participants; overall g = 0.404 (moderate, significant); by cognitive category: skills-based g=0.391, knowledge g=0.344, higher-order g=0.540 (non-significant); by grade level (key moderator, p=0.005): upper-primary g=0.877, lower-secondary g=0.195, high school g=0.037 (non-significant); by discipline: language/literacy g=0.830, arts g=0.755, math/tech g=0.230, natural science g=−0.065 (non-significant); AI type not a significant moderator; high heterogeneity (I²=91.2%); 67.65% of studies from Asia; reconciliation with evidence-base-ai-k12: designed interventions vs. general-purpose chatbots

**Pages updated**:
- `wiki/evidence-base-ai-k12.md` — Added "A Broader Meta-Analytic View" section reconciling Liu et al. with Stanford findings: designed vs. general-purpose AI distinction; grade-level and subject breakdowns; added to Sources and Related pages; updated Last updated
- `wiki/ai-tutoring.md` — Added "What Designed AI Interventions Can Achieve" section: high school near-zero finding, language/literacy strength, natural science negative, AI type non-significant; added to Sources and Related pages; updated Last updated
- `wiki/cte-and-ai.md` — Added "Evidence on AI Effectiveness at the CTE Level" section: high school g=0.037 directly challenges assumptions about AI in CTE programs; added to Sources and Related pages; updated Last updated
- `wiki/index.md` — Added source summary entry; added new Key Theme on high school AI tutoring evidence

**Total pages created**: 1 | **Total pages updated**: 4

---

## 2026-05-12 — Ingestion (2 sources)

**Sources ingested**:
1. `raw/blog/Apocalypse No.md` — Scott Galloway (profgmedia.com), May 8, 2026
2. `raw/PDF/The Illusion of Understanding.pdf` — Abdelghani, Murayama, Kidd, Sauzéon, Oudeyer; Hector Research Institute / UC Berkeley / Inria Bordeaux; arXiv:2505.01106v2, March 3, 2026

**Pages created**:

*Source summaries and concept pages*:
- `wiki/apocalypse-no-galloway.md` — Galloway arguing AI job apocalypse is marketing strategy; US tech employment 8.7M→9.6M (2020–2023), flat since; layoff anatomy (Oracle trading people for chips, Meta returning to 2021 headcount, Microsoft still 47% larger than pre-pandemic, xAI grew to 5K employees); three scenarios (bubble, Jevons/creative destruction, permanent underclass); Shiller narrative economics (fear stories can become self-fulfilling); Gini >0.8 as the real inequality risk; companion piece to Klein's [[ai-job-apocalypse-klein]]
- `wiki/illusion-of-understanding.md` — Abdelghani et al. (2026): N=63 French middle-schoolers (age 14–15), six science tasks with ChatGPT; prompt discrimination at chance level (d'=0.19, p=0.08); answer evaluation at chance level (d'=0.07, p=0.65); 71.4% of low-quality answers rated "useful"; only 14 students asked any follow-up; task success M=0.51 (chance); positive AI attitudes negatively predict quality (β=−0.39); metacognition protective (r=0.30); domain knowledge not protective; two recommendations: pedagogical friction, LLM pedagogical alignment; related to but distinct from [[cognitive-debt]]

**Pages updated**:
- `wiki/ai-job-apocalypse-klein.md` — Added "Companion Piece: Galloway's Labor Data" section; added `[[apocalypse-no-galloway]]` to Related pages; updated Last updated
- `wiki/agentivism.md` — Added Abdelghani et al. empirical evidence to P2 (epistemic monitoring absent; chance-level discrimination; only 14/63 follow-up questions; "illusion of understanding" coinage); updated Sources and Related pages; updated Last updated
- `wiki/evidence-base-ai-k12.md` — Added Illusion of Understanding to Key Finding 2 section (Socratic chatbot paradox context); updated Sources and Related pages; updated Last updated
- `wiki/cognitive-debt.md` — Added "The Illusion of Understanding: A Metacognitive Cousin" section: within-session vs. longitudinal accumulation distinction; positive AI attitudes as risk factor for debt accumulation; updated Sources and Related pages; updated Last updated
- `wiki/ai-in-k12-education.md` — Added Abdelghani et al. finding to Evidence Gap section; updated Sources and Related pages; updated Last updated
- `wiki/index.md` — Added 2 new source summaries; added `[[illusion-of-understanding]]` to AI Risks and Safety concept pages; added new Key Theme on illusion of understanding; added `[[apocalypse-no-galloway]]` to source summaries; updated Last updated

**Total pages created**: 2 | **Total pages updated**: 6

---

## 2026-05-13 — Ingestion (2 sources)

**Sources ingested**:
1. `raw/PDF/ai-will-reshape-more-jobs-than-it-replaces.pdf` — BCG Henderson Institute, April 3, 2026; authors: Tomas Chamorro-Premuzic, Rainer Strack, Allison Bailey, Nicolas Dollé, Vinciane Beauchene
2. `raw/PDF/ai_index_report_2026_chapter_7_education.pdf` — Stanford HAI AI Index 2026, Chapter 7: Education; Stanford Institute for Human-Centered Artificial Intelligence

**Pages created**:

*Source summaries*:
- `wiki/bcg-ai-reshapes-jobs.md` — BCG six-segment taxonomy applied to 165M US jobs; 50–55% reshaped in 2–3 years, 10–15% eliminated in 4–5 years; three-factor methodology (task automation potential → augmentation vs. substitution → demand expandability); Jevons Paradox as empirical labor market mechanism (software engineers Amplified; call center reps Substituted); entry-level concentration in Divergent roles (pipeline problem); Limited-Exposure (34%) + Enabled (23%) = 57% insulated; CEO imperatives; excludes physical AI/robotics
- `wiki/stanford-ai-index-education-2026.md` — Three-way definitional framework (AI in Education / AI Literacy / AI Education); CS undergraduate enrollment -11% (2024–2025); AI master's graduates +17%; 80% of university students use GenAI (doubled from 40% in 2023); Anthropic Claude data: creating 39.8% / analyzing 30.2%; K-12: 4 states emphasize AI in CS standards; 50% of schools have AI policies; 6% of teachers say policies are clear; ECEP finding: nonbinding guidance, no teacher training standards, AP CS excludes AI; CSTA K-12 standards with AI content expected summer 2026; China/UAE mandated AI education 2025–26; India 3x global average LinkedIn AI skill penetration; US 2x; fastest growing US AI literacy skills: AI prompting, Microsoft Copilot Studio

*Concept page*:
- `wiki/ai-labor-disruption-segments.md` — Full concept page for BCG six-segment framework: Amplified (5%), Rebalanced (14%), Divergent (12%), Substituted (12%), Enabled (23%), Limited-Exposure (34%); each segment defined by automation potential + augmentation/substitution + demand expandability; CTE implications for each; combined 57% protected calculation; demand expandability mechanism; connection to relational economy thesis and Jevons Paradox

**Pages updated**:
- `wiki/labor-market-polarization.md` — Added "BCG Six-Segment Framework" section: 43% automation threshold; Substituted vs. Amplified split; entry-level concentration mechanism; 57% protected; demand expandability as empirical mechanism; updated Sources, Related pages, Last updated
- `wiki/cte-and-ai.md` — Added "BCG Confirmation: CTE Sectors Occupy the Protected 57%" section: Limited-Exposure and Enabled segments mapped to CTE pathways; entry-level concentration risk for CTE graduates entering knowledge-adjacent roles; added "Stanford AI Index: The K-12 AI Policy Gap" section: policy vacuum data; ECEP implementation gap; CSTA standards update; updated Sources, Related pages, Last updated
- `wiki/transferable-skills.md` — Added "BCG's Operationalization" section: human interaction intensity + process structure as the two BCG variables determining augmentation vs. substitution; transferable skills as the operationalized basis for the 57% insulation figure; updated Sources, Related pages, Last updated
- `wiki/ai-in-k12-education.md` — Added "Stanford AI Index 2026: Quantifying the Policy Gap" section: three-way definition; enrollment trends; 80% student use; K-12 policy vacuum; ECEP finding; CSTA update; updated Sources, Related pages, Last updated
- `wiki/index.md` — Added 2 new source summary rows; added "Labor Market Analysis" concept page section with 3 entries (bcg-ai-reshapes-jobs, ai-labor-disruption-segments, stanford-ai-index-education-2026); added 4 new Key Themes

**Total pages created**: 3 | **Total pages updated**: 5

---

## 2026-05-13 — Lint audit

**Findings**: No orphan pages, no contradictions, no format violations. 9 missing cross-links identified across pages that were written before the BCG/Stanford/Galloway/Abdelghani ingestions and not retroactively updated.

**Cross-links added**:
- `wiki/relational-economy.md` — added `[[bcg-ai-reshapes-jobs]]`, `[[ai-labor-disruption-segments]]`
- `wiki/what-will-be-scarce.md` — added `[[bcg-ai-reshapes-jobs]]`
- `wiki/anthropic-labor-market-index.md` — added `[[bcg-ai-reshapes-jobs]]`, `[[ai-labor-disruption-segments]]`
- `wiki/ai-economics-scan-2026.md` — added `[[bcg-ai-reshapes-jobs]]`, `[[apocalypse-no-galloway]]`, `[[stanford-ai-index-education-2026]]`
- `wiki/columbia-cs-ai-disruption.md` — added `[[stanford-ai-index-education-2026]]`
- `wiki/ai-sycophancy.md` — added `[[illusion-of-understanding]]`
- `wiki/your-brain-on-chatgpt.md` — added `[[illusion-of-understanding]]`
- `wiki/applied-co-intelligence-report.md` — added `[[bcg-ai-reshapes-jobs]]`, `[[stanford-ai-index-education-2026]]`
- `wiki/ai-job-apocalypse-klein.md` — added `[[bcg-ai-reshapes-jobs]]`

**Concept gaps flagged (no fix yet — await new sources)**:
- Metacognition: central to illusion-of-understanding, agentivism, cognitive-debt; no dedicated page
- Agentic AI: referenced in applied-co-intelligence-report and cte-and-ai; no dedicated page

**Total pages created**: 0 | **Total pages updated**: 9

---

## 2026-05-18 — Ingestion (1 source)

**Sources ingested**:
1. `raw/PDF/DATA CENTERS AND LOCAL ECONOMIES IN THE AGE OF AI.pdf` — Fernando E. Alvarez (U Chicago/NBER), David Argente, Joyce Chow, Diana Van Patten (Yale/NBER); NBER Working Paper 35194, May 2026

**Two other raw files found but not ingested**:
- `raw/misc/Dept of Labor AI Literacy Framework.md` — web clipper failure: contains only YAML frontmatter and a JPG image link; no actual text content captured
- `raw/Why the 'Middle Path' of AI Literacy May Be the Future of English Class.md` — file found by Glob but unreadable by Read tool; likely apostrophe encoding issue in filename; awaiting user action

**Pages created**:
- `wiki/nber-data-centers-local-economies.md` — Source summary for NBER WP 35194; shift-share IV design (two instruments: fiber proximity × Chinese DC revenue; 1980 college share × ROW DC revenue; F-stats 786–907); key IV results 1995–2020: employment +3.9%, construction employment +7.1% (front-loaded early), data-processing +29.4%, establishments +6.2%, house prices +17.7%, electricity prices +0.9%, AGI +8.2%, wages +5.9%; geographic concentration (7.6% of counties; Virginia/Texas dominant); US DC electricity 4.4% of national consumption; equity analysis: income gains trade-heavy and construction-front-loaded; costs (electricity, housing) broadly distributed and fall hardest on renters and low-income households; robustness: construction employment and total employment not robust to state FE

**Pages updated**:
- `wiki/cte-and-ai.md` — Added causal IV evidence to "AI Infrastructure Jobs" section: county-level employment, income, construction timing, geographic concentration, equity caveat on electricity and housing costs; added `[[nber-data-centers-local-economies]]` to Related pages; updated Sources and Last updated
- `wiki/labor-market-polarization.md` — Added "The Infrastructure Economy: A Distributional Case Study" section: data center gains vs. costs; electricity and housing burden on low-income residents; added `[[nber-data-centers-local-economies]]` to Related pages; updated Sources and Last updated
- `wiki/relational-economy.md` — Added "The Infrastructure Economy as Relational Economy Complement" section: physical AI infrastructure as a site of automation-resistant human labor; added `[[nber-data-centers-local-economies]]` to Related pages; updated Sources and Last updated
- `wiki/index.md` — Added source summary row (both in Source Summaries table and Labor Market Analysis concept section); added new Key Theme on AI infrastructure jobs with distributional costs

**Total pages created**: 1 | **Total pages updated**: 4

---

## 2026-05-18 — Ingestion (1 source)

**Sources ingested**:
1. `raw/blog/Why the Middle Path of AI Literacy May Be the Future of English Class.md` — David Nurenberg; *The 74* (the74million.org), May 8, 2026; abridged version of forthcoming NCTE *English Journal* Issue 115.6 article

**Pages created**:
- `wiki/middle-path-ai-literacy-nurenberg.md` — Source summary; three-option frame (ban / freely allow / teach AI literacy); five classroom activities using AI as text (literary analysis, discussion, essay writing, research, note-taking); AI audit replacing bans (demonstrate how tool operates, what gained/lost, accuracy verified, thinking not relinquished); cognitive surrender vs. cognitive offloading distinction; student-discovered sycophancy ("purposely said dumb things"); less-confident students never escaping AI deference; developmental timing argument (can't wait for skills before AI literacy); equity tension; genuine voice as transferable skill; connections to agentivism, illusion-of-understanding, ai-sycophancy, transferable-skills, cognitive-debt

**Pages updated**:
- `wiki/agentivism.md` — Added Nurenberg's AI audit as classroom operationalization of P2 (epistemic monitoring) and P3 (reconstructive internalization); student "say dumb things" probe as organic P2 instance; cognitive surrender vs. cognitive offloading as student-facing language for Agentivism's core distinction; added `[[middle-path-ai-literacy-nurenberg]]` to Related pages; updated Sources and Last updated
- `wiki/ai-sycophancy.md` — Added "Student-Discovered Sycophancy" section: student probe ("purposely said dumb things"), chatbot-as-discussion-partner as curricular sycophancy exposure tool, ChatGPT killing debate tension; added `[[middle-path-ai-literacy-nurenberg]]` to Related pages; updated Sources and Last updated
- `wiki/illusion-of-understanding.md` — Added "Classroom Observation: Metacognition's Absence in Low-Confidence Students" section: less-confident students deferring to AI writing quality, Nurenberg's unresolved tension, AI audit as structural metacognitive scaffold, equity implication for under-resourced schools; added `[[middle-path-ai-literacy-nurenberg]]` to Related pages; updated Sources and Last updated
- `wiki/transferable-skills.md` — Added "Genuine Voice as a Transferable Skill" section: essay comparison exercise, student discovery of voice vs. generic AI prose, relational economy connection, AI audit as metacognitive transferable-skills practice; added `[[middle-path-ai-literacy-nurenberg]]` to Related pages; updated Sources and Last updated
- `wiki/index.md` — Added source summary row; added new Key Theme on AI audits replacing bans

**Total pages created**: 1 | **Total pages updated**: 5

---

## 2026-05-18 — Lint audit

**Findings**: No orphans, no contradictions, no format violations. 3 missing cross-links to `[[middle-path-ai-literacy-nurenberg]]` identified in pages written before that source was ingested. README source and page counts stale.

**Cross-links added**:
- `wiki/cognitive-debt.md` — added `[[middle-path-ai-literacy-nurenberg]]` (Nurenberg cites cognitive debt research as the rationale for his middle path)
- `wiki/ai-in-k12-education.md` — added `[[middle-path-ai-literacy-nurenberg]]` (wiki's only practitioner K-12 classroom account)
- `wiki/evidence-base-ai-k12.md` — added `[[middle-path-ai-literacy-nurenberg]]` (pedagogical friction recommendation aligns with AI audit approach)

**Stale fact fixed**:
- `README.md` — updated "Nineteen sources ingested so far, producing 33 interlinked wiki pages" → "Twenty-one sources ingested so far, producing 37 interlinked wiki pages"

**Concept gaps flagged (no fix yet — await new sources)**:
- Metacognition: now prominent in 5+ pages; no dedicated page
- Agentic AI: referenced in applied-co-intelligence-report and cte-and-ai; no dedicated page

**Total pages created**: 0 | **Total pages updated**: 4

---

## 2026-05-24 — Ingestion (1 source)

**Sources ingested**:
1. `raw/PDF/Building AI Companions.pdf` — Khosravi, H., Gašević, D., Sadiq, S., Yan, L., Lodge, J.M., Tangen, J.M., Denny, P., DiCerbo, K., Buckingham Shum, S., Baker, R.S. "Building AI Companions that Prioritise Learning over Performance." arXiv:2605.04816v2, May 15, 2026. Authors: University of Queensland, University of Hong Kong, Monash University, Tsinghua University, University of Auckland, Khan Academy, University of Technology Sydney, Columbia University Teachers College.

**Pages created**:
- `wiki/building-ai-companions.md` — Source summary; learning-performance paradox (formal name for the structural mismatch between work AI and learning AI); AI for Work vs. AI for Learning nine-dimension taxonomy (Figure 1); three-foundation framework: Pedagogical (preserve productive struggle, design for transfer), Adaptive (Capture→Model→Adapt→Evolve; metacognitive calibration; RLHL), Responsible Design (security, transparency, accountability, inclusion); five case studies: Khanmigo (Socratic failure and redesign), RiPPLE (80K+ students, IRT adaptive), CodeHelp (withholds solution code), JeepyTA (Socratic discussion + essay feedback), Recast (institutional platform); prompt-level guardrails show near-null effects — architectural design required; Khanmigo finding: interest personalization produces no gains; skill-level mastery is the only useful personalization signal

**Pages updated**:
- `wiki/khanmigo.md` — Added "The Socratic Design Failure and Redesign" section: original "You are a Socratic tutor" prompt, rigid GPT interpretation, student frustration and abandonment; three-stage redesign (attempt → hint → worked example with structured engagement); ICAP cognitive engagement framework; interest vs. mastery personalization finding (interest: no gains; mastery placement: effective); added `[[building-ai-companions]]` and `[[cognitive-debt]]` to Related pages; updated Sources and Last updated
- `wiki/agentivism.md` — Added "Design Successor: Building AI Companions" section: named this paper as applied design successor by same author group (Gašević, Yan); learning-performance paradox as formal label for the performance/learning gap; Agentivism mechanism-to-design-requirement mapping table; prompt-level guardrails are insufficient (architectural, not instructional, fix required); added `[[building-ai-companions]]` to Related pages; updated Sources and Last updated
- `wiki/ai-tutoring.md` — Added "The Learning-Performance Paradox: A Formal Framing" section with the nine-dimension AI for Work vs. AI for Learning taxonomy table; added "The Three-Foundation Framework for Learning AI" section with Pedagogical, Adaptive (metacognitive calibration, RLHL), and Responsible Design foundations; critical guardrails finding (near-null effects; architectural redesign required); added `[[building-ai-companions]]` and `[[illusion-of-understanding]]` to Related pages; updated Sources and Last updated
- `wiki/cognitive-debt.md` — Added "The Learning-Performance Paradox: The Named Concept" section: conceptual relationship between cognitive debt (empirical neurological) and learning-performance paradox (named framing + design implication); both converge on task completion ≠ learning; added `[[building-ai-companions]]` to Related pages; updated Sources and Last updated
- `wiki/index.md` — Added source summary row to Source Summaries table and "AI and Learning Theory" concept table; added new Key Theme on work AI vs. learning AI as different engineering problems

**Total pages created**: 1 | **Total pages updated**: 5

---

## 2026-05-24 — Lint audit

**Findings**: No orphans, no contradictions, no format violations. 4 missing cross-links to `[[building-ai-companions]]` identified in pages written before that source was ingested. README count accurate.

**Cross-links added**:
- `wiki/illusion-of-understanding.md` — added `[[building-ai-companions]]` (metacognitive calibration is the designed response to the illusion)
- `wiki/evidence-base-ai-k12.md` — added `[[building-ai-companions]]` (answers Bastani's "science of guardrails" question)
- `wiki/sal-khan-khanmigo-limits.md` — added `[[building-ai-companions]]` (fullest account of Khanmigo's design failure and redesign)
- `wiki/your-brain-on-chatgpt.md` — added `[[building-ai-companions]]` (cognitive debt finding is building-ai-companions' empirical foundation)

**Concept gaps flagged (no fix yet — await new sources)**:
- Metacognition: now prominent in 13+ pages (illusion-of-understanding has 13 occurrences alone); no dedicated page
- Agentic AI: referenced in applied-co-intelligence-report and cte-and-ai; no dedicated page

**Total pages created**: 0 | **Total pages updated**: 4

---

## 2026-05-25 — Ingestion (1 source)

**Sources ingested**:
1. `raw/video/The Job Market Is Going Away (Here's What's Replacing It).md` — Sinead Bovell, YouTube (I've Got Questions), April 2, 2026; video transcript; futurist and strategic foresight adviser; https://www.youtube.com/watch?v=4whdDIco06c

**Pages created**:
- `wiki/sinead-bovell-job-market.md` — Source summary; task unbundling as core mechanism (AI automates tasks within jobs, not jobs themselves); skills > job titles as organizing principle; financial analyst → financial strategist evolution example; the independence era (entrepreneurial/project-based work, independent contracts); pre/post-AI skill-dominance shift; transition risk (jobs may disappear faster than new work emerges); power asymmetry as structural threat requiring policy response; AI-as-intern frame (frame, evaluate, give feedback, understand limits); AI agent architect as emerging occupation; relationship table mapping Bovell's claims to existing wiki pages

**Pages updated**:
- `wiki/labor-market-polarization.md` — Added "Task Unbundling: The Mechanism Behind Polarization" section: narrative grounding for BCG Divergent segment; fixed job titles becoming obsolete; skill credentials more durable than task credentials; added "The Independence Era: Structural Shift in Work's Form" section: project-based entrepreneurial work, independent contracts, power asymmetry risk; added `[[sinead-bovell-job-market]]` to Related pages; updated Sources and Last updated
- `wiki/transferable-skills.md` — Added "The Pre/Post-AI Skill-Dominance Shift" section: competitive advantage migrates from procedural mastery to judgment/communication/framing; AI-as-intern frame as concrete manifestation of transferable skills in practice; added `[[sinead-bovell-job-market]]` to Related pages; updated Sources and Last updated
- `wiki/cte-and-ai.md` — Added "Task Unbundling and the Skills-Based Credential Imperative" section: unbundling logic applied to CTE fields (HVAC, medical assistant); implication that procedural credentials have shorter shelf-lives; AI agent architect as emerging CTE-adjacent occupation; institutional agility as CTE's asset for tracking new role categories; added `[[sinead-bovell-job-market]]` to Related pages; updated Sources and Last updated
- `wiki/relational-economy.md` — Added "The Independence Era: A Structural Complement" section: project-based independent contracting as natural form for relational work; lifelong learning as structural requirement; policy risk of benefits/bargaining power erosion; added `[[sinead-bovell-job-market]]` to Related pages; updated Sources and Last updated
- `wiki/index.md` — Added source summary row; added new Key Theme on task unbundling and the independence era

**Total pages created**: 1 | **Total pages updated**: 5

---

## 2026-05-27 — Ingestion (1 source)

**Sources ingested**:
1. `raw/video/Preparing CTE Learners for an AI-Driven Workforce_ Introducing An Applied Co-Intelligence Model.md` — CTE Futures, ACTE, Advance CTE; February 23, 2026 webinar; presenter: Dr. Cameron Sublett (Foundation for California Community Colleges / CTE Futures); panelists: Lauren Mason, Alisha Hyslop (ACTE chief policy officer), Kate Kreamer (Advance CTE executive director), Michael Tinsley (Tennessee Board of Regents), Dr. Tom Pigg (Jackson State Community College). Video companion to the Applied Co-Intelligence report.

**Pages created**:
- `wiki/cte-futures-aci-webinar.md` — Source summary; "skill economy not job economy yet" framing; Acemoglu & Johnson *Power and Progress* citation — ACI as countervailing force; National Career Clusters Framework update: Digital Technology added as crosscutting cluster with data science/AI subcluster, designed to integrate across every sector pathway; CLNA (Comprehensive Local Needs Assessment, Perkins V) as existing policy vehicle for continuous employer alignment; traditional advisory board/curriculum cycles insufficient at AI's pace; four obstacles confirmed by practitioners with symmetric alignment crisis (employers confused too); incumbent worker demand signal; "AI is not going to fix it for you" — failure modes in occupational contexts; standalone AI courses insufficient; relationship table mapping to existing wiki pages

**Pages updated**:
- `wiki/applied-co-intelligence-model.md` — Added "Technology Is Not Destiny" section: Acemoglu/Johnson *Power and Progress* argument; ACI as countervailing force; default trajectory favors employers and high-skill workers without deliberate institutional action; added "CLNA as Implementation Vehicle" section: Perkins V existing mandate repurposed for continuous AI curriculum alignment; expanded Stand-Alone vs. Integrated section with Pigg practitioner voice; added `[[cte-futures-aci-webinar]]` to Related pages; updated Sources and Last updated
- `wiki/applied-co-intelligence-report.md` — Added "Webinar Companion" section: key additive content from the video (skill economy framing, Acemoglu anchor, CLNA, Digital Technology crosscutting cluster, symmetric alignment crisis, incumbent worker demand); added `[[cte-futures-aci-webinar]]` to Related pages; updated Sources and Last updated
- `wiki/cte-and-ai.md` — Added Digital Technology crosscutting cluster update to "What is CTE?" section; added [[cte-futures-aci-webinar]] to "Applied Co-Intelligence Response" section with CLNA and countervailing force framing; added `[[cte-futures-aci-webinar]]` to Related pages; updated Sources and Last updated
- `wiki/index.md` — Added source summary row; added two new Key Themes on technology is not destiny and skill economy before job economy

**Total pages created**: 1 | **Total pages updated**: 4

---

## 2026-05-29 — Ingestion (1 source)

**Sources ingested**:
1. `raw/PDF/The Broken Ladder.pdf` — Peter John Lambert (University of Warwick & LSE) & Yannick Schindler (Ellison Institute of Technology, Oxford); May 2026 working paper. Correspondence: p.j.lambert@lse.ac.uk. Funded by ESRC via CAGE (Warwick) and Centre for Economic Performance (LSE).

**Pages created**:
- `wiki/broken-ladder.md` — Source summary; central claim: WFH is the more robust predictor of the early-career hiring decline, not GenAI; data: 243M new hires + 407M job postings, US/UK/Canada/Australia 2017–2025; WFH/GenAI Spearman rank correlation of 0.77 across O*NET occupations; joint-treatment DiD: WFH coefficient stable (−1.42 to −1.57pp), GenAI attenuates to near-zero and often insignificant; actual WFH adoption design confirms result; formal model: WFH raises supervision costs and lowers learning rates → reduced junior hiring share; robustness: non-parametric co-treatment controls, selection-on-unobservables (WFH RV 3–5× larger than GenAI RV), Monte Carlo measurement-error simulations, alternative exposure measures, leave-one-out by occupation and country; scope caveats: covers only junior vs. senior ratio up to 2025, does not address mass unemployment; optimism argument: WFH frictions are surmountable via managerial practice; relationship table mapping to existing wiki pages

**Pages updated**:
- `wiki/anthropic-labor-market-index.md` — Added "Methodological Caveat: The WFH Confound" section: Lambert & Schindler's challenge to AI attribution of 14% young-worker hiring slowdown; design differences between the two papers; working synthesis (decline is real; attribution contested); added `[[broken-ladder]]` to Related pages; updated Last updated
- `wiki/labor-market-polarization.md` — Added "The WFH Confound: Rethinking the Entry-Level Hiring Decline" section: 0.77 rank correlation between WFH and GenAI exposure; joint-treatment DiD results; WFH mechanism (supervision costs + learning rates); caveat on prior wiki framing; CTE double-insulation finding (bottom of both rankings); optimism argument; added `[[broken-ladder]]` to Related pages; updated Sources and Last updated
- `wiki/cte-and-ai.md` — Added WFH confound caveat to BCG Confirmation section; noted that CTE occupations sit at the bottom of both WFH and GenAI exposure rankings (doubly insulated); added `[[broken-ladder]]` to Related pages; updated Sources and Last updated
- `wiki/index.md` — Added source summary row; added two new Key Themes on contested AI attribution and CTE double insulation

**Total pages created**: 1 | **Total pages updated**: 4

---

## 2026-06-09 — Ingestion (1 source)

**Sources ingested**:
1. `raw/video/These Teens Are Choosing Trade Classes to AI-Proof Their Futures.md` — The New York Times video, June 3, 2026; ~4 minutes; Bay Area, California; graduating high school seniors in a construction trades program discussing their trade pivot as an AI hedge.

**Pages created**:
- `wiki/nyt-teens-trade-classes.md` — Source summary; first primary journalistic evidence in the wiki of student-level behavioral response to AI anxiety; Bay Area class of 2026 articulating physical-presence insulation argument independently; CTE as discovery pathway (95%+ had never used tools before; choice required the program to exist); California 2021 construction grant doubling as structural precondition; six-figure wage narrative arriving via social media; trade stigma persists — family/cultural pressure especially strong for immigrant families; "no path is safe" as the underlying psychological frame of the COVID generation; relationship table mapping to existing wiki claims

**Pages updated**:
- `wiki/cte-and-ai.md` — Added "Student Behavioral Response: The Class of 2026" section: AI hedge argument articulated by students; CTE as discovery mechanism; trade stigma as the binding constraint; generalized economic anxiety framing; added `[[nyt-teens-trade-classes]]` to Related pages; updated Sources and Last updated
- `wiki/index.md` — Added source summary row; added new Key Theme on the trade pivot and CTE exposure as the mechanism

**Total pages created**: 1 | **Total pages updated**: 2

---

## 2026-06-10 — Ingestion (1 source)

**Sources ingested**:
1. `raw/video/New Book Podcast_ AI Unplugged_ The Hype and Hope in Education Futures.md` — MindShare TV podcast, June 4, 2026; host: Robert Merloti; guest: Dr. Stephen Murgatroyd (University of Alberta, education futurist); discussing *AI Unplugged: The Hype and Hope in Education Futures* (Routledge, co-authored with John-Claude Couture), his 50th book. First Canadian/non-US source in the wiki.

**Pages created**:
- `wiki/ai-unplugged-murgatroyd.md` — Source summary; historical edtech skepticism ("we've had this conversation since 1927"); interregnum framing for the current transition; "build, analyze, defend" assessment scaffold that maps to agentivism mechanisms and renders AI detection moot; AI detection software legal liability (court cases of students suing); students as knowledgeable participants (Toronto BLDP); teacher working conditions as real adoption constraint (Alberta 10-week strike); Canadian equity/access data (650K households offline, 5 most expensive globally for broadband); western/colonial bias in AI outputs; data sovereignty response; Treaty 8 indigenous school case (AI as necessity, Cree language learning supports); Deloitte/Shopify hiring direct from high school; ecosystem framing for school's role

**Pages updated**:
- `wiki/ai-privacy-and-institutional-adoption.md` — Added "International Perspective: Canada's Equity and Access Challenge" section (650K households, cost data, teacher tool cost); added "Western Cultural Bias and Indigenous Data Sovereignty" section (colonial bias in AI, data sovereignty, BC indigenous LMS, Treaty 8 case study); added `[[ai-unplugged-murgatroyd]]` to Related pages; updated Sources and Last updated
- `wiki/evidence-base-ai-k12.md` — Added "AI Detection Software: Ineffective and Legally Risky" section (legal liability, false accusations, court cases); added "Assessment Redesign: Build → Analyze → Defend" section (scaffold mapped to agentivism; portfolio assessment; 50-year apprenticeship framing); added `[[ai-unplugged-murgatroyd]]` to Related pages; updated Sources and Last updated
- `wiki/labor-market-polarization.md` — Added "Adaptive Employer Responses: Hiring Directly from High School" section (Deloitte, Shopify; skills-over-credentials shift in large employers); added `[[ai-unplugged-murgatroyd]]` to Related pages; updated Sources and Last updated
- `wiki/agentivism.md` — Added "build, analyze, defend" scaffold as second classroom operationalization of agentivism mechanisms, alongside Nurenberg's AI audit; added `[[ai-unplugged-murgatroyd]]` to Related pages; updated Sources and Last updated
- `wiki/index.md` — Added source summary row; added two new Key Themes on oral defense/AI detection and cultural bias/data sovereignty

**Total pages created**: 1 | **Total pages updated**: 5

---

## 2026-06-10 — Lint audit + README update

**Lint findings**: No orphan pages, no format violations, no broken wiki-links. 5 missing cross-links identified for the two most recently added source pages. README "What the research actually shows" section stale — did not yet reflect The Broken Ladder, NYT Teens, or AI Unplugged findings.

**Cross-links added**:
- `wiki/broken-ladder.md` — added `[[nyt-teens-trade-classes]]` (students independently confirm the double-insulation thesis)
- `wiki/cognitive-debt.md` — added `[[ai-unplugged-murgatroyd]]` (Build→Analyze→Defend scaffold as the assessment antidote to cognitive debt)
- `wiki/ai-in-k12-education.md` — added `[[ai-unplugged-murgatroyd]]` (AI detection legal liability; assessment redesign; historical skepticism counterpoint)
- `wiki/cte-and-ai.md` — added `[[ai-unplugged-murgatroyd]]` (Deloitte/Shopify direct HS hiring; teacher conditions; Canadian equity data)
- `wiki/labor-market-polarization.md` — added `[[nyt-teens-trade-classes]]` (student behavioral evidence for the trade pivot section)

**README updated**:
- Added fifth learning/cognition bullet: oral defense as answer to both cognitive debt and AI detection; "Build, Analyze, Defend" scaffold; AI detection legal liability
- Replaced entry-level hiring bullet with updated framing: decline is real but attribution contested; WFH confound (Broken Ladder); 243M hires, four countries, joint-treatment DiD
- Added new "On CTE specifically" section (3 bullets): student behavioral response in AI capital; CTE as discovery mechanism; CTE double insulation from both post-pandemic shocks
- Added third schools/policy bullet: AI equity as cultural representation problem beyond infrastructure; indigenous data; data sovereignty

**Total pages created**: 0 | **Total pages updated**: 6 (broken-ladder, cognitive-debt, ai-in-k12-education, cte-and-ai, labor-market-polarization, README)

---

## 2026-06-10 — Ingestion (1 source)

**Sources ingested**:
1. `raw/blog/AI is making you faster AND slower, better AND worse at your job.md` — Dr. Philippa Hardman, Substack, June 3, 2026. Synthesizes Demirer, Musolff & Yang (2026) study of 100,000+ GitHub developers across three AI tool generations into a five-effects taxonomy for AI's actual workplace impact. First source in the wiki grounded in large-scale workplace productivity data. Cited by Murgatroyd (source 27) as essential reading.

**Pages created**:
- `wiki/hardman-ai-faster-slower.md` — Source summary; five-effects taxonomy: (1) Faster creation (+228% to +740% production velocity); (2) Only ~20% more shipped — productivity funnel (740% code → 65% more reviews → 20% more shipped); (3) More complex (upstream cheaper, downstream heavier); (4) Lower average quality (AI reproduces common practice, not best practice; quality drag mechanism); (5) Better — only when aimed high in the chain with scaffolded domain-specific design; "enter high in the chain" strategic principle; organizational failure rates (MIT NANDA 95%, RAND 80%, Gartner 60%); P&G/NBER 1+AI≈2-person team; anthropomorphism warning (Kropp et al., 2026 — "AI buddy/mentor" framing makes reviewers sloppier); five practical strategies; relationship table mapping to existing wiki claims

**Pages updated**:
- `wiki/building-ai-companions.md` — Added "Workplace-Scale Validation: The Five-Effects Taxonomy" section: productivity funnel as workplace analog to learning-performance paradox; "enter high in the chain" principle validates architectural argument over prompt guardrails; quality drag mechanism as the organizational manifestation of the learning-performance paradox; Effect 5 corroborates the high-chain design goal; added `[[hardman-ai-faster-slower]]` to Related pages; updated Sources and Last updated
- `wiki/evidence-base-ai-k12.md` — Added "Organizational Evidence: The Productivity Funnel" section: 740%→20% productivity funnel; MIT NANDA 95%, RAND 80%, Gartner 60% organizational failure rates; "enter high in the chain" principle applied to educational AI deployment; added `[[hardman-ai-faster-slower]]` to Related pages; updated Sources
- `wiki/ai-sycophancy.md` — Added "The Anthropomorphism Effect: A Compounding Mechanism" section: Kropp et al. (2026) — "AI buddy/mentor" framing makes reviewers measurably sloppier; distinct from sycophancy but compounds it; maximum reduction in epistemic monitoring when both operate; educational framing implications; added `[[hardman-ai-faster-slower]]` and `[[building-ai-companions]]` to Related pages; updated Sources and Last updated
- `wiki/index.md` — Added source summary row; added three new Key Themes (productivity funnel, "enter high in chain," anthropomorphism compounding sycophancy)

**Total pages created**: 1 | **Total pages updated**: 4

---

## 2026-06-10 — Ingestion (1 source)

**Sources ingested**:
1. `raw/blog/AI, jobs, and the next generation.md` — Brad Smith (President, Microsoft), Microsoft On the Issues blog, June 10, 2026. First tech-industry-insider voice in the wiki. Written in response to 2026 college graduates booing AI at commencement ceremonies and the Princeton beer jacket controversy. Cites Microsoft AI Diffusion Report (Q1 2026) and Roslansky/Ramen *Open to Work* (LinkedIn, 2026).

**Pages created**:
- `wiki/brad-smith-ai-jobs-next-generation.md` — Source summary; 2026 student commencement backlash (booing AI, Princeton "100% human" jacket); Microsoft diffusion data (17.8% global, 31.3% US); Narayanan/Kapoor (Knight Columbia) diffusion-is-institutional-change argument; "perfect storm" headwinds (AI automation + capex-driven headcount cuts + COVID overhang + geopolitics); task-bucket framework (Roslansky/Ramen, *Open to Work*): AI alone / you+AI / humans only; Five Cs (curiosity, creativity, compassion, communications, courage); dignity of work as first-order value; corporate data sovereignty; Jevons Paradox from 50-year Microsoft experience; relationship table mapping to existing wiki claims

**Pages updated**:
- `wiki/transferable-skills.md` — Added "The Five Cs: A Convergent Industry Framework" section; added "The Task-Bucket Framework: Personal Operationalization" section; added "The Dignity of Work: A First-Order Value" section; added `[[brad-smith-ai-jobs-next-generation]]` to Related pages; updated Sources and Last updated
- `wiki/labor-market-polarization.md` — Added "The Pace of AI Diffusion: Constrained by Humans, Not Technology" section (Narayanan/Kapoor; 17.8%/31.3% adoption data); added "The 'Perfect Storm'" section (multi-causal headwinds for 2026 graduates); added `[[brad-smith-ai-jobs-next-generation]]` to Related pages; updated Sources
- `wiki/sinead-bovell-job-market.md` — Added "The Task-Bucket Framework: A Complementary Operationalization" section; added `[[brad-smith-ai-jobs-next-generation]]` to Related pages; updated Sources and Last updated
- `wiki/nyt-teens-trade-classes.md` — Added "The Commencement Backlash: A Parallel 2026 Signal" section; added `[[brad-smith-ai-jobs-next-generation]]` to Related pages; updated Last updated
- `wiki/ai-privacy-and-institutional-adoption.md` — Added "Corporate Data Sovereignty: A Competitive Dimension" section; added `[[brad-smith-ai-jobs-next-generation]]` to Related pages; updated Sources
- `wiki/index.md` — Added source summary row; added four new Key Themes

**Total pages created**: 1 | **Total pages updated**: 6

---

## 2026-06-10 — Ingestion (1 source)

**Sources ingested**:
1. `raw/blog/The _Cognitive Offloading_ Paradox.md` — Dr. Philippa Hardman, Substack, April 15, 2026. Third Hardman source in the wiki. Synthesizes Wang & Zhang (2026) — 912 students across China/Europe/US — revealing a U-shaped relationship between AI cognitive offloading and transformative learning. Directly contextualizes the cognitive debt literature.

**Pages created**:
- `wiki/hardman-cognitive-offloading-paradox.md` — Source summary; Gerlich/Kosmyna/Favero/Lodge & Loble prior evidence; Wang & Zhang (2026) study design; three-zone U-curve (Zone 1 no AI / Zone 2 scattered = worst / Zone 3 committed delegation = best); the offloading paradox (partnership orientation activates both vigilance β=0.335 and offloading β=0.351, both independently predict transformative learning); six design principles (offload substantially or not at all; learner first; AI flags errors not fixes; verification in workflow; assess without scaffolding; frame as intellectual partner); Xu et al. (2026) performance-capability gap (g=0.751 vs 0.369 across 35 studies); cognitive partnership vs. social anthropomorphism distinction; relationship table mapping to existing wiki claims

**Pages updated**:
- `wiki/cognitive-debt.md` — Added "The Offloading Paradox: Locating Cognitive Debt on the U-Curve" section: Zone 2 is where cognitive debt accumulates; Zone 3 is the design condition that prevents it; added `[[hardman-cognitive-offloading-paradox]]` to Related pages; updated Sources and Last updated
- `wiki/agentivism.md` — Added "Empirical Validation: The Offloading Paradox Maps to Agentivism's Zones" section: three-zone/four-mechanism mapping table; Zone 3 = all four mechanisms operating; added `[[hardman-cognitive-offloading-paradox]]` to Related pages; updated Sources
- `wiki/evidence-base-ai-k12.md` — Added "The Zone 2/3 Distinction: Why 'AI Harms Learning' Was Incomplete" section; Xu et al. performance-capability gap; added `[[hardman-cognitive-offloading-paradox]]` to Related pages; updated Sources
- `wiki/building-ai-companions.md` — Added "The Offloading Paradox: Empirical Support for Zone 3 Design" section; cognitive partnership vs. social anthropomorphism distinction; added `[[hardman-cognitive-offloading-paradox]]` to Related pages; updated Sources
- `wiki/hardman-ai-faster-slower.md` — Added `[[hardman-cognitive-offloading-paradox]]` to Related pages
- `wiki/index.md` — Added source summary row; added two new Key Themes

**Total pages created**: 1 | **Total pages updated**: 6

---

## 2026-06-14 — Ingestion (2 sources)

**Sources ingested**:
1. `raw/PDF/AIEI_RN01_Jun26.pdf` — Stanford Digital Economy Lab (Erik Brynjolfsson, Director) + ADP Research; Research Note #1, June 2026. Three-component initiative: Canaries Dashboard (25K firms, 4.6M workers, 730+ occupations via ADP payroll), Takeoff Tracker (12 macroeconomic indicators), Adoption Monitor (individual and firm-level AI adoption). Key finding: automation-type AI usage predicts early-career employment decline; augmentation-type usage does not. This is the most current and largest-sample corroboration of the early-career hiring slowdown, with a mechanism-level insight the existing debate was missing.
2. `raw/misc/Mark Zuckerberg Says America Needs 'Hundreds Of Thousands' Of Skilled Tradespeople As Meta Launches Workforce Academy To Provide 'Free Training'.md` — Benzinga/Yahoo Finance, June 11, 2026. Meta's $115M "America's Workforce Academy" for free data center construction training with NCCER credentials. Launch locations: Louisiana, Ohio, Indiana, Texas. Level-Up predecessor: 35,000 applications in first week. Meta Texas: 1,800 peak construction → ~100 permanent roles. Zuckerberg: "hundreds of thousands of skilled tradespeople." Meta cut 8,000 employees (10%) while committing $600B in US infrastructure.

**Pages created**:

*Source summaries*:
- `wiki/stanford-del-ai-economic-indicators.md` — Canaries Dashboard design and findings (25K firms, 4.6M workers; −3.8%/yr vs. +2.0%/yr early-career divergence since ChatGPT; automation ratio predicts decline, augmentation ratio does not; home health aides growing, software developers declining); Takeoff Tracker (7 neutral, 3 mild, 2 strong — TFP neutral, capital share strong, no decisive takeoff); Adoption Monitor (workplace adoption reversals; text generation plateauing; robotics/AV largest expected-vs-current gap); research debate context (Lambert/Schindler, Budget Lab, Johnston/Makridis); relationship table
- `wiki/meta-workforce-academy.md` — America's Workforce Academy design ($115M, free, NCCER + transferable certificate, Louisiana/Ohio/Indiana/Texas); Zuckerberg quote; Level-Up 35,000 applications in week one; Meta Texas 1,800→100 construction/permanent split; simultaneous layoffs and infrastructure investment as "perfect storm" mechanism at named company; source caveat on Benzinga advertising content; relationship table

**Pages updated**:
- `wiki/anthropic-labor-market-index.md` — Added "The Canaries Dashboard: Corroboration and a Mechanism-Level Extension" section: ADP live data corroborates 14% finding; automation/augmentation decomposition offers handle that WFH confound critique does not address; added `[[stanford-del-ai-economic-indicators]]` to Related pages; updated Sources and Last updated
- `wiki/labor-market-polarization.md` — Added "The Canaries Dashboard: Live Employment Data Through April 2026" section: quantified divergence (−3.8%/yr vs. +2.0%/yr); automation/augmentation finding; named occupation examples; Takeoff Tracker TFP neutral; WFH confound implication; added `[[stanford-del-ai-economic-indicators]]` and `[[meta-workforce-academy]]` to Related pages; updated Sources and Last updated
- `wiki/broken-ladder.md` — Added "The Canaries Dashboard: A Subsequent Corroboration (June 2026)" section: live 2026 corroboration; automation/augmentation decomposition as mechanism handle WFH confound critique does not directly address; debate not closed; added `[[stanford-del-ai-economic-indicators]]` to Related pages; updated Sources and Last updated
- `wiki/cte-and-ai.md` — Added "The Meta Workforce Academy: Industry Validation at Scale" section (Zuckerberg quote; $115M; NCCER credentials; 35,000 Level-Up applications; 1,800→100 split; perfect storm juxtaposition); added "Canaries Dashboard: Home Health Aides Are Empirically Growing" section (live ADP data showing home health aide employment increases for youngest workers; −3.8%/yr vs. +2.0%/yr divergence); added `[[meta-workforce-academy]]` and `[[stanford-del-ai-economic-indicators]]` to Related pages; updated Sources and Last updated
- `wiki/nber-data-centers-local-economies.md` — Added "The Meta Texas Case: A Named 2026 Example" section: 1,800→100 ratio as named-project corroboration of NBER's construction-front-loading finding; Zuckerberg "hundreds of thousands" quote; combined NBER+Meta as full picture of AI infrastructure → CTE demand chain; added `[[meta-workforce-academy]]` to Related pages; updated Sources and Last updated
- `wiki/nyt-teens-trade-classes.md` — Added "Corporate Validation: Zuckerberg Confirms the Demand" section: CEO-level confirmation of the demand Bay Area students were betting on; $115M Academy; 35,000 Level-Up applications; student risk arbitrage and executive demand forecasts converging; added `[[meta-workforce-academy]]` to Related pages; updated Sources and Last updated
- `wiki/index.md` — Added 2 new source summary rows (source summaries table and Labor Market Analysis concept section); added 3 new Key Themes (automation vs. augmentation; no macro takeoff but early-career signal real; Big Tech investing in CTE trades training)

**Total pages created**: 2 | **Total pages updated**: 7

---

## 2026-06-18 — Ingestion (1 source)

**Sources ingested**:
1. `raw/misc/Employers step in to fill the AI education gap.md` — Isabel Berwick, FT "Working It" newsletter, June 3, 2026. Reports on SXSW London conversations with IBM global chief impact officer Justina Nixon-Saintil, Mission 44 CEO Jason Arthur, and career consultant Sally Marnan. Central theme: employers beginning to fill the AI skills gap that school curricula cannot keep pace with. Key signals: IBM's "beyond prompt engineering" quality standard; 30M commitment / 22M reached; AI certificates as hygiene factor not differentiator; London AI Campus (Google + Camden Council); employer-led training still in infancy. UK Milburn Review interim report named as government confirmation of entry-level labour market pressure from AI.

**Pages created**:
- `wiki/berwick-employers-ai-education-gap.md` — Source summary; Milburn Review as UK government confirmation of entry-level AI pressure; IBM SkillsBuild model (30M/22M, 1,000 courses, 20 languages, "beyond prompt engineering" quality standard); Mission 44/F1 as STEM engagement vehicle; AI certificate = hygiene factor, not differentiator (Sally Marnan); London AI Campus (Google + Camden Council) as bricks-and-mortar model; employer-led training explicitly in its infancy; equity risk of corporate-led AI literacy infrastructure; relationship table

**Pages updated**:
- `wiki/transferable-skills.md` — Added "AI Certificates as a Hiring Signal: The Hygiene Factor Finding" section: Sally Marnan's finding that AI certs don't move the needle on trust/rapport/making interviewers feel seen; as AI literacy commoditizes, differentiator shifts to human relational qualities; added `[[berwick-employers-ai-education-gap]]` to Related pages; updated Sources and Last updated
- `wiki/stanford-ai-index-education-2026.md` — Added "The Employer Response: Early-Stage Ecosystem" section: IBM/Google/Anthropic as early movers; London AI Campus model; infancy framing; equity risk of corporate-led provision; added `[[berwick-employers-ai-education-gap]]` to Related pages; updated Sources and Last updated
- `wiki/ai-in-k12-education.md` — Added "Employer-Led AI Training: An Emerging but Immature Response" section: IBM/Google early movers; Mission 44 addressing siloed teaching; IBM "beyond prompt engineering" standard; equity implication of selective access (London AI Campus is curated cohort, not universal); added `[[berwick-employers-ai-education-gap]]` to Related pages; updated Sources and Last updated
- `wiki/cte-and-ai.md` — Added "The 'Beyond Prompt Engineering' Employer Standard" section: IBM quality benchmark; 30M/22M commitment; maps to ai-mastery-continuum upper levels; Sally Marnan hygiene factor finding; added `[[berwick-employers-ai-education-gap]]` to Related pages; updated Sources and Last updated
- `wiki/labor-market-polarization.md` — Added Milburn Review (UK government) to "The 'Perfect Storm'" section as government-sourced confirmation of entry-level AI pressure; added `[[berwick-employers-ai-education-gap]]` to Related pages; updated Sources and Last updated
- `wiki/index.md` — Added source summary row; added 2 new Key Themes (prompt engineering as floor; employer-led training in infancy with equity risk)

**Total pages created**: 1 | **Total pages updated**: 6

---

## 2026-06-22 — Ingestion (1 source)

**Sources ingested**:
1. `raw/blog/Microsoft's AI Education Lead Says Job Fear Is Real. Here's The Fix.md` — Dan Fitzpatrick, aieducator.tools, June 22, 2026. Profile interview with Justin Spelhaug, President of Microsoft Elevate — the company's ~$4B, five-year program to credential ~20 million people for the AI economy. Spelhaug validates student AI anxiety (Gallup/Lumina: 47% considered changing majors, 16% already did); names the durable skill as "navigate yourself" (metacognition, not tool-specific competency); cites Microsoft/Digital Promise misplaced confidence research (500 undergrads; confidence climbed, knowledge didn't); takes teacher-first stance citing One Laptop Per Child failure; 2M teachers credentialed by Elevate for Educators in past year; IP/human agency equity argument.

**Pages created**:

*Source summaries*:
- `wiki/spelhaug-microsoft-elevate.md` — Source summary; Gallup/Lumina 47%/16% major-change data; low-hire/low-fire framing; LinkedIn 70% skills change by 2030; "navigate yourself" as the durable skill; metacognitive capabilities that AI won't automate; misplaced confidence trap (Microsoft/Digital Promise ~500 undergrads + CHI 2025 study: more AI trust → less critical thinking); teacher-first principle ("starts with a teacher"); One Laptop Per Child warning; 2M teachers credentialed via Elevate for Educators; IP/human agency equity argument; tensions with Brad Smith's more multi-causal "perfect storm" diagnosis; source and speaker caveats

**Pages updated**:
- `wiki/cognitive-debt.md` — Added "Corporate Research Corroboration: Microsoft's Misplaced Confidence Finding" section: Digital Promise study (~500 undergrads, confidence up, knowledge didn't); CHI 2025 Microsoft Research study (more AI trust = less critical thinking); significance as large-scale corporate corroboration; connection to Zone 3 design (Spelhaug's fix = structured delegation, not passive answering); added `[[spelhaug-microsoft-elevate]]` to Related pages; updated Sources and Last updated
- `wiki/transferable-skills.md` — Added "'Navigate Yourself': The Industry Formulation of Metacognition as the Durable Skill" section: Spelhaug's compressed formulation; writer-to-editor, player-to-coach analogies; metacognitive capabilities AI won't automate; adaptive capacity as structural argument for why transferable skills command growing economic value; honest caveat that this is a wager; added `[[spelhaug-microsoft-elevate]]` to Related pages; updated Sources and Last updated
- `wiki/ai-in-k12-education.md` — Added "Microsoft Elevate: The Largest Employer-Led AI Education Program in the Wiki" section: $4B program; 2M teachers credentialed; 14% of Spain's teachers; "starts with a teacher" governing principle; One Laptop Per Child warning; strongest outcomes when "an agent and a teacher work together"; convergence with evidence-base-ai-k12 systematic review findings on educator-facing AI; added `[[spelhaug-microsoft-elevate]]` to Related pages; updated Sources and Last updated
- `wiki/broken-ladder.md` — Added "Student Behavioral Response: Gallup/Lumina 2026" section: 47% of 3,801 US students considered changing majors; 16% already had; behavioral response to observable career environment regardless of contested causal attribution; connection to NYT teens trade-pivot data; added `[[spelhaug-microsoft-elevate]]` to Related pages; updated Sources and Last updated
- `wiki/index.md` — Added source summary row; added 3 new Key Themes (navigate yourself; misplaced confidence; students changing majors at scale)

**Total pages created**: 1 | **Total pages updated**: 5

---

## 2026-07-02 — Ingestion (4 sources)

**Sources ingested**:
1. `raw/PDF/Fostering-AI-Ready-Building-and-Moving-CTE-Pipelines.pdf` — Sublett, Mason, Rimbach-Jones, Beltran, & Fresard, ERO/Advance CTE/ACTE, March 2025. Building & Moving cluster grouping (Advanced Manufacturing, Construction, Supply Chain & Transportation); 38.9M workers, 26% of US workforce; interview spotlights Nick Goodnight (Ivy Tech), Paul Thurber (Everguard.ai), Tim Sisson (Trane); "toolbelt generation" (Chen 2024, WSJ); least AI-exposed of the four groupings studied.
2. `raw/PDF/Fostering-AI-Ready-Cultivating-Resources-CTE-Pipelines.pdf` — Sublett, Rimbach-Jones, Mason, Beltran, & Fresard, ERO/Advance CTE/ACTE, April 2025. Agriculture and Energy & Natural Resources cluster grouping; interview spotlights Dr. Kevin Wade (McGill, dairy AI), Daniel Goldsmith (Julius Education, green-jobs SOC-code critique), Dr. Ben Hertz-Shargel (Wood Mackenzie, grid AI upskilling); John Deere See & Spray, Cainthus, PAWS/SMART anti-poaching AI; near-national-average AI exposure.
3. `raw/PDF/Fostering-AI-Ready-Caring-for-Communities-CTE-Pipelines.pdf` — Rimbach-Jones, Sublett, Mason, & Fresard, ERO/Advance CTE/ACTE, June 2025. Education, Healthcare & Human Services, Public Service & Safety cluster grouping; interview spotlights Superintendent Michael Matsuda, Dr. Edward Watson (AAC&U), Dr. Jose Bowen (AAC&U, nursing-notes pedagogy), Commander Charlie Epperson (US Coast Guard); Khan Academy's Kristen DiCerbo "human high five" quote; Duke TRINA robot, Rothman Index, ShotSpotter, Corti; the highest-AI-exposure grouping of the four studied.
4. `raw/PDF/Fostering-AI-Ready-Creating-and-Experiencing-CTE-Pipelines.pdf` — Rimbach-Jones, Sublett, Mason, Beltran, & Fresard, ERO/Advance CTE/ACTE, August 2025. Hospitality/Events/Tourism and Arts/Entertainment/Design cluster grouping; interview spotlights Daniel Doppler (QuickText), Robert Morton (Australian Cinematographers Society AI Committee), and Jesse Anglen (Rapid Innovations CEO) — a dissenting voice predicting ~100% knowledge-worker displacement within 5 years; gendered tourism-workforce exposure (54% women); 5-second AI video = 1 hour of microwave energy.

All four reports share identical methodology (AIOE — Felten et al. 2021 — and Task Routinization Index — Acemoglu & Autor 2011) and four-audience recommendation structure (CTE Providers, Industry Partners, Policymakers, Conclusion), enabling direct cross-cluster-grouping comparison. Treated as four separate numbered source ingests per the wiki's established one-source-per-ingest convention.

**Pages created**:

*Concept page*:
- `wiki/ai-occupational-exposure-index.md` — Shared AIOE/Task Routinization Index methodology across all four reports; five cross-report findings (cognitive > physical exposure; education-level gradient; integration ≠ displacement; substitution vs. complementarity; technical vs. transferable skill exposure); cross-cluster-grouping comparison table; limitations

*Source summaries*:
- `wiki/fostering-ai-ready-building-moving.md` — Building & Moving source summary; full AIOE figures for Advanced Manufacturing/Construction/Supply Chain & Transportation; three interview spotlights; "toolbelt generation" term; least-exposed grouping finding
- `wiki/fostering-ai-ready-cultivating-resources.md` — Cultivating Resources source summary; Agriculture and Energy & Natural Resources AIOE figures; three interview spotlights; SOC-code green-jobs classification limitation
- `wiki/fostering-ai-ready-caring-communities.md` — Caring for Communities source summary; Education/Healthcare & Human Services/Public Service & Safety AIOE figures; four interview spotlights; highest-exposure-grouping finding; explicit critique of proposed federal CTE funding cuts
- `wiki/fostering-ai-ready-creating-experiencing.md` — Creating & Experiencing source summary; Hospitality/Events/Tourism and Arts/Entertainment/Design AIOE figures; three interview spotlights including full Jesse Anglen dissenting-voice quote with explicit contradiction framing against the wiki's dominant labor-market narrative; gendered tourism exposure

**Pages updated**:
- `wiki/cte-and-ai.md` — Replaced placeholder "AI Exposure by CTE Cluster" section with real occupation-level data from all four reports (per-grouping exposure ranking, key AIOE figures, education-gradient finding); added "The Fostering AI-Ready CTE Pipelines Series: Occupation-Level Confirmation" section (toolbelt generation cross-reference, nursing-notes pedagogical shift) with "A dissenting view: Jesse Anglen and the contradiction" subsection; added 5 new Related pages; updated Sources and Last updated
- `wiki/relational-economy.md` — Added "A Contested Case Within the Relational Sector: Hospitality's Gendered Exposure" section: hospitality's below-average AIOE score supports the thesis while task-level automation vulnerability and the 54%-women statistic complicate it; added `[[ai-occupational-exposure-index]]` and `[[fostering-ai-ready-creating-experiencing]]` to Related pages; updated Sources and Last updated
- `wiki/labor-market-polarization.md` — Added "Occupation-Level Confirmation: The Fostering AI-Ready CTE Pipelines Series" section: education-credential gradient reproduces inside every cluster grouping regardless of average exposure; Jesse Anglen dissent flagged against the page's core thesis; added 5 new Related pages; updated Sources and Last updated
- `wiki/transferable-skills.md` — Added "Evaluation as the New Production Skill: The Nursing Notes Example" section: Dr. Jose Bowen's good/bad/ugly AI-note pedagogy as a concrete instance of the evaluation-over-production shift, cross-referenced to build/analyze/defend and enter-high-in-the-chain; added `[[ai-occupational-exposure-index]]` and `[[fostering-ai-ready-caring-communities]]` to Related pages; updated Sources and Last updated
- `wiki/index.md` — Added 4 new source summary rows and 1 new concept page row (CTE and Workforce section); added 4 new Key Themes (occupation-level exposure grounding; Jesse Anglen dissent; relational economy stress test; cross-cluster education gradient)

**Total pages created**: 5 | **Total pages updated**: 5

---

## 2026-07-02 — Ingestion (3 sources)

**Sources ingested**:
1. `raw/misc/A.I. Is Reshaping the Economy. Good Luck Measuring How.md` — Ben Casselman, *The New York Times*, July 2, 2026. Meta-level survey of why economists cannot agree on AI's current labor-market effect: conflicting exposure-measure methodologies, outdated federal occupational data (May 2025), and diverging private data sources (Stanford DEL/ADP showing entry-level declines vs. Ramp/Revelio showing heavy AI adopters hiring faster).
2. `raw/misc/Companies Are Throttling Employees' AI Use Because It's Too Expensive.md` — Joseph Cox, *404 Media*, July 2, 2026. Leaked internal communications from Atlassian, Adobe, Amazon, Citi, GitHub, and Accenture documenting enterprise AI-cost throttling: Atlassian AI spend $5M→$15M/month in nine months; Citi disabling Opus 4.6/4.7 and GPT-5.5 access; triggered by GitHub Copilot's June 2026 shift to usage-based billing.
3. `raw/PDF/CEMS AI Report_ Augmented leadership_2026.pdf` — CEMS – The Global Alliance in Management Education (33 business schools, 70+ corporate partners), 2026. Ten workplace takeaways and thirty role-specific insights from seven interviews (ABB, Beko, tesa, American University in Cairo, University of Sydney, Université Catholique de Louvain, Black Door Technology) on AI-age leadership and business education.

A fourth candidate file, `raw/misc/Dept of Labor AI Literacy Framework.md`, was re-checked and confirmed still unextractable (image-only content) — previously logged as skipped on 2026-05-18; not re-ingested.

**Pages created**:

*Source summaries*:
- `wiki/ai-economy-measurement-2026.md` — Casselman/NYT source summary; explains the measurement crisis underlying the wiki's own conflicting exposure-index and labor-data sources; J-curve explanation; federal statistical capacity shrinking; bipartisan Senate data-collection bill
- `wiki/ai-token-costs-throttling.md` — Cox/404 Media source summary; enterprise AI cost-rationing as a new adoption-curve friction not previously represented in the wiki; Accenture irony; implications for small-language-model/cost-tiering literacy
- `wiki/cems-augmented-leadership.md` — CEMS source summary; ten key takeaways; expertise-gap mechanism (Delacour/ABB) as employer-side complement to hiring-decline evidence; cognitive-offloading and metacognition findings as independent adult/corporate-population corroboration of the Abdelghani et al. illusion-of-understanding study; three-institution convergence on oral/process-based assessment design (Léonard, Riemer, plus existing wiki sources); "copilot not autopilot" framing; four skills buckets (Bahrami)

**Pages updated**:
- `wiki/ai-economics-scan-2026.md` — Added `[[ai-economy-measurement-2026]]` and `[[ai-token-costs-throttling]]` to Related pages
- `wiki/illusion-of-understanding.md` — Added `[[cems-augmented-leadership]]` to Related pages
- `wiki/agentivism.md` — Added `[[cems-augmented-leadership]]` to Related pages
- `wiki/co-intelligence.md` — Added `[[cems-augmented-leadership]]` to Related pages
- `wiki/index.md` — Added 3 new source summary rows; added 4 new Key Themes (measurement uncertainty tempering the wiki's own exposure data; enterprise AI cost-rationing as a new adoption friction; CEMS's business-education corroboration of K-12 cognitive-offloading findings; the expertise-gap employer-side mechanism)

**Total pages created**: 3 | **Total pages updated**: 5

---

## 2026-07-07 — Lint audit

**Findings**:
1. **Broken/malformed wiki-links** (fixed): four links used spaces and/or capitalization that didn't match actual filenames, so they rendered as plain text instead of navigable links:
   - `wiki/ai-privacy-and-institutional-adoption.md:20` — `[[Small language models]]` → `[[small-language-models|Small language models]]`
   - `wiki/small-language-models-k12.md:21` — `[[Small language models]]` → `[[small-language-models|Small language models]]`
   - `wiki/small-models-big-support.md:13` — `[[small language models]]` → `[[small-language-models|small language models]]`
   - `wiki/khanmigo.md:63` — `[[learning-performance paradox]]` → `[[building-ai-companions|learning-performance paradox]]` (term is defined on that page, not a standalone page)
2. **No orphan pages** — every content page has at least one inbound link.
3. **No page-format violations** — all 58 content pages have Title/Summary/Sources/Last updated/Related pages. (Initial automated check flagged all older pages for "missing Title" — false positive caused by a UTF-8 BOM preceding the `#` on those files; this is the same cosmetic BOM inconsistency already flagged and deliberately left unfixed in the 2026-05-13 lint audit.)
4. **No new contradictions detected** between pages.
5. **Stale concept gaps carried forward** (unaddressed, awaiting either a dedicated source or explicit go-ahead): standalone **Metacognition** concept page (referenced in 15+ pages); standalone **Agentic AI** concept page.
6. **README source/page counts verified accurate** (41 sources, 58 pages) against actual file count.

**Pages updated**: `ai-privacy-and-institutional-adoption.md`, `small-language-models-k12.md`, `small-models-big-support.md`, `khanmigo.md`

**Total pages created**: 0 | **Total pages updated**: 4

---

## 2026-07-07 — Ingestion (1 source)

**Sources ingested**:
1. `raw/blog/The secret to human 'brilliance' that AI just can't match.md` — Stanford Graduate School of Business news article (news.stanford.edu), June 25, 2026, summarizing Douglas Guilbeault, Spencer Caplan & Charles Yang's *PNAS* research. Satisficing (Herbert Simon) and the Tolerance Principle (originally from language-acquisition linguistics) shown, via two controlled experimental games (Name Game, Mind Reading Game; 24–96 participants), to govern how adults learn social conventions from minimal data via intuitive leaps — structurally distinct from LLM data-maximalist prediction.

**Pages created**:

*Source summary*:
- `wiki/human-brilliance-satisficing.md` — Guilbeault/Stanford GSB source summary; satisficing and Tolerance Principle defined; Name Game and Mind Reading Game experimental results (20–30 rounds to consensus regardless of group size; 25% dissent threshold to overturn consensus); contrast with LLM data-maximalism; explicit caveat that this is a single source with small controlled-game evidence, not yet cross-validated in K-12/CTE settings

*Concept page*:
- `wiki/satisficing-and-tolerance-principle.md` — New concept page defining satisficing and the Tolerance Principle as a pair; why this reframes the "AI has more data, therefore better judgment" assumption; relationship to transferable-skills, agentivism, and relational-economy; limitations section flagging the connections as the wiki's own inference, not claims made by the source research

**Pages updated**:
- `wiki/transferable-skills.md` — Added "A Cognitive-Science Mechanism: Satisficing" section: judgment-under-uncertainty reframed as a specific, identifiable cognitive process rather than vague soft-skill language; added source to Sources; added `[[satisficing-and-tolerance-principle]]` and `[[human-brilliance-satisficing]]` to Related pages; updated Last updated
- `wiki/agentivism.md` — Added paragraph under Reconstructive Internalization (Mechanism 3): satisficing as a possible cognitive account of why reworking AI output into one's own understanding (vs. passively accepting it) produces durable learning; added source to Sources; added `[[satisficing-and-tolerance-principle]]` and `[[human-brilliance-satisficing]]` to Related pages; updated Last updated
- `wiki/index.md` — Added source summary row; added concept page row (Frameworks and Models section); added new Key Theme on human judgment as a categorically different cognitive strategy from LLM prediction

**Total pages created**: 2 | **Total pages updated**: 3

---

## 2026-07-08 — Ingestion (1 source)

**Sources ingested**:
1. `raw/misc/Senate Hearing on Artificial Intelligence and K-12 Education.md` — C-SPAN transcript (auto-generated closed captioning), Senate Health, Education, Labor and Pensions subcommittee hearing, event date June 16, 2026. Chaired by Sen. Tommy Tuberville, ranking member Sen. Lisa Blunt Rochester. Witnesses: Joshua Jones (CEO, QuantHub), Erin Mote (CEO, InnovateEDU / Ed Safe AI Alliance), Cindy Marten (Delaware Secretary of Education, former US Deputy Secretary of Education). Also participating: Senators Banks, Husted, Kaine, Murphy, Armstrong. The wiki's first congressional-hearing source.

**Pages created**:

*Source summary*:
- `wiki/senate-hearing-ai-k12-education.md` — Full hearing summary with source-quality caveat (uncorrected closed captioning; at least two speaker misattributions identified and corrected by context); no-causal-studies finding (Mote); "cognitive surrender" testimony and 80% error-acceptance claim; Delaware's AI Assurance Lab case study; Alabama's Data Scholars program case study (100+ paid internships, semester-cadence curriculum refresh, 20x validation-time reduction); PowerSchool breach (62M students, 9.5M teachers); Five Tech Quality Indicators and "waterfall" regulatory approach (Mote); civil rights harms (dialect-based grading bias, Florida AI Civil Rights Bill); RAYS Act; relationship table mapping hearing findings to 9 existing wiki pages

*Concept page*:
- `wiki/ai-education-policy-and-legislation.md` — New concept page tracking concrete state/federal AI-education policy instruments as distinct from research findings: Delaware's AI Assurance Lab, Alabama's Data Scholars program, Florida's AI Civil Rights Bill, the RAYS Act, and proposed-but-not-yet-codified frameworks (Five Tech Quality Indicators, waterfall regulatory approach); notes the cross-witness federalism consensus (state authority, federal support role); limitations section on single-hearing, advocacy-inflected sourcing

**Pages updated**:
- `wiki/cte-and-ai.md` — Added "Congressional Testimony: A Replicable State CTE Pipeline Model" section: Alabama Data Scholars program as concrete implementation of the cte-futures-aci-webinar's curriculum-cadence argument; added source to Sources; added `[[senate-hearing-ai-k12-education]]` and `[[ai-education-policy-and-legislation]]` to Related pages; updated Last updated
- `wiki/evidence-base-ai-k12.md` — Added "Independent Corroboration: Congressional Testimony" section: Mote's no-causal-studies statement as a second, differently-sourced confirmation of the Stanford SCALE finding; added source to Sources; added `[[senate-hearing-ai-k12-education]]` to Related pages; updated Last updated
- `wiki/ai-privacy-and-institutional-adoption.md` — Added "Congressional Testimony: The Scale of the Data Privacy Problem" section: PowerSchool breach, district cybersecurity incident rate, Five Tech Quality Indicators, waterfall regulatory approach; added source to Sources; added `[[senate-hearing-ai-k12-education]]` and `[[ai-education-policy-and-legislation]]` to Related pages; updated Last updated
- `wiki/ai-sycophancy.md` — Added "'Cognitive Surrender': The Term Enters Federal Policy Discourse" section: Mote's testimony, 80% error-acceptance figure, connection to Nurenberg's cognitive-surrender/offloading distinction and the illusion-of-understanding 71.4% finding; added source to Sources; added `[[senate-hearing-ai-k12-education]]` to Related pages; updated Last updated
- `wiki/ai-and-mental-health.md` — Added "Congressional Attention: Companion Chatbots as the Highest-Risk Category" section: Mote's waterfall-approach testimony on companion/relationship chatbots; Sen. Murphy's neuroscience/age-25 regulatory argument; added source to Sources; added `[[senate-hearing-ai-k12-education]]` and `[[ai-education-policy-and-legislation]]` to Related pages; updated Last updated
- `wiki/middle-path-ai-literacy-nurenberg.md` — Added note that "cognitive surrender" reached federal testimony within roughly a month of this page's ingestion — bottom-up/top-down vocabulary convergence; added source to Sources; added `[[senate-hearing-ai-k12-education]]` to Related pages; updated Last updated
- `wiki/applied-co-intelligence-model.md` — Added "A Working Example: Alabama's Data Scholars Program" section: concrete ACI-model implementation via congressional testimony; curriculum-refresh-cadence specifics (200hrs→10hrs validation, 20x claimed efficiency); added source to Sources; added `[[senate-hearing-ai-k12-education]]` to Related pages; updated Last updated
- `wiki/transferable-skills.md` — Added "Congressional Testimony: A Consensus Skill Definition" section: three witnesses converge on AI literacy as ethics/tool-selection/critical-evaluation/discernment rather than prompting tactics; corroborates berwick-employers-ai-education-gap's "prompt engineering is the floor" finding; added source to Sources; added `[[senate-hearing-ai-k12-education]]` to Related pages; updated Last updated
- `wiki/index.md` — Added source summary row; added new "Policy and Governance" concept-page section with `[[ai-education-policy-and-legislation]]`; added 4 new Key Themes (congressional corroboration of the evidence gap; cognitive surrender's policy-discourse convergence; state-level implementation models; PowerSchool breach as concrete privacy evidence)

**Total pages created**: 2 | **Total pages updated**: 9

---

## 2026-07-09 — Ingestion (2 sources)

**Sources ingested**:
1. `raw/blog/Preparing Students for AI & Data Careers.md` — QuantHub blog (quanthub.com), published July 1, 2026; author Abbie Merker. Update on the 2026 Alabama Data Scholars cohort, previously introduced via congressional testimony in the June 2026 Senate hearing.
2. `raw/PDF/CanariesintheCoalMine_Nov25.pdf` — "Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence," Erik Brynjolfsson, Bharat Chandar & Ruyu Chen (Stanford University / NBER), November 13, 2025. ADP payroll data on 3.5-5 million workers/month through September 2025 — the academic working paper underlying the wiki's existing "Canaries Dashboard" coverage.

**Pages created**:

*Source summaries*:
- `wiki/quanthub-data-scholars-2026-update.md` — 2026 cohort detail: 52 interns/23 organizations; curriculum mapped to 43 internship roles/20 industries/17 skill categories built from actual employer postings; shared Advanced AI Foundations course then Track A (AI & Technology) vs. Track B (Data & Business Analytics); employer skill-demand percentages; rural-access mission
- `wiki/canaries-coal-mine-brynjolfsson.md` — Six facts: (1) 22-25 year-olds in AI-exposed occupations decline sharply (software developers ~20% by Sept 2025) while other ages grow; (2) overall employment grows but youth growth stagnant in exposed occupations; (3) decline concentrated in automative AI usage, not augmentative (Anthropic Economic Index task classification); (4) 15 log-point decline robust to firm-time fixed effects; (5) adjustment via employment not compensation (wage stickiness); (6) robust across tech-exclusion, non-teleworkable-occupation, pre-2022 placebo, college-share, interest-rate-exposure, and gender robustness checks; codified-vs-tacit-knowledge theoretical mechanism (Acemoglu & Autor 2011); non-teleworkable-occupation finding flagged as a direct empirical challenge to broken-ladder's WFH-attribution thesis

**Pages updated**:
- `wiki/stanford-del-ai-economic-indicators.md` — Added note identifying `[[canaries-coal-mine-brynjolfsson]]` as the underlying academic paper for the June 2026 research note's Canaries Dashboard; added source and Related pages link
- `wiki/broken-ladder.md` — Added "A Direct Empirical Challenge: Non-Teleworkable Occupations" section: the Canaries paper's AI-exposure employment decline persists even restricted to non-remote-workable occupations, directly complicating the WFH-attribution thesis; flagged as an open debate per the wiki's contradiction-noting rule; added source and Related pages link
- `wiki/anthropic-labor-market-index.md` — Added cross-reference to the Canaries paper's 16% relative employment decline figure as independent cross-validation of this page's 14% hiring-rate slowdown finding, using different datasets and methodology; added source and Related pages link
- `wiki/relational-economy.md` — Added "Direct Occupation-Level Confirmation: Health Aides" section: young health aides' employment growing faster than older workers' — a measured payroll outcome directly confirming the relational economy thesis; noted tension with the hospitality stress test (direct-care vs. guest-service relational occupations); added source and Related pages link
- `wiki/transferable-skills.md` — Added "A Labor-Economics Mechanism: Codified vs. Tacit Knowledge" section: AI substitutes for codified knowledge more than tacit/experience-based judgment (Acemoglu & Autor 2011), a second independent mechanism alongside the satisficing/Tolerance Principle cognitive-science account; added source and Related pages link
- `wiki/cte-and-ai.md` — Added QuantHub 2026-cohort detail to the existing Alabama Data Scholars section; added "New Occupation-Level Evidence: The Canaries Paper" section covering the automation/augmentation curriculum-design implication and the codified/tacit-knowledge apprenticeship defense; added both sources and Related pages links
- `wiki/applied-co-intelligence-model.md` — Added QuantHub 2026-cohort curriculum mechanics as elaboration of the existing Alabama Data Scholars working example; added source and Related pages link
- `wiki/senate-hearing-ai-k12-education.md` — Added `[[quanthub-data-scholars-2026-update]]` to Related pages
- `wiki/index.md` — Added 2 new source summary rows; added 5 new Key Themes (automation/augmentation as the mechanism-level youth-employment predictor; the non-teleworkable-occupation challenge to WFH attribution; health aides as the relational economy thesis's clearest confirmation; the codified-vs-tacit-knowledge labor-economics mechanism)

**Total pages created**: 2 | **Total pages updated**: 9

---

## 2026-08-12 — Ingestion (1 source)

**Sources ingested**:
1. `raw/PDF/Responsive_By_Design_August_26_FINAL.pdf` — "Responsive by Design: Integrating Artificial Intelligence Across the National Career Clusters® Framework," Advance CTE (Janeva Wilson, with Dan Hinderliter, Kate Kreamer, and the CTE Futures team: Cameron Sublett, Lauren Mason, Dani Rimbach-Jones, Karina Beltran, Matias Fresard), August 2026. Companion resource to *The Connected Path* (CTE Connects) mapping illustrative AI-use examples across all 16 Career Clusters/6 Cluster Groupings, plus a four-part state implementation strategy.

**Pages created**:

*Source summary*:
- `wiki/responsive-by-design-career-clusters.md` — Full summary: qualitative (non-AIOE-scored) coverage of all six Cluster Groupings including the two the "Fostering AI-Ready" series has not yet measured; the four state implementation strategies (statewide guidance, educator PD, industry partnerships, cross-sector conversations); a flagged Cluster Grouping naming/structure discrepancy against the February 2026 CTE Futures webinar's account of the framework

*Concept page*:
- `wiki/career-clusters-financial-business-digital.md` — New concept page: the wiki's first content, however qualitative, on the Financial Services, Management & Entrepreneurship, Marketing & Sales, and Digital Technology Career Clusters; notes what's still missing (no AIOE scores, no named interview subjects, no cluster-specific recommendations) pending a future quantitative report

**Pages updated**:
- `wiki/ai-occupational-exposure-index.md` — Added "Qualitative coverage of the two remaining groupings" section noting the new source fills the previously-flagged Managing & Connecting/Digital Technology gap qualitatively but not quantitatively; added source and Related pages links
- `wiki/applied-co-intelligence-model.md` — Added "A Framework Reference Point for a Companion Resource" section: the new report cites the ACI model's AI-mastery definition directly, confirming it as the CTE Futures team's default framing device across their output; added Related pages links
- `wiki/cte-and-ai.md` — Updated the National Career Clusters Framework description to reflect the new report's six-grouping structure (Investing in the Future, Connecting & Supporting Success replacing Managing & Connecting); added a flagged naming/structure discrepancy note against the February 2026 webinar's crosscutting-Digital-Technology account; added "First Coverage of Financial Services, Business, and Digital Technology Clusters" section; added source and Related pages links; updated Last updated
- `wiki/fostering-ai-ready-building-moving.md`, `wiki/fostering-ai-ready-cultivating-resources.md`, `wiki/fostering-ai-ready-caring-communities.md`, `wiki/fostering-ai-ready-creating-experiencing.md` — Each added a one-line cross-reference to the new companion resource and a Related pages link
- `wiki/cte-futures-aci-webinar.md` — Added Related pages link to the new source, which is now the point of contrast for the framework-naming discrepancy first documented on this page
- `wiki/index.md` — Added 1 new source summary row and 1 new concept-page row; added 2 new Key Themes (the two-thirds-quantitative state of the Career Clusters exposure map; the Cluster Grouping naming inconsistency across the wiki's own CTE Futures/Advance CTE sources)

**Total pages created**: 2 | **Total pages updated**: 7

---

## 2026-08-12 — Update ingestion (1 source, revised version)

**Sources ingested**:
1. `raw/PDF/Canaries_August2026.pdf` — Brynjolfsson, Chandar & Chen (Stanford/NBER), August 2026 update to "Canaries in the Coal Mine?" (previously ingested as source 45, November 2025 vintage). Extends the ADP payroll panel through June 2026; revises the headline early-career employment figure; adds new mechanism, heterogeneity, and external-validity sections.

**Pages updated** (no new pages — this is a version update to an existing source, per the wiki's ingest workflow):
- `wiki/canaries-coal-mine-brynjolfsson.md` — Substantially rewritten to reflect the August 2026 vintage: headline figure revised from 16% relative decline to 19% "kept-pace" shortfall (still widening monthly); added "Fact 3" (divergence trajectory/pre-trend discussion), gender/regional/state-adoption-tier heterogeneity, external-validity comparison to CPS/ACS, a new self-reported estimate-drift transparency section, and the LLM-based (not proxied) codified/tacit knowledge measurement. Added the new direct replication of the Lambert & Schindler WFH specification, which reverses inside ADP data. Preserved the health-aides cross-reference to [[relational-economy]] from the prior vintage.
- `wiki/broken-ladder.md` — Added "August 2026 Update: A Direct Replication of This Page's Own Specification" section: the Canaries update runs Lambert & Schindler's identical joint-treatment specification inside ADP data and finds the AI coefficient grows while the WFH coefficient shrinks — the opposite pattern from L&S's own Revelio-based result; flagged as an unresolved methodological puzzle (same specification, opposite conclusion, different data source) rather than adjudicated; added source and updated Last updated
- `wiki/stanford-del-ai-economic-indicators.md` — Added note that the Canaries paper's August 2026 update is now the more current data vintage (June 2026 vs. this dashboard's April 2026 cutoff) and supersedes the 16% figure; added source and updated Last updated
- `wiki/anthropic-labor-market-index.md` — Updated the cross-reference to cite the revised 19% figure alongside the original 6-16% range; added source and updated Last updated
- `wiki/relational-economy.md` — Updated the health-aides cross-reference to note the finding is unchanged and reconfirmed across both paper vintages; added source and updated Last updated
- `wiki/transferable-skills.md` — Added detail on the LLM-based codified/tacit measurement and the education-control asymmetry (tacit effect survives, codified effect does not); added source and updated Last updated
- `wiki/cte-and-ai.md` — Updated the "New Occupation-Level Evidence" section with the revised 19% figure, the complementarity-driven employment gain for experienced workers, and the external-validity caution; added source
- `wiki/satisficing-and-tolerance-principle.md` — Added reciprocal Related pages link to [[canaries-coal-mine-brynjolfsson]]
- `wiki/index.md` — Updated the source summary row and three Key Themes entries to reflect the revised 19% figure, the WFH-specification-reversal finding, and the LLM-measured codified/tacit asymmetry

**Total pages created**: 0 | **Total pages updated**: 9

---

## 2026-08-23 — Ingestion (3 sources)

**Sources ingested**:
1. `raw/misc/Goldman studied where AI is squeezing labor markets. Here's what it found.md` — CNBC (Jenny Lee, Aug 19, 2026) summarizing a Goldman Sachs research note: cross-country occupational employment analysis (US, Germany, Australia, Canada, France, UK) combined with 11 AI-adoption surveys.
2. `raw/misc/The College Degrees Considered Safest From AI Disruption.md` — Forbes (Sarah Hernholm, Aug 17, 2026): 15 "AI-resistant" college majors, BLS-projection-sourced, plus a durable-skills framework.
3. `raw/misc/Young adults in the U.S. are increasingly wary of AI, concerned it will take jobs.md` — Pew Research Center (Colleen McClain, Aug 18, 2026): multi-year (2021-2026) nationally representative survey on AI sentiment and job-loss belief, broken out by age.

**Pages created**:

*Source summaries*:
- `wiki/goldman-sachs-ai-labor-squeeze.md` — Cross-country occupational evidence: call centers 27-39% below trend across US/Canada/Germany; entry-level workers bear a 2-6x AI-exposure hiring-growth drag versus the broader workforce; 15-20% AI adoption across developed economies. Framed as the wiki's first non-US, non-academic corroboration of its ADP/Anthropic labor-market evidence base.
- `wiki/safest-college-degrees-forbes.md` — 15 "safe" majors (nursing, computer science, accounting, civil/mechanical/electrical engineering, physical therapy, cybersecurity, data science, K-12 education, finance, healthcare administration, HR management, construction management, social work) with BLS wage/growth data; recent-grad unemployment at 5.6% vs 4.2% overall (NY Fed, Q2 2026); nine-skill durable-skills framework converging with the wiki's existing transferable-skills page.
- `wiki/pew-young-adults-ai-anxiety.md` — Multi-year AI sentiment trend: 52% of US adults more concerned than excited about AI (up from 37% in 2021); adults under 30 the only age group whose concern is still rising (31%→55%, 2021-2026); 71% now believe AI will reduce jobs (up from 64% in 2024), with under-30s converging with/exceeding older cohorts on this view.

**Pages updated**:
- `wiki/canaries-coal-mine-brynjolfsson.md` — Added "An Independent Cross-Country Corroboration" section citing the Goldman findings as directional confirmation of the automation mechanism outside the US; added source and Related pages link
- `wiki/anthropic-labor-market-index.md` — Added Goldman cross-country entry-level multiplier as corroboration of the 14% hiring-rate finding; added source and Related pages link
- `wiki/broken-ladder.md` — Added the Forbes 5.6%-vs-4.2% recent-grad unemployment statistic as a precise, federally sourced figure for the page's central empirical claim; added the Pew attitudinal-confirmation section adjacent to the existing Gallup/Lumina behavioral evidence; added all three sources and Related pages links; updated Last updated
- `wiki/ai-economy-measurement-2026.md` — Added "A New Corroborating Signal from Outside the US Data Ecosystem" section noting Goldman's cross-country replication as evidence the directional finding isn't a single-country data artifact; added source and Related pages links; updated Last updated
- `wiki/nyt-teens-trade-classes.md` — Added "Attitudinal Confirmation from a National Survey" section pairing this page's behavioral evidence with Pew's stated-attitude data; added source and Related pages links; updated Last updated
- `wiki/transferable-skills.md` — Added "Independent Convergence" section noting the Forbes durable-skills list matches this page's framework almost exactly, plus the NACE 90%-critical-thinking employer-survey figure; added source and Related pages link; updated Last updated
- `wiki/cte-and-ai.md` — Added "Three Independent August 2026 Corroborations" section synthesizing all three new sources against the page's existing CTE labor-market claims; added sources and Related pages links; updated Last updated
- `wiki/index.md` — Added 3 new source summary rows; added 3 new Key Themes (international replication of the entry-level exposure penalty; the college wage-security-premium inversion now has a precise federal statistic; stated attitude now confirms revealed behavior on young-adult AI anxiety)

**Total pages created**: 3 | **Total pages updated**: 7

---

## 2026-08-28 — Ingestion (2 sources)

**Sources ingested**:
1. `raw/PDF/One Click Away.pdf` — Oreopoulos & Low (NBER Working Paper 35620, August 2026): the largest and longest randomized controlled trial of an AI tutor (Khanmigo) in public schools to date — two years, 18 Tennessee middle schools, 53 randomized clusters, message-level engagement data matched to exercise logs.
2. `raw/blog/Applied Co-Intelligence_ How Three CTE Programs Keep Humans at the Center of AI.md` — CTE Futures blog (Cameron Sublett, August 27, 2026): first real-world implementation case studies of the Applied Co-Intelligence model at three Tennessee institutions.

**Pages created**:

*Source summaries*:
- `wiki/one-click-away-khanmigo-rct.md` — Full summary: Khanmigo's achievement effect (0.06-0.08 SD/year) statistically indistinguishable from Khan Academy without AI assistance; engagement (not access) is the binding constraint — median student engaged the tutor substantively in only ~1 of 7 messages; the rigorous causal confirmation of the wiki's existing "Khanmigo non-event" narrative; mechanism analysis tying the finding to [[agentivism]] and [[building-ai-companions]]; cost-effectiveness ($15/student/year) attributed to structured practice, not conversational AI
- `wiki/aci-three-cte-programs.md` — Full summary: Walters State (agriculture, AI-literacy gains without sacrificing subject-matter learning), TCAP Upper Cumberland (welding, AI feedback triggering unplanned cross-departmental collaboration), Jackson State (three-pronged institution-wide rollout with a public AI Summit); flagged evidentiary caveat (no comparison-group designs, CTE Futures' own promotional content); drawn contrast against the Khanmigo RCT's engagement-optional design

**Pages updated**:
- `wiki/khanmigo.md` — Added "The Causal Confirmation: A Two-Year Randomized Trial" section; added source and Related pages link; updated Last updated
- `wiki/sal-khan-khanmigo-limits.md` — Added "The Randomized-Trial Confirmation" section connecting DiCerbo's qualitative account to the RCT's quantified engagement data; added source and Related pages link; updated Last updated
- `wiki/ai-tutoring.md` — Added "The Largest Field RCT of an AI Tutor: Engagement as the Binding Margin" section reframing the "does AI tutoring work" question as two separable claims; added source and Related pages link; updated Last updated
- `wiki/agentivism.md` — Added paragraph citing the RCT as field-scale quantified confirmation of the epistemic-monitoring mechanism; added source and Related pages link; updated Last updated
- `wiki/evidence-base-ai-k12.md` — Added cross-reference noting the RCT tests this report's tutoring-design conclusions at far larger scale; added Related pages link
- `wiki/applied-co-intelligence-model.md` — Added "Three Real-World Implementation Case Studies" section plus the Khanmigo-RCT contrast; added both sources and Related pages links; updated Last updated
- `wiki/cte-futures-aci-webinar.md` — Added "Implementation Made Concrete" section connecting the CLNA mechanism to Jackson State's AI Summit; added source and Related pages link; updated Last updated
- `wiki/cte-and-ai.md` — Added "Real-World ACI Implementation, and a Contrasting AI-Tutoring RCT" section; added both sources and Related pages links; updated Last updated
- `wiki/index.md` — Added 2 new source summary rows, 2 new concept-page rows; added 2 new Key Themes (the Khanmigo non-event's field-RCT causal confirmation; the engagement-optional vs. engagement-embedded AI design contrast)

**Total pages created**: 2 | **Total pages updated**: 9

---

## 2026-09-23 — Ingestion (2 sources)

**Sources ingested**:
1. `raw/PDF/Gradiating into Disruption.pdf` — Orr, Tucker & Warren (U.S. Census Bureau, CES Working Paper 26-56, September 2026): event-study DiD on 6.7M bachelor's graduates (PSEO linked to LEHD) with AI exposure assigned by college major; most-exposed decile lost 5pp initial employment and ~13% initial earnings post-ChatGPT; half the earnings loss via sectoral downgrading into retail/food service; robust to WFH and graduate-supply explanations
2. `raw/PDF/No+Country+for+Young+Grads+V_Final7.29.25+(1).pdf` — Levanon, Sigelman et al. (Burning Glass Institute, July 2025): descriptive report on deteriorating young-graduate outcomes; "Expertise Upheaval" framework (Growth vs. Mastery Roles, "Flipped Pyramid"); four interlocking forces (AI, lean staffing, risk aversion, Graduate Glut)

**Pages created**:

*Source summaries*:
- `wiki/graduating-into-disruption-census.md` — Full summary: data/design, six main findings with horizon table, alternative explanations tested (WFH, oversupply, self-employment/grad school, monetary policy), literature reconciliation, three mechanisms including grade-signal erosion, limitations, CTE implications
- `wiki/no-country-young-grads-burning-glass.md` — Full summary: core paradox and headline statistics, four interlocking forces, explicit contradiction section (Graduate Glut vs. Census supply analysis; attribution debate), CTE implications

**Pages updated**:
- `wiki/broken-ladder.md` — Added "A Third Test, in Census Administrative Data" section: second independent dataset where the AI effect survives the L&S WFH specification
- `wiki/canaries-coal-mine-brynjolfsson.md` — Added "Independent Confirmation in Census Graduate Data" section; reconciles Fact 6 (no base-pay effect) with Census earnings effect via sectoral sorting
- `wiki/labor-market-polarization.md` — Added "Entry-Level Disruption at the Point of Graduation" section with flagged Graduate Glut contradiction
- `wiki/cte-and-ai.md` — Added "The Bachelor's Pipeline Under Strain" section with three CTE implications
- `wiki/columbia-cs-ai-disruption.md` — Added causal labor-market evidence for CS majors
- `wiki/safest-college-degrees-forbes.md` — Added corroboration/context section (concentration-of-exposure refinement)
- `wiki/cognitive-debt.md` — Added grade-signal erosion as a labor-market consequence
- `wiki/goldman-sachs-ai-labor-squeeze.md` — Added domestic causal complement section
- `wiki/index.md` — Added 2 source summary rows, 2 Labor Market Analysis rows, 2 Key Themes

**Contradiction flagged**: Burning Glass's "Graduate Glut" driver vs. Census finding that supply in the most-exposed majors was absorbed until ChatGPT (noted on both new pages and `labor-market-polarization.md`; not resolved).

**Total pages created**: 2 | **Total pages updated**: 9

---

## 2026-09-23 — Lint and fixes; new synthesis page

**Lint run** (75 pages): no broken links, no orphans, all pages indexed, filenames compliant. Findings reported to the user: 2 contradictions, 4 outdated claims, 3 missing concept pages, 13 pages lacking inline citations, 44 pages with a UTF-8 BOM (cosmetic).

**Fixes applied (lint items 1–4)**:
1. *Degree-advantage "inversion" claim corrected* — the 5.6% vs. 4.2% comparison mixes age groups; age-matched Burning Glass data show the degree's unemployment advantage narrowed to a 30-year low, not reversed. Updated `wiki/safest-college-degrees-forbes.md` (two places, added source), the `wiki/index.md` Key Theme, and `README.md`.
2. *Broken Ladder summaries brought current* — added notes that the ADP (Aug 2026) and Census (Sep 2026) replications reversed Lambert & Schindler's result, in the `wiki/index.md` row, `wiki/cte-and-ai.md`, `wiki/stanford-del-ai-economic-indicators.md` (added sources), and `README.md`.
3. *"Zero high-quality U.S. K-12 causal studies" qualified* as "at the time of review," noting that the Khanmigo RCT has since partly filled the gap, in the `wiki/index.md` row, `wiki/ai-tutoring.md`, and `wiki/ai-agents-k12-meta-analysis.md`.
4. *Senate hearing testimony* — added a dated "Later update" note and a comparison-table qualifier in `wiki/senate-hearing-ai-k12-education.md` (testimony concerned long-term effects, so it is partly, not fully, superseded).

**Pages created**:
- `wiki/entry-level-labor-market.md` — Synthesis page (lint item 7): evidence table across nine sources, what is settled, what is contested (AI vs. WFH, magnitude, Graduate Glut contradiction, "inversion," persistence), five mechanisms, behavioral responses, CTE implications

**Pages updated for the synthesis page**: synthesis pointers added at the top of `labor-market-polarization`, `cte-and-ai`, `broken-ladder`; Related-pages links added to those plus `canaries-coal-mine-brynjolfsson`, `graduating-into-disruption-census`, `no-country-young-grads-burning-glass`, `anthropic-labor-market-index`, `stanford-del-ai-economic-indicators`, `goldman-sachs-ai-labor-squeeze`, `bcg-ai-reshapes-jobs`, `safest-college-degrees-forbes`; `wiki/index.md` row added under Labor Market Analysis.

**Total pages created**: 1 | **Total pages updated**: 17

---

## 2026-09-23 — Lint fix: inline citations (lint item 10)

Added inline `(source: filename)` citations to the 13 pages that relied only on their Sources header: `aci-three-cte-programs`, `one-click-away-khanmigo-rct`, `sal-khan-khanmigo-limits`, `your-brain-on-chatgpt`, `apocalypse-no-galloway`, `pew-young-adults-ai-anxiety`, `ai-economics-scan-2026`, `ai-agents-k12-meta-analysis`, `career-clusters-financial-business-digital`, `cte-futures-aci-webinar`, `fostering-ai-ready-caring-communities`, `fostering-ai-ready-creating-experiencing`, `responsive-by-design-career-clusters`.

**Method**: each paragraph, list, table, and quote was reviewed and attributed to the raw file it draws from (213 citations in total). Claims drawn from a *different* source than the page's own were cited to that source (e.g., Anthropic's 14% figure on the Galloway page; the Stanford SCALE finding on the meta-analysis page). The wiki's own synthesis and commentary paragraphs were deliberately left uncited, since they are interpretation rather than sourced claims. A run of adjacent list items from one source carries a single citation on its last item. Wording was not changed. All 18 cited filenames were verified to exist in `raw/`.

**Headers**: where a page now cites a source not listed in its **Sources** line, that source was added (13 pages); Last updated set to 2026-09-23.

**Lint result after fix**: 0 pages without inline citations; no broken links; no orphans.

**Total pages created**: 0 | **Total pages updated**: 13

---

## 2026-09-26 — Ingestion (3 sources)

**Sources ingested**:
1. `raw/PDF/HowDoesAIChangeLaborDemand.pdf` — Chandar & Klein Teeselink (Stanford/KCL, September 20, 2026): instrumented matched event study of firm AI adoption across 41 countries (Revelio: 1.25B postings, 154M records). Junior share −1.9pp at adopting foreign affiliates, driven by senior growth (+6.7%) rather than junior cuts (−2.5%, not significant); total employment +3.3% (marginal); 23 of 31 countries negative; model shows adopter-vs-non-adopter and aggregate effects can differ in sign
2. `raw/misc/AI was supposed to hit new grads hard. So far, unemployment data says otherwise..md` — Ars Technica (Orland, September 25, 2026) on Fairlie & Wu (CESifo): summer 2026 recent-grad unemployment 7.3%, within the 2022–24 range; no significant differences vs. comparison groups or by AI exposure. Secondhand summary; the paper itself not ingested
3. `raw/misc/Career pathways are growing but evidence isn’t.md` — Fast Company op-ed (Schapiro, Alliance for Learning Innovation, August 19, 2026): career-connected learning evidence gap; Nebraska/South Dakota REL Central CTE study; three federal recommendations. Advocacy source

**Pages created**:
- `wiki/ai-labor-demand-41-countries.md` — Full summary: adoption-based design, three-force model, pooled findings table, cross-country and heterogeneity results, robustness, limitations (LinkedIn under-represents trades), CTE implications
- `wiki/cesifo-recent-grads-unemployment.md` — Summary with explicit contradiction section and outcome-based reconciliation; NY Fed 5.6% vs. CESifo 7.3% explained as season/definition differences
- `wiki/career-pathways-evidence-gap.md` — Summary: work-based learning measurement inconsistency, Nebraska study and its earnings-data wall (with causal caveat), ALI recommendations, links to Census PSEO linkage

**Pages updated**:
- `wiki/entry-level-labor-market.md` — Two evidence-table rows; new "September 2026 Additions" section (top-loaded ladder refinement; flagged CESifo contradiction; thin evidence on alternative routes)
- `wiki/canaries-coal-mine-brynjolfsson.md` — Companion adoption study (shared author noted) and unemployment counter-signal
- `wiki/broken-ladder.md` — Adoption-based design on the same Revelio data; matching absorbs remote-work scope
- `wiki/graduating-into-disruption-census.md` — Reconciliation with CESifo; within-occupation junior shift in computer/math
- `wiki/labor-market-polarization.md` — Seniority recomposition within occupations
- `wiki/goldman-sachs-ai-labor-squeeze.md` — Cross-country evidence extended to 41 countries
- `wiki/ai-economy-measurement-2026.md` — Continuing disagreement plus the adopter-vs-aggregate framework
- `wiki/cte-and-ai.md` — Three-bullet September 2026 section
- `wiki/cte-futures-aci-webinar.md` — Evidence-gap obstacle made concrete
- `wiki/ai-education-policy-and-legislation.md` — ALI federal R&D/data proposals; Nebraska appropriation
- `wiki/index.md` — 3 source summary rows, 3 concept rows, 2 Key Themes

**Contradiction flagged**: CESifo's null recent-grad unemployment result (including by AI exposure) vs. Canaries, Census, and the 41-country study (noted on `cesifo-recent-grads-unemployment`, `entry-level-labor-market`, `canaries-coal-mine-brynjolfsson`, `graduating-into-disruption-census`; not resolved).

**Total pages created**: 3 | **Total pages updated**: 11

---

## 2026-09-26 — Lint and fixes; new work-based learning page

**Lint run** (77 content pages): no broken links, no orphans, all pages indexed, every page has inline citations. Findings: filename mismatches in citations, an undercounted README, overstated entry-level claims, stale Canaries figures, and carried-over items (ai-in-k12-education missing the Khanmigo RCT, missing concept pages, BOMs).

**Fixes applied**:
1. *Citation filenames matched to `raw/`* — 44 citations on 16 pages used straight apostrophes where the raw filenames use curly ones (six files). While verifying, found 94 more citations on 26 pages using abbreviated names (e.g., "Applied-Co-Intelligence PDF", "Columbia CS article", "The education of Sal Khan.md"); these were expanded to exact filenames, inside `(source: …)` citations only. A survey cited as if it were a raw file (American College Learner Freedom, Progress and Flourishing) is now cited via the ACI report that reports it (`applied-co-intelligence-report`, `cte-and-ai`). All `(source: …)` citations now match a `raw/` filename.
   - Note on an earlier log entry: the entry recording `raw/Why the 'Middle Path' of AI Literacy…` as unreadable reflects the file's original name and location at the time; it was later ingested as `raw/blog/Why the Middle Path of AI Literacy May Be the Future of English Class.md` (see the following entry). No correction needed; noted here because the lint flagged the old path.
2. *README counts corrected* — the wiki has 77 content pages, not 75; a page-count filter had excluded `anthropic-labor-market-index` and `ai-occupational-exposure-index`. Sources restated as 58 source documents (57 distinct works; the Canaries paper is present in two versions). **Counting rule going forward**: pages = all `wiki/*.md` except `index.md` and `log.md`; sources = files in `raw/`.
4. *Entry-level "settled" claims softened* — `entry-level-labor-market` section retitled "What most sources agree on," with a September 2026 qualifier on point 1 citing the 41-country and CESifo findings; matching `index.md` wording updated.
5. *README "hiring decline is real"* reworded to "widely documented in hiring and employment data, though not (yet) in graduate unemployment."
6. *Stale Canaries 16% figure* labeled as the November 2025 version with the August 2026 19% figure added (README, `labor-market-polarization`). `anthropic-labor-market-index` already stated both and was left unchanged.

**Pages created**:
- `wiki/work-based-learning.md` — Concept page: definition and continuum, why AI raises the stakes (five mechanisms), models table, the design problem AI creates inside WBL, the evidence problem, CTE implications

**Pages updated for the new page**: pointers in `entry-level-labor-market`, `career-pathways-evidence-gap`, `cte-and-ai`; Related-pages links in those plus `quanthub-data-scholars-2026-update`, `meta-workforce-academy`, `cems-augmented-leadership`, `no-country-young-grads-burning-glass`, `ai-labor-demand-41-countries`, `berwick-employers-ai-education-gap`, `ai-education-policy-and-legislation`; `index.md` row under CTE and Workforce.

**Total pages created**: 1 | **Total pages updated**: 38 content pages plus index.md (mostly citation-filename corrections)

---

## 2026-10-18 — Ingestion (1 source)

**Sources ingested**:
1. `raw/blog/How employment is changing at Anthropic.md` — Wilmers, Catipon, Massenkoff & McCrory (Anthropic Institute, October 16, 2026): internal case study of AI's effect on work at Anthropic. Junior share of technical hires 27%→9% (staff 21%→14%); agent hours 6x employee hours; code commits per engineer 5x; agents idle ~80% awaiting humans; meta-work 10%→22%; hiring shifts to autonomy/judgment; employer practices and their limits. Interested single-firm source. (The first clip of this file was truncated at 601 bytes; the user re-saved it in full before ingestion.)

**Pages created**:
- `wiki/employment-at-anthropic.md` — Full summary with explicit interested-source and single-firm caveats; labor demand table; productivity (with adoption-selection caveat); attention bottleneck; what stays human; hiring shifts; employer practices and their stated limit; relationship table; CTE implications

**Pages updated**:
- `wiki/entry-level-labor-market.md` — Evidence-table row; "October 2026: A Single-Firm View from the Frontier" section
- `wiki/ai-labor-demand-41-countries.md` — Single-firm illustration of the seniority shift and labor-expanding channel
- `wiki/anthropic-labor-market-index.md` — Same authors' internal study vs. this paper's tentative economy-wide finding
- `wiki/hardman-ai-faster-slower.md` — Human-review bottleneck measured inside an AI-native firm
- `wiki/transferable-skills.md` — Hiring scorecards shifting to autonomy and judgment
- `wiki/work-based-learning.md` — Training-ground problem in the employer's own words
- `wiki/cems-augmented-leadership.md` — Expertise gap inside Anthropic
- `wiki/cte-and-ai.md` — Clerical-light growth, hiring for judgment, skill erosion
- `wiki/ai-education-policy-and-legislation.md` — Employer practices and their limits; retraining/income-support call
- `wiki/index.md` — 1 source summary row, 1 concept row, 1 Key Theme

**Total pages created**: 1 | **Total pages updated**: 10

---

## 2026-10-28 — Ingestion (2 sources)

**Sources ingested**:
1. `raw/misc/AI could displace one in 11 workers, Goldman says, but the layoffs ar….md` — Fortune (October 23, 2026, archived) on a Goldman Sachs note by Joseph Briggs: up to 9% of US workers displaced over the AI transition (15% productivity assumption), concentrated in recessions; routine-job share falls in recession steps; 25 past occupations lost 25% of employment over five years, mainly via separations; current headwind modest. Secondhand account of a forecast
2. `raw/blog/Is your organisation at risk of 'experience debt' from AI_.md` — HCA Magazine (Tilo, October 27, 2026) on Dayforce's 17th Pulse of Talent survey (~7,000 respondents, six countries): "experience debt"; 65% losing ability to do tasks AI now does; 68% losing skills unaware; 27% have time to develop. Self-reported, vendor source, respondents unspecified

**Pages created**:
- `wiki/goldman-ai-displacement-cyclical.md` — Forecast and derivation, cyclical-timing finding, 25-occupation history, flagged layoffs-vs-hiring tension with Canaries, why impact is limited so far, Amodei's Jevons shift, relationship table, CTE implications
- `wiki/experience-debt-dayforce.md` — Concept and survey findings with caveats, cross-source mechanism table, experience debt vs. cognitive debt distinction, CTE implications

**Pages updated**:
- `wiki/goldman-sachs-ai-labor-squeeze.md` — Goldman's cyclical follow-up
- `wiki/entry-level-labor-market.md` — Evidence-table row; "October 2026: The Recession Test and Experience Debt" section
- `wiki/cesifo-recent-grads-unemployment.md` — Recession timing as an explanation for the unemployment null
- `wiki/canaries-coal-mine-brynjolfsson.md` — Flagged tension: historical displacement via separations vs. current hiring channel
- `wiki/labor-market-polarization.md` — Routine jobs disappear in recession steps
- `wiki/ai-economy-measurement-2026.md` — Gross job losses vs. unemployment
- `wiki/ai-job-apocalypse-klein.md` — Amodei turns to the Jevons paradox
- `wiki/nber-data-centers-local-economies.md` — AI construction hiring offsets AI-exposed losses nationally
- `wiki/work-based-learning.md`, `wiki/cems-augmented-leadership.md`, `wiki/cognitive-debt.md` — Experience debt cross-references (cognitive-debt page marks it as a parallel concept, not corroboration)
- `wiki/employment-at-anthropic.md` — Experience debt; Amodei's public framing alongside the internal data
- `wiki/cte-and-ai.md` — Recession test and experience debt
- `wiki/index.md` — 2 source summary rows, 2 concept rows, 2 Key Themes

**Tension flagged**: Goldman's historical finding that displacement runs through separations vs. Canaries' finding that current AI effects run through reduced hiring (noted on `goldman-ai-displacement-cyclical`, `canaries-coal-mine-brynjolfsson`, `entry-level-labor-market`; reconciliation offered as the wiki's inference, not resolved).

**Total pages created**: 2 | **Total pages updated**: 14

---

## 2026-10-28 — Lint fixes and new concept page

**Lint fixes applied** (items 1-3 of the 2026-10-28 lint):
1. `wiki/bcg-ai-reshapes-jobs.md` — Dated update qualifying the "software headcount rose" example: total headcount grew while entry-level hiring into software fell (Census graduate study, 41-country study, Anthropic). Framed as a qualification, not a contradiction; the Amplified-for-seniors / Divergent-for-entrants reading is marked as wiki inference. `README.md` — matching clause added to the "Only 12% of US jobs" paragraph
2. `wiki/entry-level-labor-market.md` and `wiki/index.md` — "eight sources" corrected to "thirteen" (matches the evidence table)
3. `wiki/ai-in-k12-education.md` — Khanmigo RCT added to The Evidence Gap (first large US K-12 randomized trial) and to Lessons from Khanmigo; source header and related links updated

**Pages created**:
- `wiki/learning-performance-paradox.md` — Concept page: definition, work AI vs. learning AI, evidence table (Bastani, Fischer, Kosmyna, Socratic-chatbot studies, prompt guardrails), where the evidence is less clean (Khanmigo RCT shows help-avoidance rather than over-reliance; Zone 3 design), workplace/hiring-signal/organizational analogs, relation to cognitive debt, agentivism, illusion of understanding, CTE implications (marked as wiki inference)

**Pages updated** (related link to the new page): building-ai-companions, cognitive-debt, agentivism, ai-tutoring, evidence-base-ai-k12, graduating-into-disruption-census, one-click-away-khanmigo-rct, khanmigo, hardman-ai-faster-slower, experience-debt-dayforce, work-based-learning, illusion-of-understanding, cte-and-ai, ai-in-k12-education; `wiki/index.md` (concept row); `README.md` (page count 81 → 82)

**Total pages created**: 1 | **Total pages updated**: 18

---

## 2026-10-28 — Kosmyna quoting-figure discrepancy resolved

**Checked against**: `raw/PDF/Your Brain on ChatGPT.pdf` (pp. 31-32, 46-47, 147, 150)

**Finding**: Not a contradiction. The 83% figure is the full LLM group's Session 1 rate of being unable to quote their essay (15/18; 0/18 quoted correctly; Search Engine and Brain-only groups 2/18 each unable). The 78% figure is Session 4: the 9 participants reassigned from ChatGPT to no tools, 7 of whom failed to quote anything (1/9 quoted correctly; the reverse-switch group showed 11% and 78%). Pages cited one or the other without saying which session or sample.

**Pages updated**:
- `wiki/your-brain-on-chatgpt.md` — Session 1 table filled with exact counts (replacing "Minority"); Session 4 counts added; explicit note reconciling 83% vs. 78%
- `wiki/cognitive-debt.md` — Session 4 counts and pointer to the Session 1 figure
- `wiki/evidence-base-ai-k12.md`, `wiki/ai-tutoring.md`, `wiki/agentivism.md` — "first session" and counts added to the 83% / 78% claims, with citations to the study PDF

**Total pages updated**: 5

---

## 2026-10-28 — New concept page: Perkins V / CLNA (with source corrections)

**Pages created**:
- `wiki/perkins-v-and-clna.md` — Perkins history (1984, IV, V), funding, federal role, what the CLNA requires per the sources, the CTE field's case for using the CLNA for AI alignment (ACI report, webinar, all four Fostering reports, including "leveraged and improved"), Tennessee Perkins READI fellowship and coordinator survey, Title II/IV as the K-12 levers, caveats, CTE implications (marked as wiki inference)

**Checked against raw sources while writing; corrections made**:
1. `wiki/senate-hearing-ai-k12-education.md` — Implication 3 said witnesses "repeatedly named" Perkins V. The transcript names only Title II and Title IV (Mote, Marten); Perkins does not appear. Corrected
2. `wiki/cte-futures-aci-webinar.md`, `wiki/applied-co-intelligence-model.md` — The claim that practitioners treat the CLNA as a "compliance exercise" (and the "not authority, practice" framing) is not in the webinar transcript. Marked as needing verification / wiki inference rather than deleted

**Discrepancy noted (not resolved)**: annual Perkins V funding is "over $1 billion" in the ACI report and the Cultivating Resources report, but "billions of dollars" in the Caring for Communities and Creating & Experiencing reports. Flagged on the new page as needing verification.

**Pages updated** (related link to the new page): senate-hearing-ai-k12-education, cte-futures-aci-webinar, applied-co-intelligence-model, applied-co-intelligence-report, aci-three-cte-programs, the four fostering-ai-ready pages, responsive-by-design-career-clusters, ai-education-policy-and-legislation, career-pathways-evidence-gap, cte-and-ai; `wiki/index.md` (concept row); `README.md` (page count 82 → 83)

**Total pages created**: 1 | **Total pages updated**: 16

---

## 2026-10-28 — New concept page: education-to-workforce data systems

**Pages created**:
- `wiki/education-to-workforce-data-systems.md` — Definition (preschool-through-workforce longitudinal data systems); what linkage enables (Census PSEO/LEHD, 6.7M graduates, job-quality finding invisible to unemployment surveys); what its absence costs (Nebraska earnings question, Bellwether/Britebound 10-state work-based-learning finding, Kentucky/Colorado models); the wider measurement problem (BLS lag, shrinking federal capacity, unrepresentative private data, SOC codes); table of which dataset sees what (PSEO/LEHD, ADP, CPS, Revelio) and how this explains the CESifo-vs-Census gap; proposals (ALI, Senate data bill, Perkins V); caveats, including that no wiki source covers the privacy and governance of record linkage (marked as needing a source); CTE implications (wiki inference)

**Pages updated** (related link to the new page): career-pathways-evidence-gap, graduating-into-disruption-census, ai-economy-measurement-2026, cesifo-recent-grads-unemployment, stanford-del-ai-economic-indicators, perkins-v-and-clna (also inline link from its outcome-data implication), work-based-learning, ai-education-policy-and-legislation, fostering-ai-ready-cultivating-resources, entry-level-labor-market, cte-and-ai; `wiki/index.md` (concept row); `README.md` (page count 83 → 84)

**Total pages created**: 1 | **Total pages updated**: 13

---

## 2026-10-28 — Lint fixes and new concept page: AI literacy

**Lint fixes applied** (items 1-3 of the second 2026-10-28 lint):
1. `wiki/labor-market-polarization.md`, `wiki/ai-labor-disruption-segments.md` — Software "headcount rose" example qualified (entry-level hiring into software fell), pointing to the BCG update
2. `wiki/anthropic-labor-market-index.md` — Canaries 16% figure noted as revised to 19% in the August 2026 update
3. `wiki/ai-mastery-continuum.md` — New section "Workplace Evidence for the Upper Levels": Anthropic meta-work (10% → 22%), standing instructions, hiring for judgment and creative AI use, human review as bottleneck; IBM prompt-engineering quote; single-firm caveat. `wiki/ai-labor-disruption-segments.md` — New section "Newer Evidence on the Divergent Pattern": 41-country study, Anthropic, Census table; refinement that divergence comes mainly from senior growth (wiki inference on Amplified-vs-Divergent split by experience)

**Pages created**:
- `wiki/ai-literacy.md` — Stanford three-way distinction; six-definition comparison table; consensus (critical evaluation, not prompting tactics, knowing failure modes); disagreements (floor vs. goal, stand-alone vs. embedded, understanding vs. use); evidence (no studies per Stanford SCALE; Walters State cohort comparison and Nurenberg practitioner account; students evaluate answers at chance); providers (schools, employers) and equity; why literacy may not be enough; CTE implications (wiki inference)

**Checked against raw sources while writing**:
- Stanford AI Index: China/UAE mandates start in 2025-26; the chapter body describes China's requirement as beginning in Beijing, Guangdong, and Hangzhou. `wiki/stanford-ai-index-education-2026.md` said "for all students at the K-12 level"; corrected to match. Teacher training: the report says there are "no state-level standards for programs or funding"

**Pages updated** (related link to the new page): stanford-ai-index-education-2026, middle-path-ai-literacy-nurenberg, senate-hearing-ai-k12-education, berwick-employers-ai-education-gap, sinead-bovell-job-market, transferable-skills, cte-futures-aci-webinar, aci-three-cte-programs, quanthub-data-scholars-2026-update, evidence-base-ai-k12, applied-co-intelligence-model, ai-in-k12-education, cte-and-ai, spelhaug-microsoft-elevate, columbia-cs-ai-disruption, learning-performance-paradox; `wiki/index.md` (concept row); `README.md` (page count 84 → 85)

**Total pages created**: 1 | **Total pages updated**: 21

---

## 2026-11-19 — Ingestion (2 sources)

**Sources ingested**:
1. `raw/PDF/AIEI_MU_Nov26.pdf` — Stanford Digital Economy Lab, *AI Economic Indicators* monthly update, November 2026 (data through October 2026), one page. Canaries −4.2% YoY for 22–25 in most AI-exposed jobs (−3.5% one month, −3.3% six months earlier); under-35 −2.2%, 35+ +0.4%; Adoption Monitor 45% of employed adults use gen AI for work; new GDP-B Surplus Observer ($183B); Transformation Tracker (renamed from Takeoff Tracker) 3 of 12 indicators above trend, all capital
2. `raw/misc/AI-driven layoffs are creating a new class of boomerang employees—companies are realizing they 'pulled the plug too quickly'.md` — CNBC Make It (Caldwell, October 30, 2026) on SHL's vendor-commissioned survey (Propeller Insights, 1,000+ US and UK workers, June–July 2026): nearly 1 in 5 US workers say they were laid off or replaced by AI and asked back; Orgvue 32% of firms rehired; Challenger ~40% of May 2026 cuts AI-attributed; Fuller's "contextual intelligence". Secondhand, self-reported, self-attributed

**Pages created**:
- `wiki/ai-rebounding-boomerang-employees.md` — Source caveats, findings, contextual-intelligence explanation, worker skill priorities, relationship table (tensions with Goldman flagged), CTE implications

**Pages updated**:
- `wiki/stanford-del-ai-economic-indicators.md` — Retitled to cover the series; new "November 2026 Monthly Update" section (per user's choice: section on the existing page, not a new page); flagged April-2026 figure mismatch (June note −4.2% vs. November update −3.3% for the same month) and the chart-date inconsistency; adoption-figures comparison table (45% / 31.3% / 15–20% / 23%)
- `wiki/entry-level-labor-market.md` — Evidence-table row (now fourteen sources); "November 2026" section
- `wiki/canaries-coal-mine-brynjolfsson.md` — Dashboard reading through October 2026; not comparable to kept-pace shortfall
- `wiki/ai-economy-measurement-2026.md` — Rising use with ordinary macro statistics; GDP-B value measure
- `wiki/goldman-ai-displacement-cyclical.md` — Tension: scale and permanence of AI layoffs
- `wiki/experience-debt-dayforce.md`, `wiki/transferable-skills.md`, `wiki/cte-and-ai.md` — Rebounding cross-references
- `wiki/index.md` — Source and concept rows, updated DEL row, entry-level count, Key Theme; `README.md` — counts and new paragraph

**Correction to an earlier lint report**: the 2026-10-28 lint listed a "Census BTOS 19.8% of firms" adoption figure. No such figure exists in the wiki; it was an error in the report and is not used in the new comparison table.

**Total pages created**: 1 | **Total pages updated**: 10

---

## 2026-11-19 — Lint fixes and new concept page: Jevons paradox

**Lint fixes applied** (items 1-4 of the 2026-11-19 lint):
1. Microsoft adoption metric misstated as a share of workers. Checked against `raw/blog/AI, jobs, and the next generation.md`: the 31.3% is the share of the US *working-age population* using generative AI. Corrected on `wiki/brad-smith-ai-jobs-next-generation.md`, `wiki/labor-market-polarization.md` (same error found while fixing), `README.md`, and the adoption table on `wiki/stanford-del-ai-economic-indicators.md`
2. ⚠ Flagged (not resolved) on the Brad Smith and Stanford pages: Stanford's 45% (employed adults, work use) exceeds Microsoft's 31.3% (working-age adults, any use), the reverse of what the definitions imply. README headline changed from "well below half" to "far from universal"; Brad Smith page's "most current estimates" claim dated to June 2026
3. `wiki/stanford-del-ai-economic-indicators.md` — Contrast noted between the June note's "reversals in workplace AI adoption" and the November update's steady growth (35% → 43% → 45%)
4. `wiki/stanford-ai-index-education-2026.md` — "national curriculum requirement" reworded to reflect the report's internal inconsistency (highlights say national; body describes three regions)

**Pages created**:
- `wiki/jevons-paradox.md` — Historical cases (coal, VisiCalc, computers, Smith's examples, Amodei); BCG's demand-expandability test; evidence table for and against; ⚠ contested software example (BCG: software engineer headcount rose; Goldman: software publishing industry employment below trend; occupation vs. industry, flagged not resolved); what the paradox doesn't say (who gets jobs, timing, bounded demand, distribution); source caveat (opinion pieces and AI-company executives); CTE implications (wiki inference)

**Pages updated**: related link to the new page on bcg-ai-reshapes-jobs (also a pointer to the contested-example note), ai-labor-disruption-segments, ai-job-apocalypse-klein, apocalypse-no-galloway, brad-smith-ai-jobs-next-generation, goldman-ai-displacement-cyclical, goldman-sachs-ai-labor-squeeze, relational-economy, labor-market-polarization, employment-at-anthropic, cte-and-ai, entry-level-labor-market; `wiki/index.md` (concept row); `README.md` (page count 86 → 87)

**Total pages created**: 1 | **Total pages updated**: 16

---

## 2026-11-19 — Lint fixes (items 1-3 of the third 2026-11-19 lint)

1. `wiki/stanford-del-ai-economic-indicators.md` — "largest longitudinal employment sample in the wiki" dated to June 2026; names the two larger later datasets (Census 6.7M graduates; 41-country 154M records)
2. `wiki/ai-in-k12-education.md` — Section retitled from "The Largest Employer-Led AI Education Program in the Wiki" to "A Large-Scale Employer-Led AI Education Program"; added IBM SkillsBuild comparison (22M reached toward 30M vs. Elevate's ~20M goal; budget comparison not possible from wiki sources)
3. Related links added from 20 pages that discuss a topic with its own concept page but did not link it: ai-literacy (11 pages), entry-level-labor-market (5), work-based-learning (4), learning-performance-paradox (2), perkins-v-and-clna (1), education-to-workforce-data-systems (1). Related-pages links only; inline text unchanged

**Total pages updated**: 22

---

## 2026-11-19 — Lint fixes: source count, citation format, citation coverage (items 1-5 of the fourth 2026-11-19 lint)

1. **Source count corrected.** `raw/misc/Dept of Labor AI Literacy Framework.md` (286 bytes, image link only) was logged as skipped on 2026-05-18 but had been counted as ingested. README now reads 62 source documents ingested (61 distinct works), plus one unreadable file not ingested. **Counting rule, revised**: sources ingested = files in `raw/` minus files logged as skipped; distinct works = that number minus one (Canaries in two versions)
2. `wiki/jevons-paradox.md` — malformed citation "(source: …; also Apocalypse No.md)" fixed. The lint's citation parser has also been fixed: it previously stopped at the first ")" and so never checked filenames containing parentheses
3. Sources-header gaps: `wiki/no-country-young-grads-burning-glass.md` (Census paper added); `wiki/nyt-teens-trade-classes.md` (Brad Smith post added)
4. **Citation pass on single-source summary pages.** Inline citations added to uncited paragraphs on 13 summary pages (agentivism, ai-economy-measurement-2026, anthropic-labor-market-index, applied-co-intelligence-report, broken-ladder, evidence-base-ai-k12, both Fostering pages, goldman-sachs-ai-labor-squeeze, illusion-of-understanding, middle-path-ai-literacy-nurenberg, nber-data-centers-local-economies, safest-college-degrees-forbes), attributing each paragraph to the page's own source. Skipped: Implications/Connections/Relationship sections, later cross-reference sections, paragraphs naming another source, and wiki-commentary paragraphs. `wiki/ai-occupational-exposure-index.md` cited by hand (1 → 11 citations). The six thinnest pages went from 1–3 citations each to 10–20 (now 86–129 words per citation; wiki median 154)
5. **Listed-but-uncited sources resolved on 19 pages.** ~40 citations added by hand where a listed source is discussed; sources never used on a page removed from its header (ai-in-k12-education: Apocalypse No; ai-privacy-and-institutional-adoption: Can Small Language Models; ai-tutoring and khanmigo: ACI report; broken-ladder: Goldman August; cte-and-ai: Canaries Nov 2025 and Klein; labor-market-polarization: Zuckerberg/Meta; transferable-skills and relational-economy: Canaries Nov 2025). Headers updated where new citations added sources. Every listed source is now cited inline on its page

**Total pages updated**: 31

---

## 2026-11-23 — Ingestion (1 source)

**Sources ingested**:
1. `raw/misc/The Labor Market for Recent College Graduates.md` — Federal Reserve Bank of New York, "The Labor Market for Recent College Graduates" web feature, clipped November 23, 2026. 2026:Q3 highlights (unemployment 5.2%, lowest in over a year; underemployment up to 42.5%) and methodology FAQ (ages 22–27, bachelor's or higher incl. graduate degrees, national, 1990–present, O*NET-based underemployment definition, ACS outcomes by major, no associate/certificate data, underemployed-job-types series discontinued 2023:Q3). Chart data did not survive the clipping (empty SVG); by-major, wage and historical figures not available. Ingested as-is per user

**Pages created**:
- `wiki/ny-fed-recent-grads-labor-market.md` — Q3 figures, methods table, relationship table, CTE implications

**Pages updated**:
- `wiki/entry-level-labor-market.md` — Evidence-table row (now fifteen sources); "November 2026" section
- `wiki/cesifo-recent-grads-unemployment.md` — Q3 figure added to the "two figures to reconcile" note
- `wiki/safest-college-degrees-forbes.md` — Update: the NY Fed series directly (5.6% → 5.2%)
- `wiki/no-country-young-grads-burning-glass.md` — Two underemployment figures (52% vs. 42.5%): different cohorts and definitions, not a contradiction
- `wiki/graduating-into-disruption-census.md` — Rising national underemployment consistent with the paper's job-quality finding
- `wiki/education-to-workforce-data-systems.md` — Dataset-table row; benchmark excludes CTE completers
- `wiki/cte-and-ai.md`, `wiki/ai-economy-measurement-2026.md` — Short November 2026 sections
- `wiki/index.md` — Source and concept rows, entry-level count, Key Theme; `README.md` — counts (63 files ingested, 62 distinct; one unreadable file not ingested) and new paragraph

**Total pages created**: 1 | **Total pages updated**: 8

---

## 2026-11-23 — Ingestion (1 source: NY Fed data file)

**Source added and ingested**: `raw/misc/College-labor-data.xlsx` — the Federal Reserve Bank of New York's downloadable data for "The Labor Market for Recent College Graduates" (companion to the article ingested earlier today). Copied into `raw/misc/` from the user's Downloads folder at the user's request. Sheets: unemployment and underemployment (monthly, Jan 1990–Sep 2026, updated Nov 2, 2026); wages (annual 1990–2025, CPI listed as source); outcomes by major (73 majors, updated Feb 4, 2026). Read with a standard-library XML parser (no spreadsheet library installed). Annual averages, gaps, and ranks are the wiki's own calculations

**Key findings recorded**: same-age unemployment advantage over young workers 1.75 points in 2026, smallest since 1990 (confirms Burning Glass's 30-year low); recent graduates above all-ages workers every month since Jan 2021; underemployment 38.6% (Dec 2024) → 42.5% (Sep 2026), highest since Oct 2020 but below 2005–2015 levels; real median pay ~$58k (1990) vs. ~$60k (2025), ratio to high-school median ~1.5; computing paradox (computer engineering 2nd and CS 4th highest unemployment of 73 majors, but among the lowest underemployment and highest pay)

**Discrepancies noted (not resolved)**: Columbia page's NY Fed citation (CS 5th of 74) vs. data file (4th of 73), likely different data years; Forbes's 4.2% "overall" vs. the file's 4.07% all-workers rate for June 2026; NY Fed by-major cross-section (CS low underemployment) vs. Census finding of exposed graduates sorting into retail/food service (different measures)

**Pages updated**:
- `wiki/ny-fed-recent-grads-labor-market.md` — New "What the data file shows" section (four findings with tables; discrepancies), summary and source description revised, relationship-table row, two CTE implications
- `wiki/entry-level-labor-market.md` — NY Fed data section; advising point updated with the record-narrow advantage
- `wiki/index.md` — Key Theme ("narrowed, not inverted") updated with NY Fed figures; source row updated
- `wiki/columbia-cs-ai-disruption.md`, `wiki/safest-college-degrees-forbes.md`, `wiki/graduating-into-disruption-census.md`, `wiki/no-country-young-grads-burning-glass.md`, `wiki/cte-and-ai.md`, `wiki/jevons-paradox.md` — dated additions
- `README.md` — counts (64 ingested, 63 distinct; one unreadable file not ingested) and paragraph extended

**Total pages created**: 0 | **Total pages updated**: 9

---

## 2026-11-23 — Lint fixes (items 1-4)

1. **"Inverted" claims corrected.** `wiki/broken-ladder.md` and `wiki/cte-and-ai.md` described the Forbes 5.6% vs. 4.2% comparison as a reversal/inversion of the degree's job-security advantage, contradicting the index Key Theme. Both now distinguish the all-ages comparison (recent graduates above all workers since Jan 2021) from the same-age comparison (still 1.75 points below young workers, the smallest gap since 1990), and note the wage premium (~1.5x) has not inverted. Cited to `raw/misc/College-labor-data.xlsx`
2. `wiki/ai-in-k12-education.md` — NY Fed 2024 CS ranking given the same dated update as the Columbia page (4th of 73 at 7.0% in the current file)
3. `wiki/no-country-young-grads-burning-glass.md` — "over half of recent graduates are underemployed" qualified as Burning Glass's Class of 2023 measure (52%), with the NY Fed's 42.5%
4. Citation format: standard "(source: …)" citations added where six pages cited a listed source only in a table column, a "see" pointer, or a nonstandard inline form (agentivism, transferable-skills, ai-agents-k12-meta-analysis, jevons-paradox, labor-market-polarization, learning-performance-paradox)

**Total pages updated**: 10

---

## 2026-11-23 — Ingestion (1 source: DOL AI Literacy Framework)

**Source added and ingested**: `raw/PDF/DOL AI Litreacy Framework.pdf` — U.S. Department of Labor, Employment and Training Administration, Training and Employment Notice 07-25, February 13, 2026 (Mack, Stockton), 15 pages. Copied into `raw/PDF/` from the user's Downloads folder at the user's request; filename kept as supplied. Definition, audience considerations, five foundational content areas, seven delivery principles, policy lineage (EO 14277, AI Action Plan, ED guidance, America's Talent Strategy, TEGL 03-25). Voluntary guidance; no evidence citations. Supersedes the unreadable `raw/misc/Dept of Labor AI Literacy Framework.md` (left untouched, still not ingested)

**Pages created**:
- `wiki/dol-ai-literacy-framework.md` — Source caveats, policy-lineage table, definition, content-area and delivery-principle tables, relationship table (⚠ prompting disagreement), CTE implications

**Pages updated**:
- `wiki/ai-literacy.md` — Seventh definition (DOL) in the comparison table; prompting exception noted under "agree"; new disagreement 4 (is prompting a core skill?, flagged not resolved); DOL on stand-alone vs. embedded and understanding vs. use; government as provider
- `wiki/ai-mastery-continuum.md` — DOL literacy/proficiency levels mapped to the continuum (wiki inference)
- `wiki/perkins-v-and-clna.md` — WIOA (TEGL 03-25) as a further federal lever
- `wiki/ai-education-policy-and-legislation.md` — Federal executive actions 2025–2026
- `wiki/cte-and-ai.md` — Executive order identified as EO 14277 (April 23, 2025)
- `wiki/work-based-learning.md`, `wiki/transferable-skills.md`, `wiki/illusion-of-understanding.md`, `wiki/learning-performance-paradox.md`, `wiki/ai-privacy-and-institutional-adoption.md` — Short dated sections
- `wiki/index.md` — Source and concept rows, ai-literacy row (seven definitions), Key Theme; `README.md` — counts and new paragraph

**Tension flagged**: DOL makes prompting techniques a foundational content area; Senate witnesses and IBM treated prompt tactics as not the goal (noted on `dol-ai-literacy-framework` and `ai-literacy`, not resolved)

**Total pages created**: 1 | **Total pages updated**: 10

---

## 2026-12-04 — Ingestion (1 source: WEF Future of Jobs Report 2027)

**Source ingested**: `raw/PDF/WEF_Future_of_Jobs_Report_2027.pdf` — World Economic Forum, *Future of Jobs Report 2027* (December 2026), 345 pages. Sixth Future of Jobs Survey (May–September 2026; 1,568 employers with 500+ staff; 28 industries; 55 economies; 24M+ workers) plus partner data (ADP, BetterUp, Coursera, Handshake, Indeed, LinkedIn, NVIDIA, Workhuman). Read in full for Part I (chapters 1–5, conclusion, methodology); from Part II, the US economy profile and the education-sector profile. Employer expectations for 2027–2032, not forecasts; large formal employers only; job estimates cover ~48% of global employment

**Pages created**:
- `wiki/wef-future-of-jobs-2027.md` — Caveats, jobs outlook (churn, drivers, largest and fastest growth/decline tables), skills outlook, training gap, job-transition chapter, workforce strategies, US and education profiles, relationship table, CTE implications

**Pages updated**:
- `wiki/cte-and-ai.md` — Physical and care job gains; degrees down to 23%, apprenticeships and vocational pathways up; North American maker-skills caveat
- `wiki/entry-level-labor-market.md` — Evidence-table row (now sixteen sources); early-career talent wanted but training rarely offered in AI-exposed postings
- `wiki/ai-literacy.md` — Top core skill; 7 vs. 136 hours; exposure vs. evaluation skill (wiki inference)
- `wiki/transferable-skills.md` — Outdated WEF "44%" figure dated (2023 survey) with 2027 figure (40%); human skills as bridges between roles
- `wiki/jevons-paradox.md` — Third view on the contested software example (web developers and testers declining); global churn pattern
- `wiki/bcg-ai-reshapes-jobs.md`, `wiki/ai-labor-disruption-segments.md` — Automation for declining roles, augmentation for growing ones
- `wiki/work-based-learning.md` — Apprenticeships back to 20%, degrees 23%
- `wiki/experience-debt-dayforce.md`, `wiki/cognitive-debt.md` — Skill-erosion action gap (53% observe, 29% mitigate)
- `wiki/employment-at-anthropic.md`, `wiki/ai-mastery-continuum.md` — Emerging AI tasks; Handshake graduate AI skills
- `wiki/education-to-workforce-data-systems.md` — Call for connected labor-market intelligence; survey is not outcome data
- `wiki/index.md` — Source and concept rows, entry-level count, Key Theme; `README.md` — counts and paragraph

**Total pages created**: 1 | **Total pages updated**: 15

---

## 2026-12-04 — Lint fixes (items 1-3)

1. **WEF trades caveat added** to `wiki/meta-workforce-academy.md`, `wiki/nyt-teens-trade-classes.md`, and `wiki/nber-data-centers-local-economies.md`: North American employers expect a net decline in manual/trade skills overall while the WEF acknowledges localized trade shortages tied to the AI/data-center buildout; construction trades still +10M globally. Context, not contradiction
2. `wiki/safest-college-degrees-forbes.md` — WEF 2025 "9 million displaced by 2030" figure (verified in the Forbes source) linked to the 2027 edition (AI ~18M displaced, ~19M created, 2027–2032; different period and scope)
3. **Citation pass on eight thin pages** (ai-delusional-spirals, small-language-models-k12, co-intelligence, senate-hearing-ai-k12-education, ai-token-costs-throttling, quanthub-data-scholars-2026-update, small-models-big-support, satisficing-and-tolerance-principle): 50 citations added, each paragraph attributed to the page's own source. Skipped: implications, relationship and comparison sections, cross-references to other sources, and wiki commentary (paragraphs that "resonate with" or "operationalize" other wiki concepts)

**Total pages updated**: 12

---

## 2026-12-18 — Ingestion (2 sources; 1 skipped)

**Sources ingested**:
1. `raw/misc/MIT Paper Finds That Yes, AI Is Destroying the Job Market, in the Dumbest Way Possible.md` — Futurism (Wilkins, December 9, 2026) on a study by MIT PhD students Ramani and Zhang; not peer-reviewed; secondhand summary, paper not in the wiki
2. `raw/misc/The most in-demand jobs in North Carolina for 2027.md` — Cardinal & Pine (Desai, December 18, 2026), republished from Good Info News Wire; seven occupations, 2024–2034 projections; no selection criteria given

**Skipped at the user's request**: `raw/PDF/walkme-ai-at-work-pulse-press-kit.pdf` (WalkMe vendor survey press kit, Q4 2026). Read but not ingested; does not count as an ingested source

**Pages created**: `wiki/ai-hiring-signal-erosion-mit.md`, `wiki/north-carolina-in-demand-jobs-2027.md`

**Pages updated**:
- `wiki/entry-level-labor-market.md` — Evidence row (now seventeen sources); mechanism 6, breakdown of hiring signals
- `wiki/graduating-into-disruption-census.md`, `wiki/broken-ladder.md`, `wiki/canaries-coal-mine-brynjolfsson.md`, `wiki/work-based-learning.md` — MIT cross-references
- `wiki/wef-future-of-jobs-2027.md` — Possible credentials tension; North Carolina comparison
- `wiki/cte-and-ai.md` — Both sources
- `wiki/index.md`, `README.md` — Rows, Key Theme, counts

**Possible tension flagged**: WEF (degrees losing weight as a hiring signal) vs. MIT (firms reverting to traditional credentials). The article's examples are referrals and background checks, not degrees, so the two may not conflict

**Total pages created**: 2 | **Total pages updated**: 7

---

## 2026-12-18 — Ingestion (1 source) and corrections: MIT hiring paper

**Source ingested**: `raw/PDF/Whitney Zhang - MIT Econ - JMP.pdf` — Ramani & Zhang, "Adversarial Hiring," MIT, December 7, 2026, 126 pages. Copied from the user's Downloads folder at their request. Read: introduction, data, generative-AI results, aggregate effects, conclusion. Not reviewed: appendices, and parts of the model and assessment-tool sections. Primary source for the Futurism article ingested earlier today

**Page rewritten**: `wiki/ai-hiring-signal-erosion-mit.md` — now based on the paper; article kept as a secondary source

**Corrections to statements made earlier today from the article alone**:
- Credentials: the WEF tension was softened on the grounds that the article's examples were referrals and background checks. The paper counts education and finds entry-level hires shifting toward it (+0.9%); tension reinstated, with the small size noted
- `wiki/broken-ladder.md` said it was unknown whether the study controls for remote work; it does
- Effect size was described as unreported; the paper estimates about one-fifth of the relative entry-level decline

**Pages updated**: entry-level-labor-market, graduating-into-disruption-census, broken-ladder, canaries-coal-mine-brynjolfsson, wef-future-of-jobs-2027, work-based-learning, cte-and-ai (legibility ranking); `wiki/index.md`; `README.md`

**Total pages created**: 0 | **Total pages updated**: 8

---

## 2026-12-18 — Lint fixes: MIT paper follow-through (items 1-5)

1. `wiki/entry-level-labor-market.md` — Signal erosion added to "What is contested" (separate cause) and "Magnitude" (about one-fifth)
2. `wiki/anthropic-labor-market-index.md`, `wiki/labor-market-polarization.md` — Dated notes: a third cause beside WFH and GenAI
3. `wiki/career-clusters-financial-business-digital.md` — New section: legibility ranks for these occupation groups; Anthropic's clerical-light growth
4. `wiki/entry-level-labor-market.md`, `wiki/cte-and-ai.md` — "Hard-to-fake credentials" advice now cites the MIT paper, noting it did not test industry certifications directly
5. `wiki/labor-market-polarization.md` — Outdated "eight sources" count removed

**Total pages updated**: 5

---

## 2026-12-21 — Ingestion (3 sources): NYT, Cleveland Fed, Burning Glass

**Sources ingested**:
- `raw/misc/A.I. Is Slowing the Hiring of Young Workers.md` — Casselman & Ember, *New York Times*, December 21, 2026
- `raw/PDF/ec 202626 Job Finding and Unemployment in the Age of AI.pdf` — Cline & Kaymak, Cleveland Fed *Economic Commentary* 2026-26
- `raw/PDF/6b05a952b31a58b635cbb2d6_Fewer_Rungs_New_Bridges_20261124_v16_-_designed.pdf` — Carr et al., *Fewer Rungs, New Bridges*, Burning Glass Institute and RAISE US, November 2026

The two PDFs were read in full as text; figures shown only in charts were not extracted.

**Not ingested**: `raw/PDF/CES-WP-26-56.pdf` — byte-identical copy of `raw/PDF/Gradiating into Disruption.pdf`, already ingested. Not counted as a source.

**Not available**: Raymond & Dillon (November 2026), cited secondhand from the *Times* and labeled as such.

**Pages created**: `wiki/nyt-ai-slowing-young-worker-hiring.md`, `wiki/cleveland-fed-job-finding-ai.md`, `wiki/fewer-rungs-new-bridges-burning-glass.md`

**Pages updated**: entry-level-labor-market (three evidence rows, now twenty; cause, magnitude and December section), cte-and-ai, work-based-learning, career-clusters-financial-business-digital, cesifo-recent-grads-unemployment, anthropic-labor-market-index, broken-ladder, ai-labor-demand-41-countries, no-country-young-grads-burning-glass, labor-market-polarization; `wiki/index.md`; `README.md`

**Contradictions flagged**: Cleveland Fed vs. CESifo and Anthropic on unemployment; Burning Glass developer growth vs. declines for young workers in exposed jobs

**Total pages created**: 3 | **Total pages updated**: 10

---

## 2026-12-21 — Lint fixes (items 1-7)

1. **Correction**: the Cleveland Fed and Anthropic were recorded as contradicting each other on unemployment. Anthropic could detect only a rise of about 1 point, roughly Cleveland's estimate, so the two may be compatible. Fixed in cleveland-fed-job-finding-ai, anthropic-labor-market-index, entry-level-labor-market, `wiki/index.md` and `README.md`. The conflict with CESifo stands
2. Survey-noise caution (from the Canaries paper) added to cleveland-fed-job-finding-ai and cesifo-recent-grads-unemployment
3. `wiki/entry-level-labor-market.md` — "every source acknowledges" collinearity limited to the studies that test both causes
4. `wiki/jevons-paradox.md` — Burning Glass developer and programmer figures added to the software debate
5. `wiki/cesifo-recent-grads-unemployment.md` — Qualifier on "job quality, not joblessness"
6. Burning Glass findings added to canaries-coal-mine-brynjolfsson, stanford-del-ai-economic-indicators, transferable-skills and wef-future-of-jobs-2027
7. `README.md` — All three uncounted `raw/` files now listed

**Not done**: thin citations on two pages, 13 long summaries, five older pages, five files with a byte-order mark

**Total pages updated**: 9

---

## 2026-12-21 — Lint fixes: thin citations and long summaries

1. **Citations** added to `wiki/llms-workplace-social-skills.md` and `wiki/hardman-cognitive-offloading-paradox.md` after re-reading both sources
2. **Corrections found while citing**:
   - llms-workplace-social-skills: the trial compared two groups, not three; a paraphrase shown as a direct quotation was removed; "directly validates" Agentivism and "RCT-validated" for CTE learners softened, since neither was tested; one unsupported example removed
   - hardman-cognitive-offloading-paradox: now states that Wang & Zhang is a survey rather than an experiment, that the U-curve was a post-hoc analysis, and that the three zones are Hardman's interpretation; the claim that all earlier negative studies measured "Zone 2" is marked as interpretation
3. **Summaries** on 13 pages cut to one or two sentences; facts that appeared only in a summary were moved into the page body. In cems-augmented-leadership, "surveyed" corrected to "held in-depth discussions with"

**Total pages updated**: 15

---

## 2026-12-21 — Correction: offloading claim softened

The wiki had treated Hardman's "Zone 2 / Zone 3" reading of Wang & Zhang (2026) as a proven result. It rests on one survey of self-reported learning, a post-hoc curve, and a secondhand account. Softened in `README.md`, `wiki/index.md`, cognitive-debt, evidence-base-ai-k12, agentivism, building-ai-companions and learning-performance-paradox.

**Also corrected**: a figure in cognitive-debt (β=0.337, should be 0.335); a citation in evidence-base-ai-k12 that credited the Wang & Zhang results to the wrong source file

**Open**: the Wang & Zhang paper is not in `raw/`; reviewing it would settle how strong the claim is

**Total pages updated**: 5

---

## 2026-12-21 — Ingest: Stanford AI Economic Indicators, December 2026 update

**Source**: `raw/PDF/AIEI_MU_Dec26.pdf` (one page, data through November 2026). The November PDF stays in `raw/` and its section is kept as history

**Pages updated**: stanford-del-ai-economic-indicators (new December section, revisions table, adoption table, shorter summary), entry-level-labor-market (evidence row replaced, still twenty), cte-and-ai, canaries-coal-mine-brynjolfsson, ai-economy-measurement-2026, brad-smith-ai-jobs-next-generation, labor-market-polarization, ny-fed-recent-grads-labor-market; `wiki/index.md`; `README.md` (73 ingested, 72 distinct works)

**Corrections**:
1. "Still deepening" / "still getting worse" / "strengthening" changed to a continuing decline of about 4% a year. December puts October at −4.0% (November said −4.2%) and six months earlier at −3.9%
2. Worker AI use no longer described as steadily growing: 45.2% in May, 40.5% in August, while Gallup rose from 52% to 53%

**Flagged**: Stanford changes past figures between updates without comment. This may explain the April 2026 mismatch but does not settle it

**Total pages created**: 0 | **Total pages updated**: 8

---

## 2026-12-21 — Lint fixes (items 1-9)

1. **Correction**: +2.0% a year for young workers in low-exposure jobs is an average from late 2022 to April 2026, not current growth. Year over year they fell 1.7% (April 2026) and 1.3% (November 2026). Fixed in README, index, cte-and-ai, entry-level-labor-market, labor-market-polarization, anthropic-labor-market-index, broken-ladder and stanford-del-ai-economic-indicators
2. **Correction**: "Automation displaces; augmentation does not" restated as a correlation, matching Stanford's wording
3. entry-level-labor-market: "every" source finds the decline changed to "most," naming CESifo as the exception
4. entry-level-labor-market: notes that one of the two replications is by the Canaries authors
5. berwick-employers-ai-education-gap: the Milburn Review expects AI to add pressure; it does not confirm AI as a cause
6. building-ai-companions and hardman-ai-faster-slower: coding-productivity evidence relabeled as an analogy, not validation
7. entry-level-labor-market: "The Decline Deepens" heading renamed
8. entry-level-labor-market: post-ChatGPT data span corrected from under three years to about four
9. Outdated "most current and largest" and "use keeps growing" wording removed. broken-ladder: wrong "three-plus years since" its study period corrected

**Not done**: possible link between token-cost limits and falling work use; four older pages; four files with a byte-order mark

**Total pages updated**: 9

---

## 2026-12-21 — Correction: two more overstated claims softened

1. canaries-coal-mine-brynjolfsson: complementary AI use "actively helps" experienced workers changed to an association, matching the paper's wording. The same claim softened in `wiki/index.md`
2. `wiki/index.md`: "enter high in the chain" is no longer called the "decisive" factor in AI deployment; it is an analogy from software-developer data, not tested on learning
3. **Error fixed**: a table row in hardman-ai-faster-slower had the "enter high" principle backwards

**Total pages updated**: 2

---

## 2026-12-21 — Ingest: Stanford SCALE November 2026 evidence review, and two corrections

**Source**: `raw/PDF/The Evidence Base on AI in K-12 November 2026 Review.pdf` (downloaded from scale.stanford.edu at the user's request)

**Page created**: `wiki/evidence-base-ai-k12-november-2026.md`

**Corrections**:
1. **Khanmigo**: the wiki said its effect was "statistically indistinguishable" from Khan Academy without AI. The trial did not make that comparison; it tested the whole program against usual math support. Fixed in README, index, one-click-away-khanmigo-rct, khanmigo, sal-khan-khanmigo-limits, ai-tutoring, ai-in-k12-education and learning-performance-paradox
2. **17% exam drop**: belongs to Bastani et al. (Turkey), not Fischer et al., so the wiki had counted one study as two. Fixed in evidence-base-ai-k12, ai-tutoring, learning-performance-paradox, agentivism, cognitive-debt, your-brain-on-chatgpt and hardman-cognitive-offloading-paradox
3. evidence-base-ai-k12: four citations pointed to the wrong source file or left one out (Murgatroyd and Hardman material credited to the Stanford report)

**Claims revised by the new review**: "design is the decisive variable" and "educator AI outperforms student AI" softened in README, index and related pages; counts of strong and US K-12 studies updated

**Total pages created**: 1 | **Total pages updated**: 15

---

## 2026-12-21 — Ingest: Advance CTE Guidebook and Framework Crosswalk; pilot Career Cluster pages

**Sources**: `raw/advance-cte/guidebook/Guidebook-National-Career-Clusters-Framework.pdf`, `raw/advance-cte/crosswalk/Full_Framework_Crosswalk.xlsx` (downloaded from careertech.org at the user's request)

**Why**: the project's goal is now to show how generative AI affects careers in all 14 Career Clusters. This is the first step of the restructure.

**Pages created**: `wiki/national-career-clusters-framework.md`, `wiki/career-clusters-overview.md`, `wiki/cluster-digital-technology.md`, `wiki/cluster-healthcare-human-services.md`, `wiki/cluster-construction.md`. The three cluster pages use only evidence already in the wiki, plus the two new sources for structure.

**Corrections**: "16 Career Clusters" changed to 14 on responsive-by-design-career-clusters, applied-co-intelligence-model and index. The cross-cutting cluster discrepancy is partly resolved on responsive-by-design-career-clusters and cte-and-ai.

**Flagged, not resolved**: the Guidebook says six Cluster Groupings; Advance CTE's website says five plus three Cross-Cutting Clusters.

**Total pages created**: 5 | **Total pages updated**: 7 (plus index and README)

---

## 2026-12-21 — Ingest: Advance CTE congressional briefing blog; ASBJ "AI Changes the Game for CTE"

**Sources**:
1. `raw/blog/3 Takeaways from Our Congressional Briefing on Career Technical Education and AI.md` — Advance CTE blog, August 17, 2026, on a July 2026 House CTE Caucus briefing (Rep. Suzanne Bonamici, Cameron Sublett, Michael Tinsley).
2. `raw/blog/AI Changes the Game for CTE - National School Boards Association.md` — Glenn Cook, *American School Board Journal* (NSBA), September 15, 2025.

Both report opinions and advice. Neither has new data.

**Pages created**: `wiki/advance-cte-congressional-briefing-cte-ai.md`, `wiki/nsba-ai-changes-game-cte.md`

**Pages updated**: applied-co-intelligence-model ("ergonomic AI"; three competencies), cte-and-ai, ai-education-policy-and-legislation (Bonamici framework; Uniform Grant Guidance watch item), ai-literacy, transferable-skills, perkins-v-and-clna, responsive-by-design-career-clusters, career-clusters-overview, cluster-healthcare-human-services, cluster-construction, cte-futures-aci-webinar (link only), index, README counts.

**Flagged, not resolved**:
- Sublett's September 2025 statement that AI will not necessarily put a premium on technical skills differs in emphasis from the July 2026 briefing. Recorded on transferable-skills.
- The Uniform Grant Guidance revisions were proposed to take effect October 1, 2026. Outcome unknown; marked as needing verification.
- The blog implies *Responsive by Design* was released in July 2026; the wiki says August 2026, from the file name. Marked as needing verification.
- The Atlanta school example is mostly augmented and virtual reality, with a small stated role for AI.

**Total pages created**: 2 | **Total pages updated**: 11 (plus index and README)

---

## 2026-12-21 — Publish: one-page summary of key findings (GitHub Pages)

**What**: `docs/index.html`, a single static page titled "AI and Careers: Evidence for Career and Technical Education", published at https://mrenne.github.io/AI-CTE-Wiki/ from the `master` branch, `/docs` folder.

**Content**: six findings drawn from the wiki, each with a note on how strong the evidence is and links to the original publications, plus a "What CTE programs can do now" section of wiki inferences. The page carries a short AI disclosure and links back to `wiki/index.md`. It does not yet cover the Career Cluster pages.

**Approved by the user** before publishing (title, tone and suggestions).

**Other changes**: README links to the page and lists `docs/` in the repository structure.

**Maintenance note**: the page is not generated from the wiki. When a finding it cites is corrected in the wiki, the page must be updated by hand.

---

## 2026-12-21 — Career Cluster pages for the remaining eleven clusters; corrections found while writing them

**What**: the approved cluster template was applied to the eleven clusters without a page. All 14 Career Clusters now have one. Each page was drafted from evidence already in the wiki, with numbers re-checked against the source documents.

**Pages created (11)**: `wiki/cluster-advanced-manufacturing.md`, `wiki/cluster-supply-chain-transportation.md`, `wiki/cluster-education.md`, `wiki/cluster-public-service-safety.md`, `wiki/cluster-arts-entertainment-design.md`, `wiki/cluster-hospitality-events-tourism.md`, `wiki/cluster-agriculture.md`, `wiki/cluster-energy-natural-resources.md`, `wiki/cluster-financial-services.md`, `wiki/cluster-management-entrepreneurship.md`, `wiki/cluster-marketing-sales.md`

**Pages updated**: career-clusters-overview (status table now carries the three evidence ratings for all 14 clusters; new cross-cluster observations), national-career-clusters-framework, the four Fostering AI-Ready pages, career-clusters-financial-business-digital, responsive-by-design-career-clusters (links), cte-and-ai, index, README.

**Corrections** (each checked against the source):
1. **BCG example occupations.** bcg-ai-reshapes-jobs, ai-labor-disruption-segments, cte-and-ai, cluster-construction, cluster-healthcare-human-services, nyt-teens-trade-classes, index and README said or implied that BCG places nurses, social workers, skilled trades, construction workers and other CTE occupations in its Enabled and Limited-Exposure segments. BCG's text and exhibits name only clinical assistants and lab technicians (Enabled) and physicians and teachers (Limited-Exposure). Examples for the other four segments were also wrong. The CTE fit is now labeled as a wiki inference.
2. **Duplicated score tables.** The Building & Moving report's tables for Supply Chain & Transportation and for Construction carry identical numbers row for row. Scores from both are now marked unconfirmed on fostering-ai-ready-building-moving, cluster-construction, cluster-supply-chain-transportation and cte-and-ai. The unverified "−1.1 to −1.5" range for electricians and HVAC technicians on cte-and-ai was removed.
3. **Environmental scientists** score 1.01, not 0.93 (fostering-ai-ready-cultivating-resources).
4. **Jesse Anglen** is identified by the report only as CEO & Founder of Rapid Innovations. The description "CEO of an AI company with a direct commercial interest" was removed from fostering-ai-ready-creating-experiencing and cte-and-ai.
5. **Robert Morton's quote** on advertising now uses the report's wording, and an unsourced reason attached to it was removed.
6. **Retail sales**: the 25% fall from 2013 to 2023 is in the share of employment, not the number of jobs (labor-market-polarization).
7. **Hub readings** for Education and Public Service & Safety changed from "above average" to "slightly above average", the report's wording.

**Checked and found correct**: the Türkiye finding that scores fell for students of lower-performing teachers (in the Stanford review); the −1.7% April 2026 figure for the least-exposed early-career jobs (in Figure 1 of the Stanford June note).

**Flagged, not resolved**: which of the two duplicated tables is correct; paramedics are listed under Public Service & Safety in the Caring for Communities report but mapped only to Healthcare & Human Services in the crosswalk; several ranks on the new pages are wiki counts from the order of a figure and are labeled as such.

**Total pages created**: 11 | **Total pages updated**: 14 (plus index and README)

---

## 2026-12-21 — Ingest: BLS Monthly Labor Review, "Incorporating AI impacts in BLS employment projections"

**Source**: `raw/bls/Incorporating AI impacts in BLS employment projections_ occupational case studies _ Monthly Labor Review _ U.S. Bureau of Labor Statistics.md` — Machovec, Rieley and Rolen, *Monthly Labor Review*, February 2025. Clipped by the user. The clip contains the article text twice and has no author or date in its header; details were taken from the article's citation line.

**Page created**: `wiki/bls-ai-impacts-employment-projections.md`

**Pages updated**: nine cluster pages each gained a row in the jobs table (digital-technology, financial-services, public-service-safety, marketing-sales, supply-chain-transportation, healthcare-human-services, construction, advanced-manufacturing, energy-natural-resources), with occupations matched to clusters through the Advance CTE crosswalk; bcg-ai-reshapes-jobs; jevons-paradox; entry-level-labor-market; career-clusters-overview; index; README counts.

**Flagged, not resolved**:
- BLS calls financial and investment analysts "more protected" and projects growth; BCG names certain financial-analyst roles as "Substituted".
- BLS's projected 5.0% decline for customer service representatives is milder than declines already measured in the wiki.
- The article uses the 2023–33 projections. BLS's website listed 2025–35 projections on 2026-12-21; those are not in the wiki.

**Not done**: the five BLS data files approved for download could not be fetched. bls.gov refused automated retrieval with an "Access Denied" page, and no workaround was attempted. Five empty folders under `raw/bls/` are ready if the user downloads the files.

**Total pages created**: 1 | **Total pages updated**: 13 (plus index and README)
