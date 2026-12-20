# Character Consistency / Reproducibility

**Why characters drift (the mechanism):** video models do not remember past generations and hold no explicit identity tracker. Each clip — each frame — is regenerated from the prompt + attached references + previous frames, so small errors accumulate; longer clips and higher motion accumulate faster. **Consistency is fed, not remembered.** Give the model the same pixels every time, not just the same words.

## 9a. The lock workflow

| Technique | Why it works | Takeaway |
|---|---|---|
| Multi-angle character sheet — front, ¾, profile (+ back, full-body), one character, plain mid-grey background, flat even light, neutral expression, empty hands | Front + ¾ capture features best; the profile view teaches face structure and reduces drift from unusual camera angles. Flat light: dramatic light bakes shadows into identity. A prop in the hand reappears in every shot. | Build and approve the sheet **before any clip**. For anime, add colour keys and one never-changing detail (scar, plaster, accessory). |
| Separate sheets: turnaround + expression sheet + outfit sheet(s) + weapon/prop sheet | Each derived sheet is edited *from the approved hero image*, so losses don't stack. Weapon drift is as visible as face drift. | Derive, never freshly generate, variants: `using the attached portrait as exact identity, change only…` |
| Verbatim description block | Paraphrasing between shots shifts identity; prompts that *contradict* the reference pull in two directions. | Paste word-for-word in every prompt (template in §9f). Order: character → scene → style. |
| Anchor frame per scene — an approved still of the locked character in that location/lighting | Joins character + set + light before paying for video; fixing a still is cheaper than fixing clips. Make a new anchor when lighting changes enough to re-read skin/hair. | Per shot: **make still from sheet → approve vs. sheet → animate (I2V)**. The video prompt then describes only action + camera. |
| Reference-led generation, never text-only, for matching shots | Text-only re-imagines the character every time. | Use the tool's reference feature and **label each reference's role** ("image 1 = character, image 2 = location") — unlabelled references blend into one person. |
| Star-branching (depth-1), NOT linear chaining | Every output→input hop adds loss around eyes/nose/edges; chaining shot 1→2→3 compounds it. | Every shot branches directly from the untouched Level-0 anchor/sheet. **Never use a drifted clip's frame as the next anchor.** |
| Drift check + versioning | Small slips compound across a sequence if unchecked. | Pass/fail per clip: face shape, eye colour, mark position, hair colour/length/part, outfit/accessories, build — and it must hold through the *whole clip*, not just the first second. Version assets (`Name sheet v3`); if the character design changes, re-shoot all clips rather than patching one. |
| Fix drift in the still, not the clip | A slipped detail in the start frame is animated faithfully. | Repaint/repair the still or the bad segment; trim around the slip (cut during a turn, as an editor would); upscale **last** — upscaling magnifies drift. |

## 9b. Reference features — the common patterns (exact limits differ per tool and change fast; check your tool's current docs)

Most current video tools offer one or more of these reference mechanisms. The usage principles are the same for all of them:

- **Character/element libraries** (register a subject once from several images, then bind it to generations): register with a small set of images — 1 main front-facing view + supplementary views from other angles. Some tools also let you build an element from a short single-character video. Where a *face-only* binding mode exists, it locks the face only — clothes, hair, and props must be locked separately. For head turns, supply front + side views; for expressions, supply e.g. neutral front + smiling front.
- **Tag-based references** (attach images and refer to them by a short tag used as a noun in the prompt): typically only a few references are active per generation. Use one subject per image, plain background, front-facing, evenly lit, neutral expression as the "blank canvas". Describe the *new* action in the prompt; don't re-describe referenced traits. Reuse the identical set + tags on every shot — swapping mid-scene is where drift creeps in.
- **Ingredient-style references** (a small set of images combined into one generation): a reliable split is 1 = identity (clear face / half-body), 2 = outfit / key prop, 3 = scene / style. Name each image's role, in upload order, in the prompt ("Image 1 is…, image 2 is…"). Note that some tools make you choose between ingredient references *or* first/last-frame control in a single request, not both.
- **Large multimodal reference sets** (many images, sometimes plus video/audio references): the same role-labelling discipline applies — the more references you attach, the more important it is that each one has exactly one named job.
- **Still-image character references** (image generators with a character-reference option): useful for building the sheet stills in §9a; they are not a video consistency mechanism by themselves.
- **Seeds — the weakest lever; do not rely on them.** A seed is only the starting noise. Same seed + same model + same prompt + same settings ≈ *similar*, not identical; silent model updates, samplers, and hardware/batch variation break it; several newer models expose no seed at all. Use a fixed seed only for A/B-testing one wording change on the same model. **Keep the MP4 — the file is the clip, not the seed.**
- **LoRA / custom training:** a supplement for a long series with one recurring character when references keep slipping.

