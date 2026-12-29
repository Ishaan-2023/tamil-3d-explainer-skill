# 3D production framework and combined style guide

## Choose one look per video
| Look | Use for | Features |
|---|---|---|
| Clean studio | machines, appliances | plain warm or teal backdrop, glossy simple parts, big labels |
| Lived-in world | engineering, survival, "build it" | textured house or nature, a person using the thing, depth of field |
| Toy storybook | stories, history, crime | round flat-faced characters, saturated 3D sets, warm/blue mood shifts |

Keep one channel signature across all three (a caption style, an accent colour, a guide character or object), chosen with the user.

## Modelling
Build only what the camera sees. Separate every moving or removable part with a correct pivot. Bevel edges; vary roughness; add bolts, seams and contact shadows. Pre-make cutaway versions of pipes, shells and boxes. Characters need clean hands if they touch anything.

## Animation
Ease in and out; small anticipation before actions; slight overshoot for parts snapping in; arcs for hands; follow-through on cloth and cables; blades and water never freeze. Cause moves first, effect a few frames later.

## Seeing inside
Cutaway (Boolean) · exploded view along one axis · x-ray material · particles for air/water/electrons · rings for sound or pressure · round magnifier inset · "SLOW MOTION" / "REAL SIZE" tag · colour key (cold blue, hot red-orange) · green tick / red cross.

## Camera
- **One-take:** one world, one path. Travel 0.8-1.3 s, hold 0.8-2.5 s, something changing during travel. Fly to detail, orbit 20-60°, pull back to the system.
- **Cut style:** cut on action or on the narration's "but"; alternate first-person detail with an outside wide view so the viewer sees the effect.
- Subject stays in the middle 60% of a 9:16 frame. About 35-50 mm lens feel.
- No constant zooming, no random shake, no move without a reason.

## Transitions
Match the shape or direction across a cut, fly through an opening, assemble the next part in place, or open a cutaway. Avoid stock wipes and flashes.

## Lighting and materials
Warm key, cool rim, soft fill; HDRI for outdoor scenes. Metals need something to reflect. Night versus day can signal danger versus solution.

## Captions and labels
Always caption the voice: 2-5 words at a time, bold white with dark outline, inside the safe area (clear of the bottom quarter and right-side buttons). Labels are short, pinned to the part with a leader line, and never cover it. Check Tamil font shaping in the render.

## Sound
Music bed low and ducked under voice; whoosh for camera travel; click/pop for labels; material sounds for contact; buzz for fail, chime for success; a brief drop in music before the big reveal. Master near -14 LUFS with true peak at or below -1 dBFS. Use licensed or self-made audio.

## Render plan
1080×1920, 30 fps. Order: scratch voice → timing → blockout animatic → approve → models and lights → stills at every station → full render → mix → captions. Blender Eevee for speed, Cycles where reflections matter. State the render time only after timing test frames.

## Scene card
Time / narration / assets / start position / object movement / transformation / camera / interaction / end position / transition / lighting-material / labels / SFX-music / tool steps (Blender, After Effects, Resolve, CapCut).

## Final video check
Watch the whole file: no floating or intersecting parts, no frozen frames, captions present and readable on a phone, camera never passes through walls, voice always clear.
