# Camera & Battle Scenes

## 1. Classic techniques — effect and prompt takeaway

| Technique | Visual effect | Prompt-usable takeaway |
|---|---|---|
| Impact frame — 2–4 inverted B/W or few-colour frames at contact | Seismic punctuation; the hit feels harder than motion alone | Prompt only `one white flash at [time], both bodies in frame, hold after`; insert the inverted frames **in edit**. Max ~once per 10s — if every hit flashes, the climax cannot escalate. |
| Smear frame — one stretched / multi-limb drawing for a fast in-between | Perceived extreme speed | Don't let a beat *depend* on a smear — video models render cartoon deformation badly. Ask for a clean arc + effect trail; add smears in edit if needed. |
| Speed lines — straight/radial background lines, figure intact | Dash / charge / final-strike speed without changing the figure | `radial speed lines behind her, background streaked, figure sharp and intact` — for dashes and charges only. Keep lines separated from anatomy in source art. |
| Hitstop — picture freezes on contact (~1–2 frames for a heavy hit, 2–4 for a critical one at 24fps) | The brain registers who won the beat | Prompt `holds completely still for [0.5s] after contact, only dust/hair settles`; do the exact freeze in edit. |
| Repeat cut — the same blow replayed from up to 3 angles, 0.5–1s each | Hammers home the one big hit | Reserve for the 1–2 biggest blows. Generate the same contact from 2–3 separately anchored shots and join in edit; don't ask one clip for it. |
| Camera bump on impact — one jolt **in the direction of the strike**, then settle | Sells force direction and impact weight | `one restrained camera jolt in the direction of the strike at contact, then settles` — never continuous handheld (it bends backgrounds in AI video). |
| Push-in on clash / charge | Tension, focus, impending contact | `slow push-in from medium to close-up as she charges the finisher, then the hit` — the one moving-camera exception most guides endorse. |
| Orbit / arc around fighters | Spatial exhilaration, continuous-event feeling | Highest-risk move for AI. Use `orbit slowly, half-circle, keeping both fighters centred` only in a wide shot with a simple background; otherwise fake the orbit with cuts. |
| Low-angle hero shot | Power, dominance, resolve — the finisher / decision moment | `low angle, camera below the fighter, dolly-in while the move charges`. High angle = vulnerability; eye-level = realism. |
| Dutch angle (~20°) | Chaos, disorientation, instability | For clash / airborne beats only; return to level framing for readability beats. |
| Whip pan | Speed; transition following a flying body/fist | Prefer **in edit** (join two clips mid-blur, same direction). In-prompt whip pans are a top identity-breaker. |
| Kanada-style timing — timings mixed inside one movement: fastest part on the fewest frames, key pose held long; powerful posing, extreme perspective | Sudden, explosive feel vs. even timing | Prompt the *pattern*, not frame rates: `held wind-up (1s, near-still) → explosive strike in one fast arc → dead hold on impact pose`. "On twos" wording does **not** create stepped frames in a video model — retime in post. |
| Background animation / following camera — background redrawn in bending perspective as the camera moves | Viewer is inside the chase | Prompt sparingly (`background streaks in perspective, foreground debris passes camera`); models often substitute a flat sliding plate — accept it or use parallax wording (see transitions-and-directing.md). |

Pick **one grammar per clip** — "pose-and-snap" (held poses, explosive bursts) *or* "continuous flow" (unbroken movement). Don't mix instructions.

## 2. Fight structure in beats

Per-hit micro-beat: **Wind-up / anticipation (longest — tells the viewer what is coming) → Strike (shortest) → Impact hold (extreme pose) → Recovery / reaction (head → body → feet).**

30-second macro-beat map:

| Beat | Time (30s template) | Camera |
|---|---|---|
| Standoff / opening stance | 4–6s, 3 shots | Wide **static** (arena geography); extreme close-up of eyes; insert of hand tightening on weapon |
| Dash | 2–3s | Static wide — the fighter crosses the whole frame, speed lines; camera stays still |
| Clash | 2–3s | Medium **static**, weapons meet centre-frame, one contact only; flash + dust ring, then hold |
| Exchange | 6–10s, 4–6 shots | One move per shot, **same screen direction** throughout (hero keeps one side); mostly static, occasional pan following *one* fighter |
| Finisher / climax blow | 3–5s | Low angle + push-in on the face as the move charges, then the hit; the scene's one impact frame / repeat cut |
| Aftermath | 3–5s | Wide static, dust settling, who is still standing; quiet settle beat |

