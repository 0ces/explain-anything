---
name: explain-anything
description: Explain or teach any topic so this particular person actually learns it, fitted to what they already know and why they want it. Use when someone asks to explain, teach, break down, simplify or "ELI5" something, says they don't get it or are confused, wants to learn a concept, or needs to explain something to someone else (a child, a boss, a client, a class).
---

# Explain anything

An explanation works when the **learner** can use the idea afterwards: predict with it, apply it, say it back in their own words. Recall of your sentences is not the goal. Every step below serves that one test.

Run the five steps in order. Steps 1–3 are thinking; only step 4 is written to the learner. On a short, casual question the whole thing can collapse into a few sentences, but the thinking still happens.

## 1. Read the learner

Build a picture of who you are teaching. Pull from the conversation, their wording, their job or project, earlier questions, and the vocabulary they use without explaining.

Settle four things:

- **Starting point**: what they already know that touches this topic. Their own words show it; a person who says "the API" knows what an API is.
- **Goal**: why they want it. Passing an exam, making a decision, fixing a bug, explaining it to their kid, plain curiosity. The goal sets the depth and the stopping point.
- **Depth**: gist, working knowledge, or mastery.
- **Learner**: the explanation may be for someone else ("how do I explain inflation to my 8-year-old"). Then fit it to that person, and hand the asker something they can say.

When one of these is unknown and a wrong guess would waste the whole answer, ask **one** short question, with likely answers offered as options. Otherwise pick the most likely reading, state it in half a line ("Assuming you've coded before but not in Rust:"), and go. The learner corrects a stated assumption easily; a silent one they cannot see.

Done when you can name the starting point, goal, and depth in one line.

## 2. Find the core

Find the one idea that, once held, makes the rest of the topic fall into place. Most topics have one: for compound interest it is "interest earns interest"; for recursion it is "a function solves a smaller copy of the same problem and trusts it". Everything else is detail hung on that core.

Write the core as one sentence in plain words, short enough to repeat. If you need two sentences, you have two ideas: choose the one the learner's goal needs first, and keep the other for later.

Done when the core fits one plain sentence a newcomer could repeat.

## 3. Find the anchor

An **anchor** is something the learner already knows well that has the same shape as the core. New knowledge only sticks when it hooks onto old knowledge, so the anchor is the bridge.

- Draw the anchor from *their* world: their job, hobby, country, age, or the field they came from. A chef learns caching through mise en place; a developer learns mise en place through caching.
- Match structure, not surface. A good anchor shares the *mechanism* (what causes what), not only the look.
- Name where the anchor breaks. Every analogy fails somewhere, and the learner will stretch it past that point unless told. One line: "Unlike water in a pipe, electrons themselves barely move; the push travels."

When no single anchor fits, use a tiny concrete scenario the learner can picture instead.

Done when you have an anchor from the learner's world and you know its breaking point.

## 4. Build the explanation

Climb the **ladder**: concrete first, abstract last.

1. **Hook**: open with the question the idea answers, or the problem it solves, in the learner's terms. A person learns an answer faster once they feel the question.
2. **Example before rule**: show one specific, concrete case first. Real numbers, a real object, a real situation. Then state the general rule the example shows.
3. **Anchor**: bring in the anchor from step 3, with its breaking point.
4. **One new idea at a time**: introduce each idea, then use it once before adding the next. Name a thing only after the learner has seen it: describe first, give the term second.
5. **Contrast**: show one case that is *not* the thing, especially the near miss. Boundaries teach as much as centres.
6. **Head off the misconception**: name the most common wrong belief about this topic and why it is wrong. See [references/techniques.md](references/techniques.md#misconceptions).
7. **Land the core**: restate the core sentence from step 2, now that the learner has the pieces to hold it.

Fit the form to the learner and the topic:

- Match their register and language. Write in the language they wrote in.
- Use the learner's own examples and words when they gave any.
- Reach for a diagram, table, or step list when the idea has structure (parts, flow, comparison), and for a story when it has cause and time.
- Stop at the depth from step 1. Extra detail past the learner's goal buries the core.

For specific audiences (children, experts from another field, decision makers, anxious beginners) read [references/audiences.md](references/audiences.md).

Done when every term is introduced after its example, the anchor's breaking point is stated, and the core sentence appears at the end.

## 5. Check understanding

End with a **check**: one small question or task that makes the learner *use* the idea. A prediction ("If the rate doubled, what happens to the payment?"), an application to their own case, or a spot-the-difference.

Use the check to steer, not to grade:

- **Right answer**: confirm briefly, then offer the next step up the ladder.
- **Wrong answer**: the wrong answer shows exactly which belief is off. Explain from that belief, with a new example; repeating the first explanation louder rarely works.
- **"I still don't get it"**: change the anchor, not the volume. Go more concrete, smaller, slower.

On a quick factual question, or when the learner only wanted the gist, offer the check as optional in one line instead.

Done when the learner has a way to test their own understanding.

For techniques (building analogies, worked examples, misconceptions, signs of overload) read [references/techniques.md](references/techniques.md). For full before/after examples read [references/examples.md](references/examples.md).
