# Transformers: looking back, all at once

In 2014, a translation program learned to look back at every word of a sentence. In 2017, a new design kept this looking back, called attention, and dropped the step-by-step network around it. This lesson follows one token through that design, works one row of attention by hand, and shows how a program that continues text became an assistant. It ends in 2025, with the question of what makers still tell about their models. The [full section](../detailed/04-transformers.md) has more detail and every source.

## From looking back to talking back

Read the line with one question in mind: what has to wait for what? In a recurrent network, each step waits for the one before. The transformer of 2017 ends that in training, so models could grow, and the events turn to size, to human ratings and then to silence. The picture in the first event shows what attention changed. It is simplified: the line widths are invented, and the words already written, which also steer the next one, are not drawn.

![Timeline](../interactive/04-looking-back.json)

More sources: 2017 ([the square of the text length, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/2205.14135)); 2020, noise ([the paper of 2015, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/1503.03585)); April 2022 ([Anthropic’s method, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/2204.05862), and [its date, arxiv.org](https://arxiv.org/abs/2204.05862)); November 2022 ([the release of ChatGPT, spectrum.ieee.org](https://spectrum.ieee.org/alexnet-source-code)); 2023 ([what the GPT-3 paper gave, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/2005.14165)); 2025 ([the weights of gpt-oss, arxiv.org](https://arxiv.org/abs/2508.10925), and [its card, arxiv.org](https://arxiv.org/pdf/2508.10925)).

## One token through a transformer

Now follow a single token. There are two ways back in this chart. The short one runs through the layers, and the long one starts again with each new token. The numbers are those of the base model of 2017. That model had two halves, one to read and one to write. The chart shows the writing, without the extra step that consults the source sentence.

![Flow chart](../interactive/04-one-token.json)

Sources: [The steps and the numbers, the paper of 2017, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/1706.03762); [cutting into tokens, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/1508.07909). The question “Is the text finished?” was added here so that the chart can end.

## Attention as a grid

The text so far is “chip fan it”. What does “it” refer to? In the grid, each row is a token that asks, and each column is a token that is looked at. Follow the row in the pink frame: from the query on the left, through the scores and weights, and down to the output. All numbers are invented.

![Diagram](../interactive/04-attention-grid.json)

This is a simplified drawing of one head. Only the row of “it” is worked out. The two steps between a score and its weight are not drawn. They stand in the table.

Source: [Queries, keys, values, scaling and blocking, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/1706.03762).

### The same row with numbers

Read down each column to see how one weight is made. The query of “it” is (2, 1), and it is multiplied with one key at a time. In the last row, the three weights add up to 1.

| | chip, key (2, 0) | fan, key (0, 2) | it, key (1, 1) |
| --- | --- | --- | --- |
| Query · key | 2×2 + 1×0 = 4 | 2×0 + 1×2 = 2 | 2×1 + 1×1 = 3 |
| Divided by √2 | 2.83 | 1.41 | 2.12 |
| e to that power | 16.92 | 4.11 | 8.34 |
| Divided by the sum, 29.37 | **0.576** | **0.140** | **0.284** |

The values are chip (1, 0), fan (0, 1) and it (0, 0). So the output is 0.576 × (1, 0) + 0.140 × (0, 1) + 0.284 × (0, 0) = (0.576, 0.140). The method is from [the paper of 2017, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/1706.03762). Without the division by √2, “chip” would already take 0.665.

## A line and a square

A recurrent network computes word 2 from the state after word 1, so [one sentence cannot be spread over parallel units](https://ar5iv.labs.arxiv.org/html/1706.03762). An attention layer needs [a fixed number of sequential steps, whatever the length](https://ar5iv.labs.arxiv.org/html/1706.03762). The table counts the multiplications in one layer, for 50 tokens of 512 numbers. Look for the surprise: the transformer does more arithmetic, not less.

| Work in one layer | Multiplications | Total |
| --- | --- | --- |
| Transformer: compare every pair | 50² × 512 | 1.3 million |
| Transformer: [make queries, keys and values, and join the heads](https://ar5iv.labs.arxiv.org/html/1706.03762) | 4 × 50 × 512² | 52 million |
| Transformer: small network, [2,048 wide inside](https://ar5iv.labs.arxiv.org/html/1706.03762) | 2 × 50 × 512 × 2,048 | 105 million |
| Simple recurrent layer, its state alone | 50 × 512² | 13 million, but in 50 steps in a row |

The sums were worked out for the full section and are approximate. The transformer wins because nothing has to wait for 50 steps in a row. That holds in training, where the correct text is already known. When it answers, [the tokens come out one at a time](https://ar5iv.labs.arxiv.org/html/2211.05102), and the machine [keeps the keys and values of all earlier tokens](https://ar5iv.labs.arxiv.org/html/2211.05102). This store is the KV cache.

In the picture, go from left to right. The text doubles each time. The upper strip doubles too, but the grid below becomes four times as large.

![The KV cache grows in a line, the comparisons as a square](../visuals/04-lesson-cache.svg)

The drawing counts every pair, also the blocked ones, and shows one layer. Source: [time and memory grow with the square of the text length, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/2205.14135).

The line can still be steep. GPT-3 has [96 layers and a width of 12,288](https://ar5iv.labs.arxiv.org/html/2005.14165). With 16-bit numbers, one token leaves 96 × 2 × 12,288 × 2 bytes = 4.7 MB in the cache. A full window of [2,048 tokens](https://ar5iv.labs.arxiv.org/html/2005.14165) needs 9.7 GB, for one user. The square, in turn, starts small. At a width of 512, comparing the pairs costs as much as the rest of the layer only at 6,144 tokens. Adding up the weighted values costs the same again, and with that the point lies at 3,072.

## From text predictor to assistant

A program that continues web pages does not yet follow instructions. The missing part came from [simulated robots and Atari games](https://ar5iv.labs.arxiv.org/html/2203.02155): people compare results, and the machine learns from their choices. In the chart, notice where people work and where a second network takes their place. The fork shows a simpler method that came later.

![Flow chart](../interactive/04-assistant.json)

Sources: [The three stages, the prompts and the limits, OpenAI’s InstructGPT paper, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/2203.02155); [pushing too hard, seen by OpenAI with summaries, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/2009.01325); [the direct method, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/2305.18290).

The last stage is cheap next to the first training. For the largest InstructGPT, it took [60 units of computing, against 3,640](https://ar5iv.labs.arxiv.org/html/2203.02155) for GPT-3 itself, or 1.6%. One unit is a petaflop per second for a day.

## A picture out of noise

Diffusion models make pictures, and they learn in one direction and work in the other. Read the row from left to right to see the use: noise goes away, and a picture is left. Read it from right to left to see the training. Compare the second picture with the third. After step 500 the eye still finds nothing, although the picture is there with a strength of 0.280.

![A picture appearing out of noise](../visuals/04-lesson-noise.svg)

The three noisy pictures were calculated from the finished one, as in training. In use, the program has no finished picture. It [predicts the noise](https://ar5iv.labs.arxiv.org/html/2006.11239), removes a little and repeats, for [1,000 steps](https://ar5iv.labs.arxiv.org/html/2006.11239) in the paper of 2020. Each step but the last also [adds a little fresh noise](https://ar5iv.labs.arxiv.org/html/2006.11239), which is not drawn.

Now take one pixel of value 0.5 and a noise value of −1, both invented, and follow it to step 500 and back. The way back works only because the noise is guessed exactly here.

| Direction | Sum | Result |
| --- | --- | --- |
| Add noise, up to step 500 | 0.5 × 0.280 − 1 × 0.960 | −0.820 |
| Take the exact noise away | (−0.820 + 0.960) ÷ 0.280 | 0.5 |

The strengths follow from the noise per step in [the paper of 2020, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/2006.11239). Real guesses are never exact, so the program goes in small steps and corrects itself.

## What an open model contains

A trained model has at least four parts that can be released: the weights, the code, the training data and the right to use them. Read each row across and look for the gaps. “Not stated” means that the opened source does not say. The table shows seven of the eleven models in the full section.

| Model | Weights | Code | Training data | Terms |
| --- | --- | --- | --- | --- |
| BERT (Google), 2018 | [Yes](https://ar5iv.labs.arxiv.org/html/1810.04805) | [Yes](https://ar5iv.labs.arxiv.org/html/1810.04805) | [Named](https://ar5iv.labs.arxiv.org/html/1810.04805) | Not stated |
| BLOOM (BigScience), 2022 | [Yes](https://ar5iv.labs.arxiv.org/html/2211.05100) | [Yes](https://ar5iv.labs.arxiv.org/html/2211.05100) | [Described in full](https://ar5iv.labs.arxiv.org/html/2211.05100); [223 of 498 collections can be downloaded](https://ar5iv.labs.arxiv.org/html/2211.05100) | Model: [Responsible AI license](https://ar5iv.labs.arxiv.org/html/2211.05100), which [bars harmful uses](https://ar5iv.labs.arxiv.org/html/2211.05100). Code: [Apache 2.0](https://ar5iv.labs.arxiv.org/html/2211.05100) |
| Pythia (EleutherAI), 2023 | [Yes, 154 stages of each model](https://ar5iv.labs.arxiv.org/html/2304.01373) | [Yes, with the data order](https://ar5iv.labs.arxiv.org/html/2304.01373) | [Yes](https://ar5iv.labs.arxiv.org/html/2304.01373) | [Apache 2.0 for the models](https://ar5iv.labs.arxiv.org/html/2304.01373) |
| Llama 2 (Meta), 2023 | [Yes](https://spectrum.ieee.org/open-source-llm-not-open) | [For evaluation, not for training](https://spectrum.ieee.org/open-source-llm-not-open) | [No](https://spectrum.ieee.org/open-source-llm-not-open) | [Meta’s license and use policy](https://ar5iv.labs.arxiv.org/html/2307.09288); [extra terms above 700 million monthly users](https://ar5iv.labs.arxiv.org/html/2402.05979) |
| OLMo (Allen Institute for AI), 2024 | [Yes, with stages and logs](https://ar5iv.labs.arxiv.org/html/2402.00838) | [Yes, for training too](https://ar5iv.labs.arxiv.org/html/2402.00838) | [Yes](https://ar5iv.labs.arxiv.org/html/2402.00838) | [Apache 2.0 for code and weights](https://ar5iv.labs.arxiv.org/html/2402.00838) |
| DeepSeek-V3 (DeepSeek), 2024 | [Yes](https://ar5iv.labs.arxiv.org/html/2412.19437) | Not stated | [Only the amount: 14.8 trillion tokens](https://ar5iv.labs.arxiv.org/html/2412.19437) | Not stated |
| gpt-oss (OpenAI), 2025 | [Yes](https://arxiv.org/abs/2508.10925) | [To run it](https://arxiv.org/abs/2508.10925) | [Only in outline](https://arxiv.org/pdf/2508.10925) | [Apache 2.0](https://arxiv.org/abs/2508.10925), with [a usage policy](https://arxiv.org/pdf/2508.10925) |

Weights alone are like a chip without its design files. You can use it, measure it and modify it a little, but you cannot rebuild it. Judging by the full section’s table, only Pythia and OLMo give everything. BLOOM comes close, with part of its data.

Some models can be reached only through an interface. For 2025, researchers at Stanford and elsewhere scored companies’ main models on 100 questions about openness. This is part of their result, as shares of the points. Compare the first two columns with the third.

| | OpenAI o3 | Anthropic Claude 4 | IBM Granite 3.3 |
| --- | --- | --- | --- |
| Weights | [Interface only](https://arxiv.org/pdf/2512.10169) | [Interface only](https://arxiv.org/pdf/2512.10169) | [Open](https://arxiv.org/pdf/2512.10169) |
| [Where the training data came from](https://arxiv.org/pdf/2512.10169) | 8% | 25% | 100% |
| [Size and make-up of the data](https://arxiv.org/pdf/2512.10169) | 0% | 0% | 100% |
| [Computing](https://arxiv.org/pdf/2512.10169) | 0% | 0% | 100% |
| [Basic facts about the model](https://arxiv.org/pdf/2512.10169) | 0% | 25% | 100% |
| [Sent in its own report](https://arxiv.org/pdf/2512.10169) | Yes | No | Yes |

So Anthropic is silent too. Claude 4, like OpenAI’s o3, can be reached only through an interface, and both models scored 0% on computing and on the size and make-up of the data. For gpt-oss, OpenAI did give [the computing](https://arxiv.org/pdf/2508.10925). Anthropic published [part of its human ratings](https://ar5iv.labs.arxiv.org/html/2204.05862) in 2022, but not the models. The average for all companies was [58 in 2024](https://ar5iv.labs.arxiv.org/html/2407.12929) and [40 in 2025](https://arxiv.org/abs/2512.10169), but the [questions](https://arxiv.org/pdf/2512.10169) and the companies had changed. So the central design in this lesson is public, down to the formulas. The recipe of many leading products built on it is not.

## Flash cards

The cards go over the ideas and the words of this lesson. Say your answer before you turn a card. A few things, such as the invented phrases in speech recognition and the compressed pictures, appear only here.

![Flash cards](../interactive/04-flash-cards.json)

More sources: Scores of other networks ([built differently, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/1409.3215)); Whisper ([OpenAI’s paper, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/2212.04356)).

## Check yourself

Eight questions run from the translator of 2014 to the open models of 2025. Each has one right answer, and a short reason appears once you have chosen. If a reason surprises you, go back to the part of the lesson that it comes from.

![Quiz](../interactive/04-quiz.json)

More sources: The cache ([keys and values of earlier tokens, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/2211.05102)); Llama 2 ([no training data, spectrum.ieee.org](https://spectrum.ieee.org/open-source-llm-not-open)); gpt-oss ([only an outline, arxiv.org](https://arxiv.org/pdf/2508.10925)).

Written with AI help. The facts come from notes that AI agents checked against quotations from their sources.

AI agents wrote and checked this. They run on models made by Anthropic, one of the companies in this story.

Facts looked up December 26, 2026.