## 9c. What breaks identity most — ranked

1. **Fast rotation / full spin / turning away-and-back** — the model must invent unseen head geometry; the face changes on return. *Fix:* add ¾ + profile references; shorten the turn; end or cut the clip before the face is hidden; cut *during* the turn to a new anchored shot.
2. **Occlusion of the face** — hand/weapon/hair/other fighter/effects crossing the face breaks the anchor chain; the face is re-invented on reappearance. *Fix:* keep contact *beside* faces; effects around, not over, faces.
3. **Extreme close-up + fast motion** — and faces too *small* in wide shots (too few pixels to hold). *Fix:* identity lives in **medium / medium close-up**; do extreme close-ups as short, static, separately anchored clips; cover wides with cutaways.
4. **Compound camera** — orbit+zoom, whip pan, crash zoom, multi-axis moves.
5. **Long clips / chained extensions** — drift grows with duration; identity is strongest at the short end (keep action hops around 4–6s).
6. **Lighting/style swings, prompt rewording, reference swapping, low-resolution/blurry or off-angle references.**

*Safest configuration:* locked/static camera or a single slow push-in, small head turns, face large and front-lit, one action.

## 9d. Extensions and next-clip continuity — pass references every time

- Pass character references on **every** clip, including extensions and characters already on screen. When a character *returns* in a non-adjacent scene, attach a sharp frame of them from the earlier clip **along with** their sheet. The extension prompt describes *only what happens next*, in the same light/camera language.
- **Extend 1–2 times, then cut.** Each extension drifts a little; 3–4 in a row usually shows it. A glitch in the last frame becomes the first frame of a last-frame chain.
- **Better chaining:** pre-make *all* start/end stills from the sheet (approved at both ends), then generate the clip between the stills — a mistake inside one clip can't reach the next. Hide unavoidable seams with a cut on motion / whip / pass-by at the join, or a 0.5–1s crossfade in edit. Never use a close-up frame as the reference for the next wide shot — go back to the last approved wide anchor.

## 9e. Expression changes without losing identity

- **Separate identity from expression explicitly.** Sheet template: `Fixed: face shape, jaw, eye colour/shape, brow structure, hairline/part, mole position. Allowed to change: mouth opening, cheek lift, eyelid narrowing, jaw movement, tears, gaze.`
- **Build an expression sheet from the neutral hero** (neutral, smile, anger/clenched jaw, fear/wide eyes, grief, mid-speech) in *identical framing, flat light, and background* — expression is the only difference.
- **Prompt observable muscle changes, not archetypes:** "tightened lower eyelids, moisture at the lash line, slight lip tremble" (cry) / "cheeks lift, natural open smile" (laugh) — not "devastated face", which redesigns the face. If the expression still changes the jaw or eyes, revise the still before animating.
- **Per-shot reference matching:** neutral reference for listening/held shots; the approved smile/anger still *alongside* the neutral as the shot's second reference where the tool allows; if only one image is allowed, use the sheet image closest to the shot's *starting* expression + repeat the fixed identity block.
- **In-clip expression morphs are risky:** prefer the change *across a cut* (reaction cut) or a held beat — generate "before" and "after" as two anchored clips and join them, rather than asking one clip to travel neutral → rage while the camera also moves.

## 9f. Copyable consistency block

```text
REFERENCES: @[Name] element/sheet v[n] (front + 3/4 + profile); @[Weapon] v[n]; image 2 = arena anchor v[n]
CHARACTER (locked, verbatim every clip): [name], [build], [face shape], [eye colour], [mark + exact position],
  [hair colour/length/part/style], wearing [outfit colours/materials], [signature accessory]
NEVER: [trait], [trait], [trait]
ACTION: [one action only]  CAMERA: [one move only / static]
STYLE (verbatim every clip): [line/shading/palette wording]
```

Drift triage order: cleaner / extra-angle reference → shorter clip → simpler motion/camera → fix the still → re-roll (change one thing at a time).
