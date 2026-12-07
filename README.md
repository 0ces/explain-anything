# explain-anything

An agent skill that teaches Claude (or any agent that reads `SKILL.md` skills) to explain any topic so the person in front of it actually learns it.

Most explanations fail the same way: they are pitched at an imagined average reader, start with definitions, and end with "does that make sense?". This skill makes the agent:

1. **Read the learner**: what they already know, why they want it, how deep to go.
2. **Find the core**: the one idea that makes the rest fall into place.
3. **Find the anchor**: something from the learner's own world with the same shape, plus where that analogy breaks.
4. **Build the explanation**: concrete example before abstract rule, one new idea at a time, contrast cases, and the common misconception headed off.
5. **Check understanding**: a small question that makes the learner *use* the idea, and adapt from the answer.

The same topic comes out differently for a 10-year-old, a software engineer, and a nervous beginner. See [`explain-anything/references/examples.md`](explain-anything/references/examples.md).

## Install

### Claude Code

```bash
git clone https://github.com/<you>/explain-anything.git
cp -r explain-anything/explain-anything ~/.claude/skills/
```

Restart Claude Code. The skill fires on its own when you ask to explain, teach, simplify or "ELI5" something, or say you're confused. You can also call it directly with `/explain-anything`.

### Claude.ai and the Claude apps

Zip the `explain-anything/` folder (the one holding `SKILL.md`) and upload it under **Settings → Capabilities → Skills**.

### Other agents

The skill is plain Markdown. Point your agent at `explain-anything/SKILL.md`, or paste it into a system prompt.

## Layout

```
explain-anything/
  SKILL.md                 the five steps
  references/
    techniques.md          analogies, worked examples, misconceptions, overload, checks
    audiences.md           children, experts, decision makers, anxious beginners, exam prep
    examples.md            full worked examples, same topic for different learners
```

## Contributing

Issues and pull requests are welcome, especially:

- New worked examples in `references/examples.md`, ideally the same topic for two different learners.
- Audiences missing from `references/audiences.md`.
- Cases where the skill produced an explanation that did not land: what the learner asked, what came out, what would have worked.

Keep `SKILL.md` short. New material usually belongs in a reference file.

## License

MIT. See [LICENSE](LICENSE).
