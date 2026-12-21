# The Evidence Base on AI in K–12 Education

**Summary**: Stanford SCALE's March 2026 review of 818 papers on AI in K–12 education found only 20 with strong causal evidence and none on student learning in U.S. K–12 settings. A November 2026 update raises the count to 52.

**Sources**: `raw/PDF/The Evidence Base on AI in K-12 Report.pdf`, `raw/PDF/Your Brain on ChatGPT.pdf`, `raw/misc/Meta-analysis on the influence of AI agents on K-12 student cognitive performance.md`, `raw/PDF/The Illusion of Understanding.pdf`, `raw/video/New Book Podcast_ AI Unplugged_ The Hype and Hope in Education Futures.md`, `raw/blog/AI is making you faster AND slower, better AND worse at your job.md`, `raw/blog/The _Cognitive Offloading_ Paradox.md`, `raw/misc/Senate Hearing on Artificial Intelligence and K-12 Education.md`, `raw/PDF/The Evidence Base on AI in K-12 November 2026 Review.pdf`

**Last updated**: 2026-12-21

---

**⚠ Updated in November 2026.** This page describes the March review. The update adds 32 studies, five of them student studies in US K–12 settings, and finds that educational AI tools do not always beat general chatbots (source: The Evidence Base on AI in K-12 November 2026 Review.pdf; see [[evidence-base-ai-k12-november-2026]]). Read the two pages together.

## What This Is

*The Evidence Base on AI in K–12 Education* was produced by Stanford University's SCALE (Stanford Center for Assessment, Learning and Equity) in spring 2026. It reviews 818 papers from the AI Hub for Education Research Repository and identifies 20 with sufficient methodological rigor to contribute to causal findings. Papers were assessed using the What Works Clearinghouse (WWC) Handbook standards. (source: The Evidence Base on AI in K-12 Report.pdf)

This report is the Stanford "overview paper" referenced in the [[sal-khan-khanmigo-limits]] Chalkbeat article, which described the evidence base as "extremely limited." The full report confirms and quantifies that characterization.

## The Headline Numbers

- **818 papers** reviewed in total
- **20 papers** with strong enough causal evidence to contribute to key findings
- **0 high-quality causal studies** on student learning in U.S. K–12 settings
- **8 causal studies** on educator use; **12 causal studies** on student use
- **64%** of causal research conducted in postsecondary settings
- **35%** of causal papers focus on math; heavily skewed away from literacy, social studies, language learning
- **8%** of papers are RCTs (randomized controlled trials)
- **59%** of all papers study students; the rest study educators or mixed populations (source: The Evidence Base on AI in K-12 Report.pdf)

The report's core conclusion: the field is data-poor, evidence is narrow in scope, most studies are short-duration, and findings from international or postsecondary contexts may not transfer to U.S. K–12 classrooms. (source: The Evidence Base on AI in K-12 Report.pdf)

## Key Finding 1: General-Purpose AI Harms Learning

The sharpest causal finding across student-facing studies is that general-purpose AI chatbots — tools that provide complete answers rather than guided hints — consistently undermine independent learning:

**The Turkey study (Bastani et al., 2025)**: ~1,000 high school students given access to a general-purpose AI chatbot to study for an exam performed *worse* than peers who worked through a textbook. Students given a tutoring-specific AI chatbot that provided *hints without direct answers* performed the same as textbook students. The general-purpose AI group showed higher performance during practice but crashed on the unassisted exam. (source: The Evidence Base on AI in K-12 Report.pdf)

**The essay recall study (Kosmyna et al., 2025)**: Writing essays with AI chatbot assistance reduced brain activity and weakened recall. In the first session, 83% (15 of 18) of AI essay writers could not quote from the essay they had just written; only 11% (2 of 18) of search-engine or no-tool users showed this failure (source: Your Brain on ChatGPT.pdf). Students *preferred* the AI experience while producing worse outcomes. The full study (see [[your-brain-on-chatgpt]]) adds an EEG neurological mechanism — LLM users showed up to 55% reduced directed neural connectivity in semantic and memory networks — and a longitudinal finding: after three sessions of AI-assisted writing, participants who then wrote without tools showed brain connectivity *below the baseline of peers who had never written essays at all*. Kosmyna et al. call this accumulation of long-term cognitive harm [[cognitive-debt]].

