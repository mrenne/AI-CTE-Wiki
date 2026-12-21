# The Broken Ladder

**Summary**: A May 2026 working paper (Lambert & Schindler, Warwick/LSE and Ellison Institute Oxford) arguing that the widely cited decline in early-career hiring has been misattributed to generative AI — and that work-from-home adoption is the more robust predictor once both shocks are estimated jointly.

**Sources**: `raw/PDF/The Broken Ladder.pdf`, `raw/PDF/AIEI_RN01_Jun26.pdf`, `raw/blog/Microsoft's AI Education Lead Says Job Fear Is Real. Here's The Fix.md`, `raw/PDF/CanariesintheCoalMine_Nov25.pdf`, `raw/PDF/Canaries_August2026.pdf`, `raw/misc/The College Degrees Considered Safest From AI Disruption.md`, `raw/misc/Young adults in the U.S. are increasingly wary of AI, concerned it will take jobs.md`, `raw/PDF/Gradiating into Disruption.pdf`, `raw/PDF/No+Country+for+Young+Grads+V_Final7.29.25+(1).pdf`, `raw/PDF/HowDoesAIChangeLaborDemand.pdf`, `raw/misc/College-labor-data.xlsx`, `raw/PDF/Whitney Zhang - MIT Econ - JMP.pdf`, `raw/misc/A.I. Is Slowing the Hiring of Young Workers.md`, `raw/PDF/ec 202626 Job Finding and Unemployment in the Age of AI.pdf`, `raw/PDF/6b05a952b31a58b635cbb2d6_Fewer_Rungs_New_Bridges_20261124_v16_-_designed.pdf`, `raw/PDF/AIEI_MU_Dec26.pdf`

**Last updated**: 2026-12-21

---

> **Synthesis page**: this paper's place in the wider entry-level evidence base, including the replications that challenge it, is summarized in [[entry-level-labor-market]].

## The Central Claim

A growing post-ChatGPT literature attributes the sharp decline in early-career hiring since 2022 to generative AI — arguing that GenAI substitutes for the cognitive and analytical tasks firms historically delegated to junior workers. Lambert & Schindler argue this verdict is premature. (source: The Broken Ladder.pdf)

Their core methodological point: **GenAI and WFH exposure are correlated at 0.77 (Spearman rank) across O\*NET occupations.** Software developers, accountants, and management consultants sit at the top of *both* rankings; electricians, janitors, and construction laborers sit at the bottom of *both*. Single-treatment designs that include only GenAI exposure are therefore picking up WFH effects as well — and when both are estimated jointly, the WFH effect survives while GenAI attenuates to near-zero. (source: The Broken Ladder.pdf)

---

## The Empirical Fact Being Explained

Across the US, UK, Canada, and Australia, the junior share of new hires has fallen 8–11 percentage points below 2019 baselines by 2025. The series is stable through 2019, dips during COVID, recovers briefly in 2021–22, and then breaks sharply downward from late 2022. The synchronicity across four economies with different institutions, immigration regimes, and macro trajectories is the primary evidence of a common underlying shock. (source: The Broken Ladder.pdf)

Within countries: entry-level hires are down 14–29%; junior hires down 12–26%; senior hires are 5–21% *above* the pre-period average. Early-career jobs are the primary channel through which workers accumulate human capital; a persistent contraction in this pipeline hollows out the future senior workforce and imposes cohort-specific career scarring. (source: The Broken Ladder.pdf)

---

## Data and Design

Two microdata sources covering the US, UK, Canada, and Australia over 2017–2025:

- **Revelio Labs**: 243 million employer-employee records assembled from résumés. Seniority classified into seven levels based on job title and prior employment history. "Junior" = bottom two levels.
- **Lightcast**: 407 million online job vacancy postings from thousands of job boards. Outcome: share of postings requiring ≤3 years of relevant experience. (source: The Broken Ladder.pdf)

