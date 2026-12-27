# Learning from data

A network with many layers learns by sending its error backward, so that every weight finds out how much of the mistake was its own. The method became famous in 1986. Around 2012, more than a million labeled pictures and graphics cards changed what it could do. This lesson follows it from a few numbers on paper to a program that beat a champion at Go. The [full section](../detailed/03-learning-from-data.md) has more detail and every source.

## From an old idea to Go

Read the line as a method that waits for its machine. The idea comes first, the million pictures and the graphics cards much later. Watch for the price or the limit that many events name. The pictures show the three parts that carry the story: a sliding filter, a network split over two cards, and a bypass.

![Timeline](../interactive/03-backprop-to-go.json)

In the picture of the two cards, the places where they exchange data, the sizes of the layers and the number of memory chips are only an example. In the picture of the filter, the digit and the weights are made up.

More sources: 1986 ([the work that made the method popular, arxiv.org](https://ar5iv.labs.arxiv.org/html/1404.7828)); 1987 ([the sentence pairs, aclanthology.org](https://aclanthology.org/J93-2003.pdf)); 2012 ([the results with and without extra data, arxiv.org](https://ar5iv.labs.arxiv.org/html/1409.0575)); 2015 to 2017 ([the human games and the games against itself, deepmind.google](https://deepmind.google/research/alphago/), [the match with Fan Hui, archive.org](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt), [the match with Lee Sedol, arxiv.org](https://ar5iv.labs.arxiv.org/html/1902.04522)).

## One round of backpropagation

This is the smallest network that has a hidden unit. Go down the chart once with the numbers: two steps forward, then two signals back, then two new weights. Compare the two signals. The hidden one is much weaker, and that will matter later. Then follow the way back to the first forward step.

![Flow chart](../interactive/03-one-round.json)

Sources: [The two passes, the slope and the rule for the weights, Rumelhart, Hinton and Williams, 1985, archive.org](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt). The numbers were worked out for this lesson, and rounded. The question about “close enough” was added so that the chart can end.

Why go backward at all? When there is one number to minimize, a single backward pass gives [the slope for every weight](https://ar5iv.labs.arxiv.org/html/1502.05767). Nudging the weights one at a time would need at least one run for each.

## A network that reads digits

LeCun’s network of 1989 is this method with fewer freedoms. Follow the 7 from left to right. The pink frame shows one position of the filters. In the maps, look for the stroke that each filter picks out. The pink arrows below are the way back, and they are used only in training.

![Diagram](../interactive/03-digit-reader.json)

This is a simplified drawing. The digit and the filters are made up, and the maps are calculated from them, without the bias and with negative answers left white. The later layers are only a stand-in. The way of the error signals through the averaging and the maps is not drawn.

Source: [The image, the four maps, the shared weights, the averaging and the results, LeCun and colleagues, 1989, neurips.cc](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf). They say that the layout recalls Kunihiko Fukushima’s Neocognitron, and that the difference was training it with backpropagation.

The next table shows what sharing saves in the first layer. Compare the last column of the two rows.

| First layer | Calculation | Weights |
| --- | --- | --- |
| Four maps, each with [one shared filter](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf) | 4 × (5 × 5 + 1) | 104 |
| The same 2,304 units, each wired to all points with a bias of its own | 2,304 × (28 × 28 + 1) | 1,808,640 |

The finished network ran on [a signal processor rated at 12.5 million multiply-adds a second](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf). With 98,442 connections, and one multiply-add for each, that allows at most about 127 digits a second. The team measured [more than 30](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf).

## Learning from reward

Sometimes nobody knows the right answer for each step, and only the end of a game gives a result. Tesauro’s backgammon program learned from its own later estimates. In the chart, look at the two places where it learns: one inside the game and one at its end.

![Flow chart](../interactive/03-learning-by-reward.json)

Source: [The estimate, the choice of moves and the training, Tesauro, 1991, neurips.cc](https://proceedings.neurips.cc/paper/1991/file/68ce199ec2c5517597ce0a4d89620f55-Paper.pdf). The numbers are an example made for this lesson, and the question about another game was added so that the chart can end. This is the simplest form. Tesauro [chose a setting in between](https://proceedings.neurips.cc/paper/1991/file/68ce199ec2c5517597ce0a4d89620f55-Paper.pdf), in which part of each later correction also goes back to earlier positions.

Early attempts to repeat this in chess, Go and checkers went less well, and many concluded that [backgammon was a special case](https://ar5iv.labs.arxiv.org/html/1312.5602). Go has properties that help: its rules are fixed and known, a win is easy to judge, and practice games cost only computing. A guess: this makes Go better suited to such learning than most tasks outside games.

## What AlexNet combined

Most parts of the winner of 2012 already existed. Read the middle column first and count how often it says “no”.

| Part | New in 2012? | What it did |
| --- | --- | --- |
| Convolution and backpropagation | No, see [the digit reader of 1989](https://proceedings.neurips.cc/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf) | Shared filters, trained by their errors |
| Rectified units, max(0, x) | No, the paper [credits Nair and Hinton](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf) | In one test they [trained six times faster](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf) |
| Dropout | [Recent](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf), from the same group | Switches off half of the hidden units at random during training, so that [none can lean on another](https://ar5iv.labs.arxiv.org/html/1207.0580) |
| Training on graphics cards | No, a Swiss network trained this way had [won four image contests](https://spectrum.ieee.org/alexnet-source-code), on smaller data | [Five to six days on two Nvidia GTX 580 cards](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf) |
| One network split over two cards | Presented as the authors’ own scheme, [similar to earlier work](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf) | Got around the [3 GB of memory](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf) on each card |

What was new, a museum historian writes, was [the combination of deep networks, large data and graphics cards](https://spectrum.ieee.org/alexnet-source-code). Worked example: about [90 passes](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf) over 1.2 million pictures are 108 million pictures. In five to six days, that is roughly 210 to 250 a second.

## Why depth was hard

In the round with numbers, one layer made the signal eight to nine times weaker. The picture repeats this for more layers. On the left, compare the two slopes. On the right, follow the purple bars, which stand for the S-curve at its best.

![Why the error signal fades through many layers](../visuals/03-lesson-fading-signal.svg)

The bars were calculated for this lesson, with all weights taken as 1. The slope of the S-curve is from [the report of 1985, archive.org](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt). In general, a signal [can also grow](https://ar5iv.labs.arxiv.org/html/1404.7828) with the number of layers.

Four repairs made deeper networks trainable. The last column says what was shown, and by whom where the makers tested their own method.

| Repair | What it does | What was shown |
| --- | --- | --- |
| Rectified units | The slope is exactly 1 for any input above 0 | [Six times faster](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf) in one test by the AlexNet team |
| Scaled starting weights, 2015 | Chooses the random starting weights so that [signals neither fade nor swell](https://ar5iv.labs.arxiv.org/html/1502.01852) | [A network of 30 layers trained](https://ar5iv.labs.arxiv.org/html/1502.01852); with an older recipe it did not, in the test of its authors |
| Batch normalization, 2015 | Re-centers and rescales [each layer’s inputs for every small batch](https://ar5iv.labs.arxiv.org/html/1502.03167) | Google reported the same accuracy in [less than half the steps](https://ar5iv.labs.arxiv.org/html/1502.03167) |
| Bypass, 2015 | Adds the input of a block [to its output](https://ar5iv.labs.arxiv.org/html/1512.03385) | With 34 layers, [25.03% errors](https://ar5iv.labs.arxiv.org/html/1512.03385) instead of [28.54%](https://ar5iv.labs.arxiv.org/html/1512.03385) for the first guess, in the tests of its authors at Microsoft |

It is tempting to read the bypass as a cure for fading. Its authors argue something else. Their plain network already used batch normalization, and its backward signals [were healthy](https://ar5iv.labs.arxiv.org/html/1512.03385). So fading was [probably not the cause](https://ar5iv.labs.arxiv.org/html/1512.03385) of its trouble. Their hypothesis is that a correction is easier to learn than a whole new output. When [the correction is zero](https://ar5iv.labs.arxiv.org/html/1512.03385), the block does nothing.

## Flash cards

The cards go over the ideas and the words of this lesson. Say your answer before you turn a card. The human number at ImageNet, the catch in the Atari scores, the first deep networks in speech and the LSTM are new here.

![Flash cards](../interactive/03-flash-cards.json)

More sources: Was backpropagation invented in 1986? ([the other answer, arxiv.org](https://ar5iv.labs.arxiv.org/html/1502.05767)); networks below the human error at ImageNet ([3.57% top-5 error with several residual networks combined, arxiv.org](https://ar5iv.labs.arxiv.org/html/1512.03385)); batch normalization ([what its inventors said, arxiv.org](https://ar5iv.labs.arxiv.org/html/1502.03167)); LSTM ([the learned gates, arxiv.org](https://ar5iv.labs.arxiv.org/html/1303.5778)).

## Check yourself

Eight questions run from the hidden layer to AlphaGo Zero. Each has one right answer, and a short reason appears once you have chosen. If a reason surprises you, go back to the part of the lesson that it comes from.

![Quiz](../interactive/03-quiz.json)

Written with AI help. The facts come from notes that AI agents checked against quotations from their sources.

AI agents wrote and checked this. They run on models made by Anthropic, one of the companies in this story.

Facts looked up December 26, 2026.