**The size of the drop**: in the same Turkey study, unfettered AI access improved practice grades but led to a **17% performance drop** on unassisted exams. A guardrailed version called "GPT Tutor" reduced this "crutch" effect. (source: The Evidence Base on AI in K-12 Report.pdf)

**Fischer et al. (2025)**, a separate study of 334 German university students, found something different: students with an AI chatbot outperformed those without, and unrestricted access beat restricted access. It measured one 25-minute session. (source: The Evidence Base on AI in K-12 Report.pdf)

*Corrected in December 2026: this page had credited the 17% drop to Fischer et al. and counted it as separate evidence from the Turkey study. It is the same study.*

**The reasoning quality study (Stadler et al., 2024)**: Students using general-purpose AI chatbots to research scientific issues produced lower-quality reasoning and argumentation than students using traditional search engines. (source: The Evidence Base on AI in K-12 Report.pdf)

**The widening gap study (Lehmann et al., 2025)**: Unrestricted AI chatbot access increased the volume of topics covered but *harmed* understanding and *widened achievement gaps* for students with low prior knowledge. (source: The Evidence Base on AI in K-12 Report.pdf)

> "While AI can reduce perceived difficulty and increase fluency, this may come at the cost of reduced independent reasoning and weaker knowledge acquisition." — Dr. Matthias Stadler (source: The Evidence Base on AI in K-12 Report.pdf)

> "Students keep bypassing heuristic guardrails — can we build a 'science of guardrails' to understand what works in education?" — Dr. Hamsa Bastani (source: The Evidence Base on AI in K-12 Report.pdf)

## Key Finding 2: Tutoring-Specific Design Outperforms General-Purpose AI

The Bastani et al. Turkey study directly compared tutoring-specific AI (hints, guided questions) to general-purpose AI (direct answers) and textbook control. The tutoring-specific AI matched the textbook condition on exam performance, while general-purpose AI underperformed it. (source: The Evidence Base on AI in K-12 Report.pdf)

This supports designing AI to guide students rather than hand over answers, as [[khanmigo]] was meant to do. **⚠ Newer evidence is mixed**: in one later study, US college students given immediate answers with explanations outscored those given hints first (source: The Evidence Base on AI in K-12 November 2026 Review.pdf; see [[evidence-base-ai-k12-november-2026]]).

**Socratic chatbots: students prefer what harms them.** Two studies examined Socratic AI chatbots (which ask guiding questions rather than providing answers). Students rated them as *less helpful* than direct-answer chatbots, despite evidence of better critical thinking outcomes. One study found students preferred Socratic chatbots to general-purpose chatbots for reflective thinking (Degen et al., 2025). The pattern: students' stated preferences diverge from their learning interests. (source: The Evidence Base on AI in K-12 Report.pdf)

**The illusion of understanding** (Abdelghani et al., 2026): In a study of 63 French middle-schoolers (ages 14–15) completing science tasks with ChatGPT, students demonstrated prompt quality discrimination and answer quality evaluation both at chance level — d' = 0.19 (p = 0.08) and d' = 0.07 (p = 0.65), respectively (source: The Illusion of Understanding.pdf). Students rated 71.4% of expert-assessed *low-quality* answers as "useful." Only 14 of 63 students asked any follow-up question. Average task success rate was M = 0.51, effectively at chance. The study coins the mechanism the "[[illusion-of-understanding]]": AI fluency is indistinguishable from expertise to this population, suppressing the mismatch signals that would otherwise trigger self-correction. Crucially: **positive AI attitudes negatively predicted interaction quality** (β = −0.39, p = 0.015), while metacognitive regulation was the key protective factor (r = 0.30, p = 0.022). This has direct implications for the Socratic chatbot paradox: the design that *feels most helpful* most reliably produces the illusion of understanding.