**Exposure measures**:
- GenAI: Eloundou et al. (2024) — fraction of an occupation's tasks completable ≥50% faster with generative AI
- WFH: Hansen et al. (2023) — share of postings in 2021–22 offering remote/hybrid work in each occupation
- Both z-score standardized (source: The Broken Ladder.pdf)

**Two-treatment difference-in-differences** designs at two levels:
- State × 6-digit O\*NET occupation × month (47,003 units)
- Firm × 2-digit occupation × year (603,650 units) (source: The Broken Ladder.pdf)

Pre-period: 2017–2019 (before mass WFH and GenAI adoption). Post-period: 2023–2025. (source: The Broken Ladder.pdf)

---

## Main Results

**Single-treatment**: both WFH and GenAI exposure each predict a ~4–5pp fall in the junior share of new hires (per 2sd increase) by 2025, and ~3pp fall in the share of postings requiring ≤3 years experience. The two event-study paths are nearly indistinguishable from each other. (source: The Broken Ladder.pdf)

**Joint-treatment**: the WFH coefficient is stable (−1.42 to −1.57pp); the GenAI coefficient attenuates heavily (−0.41 to −0.45pp) and is often statistically indistinguishable from zero. On the job postings outcome, the GenAI coefficient changes sign. (source: The Broken Ladder.pdf)

| Specification | WFH (pp) | GenAI (pp) |
|---|---|---|
| Single-treatment, hires | −1.69 | −1.34 |
| Joint-treatment, hires | −1.42 | −0.41 (n.s.) |
| Single-treatment, postings | −1.06 | −0.56 |
| Joint-treatment, postings | −1.24 | +0.27 |

*(State × occupation × month panel)* (source: The Broken Ladder.pdf)

The diagnostics rule out collinearity as an explanation: variance inflation factors stay below 2.4 and condition numbers below 2.7. (source: The Broken Ladder.pdf)

**Actual WFH adoption** (not just occupational exposure): firms that explicitly offered remote/hybrid work in 2021–22 show subsequent declines in junior hiring share and junior-experience postings, matched on WFH and GenAI exposure quintiles. The effects are similar in magnitude to the exposure-based results. (source: The Broken Ladder.pdf)

---

## The Formal Mechanism (WFH)

The paper builds a partial-equilibrium model with two-tiered employment, supervision constraints, and on-the-job learning. Key results:

**WFH reduces junior hiring through two channels:**

1. **Higher supervision costs (φ)**: Each junior worker consumes a fraction of senior time for monitoring, feedback, and development. Remote work raises this fraction — communication is slower, mentoring is harder, output is harder to interpret. This reduces the net marginal product of hiring a junior. (source: The Broken Ladder.pdf)

2. **Lower promotion rate (λ)**: On-the-job learning slows when workers are remote. Proximity to coworkers increases feedback, especially for younger workers (Emanuel et al., 2026). A lower learning rate means the capital gain from eventually promoting a junior to senior is more heavily discounted — making the investment less attractive. (source: The Broken Ladder.pdf)

Both channels predict the same direction: firms hire proportionally fewer juniors as WFH exposure increases. The model generates wage predictions consistent with empirical patterns: WFH raises the senior-to-junior wage premium and lowers the junior replacement rate — and both auxiliary margins move with WFH exposure but not GenAI exposure in the data. (source: The Broken Ladder.pdf)

---

## Robustness Exercises

The WFH-dominant pattern survives an unusually comprehensive battery of robustness tests:

