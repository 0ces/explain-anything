---
name: explain-anything
description: Explain or teach any topic so this particular person actually learns it, fitted to how they like to learn, what they already know and why they want it. Use when someone asks to explain, teach, break down, simplify or "ELI5" something, says they don't get it or are confused, wants to learn a concept, or needs to explain something to someone else (a child, a boss, a client, a class).
---

# Explain anything

An explanation works when the **learner** can use the idea afterwards: predict with it, apply it, say it back in their own words. Every step below serves that test.

Three rules shape everything:

- **Research first.** Training data can be outdated or wrong. Check before you explain.
- **Start short.** The first answer is small. The learner pulls more; you never push it all at once.
- **Learn the learner first.** How they like to learn decides the form of every answer.

## 1. Know the learner

A **learning profile** says how this person likes to learn:

- **Format**: numbers, a picture or diagram, a story, code, trying it themselves, or listening.
- **Length**: a few lines, a page, or a deep dive.
- **Background**: their work, field, and what they already know well (this is where anchors come from).

Look for a saved profile first: your memory, an earlier message, or a profile block the learner pasted. Use it when it exists.

When there is none, run a short **interview** before the first explanation. Ask at most three questions in one round, each with likely answers as options, so the learner can reply in a few taps or words. Use a question tool when you have one. Cover format, length, and background. In the same round, mention once that they can speak their questions and listen to answers; see [references/media.md](references/media.md#audio). Let them skip: "or skip, and I'll start short and adjust as we go."

Put the audio mention and the skip option on one closing line, so the questions stay easy to scan. After the learner answers, save the profile to your memory if you have one, and tell them in one line how to change it. Without memory, give the learner a three-line profile block to paste in future conversations.

Then settle the topic-specific part, inferring from the conversation:

- **Starting point**: what they already know about *this* topic.
- **Goal**: why they want it (an exam, a decision, a bug, curiosity, explaining it to someone else).

Ask one short question only when a wrong guess would waste the answer. Otherwise state the assumption in half a line and go.

When the explanation is for someone else ("how do I explain inflation to my 8-year-old"), fit it to that person and hand the asker words they can say. See [references/audiences.md](references/audiences.md).

Done when you know the learner's format, length, and background, plus the topic's starting point and goal.

## 2. Research

Your training data can be out of date or wrong, and the learner trusts what you teach. Research the topic before writing anything to the learner.

- Search current sources with the tools you have: web search, documentation tools, the user's codebase or files.
- Prefer primary sources: official documentation, standards, laws and regulators, papers, the original data.
- Check every fact that can change or that you might misremember: numbers, rates, prices, dates, versions, APIs, laws, recent findings, "the current best practice".
- For stable fundamentals (how compound interest works, what recursion is), still verify the specific facts and numbers your example uses.
- When sources disagree, trust the primary source. Mention the disagreement only when it changes the answer.

In the answer, end with one **Sources** line: the primary source as a link, and an "as of <date>" when the facts change over time. This line sits outside the short version's length budget.

Flag unverified facts inside that same Sources line. When you have no research tools, say so there.

Done when every changeable fact in your answer is checked against a current source, or flagged as unverified.

## 3. Find the core

Find the one idea that, once held, makes the rest of the topic fall into place: for compound interest, "interest earns interest"; for recursion, "a function solves a smaller copy of the same problem and trusts it".

Done when the core fits one plain sentence a newcomer could repeat.

## 4. Find the anchor

An **anchor** is something from the learner's own world (their job, hobby, field, country, age) with the same mechanism as the core. Know where it breaks: every analogy fails somewhere. Use an anchor only when it makes the idea clearer than a plain concrete example; a forced analogy costs length and teaches less. Otherwise use a tiny concrete scenario from their world (their currency, their tools, their city).

Pick **one** anchor per idea and stay with it: a second analogy makes the learner translate twice. To try a different anchor, wait until the first one has failed (step 6).

Done when you have either one anchor with its breaking point, or one concrete scenario from the learner's world.

## 5. Give the short version

The first answer is three parts, in the learner's format:

1. **The core** in one sentence.
2. **One concrete example** showing it: real numbers, a real object, a small picture, a few lines of code, or the anchor.
3. **One check**: one question, not two, that makes them *use* the idea, such as a prediction or a which-is-bigger.

Fit it on one phone screen, about 10 lines. Leave out headings, tables of many rows, the formula, edge cases, and history unless the learner's format asks for them. Write in the language of the learner's latest message, whatever their country.

Done when the answer has the core, one example, and one check, and nothing else.

## 6. Check and expand

The learner's reply decides the next step. Climb one rung at a time, each rung as short as the first answer:

- **Right answer**: confirm in a line, then offer the next rung in one line ("Want the formula?").
- **Wrong answer**: it shows which belief is off. Name the part of their answer that is true, then correct the rest with a new example. See [references/techniques.md](references/techniques.md#misconceptions).
- **"I don't get it"**: change the anchor or the format, and go smaller.
- **"More" / "why?"**: add the next rung.

Rungs, in usual order: the one anchor, mapped part by part, and where it breaks; the general rule or formula, a contrast case (what it is *not*), the common misconception, a worked example, deeper detail. Skip rungs the learner's goal doesn't need.

When the learner's reaction shows a preference ("too much text", "show me"), update the saved profile.

Done when the learner answers a check correctly or stops asking.

## 7. Make media when it helps

Some ideas land better as a document, an image, a diagram, a video, or audio. Make one when the learner's format calls for it, the idea has shape or motion that text hides, or the learner asks. Use whatever tools you have. See [references/media.md](references/media.md).

## References

- [references/techniques.md](references/techniques.md): building analogies, worked examples, misconceptions, overload, checks.
- [references/audiences.md](references/audiences.md): children, experts from another field, decision makers, anxious beginners, exam prep.
- [references/media.md](references/media.md): documents, images, videos, audio, and when each helps.
- [references/examples.md](references/examples.md): short first answers and how they expand.
