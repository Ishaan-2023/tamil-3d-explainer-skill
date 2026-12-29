# Reference Video Analysis (6 videos)

## இதை எப்படி படிக்கணும்
- **OBSERVED:** frames-ல பார்த்தது அல்லது measure பண்ணது. **INFERRED:** எப்படி செஞ்சிருக்கலாம்னு என் technical guess. **RECREATION:** நீங்க original-ஆ எப்படி செய்யலாம்.
- Frames: video-க்கு 2 அல்லது 4 sec-க்கு ஒண்ணு, opening 3 sec-ல 0.5 sec-க்கு ஒண்ணு. அதனால timestamps தோராயமானவை, சின்ன movements miss ஆகியிருக்கலாம்.
- Narration: machine transcript. Tamil-ல spelling தப்புகள் இருக்கும்.
- **Voice tone, emotion, music, SFX காதால கேட்டு judge பண்ணல.** கீழ "SFX" வர்ற இடமெல்லாம் RECREATION suggestion மட்டும்.

---

## A. Land a plane (Video-76823) | English | 67 s | ~218 words/min

| Time | OBSERVED: visual + narration | Camera + transition (OBSERVED) | INFERRED | RECREATION |
|---|---|---|---|---|
| 0-4 | முதல் frame-லயே கை cockpit door-ஐ தள்ளுது; ரெண்டு pilots. "Both pilots pass out" | First-person, முன்னாடி நகருது | Rigged arms camera-க்கு child | Blender: FPS arms + camera parent |
| 4-10 | மஞ்சள் plane வெளியில இருந்து; பயந்த face. "autopilot is still flying" | POV ↔ exterior wide ↔ face, hard cuts | Game-engine style real-time render | Blender Eevee terrain + HDRI sky |
| 10-22 | Pilot-ஐ இழுத்து seat-ல உட்கார்ந்து stick பிடிக்கிறார்; autopilot off | Seat POV, கைகள் foreground | IK hand animation | Hand bone-ஐ prop-க்கு Child Of constraint |
| 22-44 | AP button, altitude knob, heading knob. "But you're not facing the runway" | Knob close-up → plane wide: action, அப்புறம் result | Cockpit model-ல knobs தனி objects | Keyframe rotation; CapCut-ல "but" மேல cut |
| 44-56 | பச்சை radio beam; speed knob, flaps, gear | Beam காட்ட exterior | Emissive cone/volume | Emission material + transparency |
| 56-67 | "Retard!" callout, throttles, touchdown smoke, fire trucks | Runway low angle, கடைசியில wide | Particle smoke | Blender particles / AE smoke; SFX: warning beep, tyre screech |

**Story:** Hook = நீங்க ஆபத்துல. ஒவ்வொரு action-உம் அடுத்த problem-ஐ உருவாக்குது (stick பிடிச்சா autopilot off). "Retard = insult இல்ல" என்பது ஒரு humour + mini loop. Payoff: "you landed a plane".

## B. Ceiling fan → helicopter (Video-93729) | English | 51 s | ~223 words/min

| Time | OBSERVED | Camera + transition | INFERRED | RECREATION |
|---|---|---|---|---|
| 0-8 | கூரை மேல ஒருத்தர் தலையில fan வச்சு குதிச்சு விழுறார் | Wide → close → கீழ follow; cut detect ஆகல | Ragdoll அல்லது hand-keyed fall | Keyframe fall + squash on landing |
| 8-18 | பெரிய blades + engine; பறக்கிறார்; கழுத்து வலி | Medium, engine close-up | Parts scale/swap பண்ணியிருக்கலாம் | Visibility keyframes + motion blur blades |
| 18-28 | Iron rod + chair; chair சுத்துது | Full body, புல்லுல wind rings | Rotor downwash effect | Ring texture-ஐ animate பண்ணுங்க |
| 29-41 | Tail frame + சின்ன rotor; control stick; முன்னாடி பறக்குது | Side view, சுத்தம் நிக்கிறது தெரியுது | Parts ஒவ்வொண்ணா add | Parts slide-in with overshoot |
| 41-51 | Skids, glass cabin; ஊர் மேல helicopter | பெரிய pull-out, city reveal | Glass shader + modular town | Final wide-க்கு asset pack city |

