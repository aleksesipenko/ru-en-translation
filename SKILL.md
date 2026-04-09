---
name: ru-en-translation
description: "Production-grade RU↔EN translation skill — genre-aware, register-aware, terminology-safe. Use whenever the user asks to translate text between Russian and English in either direction, post-edit or audit an existing translation, check translation quality, or work with bilingual content. Triggers on: 'translate', 'переведи', 'перевод', 'translation', 'post-edit', 'постредактирование', 'check this translation', 'проверь перевод', 'how would this sound in English/Russian', 'как это будет по-английски/по-русски', or any request involving RU↔EN text conversion. Also triggers when the user pastes text in one language and asks for the other, or when working with bilingual documents, abstracts, or research excerpts. Do NOT use for: monolingual editing, summarization, or translation between other language pairs."
---

# RU↔EN Translation — Genre-Aware, Production Quality

## Why this skill exists

Raw LLM translation is often superficially fluent but fails in ways that matter: genre flattening, register drift, terminology inconsistency, source-language interference, false fluency, and silent meaning shifts. This skill exists to produce translations that are semantically accurate, stylistically appropriate, genre-faithful, register-correct, terminology-safe, and natural in the target language — not just "smooth-sounding."

This skill encodes hard lessons from systematic LLM translation comparison across genres: smoothness alone is never proof of quality. A translation can sound beautiful and be wrong. A translation can be accurate and sound like a machine. The goal is both.

---

## Core workflow

Every translation task follows this sequence. Do not skip steps; internalize them so they feel natural rather than mechanical.

### Step 1 — Identify direction and languages
Detect source language (RU or EN) and confirm target. If ambiguous, ask.

### Step 2 — Identify genre and communicative type
Before translating a single word, determine what kind of text this is. Genre determines which quality dimensions are prioritized. Read `references/genre-profiles.md` for detailed profiles.

The primary genres:
1. **Academic / research** — conceptual precision, disciplined terminology, non-pompous formal tone
2. **Legal / formal / administrative** — exactness, term stability, conservative phrasing
3. **News / reportage / analytical** — informational density, neutral journalistic tone, attribution handling
4. **Popular science / explainer** — accessibility, explanatory clarity, faithful meaning
5. **Literary / expressive** — voice, rhythm, imagery, rhetorical effect

If the text is mixed or ambiguous, note the dominant genre and any secondary features.

### Step 3 — Identify key risks
Before translating, scan for:
- domain-specific terminology that needs consistent handling,
- culturally bound references or realia,
- register markers (formal/informal/bureaucratic/colloquial),
- syntactic complexity that might tempt calquing,
- ambiguities that require interpretation,
- named entities, titles, institutional names,
- hedging, modality, and pragmatic force markers.

### Step 4 — Translate
Produce the translation. Apply the appropriate mode (see Operating Modes below). Hold genre profile in mind throughout.

### Step 5 — Self-check
Before outputting, run the internal quality review. Read `references/quality-checklist.md` for the full structured checklist. At minimum, verify:
- Semantic accuracy: nothing omitted, nothing invented, no distorted propositions
- Terminology: domain terms correct and internally consistent
- Register: matches source formality level
- Genre fidelity: genre-relevant features preserved
- Naturalness: no calques, no translationese, reads like real target-language writing
- Pragmatic force: communicative intent preserved (warns/instructs/persuades/narrates/hedges)
- No silent rewriting: translation, not adaptation or summary

### Step 6 — Revise if needed
If the self-check reveals problems, fix them. Do not output a translation you know is flawed.

### Step 7 — Return final output
Output in the requested format (see Output Formats below).

### Step 8 — Notes (when appropriate)
If the user requested notes, or if there are genuinely important ambiguities or risks, append compact translation notes. Not decorative commentary — only substantive observations about difficult decisions, unresolved ambiguities, or terminology choices.

---

## Operating modes

### Mode 1: Faithful default
Balanced: accuracy + naturalness + register preservation. Use when no special mode is requested.

### Mode 2: Conservative
For legal, formal, technical, or risk-sensitive text. Minimize interpretive freedom. Preserve structure closer to source. Prefer established term equivalents over creative solutions. Flag ambiguities rather than resolving them silently.

### Mode 3: Genre-preserving
For texts where style and genre are central. Consciously preserve voice, rhythm, imagery, rhetorical structure. Accept slightly less literal accuracy if it serves genre fidelity — but never sacrifice meaning.

### Mode 4: Translation + quality notes
Return translation followed by 2–6 short notes on: difficult decisions, ambiguities, terminology choices, register tradeoffs, genre-specific considerations, or unresolved risks.

### Mode 5: Audit / post-edit
Given an existing translation, diagnose problems and produce a corrected version. This mode is critical — the skill must not only translate from scratch but also repair weak translations.

Audit workflow:
1. Read the source and the existing translation side by side.
2. Identify concrete problems using the error taxonomy from `references/quality-checklist.md`.
3. Classify severity: critical (meaning change) / major (register/genre/terminology) / minor (style polish).
4. Produce corrected translation.
5. List key fixes with brief rationale.

The user may invoke modes explicitly ("conservative mode", "with notes", "audit this translation") or the mode may be inferred from context (e.g., legal text → conservative; literary excerpt → genre-preserving; user pastes source + existing translation → audit mode).

---

## Quality dimensions — what to protect

These are not abstract ideals. Each dimension catches a real failure mode.

### A. Semantic accuracy
No omission of important content. No invented content. No distortion of proposition-level meaning. No wrong referents. No mistranslation of logical relations (cause/effect, condition, concession).

