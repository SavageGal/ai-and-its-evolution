# Learning from data

**In short:** A network with many layers learns by sending its error backwards, so that
every weight finds out how much of the mistake was its own. The method was worked out
several times before it became famous in 1986. It read handwritten digits by 1989, yet for
more than a decade many researchers preferred simpler methods with safer mathematics.
Around 2012 two things changed that: more than a million labelled pictures, and graphics
cards. By 2015 a set of small fixes had made much deeper networks trainable. The same
recipe also moved into speech, translation and games. The game programs learned from
their own play, and they needed a very large amount of computing to do so.

## Sending the error backwards

A single layer of adjustable weights has a simple learning rule, described in section 1. The
trouble starts with a layer in the middle, a "hidden" layer. The training data say what the
output should be, but nobody says what a hidden unit should do. David Rumelhart, Geoffrey
Hinton and Ronald Williams wrote in 1985 that, for such networks,
[no rule of equal strength was known](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt).

Their answer, backpropagation, has two passes.

1. **Forward.** The input runs through the network, and
   [the result is compared with the target](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt).
2. **Backward.** Each output unit gets an error signal. A hidden unit's signal is
   [built from the signals of the units it feeds](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt),
   weighted by the connections between them.

Each weight then moves in proportion to
[the error signal at its far end times the activity at its near end](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt).

For this to work, the unit needs a slope. The perceptron's hard threshold
[jumps, so it has none to offer](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt).
The 1985 report mostly used a smooth S-shaped curve,
[the logistic function](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt),
whose slope is simply [output × (1 − output)](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt).

**Worked example.** One input, one hidden unit, one output, no bias. The input is 1, both
weights are 0.5, the target is 1 and the learning rate is 0.5.

| Step | Calculation | Result |
| --- | --- | --- |
| Hidden output | logistic(0.5 × 1) | 0.622 |
| Final output | logistic(0.5 × 0.622) | 0.577 |
| Output signal | (1 − 0.577) × 0.577 × 0.423 | 0.103 |
| Hidden signal | 0.622 × 0.378 × 0.103 × 0.5 | 0.0121 |
| Second weight | 0.5 + 0.5 × 0.103 × 0.622 | 0.532 |
| First weight | 0.5 + 0.5 × 0.0121 × 1 | 0.506 |

Run it forward again and the output is 0.582. Notice the hidden signal: it is eight to nine
times weaker than the output signal after one layer.