**Story:** "Fix → புது fault" chain, ஒவ்வொரு 5-8 sec-க்கு ஒண்ணு. Jargon இல்ல ("anti-torque" சொல்லாம "pushes against the spin"). Payoff: "your own helicopter".

## C. Water pump (English) | 179 s | ~196 words/min | ~45 cuts

| Time | OBSERVED | Camera + transition | INFERRED | RECREATION |
|---|---|---|---|---|
| 0-8 | Tap, bucket; ஜன்னல் வழியா ஆறு; 150 அடி படி | Macro → landscape → man follow | Depth of field, textured nature | Blender Cycles + asset scatter |
| 8-26 | Pipe போட்டா தண்ணி பாதியில நிக்குது; dam கட்டினாலும் நிக்குது | Top view-ல தண்ணி level தெரியுது | Animated water inside clear pipe | Curve pipe + mask reveal |
| 26-51 | Current bill; valve, சின்ன ஓட்டை; jet மேல பீறிடுது | Insert shot (bill), drill close-up | Fluid sim அல்லது particle jet | Particles; bill-ஐ AE-ல design |
| 51-74 | Valve cutaway; pressure; water hammer | Side cutaway, close | Boolean section + animated texture | Boolean + scrolling normal map |
| 74-136 | Flap, self-closing disc, weight; cycle repeat | அதே side view வச்சு compare | Rigged valves timed to water | Drivers: water phase → disc position |
| 136-160 | Air chamber spring மாதிரி; "50 gallons fall → 1 gallon 150 ft" | Scale line, drop icons grid | Motion graphics overlay | AE: icon repeater |
| 160-179 | 10 min-ல ஒரு bucket; தூங்கும்போது 48 bucket; ram pump பேர் | இரவு house wide → icons → pump | Night lighting variant | Same scene, moon light |

**Story:** Answer-க்கு முன்னாடி question ("push எங்கிருந்து வந்தது?"). Machine பேரு **கடைசியில** தான். Bill, power cut மூலம் relatable stake. Payoff: "You've built..." + 50 வருஷம் நிக்கும்.

## D. Gentleman thief (Tamil title) | Tamil | 68 s | ~110 words/min

| Time | OBSERVED | Camera + transition | INFERRED | RECREATION |
|---|---|---|---|---|
| 0-8 | தெருவுல wallet எடுத்து, post box-ல போடுறான் | Follow → close-up push-in | Flat face textures on 3D body | Grease Pencil அல்லது image-texture faces |
| 8-18 | Desk-ல wallet, "கவனமா இருங்க" சீட்டு | High front angle, lamp mood | Reused desk set | ஒரே set, props மட்டும் மாத்துங்க |
| 18-24 | Police சிரிக்கிறாங்க | Static wide, acting மட்டும் | Pose-to-pose | Hold pose + bounce |
| 24-34 | மக்கள் wallet வெளிய தெரியும்படி நடக்குறாங்க; counter 100 → 300 | Street wide; counter board | Duplicated characters | Counter-ஐ scene object-ஆவே காட்டுங்க |
| 34-47 | "SUNDAY" clock; நீல இரவு; கதவு வழியா உள்ள | Town fly-in → door → kitchen | Fly-through transition | Camera path கதவு வழியா |
| 47-58 | Desk-ல பணம், சாவி, சோப்பு கட்டி | Desk shot callback | Same angle repeated on purpose | Prop swap keyframes |
| 58-68 | Wallet post; "NEW LOCKS!" board; wink | Close-up, call back to opening | Loop-friendly ending | Last shot = first shot மாதிரி |

**Story (narration):** விசித்திர habit → ஊரே "gentleman thief"-னு கொண்டாடுது → "இது குற்றமே இல்ல" → 300 → ஒரே இரவுல 300 வீட்டுல திருட்டு, ஒரு பூட்டும் உடையல → reveal: சோப்புல சாவி copy எடுத்திருக்கான். Twist முழு opening-க்கும் புது அர்த்தம் குடுக்குது. இது true story-யா fiction-ஆன்னு verify பண்ணல.

## E. Split AC (Tamil) | 168 s | ~115 words/min | hard cut detect ஆகல

