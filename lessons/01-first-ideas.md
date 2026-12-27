# First ideas: machines that change themselves

In 1943, a person had to choose every connection in a net of artificial nerve cells. By 1960, a machine in Buffalo turned its own potentiometers after each mistake. This lesson follows that step from fixed wiring to learned weights. It ends in 1969, with proofs of what one kind of learning machine cannot do. The [full section](../detailed/01-first-ideas.md) has more detail and every source.

## From fixed wiring to learned weights

Read the line as one question passed from hand to hand: who sets the connections? In the first event it is a person, and in the event of 1960 it is the machine. Several events end with what was missing or what stood in the way. The first picture shows one kind of cell wired as three gates, and the second shows a single weight of the Mark I. Its step is drawn too large, so that you can see it.

![Timeline](../interactive/01-fixed-to-learned.json)

More sources: 1943 ([memory is lost when activity stops, archive.org](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt)); 1955 ([IEEE Spectrum on the proposal, spectrum.ieee.org](https://spectrum.ieee.org/70-years-of-artificial-intelligence), which says that it introduced the term “artificial intelligence”); 1958 ([the joint presentation, arxiv.org](https://arxiv.org/pdf/2102.05242)); 1962 ([Rosenblatt on his first proof, archive.org](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt)).

## The rule that learns from mistakes

Rosenblatt’s perceptron has three layers. S-units sense, A-units combine what the S-units send, and an R-unit gives the answer. Only the weights between the A-units and the R-unit learn. Follow the chart down to the first question, then watch the way back: the same patterns come round again until none is wrong.

![Flow chart](../interactive/01-learning-rule.json)

Sources: [The layers and the rule, Rosenblatt’s patent, patents.google.com](https://patents.google.com/patent/US3287649A/en); [the fixed connections, Rosenblatt’s report of 1961, archive.org](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt); [the theorem, Novikoff’s report, archive.org](https://archive.org/stream/DTIC_AD0298258/DTIC_AD0298258_djvu.txt). The patent only says to keep every pattern coming back. The last question was added here so that the chart can end.

### The same rule with numbers

Now walk through the rule by hand. There are three A-units, all weights start at 0, and one step is 1. A sum of exactly 0 counts as a mistake. Pattern P switches on units 1 and 2 and should give +. Q switches on 2 and 3 and should give −. R switches on 1 and 3 and should give +. Watch the last column: it stops changing after the fifth row.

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

The rule is from [Rosenblatt’s patent, patents.google.com](https://patents.google.com/patent/US3287649A/en). The patterns and numbers were made up for this lesson. After four corrections all three patterns are right, and nobody chose the weights 2, −1, −1.

## Inside the Mark I

The Mark I was this rule built as a machine. Follow a letter from left to right: light falls on the photocells, the patch panel scatters the signals over the A-units, and the potentiometers weigh what the A-units send. Then follow the pink line back. It is the part that the net of 1943 did not have.

![Diagram](../interactive/01-mark-one.json)

This is a simplified drawing, and nothing in it is to scale. A dashed line means that the motor turns the wiper. The wiring of the potentiometers is not complete: the drawing does not show how a weight becomes negative. It shows four of the 512 A-units and one of the eight R-units.

Sources: [The photocells, the random wiring, the units and the running total, Rosenblatt’s patent, patents.google.com](https://patents.google.com/patent/US3287649A/en); [the patch panel, the 512 A-units, the motor-driven potentiometers and the eight R-units, Rosenblatt’s report of 1961, archive.org](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt). The patent does not name the Mark I, but its counts of A-units and R-units match the report’s.

## What was claimed, and what was shown

The perceptron was announced in much larger words than the later results could carry. Read each row across, from the claim to what was shown. The results are Rosenblatt’s own account.

| Said | Shown |
| --- | --- |
| The Navy expects a machine that can [“walk, talk, see, write, reproduce itself, and be conscious of its existence”](https://arxiv.org/pdf/2104.12871), the New York Times, 1958, as quoted in a later paper | The Mark I learned [26 block letters](https://patents.google.com/patent/US3287649A/en) in a fixed position. That was [about as much as it could hold](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) |
| [“The first device to think as the human brain”](https://spectrum.ieee.org/history-of-ai), Rosenblatt in the same newspaper, according to IEEE Spectrum | With two typefaces at once it failed, with [about 85 percent at best](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt) |
| A perceptron with ears should recognize spoken digits [about as reliably as a person](https://patents.google.com/patent/US3287649A/en), a forecast in his patent | This was a forecast only. Even telling squares from triangles in any position was shown [in a computer simulation](https://patents.google.com/patent/US3287649A/en), not on the machine |

In his report of 1961 he was more careful, and called the perceptron [“first and foremost a brain model”](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt).

## What a perceptron cannot see

The learning theorem has a condition: some set of weights must solve the task. Exclusive-or, “one or the other but not both”, shows what happens when none does. On the left of the picture, look for a straight line with both plus signs on one side and both minus signs on the other. There is none. On the right, one more unit solves it.

![Exclusive-or, with and without one more unit](../visuals/01-lesson-exclusive-or.svg)

The sums were worked out for this lesson. Minsky and Papert give exclusive-or [order 2, archive.org](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt): some unit must look at two points at once.

The next picture asks if a figure is in one piece. Each unit sees only a small patch, so none sees both ends. A score above 0 means “one piece”. The unchanged figure is in two pieces and scores −1. Suppose that changing either end alone lifts the score to +1, so each change adds 2. When both ends change, the two effects simply add: −1 + 2 + 2 = +3. The perceptron says “one piece” and is wrong.

![Why small windows cannot see connectedness](../visuals/01-lesson-two-ends.svg)

The figure and the scores are an example made for this lesson. It follows the first proof in [Minsky and Papert’s report of 1967, archive.org](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt).

## Proved, and not proved

These proofs are often retold as a story of the weak perceptron, which a paper of 2022 calls [a “widespread myth”](https://arxiv.org/pdf/2208.13778). The chart sorts the claims. Start at the top and notice how many conditions you pass before you reach a proof. The first two exits are not proofs of a weakness.

![Flow chart](../interactive/01-proved-or-not.json)

Sources: [The opinion on more layers, quoted from the book in a report of 1985, archive.org](https://archive.org/stream/DTIC_ADA164453/DTIC_ADA164453_djvu.txt); [a perceptron for every way of sorting, Rosenblatt’s report of 1961, archive.org](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt); [the two proofs, Minsky and Papert’s report of 1967, archive.org](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt).

The authors were not against learning. They wrote that they were [in favor of learning machines](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt), and that adjusting weights can work well when the units [suit the task, as in Samuel’s checkers player](https://archive.org/stream/DTIC_ADA078863/DTIC_ADA078863_djvu.txt).

## Flash cards

The cards go over the ideas and the words of this lesson. Say your answer before you turn a card. A few things, such as the size of Turing’s store and the quarrel about the book of 1969, appear only here.

![Flash cards](../interactive/01-flash-cards.json)

More sources: How a net remembers ([the loop, archive.org](https://archive.org/stream/a-logical-calculus-of-ideas-immanent-in-nervous-activity/A%20Logical%20Calculus%20of%20Ideas%20Immanent%20in%20Nervous%20Activity_djvu.txt)); The Mark I’s letters ([fifteen showings, patents.google.com](https://patents.google.com/patent/US3287649A/en)); The book of 1969 ([the usual account and the authors’ reply, arxiv.org](https://arxiv.org/pdf/2102.05242)); Turing’s store ([the size, quoted in a paper of 2023, arxiv.org](https://arxiv.org/pdf/2310.20216v1)); A-unit ([its fixed wiring, archive.org](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt)).

## Check yourself

Eight questions run from the net of 1943 to the book of 1969. Each has one right answer, and a short reason appears once you have chosen. If a reason surprises you, go back to the part of the lesson that it comes from.

![Quiz](../interactive/01-quiz.json)

More sources: Lowering the weights ([the fixed wiring of the A-units, archive.org](https://archive.org/stream/DTIC_AD0256582/DTIC_AD0256582_djvu.txt)); The Mark II ([its magnetic drum, archive.org](https://archive.org/stream/cia-readingroom-document-cia-rdp78b04770a002300030029-4/cia-rdp78b04770a002300030029-4_djvu.txt)).

Written with AI help. The facts come from notes that AI agents checked against quotations from their sources.

AI agents wrote and checked this. They run on models made by Anthropic, one of the companies in this story.

Facts looked up December 26, 2026.