**Reading comprehension**: High-school students found AI use more enjoyable than traditional methods but showed better retention when AI was *complemented* by traditional strategies like note-taking, not used alone (Kreijkes et al., 2026). (source: The Evidence Base on AI in K-12 Report.pdf)

## Key Finding 3: Educator-Facing AI Shows More Promise

Eight causal studies on educator-facing tools show more consistent positive findings:

| Study | Intervention | Outcome |
|-------|-------------|---------|
| Roy et al. (2024) | ChatGPT for lesson prep (with guide) | ~25 min/week saved (27–31% reduction), no quality loss; AI use became more selective over time |
| Demszky et al. (2025) | Automated feedback on classroom discourse | Teachers' use of "focusing questions" +20% |
| Demszky et al. (2023) | Automated feedback on uptake of student ideas | Instructor uptake +10%; student satisfaction improved |
| Wang et al. (2025) | Tutor CoPilot: real-time expert-like suggestions | Student mastery +4 pp overall; +7 pp for less experienced tutors; +9 pp for lower-rated tutors |
| LearnLM Team, Google & Eedi (2025) | LearnLM coaching tutors | Student performance on subsequent topics +5.5 pp |
| Kim et al. (2021) | Weekly AI diagnostic reports to tutors | Significant improvements in student learning outcomes |
| Holstein et al. (2018) | Smart glasses with real-time student analytics | Teachers redirected attention to struggling students; narrowed learning gap |
| Ferman et al. (2021) | AI automated writing evaluation | Essay scores improved; teachers reinvested saved time in individual conversations with students |

**The expertise reversal finding**: AI pedagogical supports are *most beneficial* for less experienced and lower-rated educators. This inverts the usual pattern where well-resourced schools benefit most from new tools. If access is equitable, AI coaching could be an equalizer of teacher quality — particularly valuable given that under-resourced schools disproportionately employ novice teachers. (source: The Evidence Base on AI in K-12 Report.pdf)

**Dr. Dora Demszky (Stanford) draws a critical distinction**: Tools that *automate* teacher tasks may create efficiency but risk skill degradation and do not guarantee instructional quality. Tools that *build* teacher capacity — by providing consistent, customized feedback — are the higher-value design goal, and a domain where AI's cost and availability advantages over human coaching are most meaningful. (source: The Evidence Base on AI in K-12 Report.pdf)

## Key Finding 4: Equity Questions Are Largely Unanswered

The evidence base provides limited insight into how AI affects educational equity:

**Student access**: Digital literacy, infrastructure at home, and language accessibility all mediate AI's benefits. Many tools are optimized for English and may provide lower-quality or biased support for English language learners. Impacts on students with IEPs or 504 plans are essentially unstudied. (source: The Evidence Base on AI in K-12 Report.pdf)

**The widening gap risk**: Lehmann et al. (2025) found that AI chatbot access widened achievement gaps for students with low prior knowledge. AI may exacerbate rather than close existing inequities if deployed without deliberate design. (source: The Evidence Base on AI in K-12 Report.pdf)

**The educator equity opportunity**: The Tutor CoPilot evidence (Wang et al., 2025) suggests AI pedagogical supports may help equalize access to high-quality instruction by upgrading novice teacher performance. But equitable access to these tools is not guaranteed — under-resourced districts may rely on free general-purpose tools that are less effective or raise privacy concerns. (source: The Evidence Base on AI in K-12 Report.pdf)

For structural analysis of access barriers, see [[ai-privacy-and-institutional-adoption]].

## Student Wellness: An Understudied Frontier

Unlike earlier education technologies, AI blurs the boundary between purpose-built education tools and general-purpose social platforms. Survey data shows rapid growth in AI companion use by children and teens seeking emotional bonds with AI systems — a phenomenon that raises distinct developmental concerns beyond cheating and learning effects. (source: The Evidence Base on AI in K-12 Report.pdf)

