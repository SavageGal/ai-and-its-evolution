# Sources of the video "What does a machine learn from a guess?"

Each point comes from the checked daily read with the same number, and there from the source named here. Where a row says "No source", the point is reasoning, a guess or a calculation of the read itself.

| Part | Starts at | Fact | Source |
| --- | --- | --- | --- |
| 1, 4 | 0:00 | Noise is mixed into a picture until nothing of it is left, and the network says what the noise was. After step 500 the eye still sees only noise | [Paper of 2020 on diffusion](https://ar5iv.labs.arxiv.org/html/2006.11239) |
| 1, 2, 4 | 0:00 | The exercise is the same for a word and for noise, and its right answer is free | Reasoning in the read. No source |
| 2 | 0:18 | Early translation networks packed a sentence into one list of numbers of fixed length | [Paper by Bahdanau, Cho and Bengio, 2014](https://ar5iv.labs.arxiv.org/html/1409.0473) |
| 2 | 0:18 | The quality dropped fast as sentences grew | [Paper of 2014 on long sentences](https://ar5iv.labs.arxiv.org/html/1409.1259) |
| 2 | 0:18 | One list for every word, and a weighted sum worked out again for each new word | [Paper by Bahdanau, Cho and Bengio, 2014](https://ar5iv.labs.arxiv.org/html/1409.0473) |
| 3 | 0:37 | BERT hides 15 percent of the tokens at random. GPT hides the next token and sees only what stands to the left | [BERT paper, Google, 2018](https://ar5iv.labs.arxiv.org/html/1810.04805) |
| 3 | 0:37 | What a token is, and writing one token after another | [Transformer paper, 2017](https://ar5iv.labs.arxiv.org/html/1706.03762) |
| 4 | 1:01 | In use: start from noise, guess it, take a little away, 1,000 times | [Paper of 2020 on diffusion](https://ar5iv.labs.arxiv.org/html/2006.11239) |
| 5 | 1:24 | DeepSeek's R1, 2025: a program checks the result, and a right answer earns a reward | [DeepSeek's paper on R1](https://ar5iv.labs.arxiv.org/html/2501.12948) |
| 5 | 1:24 | 16 attempts at each question | [DeepSeek's paper on R1, PDF](https://arxiv.org/pdf/2501.12948) |
| 5 | 1:24 | Nobody has the steps to an answer. The vote of five, with invented numbers | Reasoning and a worked example in the read. No source |
| 6 | 1:47 | 448 designs that passed, at least 31 wrong, 216 compared with a reference design | [imec's report](https://arxiv.org/pdf/2611.37679) |
| 6 | 1:47 | Ten blocks on one chip: all right in 49 percent of cases at most | Calculated from 31 wrong in 448, with independent faults. No source |
| 7 | 2:11 | A network that reads digits, with the correction running back. The digit, filters and answer are made up | [Report by Rumelhart, Hinton and Williams, 1985](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt) for how the error runs back |
| 7 | 2:11 | What corrects each guess, and where the surest gain is | Reasoning and a guess in the read. No source |

Looked up on December 26, 2026.

Drawings: made for this topic, the same as in the lessons. Written with AI help. The facts come from notes that AI agents checked against quotations
from their sources. The voice is a computer voice: Kokoro v1.0, voice af_heart, [Apache 2.0](https://huggingface.co/hexgrad/Kokoro-82M).

AI agents wrote and checked this. They run on models made by Anthropic, one of the companies in the full series.
