# AI in K-12 Education

**Summary**: An overview of how generative AI is — and isn't — reshaping K-12 schools, with a focus on tutoring, academic integrity, teacher roles, and the early evidence base.

**Sources**: `raw/blog/The education of Sal Khan and the limits of his chatbot.md`, `raw/PDF/Applied-Co-Intelligence–Preparing-Career-and-Technical-Education-Learners-for-an-AI-Driven-Workforce-FINAL.pdf`, `raw/PDF/The Evidence Base on AI in K-12 Report.pdf`, `raw/blog/‘The reality, for better or worse’_ Columbia computer science students and faculty grapple with AI’s disruption of the field.md`, `raw/PDF/The Illusion of Understanding.pdf`, `raw/PDF/ai_index_report_2026_chapter_7_education.pdf`, `raw/misc/Employers step in to fill the AI education gap.md`, `raw/blog/Microsoft's AI Education Lead Says Job Fear Is Real. Here's The Fix.md`, `raw/PDF/One Click Away.pdf`, `raw/misc/College-labor-data.xlsx`, `raw/PDF/The Evidence Base on AI in K-12 November 2026 Review.pdf`

**Last updated**: 2026-12-21

---

## The State of Play (Spring 2026)

Three years after ChatGPT's public release, the consensus view in K-12 education is cautious. The [[evidence-base-ai-k12]] report (Stanford SCALE, March 2026) reviewed 818 papers on AI in K–12 education and found only 20 with strong causal evidence — and *zero* high-quality causal studies on student learning in U.S. K–12 settings. 64% of causal research was conducted in postsecondary settings, and only 8% of all papers are RCTs. A November 2026 update raises the count to 52, with the first five student studies from US K–12 settings, and still finds no consistent learning benefit (source: The Evidence Base on AI in K-12 November 2026 Review.pdf; see [[evidence-base-ai-k12-november-2026]]). The anticipated revolution in personalized learning has not materialized. Instead, the most documented impact of AI in schools is on academic integrity (source: The Evidence Base on AI in K-12 Report.pdf).

## What AI Is Actually Doing in Schools

**Cheating**: A Pew Research survey found a majority of teenagers report AI-powered cheating is at least somewhat prevalent in their schools. AI that gives away answers — unlike [[khanmigo]], which refuses to — has become students' primary mode of AI interaction in academic contexts. This has created what teachers describe as a "massive headache."

**Teacher burden**: Teachers are grappling with how to design assignments that meaningfully assess student learning when AI can produce plausible responses to most prompts. Many are doing this without institutional support, often turning to AI themselves for help with lesson planning or feedback — ad-hoc and unsupported.

**AI tutoring underperformance**: [[khanmigo|Khanmigo]] and similar tools have failed to achieve the adoption their creators expected. Students who most need help are least likely to seek it out, even when AI tutoring is freely available. See [[ai-tutoring]] for detailed analysis.

## The Evidence Gap

The [[evidence-base-ai-k12]] report and the [[applied-co-intelligence-report]] both emphasize a near-total absence of rigorous research on AI in education. The Stanford SCALE review of March 2026 made the gap concrete (see the update above for newer counts):
- **818 papers reviewed, 20 with strong causal evidence** — only ~2.4% of the literature clears the bar
- **Zero** high-quality causal student studies in U.S. K–12 settings
- Most studies concentrate in math/CS; literacy, social studies, and language learning are largely unstudied
- Studies compare "AI access" vs. "no AI access" — leaving open how *design choices* shape outcomes
- No research exists on developing student or teacher AI literacy
- Equity effects are largely unstudied; one study found AI widened achievement gaps for low-prior-knowledge students (Lehmann et al., 2025)

**A new causal finding that fills part of this gap**: Abdelghani et al. (2026) studied 63 French middle-schoolers (ages 14–15) completing science tasks with ChatGPT. Students could not discriminate good from bad prompts or evaluate answer quality — both at chance level. 71.4% of expert-assessed low-quality answers were rated as "useful." Only 14 of 63 asked any follow-up question. Average task success: M = 0.51, at chance. The study coins the mechanism the "[[illusion-of-understanding]]" — AI fluency is perceptually indistinguishable from accuracy, preventing the metacognitive signals that would normally trigger self-correction. (source: The Illusion of Understanding.pdf)

