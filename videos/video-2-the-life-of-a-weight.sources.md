# Sources of the video "Where should a weight live?"

Each point comes from the checked daily read with the same number, and there from the source named here. Where a row says "No source", the point is reasoning, a guess or a calculation of the read itself.

| Part | Starts at | Fact | Source |
| --- | --- | --- | --- |
| 1 | 0:00 | What a weight does, and the three kinds of home | [Rosenblatt's report, 1961](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) for the shaft, [US Air Force thesis, 1992](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt) for the charge |
| 2 | 0:17 | The Mark I, its manual dated 1960, and potentiometers turned by motors | [Rosenblatt's report, 1961](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) |
| 2 | 0:17 | One fixed step for each correction | [Rosenblatt's patent](https://patents.google.com/patent/US3287649A/en) |
| 2 | 0:17 | The wiper stays when the power goes off, so the weight was stored where it was multiplied | A guess, from how such parts behave. No source |
| 2 | 0:17 | For very large systems, motor-driven potentiometers were among the "intolerable solutions" | [Rosenblatt's report, 1961](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) |
| 3 | 0:38 | Each weight held as a charge on a floating gate | [Report on analog neural network chips, 1992](https://archive.org/stream/DTIC_ADA256621/DTIC_ADA256621_djvu.txt) |
| 3 | 0:38 | 10,240 synapses, voltage in, current out, currents added on one line, about 7.5 bits, as few as 4 after ten years in the worst case | [US Air Force thesis, 1992](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt) |
| 4 | 0:59 | 3.7 picojoules to multiply two 32-bit floating-point numbers and 640 to read 32 bits from DRAM, at 45 nanometers. 640 divided by 3.7 is about 170 | [Paper on arXiv](https://ar5iv.labs.arxiv.org/html/1602.01528) |
| 5 | 1:23 | The grid of 256 by 256 multipliers, weights that stay, inputs from the left, sums that move down, each input read once and used 256 times | [Google's paper on the first TPU](https://arxiv.org/pdf/1704.04760) |
| 5 | 1:23 | One main network kept the grid active in 12.7 percent of the cycles, as Google measured | [Google's paper on the first TPU](https://arxiv.org/pdf/1704.04760) |
| 6 | 1:46 | Numbers of 32, 16, 8 and in some cases 4 bits, and less traffic to memory with smaller ones | [Paper by Nvidia and Baidu, 2017](https://ar5iv.labs.arxiv.org/html/1710.03740) for 32 and 16 bits and the traffic, [Google's paper on the first TPU](https://arxiv.org/pdf/1704.04760) for 8, [Nvidia's paper on NVFP4](https://arxiv.org/pdf/2509.25149) for 4 |
| 6 | 1:46 | A 4-bit format with eight sizes, each with a sign, in which 16 neighbors share one scale. The weights 0.3 and 0.01 are an invented example | [Nvidia's paper on NVFP4](https://arxiv.org/pdf/2509.25149) |
| 7 | 2:08 | Weights stored in the circuit that multiplies, with noise and cells that are not all alike. In 2025 IEEE Spectrum wrote that low-power digital chips were succeeding | [IEEE Spectrum, 2025](https://spectrum.ieee.org/analog-ai-chip-architecture) |
| 7 | 2:08 | The mixed record of such chips, in sources from 2024 and 2025 | [Semiconductor Engineering, 2024](https://semiengineering.com/is-in-memory-compute-still-alive/) and [IEEE Spectrum, 2025](https://spectrum.ieee.org/analog-ai-chip-architecture) |

Looked up on December 26, 2026.

Drawings: made for this topic, the same as in the lessons. Written with AI help. The facts come from notes that AI agents checked against quotations
from their sources. The voice is a computer voice: Kokoro v1.0, voice af_heart, [Apache 2.0](https://huggingface.co/hexgrad/Kokoro-82M).

AI agents wrote and checked this. They run on models made by Anthropic, one of the companies in the full series.
