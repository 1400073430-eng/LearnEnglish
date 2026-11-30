# Learning and review policy

Use a two-layer model: **FSRS-6 memory scheduling first, vocabulary-value ranking second**. Never treat review count itself as memory strength.

## Word-family state

Merge a lemma, plurals, tenses, participles, and ordinary derived forms into one family. Store when reliable:

`query_count`, `review_count`, `last_review`, `last_rating`, `lapses`, `stability (S)`, `difficulty (D)`, `due`, and `daily_frequency`.

Increment `query_count` when the lemma or any family form is queried. A query changes learning-value ranking, not the FSRS memory state.

## FSRS-6 memory scheduling

- Prefer a mature FSRS-6 implementation with its full default 21 parameters and desired retention `0.90`.
- Use default parameters until the learner has at least several hundred trustworthy review records; optimize only after enough personal data exists.
- Represent memory with retrievability `R`, stability `S` in days, and difficulty `D` from 1 to 10.
- When a full implementation is unavailable, estimate retrievability with:

  `R(t,S) = (1 + factor × t/S)^(-w20)`

  where `w20 = 0.1542` and `factor = 0.9^(-1/w20) - 1`.
- Use the mature implementation to update `S`, `D`, and `due`; do not hand-tune default FSRS parameters.

## Rating mapping

| Rating | Map from learner response |
|---|---|
| Again | Wrong, blank, or completely unable to recall. Record a lapse and enter short-term relearning. |
| Hard | Correct only with a substantial hint, or the learner says the word is unfamiliar. This is not a failure. |
| Good | Correct independently. |
| Easy | Fast and complete recall of meaning, spelling, and key forms. |

Never record forgotten material as `Hard`; use `Again`.

## Candidate pool

Build candidates in this order:

1. Due families where `due <= today`.
2. High-risk families where `R < 0.90`.
3. New families or families lacking enough review history.
4. A small rotation from the remainder.

All due words outrank not-due words.

## Ranking learned families

Normalize each component to 0–1:

```text
memory_urgency = clamp((0.90 - R) / 0.90, 0, 1)
query_score = ln(1 + query_count) / ln(1 + max_query_count)
frequency_score = normalized modern American daily-use frequency
lapse_score = min(lapses / 3, 1)

priority = 0.65 × memory_urgency
         + 0.15 × query_score
         + 0.10 × frequency_score
         + 0.10 × lapse_score
```

If `max_query_count` is zero, set `query_score` to zero. Treat seriously overdue items as highest priority. High query frequency must never overpower imminent forgetting.

## Ranking new families

New words have no valid `R`. Rank their learning value with:

`new_priority = 0.60 × query_score + 0.40 × frequency_score`

Query count and daily frequency express learning value; they must not masquerade as memory strength.

## Daily 10-family quota

- Select 7 from due or low-`R` families, ordered by learned-family `priority`.
- Select 2 new families, ordered by `new_priority`.
- Select 1 low-weight family that has not appeared recently, preventing permanent neglect.
- If a category lacks candidates, give its places to due families first.
- Ask at most one question per family per day, but one question may test lemma, inflections, synonyms, confusing forms, and an example.

If fewer than 10 learned families exist, review all available families.

## Review flow and updates

- Mix English-to-Chinese, Chinese-to-English, fill-in-the-blank, lemma/inflection conversion, confusing-word distinction, antonym recall, sentence translation, and sentence production.
- Show questions first without answers unless the learner explicitly requests an answer key.
- After the learner responds, grade each family, map it to `Again`, `Hard`, `Good`, or `Easy`, and update `review_count`, `last_review`, `last_rating`, `lapses`, `S`, `D`, `R`, and `due`.
- Never mechanically lower priority because `review_count` increased. Let `R` and `due` control memory timing.

## Known starter vocabulary

Use these only when history confirms they remain active:

`assign, brigade, participate, throughout, aggression, against, territory, dock, orbit, below, civilization/civilisation, entrance, relocate, force, latest, wide, tactical, weapon, oppose, interfere/interference, external, reject, vow, territorial, dialogue, term, precondition, inconvenience, amount, slope/slop, dominate, respective`.

Repeated forms strengthen the same family: `rejects` strengthens `reject`; `relocating` strengthens `relocate`.

## Milestone and scheduling boundary

After more than 100 families, create a review passage for every 20 newly learned families, naturally using 20 learned words with full American-English learning support.

A Skill defines quiz behavior but cannot itself guarantee timed delivery. If the user asks for a scheduled quiz, use the platform’s scheduling capability and keep this Skill responsible for quiz content.
