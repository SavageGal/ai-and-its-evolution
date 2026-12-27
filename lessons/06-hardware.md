# Hardware: feeding the multipliers

Neural networks need one sum again and again: multiply two numbers, and add the product to a running total. This lesson follows the chips that were built for that sum, from about 1990 to December 2026. The multiplier turned out to be the easy part. The hard part is to bring it numbers fast enough. A microcontroller meets the same squeeze on a much smaller scale: there, memory decides what fits. The [full section](../detailed/06-hardware.md) has more detail and every source.

## One sum, and what it costs

The sum is called a multiply-accumulate, or MAC. It is [the basic component of convolutional and fully connected layers](https://ar5iv.labs.arxiv.org/html/1703.09039). Compare the two bars before you read on: they are drawn to the same scale.

![Energy to multiply and to fetch, to scale](../visuals/06-lesson-energy.svg)

Source: [a table for a 45 nm process, in a paper of 2016, arxiv.org](https://ar5iv.labs.arxiv.org/html/1602.01528). 640 ÷ 3.7 ≈ 173, so on that process a weight that is fetched from DRAM and used once costs about 170 times more energy to fetch than to multiply. Newer processes change the numbers. The aim stays the same: bring a value in once, and use it often.

## Chips for one sum

Two threads run through this line. One is where the sum is done: in an analog circuit, in a graphics chip, in an array of its own. The other is the size of the numbers: for training, it shrinks from 32 bits to 16 and to 8. The picture in the first event shows how currents can add up without an adder. It is simplified: it leaves out the circuit inside a synapse and how a weight becomes negative.

![Timeline](../interactive/06-neural-chips.json)

More sources: November 2006 ([algorithms disguised as graphics, arxiv.org](https://ar5iv.labs.arxiv.org/html/1003.0358)); 2017, V100 ([the GTX 280’s bandwidth, nvidia.com](https://www.nvidia.com/docs/IO/55506/GeForce_GTX_200_GPU_Technical_Brief.pdf)); 2022 ([the H100 and FP8, arxiv.org](https://arxiv.org/pdf/2608.28048)); 2025 ([the EN100, spectrum.ieee.org](https://spectrum.ieee.org/analog-ai-chip-architecture), and [Pulsar on sale, arxiv.org](https://arxiv.org/html/2610.39796v1)); December 2026 ([two operations for each weight, arxiv.org](https://ar5iv.labs.arxiv.org/html/2211.05102)). The 911 operations are our own arithmetic. What Nvidia, Google and Intel’s partners at China Lake say about their own chips is their claim.

## A matrix product in four clocks

The first TPU has [256 × 256 MACs of 8 bits, clocked at 700 MHz](https://arxiv.org/pdf/1704.04760). That makes 65,536 × 700 million = 45.9 trillion MACs per second, or 92 trillion operations if the multiplication and the addition are counted separately. Reading a large on-chip memory [takes much more power than arithmetic](https://arxiv.org/pdf/1704.04760), so Google arranged the MACs as a **systolic array**: neighbors hand the numbers on.

The drawing shows a very small array at one moment. Start at the 8 on the left, follow the pink line into its cell, and then follow the dark line down. The numbers between the cells come out of registers that were filled in clock 2.

![Diagram](../interactive/06-systolic-array.json)

This is a simplified drawing with invented numbers. The wires that load the weights, the clock line and the widths of the numbers are not drawn. The dashed lines at the bottom mean that 31 and 34 step out of their registers when clock 3 ends.

Source: [the systolic design, the 8-bit cells and the size of the array, Google’s paper on the first TPU, arxiv.org](https://arxiv.org/pdf/1704.04760). The numbers in the cells are our own arithmetic.

Now see all four clocks. Look for the gray cells: the work moves like a wave from the upper left to the lower right, so some cells wait at the start and others at the end. A result under the array is worked out in that clock and steps out of its register when the clock ends.

![Eight multiplications in four clocks](../visuals/06-lesson-four-clocks.svg)

The results are (5, 6) → (23, 34) and (7, 8) → (31, 46). Each input was read from the buffer once and used twice. The price is the time for filling and emptying: B vectors through an N × N array take B + 2N − 2 clocks. Here that is 2 + 4 − 2 = 4. With 256 vectors and N = 256 it is 766, but if batches follow each other directly, one is finished every 256 clocks.

The first TPU has no caches, no prefetching and no reordering of instructions, and, by Google’s count, control takes [2 percent of the die](https://arxiv.org/pdf/1704.04760). On its own workload Google reported [15 to 29 times the speed of a server processor of the time](https://arxiv.org/pdf/1704.04760), depending on how the average is taken. The comparison is the maker’s. In a graphics chip, each arithmetic unit gets its numbers [from some level of storage](https://ar5iv.labs.arxiv.org/html/1703.09039), which means more traffic, but the chip [can be programmed for far more kinds of work](https://arxiv.org/html/2609.26829v1).

## Why the numbers shrank

Look at the yellow and purple boxes first. Yellow is range, purple is precision. FP16 and BF16 have the same length and spend it differently. Then look at the squares: each small square is one full adder, and halving the bits removes far more than half of them.

![Number formats and the size of their multipliers](../visuals/06-lesson-number-formats.svg)

Sources: [the bits of FP32, FP16 and BF16, arxiv.org](https://arxiv.org/html/2609.26829v1); [the two kinds of FP8, arxiv.org](https://ar5iv.labs.arxiv.org/html/2209.05433); [the rule (M + 1) × (M + 1) for M mantissa bits and the first three counts, arxiv.org](https://arxiv.org/pdf/1911.05289). The rule is rough, and the counts for FP8 are our own arithmetic with it. The FP4 row is the layout of the example below, [with 1 sign, 2 exponent and 1 mantissa bits, arxiv.org](https://arxiv.org/pdf/2509.25149). A square counts adders. It is not the layout of a real multiplier.

Google chose BF16 because range [mattered more than precision](https://arxiv.org/pdf/2606.15870). Whole numbers go further still: an 8-bit integer multiplication [can take 6 times less energy than one in FP16](https://arxiv.org/pdf/1704.04760).

### Four bits, with numbers

FP4 with two exponent bits and one mantissa bit knows only the sizes 0, 0.5, 1, 1.5, 2, 3, 4 and 6. So neighbors share a scale: in Nvidia’s NVFP4, [16 values share one](https://arxiv.org/pdf/2509.25149). Suppose the largest weight in a block is 0.30. The scale is then 0.30 ÷ 6 = 0.05. Each weight is divided by it and stored as the nearest size. Watch the last row.

| Weight | Divided by 0.05 | Stored as | Comes back as |
| --- | --- | --- | --- |
| 0.30 | 6 | 6 | 0.30 |
| 0.11 | 2.2 | 2 | 0.10 |
| 0.01 | 0.2 | 0 | 0, so it is gone |

The weights are invented. The cost is 4 + 8 ÷ 16 = 4.5 bits for each weight, because the scale is an FP8 number. This is simplified: the real format [rounds the scale to FP8 and has one more scale for the whole tensor](https://arxiv.org/pdf/2509.25149). Nvidia says that a model with 12 billion weights, trained this way, scored [62.58 percent on one test, against 62.62 percent with FP8](https://arxiv.org/pdf/2509.25149). Some sensitive layers [stayed in higher precision](https://arxiv.org/pdf/2509.25149), so this “4-bit” model was not 4-bit throughout.

## What limits the speed

A peak figure says how fast a chip can multiply. This chart asks if the numbers arrive in time. Go down to the first fork and choose a side. On the memory side, one way leads back to the start: serving more inputs at once changes the count.

![Flow chart](../interactive/06-speed-limit.json)

Sources: [the two ceilings, MLP0 and its time limit, arxiv.org](https://arxiv.org/pdf/1704.04760); [the KV cache, and chips that must exchange results, arxiv.org](https://ar5iv.labs.arxiv.org/html/2211.05102); [the measurements on the MI355X, arxiv.org](https://arxiv.org/html/2611.07496v1). The order of the questions, and the comparison of sending with the work on the chip, were added for this lesson.

The next picture is the first fork as a graph, called a roofline. Find the yellow point. It lies on the rising line, so memory holds it down, and the arrow shows the arithmetic that stays unused.

![The roofline of the first TPU](../visuals/06-lesson-roofline.svg)

Source: [Google’s paper on the first TPU, arxiv.org](https://arxiv.org/pdf/1704.04760). Both scales are logarithmic, and one MAC counts as one operation. The point is a calculated ceiling: 34 billion × 200 = 6.8 trillion MACs per second. Google measured the array active for [12.7 percent of the cycles](https://arxiv.org/pdf/1704.04760).

### Writing one word at a time

Now a newer chip and a language model. The model is invented: 70 billion weights of 8 bits. In a plain design, each token, a word or part of one, needs every weight once. The chip is Google’s Ironwood, with the peak figures that Google gives. Compare the first two rows.

| Question | Sum | Result |
| --- | --- | --- |
| How long does memory need? | 70 GB ÷ [7,300 GB/s](https://arxiv.org/pdf/2606.15870) | 9.59 ms for each token |
| How long does the arithmetic need? | 70 billion × [2 operations](https://ar5iv.labs.arxiv.org/html/2211.05102) ÷ [4,614 trillion per second](https://arxiv.org/pdf/2606.15870) | 0.0303 ms for each token |
| How fast can it write for one user? | 1 ÷ 9.59 ms | At most 104 tokens per second |
| How busy are the multipliers? | 0.0303 ÷ 9.59 | 0.3 percent of the time |
| How many users until the arithmetic catches up? | 9.59 ÷ 0.0303 | About 316 |

The last row leaves out the [KV cache](https://ar5iv.labs.arxiv.org/html/2211.05102), the store of earlier results that each conversation needs for itself. It takes memory of its own.

### When the links decide

In training, each chip may work on its own examples, and then all must add up their corrections. Take a small invented model with 7 billion weights, whose corrections in BF16 fill 14 GB. In a ring, each chip sends them almost twice, about 28 GB. By Google’s figures, Ironwood has [six links of 100 GB/s in each direction](https://arxiv.org/pdf/2606.15870). If all six share the load perfectly, this takes 28 ÷ 600 ≈ 0.047 s. Reading the same 14 GB from the chip’s own memory takes 14 ÷ 7,300 ≈ 0.002 s. Whether the links then set the speed depends on how long the work on each chip takes between two exchanges, memory included.

## Into a microcontroller

The same squeeze exists on a much smaller scale. A large embedded system, says a paper of 2020, has [at most 1 MB of SRAM beside a few megabytes of flash](https://ar5iv.labs.arxiv.org/html/2010.08678). Follow the chart and notice what goes where: what never changes stays in flash, and what is temporary shares the SRAM. Three questions lead back to the start.

![Flow chart](../interactive/06-into-a-microcontroller.json)

Sources: [the sizes, the arena and the person detector, the TensorFlow Lite Micro paper of 2020, arxiv.org](https://ar5iv.labs.arxiv.org/html/2010.08678); [the 8-bit rule and the 32-bit sums, arxiv.org](https://ar5iv.labs.arxiv.org/html/1712.05877); [LeNet-5’s weights, arxiv.org](https://ar5iv.labs.arxiv.org/html/1703.09039). The 240 kB, 60 kB and 51 ms are our own arithmetic. The three questions were added so that the chart can lead back. It leaves out one that a real project must also ask: are the answers still good enough with 8 bits?

## What is current in December 2026

Read this table with care. All speeds are makers’ claims for one chip, as theoretical peaks. “Chip” means a package, which [can hold several dies](https://arxiv.org/pdf/2606.15870). Do not compare 4-bit with 8-bit operations. Links count both directions together. The last column is our own arithmetic: the FP8 operations that each byte from memory must feed before the arithmetic is busy. Here a multiplication and an addition count as two.

| Chip | FP8 peak, TFLOPS | 4-bit peak, TFLOPS | Memory: size, bandwidth | Links, GB/s | FP8 operations per byte |
| --- | --- | --- | --- | --- | --- |
| Nvidia Rubin | [17,500](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) | [35,000 dense, 50,000 “sparse”](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) (NVFP4) | [288 GB, 19.2 TB/s](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) | [3,000](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) | 911 |
| AMD MI455X ¹ | [20,100](https://arxiv.org/html/2609.26829v1) | [40,300](https://arxiv.org/html/2609.26829v1) (FP4) | [432 GB, 23.3 TB/s](https://arxiv.org/html/2609.26829v1) | [3,600](https://arxiv.org/html/2609.26829v1) | 863 |
| Google Ironwood | [4,614](https://arxiv.org/pdf/2606.15870) | – | [192 GiB, 7.3 TB/s](https://arxiv.org/pdf/2606.15870) | [1,200](https://arxiv.org/pdf/2606.15870) | 632 |
| Google TPU 8i ¹ | not reported | [10,100](https://arxiv.org/html/2609.26829v1) (FP4) | [288 GB, 8.6 TB/s](https://arxiv.org/pdf/2610.24161) | [2,400](https://arxiv.org/html/2609.26829v1) | – |
| Microsoft Maia 200 | [5,072](https://arxiv.org/html/2608.24664v1) | [10,145](https://arxiv.org/html/2608.24664v1) (FP4) | [7 TB/s](https://arxiv.org/html/2608.24664v1); size not in the paper | [2,800](https://arxiv.org/html/2608.24664v1) | 725 |
| Amazon Trainium 3 ¹ | [2,517](https://arxiv.org/html/2609.26829v1) | [2,500](https://arxiv.org/html/2609.26829v1) (MXFP4) | [144 GB, 4.9 TB/s](https://arxiv.org/html/2609.26829v1) | [2,560](https://arxiv.org/html/2609.26829v1) | 514 |

¹ Makers’ figures as repeated in a University of Michigan survey of September 2026, except the TPU 8i’s memory, which is from a Google paper. That paper prints the TPU 8i’s links as “[19.2 TBps](https://arxiv.org/pdf/2610.24161)”, eight times the table’s figure; the survey gives the same number in bits. AMD’s, Amazon’s and Google’s own pages for these chips could not be opened.

Five warnings belong to the table:

- **Rubin.** The figures are from Nvidia’s page for its rack of 72 chips. Its page for eight-chip boards contradicts itself: [22 TB/s for one chip, but 130 TB/s for a board of eight](https://www.nvidia.com/en-us/data-center/hgx/), which is about 16 for each.
- **“Sparse.”** In general such figures count on [zeros that the chip can skip](https://arxiv.org/html/2609.26829v1). Nvidia does not say there how many zeros the 50,000 assumes.
- **Four bits are not always faster.** Trainium 3 gains nothing, because it [runs MXFP4 on its FP8 path](https://arxiv.org/html/2609.26829v1).
- **Availability differs.** Nvidia marks the Rubin rack [“Available Now”](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/), and a review says that Trainium 3 [began shipping in December 2025](https://arxiv.org/pdf/2608.28048). Google dates Ironwood to [2025](https://arxiv.org/pdf/2606.15870). Microsoft says that Maia 200 is [in production in its own fleet](https://arxiv.org/html/2608.24664v1). In September the survey still called the TPU 8i [“forthcoming”](https://arxiv.org/html/2609.26829v1). No page that opened showed whether it and the MI455X are being delivered.
- **Peak is not speed, and power is missing.** Testing matrix products, Microsoft reached [up to 96 percent of the test system’s FP8 peak](https://arxiv.org/html/2608.24664v1) when arithmetic was the limit, and up to 56 percent of the ceiling when memory was. Only Microsoft’s source gives a power limit for the chip: [750 W](https://arxiv.org/html/2608.24664v1).

Now go back to the last column. Every chip with an entry needs more than 500 operations for each byte. Writing for one user with 8-bit weights supplies two.

## The old ideas, back again

ETANN’s idea has returned. Store a weight as a conductance, apply a voltage, and the current [is the product](https://spectrum.ieee.org/analog-ai-chip-architecture), right where the weight lies. The obstacles remain: [noise, cells that differ](https://spectrum.ieee.org/analog-ai-chip-architecture), and results that must be [converted to digital and back between layers](https://semiengineering.com/is-in-memory-compute-still-alive/). EnCharge AI claims [200 trillion operations per second at 8.25 W](https://spectrum.ieee.org/analog-ai-chip-architecture) for its EN100, which adds up charge on capacitors instead of current.

Brain-like chips send short pulses, called spikes. Spikes are rare, so [far less data has to move](https://spectrum.ieee.org/innatera-neuromorphic-chip), which in principle saves energy. For small, battery-powered sensors some are on sale, such as [Innatera’s Pulsar](https://arxiv.org/html/2610.39796v1). For large models, a review of 2026 calls them [promising, but not ready for production at that scale](https://arxiv.org/pdf/2608.28048).

## Flash cards

The cards go over the ideas, the chips and the limits. Say your answer before you turn a card. One card is marked as a guess, because no source gives the full reason.

![Flash cards](../interactive/06-flash-cards.json)

More sources: BF16 ([why range mattered more, arxiv.org](https://arxiv.org/pdf/2606.15870)). The clocks for a systolic array, the 170 times and the 4.5 bits are our own arithmetic.

## Check yourself

Eight questions run from the analog chip to the microcontroller. Each has one right answer, and a short reason appears once you have chosen. For the fifth and the sixth, think of the roofline.

![Quiz](../interactive/06-quiz.json)

More sources: CUDA ([disguised as graphics, arxiv.org](https://ar5iv.labs.arxiv.org/html/1003.0358), and [Tensor Cores in 2017, nvidia.com](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/nvidia-ampere-architecture-whitepaper.pdf)); one user ([Ironwood’s figures, arxiv.org](https://arxiv.org/pdf/2606.15870)); Rubin ([what sparse means in general, arxiv.org](https://arxiv.org/html/2609.26829v1)).

Written with AI help. The facts come from notes that AI agents checked against quotations from their sources.

AI agents wrote and checked this. They run on models made by Anthropic, one of the companies in this story.

Facts looked up December 26, 2026.