Escalation rule: shorten cut lengths by ~30–50% in the last third of a build, then land on **one long hold**.

Opening pattern that works across genres: open on the full figure (scale statement) → move in quickly. Foreground objects (pillars, debris, props) placed in front of the action create depth without camera travel.

## 3. Readability vs. spectacle

- Centre-frame the action so the eye doesn't travel despite intensity.
- **Never move the camera fast at the same time as fast character motion.** Competing camera motion forces the model to reconstruct unseen regions and is a named cause of fused bodies.
- Silhouette clarity: fighters identifiable at thumbnail size; a gap between heads/torsos/limbs; distinct costume colour/value groups per fighter; visible shoulders/elbows and the attacking limb's path; speed lines separated from anatomy.
- Hold before **and** after impact: a face held at impact makes the expression readable and the hit harsher; a reaction pause sells damage. Skipping it is why beginner fights feel weightless.
- Action and reaction in the **same frame** where possible; steady wide shots held long enough to feel the rhythm beat shaky coverage.
- Colour/light as information: announce each strike with a glint; colour-code effects per fighter (one glint + one colour-coded effect per fighter).
- A punch straight at the lens is hidden by foreshortening; shift the camera 15–30° off-axis to restore readability.
- "Handheld is not a substitute for choreography. If the action is confusing, adding camera shake makes it more confusing."

## 4. Camera vocabulary

`push in / dolly in` (toward subject — tension, focus) · `pull back / dolly out` (reveal) · `pan left/right` (rotate from a fixed spot) · `tilt up/down` · `track forward / tracking shot` (travel beside/behind the subject at its speed) · `orbit / arc` (circle; orbit = full, arc = partial) · `crane up/down` · `static camera / locked-off` (**spell it out** — models default to motion) · `whip pan` · `crash zoom / snap zoom` · `dolly zoom` (vertigo) · `handheld` (natural shake) · `low angle / high angle / Dutch angle / POV / over-the-shoulder` + shot sizes `extreme wide / wide / medium / medium close-up / close-up / extreme close-up`.

Rules:
- **One main move per shot.** A stacked instruction like "push in, pan left, tilt up, rotate, zoom, and follow" is the canonical example of what produces unstable results.
- Formula: `The camera [move + speed + start→end framing] as the subject [one action].` Name the move early, give speed/duration, name what it reveals or ends on.
- Image-to-video: prompt only the motion — the image already owns scene and identity.
- Phrase positively where the tool has no negative field ("locked camera, camera remains still", not "no shake").

## 5. Failure modes and mitigating framing

| Failure | Trigger | Mitigation |
|---|---|---|
| Bodies fuse / limbs merge at contact | Continuous contact, both fighters moving large, unclear ownership ("they fight") | One attacker + one small reaction; label fighters by visible trait (`red-jacket fighter`); the strike *approaches, touches once, stops*; visible boundary between glove/forearm/face/torso; cut/flash/jolt at contact instead of follow-through through the body |
| Limb breakage, extra/fused fingers, rubbery elongation | Rapid/complex motion, spins, crossing limbs, occlusion, extreme close-up + fast motion | Slow or shorten the move; tighter-but-not-extreme framing; give hands a simple job or keep them out of frame; negative prompt where supported (`extra limbs, deformed, bad anatomy`); clear-anatomy reference still |
| Lost / morphing weapons | No weapon reference; long clips; angle changes | Weapon gets its own reference sheet; repeat its locked description; check length/guard/colour/owner frame by frame; trim the clip when it slips |
| Unreadable action | Too many actions + stacked camera + effects covering both bodies | One action + one camera move; static camera; centre-frame; let effects (hair, cloth, debris, dust) carry the force while bodies stay stable |
| Background bends on shake; face slides on push-in | Continuous handheld; push into a small/occluded face | One small impact jolt then settle, or add shake in edit; keep the face large and front-lit |
| Morphing / flicker generally | Busy detail, long clip, too much asked | Strong start frame, shorter clips, one steady light, simplify prompt/style; regenerate before rewriting the prompt |

**Golden fallback:** animate the *consequences* (held impact pose + scarf/hair snap + dust + one jolt) rather than the full limb trajectory.