**The first large US K-12 randomized trial (August 2026)**: the Stanford review's "zero high-quality causal student studies in U.S. K–12" is no longer quite true. Oreopoulos & Low ran a two-year randomized trial of [[khanmigo]] in 18 Tennessee middle schools ([[one-click-away-khanmigo-rct]]). Math scores rose about 0.06–0.08 SD per year, an effect of the whole program; the trial could not isolate the AI tutor, and the authors credit mainly the structured practice. Access was not the problem: 96% of students messaged the tutor at least once. Engagement was: the median student messaged it on only a third of practice days, and only 14.5% of messages contained real mathematical reasoning. The authors conclude that making AI effective for learning "appears to be as much a behavioral challenge as a technological one" (source: One Click Away.pdf). This confirms, at scale, the tutoring-theory disappointment described below.

The National Science Foundation, Spencer Foundation, and US Department of Education have begun investing in this research agenda, but the field remains data-poor (source: Applied-Co-Intelligence–Preparing-Career-and-Technical-Education-Learners-for-an-AI-Driven-Workforce-FINAL.pdf). The rapid evolution of AI systems also creates a structural tension: long-term studies risk measuring yesterday's tools (source: The Evidence Base on AI in K-12 Report.pdf).

## Three Theories of AI's Impact

A 2025 Chalkbeat analysis (cited in [[sal-khan-khanmigo-limits]]) identified three distinct theories of how AI will reshape schools: (source: The education of Sal Khan and the limits of his chatbot.md)

1. **Cheating theory**: AI primarily makes academic dishonesty easier, degrading the signal quality of traditional assessments
2. **Teacher theory**: AI reshapes how teachers approach their work — potentially freeing time from routine tasks, potentially displacing roles
3. **Tutoring theory**: AI provides personalized, accessible academic support at scale — the promise that has so far most underdelivered

## Lessons from Khanmigo

The [[khanmigo]] experience provides the clearest real-world test of the tutoring theory so far. Key lessons:

- Technical capability is necessary but not sufficient; student motivation and question-asking skill are equally critical
- AI as a passive, optional resource will not be sought by students who most need it
- Embedding AI in structured tasks (as Khan Academy redesigned in 2026) is more effective than standalone availability
- "Caring adult" relationships — teacher presence and investment — remain irreplaceable for meaningful learning
- Even when use is built into mandatory class time, students rarely ask the tutor for help; the measured gains track structured, correctly leveled practice rather than conversation with the AI (source: One Click Away.pdf; see [[one-click-away-khanmigo-rct]])

## Small Language Models: A More Viable Path for Schools?

A growing argument — supported by two 2025 sources — is that general-purpose LLMs like ChatGPT may simply be the wrong tool for most school contexts, and that [[small-language-models]] (SLMs) offer a more practical fit. SLMs (roughly up to 20B parameters) are trained on curated, domain-specific data, run on standard school hardware without expensive GPUs, cost far less to operate, and are easier to align for safety and appropriate tone.

The [[small-language-models-k12]] article notes that only 6% of K-12 educators say AI does more good than harm — skepticism driven precisely by the safety and cost concerns that SLMs address. The [[small-models-big-support]] research demonstrates that 7B open-source models deployed entirely on-premises can achieve near-parity with Gemini 2.5 Pro on semantic similarity for educator tasks, while keeping all student data within the institution's secure network.

This is significant for addressing [[ai-privacy-and-institutional-adoption]] barriers: cost, privacy, and infrastructure constraints that currently make AI inaccessible to many under-resourced districts.

## Higher Education as a Leading Indicator

The [[columbia-cs-ai-disruption]] investigation (Columbia Spectator, May 2026) provides on-the-ground evidence of what AI disruption looks like inside a competitive CS program — and signals dynamics likely to cascade into K-12:

**Enrollment**: Total CS majors at Columbia fell 4.5% in 2024-25 even as some schools grew. Faculty report students still taking CS classes but majoring in other fields, treating technical skills as a cross-disciplinary baseline rather than a major. CS had the 5th highest unemployment rate among majors (7%) per the NY Fed in 2024. (source: ‘The reality, for better or worse’_ Columbia computer science students and faculty grapple with AI’s disruption of the field.md) The NY Fed's current data (updated February 2026) rank CS 4th of 73 majors at 7.0%, with among the lowest underemployment and highest starting pay of any major (source: College-labor-data.xlsx; see [[ny-fed-recent-grads-labor-market]]).