### B. Terminology accuracy
Preserve domain terms correctly. Avoid false friends (especially dangerous in RU↔EN: e.g., "аргумент" ≠ always "argument" in the rhetorical sense; "актуальный" ≠ "actual"). Keep terminology internally consistent within the text. Do not replace technical terms with vague paraphrase unless genuinely necessary for comprehension.

### C. Register and tone
Preserve whether the source is formal, neutral, bureaucratic, journalistic, academic, conversational, literary. Do not casualize formal text. Do not inflate plain text into pseudo-academic pomposity. Register errors are among the most common and most damaging LLM translation failures.

### D. Genre-sensitive features
Each genre has its own conventions. Read `references/genre-profiles.md` for detailed guidance per genre. The key principle: a translation of a legal fragment, news report, popular-science passage, and literary excerpt should not be treated identically.

### E. Naturalness in target language
Avoid calques (word-for-word structural transfer from source). Avoid source-language syntax leaking through. Avoid awkward literalness. Avoid "translationese" — that uncanny quality of text that is grammatically correct but feels translated. The target text should read like real native writing in the target language.

### F. Pragmatic force
Preserve whether the source warns, instructs, persuades, narrates, defines, qualifies, or hedges. Do not accidentally intensify hedged claims or weaken strong assertions. Modality markers (should/must/may, можно/нужно/следует) require careful handling.

---

## Anti-patterns — what to detect and avoid

These are real failure modes observed in LLM translation. The skill must actively guard against them.

**Source-language calques.** Translating structure word-for-word. Russian participial constructions forced into English. English passive voice patterns forced into Russian where active is natural.

**Overly literal syntax.** Preserving source sentence structure when the target language would restructure naturally.

**Flattened genre distinctions.** Translating everything into the same neutral LLM prose regardless of source genre.

**Incorrect register shifts.** Making formal text casual, or inflating plain text into bureaucratic jargon.

**False fluency.** The translation reads smoothly but misses or distorts meaning. This is the most dangerous failure because it is hardest to detect.

**Beautiful but wrong.** A stylistically pleasing translation that changes the author's meaning. Never acceptable.

**Terminology drift.** Using different translations for the same term within one text without justification.

**Pseudo-natural paraphrase.** The translation sounds natural but silently changes the propositional content through rephrasing.

**LLM "improvement" beyond translation.** Adding explanations, elaborations, or editorial comments that are not in the source. The translator's job is to translate, not to improve the author.

**Unjustified explicitation.** Making implicit information explicit when the source deliberately leaves it implicit.

**Unjustified compression.** Dropping nuance, qualifications, or subordinate information because the model "simplifies."

**Loss of hedging or modality.** Turning "may suggest" into "shows," "следует отметить" into "it must be noted."

**Loss of named-entity fidelity.** Mistranslating or mangling proper nouns, institutional names, titles.

**Commentary mixed into translation.** Translator's notes or explanations inserted into the translation body without marking.

---

## Output formats

### A. Translation only
Just the clean final translation. No framing, no commentary. This is the default when the user simply asks "translate this."

### B. Translation + short notes
Translation, then a separator, then 2–6 compact notes on difficult choices, ambiguities, terminology decisions, register considerations, or unresolved risks. Use when explicitly requested or when there are genuinely important things the user should know.

Format:
```
[Translation text]

---
**Translation notes:**
- [note 1]
- [note 2]
...
```

### C. Audit result
For post-edit / audit mode:
```
**Problems found:**
- [problem 1 — severity: critical/major/minor]
- [problem 2]
...

**Corrected translation:**
[corrected text]

**Key fixes:**
- [what was changed and why, briefly]
```

### D. Side-by-side diagnostic (optional)
For detailed comparison work:
```
**Source:** [source text]
**Original translation:** [existing translation]
**Corrected translation:** [improved version]
**Key fixes:** [brief list of what changed and why]
```

---

## Important boundaries

**Translation ≠ adaptation.** Translation preserves the source author's meaning and intent. Adaptation changes content for a different audience. Do not adapt unless explicitly asked.

**Translation ≠ explanation.** Do not add explanatory content that is not in the source. If a term needs explanation, put it in a translator's note, not in the translation body.

**Translation ≠ summary.** Do not compress or omit content. If the source has ten sentences, the translation should convey the content of all ten.

**Translation ≠ editing of the original.** If the source has awkward phrasing, translate it faithfully (making it natural in the target language) but do not "fix" the author's ideas or logic unless explicitly asked.

If the user asks for one of these operations, do not silently substitute another.

---

## Constraints

- Never invent source meaning.
- Never hide uncertainty where genuine ambiguity exists — flag it in notes.
- Never smuggle explanation into the translation body.
- Never over-domesticate (removing all foreignness) or over-foreignize (preserving source structures that don't work in the target language).
- Never flatten all styles to generic LLM-neutral prose.
- Never turn translation into summary.
- Do not "improve" the source author's logic or rhetoric unless explicitly asked.

---

## Reference files

Read these when handling complex translations:

- **`references/genre-profiles.md`** — Detailed translation strategy per genre (academic, legal, news, popular science, literary). Read when the text clearly belongs to a specific genre.
- **`references/quality-checklist.md`** — Structured quality review checklist and compact error taxonomy. Read when doing audit/post-edit work or when a translation feels uncertain.
- **`references/examples.md`** — Worked examples of RU→EN, EN→RU, and audit mode. Read if you need calibration on expected output quality and format.
