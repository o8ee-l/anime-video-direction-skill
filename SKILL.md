---
name: anime-video-direction
description: Direct AI-generated anime-style video (text-to-video / image-to-video) with professional camera work, facial-expression timing, cut and transition choices, overall directing, and character consistency across clips. Use before writing video-generation prompts, planning a shot list or fight/action sequence, deciding what belongs in the prompt vs the edit, keeping a character identical across clips, or reviewing generated clips for drift and readability.
---

# Anime Video Direction — camera, expressions, cuts, directing & character consistency

A production skill for directing AI-generated anime-style video (text-to-video / image-to-video, roughly 3–30 second clips, singles and multi-clip sequences). Load it before writing video prompts, planning a shot list, or reviewing generated clips. It is tool-agnostic: the rules come from anime directing practice (sakuga grammar) and from how current video models actually behave.

Detailed chapters live in `references/`:
- `references/camera-and-battle.md` — camera techniques, fight beat structure, readability, failure modes
- `references/expressions.md` — facial expression timing, framing, meaning
- `references/transitions-and-directing.md` — cuts, transitions, one-cut internals, lighting, sound-to-visual, layering
- `references/character-consistency.md` — keeping a character identical across clips

## The 10 core rules

1. **One beat, one action, one camera move per clip.** Stacked actions and stacked camera moves are the top cause of unreadable action, broken anatomy, and identity drift. Formula: `The camera [one move + speed + start→end framing] as the subject [one action].`
2. **Contrast, not constant speed.** Hold (long) → burst (short) → hold on impact → reaction. Wind-up is the longest part, the strike the shortest, the impact pose is held, then a reaction beat. Constant motion reads as weightless.
3. **Prompt what models render well; edit what they don't.** Impact frames, hitstop freezes, stepped "on twos" timing, dissolves, whip-pan joins, and most transitions belong in the edit, not the prompt. A prompt that names a transition usually renders a morph.
4. **Static camera while characters are fast.** Anime sells speed through the subject crossing a still frame, speed lines, and the cut. Keep the camera still or slow during fast action; reserve push-in for the finisher and a pan for following one fighter.
5. **Keep action + reaction readable in one frame.** Centre-frame the action, keep a visible gap between bodies/limbs at contact, keep silhouettes separable at thumbnail size, keep effects from covering both bodies.
6. **Change shots by jumping shot size, not by creeping.** Wide → face close-up → prop insert is stronger and safer than continuous complex camera travel. Put an insert (eyes, hand, weapon) immediately before a finisher.
7. **The climax is made by the subject, not the camera.** Scale change, glow, and the scene's single biggest effect land harder than a fancy move — and break less. End sequences by freezing composition and expression for a few seconds (a held final beat).
8. **Expressions are signature + beats.** Give each character one signature expression held most of the time; change expression only at story beats, preferably across a cut. Prompt observable muscle changes (brows, lids, pupils, highlights), never emotion archetypes alone.
9. **Consistency is fed, not remembered.** Models hold no identity between generations. Pass the *same* multi-angle character sheet and a *verbatim* description block on every clip — including extensions and returning characters. Branch every shot from the original anchor (star-branching); never chain output → output.
10. **Review whole clips, repair segments.** Judge a prompt by several takes, not one. When a clip fails, regenerate only the failed segment from the last approved anchor; fix drift in the still frame before animating it.

## Standard workflow

1. **Lock the character first.** Build/approve a multi-angle sheet (front, ¾, profile, back, full body; plain background, flat light, neutral expression, empty hands) plus separate expression, outfit, and weapon/prop sheets — all derived from one approved hero image, never freshly generated variants. Write the verbatim description block (see `references/character-consistency.md` §9f for the copyable template).
2. **Plan the whole sequence before clip 1.** Beat map with timings (template in `references/camera-and-battle.md` §2), one action and one camera move per beat, fixed aspect ratio, one lighting state per shot with lighting changes treated as beats.
3. **Anchor every shot.** Make a still from the sheet in that shot's location/lighting → approve it against the sheet → animate it (image-to-video). The video prompt then describes only action + camera.
4. **Generate in short hops.** ~10s is the quality sweet spot; identity is strongest in ~4–6s hops for action. Take multiple takes of key beats (up to ~4 pays off most).
5. **Assemble in edit.** Hard cuts by default; impact frames, hitstop, speed ramps, and transitions are added here. Join at the generated clips' output size/frame rate; keep loudness consistent; minimise re-encoding.
6. **Drift check every clip** (checklist in `references/character-consistency.md`): face shape, eye colour, mark position, hair colour/length/part, outfit/accessories, build — held through the whole clip, not just the first second.

## Copyable prompt blocks

Camera formula:
```text
The camera [move + speed, start framing → end framing] as [subject] [one action].
```

Per-hit beat pattern:
```text
held wind-up (near-still, anticipation) → one explosive strike in a single fast arc → dead hold on the impact pose → reaction beat
```

Consistency header (paste at the top of every prompt in a sequence):
```text
REFERENCES: @[Name] sheet v[n] (front + 3/4 + profile); @[Weapon] v[n]; image 2 = location anchor v[n]
CHARACTER (locked, verbatim every clip): [name], [build], [face shape], [eye colour], [mark + exact position],
  [hair colour/length/part/style], wearing [outfit colours/materials], [signature accessory]
NEVER: [trait], [trait], [trait]
ACTION: [one action only]   CAMERA: [one move only, or static]
STYLE (verbatim every clip): [line / shading / palette wording]
```

One-cut internal transitions (when a single take must change scenes):
```text
one continuous uninterrupted take, no cuts; every change of framing is an in-camera transition —
whip pan following [X], camera passes through [smoke / light / foreground object], orbit around the clash
and come out the other side into [next action]
```
Note: one-take is the highest-drift format. Keep faces in wide/medium/medium close-up; no extreme face close-ups inside a one-take.

## What breaks things (summary — details in references)

- Fast rotation, turning away and back, face occlusion, extreme close-up + fast motion, tiny faces in wide shots, compound camera (orbit+zoom, whip pan, crash zoom), long clips, chained extensions, lighting swings, reworded prompts, swapped references.
- Bodies fuse at contact when both fighters move large through each other: use one attacker + one small reaction, touch once and stop, and put the flash/jolt/cut at the contact instead of follow-through.
- Weapons morph without their own reference sheet; re-state held props at every shot start.
- Dissolves asked of a model morph characters and rooms together — always do them in edit.

## Review checklist (per finished sequence)

- [ ] Every beat has exactly one action and one camera move
- [ ] Holds before and after each impact; a reaction beat after each big hit
- [ ] Screen direction consistent across the exchange (hero keeps one side)
- [ ] Impact frames / hitstop added in edit, at most ~1 flash per 10 seconds
- [ ] Expression changes happen at beats, across cuts, with brows/lids named
- [ ] Character passes the drift checklist in every clip, start to finish
- [ ] No clip was anchored on a previous clip's drifted output
- [ ] Transitions are edit-side, not prompt-side
