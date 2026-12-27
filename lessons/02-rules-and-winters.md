# Rules and winters

Can a machine think by trying possibilities? In 1950 Claude Shannon showed with numbers why trying them all is hopeless in chess. This lesson follows the answer that came next: write down what experts know as rules, so that the search stays small. It also shows what that answer cost, from special computers to rules that never stopped changing. The [full section](../detailed/02-rules-and-winters.md) has more detail and every source.

## Search, rules and two winters

Read the line as a contest between two ways to choose the next step: look further, or know more. Search comes first, then rules written by experts, and in 1997 a chess machine uses both speed and knowledge. By the dates of a review of 2018, the first winter runs from 1974 to 1980 and the second from 1987 to 1993. Watch what gets out of hand: first the number of branches, later the upkeep of the rules.

![Timeline](../interactive/02-search-to-winters.json)

More sources: the dates of the winters ([the review of 2018, arxiv.org](https://arxiv.org/pdf/1803.10813)); 1972 to 1973 ([Lighthill’s report, www.aiai.ed.ac.uk](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf)); 1975, the new director ([the review of 2018, arxiv.org](https://arxiv.org/pdf/1803.10813)); 1982 ([the target, archive.org](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt); [an answer to Japan, arxiv.org](https://arxiv.org/pdf/2104.12871); [the $600 million, archive.org](https://archive.org/stream/DTIC_ADA141982/DTIC_ADA141982_djvu.txt)); 1986 ([Symbolics on its revenue, archive.org](https://archive.org/stream/Symbolics_Symbolics_Press_Release1986/Symbolics_Symbolics_Press_Release1986_djvu.txt)); 1990 ([the dates of the second winter, arxiv.org](https://arxiv.org/pdf/1803.10813)); 1997 ([the match of 1996, www.ibm.com](https://www.ibm.com/history/deep-blue)).

## Why faster computers did not help much

Suppose a machine looks at every branch and needs one microsecond for each line it follows. One move by White and one by Black give 30 × 30 = 900 possibilities, which Shannon rounds to 1,000. Read the table downward to see the explosion. Then compare the last two columns: in the same time, a machine that is 1,000 times faster gets only one more move for each side.

| Moves by each side | Lines to follow | Time at 1 microsecond each | Time on a machine 1,000 times faster |
| --- | --- | --- | --- |
| 1 | 1,000 | 0.001 seconds | 1 microsecond |
| 2 | 1,000,000 | 1 second | 0.001 seconds |
| 3 | 10⁹ | 1,000 seconds, more than 16 minutes | 1 second |
| 4 | 10¹² | 10⁶ seconds, about 12 days | 1,000 seconds |
| 40, a whole game | 10¹²⁰ | 10¹¹⁴ seconds, about 3 × 10¹⁰⁶ years | 10¹¹¹ seconds, about 3 × 10¹⁰³ years |

The 30 moves, the 40 moves, the microsecond, the 10¹²⁰ and the 16 minutes are [Shannon’s, archive.computerhistory.org](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf). The other numbers were worked out for this lesson with his rounded 1,000. Shannon himself wrote only that such a machine would need over 10⁹⁰ years for its first move.

The picture shows the way out. On the left are all 900 positions after one move by each side. On the right, a program such as R1, which plans computer orders, knows enough to take one branch at each step, with one exception that is not drawn. Shannon cites an experiment in which one chess master considered [44 positions in all](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf) before choosing.

![Every branch, or one path chosen by knowledge](../visuals/02-lesson-search-tree.svg)

Sources: [the 30 moves, Shannon, archive.computerhistory.org](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf); [about three rules that could follow each one, and a single path with one exception, R1’s author, cdn.aaai.org](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf).

## How an expert system matches its rules

Where should the knowledge for the choice come from? The builders of an expert system ask a human expert and write the answers down as rules: if these conditions hold, do this. The picture shows its three parts in the first round of a small example. Look for the outlined rule and the newest fact.

![The first round](../visuals/02-lesson-first-round.svg)

The parts are described in [the manual of OPS5, a language for such systems, archive.org](https://archive.org/stream/DTIC_ADA106558/DTIC_ADA106558_djvu.txt). The three rules and three facts were made up for this lesson, after the kind of work that R1 did.

The chart shows the cycle. Follow it down once, then take the way back: an action usually changes the facts, so the rules have to be matched again.

![Flow chart](../interactive/02-match-cycle.json)

Source: [The manual of OPS5, archive.org](https://archive.org/stream/DTIC_ADA106558/DTIC_ADA106558_djvu.txt). The question in the middle and the last step were added here so that the chart can end.

### The same cycle, round by round

Now run the three rules by hand. Rule 1: if a module waits, place it. Rule 2: if a multiplexer waits with no panel space, assign panel space. Rule 3: if there is an order and no module waits, print the diagram. A fact counts as new again when it changes. Watch the third column, where the choice is made.

| Round | What fits | What is chosen, and why | What changes |
| --- | --- | --- | --- |
| 1 | Rule 1 for the disk controller, rule 1 for the multiplexer, rule 2 for the multiplexer | Rule 2. It and one fit of rule 1 use the newest fact, and rule 2 has the narrower conditions | The multiplexer has panel space |
| 2 | Rule 1 for the disk controller, rule 1 for the multiplexer | Rule 1 for the multiplexer, the newest fact | The multiplexer is placed |
| 3 | Rule 1 for the disk controller | The only fit | The disk controller is placed |
| 4 | Rule 3 | The only fit | The diagram is printed |
| 5 | Rule 3 again, on the same data | Nothing. A rule never runs twice on the same data | The run ends |

The ways of choosing are from [the manual of OPS5, archive.org](https://archive.org/stream/DTIC_ADA106558/DTIC_ADA106558_djvu.txt). The example is made up. No rule says that panel space comes first. The order comes from the narrower conditions of rule 2.

The real R1 needed [1,056 rule firings](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf) and [2.5 minutes of processor time](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf) for an average order. That is 150 seconds / 1,056 = 0.142 seconds for each firing, in line with the [about 150 milliseconds](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf) that its author gives for one cycle.

### Backward, from question to facts

MYCIN ran the other way. It [starts from a goal and works back](https://archive.org/stream/DTIC_ADA019641/DTIC_ADA019641_djvu.txt) through the rules that could establish it, so it asks only what a rule in use needs to know. (For laboratory results it asks first.) Each rule has a strength, 0.7 in a published example with three conditions joined by “and”. Suppose the conditions are believed at 1.0, 0.8 and 0.6, which are invented numbers. The [weakest one counts](https://archive.org/stream/DTIC_ADA019641/DTIC_ADA019641_djvu.txt), and it is [multiplied by the strength](https://archive.org/stream/DTIC_ADA019641/DTIC_ADA019641_djvu.txt): 0.6 × 0.7 = 0.42. A total between −0.2 and 0.2, after every relevant rule has been tried, [counts as “still unknown”](https://archive.org/stream/DTIC_ADA019641/DTIC_ADA019641_djvu.txt). If no other rule speaks either way, 0.42 counts as known.

## A computer built for Lisp

Up to the mid 1990s, [Lisp and Prolog were the usual choice of AI workers](https://arxiv.org/pdf/2009.06489). Lisp’s basic structure is the list, a chain of cells, each with one pointer to an item and one to the next cell. The diagram shows the MIT machine of 1977 as it adds two words, A and B. Follow the yellow bits, the type: they run to the check, while the purple bits run to the adder.

![Diagram](../interactive/02-lisp-machine.json)

This is a simplified drawing, and nothing in it is to scale. The order of the fields in the word is only an illustration, and a number is shown as if it stood in the place of the pointer. The drawing does not show the timing: it does not mean that check and addition happen at the same moment.

Sources: [The MIT group’s report of 1977, archive.org](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt). The report says that a commercial copy would cost [about $80,000](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt), by the group’s own estimate. A later maker, Symbolics, says that in its 3600 model [hardware helped to catch wrong types](https://archive.org/stream/bitsavers_symbolicsb_5367253/3600_Jul83_djvu.txt) while a program ran.

## What ran out in each winter

Histories call two periods “winters” of AI. Choose one at the top of the chart and read down. The steps on each side are a list, not a chain of causes. Notice that money stands last on both sides, and that the sources disagree about it both times.

![Flow chart](../interactive/02-what-ran-out.json)

Sources, first winter: [Lighthill’s report, www.aiai.ed.ac.uk](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf); [Heilmeier and the budget, a history for the US defense agency, archive.org](https://archive.org/stream/DTIC_ADA239925/DTIC_ADA239925_djvu.txt); [the British council’s cut, spectrum.ieee.org](https://spectrum.ieee.org/freddy-robot-british-ai-winter); [the dates and the stop, a review of 2018, arxiv.org](https://arxiv.org/pdf/1803.10813). Second winter: [half the performance, archive.org](https://archive.org/stream/DTIC_ADA175456/DTIC_ADA175456_djvu.txt); [cheaper desktop computers, spectrum.ieee.org](https://spectrum.ieee.org/history-of-ai); [the maintenance costs and the stop, arxiv.org](https://arxiv.org/pdf/1803.10813); [R1’s rules, cdn.aaai.org](https://cdn.aaai.org/AAAI/1987/AAAI87-148.pdf); [Strategic Computing up to 1990, archive.org](https://archive.org/stream/DTIC_ADA241680/DTIC_ADA241680_djvu.txt). What lived on: [chess programs in 1975, archive.org](https://archive.org/stream/DTIC_ADA125318/DTIC_ADA125318_djvu.txt); [expert systems in 1990, archive.org](https://archive.org/stream/DTIC_ADA233124/DTIC_ADA233124_djvu.txt).

### Even the dates are disputed

Before you repeat a date, look at how far the histories differ. Read each row across.

| Question | One answer | Another answer |
| --- | --- | --- |
| When was the first winter? | [1974 to 1980](https://arxiv.org/pdf/1803.10813), or [to 1981](https://arxiv.org/pdf/2306.09145) | Cuts [in the late 1960s](https://arxiv.org/pdf/2109.01517), lasting until the 1980s |
| When was the second? | [1987 to 1993](https://arxiv.org/pdf/1803.10813) | A history of 2021 ends it [in the mid 1990s](https://arxiv.org/pdf/2109.01517), but ends the boom before it at the end of the 1990s. Both cannot be true |
| Did US money fall in the 1970s? | [Agencies abruptly stopped paying](https://arxiv.org/pdf/1803.10813), a review of 2018 | The defense agency’s AI budget as a whole [did not shrink](https://archive.org/stream/DTIC_ADA239925/DTIC_ADA239925_djvu.txt) under Heilmeier, from 1975 |

Guess: the first winter was less one fall in money than a change in who received it and for what purpose. The review of 2018 speaks against this guess.

Our own view is that a trade remains. When work multiplies with every step, faster hardware buys only a little more depth, though chess shows that this, with knowledge added, can be enough. Knowledge can cut the work itself, and then someone has to keep it up to date.

## Flash cards

The cards go over the words and the ideas of this lesson. Say your answer before you turn a card. A few things appear only here, such as R1’s savings and what became of Japan’s project.

![Flash cards](../interactive/02-flash-cards.json)

More sources: Forward or backward ([R1’s direction, cdn.aaai.org](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf)); Japan’s project ([a case for success, arxiv.org](https://arxiv.org/pdf/2201.10816); [goals not reached, arxiv.org](https://arxiv.org/pdf/1803.10813)).

## Check yourself

Eight questions run from the chess tree of 1950 to the money of the 1970s. Each has one right answer, and a short reason appears once you have chosen. If a reason surprises you, go back to the part of the lesson that it comes from.

![Quiz](../interactive/02-quiz.json)

More source: Money in the 1970s ([the review of 2018, arxiv.org](https://arxiv.org/pdf/1803.10813)).

Written with AI help. The facts come from notes that AI agents checked against quotations from their sources.

AI agents wrote and checked this. They run on models made by Anthropic, one of the companies in this story.

Facts looked up December 26, 2026.