| Time | OBSERVED | Camera | INFERRED | RECREATION |
|---|---|---|---|---|
| 0-16 | Fan + ஈர துண்டு, "AC ready"; காஞ்சா குளிர் போயிடும்; ஆவி inset | Product close, slow move | Cloth sim / shape keys | Blender Cloth; inset AE-ல |
| 16-40 | Copper pipe, liquid→gas diagram, aluminium fins | Fly-in, orbit | Array modifier fins | Array + curve pipe |
| 40-56 | Blower; "liquid தீர்ந்தா?" progress bar | Indoor unit-க்குள்ள | X-ray shell | Transparent material keyframe |
| 56-80 | சூடு hot→cold தான் போகும்; compressor, cycle pump compare | Diagram card + pull back | Glass compressor body | Particles inside glass |
| 80-101 | Compressor-ஐ சுவருக்கு வெளிய; condenser + fan | Wall-ஐ தாண்டி travel | ஒரே world-ல ரெண்டு station | Camera path, no cut |
| 101-132 | Capillary; deodorant spray compare; colour-coded loop | Magnifier inset, system wide | Flow arrows along curve | Geometry Nodes on curve |
| 132-153 | Drain pipe, filter (தண்ணி, தூசி problems) | Unit close-up | Particle drops | Particles + gravity |
| 153-168 | Full AC, "AC ready ✓"; அடுத்த machine comment-ல சொல்லுங்க | Pull to real size | Shell reassemble | Parts snap-in; end card |

**Story:** Opening-ல "AC ready" (fake win) → உடனே fail. "வேலை செய்யுது, ஆனா... அதனால புது part" chain. Compare: ஈர துணி, cycle pump, deodorant, fridge bottle.
**Visual-sync:** part பேரு சொல்லும்போது label land ஆகுது.

## F. Home theater (Tamil) | 161 s | ~103 words/min | ~3 cuts

| Time | OBSERVED | Camera | INFERRED | RECREATION |
|---|---|---|---|---|
| 0-4 | Cinema hall வெளியில இருந்து உள்ள; train, sound rings; "BASS?" | Aerial → fly inside | ஒரே continuous path | Curve camera, speed ease |
| 8-27 | Speaker exploded: magnet, coil, cone; PUSH | Orbit + macro | Exploded view | Parts-ஐ ஒரே axis-ல offset |
| 27-46 | Phone speaker சின்னது; அரிசி குதிக்குது; முன்-பின் காத்து cancel | Slow-motion tag | Particle dots for air | Geometry Nodes, orange/blue |
| 46-78 | Box → trapped air spring; bottle ஊதுறது; bass port | X-ray box | Spring mesh as metaphor | Screw modifier spring |
| 78-114 | Tweeter; மாவு சல்லடை = capacitor crossover | Kitchen demo insert | Separate mini set | அதே world பக்கத்துல build |
| 114-151 | Amplifier; 5.1 layout; bike sound சுத்துது | Top view room | Labels + moving wave | AE path-tracked glow |
| 151-161 | "CONGRATS!" + வீடு, தெரு; SUBSCRIBE | பெரிய pull-out, opening-க்கு திரும்புது | Modular city | Final camera reverse path |

**Story:** Opening question (theater-ல நெஞ்சு அதிருது, வீட்டுல ஏன் இல்ல?) கடைசியில close ஆகுது ("இப்போ வீட்லயும் அதிரும்").

---

## Combined style guide

| Technique | எங்கிருந்து | எப்போ use |
|---|---|---|
| Frame 1-லயே action | A, B, D | எப்பவும் |
| "நீங்க" தான் hero | A, B, E | How-it-works, survival |
| Try → fail → fix | B, C, E, F | Machine build |
| Late twist + opening callback | D (F-ல payoff callback) | Story topics |
| Home demo comparison | E, F | Invisible science |
| Name-ஐ கடைசியில reveal | C | Unknown machine |
| Numbers as icons | C (D-ல counter board) | Scale காட்ட |
| One-take camera | E, F | Connected system |
| POV ↔ wide cuts | A | Action |
| Loudness ~-14 LUFS | ஆறும் | எப்பவும் |

**உங்க channel-க்கு என் suggestion:** E/F-ஓட clean labels + B-ஓட fail-fix speed + D-ஓட callback ending. Camera அமைதியா இருக்கட்டும், captions கட்டாயம். Tamil-ல ~105-115 words/min-ல ஆரம்பிங்க.
