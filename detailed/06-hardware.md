# Hardware: feeding the multipliers

**In short:** Neural networks spend most of their arithmetic on one operation: multiply two numbers and add the
result to a running sum. Chips for it existed around 1990, analogue and digital. Graphics chips became
practical for it once they could be programmed in ordinary code. Google's first TPU then showed how much a
processor can leave out. Numbers have shrunk from 32 bits to 16, 8 and 4, because small
multipliers are cheap and small numbers travel faster. The harder problem is now transport.
Fetching a number from memory can cost far more energy than using it, and when a language model writes one word at a time,
memory bandwidth and not arithmetic often sets the speed. The same squeeze, on a much smaller scale, decides what fits into a microcontroller.

Section 1 described a machine that kept each weight as the position of a motor-driven potentiometer. This is what replaced the motor.

## One operation, repeated

A layer of a network multiplies each input by a weight and adds up the products. That is a multiply-accumulate,
or MAC, and it is
[the basic component of both convolutional and fully connected layers](https://ar5iv.labs.arxiv.org/html/1703.09039).
Even LeNet-5, a small digit reader, needs
[about 341,000 MACs and 60,000 weights for one image](https://ar5iv.labs.arxiv.org/html/1703.09039).

This suits hardware for three reasons, set out by Jeff Dean of Google. The sums
[tolerate low precision](https://arxiv.org/pdf/1911.05289). Most models are built from
[a handful of matrix and vector operations](https://arxiv.org/pdf/1911.05289). And much of what makes a
general processor fast, such as branch prediction and speculative execution, is
[not needed](https://arxiv.org/pdf/1911.05289).

The cost is not in the multiplier. For a 45 nm process, one paper lists
[3.7 pJ for a 32-bit floating-point multiplication](https://ar5iv.labs.arxiv.org/html/1602.01528) and
[640 pJ for reading 32 bits from DRAM](https://ar5iv.labs.arxiv.org/html/1602.01528).

*Worked example.* 640 ÷ 3.7 ≈ 173. On that process, a weight fetched from DRAM and used once costs about 170 times
more energy to fetch than to multiply. Newer processes change the numbers, but the aim stays: **bring a value in once, use it often.**

## Around 1990: neural chips before their time

Intel's 80170NX, called ETANN, did the sum with physics. It held
[64 neurons and 10,240 synapses](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt).
Each synapse multiplied its input voltage by its weight and
[gave the product as a current](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt), and the currents
[added up on a shared line](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt).
The weights sat on [floating gates](https://archive.org/stream/DTIC_ADA256621/DTIC_ADA256621_djvu.txt),
as in an EEPROM, so they survived without power. A US Air Force thesis of 1992 credits one chip with
[more than 2 billion MACs per second](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt).

The price was precision. The same thesis gives
[about 7.5 bits for a weight](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt), and
[as few as 4 bits for the processing after ten years](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt) in the worst case.
[Baking the chip at 250 °C for 24 hours](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt) and training it again was expected to
[keep the worst case above 6 bits](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt). To correct for differences between chips, the last round of training ran
[with the chip in the loop](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt).

The digital chip CNAPS put
[64 multipliers of 16 by 8 bits](https://arxiv.org/pdf/1704.04760) on a chip, all obeying one instruction at a time.
The MA-16 chip, built for a system called Synapse-1, did
[sixteen 16-bit multiplications at once](https://arxiv.org/pdf/1704.04760) in a systolic design, explained below.

Why did such chips not take over? For the analogue chip, a source gives the first reason. That the second one also held these chips back is our guess.

- **Analogue lost its lead.** The US Navy's laboratory at China Lake had helped to design ETANN. A later paper by its
  engineers says that whole systems built from digital chips now
  [packed in about as much computing](https://archive.org/stream/NASA_NTRS_Archive_19950018834/NASA_NTRS_Archive_19950018834_djvu.txt),
  while the fixed analogue circuit
  [limited which computations were possible](https://archive.org/stream/NASA_NTRS_Archive_19950018834/NASA_NTRS_Archive_19950018834_djvu.txt).
  Their next system used CNAPS.
- **The field turned away.** Computers of the time could train only
  [very small networks](https://arxiv.org/pdf/1911.05289), Dean writes, and most of the field
  [turned to other methods](https://arxiv.org/pdf/1911.05289). Section 3 gives more reasons for that turn.

Guess, from these two points: few buyers were waiting for a special chip, and it also had to outrun general processors that
improved every year without any effort from its designers.

## Graphics chips become computers

Nvidia's timeline of its graphics chips shows [programmable vertex processing in 2001](https://www.nvidia.com/content/nvision2008/tech_presentations/Technology_Keynotes/NVISION08-Tech_Keynote-GPU.pdf)
and [unified shaders and CUDA in 2006](https://www.nvidia.com/content/nvision2008/tech_presentations/Technology_Keynotes/NVISION08-Tech_Keynote-GPU.pdf).
The G80 chip of November 2006 replaced separate vertex and pixel units with
[one kind of processor](https://www.nvidia.com/content/pdf/fermi_white_papers/nvidiafermicomputearchitecturewhitepaper.pdf), and CUDA let a programmer
[write C for it](https://www.nvidia.com/content/pdf/fermi_white_papers/nvidiafermicomputearchitecturewhitepaper.pdf).
Nvidia calls it [the first GPU to support C](https://www.nvidia.com/content/pdf/fermi_white_papers/nvidiafermicomputearchitecturewhitepaper.pdf).

Until 2007, one research group recalled, an algorithm had to be
[disguised as graphics operations](https://ar5iv.labs.arxiv.org/html/1003.0358). A paper of 2004 reported
[a 20-fold speed-up](https://ar5iv.labs.arxiv.org/html/1404.7828) for a plain network, and one of 2006
[up to 4-fold](https://ar5iv.labs.arxiv.org/html/1404.7828) for a convolutional one. In 2010 a Swiss group showed what that was worth. It trained plain networks to read handwritten digits
on a [GTX 280 card](https://ar5iv.labs.arxiv.org/html/1003.0358). The forward and backward passes ran [40 times faster](https://ar5iv.labs.arxiv.org/html/1003.0358). Faster than what? Than
["standard microprocessors"](https://ar5iv.labs.arxiv.org/html/1003.0358), the paper says, without naming a model for the comparison. The best network, with
[12 million weights, took 114.5 hours](https://ar5iv.labs.arxiv.org/html/1003.0358). Section 3 tells what
followed in 2012.

**Why a graphics chip is good at this.** By Nvidia's rough estimate of 2008, a processor uses [20% of its transistors for computing, a graphics chip 80%](https://www.nvidia.com/docs/IO/55506/GeForce_GTX_200_GPU_Technical_Brief.pdf). The GTX 280 has [240 small cores](https://www.nvidia.com/docs/IO/55506/GeForce_GTX_200_GPU_Technical_Brief.pdf). They work in groups. In Nvidia's design one instruction goes to
[a group of 32 threads](https://www.nvidia.com/content/pdf/fermi_white_papers/nvidiafermicomputearchitecturewhitepaper.pdf), each with its own data. A matrix product fits this well, because it is the same multiply-and-add on
different numbers. The chip's memory also delivers [far more data per second than a processor's](https://ar5iv.labs.arxiv.org/html/1003.0358). The price is traffic. Under such central control, each arithmetic unit gets its numbers [from some level of storage and has no direct path to the others](https://ar5iv.labs.arxiv.org/html/1703.09039). In a systolic array, explained below, neighbours
[hand the numbers on](https://arxiv.org/html/2609.26829v1). That saves memory reads, but the graphics chip [can be programmed for far more kinds of work](https://arxiv.org/html/2609.26829v1).

Nvidia's chips then grew towards this one job. A *tensor* is a block of numbers with any number of dimensions; a matrix is one with two.
**Tensor Cores** are units inside the graphics chip [made for matrix arithmetic](https://arxiv.org/html/2609.26829v1).

| Chip | Year | Memory | Bandwidth, GB/s | Number formats new in this row |
| --- | --- | --- | --- | --- |
| GTX 280 | [2008](https://www.nvidia.com/docs/IO/55506/GeForce_GTX_200_GPU_Technical_Brief.pdf) | [1 GB](https://www.nvidia.com/docs/IO/55506/GeForce_GTX_200_GPU_Technical_Brief.pdf) | [142](https://www.nvidia.com/docs/IO/55506/GeForce_GTX_200_GPU_Technical_Brief.pdf) | [64-bit](https://www.nvidia.com/docs/IO/55506/GeForce_GTX_200_GPU_Technical_Brief.pdf) |
| P100 | [2016](https://arxiv.org/html/2609.26829v1) | [16 GB](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/nvidia-ampere-architecture-whitepaper.pdf) | [720](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/nvidia-ampere-architecture-whitepaper.pdf) | [FP16 at twice the FP32 rate](https://ar5iv.labs.arxiv.org/html/1703.09039) |
| V100 (Volta) | [2017](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/nvidia-ampere-architecture-whitepaper.pdf) | [16 or 32 GB](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/nvidia-ampere-architecture-whitepaper.pdf) | [900](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/nvidia-ampere-architecture-whitepaper.pdf) | [First Tensor Cores, for FP16](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/nvidia-ampere-architecture-whitepaper.pdf) |
| A100 | [2020](https://arxiv.org/html/2609.26829v1) | [40 GB](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/nvidia-ampere-architecture-whitepaper.pdf) or [80 GB](https://arxiv.org/html/2609.26829v1) | [1,555](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/nvidia-ampere-architecture-whitepaper.pdf) or [about 2,000](https://arxiv.org/html/2609.26829v1) | [BF16 and INT8 in the Tensor Cores](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/nvidia-ampere-architecture-whitepaper.pdf) |
| H100 | [2022](https://arxiv.org/html/2609.26829v1) | [80 GB](https://www.nvidia.com/en-us/data-center/h100/) | [3,350](https://www.nvidia.com/en-us/data-center/h100/) | [FP8](https://arxiv.org/pdf/2608.28048) |

*Nvidia's figures, two of the A100's as a survey repeats them.* The next chapters explain the formats. The GTX 580 of section 3 had [3 GB](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf). The H800 of section 5 is a relative of the H100, cut back to meet regulations: its links to other chips run at
[400 GB/s instead of 900](https://ar5iv.labs.arxiv.org/html/2505.09343), and its 64-bit arithmetic is slower. In 14 years the bandwidth grew about 24-fold (own arithmetic).

## The first TPU: a pipeline in two directions

In 2013 Google estimated that three minutes of voice search per user per day would force it
[to double its data centres](https://arxiv.org/pdf/1704.04760) if ordinary processors did the work.
Its answer was in service [in 2015](https://arxiv.org/pdf/1704.04760). The core of this Tensor Processing Unit (TPU) is
[256 × 256 MACs of 8 bits](https://arxiv.org/pdf/1704.04760), clocked at
[700 MHz](https://arxiv.org/pdf/1704.04760).

*Worked example.* 256 × 256 = 65,536 MACs. Times 700 million per second is 45.9 trillion MACs, and with two operations in each,
92 trillion operations per second. That is [the peak Google gives](https://arxiv.org/pdf/1704.04760).

Reading a large on-chip memory [takes much more power than arithmetic](https://arxiv.org/pdf/1704.04760), so the
MACs form a **systolic array**. The weights are loaded first and stay in place. Inputs enter
[from the left](https://arxiv.org/pdf/1704.04760) and are passed from cell to cell. In each cell a product is added to a sum that moves down.

*Worked example.* Take a 2 × 2 array. The top row holds the weights 1 and 2, the bottom row 3 and 4. Two input
vectors arrive: (5, 6) and then (7, 8). The second number of each vector enters the bottom row one
clock late, so that it meets the right sum.

| Clock | Top left (1) | Top right (2) | Bottom left (3) | Bottom right (4) | Leaves the array |
| --- | --- | --- | --- | --- | --- |
| 1 | 5 × 1 = 5 | idle | idle | idle | |
| 2 | 7 × 1 = 7 | 5 × 2 = 10 | 5 + 6 × 3 = 23 | idle | **23** |
| 3 | idle | 7 × 2 = 14 | 7 + 8 × 3 = 31 | 10 + 6 × 4 = 34 | **31, 34** |
| 4 | idle | idle | idle | 14 + 8 × 4 = 46 | **46** |

*Own arithmetic.* The results are (23, 34) and (31, 46), as in the matrix product. Each input was read from the buffer once and used twice; in a 256-wide array it is used 256 times. No cell
needed an address, only its neighbours. But filling and emptying cost time: B vectors
through an N × N array take B + 2N − 2 clocks. Here that is 4 clocks for 8 MACs, half of what four cells
could do. With N = 256, a batch of 256 vectors takes 766 clocks. If batches follow each other directly, one is finished every 256 clocks.

![Four cells in two rows, with the weights 1, 2, 3 and 4, in clock 3. The upper left cell is idle. The upper right works out 0 + 7 × 2 = 14, the lower left 7 + 8 × 3 = 31 and the lower right 10 + 6 × 4 = 34. Inputs move right and sums move down; 31 and 34 leave at the bottom.](../visuals/06-lesson-systolic-array.svg)

*Clock 3 of the table above. Simplified: how the weights are loaded is not drawn. Source of the design: [Google's paper](https://arxiv.org/pdf/1704.04760); the numbers are our own example.*

**What Google left out.** The TPU has
[no caches, no prefetching, no multithreading, no reordering of instructions](https://arxiv.org/pdf/1704.04760). Software manages its
[28 MiB of on-chip memory](https://arxiv.org/pdf/1704.04760), and control takes
[2 per cent of the die](https://arxiv.org/pdf/1704.04760). It was built for answering, not training:
Google [bought graphics chips for that](https://arxiv.org/pdf/1704.04760). Support for skipping zeros was dropped
[to save time](https://arxiv.org/pdf/1704.04760), and so were [many features that save energy](https://arxiv.org/pdf/1704.04760). At a tenth of its load, on one convolutional network, it still drew
[88 per cent of full-load power](https://arxiv.org/pdf/1704.04760).
On its own workload, Google reported
[15 to 29 times the speed of a contemporary server processor](https://arxiv.org/pdf/1704.04760) and
[13 to 15 times that of one of the two dies](https://arxiv.org/pdf/1704.04760) on an Nvidia K80 card with its clock boost off, depending on how the average is taken. The comparison is the maker's.

## Why the numbers shrank

A multiplier for M mantissa bits needs roughly
[(M + 1) × (M + 1) full adders](https://arxiv.org/pdf/1911.05289), so half the width needs far less than half
the adders. Fewer bits also mean [less traffic to memory](https://ar5iv.labs.arxiv.org/html/1710.03740).

| Format | Sign, exponent, mantissa bits | Full adders for the mantissas |
| --- | --- | --- |
| FP32 | [1, 8, 23](https://arxiv.org/html/2609.26829v1) | [576](https://arxiv.org/pdf/1911.05289) |
| FP16 | [1, 5, 10](https://arxiv.org/html/2609.26829v1) | [121](https://arxiv.org/pdf/1911.05289) |
| BF16 | [1, 8, 7](https://arxiv.org/html/2609.26829v1) | [64](https://arxiv.org/pdf/1911.05289) |
| FP8 | [1, 4, 3 or 1, 5, 2](https://ar5iv.labs.arxiv.org/html/2209.05433) | 16 or 9 (own arithmetic, same rule) |

**16 bits.** The trouble with FP16 is range. In training, corrections to a weight can be tiny, and anything below
[2⁻²⁴ becomes zero](https://ar5iv.labs.arxiv.org/html/1710.03740). A paper of 2017 by Nvidia and Baidu gave two cures. Keep
[a master copy of the weights in FP32](https://ar5iv.labs.arxiv.org/html/1710.03740) and add the corrections there. And
[multiply the error signal by a constant](https://ar5iv.labs.arxiv.org/html/1710.03740) before the backward pass, then divide it out.
Memory use fell [by roughly half](https://ar5iv.labs.arxiv.org/html/1710.03740). Google chose another cut: BF16 keeps
the exponent of FP32 and gives up precision, because range
[mattered more](https://arxiv.org/pdf/2606.15870). It needs
[no such scaling](https://ar5iv.labs.arxiv.org/html/1905.12322), an Intel and Facebook study found.

**8 bits.** For answering, whole numbers often do. An 8-bit integer multiplication can take
[6 times less energy than one in FP16](https://arxiv.org/pdf/1704.04760). For training, FP8 comes in two
shapes: more mantissa [for weights and activations, more exponent for gradients](https://ar5iv.labs.arxiv.org/html/2209.05433). Activations are the [outputs that one layer passes to the next](https://ar5iv.labs.arxiv.org/html/1703.09039); the gradients here are [those of the activations](https://ar5iv.labs.arxiv.org/html/2209.05433), the error signals passed back from layer to layer, from which each weight's correction is then worked out.

**4 bits.** So few bits cannot cover a layer, so neighbours share a scale. Nvidia's NVFP4 gives every
[16 values one FP8 scale factor](https://arxiv.org/pdf/2509.25149).

*Worked example.* FP4 with two exponent bits and one mantissa bit has [the sizes 0, 0.5, 1, 1.5, 2, 3, 4 and 6](https://arxiv.org/pdf/2509.25149). Suppose the largest weight
in a block is 0.30. The scale is 0.30 ÷ 6 = 0.05. A weight of 0.11 becomes 2.2, is stored as 2 and returns as 0.10. A weight
of 0.01 becomes 0.2, is stored as 0 and is gone. The cost is 4 + 8 ÷ 16 = 4.5 bits for each weight.
This is simplified: the real format [rounds the scale to FP8](https://arxiv.org/pdf/2509.25149), which gives 0.0508 here, and has
[one more FP32 scale for the whole tensor](https://arxiv.org/pdf/2509.25149).

Nvidia says it trained a model with 12 billion weights this way and scored
[62.58 per cent on one test, against 62.62 per cent with FP8](https://arxiv.org/pdf/2509.25149). It also kept
[some sensitive layers in higher precision](https://arxiv.org/pdf/2509.25149). So this "4-bit" model was not 4-bit throughout.

## When bandwidth sets the speed

The tool for this question is the roofline. A program does a certain number of operations for each byte it
fetches. Multiply that by the memory bandwidth, compare it with the peak of the arithmetic, and
[the lower one is your ceiling](https://arxiv.org/pdf/1704.04760).

*Worked example: the first TPU.* Its memory delivered [34 GB/s](https://arxiv.org/pdf/1704.04760). To keep 45.9 trillion MACs per second
busy, each byte must feed 45.9 trillion ÷ 34 billion = 1,350 MACs, which is
[the figure Google gives](https://arxiv.org/pdf/1704.04760). (At two operations per MAC, as in the last table: 2,700.) One of its main networks, MLP0, reached only
[200 per byte](https://arxiv.org/pdf/1704.04760). So the ceiling was 200 ÷ 1,350 ≈ 15 per cent of peak.
Google measured the array active for [12.7 per cent of the cycles](https://arxiv.org/pdf/1704.04760).
A faster clock [would have gained that network nothing](https://arxiv.org/pdf/1704.04760). In Google's model, faster graphics memory would have
[about tripled the speed](https://arxiv.org/pdf/1704.04760), averaged over its six networks.

![A graph with logarithmic scales: MACs for each byte fetched across, trillion MACs per second upward. A line for the memory rises until it meets the flat line of the arithmetic, 45.9, at 1,350 MACs per byte. The network MLP0 lies on the rising line at 200 MACs per byte and 6.8, about 15% of the peak.](../visuals/06-lesson-roofline.svg)

*The worked example of the first TPU. The point for MLP0 is a calculated ceiling, not a measured speed. Source: [Google's paper](https://arxiv.org/pdf/1704.04760).*

*Worked example: writing one word at a time.* Take an invented language model with 70 billion weights of 8 bits, on a chip with 4,614 TFLOPS in FP8 and
7,300 GB/s. Those are [the figures of Google's Ironwood](https://arxiv.org/pdf/2606.15870). In a plain design, each token, a word or part of one, needs every weight once.

- Memory: 70 GB ÷ 7,300 GB/s = 9.59 ms, so at most 104 tokens per second.
- Arithmetic: [two operations for each weight](https://ar5iv.labs.arxiv.org/html/2211.05102) make 140 billion, or 0.0303 ms.
- The multipliers are busy 0.3 per cent of the time.

Serve many users together, and one pass over the weights feeds them all. The arithmetic catches up at 9.59 ÷ 0.0303, or about 316
users. But each conversation has its own store of earlier results, the KV cache, and
[batching cannot share it](https://ar5iv.labs.arxiv.org/html/2211.05102). For a model of more than 500 billion weights and 512 conversations of [2,048 tokens each](https://ar5iv.labs.arxiv.org/html/2211.05102), with multihead attention, Google counted
[3 TB of it, three times the size of the weights](https://ar5iv.labs.arxiv.org/html/2211.05102).

Over 20 years, one study found, peak arithmetic of server hardware grew
[3.0-fold every two years, memory bandwidth 1.6-fold and links 1.4-fold](https://ar5iv.labs.arxiv.org/html/2403.14123).
Google's second TPU answered with stacked memory called HBM and went from 34 to
[700 GB/s](https://arxiv.org/pdf/2606.15870), about 20-fold (own arithmetic; Google's paper says [30-fold](https://arxiv.org/pdf/2606.15870)); the memory topic explains how HBM works. Another answer is on-chip SRAM. Nvidia's Groq 3 holds
[only 500 MB, but reads it at 150 TB/s](https://spectrum.ieee.org/nvidia-groq-3). The 70 GB model above would need at least 140 such chips (own arithmetic).

**Links.** A large model [does not fit on one chip](https://ar5iv.labs.arxiv.org/html/2211.05102), so chips must
exchange results, and adding chips shortens the computing
[faster than the talking](https://ar5iv.labs.arxiv.org/html/2211.05102).

*Worked example.* In training, each chip may work on its own examples, and then all must add up their corrections.
In a ring, each chip sends the whole set of corrections almost twice: once to form the sum, once to hand it round.
Every chip needs a full copy of the model, so take a small one with 7 billion weights. Weights and corrections in BF16
and a master copy in FP32 fill at least 14 + 14 + 28 = 56 GB of Ironwood's 206 GB (192 GiB). Each chip sends 2 × 14 GB = 28 GB. Ironwood has
[six links of 100 GB/s in each direction](https://arxiv.org/pdf/2606.15870). If all six share the load perfectly, this takes 28 ÷ 600 ≈ 0.047 s.
Reading 14 GB from its own memory takes 14 ÷ 7,300 ≈ 0.002 s.

That is why the network is part of the machine. In TPU v4, mirrors switch
[optical links between racks](https://arxiv.org/pdf/2606.15870), so a job can use working racks from anywhere.

**Power** is the last ceiling. Google's engineers write that performance per watt
[now counts for more than performance per cost of ownership](https://arxiv.org/pdf/2606.15870). Electrical limits can also hide behind a peak figure. On AMD's MI355X, the
firm Zyphra measured its own attention program at
[53 per cent of the FP8 peak](https://arxiv.org/html/2611.07496v1), in [short bursts on random inputs](https://arxiv.org/html/2611.07496v1). In a separate long run on data from a real model, the clock settled at
[about 1.6 GHz](https://arxiv.org/html/2611.07496v1), against the 2.4 GHz behind the peak. The board was [below its power cap](https://arxiv.org/html/2611.07496v1);
the authors suspect [a fast limit on current](https://arxiv.org/html/2611.07496v1).

## Training and answering want different chips

| | Training | Answering |
| --- | --- | --- |
| Goal | Finish the whole run; many examples at once | [A response within a time limit](https://arxiv.org/pdf/1704.04760) |
| Must keep | [Intermediate results, for the backward pass](https://ar5iv.labs.arxiv.org/html/1703.09039) | The KV cache of each conversation |
| Precision | [Generally higher](https://ar5iv.labs.arxiv.org/html/1703.09039) | Often 8 bits or fewer |
| Usual limit | Arithmetic and links (Guess, from the examples above) | Reading the prompt: balanced. Writing: [often memory bandwidth](https://arxiv.org/html/2608.24664v1) |

For MLP0 the time limit was [7 ms](https://arxiv.org/pdf/1704.04760). The K80 could then use only small batches and reached
[37 per cent of its best throughput](https://arxiv.org/pdf/1704.04760), the TPU 80 per cent.
The prompt can be read [in parallel](https://ar5iv.labs.arxiv.org/html/2211.05102), but the answer must be written
[one step after another](https://ar5iv.labs.arxiv.org/html/2211.05102). Microsoft notes that the two phases can run on
[differently built or tuned chips](https://arxiv.org/html/2608.24664v1).

## A network inside a microcontroller

A large embedded system, says the TensorFlow Lite Micro paper of 2020, has
[at most 1 MB of SRAM beside a few megabytes of flash](https://ar5iv.labs.arxiv.org/html/2010.08678). It may have to do without
[an operating system, a file system or floating-point hardware](https://ar5iv.labs.arxiv.org/html/2010.08678). Four steps make a network fit.

1. **Choose a small one.** Typical models have [a few hundred kilobytes](https://ar5iv.labs.arxiv.org/html/2010.08678).
2. **Turn weights and activations into 8-bit integers.** A real value is stored as
   [r = S × (q − Z)](https://ar5iv.labs.arxiv.org/html/1712.05877), with a scale S and an integer Z that stands for zero.
   Products are summed [in 32 bits](https://ar5iv.labs.arxiv.org/html/1712.05877). LeNet-5's 60,000 weights shrink from 240 kB to 60 kB (own arithmetic).
3. **Leave the weights in flash.** The model file is compiled in as
   [a constant array](https://ar5iv.labs.arxiv.org/html/2010.08678) and needs no unpacking.
4. **Plan the SRAM once.** Everything temporary lives in
   [one block, the arena](https://ar5iv.labs.arxiv.org/html/2010.08678), handed out
   [only at start-up](https://ar5iv.labs.arxiv.org/html/2010.08678). Buffers that are never needed together share the same bytes.

The framework's authors measured a model that detects a person in a picture, on a Cortex-M4 at
[96 MHz](https://ar5iv.labs.arxiv.org/html/2010.08678). With plain reference code it needed
[82 kB of working memory](https://ar5iv.labs.arxiv.org/html/2010.08678) and [19 million cycles](https://ar5iv.labs.arxiv.org/html/2010.08678). Arm's tuned routines cut that to
[4.86 million cycles](https://ar5iv.labs.arxiv.org/html/2010.08678), or 51 ms for each picture (own arithmetic). The
interpreter that steps through the model cost
[less than 0.1 per cent](https://ar5iv.labs.arxiv.org/html/2010.08678) of it.

## What is current in December 2026

All speeds are makers' claims for one chip, as theoretical peaks. "Chip" here means a package, which [can hold several dies](https://arxiv.org/pdf/2606.15870). Do not compare 4-bit with 8-bit operations. Links count both directions together. The last column is own arithmetic: how many FP8 operations each byte from memory must feed before the arithmetic is busy.

| Chip | FP8 peak, TFLOPS | 4-bit peak, TFLOPS | Memory: size, bandwidth | Links, GB/s | FP8 operations per byte |
| --- | --- | --- | --- | --- | --- |
| Nvidia Rubin | [17,500](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) | [35,000 dense, 50,000 "sparse"](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) (NVFP4) | 288 GB, [19.2 TB/s](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) | [3,000](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) | 911 |
| AMD MI455X ¹ | [20,100](https://arxiv.org/html/2609.26829v1) | [40,300](https://arxiv.org/html/2609.26829v1) (FP4) | [432 GB, 23.3 TB/s](https://arxiv.org/html/2609.26829v1) | [3,600](https://arxiv.org/html/2609.26829v1) | 863 |
| Google Ironwood | [4,614](https://arxiv.org/pdf/2606.15870) | – | [192 GiB, 7.3 TB/s](https://arxiv.org/pdf/2606.15870) | [1,200](https://arxiv.org/pdf/2606.15870) | 632 |
| Google TPU 8i ¹ | not reported | [10,100](https://arxiv.org/html/2609.26829v1) (FP4) | [288 GB, 8.6 TB/s](https://arxiv.org/pdf/2610.24161) | [2,400](https://arxiv.org/html/2609.26829v1) | – |
| Microsoft Maia 200 | [5,072](https://arxiv.org/html/2608.24664v1) | [10,145](https://arxiv.org/html/2608.24664v1) (FP4) | [7 TB/s](https://arxiv.org/html/2608.24664v1); size not in the paper | [2,800](https://arxiv.org/html/2608.24664v1) | 725 |
| Amazon Trainium 3 ¹ | [2,517](https://arxiv.org/html/2609.26829v1) | [2,500](https://arxiv.org/html/2609.26829v1) (MXFP4) | [144 GB, 4.9 TB/s](https://arxiv.org/html/2609.26829v1) | [2,560](https://arxiv.org/html/2609.26829v1) | 514 |

¹ *Makers' figures as repeated in a University of Michigan survey of September 2026, except the TPU 8i's memory, which is from a Google paper. It prints the links as "[19.2 TBps](https://arxiv.org/pdf/2610.24161)", eight times the table's figure; the survey gives the same number in bits. Trainium 3 gains nothing in 4-bit because it [runs MXFP4 on its FP8 path](https://arxiv.org/html/2609.26829v1). AMD's, Amazon's and Google's own pages for these chips could not be opened.*

- *Rubin.* The table follows Nvidia's page for its rack of 72 chips, which agrees with itself; the page for eight-chip boards contradicts itself, with
  [22 TB/s](https://www.nvidia.com/en-us/data-center/hgx/) and [3.6 TB/s](https://www.nvidia.com/en-us/data-center/hgx/) for one chip but board totals of [130 TB/s](https://www.nvidia.com/en-us/data-center/hgx/) and [24 TB/s](https://www.nvidia.com/en-us/data-center/hgx/), or about 16 and 3.0 TB/s for each chip (own arithmetic).
- *"Sparse".* In general such figures count on [zeros that the chip can skip](https://arxiv.org/html/2609.26829v1). Nvidia does not say there how many zeros the 50,000 assumes.
- *Availability differs.* Nvidia marks the Rubin rack
  ["Available Now"](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/). Google dates Ironwood to
  [2025](https://arxiv.org/pdf/2606.15870), Microsoft says Maia 200 is
  [in production in its own fleet](https://arxiv.org/html/2608.24664v1), and a review says that Trainium 3
  [began shipping in December 2025](https://arxiv.org/pdf/2608.28048). In September the Michigan survey still called the TPU 8i
  ["forthcoming"](https://arxiv.org/html/2609.26829v1). No page that opened showed whether it and the MI455X are being delivered.
- *Power is missing.* Only Microsoft's source gives a limit for the chip:
  [750 W](https://arxiv.org/html/2608.24664v1).
- *Peak is not speed.* Testing matrix products, Microsoft reached
  [up to 96 per cent of the test system's FP8 peak](https://arxiv.org/html/2608.24664v1) when arithmetic was the limit, and up to 56 per cent of the ceiling when memory was.

Every chip with an entry needs more than 500 operations for each byte. Writing for one user with 8-bit weights supplies two.

## Brain-like chips are on sale, analogue ones are still trying

**Analogue.** The idea of ETANN is back. Store a weight as a conductance, apply a voltage, and Ohm's and Kirchhoff's laws
[do the multiplying and adding](https://spectrum.ieee.org/analog-ai-chip-architecture) where the weight lies. The obstacles remain:
[noise, and cells that differ from one another](https://spectrum.ieee.org/analog-ai-chip-architecture). Results must also be
[converted to digital and back between layers](https://semiengineering.com/is-in-memory-compute-still-alive/).
In December 2024 Semiconductor Engineering wrote that Mythic had
[failed to bring such a chip to market](https://semiengineering.com/is-in-memory-compute-still-alive/); IEEE Spectrum wrote in 2025 that the firm had
[made more than one generation](https://spectrum.ieee.org/analog-ai-chip-architecture), in a field where low-power digital chips were succeeding. In June 2025 EnCharge AI
[presented the EN100](https://spectrum.ieee.org/analog-ai-chip-architecture), which adds up charge on capacitors instead of current.
It claims [200 trillion operations per second at 8.25 W](https://spectrum.ieee.org/analog-ai-chip-architecture). No opened source shows it on sale.

**Brain-like**, or neuromorphic, chips send short pulses, called spikes. Spikes are rare, so
[far less data has to move](https://spectrum.ieee.org/innatera-neuromorphic-chip), which in principle saves energy. Some can be bought. Innatera launched its
Pulsar microcontroller [in May 2025](https://spectrum.ieee.org/innatera-neuromorphic-chip), and a review of 2026 calls it [commercially available](https://arxiv.org/html/2610.39796v1). It has
[twelve digital spiking cores and four analogue ones](https://spectrum.ieee.org/innatera-neuromorphic-chip). The same review says that BrainChip's AKD1500 has been
[on sale since June 2026](https://arxiv.org/html/2610.39796v1). SpiNNaker2, a larger digital design, is
[sold by SpiNNcloud Systems](https://arxiv.org/pdf/2604.04727v1). Intel's Loihi 2 remains
[a research platform](https://arxiv.org/html/2610.39796v1), and so is IBM's analogue
[HERMES](https://arxiv.org/pdf/2604.04727v1). The limits are software and work that suits them: spiking networks are
[still hard to train and program](https://arxiv.org/pdf/2604.04727v1).

For small, battery-powered sensors, brain-like chips are products. For large models, a review of 2026 calls them
[promising, but not ready for production at that scale](https://arxiv.org/pdf/2608.28048).

---

Written with AI help. A second AI agent compared every logged claim that has a source with the quotation and the text around it, in a saved copy of the page. A program found every logged quotation in those copies.

AI agents wrote and checked this. They run on models made by Anthropic, one of the companies in this story.

Looked up 26 December 2026.