**Assessment restructuring**: Homework once accounted for 60-70% of CS grades; that balance has flipped, with exams and quizzes now the majority. Faculty are exploring computerized testing facilities to authenticate work. Students push back: exam-heavy grading doesn't reflect how CS is actually practiced. (source: ‘The reality, for better or worse’_ Columbia computer science students and faculty grapple with AI’s disruption of the field.md)

**Actual AI use**: Student surveys show 60-70% of AI users use it to have concepts explained, clarify instructions, generate test cases, or create practice problems — tutoring-like use, not wholesale homework submission. This complicates the dominant narrative. (source: ‘The reality, for better or worse’_ Columbia computer science students and faculty grapple with AI’s disruption of the field.md)

**A new equity dimension**: Students who arrive with K-12 AI literacy (prompt engineering, context engineering) are better positioned than those whose schools had no AI instruction. "To be born where you were is influencing your ability to get access to these spaces." Faculty also worry about paid vs. free AI tier access ($100+/month for premium tools). This turns K-12 AI policy gaps directly into college-entry inequities. (source: ‘The reality, for better or worse’_ Columbia computer science students and faculty grapple with AI’s disruption of the field.md)

**Social isolation**: Students increasingly ask AI the questions they would previously have directed to peers or TAs. Office hours attendance has dropped to near-zero for some students. A historically collaborative discipline is becoming more individually practiced — with unknown long-term consequences for the collaborative competencies employers value. (source: ‘The reality, for better or worse’_ Columbia computer science students and faculty grapple with AI’s disruption of the field.md)

## Stanford AI Index 2026: Quantifying the Policy Gap

The Stanford HAI AI Index 2026 Chapter 7 ([[stanford-ai-index-education-2026]]) provides the most comprehensive quantitative snapshot of AI in education as of 2026. Key findings directly relevant to K-12:

**The definitional problem**: The report distinguishes three concepts frequently conflated in policy:
- *AI in Education*: Using AI tools to teach any subject (widespread, largely ungoverned)
- *AI Literacy*: Understanding how AI works (curriculum-targeted, nascent)
- *AI Education*: Technical skills to build and deploy AI (growing in higher ed, declining in undergrad CS headcount)

A school that allows students to use ChatGPT for essays is doing "AI in Education." It may be doing nothing about AI Literacy and has no AI Education program. Tracking these separately reveals that the widespread integration of AI tools into schoolwork has happened *without* corresponding curriculum, training, or policy infrastructure.

**The scale of student AI use**: 80% of university students report using GenAI for schoolwork — doubled from 40% in 2023. Anthropic's own Claude data shows students using it primarily for creating (39.8%) and analyzing (30.2%) content — higher-order task labels that do not, per [[illusion-of-understanding]], guarantee higher-order learning.

**The K-12 policy vacuum**:
- Only 4 states explicitly emphasize AI in K-12 CS standards
- Only 50% of middle and high schools have any AI policy
- Only 6% of teachers report policies are clear
- No state has teacher training standards for AI education
- AP CS — the primary K-12 technical gateway — excludes AI content

The ECEP analysis explains why: state guidance is largely nonbinding and decentralized. Standards without teacher training infrastructure and without enforcement mechanisms do not change what happens in classrooms. (source: ai_index_report_2026_chapter_7_education.pdf)