The SAFE AI Companions Task Force (EDSAFE AI Alliance, 2026) organized a research agenda around five topics: mandated reporting, student data privacy, prosocial design and use, learning sciences and pedagogy, and benchmarking. (source: The Evidence Base on AI in K-12 Report.pdf)

This connects directly to the [[ai-delusional-spirals]] findings: unguided, emotionally responsive AI can amplify distorted beliefs in vulnerable users — a risk category that includes adolescents.

## AI Detection Software: Ineffective and Legally Risky

A practical implication for school leaders that goes beyond the research evidence: AI detection software should not be used as a primary enforcement mechanism. Murgatroyd ([[ai-unplugged-murgatroyd]], 2026) makes the sharpest formulation of this point available in the wiki:

> "AI detection software doesn't work. You're actually opening yourself to legal jeopardy. There are lots of cases where students are suing the school system or the university or college for falsely accusing them of plagiarism and academic misconduct."

The research literature confirms the unreliability premise — detection tools produce significant false positive rates, especially for non-native English speakers and students who have adopted direct, clear writing styles. Murgatroyd adds a legal liability angle: false accusation of academic misconduct based on faulty detection tools creates actionable discrimination claims that institutions are beginning to lose in court.

The correct response is assessment redesign, not better detection: design assessments so that AI substitution is either irrelevant (oral defense, live demonstration, process artifacts) or self-evidently traceable (portfolios with revision history, defended presentations). This aligns directly with the "build, analyze, defend" scaffold described below. (source: New Book Podcast_ AI Unplugged_ The Hype and Hope in Education Futures.md)

## Assessment Redesign: "Build → Analyze → Defend"

The most concrete practitioner-level assessment scaffold in the wiki comes from Murgatroyd ([[ai-unplugged-murgatroyd]], 2026). His three-stage framework:

1. **Build**: Students produce work — essay, project, analysis — with whatever AI assistance they choose
2. **Analyze**: Students critically interrogate the work — what did AI contribute? What's accurate? What's wrong? What's missing?
3. **Defend**: Students present orally to peers or teacher — explaining choices, defending claims, accounting for gaps in real time (source: New Book Podcast_ AI Unplugged_ The Hype and Hope in Education Futures.md)

> "Build, analyze, defend is the scaffolding process that actually increases cognition. If you don't do that, then we're likely to see a reduction in cognitive capabilities." (source: New Book Podcast_ AI Unplugged_ The Hype and Hope in Education Futures.md)

This scaffold is structurally isomorphic to the [[agentivism]] framework: Build = delegated agency; Analyze = epistemic monitoring; Defend = reconstructive internalization and transfer under reduced support. It is also the mechanism that renders AI detection moot — oral defense requires the student to demonstrate independent understanding regardless of how the written artifact was produced.

Murgatroyd's portfolio assessment model extends this: students build portfolios comprising oral work, video, poetry, images, and peer presentations, then present them publicly. "We're showing them what a rich learning portfolio looks like. We're modeling the behavior we think should be seen in classrooms." He frames learning as "a 50-year apprenticeship" — embedding lifelong skill development as the design goal rather than credential completion at a specific moment. (source: New Book Podcast_ AI Unplugged_ The Hype and Hope in Education Futures.md)

## What the Evidence Doesn't Tell Us

The report is candid about its limits:

- Most studies compare "AI access" vs. "no AI access" — leaving open how *design choices* shape outcomes
- Most evidence covers short-term task performance, not engagement, metacognition, or long-term skill development
- No studies on AI literacy development for students or teachers (a "timely topic" the report explicitly notes)
- No research on collaborative or group AI use — almost all studies examine 1:1 chatbot interactions
- Rapid AI tool evolution creates tension: long-term studies measure yesterday's tools (source: The Evidence Base on AI in K-12 Report.pdf)

The report closes with its central question: not just *whether* AI tools work on average, but *when, how, and for whom* they matter most. (source: The Evidence Base on AI in K-12 Report.pdf)

## A Broader Meta-Analytic View: Designed AI Interventions

