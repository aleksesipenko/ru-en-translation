# Translation Examples — Calibration Reference

These examples demonstrate expected output quality and format for each translation mode and direction. Use them to calibrate your own translation work.

---

## Example 1: RU→EN — Academic text (Mode 1: Faithful default)

**Source (RU):**
> Влияние жанрово-стилистических особенностей исходного текста на качество нейросетевого перевода представляет собой недостаточно изученную проблему, несмотря на значительный прогресс в области машинного перевода на основе больших языковых моделей. Можно предположить, что различные жанры предъявляют неодинаковые требования к переводческой стратегии, и это обстоятельство может существенно влиять на итоговое качество перевода.

**Translation (EN):**
> The influence of the source text's genre and stylistic features on neural machine translation quality remains an underexplored problem, despite significant progress in machine translation based on large language models. It can be hypothesized that different genres impose different requirements on translation strategy, and this factor may substantially affect the resulting translation quality.

**Why this works:**
- "Представляет собой недостаточно изученную проблему" → "remains an underexplored problem" (natural English academic phrasing, not a calque like "represents an insufficiently studied problem").
- "Можно предположить" → "It can be hypothesized" (hedging preserved, not strengthened to "We argue" or "It is clear").
- "может существенно влиять" → "may substantially affect" (modality preserved: "may," not "will" or "does").
- Register is academic but not pompous.
- No information added or lost.

---

## Example 2: EN→RU — News / reportage (Mode 1: Faithful default)

**Source (EN):**
> European regulators announced Tuesday that they would impose new restrictions on the use of AI-generated content in political advertising, citing concerns about voter manipulation ahead of upcoming elections. The decision, which takes effect in September, has drawn criticism from tech industry groups who argue it could stifle innovation.

**Translation (RU):**
> Европейские регуляторы объявили во вторник о введении новых ограничений на использование контента, сгенерированного с помощью ИИ, в политической рекламе, ссылаясь на опасения по поводу манипулирования избирателями в преддверии предстоящих выборов. Решение, вступающее в силу в сентябре, вызвало критику со стороны представителей технологической отрасли, которые утверждают, что оно может сдерживать инновации.

**Why this works:**
- Attribution preserved: "citing concerns" → "ссылаясь на опасения" (who said it and why is clear).
- "who argue it could stifle innovation" → "которые утверждают, что оно может сдерживать инновации" (reported speech structure preserved, modality "could" → "может" preserved).
- Journalistic register maintained; not overly formal, not casual.
- "AI-generated content" → "контент, сгенерированный с помощью ИИ" (natural Russian construction, not a calque).

---

## Example 3: RU→EN — Legal/formal (Mode 2: Conservative)

**Source (RU):**
> В соответствии с пунктом 3.2 настоящего Договора, Исполнитель обязуется выполнить работы в сроки, установленные Техническим заданием, при условии своевременного предоставления Заказчиком необходимой документации и материалов.

**Translation (EN):**
> In accordance with Clause 3.2 of this Agreement, the Contractor shall perform the work within the timeframes specified in the Terms of Reference, subject to timely provision by the Client of the required documentation and materials.

**Why this works:**
- "Обязуется" → "shall" (correct legal English for binding obligation, not "will" or "agrees to").
- "При условии" → "subject to" (standard legal English conditional, preserving the conditionality).
- "Техническое задание" → "Terms of Reference" (established legal/contractual equivalent).
- No smoothing or casualization. The translation reads as a legal clause should.
- Structure is close to the source because legal precision requires it.

---

## Example 4: EN→RU — Popular science (Mode 3: Genre-preserving)

**Source (EN):**
> Here's the thing about black holes: they don't actually suck things in. That's a common misconception. A black hole with the mass of our Sun would have exactly the same gravitational pull as our Sun does right now. You could orbit it just fine. The difference is what happens when you get too close — past the event horizon, not even light can escape. It's not a cosmic vacuum cleaner; it's more like a point of no return.

**Translation (RU):**
> Вот что важно понимать о чёрных дырах: они на самом деле ничего не «засасывают». Это распространённое заблуждение. Чёрная дыра с массой нашего Солнца обладала бы точно такой же силой притяжения, как и само Солнце сейчас. Вы спокойно могли бы вращаться вокруг неё по орбите. Разница в том, что происходит, когда вы подбираетесь слишком близко — за горизонтом событий даже свет не может вырваться наружу. Это не космический пылесос, а скорее точка невозврата.