Two properties explain why the method lasted. First, when there is one number to minimise,
[a single backward pass gives the slope for every weight](https://ar5iv.labs.arxiv.org/html/1502.05767).
The full list of these slopes is called [the gradient](https://ar5iv.labs.arxiv.org/html/1502.05767).
Nudging the weights one at a time would need at least one run for each. Second, there is a bill in
memory: the values of the forward pass must be kept, so storage can
[grow with the number of operations](https://ar5iv.labs.arxiv.org/html/1502.05767).
Guess: this is one reason why training asks for much more memory than running a finished
network.

The method follows the slope downhill, so it can stop in a dip that is not the lowest. The
authors met this
[only twice in hundreds of runs](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt)
on their classic test problem, exclusive-or.

### Who had it first?

Not the 1986 authors. Their 1985 report says that
[David Parker had reached a similar rule on his own](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt),
and that Yann LeCun had [studied one too](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt).
It names nobody earlier. Others had come close, or got there first.

| When | Who | What |
| --- | --- | --- |
| 1960s | Control engineers such as Kelley and Bryson | [Slopes passed back through multi-stage systems](https://ar5iv.labs.arxiv.org/html/1404.7828) |
| 1961 | Frank Rosenblatt (section 1) | [Corrections passed back to an earlier layer](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt), but [assigned partly by chance](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt), not by slopes |
| 1970 | Seppo Linnainmaa | [The efficient general method, without mention of neural networks](https://ar5iv.labs.arxiv.org/html/1404.7828) |
| 1974, 1981 | Paul Werbos | [An early discussion for networks](https://ar5iv.labs.arxiv.org/html/1404.7828), then [the first use of the efficient method for networks that Schmidhuber knows of](https://ar5iv.labs.arxiv.org/html/1404.7828) |
| 1985 | Parker; LeCun | [Related work](https://ar5iv.labs.arxiv.org/html/1404.7828) |
| 1986 | Rumelhart, Hinton, Williams | [Made it popular, and showed useful features forming in hidden layers](https://ar5iv.labs.arxiv.org/html/1404.7828) |

Rosenblatt's row comes from his own report. The others follow a 2014 survey by Jürgen Schmidhuber, who
[warns of bias towards his own group's work](https://ar5iv.labs.arxiv.org/html/1404.7828).
A review of automatic differentiation, which [refers its readers to him](https://ar5iv.labs.arxiv.org/html/1502.05767),
also says that Linnainmaa is [often named as the first to publish it](https://ar5iv.labs.arxiv.org/html/1502.05767).
But it notes another author's answer:
[Bryson and Ho in 1969, and Werbos in 1974](https://ar5iv.labs.arxiv.org/html/1502.05767).
"Invented in 1986" is therefore wrong; "became known in 1986" is fair.

## Reading digits with shared weights

LeCun and colleagues at AT&T Bell Laboratories showed in 1989 what the method could do
on real data: [9,298 handwritten digits](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf)
from envelopes that had passed through the post office in Buffalo, New York.

Their main idea was to give the network fewer freedoms. A stroke that matters in one corner
matters elsewhere too, so one small detector
[is slid across the whole image](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf).
This is a convolution. A hardware engineer would call it a filter with learned coefficients.
The map of its responses then goes to a layer that
[averages neighbours and lowers the resolution](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf),
so that a slightly shifted digit still looks similar.

**Worked example.** The first layer has
[four maps of 24 × 24 units](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf)
on a 28 × 28 input. Every unit in a map uses
[the same 26 weights](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf):
a 5 × 5 patch and a bias. Four maps need 4 × 26 = 104 weights. Were each of the 2,304 units
wired to all 784 inputs with a bias of its own, the count would be 2,304 × 785 = 1,808,640.

![A 7 in an image of 28 by 28 points, with two small frames on it. An arrow leads from each frame to the same filter of 5 by 5 weights, and from there to one point each in a map of 24 by 24 points. The map is darkest along the slanted stroke.](../visuals/03-lesson-sliding-filter.svg)

*One filter serves every position, so one map needs only 26 weights. The digit and the filter are invented. Source of the sizes: [LeCun and colleagues, 1989](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf).*

The whole network had
[98,442 connections but only 2,578 free parameters](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf).
To bring its error down to 1%, it had to
[refuse 9% of the handwritten digits](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf),
and the thresholds for refusing were
[tuned on the test set itself](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf).
Training took
[about three days on a Sun workstation](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf).

The finished network ran on
[a signal processor rated at 12.5 million multiply-adds a second](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf).
At one multiply-add for each connection, that allows at most about 127 digits a second
(12,500,000 ÷ 98,442). The team measured
[more than 30](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf).

The layout was not new. The authors say it
[recalls Kunihiko Fukushima's Neocognitron](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf);
the difference was training it with backpropagation. By 2015, IEEE Spectrum wrote, the approach was
[reading many of the cheques in the United States](https://spectrum.ieee.org/facebook-ai-director-yann-lecun-on-deep-learning).

## Probability replaces rules in speech and translation

Learning from data did not need neural networks. At IBM, Frederick Jelinek's group treated
speech as a message sent through
[a noisy channel](https://aclanthology.org/J09-4004.pdf), a problem from information theory.
Given a sound, the program looks for the words that make the product of two numbers largest:

- **the acoustic model:** how likely this sound is, if those words were spoken;
- **the language model:** how likely those words are at all.

The acoustic
part was a chain of
[hidden Markov models, one for each word](https://aclanthology.org/J09-4004.pdf). Such a model
steps through states that nobody sees, and each step gives off a sound with a certain
probability. The language part came from
[counting groups of three words](https://aclanthology.org/J09-4004.pdf) in text. A group that
never occurred would get probability zero, so the counts
[had to be smoothed](https://aclanthology.org/J09-4004.pdf).

From 1987 the group [applied the same formula to translation](https://aclanthology.org/J09-4004.pdf).
To turn French into English, find the English sentence for which "likely English" times
"likely to have produced this French" is largest.

**Worked example, with invented numbers.** For *la maison bleue*, suppose that "the blue
house" and "the house blue" explain the French equally well, at 0.01. If the language model
gives them 0.000 1 and 0.000 000 1, the products differ by a factor of 1,000. Word order has been
settled without a rule of grammar.

The training data were
[1,778,620 sentence pairs](https://aclanthology.org/J93-2003.pdf) from the Canadian parliament,
which keeps its records in both languages. Nobody had marked which word matches which. The
program began in complete ignorance, with
[the same probability for every possible pair of words](https://aclanthology.org/J93-2003.pdf):
2,437,020,096 of them. After twelve rounds of re-estimating them,
[1,658,364 were left](https://aclanthology.org/J93-2003.pdf) above the cut-off.

## Why neural networks fell out of favour

IEEE Spectrum puts the lean years
[between the mid-1990s and the late 2000s](https://spectrum.ieee.org/facebook-ai-director-yann-lecun-on-deep-learning).
Sources give several reasons.

- **They seemed unreliable.** The small networks of the time did not always settle. That
  reputation pushed people towards
  [methods whose error surface has no false dips](https://ar5iv.labs.arxiv.org/html/1412.0233),
  wrote a team that included LeCun.
- **There was a good alternative.** A support vector machine draws the boundary between two
  classes with
  [the widest possible margin](https://proceedings.neurips.cc/paper/1996/file/b495ce63ede0f4efc9eec62cb947c162-Paper.pdf).
  Around 2000 such methods
  [led in many practical applications](https://ar5iv.labs.arxiv.org/html/1404.7828).
- **Depth did not pay.** As late as 2006, Yoshua Bengio's group wrote that going beyond one or
  two hidden layers
  [seldom helped and frequently hurt](https://proceedings.neurips.cc/paper/2006/file/5da713a690c067105aeb2fae32403405-Paper.pdf).
- **Computers were too weak.** Around 1990, Jeff Dean of Google writes, they could handle
  [only very small problems](https://arxiv.org/pdf/1911.05289) in this way.

The preference was not simply a matter of better results. In a 1996 comparison on digits,
two developers of support vector machines reported 1.1% error for their fast version, against
[0.9% for a LeCun network that needed little more than half the arithmetic](https://proceedings.neurips.cc/paper/1996/file/b495ce63ede0f4efc9eec62cb947c162-Paper.pdf).
They conceded that their machines were
["not in this league yet"](https://proceedings.neurips.cc/paper/1996/file/b495ce63ede0f4efc9eec62cb947c162-Paper.pdf),
and added that a newer version had reached
[0.8%](https://proceedings.neurips.cc/paper/1996/file/b495ce63ede0f4efc9eec62cb947c162-Paper.pdf).

One way back began in 2006, with a method that
[trained one layer at a time without labels](https://proceedings.neurips.cc/paper/2006/file/5da713a690c067105aeb2fae32403405-Paper.pdf)
before the usual training. In 2010 a Swiss group showed that even this was not always needed.
Plain backpropagation, many altered copies of the training digits and a graphics card, whose part section 6 describes, gave
[0.35% error](https://ar5iv.labs.arxiv.org/html/1003.0358).

## Learning from reward

In reinforcement learning no teacher gives the right answer. The program acts and receives
a reward, [often rarely and late](https://ar5iv.labs.arxiv.org/html/1312.5602). The hard question is which of many earlier actions earned it.

Gerald Tesauro of IBM took this up with backgammon in 1991. His network looked at a position
and gave [White's chance of winning](https://proceedings.neurips.cc/paper/1991/file/68ce199ec2c5517597ce0a4d89620f55-Paper.pdf).
It chose its moves by that estimate, for both sides, and so learned from its own games. The
method is temporal-difference learning. In its simplest form, each estimate is
[pulled towards the next one](https://proceedings.neurips.cc/paper/1991/file/68ce199ec2c5517597ce0a4d89620f55-Paper.pdf), as [Samuel's checkers program had done](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt)
in the 1950s (section 1).

**Worked example, simplest form.** The network says 0.50. One move later it says 0.60. With a
step of 0.1, the first estimate becomes 0.50 + 0.1 × (0.60 − 0.50) = 0.51. Only the last
position is compared with the real result. Over many games that result works its way back
to the opening. This is a special case. At the other extreme, every position is
[compared with the final result](https://proceedings.neurips.cc/paper/1991/file/68ce199ec2c5517597ce0a4d89620f55-Paper.pdf).
Tesauro [chose a setting in between](https://proceedings.neurips.cc/paper/1991/file/68ce199ec2c5517597ce0a4d89620f55-Paper.pdf):
part of each later correction was also passed back to earlier positions.

With no backgammon knowledge built in, the best network beat Sun's Gammontool program in
[66.2% of games](https://proceedings.neurips.cc/paper/1991/file/68ce199ec2c5517597ce0a4d89620f55-Paper.pdf).
A similar one, trained on more than 15,000 positions judged by experts, managed
[59.4%](https://proceedings.neurips.cc/paper/1991/file/68ce199ec2c5517597ce0a4d89620f55-Paper.pdf).
The strongest version, which used hand-made features, trained for
[over a month on a workstation](https://proceedings.neurips.cc/paper/1991/file/68ce199ec2c5517597ce0a4d89620f55-Paper.pdf)
and then lost to Bill Robertie, twice world champion,
[by 13 games to 18](https://proceedings.neurips.cc/paper/1991/file/68ce199ec2c5517597ce0a4d89620f55-Paper.pdf).
Later versions are said to have
[passed human level](https://ar5iv.labs.arxiv.org/html/1312.5602). But early attempts to repeat
the trick in chess, Go and checkers went less well, and many concluded that
[backgammon was a special case](https://ar5iv.labs.arxiv.org/html/1312.5602), perhaps because
its dice make the program explore.

## A million labelled pictures

Caltech 101, an early standard set for sorting pictures by object, had
[101 classes, usually with 15 to 30 training pictures each](https://ar5iv.labs.arxiv.org/html/1409.0575).
ImageNet, a project [started by Fei-Fei Li](https://spectrum.ieee.org/alexnet-source-code), was built on
another scale: [14,197,122 pictures in 21,841 categories](https://ar5iv.labs.arxiv.org/html/1409.0575)
by the count in a 2014 paper of its makers. Pictures came from web searches, and
[paid workers online confirmed each label](https://ar5iv.labs.arxiv.org/html/1409.0575), several
to a picture. A sample check found
[99.7% of the labels right](https://ar5iv.labs.arxiv.org/html/1409.0575).

A yearly contest from 2010 used
[1,000 classes and about 1.2 million training pictures](https://ar5iv.labs.arxiv.org/html/1409.0575).
Its main score is the top-5 error: how often the right label is
[missing from a program's five best guesses](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf).

| Year | Winner in classification | Top-5 error |
| --- | --- | --- |
| 2010 | [Hand-designed features and a support vector machine](https://ar5iv.labs.arxiv.org/html/1409.0575) | [28.2%](https://ar5iv.labs.arxiv.org/html/1409.0575) |
| 2012 | [AlexNet, a convolutional network](https://ar5iv.labs.arxiv.org/html/1409.0575) | [16.4%](https://ar5iv.labs.arxiv.org/html/1409.0575), or [15.3% with extra training data](https://ar5iv.labs.arxiv.org/html/1409.0575) |
| 2014 | [GoogLeNet](https://ar5iv.labs.arxiv.org/html/1502.01852) | [6.7%](https://ar5iv.labs.arxiv.org/html/1409.0575) |
| 2015 | [Residual networks, several combined](https://ar5iv.labs.arxiv.org/html/1512.03385) | [3.57%](https://ar5iv.labs.arxiv.org/html/1512.03385) |

This changed two things. With this much data, [efficient programs and graphics cards](https://ar5iv.labs.arxiv.org/html/1409.0575), networks could
[learn straight from the pixels](https://ar5iv.labs.arxiv.org/html/1409.0575), so nobody had to
design the features. And every group was measured on the same test, with
[the answers for 2012 kept back](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf).

"Better than humans" needs care. The often quoted human error of 5.1% belongs to
[one trained person and 1,500 pictures](https://ar5iv.labs.arxiv.org/html/1409.0575). A second
person, with less practice and only 258 pictures, [made about 12% errors](https://ar5iv.labs.arxiv.org/html/1409.0575).

## What AlexNet combined

Alex Krizhevsky, Ilya Sutskever and Hinton entered the 2012 contest with a network of
[60 million parameters](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf)
in eight layers. The runner-up had
[26.2% errors](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf).
Most of the parts already existed.

| Part | New in 2012? |
| --- | --- |
| Convolution and backpropagation | No. See the digit reader of 1989 |
| Rectified units, max(0, x), instead of an S-curve | No. The paper [credits Nair and Hinton](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf). In one test they [trained six times faster](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf) |
| Shifted, mirrored and recoloured copies of the pictures | [Common practice](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf) in its basic form |
| Dropout: switch off half of the hidden units at random during training, so that [none can lean on another](https://ar5iv.labs.arxiv.org/html/1207.0580) | [Recent](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf), from the same group |
| Training on graphics cards | No. A Swiss network trained this way had [won four image contests](https://spectrum.ieee.org/alexnet-source-code), on smaller data |
| One network split over two cards that [exchange data only at certain layers](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf) | Presented as the authors' own scheme, [similar to earlier work](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf) |
| Normalising across neighbouring filters | Their own variant of [an earlier scheme](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf). They reported [a gain of just over 1 point](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf); a 2014 test at Oxford [found none](https://ar5iv.labs.arxiv.org/html/1409.1556) |

What was new, a museum historian writes, was
[the combination of deep networks, large data and graphics cards](https://spectrum.ieee.org/alexnet-source-code).

**The machine and its limit.** AlexNet trained for
[five to six days on two Nvidia GTX 580 cards](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf).
Each had [3 GB of memory, which capped the size of the network](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf);
hence the split. Worked example: about
[90 passes](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf)
over 1.2 million pictures make 108 million pictures, or roughly 210 to 250 a second.
Section 6 explains the chips.

## How depth became trainable

More layers should help, but the backward signal has to survive them. In the worked example,
one layer cut it by a factor of eight to nine. The slope of the logistic curve is
[largest in the middle](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt), where it is
0.5 × 0.5 = 0.25. With weights of 1, ten such layers leave at most 0.25¹⁰, or about one
millionth. Sepp Hochreiter
[analysed this in his thesis of 1991](https://ar5iv.labs.arxiv.org/html/1404.7828): the signal
usually shrinks or grows exponentially with the number of layers.

![On the left, an S-shaped curve with a slope of at most 0.25, and the line of a rectified unit with a slope of 1 for any input above 0. On the right, bars for the signal left after 0 to 4 layers: 1, 0.25, 0.063, 0.016 and 0.004 for the S-curve, and always 1 for the rectified unit.](../visuals/03-lesson-fading-signal.svg)

*The S-curve at its best against the rectified unit of the table below, with all weights taken as 1. Own calculation from the slopes in this chapter.*

| Fix | What it does | What was shown |
| --- | --- | --- |
| Rectified units | The slope is exactly 1 for any positive input | Faster training, as above |
| Scaled starting weights, 2015 | Chooses the random starting weights so that [signals neither fade nor swell](https://ar5iv.labs.arxiv.org/html/1502.01852) | [A 30-layer network trained; with an older recipe it did not](https://ar5iv.labs.arxiv.org/html/1502.01852) |
| Batch normalisation, 2015 | Re-centres and rescales [each layer's inputs for every small batch](https://ar5iv.labs.arxiv.org/html/1502.03167) | Google reported the same accuracy in [less than half the steps](https://ar5iv.labs.arxiv.org/html/1502.03167), and in [14 times fewer](https://ar5iv.labs.arxiv.org/html/1502.03167) once the learning rate and other settings were changed |
| Residual connections, 2015 | Adds the input of a block of layers [to its output](https://ar5iv.labs.arxiv.org/html/1512.03385) | [152 layers](https://ar5iv.labs.arxiv.org/html/1512.03385) |

**Batch normalisation works, but perhaps not for the stated reason.** Its inventors at Google
said that it steadies
[the shifting inputs of each layer](https://ar5iv.labs.arxiv.org/html/1502.03167). In 2018 a
group at MIT disturbed those inputs on purpose, and the network
[trained almost as well](https://ar5iv.labs.arxiv.org/html/1805.11604). They argue that the method
makes [the error surface smoother](https://ar5iv.labs.arxiv.org/html/1805.11604).

**Residual connections, their authors argue, solve a problem other than fading.** Kaiming He
and colleagues at Microsoft
had a plain 34-layer network that did worse than an 18-layer one, 28.54% against
[27.94% top-1 error](https://ar5iv.labs.arxiv.org/html/1512.03385) (how often [the first guess is wrong](https://ar5iv.labs.arxiv.org/html/1409.1556)), and it was worse
[even on its training data](https://ar5iv.labs.arxiv.org/html/1512.03385). These networks already used batch normalisation, and with it the backward signals
[were healthy](https://ar5iv.labs.arxiv.org/html/1512.03385). So the authors argue that fading was
[probably not the cause](https://ar5iv.labs.arxiv.org/html/1512.03385). Their hypothesis is that a correction is easier to
learn than a whole new output. With a bypass, a block does nothing as soon as
[its correction is zero](https://ar5iv.labs.arxiv.org/html/1512.03385). The bypass needs
[no extra parameters](https://ar5iv.labs.arxiv.org/html/1512.03385), and with it the 34-layer
network [reached 25.03%](https://ar5iv.labs.arxiv.org/html/1512.03385).

Bypasses were not new either: [much older networks had some](https://ar5iv.labs.arxiv.org/html/1512.03385), and
"highway networks" of the same year had
[bypasses with learned gates](https://ar5iv.labs.arxiv.org/html/1505.00387).

## Networks enter speech and language

Speech changed first, and by halves. Around 2011 and 2012 deep networks replaced only the
acoustic model, [inside the old Markov system](https://ar5iv.labs.arxiv.org/html/1207.0580). A Microsoft team
[cut word errors by about 30%](https://ar5iv.labs.arxiv.org/html/1206.5538) on four tests with
the same training data. At Baidu, the Deep Speech system of 2014 let one network learn
[without a hand-made dictionary of sounds](https://ar5iv.labs.arxiv.org/html/1412.5567), though
[a separate language model](https://ar5iv.labs.arxiv.org/html/1412.5567) still helped it.

Language needed two more ideas.

- **Words as lists of numbers.** Yoshua Bengio's group showed in 2000 that a network can learn
  [a set of numbers for each word](https://proceedings.neurips.cc/paper/2000/file/728f206c2a01bf572b5940d7d9a8fa4c-Paper.pdf),
  so that what it learns about "cat" helps with "dog".
- **Memory.** A recurrent network feeds its state back into itself at each word, so a long
  sentence is a deep network and the signal fades. The long short-term memory (LSTM) of 1997 adds a cell
  whose feedback has
  [a fixed weight of 1](https://ar5iv.labs.arxiv.org/html/1404.7828). The error passes through
  unchanged, and [learned gates](https://ar5iv.labs.arxiv.org/html/1303.5778) decide what goes in and out.

In 2014 Sutskever and two colleagues at Google joined two such networks. One squeezed a
sentence into [a vector of fixed size](https://ar5iv.labs.arxiv.org/html/1409.3215); the other
unrolled it in another language. On a test from English to French, the team reported, five such
systems combined scored
[34.8, against 33.3](https://ar5iv.labs.arxiv.org/html/1409.3215) for a system of the older,
statistical kind, on the BLEU scale, where higher is better. The best single one reached
[30.6](https://ar5iv.labs.arxiv.org/html/1409.3215). Google said in 2016 that its production system made
[60% fewer translation errors](https://ar5iv.labs.arxiv.org/html/1609.08144) than its old one.
That is the company's own test, on
[isolated simple sentences](https://ar5iv.labs.arxiv.org/html/1609.08144). One vector for a whole
sentence is a tight squeeze; section 4 begins there.

## Atari and Go

**Atari, 2013.** DeepMind joined a convolutional network to reinforcement learning. The input
was the screen and the score, and the output was
[the expected future reward of each joystick action](https://ar5iv.labs.arxiv.org/html/1312.5602).
Successive frames are nearly alike, which upsets training. So the program stored its experience
and [practised on random samples of it](https://ar5iv.labs.arxiv.org/html/1312.5602). DeepMind
reported that one design [beat an expert player in three of seven games](https://ar5iv.labs.arxiv.org/html/1312.5602).
In three others, which need plans over a longer time, it was
[far from human level](https://ar5iv.labs.arxiv.org/html/1312.5602). It learned from
[10 million frames](https://ar5iv.labs.arxiv.org/html/1312.5602) for each game. At
[60 frames a second](https://ar5iv.labs.arxiv.org/html/1312.5602) that is at least 46 hours of play
(10,000,000 ÷ 60 ÷ 3,600), or up to four times that if
[skipped frames](https://ar5iv.labs.arxiv.org/html/1312.5602) were not counted; the human had
[about two](https://ar5iv.labs.arxiv.org/html/1312.5602).

A later study asked what such scores prove. The simulated console
[always starts and reacts in the same way](https://ar5iv.labs.arxiv.org/html/1709.06009), so a
program that ignores the screen and memorises key presses can do well. A 2015 study, with its
own test rules, reported that such a program
[beat the best learning method of the time in 45 of 55 games](https://ar5iv.labs.arxiv.org/html/1709.06009).
In the later study it failed when
[small random disturbances](https://ar5iv.labs.arxiv.org/html/1709.06009) were added.

**Go, 2015 to 2017.** The usual explanation for the difficulty of Go is that it is hard to write
[a formula that tells a good position from a bad one](https://ar5iv.labs.arxiv.org/html/1412.6564).
AlphaGo learned it, says DeepMind. One network
[proposes moves and another predicts the winner](https://deepmind.google/research/alphago/), and a
search through possible continuations uses both. It first
[learned from human games, then played itself](https://deepmind.google/research/alphago/). In
October 2015 it beat the European champion Fan Hui 5–0,
[the first win by a program over a professional in full-size Go without a handicap](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt).
[IEEE Spectrum](https://spectrum.ieee.org/alphago-wins-game-one-against-world-go-champion) and
[a later study](https://arxiv.org/pdf/2206.14007) also call it a first.
In March 2016 it beat Lee Sedol, winner of 18 world titles,
[by four games to one](https://ar5iv.labs.arxiv.org/html/1902.04522).

AlphaGo Zero, in October 2017, used
[no human games at all](https://deepmind.google/blog/alphago-zero-starting-from-scratch/).
DeepMind says that after three days it beat the version that had beaten Lee
[by 100 games to 0](https://deepmind.google/blog/alphago-zero-starting-from-scratch/), playing on
[one machine with 4 of Google's TPU chips, where the older version used 48](https://spectrum.ieee.org/alphago-zero-goes-from-blank-slate-to-grandmaster-in-three-dayswithout-any-help-at-all).
A TPU, or Tensor Processing Unit, is [Google's own chip for neural networks](https://arxiv.org/pdf/1704.04760); section 6 describes it.

How many machines generated the practice games for AlphaGo Zero is unclear: a team at Facebook
[found no number in the paper](https://ar5iv.labs.arxiv.org/html/1902.04522). For its successor AlphaZero,
DeepMind named
[5,000 TPUs to play and 64 newer ones to learn](https://ar5iv.labs.arxiv.org/html/1712.01815).
Facebook rebuilt it on 2,000 graphics processors. It reports superhuman play
[after 9 days](https://ar5iv.labs.arxiv.org/html/1902.04522), and
[20 million games](https://ar5iv.labs.arxiv.org/html/1902.04522) in the full run of
[about 16 days](https://ar5iv.labs.arxiv.org/html/1902.04522). It also reports that an earlier prototype,
[trained somewhat differently](https://ar5iv.labs.arxiv.org/html/1902.04522), won
[all 20 games against four top professionals](https://ar5iv.labs.arxiv.org/html/1902.04522). KataGo, described
in 2019 with more efficient methods, passed Facebook's program on
[fewer than 30 graphics processors in 19 days](https://ar5iv.labs.arxiv.org/html/1902.10565), its author reports.

So the approach also worked in other hands, but its limits are clear. The rules of Go are
fixed and known, a win is easy to judge, and millions of practice games cost only computing. Guess: this
makes Go better suited to such learning than most tasks outside games. Long practice did not cure every weakness: near the
end of its training, Facebook's program could
[misread "ladders"](https://ar5iv.labs.arxiv.org/html/1902.04522), one of
[the first patterns that people learn](https://ar5iv.labs.arxiv.org/html/1902.04522).

Written with AI help. A second AI agent compared every logged claim that has a source with the quotation and the text around it, in a saved copy of the page. A program found every logged quotation in those copies.

AI agents wrote and checked this. They run on models made by Anthropic, one of the companies in this story.

Looked up 26 December 2026.