- **Non-parametric co-treatment controls**: replacing the linear GenAI control with step functions of progressively finer quantile resolution. WFH coefficient stable at every resolution; GenAI coefficient collapses to zero with even a single above-median WFH dummy.
- **Selection on unobservables** (Cinelli-Hazlett): the WFH robustness value is 3–5× larger than the GenAI value (0.05–0.09 vs. 0.01–0.03). A confounder explaining only 1–3% of residual variation would suffice to kill the GenAI effect; killing WFH requires 5–9%.
- **Measurement error simulation** (Monte Carlo): implausibly high noise in the GenAI exposure index (signal reliability R = 0.50) would be required to produce the WFH-dominant pattern if GenAI were the true driver. For the postings outcome, misattribution rate is 0% at every noise level.
- **Alternative exposure measures**: WFH coefficient larger in magnitude than GenAI in 22 of 24 combinations of two WFH measures × three GenAI measures.
- **Residualized single-treatment designs**: WFH residualized on GenAI remains a robust predictor; GenAI residualized on WFH is small, insignificant, or wrong-signed.
- **Leave-one-out occupational robustness**: WFH-dominant pattern holds after dropping each of 18 2-digit O\*NET occupation groups individually.
- **Country-by-country**: WFH negative and significant in all four countries on new hires; GenAI insignificant in 7 of 8 country×design cells. (source: The Broken Ladder.pdf)

(source: The Broken Ladder.pdf)

---

## What the Paper Does Not Claim

The authors are careful about scope:

- "We do not interpret this evidence as ruling out strong impacts of GenAI on labor markets — our findings bear only on the **relative hiring of junior and senior workers up to 2025**."
- They acknowledge the analysis covers an early period (ChatGPT released November 2022; post-period is 2023–2025) when GenAI adoption was still accelerating.
- They do not address mass unemployment or absolute job loss — only the relative seniority composition of new hires.
- They explicitly call for firm-level GenAI adoption measures with independent variation from WFH, and a longer post-period, to track how effects evolve. (source: The Broken Ladder.pdf)

---

## The Optimism Argument

The authors frame the WFH-dominant finding as "cause for optimism" relative to the AI-doomer view:

> "WFH delivers substantial benefits to workers and firms, and the organizational frictions it creates around supervising and developing early-career workers are surmountable through the diffusion of managerial practices better suited to remote-work environments. More dramatic policy remedies would be required if GenAI was the main driver of the junior-hiring decline." (source: The Broken Ladder.pdf)

If WFH is the mechanism, the remedy is adapting management practice — hybrid policies, structured onboarding, remote mentoring protocols. If GenAI is the mechanism, remedies would require wage subsidies, differential tax treatment, or other structural interventions. The diagnosis determines the prescription. (source: The Broken Ladder.pdf)

---

## Implications for the Wiki's Labor Market Narrative

This paper directly complicates several claims in this wiki:

| Wiki finding | Status after Broken Ladder |
|---|---|
| Anthropic's 14% young-worker hiring slowdown attributed to AI ([[anthropic-labor-market-index]]) | The slowdown is real; the AI attribution is contested — WFH is the more robust predictor in joint designs |
| BCG Divergent segment: AI automates junior tasks first ([[ai-labor-disruption-segments]]) | The Divergent pattern is real; its cause may be WFH-driven supervision costs rather than task automation per se |
| "The entry-level hiring slowdown is the mechanism to watch" (index Key Themes) | Now requires the caveat: the mechanism behind the slowdown is debated; WFH and AI exposure are highly collinear |

**What the paper reinforces:**
- The CTE protected-sector thesis gains structural support: electricians and construction workers sit at the *bottom* of both WFH and GenAI exposure rankings — doubly insulated from both shocks
- The Anthropic paper's finding that AI exposure is concentrated in high-skill white-collar workers holds — these are exactly the workers most affected by WFH, which is why separating the two effects is hard
- The broader caution about exposure-based designs in AI labor market research extends to several findings this wiki has cited

---

## Student Behavioral Response: Gallup/Lumina 2026 (June 2026)

A Gallup and Lumina Foundation survey of 3,801 US college students published in 2026, cited by Justin Spelhaug ([[spelhaug-microsoft-elevate]]), provides behavioral evidence that young people are registering the broken-ladder dynamic — and acting on it: (source: Microsoft's AI Education Lead Says Job Fear Is Real. Here's The Fix.md)

- **47%** had seriously considered changing their major because of AI's potential impact on the job market
- **16%** already had (source: Microsoft's AI Education Lead Says Job Fear Is Real. Here's The Fix.md)