**Why this works:**
- The conversational, explanatory tone is preserved. "Here's the thing" → "Вот что важно понимать" (not a literal translation, but preserves the same rhetorical function: grabbing attention and setting up a correction).
- The metaphor "cosmic vacuum cleaner" → "космический пылесос" works in Russian; no need to change it.
- "Point of no return" → "точка невозврата" (established Russian equivalent).
- Direct address ("You could orbit it") → "Вы спокойно могли бы" (preserved, natural in Russian popular science).
- Scientific precision maintained alongside accessibility.

---

## Example 5: Audit / Post-edit mode

**Source (RU):**
> Результаты проведённого эксперимента позволяют утверждать, что крупные языковые модели демонстрируют неодинаковую эффективность при переводе текстов различных жанров. В частности, наибольшие затруднения вызывают тексты художественного стиля, тогда как информационные и научно-популярные тексты переводятся с относительно высоким качеством.

**Existing translation (weak):**
> The results of the conducted experiment allow to assert that large language models demonstrate unequal effectiveness in translating texts of various genres. In particular, the greatest difficulties are caused by texts of artistic style, while informational and popular science texts are translated with relatively high quality.

**Audit result:**

**Problems found:**
- [M8] "allow to assert" — calque of "позволяют утверждать"; ungrammatical in English
- [M8] "demonstrate unequal effectiveness" — calque of "демонстрируют неодинаковую эффективность"; awkward
- [M8] "the greatest difficulties are caused by texts of artistic style" — calque preserving Russian impersonal passive structure
- [M1] "texts of artistic style" — overly literal; "artistic style" is not standard English genre terminology in translation studies
- [m1] "the conducted experiment" — unnecessary "conducted"; in English just "the experiment" works
- [m2] Overall translationese: grammatically parseable but does not read like natural English academic prose

**Corrected translation:**
> The experimental results suggest that large language models vary in effectiveness when translating texts across different genres. Literary texts proved the most challenging, whereas informational and popular-science texts were translated at a relatively high quality level.

**Key fixes:**
- "позволяют утверждать" → "suggest" (natural English academic verb; preserves slight hedging)
- "демонстрируют неодинаковую эффективность" → "vary in effectiveness" (idiomatic English)
- "тексты художественного стиля" → "literary texts" (correct English term in translation studies context)
- "наибольшие затруднения вызывают" → "proved the most challenging" (restructured from Russian impersonal passive to English active construction)
- Removed "conducted" as redundant
- Overall: removed calques, restructured for English academic norms, preserved all meaning

---

## Example 6: RU→EN — Literary fragment (Mode 3: Genre-preserving)

**Source (RU):**
> Он вышел на улицу, и город принял его — равнодушно, как принимает всех. Фонари горели жёлтым, тротуары блестели после дождя, и в каждой витрине отражался кто-то чужой, идущий мимо.

**Translation (EN):**
> He stepped outside, and the city took him in — indifferently, as it takes in everyone. The streetlights burned yellow, the sidewalks glistened after rain, and in every shop window a stranger walked past, reflected.

**Why this works:**
- Rhythm is preserved: short independent clauses connected by commas and "and," mirroring the original's cadence.
- "Принял его — равнодушно, как принимает всех" → "took him in — indifferently, as it takes in everyone" (the dash and the rhythm of the aside are preserved; "took him in" captures both acceptance and absorption).
- "Кто-то чужой, идущий мимо" → "a stranger walked past, reflected" — restructured for English but the image is preserved: the reflection in the glass, the alienation. The participle "идущий" becomes a finite verb because English handles this more naturally as action.
- No explanation added. No improvement of the author's text. The mood (urban alienation, indifference, wet city at night) comes through intact.

---

## Example 7: Translation + notes (Mode 4)

**Source (RU):**
> Согласно имеющимся данным, применение метода обратного перевода (back-translation) в качестве инструмента оценки качества машинного перевода имеет существенные ограничения, поскольку симметричность ошибок при двойном переводе может создавать ложное впечатление адекватности.

**Translation (EN):**
> According to available evidence, using back-translation as a quality assessment tool for machine translation has significant limitations, since the symmetry of errors in double translation can create a false impression of adequacy.

---
**Translation notes:**
- ⚠ RISK: TERM — "адекватность" translated as "adequacy." In translation studies, "adequacy" has a specific technical meaning (closeness to source text, as opposed to "acceptability" or "fluency"). The Russian "адекватность" can mean either general appropriateness or this technical sense. Context suggests the technical reading, but verify against the surrounding text.
- ℹ NOTE — "имеющимся данным" → "available evidence" rather than "available data" because the source likely refers to published research findings, not datasets. "Available data" would be appropriate if discussing quantitative results specifically.
- ℹ NOTE — "ложное впечатление" → "false impression" (direct equivalent; "misleading appearance" was considered but "impression" matches the cognitive framing of the original).
