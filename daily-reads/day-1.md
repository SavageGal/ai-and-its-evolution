# Promise and proof: what the machines did when somebody checked

In 1958 the New York Times told its readers what the US Navy expected of a new machine. It would ["walk, talk, see,
write, reproduce itself, and be conscious of its existence"](https://arxiv.org/pdf/2104.12871). (The newspaper's own
page could not be opened for this read. The words come from a later paper that quotes them.)

The machine was called the perceptron. Here is what the version built in hardware, the Mark I, did by its inventor's own
account. It learned the 26 block letters of the alphabet, each in one fixed position, after seeing [each letter fifteen
times](https://patents.google.com/patent/US3287649A/en). With that, it was [nearly
full](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).

Between those two paragraphs lies the subject of this read. Again and again in the history of artificial intelligence,
or AI, somebody promised, somebody tested, and the test showed something smaller than the promise, or simply something
else. The tests are the better half of the story. They have numbers in them, and several were run by the people who had
made the machines.

A great deal is left out here. The full sections tell the rest: [first ideas](../detailed/01-first-ideas.md), and [rules
and winters](../detailed/02-rules-and-winters.md).

## A forecast with a test attached

In 1950 Alan Turing made a forecast about thinking machines, and he said how to check it.

An interrogator [exchanges typed
messages](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt) with two players in
another room, and has to say which is which. One of them is a machine. In about fifty years, Turing wrote, a machine
would be good enough at this to spoil the odds: after five minutes of questions, an average interrogator would pick
correctly [no more than 70 percent of the
time](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt).

