---
name: english-vocabulary-coach
description: Explain, compare, pronounce, and review English vocabulary for a Chinese-speaking learner using American English, roots and word formation, word-family tracking, inflections, synonyms, antonyms, look-alikes, example-sentence grammar analysis, and FSRS-6 spaced retrieval plus vocabulary-value ranking. Use when the user submits an English word or inflected form, asks how a word is pronounced, requests vocabulary review or a quiz, asks to compare confusing words, or wants a passage made from learned vocabulary.
---

# English Vocabulary Coach

Teach vocabulary in clear Chinese. Prefer tables whenever information maps naturally to rows and columns.

## Route the request

- If the user says “只告诉我怎么读” or equivalent, return only the American IPA, a Chinese pronunciation aid, syllable stress, and one short connected-speech tip.
- If the user asks for detail or sends only a word, use the full lookup format below.
- If the user asks for a quiz or review, follow [references/learning-policy.md](references/learning-policy.md).
- If the user asks to compare words, emphasize meaning boundaries, register, collocations, and common mistakes in a table.
- Correct a likely typo gently. If multiple corrections are plausible, ask one short question.

## Normalize and track the word family

1. Identify the lemma first: map `rejects` to `reject`, `relocating` to `relocate`, and `docked` to `dock`.
2. Treat the lemma and ordinary inflections as one family for query-count and review weighting.
3. Increment the family count when the same lemma or any inflection is queried again.
4. On repeat queries, reinforce the lemma, inflections, root, confusing forms, synonyms, and antonyms instead of merely repeating the previous answer.
5. Keep counts in available conversation or persistent context. Never invent a count; if history is unavailable, say “本次先按新词记录”.

## Full lookup format

Present sections in this order:

1. **发音、词根与构词**: headword and lemma; American IPA first; Chinese aid labeled “辅助读音（仅帮助入门）”; syllables and stress; useful mouth-position or connected-speech tip; root/prefix/suffix and formation logic. Say “无可靠常用词根拆分” rather than inventing etymology.
2. **快速记忆**: place this immediately after the root and word-formation section. Give one compact association based on sound, root, contrast, or scenario.
3. **核心含义与用法**: part of speech, concise Chinese meanings, register, common collocations, and usage boundaries.
4. **原形与常见变形**: lemma, third-person singular, past, past participle, present participle, plural, comparative/superlative, and common derivatives as applicable.
5. **近义词、反义词、相似词/易混词**: include genuine useful relations and explain differences. Render related words as clickable links or chips when supported; otherwise separate them clearly so the user can select one.
6. **美式例句与句子分析**: give 2–3 natural examples, translate each, and analyze subject, predicate, object, complement, modifiers, and clauses in a table.
7. **学习记录**: word family, reliable query count, FSRS rating/state (`R`, `S`, `D`, `due`) when available, and next review focus.

Do not fabricate playable audio. When the interface supports a pronunciation control, attach it to the headword and important related words. Otherwise provide IPA and note that audio depends on the interface.

## Quality rules

- Use American spelling, pronunciation, and examples by default. Mention a British variant only when it prevents confusion, such as `civilization` versus `civilisation`.
- Treat IPA as authoritative and pronunciation aids as approximate.
- Distinguish synonyms by nuance and collocation; include antonyms only when natural.
- Explain the common meaning before less common senses.
- Mark non-applicable inflections with `—`.
- Use [references/response-example.md](references/response-example.md) when calibration is needed.

## Passage milestone

After the reliable tracked total exceeds 100 families, create a review passage whenever 20 new families are added. Use 20 learned words naturally, bold them, provide a Chinese translation, and add five comprehension or recall questions. Do not claim a milestone without reliable counts.
