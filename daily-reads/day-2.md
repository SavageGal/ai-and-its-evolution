# The life of a weight

A weight is one number. An input arrives, it is multiplied by the weight, and the product joins a running sum. That is
all a weight ever does. A small network that reads handwritten digits, LeNet-5, needs [about 60,000 of
them](https://ar5iv.labs.arxiv.org/html/1703.09039), and [about 341,000 multiplications, each with an
addition](https://ar5iv.labs.arxiv.org/html/1703.09039), for a single image.

The number has no opinion about where it lives. It can be the angle of a shaft, a charge, or a pattern of bits. For an
engineer, though, the home is most of the story. This read follows the weight from one home to the next, from a machine
whose manual is dated 1960 to the chips of December 2026, and asks the same three questions at each door. What holds the
number? What can change it? And what does it cost to bring it to the place where it is used?

Much is left out. The full sections have the rest: [first ideas](../detailed/01-first-ideas.md), [learning from
data](../detailed/03-learning-from-data.md) and [hardware](../detailed/06-hardware.md).

## Before there was a place to keep it

In 1943 Warren McCulloch and Walter Pitts described a net of simplified nerve cells. Each cell is on or off, and it
switches on when [enough of its inputs are on
together](https://archive.org/stream/a-logical-calculus-of-ideas-immanent-in-nervous-activity/A%20Logical%20Calculus%20of%20Ideas%20Immanent%20in%20Nervous%20Activity_djvu.txt).
A hardware engineer would call it clocked threshold logic. It can compute a good deal, but one of the paper's
assumptions is that [the wiring stays as it
is](https://archive.org/stream/a-logical-calculus-of-ideas-immanent-in-nervous-activity/A%20Logical%20Calculus%20of%20Ideas%20Immanent%20in%20Nervous%20Activity_djvu.txt).

The two authors knew that learning seems to call for [some lasting change in the
net](https://archive.org/stream/a-logical-calculus-of-ideas-immanent-in-nervous-activity/A%20Logical%20Calculus%20of%20Ideas%20Immanent%20in%20Nervous%20Activity_djvu.txt).
Their way around it was a proof. A connection that changes can be replaced, on paper, by [a loop in a net that does
not](https://archive.org/stream/a-logical-calculus-of-ideas-immanent-in-nervous-activity/A%20Logical%20Calculus%20of%20Ideas%20Immanent%20in%20Nervous%20Activity_djvu.txt).
The loop remembers by sending a pulse round and round. The authors added that this was [a formal match, not an
explanation of real
learning](https://archive.org/stream/a-logical-calculus-of-ideas-immanent-in-nervous-activity/A%20Logical%20Calculus%20of%20Ideas%20Immanent%20in%20Nervous%20Activity_djvu.txt).

Frank Rosenblatt, whose perceptron is the next machine in this story, later put his finger on the weak spot. Under those
assumptions the memory is gone [as soon as all activity
stops](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). In today's words, the net had circulating
bits and no non-volatile storage. Nor did it have a rule for correcting itself. A weight needs both: somewhere to stay,
and a reason to move.

## A shaft that remembers

Rosenblatt's machine, the Mark I perceptron, had both. Its operators' manual [is dated
1960](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). It looked at a pattern with [400
photocells](https://patents.google.com/patent/US3287649A/en), and passed the signals through fixed wiring to [512
units](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) that each either fired or stayed silent.
Behind those units sat the weights. Every signal from a unit that fired was multiplied by its weight, the products were
added, and the answer was [the sign of the sum](https://patents.google.com/patent/US3287649A/en). The machine had [eight
such outputs](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).

The rule for changing a weight fits in three lines. If the answer is right, [leave everything
alone](https://patents.google.com/patent/US3287649A/en). If the sum came out too low, [raise the weight of every unit
that fired, by one fixed step](https://patents.google.com/patent/US3287649A/en). If it came out too high, [take one step
off each of them](https://patents.google.com/patent/US3287649A/en).

Follow one weight through a small invented example, with a step of 1. It starts at 0. A pattern that should give plus
gives a sum of 0, which counts as a mistake, so the weight goes up to 1. The next pattern should give minus and gives
plus: back to 0. The third pattern does not switch on this weight's unit, so nothing happens to it. Later the second
pattern comes round again, is still wrong, and pushes the weight down to −1. After that every answer is right, and it
stays there. Nobody chose −1. It is what was left after one step up and two steps down.

That is the general case. A weight under this rule is [the running total of the corrections it has
received](https://patents.google.com/patent/US3287649A/en). The part that holds it must therefore add and subtract small
equal steps, keep the result, and let itself be read without losing it. Engineers call such a part an integrator. The
Mark I used [potentiometers turned by motors](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). Each
correction moved a shaft a little.

![Two views of one weight. From the side, a motor turns a shaft that enters a flat potentiometer. From the front, a pink wiper points at a ring-shaped track, and a dashed line shows where it stood one step earlier.](../visuals/01-lesson-motor-weight.svg)

*Look at the angle between the dashed line and the pink wiper: that is one correction. The drawing is simplified, and
the size of the step is exaggerated. Sources: [Rosenblatt's report of
1961](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) for the motors and potentiometers, and [his
patent](https://patents.google.com/patent/US3287649A/en) for the equal steps.*

A guess, from how such parts behave: the weight is where the wiper stands, since that decides how much of the signal
gets through, and the wiper does not move when the power goes off. If so, this was a non-volatile analog memory that sat
exactly where the multiplication took place. Keep that arrangement in mind. Much of the rest of the story is about
losing it and wanting it back.

## What a knob cannot do

This first home came with two troubles. One was the number of weights, the other their range.

Rosenblatt named the first one himself. For very large systems, he wrote, motor-driven potentiometers were among the
["intolerable solutions"](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). He hoped for [an
integrator cheap enough for mass production](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt), and
looked to [microelectronics](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) for it. By 1961 two
groups had developed [magnetic integrators](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) for
perceptrons that change all their active weights by the same amount. He regarded those as [something that might bridge
the gap](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).

The second trouble came out of a proof. In a report of 1967 Marvin Minsky and Seymour Papert studied what such a machine
needs for certain questions. One is parity: does a picture have an odd number of dark points? If the units are plain AND
gates, the weights [grow exponentially](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt) with the
number of points a gate covers. Work it out for 20 points, and in one solution that does the job the largest weight is
524,288 times the smallest, not counting the one gate that is always on. A guess: no potentiometer can be set that
finely. For certain questions, the two authors said, [no simple analog store could hold the
range](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt) once a picture has more than about 20 points.

So a weight is not only a value. It has a resolution, and the resolution has to come from the thing that holds it. That
question will return.

## The weight gets its own share of the blame

The motor rule works for one layer of weights. Put a second layer in front of it, and the rule has nothing to say to
those weights. The training data say what the final answer should be. They do not say what a unit in the middle should
have done.

The answer that became widely known in 1986 is backpropagation, and it was not invented then. Seppo Linnainmaa published
[the efficient general method in 1970](https://ar5iv.labs.arxiv.org/html/1404.7828), without mentioning neural networks,
according to a survey by Jürgen Schmidhuber. A report of 1985 by David Rumelhart, Geoffrey Hinton and Ronald Williams
describes it for networks. The error at the output is sent backward through the same connections, and each unit in the
middle receives [a signal made up from the units it
feeds](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt). How far a weight moves is proportional to a
product of two numbers: [the error signal of the unit it feeds, and the activity of the unit it comes
from](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt).

Compare that with the shaft. Under the motor rule a correction was always the same size, up or down. Now each weight
gets a correction of its own, and it can be very small. Take the smallest possible chain: one input, one middle unit,
one output, both weights at 0.5, the input and the wanted answer both 1, and [an S-shaped
curve](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt) in each unit. After one round of training with
a rate of 0.5, the weight near the output has gone from 0.5 to 0.532. The one farther back has gone from 0.5 to 0.506.
The signal lost a factor of eight to nine on its way through one layer.

There is a second price. To work out the corrections, the values from the forward pass have to be kept, and the room
they take [can rise with the number of operations](https://ar5iv.labs.arxiv.org/html/1502.05767). A weight in training
does not travel alone. It brings its correction, and the records needed to calculate it.

## One weight, many jobs

There is also a way to need fewer weights: use each one more than once.

In 1989 Yann LeCun and colleagues at AT&T Bell Laboratories trained and tested a network with [9,298 handwritten
digits](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf) from the mail in
Buffalo, New York. Their main idea was to leave the network less freedom, and the reason lies in the pictures. A stroke
can matter in any corner, so a small detector [slides over the whole
image](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf) and keeps its weights
as it goes. Engineers know the operation as a filter.

The saving is large. The first layer has [four maps of 24 by 24
units](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf), and all the units in
a map use [the same 26
weights](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf). That makes 104
weights. If each of those 2,304 units had its own connection to every one of the 784 points of the image, and its own
offset, the layer would need 1,808,640. The whole network made [98,442 connections out of 2,578 free
numbers](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf). On average, each
number did about 38 jobs for one digit.

The trained network ran on [a signal processor rated at 12.5 million multiply-and-add steps a
second](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf). If those steps were
the only limit, it could have read about 127 digits a second. The team measured [more than
30](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf).

## A charge on a gate

Around 1990 the weight moved into silicon in a way that resembles the potentiometer more than it resembles a computer.
Intel's 80170NX, known as ETANN, had [10,240
synapses](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt), cells that each multiply an input by one
weight. Each weight was held on [a floating gate](https://archive.org/stream/DTIC_ADA256621/DTIC_ADA256621_djvu.txt), an
electrode with no wire attached, where a charge can stay. An EEPROM keeps its bits in the same way, and like those bits
the weights survived without power.

The multiplication was done with physics. A synapse took a voltage as its input and [delivered the product as a
current](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt). The currents of many synapses ran into one
line, where [they added up](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt). No weight was fetched,
because each sat in the circuit that used it. One chip could do [more than 2 billion multiply-and-add steps a
second](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt), according to a US Air Force thesis of 1992.

![Three boxes, one above the other, each marked "times weight". A voltage enters each box from the left. A current leaves each on the right and joins one vertical line, which grows thicker and ends in an arrow marked "sum".](../visuals/06-lesson-synapses.svg)

*Watch the line on the right get thicker: the adding is done by the wire. The drawing is simplified and shows 3 of the
10,240 synapses. Source: [the Air Force thesis of
1992](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt).*

Then the old question of resolution came back. The thesis puts a weight at [about 7.5
bits](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt). It also looks ahead: after ten years, in the
worst case, the processing might be good for [as few as 4
bits](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt). There was a remedy. [Bake the chip at 250 °C
for 24 hours](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt), train it again, and the worst case was
expected to [stay above 6 bits](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt). Chips also differed
from one another, so the last round of training was done [with the actual chip in the
loop](https://archive.org/stream/DTIC_ADA259077/DTIC_ADA259077_djvu.txt). The weights were then fitted to one particular
piece of silicon.

Why did it not take over? Part of the answer comes from a laboratory that had helped to design it, the US Navy's at
China Lake. Its engineers later wrote that complete systems made of digital chips now [offered about as much computing
in the same space](https://archive.org/stream/NASA_NTRS_Archive_19950018834/NASA_NTRS_Archive_19950018834_djvu.txt), and
that the fixed analog circuit had [restricted what could be
computed](https://archive.org/stream/NASA_NTRS_Archive_19950018834/NASA_NTRS_Archive_19950018834_djvu.txt). Their next
system used a digital chip.

## Two cards, because one was full

For a digital weight the question of the home becomes a question of address: which memory, how large, how far away?

Graphics cards entered the story as a place to train. In 2010 a Swiss group taught a plain network to read digits on one
such card. The best network had [12 million weights and took 114.5 hours](https://ar5iv.labs.arxiv.org/html/1003.0358).
Two years later came AlexNet, which won a contest in naming what is in a picture. It had [60 million
parameters](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf), a
word that covers the weights and the offsets, and it was trained on [two Nvidia GTX 580 cards for five to six
days](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf).

Why two? Each card had [3 GB of memory, and that set the limit on the size of the
network](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf). The
authors therefore cut the network in half and gave each card one part. The halves [exchanged data only at certain
layers](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf). Here the
home shaped the thing that lived in it. Whether two units were connected depended, in part, on which card they were on.

The cards got roomier. The GTX 280 of 2008 had [1
GB](https://www.nvidia.com/docs/IO/55506/GeForce_GTX_200_GPU_Technical_Brief.pdf), read at [142 GB a
second](https://www.nvidia.com/docs/IO/55506/GeForce_GTX_200_GPU_Technical_Brief.pdf). By Nvidia's figures the H100 of
[2022](https://arxiv.org/html/2609.26829v1) has [80 GB](https://www.nvidia.com/en-us/data-center/h100/), read at [3,350
GB a second](https://www.nvidia.com/en-us/data-center/h100/). In those 14 years the reading speed grew about 24-fold.

## The trip costs more than the work

One comparison explains why so much effort goes into moving weights less. A paper that lists energies for a chip process
of 45 nanometers gives [3.7 picojoules for multiplying two 32-bit floating-point
numbers](https://ar5iv.labs.arxiv.org/html/1602.01528), and [640 picojoules for reading 32 bits from
DRAM](https://ar5iv.labs.arxiv.org/html/1602.01528), the large memory outside the processor. A weight that is fetched,
used once and dropped costs about 170 times more to fetch than to multiply. Newer processes change the figures. The aim
stays: bring the number in once, and use it often.

Google's first Tensor Processing Unit, or TPU, in service [since 2015](https://arxiv.org/pdf/1704.04760), applies the
same aim inside the chip, where reading a large memory also [takes much more power than
arithmetic](https://arxiv.org/pdf/1704.04760). At its center is a grid of [256 by 256 multipliers for 8-bit
numbers](https://arxiv.org/pdf/1704.04760). The weights are loaded into the grid first, and there they stay. The inputs
do the traveling. They enter [from the left](https://arxiv.org/pdf/1704.04760) and are handed from cell to cell, while
the sums move down. In a grid this wide, each input is read from the on-chip memory once and used 256 times. No cell
needs an address. The design is called a systolic array.

For a while, then, the weight again sits still beside its multiplier, much as it did in ETANN. The difference is that
this home is rented. The weights have to be brought in first, and the memory of this TPU delivered [34 GB a
second](https://arxiv.org/pdf/1704.04760).

Google measured what that meant. To keep the whole grid busy, every byte that comes in has to feed [about 1,350
multiplications](https://arxiv.org/pdf/1704.04760). One of the company's main networks managed
[200](https://arxiv.org/pdf/1704.04760). Divide, and the ceiling is about 15 percent of the peak. The grid was found to
be active for [12.7 percent of the cycles](https://arxiv.org/pdf/1704.04760). A faster clock, the engineers wrote,
[would have brought that network nothing](https://arxiv.org/pdf/1704.04760).

## Thinner numbers

If the road is narrow, make the load smaller. The numbers in these machines have shrunk from 32 bits to 16, to 8, and in
some cases to 4. A smaller number saves twice. There is [less traffic to
memory](https://ar5iv.labs.arxiv.org/html/1710.03740), and the multiplier shrinks faster than the number does. Count the
adders it takes to multiply the digits of two numbers, leaving out their signs and exponents. The usual 32-bit format
needs [576](https://arxiv.org/pdf/1911.05289), and the 16-bit format called FP16 needs
[121](https://arxiv.org/pdf/1911.05289).

What gets lost? In training, the answer is the correction. As the small chain above showed, corrections can be slight,
and in FP16 anything below [2⁻²⁴ turns into zero](https://ar5iv.labs.arxiv.org/html/1710.03740). That limit is about 60
billionths. A paper by Nvidia and Baidu in 2017 gave a remedy that a bookkeeper would like. Calculate with the short
weight, but [keep a master copy in 32 bits](https://ar5iv.labs.arxiv.org/html/1710.03740) and enter the corrections
there. The same paper also [scales the error signal up](https://ar5iv.labs.arxiv.org/html/1710.03740) before it goes
back through the layers, and down again afterward.

So one weight now has several bodies. With 16 bits for the working copy, 16 for the correction and 32 for the master,
one weight takes at least eight bytes in training. For answering, one byte is often enough.

Four bits are harder. One such format offers only [eight sizes: 0, 0.5, 1, 1.5, 2, 3, 4 and 6](https://arxiv.org/pdf/2509.25149), each with a sign. Nvidia's
NVFP4 lets [16 neighbors share one scale factor](https://arxiv.org/pdf/2509.25149). Try it, slightly simplified. The
largest weight in the group is 0.30, so the scale is 0.30 divided by 6, or 0.05. A weight of 0.11 is 2.2 on that scale,
is stored as 2, and comes back as 0.10. A weight of 0.01 is 0.2 on that scale. It is stored as 0, and it is gone.

Does the network notice? Nvidia says that it trained a model of 12 billion weights this way and scored [62.58 percent on
one test, against 62.62 percent with 8 bits](https://arxiv.org/pdf/2509.25149). It also says that [some sensitive layers
were kept in higher precision](https://arxiv.org/pdf/2509.25149). The result is the maker's own, and the model was not
4-bit from end to end.

## Seventy billion weights for one word

Now give the weight its hardest day. Invent a language model with 70 billion weights of 8 bits each, and put it on
Google's Ironwood, a TPU from [2025](https://arxiv.org/pdf/2606.15870). By [Google's
figures](https://arxiv.org/pdf/2606.15870) the chip can do 4,614 trillion 8-bit operations a second, and read its memory
at 7,300 GB a second. In a plain design, the model needs every weight once for each token it writes. A token is a word
or a part of one.

All 70 GB must therefore cross from memory to arithmetic for one token. That takes 9.59 milliseconds. The arithmetic
itself, [two operations for each weight](https://ar5iv.labs.arxiv.org/html/2211.05102), takes 0.03 milliseconds. The
multipliers work 0.3 percent of the time. For the rest of it they wait.

Several ways out exist, and each treats the weight differently. One is a faster road. Google's second TPU went to a
stacked memory called HBM, and from 34 to [700 GB a second](https://arxiv.org/pdf/2606.15870). Another is to live
closer. Nvidia's Groq 3 keeps its data in SRAM, a fast memory on the chip itself, and reads it at [150 TB a second, but
holds only 500 MB](https://spectrum.ieee.org/nvidia-groq-3). The invented model would need at least 140 of those chips
just to have room.

The third way is to share the trip. If many people are served together, one pass over the weights serves them all. In
this example it takes about 316 users before the arithmetic has as much to do as the memory. It is the digit reader's
lesson in another form: a weight that has been fetched should do more than one job.

Sharing has its own limit. Each conversation keeps its own earlier results, in what is called the KV cache, and [that
part cannot be shared](https://ar5iv.labs.arxiv.org/html/2211.05102). For a model of more than 500 billion weights and
512 conversations of [2,048 tokens each](https://ar5iv.labs.arxiv.org/html/2211.05102), and with the design called
multihead attention, Google counted [3 TB of it, three times as much as the
weights](https://ar5iv.labs.arxiv.org/html/2211.05102). In that case the weights are no longer the largest thing in the
memory.

Nor is the squeeze new. One study found that over 20 years the peak arithmetic of server hardware grew [3.0-fold every
two years, and memory bandwidth 1.6-fold](https://ar5iv.labs.arxiv.org/html/2403.14123).

## A constant in flash

At the other end of the scale, the weight lives very quietly. A large embedded system, says a paper of 2020 on
TensorFlow Lite Micro, has [at most 1 MB of SRAM and a few megabytes of
flash](https://ar5iv.labs.arxiv.org/html/2010.08678). It may have [no floating-point
hardware](https://ar5iv.labs.arxiv.org/html/2010.08678).

The weights go into the flash. They are turned into 8-bit integers, compiled into the program as [a constant
array](https://ar5iv.labs.arxiv.org/html/2010.08678), and read from where they lie. Nothing changes them there. The SRAM
holds what comes and goes, in [a single block that is handed out only at
start-up](https://ar5iv.labs.arxiv.org/html/2010.08678). LeNet-5's 60,000 weights, at one byte each instead of four,
take 60 kB instead of 240.

An integer needs a key to be read. The value it stands for is [a scale multiplied by the difference between the integer
and a zero point](https://ar5iv.labs.arxiv.org/html/1712.05877). The zero point is the integer that stands for zero. The
products are added up [in 32 bits](https://ar5iv.labs.arxiv.org/html/1712.05877), so the sum has room even though the
weights do not.

The authors of the 2020 paper measured a model that says whether there is a person in the picture, on a Cortex-M4
processor at [96 MHz](https://ar5iv.labs.arxiv.org/html/2010.08678). It needed [82 kB of working
memory](https://ar5iv.labs.arxiv.org/html/2010.08678) with plain reference code. With Arm's tuned routines it took [4.86
million cycles](https://ar5iv.labs.arxiv.org/html/2010.08678), which is 51 milliseconds for each picture. No motor, no
baking, no stacked memory. The weight has become a line in the firmware.

## The weight that stays where it works

Look back along the row. In ETANN a weight was held in the very circuit that multiplied by it. In the Mark I, it seems,
the same was true of the shaft and its potentiometer. In the digital machines the two jobs came apart, and much of the
later effort in this story goes into the distance between them: hold the weights still in a grid, make them thinner,
widen the road, share the trip.

The older arrangement has not been given up. Store a weight as a conductance, which is how easily a part lets current
through, and put a voltage across it. The laws of Ohm and Kirchhoff then [do the multiplying and the
adding](https://spectrum.ieee.org/analog-ai-chip-architecture) on the spot. The troubles are [noise, and cells that are
not all alike](https://spectrum.ieee.org/analog-ai-chip-architecture). The second recalls ETANN, whose chips differed from one another. Between layers
the results also have to be [turned into digital form and
back](https://semiengineering.com/is-in-memory-compute-still-alive/).

The record is mixed, in sources from 2024 and 2025. In December 2024 Semiconductor Engineering wrote that the firm
Mythic had [not succeeded in bringing such a chip to
market](https://semiengineering.com/is-in-memory-compute-still-alive/). In 2025 IEEE Spectrum wrote that it had [made
more than one generation](https://spectrum.ieee.org/analog-ai-chip-architecture), and that low-power digital chips were succeeding.
In June 2025 another firm, EnCharge AI, [presented the EN100](https://spectrum.ieee.org/analog-ai-chip-architecture),
which adds up charge on capacitors in place of current. It claims [200 trillion operations a second at 8.25
watts](https://spectrum.ieee.org/analog-ai-chip-architecture). No source opened for the hardware section shows it on
sale.

On the digital side the distance is still there. The [hardware section](../detailed/06-hardware.md) lists six current
chips, with peak figures from their makers. For two of them, no page that could be opened showed that they are being
delivered. For the five that give both an 8-bit speed and a memory speed, a division shows that each byte read must feed
more than 500 operations before the arithmetic is fully busy. A model that writes for one user in the plain design
above, with weights of 8 bits, supplies two.

Rosenblatt wanted a cheap integrator, fit for mass production. The chips in this story keep a weight in flash, in a
large memory outside, in a small fast one inside, or in the circuit that multiplies, and each place has its price. Here
is a question to take along, then. If you could design one new part to hold a single weight, which would you give up
first: how finely it can be set, how easily it can be changed, or how close it sits to the multiplier?

Written with AI help. The facts come from notes that AI agents checked against quotations from their sources.

AI agents wrote and checked this. They run on models made by Anthropic, one of the companies in this story.

Facts looked up December 26, 2026.
