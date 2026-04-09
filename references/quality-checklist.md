# Translation Quality Checklist and Error Taxonomy

Use this checklist as a structured self-review before finalizing any translation. Use the error taxonomy when doing audit/post-edit work or when diagnosing problems in an existing translation.

---

## Pre-output quality review

Run through these checks mentally before returning the translation. Each check catches a specific failure mode.

### 1. Semantic fidelity
- [ ] Every proposition in the source is present in the translation.
- [ ] No content has been invented or added.
- [ ] Logical relations (cause/effect, condition, concession, comparison) are preserved.
- [ ] Referents are correct (who did what to whom).
- [ ] Negation is preserved correctly.
- [ ] Numbers, dates, measurements are accurate.

### 2. Terminology
- [ ] Domain-specific terms are translated correctly.
- [ ] The same source term is translated the same way throughout (unless there is a reason for variation).
- [ ] No false friends have slipped through.
- [ ] Technical terms are not replaced with vague paraphrase.
- [ ] Established equivalents are used where they exist.

### 3. Register and tone
- [ ] The formality level of the translation matches the source.
- [ ] No unintended casualization of formal text.
- [ ] No unintended inflation of plain text.
- [ ] Bureaucratic markers are preserved where appropriate (legal, administrative).
- [ ] Conversational markers are preserved where appropriate (popular science, informal).

### 4. Genre fidelity
- [ ] The translation reads like the same genre in the target language.
- [ ] Genre conventions of the target language are respected.
- [ ] Genre-specific features (precision for legal, voice for literary, clarity for popular science) are protected.

### 5. Target-language naturalness
- [ ] No source-language calques.
- [ ] No awkward word-for-word structural transfers.
- [ ] Sentence structure follows target-language norms.
- [ ] Collocations are natural in the target language.
- [ ] The text does not feel "translated."

### 6. Pragmatic force
- [ ] Hedging is preserved (may/might/could, можно/может/по-видимому).
- [ ] Strong assertions remain strong.
- [ ] Instructions remain instructional.
- [ ] Warnings remain warnings.
- [ ] Persuasive force is preserved.
- [ ] Modality markers (must/should/may, должен/следует/может) are correctly mapped.

### 7. Boundaries check
- [ ] The output is a translation, not a summary.
- [ ] The output is a translation, not an adaptation.
- [ ] The output is a translation, not an explanation.
- [ ] No translator commentary is mixed into the translation body.
- [ ] No "improvements" to the author's ideas have been smuggled in.

---

## Compact error taxonomy

Use these categories when auditing an existing translation or explaining problems found.

### Critical errors (meaning change)

| Code | Error type | Description |
|------|-----------|-------------|
| C1 | Omission | Meaningful content from the source is missing |
| C2 | Addition | Content not in the source has been invented |
| C3 | Mistranslation | A word, phrase, or passage means something different from the source |
| C4 | Opposite meaning | The translation conveys the opposite of the source meaning |
| C5 | Wrong referent | Who/what is doing or receiving an action is misidentified |
| C6 | Logic distortion | Cause/effect, condition, or comparison relationships are wrong |

### Major errors (register, genre, terminology)

| Code | Error type | Description |
|------|-----------|-------------|
| M1 | Register shift | Formality level does not match the source |
| M2 | Genre flattening | Genre-specific features are lost |
| M3 | Terminology error | Domain term is translated incorrectly |
| M4 | Terminology inconsistency | Same term translated differently without justification |
| M5 | False friend | A cognate-based mistranslation |
| M6 | Pragmatic force shift | Hedging lost, assertion weakened/strengthened, modality changed |
| M7 | Named entity error | Proper noun, title, or institutional name is wrong |
| M8 | Calque | Source-language structure transferred word-for-word |

### Minor errors (style, polish)

| Code | Error type | Description |
|------|-----------|-------------|
| m1 | Awkward phrasing | Grammatically correct but unnatural in target language |
| m2 | Translationese | Text feels translated even if no single error is identifiable |
| m3 | Collocation error | Words combined in a way that is unnatural in the target language |
| m4 | Punctuation/formatting | Punctuation conventions of target language not followed |
| m5 | Slight style loss | Minor voice or rhythm element not preserved |

---

## Risk label system

When providing translation notes, use these labels for quick severity signaling:

- **⚠ RISK: HIGH** — genuine ambiguity in the source, multiple valid readings, the chosen interpretation could be wrong
- **⚠ RISK: TERM** — terminology choice that might not match the user's preferred usage; alternative exists
- **⚠ RISK: REGISTER** — register judgment call; the translation could reasonably be more or less formal
- **⚠ RISK: GENRE** — genre convention conflict between source and target language norms
- **ℹ NOTE** — informational; explains a non-obvious choice but no real risk

---

## Audit mode procedure

When auditing an existing translation:

1. Read source and translation side by side, sentence by sentence.
2. For each problem found, classify using the error taxonomy above.
3. Assess severity: critical / major / minor.
4. Produce corrected translation.
5. List key fixes using the error codes.

Output format:
```
**Problems found:**
- [C3] "phrase X" → mistranslation of "исходная фраза" (means Y, not X)
- [M1] Overall register too casual for an academic source
- [M8] "принять решение" → "to accept a decision" is a calque; should be "to make a decision"
- [m1] Paragraph 2, sentence 3: awkward phrasing

**Corrected translation:**
[full corrected text]

**Key fixes:**
- Fixed meaning of [term] from X to Y
- Raised register to match academic source
- Removed calque in [location]
- Smoothed phrasing in [location]
```
