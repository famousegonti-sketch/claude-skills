---
name: cinematography
description: Camera language for any film, ad, reel or AI-generated video - choose and justify every shot's size, angle, perspective, movement, composition, focus, light and colour from what the audience should look at and feel, then write it as a shot list, storyboard, AI-video prompt (Seedance, Kling, Veo, Higgsfield), HyperFrames/three.js virtual-camera move, or a solo shooting plan with cheap rigs. Covers 12+ shot sizes, 3 perspectives and 6 angles, 20+ camera movements (static, pan, tilt, push-in, pull-out, zoom, crash zoom, dolly zoom, roll, tracking, trucking, arc, boom/crane, handheld, random, whip pan, rack focus, walk-away, movement in frame, SnorriCam), 42 composition techniques, plus the director's craft from Steven Katz's book Film Directing Shot by Shot: shot flow, the four POV/distance questions, staging dialogue with the I/A/L patterns and 10 two-player positions, groups and crowds, mobile staging, depth and the circle of action, line of action and how to cross it, question-and-answer editing (surprise vs suspense), coverage vs camera cutting, cut points, transitions, open/closed framing, degrees of subjectivity, pan/crane/track choreography, storyboard iconography and previs; the working editor's method for cutting it together (anchor shot, cut dry then add music, reveal timing, pacing by contrast, action orientation, fight speed-ramps and punch-ins, temp sound design, handling notes), and a shotlist_check.py linter. Built from 10 filmmaking videos (StudioBinder Shot List ep6, Art of Cinematic Composition, 42 Composition Techniques, 5 Camera Angles, 12 Shots, 9 Shots, 42 AI camera-movement prompts, solo-filmmaker shots) and the Katz book. Use when the user plans, storyboards, shot-lists, directs or reviews a scene; asks which shot, angle or camera move to use, how to block or stage actors or a dialogue scene, where to put the camera, how to cover a scene, the 180-degree rule, how to make an edit flow, how to cut a scene or fight or chase, why a cut feels off, how to handle client notes, why a shot feels flat or amateur, how to make something "cinematic"; writes camera directions for AI video; or moves a virtual camera in code. For story and script use screenwriting; for the full AI-film pipeline use ai-film-director, which should call this skill at its storyboard stage.
---

# cinematography

## Hard rules (read first)
1. **Attention first, feeling second, technique last.** For every shot answer two questions before naming any technique: *where must the eye be?* and *what should the viewer feel?* Every move, angle and composition is only a way to steer those two. (StudioBinder: "the real object you are moving is the audience's attention.")
2. **Every camera move needs a motive.** Write the motive next to the move in the shot list ("push-in: she decides"). No motive means static. "Unmotivated camera" is the number-one amateur tell.
3. **Static is a choice, not a default failure.** A locked-off frame lets performance breathe, makes a painterly composition, or traps the viewer as a helpless bystander. Use it on purpose.
4. **Contrast makes the effect.** Calm on sticks, then handheld for the fight; controlled shots for the calm character, chaotic shots for the panicking one (Se7en). One style for the whole film flattens both.
5. **Strong devices are rationed.** Dutch angle, crash zoom, dolly zoom, camera roll, fast orbit: at most one or two per scene, each on a story beat. Overused, they stop meaning anything.
6. **Size and angle change every cut.** Never two consecutive shots at the same size *and* angle; rotate wide / medium / close.
7. **Rules exist to be broken on purpose.** Too much headroom, no lead room, an unbalanced frame, chaotic lines: wrong by default, right when the character is meant to feel small, trapped or off-balance. "There is no right or wrong, only more interesting and less interesting."
8. **Name the AI prompt by the exact term.** "Camera moves forward" is ambiguous (dolly? zoom? hyperlapse?). Use the vocabulary in `references/ai-camera-prompts.md`.

9. **Answer the four questions before picking shots** (Katz): camera position = *whose point of view?*; size = *what emotional distance?*; angle = *what relationship to the subject?*; cut or move = *are we comparing points of view?*
10. **Structure beats pictures.** Decide what the viewer knows and when (question-and-answer order: show the danger first for suspense, withhold it for surprise). A plain establishing shot that only shows what we already expect adds nothing; open with shots that raise a question. Good compositions come from story ideas, not pictorial daring.
11. **Commit to a point of view.** Identification goes to whoever escorts us in, gets the most screen time, actively looks, shows thought (eyes, CUs) and is seen from a consistent angle. Five or six setups per actor is indecision, not coverage.
12. **Stage first, then cut.** Let actor movement, depth and a moving camera do what cuts would do where it serves the scene; keep the full and medium shots that carry body language; reactions matter as much as the line. Know where the line of action is, then keep or break it on purpose.

## The method (any scene)
1. **Beat list.** Split the scene into beats: each change in what someone wants, knows or feels.
2. **Per beat, set attention + feeling** (rule 1). Example: "eye on the briefcase; feel greed". Then answer the four questions (rule 9) and decide what the viewer knows before the characters do.
   - **Stage it**: pick the pattern (I / A / L) and positions, the circle of action (camera in it or outside), depth, and where the line of action runs: `references/staging-dialogue.md`.
