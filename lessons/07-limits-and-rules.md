# Limits and rules: what a score hides, how agents are fooled, and what the law asks

In 2023 a paper showed that text on a web page, which [the user could not see](https://ar5iv.labs.arxiv.org/html/2302.12173), was enough to steer Microsoft’s Bing Chat. By then other weak points were on record too. Word vectors had [copied a prejudice from news articles](https://ar5iv.labs.arxiv.org/html/1607.06520), and [a program fault](https://ar5iv.labs.arxiv.org/html/2005.14165) had left test questions in GPT-3’s training text. This lesson goes from the score to the attack, then to the electricity and the law. The [full section](../detailed/07-limits-and-rules.md) has more detail and every source.

## What a test score is worth

Start with chance. With invented numbers: a model gets 70% of 500 questions right. The 95% margin is 1.96 × √(0.7 × 0.3 ÷ 500) = 0.04, or ±4 points. A rival with 72% on 500 other questions of the same kind is not shown to be better.

Then ask if the test is sound. In MMLU, a widely used set of exam questions, a check found [some fault in 57% of the virology questions it looked at](https://ar5iv.labs.arxiv.org/html/2406.04127). In 2026 a team at Berkeley attacked ten popular tests for agents, and got [nearly full marks on most of them without doing one task](https://arxiv.org/html/2605.12673v1).

Last, ask if the model has seen the questions before. Follow the chart from the top. Two paths lead to a model that has trained on the test: a copy that is found but not fully removed, and a copy in other words. Notice the way back at the end: a test wears out, and so does its replacement.

![Flow chart](../interactive/07-test-leak.json)

Sources: [public pages as training text, and the 13 words, arxiv.org](https://ar5iv.labs.arxiv.org/html/2406.04244); [the program fault, the GPT-3 paper by OpenAI, arxiv.org](https://ar5iv.labs.arxiv.org/html/2005.14165); [the reworded questions, arxiv.org](https://ar5iv.labs.arxiv.org/html/2311.04850); [the new ImageNet test, arxiv.org](https://ar5iv.labs.arxiv.org/html/1902.10811); [the 1,205 school problems, arxiv.org](https://ar5iv.labs.arxiv.org/html/2405.00332). The way back was added here. It follows from the reason that the last team gave for its secrecy.

Software repair has the same problem. A study of October 2026 removed the cases that it judged leaked. Results of the ten best entries fell by [up to 11.8% on SWE-bench Verified and by up to 55.9% on a sister test](https://arxiv.org/html/2610.19447v1).

## Why a guess pays

A false statement that sounds right is called a hallucination. In 2025, authors from [OpenAI and Georgia Tech](https://arxiv.org/pdf/2509.04664) gave two reasons. Some facts, such as a stranger’s birthday, [have no pattern to learn](https://arxiv.org/pdf/2509.04664). And most popular tests give [one point or none](https://arxiv.org/pdf/2509.04664), so “I don’t know” earns nothing.

The picture shows the second reason with two invented models. Compare the crosses first: A has twice as many. Then look at the two rows below, where the lead changes sides.

![The same 100 questions, two ways of counting](../visuals/07-lesson-guess-scored.svg)

| | Right | Declined | Wrong | Right only | Right minus wrong |
| --- | --- | --- | --- | --- | --- |
| Model A | 40 | 0 | 60 | 40 | 40 − 60 = −20 |
| Model B | 30 | 40 | 30 | 30 | 30 − 30 = 0 |

The numbers were made up for this example. The authors propose [a stated penalty for wrong answers](https://arxiv.org/pdf/2509.04664), as in the last column.

How often does it happen? Each row below asks something else, so do not compare the rows. Look at who did the counting: the last two are companies that tested their own models.

| Who counted, when | What was asked | Result |
| --- | --- | --- |
| Researchers at Yale and Stanford, 2024 | [Checkable questions about random US federal court cases](https://ar5iv.labs.arxiv.org/html/2401.01301) | Wrong answers: [58% (ChatGPT 4) to 88% (Llama 2)](https://ar5iv.labs.arxiv.org/html/2401.01301) |
| HalluHard, university researchers, February 2026 | [Hard conversations on law, research, medicine and code](https://arxiv.org/html/2602.01031v1), with sources demanded | False among the checked claims (for code, among answers), average of the four fields. Claude Opus 4.5: [60% without web search, 30% with it](https://arxiv.org/html/2602.01031v1). GPT-5.2-thinking: [54%](https://arxiv.org/pdf/2602.01031) and [38%](https://arxiv.org/pdf/2602.01031) |
| Anthropic, on its own model, December 2026 | [567 of the 600 questions of a public test](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf), after the company removed or repaired faulty ones; a new grader, no web search, highest effort setting | The company says: Opus 5.6 was wrong on [8.3%](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf). It declined, or answered only partly or vaguely, on [4.6%](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf) |
| OpenAI, on its own model, December 2026 | [1,000 conversations in which users had reported a mistake](https://deploymentsafety.openai.com/gpt-6-3-astra) by an earlier model | The company says: GPT-6.3 Astra, at its highest standard setting, repeated the mistake in [3.4%](https://deploymentsafety.openai.com/gpt-6-3-astra). New mistakes are not counted, and this is not the rate in ordinary use. On a general measure of errors it did [slightly worse than two earlier models](https://deploymentsafety.openai.com/gpt-6-3-astra) |

HalluHard’s judge is itself a program with a language model. It agreed with human judges on [about 88% of the claims compared](https://arxiv.org/html/2602.01031v1).

## How bias gets in

Bias here means that a system treats groups of people differently without a good reason. The table shows three ways in, in the order in which they were studied. Watch the last column: the result depends on what was tested, and how.

| Way in | Tested | Found |
| --- | --- | --- |
| Through the text, 2016 | Word vectors, lists of numbers that stand for words, made from [Google News articles](https://ar5iv.labs.arxiv.org/html/1607.06520) | Man is to computer programmer as woman is to [homemaker](https://ar5iv.labs.arxiv.org/html/1607.06520) |
| Through a test that hides it, 2018 | Programs by [Microsoft, IBM and Face++](https://arxiv.org/pdf/1908.06165) that guess gender from a photo | Wrong for lighter-skinned men in [at most 0.8% of cases](https://arxiv.org/pdf/1908.06165), for darker-skinned women in [up to about 35%](https://arxiv.org/pdf/1908.06165), as one of the two authors reported a year later. An overall average would hide this gap. Microsoft and IBM then [released new versions](https://arxiv.org/pdf/1908.06165) |
| Through use, 2024 | Three text-matching models on [more than 500 résumés and 500 job descriptions](https://arxiv.org/html/2407.20371v3) | Names associated with white people favored in [85.1% of the tests, women’s names in 11.1%](https://arxiv.org/html/2407.20371v3) |

One study of one setup does not tell you about yours. A review of December 2026 compared 40 papers on résumé screening. Of the 39 that looked at gender, [16 found women generally preferred and 4 found men](https://arxiv.org/html/2612.15599). Another reasonable test design changed the conclusion in [up to 81% of cases](https://arxiv.org/html/2612.15599).

## How a hidden instruction reaches an agent

A good circuit keeps commands and data apart. A language model has no separate line for them. Follow the colors from left to right: yellow is your order, purple is the e-mail, and pink is the attacker’s sentence. In the middle they stand in one row, and nothing there tells the model which of them is an order.

![Diagram](../interactive/07-hidden-instruction.json)

This is a simplified drawing of an attack that succeeds. Many do not. The number of tokens is made up, and the hidden line is shown in pink only so that you can see it.

Sources: [The blurred line, the planted text and the invisible text, a paper of 2023, arxiv.org](https://ar5iv.labs.arxiv.org/html/2302.12173); [the e-mail example and the three conditions, Anthropic’s report on Opus 5.6, assets.claude.com](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf), where the company says that such an agent could be open to this; [the rates and the hidden success, the report of the contest, arxiv.org](https://arxiv.org/html/2603.15714v1).

### What was measured

In that contest 464 people made [272,000 attempts on 13 models](https://arxiv.org/html/2603.15714v1), and every model fell. The rate per attempt ran from [0.5% (Claude Opus 4.5) to 8.5% (Gemini 2.5 Pro)](https://arxiv.org/html/2603.15714v1). Even the lowest rate does not mean safe: at least one attack worked in [13 of 37 tasks for the first, and in all 37 for the second](https://arxiv.org/html/2603.15714v1). The two were not tested alike, because Claude Opus 4.5, like most of the models, [ran with thinking switched off](https://arxiv.org/html/2603.15714v1), and Gemini 2.5 Pro did not. A British state institute and AI makers [sponsored the contest](https://arxiv.org/html/2603.15714v1). Staff of Anthropic, OpenAI, Meta and two state institutes [are among the authors](https://arxiv.org/html/2603.15714v1).

An attacker may try again. Suppose that each attempt works with 0.5% and that attempts are independent. Then 100 of them succeed at least once with a probability of 1 − 0.995¹⁰⁰ = 39%. Real attempts are not independent, but in the contest the successes [kept growing in step with the attempts](https://arxiv.org/html/2603.15714v1).

For newer models this lesson has only the makers’ own reports, of December 2026. The table gives the share of attacks that succeeded, so lower is better. “New” is Opus 5.6 or GPT-6.3 Astra, “before” is Opus 5.5 or GPT-6.2 Astra. The tests differ, so compare within a row only. The new model did worse in at least two of Anthropic’s tests (the first try, and browsing; one earlier figure is missing) and in OpenAI’s last two rows.

| Test | Protection | New | Before |
| --- | --- | --- | --- |
| Anthropic: attacks that had worked before on some model, [run by the firm Gray Swan](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf); first try | Product protection off, general safety filters on | [0.51%](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf) | [0.35%](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf) |
| The same, within 15 tries | The same | [4.09%](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf) | [4.13%](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf) |
| Anthropic: its own new attacks on coding agents that others build on its models | Off | [13.1%](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf) | [29.4%](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf) |
| Anthropic: its own new attacks in simulated products | On | Coding [below 0.1%](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf), browsing [0.3%](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf) | Coding only in a chart that we could not read, browsing [0%](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf) |
| OpenAI: a set adapted from Gray Swan’s contests; single attacks | Not stated | [0.34%](https://deploymentsafety.openai.com/gpt-6-3-astra) | [0.77%](https://deploymentsafety.openai.com/gpt-6-3-astra) |
| OpenAI: settings made by its own attack program; single attacks | Not stated | [17.59%](https://deploymentsafety.openai.com/gpt-6-3-astra) | [15.33%](https://deploymentsafety.openai.com/gpt-6-3-astra) |
| The same, at least one of five attacks | Not stated | [40.97%](https://deploymentsafety.openai.com/gpt-6-3-astra) | [25.54%](https://deploymentsafety.openai.com/gpt-6-3-astra) |

OpenAI gives the share resisted, and it was subtracted from 100 here. Its attack program could [try each attack up to 10 times to improve it](https://deploymentsafety.openai.com/gpt-6-3-astra), so “single” does not mean a first try.

- **Anthropic’s filters can weaken the defense.** In the Gray Swan test they handed [11.7% of the attempts on Opus 5.6 to an older model](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf). Without those, [2.73%](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf) succeeded within 15 tries. In a further test, attacks with unrelated cyber-security content [forced such a hand-over more than 99.5% of the time](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf). They then succeeded [nearly as often as against the older model](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf). In the first two rows, Opus 5.5 ran at [a lower effort setting](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf) outside coding.
- **GPT-6.3 Astra did worse than its predecessor in the last two rows.** The company [sees no much larger risk in this](https://deploymentsafety.openai.com/gpt-6-3-astra), because these are its most complex settings and the two models did about equally well on the adapted set. Ten days later it reported on GPT-Ada, a model for invited companies: at least one of five attacks worked in [20.04%](https://deploymentsafety.openai.com/gpt-ada) of cases in these settings, and in [0.42%](https://deploymentsafety.openai.com/gpt-ada) on the adapted set.

What helps? A survey of September 2026 concludes that the defenses studied so far [lower the risk and do not remove it](https://arxiv.org/html/2609.22712v1). It calls this [a matter of architecture](https://arxiv.org/html/2609.22712v1), not of better wording in the prompt.

## What one answer costs in electricity

Look at the shape of each mark before you look at its place: it tells you how the number was made. Then see how close together most estimates for a short answer lie, and how far away the agent’s task is. That last row is a single estimate.

![Watt-hours for one answer or one task](../visuals/07-lesson-energy-scale.svg)

Sources: [de Vries, Epoch AI, OpenAI’s chief executive and Google, all as Google’s paper reports them, arxiv.org](https://arxiv.org/html/2508.15734v1); [Jegham and others, arxiv.org](https://ar5iv.labs.arxiv.org/html/2505.09598); [the Microsoft researchers, arxiv.org](https://ar5iv.labs.arxiv.org/html/2509.20241); [the database, arxiv.org](https://arxiv.org/html/2610.39846v1). Google’s paper argues for its own way of counting, and its figure [leaves out training](https://arxiv.org/html/2508.15734v1). A narrower count, which also takes only [its most efficient data centers](https://arxiv.org/html/2508.15734v1), would have given [0.10 Wh](https://arxiv.org/html/2508.15734v1) for the same median prompt.

Now multiply. The database’s authors call these sums [an illustration, not a forecast](https://arxiv.org/html/2610.39846v1).

| Used each day | Sum | Constant power |
| --- | --- | --- |
| A billion short answers | 10⁹ × 0.34 Wh ÷ 24 h | [14 MW](https://arxiv.org/html/2610.39846v1) |
| A billion people, each with 20 short answers and 10 agent tasks | 10⁹ × (6.8 + 1,500) Wh ÷ 24 h | [63 GW](https://arxiv.org/html/2610.39846v1), about what all data centers are expected to draw in 2026 |

Nearly all of the 63 GW rests on that one estimate of 150 Wh.

For all data centers together, here are two estimates of 2026, quoted through other authors. Most statistics [do not count AI separately](https://arxiv.org/html/2606.21064v1).

| Estimate | 2025 | Later |
| --- | --- | --- |
| International Energy Agency (IEA) | [485 TWh](https://arxiv.org/html/2612.24583) | [950 TWh in 2030](https://arxiv.org/html/2612.24583), about [3% of the world’s electricity](https://arxiv.org/html/2608.10645) |
| Gartner, a market researcher | [447 TWh](https://arxiv.org/html/2610.39846v1) | [565 TWh in 2026](https://arxiv.org/html/2610.39846v1) |

## The law and its dates

**Read this first.** This part and the next, “Which duty applies to whom”, are not legal advice. The official text could not be opened for this lesson. The EU’s dates and duties come through other authors: IBM, which sells compliance services, and a university survey. Dates have moved once and may move again. Read the law here: [the AI Act, Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj), and [its change, Regulation (EU) 2026/1744](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ%3AL_202601744).

The line mixes three ways of making rules. The EU starts from the risk of a use, China from the kind of service, and the US from existing powers and its states. The last four events were still ahead on December 26, 2026.

![Timeline](../interactive/07-law-dates.json)

More sources: February 2, 2025 ([sorting by risk, ibm.com](https://www.ibm.com/think/topics/eu-ai-act)); August 2, 2025 ([the summary of the training content, ibm.com](https://www.ibm.com/think/topics/eu-ai-act); [older models, ibm.com](https://www.ibm.com/think/topics/ai-act-timeline-implementation)); July 27, 2026 ([adopted on July 8, arxiv.org](https://arxiv.org/html/2609.22712v1)); August 2, 2026 ([most of the Act, arxiv.org](https://arxiv.org/html/2609.22712v1)); December 2, 2027 ([biometrics, education, hiring and law enforcement, ibm.com](https://www.ibm.com/think/topics/eu-ai-act)); August 2, 2028 ([the date, arxiv.org](https://arxiv.org/html/2609.22712v1)).

In the US, the states make [many of the binding rules](https://arxiv.org/html/2608.15417v1). An order of December 2025 [takes aim at state laws](https://arxiv.org/html/2604.06148) that it considers excessive. The Senate had [voted 99 to 1](https://arxiv.org/html/2604.06148) against a ten-year halt to enforcing such laws. Anthropic was not the only company that the government reached without an AI law: OpenAI [delayed a model at its request](https://arxiv.org/pdf/2609.22882), under protest.

## Which duty applies to whom

Now walk through the EU’s Act as a company would. The warning above counts here too: the duties, dates and fines come through IBM and a university survey, not from the law itself. The first questions are about where you sell, the use and your role, not about the technology. If you build hardware, look above all at two of the branches after “What do you offer?”: the high-risk list, and AI in a listed product.

![Flow chart](../interactive/07-who-must-do-what.json)

Sources: [the reach, the roles, the duties for general-purpose models, chatbots and generators, and the exemption, ibm.com](https://www.ibm.com/think/topics/eu-ai-act); [the bans, the dates and the high-risk duties, ibm.com](https://www.ibm.com/think/topics/ai-act-timeline-implementation); [the duties of August 2, 2025, and the date of 2028, arxiv.org](https://arxiv.org/html/2609.22712v1). The order of the questions was chosen for this lesson and is not the law’s.

Two points matter for a block diagram. Systems that [only confirm who someone is](https://www.ibm.com/think/topics/eu-ai-act), such as a fingerprint scan that opens a banking app, are not on the list. And a high-risk system must [record events automatically](https://www.ibm.com/think/topics/ai-act-timeline-implementation), which needs memory and an interface.

Fines go up to [35 million euros or 7% of worldwide yearly turnover](https://www.ibm.com/think/topics/eu-ai-act) for the gravest breaches, and to [15 million or 3%](https://www.ibm.com/think/topics/eu-ai-act) for most others, high-risk duties included. The higher amount counts. For start-ups and small and medium-sized firms it is [the lower](https://www.ibm.com/think/topics/eu-ai-act).

### Is a model above the threshold?

For the largest models the test is arithmetic. Above [10²⁵ operations of training](https://www.ibm.com/think/topics/eu-ai-act), a model is presumed to pose a “systemic risk”. A common rule of thumb is [operations ≈ 6 × parameters × tokens](https://ar5iv.labs.arxiv.org/html/2203.15556).

| Model | Sum | Operations | Above 10²⁵? |
| --- | --- | --- | --- |
| GPT-3 | 6 × 175 billion × 300 billion | 3.2 × 10²³ | No |
| The largest Llama 3 | 6 × 405 billion × 15.6 trillion | 3.8 × 10²⁵ | Yes |

Meta gives [the same figure for Llama 3](https://ar5iv.labs.arxiv.org/html/2407.21783). The inputs come from [section 4](../detailed/04-transformers.md).

## Flash cards

The cards go over the ideas and the words of this lesson. Say your answer before you turn a card. A few things, such as the design called CaMeL and the test on finding a faulty file, appear only here.

![Flash cards](../interactive/07-flash-cards.json)

More sources: web search ([the figures for GPT-5.2-thinking, arxiv.org](https://arxiv.org/pdf/2602.01031)).

## Check yourself

Eight questions run from the test score to the law. Each has one right answer, and a short reason appears once you have chosen. If a reason surprises you, go back to the part of the lesson that it comes from.

![Quiz](../interactive/07-quiz.json)

The margin in the first question was calculated for this lesson.

Written with AI help. The facts come from notes that AI agents checked against quotations from their sources.

AI agents wrote and checked this. They run on models made by Anthropic, one of the companies in this story.

Facts looked up December 26, 2026.