The Stanford SCALE report focuses on high-quality causal evidence in U.S. K–12 contexts and finds predominantly sobering results for student-facing AI. A complementary picture comes from the [[ai-agents-k12-meta-analysis]] (Liu et al., 2026), which synthesizes 34 experimental studies and 73 effect sizes across broader international contexts.

Liu et al. find a **moderate positive overall effect** (g = 0.404, p < 0.001) for AI agents vs. conventional instruction on student cognitive outcomes. The two bodies of evidence are compatible rather than contradictory, because they measure different things:

- The Stanford report focuses on **general-purpose chatbots** (ChatGPT-style) used without scaffolding → harms learning
- Liu et al. include **intentionally designed AI educational interventions** (ITS, adaptive systems, structured conversational agents) → moderate benefits on average (source: The Evidence Base on AI in K-12 Report.pdf)

Design appears to matter, though later studies disagree on which features help ([[evidence-base-ai-k12-november-2026]]). What Liu et al. add that Stanford does not address:

- **Grade level matters sharply**: upper-primary students (grades 4–6) show the largest effects (g = 0.877); **high school students show near-zero, non-significant effects** (g = 0.037). This has direct implications for CTE (which primarily serves high school students).
- **Subject matters**: language/literacy benefits strongly (g = 0.830); natural science shows a non-significant negative effect (g = −0.065) — AI agents don't support open-ended scientific inquiry
- **49% of individual effect sizes are negligible or negative** despite the positive average — context matters far more than any pooled number suggests

(source: Meta-analysis on the influence of AI agents on K-12 student cognitive performance.md)

## Does Design Change the Result? The Offloading Survey

[[hardman-cognitive-offloading-paradox]] offers one possible reading of Key Finding 1: the negative studies tested AI use without design, and designed use might give different results. It rests on a survey of 912 students in China, Europe and the US (Wang & Zhang, 2026), which found a **U-shaped link** between offloading work to AI and self-reported transformative learning (source: The _Cognitive Offloading_ Paradox.md). In Hardman's interpretation (source: The _Cognitive Offloading_ Paradox.md):

- **Zone 2** (scattered use, which Hardman says is most current use) is worse than no AI.
- **Zone 3** (delegating whole categories of work) is best, if the freed capacity goes into higher-order thinking.

Treating AI as a partner was linked to both more critical checking (β=0.335) and more offloading (β=0.351), and both were linked to deeper learning (source: The _Cognitive Offloading_ Paradox.md).

**How this compares with Key Finding 1.** The two kinds of evidence are not equal. The Turkey study tested students on unassisted exams. Wang & Zhang is a survey measuring self-reported learning, its curve came from a post-hoc analysis, and the wiki knows it only secondhand. It does not overturn the experimental findings, and labeling those studies "Zone 2" is an interpretation, since none of them measured zones.

**The performance-capability gap (Xu et al., 2026).** Hardman cites a review of 35 studies in which the effect was g=0.751 for AI-assisted performance and g=0.369 for independent performance (source: The _Cognitive Offloading_ Paradox.md). This supports assessing students without AI.

**What it suggests for practice** (source: The _Cognitive Offloading_ Paradox.md): have learners think first, build checking into the workflow, and include unassisted assessment. The advice to delegate whole categories of work is the least tested part, especially for K-12 students (wiki observation).

## Organizational Evidence: The Productivity Funnel

[[hardman-ai-faster-slower]] (Hardman, 2026) adds a workplace-scale layer to the educational evidence reviewed above. The two bodies of evidence are structurally consistent: the same AI-production/human-attenuation pattern that characterizes student AI use also characterizes organizational AI deployment.

The key numbers from Demirer, Musolff & Yang (2026), 100,000+ GitHub developers across three AI tool generations:

> **+740% code produced → +65% review requests → only ~20% more shipped releases**

