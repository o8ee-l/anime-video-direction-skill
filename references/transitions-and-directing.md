# Transitions, Cuts & Directing Overall

## 1. Cuts and transitions — prompt it or edit it?

| Cut / transition | When / effect | AI takeaway |
|---|---|---|
| Hard / clean cut | Default inside a scene | **Edit.** Each shot = a separate generation. Obey the 30° rule (change angle by ≥30° and/or change shot size) or you get an accidental jump cut. |
| Cut on action (match on action) | Cut mid-movement — the eye carries the motion across; the cut is invisible | **Plan in both prompts:** end clip A mid-swing; start clip B from A's last approved frame, continuing the same direction and speed. |
| Match cut | A shape/motion/composition rhyme links places or times | **Two matched prompts + hard cut in edit:** same centre position, size, and motion direction in both shots. Naming "match cut" inside one prompt is not enough. |
| Whip-pan transition | Energy and speed; the cut hides in the blur | **Edit:** end A with a fast pan, start B mid-pan in the same direction, cut in the blurriest frames. |
| Impact-frame flash | The battle-specific "transition" between exchange and reaction | **Edit:** 2–4 frames of white / inverted B&W at contact (see camera-and-battle.md). |
| Smash cut | Sudden contrast — boast → disaster, quiet → loud; shock, comedy, turning point | **Edit:** two opposite prompts, cut picture and sound on the same frame, no fade. |
| Cutaway / insert / reaction cut | A detail outside the main action (hand on hilt, eye, gauge) or a reaction; covers gaps, sells hits | **Generate as its own short shot** (0.5–3s). Inserts are the cheapest, most reliable AI clips. |
| Cross-cutting | Parallel action, suspense; segments shorten as the lines converge | Separate reference set per location; plan the convergence in the shot list. |
| J-cut / L-cut | Next scene's sound arrives early / previous sound rings over | **Edit only** (audio offset in assembly). |
| Fade to/from black | Ending / act break only | **Edit.** A mid-act fade to black reads as "over". |
| Cross-dissolve | Time passing, memory, softness | **Edit only.** Asked of a model, it *morphs and melts* characters and rooms together. |
| Pillow shot | 2–4s of empty setting — breathing room, place/time marker | Promptable as a shot (no characters = no drift risk). Useful as an aftermath or transition beat. |
| Freeze / postcard still | A painted-feeling still at a peak or ending — psychological weight, cliffhanger | At most once per sequence. Make it as a still + a slow push-in in edit. |
| Wipe-by-object | An object crossing the lens reveals the next scene | Cards/iris effects in edit; an *in-picture* wipe (train, fist, smoke puff crossing the lens) is promptable — see §2. |

A useful in-picture alternative to an editorial cut: change the world instead of the shot — day → night, a full-screen puff of coloured smoke, a flash of light, grey → colour. Insert a **zero-information beat** (about a second of sky, smoke, or empty frame) at the switch point so the change reads as intentional.

## 2. One-cut (single-take) internal "transitions"

With no cuts, shot changes are faked *inside* the take by camera + occlusion:

- **In-take whip pan** following a flying body/fist into the next moment; **crash zoom** to reframe wide → close.
- **Pass-through wipes:** the camera flies *through* a smoke puff, burst of light, debris, or a fist/body crossing the lens — the occluded frames hide the reframing.
- **Orbit-out-the-other-side:** orbit around a hit and exit the orbit already aimed at the next action; keep screen direction and velocity continuous (match-on-motion).
- **Foreground passes** (doorway, pillar, debris crossing full-frame) act as wipes that reset the composition.
- **Impact frame + speed ramp** (0.15–0.4s of slow motion at decisive hits) act as punctuation *instead of* a cut.

Prompt wording:
```text
one continuous uninterrupted take, no cuts; every change of framing is an in-camera transition —
whip pan following [X], camera passes through [smoke/light], orbit around the clash and come out
the other side into [next action]
```
with timestamped beats. **Cost:** one-take is the highest-drift format — keep the total within one model clip, faces mostly in wide/medium/medium close-up, no extreme face close-ups.

## 3. Directing overall

### Lighting and colour
- Give **one lighting state per shot** and name its *change* as a beat: `cold blue ambient → warm orange rim light as she powers up; hard shadow falls across his eyes`.
- Lock a colour key per character (hair/outfit colours) across all prompts — colour is identity information.
- Rim-light colour codes (community convention): golden = heroic, cyan/blue = cold/ominous, purple = supernatural.
- Keep gradients in shadows and a dark corner even in bright scenes; correct, deliberate lighting is what blends characters into backgrounds of any style.
- Lighting decisions (where shadow falls, where rim light goes, which scenes are backlit) should be made on the keyframe/anchor still, not discovered in the video.

### Background effects
- Speed lines; impact bursts (radial lines, dust ring, sparks, debris — keep them geometric and simple, hence readable); focus lines behind a shocked face.
- Prompt effects as *separate, named, one-per-beat* elements. Covering both bodies in effects = nobody can see who hit whom.

### Sound timing, translated to visuals
Even with no audio control, sound design has visual equivalents:
- A whoosh *leads* motion → visually: anticipation / glint / telegraph **before** the strike.
- The transient lands *on* the contact frame → flash and jolt exactly **on** contact, never before.
- Silence before release → visually: the held beat (`ma`) of 1.5–3s with only one ambient motion.
- Climax music order: low point → score-out hold → decision gesture → held charge → drop on the release frame → held impact → reaction → quiet settle. A sudden full stop of music is a once-or-twice-per-work device.

### Slow motion and frame-holding
- Slow motion is for (a) smoothing a complex rotation, (b) breathing room inside hectic scenes, (c) speed-ramp punctuation of 0.15–0.4s at impacts, then snap back.
- Holds: one deliberate 1.5–3s hold per scene with *only secondary motion named* (hair, cloth, dust, light).
- A stepped "on twos / on threes" look is done by retiming in post (12fps / 8fps per shot) — prompt wording won't produce it.

### Silhouette shots
- Subject as a solid dark shape against a much brighter background, no face/costume detail — posture and outline carry the meaning: mystery, threat, icon, arrival/departure, scale.
- Prompt: `solid black silhouette against bright orange sunset sky, no visible facial detail, expose for the background, arms and weapon separated from the body outline`.
- Bonus for AI: silhouette shots are **identity-safe** — there is no face to drift. Cut to a reaction shot afterwards to supply the emotion the silhouette withholds.

### Foreground / background layering (parallax)
- Separate FG/MG/BG layers moving at different speeds create depth: `out-of-focus foreground debris/pillars pass quickly, fighters sharp in midground, painted background moves slowly — layered parallax`.
- Foreground occlusion also serves as a one-cut transition (§2) — but occlusion is an identity risk for faces, so occlude with objects *beside*, not *across*, faces.
