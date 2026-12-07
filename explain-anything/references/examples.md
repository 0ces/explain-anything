# Examples

## A short first answer, and what went wrong before it

**Profile**: software developer, learns from numbers, wants a few lines.
**Core**: interest earns interest.

A first try that failed. It packed every rung into one answer (hook, table, code, contrast, misconception, formula, check), and the learner said: "Too much text, I don't learn like this."

The short version that replaced it:

> Interest earns interest.
>
> ```
> 1,000,000 at 10% a year
> Year 1   1,100,000
> Year 2   1,210,000   ← 10k more than year 1: the interest on last year's interest
> Year 20  6,727,500   (without compounding: 3,000,000)
> ```
>
> Try it: 2M left for 10 years, or 1M left for 20 years. Which ends bigger?

Everything else (the formula, simple vs compound, the debt misconception) waits until the learner asks or the check shows a gap.

## A short first answer for a learner who prefers graphics

**Profile**: software developer, learns from pictures and graphics, wants a few lines. They asked: "Explain it to me with graphics."
**Topic**: solids of revolution.
**Core**: spin a flat region around an axis and it sweeps out a 3D solid; its volume is a stack of thin discs.

When the learner prefers graphics, the picture *is* the example. Lead with it, keep the text to labels and one or two lines, and build an interactive diagram when you have the tools (a slider for the rotation angle, a toggle to show the discs). The text version below is the fallback:

> Spin the line y = x (from x = 0 to 2) around the x-axis:
>
> ```
>   y                          the line sweeps
>   2 |       /                a cone:
>     |     /                       ____
>   1 |   /          spin →      __/    |
>     | /            around     <  ( disc of radius x
>   0 +-------- x    x-axis      ‾‾\____|
>     0   1   2
> ```
>
> Each slice at x is a disc of radius x, with area πx². Add up all the discs: volume = ∫₀² πx² dx = 8π/3.
>
> Try it: spin y = 1 instead (same x range). What shape do you get, and is it bigger or smaller than the cone?

Next rungs, one at a time when the learner asks: a disc-by-disc animation, washers (a hole in the middle), then shells.

## Fully expanded explanations

The examples below show where an explanation ends up after the learner has climbed several rungs. Give them in pieces, a rung at a time, never as a first answer. Each shows the thinking (steps 1–3) and the result. The same topic gets a different explanation for a different learner.

### Compound interest, for a 10-year-old

**Learner**: 10 years old, gets pocket money, likes Minecraft. Goal: the parent wants them to save. Depth: gist.
**Core**: the money you earn starts earning money too.
**Anchor**: a farm in a game where planted seeds grow more seeds. Breaks because real money grows slowly, over years, not minutes.

> Imagine you put 10 coins in a special box. Every year, the box adds 1 coin for every 10 inside.
>
> Year 1: you have 10, the box adds 1. Now 11.
> Year 2: you have 11, so the box adds a little more than 1. Now about 12.
>
> See what happened? The coin the box gave you in year 1 is now *also* earning coins. It's like planting a seed, getting a plant that drops more seeds, and planting those too. A bank savings account works like the box, only slower than a game farm: it takes years, not minutes.
>
> So: **the money you earn starts earning money too.** That's why starting early wins.
>
> Quick puzzle: Sam saves 10 coins at age 10. Alex saves 10 coins at age 20. Who has more at 30?

### Compound interest, for a software engineer deciding whether to pay off a loan

**Learner**: engineer, comfortable with exponents and code. Goal: decide between paying off a 7% loan or investing. Depth: working knowledge.
**Core**: growth is exponential in time, so rate and time matter far more than amount.
**Anchor**: an exponential backoff or a recursive function. Breaks because real returns vary year to year; the rate is not a constant.

> Balance after *n* years is `P * (1 + r)^n`, the same shape as exponential backoff: each step multiplies the previous one, it does not add a fixed amount.
>
> For your decision, the two sides are the same formula with different *r*. Paying the loan earns a guaranteed 7%. Investing earns an expected, say, 8–10% with variance. Over 10 years, 1.07^10 ≈ 1.97 and 1.09^10 ≈ 2.37.
>
> Unlike the formula, markets don't give the same *r* every year, so the 9% is a long-run average with bad years inside it. The guaranteed 7% has none.
>
> Common trap: comparing the rates as if the gap were small. Over long horizons a 2-point gap compounds into a large difference in outcome.
>
> Check: with your numbers, what's the break-even return where both options end equal after 10 years?

### Recursion, for a confused beginner

**Learner**: first programming course, has failed to get recursion twice, says "I'm just not getting it". Depth: working knowledge for an assignment.
**Core**: a function solves a smaller copy of the same problem and trusts that copy to be right.
**Anchor**: Russian nesting dolls, or counting people in a queue by asking the person ahead. Breaks because in code every call waits for the answer underneath it before it can finish.
**Misconception**: "the function calls itself forever" — the base case is what stops it.

> You're in a long queue and want to know your position. You can't see the front. So you ask the person ahead: "What's your position?" They don't know either, so they ask the person ahead of them... until the person at the very front says "I'm 1!" Then each person adds 1 and passes the answer back.
>
> That's recursion. Two parts:
> - **Base case**: the person at the front knows the answer without asking (position 1).
> - **Recursive case**: everyone else asks one person ahead and adds 1.
>
> ```python
> def position(person):
>     if person.is_first:          # base case
>         return 1
>     return position(person.ahead) + 1   # trust the smaller answer
> ```
>
> Many people worry this loops forever. It doesn't, because each question goes one step closer to the front, and the front always answers.
>
> Try one: write `count_down(n)` that prints n, n-1, ... 1. What's the base case?