Every human-dependent stage between production and finished output absorbs the gain. The parallel to the crutch effect (Bastani et al., 2025) and the learning-performance paradox ([[building-ai-companions]]) is direct: AI dramatically increases the volume of output while the downstream human stages — review, consolidation, genuine understanding — attenuate the gain. (source: AI is making you faster AND slower, better AND worse at your job.md; The Evidence Base on AI in K-12 Report.pdf)

**Organizational failure rates at scale** (Hardman, drawing on independent sources):
- MIT Project NANDA (2025): ~**95% of organizations** see no meaningful measurable return from GenAI — only ~5% generate real business impact
- RAND (2025): AI project failure rate **above 80%** — twice the rate of comparable non-AI IT projects; the technology usually worked; downstream human conversion failed
- Gartner (2025): **60%** of AI projects expected to be abandoned without AI-ready data foundations

These numbers should temper predictions about how quickly AI tools will transform learning and work. The 95% no-return finding in organizations that have made deliberate AI investments with dedicated resources far exceeds the "extremely limited" evidence problem in K–12 — they reflect active deployment failures, not just a lack of research. (source: AI is making you faster AND slower, better AND worse at your job.md)

**The "enter high in the chain" principle** (Demirer et al., drawn from Hardman) is the strategic implication this evidence base points toward: AI aimed at lower-value, upstream tasks (generating more content, producing first drafts) drains its gains through every human-review stage that remains. AI aimed at higher-value stages — where the consequential cognitive work lives — has fewer human stages left to drain the gain. In educational terms: AI for assessment feedback, metacognitive calibration, and teacher coaching (all of which show positive evidence above) enters higher in the chain than AI for content generation or practice-problem supply. (source: AI is making you faster AND slower, better AND worse at your job.md)

## Independent Corroboration: Congressional Testimony

Erin Mote (CEO, InnovateEDU), testifying before the Senate HELP subcommittee in June 2026, stated under direct questioning: "there is currently no high-quality causal studies on the long-term effects of A.I. on student learning, equity, or social emotional development... What we have is a number of studies that are short-term and tool based." (source: Senate Hearing on Artificial Intelligence and K-12 Education.md)

This is a striking independent confirmation of this page's central finding — reached via a completely different methodology (advocacy-informed congressional testimony rather than systematic literature review) and a completely different institutional vantage point (a nonprofit/policy CEO addressing federal lawmakers rather than academic researchers). See [[senate-hearing-ai-k12-education]] for the full hearing summary.

## Relationship to This Wiki

This report is the most comprehensive causal evidence base for claims made across multiple pages:

- The "extremely limited" evidence characterization in [[ai-in-k12-education]] now has specific numbers (818 papers, 20 causal)
- The tutoring design findings directly support [[ai-tutoring]]'s conditions for effectiveness
- The general-purpose AI harm findings provide empirical grounding for [[agentivism]]'s propositions (P2, P3, P4)
- The educator AI findings add a new dimension to [[ai-tutoring]] and [[khanmigo]]
- The equity and widening-gap findings deepen [[cte-and-ai]]'s equity section
- [[one-click-away-khanmigo-rct]] (August 2026) is a two-year, 18-school randomized trial of an AI tutor program. It points to engagement, not access, as the main limit, but it could not isolate the tutor's effect

## Related pages

- [[ai-in-k12-education]]
- [[ai-tutoring]]
- [[agentivism]]
- [[khanmigo]]
- [[sal-khan-khanmigo-limits]]
- [[cte-and-ai]]
- [[ai-privacy-and-institutional-adoption]]
- [[ai-delusional-spirals]]
- [[your-brain-on-chatgpt]]
- [[cognitive-debt]]
- [[ai-agents-k12-meta-analysis]]
- [[illusion-of-understanding]]
- [[middle-path-ai-literacy-nurenberg]]
- [[building-ai-companions]]
- [[one-click-away-khanmigo-rct]]
- [[hardman-ai-faster-slower]]
- [[hardman-cognitive-offloading-paradox]]
- [[senate-hearing-ai-k12-education]]
- [[learning-performance-paradox]]
- [[ai-literacy]]
- [[evidence-base-ai-k12-november-2026]]
