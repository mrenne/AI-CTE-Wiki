# AI Is Reshaping the Economy — Good Luck Measuring How (Casselman, NYT)

**Summary**: A July 2026 New York Times piece by Ben Casselman surveying why economists cannot yet agree on AI's real effect on jobs, wages, or productivity — government statistics are outdated and underfunded, private data sources conflict with each other, and non-AI shocks (COVID, interest rates, immigration policy) make attribution nearly impossible.

**Sources**: `raw/misc/A.I. Is Reshaping the Economy. Good Luck Measuring How.md`, `raw/misc/Goldman studied where AI is squeezing labor markets. Here's what it found.md`, `raw/misc/AI was supposed to hit new grads hard. So far, unemployment data says otherwise..md`, `raw/PDF/HowDoesAIChangeLaborDemand.pdf`, `raw/misc/AI could displace one in 11 workers, Goldman says, but the layoffs ar….md`, `raw/PDF/AIEI_MU_Nov26.pdf`, `raw/misc/The Labor Market for Recent College Graduates.md`, `raw/PDF/AIEI_MU_Dec26.pdf`

**Last updated**: 2026-12-21

---

## Overview

Casselman's core claim is not that AI's economic effects are small — it's that they are currently unmeasurable with confidence, and by the time measurement catches up, it may be too late for policymakers to respond. "The stakes are super high," Economic Innovation Group's Nathan Goldschlag tells the Times. "Getting the policy right is going to depend on getting the measurement right." (source: A.I. Is Reshaping the Economy. Good Luck Measuring How.md)

This is a meta-level contribution to the wiki: rather than adding another data point about AI's labor market effect, it explains *why* the data points the wiki has already collected (e.g. [[anthropic-labor-market-index]], [[bcg-ai-reshapes-jobs]], [[stanford-del-ai-economic-indicators]]) diverge so sharply from one another.

## Why the Signals Conflict

**Government data is structurally outdated.** The Bureau of Labor Statistics' monthly jobs report breaks out manufacturing, retail, and construction — but not technology, which is scattered across categories like "information" alongside newspapers and film studios. The most recent detailed occupational breakdown is from May 2025 — over a year old at time of publication, "an eternity ago in the fast-evolving world of A.I." (source: A.I. Is Reshaping the Economy. Good Luck Measuring How.md)

**Exposure measures disagree even in direction.** A Northwestern/American University study (cited in the article) found that switching between different AI-exposure measures could flip not just the *magnitude* but the *sign* of AI's estimated employment effect — hurting employment under some measures, helping under others. Economist Michelle Yin: "It's like going to the doctor and getting three different diagnoses for the same condition." (source: A.I. Is Reshaping the Economy. Good Luck Measuring How.md)

**Private data sources conflict too.** The Stanford Digital Economy Lab, using ADP payroll data, found entry-level jobs declining sharply in the most AI-exposed sectors since 2022 — Erik Brynjolfsson calls it a "canary in the coal mine." But research from Ramp (expense-management data) and Revelio Labs found that companies using AI *most intensely* were adding jobs *faster* than slower adopters. Both data sets are non-representative in different directions: ADP skews toward large, established firms; Ramp skews toward tech-savvy firms. (source: A.I. Is Reshaping the Economy. Good Luck Measuring How.md)

**Federal statistical capacity is shrinking.** Falling survey response rates and budget shortfalls are degrading the government's ability to measure what's happening in real time. Former BLS commissioner Erika McEntarfer: "The data we're currently using to understand A.I.'s impact on the labor market is in jeopardy because of funding shortfalls." A bipartisan Senate bill (Kelly, Banks, Young) introduced in June 2026 would expand federal AI labor-market data collection and require an annual impact report. (source: A.I. Is Reshaping the Economy. Good Luck Measuring How.md)

## The J-Curve Explanation

Brynjolfsson's J-curve theory — companies initially become *less* productive while experimenting with a new general-purpose technology, then see rapid gains once they learn to use it — is offered as one explanation for why the current signals are so mixed: most companies may still be on the downward part of the J. This directly echoes [[ai-economics-scan-2026]]'s "still early days" framing and Bryan Alexander's three-scenario ambiguity (jobs created / jobs destroyed / jobs unchanged in count). (source: A.I. Is Reshaping the Economy. Good Luck Measuring How.md)

## What Isn't in Dispute

Researchers broadly agree on two things: (1) AI's effect on the *aggregate* economy has been limited so far, and (2) untangling AI's effect from other simultaneous shocks — COVID, high interest rates, immigration and trade policy swings — will only get *easier* over time as those other shocks fade, even as the AI signal itself keeps changing. (source: A.I. Is Reshaping the Economy. Good Luck Measuring How.md)

## Relationship to the Wiki's Existing Evidence

This piece functions as an epistemic caveat layered over the wiki's growing labor-market evidence base rather than a new empirical claim. It should be read alongside, not instead of:

- [[anthropic-labor-market-index]] and [[stanford-del-ai-economic-indicators]] — both are exactly the kind of "private data source" the article warns can't be assumed representative
- [[bcg-ai-reshapes-jobs]] and [[ai-occupational-exposure-index]] — both use AI-exposure measures of the type the article says can flip sign depending on methodology
- [[ai-economics-scan-2026]] — Bryan Alexander's scan reaches the same "still early days, signals contradictory" conclusion via a different route (news/signal aggregation rather than a measurement-methodology critique)

## A New Corroborating Signal from Outside the US Data Ecosystem