**The enrollment signal**: CS undergraduate enrollment at 4-year universities fell 11% from 2024 to 2025. This is likely a labor market response — students reading shifting career signals — rather than disengagement from technical skills. Graduate AI enrollment (master's up 17%, PhD pipeline into academia nearly doubled) is growing simultaneously. The likely outcome is a bifurcation: AI as a specialized graduate-level discipline, with AI literacy diffused across all undergraduate majors.

**The potential turning point**: The new CSTA K-12 Computer Science Standards (expected summer 2026) will integrate significant AI content across K-12 grade bands for the first time. Whether this becomes consequential depends on state adoption — which ECEP's findings suggest is not automatic.

## Employer-Led AI Training: An Emerging but Immature Response

The curriculum lag documented in this page has begun producing a market response: large employers are launching free AI training programmes to compensate for what schools cannot produce fast enough. The FT ([[berwick-employers-ai-education-gap]], Berwick, June 2026) reports this as nascent: "Joined-up thinking across sectors and silos is in its infancy, but there are early adopters."

IBM's SkillsBuild (1,000 free courses, 20 languages, 30M commitment / 22M reached) and Google's London AI Campus (bricks-and-mortar, Camden Council partnership, state-school sixth-formers) are the named early examples. Mission 44 (Lewis Hamilton foundation) uses F1 as a STEM engagement vehicle, explicitly addressing what its CEO calls the education system's "focus on knowledge acquisition" and "siloed subject teaching" — the same structural problems this wiki traces to the [[agentivism]] concern about performance-without-learning and the [[illusion-of-understanding]] dynamic.

The employer quality standard is direct: IBM's chief impact officer at SXSW London stated that "it is not enough to understand prompt engineering — that's very basic." The floor that school programmes stop at is not where employers draw the line.

The equity implication is critical: if employer-led programmes become the primary AI literacy infrastructure, access will concentrate among students near large tech employers and their partner institutions. Students in under-resourced districts — already behind on AI literacy per the [[stanford-ai-index-education-2026]] policy gap findings — face a second structural disadvantage if the response to that gap flows through corporate partnerships rather than public school systems. The London AI Campus is "selected sixth-form students from the borough's state schools" — a curated cohort, not universal provision. (source: Employers step in to fill the AI education gap.md)

**Microsoft Elevate: A Large-Scale Employer-Led AI Education Program**

Justin Spelhaug, President of Microsoft Elevate ([[spelhaug-microsoft-elevate]], June 2026), represents the most senior industry voice in the wiki to engage directly with AI education at scale. Microsoft Elevate's goal: credential approximately 20 million people for the AI economy over five years, with a $4B budget. In the past year alone, Microsoft credentialed 2 million teachers through its Elevate for Educators programme; in Spain, it has credentialed 14% of all teachers, with 100% as a stated goal (source: Microsoft's AI Education Lead Says Job Fear Is Real. Here's The Fix.md).

For scale comparison, IBM's SkillsBuild had reached 22 million people by the end of 2025, toward a goal of 30 million by 2030 (source: Employers step in to fill the AI education gap.md; see [[berwick-employers-ai-education-gap]]). By people reached, IBM's program is the larger of the two; Elevate's $4B budget may make it larger by spending, but IBM's budget is not in the wiki.

Spelhaug's governing principle cuts against the procurement reflex that has driven edtech cycles: **"Providing a tool to a student does nothing."** He invokes One Laptop Per Child — the early-2000s programme he was involved with — as the historical warning: many laptops "became doorstops within six months." AI is, in his words, "just another tool." The transformation starts with teachers, not platforms. The strongest outcomes appear when "an agent and a teacher work together" (source: Microsoft's AI Education Lead Says Job Fear Is Real. Here's The Fix.md).

This is one of the clearest industry-level convergences with what the [[evidence-base-ai-k12]] systematic review concludes from the research literature: the most consistent positive causal evidence for AI in education is on the *educator-facing* side, especially real-time coaching that benefits novice teachers most. Spelhaug's "starts with a teacher" is the practitioner version of that finding. It also implies a direct challenge to the procurement strategy of schools that are deploying AI platforms to students without parallel investment in teacher professional development.

## Implications for CTE

The [[applied-co-intelligence-report]] argues that AI's potential for positive impact is greater in CTE than in general K-12 education, precisely because CTE is oriented toward tangible skill development with clear industry benchmarks. The [[applied-co-intelligence-model]] offers a more structured approach than simple AI integration: a developmental continuum that progresses learners from passive literacy to expert-level mastery within an occupational context.

## Related pages

- [[khanmigo]]
- [[ai-tutoring]]
- [[sal-khan-khanmigo-limits]]
- [[cte-and-ai]]
- [[agentivism]]
- [[evidence-base-ai-k12]]
- [[columbia-cs-ai-disruption]]
- [[relational-economy]]
- [[illusion-of-understanding]]
- [[apocalypse-no-galloway]]
- [[stanford-ai-index-education-2026]]
- [[middle-path-ai-literacy-nurenberg]]
- [[ai-unplugged-murgatroyd]]
- [[berwick-employers-ai-education-gap]]
- [[spelhaug-microsoft-elevate]]
- [[one-click-away-khanmigo-rct]]
- [[learning-performance-paradox]]
- [[ai-literacy]]
- [[ny-fed-recent-grads-labor-market]]
- [[evidence-base-ai-k12-november-2026]]