3. **Pick perspective** (objective observer / subjective inside the scene / POV through eyes). Most films are objective and switch to subjective or POV for key moments.
4. **Pick size** from emotional distance: wide = context, scale, isolation → medium = action, conversation → close = emotion → extreme close = "this detail matters".
5. **Pick angle** from power: eye level = neutral; low = dominant, menacing, wonder; high = small, weak, sad; overhead = insignificant, trapped, or a graphic composition; Dutch = wrong, unstable.
6. **Pick movement** (or none) from the table below, with its motive.
7. **Compose**: focal point on a thirds intersection or deliberate centre; lead room in the look/move direction; foreground, mid and background for depth; leading lines to the subject; balance or deliberate imbalance; colour and brightness contrast on the subject.
8. **Check the sequence** with `scripts/shotlist_check.py` and by reading where the eye travels from shot to shot (it should flow: hand → briefcase → table; or deliberately jump corner to corner for chaos, as in Gravity).

## Quick reference

### Shot sizes (tightest last)
| Size | Frame | Use for |
|---|---|---|
| Establishing / extreme wide | location, often drone or static wide | where and when; opening or closing a scene, transitions |
| Wide (long) | subject small in setting | scale, groups, loneliness and isolation |
| Full | head to feet | body language plus some environment |
| Cowboy (medium full) | mid-thigh up | stance, hands at the waist (the Western holster) |
| Medium | waist up | dialogue, actions, two people talking |
| Medium close-up | chest up | conversation with more weight; talking heads |
| Close-up | chin to top of head (85-100 mm) | emotion, reaction, important hands or objects |
| Extreme close-up / macro | eyes only, or a tiny detail | "pay attention", tension, texture |
| Two / three / group shot | 2, 3 or more people | relationships, who stands with whom |
| Over the shoulder (OTS) | past one shoulder to the other face | conversation with depth, connection |
| POV | through a character's eyes | experience it firsthand; a reset that reframes the space |
| Insert | object detail cut into a scene | clues, plot objects |

### Angles and perspectives
| | Effect | Example |
|---|---|---|
| Objective (invisible observer) | neutral, no side taken | Django Unchained, Candyland dinner |
| Subjective (inside the scene) | engaged, in the chaos | Saving Private Ryan, D-Day handheld |
| POV (through the eyes) | firsthand; use briefly and mix | Captain Miller's POV on the beach |
| Eye level | natural, unbiased, connection | Silence (Scorsese) |
| Low angle | power, menace, wonder if wide | Bane over Batman, The Dark Knight Rises |
| High angle | small, weak, vulnerable, sad | The Harder They Fall |
| Overhead / bird's eye / God's eye | insignificant, trapped; flattens into a graphic layout | Django shootout |
| Dutch (canted) | unease, drunk, reality warping | Inception hallway; ration it |
| Worm's eye | extreme low; scale, threat | |

### Camera movement: what it says
| Move | Mechanics | Feeling / purpose |
|---|---|---|
| Static / locked-off | tripod, no move | breathe, performance, painterly; trapped, helpless bystander (12 Years a Slave, Dunkirk) |
| Pan | rotate left/right in place | follow action, reveal; slow = anticipation and landscape |
| Whip pan | very fast pan with blur | energy, a jolt; link two characters (La La Land, Whiplash); transition in time or space |
| Tilt | rotate up/down in place | reveal (object, then the face looking at it); verticality, awe (Inception folding city) |
| Push-in (dolly in) | camera moves toward subject | "this matters"; a thought or decision forming (Godfather restaurant); urgency |
| Pull-out (dolly out) | camera moves away | context reveal; detach, isolate, abandon (Joker); end a scene or film |
| Zoom in/out | focal length changes, camera still | unnatural, no human equivalent: eavesdropping, unease (The Shining), reveal context (The Graduate) |
| Crash / snap zoom | very fast zoom | punchline or shock; comedy or drama (Django, The Office) |
| Dolly zoom (vertigo effect) | dolly one way, zoom the other | in + zoom out: background swells, inner conflict, dread (Jaws, Vertigo); out + zoom in: subject dominates, tunnel vision, intimacy (Raging Bull, Bohemian Rhapsody) |
| Roll | rotate around the lens axis | disorientation, panic; a reversal of power (Joker upside down, The Dark Knight) |
| Tracking (follow / lead) | moves with the subject | immersion; raises "where are they going, what happens there?" (Three Billboards, Elephant) |
| Trucking (lateral) | sideways, parallel to subject | storybook tour of a world (Moonrise Kingdom); parallax |
| Arc / orbit | circles the subject | energy when people stand still; heroes unified (The Avengers); fast = dizzy panic (City of God) |
| Boom / crane / pedestal | moves vertically | reveal the stakes; production value; follow a climb up, then a fall down (Full Metal Jacket) |
| Steadicam / gimbal | stabilised, floats | glides through space like a dolly but freer |
| Handheld | operator holds it | raw, authentic, anxious; don't overdo the shake |
| Random | shake, incidental zooms | documentary realism, "anything can happen" (The Big Short, Succession) |
| Rack focus | focus moves, camera still | redirects attention to the thing that matters now |
| Hand-off / oner | crane to operator to pool, drone to operator | "you are there" (Straight Outta Compton, The Circle) |