This is not survey data about *awareness* of AI's labor market effects — it is data about *behavioral response*. Nearly half of enrolled students are reconsidering their course of study specifically because of AI-driven career risk. One in six has already made the change.

The Broken Ladder's contribution to interpreting this data: the junior-hiring decline is real regardless of whether its proximate cause is WFH organizational frictions or AI task automation. Students reading Spelhaug's "low-hire, low-fire job market" description for new entrants are responding to an observable career environment — not to a contested causal attribution. Whether WFH or AI is the primary mechanism behind that environment, the environment itself is real, and these students are making rational responses to it.

The Bay Area class of 2026 ([[nyt-teens-trade-classes]]) represents the same phenomenon in a different population: high school seniors explicitly avoiding tech careers and pivoting to trades as an AI hedge. The Gallup/Lumina data shows this pattern is not just visible in the AI capital — it is widespread among enrolled college students nationwide.

**A precise, federally sourced statistic for the empirical fact being explained**: [[safest-college-degrees-forbes]] (August 2026) cites the Federal Reserve Bank of New York's finding that recent-graduate unemployment reached **5.6% in Q2 2026**, surpassing the overall workforce rate of 4.2%. Against workers of all ages, recent graduates have had higher unemployment every month since January 2021, reversing the 1990s–2010s norm; against young workers generally, the same-age comparison, they still have lower unemployment, but the 1.75-point advantage in 2026 is the smallest since 1990 (source: College-labor-data.xlsx; see [[ny-fed-recent-grads-labor-market]]). The degree's job-security advantage has narrowed to a record low rather than inverted. This is a more specific, recently dated figure than the "8-11 percentage-point decline in junior-hire share" language this page already documents, and it corroborates the same underlying phenomenon this page is centrally about — regardless of whether WFH or AI proves to be the primary driver. (source: The College Degrees Considered Safest From AI Disruption.md)

**Attitudinal confirmation that the underlying anxiety is real, rising, and age-concentrated**: [[pew-young-adults-ai-anxiety]] (August 2026) finds that adults under 30 are the only age group whose AI-related concern is still climbing — from 31% (2021) to 55% (2026) saying they're more concerned than excited about AI — while other age groups' concern has plateaued since roughly 2023. Belief that AI will reduce the number of jobs has also risen sharply among young adults specifically (61% to 73% between 2024 and 2026). This is stated-attitude evidence, distinct from the revealed-behavior evidence (major-switching, trade enrollment) above, but pointing in the same direction from a different methodology — independent corroboration that the junior-hiring-decline environment this page investigates is something young people themselves perceive and are anxious about, whatever its ultimate cause. (source: Young adults in the U.S. are increasingly wary of AI, concerned it will take jobs.md)

## The Canaries Dashboard: A Subsequent Corroboration (June 2026)

Stanford Digital Economy Lab's Canaries Dashboard ([[stanford-del-ai-economic-indicators]], Brynjolfsson et al., June 2026) explicitly situates this paper in its broader debate context and extends the early-career employment finding into live 2026 ADP payroll data. Two points of contact with Lambert & Schindler's argument:

**Corroboration of the early-career signal**: The Canaries Dashboard finds early-career (22–25) employment shrinking 3.8% a year on average in the most AI-exposed occupations from ChatGPT's launch to April 2026, while growing 2.0% a year in the least exposed. The decline has continued since Lambert & Schindler's post-period (2023–2025): −4.2% year over year in November 2026. The least exposed jobs are now falling too, by 1.3% (source: AIEI_RN01_Jun26.pdf; AIEI_MU_Dec26.pdf).

**The automation/augmentation handle**: The Canaries Dashboard decomposes AI usage at the occupation level into automation-type (AI replaces worker involvement) and augmentation-type (AI assists workers who remain in the loop). The finding: **automation usage** predicts employment decline; **augmentation usage** does not. This is a mechanism-level distinction that exposure-based designs — including the total GenAI exposure measure Lambert & Schindler use — cannot make. The WFH confound argument applies to total exposure; it does not directly address whether the employment-contracting occupations are predominantly automation-heavy rather than augmentation-heavy in their actual AI usage.

