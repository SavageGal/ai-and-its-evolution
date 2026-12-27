# First ideas: machines that change themselves

**In short:** In 1943 two researchers showed that a net of on-off nerve cells can do logic.
Their net was fixed: a person had to choose every connection. In the 1950s others let the machine
adjust itself. Arthur Samuel's checkers program tuned the weights of its own scoring formula.
Frank Rosenblatt's perceptron tuned weights after each mistake, and his Mark I kept those weights
as the positions of motor-driven potentiometers. It learned to tell the letters of the alphabet apart, in a fixed position.
In 1958 the New York Times had written of a machine that would walk and be conscious. Marvin Minsky and Seymour Papert then
proved that some easy-looking questions are out of reach for a perceptron whose units each see
only part of the picture. They did not prove that every network has this limit.

## 1943: a nerve cell as a logic gate

Warren McCulloch and Walter Pitts reduced the nerve cell to
[an all-or-none element](https://archive.org/stream/a-logical-calculus-of-ideas-immanent-in-nervous-activity/A%20Logical%20Calculus%20of%20Ideas%20Immanent%20in%20Nervous%20Activity_djvu.txt).
It fires when [a set number of its inputs are active together](https://archive.org/stream/a-logical-calculus-of-ideas-immanent-in-nervous-activity/A%20Logical%20Calculus%20of%20Ideas%20Immanent%20in%20Nervous%20Activity_djvu.txt).
An inhibitory input is a veto: [while it is active, the cell stays silent](https://archive.org/stream/a-logical-calculus-of-ideas-immanent-in-nervous-activity/A%20Logical%20Calculus%20of%20Ideas%20Immanent%20in%20Nervous%20Activity_djvu.txt).
The only delay that counts is [the one at the synapse](https://archive.org/stream/a-logical-calculus-of-ideas-immanent-in-nervous-activity/A%20Logical%20Calculus%20of%20Ideas%20Immanent%20in%20Nervous%20Activity_djvu.txt),
the junction between two cells. To a hardware engineer this is clocked threshold logic.

*Worked example.* Give each input two synapses and set the threshold at 2. One active input
is enough, so the cell is an OR gate. Give each input one synapse instead, and both must be active:
an AND gate. An excitatory input A with an inhibitory input B gives "A and not B". Three cells make
an exclusive-or: one computes "A and not B", one "B and not A", and an OR cell joins them. The answer
arrives two synaptic delays after the inputs.

How much could such a net compute? Without feedback, every net can be described
[in the logic of propositions](https://archive.org/stream/a-logical-calculus-of-ideas-immanent-in-nervous-activity/A%20Logical%20Calculus%20of%20Ideas%20Immanent%20in%20Nervous%20Activity_djvu.txt);
nets with loops need [heavier logical tools](https://archive.org/stream/a-logical-calculus-of-ideas-immanent-in-nervous-activity/A%20Logical%20Calculus%20of%20Ideas%20Immanent%20in%20Nervous%20Activity_djvu.txt).
With a tape, scanners and a means of moving them, the authors said, a net reaches
[the numbers a Turing machine can compute, and no others](https://archive.org/stream/a-logical-calculus-of-ideas-immanent-in-nervous-activity/A%20Logical%20Calculus%20of%20Ideas%20Immanent%20in%20Nervous%20Activity_djvu.txt).
A Turing machine is the standard paper model of a general computer. Without the tape, a net with loops
manages [only part of that range](https://archive.org/stream/a-logical-calculus-of-ideas-immanent-in-nervous-activity/A%20Logical%20Calculus%20of%20Ideas%20Immanent%20in%20Nervous%20Activity_djvu.txt).

**Could it learn?** Not by itself. One of the paper's working assumptions is that
[the wiring never changes](https://archive.org/stream/a-logical-calculus-of-ideas-immanent-in-nervous-activity/A%20Logical%20Calculus%20of%20Ideas%20Immanent%20in%20Nervous%20Activity_djvu.txt).
The authors knew that learning seems to need
[lasting alterations in the net](https://archive.org/stream/a-logical-calculus-of-ideas-immanent-in-nervous-activity/A%20Logical%20Calculus%20of%20Ideas%20Immanent%20in%20Nervous%20Activity_djvu.txt).
They proved that a synapse which changes can be swapped for
[a loop in a fixed net](https://archive.org/stream/a-logical-calculus-of-ideas-immanent-in-nervous-activity/A%20Logical%20Calculus%20of%20Ideas%20Immanent%20in%20Nervous%20Activity_djvu.txt),
which remembers by circulating a pulse. They added that this was
[a formal match, not an explanation of real learning](https://archive.org/stream/a-logical-calculus-of-ideas-immanent-in-nervous-activity/A%20Logical%20Calculus%20of%20Ideas%20Immanent%20in%20Nervous%20Activity_djvu.txt).
Rosenblatt later pointed out the weakness: under these assumptions, memory is lost
[once all activity stops](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). The net offers
circulating bits, but no non-volatile weight, and no rule that says what to change after a mistake.

## 1950: Turing asks for a child, not an adult

Alan Turing began with "Can machines think?" and set the question aside as
["too meaningless to deserve discussion"](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt).
He put a game in its place. An interrogator in another room
[exchanges typed messages](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt)
with two hidden players and must say which is which. In the version that matters here, one player is a machine.

His forecast was precise. In about fifty years, a machine with
[a store of about 10⁹](https://arxiv.org/pdf/2310.20216v1) would play so well that an average interrogator
would have [at most a 70 per cent chance](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt)
of naming the players correctly after five minutes. He measured a store by
[the base-two logarithm of its number of states](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt),
which is to say in bits. The Manchester computer of his day held
[about 165,000](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt).

*Worked example.* 10⁹ bits ÷ 8 = 125 million bytes, or 125 MB. 10⁹ ÷ 165,000 ≈ 6,000. He was asking for
about six thousand Manchester stores, not for a faster processor: he thought the speed of the machines was
[probably high enough already](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt).

The hard part, in his view, was [the program](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt). At his own pace, he reckoned,
some sixty people might write it in the fifty years, but only
[if nothing they wrote had to be thrown away](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt). So he proposed a shortcut: program
[the mind of a child](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt),
then educate it. Three of his remarks on learning machines stand out.

- **Reward and punishment.** The machine should make an action
  [less likely after a punishment signal](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt)
  and [more likely after a reward](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt).
  He warned that such signals carry little information, and wanted
  [a second channel for orders in a language](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt).
- **The teacher cannot see inside.** Whoever trains the machine will often
  [not know what goes on in it](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt).
- **No certainty.** What has been learned
  [never gives a fully reliable result](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt).

He had tried one child-machine and
[did not count the experiment as a real success](https://archive.org/stream/MIND--COMPUTING-MACHINERY-AND-INTELLIGENCE/MIND_djvu.txt).

## 1955: what the Dartmouth proposal promised

On 31 August 1955 [John McCarthy, Marvin Minsky, Nathaniel Rochester and Claude Shannon](https://archive.computerhistory.org/resources/access/text/2023/06/102720392-05-01-acc.pdf)
asked the Rockefeller Foundation for [$13,500](https://archive.computerhistory.org/resources/access/text/2023/06/102720392-05-01-acc.pdf).
The plan was [ten people for two months](https://archive.computerhistory.org/resources/access/text/2023/06/102720392-05-01-acc.pdf)
at Dartmouth College in the summer of 1956. According to IEEE Spectrum, the document
[introduced the term "artificial intelligence"](https://spectrum.ieee.org/70-years-of-artificial-intelligence).

It rests on a guess that its authors called a conjecture: every feature of intelligence, learning included, can be
[described so exactly that a machine can imitate it](https://archive.computerhistory.org/resources/access/text/2023/06/102720392-05-01-acc.pdf).
Four goals follow: machines that
[use language, form concepts, solve problems then left to people, and improve themselves](https://archive.computerhistory.org/resources/access/text/2023/06/102720392-05-01-acc.pdf).
The promise itself is narrower than it is often made to sound. A summer's work by a well-chosen group could
[move at least one of these problems well forward](https://archive.computerhistory.org/resources/access/text/2023/06/102720392-05-01-acc.pdf). It did not promise a thinking machine by autumn.

The authors conceded that computers might be too slow and too small,
but said the main obstacle was
[that nobody could write programs to use them fully](https://archive.computerhistory.org/resources/access/text/2023/06/102720392-05-01-acc.pdf).
And Minsky wrote that a machine trained by trial and error is
[not difficult to design](https://archive.computerhistory.org/resources/access/text/2023/06/102720392-05-01-acc.pdf).
Without a way to form abstractions from what it senses, though, it would
[learn far too slowly to get far](https://archive.computerhistory.org/resources/access/text/2023/06/102720392-05-01-acc.pdf)
in a complicated world.

## Samuel's checkers program: learning as tuning a formula

Arthur Samuel wrote a checkers program in 1947, while he was
[teaching at the University of Illinois](https://archive.computerhistory.org/resources/access/text/2017/11/102655529-05-01-acc.pdf).
At IBM he reworked it for [the new 701 computer](https://archive.computerhistory.org/resources/access/text/2017/11/102655529-05-01-acc.pdf);
Sutton and Barto's textbook dates that program to [1952](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt). A version that learned was
[ready in 1955 and shown on television in 1956](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt).
The program behind his well-known paper of 1959 ran on
[an IBM 704](https://cdn.aaai.org/Workshops/1996/WS-96-03/WS96-03-001.pdf).

The machine and its limit: IBM says that the 701, powerful for its time,
[lacked the memory to follow every line of play to the end](https://www.ibm.com/history/early-games).
So the program looked a few moves ahead and
[scored the positions where it stopped](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt).
It then worked backwards, assuming that
[each side picks its own best move](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt).
The score was [a weighted sum of features](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt)
of the board. It improved in two ways, described here from the same textbook,
because Samuel's paper could not be opened.

**Rote learning.** The program stored
[each position it met, with the score that the search had returned](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt).
If the position came up again at the edge of a later search, the stored score already contained the earlier look-ahead,
so the new search [reached deeper at no extra cost in moves examined](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt).
Engineers would call it a cache. It helped [mostly in openings and endgames](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt).

**Learning by generalisation.** Samuel had
[two versions of the program meet in game after game](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt).
After each move it compared its score for a position with
[the score that a search from its next position gave](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt).
The search had looked further, so its number was treated as the better one, and the weights moved towards it.

*Worked example, with invented numbers.* Score = 4 × (pieces ahead) + 1 × (free moves). With 1 piece ahead and 2 free moves
the score is 4 × 1 + 1 × 2 = 6. One move by each side later, the search says 9. The error is +3. If the second weight
goes from 1 to 2, the score becomes 4 × 1 + 2 × 2 = 8, which is closer to 9. That is only the principle:
[the practical limits of computing made the real procedure more involved](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt).

There is a trap here. A formula that gives every position the same score agrees perfectly with itself and is useless.
Samuel's safeguard was to [fix the weight for being ahead in pieces](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt),
so that this weight never learned. It was not a full cure: he saw long self-play make the program worse, and
[reset its largest weight to zero by hand](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt)
to get it moving again.

**How good was it?** Fairly good amateurs called the generalising version
["tricky but beatable"](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt). The version that he described in 1967 was clearly stronger, but
[did not play like a master](https://archive.org/stream/rlbook2018/RLbook2018_djvu.txt). IBM says that the program beat
[Robert Nealey, who called himself a checkers master, in 1962](https://www.ibm.com/history/early-games),
and that [its record against people after that was mixed](https://www.ibm.com/history/early-games).

## The perceptron's learning rule, step by step

Rosenblatt's elementary perceptron has [three layers](https://patents.google.com/patent/US3287649A/en).

1. **S-units** sense. Each passes on a signal if [its input is above a threshold](https://patents.google.com/patent/US3287649A/en).
2. **A-units** associate. Each adds up the S-units wired to it and
   [sends a pulse if the sum passes its threshold](https://patents.google.com/patent/US3287649A/en). These connections are
   [fixed](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt), at [+1 or −1](https://patents.google.com/patent/US3287649A/en), and
   [usually made at random](https://patents.google.com/patent/US3287649A/en).
3. **The R-unit** responds. It adds the A-units' signals, each multiplied by a weight, and answers
   [+1 or −1 according to the sign](https://patents.google.com/patent/US3287649A/en).

Only the last set of weights learns. The rule needs a teacher who knows the right answer:

- Right answer: [change nothing](https://patents.google.com/patent/US3287649A/en).
- Answer −1, should be +1: [raise the weight of every active A-unit by a fixed step](https://patents.google.com/patent/US3287649A/en).
- Answer +1, should be −1: [lower those weights by the same step](https://patents.google.com/patent/US3287649A/en).
- Show the next pattern, and [keep every pattern coming back](https://patents.google.com/patent/US3287649A/en).

*Worked example.* Three A-units, all weights 0, step 1. A sum of exactly 0 counts as a mistake. Pattern P switches on
A-units 1 and 2 and should give +1. Q switches on 2 and 3 and should give −1. R switches on 1 and 3 and should give +1.

| Shown | Sum before | Wanted | Action | Weights after |
| --- | --- | --- | --- | --- |
| P | 0 + 0 = 0 | + | raise 1 and 2 | 1, 1, 0 |
| Q | 1 + 0 = 1 | − | lower 2 and 3 | 1, 0, −1 |
| R | 1 − 1 = 0 | + | raise 1 and 3 | 2, 0, 0 |
| P | 2 + 0 = 2 | + | none | 2, 0, 0 |
| Q | 0 + 0 = 0 | − | lower 2 and 3 | 2, −1, −1 |
| R | 2 − 1 = 1 | + | none | 2, −1, −1 |
| P | 2 − 1 = 1 | + | none | 2, −1, −1 |
| Q | −1 − 1 = −2 | − | none | 2, −1, −1 |

All three are now right, after four corrections. Nobody chose the weights 2, −1, −1.

Will it always end? Yes, on one condition. If some set of weights solves the task, the rule finds a solution
[after a finite number of corrections, whatever the starting weights](https://archive.org/stream/DTIC_AD0298258/DTIC_AD0298258_djvu.txt).
Rosenblatt published the theorem, and admitted that
[his first proof was not rigorous](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). Others repaired it, and
Albert Novikoff of the Stanford Research Institute gave
[a very short proof](https://archive.org/stream/DTIC_AD0298258/DTIC_AD0298258_djvu.txt) in
[a talk in April 1962](https://archive.org/stream/DTIC_AD0298258/DTIC_AD0298258_djvu.txt), issued as a report in January 1963. The condition is the whole story:
the theorem [promises nothing if the units cannot express the answer](https://archive.org/stream/DTIC_AD0298258/DTIC_AD0298258_djvu.txt).

*Worked example of an impossible task.* Let the A-units be A, B and one that is always on, with weights a, b and c.
Exclusive-or asks for a + c > 0 and b + c > 0, so a + b + 2c > 0. It also asks for c < 0 and a + b + c < 0, so
a + b + 2c < 0. Both cannot hold. Add one A-unit that fires only when A and B are both on, and the weights
2, 2, −1 and −4 solve it.

## The Mark I: weights turned by motors

The Mark I was built at [the Cornell Aeronautical Laboratory in Buffalo](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt),
in a programme [paid for by the US Office of Naval Research](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).
The [Rome Air Development Center](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) helped with the machine's development.
Charles Wightman and Francis Martin [did most of the engineering, and John Hay ran the experiments](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).
Its [operators' manual](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) is dated 1960.

| Part | In the Mark I |
| --- | --- |
| Sensors | [400 photocells, 20 × 20, in the focal plane of a camera](https://patents.google.com/patent/US3287649A/en) |
| Sensor wiring | [A large patch panel](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt), with [random connections](https://patents.google.com/patent/US3287649A/en) |
| A-units | [512](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) |
| Weights | [Potentiometers driven by motors](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) |
| R-units | [Eight, each with two states](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) |

![From left to right: a square of photocells with the letter E lit on it, a patch panel with tangled cords, four round A-units, four motors joined to four potentiometers, and an R-unit with two lamps. Below, a teacher judges the answer, and a line runs back to the motors.](../visuals/01-lesson-mark-one.svg)

*Simplified: 4 of the 512 A-units and 1 of the 8 R-units, with invented wiring and lamps. Sources: [Rosenblatt's report](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt), [his patent](https://patents.google.com/patent/US3287649A/en).*

IEEE Spectrum speaks instead of [about 1,000 "neurons"](https://spectrum.ieee.org/history-of-ai).
The table follows Rosenblatt's own report and patent. The patent does not name
the Mark I, but its counts of A-units and R-units match the report's.

Why a motor? The rule adds and subtracts equal steps, so a weight is
[the running total, over time, of the corrections it received](https://patents.google.com/patent/US3287649A/en). The part must therefore be
an integrator that can be read while it holds its value. A motor on a potentiometer does this: each correction turns the shaft a little.
Guess, from how such parts behave: the position of the wiper is the weight, because it sets what share of the signal passes, and it stays put
with the power off, which made the part a non-volatile analogue memory.

The limit is just as plain. Rosenblatt called both the motor-driven potentiometers and the patch panel
["intolerable solutions for very large systems"](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). He wanted
[a cheap integrator fit for mass production, and cheap wiring](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt), and
expected [microelectronics to supply them](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).
By 1961 two groups had already developed [magnetic integrators](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) for perceptrons whose active weights all change by the same amount. He saw them as
[a possible stopgap](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). A Mark II, built around
[a magnetic drum](https://archive.org/stream/cia-readingroom-document-cia-rdp78b04770a002300030029-4/cia-rdp78b04770a002300030029-4_djvu.txt), was designed and
[never built](https://archive.org/stream/cia-readingroom-document-cia-rdp78b04770a002300030029-4/cia-rdp78b04770a002300030029-4_djvu.txt).

## What was claimed, and what was shown

**The press.** After Rosenblatt and the Navy's research office [presented the project together in 1958](https://arxiv.org/pdf/2102.05242), the New York Times wrote that the Navy expected its machine to
["walk, talk, see, write, reproduce itself, and be conscious of its existence"](https://arxiv.org/pdf/2104.12871).
The words reach this page through a later paper, because the newspaper's own page could not be opened. A paper in Tulsa preferred
["Frankenstein Monster"](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).

**Rosenblatt.** He was not only a victim of headlines. The same New York paper, says IEEE Spectrum, quoted him as saying that this would be
["the first device to think as the human brain"](https://spectrum.ieee.org/history-of-ai). His patent, filed in 1963, forecasts that a perceptron with ears
should recognise spoken digits [about as reliably as a person](https://patents.google.com/patent/US3287649A/en).
In his technical report of 1961 he was more careful. He compared the reporters to
["a pack of happy bloodhounds"](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt), and called the perceptron
["first and foremost a brain model"](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).

**What was shown,** by his own account:

- The Mark I learned all 26 block letters in a fixed position, after seeing
  [each one fifteen times](https://patents.google.com/patent/US3287649A/en). This was
  [about as much as it could hold](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).
- With two typefaces at once it failed: [about 85 per cent was the best result](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).
  In a task that hard, moving a letter was [likely to destroy the answer](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).
- Trained by [another rule](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt), it learned to tell E from X perfectly although
  [30 per cent of the teacher's labels were wrong](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).
  That rule [changes the weights at every showing, whether or not the answer was wrong](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).
  So the test does not show how the error-correction rule copes with wrong labels.
- Telling squares from triangles in any position was shown
  [in a computer simulation](https://patents.google.com/patent/US3287649A/en), not on the machine.

He also listed what elementary perceptrons lack. They may need
[too many units](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) and
[too much training](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). They generalise poorly: trained on shapes in the upper half of the
picture, one [does not know similar shapes in the lower half](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).
And in a crowded scene they [cannot attend to one object at a time](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).
Much of the later criticism is already here, from the inventor, in 1961.

## What Minsky and Papert proved, and what they did not

The book *Perceptrons* appeared in 1969. Its text could not be opened for this section, so this part uses
[the authors' report of 1967](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt), which they presented as
[most of their results so far, with the full book to follow](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt),
and what later authors quote or say about the book.

They asked a question that the learning theorem skips: how much of the picture must a single A-unit see?
They called the largest number of points that any unit looks at
[the order of the perceptron](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt). The order of a question is
[the smallest order with which a perceptron can answer it](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt).

**Parity.** Is the number of dark points odd? Some unit must see
[the entire picture](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt). Exclusive-or is the smallest case, with
[order 2](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt). If the units are simple AND gates, called masks,
[every possible mask is needed](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt), and
[the weights grow exponentially](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt) with the number of points a mask covers.

*Worked example.* With 20 points there are 2²⁰ = 1,048,576 masks, counting the empty one, which is always on. In one solution that works, a mask on k points has a weight of size 2ᵏ, and
the sign alternates: plus for odd k, minus for even k. Leaving out the empty mask, the sizes
then run from 2 on one point to 1,048,576 on all twenty, a ratio of 2¹⁹ = 524,288. Guess: that is far finer than a potentiometer can be set. The authors
judged it [impractical to use masks for questions like parity](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt). For certain questions, they said,
[no simple analogue store could hold the range of weights](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt) once a picture has more than about 20 points.
A serial machine does the job by scanning the points one by one. [Besides its place in the scan](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt), it needs, in a sense, only
[a single bit](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt). That is one flip-flop and, for 20 points, a five-bit counter.

**Connectedness.** Is the figure in one piece? If each unit sees only a small patch, a perceptron
[cannot tell](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt). If units may be wired to distant points, they still need very many: on a
[100 × 100 grid whose edges wrap round, more than 800 points for some unit](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt).

*Worked example of the first proof.* Take a figure with two ends, so far apart that no unit sees both. Changing either end alone
joins the figure up; changing both separates it again. Let a score above 0 mean "connected", and let the
unchanged, disconnected figure score −1. If one change must lift the score to +1, it adds 2. The other change also adds 2. Together they give
−1 + 2 + 2 = +3, so the perceptron says "connected" and is wrong. The two effects simply add, because no unit can see that both happened.

![Four panels show three bars joined at their ends, with a circle at each end for all that one unit can see. Unchanged: two pieces, score −1, right. Left end changed: one piece, +1, right. Right end changed: one piece, +1, right. Both changed: two pieces again, but the score is +3, which is wrong.](../visuals/01-lesson-two-ends.svg)

*The worked example as a picture, with an invented figure and invented scores. Source of the proof: [the authors' report of 1967](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt).*

**What was not proved.**

- *Not that perceptrons in general are weak.* With no limit on its A-units, a perceptron exists for
  [every way of sorting the pictures into two classes](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt), as Rosenblatt had proved. The price is size: his construction uses
  [one unit for each possible picture](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). A paper of 2022 calls the usual story of the weak perceptron
  [a "widespread myth"](https://arxiv.org/pdf/2208.13778).
- *Not that machines cannot learn.* The authors wrote that they were
  [in favour of learning machines](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt). Adjusting weights can work well, they said, when the units
  [suit the task, as in Samuel's checkers player](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt).
- *Not that networks with more trained layers must fail.* Here the book gave an opinion and asked for it to be tested. The authors' "intuitive judgement" was that the extension to many layers
  ["is sterile"](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt), but they called it
  ["an important research problem"](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt) to confirm or reject this. Rosenblatt had already tried
  [passing corrections back to an earlier layer](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt), by a rule that
  [relied on chance](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). Section 3 returns to this under "Who had it first?".

**Did the book stop the research?** Sources disagree. The usual account says that it
[cooled interest in perceptrons and their deeper relatives](https://arxiv.org/pdf/2102.05242). In 1988 the authors replied that progress had
[already almost stopped, for lack of theory](https://arxiv.org/pdf/2102.05242). Jürgen Schmidhuber, himself a researcher in the field, rejects the idea that work ceased, and says that research
[went on through the 1960s and 1970s, above all outside the English-speaking world](https://arxiv.org/pdf/2212.11279).
One document points to trouble before the book. A US government memo of April 1963, about using perceptrons to read aerial photographs, says that two Navy offices
[could no longer support that work](https://archive.org/stream/cia-readingroom-document-cia-rdp78b04770a002300030035-7/cia-rdp78b04770a002300030035-7_djvu.txt), because no hardware was in sight.
The same memo says that specialists at both offices still thought it
[the most promising line in its field](https://archive.org/stream/cia-readingroom-document-cia-rdp78b04770a002300030035-7/cia-rdp78b04770a002300030035-7_djvu.txt).

Guess, from these sources: the ideas of 1969 lacked two things, a dependable way to train more than one layer, and hardware in which very many weights could be made and wired cheaply.

---

Written with AI help. A second AI agent compared every logged claim that has a source with the quotation and the text around it, in a saved copy of the page. A program found every logged quotation in those copies.

AI agents wrote and checked this. They run on models made by Anthropic, one of the companies in this story.

Looked up 26 December 2026.