Full detail, film examples with timestamps and combinations: `references/camera-movement.md`.

## Workflows
- **Plan a scene or ad** → the method above → `templates/shot-list.md` → run the checker → hand the table to the production skill.
- **Review a film, reel or storyboard** → `watch-video` for frames and cuts, then label each shot (size, angle, move, motive) and report: unmotivated moves, size repeats, missed attention flow, devices overused, compositions that fight the feeling. Give the fix per shot.
- **AI video (Seedance, Kling, Veo via Higgsfield)** → one primary move per clip, named exactly, plus speed and the end framing. Vocabulary and tested phrasings: `references/ai-camera-prompts.md`. Fits ai-film-director's seven-part prompt.
- **Code-animated films (HyperFrames, three.js, GSAP)** → map each move to camera parameters: `references/virtual-camera.md` (dolly = position, zoom = fov, dolly-zoom formula, seeded handheld noise, rack focus).
- **Block a dialogue or group scene** → pattern + positions, general viewing direction, reuse setups, OTS to unify / singles to isolate, mobile staging instead of cuts where it fits: `references/staging-dialogue.md`; line of action and crossing it: `references/continuity-editing.md`.
- **Order shots for story** (suspense, surprise, exposition without dialogue, cut points, transitions) → `references/continuity-editing.md`; storytelling objects and reveal moves → `references/moving-camera-choreography.md`.
- **Whose scene is it / how close do we get** → `references/point-of-view.md` (degrees of subjectivity, open vs closed framing, pacing intimacy).
- **Design a walk-and-talk, oner or crane move** → choreography patterns (approach zones, S-bends, reveal space, countermove, retrack, cross pans): `references/moving-camera-choreography.md`.
- **Develop a sequence by drafts** (image cards, shot plan, schematic, thumbnails, reordering, music while boarding) and draw or describe boards → `references/directing-shot-flow.md`, `references/storyboarding.md`.
- **Edit the cut** (real footage, AI clips or rendered scenes: where to start, cut dry then add music, reveal timing, pacing by contrast, action orientation, fight tricks, temp SFX, timeline layout, handling client/director notes) → `references/editing-the-cut.md`, and run its checklist before showing a cut.
- **Solo real-world shooting** → cheap rigs for POV, overhead, macro, dolly and static: `references/solo-shooting.md`.
- **Composition questions** (balance, lines, depth, colour, space) → `references/composition.md` (42 techniques plus cinematic headroom and lead room rules).

## Files
- `references/shot-sizes-angles.md`: every size, perspective and angle with use, framing marks and examples
- `references/camera-movement.md`: every move, motive, examples, combinations, the attention principle
- `references/composition.md`: the 42 techniques plus the 7 cinematic composition tools
- `references/ai-camera-prompts.md`: 42 camera-movement prompt terms grouped by family, with phrasing rules
- `references/virtual-camera.md`: the same language as three.js / GSAP camera code
- `references/solo-shooting.md`: five shots that level up a solo filmmaker, with rigs
- `references/directing-shot-flow.md`: Katz's visualizing process, the four questions, shot flow (progressive vs conflicting), sequential composition, story-first examples
- `references/staging-dialogue.md`: I/A/L patterns, 10 two-player positions, 3+ players, groups, crowds, mobile staging, action/reaction, depth and the circle of action
- `references/continuity-editing.md`: line of action and 5 ways to cross it, Q&A editing patterns, surprise vs suspense, coverage vs camera cutting, cut points, the 7 transitions, format
- `references/point-of-view.md`: narrative stance, degrees of subjectivity, who we identify with, open/closed framing, aesthetic distance, framing devices
- `references/moving-camera-choreography.md`: pan, crane and tracking uses, 7 tracking choreography patterns, countermove and retrack, linking story elements, working with the location
- `references/storyboarding.md`: board iconography, cheap methods for non-drawers, photoboards, previs, camera angle projection
- `references/editing-the-cut.md`: a working TV editor's method (Narcos: Mexico): anchor shot, cut dry, reveal and pacing, action orientation, fight tricks, sound in the cut, timeline layout, notes, pre-screening checklist
- `references/sources.md`: the 10 source videos and the Katz book, what each taught, and the study folder
- `templates/shot-list.md`: shot-list table with the motive column
- `scripts/shotlist_check.py`: lints a shot list (markdown table or CSV)

```bash
python ~/.claude/skills/cinematography/scripts/shotlist_check.py shotlist.md
```