Lambert & Schindler's finding remains methodologically sound within its scope — the WFH coefficient is robust and the GenAI coefficient attenuates in joint-treatment designs using total exposure. But the Canaries Dashboard's automation/augmentation decomposition opens a second mechanism channel that the WFH confound critique does not foreclose. The debate is not closed. (source: AIEI_RN01_Jun26.pdf)

## A Direct Empirical Challenge: Non-Teleworkable Occupations

[[canaries-coal-mine-brynjolfsson]] (Brynjolfsson, Chandar & Chen, November 2025) — the academic working paper underlying the Canaries Dashboard above — runs a robustness check that speaks more directly to this page's central claim than the automation/augmentation decomposition does. The authors restrict their sample to **non-teleworkable occupations only** (bank tellers, travel agents, tax preparers — jobs that cannot be done remotely under any circumstances) and find the AI-exposure-driven employment decline for 22-25 year-olds **still holds**.

This is a genuine tension, not just a complementary mechanism. If Lambert & Schindler are correct that WFH organizational friction — not AI task automation — is the primary driver of the junior-hiring decline, that effect should not appear among occupations where remote work was never an option in the first place. Its persistence in non-teleworkable settings is evidence for an AI-specific channel operating independently of WFH. (source: CanariesintheCoalMine_Nov25.pdf)

The two papers use different designs (Lambert & Schindler: joint-treatment DiD on total exposure measures across four countries; Brynjolfsson et al.: firm-time fixed-effects event study on US ADP data, with the teleworkability check as one robustness test among many) and cover different populations and time windows, so this is not a clean head-to-head refutation. But per the wiki's rule to flag contradictions explicitly: **the non-teleworkable-occupation finding is the most direct empirical challenge to this page's central thesis currently in the wiki**, and it should be weighed alongside — not simply subordinated to — the WFH-attribution argument above.

## August 2026 Update: A Direct Replication of This Page's Own Specification

The August 2026 update to [[canaries-coal-mine-brynjolfsson]] goes further than the non-teleworkable robustness check above: the authors **directly replicate this paper's own state-by-occupation joint-treatment event-study specification** inside the ADP payroll data — same AI-exposure measure (Eloundou et al.), the same Lambert & Schindler work-from-home measure, the same joint-treatment design (equation 8 of the L&S paper), applied to a different dataset. (source: Canaries_August2026.pdf)

The result reverses the pattern this page reports above. In the ADP replication, when AI exposure and WFH exposure are entered **jointly**, the **AI-exposure coefficient grows** over the sample period (from −0.64 percentage points per SD in 2022 to −1.52 by 2025) while the WFH coefficient shrinks toward zero and is mostly statistically insignificant — the opposite of the Table above's "WFH coefficient stable (−1.42 to −1.57pp); GenAI attenuates heavily" finding in the Revelio data.

This is a materially different kind of evidence than the non-teleworkable check: it is not a new robustness test on a related question, but the **identical specification run on a different dataset**, producing the **opposite conclusion**. The Canaries authors' own interpretation is that the reversal traces to differences between the underlying data sources — ADP's administrative payroll records versus Revelio's résumé/professional-social-media-derived seniority classifications — rather than a flaw in either paper's methodology. This does not settle the debate in either direction; if anything, it demonstrates the debate is more fundamental than a specification disagreement, since holding the specification fixed and only changing the data source flips the result. Per the wiki's contradiction-noting rule, this is recorded as an open methodological puzzle, not resolved here.

## A Third Test, in Census Administrative Data (September 2026)

[[graduating-into-disruption-census]] (Orr, Tucker & Warren, U.S. Census Bureau) assigns AI exposure by **college major** rather than by occupation, and tests this page's WFH explanation in two ways: a continuous major-by-year WFH control, and a replication of the Lambert & Schindler joint-treatment specification. WFH and AI exposure correlate even more tightly at the major level (0.88) than at the occupation level (0.77). Even so, post-ChatGPT employment coefficients are "nearly identical" to baseline, and the earnings gap relative to the long-run average survives (source: Gradiating into Disruption.pdf).

