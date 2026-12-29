# Video analysis framework

## Contents
1. Measure  2. Watch and listen  3. Scene table  4. Story analysis  5. Language analysis  6. Combine  7. Baseline library

## 1. Measure (when you have a shell and ffmpeg)

```bash
ffprobe -v error -show_entries format=duration:stream=width,height,r_frame_rate -of compact in.mp4
ffmpeg -i in.mp4 -vf "select='gt(scene,0.3)',showinfo" -an -f null -    # likely hard cuts
ffmpeg -i in.mp4 -af ebur128=peak=true -vn -f null -                    # loudness
ffmpeg -i in.mp4 -af silencedetect=n=-35dB:d=0.35 -vn -f null -         # pauses
ffmpeg -i in.mp4 -vf "fps=1/2,scale=270:480,drawtext=text='%{pts\:hms}':fontcolor=yellow:box=1:boxcolor=black,tile=6x3" sheet_%02d.jpg
ffmpeg -t 3 -i in.mp4 -vf "fps=6,scale=270:480,tile=6x3" hook.jpg        # the first 3 seconds
```

Cut detection is an estimate: fast motion adds false cuts and soft transitions are missed. Check frames before calling a video "one take". Use frames every 0.1-0.2 s around any moment whose motion you describe.

Transcribe with whatever speech-to-text is available and keep timestamps. Treat machine transcripts (especially Tamil) as approximate: use them for structure and pace, not exact quotes. No tool: use on-screen captions and say so.

## 2. Watch and listen

Do one video at a time. Finish its notes before opening the next.

## 3. Scene table (per important scene)

Time | Visual | Objects/characters | Motion or transformation | Animation principle | Camera (angle, move, composition) | Transition | Narration sync | SFX/music | Likely method | Recreation

Cover: style, modelling, character design, mechanisms, exploded views, cutaways, transformations, physics, lighting, shadows, materials, motion graphics, VFX, timing, editing rhythm.

Recreation names the tool and technique:
- **Blender:** modelling, rigging, Boolean cutaway, Geometry Nodes particles, curve-follow flow, camera path.
- **After Effects:** tracked labels, leader lines, glow rings, inset magnifiers.
- **DaVinci Resolve:** edit, grade, Fusion overlays, Fairlight mix.
- **CapCut:** vertical edit, word captions, speed ramps, stock SFX.

## 4. Story analysis

Hook (first 1-3 s) | structure | curiosity gaps | open loops (where opened, where closed) | order of information | comparisons | humour and emotion | speed and energy | suspense and surprise | visual-word sync | retention devices | payoff.

## 5. Language analysis

Language | vocabulary level | sentence length | how it addresses the viewer | technical terms | connectors between sentences | delivery and emotion (only if heard) | rhythm. Then write: "Tamil-la idha epdi recreate pannalaam".

## 6. Combine

After all independent analyses: table of technique → which video(s) → when to use it → when not to. Resolve conflicts by the new topic's needs (one-take for a connected machine; cuts for action or a story).

## 7. Baseline library (measured Dec 2026)

Findings only; the video files may no longer be available. Numbers come from frames every 2-4 s, automatic cut detection and machine transcripts. Voice tone, music and SFX were not judged by ear.

| ID | Video | Length | Words/min | Likely hard cuts | LUFS | Strongest technique |
|---|---|---|---|---|---|---|
| A | Land a plane (English) | 67 s | ~218 | ~18 | -14.1 | "You" as hero, first-person hands, each action creates the next problem |
| B | Fan to helicopter (English) | 51 s | ~223 | 0 | -14.1 | Build by failing: every fix causes a new fault |
| C | Water pump (English) | 179 s | ~196 | ~45 | -14.0 | Questions before answers, textured world, numbers as icons |
| D | Gentleman thief (Tamil) | 68 s | ~110 | ~16 | -14.2 | Mystery story with a late twist that re-explains the opening |
| E | Split AC (Tamil) | 168 s | ~115 | 0 | -14.1 | Start from a home trick, build the machine part by part |
| F | Home theater (Tamil) | 161 s | ~103 | ~3 | -14.1 | Make sound visible; kitchen demos; far pull-out ending |

Word counts differ by language because Tamil words are longer. Do not copy English words-per-minute into Tamil.