He gave the hardware too: a store of [about 10⁹](https://arxiv.org/pdf/2310.20216v1), counted in what are now called
bits. That is 125 megabytes. The computer at Manchester then had room for [about
165,000](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt), so he was asking for
roughly six thousand of its stores. More speed was not on the list, because he thought the machines were [probably fast
enough already](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt). The hard part
would be [the program](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt).

His way around that was to write [the mind of a
child](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt) and then teach it. He had
tried this once, and he reported the result in the same paper: he [did not count it as a real
success](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt).

Five years later came a request for money. On August 31, 1955, the Rockefeller Foundation was asked for
[$13,500](https://archive.computerhistory.org/resources/access/text/2023/06/102720392-05-01-acc.pdf) by four men, [John
McCarthy, Marvin Minsky, Nathaniel Rochester and Claude
Shannon](https://archive.computerhistory.org/resources/access/text/2023/06/102720392-05-01-acc.pdf). They wanted to put
[ten people to work for two
months](https://archive.computerhistory.org/resources/access/text/2023/06/102720392-05-01-acc.pdf) at Dartmouth College.
According to IEEE Spectrum, their proposal [introduced the term "artificial
intelligence"](https://spectrum.ieee.org/70-years-of-artificial-intelligence).

Under it lay a conjecture, as they called it: any feature of intelligence can be pinned down in words so exact that [a
machine could be made to imitate
it](https://archive.computerhistory.org/resources/access/text/2023/06/102720392-05-01-acc.pdf). The promise for the
summer was more modest. With the right people, they thought, [real progress on one or more of the big
problems](https://archive.computerhistory.org/resources/access/text/2023/06/102720392-05-01-acc.pdf) was possible. The
authors also named an obstacle. Speed and memory might fall short, they granted, but the main trouble was that [nobody
could write programs that used the computers
fully](https://archive.computerhistory.org/resources/access/text/2023/06/102720392-05-01-acc.pdf).

Turing and the four authors, then, both pointed at the program. The next program in this story could adjust some of its
own numbers.

## The player that marked its own work

Arthur Samuel of IBM had a program that played checkers. A version that could learn was [ready in 1955 and went on
television in 1956](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt).

IBM says that its 701 computer, powerful for its time, [had too little memory to play every possible line
out](https://www.ibm.com/history/early-games). The program therefore looked a few moves ahead and [gave a score to each
position where it stopped](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt). The score was [a weighted
sum](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt): so much for being ahead in pieces, so much for other
features of the board. Those weights are what one of its two ways of learning changed. The other [stored positions with
their scores](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt).

To find better weights, Samuel let [two versions of the program play each other, game after
game](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt). After a move, the program checked an earlier score
against [what a search from the following position said](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt). The
search had seen further, so the weights were shifted toward its answer.

A control engineer will see the danger. The program is its own reference. If every position scores the same, the formula
never contradicts itself, and it is worth nothing. Samuel's protection was to [pin one weight, the one for a lead in
pieces](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt), so that this term could not drift. Even so, the
program could get worse the longer it played against itself, and he had to reach in and [zero its largest weight
himself](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt) before it improved again.

What did the games against people show? Fairly good amateurs found this version ["tricky but
beatable"](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt). The version he described in 1967 was clearly
stronger, and still [short of a master's play](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt). Earlier, in
1962, by IBM's account, Samuel's program won against [Robert Nealey, a checkers master in his own
description](https://www.ibm.com/history/early-games). IBM also says what came next: against people after that, its
[record was mixed](https://www.ibm.com/history/early-games). A single win makes a headline. A record is a measurement.

## A weight you could hear turning

Now to the machine in the headline. Frank Rosenblatt's perceptron learned from examples, with a teacher who knew the
right answers. The Mark I came out of [a laboratory in Buffalo, Cornell
Aeronautical](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt), in a program with [money from the US
Office of Naval Research](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). Its operators' manual [is
dated 1960](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).

For eyes it had [a square of 400 photocells, 20 on a side, where a camera would have its
film](https://patents.google.com/patent/US3287649A/en). From there, wires ran through [a large patch
panel](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt), with [random
connections](https://patents.google.com/patent/US3287649A/en), to [512
units](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) called A-units, for association. Each A-unit
adds up its inputs and [fires when the total is above a threshold](https://patents.google.com/patent/US3287649A/en). In
the last stage, each pulse is multiplied by a weight, and an R-unit, for response, adds up the products. Its answer is
[the sign of that sum, +1 or −1](https://patents.google.com/patent/US3287649A/en). There were [eight
R-units](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).

Learning happens only in this last stage, and the rule is short. If the answer is right, [change
nothing](https://patents.google.com/patent/US3287649A/en). If the answer was −1 and should have been +1, [every A-unit
that fired gets its weight raised by one fixed step](https://patents.google.com/patent/US3287649A/en). If it was wrong
the other way, [lower them by the same step](https://patents.google.com/patent/US3287649A/en).

A weight is then [the running total of all its corrections](https://patents.google.com/patent/US3287649A/en). In
hardware that calls for an integrator whose value can be read without being lost, and the Mark I used [potentiometers
driven by motors](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). Each correction turned a shaft a
little. A guess, from how such parts behave: the wiper stays where it is when the power goes off, so this was a
non-volatile analog memory.

![From left to right: a square of photocells with the letter E lit on it, a patch panel with tangled cords, four round A-units, four motors joined to four potentiometers, and an R-unit with two lamps. Below, a teacher judges the answer, and a line runs back to the motors.](../visuals/01-lesson-mark-one.svg)

*Follow the pink line at the bottom: a wrong answer comes back to the motors, and the motors turn the weights. The
drawing is simplified and shows 4 of the 512 A-units and 1 of the 8 R-units. Sources: [Rosenblatt's
patent](https://patents.google.com/patent/US3287649A/en) and [his report of
1961](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).*

The rule also came with a proof. If weights that solve the task exist, then the corrections [come to an end, wherever
the weights start](https://archive.org/stream/DTIC_AD0298258/DTIC_AD0298258_djvu.txt), and the machine has a solution.
Rosenblatt published this theorem, and admitted [gaps in his own first
proof](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). Others closed them. In 1962 Albert Novikoff,
of the Stanford Research Institute, presented [a proof that was very
short](https://archive.org/stream/DTIC_AD0298258/DTIC_AD0298258_djvu.txt). The small print is in the first word, "if".
When the units cannot express the answer, the theorem [promises
nothing](https://archive.org/stream/DTIC_AD0298258/DTIC_AD0298258_djvu.txt).

## The inventor reads his own meter

Rosenblatt had helped to raise the expectations. According to IEEE Spectrum, the New York paper quoted him too. He
called the machine ["the first device to think as the human brain"](https://spectrum.ieee.org/history-of-ai). In his
technical report of 1961 the tone is different. The reporters had behaved like ["a pack of happy
bloodhounds"](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt), and the perceptron was ["first and
foremost a brain model"](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).

That report is worth more than the headline, because it says where the machine stopped working. The 26 letters in one
position were fine. With two typefaces at once, it never did better than [about 85
percent](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). Shift a letter during a task as hard as
that, and the answer was [probably lost](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).

Another experiment sounds almost too good. The machine learned to separate E from X without a mistake, from a teacher
who gave [the wrong label 30 percent of the time](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).
Read the setup, though. This was [a different learning
rule](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt), one that [adjusts the weights at every
showing, right or wrong](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). The result says nothing
about how the famous rule copes with a bad teacher. And one skill, sorting squares from triangles wherever they stood,
was shown only [in a simulation on a computer](https://patents.google.com/patent/US3287649A/en), not on the Mark I.

He went on to list the faults of the simple kind of perceptron. The [number of
units](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) can grow too large, and so can [the amount of
training](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). Teach it shapes at the top of the picture,
and it [will not recognize their like at the bottom](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).
Show it a crowded scene, and it [has no way to pick out one
object](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).

He was as frank about the parts. Motor-driven potentiometers and the patch panel were ["intolerable solutions for very
large systems"](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). What he wanted was [low-cost wiring,
and an integrator cheap enough to mass-produce](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt), and
he expected them to come [from microelectronics](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).
There was a design for a Mark II, with [a magnetic
drum](https://archive.org/stream/cia-readingroom-document-cia-rdp78b04770a002300030029-4/cia-rdp78b04770a002300030029-4_djvu.txt)
at its center. It [stayed a
design](https://archive.org/stream/cia-readingroom-document-cia-rdp78b04770a002300030029-4/cia-rdp78b04770a002300030029-4_djvu.txt).

The missing hardware mattered to the people with the money. A US government memo of April 1963 deals with the use of
perceptrons to read aerial photographs. Two Navy offices, it says, [had to end their
support](https://archive.org/stream/cia-readingroom-document-cia-rdp78b04770a002300030035-7/cia-rdp78b04770a002300030035-7_djvu.txt),
since the hardware for it was nowhere in sight. Yet their own specialists, it adds, still saw [no more promising
approach in the
field](https://archive.org/stream/cia-readingroom-document-cia-rdp78b04770a002300030035-7/cia-rdp78b04770a002300030035-7_djvu.txt).

## Two critics bring a proof

A test shows what one machine did. A proof can say what no machine of its kind will do. Marvin Minsky, one of the four
who had signed the Dartmouth proposal, and Seymour Papert wrote such proofs for the perceptron. Their book is from 1969.
This read could not draw on its text, and rests on [their report of
1967](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt), which gave most of the results so far.

They asked what the learning theorem leaves out: how much must any one unit be able to see? Take the question whether
the number of dark points is odd, which engineers know as parity. Some unit then has to look at [the entire
picture](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt). If the units are plain AND gates, [every
possible one is needed](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt). For 20 points that makes
2²⁰, or 1,048,576. Leave out the empty one, which looks at no point and is always on, and in one solution that works the
largest weight is 524,288 times the smallest. A guess: no potentiometer can be set that finely.

A machine that takes the points one after another hardly notices the problem. It has to know where it is in the scan,
and beyond that, in a sense, [one bit is enough](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt). For
20 points that is one flip-flop and a five-bit counter.

Or ask whether a figure hangs together as a single piece. A perceptron whose units each look at a small patch [has no
way of knowing](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt).

This is easy to stretch too far. A paper of 2022 calls the usual tale of the weak perceptron [a "widespread
myth"](https://arxiv.org/pdf/2208.13778). The proofs are about units that each see part of the picture. Drop every limit
on the units, and [any sorting of pictures into two
classes](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) can be done, as Rosenblatt had shown. His
construction pays for it with [a unit for each picture there could
be](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). Nor were the critics against learning. They
wrote that they were [in favor of learning machines](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt),
and they gave Samuel's checkers program as a case where adjusting weights works, because [its units fit the
job](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt).

They did not prove that networks with more trained layers must fail. They had an "intuitive judgement" that extending
such networks to more layers ["is sterile"](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt). Whether
that was right they left open, as ["an important research
problem"](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt). A promise can be made in the negative,
too, and this one was honestly labeled as untested.

Did the book stop the research? In the usual account it [cooled interest](https://arxiv.org/pdf/2102.05242). In 1988 the
authors answered that [too little theory had nearly halted progress before the book](https://arxiv.org/pdf/2102.05242).
Jürgen Schmidhuber, a researcher in the field, objects that work [never stopped in the 1960s and 1970s, least of all in
countries where English is not the language](https://arxiv.org/pdf/2212.11279).

## The examiner from outside

Other programs did not learn at all. A person wrote the knowledge down, and the program searched through the possible
steps. The trouble with that had been worked out early, by Claude Shannon, another of the Dartmouth four.

In 1950 he took chess. A typical position offers [some 30 legal
moves](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf),
and a game runs to [about 40
moves](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf)
for each side. One move each gives about [a
thousand](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf)
possibilities. Forty such pairs give
[10¹²⁰](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf).
A machine that checked one line of play every microsecond would need [over 10⁹⁰
years](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf).

Faster hardware helps less than one would hope. Suppose a machine that looks at every branch is made a thousand times
faster. Looking one move further for both players takes about 900 times the work. The thousandfold gain has bought one
extra move each. This growth has a name, the combinatorial explosion.

In September 1971 Britain's Science Research Council turned to [the mathematician James
Lighthill](https://spectrum.ieee.org/freddy-robot-british-ai-winter), who did not work in AI, for a survey of it. He
gave [two months to reading](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf) and to [conversations and
letters with those who did](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf), and called the result
["highly personal"](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf).

He held it up against its promises. Nowhere in the field, he wrote, had the discoveries so far made ["the major impact
that was then promised"](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf). Its researchers [had not
reckoned with the explosion](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf). Automation succeeded [only
where a program was given plenty of knowledge about its
subject](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf). The best chess programs had reached the level of
an [experienced amateur](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf). He also doubted that AI was one
subject at all: the bridge that was meant to join automation to the study of the brain [had not
worked](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf).

A reply followed. On [May 9, 1973](https://spectrum.ieee.org/freddy-robot-british-ai-winter), John McCarthy, also of the
Dartmouth four, answered in a debate at the Royal Institution in London, and the BBC [showed it in
June](https://www.aiai.ed.ac.uk/events/lighthill1973/). McCarthy sided with Donald Michie of Edinburgh, for whom AI was
[a subject in its own right](https://spectrum.ieee.org/freddy-robot-british-ai-winter). McCarthy's written review of the
report could not be opened, so this account of his answer is incomplete.

What happened to the money is told in two ways. The council agreed with Lighthill, a history in IEEE Spectrum says, and
[AI and robotics lost much of their funding](https://spectrum.ieee.org/freddy-robot-british-ai-winter). In Michie's
laboratory [three people were left, himself among them](https://spectrum.ieee.org/freddy-robot-british-ai-winter). An
American history reports something else: a large grant for AI [was turned down by a committee that Lighthill
led](https://archive.org/stream/DTIC_ADA239925/DTIC_ADA239925_djvu.txt). These may be two separate decisions. No table
of the sums was found.

## The question nobody could answer

In the United States one project had a target that could be measured. A computer was to follow connected speech, made
from [a stock of 1,000 words](https://archive.org/stream/DTIC_ADA066161/DTIC_ADA066161_djvu.txt). A system called Harpy
got there, broadly. It understood [95 percent of 184 sentences from five speakers
correctly](https://archive.org/stream/DTIC_ADA066161/DTIC_ADA066161_djvu.txt), with [a tightly limited
grammar](https://archive.org/stream/DTIC_ADA066161/DTIC_ADA066161_djvu.txt). That was no cheating, since the goal [had
allowed an artificial grammar](https://archive.org/stream/DTIC_ADA066161/DTIC_ADA066161_djvu.txt).

So a promise was made, tested and more or less kept. What did the test prove? A review of 1979 warned that a test with
about a hundred sentences [shows a system only in
part](https://archive.org/stream/DTIC_ADA066161/DTIC_ADA066161_djvu.txt). And the project's second phase [never took
place](https://archive.org/stream/DTIC_ADA239925/DTIC_ADA239925_djvu.txt). Among the reasons given was that [the first
had shown too little](https://archive.org/stream/DTIC_ADA239925/DTIC_ADA239925_djvu.txt).

In 1975 the US defense research agency, ARPA, got a new director, George Heilmeier. He put the same demand to every
research program: [what is new in it, and how will success be
measured?](https://archive.org/stream/DTIC_ADA239925/DTIC_ADA239925_djvu.txt) "For AI", he recalled, ["I didn't get any
answers"](https://archive.org/stream/DTIC_ADA239925/DTIC_ADA239925_djvu.txt).

Then he stopped the money, one might expect. Here the sources part. A review of 2018 says that the agency and others
[abruptly stopped paying](https://arxiv.org/pdf/1803.10813). The history written for the agency reports [no drop in
total AI spending](https://archive.org/stream/DTIC_ADA239925/DTIC_ADA239925_djvu.txt) in his time, only a shift away
from basic research and toward applications. Histories speak of an AI winter in the 1970s, but even its dates are in
dispute: one source gives [1974 to 1980](https://arxiv.org/pdf/1803.10813), another has cuts [in the late
1960s](https://arxiv.org/pdf/2109.01517). A guess: what changed was mainly who got the money and what they got it for,
and less how much there was. The review of 2018 speaks against that guess.

## Fifty orders on the table

The next promise was smaller. Nobody asked for a mind. Digital Equipment Corporation let customers choose the parts of
its VAX-11/780 computer, and each order needed a plan of where the parts would go.

John McDermott of Carnegie-Mellon University wrote a program for this, called R1. It is an expert system: a store of
rules taken from people who know the job, each of the form "if these conditions hold, do this". R1 took [a customer's
order and returned diagrams](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf) of where everything went. By 1980 its [772
rules](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf) covered [420
components](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf).

After each rule, [about three others, on average, could come next](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf). That
is a small tree beside chess, but an average order took [1,056 rule
firings](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf), and a blind search would have drowned. R1 mostly did not
search. Its conditions held enough knowledge to pick the right step each time, and in McDermott's words ["false paths
are never generated"](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf). There was [one
exception](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf): for the modules on one of the machine's buses, it sometimes
had to try several orders.

![On the left, one chess position branches into 30 moves and then into 900 positions. On the right, a tree in which three rules could follow at each step, but only one branch, drawn in green, is taken.](../visuals/02-lesson-search-tree.svg)

*Compare the two sides: on the left every branch is looked at, on the right knowledge picks one. Which branch is green
is only an illustration, and the exception for the bus modules is not drawn. Sources: [Shannon,
1950](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf)
and [McDermott, 1980](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf).*

The average order took [2.5 minutes of processor time](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf). Divide by 1,056
and each firing comes to 142 milliseconds, which fits the [about 150](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf)
that McDermott gives for one cycle.

The test was plain: [50 orders, and six experts to check them](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf). The
experts turned up [12 mistakes in the program's knowledge](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf). These were
repaired, the orders were run again, and [every one came out right](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf). When
McDermott wrote his paper, the count stood at [more than 500 orders](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf). The
account is McDermott's own, and [Digital supported his work](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf), so it is
not an outside test. But it states the sample, the judges and the faults.

The success stories that followed are harder to check. R1 saved Digital [about $18 million a
year](https://archive.org/stream/DTIC_ADA175456/DTIC_ADA175456_djvu.txt), according to an author of 1985, quoted in a US
Air Force review of 1986. Digital's own calculation was not found. A history of 2021 speaks instead of [$40 million in
extra revenue over almost four years](https://arxiv.org/pdf/2109.01517), and revenue is not a saving.

Time ran a longer test than the six experts could. By 1987 the program had [6,200
rules](https://cdn.aaai.org/AAAI/1987/AAAI87-148.pdf) and knew [about 20,000
parts](https://cdn.aaai.org/AAAI/1987/AAAI87-148.pdf). In any one year, [about half of the rules were
changed](https://cdn.aaai.org/AAAI/1987/AAAI87-148.pdf). The paper that reports this has two authors from Digital and
one from Yale. They warned that a tidy rule set can end up, after years of this, as ["a rat's nest of special
rules"](https://cdn.aaai.org/AAAI/1987/AAAI87-148.pdf). The program had passed its test. Keeping it right was a job
without an end.

## Big targets, ordinary chips

In the 1980s the promises grew again. In 1982 Japan's trade ministry [launched a
project](https://arxiv.org/pdf/2201.10816) to make the country's computer industry stronger. It was called the Fifth
Generation, and it was meant to produce large parallel machines for AI, [with logic as their programming
language](https://arxiv.org/pdf/2201.10816). The target read like a specification: [about 1,000
processors](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt)
and [100 million to 1 billion logical
inferences](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt),
or steps of reasoning, in a second.

By March 1992 a machine with 256 processors was [only starting on its test
programs](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt).
At its peak, its builders expected, it would pass [100 million inferences a
second](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt).
Real programs, they said, [might run far
slower](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt).

Had it failed? That depends on who is asked. Kazuhiro Fuchi, who directed the research, claimed that it had [met or
passed his own
expectations](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt)
and that critics were judging [an exaggerated
image](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt).
A review of 2018 has Japan ending the payments over [goals that were missed](https://arxiv.org/pdf/1803.10813). A
history of the language Prolog, from 2022, finds that [one can argue for success](https://arxiv.org/pdf/2201.10816).

America already had special hardware of its own. The Lisp machine, described in a report from MIT in 1977, was [a
personal computer](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt) for Lisp, one of the two languages
that AI workers [usually chose until the mid 1990s](https://arxiv.org/pdf/2009.06489). Then ordinary computers set it a
test. In 1985 a Lisp machine cost [$55,000](https://archive.org/stream/DTIC_ADA175456/DTIC_ADA175456_djvu.txt). By the
account of the Air Force review, new personal computers with a 32-bit processor reached [about half its
performance](https://archive.org/stream/DTIC_ADA175456/DTIC_ADA175456_djvu.txt), and that was already enough.

Why did the boom end? IEEE Spectrum names cheaper ordinary computers [as the reason the market
crashed](https://spectrum.ieee.org/history-of-ai). The review of 2018 adds [high maintenance
costs](https://arxiv.org/pdf/1803.10813), which fits the rules that changed every year at Digital. It also says that the
US agency, by then called DARPA, [stopped its large program, Strategic Computing](https://arxiv.org/pdf/1803.10813), but
gives no date. A history of the agency up to 1990 [reports no
end](https://archive.org/stream/DTIC_ADA241680/DTIC_ADA241680_djvu.txt).

The method outlived the boom. A US Navy laboratory reported in 1990 that many expert systems were now home-made, on
cheap computers, by [engineers and scientists with no training in the
craft](https://archive.org/stream/DTIC_ADA233124/DTIC_ADA233124_djvu.txt).

## The match

Chess has perhaps the cleanest test in this story, because the other side of the board does its best to make the machine
fail.

Shannon had advised a chess program to choose the lines worth following, so that it ["does not waste its time in totally
pointless
variations"](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf).
In 1996 IBM's chess computer met the world champion, Garry Kasparov, and [Kasparov
won](https://www.ibm.com/history/deep-blue). In the view of its designer, Feng-hsiung Hsu, [raw speed had apparently
fallen
short](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf).
So the chip was also meant to hold [as much knowledge of chess as there was room
for](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf).

The machine of 1997, Deep Blue, had [480 chess
chips](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf)
beside 30 ordinary processors. In a search twelve half-moves deep, a half-move being a move by one side, software did
[eight](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf)
and the chips [the other
four](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf),
where [over 99 percent of the
positions](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf)
are. Each chip was good for [2 to 2.5 million positions in a
second](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf),
which for 480 makes about a billion. The whole machine sustained [200
million](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf),
about a fifth of that. Any engineer who has set a peak figure beside a measured one will nod.

In [May
1997](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf)
it beat Kasparov, [3.5 to
2.5](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf).
The explosion had not gone away. It had been met with a great deal of hardware and a good deal of knowledge, in one game
with fixed rules. That is what the match proved, and it is a lot. It did not prove that the machine could do anything
else.

## What a test can carry

Put the results side by side. The Mark I learned 26 letters, and lost its grip with a second typeface. Samuel's program,
by IBM's account, beat Robert Nealey and then had a mixed record. Harpy broadly met its target, with 184 sentences and a
limited grammar. R1, by its author's account, got 50 orders out of 50 on the second run. By 1987 about half its rules
changed every year. Deep Blue won by one point.

None of these is simply a failure. Each is a result with its conditions attached, and without the conditions it says
more than the test did. That the Mark I learned 26 letters in a fixed position is a result. That it learned to read
would be a promise.

The money did not simply follow the proofs either. The Navy offices gave up on the aerial photographs while their own
specialists still believed in the method. The speech project broadly met its goal and did not get its second phase.
About some of the reasons the sources still disagree.

One habit from these decades has not aged: Heilmeier's question. What is new in it, and how will success be measured?

Here is something to think about, then. Take the last impressive claim you heard about a machine, any machine. If you
had fifty orders and six experts, what would you put on the table to test it, and which condition would you check first?

Written with AI help. The facts come from notes that AI agents checked against quotations from their sources.

AI agents wrote and checked this. They run on models made by Anthropic, one of the companies in this story.

Facts looked up December 26, 2026.
