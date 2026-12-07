# explain-anything

An agent skill that teaches Claude (or any agent that reads `SKILL.md` skills) to explain any topic so the person in front of it actually learns it.

Most explanations fail the same way: they are pitched at an imagined average reader, dump everything at once, and end with "does that make sense?". This skill makes the agent:

1. **Know the learner**: a quick interview the first time (numbers, pictures, stories, code, hands-on or audio? a few lines or a deep dive?), saved as a learning profile for next time.
2. **Research first**: check current sources before explaining, because training data can be outdated or wrong. Name the source.
3. **Find the core**: the one idea that makes the rest fall into place.
4. **Find the anchor**: something from the learner's own world with the same shape, plus where that analogy breaks.
5. **Start short**: the core, one concrete example, one check question. About one phone screen.
6. **Check and expand**: the learner's answer decides the next rung (formula, contrast, misconception, deeper detail), one small step at a time.
7. **Make media when it helps**: documents, diagrams, images, videos or audio, using whatever tools the agent has. It also suggests speaking questions (e.g. Whisper) and listening to answers (e.g. ElevenLabs).

The same topic comes out differently for a 10-year-old, a software engineer, and a nervous beginner. See [`explain-anything/references/examples.md`](explain-anything/references/examples.md).

## Install

### Claude Code

```bash
git clone https://github.com/0ces/explain-anything.git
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
  SKILL.md                 the seven steps
  references/
    techniques.md          analogies, worked examples, misconceptions, overload, checks
    audiences.md           children, experts, decision makers, anxious beginners, exam prep
    media.md               documents, images, video, audio, and when each helps
    examples.md            short first answers and how they expand
```

## Contributing

Issues and pull requests are welcome, especially:

- New worked examples in `references/examples.md`, ideally the same topic for two different learners.
- Audiences missing from `references/audiences.md`.
- Cases where the skill produced an explanation that did not land: what the learner asked, what came out, what would have worked.

Keep `SKILL.md` short. New material usually belongs in a reference file.

## License

MIT. See [LICENSE](LICENSE).