[[goldman-sachs-ai-labor-squeeze]] (Goldman Sachs, August 2026) is relevant to this page in a specific way: it is the first source in the wiki's evidence base to test the pattern documented in ADP/Anthropic US data ([[canaries-coal-mine-brynjolfsson]], [[anthropic-labor-market-index]]) against **entirely independent, cross-country data** (Goldman's own occupational analysis across the US, Germany, Australia, Canada, France, and the UK). The direction of the finding replicates — entry-level, automation-exposed occupations show hiring headwinds in every country studied — even though the measurement-methodology critique this page documents (exposure indices can flip sign depending on which measure is used) should, in principle, make such cross-country replication difficult if the underlying signal weren't real. This doesn't resolve the magnitude disputes this page documents, but it is evidence that the *directional* finding is not an artifact of any single country's data infrastructure or a single exposure-measurement choice. (source: Goldman studied where AI is squeezing labor markets. Here's what it found.md)

## Implications for CTE

1. **Occupational exposure indices (AIOE, Task Routinization) used throughout the wiki's CTE sources carry real methodological uncertainty.** The [[ai-occupational-exposure-index]] cluster-grouping rankings should be read as directional evidence, not precise forecasts — the underlying measurement technology is contested even among economists.
2. **CTE data literacy should include measurement skepticism.** If professional economists cannot agree on which direction AI is pushing employment, CTE programs teaching data analysis or business intelligence should model that same epistemic humility rather than presenting single-source AI-impact statistics as settled fact.
3. **Policy timing risk is real for CTE funding decisions.** Goldschlag's warning that "by the time the data is clear, it could be too late for policymakers to figure out how to respond" applies directly to CTE program funding and curriculum decisions — waiting for definitive data before adapting programs carries its own risk.

## September 2026: The Disagreement Continues, With a Framework

Two September 2026 sources sharpen this page's theme. [[cesifo-recent-grads-unemployment]] finds recent-graduate unemployment normal in CPS survey data, while ADP-based work finds large employment shortfalls in exposed occupations. Ars Technica attributes this partly to what each dataset measures (source: AI was supposed to hit new grads hard. So far, unemployment data says otherwise..md). [[ai-labor-demand-41-countries]] supplies a theoretical reason studies can conflict: comparisons of AI adopters with non-adopters and economy-wide employment changes "can have opposite signs," because adopters can grow by taking market share even as aggregate employment falls (source: HowDoesAIChangeLaborDemand.pdf). Its model also helps explain why firm surveys (most firms report no AI employment effect) can coexist with sector-level shifts (source: HowDoesAIChangeLaborDemand.pdf).

## Gross Job Losses vs. the Unemployment Rate (October 2026)

[[goldman-ai-displacement-cyclical]] explains why its displacement forecast uses gross job losses rather than unemployment: "the jobless rate hides people," since some displaced workers find jobs quickly and others "exit the labor force" (source: AI could displace one in 11 workers, Goldman says, but the layoffs ar….md). Historically, each 1% technology-driven productivity gain raised gross job losses by 0.5–0.6 points but unemployment by only 0.3–0.4 points at its peak, fading to zero within two years (source: AI could displace one in 11 workers, Goldman says, but the layoffs ar….md). That is another reason unemployment-based measures (like CESifo's) can look calm while other measures show disruption.

## November–December 2026: Mixed Adoption Signals, Ordinary Statistics, and a Value Measure Outside GDP

Stanford's dashboard shows the measurement gap this page describes. In its November update, GDP and productivity "are growing at their usual pace," and only 3 of 12 macro indicators sit clearly above pre-2020 trends (source: AIEI_MU_Nov26.pdf). Its GDP-B Surplus Observer estimates that US users would need $213B a year (November 2026) to give up generative AI, value that free and low-cost tools add to people's lives without adding much to GDP (source: AIEI_MU_Dec26.pdf).

The December update shows how hard both things are to measure (source: AIEI_MU_Dec26.pdf):

- **Adoption.** One survey has generative AI use at work falling from 45.2% of employed adults in May to 40.5% in August. Gallup's measures, which count any AI tool, rose from 52% to 53%.
- **Value.** The average payment users would need to give up AI for a month rose to $141, but the median stayed at about $12, so the total depends heavily on a minority of users (wiki inference).
- **Revisions.** The July value estimate changed from $183B to $181B between updates (source: AIEI_MU_Nov26.pdf; AIEI_MU_Dec26.pdf).

The adoption figures in the wiki now range from 15% to 53% depending on what is counted; see the comparison table on [[stanford-del-ai-economic-indicators]].

## Another Divergence: Unemployment Down, Underemployment Up (November 2026)

The NY Fed's Q3 2026 recent-graduate figures add a further case where headline joblessness and job quality point different ways: unemployment fell to 5.2% while underemployment rose to 42.5% (source: The Labor Market for Recent College Graduates.md; see [[ny-fed-recent-grads-labor-market]]).

## Related pages

- [[ai-economics-scan-2026]]
- [[anthropic-labor-market-index]]
- [[bcg-ai-reshapes-jobs]]
- [[stanford-del-ai-economic-indicators]]
- [[ai-occupational-exposure-index]]
- [[labor-market-polarization]]
- [[ai-token-costs-throttling]]
- [[goldman-sachs-ai-labor-squeeze]]
- [[canaries-coal-mine-brynjolfsson]]
- [[ai-labor-demand-41-countries]]
- [[cesifo-recent-grads-unemployment]]
- [[goldman-ai-displacement-cyclical]]
- [[education-to-workforce-data-systems]]
- [[ny-fed-recent-grads-labor-market]]
