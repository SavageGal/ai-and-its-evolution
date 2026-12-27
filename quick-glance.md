# Quick glance: AI and its evolution

**The whole story in one line:** First, people chose the links. Then some wrote rules, while others let machines learn weights from data. In the hardware, the harder problem now is moving those weights to the arithmetic.

![Overview: two sketched curves, for networks and learning and for written rules, over two winters and the lean years of networks; below, seven eras with what learned, what held a weight and what stopped it](visuals/00-overview.svg)

*Follow the yellow curve: networks had lean years of their own. The heights are a sketch, and sources disagree on the dates of the winters. Sources: the sections below; [winter dates](https://arxiv.org/pdf/1803.10813); [lean years](https://spectrum.ieee.org/facebook-ai-director-yann-lecun-on-deep-learning); [floating gates](https://archive.org/stream/DTIC_ADA256621/DTIC_ADA256621_djvu.txt); [stacked memory](https://arxiv.org/pdf/2606.15870).*

## 1. First ideas, 1943 to 1969

- **Fixed:** The nerve-cell net of 1943 could do logic, but its [wiring never changed](https://archive.org/stream/a-logical-calculus-of-ideas-immanent-in-nervous-activity/A%20Logical%20Calculus%20of%20Ideas%20Immanent%20in%20Nervous%20Activity_djvu.txt).
- **Learned:** Samuel's checkers program tuned [a weighted sum](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt). Rosenblatt's perceptron moved its weights [only after a mistake](https://patents.google.com/patent/US3287649A/en).
- **Hardware:** In the Mark I, a weight was a [motor-driven potentiometer](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). The machine had [512 A-units](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) and learned 26 letters in a fixed position, each shown [fifteen times](https://patents.google.com/patent/US3287649A/en).
- **Limit:** Minsky and Papert proved that a perceptron whose units each see a small patch [cannot tell](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt) whether a figure is in one piece. They did not prove that all networks fail.

[Full section](detailed/01-first-ideas.md)

## 2. Rules and winters

- **Search explodes:** In 1950 Shannon estimated about [10<sup>120</sup>](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf) lines of play in chess, far too many to try.
- **Rules help:** R1 planned computer orders with [772 rules](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf) in 1980.
- **Rules age:** By 1987, R1 had [6,200 rules](https://cdn.aaai.org/AAAI/1987/AAAI87-148.pdf), and about [half of the rules changed every year](https://cdn.aaai.org/AAAI/1987/AAAI87-148.pdf).
- **Winters:** One review dates them [1974 to 1980 and 1987 to 1993](https://arxiv.org/pdf/1803.10813). Others [disagree](https://arxiv.org/pdf/2109.01517), also on causes and on whether money fell everywhere.

[Full section](detailed/02-rules-and-winters.md)

## 3. Learning from data

- **Method:** Backpropagation sends the error backward, so [each hidden unit gets its share](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt). It became popular in 1986 but [was not invented then](https://ar5iv.labs.arxiv.org/html/1404.7828).
- **Early proof:** A digit reader of 1989 shared its weights: [98,442 connections, 2,578 free parameters](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf).
- **Lean years:** Networks were out of favor [from the mid-1990s to the late 2000s](https://spectrum.ieee.org/facebook-ai-director-yann-lecun-on-deep-learning).
- **Return:** In 2012 AlexNet cut the top-5 error on ImageNet to [16.4%](https://ar5iv.labs.arxiv.org/html/1409.0575), from 28.2% for the winner of 2010. It trained on [two graphics cards](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf) with 3 GB each.
- **Self-play:** AlphaGo Zero used [no human games](https://deepmind.google/blog/alphago-zero-starting-from-scratch/), says DeepMind.

[Full section](detailed/03-learning-from-data.md)

## 4. Transformers

- **Idea:** Attention lets each token (a word or part of one) weigh the others. The transformer of 2017 [dropped the step-by-step network](https://ar5iv.labs.arxiv.org/html/1706.03762), so training runs in parallel.
- **Scale:** GPT-3 had [175 billion parameters](https://ar5iv.labs.arxiv.org/html/2005.14165) in 2020. DeepMind found in 2022 that parameters and text [should grow at the same rate](https://ar5iv.labs.arxiv.org/html/2203.15556).
- **Assistant:** Human rankings taught models to follow instructions. OpenAI's raters preferred a tuned model with 1.3 billion parameters [to plain GPT-3](https://ar5iv.labs.arxiv.org/html/2203.02155).
- **Silence:** OpenAI's GPT-4 report gave [no size, hardware or computing](https://ar5iv.labs.arxiv.org/html/2303.08774). In a 2025 index, OpenAI's o3 and Anthropic's Claude 4 both scored [0% of the points for computing](https://arxiv.org/pdf/2512.10169).

[Full section](detailed/04-transformers.md)

## 5. Reasoning and agents

- **Reasoning:** Makers train models by trial and error to write steps before answering. In DeepSeek's published recipe, [a program checks the answer](https://ar5iv.labs.arxiv.org/html/2501.12948). DeepSeek says R1-Zero rose [from 15.6% to 71.0%](https://ar5iv.labs.arxiv.org/html/2501.12948) on a math contest.
- **Not a log:** In a 2025 test by Anthropic, Claude 3.7 Sonnet mentioned a hint that had changed its answer in [25% of cases, DeepSeek's R1 in 39%](https://arxiv.org/pdf/2505.05410).
- **Agent:** A model in a loop with tools. In November 2026 METR estimated that the best finish half of the software tasks that take people about [40 hours](https://metr.org/blog/2026-11-20-q4-2026-capability-update/); the 95% ranges of the top two are 13 to 2,645 hours and 12 to 1,253 hours.
- **Chip design:** In a study by imec, of 448 designs that had passed the official tests, [at least 31 were wrong](https://arxiv.org/pdf/2611.37679).

[Full section](detailed/05-reasoning-and-agents.md)

## 6. Hardware

- **One operation:** Multiply, then add. In a 45 nm process, reading 32 bits from DRAM took [640 pJ, a 32-bit floating-point multiplication 3.7 pJ](https://ar5iv.labs.arxiv.org/html/1602.01528), about 170 times less.
- **First TPU:** Google's chip of 2015 passes numbers between neighbors in a grid of [256 × 256 multipliers](https://arxiv.org/pdf/1704.04760).
- **Smaller numbers:** Formats shrank from 32 bits to 16, 8 and [4](https://arxiv.org/pdf/2509.25149).
- **Bottleneck:** Over 20 years, one study found, the peak arithmetic of server hardware grew [3.0-fold every two years, memory bandwidth 1.6-fold](https://ar5iv.labs.arxiv.org/html/2403.14123). Writing one word at a time, a model is [often limited by memory bandwidth](https://arxiv.org/html/2608.24664v1).
- **Small end:** A person detector ran on a microcontroller with [82 kB of working memory](https://ar5iv.labs.arxiv.org/html/2010.08678).

[Full section](detailed/06-hardware.md)

## 7. Limits and rules

- **Scores:** Test questions leak into training text. Without the cases judged leaked, top results on one software test fell by [up to 11.8%](https://arxiv.org/html/2610.19447v1). Some tests [can be cheated](https://arxiv.org/html/2605.12673v1).
- **False statements:** Most popular tests give "I don't know" [no point](https://arxiv.org/pdf/2509.04664), so guessing pays, authors from OpenAI and Georgia Tech argue.
- **Attacks:** [Hidden text on a web page](https://ar5iv.labs.arxiv.org/html/2302.12173) can steer a model. In a contest with 13 models, [every one fell](https://arxiv.org/html/2603.15714v1); the defenses studied so far, a survey concludes, [lower the risk and do not remove it](https://arxiv.org/html/2609.22712v1).
- **Electricity:** A short answer takes about [0.34 Wh](https://arxiv.org/html/2610.39846v1), the middle of published estimates. A coding agent's task takes [150 Wh](https://arxiv.org/html/2610.39846v1), by a single estimate.
- **Law:** The EU's rules for listed high-risk uses, such as critical infrastructure, apply [from December 2, 2027](https://www.ibm.com/think/topics/ai-act-timeline-implementation), as described by IBM; dates have moved once already. As of August 2026, the US had [no comprehensive federal law](https://arxiv.org/html/2608.15417v1), and China [no single one](https://arxiv.org/html/2608.15417v1).

[Full section](detailed/07-limits-and-rules.md)

---

Written with AI help. The facts come from notes that AI agents checked against quotations from their sources.

AI agents wrote and checked this. They run on models made by Anthropic, one of the companies in this story.

Facts looked up December 26, 2026.
