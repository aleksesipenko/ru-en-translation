# RU↔EN Translation Skill for Claude Code

Production-grade Russian↔English translation skill — genre-aware, register-aware, terminology-safe.

Built as a [Claude Code custom skill](https://docs.anthropic.com/en/docs/claude-code/skills) that transforms Claude into a disciplined translator instead of a generic "make it sound nice" engine.

## Why

Raw LLM translation is often superficially fluent but fails in ways that matter:

- **Genre flattening** — legal clauses, news reports, literary prose, and academic papers all come out in the same neutral tone
- **Register drift** — formal text gets casualized, plain text gets inflated into pseudo-academic jargon
- **False fluency** — the translation reads smoothly but silently distorts meaning
- **Terminology inconsistency** — the same term translated three different ways in one document
- **Source-language interference** — calques and translationese that make the output feel "translated"
- **Lost hedging and modality** — "may suggest" becomes "shows," turning a hypothesis into a claim

This skill addresses all of these systematically.

## What it does

| Mode | Use case |
|------|----------|
| **Faithful default** | Balanced accuracy + naturalness + register preservation |
| **Conservative** | Legal, formal, technical — minimal interpretive freedom |
| **Genre-preserving** | Literary, expressive — voice and rhythm are central |
| **Translation + notes** | Translation followed by 2–6 notes on difficult decisions |
| **Audit / post-edit** | Diagnose and fix an existing weak translation |

The skill automatically detects the appropriate mode from context, or you can request one explicitly.

### Genre awareness

Each genre gets its own translation strategy:

- **Academic / research** — conceptual precision, hedging preservation, no pomposity
- **Legal / formal** — term stability, zero interpretive embellishment
- **News / reportage** — attribution handling, journalistic register
- **Popular science** — accessibility, explanatory clarity
- **Literary / expressive** — voice, rhythm, imagery

### Built-in quality control

Every translation runs through a structured self-check before output:
- Semantic accuracy (nothing omitted, nothing invented)
- Terminology consistency
- Register match
- Genre fidelity
- Target-language naturalness
- Pragmatic force preservation

### Error taxonomy for audits

When auditing existing translations, problems are classified with a clear severity system:

| Severity | Examples |
|----------|----------|
| **Critical** | Omission, mistranslation, opposite meaning, wrong referent |
| **Major** | Register shift, genre flattening, terminology error, calque |
| **Minor** | Awkward phrasing, translationese, collocation errors |

## Installation

### Claude Code (CLI / Desktop / IDE)

```bash
claude install-skill aleksesipenko/ru-en-translation
```

Or manually: copy the `SKILL.md` file and the `references/` directory into your Claude Code skills directory.

### Other environments

The core logic lives in `SKILL.md`. Adapt it to your platform's skill/prompt format.

## Usage

Once installed, the skill activates automatically when you:

- Ask to translate text between Russian and English
- Paste text in one language and ask for the other
- Ask to post-edit or audit an existing translation
- Ask to check translation quality
- Work with bilingual documents

**Examples:**

```
переведи этот текст на английский: [text]
```

```
translate to Russian: [text]
```

```
audit this translation — here's the source and the existing translation: [...]
```

```
translate in conservative mode: [legal text]
```

```
translate with notes: [text]
```

## Project structure

```
SKILL.md                          # Main skill definition
references/
  genre-profiles.md               # Translation strategy per genre
  quality-checklist.md             # Structured quality review + error taxonomy
  examples.md                     # Worked examples for calibration
```

## How it works

The skill encodes a structured translation workflow:

1. **Detect** direction, genre, and communicative type
2. **Scan** for risks (terminology, realia, register markers, ambiguities)
3. **Translate** using the appropriate mode and genre profile
4. **Self-check** against the quality checklist
5. **Revise** if the self-check reveals problems
6. **Output** in the requested format

This isn't prompt engineering theater — it's a distillation of real translation quality patterns discovered through systematic comparison of LLM translation output across genres.

## License

MIT
