# Rules and winters

**In short:** Much early AI wrote knowledge down as symbols and let a program search through
the possible steps. For most problems search alone fails, because the number of choices
multiplies at every step. Rules written by experts can keep the search small, and by 1980 one
such program was doing useful daily work at a computer maker. But the rules had to be rewritten
without end, and the special computers built for this work lost their lead to ordinary ones.
Histories speak of two "winters", one in the 1970s and one from the late 1980s. Sources disagree
on the dates, the causes, and even on whether money fell everywhere.

## Thinking as search

Symbolic AI rests on one idea: knowledge can be [put into rules, and a program can reason with
those rules by logic](https://spectrum.ieee.org/history-of-ai). A symbol here is a name the program can compare and move about, such as
"white rook". In its plain form nothing is learned from examples: a person writes the knowledge
in.

To solve a problem, such a program needs a state, which describes how things stand now, and
operators, which turn one state into another. In chess [each position is a state and each legal
move an operator](https://archive.org/stream/bitsavers_randiplP15roblemSolvingProgramFeb59_1757450/P-1584_Report_On_A_General_Problem-Solving_Program_Feb59_djvu.txt). The program looks for a path from the present state to the goal. The possible
paths form a tree that branches at every step.

So the program needs a rule of thumb for which branch to try first, called a heuristic. The
General Problem Solver, a program described by Newell, Shaw and Simon in 1959, used a plain one:
["What's the difference between what I have and what I want?"](https://archive.org/stream/bitsavers_randiplP15roblemSolvingProgramFeb59_1757450/P-1584_Report_On_A_General_Problem-Solving_Program_Feb59_djvu.txt) It then looked for an operator
that reduces that difference. If the operator could not be used yet, [making it usable](https://archive.org/stream/bitsavers_randiplP15roblemSolvingProgramFeb59_1757450/P-1584_Report_On_A_General_Problem-Solving_Program_Feb59_djvu.txt) became a
smaller problem of its own.

Allen Newell later wrote that one method lay under the main AI programs of 1965: [heuristic
search](https://archive.org/stream/DTIC_ADA125318/DTIC_ADA125318_djvu.txt). By the mid 1970s some researchers declared [a shift from search to knowledge](https://archive.org/stream/DTIC_ADA125318/DTIC_ADA125318_djvu.txt). The new
programs leaned on [facts about their subject, at times with little searching](https://archive.org/stream/DTIC_ADA125318/DTIC_ADA125318_djvu.txt). Newell doubted
that this was [a true change of paradigm](https://archive.org/stream/DTIC_ADA125318/DTIC_ADA125318_djvu.txt), because [search kept turning up in the new programs
too](https://archive.org/stream/DTIC_ADA125318/DTIC_ADA125318_djvu.txt).

## Why more computer power did not rescue search

In 1950 Claude Shannon worked out what a chess program would face. His figures show the
combinatorial explosion, the growth that comes from multiplying choices.

He took [about 30 legal moves](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf) in a typical position and a game of [about 40 moves](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf) by each side.

**Worked example.** One move by White and one by Black give 30 x 30 = 900 possibilities, which
Shannon rounds to [a thousand](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf). Forty such pairs give 1,000 multiplied by itself 40 times, which
is 10<sup>120</sup>, [the number Shannon gives](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf). Let a machine finish one line of play every
microsecond, a million a second. It needs 10<sup>120</sup> / 10<sup>6</sup> = 10<sup>114</sup>
seconds. A year has about 3.15 x 10<sup>7</sup> seconds, so that is about 3 x 10<sup>106</sup>
years. Shannon himself wrote only [over 10<sup>90</sup> years](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf).

A program can stop early instead and judge the position it has reached. Looking three moves
ahead for each side takes about a thousand million judgements. At one microsecond each that is
1,000 seconds, or [more than 16 minutes for one move](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf).

**Worked example.** Now make the machine 1,000 times faster. In the same 16 minutes it can
judge 1,000 times as many positions. One more move by each side multiplies the work by about
900. So a thousandfold gain in hardware buys one extra move for each player.

This holds for a program that looks at every branch, which Shannon calls [type A](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf). James
Lighthill, whose report appears below, passed on the same complaint about programs that prove
theorems: [the explosion soon ate up whatever a faster computer gave](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf).

A strong human player may search far less. Shannon cites an experiment in which one chess
master considered [44 positions in all](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf) before choosing. His advice was to pick the lines worth
following, so that the machine ["does not waste its time in totally pointless variations"](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf). Yet
search was not beaten. Newell notes that chess programs were highly successful by 1975 with
[about a million positions examined for each move](https://archive.org/stream/DTIC_ADA125318/DTIC_ADA125318_djvu.txt).

**Deep Blue, 1997.** In [May 1997](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf) IBM's machine beat the world champion, Garry Kasparov,
[by 3.5 to 2.5](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf). It joined 30 ordinary processors to [480 chess chips](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf), each with
[1.5 million transistors](https://spectrum.ieee.org/chip-hall-of-fame-ibm-deep-blue-2-chess-chip) and able to [run a chess search by itself](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf). For a search twelve
half-moves deep, software did [eight](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf) and the chips [four](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf), with
[over 99 percent of the positions](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf).

**Worked example.** Designer Feng-hsiung Hsu gives [2 to 2.5 million positions a second](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf) a
chip, so 960 to 1,200 million for 480. The machine sustained [200 million](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf), about a fifth.

Kasparov [won in 1996](https://www.ibm.com/history/deep-blue). In Hsu's view, [speed by itself had apparently not been enough](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf). One goal for the chip was therefore to [build in all the chess knowledge that would fit](https://archive.computerhistory.org/projects/chess/related_materials/text/5-4.IBM's_deep_blue_chess_grandmaster_chips/5-4.IBM's_deep_blue_chess_grandmaster_chips.hsu-fh.1999.IEEE.062303055.sm.pdf).

Where the search has to stay small, the question is where the knowledge for the choice should come from.

## How an expert system matches its rules

An expert system has an answer: ask a human expert and write down the answers as rules. Each
rule has the form "if these conditions hold, do this". Such a system has three parts.

- **Rule memory** [holds the rules](https://archive.org/stream/DTIC_ADA106558/DTIC_ADA106558_djvu.txt).
- **Working memory** [holds the facts of the present case](https://archive.org/stream/DTIC_ADA106558/DTIC_ADA106558_djvu.txt).
- **The interpreter** is the engine that joins the two. It can be
  [kept apart from the knowledge of the subject](https://archive.org/stream/DTIC_ADA175456/DTIC_ADA175456_djvu.txt).

### Forward, from facts to result

The manual of OPS5, a language for such systems, gives a cycle of three steps.

1. **Match.** [Compare the rules with working memory](https://archive.org/stream/DTIC_ADA106558/DTIC_ADA106558_djvu.txt) and note all that fit.
2. **Choose.** [Pick one](https://archive.org/stream/DTIC_ADA106558/DTIC_ADA106558_djvu.txt).
3. **Act.** [Do what it says](https://archive.org/stream/DTIC_ADA106558/DTIC_ADA106558_djvu.txt), which usually changes working memory. Then start again.

The second step needs a policy, since several rules may fit at once. OPS5 [never runs the same
rule twice on the same data](https://archive.org/stream/DTIC_ADA106558/DTIC_ADA106558_djvu.txt), prefers rules that [fit the most recent facts](https://archive.org/stream/DTIC_ADA106558/DTIC_ADA106558_djvu.txt), and prefers rules
with [narrower conditions](https://archive.org/stream/DTIC_ADA106558/DTIC_ADA106558_djvu.txt). So an author can add a special case without touching the general
rule.

R1, a program that planned computer orders, worked in this forward direction. One of its rules
says [roughly this](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf). Suppose the task is to place modules and the next one is a terminal
multiplexer with no panel space assigned yet. Suppose too that a backplane in a known position
has enough free slots of the right type, and that the electrical load already on it is known.
Then go on to check the panel space.

On average [about three rules could follow each one](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf), so a blind search would have exploded here
too. R1 escaped because its conditions held enough knowledge to be right at each step. In its
author's words, ["false paths are never generated"](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf), and the program does not need to go back.
There was [a single exception](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf), the placing of modules on one of the machine's buses, where it
sometimes had to try several orders.

![On the left, one chess position branches into 30 moves and then into 900 positions. On the right, a tree in which three rules could follow at each step, but only one branch, drawn in green, is taken.](../visuals/02-lesson-search-tree.svg)

*Every branch, or one path chosen by knowledge. Which branch is green is only an illustration, and the bus modules are not drawn. Sources: [Shannon](https://archive.computerhistory.org/projects/chess/related_materials/text/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon/2-0%20and%202-1.Programming_a_computer_for_playing_chess.shannon.062303002.pdf), [R1](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf).*

The price was time. One cycle took [about 150 milliseconds](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf).

**Worked example.** An average order needed [1,056 rule firings](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf) and [2.5 minutes of processor
time](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf). 150 seconds / 1,056 = 0.142 seconds for each firing, which agrees with the stated cycle
time. R1's time grew with [the length of one path](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf), not with the size of a tree, except when [it
had to retry the bus modules](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf).

### Backward, from question to facts

MYCIN, built at Stanford, gave advice on infections, [in particular bacterial infections of the
blood](https://archive.org/stream/DTIC_ADA019641/DTIC_ADA019641_djvu.txt). It ran the other way. It [starts from a goal and works back](https://archive.org/stream/DTIC_ADA019641/DTIC_ADA019641_djvu.txt) through the rules that could
establish it. If a condition of such a rule is not known, finding it [becomes a new goal](https://archive.org/stream/DTIC_ADA019641/DTIC_ADA019641_djvu.txt). When
no rule can settle the matter, the program [asks the user](https://archive.org/stream/DTIC_ADA019641/DTIC_ADA019641_djvu.txt). So it asks only what a rule in use
needs to know. For laboratory results the order is reversed: [it asks first, and reasons only if
the user cannot answer](https://archive.org/stream/DTIC_ADA019641/DTIC_ADA019641_djvu.txt).

Each rule carries a strength. In a published example,
three conditions about the infection, the place the sample came from and the likely point of
entry [suggest the organism bacteroides with strength 0.7](https://archive.org/stream/DTIC_ADA019641/DTIC_ADA019641_djvu.txt).

**Worked example.** Suppose the three conditions are believed at 1.0, 0.8 and 0.6. (We invented
these numbers.) Conditions joined by "and" take [the value of the weakest](https://archive.org/stream/DTIC_ADA019641/DTIC_ADA019641_djvu.txt), here 0.6. The program
then [multiplies this by the strength of the rule](https://archive.org/stream/DTIC_ADA019641/DTIC_ADA019641_djvu.txt): 0.6 x 0.7 = 0.42. Values between -0.2 and 0.2
[count as "still unknown"](https://archive.org/stream/DTIC_ADA019641/DTIC_ADA019641_djvu.txt), a limit its authors set by trial. The limit applies to [the total
after every relevant rule has been tried](https://archive.org/stream/DTIC_ADA019641/DTIC_ADA019641_djvu.txt), for and against. If no other rule speaks either way,
0.42 lies above the limit and the answer counts as known. The authors warn that these numbers
[are distinct from probabilities](https://archive.org/stream/DTIC_ADA019641/DTIC_ADA019641_djvu.txt).

MYCIN had [200 rules](https://archive.org/stream/DTIC_ADA019641/DTIC_ADA019641_djvu.txt) in 1975. No single goal used more than [about 30 of them](https://archive.org/stream/DTIC_ADA019641/DTIC_ADA019641_djvu.txt), so trying all
the relevant ones was possible.

## What R1 did for Digital, and who says so

Digital Equipment Corporation sold its VAX-11/780 computer as a set of parts chosen by the
customer. R1 took [a customer's order and returned diagrams](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf) showing where everything went. It
knew [420 components](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf) and had [772 rules](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf) in 1980.

These figures come from its author, John McDermott of Carnegie-Mellon University, whose work
[Digital supported](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf). The trial he describes had [50 orders and a team of six experts](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf) to check
them. They found [12 errors in what it knew](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf). After repair, and a second run, [all the orders
were right](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf). By the time of the paper R1 had handled [more than 500 orders](https://cdn.aaai.org/AAAI/1980/AAAI80-076.pdf).

| Claim | Who says so |
|---|---|
| [Over 85 percent](https://archive.org/stream/DTIC_ADA175456/DTIC_ADA175456_djvu.txt) of more than 3,000 configurations in three months needed no change, and small fixes made the others usable | A US Air Force laboratory review, 1986, without saying who counted |
| It saved Digital [about $18 million a year](https://archive.org/stream/DTIC_ADA175456/DTIC_ADA175456_djvu.txt) | An author named Manuel, 1985, quoted in that same review |
| [6,200 rules](https://cdn.aaai.org/AAAI/1987/AAAI87-148.pdf) and [about 20,000 parts](https://cdn.aaai.org/AAAI/1987/AAAI87-148.pdf) by 1987 | A paper by [two Digital employees and a Yale researcher](https://cdn.aaai.org/AAAI/1987/AAAI87-148.pdf) |

Treat the saving with care: we did not find Digital's own calculation. A 2021 history has
another figure: [$40 million of added revenue in nearly four years](https://arxiv.org/pdf/2109.01517). Revenue is not a saving.

The 1987 paper also shows the hidden cost. About [half of the rules changed every year](https://cdn.aaai.org/AAAI/1987/AAAI87-148.pdf). The
difficulty [did not rise in simple proportion](https://cdn.aaai.org/AAAI/1987/AAAI87-148.pdf) to the number of rules. The authors warn that
years of changes can turn an orderly set of rules into ["a rat's nest of special rules"](https://cdn.aaai.org/AAAI/1987/AAAI87-148.pdf). Ford's
team later turned away from a design made only of rules for its factories, and pointed to the
fact that in this program [more than half the rules changed](https://cdn.aaai.org/IAAI/1999/IAAI99-116.pdf) in any year.

## Why the Lisp machine was built

Up to the mid 1990s [Lisp and Prolog were the usual choice of AI workers](https://arxiv.org/pdf/2009.06489). Lisp's basic
structure is the list. A list is a chain of cells, each with two pointers: one to an item, one
to the next cell.

At MIT, Lisp programs ran on a shared PDP-10. Richard Greenblatt, who says he [began the Lisp machine in
1973](https://archive.computerhistory.org/resources/text/Oral_History/Greenblatt_Richard/greenblatt.oral_history_transcript.2005.102657935.pdf), gives the reason: 256K addresses [were no longer enough](https://archive.computerhistory.org/resources/text/Oral_History/Greenblatt_Richard/greenblatt.oral_history_transcript.2005.102657935.pdf). The project's 1977 report agrees
that large programs [did not fit well into 18-bit addresses](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt). It adds a second reason. The users
of one machine crowded each other out of memory, and it lost much time [moving pages to and from
the disk](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt). So the group built [a personal computer](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt), one for each user at a time.

The special hardware was mostly a matter of bits.

- **Addresses.** It had [24-bit virtual addresses](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt).
- **Tags.** Every object carries
  [a 5-bit type beside its 24-bit pointer](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt). [The basic operations all check types](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt),
  so an "add" can refuse something that is not a number.
- **Compact lists.** Two more bits, the CDR code, say where the next cell is. If it simply
  follows in memory, the second pointer can be left out, and the list takes
  [half the usual space](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt).
- **A stack buffer.** The machine had no cache. A small memory held the top of the stack,
  [the part of memory that Lisp programs touch most](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt).
- **Microcode.** The processor itself was
  [very unspecialised](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt). A [large microcode memory](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt), for its inner instructions, made it a Lisp computer. Special hardware
  [took bit fields out of words and put them back](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt), which is what tags need.

**Worked example.** From 18 to 24 bits is 2<sup>6</sup> = 64 times as many addresses. Type,
pointer and CDR code take 5 + 24 + 2 = 31 bits of a 32-bit word. A list of 1,000 items needs
2,000 words as ordinary cells and 1,000 words in compact form.

![Above, an ordinary list of four items: each cell has one box for the item and one for the pointer to the next cell, 8 words in all. Below, the compact list: the four items stand side by side, each with a narrow field for the CDR code, 4 words in all.](../visuals/02-lesson-compact-list.svg)

*The same saving with four items. The width of the fields is not to scale. Source: [the project's report of 1977](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt).*

Garbage collection, the hunt for memory no longer in use, could [freeze the machine for minutes](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt)
in a large address space. The group had designed a method that works in small steps, but in 1977
it wrote: ["We have not implemented it yet"](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt).

The group moved two large programs from its PDP-10. LUNAR, which answers English questions, ran
[about three times as fast](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt) as in the older Lisp there. Macsyma, for algebra, not yet fully
adapted, ran [at about the same speed](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt). These were the group's own tests, and [the clocks
differed](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt): full elapsed time on the new machine, processor time alone on the PDP-10, which
favours the PDP-10. The group estimated in 1977 that a commercial copy would cost [about
$80,000](https://archive.org/stream/DTIC_ADA062178/DTIC_ADA062178_djvu.txt).

Symbolics says that it [began in 1980 and that its founders came from the MIT laboratory](https://archive.org/stream/Symbolics_Symbolics_Press_Release1986/Symbolics_Symbolics_Press_Release1986_djvu.txt). It
says that its 3600 model had [a tagged 36-bit design](https://archive.org/stream/bitsavers_symbolicsb_5367253/3600_Jul83_djvu.txt) and that [hardware helped to catch wrong
types and array overruns](https://archive.org/stream/bitsavers_symbolicsb_5367253/3600_Jul83_djvu.txt) while a program ran.

## What Lighthill criticised, and who answered

In September 1971 the British Science Research Council [asked James Lighthill](https://spectrum.ieee.org/freddy-robot-british-ai-winter), a mathematician
from outside the field, to survey AI. The report carries the date July 1972 and [was published
the next year](https://spectrum.ieee.org/freddy-robot-british-ai-winter). Lighthill had spent [two months reading](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf) and [talking or writing to people in the
field](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf), and called the result ["highly personal"](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf).

He sorted the field into three parts. A was advanced automation, such as reading characters or
planning. C was the use of computers to study the brain. B was the supposed bridge between them,
and it stood [for building robots too](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf).

His criticism had three layers.

- **Promise against result.** In no part of the field had discoveries had
  ["the major impact that was then promised"](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf).
- **The explosion.** Researchers had
  [failed to see what multiplying choices would do](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf). Automation worked
  [only where the program was told a great deal about its subject](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf), not with general methods. The best chess
  programs were at [experienced amateur](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf) level.
- **The bridge.** The attempt to join A and C through B
  [had not worked](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf).

In our reading, the second point is not hostility to all of AI: it is close to what the
builders of expert systems concluded in the same years. The third goes deeper, because it denied
that AI was one subject. Lighthill also stated that he offered [no worked-out plan with costs](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf).

John McCarthy of Stanford answered in a debate at the Royal Institution in London [on 9 May
1973](https://spectrum.ieee.org/freddy-robot-british-ai-winter), which the BBC [showed in June](https://www.aiai.ed.ac.uk/events/lighthill1973/). He backed Donald Michie of Edinburgh, who held that AI
[stood as a subject by itself](https://spectrum.ieee.org/freddy-robot-british-ai-winter). It was more than a link between automation and brain-like robots.
McCarthy also [wrote a review of the report](https://arxiv.org/pdf/0904.3036). We could not open it, so this account of his answer
rests on one sentence in a later article and is incomplete.

Of the replies printed with the report, one asked for [more money for category B](https://spectrum.ieee.org/freddy-robot-british-ai-winter), and another
mostly agreed with Lighthill.

## What was cut in Britain and in the United States

**Britain.** According to a history in IEEE Spectrum, the council [accepted Lighthill's view
and cut deeply into AI and robotics](https://spectrum.ieee.org/freddy-robot-british-ai-winter). Michie's laboratory shrank to [three people, himself
included](https://spectrum.ieee.org/freddy-robot-british-ai-winter). An American history written for the US defence research agency reports something else:
a committee under Lighthill [refused AI a large grant](https://archive.org/stream/DTIC_ADA239925/DTIC_ADA239925_djvu.txt) when Britain was choosing fields to
promote. They may be two decisions, and both accounts can be true. We found no table of the
sums.

**The United States.** Three things happened.

First came a change in the law. [In 1969](https://archive.org/stream/DTIC_ADA241680/DTIC_ADA241680_djvu.txt) the Mansfield amendment limited military money for
basic research to projects with [a direct](https://archive.org/stream/DTIC_ADA241680/DTIC_ADA241680_djvu.txt) and visible [link to a particular military task](https://archive.org/stream/DTIC_ADA241680/DTIC_ADA241680_djvu.txt). It
was [short-lived](https://archive.org/stream/DTIC_ADA241680/DTIC_ADA241680_djvu.txt). Another volume of the same agency history says it [mostly confirmed what the
agency, ARPA, already did](https://archive.org/stream/DTIC_ADA241680/DTIC_ADA241680_djvu.txt), but kept [pushing it towards quick, practical results](https://archive.org/stream/DTIC_ADA241680/DTIC_ADA241680_djvu.txt).

Second came the end of a speech project. The goal was to understand connected speech with [a
vocabulary of 1,000 words](https://archive.org/stream/DTIC_ADA066161/DTIC_ADA066161_djvu.txt). One system, Harpy, reached [95 percent correct understanding on 184
sentences from five speakers](https://archive.org/stream/DTIC_ADA066161/DTIC_ADA066161_djvu.txt), with [tightly limited grammar](https://archive.org/stream/DTIC_ADA066161/DTIC_ADA066161_djvu.txt). The goal itself [allowed an
artificial grammar](https://archive.org/stream/DTIC_ADA066161/DTIC_ADA066161_djvu.txt). So the target was broadly met, though a 1979 review said that tests with about a
hundred sentences [can give only an incomplete picture of a system](https://archive.org/stream/DTIC_ADA066161/DTIC_ADA066161_djvu.txt). Yet the second phase [was not carried out](https://archive.org/stream/DTIC_ADA239925/DTIC_ADA239925_djvu.txt).
Some people blamed [a weak result from the first phase](https://archive.org/stream/DTIC_ADA239925/DTIC_ADA239925_djvu.txt). The [slow computers of the time](https://archive.org/stream/DTIC_ADA239925/DTIC_ADA239925_djvu.txt) had also
limited it.

Third came a new director, George Heilmeier, in 1975. He asked every programme [what was new in
it and how success would be measured](https://archive.org/stream/DTIC_ADA239925/DTIC_ADA239925_djvu.txt). "For AI", he recalled, ["I didn't get any answers"](https://archive.org/stream/DTIC_ADA239925/DTIC_ADA239925_djvu.txt). The
agency's history says that its [AI budget as a whole did not shrink](https://archive.org/stream/DTIC_ADA239925/DTIC_ADA239925_djvu.txt) under him. The balance moved
from basic to applied work.

## Japan's Fifth Generation

In 1982 Japan's trade ministry [started a project to strengthen its computer industry](https://arxiv.org/pdf/2201.10816):
large parallel computers for AI, [programmed in logic](https://arxiv.org/pdf/2201.10816). The target was
[about 1,000 processors](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt) and [100 million to 1 billion logical inferences a second](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt). By the project's own report of 1992, it was to last [11 years](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt) on a budget of [about 54 billion yen](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt).

In March 1992 a 256-processor machine [had just begun test programs](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt). Its builders
expected peaks [above 100 million inferences a second](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt), with real programs
[perhaps much slower](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt).

Ordinary chips were gaining quickly: by 1992 some passed [50 million instructions a second](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt). **Worked example.** The project counted one inference as [about 100 instructions](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt). By that rule, one of its processors running at 500,000 inferences a second is worth 500,000 x 100 = 50 million instructions a second. The report itself warns that [so simple a comparison means little](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt), because logic programs use a processor and its memory differently.

Did it fail? Research director Kazuhiro Fuchi claimed
[as much as he expected, or more](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt), and said critics judged [an exaggerated image](https://archive.org/stream/bitsavers_icotFifthGstems1992Volume1_41406875/Fifth_Generation_Computer_Systems_1992_Volume_1_djvu.txt).
A 2018 review says Japan stopped paying because [the goals were not reached](https://arxiv.org/pdf/1803.10813). Carl Hewitt, who
favours a rival method, says Japanese companies
[would not turn the machines into products](https://arxiv.org/pdf/0904.3036). A 2022 history of the language Prolog says that [a case for success can be made](https://arxiv.org/pdf/2201.10816), perhaps above all because the project [sped up work elsewhere](https://arxiv.org/pdf/2201.10816).

## What ended the boom of the 1980s

The boom had two engines, public and commercial money. In 1983 the US agency, by then DARPA,
planned a programme called Strategic Computing, [an answer to Japan's project](https://arxiv.org/pdf/2104.12871) by one later account, and estimated its first five years at [about $600
million](https://archive.org/stream/DTIC_ADA141982/DTIC_ADA141982_djvu.txt). In May 1986 Symbolics said it expected [more than $100 million](https://archive.org/stream/Symbolics_Symbolics_Press_Release1986/Symbolics_Symbolics_Press_Release1986_djvu.txt) of revenue that year.

DARPA's plan said existing systems had [about 2,000 rules on average](https://archive.org/stream/DTIC_ADA141982/DTIC_ADA141982_djvu.txt), and that running one rule
could take [tens of thousands of instructions](https://archive.org/stream/DTIC_ADA141982/DTIC_ADA141982_djvu.txt). It aimed at [30,000 rules and 12,000 rules a
second](https://archive.org/stream/DTIC_ADA141982/DTIC_ADA141982_djvu.txt). A forecast repeated in 1986 had AI software growing to [more than $1.7 billion in 1990](https://archive.org/stream/DTIC_ADA175456/DTIC_ADA175456_djvu.txt),
from under $100 million in 1985. A 1990 history repeats an estimate of [about $600 million](https://archive.org/stream/DTIC_ADA239925/DTIC_ADA239925_djvu.txt) for
the commercial AI market. Guess: the forecast was too high, though the two figures may not count
the same things.

Three causes are given for the end.

1. **Ordinary computers became good enough.** In 1985 a Lisp machine cost
   [$55,000](https://archive.org/stream/DTIC_ADA175456/DTIC_ADA175456_djvu.txt), with 2 megabytes of memory, a disk and a display. The Air Force review said that newer personal computers with 32-bit
   processors gave [about half the performance](https://archive.org/stream/DTIC_ADA175456/DTIC_ADA175456_djvu.txt) and could already stand in for it. By 1990 a US
   Navy laboratory reported useful expert systems
   [being built on cheap PCs](https://archive.org/stream/DTIC_ADA233124/DTIC_ADA233124_djvu.txt). IEEE Spectrum names this
   [as the reason the market crashed](https://spectrum.ieee.org/history-of-ai).
2. **Rules were costly to keep.** A 2018 review blames
   [high maintenance costs](https://arxiv.org/pdf/1803.10813), which fits what Digital saw.
3. **Public money moved.** The same 2018 review says DARPA
   [stopped Strategic Computing](https://arxiv.org/pdf/1803.10813), without giving a date. The agency's own commissioned history calls it
   [the leading technology effort](https://archive.org/stream/DTIC_ADA241680/DTIC_ADA241680_djvu.txt) of 1986 to 1990, the last years it covers. One part, a
   vehicle that drove itself, [was suspended](https://archive.org/stream/DTIC_ADA241725/DTIC_ADA241725_djvu.txt). The plan of 1983 had itself expected
   [a peak near 1990 and then a decline](https://archive.org/stream/DTIC_ADA141982/DTIC_ADA141982_djvu.txt). Guess: both accounts hold if AI lost its share while
   parallel computers gained. No source we read shows that.

Size was a practical limit too. The Navy report advised [staying below about 2,000 rules](https://archive.org/stream/DTIC_ADA233124/DTIC_ADA233124_djvu.txt), since
much larger systems were [often slow and could be hard to test](https://archive.org/stream/DTIC_ADA233124/DTIC_ADA233124_djvu.txt).

Greenblatt's company, LMI, went bankrupt, [in 1986 as he remembers it](https://archive.computerhistory.org/resources/text/Oral_History/Greenblatt_Richard/greenblatt.oral_history_transcript.2005.102657935.pdf). We found no papers that
date the decline of Symbolics.

The method did not vanish. The Navy report of 1990 saw many expert systems being made on cheap
computers by [engineers and scientists who had not been trained for it](https://archive.org/stream/DTIC_ADA233124/DTIC_ADA233124_djvu.txt).

## Where the sources disagree

| Question | One answer | Another answer |
|---|---|---|
| When was the first winter? | [1974 to 1980](https://arxiv.org/pdf/1803.10813), or [to 1981](https://arxiv.org/pdf/2306.09145) | Cuts [in the late 1960s](https://arxiv.org/pdf/2109.01517), lasting until the 1980s |
| When was the second? | [1987 to 1993](https://arxiv.org/pdf/1803.10813) | A 2021 history ends it [in the mid 1990s](https://arxiv.org/pdf/2109.01517) but the boom before it at the end of the 1990s, which cannot both be true |
| Did US money fall in the 1970s? | A 2018 review: [DARPA and other agencies abruptly stopped paying](https://arxiv.org/pdf/1803.10813). A 2021 history: [universities got less](https://arxiv.org/pdf/2109.01517) | DARPA's AI budget as a whole [did not shrink](https://archive.org/stream/DTIC_ADA239925/DTIC_ADA239925_djvu.txt) under Heilmeier, from 1975 |
| What did Lighthill and the US report of 1966, known as ALPAC, attack? | A 2021 history: mostly [neural networks](https://arxiv.org/pdf/2109.01517) | Lighthill's report itself aims [at the bridge and at robots](https://www.aiai.ed.ac.uk/events/lighthill1973/lighthill.pdf). ALPAC judged [machine translation](https://aclanthology.org/www.mt-archive.info/90/MTNI-1996-Hutchins.pdf) |
| Did Strategic Computing stop? | A 2018 review [says so](https://arxiv.org/pdf/1803.10813), without a date | A history up to 1990 [reports no end](https://archive.org/stream/DTIC_ADA241680/DTIC_ADA241680_djvu.txt) |

One study counts papers. In computer science, AI papers were [3.7 percent
in 1970, 1.9 percent in 1980 and 6.9 percent in 1990](https://arxiv.org/pdf/2306.09145). The first dip is visible. The second is
not, but one figure for every ten years could hide it.

On causes, a 2026 paper lists the usual ones: [sellers who promised too much, machines that
were too weak, systems that broke easily, and backers who lost faith](https://arxiv.org/pdf/2606.12610).

Guess: the first winter was less one fall in money than a change in who received it and for
what purpose. Edinburgh's loss was real, while one history says the American agency's total held
up under Heilmeier. The 2018 review in the table speaks against this guess.

Our own view: when work multiplies with every step, faster hardware buys only a little more
depth, though chess shows that this, with knowledge added, can be enough. Knowledge can cut the work itself, and then
someone has to keep that knowledge up to date.

Written with AI help. A second AI agent compared every logged claim that has a source with the quotation and the text around it, in a saved copy of the page. A program found every logged quotation in those copies.

AI agents wrote and checked this. They run on models made by Anthropic, one of the companies in
this story.

Looked up 26 December 2026
