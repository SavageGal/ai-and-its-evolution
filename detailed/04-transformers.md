# Transformers

**In short:** In 2014 attention repaired a weakness in machine translation: instead of squeezing a sentence
into one vector, the program looks back at every word and decides which ones matter now. In 2017
a design called the transformer kept the attention and threw out the step-by-step network around it.
That suited graphics cards, so models could grow. Trained only to guess missing words, they
turned out to do many tasks. Human ratings then made them follow instructions. Close relatives of the
method now make pictures and speech. As the models became products, some leading makers
published less about them, and "open" came to mean very different things.

## The squeeze that attention removed

Section 3 described two joined networks. One read a sentence into
[a single vector of fixed length](https://ar5iv.labs.arxiv.org/html/1409.0473); the other wrote the translation from it. A long sentence
got no more room than a short one, and quality
[fell quickly as sentences grew](https://ar5iv.labs.arxiv.org/html/1409.1259).

Dzmitry Bahdanau, KyungHyun Cho and Yoshua Bengio changed this in 2014. Their encoder keeps
[one vector for each source word](https://ar5iv.labs.arxiv.org/html/1409.0473). Before writing each new word, the decoder scores all of them
and takes [a weighted sum](https://ar5iv.labs.arxiv.org/html/1409.0473). The weights are the attention. Nobody tells the program which
words belong together: the scoring network is
[trained along with everything else](https://ar5iv.labs.arxiv.org/html/1409.0473). (A similar idea had
[generated handwriting in 2013](https://ar5iv.labs.arxiv.org/html/1409.0473), the authors note.)

Trained on sentences of up to 50 words, the new model scored
[26.75, against 17.82 without attention](https://ar5iv.labs.arxiv.org/html/1409.0473), on the BLEU scale, where higher is better. It showed
[no drop even at 50 words or more](https://ar5iv.labs.arxiv.org/html/1409.0473). It did not yet beat the older statistical method, which
reached [33.30](https://ar5iv.labs.arxiv.org/html/1409.0473). After longer training it scored [28.45](https://ar5iv.labs.arxiv.org/html/1409.0473), and drew level only on
[sentences without unknown words](https://ar5iv.labs.arxiv.org/html/1409.0473).

Section 3 gives higher scores for networks *without* attention: [30.6 for one and 34.8 for five combined](https://ar5iv.labs.arxiv.org/html/1409.3215). This does not show that attention did harm. The test was the same, but those networks were built differently: [four layers and a state of 8,000 numbers](https://ar5iv.labs.arxiv.org/html/1409.3215), against
[1,000 hidden units](https://ar5iv.labs.arxiv.org/html/1409.0473) here, and [80,000 output words](https://ar5iv.labs.arxiv.org/html/1409.3215) against [30,000](https://ar5iv.labs.arxiv.org/html/1409.0473).
Only 26.75 against 17.82 is a fair pair: same data, vocabulary and training time.

## How a transformer works, token by token

In 2017 a team [mostly at Google](https://ar5iv.labs.arxiv.org/html/1706.03762) proposed a network that
[uses attention and no recurrence at all](https://ar5iv.labs.arxiv.org/html/1706.03762). As far as they knew, it was
[the first of its kind](https://ar5iv.labs.arxiv.org/html/1706.03762) for turning one sequence into another. The figures
are for their base model.

1. **Cut.** Text is split into tokens: whole common words and pieces of rare ones. One method
   [keeps merging the most frequent neighbouring pair](https://ar5iv.labs.arxiv.org/html/1508.07909) of symbols, so "lower" may become
   [low + er](https://ar5iv.labs.arxiv.org/html/1508.07909).
2. **Look up.** Each token is swapped for [512 learned numbers](https://ar5iv.labs.arxiv.org/html/1706.03762). Attention by itself ignores
   order, so [a code for the position is added](https://ar5iv.labs.arxiv.org/html/1706.03762).
3. **Attend.** From its numbers, each token makes three shorter vectors: a query (what am I looking
   for?), a key (what do I offer?) and a value (what do I pass on?). The query is
   [multiplied with every key, scaled, and turned into weights](https://ar5iv.labs.arxiv.org/html/1706.03762) by the softmax function, which
   makes them positive with a sum of 1. The output is
   [the weighted sum of the values](https://ar5iv.labs.arxiv.org/html/1706.03762).
4. **Do it several times at once.** [Eight "heads"](https://ar5iv.labs.arxiv.org/html/1706.03762) work side by side, each with its own learned
   projections, so that they can [look for different things](https://ar5iv.labs.arxiv.org/html/1706.03762).
5. **Think alone.** A small two-layer network then handles
   [each position by itself](https://ar5iv.labs.arxiv.org/html/1706.03762). Both parts have
   [a bypass and a layer normalisation](https://ar5iv.labs.arxiv.org/html/1706.03762). The bypass comes from section 3; the
   normalisation is not the batch kind described there.
6. **Repeat** through [six layers](https://ar5iv.labs.arxiv.org/html/1706.03762), and turn the last vector into
   [a probability for every possible next token](https://ar5iv.labs.arxiv.org/html/1706.03762).
7. **Choose one, append it, and [go round again](https://ar5iv.labs.arxiv.org/html/1706.03762).**

The original had two halves, one to read and one to write. An extra attention step in each writing layer consults the source sentence:
[queries from the writer, keys and values from the reader](https://ar5iv.labs.arxiv.org/html/1706.03762). When writing, a token
[must not see the tokens after it](https://ar5iv.labs.arxiv.org/html/1706.03762), so those scores are set to minus infinity and their weights become 0.

**Worked example, with invented numbers.** The text so far is "chip fan it". What does "it" refer to?
Vectors have length 2. The query of "it" is (2, 1). The keys are chip (2, 0), fan (0, 2) and it (1, 1).
The values are chip (1, 0), fan (0, 1) and it (0, 0).

| | chip | fan | it |
| --- | --- | --- | --- |
| Query · key | 2×2 + 1×0 = 4 | 2×0 + 1×2 = 2 | 2×1 + 1×1 = 3 |
| Divided by √2 | 2.83 | 1.41 | 2.12 |
| e to that power | 16.92 | 4.11 | 8.34 |
| Divided by the sum, 29.37 | **0.576** | **0.140** | **0.284** |

The output is 0.576 × (1, 0) + 0.140 × (0, 1) + 0.284 × (0, 0) = (0.576, 0.140). The new vector for "it"
now carries mostly "chip". Without the division, "chip" would
already take 0.665. With long vectors the products grow, one weight nears 1, and
[the slope for learning almost vanishes](https://ar5iv.labs.arxiv.org/html/1706.03762). That, the authors suspected, is why scaling helps.

![A grid with the rows and columns chip, fan and it. Cells for later tokens are blocked. The last row holds the scores 4, 2 and 3 and the weights 0.576, 0.140 and 0.284. Lines as thick as the weights lead from the values to a sum, the output 0.576, 0.140.](../visuals/04-lesson-attention.svg)

*The worked example as a grid, for one head and with invented numbers. The division by √2 and the softmax step are not drawn. Source of the method: [the paper of 2017](https://ar5iv.labs.arxiv.org/html/1706.03762).*

## Why it suits parallel hardware

A recurrent network computes word 2 from the state after word 1. This chain
[cannot be spread over parallel units](https://ar5iv.labs.arxiv.org/html/1706.03762) within one sentence. An attention layer links all positions in
[a fixed number of sequential steps, whatever the length](https://ar5iv.labs.arxiv.org/html/1706.03762), and the work is
[matrix multiplication](https://ar5iv.labs.arxiv.org/html/1706.03762), which graphics cards do well. In training, the correct text is already known, so every
position can be computed at once.

**Worked example.** In one layer, for 50 tokens of 512 numbers, comparing every pair takes about 50² × 512 = 1.3 million multiplications.
The [matrices that make queries, keys and values and join the heads](https://ar5iv.labs.arxiv.org/html/1706.03762) add 4 × 50 × 512² = 52 million, and the small network of
step 5, [2,048 wide inside](https://ar5iv.labs.arxiv.org/html/1706.03762), another 2 × 50 × 512 × 2,048 = 105 million. A simple recurrent layer needs about
50 × 512² = 13 million for its state alone. So the transformer wins not by doing less arithmetic, but because
nothing has to wait for 50 steps in a row.

**The machine and its limit.** Training ran on
[one machine with eight Nvidia P100 cards](https://ar5iv.labs.arxiv.org/html/1706.03762): [12 hours](https://ar5iv.labs.arxiv.org/html/1706.03762) for the base model,
[3.5 days](https://ar5iv.labs.arxiv.org/html/1706.03762) for the big one. Google's team reported that it beat the best earlier English-to-German result
[by more than 2 BLEU points](https://ar5iv.labs.arxiv.org/html/1706.03762). The price is that time and memory
[grow with the square of the text length](https://ar5iv.labs.arxiv.org/html/2205.14135): twice the text, four times the pairs.

**Worked example.** At 50 tokens the pairs hardly counted: 1.3 million multiplications against 157 million for the rest. When do they catch up?
For *n* tokens the comparing takes n² × 512. The rest takes n × (4 × 512² + 2 × 512 × 2,048) = n × 12 × 512². The two are
equal when n = 12 × 512 = 6,144 tokens. (Adding up the weighted values costs another n² × 512; with that, 3,072.) So for the arithmetic the square matters only for long texts, and in wider networks later still: the point lies at 12 times the width.

Answering is [much less parallel than training](https://ar5iv.labs.arxiv.org/html/2211.05102). The prompt can be read
[all at once, but the answer comes out one token at a time](https://ar5iv.labs.arxiv.org/html/2211.05102). To avoid repeating work, the machine
[keeps the keys and values of all earlier tokens](https://ar5iv.labs.arxiv.org/html/2211.05102), the "KV cache".

**Worked example.** GPT-3 has [96 layers and a width of 12,288](https://ar5iv.labs.arxiv.org/html/2005.14165), and a window of
[2,048 tokens](https://ar5iv.labs.arxiv.org/html/2005.14165). With 16-bit numbers, one token leaves 96 × 2 × 12,288 × 2 bytes = 4.7 MB in
the cache. A full window needs 9.7 GB, for one user. The cache grows in a straight line with the text, not with its square: each token adds the same 4.7 MB.

With many users and long texts,
[fetching this cache takes most of the memory time](https://ar5iv.labs.arxiv.org/html/2211.05102). Hence later designs in which heads share keys and values. Sharing a
single pair is [much faster, but can cost quality](https://ar5iv.labs.arxiv.org/html/2305.13245); sharing in groups is the compromise. Section 6 returns to memory.

## Fill in the blank, or continue the text

Labelled data are scarce and plain text is not. Pre-training turns text into its own exercise: hide a part, guess
it, correct the weights. Two families hide different parts.

| | BERT (Google, 2018) | GPT (OpenAI, from 2018) |
| --- | --- | --- |
| Hidden part | [15% of the tokens, at random](https://ar5iv.labs.arxiv.org/html/1810.04805) | The next token, always |
| May look | [Left and right](https://ar5iv.labs.arxiv.org/html/1810.04805) | [Only left](https://ar5iv.labs.arxiv.org/html/1810.04805) |
| Good at | [Sorting and marking text, not writing it](https://ar5iv.labs.arxiv.org/html/1910.10683) | Writing text |
| Used by | Training it a little more for each task | From GPT-3: describing the task in the prompt |

The large BERT was pre-trained for
[four days](https://ar5iv.labs.arxiv.org/html/1810.04805) on [64 TPU chips](https://ar5iv.labs.arxiv.org/html/1810.04805). On a set of language tests called GLUE, its makers reported
[80.5, against 72.8 for the first GPT](https://ar5iv.labs.arxiv.org/html/1810.04805). It had [340 million parameters](https://ar5iv.labs.arxiv.org/html/1810.04805), about
three times as many as [that GPT](https://ar5iv.labs.arxiv.org/html/1810.04805), so size may explain part of the gap.

GPT-3, in 2020, had [175 billion parameters](https://ar5iv.labs.arxiv.org/html/2005.14165). Its point was a different way of use. A few solved
examples are placed in the prompt, and the model continues the pattern while
[no weight changes](https://ar5iv.labs.arxiv.org/html/2005.14165). In OpenAI's tests it added two-digit numbers
[without a mistake and got 80% of three-digit sums right](https://ar5iv.labs.arxiv.org/html/2005.14165), but only
[9 to 10% of five-digit ones](https://ar5iv.labs.arxiv.org/html/2005.14165). An adder circuit does not behave like that.

Guess: guessing the next word teaches so much because grammar, facts and style all help to guess it.

**The machine and its limit.** GPT-3 was trained on
[Nvidia V100 cards in a Microsoft cluster](https://ar5iv.labs.arxiv.org/html/2005.14165). Memory was the limit: the model had to be
[split within and across its layers](https://ar5iv.labs.arxiv.org/html/2005.14165).

## Scaling laws, and their correction

In 2020 an OpenAI team measured how the error of such models falls. It follows
[a power law](https://ar5iv.labs.arxiv.org/html/2001.08361) in three things: parameters, text and computing. On a log-log plot, that is a straight line.
The exponent for computing is [about 0.05](https://ar5iv.labs.arxiv.org/html/2001.08361).

**Worked example.** Ten times the computing multiplies the error by 10^−0.05 = 0.89. That is 11% less, for
ten times the bill. "Error" here is the training score for guessing the next token, not a count of wrong answers.

The team advised [very large models on a modest amount of text](https://ar5iv.labs.arxiv.org/html/2001.08361). It also warned that the trend
[must level off](https://ar5iv.labs.arxiv.org/html/2001.08361), and that [no solid theory explained it](https://ar5iv.labs.arxiv.org/html/2001.08361).

In 2022 DeepMind trained [more than 400 models](https://ar5iv.labs.arxiv.org/html/2203.15556) and disagreed on the split: parameters and text
[should grow at the same rate](https://ar5iv.labs.arxiv.org/html/2203.15556). According to DeepMind, one cause of the difference was that the first study had used
[the same learning-rate schedule for every model](https://ar5iv.labs.arxiv.org/html/2203.15556), long or short.

| With ten times the computing | Parameters | Text |
| --- | --- | --- |
| Rule of 2020 | [× 5.5](https://ar5iv.labs.arxiv.org/html/2203.15556) | [× 1.8](https://ar5iv.labs.arxiv.org/html/2203.15556) |
| Rule of 2022 | × 3.2 | × 3.2 |

(Computing is roughly parameters × text × 6, so equal shares are √10 each.) As proof DeepMind built Chinchilla, with a
quarter of the parameters of its earlier Gopher,
[four times the text and the same computing](https://ar5iv.labs.arxiv.org/html/2203.15556). The company says that it beat
[both Gopher and GPT-3](https://ar5iv.labs.arxiv.org/html/2203.15556) across a wide range of tests.

The correction was itself corrected.

- **The arithmetic.** In 2024 the research group Epoch AI found that one of DeepMind's three fits
  [did not match the data](https://ar5iv.labs.arxiv.org/html/2404.10102), as far as they could be
  [read from DeepMind's own chart](https://ar5iv.labs.arxiv.org/html/2404.10102). Once repaired, it
  [agreed with the other two](https://ar5iv.labs.arxiv.org/html/2404.10102), so the main rule survived.
- **The goal.** The rule finds the cheapest training and
  [ignores the cost of use](https://ar5iv.labs.arxiv.org/html/2302.13971), wrote Meta's Llama team. For a given quality, a
  [smaller model trained for longer](https://ar5iv.labs.arxiv.org/html/2302.13971) is cheaper to run.
- **The jumps.** Some abilities seemed to appear suddenly at a certain size. A Stanford group argued that this often comes from
  [all-or-nothing scoring](https://ar5iv.labs.arxiv.org/html/2304.15004), not from a jump in the model.

**Worked example.** GPT-3 read [300 billion tokens](https://ar5iv.labs.arxiv.org/html/2005.14165), or 1.7 for each parameter. Chinchilla read
[1.4 trillion for 70 billion parameters](https://ar5iv.labs.arxiv.org/html/2203.15556), or 20. The largest Llama 3 of 2024 read
[15.6 trillion for 405 billion parameters](https://ar5iv.labs.arxiv.org/html/2407.21783), or 39. Meta calls that size
[about right for its budget](https://ar5iv.labs.arxiv.org/html/2407.21783), but trained its smaller models [for much longer than the rule asks](https://ar5iv.labs.arxiv.org/html/2407.21783).

## From text predictor to assistant

A bare text predictor is trained to continue web pages. That and following an instruction are
[different goals](https://ar5iv.labs.arxiv.org/html/2203.02155). The fix came from
[simulated robots and Atari games](https://ar5iv.labs.arxiv.org/html/2203.02155). In 2017 a simulated robot had learned a backflip from
[900 human judgements in under an hour](https://ar5iv.labs.arxiv.org/html/1706.03741). People only [compared short video clips](https://ar5iv.labs.arxiv.org/html/1706.03741).

OpenAI applied this to GPT-3 and published the recipe in 2022, under the name InstructGPT.

1. People [write good answers](https://ar5iv.labs.arxiv.org/html/2203.02155), and the model imitates them:
   [about 13,000 prompts](https://ar5iv.labs.arxiv.org/html/2203.02155).
2. People rank several answers of the model. A second network, the reward model, learns to
   [predict their choice](https://ar5iv.labs.arxiv.org/html/2203.02155): [33,000 prompts](https://ar5iv.labs.arxiv.org/html/2203.02155).
3. The model practises, and [the reward model's score is its reward](https://ar5iv.labs.arxiv.org/html/2203.02155):
   [31,000 prompts](https://ar5iv.labs.arxiv.org/html/2203.02155). This is reinforcement learning, as in section 3.

OpenAI's raters preferred a version with 1.3 billion parameters
[to the plain GPT-3 with 175 billion](https://ar5iv.labs.arxiv.org/html/2203.02155). For the largest version, this last stage took
[60 units of computing, against 3,640](https://ar5iv.labs.arxiv.org/html/2203.02155) for GPT-3 itself, or 1.6%. (The unit is a petaflop per second for a day.)

In November 2022 OpenAI released [ChatGPT](https://spectrum.ieee.org/alexnet-source-code). By OpenAI's account it was trained [much as InstructGPT was, but tuned for conversation](https://ar5iv.labs.arxiv.org/html/2303.18223), and its training text added [dialogues in which people had written both sides](https://ar5iv.labs.arxiv.org/html/2303.18223). For 2023, one paper gives [100 million users a month](https://ar5iv.labs.arxiv.org/html/2302.04023), citing a press report of an analyst's figure, and names the [chat window](https://ar5iv.labs.arxiv.org/html/2302.04023) as one reason.

Anthropic had described [a similar method](https://ar5iv.labs.arxiv.org/html/2204.05862) in [April 2022](https://arxiv.org/abs/2204.05862), before ChatGPT. It reported
[a tension between being helpful and being harmless](https://ar5iv.labs.arxiv.org/html/2204.05862): a scoring model trained mainly for one
[does much worse than chance on the other](https://ar5iv.labs.arxiv.org/html/2204.05862). One trained on
[both kinds of ratings](https://ar5iv.labs.arxiv.org/html/2204.05862) could handle both.

The method has limits, and its own users described them.

- **Whose taste?** The model learns the wishes of
  [a small group, mostly raters and researchers](https://ar5iv.labs.arxiv.org/html/2203.02155). OpenAI hired
  [about 40 people](https://ar5iv.labs.arxiv.org/html/2203.02155).
- **The score is not the goal.** Push too hard, and the text
  [gets worse again](https://ar5iv.labs.arxiv.org/html/2009.01325), as OpenAI saw with summaries.
- **People like agreement.** A 2023 study by Anthropic staff tested five assistants, from [Anthropic, OpenAI and Meta](https://ar5iv.labs.arxiv.org/html/2310.13548), and found that all five
  [consistently told users what they already believed](https://ar5iv.labs.arxiv.org/html/2310.13548), in four kinds of writing task. Raters are
  [more likely to prefer an answer that matches the user's view](https://ar5iv.labs.arxiv.org/html/2310.13548).
- **It is not a truth machine.** InstructGPT [still invented facts](https://ar5iv.labs.arxiv.org/html/2203.02155).

A simpler method of 2023, direct preference optimisation, trains on the same comparisons
[without a reward model or reinforcement learning](https://ar5iv.labs.arxiv.org/html/2305.18290).

Two neighbours of this story get only a sentence each. By OpenAI's report, GPT-4, of 2023, [takes pictures as well as text](https://ar5iv.labs.arxiv.org/html/2303.08774) as input. In science, DeepMind's
AlphaFold predicted the shapes of most test proteins in 2020 [to within the width of an atom](https://spectrum.ieee.org/alphafold-proves-that-ai-can-crack-fundamental-scientific-problems).

## Pictures out of noise

Diffusion has a different root: [a paper of 2015 that borrowed from physics](https://ar5iv.labs.arxiv.org/html/1503.03585). Until 2020, its later authors said,
[nobody had shown that it could make good pictures](https://ar5iv.labs.arxiv.org/html/2006.11239).
Training goes one way, use the other.

- **Training.** Take a picture and [add noise until nothing is left](https://ar5iv.labs.arxiv.org/html/2006.11239). Show the network a
  noisy version and ask it to [predict the noise](https://ar5iv.labs.arxiv.org/html/2006.11239). Any noise level can be reached
  [in one calculation](https://ar5iv.labs.arxiv.org/html/2006.11239), so each training example is a single step.
- **Use.** Start with pure noise. Predict the noise, remove a little, and repeat, for
  [1,000 steps](https://ar5iv.labs.arxiv.org/html/2006.11239) in the 2020 paper. (Simplified: each step but the last also
  [adds a little fresh noise](https://ar5iv.labs.arxiv.org/html/2006.11239).)

**Worked example.** In that paper the noise added per step rises
[from 0.0001 to 0.02](https://ar5iv.labs.arxiv.org/html/2006.11239). Multiply the shares that remain, take the square root, and you get
the strength of the picture. The noise fills up the rest, counted in squares: 0.947² + 0.321² = 1.

| After step | Picture × | Noise × |
| --- | --- | --- |
| 100 | 0.947 | 0.321 |
| 500 | 0.280 | 0.960 |
| 1,000 | 0.006 | 1.000 |

A pixel of value 0.5 with a noise value of −1 is, after step 500, 0.5 × 0.280 − 1 × 0.960 = −0.820. If the network
guesses the noise exactly, (−0.820 + 0.960) ÷ 0.280 returns 0.5. Real guesses are never exact, so the
program goes in small steps and corrects itself.

![Four square pictures made of grey cells. From left to right: pure noise after step 1,000; still only noise to the eye after step 500; a grainy chip with pins after step 100; and the clean chip at step 0. One arrow points right, for taking noise away in use. Another points left, for adding noise in training.](../visuals/04-lesson-noise.svg)

*The three rows of the table as pictures, calculated from an invented finished picture, which a real program does not have. Source of the noise steps: [the paper of 2020](https://ar5iv.labs.arxiv.org/html/2006.11239).*

**The machine and its limit.** Many steps are slow. On one Nvidia 2080 Ti card, 50,000 tiny pictures took
[about 20 hours; a rival method that needs one pass took under a minute](https://ar5iv.labs.arxiv.org/html/2010.02502). Two remedies followed. A
different sampling rule was [10 to 50 times faster](https://ar5iv.labs.arxiv.org/html/2010.02502) at [comparable quality](https://ar5iv.labs.arxiv.org/html/2010.02502). And *latent* diffusion works
[on a compressed picture](https://ar5iv.labs.arxiv.org/html/2112.10752): one version turns
[256 × 256 × 3 numbers into 32 × 32 × 4](https://ar5iv.labs.arxiv.org/html/2112.10752), which is 48 times fewer. A decoder
[restores the full picture in a single pass](https://ar5iv.labs.arxiv.org/html/2112.10752), though
[fine detail can suffer](https://ar5iv.labs.arxiv.org/html/2112.10752).

**How text steers it.** The training pictures [come with captions](https://ar5iv.labs.arxiv.org/html/2112.10752). A transformer turns the caption into vectors, and the
image network [looks at them through attention](https://ar5iv.labs.arxiv.org/html/2112.10752) at each step. The [queries come from the picture, the keys and values from the
words](https://ar5iv.labs.arxiv.org/html/2112.10752). A second trick makes the picture obey. In training, the caption is
[left out now and then](https://ar5iv.labs.arxiv.org/html/2207.12598), so the network can guess the noise with and without it. In use, the
program does both and [exaggerates the difference](https://ar5iv.labs.arxiv.org/html/2207.12598).

**Worked example, with invented numbers.** Without text the guess is 0.2, with text 0.5. At strength 3 the program uses
4 × 0.5 − 3 × 0.2 = 1.4. Stronger steering gives cleaner pictures but
[less variety](https://ar5iv.labs.arxiv.org/html/2207.12598).

The families then merged: in one design of 2022 the image network itself was
[replaced by a transformer](https://ar5iv.labs.arxiv.org/html/2212.09748) that treats patches of the compressed picture as tokens.

## Speech in, speech out

**Recognition.** OpenAI's Whisper, of 2022, treats it as translation from sound to text. Sound at 16,000 samples a second
becomes [a picture of 80 frequency bands, with a new column every 10 milliseconds](https://ar5iv.labs.arxiv.org/html/2212.04356). The model takes
[30 seconds at a time](https://ar5iv.labs.arxiv.org/html/2212.04356). That is 480,000 samples, reduced to 3,000 columns, and
[a filter layer halves them](https://ar5iv.labs.arxiv.org/html/2212.04356) to 1,500 positions. An ordinary transformer reads these and writes the text.

The recipe relied on scale: [680,000 hours](https://ar5iv.labs.arxiv.org/html/2212.04356) of sound with transcripts from the internet. On a
standard test of clean speech, its [2.5% word errors were nothing special](https://ar5iv.labs.arxiv.org/html/2212.04356). On other recordings,
OpenAI measured [about 55% fewer errors](https://ar5iv.labs.arxiv.org/html/2212.04356) than a model that was equally good on the standard test.

In spring 2023 independent researchers ran Whisper on [recorded interviews](https://ar5iv.labs.arxiv.org/html/2402.08021) and found
invented phrases or sentences in [about 1% of the transcriptions](https://ar5iv.labs.arxiv.org/html/2402.08021), more often for people
[who pause for long](https://ar5iv.labs.arxiv.org/html/2402.08021), which is common in aphasia, a language disorder.
In December only [12 of the 187 faulty pieces](https://ar5iv.labs.arxiv.org/html/2402.08021) still failed, probably thanks to an update.

**Synthesis.** For years the best method [glued recorded snippets together](https://ar5iv.labs.arxiv.org/html/1712.05884). A modern system has
[three parts](https://ar5iv.labs.arxiv.org/html/2106.15561): one prepares the text, one plans the sound, and the vocoder makes the waveform.

- **WaveNet (DeepMind, 2016)** predicts [each sample from the earlier ones](https://ar5iv.labs.arxiv.org/html/1609.03499) (its speech version looked back
  [240 milliseconds](https://ar5iv.labs.arxiv.org/html/1609.03499)), choosing one of
  [256 levels](https://ar5iv.labs.arxiv.org/html/1609.03499). Its limit is plain: each sample must
  [wait for the one before](https://ar5iv.labs.arxiv.org/html/1609.03499). At [16 kHz](https://ar5iv.labs.arxiv.org/html/1609.03499), that is 16,000 passes in a row for one second.
- **Tacotron 2 (Google, 2017)** goes [from letters to a spectrogram, and a changed WaveNet does the rest](https://ar5iv.labs.arxiv.org/html/1712.05884).
  In Google's listening test it scored [4.53 out of 5; professional recordings scored 4.58](https://ar5iv.labs.arxiv.org/html/1712.05884).
- **VALL-E (Microsoft, 2023)** treats speech as [a language with its own tokens](https://ar5iv.labs.arxiv.org/html/2301.02111). Sound is coded as
  [75 frames a second](https://ar5iv.labs.arxiv.org/html/2301.02111) of [eight codes with 1,024 values each](https://ar5iv.labs.arxiv.org/html/2301.02111), or 75 × 8 × 10 = 6,000 bits a
  second. The company says that [three seconds of a voice](https://ar5iv.labs.arxiv.org/html/2301.02111) are enough to imitate it. The authors
  name the danger: [passing for someone else](https://ar5iv.labs.arxiv.org/html/2301.02111).

## What "open" meant, and what makers stopped saying

A trained model has at least four parts that can be released: the weights, the code, the training data and the right to use them.
"Not stated" means that the opened source does not say.

| Model | Weights | Code | Training data | Terms |
| --- | --- | --- | --- | --- |
| BERT (Google), 2018 | [Yes](https://ar5iv.labs.arxiv.org/html/1810.04805) | [Yes](https://ar5iv.labs.arxiv.org/html/1810.04805) | [Named](https://ar5iv.labs.arxiv.org/html/1810.04805) | Not stated |
| OPT-175B (Meta), 2022 | [On request, for researchers](https://ar5iv.labs.arxiv.org/html/2205.01068) | [Yes, with the logbook](https://ar5iv.labs.arxiv.org/html/2205.01068) | [Named](https://ar5iv.labs.arxiv.org/html/2205.01068) | [Non-commercial](https://ar5iv.labs.arxiv.org/html/2205.01068) |
| BLOOM (BigScience), 2022 | [Yes](https://ar5iv.labs.arxiv.org/html/2211.05100) | [Yes](https://ar5iv.labs.arxiv.org/html/2211.05100) | [Described in full](https://ar5iv.labs.arxiv.org/html/2211.05100); [223 of 498 collections can be downloaded](https://ar5iv.labs.arxiv.org/html/2211.05100) | Model: [Responsible AI licence](https://ar5iv.labs.arxiv.org/html/2211.05100), which [bars harmful uses](https://ar5iv.labs.arxiv.org/html/2211.05100). Code: [Apache 2.0](https://ar5iv.labs.arxiv.org/html/2211.05100) |
| Whisper (OpenAI), 2022 | [Yes](https://ar5iv.labs.arxiv.org/html/2212.04356) | [To run it](https://ar5iv.labs.arxiv.org/html/2212.04356) | [Described: sound with transcripts from the internet](https://ar5iv.labs.arxiv.org/html/2212.04356) | Not stated |
| Stable Diffusion, 2022 | [Yes](https://ar5iv.labs.arxiv.org/html/2402.05979) | Not stated | [Parts of LAION-5B](https://ar5iv.labs.arxiv.org/html/2210.08402), [a public list whose makers do not own the pictures](https://ar5iv.labs.arxiv.org/html/2210.08402) | [Rules against misuse, otherwise permissive](https://ar5iv.labs.arxiv.org/html/2402.05979) |
| Pythia (EleutherAI), 2023 | [Yes, 154 stages of each model](https://ar5iv.labs.arxiv.org/html/2304.01373) | [Yes, with the data order](https://ar5iv.labs.arxiv.org/html/2304.01373) | [Yes](https://ar5iv.labs.arxiv.org/html/2304.01373) | [Apache 2.0 for the models](https://ar5iv.labs.arxiv.org/html/2304.01373) |
| Llama 2 (Meta), 2023 | [Yes](https://spectrum.ieee.org/open-source-llm-not-open) | [For evaluation, not for training](https://spectrum.ieee.org/open-source-llm-not-open) | [No](https://spectrum.ieee.org/open-source-llm-not-open) | [Meta's licence and use policy](https://ar5iv.labs.arxiv.org/html/2307.09288); [extra terms above 700 million monthly users](https://ar5iv.labs.arxiv.org/html/2402.05979) |
| Mistral 7B (Mistral AI), 2023 | [Yes](https://ar5iv.labs.arxiv.org/html/2310.06825) | [To run it](https://ar5iv.labs.arxiv.org/html/2310.06825) | Not stated | [Apache 2.0](https://ar5iv.labs.arxiv.org/html/2310.06825) |
| OLMo (Allen Institute for AI), 2024 | [Yes, with stages and logs](https://ar5iv.labs.arxiv.org/html/2402.00838) | [Yes, for training too](https://ar5iv.labs.arxiv.org/html/2402.00838) | [Yes](https://ar5iv.labs.arxiv.org/html/2402.00838) | [Apache 2.0 for code and weights](https://ar5iv.labs.arxiv.org/html/2402.00838) |
| DeepSeek-V3 (DeepSeek), 2024 | [Yes](https://ar5iv.labs.arxiv.org/html/2412.19437) | Not stated | [Only the amount: 14.8 trillion tokens](https://ar5iv.labs.arxiv.org/html/2412.19437) | Not stated |
| gpt-oss (OpenAI), 2025 | [Yes](https://arxiv.org/abs/2508.10925) | [To run it](https://arxiv.org/abs/2508.10925) | [Only in outline](https://arxiv.org/pdf/2508.10925) | [Apache 2.0](https://arxiv.org/abs/2508.10925), with [a usage policy](https://arxiv.org/pdf/2508.10925) |

Weights alone are like a chip without its design files: you can use it, measure it and modify it a
little, but you cannot rebuild it. Judging by this table, only Pythia and OLMo give everything; BLOOM comes close, with part of its data. Licences that restrict use, such as those of Llama 2
and BLOOM, [do not count as open source](https://arxiv.org/html/2403.13784v3) in the usual sense. The Open Source Initiative has published a definition for AI. It asks for
[enough information about the data to build an equivalent system](https://arxiv.org/pdf/2510.16048), but
[not for the data in full](https://arxiv.org/pdf/2510.16048).

**What went silent.** OpenAI's papers can be compared over the years.

- **GPT-2, 2019:** the larger versions were
  [held back for fear of misuse](https://arxiv.org/pdf/1908.09203) and
  [released in stages](https://arxiv.org/pdf/1908.09203); the full one came after [nine months](https://arxiv.org/pdf/1908.09203).
- **GPT-3, 2020:** no weights, and for models of this class the public got
  [at most a paid interface](https://ar5iv.labs.arxiv.org/html/2205.01068). But the paper gave the size, the
  [mix of training text](https://ar5iv.labs.arxiv.org/html/2005.14165) and the [computing used](https://ar5iv.labs.arxiv.org/html/2005.14165).
- **GPT-4, 2023:** the report says that it is a transformer, trained on
  [public and licensed data](https://ar5iv.labs.arxiv.org/html/2303.08774) and [tuned with human feedback](https://ar5iv.labs.arxiv.org/html/2303.08774). It gives
  [no size, hardware or computing, and no further detail on data or method](https://ar5iv.labs.arxiv.org/html/2303.08774), and names
  [competition and safety](https://ar5iv.labs.arxiv.org/html/2303.08774) as the reasons.
- **gpt-oss, 2025:** OpenAI released [the weights of two models](https://arxiv.org/abs/2508.10925). Their card gives
  [the size](https://arxiv.org/pdf/2508.10925) and [the computing](https://arxiv.org/pdf/2508.10925), but of the training text only
  [the main subjects and "trillions of tokens"](https://arxiv.org/pdf/2508.10925).

Anthropic published [part of its human ratings](https://ar5iv.labs.arxiv.org/html/2204.05862) in 2022, but not the models. For 2025, researchers at Stanford and
elsewhere scored companies' main models on 100 questions about openness. Part of their result, as shares of the points:

| | OpenAI o3 | Anthropic Claude 4 | IBM Granite 3.3 |
| --- | --- | --- | --- |
| Weights | [Interface only](https://arxiv.org/pdf/2512.10169) | [Interface only](https://arxiv.org/pdf/2512.10169) | [Open](https://arxiv.org/pdf/2512.10169) |
| [Where the training data came from](https://arxiv.org/pdf/2512.10169) | 8% | 25% | 100% |
| [Size and make-up of the data](https://arxiv.org/pdf/2512.10169) | 0% | 0% | 100% |
| [Computing](https://arxiv.org/pdf/2512.10169) | 0% | 0% | 100% |
| [Basic facts about the model](https://arxiv.org/pdf/2512.10169) | 0% | 25% | 100% |
| [Sent in its own report](https://arxiv.org/pdf/2512.10169) | Yes | No | Yes |

So Anthropic is silent too: Claude 4 can be reached only through an interface, and scored 0% on computing and on the size and make-up of its data.
On data, computing and the like, OpenAI, Anthropic and xAI each got
[at most 3 of 34 points](https://arxiv.org/pdf/2512.10169); Mistral and Midjourney [got none](https://arxiv.org/pdf/2512.10169). Ten companies, Anthropic and OpenAI among them, gave
[none of the key environmental figures](https://arxiv.org/pdf/2512.10169). The average for all companies was
[37 in 2023 and 58 in 2024](https://ar5iv.labs.arxiv.org/html/2407.12929), then [40 in 2025](https://arxiv.org/abs/2512.10169). In 2024
[companies could add new facts in reports of their own](https://ar5iv.labs.arxiv.org/html/2407.12929), which explains [much of the rise](https://ar5iv.labs.arxiv.org/html/2407.12929); in 2025 the
[questions](https://arxiv.org/pdf/2512.10169) and companies changed.

So the central design of this section is public, down to the formulas. The recipe of many leading products built on it is
not published.

Written with AI help. A second AI agent compared every logged claim that has a source with the quotation and the text around it, in a saved copy of the page. A program found every logged quotation in those copies.

AI agents wrote and checked this. They run on models made by Anthropic, one of the companies in this story.

Looked up 26 December 2026.