This makes Census LEHD data the **second independent dataset**, after ADP, in which the AI effect survives the WFH critique. The authors are careful to say collinearity limits how cleanly the two shocks can be separated, so this sharpens rather than closes the debate. The earlier [[no-country-young-grads-burning-glass]] report (July 2025) had already proposed pandemic-era lean staffing and employer risk aversion as co-drivers alongside AI — a "multiplicative" framing compatible with both sides of this debate (source: No+Country+for+Young+Grads+V_Final7.29.25+(1).pdf).

## September 2026: An Adoption-Based Design on the Same Revelio Data

[[ai-labor-demand-41-countries]] uses the same Revelio data source as this paper, but compares firms that actually adopted AI with matched non-adopters and instruments adoption with peer adoption near the parent's headquarters. Because matching is within country and sector on baseline AI exposure, the authors note it also controls for factors that track exposure, including "the scope for remote work," citing this paper (source: HowDoesAIChangeLaborDemand.pdf). It still finds a 1.9-point fall in the junior share at adopters, in 23 of 31 countries (source: HowDoesAIChangeLaborDemand.pdf). This is a third, methodologically distinct result pointing to an AI-linked junior shift, alongside the ADP and Census replications above.

## A Third Explanation: The Hiring Process (December 2026)

An MIT working paper attributes about one-fifth of the relative entry-level hiring decline to neither remote work nor task automation, but to AI making applications less informative. Its measure of exposure is unrelated to remote-work exposure, and its results hold when remote work and AI exposure are both controlled for (source: Whitney Zhang - MIT Econ - JMP.pdf; see [[ai-hiring-signal-erosion-mit]]). It does not settle this page's debate: it adds a separate cause and leaves most of the decline to others.

## Opinion Shifts, but the Question Is Not Retested (December 2026)

The *New York Times* reports that alternative explanations, including remote work, have become less convincing on their own now that most workers are back in the office (source: A.I. Is Slowing the Hiring of Young Workers.md; see [[nyt-ai-slowing-young-worker-hiring]]). It does not mention this paper. Two new studies do not settle the matter either: the Cleveland Fed does not test remote work (source: ec 202626 Job Finding and Unemployment in the Age of AI.pdf; see [[cleveland-fed-job-finding-ai]]), and Burning Glass says its data cannot separate AI from it (source: 6b05a952b31a58b635cbb2d6_Fewer_Rungs_New_Bridges_20261124_v16_-_designed.pdf; see [[fewer-rungs-new-bridges-burning-glass]]).

## Related pages

- [[anthropic-labor-market-index]]
- [[labor-market-polarization]]
- [[stanford-del-ai-economic-indicators]]
- [[bcg-ai-reshapes-jobs]]
- [[ai-labor-disruption-segments]]
- [[cte-and-ai]]
- [[relational-economy]]
- [[sinead-bovell-job-market]]
- [[ai-job-apocalypse-klein]]
- [[ai-economics-scan-2026]]
- [[nyt-teens-trade-classes]]
- [[spelhaug-microsoft-elevate]]
- [[canaries-coal-mine-brynjolfsson]]
- [[safest-college-degrees-forbes]]
- [[pew-young-adults-ai-anxiety]]
- [[goldman-sachs-ai-labor-squeeze]]
- [[graduating-into-disruption-census]]
- [[no-country-young-grads-burning-glass]]
- [[entry-level-labor-market]]
- [[ai-labor-demand-41-countries]]
- [[ny-fed-recent-grads-labor-market]]
- [[ai-hiring-signal-erosion-mit]]
- [[nyt-ai-slowing-young-worker-hiring]]
- [[cleveland-fed-job-finding-ai]]
- [[fewer-rungs-new-bridges-burning-glass]]
