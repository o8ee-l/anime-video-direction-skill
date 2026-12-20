# Facial Expressions — timing, framing, meaning

Core principle: **anime acting lives in the eyes, the mouth, and the reaction shot — write the reaction as an action.** Reaction timing = notice → process → reveal: a half/full beat of stillness *before* the expression changes; the eyes land first, then lids/brows, then mouth/body at smaller amplitude. One star per beat.

Also give each character a **signature expression** that is held most of the time and re-stamped in close-ups; expressions change only at story beats. This is both a directing device (the audience reads the character instantly) and a consistency device (a held expression is an identity anchor).

| Technique | Conveys | Prompt takeaway |
|---|---|---|
| Eye extreme close-up — one eye fills the frame, large glossy iris, **two white highlights**, pupil shrinks; under 2s, **no camera move** | Realisation, threat spotted, fear spike | Separate 1–2s clip: `extreme close-up of one eye, two white highlights, pupil shrinks, hair strands crossing frame, static camera`. Never combine with a head turn. |
| Held expression / wind hold — face stays still, only hair/cloth/clouds move | Resolve, grief, held tension; lets the viewer read the emotion | `close-up, held pose, expression does not change, only hair moves in wind, 2 seconds` — name what moves, or the model invents motion. |
| Expression shift **before** a blow — brows lower, teeth clench, fist rises (low-angle resolve) | Decision / determination — the *decision gesture* that precedes the held charge | Sequence it as its own beat/clip **before** the strike clip: `low angle, teeth clenched, brows angled down, fist rising into frame`. |
| Expression held at / after impact — face frozen at contact; reaction in the next shot (head snaps first) | Pain and weight; the hit reads harder | Hold the attacker's strained face at impact, then cut to the defender's reaction shot (0.5–1s inserts are standard grammar). Don't rush to the next move. |
| Shock reaction — eyes wide, **pupils shrunk to pinpricks**, mouth open, sweat drop, focus/speed lines behind | Shock, terror, disbelief | Verbatim-usable: `close-up anime reaction, eyes wide with shrunken pupils, sweat drop, mouth open, speed lines in background`. |
| Catchlights present / sparkling — multiple bright highlights | Alive, hope, wonder, determination, affection | Specify `bright catchlights in both eyes` on resolve/hope beats. Fix the highlight count and position in the character sheet — it is part of identity. |
| Catchlights removed — "dead / empty eyes": flat dark iris, no sparkle, often + forehead shadow | Shock, trauma, mental collapse, resignation, a sinister turn | Prompt as a *change in a separate clip*: `eye highlights fade out, irises go flat and dark, shadow falls over upper face`. Expect to stage it at a clip boundary — in-clip eye redesign drifts identity. |
| Shadow over eyes (hair/brow shadow, eyes hidden) | Hidden anger/grief, menace, determination, a reveal about to land | `upper face in shadow, eyes hidden by hair shadow, only jaw visible, glint in one eye` for pre-battle menace. |
| Brows as the read — down toward nose = anger/determination; up toward middle = worry/pleading; one raised = doubt; half-lidded = deadpan/exhaustion; sanpaku (white showing above/below iris) = instability | Disambiguates the same pair of eyes | Always name brows + lids together with the emotion word: `brows angled sharply down, half-lidded eyes`. Emotion nouns alone are ambiguous. |
| Glint on weapon/eye before a strike | Telegraphing — the attack is coming | Pair the expression beat with a glint so the audience (and the model) gets the anticipation beat. |

Practical notes:
- Mouths and hands break first in AI anime. Put dialogue over reaction shots, back views, or off-screen lines; give hands their own cut.
- Prefer expression changes **across a cut** (see character-consistency.md §9e): generate "before" and "after" as two anchored clips and join them, rather than asking one clip to travel neutral → rage while the camera also moves.
- A reaction close-up belongs **immediately after** the moment it reacts to — that placement is what makes it read as a reaction.
