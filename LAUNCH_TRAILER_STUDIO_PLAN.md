# Launch Trailer Studio: Seed a Project, Review Candidates, Ship a Trailer — Plan

> **Status: fourth draft (11 December 2026). Every decision in §16 is settled.** These decisions come from the project owner:
> - **The review loop runs on this laptop.** Seeding, the short candidate snippets, listening, and choosing all happen locally. A rented cloud machine, with a GPU if it helps, is an option only for the final high-quality render, or for a generator that cannot run here.
> - **The process does not have to be deterministic.** An agent turns described ideas into a first iteration. What the plan must settle is the **toolbox** the agent uses: which engines, which versions, and how each one is driven.
> - **Every option is considered.** That includes Blender assets, three.js as the engine, and [glsl-studies](../glsl-studies/) for textures and looks. The video and audio choices are tabled with verdicts in §6.
> - **Reference clips shape the soundtrack's style only.** No part of any original recording appears in a trailer. The first two references are the looped riff from Justice's "Flower In A Hurricane" and the general feel of the DJ Vegas remix of Edward Maya's "Stereo Love". Walzer ([../walzer](../walzer/)) is the preferred composer.
> - **Changing direction is cheap.** You can start fresh, or add reference clips for a small change of course, at any round.
> - **Every trailer has physical space and polish** (§8.4). Concept sequences, scenes, cards, titles, and transitions all live in a space with weight, and all are polished. This adds aesthetic depth, and knobs to turn while crafting.
> - **Recordings of a UI or CLI stay as recorded** (§8.4.6). The one addition allowed is a dialogue caption, such as an off-screen character's line when they make a shocking discovery. Space and polish reach the product's UI only through a digital twin (§8.4.7), when a treatment chooses to represent the UI that way, because that is the main reason to build one.
> - **The agent tunes feel, not you.** You describe the feel in words, and there is no tuning panel to operate. Remotion Studio, already in the toolbox, can show the knobs if you ever want them, and you can skip it.
>
> **New in the fourth draft:**
> - **Feel** (§8.4), drawing on Steve Swink's *Game Feel*. Every candidate has one physical space, physics that follows what is visible, and polish that never changes what the data or the product says.
> - **An event track** drives the polish and each video candidate's own **effects layer**, so every cue for an event agrees, and contacts land on the beat (§8.4.4).
> - **Knobs for feel,** which the agent turns from your words, such as "too floaty", or varies in a `branch` round on feel (§8.4.5).
> - **`CaptureClip` plays recordings as recorded:** a span, a fixed crop, the conform, and an optional dialogue caption, nothing else. The archetypes that wrapped, pixelated, or pushed into recordings now do so on stylised shots or digital twins (§8.1).
>
> **New in the third draft:**
> - **Concept sequences are a general capability** (§8.2). Any project can produce a stylised sequence that shows its core idea, as rich as the Kibana Guide example. It comes from a process: read the project for its objects, their attributes, and the verbs the product performs on them; pitch concepts; write the chosen one as a spec; render it with a reusable engine (MarkField), using the project's real data where possible.
> - **Kibana Guide is the worked example** (§8.3). Real Playwright recordings of Kibana are interspersed with a stylised, trailer-only sequence. It opens on thousands of log lines, each drawn so that its timestamp, service, status code, and URL path are visible. Filters then narrow them field by field (time window, then service, then status, then path) until a handful remain.
> - **Remotion's free licence covers this use**, so Remotion is the compositor.
> - **Reference audio and video can be URLs or local files.**
> - **Final uploads are a 1440p upscale.**
> - **Concepts are described in prose, and the agent writes the spec** (§8.2.3).
> - **In the Kibana example, each log line is a long, thin strand** (§8.3.2). Its width runs across it, orthogonal to its length and much smaller. Its form is free: vertical, rising toward a vanishing point, or a darting diagonal snake.
> - **The other recommendations in §16 are accepted.**

## 1. Summary

Trailer Studio is a workspace in which Claude Code builds launch trailers for your projects with a fixed, pre-tested toolbox:

- **Playwright and ffmpeg** capture real footage of the project.
- **Remotion** composes the edit, the motion graphics, and the title cards.
- **three.js** renders stylised 3D scenes.
- **glsl-studies** supplies shader looks, backgrounds, and textures.
- **Blender** provides modelled sets and characters.
- **MarkField**, built on three.js, renders concept sequences made of the project's own data (§8.2).
- **The feel layer** gives every stylised shot a physical space, physics, and polish, with one event track driving its effects and sounds (§8.4).
- **Walzer** composes the music.
- **A small Python sidecar** analyses your reference clips.

Recordings of the real product play exactly as recorded. Space and polish belong to everything around them (§8.4.6).

Everything runs on this laptop. A thin `studio` CLI handles the mechanical steps: render at a quality profile, analyse a reference, serve the review board, check a master, and package the upload. The creative work belongs to the agent and is steered by you in chat: treatments, scene code, songs, and the edit.

```text
seed: project + reference clips ─► facts.md + concept inventory + reference cards (you confirm)
        │
        ▼
round 0 (unless you bring a concept): 3–4 concept pitches as storyboards ─► you pick, combine, or describe your own
        │
        ▼
video round N: 4 treatments ─► style frames ─► 8–12 s motion previews ─┐
audio round N: 4 briefs ─► 20–40 s sketches, loudness-matched ─────────┼─► review board
        ▲                                                              │   (+ any video with any music)
        └──── refine · branch · start fresh · add references ◄─────────┘   feedback in chat or on the board
                                     │ lock one video and one music direction
                                     ▼
final: edit on the music's beat grid ─► full-length renders + full arrangement
       ─► mix and master ─► automated QA ─► YouTube package (file, thumbnail, metadata, credits)
```

The core promise:

> From "here is a project and two clips I like" to a board of watchable, listenable candidates in under an hour, on this laptop. Every preview is a low-resolution render of the same source the final will use, so picking a candidate never means starting again.

## 2. The Target: the Doom Perf Trailer, Measured

The [Doom Perf release trailer](https://youtu.be/j_Fe7hDtjzg) is the quality bar. Its build scripts were never committed: `scripts/trailer/` sat behind a `.gitignore` entry and is gone from disk. The 59 MB first upload is still in doom-perf's history (`git show 0c8e5d7:doom-perf-release.mp4`), and measuring it gives the shape the studio should be able to reproduce.

| Property | Measured |
| --- | --- |
| Length and format | 76.0 s, 1920×1080, 60 fps, H.264 at 6.2 Mbit/s, AAC 48 kHz stereo |
| Loudness | −15.0 LUFS integrated |
| Footage | Real gameplay captured frame-exactly (doom-deck-v4's virtual-clock engine), in walks of 3–12 s between cards |
| Quote cards | At about 27 s, 39 s, 54 s, and 66 s, on black: a two-line quote with one highlighted word ("AMAZEBALLS", "THE TIPPY TOP OF THE GENRE", "IT PUTS THE USE IN AMUSEMENT", "FINALLY, OBSERVABILITY WITH DOORS"), a coloured accent bar (red, green, amber, blue), a joke attribution ("Kernel Panic Quarterly", `top(1)`, `/dev/null`), and a tiny "EXTREMELY IMAGINARY REVIEW" footer |
| Tagline | About 69 s: "WALK THE BOTTLENECK. FIND THE SIGNAL." |
| End card | About 72–76 s: "PLAY IT NOW ON IXIMIUZ LABS" with the playground and repository URLs |
| Music | A code-synthesised beat with clean synth harmonics. It **drops out under every quote card**: the spectrogram's gaps line up with the cards. A noisy sting sits under the tagline, then the music rings out. |

Three lessons carry into the design:

1. **The music and the edit were designed together.** The breaks sit where the cards sit, so the studio locks the edit to the music's bar grid (§10.1).
2. **Real footage carries a software trailer.** Every other lane surrounds it, and the footage itself plays as recorded (§8.4.6).
3. **YouTube's re-encode punishes low-bitrate pixel detail.** The "(Higher Quality)" re-upload exists for a reason, so the delivery spec in §10.4 is set well above 6 Mbit/s.

## 3. This Machine, Measured

Measured on 11 December 2026:

| Resource | Value | What it means |
| --- | --- | --- |
| GPU | Intel UHD 620 (WhiskeyLake-U GT2), Mesa | Enough for WebGL previews and EEVEE. Not enough for any AI video model. |
| CPU / RAM | 8 threads / 15 GiB | Walzer, Demucs, and a CPU-only small audio model are fine. Don't run the Kibana stack, Blender, and torch at the same time. |
| Disk | **21 GB free (91% used)** | The tightest resource. Previews are small, but final intermediates and model weights are not (§15). |
| Installed | Ubuntu 22.04.5; ffmpeg 4.4.2 and Blender 3.0.1 from apt (both too old); Godot 4.7; Chrome 159; Node 22/24 via fnm; uv 0.13.5; torch 2.12 CPU; librosa 0.10; kokoro, Coqui TTS, edge-tts | The toolbox installs its own pinned binaries and calls them by absolute path (§13). |

Benchmarks run for this plan:

| Lane | Test | Result |
| --- | --- | --- |
| Headless Chrome WebGL2 | Renderer string | `ANGLE (Intel, Mesa Intel(R) UHD Graphics 620 (WHL GT2), OpenGL 4.6)`: hardware, not software |
| glsl-studies `vfx_animated/01` | ms per frame at 640×360 / 1280×720 / 1920×1080 | 19 / 71 / 156; first compile 15.3 s |
| glsl-studies `metals/01` | same | 10 / 35 / 80; first compile 0.5 s |
| glsl-studies `urban/01` | same | 108 / 439 / *invalid*: the 1080p frame returned in 6 ms, which is a lost GPU context, not a render; first compile 29.8 s |
| Walzer, WASM engine | `kanal-neon` (45.9 s of music) / `krampus-fable` (43.9 s) | 13.0 s / 8.6 s wall, about 3.5–5× faster than real time |
| Blender 3.0.1 (apt) | 24 frames of the default scene at 640×360 | EEVEE 9.6 s, Workbench 2.5 s, including start-up. Repeat with 5.2 LTS in Phase 0. |

Conclusions:

- **Previews are cheap.** A 10 s shader or three.js preview at 640×360 and 30 fps is 300 frames at 10–110 ms each: 3–35 s of rendering.
- **A 1080p60 final shot is 600 frames per 10 s** at 80–440 ms each: 1–5 minutes. That is fine locally, apart from the heaviest shaders. The 1440p master (§10.4) has about 1.8× the pixels, so heavy shaders stay at 1080p and are upscaled.
- **Shader compiles must be cached.** First compiles take up to 30 s, so the renderer keeps one warm browser per round.
- **Heavy shaders at full size can lose the GPU context.** The renderer splits them into tiles, or the shot goes to the remote box (§12).
- **Music sketches are nearly instant.** Audio rounds are limited by how fast the agent writes, not by rendering.

## 4. The Loop

### 4.1 Seed

You start with one sentence in Claude Code:

```text
/trailer-seed ~/projects/kibana-guide  refs: riff=https://youtu.be/uXejJcLyM28@0:00-0:20 vibe=https://youtu.be/tK1DubYrR9I
```

Any reference can be a URL or a local file (§7.1). You can describe a concept in the same message, in plain prose, if you have one. If you don't, the agent asks you during seeding (step 5 below). You never write the spec yourself (§8.2.3).

The agent:

1. Creates `~/projects/trailers/projects/kibana-guide/seed.yaml` (§9.1).
2. Reads the project: its README, screenshots, demo modes, public URLs, and how it runs.
3. Writes `facts.md`:
   - what the project is and who it's for, in one line
   - three to five hero moments that can be shown
   - the call to action and its URL
   - the brand colours or existing assets
   - a **capture plan**: which surfaces can be filmed, with which adapter (§5.2), and what it costs to bring the project up
4. Writes `concepts.md` (§8.2.2): the project's insight, objects, attributes, verbs, arc, and footage hooks. It also lists which data adapters (§8.2.5) can export real data from the project.
5. **Asks you for a concept,** unless you've already given one (§8.2.3). The question comes with a few lines from the inventory, so you can react to the project's real objects rather than start from a blank page. The answer can be a full idea, a half-formed one, or "skip", which sends you to round 0's pitches.
6. Starts any slow set-up in the background. For kibana-guide that is `./build-all.sh`, which needs about 3 GB of RAM.
7. Analyses the reference clips (§7) and writes a card for each.

**You confirm `facts.md` before round 1.** The agent never puts a URL, feature name, or claim on screen that you haven't approved. For example, kibana-guide currently hides its Kibana Quest link, and `seed.yaml`'s `avoid:` list makes that explicit.

### 4.2 Rounds

Each round produces candidates.

- **Video candidates** are `V<round>-<letter>`, such as `V1-A`.
- **Music candidates** are `M<round>-<letter>`, such as `M1-C`.
- **The ID is burned into the corner** of every preview, so "B's palette with C's music" is unambiguous.

**Round 0: concepts.** Unless you bring a concept, the first round is three or four concept pitches (§8.2.2). Each is a storyboard of stills, so the round takes about 20 minutes and renders no motion. Once a concept is chosen, round 1 keeps it fixed and varies how it is executed: the look, the mark design, the camera, and how it meets the recordings.

Archetypes (§8.1) frame the rest of the trailer: the recordings, cards, and pacing around the concept. A trailer can also skip concepts and use archetypes alone, as Doom Perf's did. Kibana Guide's seed brings its own concept (§8.3).

A video round has two stages.

1. **Style frames.** Each candidate gets:
   - a one-paragraph treatment
   - three stills at 1280×720
   - its palette swatches and a type sample
   - its glsl-studies picks, as thumbnails
   - its feel in words: the space, the material, and the weight (§8.4.5)
   - its music direction

   The board updates within minutes. You can kill directions here before any motion is rendered. This checkpoint is on by default; turn it off with `stills_checkpoint: false` to go straight to motion.
2. **Motion previews.** Each candidate gets an 8–12 s clip at 640×360 and 30 fps, with its own effects layer (§8.4.4), cut to a temporary beat (or the current leading music sketch), so pacing and weight can be felt. A concept sequence is previewed whole: Kibana Guide's runs about 20–30 s, which is still cheap at this size.

An audio round writes four Walzer sketches, each 20–40 s long. Each one plays an intro, a build, a drop, and a card-style break, so you hear an arc rather than a loop. All sketches are normalised to the same loudness (−16 LUFS) before you hear them, because the louder of two sketches always sounds better.

Video and music rounds are independent. You can run music round 1 while video round 1 renders. The board can play any video candidate with any music sketch, synchronised in the browser, without re-rendering. The video's effects layer always plays with it, because the effects belong to the picture.

That pairing is approximate. A preview is timed to its own temporary tempo, and a concept's stage changes are written in bars. When you lock a pair, the edit is re-timed to the chosen sketch's tempo (§10.1).

### 4.3 Steering

You steer in chat ("A's camera, C's palette, slower, less floaty; drop D") or on the board (§5.10). Either way, the feedback lands in `rounds/NN/feedback.json`, and the agent appends a short line to `journal.md` saying what changed and why.

| Next-round mode | What the agent does |
| --- | --- |
| `refine` (default) | Three variations on what you marked **pursue** or **more like this**, plus one wildcard |
| `branch` | Keeps one candidate fixed and varies a single axis widely: palette, camera, pacing, feel (§8.4.5), lane, or music genre |
| `fresh` | All-new treatments. Earlier rounds become a do-not-repeat list, and your general notes still apply. |
| `+ref` | `studio ref add …` first, then a `refine` round that leans on the new reference by its weight |

Earlier rounds stay on disk and stay viewable, so "go back to V1-B" always works.

### 4.4 Lock, final, publish

`studio lock kibana-guide V3-B M2-A` writes `locked.yaml`, with your keep and change notes. `/trailer-final` then runs production (§10). You review the full trailer on the board, ask for changes, and finally get the upload package (§11). **Nothing is ever published by the agent.**

### 4.5 Speed budgets

| Step | Target wall time on this laptop | Dominated by |
| --- | --- | --- |
| Seed (excluding project start-up) | ≤ 15 min | Agent reading and writing; reference analysis (§7) |
| Round 0, concept pitches (skipped if you bring a concept) | ≤ 20 min | Agent writing pitches and exporting data; storyboard stills render in seconds |
| Video round, style frames | ≤ 15 min | Agent authoring |
| Video round, motion previews | ≤ 30 min more | Agent authoring; renders ≤ 2 min per candidate |
| Audio round | ≤ 15 min | Agent authoring; renders ≈ 10 s per sketch |
| Final (60–90 s trailer, no Blender-heavy shots) | 1–3 h, unattended | Captures in real time, plus the 1440p60 render |

Candidates are independent of one another. When you allow it, the round skill gives each candidate its own subagent, so authoring runs in parallel. Renders still queue: one GPU job at a time, while CPU jobs (Walzer, ffmpeg) run alongside.

### 4.6 What the agent can and cannot judge

The agent can read images, numbers, and text. It cannot watch motion or hear sound. Before anything reaches the board, it checks each candidate:

- a contact sheet every 0.5 s
- black, frozen, and silent spans
- duration, loudness, and clipping
- a waveform and spectrogram image
- for music, a similarity report against the references (§7.3)
- for feel (§8.4): an onset in the effects layer within one frame of every event that has a sound, the polish budget, the thumbnail test on the frames where polish peaks, and the encoded channels unchanged when polish is switched off (MarkField renders check frames both ways and compares its per-instance attributes)
- for recordings: every span matches its source, frame for frame (§8.4.6)

It throws away and redoes any broken render. **Only you judge motion feel, tone, and sound.** The board exists so that judging takes minutes.

## 5. The Toolbox

| Job | Tool (version in §13) | Driven by | Used in |
| --- | --- | --- | --- |
| Orchestration | Claude Code, project skills, thin `studio` CLI (TypeScript, Node 26 LTS) | You, in chat | Every step |
| Footage, played as recorded (§8.4.6) | Playwright with Chrome; ffmpeg `x11grab`; doom-deck-v4's frame-exact capture; VHS for terminals | Capture adapters (§5.2) | Seed, rounds, final |
| Edit, motion graphics, titles | **Remotion** (React, TypeScript) | Compositions per candidate | Rounds, final |
| Concepts | `concepts.md` inventory, `concepts/<name>.yaml` specs, data adapters (§8.2) | The `trailer-seed` skill; `studio data export` | Seed, round 0 |
| Real-time 3D | **three.js** through `@remotion/three` and React Three Fiber, plus `postprocessing` | Scene components | Rounds, final |
| Concept sequences made of data | **MarkField** (three.js; instanced marks, layouts, transitions) | A concept spec (§8.2.6) | Round 0 stills, rounds, final |
| Physical space, physics, polish, effects layer | **The feel layer**: `Stage`, closed-form springs and falls (Remotion `spring()`), Rapier for baked collisions, the event track, `Polish`, Walzer one-shots placed by a mixer | A candidate's feel profile (§8.4.5) | Rounds, final |
| Shader looks and textures | **glsl-studies** (454+ WebGL2 studies, MIT) | `ShaderPlane`, the bake script, `catalog.json` | Rounds, final |
| Modelled sets and characters | **Blender 5.2 LTS**, scripted with `bpy`; CC0 asset packs | `blender -b -P` with a profile | Rounds, final |
| Music | **Walzer** (pinned checkout) | Song modules, `music render` | Audio rounds, final |
| Reference analysis | Python 3.14 uv project: librosa, Demucs, CLAP; basic-pitch in its own env | `studio ref analyze` | Seed, `+ref` |
| Mix, master, encode, QA | ffmpeg 7.1 static build; Chromaprint `fpcalc` | `studio qa`, `studio package` | Final |
| Review board | Vite and TypeScript static page on 127.0.0.1 | `studio board` | Every round |
| Optional lanes | Godot 4.7 Movie Maker; Stable Audio Open Small; Magenta RealTime 3; cloud GPU (Cycles, ACE-Step 1.5, Wan 2.2); digital twins of a UI (§8.4.7) | Behind flags, or a treatment's choice | Phase 4 |

### 5.1 Orchestration: an agent with skills, plus a thin CLI

The repository is `~/projects/trailers`, the studio root. Each trailer project gets its own directory in its `projects/` folder, named for its slug, and the repository ignores that folder (§9). Its `AGENTS.md`/`CLAUDE.md` gives the rules in §5.12. Its `.claude/skills/` holds five skills:

| Skill | Purpose |
| --- | --- |
| `trailer-seed` | Read the project; write `facts.md`, the capture plan, and the concept inventory (`concepts.md`); ask you for a concept in prose; ingest the references |
| `trailer-round` | `concept` (round 0 pitches, §8.2.2), `video`, or `audio`, in `refine`, `branch`, or `fresh` mode |
| `trailer-final` | Edit decision list, final renders, mix, QA |
| `trailer-publish` | Package, checklist, and upload steps. Never uploads by itself. |
| `trailer-lane-<name>` | One reference card per lane: how to drive it, what it's good at, measured costs, known failures. The agent loads only the lanes a treatment uses. |

The `studio` CLI does only mechanical work, the same way every time:

```sh
studio seed ~/projects/kibana-guide                          # creates ~/projects/trailers/projects/kibana-guide/
studio ref add kibana-guide https://youtu.be/uXejJcLyM28 --role riff --span 0:00-0:20 --weight 0.6
studio ref analyze kibana-guide                              # §7
studio data export kibana-guide elasticsearch --query data/loglines.query.json --out data/loglines.json   # §8.2.5
studio concept still kibana-guide log-line-filter                 # one still per stage (round 0 storyboards, thumbnail test)
studio render kibana-guide V1-B --profile still|preview|final # picture, event track, effects layer (§8.4.4)
studio music render kibana-guide M1-A --profile sketch|final [--stems]
studio board kibana-guide                                    # http://127.0.0.1:4310
studio lock kibana-guide V3-B M2-A
studio qa kibana-guide final/trailer.mp4
studio package kibana-guide
studio clean kibana-guide --rounds-before 3                  # frees disk, keeps sources
```

The CLI is TypeScript run directly by Node 26 with type stripping. `tsc --noEmit` checks it in strict mode, with `erasableSyntaxOnly`. The Python sidecar is a uv project installed with `uv sync --frozen`.

### 5.2 Footage capture

Capture is the default first lane for any software project, because real footage is what sells it. Recordings play in the trailer as recorded (§8.4.6): the edit chooses spans and crops but never changes them. There are four adapters, and `facts.md` names the ones a project needs.

| Adapter | For | How | Output |
| --- | --- | --- | --- |
| `web-dom` | DOM applications such as kibana-guide's Kibana and launcher | Playwright drives Chrome in a 1920×1080 window on an Xvfb display. ffmpeg's `x11grab` records it in real time at 30 fps (`-c:v libx264 -crf 12 -preset ultrafast`), and the edit conforms the clip to 60 fps. Xvfb leaves your screen free; DOM pages render fine in software. Playwright's own `recordVideo` writes VP8 at about 1 Mbit/s, which is fine for a quick look but too soft for a 1440p upload. | `captures/<shot>.mp4` |
| `web-canvas-exact` | Canvas and WebGL applications with a frame hook, such as doom-perf | Port of `srecon-2026/doom-deck-v4/capture/capture.mjs`: Playwright's virtual clock, camera poses set per frame, frames read from the engine's framebuffer, so every frame is exact at 60 fps whatever the machine's speed. Routes are the same `*-route.json` walks. | FFV1 `.mkv`, transcoded for the edit |
| `terminal` | Command-line tools (imagestoryctl, use-tool) | VHS 2.0 `.tape` scripts: typed commands, pacing, and theme, rendered to MP4 | `captures/<shot>.mp4` |
| `stills` | Fixed-crop detail shots; style-frame reference; textures for a digital twin (§8.4.7) | Playwright screenshots at `deviceScaleFactor: 2` (3840×2160), so a crop of a small region stays sharp at 1440p | `captures/<shot>@2x.png` |

Every adapter also writes an action log, `captures/<shot>.events.json`, with the time of each scripted action: a click, a brush, a filter applied, results shown, or a command typed. The edit uses it to choose spans so that actions land on beats (§10.1). Nothing is added to the picture or the sound at those times.

For kibana-guide, the capture plan has two kinds of recording:

1. **The coach at work.** Start a scenario in **Demonstration** mode through the learning service:
   ```sh
   POST /api/runs {"scenario": "...", "scenario_key": "...", "mode": "demonstration"}
   ```
   Then open the handed-off Kibana tab. The coach drives Kibana on its own (Discover, ES|QL, the trace waterfall, and the debrief) with visible cursor travel, and the adapter only records.
2. **The same narrowing, done for real.** A studio-owned Playwright script works on the same run's data, in the same order as the stylised sequence (§8.3):
   1. brush the Discover histogram to the incident window
   2. filter `service.name`
   3. filter `http.response.status_code`
   4. filter `url.path`

   It ends on the document table showing the surviving rows, which is the match cut out of the sequence. The script reads kibana-guide's `scenario-recorder/selectors.json` for Kibana's controls but changes nothing in the project.

Repeating the same `scenario_key` replays a run, so a re-capture at final quality matches the preview, and the exported mark data matches the footage.

### 5.3 Edit and motion graphics: Remotion

Every candidate is a Remotion composition in `rounds/NN/V*/src/`. Shared components live in `toolbox/render/`:

- `QuoteCard`: the Doom Perf card, parameterised, landing with weight on its break
- `Tagline` and `EndCard`: the call to action, with URL and QR code
- `CaptureClip`: a recording played as recorded: a span, an optional fixed crop, and the conform to 60 fps by repeating frames. Its only addition is an optional dialogue caption. It takes no speed, motion, or effect props (§8.4.6).
- `ShaderPlane` (§5.5) and `ThreeScene` (§5.4)
- `Stage`: the candidate's physical space (ground, landmark, depth cues, light, fog, and a sprung camera rig), shared by every stylised shot (§8.4.2)
- `Polish`: reads the event track and plays the candidate's motion, impact, and light effects (§8.4.3)
- `BeatGrid`: places cuts and cards on the music's bars (§10.1), and gives physical events the beats their contacts must land on (§8.4.4)
- `Label`: the burned-in candidate ID, shown in previews only

**Why Remotion:**

- **Exact frames.** It renders a TypeScript composition frame-exactly in headless Chrome. Chrome is the same engine the three.js and shader lanes use, and it is measured to use this laptop's GPU through ANGLE (`--gl=angle`).
- **One source for preview and final.** `--scale` renders previews from the same source as the final, which is the "no throwaway mockups" promise.
- **Studio.** Remotion Studio gives a scrubbable timeline with the audio waveform, for when you want to nudge one cut by hand. It also shows each composition's feel knobs as controls, because compositions declare them with a Zod schema (§8.4.5). Both are optional.
- **Everything in one timeline.** Audio placement, embedded video (`<OffthreadVideo>`), and three.js scenes (`@remotion/three`) all live in one composition.
- **Agents know it.** Remotion is widely used, and agents write it fluently.

The licence is source-available. Its free tier covers this use: you confirmed it on 11 December 2026.

**Fallbacks**, only if a rendering limit bites:

- **Revideo (MIT, 0.11.0, July 2026):** the closest open alternative.
- **A small Playwright frame-stepper with a `seek(t)` contract per page:** the pattern doom-deck-v4 already uses.

### 5.4 Real-time 3D: three.js

three.js r187 runs inside Remotion through `@remotion/three` and React Three Fiber 9. `postprocessing` adds bloom, film grain, chromatic aberration, and CRT scanlines. It's good for:

- the system rendered as a place: logs as rain, traces as bridges, a histogram skyline
- logo and wordmark reveals
- particle fields
- digital twins of a project's UI, when a treatment calls for one (§8.4.7). Real recordings are never mapped onto 3D surfaces (§8.4.6).

Assets come as glTF, either from Blender (§5.6) or from CC0 packs. The agent animates cameras in code, with eased splines or a sprung rig that has mass and settles (§8.4.2), so there's no separate keyframing tool (Theatre.js is stale; see §6.1).

three.js is also the engine under **MarkField** (§8.2.6), the reusable renderer for concept sequences made of a project's data, such as Kibana Guide's log lines (§8.3). MarkField works like this:

- **One draw call.** A single `InstancedMesh` holds thousands of marks, with each mark's field values stored per instance.
- **A signed-distance shader.** It draws each mark's shape, so edges stay sharp at 1440p.
- **Layouts as a function of the frame.** Each mark's position is computed from the frame number, so Remotion's exact frames, scrubbing, and `--scale` previews all work unchanged.
- **Weight.** Marks have mass from their visible size, move with closed-form springs and falls, and write the events that drive their polish and sound (§8.4).

### 5.5 Shader looks and textures: glsl-studies

[glsl-studies](../glsl-studies/) holds 454+ GLSL ES 3.00 fragment shaders, MIT-licensed. They cover metals, liquids, terrain, textiles, electronics, VFX, and more. Each one is a complete lit scene with standard uniforms (`uResolution`, `uTime`, `uOpen`, `uLightMode`, `uCamMode`) and a 1200×900 preview. The studio uses them in three ways:

1. **As a picker.** `toolbox/shaders/catalog.json` is built once from the folder layout, the preview images, and the README's collection descriptions. Each treatment names 3–6 picks that fit its palette and mood, and the board shows their previews. Choosing among 454 studies is a visual job, so the agent shortlists and you choose.
2. **Live.** `ShaderPlane` draws a study on a full-screen or in-scene plane in Remotion or three.js, with `uTime` tied to the frame. The `vfx_animated` studies loop seamlessly over 3 s, which makes them ready-made backgrounds for quote cards and transitions.
3. **Baked.** `studio shader bake <study> --cam macro --size 1024` writes a PNG for a three.js or Blender material. It uses the macro framing `uCamMode = 1`.

   These are lit scenes, not tileable PBR maps. They work as "looks" on screens, backdrops, and props. For materials that must tile, use the `materials/` function modules or Poly Haven's CC0 textures.

Measured costs are in §3. The renderer compiles each study once per round, in a warm browser, and renders heavy studies above 720p in 2×2 tiles (`gl.scissor`) to keep each draw under the GPU watchdog.

Licensing: the repository is MIT. It adapts snippets from Íñigo Quilez, David Hoskins, and others, listed per file in `credit.md`. The packager copies each used study's credit line into the YouTube description (§11).

### 5.6 Modelled sets and characters: Blender

Blender 5.2 LTS comes from blender.org's Linux tarball. The apt 3.0.1 is too old, and it is missing its colour-management configuration, so it fails with "could not find role data". Blender is the lane for:

- characters, such as an on-call engineer at a 3 a.m. desk
- modelled sets
- rigid-body, cloth, and fluid simulation
- lighting that three.js can't match

The agent writes `bpy` scripts, and `toolbox/blender/run.py` runs them headless:

```sh
blender -b --factory-startup -P toolbox/blender/run.py -- \
  --scene rounds/02/V2-D/scene.py --profile preview --out rounds/02/V2-D/frames/
```

| Profile | Engine | Size, fps | Use |
| --- | --- | --- | --- |
| `still` | EEVEE | 1280×720 | Style frames |
| `preview` | EEVEE, low samples | 640×360 at 24 fps (or Workbench for blocking) | Motion previews |
| `final` | EEVEE, full samples (local) or Cycles (remote, §12) | 1920×1080 at 60 fps | Final shots |
| `gltf` | — | — | Exports a model and animation for three.js |

The sources for characters are:

- **Quaternius's CC0 animated character packs:** rigged, with walk, idle, and typing animations. They suit a toy look with no rigging work.
- **MPFB2 (MakeHuman for Blender, CC0 output):** for custom humans.
- **Mixamo:** royalty-free animations, but it needs an Adobe account.
- **Simple characters built in code:** capsules with faces.

For sets and lighting, Kenney's CC0 kits and Poly Haven's CC0 HDRIs fill in.

You may want to watch the agent work in Blender's viewport. blender-mcp (GPL-3.0, an add-on with a socket server) lets Claude drive an open Blender session and take viewport screenshots. Treat it as a convenience while authoring. The saved script stays the source of truth.

### 5.7 Music: Walzer

Walzer ([../walzer](../walzer/), walzerjs 0.2.0, MIT) is the default composer. It fits the loop well:

- **Fast.** It renders 45 s of music in 9–13 s on this laptop (§3).
- **Readable.** A song is a short TypeScript-friendly module the agent can write and you can read.
- **Original by construction.** Every note is written in code.
- **Arranges a trailer.** It does what a trailer needs:
  - `loop: false` with a `tail` gives a one-shot ending
  - `bars` up to 1024, at any tempo, sets an exact length
  - `.during("0-8 16-24")` gives sections and breaks
  - intensity groups bring layers in
  - `.duck()` gives side-chain pumping
- **Has the right sounds.**
  - Supersaw, pulse, and FM synths for a Justice-style distorted lead
  - Distortion, filters, and phaser
  - The uzu kit and Sonic Pi CC0 drums
  - Trailer hits: `swoosh`, `crash`, `cymbalSwell`, `timpaniRoll`, `gong`, `brassChord`
  - General MIDI soundfonts on demand, including accordion and overdriven guitar colours (fact A3)

`toolbox/music/` wraps Walzer's own render script. The pinned checkout's `scripts/render.ts` runs from the project folder, and the wrapper moves the WAV into the round. Four additions are needed in Phase 0:

| Addition | How |
| --- | --- |
| **Stems** | Split the compiled score JSON by track and render each with Walzer's native `music-render` (built once with `npm run native:build`) |
| **Sections** | Each song module also exports `sections` (for example `{ intro: "0-4", build: "4-8", drop: "8-16", card1: "16-17" }`), which the edit reads as markers |
| **Exact length** | `bars × 4 × 60 / bpm` plus the tail, checked against `edit.md` |
| **One-shots** | A song of one sound, with `loop: false` and a tail, rendered in the candidate's room. Each makes one sound of the effects layer's kit (§8.4.4). |

Walzer is early-stage, and its notation may change, so the studio pins a commit. The skill also follows Walzer's own agent rules:

- Read the pinned `docs/API.md` before writing a song.
- Write only from those docs.
- Never draw on Strudel or Tidal Cycles: their code does not run in Walzer, and Walzer keeps its design independent of them.

### 5.8 Reference analysis

`toolbox/audio/` is a uv project on Python 3.14. It turns each reference into numbers and a card that the agent and you both read. Details are in §7.

### 5.9 Mix, master, encode, QA

ffmpeg 7.1 is a static build from BtbN's `n7.1` GPL builds, so it includes `libx264`. It does all the mechanical audio and video work:

- conforming clips
- `loudnorm` two-pass mastering
- the `ebur128`, `blackdetect`, `freezedetect`, and `silencedetect` checks
- contact sheets, with `tile`
- waveforms and spectrograms
- the final encode

Chromaprint's `fpcalc` fingerprints the master for the reference check (§7.3).

### 5.10 The review board

`studio board` serves a small Vite and TypeScript page on 127.0.0.1. Its controls:

- **Candidate cards.** Each card shows the ID, a one-line pitch, the preview, its style frames, palette and type, glsl-studies picks, and lane tags. Music cards show the audio, its waveform, BPM and key, and its similarity hint (§7.3).
- **Concept cards.** For round 0 pitches, and whenever a concept changes, the board shows the plain-language card (§8.2.3) with its assumptions highlighted, next to one still per stage.
- **Pairing.** The selector plays any video candidate muted, in sync with any music sketch. There's no re-render, so "V2-B with M1-C" takes one click.
- **Compare.** Two or three candidates play side by side, starting together.
- **Verdicts.** Each candidate has three verdict buttons: **pursue**, **more like this**, and **drop**. You can tick what to keep (palette, type, camera, pacing, feel, music) and add a free-text note, which can describe the feel in words (§8.4.5). Everything saves to `feedback.json`.
- **Round actions.** Buttons for refine, branch, start fresh, and add reference. They copy the matching chat command, because the agent runs the round.
- **History.** Earlier rounds collapse into a strip and stay playable.

Keyboard: space plays everything, `1`–`4` focus a candidate, and `p`/`m`/`d` set the verdict.

### 5.11 Optional lanes

All optional lanes are off by default. Each one has a Phase 0 benchmark gate.

| Lane | Why you might want it | Gate |
| --- | --- | --- |
| **Godot 4.7 Movie Maker** (installed) | Game-feel scenes with physics. Its `--write-movie --fixed-fps 60` renders exact frames offline. Good when the project being trailed is itself a game. Godot could also draw data marks, with a `MultiMeshInstance2D` and a canvas shader. | Phase 0 builds the first two stages of Kibana Guide's sequence in both Godot and three.js (§8.3.5). The result decides MarkField's engine for every project. Godot stays optional unless it clearly wins. |
| **Stable Audio Open Small** (341M parameters, CPU) | Short generated textures: risers, impacts, ambient beds, stings. About 11 s per clip. | Measured time per clip here. Whether it accepts an init clip. The Stability AI Community Licence terms (fact A4). |
| **Magenta RealTime 3** (released 8 December 2026) | Takes a text **or audio** style prompt and plays a chosen role (drums, bass, other) along with an input. For example, our original Walzer riff in, plus drums styled like a reference. The closest any model comes to "influenced by this clip". | Google's engine targets Apple Silicon. The community CPU port, mrt.cpp, has **no licence file** (checked 11 December 2026), so it can't be adopted until it has one. Otherwise run the official release on the remote box (§12). |
| **Cloud GPU** (§12) | Cycles finals; ACE-Step 1.5 full-band tracks; Wan 2.2 image-to-video b-roll | Used only after a lock, for a named shot or stem |
| **Digital twins** (§8.4.7) | The product's UI rebuilt as objects, so it can take physical space and polish | Built the first time a treatment represents the UI that way. Recordings stay the default. |

### 5.12 Rules in `AGENTS.md`

1. **Previews are low-resolution renders of the final source.** A preview is never a mock-up that the final would have to rebuild. Each candidate keeps `recipe.md`: its source files, the exact render commands, the seeds, the capture keys, and the assets used.
2. **References never enter a render** (§7.3). The render and mux steps refuse any input under `refs/`.
3. **Recordings play as recorded** (§8.4.6). `CaptureClip` takes a span, a fixed crop, and an optional dialogue caption, nothing else. Space and polish reach the product's UI only through a digital twin (§8.4.7).
4. **Every stylised shot has physical space and polish** (§8.4), and polish never changes what the data or the product says.
5. **Every asset goes into `credits.json`** with its source, licence, and attribution text. An asset without a licence is not used.
6. **Quote cards cite imaginary sources only.** They use joke outlets or tools (`top(1)`, `/dev/null`), never a real publication or person, and carry an "imaginary review" footer, as Doom Perf's did.
7. **On-screen claims, names, and URLs come from the approved `facts.md`,** including everything a digital twin shows.
8. **Concepts are agreed in prose.** You describe an idea and the agent writes the spec, then shows it back as a concept card with every assumption listed. It never asks you to write or edit YAML.
9. **Concept sequences use the project's real data wherever an adapter can export it.** Synthetic rows are recorded in `recipe.md`. Rows that are matched to footage are always real.
10. **Self-check before the board** (§4.6). No broken candidate reaches you.
11. **Never upload, publish, or share.** Packaging stops at files (§11).
12. **Watch the disk.** Check free space before final renders and use `studio clean` (§15).
13. **Trailers live in `~/projects/trailers/`** (§9). The studio is its root. Each trailer project is `~/projects/trailers/projects/<slug>/`, and everything needed to make that trailer goes there. The trailed project's source stays in its own directory, and nothing is written into it.

## 6. Options Considered

### 6.1 Video

| Option | Good for | Cost here | Verdict |
| --- | --- | --- | --- |
| Product capture (Playwright, x11grab, frame-exact, VHS) | Truth: real UI, real game | Real time, or exact frames | **Core**, played as recorded (§8.4.6) |
| Remotion | Edit, titles, cards, kinetic type, one timeline for everything | Chrome per frame, with GPU | **Core** (free licence confirmed) |
| three.js (with React Three Fiber in Remotion) | Stylised 3D, particles, data worlds, digital twins of a UI (§8.4.7), thousands of data marks (MarkField, §8.2.6) | 10–110 ms per frame at 360p for shader scenes; instanced marks far cheaper | **Core**, and MarkField's engine |
| glsl-studies | Looks, backgrounds, transitions, baked textures | Measured in §3; compile caching needed | **Core**, as material and looks |
| Closed-form physics (Remotion `spring()`, ballistic falls) | Weight, overshoot, and settle for marks, cards, type, and camera | Free: a pure function of the frame | **Core** (§8.4) |
| Rapier 0.21, deterministic WASM build | Real collisions: piles, tumbling cards, shatters | Simulated once per spec and knobs, then baked to a per-frame file | Used per shot, when closed form isn't enough |
| Digital twin (Playwright snapshot, rebuilt in three.js) | Showing the UI with depth, weight, and polish | Not measured | Optional: built when a treatment calls for one (§8.4.7) |
| Blender 5.2 LTS | Characters, modelled sets, simulations, high-end light | EEVEE preview ≈ 0.3–1 s per frame (3.0 figure; re-measure) | **Core** for characters and sets |
| Godot 4.7 Movie Maker | Game-feel physics scenes; also able to draw data marks | Not measured yet | Optional. Compared against three.js on Kibana Guide's sequence in Phase 0 (§8.3.5). |
| Remotion 2D (SVG or Canvas 2D) | Small numbers of marks, type, diagrams | Fine up to a few hundred shapes | Used for captions and close-ups of a few marks. Too slow for thousands of jagged paths re-laid out every frame. |
| Plain ffmpeg filtergraphs | Joins, conforms, overlays | Cheap | Used inside the pipeline, not for design |
| Revideo (MIT) | Code-driven motion graphics | Like Remotion | Fallback, only if Remotion hits a rendering limit |
| Motion Canvas | The same | — | Rejected: no release since December 2024 (3.17.2) |
| Theatre.js | Keyframing three.js with a timeline UI | — | Rejected: no release since May 2024 (0.7.2). Cameras are code or Blender-authored. |
| Manual editors (Kdenlive, DaVinci Resolve) | Hand-finishing | — | Escape hatch: every shot and stem is a file, so you can finish by hand |
| Local AI video (Wan, LTX, HunyuanVideo) | Atmospheric b-roll | Impossible on this GPU | Cloud only, after a lock. **Wan 2.2** (Apache-2.0) preferred. LTX is free under its revenue threshold. HunyuanVideo's community licence has territorial exclusions (fact V4). |
| Hosted AI video (Veo, Sora, Runway, Kling) | Quick b-roll | Paid per clip; leaves no source to re-render | Considered, not in the toolbox. It garbles UI text, can't show the real product, and is inconsistent across shots. |
| AI still images | Concept art, character textures | Not measured | Not needed for the MVP. Stills come from real renders. |

### 6.2 Audio

| Option | Good for | Cost here | Verdict |
| --- | --- | --- | --- |
| Walzer | The whole soundtrack, original by construction | 45 s rendered in 9–13 s | **Core** |
| Effects layer (Walzer one-shots, placed by a sample-exact mixer) | Landings, impacts, sweeps, and cascades on the event track | Seconds per candidate | **Core** (§8.4.4) |
| Analysis stack (librosa, Demucs, basic-pitch, CLAP) | Turning reference clips into a brief | Minutes per reference, once | **Core**, for analysis only |
| Stable Audio Open Small | Textures, risers, stings | CPU-capable, ≈ 11 s clips | Optional; Phase 0 gate |
| Magenta RealTime 3 | Accompaniment styled by an audio prompt | Unknown on CPU; port unlicensed | Optional; Phase 0 gate or remote |
| ACE-Step 1.5 (MIT) | Full produced tracks; reference-audio input; repaint and extend | Needs a 12–20 GB GPU | Cloud only, after a music lock, with the same originality gates |
| MusicGen (audiocraft) | Melody-conditioned generation | Slow on CPU | Rejected: CC-BY-NC weights don't suit a published trailer, and there have been no releases since 2024 |
| Hosted generators (Suno, Udio, ElevenLabs Music, Lyria) | Produced songs from a prompt | Paid; references would leave the machine | Considered, not in the toolbox. Their terms limit uploading other people's recordings as references. |
| Stock music | Fallback | — | Escape hatch |
| The project's own sounds (such as Doom Perf's Freedoom effects) | Sound effects | Free | Used when a project has them, with credit |
| Voice-over (kokoro, installed, Apache-2.0) | Narration in a documentary-style treatment | Fast on CPU | Optional, per treatment. edge-tts sends text to an online service; Coqui XTTS weights are non-commercial. |
| A DAW (Ardour, Reaper) | Hand mixing | — | Escape hatch with stems |

## 7. References: Style Only

No part of any reference recording appears in a trailer. A reference supplies style: tempo, groove, colour, energy, pacing, and look. Each soundtrack is written new, then checked against the references (§7.3).

### 7.1 Adding a reference

A reference is a clip plus intent. The clip can be audio, video, or an image, given as a URL or as a local file. The intent is a role, a weight, and a note:

| Role | Read for |
| --- | --- |
| `riff` | Tempo, the riff's rhythm, melodic contour, register, timbre, and how it loops |
| `vibe` | Tempo, groove, key and mode, instrumentation, energy curve, brightness |
| `drums` | Kick and snare pattern, swing, density |
| `look` | Palette, contrast, grain, framing, typography (video and image references) |
| `pacing` | Cuts per minute, shot-length distribution, where breaks fall (video references) |

```sh
studio ref add kibana-guide https://youtu.be/uXejJcLyM28 --role riff --span 0:00-0:20 --weight 0.6 \
  --note "the looped opening guitar riff"
studio ref add kibana-guide https://youtu.be/tK1DubYrR9I --role vibe --weight 0.4 --note "general vibe"
studio ref add kibana-guide ~/Videos/doom-perf-release.mp4 --role pacing,look
studio ref add kibana-guide ~/Music/refs/some-track.flac --role drums --span 1:05-1:25
```

**URLs and local files both work.**

- **A URL** is fetched with yt-dlp, which supports YouTube and many other sites. Only the span is downloaded (`--download-sections`).
  - An audio-only role keeps just the audio.
  - A `look` or `pacing` role also keeps the video, at up to 1080p.
  - The URL, title, and video ID are recorded in `analysis.json`, so a reference can be fetched again on another machine.
- **A local file** is anything ffmpeg can decode, trimmed to its span the same way.

Either way, the clip is kept only in `refs/`, which is in `.gitignore`. It never leaves the machine unless you run an AI lane on the remote box that conditions on it, and that command says so before syncing (§12).

Fetching from YouTube was your call: its terms restrict downloading, and the clips are used only for analysis on this machine.

### 7.2 What analysis produces

Running `studio ref analyze` writes `refs/<id>/analysis.json` and a one-page card image.

**Audio:**
- **Tempo and beat grid:** librosa beat tracking.
- **Key and mode:** chroma, matched against key profiles.
- **Onset density per bar and energy curve:** RMS and spectral centroid.
- **Section boundaries.**
- **Stems:** Demucs `htdemucs` separates the reference, so the riff can be heard and measured on its own.
- **A note transcription of the riff stem:** basic-pitch, or librosa `pyin` for single-line riffs. It is reduced to a rhythm pattern and an interval contour.
- **A CLAP embedding** for the "vibe distance" hint.

**Video:**
- cuts per minute and a shot-length histogram (ffmpeg scene detection)
- a six-swatch palette (k-means over sampled frames)
- a brightness curve
- a contact sheet, which the agent reads to describe framing, typography, and transitions in words

The card shows the numbers, the energy curve, and the separated riff played back on a neutral piano. You can then confirm, "yes, that's the part I meant."

From the cards, the agent writes each audio round's `brief.md`. For example: "Riff reference: a two-bar figure, sixteenth-note syncopation, mid register, bright and distorted, at the reference's tempo. Vibe reference: four-on-the-floor, minor mode, a reedy lead colour, side-chained pads."

The four sketches then blend the references differently:

- one faithful to the vibe
- one led by the riff
- one hybrid
- one wildcard

### 7.3 Originality gates

Both references are commercial recordings. You want their style only, and YouTube's Content ID would claim a trailer that contained them or copied their melodies. These gates make sure influence stays at the level of tempo, groove, colour, and arc:

1. **Quarantine.** `studio music render` and every mux step hash their inputs and refuse any file under `refs/`. Reference audio can't be sampled, layered, or used as a backing track, even by accident.
2. **Rewrite, don't transcribe.** The agent gets the riff as rhythm and contour descriptors and writes a new figure. A melody check compares each sketch's notes against every reference transcription. It counts shared four-note interval-and-rhythm n-grams and flags anything above a threshold set in Phase 0. This is a heuristic, shown on the board as "close to `riff`: 3 of 40 figures", not a legal test.
3. **Fingerprint.** Chromaprint fingerprints of the master are compared against the references, and any match fails QA.
4. **Use YouTube's own check.** Uploading as private first runs YouTube Studio's copyright check before anything is public (§11).

Each AI lane that takes reference audio as conditioning (Magenta RealTime 3, ACE-Step) goes through all four gates. They can copy far more closely than a model working from text alone.

## 8. Treatments and Concepts

### 8.1 The archetype library

`toolbox/treatments/` holds eight starting archetypes, so round 1 begins varied rather than generic. Round 1 picks four that span **at least three tones and at least three lanes**, matched to `facts.md` and the references.

| Archetype | Look and pacing | Music archetype | Lanes |
| --- | --- | --- | --- |
| **Imaginary Reviews** (the Doom Perf shape, §2) | Real footage in 3–12 s runs; four quote cards on black with accent bars, each landing with weight on its break; tagline; end card | Driving riff, with breaks under the cards | Capture, Remotion |
| **Cold Open** | Black; held, fixed crops of UI detail, or a slow push through a digital twin of it (§8.4.7); one line of type at a time, each landing; title slam | Sub hits, sparse piano, riser into a hit | Capture (stills), Remotion, glsl `volumes`/`optics`; a twin if chosen |
| **Incident Noir** | Monochrome with one accent colour, rain and grain, typewriter captions, slow then fast. The look lives on the stylised shots; recordings cut in clean. | Moody bass and brushed drums, building to a groove | Capture, glsl `liquids` rain, `postprocessing` on stylised shots |
| **Mission Control** | HUD screens, schematic line art, countdown, monospace; recordings cut in full frame between them | Pulsing arpeggio, toms, brass hits | Capture, three.js wireframes |
| **Data World** | The system as a place: logs as rain, traces as bridges, a histogram skyline | Four-on-the-floor house | three.js, glsl-studies materials |
| **Character Short** | A Blender character at a desk at 3 a.m.; insert shots cut to the real recording, full frame, or their monitor shows a digital twin; comic beats | Playful, with stings on the gags | Blender (or three.js with Quaternius), capture as insert shots |
| **Arcade Attract Mode** | Pixel fonts, CRT scanlines, a high-score table of features, "INSERT COIN"; recordings cut in clean, or a pixel-art twin of the UI | Chiptune (pulse and square in Walzer) | Capture, Remotion; a twin if chosen |
| **Kinetic Manifesto** | Type with weight, with sharp product flashes (short recording spans) on the beat | Minimal percussion with hits | Remotion, capture |

Each archetype file describes five things:

- pacing in cuts per minute
- camera grammar
- type pairing
- palette rules
- a feel profile: its space, weight, and polish defaults (§8.4.5)

The agent adapts it, so it is a starting point rather than a template to fill in. You can add your own archetypes after any round you like ("save V3-B as an archetype").

### 8.2 Concept sequences: the general approach

A trailer's strongest moment is often a short stylised sequence that shows the project's core idea rather than its interface. For Kibana Guide, that is thousands of log lines narrowed field by field (§8.3). Another project needs something different but just as rich. This section describes a process that gets there for any project, and an engine that renders the most common kind of sequence.

#### 8.2.1 What a concept sequence is

A concept sequence is 15–40 s of stylised video, built from five parts:

| Part | The question it answers | Kibana Guide (§8.3) |
| --- | --- | --- |
| **Idea** | What changes in a user's head after using the project? One sentence. | "An investigation narrows thousands of log lines to the few that matter, one field at a time." |
| **Cast** | Which objects from the project's own domain appear, and how many? | Log lines, about 3,000 |
| **Encoding** | Which of their attributes can be seen, and how? | Time as horizontal position, service as colour, status as jaggedness, path as width |
| **Verbs** | What happens to the cast, stage by stage? | Stream in, stack into a histogram, filter by time, then service, then status, then path, then hold |
| **Payoff and exit** | What does it end on, and how does it meet the real product? | A handful of real lines, then a cut to the Discover recording ending on the same rows |

The sequence exists only in the trailer. It uses the project's data and vocabulary but adds nothing to the project.

#### 8.2.2 Finding concepts: the inventory and round 0

At seed time the agent reads the project for concepts and writes `concepts.md`. It is an inventory with six parts:

1. **The insight.** In one sentence, what the project makes visible, faster, or possible. It comes from the README's opening, the pitch, and the demo.
2. **Objects.** The nouns the project handles, with typical counts: log lines, processes, image layers, rows, requests, tests, commits.
3. **Attributes.** Each object's fields, with their type (time, quantity, ordinal, category, boolean, or an identity that links objects) and how many distinct values they take. These come from the code (schemas, log emitters, models) or from a data sample.
4. **Verbs.** What the project, or someone using it, does to those objects: filter, group, sort, aggregate, trace, join, build, diff, fork, overflow, recover, schedule. These come from the commands, the UI actions, and the demo scripts.
5. **The arc.** The before and after of using the project: noise to signal, many to few, hidden to revealed, broken to fixed, slow to fast.
6. **Footage hooks.** Which recordable moments in the real product perform the same verbs, so the sequence has an exit.

From the inventory the agent writes **three or four concept pitches**, each with one line for every part in §8.2.1. Each pitch also gets a storyboard: one still per stage at 1280×720, rendered from real or sampled data. Data-driven pitches are rendered with MarkField (§8.2.6). This is **round 0**: about 20 minutes, with no motion.

Then you choose. You can pick one pitch, combine two, change one in words ("B, but end on the slowest request instead"), or describe your own idea, as you did for Kibana Guide. The agent turns the choice into a concept spec and shows it back as a concept card (§8.2.3). From then on, each round varies how the concept is executed (§4.2).

A half-formed idea also works as a starting point. If you answer seeding's question with something like "maybe something about requests piling up behind a slow service", round 0's pitches become variations on that idea rather than four unrelated ones.

A strong pitch has these qualities:

- **Its verbs mirror a real workflow in the project,** so the sequence can cut to footage of the real product doing the same thing.
- **Its arc runs from many to few, or from few to many.** A running counter (3,000 → 412 → 57 → 9 → 3) makes the progress readable without words.
- **It encodes at most four attributes, and changes one thing per stage.**
- **Its verbs have a physical reading,** such as stack, fall, pour, sift, snap, or pile up, so they can take weight and sound (§8.4).
- **It ends on something specific:** a payoff object a viewer could point at.
- **Its captions use the project's own language,** such as KQL, a CLI command, SQL, or a config key. That keeps the abstraction anchored to the real tool.

#### 8.2.3 From your prose to the spec

**You describe a concept in prose, and the agent writes the spec.** You never write or edit YAML. When seeding reaches its concept step (§4.1), the agent asks one question and offers optional prompts:

> **Do you have an idea for a stylised sequence?** A sentence or a paragraph is enough, and half-formed is fine. You can also say "skip" to see pitches first. If it helps, think about:
> - **What should a viewer understand by the end?**
> - **What things from the project are on screen?** For example, the inventory found log lines, five services, and status codes.
> - **What visibly differs between them?**
> - **What happens to them, and in what order?**
> - **What is left at the end, and what real footage should it cut to?**

The question comes back whenever you start a `fresh` round, and you can offer an idea at any time ("I have an idea: …").

Kibana Guide's concept is an example of the input. It is your own description from 11 December 2026, lightly trimmed:

> Open with a whole bunch of lines that are all differentiable by some visual characteristic: place on the horizontal axis corresponding to the timestamp of the log line, colour to the service, jaggedness to the error code, and width to the URL path. Show them being filtered for horizontal position (indicating a histogram), then, among the remaining lines, a single colour, then a single jagged shape, then a width, to end up with a very minimal subset of the original shapes.

The agent turns prose into a spec in five steps:

1. **Map each phrase to a part of §8.2.1.**
   - "Lines" become the cast.
   - The four "corresponding to" phrases become the encoding.
   - "Filtered for … then … then" become the verbs.
   - "A very minimal subset" becomes the payoff.
2. **Fill the gaps with proposals.** Proposals come from the inventory, the §8.2.4 rules, and the strong-pitch qualities in §8.2.2. The Kibana description left the exit, the data source, the free vertical channel, the captions, and the counter unsaid, so the agent proposed a match cut to Discover, a real run's export, the histogram stacking, KQL captions, and a counter.
3. **Mark every filled gap and every interpretation as an assumption.** For example, "filtered for horizontal position (indicating a histogram)" was read as brushing a time window over a histogram made of the strands, with a plain left-to-right crop as the alternative. Your later clarification is the kind of one-line correction the card exists for: width runs across a strand, and the strands needn't look like rows of text (D11).
4. **Check the budgets.** This includes counting the export's distinct values against the §8.2.4 limits.
5. **Write the spec and its concept card, and render one storyboard still per stage.**

**The concept card is what you review.** It is a plain-language page, `concepts/<name>.md`, shown on the board beside the stills. It contains:

- the idea in one sentence
- a "what you see, and what it means" table (horizontal position means time; colour means service; …)
- the stages as numbered sentences with their lengths in bars
- the payoff and the exit
- how it feels, in words: the space, the material, and the weight (§8.4)
- **the assumptions, each with its alternative**, so a wrong guess is one word to fix

You answer in prose ("swap the service and status steps", "the end should be one line, not a handful"). The agent edits the spec and re-renders only the stills that changed.

**The spec is the agent's working file.** It lives at `~/projects/trailers/projects/<slug>/concepts/<name>.yaml` and is the renderer's input for both the preview and the final. It is kept with the trailer project, so any render can be reproduced. You can read it, but you never need to. Here is what the agent wrote from the paragraph above, shortened:

```yaml
name: log-line-filter
kind: marks                      # marks (MarkField, §8.2.6) or scene (§8.2.7)
idea: An investigation narrows thousands of log lines to the few that matter, one field at a time.
data:
  source: data/loglines.json     # rows written by a data adapter (§8.2.5)
  sample: 3000                   # survivors are always kept
mark: { form: strand, path: vertical, length: layout }   # width runs across the strand, at most 1/8 of its length
encode:
  x:         { field: "@timestamp", type: time }
  colour:    { field: service.name, type: category, max: 6 }
  edge:      { field: http.response.status_code, type: ordinal, style: zigzag, levels: [2xx, 4xx, "500", "503"] }
  width:     { field: url.path, type: category, max: 4 }
  y: free
space: { ground: baseline, depth: shallow, room: small }    # §8.4.2; each candidate varies it
feel:                            # §8.4.5; each candidate varies it
  physics: { gravity: 1.0, mass: visible-area, stiffness: 170, damping: 16 }
  polish:  { intensity: 0.6, land: [settle, tick], exit: [trapdoor, sweep] }
stages:                          # durations in bars, locked to the music (§10.1)
  - { bars: 2, op: stream, from: right }
  - { bars: 2, op: stack, along: x, bucket: 30s }
  - { bars: 2, op: filter, keep: { "@timestamp": incident_window }, exit: fall, zoom: x }
  - { bars: 2, op: filter, group_first: colour,    keep: { service.name: payments } }
  - { bars: 2, op: filter, group_first: edge,      keep: { http.response.status_code: 503 } }
  - { bars: 2, op: filter, group_first: width,     keep: { url.path: /checkout } }
  - { bars: 2, op: hold, camera: push-in }
captions: { style: query, language: kql }
counter: true
exit: { cut_to: captures/discover-narrowing.mp4, match: survivors-to-table-rows }
```

A `kind: scene` concept uses the same file shape. It has `cast` and `beats` instead of `data`, `encode`, and `stages`.

#### 8.2.4 Encoding rules

The agent applies these rules when it turns attributes into visuals, and checks the result with stills:

| Attribute type | Best channels, in order | Budget |
| --- | --- | --- |
| Time | Horizontal position; order of arrival | Continuous |
| Quantity | Position on an axis; length; area | Continuous; label the extremes if they matter |
| Ordinal (severity, level, rank) | Edge roughness or jaggedness; width; lightness; speed of motion | At most 4 levels, each clearly bigger than the last |
| Category | Hue; lane or group position; width; shape family | At most 6 hues (colour-blind safe and separated in lightness); at most 4 widths or shapes |
| Boolean | Outline versus fill; blinking; presence | 2 |
| Identity or link (trace, parent) | Lines between marks; shared motion | Drawn only in the stage that needs them |

- **One attribute per channel, and at most four encoded at once.** The free channels, often vertical position, carry layout: stacks, lanes, histograms.
- **The value the story ends on always gets its own level,** even when other values share one.
- **Show the grouping, then the choice.** Before a filter on an attribute, the marks group by it for one beat.
- **Marks always leave the same way.** A sequence has one exit motion, marked by one sound.
- **Long, thin marks have two axes.** Length runs along the mark's path, and width runs across it, orthogonal to the length and much smaller (at most an eighth of it). Width can encode data. Length is left to the layout, so marks can grow as a filter thins them out. Width scales with length, keeping its ratios, so each width level reads the same at every stage.
- **A mark's form is free.** It doesn't have to look like the object it stands for: a log line read left to right can be a vertical strand, a strand rising toward a vanishing point, or a darting diagonal snake. Width and edge style are measured across the path, so they read the same in every form.
- **Motion must not hide an edge encoding.** A bending or moving mark keeps its edge pattern fixed to its own path, and every mark bends in the same way, so the edge still reads as data.
- **Polish never touches an encoded channel** (§8.4.3). Squash and stretch act on length only, light effects never shift hue, and camera effects move the whole frame.
- **The thumbnail test.** Every stage's still must read at 640×360. If two values can't be told apart at that size, the encoding changes before any motion is rendered. The test also runs on the frames where polish peaks.

#### 8.2.5 Data: real first

Concepts use the project's real data wherever it can be produced, because a real payoff can be matched to real footage. Data adapters in `toolbox/marks/adapters/` each write rows plus a schema (`<name>.schema.yaml`, listing each field's type and number of distinct values):

| Adapter | Reads | Example projects |
| --- | --- | --- |
| `elasticsearch` | A query against a running stack | kibana-guide |
| `jsonl`, `csv` | Log files, exports, fixtures | Anything that writes logs |
| `sql` | A query against SQLite or PostgreSQL | Django or other database projects |
| `prometheus` | A PromQL range query | Metrics projects |
| `git` | Commits, files, and authors over time | Any repository |
| `procfs` | Processes and their states, sampled | Linux performance tools |
| `oci` | Image layers and their files, from `docker save` or a registry | Dockerfile and image tools |
| `synthetic` | The project's own vocabulary (field names and value sets from the inventory), with distributions the agent chooses | Projects with no data to export |

A synthetic flood can surround a real payoff: background rows drawn from the real value sets, while the survivors stay real. `recipe.md` records which rows were synthetic. A new adapter is a short TypeScript or Python module that the agent writes when a project needs one, and it then joins the library.

#### 8.2.6 The engine: MarkField

`toolbox/marks/` provides `MarkField`, a Remotion component built on three.js (§5.4). It renders any `kind: marks` concept from its spec.

- **Marks.** A single `InstancedMesh` holds every mark, so thousands of them are one draw call. Each mark is a ribbon. The vertex shader bends it along a path set per instance, and the fragment shader works in along-and-across coordinates, so width and edge style follow the path however it bends. Each mark has these parameters:
  - form: a straight strand at any angle, a strand in perspective toward a vanishing point, or a curve such as a darting snake; dots, blocks, rings, and chevrons are also available
  - width, across the path: this can encode data. Length, along the path, is set by the layout (§8.2.4).
  - edge style: smooth, wave, zigzag, rough, or dashed
  - fill: a flat colour, a gradient, or a glsl-studies bake (§5.5)
  - outline and glow

  It anti-aliases with `fwidth`, so edges stay sharp at 1440p.
- **Encoders.** TypeScript code turns the spec's `encode` block and the data schema into per-instance attributes. It enforces the budgets in §8.2.4 and stops with an error when a budget is exceeded.
- **Layouts.** Each layout is a pure function from the marks, the stage, and the frame to positions:
  - scatter, and stream (marks entering from an edge)
  - axis, placing marks by time or quantity
  - stack, which makes a histogram
  - lanes, grouping marks by category
  - grid, or table rows (for a match cut to a table in the product)
  - radial, packed cluster, tree or waterfall, and path along a spline
  - hold
- **Transitions.** Between stages, marks move with an eased blend or physically (below), staggered by an attribute or by a seed. The other transitions are:
  - exit: marks fall (under gravity, through the ground), fade, dissolve, or shatter
  - emit: new marks spawn from a source
  - merge: marks fly into a bar or a number
  - link: lines join marks that share an identity
  - morph: marks change shape family
- **Physics and polish** (§8.4). A mark's mass comes from its visible area, so a wide strand is heavier because it looks heavier. Layouts stand on the candidate's ground. Physical motion uses closed-form falls and springs, or a baked simulation for real collisions. MarkField writes its landings, exits, merges, and links to the event track, which drives the polish and the effects layer.
- **Overlays.** Captions in the project's language, the running counter, and minimal axis labels sit in a Remotion DOM layer above the canvas.
- **Camera.** Orthographic by default. A 3D execution uses a perspective camera, with depth of field and bloom from `postprocessing`.

Everything is a function of the frame number and the spec's seed. Previews, Remotion Studio scrubbing, and the 1440p final all render exactly the same thing. Physics keeps this true: it is closed-form, or baked once per spec and knobs (§8.4.4).

The lists of layouts and transitions are a starting set. When a concept needs a verb the library lacks, such as fork, overflow, or diff, the agent writes it as a new layout or transition, and it joins the library for the next project. The scope stays bounded to marks, layouts, transitions, and overlays: MarkField is not a charting library.

#### 8.2.7 When a concept isn't made of marks

Some ideas aren't a crowd of data:

- **A mechanism,** such as imagestoryctl's futuristic build machinery or Doom Perf's instrument rooms
- **A place,** as in the Data World archetype
- **A character,** as in the Character Short archetype

These are `kind: scene` concepts. Their spec lists the cast, the beats (in bars), the payoff, and the exit. The agent picks the engine with one rule:

| What the concept needs | Engine |
| --- | --- |
| Data-driven marks, in any style | MarkField (three.js in Remotion) |
| Marks with physical lighting, depth of field, or simulation | MarkField's 3D execution first, because it iterates faster; Blender geometry nodes if that isn't enough |
| Stylised abstract or geometric scenes | three.js in Remotion |
| Modelled sets, characters, real light | Blender |
| Many interacting bodies (vehicles, ragdolls, destruction) | Godot Movie Maker. Rapier in three.js covers smaller piles and shatters (§8.4.4). |
| The product's UI shown as objects (a digital twin) | three.js in Remotion by default (§8.4.7) |

#### 8.2.8 Illustrations: the same process on other projects

These pitches only illustrate the process. At seed time the agent would derive real ones from each project's own code and data.

| Project | Idea | Cast and encoding | Verbs | Payoff and exit |
| --- | --- | --- | --- | --- |
| doom-perf | "Saturation is work waiting, not work running." | Tasks as dots. Colour shows state (running, runnable, blocked), lane shows CPU core, size shows CPU time. | Tasks pour into eight core lanes, the overflow stacks into a queue, and a filter keeps only the blocked tasks. | The queue in the game's QUEUED/RUNNING room, through the `web-canvas-exact` capture |
| A Dockerfile or image tool (Layerviz, imagestoryctl) | "What you delete in a later layer still ships." | Files as blocks. Lane shows the layer, width shows bytes, colour shows the top-level directory, and an outline marks a whiteout. | Layers stack up, whiteouts hide files from view, then the view peels back and the hidden bytes are still there. | The tool's own report of the hidden bytes |
| A database migration tutorial (Django int→bigint) | "Integer keys have a ceiling." | Rows as strands. Horizontal position shows insert time, height shows the id value, and colour shows the table. | Ids climb toward a ceiling line. Inserts hit it and break, turning jagged and red. The migration raises the ceiling, and inserts flow again. | A terminal recording of the migration, made with VHS |

Each row follows the same steps: an inventory, an encoding within the budgets, verbs taken from the real workflow, and a real exit. None of them needs a new engine, only a spec, a data adapter, and perhaps one new transition.

### 8.3 Worked example: Kibana Guide's log-line filter sequence

You described this concept yourself, so Kibana Guide skips round 0. Your description, quoted in §8.2.3, became the spec there. This section is that concept worked out at full depth, which is what its concept card summarises.

#### 8.3.1 From inventory to concept

The inventory, read from kibana-guide:

| Part | What it contains |
| --- | --- |
| **Insight** | Investigating in Kibana means narrowing evidence until the cause is left. |
| **Objects** | Log lines: thousands per run, from five services |
| **Attributes** | `@timestamp` (time), `service.name` (category, 5 values), `http.response.status_code` (ordinal by class), `url.path` (category, a handful of values), `trace.id` (link) |
| **Verbs** | Set a time range, filter by a field, inspect a document |
| **Arc** | Many to few |
| **Footage hook** | Discover's histogram brush and field filters, which the coach and the learner both use |

The sequence opens the trailer and lasts 20–30 s. The trailer then intersperses Playwright recordings of the coach with stylised moments, and ends on the tagline and end card, for 60–90 s in all. Nothing is added to kibana-guide.

#### 8.3.2 Encoding

Every log line in kibana-guide carries these fields (see `microservice/service.py`'s `emit` and its request log). Each field gets one visual channel:

| Field, as kibana-guide logs it | Visual channel | Values | Legibility budget |
| --- | --- | --- | --- |
| `@timestamp` | Horizontal position | The run's time window, left to right | Continuous |
| `service.name` | Colour | The services in the export: `api-gateway`, `auth`, `catalog`, `orders`, `payments` | At most 6 hues. They must be colour-blind safe and also differ in lightness. |
| `http.response.status_code` | How jagged the strand's long edges are | 2xx smooth; 4xx a gentle wave; 5xx zigzags of rising amplitude and frequency (500, 502, 503) | At most 4 levels. The target code always gets its own level; other codes share levels by class. |
| `url.path` | Width: the thickness across the strand, orthogonal to its length | The paths in the export, such as `/api/orders`, `/api/catalog/search`, `/api/auth/token`, `/checkout` | At most 4 widths, each at least 1.6× the one before. Even the widest is at most an eighth of the strand's length. The target path always gets its own width. |

**Vertical position is the free channel.** Lines start scattered, and their vertical position becomes the histogram: within each time bucket the strands stack. The histogram is therefore made of the log lines themselves, not drawn beside them.

**Each log line is a long, thin strand** (decided, D11). Its length runs one way and its width runs across it, much smaller than the length. The width encodes the path, the long edges zigzag according to the status, and the strand is filled with its service's colour.

**Length encodes nothing.** The layout sets it, and it grows as the count falls. In the flood, strands are short enough to stack into histogram columns. By the final filters, a handful of strands might reach from 80% of the screen's height down to 10%. Their widths scale with their lengths, keeping the same ratios, so a width level reads the same at every stage.

**A strand needn't look like a log line as it is read, left to right.** It can be a vertical strand, a strand rising from the bottom of the frame toward a vanishing point on the horizon, or a darting diagonal snake. Round 1 tries all three (§8.3.6).

#### 8.3.3 Choreography

The sequence is written in bars, so it locks to the music. At 120 bpm a bar lasts 2 s.

| Bars | Stage | Picture | Optional caption |
| --- | --- | --- | --- |
| 0–2 | Flood | Thousands of short strands stream in from the right, as with `tail -f`, overlapping and jittered: noise | — |
| 2–4 | Order | Each strand slides to its timestamp and drops into its time bucket. The histogram forms, with a spike. | `@timestamp` |
| 4–6 | Time | A brush sweeps over the spike. Strands outside it fall away, and the window widens to fill the screen, as Discover's does. The survivors lengthen. | The time range |
| 6–8 | Service | Survivors sort into colour lanes for one beat. Every colour but one fades and falls. | `service.name : "payments"` |
| 8–10 | Status | Survivors line up by jaggedness. The smooth ones fall, and one level remains. | `and http.response.status_code : 503` |
| 10–12 | Path | Survivors, now long, sort by width, and one width remains. | `and url.path : "/checkout"` |
| 12–14 | Survivors | A handful of long strands, from about 80% of the screen's height to 10%, centred and held, with a slow push-in and a little bloom | The full query |
| 14 | Cut | On the downbeat, cut to the Discover recording of the same narrowing (§5.2), ending on the same rows | — |

The caption values are placeholders. The real ones come from the chosen run's answer (§8.3.4). The sequence follows §8.2.4's rules: each filter is preceded by a grouping beat, and eliminated lines always fall through the floor, marked by a filtered sweep on the bar line.

**Feel**, as V1-A plays it (the other candidates differ, §8.3.6):

- **Space.** The histogram's baseline is a floor, and everything happens on it.
- **Order.** Each strand drops into its time bucket under gravity and settles with a little overshoot. Landings are scheduled so that contacts fall on sixteenths, and each makes a tick panned to its timestamp, so the filling histogram is heard as a rising patter.
- **Filters.** The floor opens under the strands that don't match, and they fall through it. The patter thins with the counter, until each survivor's landing is a single tick.
- **Survivors.** The hold is the stillest moment of the sequence. Only the camera's push-in moves, so the cut to Discover lands on the downbeat as a hard stop.
- **The cut.** The Discover recording plays as recorded (§8.4.6). The strands do all the moving on their side of the cut.

#### 8.3.4 Data

The marks are real log lines from a kibana-guide run, exported by the `elasticsearch` adapter, so the survivors are the same rows the recording ends on.

1. **Choose a scenario whose answer narrows on all four fields.** One of the Discover log hunts, such as "Server errors after a release", is likely. The agent checks the packs' expected evidence in Phase 0.
2. **Run it with a fixed `scenario_key` and export its documents.** The export contains the run's `@timestamp`, `service.name`, `http.response.status_code`, `url.path`, and `trace.id`, written to `~/projects/trailers/projects/kibana-guide/data/loglines.json`. It reads from the running stack and writes nothing to the project.
3. **Sample 2,000–4,000 lines for the flood.** The sample keeps every line in the final subset and every line in the incident window.
4. **Pad if needed.** The real distribution may not read well: the spike might be too subtle, or too many lines might survive. The agent may then add background lines drawn from the run's own value sets, and records that in `recipe.md`. The survivors always stay real.

#### 8.3.5 Rendering

MarkField (§8.2.6) renders the sequence with these settings:

- strands with zigzag edges, in round 1's three forms (vertical, horizon, snakes)
- the `stream`, `stack`, `lanes`, and `hold` layouts
- the `fall` exit, through the floor, except V1-C, whose snakes dart off-screen
- KQL captions and the counter
- for V1-B, a perspective camera with depth of field
- each candidate's feel profile, with its event track and effects layer (§8.4)

Looks are layered on top: a dimmed glsl-studies backdrop (an `electronics` or `optics` study), plus `postprocessing` bloom and grain. 4,000 marks are one draw call. That should cost far less per frame than the shader studies measured in §3, even at 1440p, and Phase 0 measures it.

**This example is also where Phase 0 settles MarkField's engine.** It builds the Order and Time stages, with their physics and effects layer, in each engine below, at preview and final sizes. The result applies to every future `kind: marks` concept, not only this one.

| Engine | For | Against |
| --- | --- | --- |
| **three.js in Remotion** (default) | Shares the timeline and beat grid with the recordings and cards. Previews and finals use the same renderer. Closed-form physics and the event track run in the same frame function. Agents write it fluently. glsl-studies drops straight in. | — |
| Godot 4.7 (`MultiMeshInstance2D`, a canvas shader, Movie Maker mode) | A real scene editor, if you want to adjust things by hand. Exact offline frames. | A second project and timeline, whose output must be synced to the edit. Agents write GDScript and `.tscn` files less fluently. |
| Blender 5.2 (geometry nodes) | Real lighting and depth of field, for an extruded, physical look | Seconds per frame even in preview, so it's the slowest to iterate |
| Remotion 2D (SVG) | The simplest code | Too slow for thousands of jagged paths re-laid out every frame |

Godot or Blender replaces the default only if it looks clearly better for the same effort.

#### 8.3.6 Round 1

Round 1 varies how the concept is executed rather than picking archetypes. Each video candidate previews the whole sequence at 640×360, followed by one recording segment played as recorded (§8.4.6), so you see how the stylised and real footage sit together. Each candidate has its own feel profile, chosen to suit its form (§8.4.1), and its own effects layer.

**Video**, in four executions of the same concept:

| Candidate | Execution | Treatment |
| --- | --- | --- |
| `V1-A` | **Vertical strands** | Flat ink on near-black. Strands start short in the flood and grow until the survivors run from 80% of the screen's height to 10%. Colour-blind-safe hues and an orthographic camera. The Kibana query builds up in monospace in the lower left. Hard cut on the downbeat to the Discover recording. Feel: light, springy strands on a hard floor, in a small dry room, with crisp ticks. |
| `V1-B` | **Horizon** | Strands rise from the bottom edge, each at its timestamp, toward a vanishing point on the horizon. Perspective camera, with depth of field and bloom over a dimmed glsl-studies backdrop. The camera travels toward the horizon as the filters narrow. Feel: rooted and vast. Strands rise on slow springs and sway at their tips, depth and parallax give the travel its speed, and the sounds are low and long in a big reverb. |
| `V1-C` | **Snakes** | Each log line is a darting diagonal snake with a serrated edge. Their bodies undulate smoothly and in unison, so the serration still reads as status (§8.2.4). They settle into histogram columns, and dart off-screen when eliminated. Green-phosphor terminal look with scanlines, close to Doom Perf's in-game terminals. The query is typed as if at a prompt. Feel: muscle rather than gravity. Snakes dart with anticipation and follow-through and flee rather than fall, with dry, close, rattling sounds. |
| `V1-D` | **Mirror cuts** | V1-A's look and feel, but each filter step is followed by a 1–2 s cut to the Playwright recording of the same step in Kibana, then back to the strands. The recordings play as recorded, and the strands do all the moving on both sides of each cut. |

**Music**, in four sketches built from the two references' cards. Each follows the sequence's bar map (§8.3.3), so the stage changes land on bar lines:

| Candidate | Sketch |
| --- | --- |
| `M1-A` | **Riff-led.** An original two-bar figure with the riff reference's syncopation and tempo, on a distorted pulse and supersaw lead over filtered disco drums. |
| `M1-B` | **Vibe-led.** Four-on-the-floor in the vibe reference's tempo and mode, with a reedy accordion-coloured lead, side-chained pads, and an original melody. |
| `M1-C` | **Subtractive.** M1-B's groove, arranged to mirror the filtering. Each filter step removes a layer, leaving one figure alone over the survivors, and everything comes back on the cut to Kibana. |
| `M1-D` | **Wildcard.** A chiptune take, suited to V1-C's phosphor look. |

The tempos and keys come from the analysis, not from this plan. The sketches leave room in the mix for the video candidates' effects layers, which play with whichever sketch you pair (§8.4.4).

Subtractive arrangement is a general device. Any concept that runs from many to few can strip the music down in step with it.

#### 8.3.7 Beyond the opening

Once the mark language is settled, it could return briefly between recordings as transitions. For example, marks could regroup into an ES|QL result table, or link up into a trace waterfall. That's an option for round 2 or later, not part of the concept you've fixed. These would be partial digital twins (§8.4.7), so they take polish; the recordings around them still play as recorded.

### 8.4 Feel: physical space and polish

Every stylised element of every trailer has a physical space and polish: concept sequences, scenes, cards, titles, type, transitions, and the end card. They give the trailer aesthetic depth, and they give each candidate knobs to turn while you craft it (§8.4.5). The ideas come from Steve Swink's *Game Feel* (§19).

Recordings of the real product are the exception: they play as recorded (§8.4.6). The product's UI takes space and polish only as a digital twin (§8.4.7).

#### 8.4.1 What carries over from *Game Feel*

Swink defines game feel as real-time control of virtual objects in a simulated space, with interactions emphasised by polish. A trailer's viewer controls nothing, so a trailer can't have game feel in his strict sense. Three of his ideas carry over:

| Idea | In *Game Feel* | In a trailer |
| --- | --- | --- |
| **Simulated space**, and the context around it | Objects have mass, momentum, and friction. Motion means something only against its surroundings: speed against what passes, height against a ledge. | Every stylised shot happens somewhere, with a ground, depth, light, and a sense of scale. Marks, cards, and type have weight. |
| **Polish** | Effects that sell an interaction's physicality without changing the simulation underneath. They work because they agree with each other. | Motion, light, camera, and sound effects at each physical event. They never change what the data or the product says. |
| **Metaphor** | What an object looks like sets expectations for how it moves | A mark's form chooses its physics: threads sway, rooted strands grow, snakes dart |

Control still appears in two places:

- **On screen.** Recordings show real control: the coach's cursor, the histogram brush, a walk through Doom Perf.
- **In the studio.** Tuning, which is how game designers find feel, is the agent's job. It turns the knobs from your description of the feel (§8.4.5).

Doom Perf's trailer already used one of these ideas. Its music drops out under every card, so each card lands like a freeze in the trailer's rhythm.

#### 8.4.2 Physical space

Each candidate defines one space, and every stylised shot in its trailer shares it: the same ground, light direction, gravity, and medium. Cards, titles, and concept sequences then feel like one place that the trailer keeps returning to between recordings.

Space works at three scales:

| Scale | What it means in a trailer | Knobs (§8.4.5) |
| --- | --- | --- |
| **The whole trailer** | Where we are, and that it is the same place each time we return: a landmark that persists, such as a horizon, a floor line, or a light source; screen direction kept across cuts | Ground, landmark, light direction |
| **Between events** | The spacing of objects and events against the camera's speed and the bar grid. Speed reads from things passing at different depths. | Depth, lens and parallax, fog, scale reference |
| **Contact** | The moment things touch: a strand lands on the floor, the brush cuts through strands, a card hits its mark | Gravity, mass, bounce, the impact set (§8.4.3) |

**Space is heard as well as seen.** Each sound in the effects layer (§8.4.4) is panned to its source's horizontal position. The room follows the space: a dry, close room for flat ink on black, a long reverb for a horizon. Walzer's `.pan()` and `.room()` cover both.

**Physics follows what is visible.** A mark's mass and material come from its size and look, never from a field the viewer can't see. A wide strand is heavier than a thin one because it looks heavier. Gravity makes every mark fall at the same rate, so mass shows only in how a mark lands and settles, and in the weight of its sound.

#### 8.4.3 Polish

Polish is what happens at each physical event:

| Kind | Effects |
| --- | --- |
| Motion | Anticipation, overshoot and settle, follow-through, squash and stretch along a mark's length, trails |
| Impact | Camera punch, shake, hit-stop (a freeze of a few frames), debris, dust |
| Light | Flash, bloom pulse, glint |
| Sound | Landings, impacts, whooshes, sweeps, and cascades whose density follows the count |

Hit-stop and screenshake come from later game-feel practice (the "juice" talks in §19) rather than from Swink, but they fit his definition of polish.

The rules:

1. **Polish never changes what the data or the product says.** This is Swink's "without changing the simulation". Polish touches only free channels: length, settling, light, camera, and sound. It never touches an encoded channel (§8.2.4). Squash and stretch act on length only, light effects never shift hue, and camera effects move the whole frame, so every encoded relationship holds.
2. **The cues for one event agree.** Motion, sound, light, and camera tell the same story about mass and material, at the same frame. A heavy landing settles slowly, sounds low, and punches hard. A light one is quick, high, and small.
3. **Motion and sound share an envelope.** Swink describes motion with an attack, decay, sustain, and release envelope, which is also how Walzer shapes a note (`.adsr()`). An event's motion and its sound get the same shape: a slam has a fast attack and a short decay in both.
4. **Each kind of event has one signature:** one motion, one sound, and at most one light or camera effect. This generalises §8.2.4's single exit.
5. **Intensity is one knob, and legibility caps it.** The frames where polish peaks must still pass the thumbnail test (§8.2.4).

#### 8.4.4 The event track and the effects layer

One list of events per candidate drives its polish, so every cue for an event comes from the same record. It is `events.json`, written at render time:

```json
{ "frame": 412, "kind": "land", "source": "markfield", "x": 0.31, "y": 0.92, "mass": 2.4, "count": 37 }
```

- **Writers.** MarkField writes landings, exits, merges, and links. `Stage`, the cards, and the titles write their entrances and impacts. The edit writes the cuts into and out of stylised shots.
- **Readers.** `Polish` plays the motion, impact, and light effects. The camera rig answers punches. The effects mixer places the sounds.
- **Contacts land on the beat.** The beat grid says when a contact happens, and the motion is solved backwards from it. A strand dropped from rest at height h under gravity g lands √(2h/g) later, so it starts that long before its beat. Springs are timed with Remotion's `measureSpring()`. A cascade spreads its contacts across sixteenths, so it is heard as a rhythm.
- **Recordings add nothing to the track.** Their action logs (§5.2) only help choose spans (§8.4.6).

**Physical motion stays a function of the frame,** because Remotion renders frames in any order and in parallel. Most motion is closed-form: ballistic falls, and Remotion's `spring()`, which takes mass, stiffness, and damping. A shot that needs real collisions, such as a pile, tumbling cards, or a shatter, is simulated once with Rapier's deterministic build and baked to a per-frame file keyed by the spec and its knobs. Scrubbing, `--scale` previews, and the 1440p final all read the same bake.

**The effects layer belongs to the video candidate.** Walzer designs a small kit of one-shot sounds for each candidate, rendered in its room (§5.7). A TypeScript mixer places them sample-exactly at the event times, panned by position and scaled by mass, and writes `sfx.wav`. The board plays it with whichever music sketch you pair, because weight can't be judged without its sound. The music sketches leave room for it in the mix.

#### 8.4.5 The knobs

Each candidate has a feel profile. The agent writes it into the spec, and it varies per candidate, like the mark design and the camera:

| Group | Knobs |
| --- | --- |
| Space | Ground (none, floor, or horizon), landmark, depth (flat, shallow, or deep), lens, fog, light direction, medium (air, water, or vacuum, which sets drag), room |
| Physics | Gravity, mass scale, stiffness, damping, bounce, drag |
| Polish | Intensity (one master knob), anticipation, overshoot, squash and stretch, trails, the impact set, effects level |

Each archetype carries a default profile (§8.1), and `seed.yaml`'s `feel:` sets the starting intensity (§9.1). `branch` mode can vary feel alone (§4.3).

**The agent turns the knobs; you describe the feel.** You never need to tune anything by hand. Say how a candidate feels, in chat or in a board note, and the agent changes the knobs and renders again. Common words for feel map onto the knobs, so "too floaty" has a precise meaning:

| You say | The agent turns |
| --- | --- |
| floaty | Gravity up; landings settle faster |
| heavy, sluggish | Mass down; shorter anticipation |
| stiff, robotic | Damping down, for more overshoot; more follow-through |
| mushy, soft | Stiffness up; sharper attacks; stronger impacts |
| twitchy, nervous | Damping up; less shake |
| busy, noisy | Intensity down; fewer effects at once |
| flat, lifeless | Depth, parallax, and light up; intensity up |

**To choose between feels without describing them,** ask for a `branch` round on feel: four versions of one candidate that differ only in feel, side by side on the board (§4.3).

**Hand-tuning exists because the tooling provides it, and you can skip it.** Each composition declares its feel profile as a Zod schema, and Remotion Studio, already part of the toolbox (§5.3), shows that as editable controls. Nothing in the loop depends on it. The agent copies any value you settle on there into the spec, so you still never edit YAML (D15).

#### 8.4.6 Recordings stay as recorded

Recordings of a UI or CLI, from every capture adapter (§5.2), play in the trailer as they were recorded. They carry the trailer's truth, so physical space and polish happen around them, never on them.

| Allowed: selection and conform | Not allowed |
| --- | --- |
| Choosing a span, including choosing it so the recording's own actions land on beats (§10.1) | Speed ramps, slow motion, freeze frames, reversing |
| A fixed crop, held for the whole shot | Push-ins, pans, shake, or any other added motion |
| Conforming to 60 fps by repeating frames, never by interpolating | Filters and looks: CRT, grain, pixelation, a colour grade |
| Scaling to 1440p (§10.4) | Anything else drawn over the picture: cursor highlights, click ripples, HUD frames, callouts, labels |
| Hard cuts in and out, on the beat | Sound effects synced to its actions |
| The music playing under it | Mapping it onto a 3D surface or into the trailer's space; dissolves and wipes that blend it |
| A dialogue caption (below) | |

Choices made at capture time are part of the recording: the window size, the VHS theme and typing speed, and the scenario played.

**Dialogue captions are the one thing drawn over a recording.** They carry story, not polish. An example is an off-screen character's line as they make a shocking discovery in the recording: "…it was payments the whole time." The line belongs to a character from the treatment, such as the on-call engineer of a Character Short or the detective of an Incident Noir. The caption:

- is set plainly as a subtitle, in the lower title-safe area, without polish
- appears and leaves on a cut or a beat
- never points at or annotates the UI; that is a callout
- says nothing about the product that `facts.md` doesn't approve (§5.12)

**The stylised side of each cut does the work.** A concept sequence can settle into a frame that matches the recording it cuts to. A whoosh or a hit belongs to the stylised shot's entrance or exit. The recording just starts or stops.

`CaptureClip` (§5.3) enforces this: it takes a span, an optional fixed crop, and an optional dialogue caption, and nothing else. QA compares every recording span in the master with its source (§10.5).

#### 8.4.7 Digital twins

A digital twin is the product's UI or CLI rebuilt as objects in an engine rather than recorded: three.js in Remotion by default, or Godot or Blender. Giving the UI physical space and polish is the main reason to build one, so a twin takes the whole feel layer. Panels have depth and weight, rows drop into place, and a filter clicks in with a punch.

A twin is a treatment's choice, made when the treatment trends towards showing the UI as objects. Recordings stay the default. Examples:

- Cold Open pushing through UI detail, or the monitor in a Character Short (§8.1)
- Kibana Guide's survivors settling into table rows for the match cut (§8.2.3), and §8.3.7's ES|QL table and trace waterfall: partial twins made of marks

The rules:

- **It is built from the real product.** For a web UI, a Playwright snapshot of the real page at a chosen moment records each element's box, text, and computed style, plus a 2× screenshot of each element. The engine rebuilds the elements as layered planes. A CLI twin is built from the real command's output, as a grid of glyphs.
- **It shows real states only:** the content and states the product's snapshots and exports show, and what `facts.md` approves. Polish adds physicality, never features.
- **It reads as a representation.** A twin lives in the trailer's space, with depth, light, and material, so it can't be mistaken for a recording.

The twin lane is built the first time a treatment calls for one (Phase 4).

## 9. Workspace Layout and File Contracts

Everything made for a trailer lives under `~/projects/trailers/`:

- **The studio** is the root of that directory: the toolbox, the `studio` CLI, the skills, and the rules. It is one repository and serves every trailer.
- **Each trailer project** gets one directory in the root's `projects/` folder, named for its slug, such as `~/projects/trailers/projects/kibana-guide/`. Everything needed to make that trailer goes there: the seed, facts, concepts, data exports, capture scripts, recordings, rounds, and the final. The studio's repository ignores `projects/`, so trailer projects are never committed with the studio.
- **The trailed project's source** stays in its own directory, such as `~/projects/kibana-guide`. Adapters and capture scripts read it and use its running services through their public APIs. Nothing is written there.
- **Nothing else.** Scratch files may sit in a temporary directory while a step runs. Anything a trailer keeps goes in its directory.

Run `studio` and start agent sessions from the studio root.

```text
~/projects/trailers/            # the studio root and repository
  AGENTS.md  CLAUDE.md          # rules (§5.12), lane index
  .claude/skills/               # trailer-seed, trailer-round, trailer-final, trailer-publish, trailer-lane-*
  toolbox/
    cli/                        # studio CLI (TypeScript)
    render/                     # Remotion project: shared components, profiles
    capture/                    # web-dom, web-canvas-exact (doom-deck-v4 port), terminal, stills
    shaders/                    # glsl-studies catalog, ShaderPlane, bake, tiling
    blender/                    # run.py, profiles, CC0 asset importers, glTF export
    music/                      # Walzer wrapper: render, stems, sections, length check
    audio/                      # uv project (3.14): analyze, transcribe, CLAP, similarity
    qa/                         # ffprobe/ffmpeg checks, contact sheets, fingerprints
    board/                      # Vite review board
    marks/                      # MarkField: shader, encoders, layouts, transitions, overlays (§8.2.6)
      adapters/                 # data adapters: elasticsearch, jsonl, csv, sql, prometheus, git, procfs, oci, synthetic (§8.2.5)
    treatments/                 # archetype library, with feel profiles (§8.1)
    feel/                       # Stage, physics helpers, Rapier bakes, event track, Polish, effects mixer (§8.4)
    twin/                       # digital-twin snapshots and rebuilds, built on first use (§8.4.7)
    remote/                     # Dockerfile + sync scripts for the render box (§12)
  projects/                     # trailer projects; the studio's .gitignore excludes this folder
    <slug>/                     # one trailer project, e.g. projects/kibana-guide/
      seed.yaml  facts.md  concepts.md  journal.md  credits.json  locked.yaml
      concepts/<name>.prose.md  # your description, verbatim (§8.2.3)
      concepts/<name>.yaml      # the spec the agent writes from it; the renderer's input
      concepts/<name>.md        # the concept card you review: plain language, assumptions, stills
                                # round 0 pitches live in rounds/00/
      capture/                  # studio-owned capture scripts for this trailer (lab.ts: the project's running lab)
      refs/<id>/                # clip, analysis.json, card.png
      captures/                 # raw footage and its action logs, *.events.json (§5.2)
      data/                     # adapter exports and schemas, e.g. loglines.json + loglines.schema.yaml (§8.2.5)
      rounds/NN/
        brief.md  feedback.json
        V*/  treatment.md  recipe.md  src/  stills/  events.json  sfx.wav  preview.mp4  contact.jpg
        M*/  song.music.js  recipe.md  sketch.wav  waveform.png  similarity.json
      final/                    # edit.md, shots/, stems/, master.wav, trailer.mp4, thumbnail.png, youtube.json
```

The studio's own files are committed. Trailer projects, sources and media alike, are kept out of its repository.

### 9.1 `seed.yaml`

```yaml
project: ~/projects/kibana-guide
title: Kibana Guide
pitch: Practise production-style Kibana investigations with a coach that drives or guides you.
cta:
  text: Try it free on iximiuz Labs
  url: https://labs.iximiuz.com/playgrounds/kibana-guide-4b932cb4
length: 60-90s
must_show: [coach demonstration, ES|QL, trace waterfall, debrief]
avoid: [Kibana Quest]          # not public yet
candidates: { video: 4, music: 4 }
stills_checkpoint: true
feel: medium                   # starting polish intensity: subtle, medium, or strong (§8.4.5)
lanes: [capture, remotion, three, glsl, blender]   # godot, stable-audio, magenta-rt are opt-in
concept:                       # omit to be asked at seeding (§4.1); `none` skips concepts (D14)
  prose: concepts/log-line-filter.prose.md   # your words, kept verbatim
  spec: concepts/log-line-filter.yaml        # written by the agent from the prose (§8.2.3)
  placement: opening, then recordings interspersed with stylised moments
references:                    # url: or file:, either works
  - { id: flower-riff, url: "https://youtu.be/uXejJcLyM28", span: "0:00-0:20", role: riff, weight: 0.6 }
  - { id: stereo-love, url: "https://youtu.be/tK1DubYrR9I", role: vibe, weight: 0.4 }
```

### 9.2 `feedback.json`

```json
{
  "round": 2,
  "mode_next": "refine",
  "verdicts": {
    "V2-B": { "verdict": "pursue", "keep": ["palette", "type", "feel"], "note": "slower first 3 s; the landings are a bit floaty" },
    "V2-C": { "verdict": "more-like", "keep": ["camera"], "note": "" },
    "M2-A": { "verdict": "pursue", "keep": ["music"], "note": "riff arrives too late" }
  },
  "general": "less neon; the coach panel should be readable",
  "pairings_liked": [["V2-B", "M2-A"]]
}
```

## 10. Final Production

### 10.1 The edit on the beat grid

After the lock, the agent writes `final/edit.md`. It is a shot list with timings in **bars**, built from the locked music's tempo and sections. Seconds are derived from bars, not chosen separately. For the Imaginary Reviews shape:

| Bars | Section | Picture |
| --- | --- | --- |
| 0–4 | Intro | Cold open, first footage |
| 4–12 | Build | Footage runs, cuts on the beat |
| 12–13 | Break | Quote card 1 lands on the downbeat (the music drops out) |
| 13–21 | Groove | Footage |
| … | … | Cards 2–4 at breaks |
| last 8 | Outro | Tagline over a sting, then the end card, then the tail |

The song is then extended to the full arrangement. It uses `loop: false`, its bar count matches the edit, and `sections` line up with the cards. Remotion reads `sections` through `BeatGrid`, so moving a card means moving one bar number.

The grid places two more things:

- **Recording spans** are chosen from their action logs (§5.2), so that their actions land on beats. That is selection: the recordings are untouched (§8.4.6).
- **Physical events** in stylised shots are solved backwards from the beats their contacts must land on (§8.4.4).

### 10.2 Final renders

| Source | Final render |
| --- | --- |
| Captures | Re-recorded at final quality with the same scenario keys or routes: 1920×1080, 60 fps for canvas, 30 fps for DOM conformed by repeating frames. Played as recorded (§8.4.6). |
| Physics bakes and the effects layer | Bakes are reused from the round, keyed by spec and knobs. The effects layer is rendered again from the final event track (§8.4.4). |
| Remotion, three.js, glsl | 2560×1440 at 60 fps. Heavy glsl studies render at 1080p (tiled if needed) and are upscaled inside the composition (§10.4). |
| Blender | EEVEE `final` locally (overnight if needed), or Cycles on the remote box |
| Intermediates | H.264 CRF 12 `veryfast` (visually lossless, about 0.3 GB/min) rather than FFV1 (1.5–3 GB/min). FFV1 only when more than 40 GB is free. |

### 10.3 Mix and master

1. Render the Walzer stems, plus the effects layer from the final event track (§8.4.4) and the project's own sounds. Whooshes and hits belong to the stylised side of each cut; nothing is synced to actions inside a recording.
2. Mix with ffmpeg `amix`, using gains from `edit.md`.
3. Master with two-pass `loudnorm` to **−14 LUFS integrated, −1 dBTP**. YouTube turns louder uploads down to about −14; this is widely measured but not documented.

### 10.4 Delivery spec

| Item | Spec |
| --- | --- |
| Master and upload file | **2560×1440 at 60 fps**, always (decided). H.264 High, CRF 16 (about 24–40 Mbit/s), yuv420p, BT.709 tags, closed GOP, `+faststart`. YouTube is widely observed to give 1440p uploads its higher-quality codec ladder, which also helps 1080p viewers; this is not documented. |
| How 1440p is reached | Remotion renders the composition at 2560×1440. Sources that are cheap at full size render natively at 1440p: MarkField concept sequences, titles, cards, three.js scenes, and light shaders. Sources made at 1080p are upscaled inside the composition: captures, Blender shots, and heavy glsl studies. They use Lanczos, or nearest-neighbour for pixel art such as Doom Perf. Fixed crops of UI detail use the 2× stills (§5.2), so text stays sharp. |
| Audio | AAC-LC 48 kHz stereo, 384 kbit/s |
| Thumbnail | 1280×720 PNG from a chosen frame, plus title type |

### 10.5 Automated QA

`studio qa` must pass before packaging:

- **Duration** within ±0.1 s of `edit.md`. Frame rate, resolution, pixel format, and colour tags as specified.
- **Audio and video lengths** equal to within one frame.
- **Loudness:** −14 ± 0.5 LUFS integrated; true peak ≤ −1 dBTP.
- **No unplanned black spans over 0.5 s, freezes over 1 s, or silences.** Planned ones are listed in `edit.md`.
- **References:** the quarantine log is clean, the melody check is under its threshold, and no fingerprint matches (§7.3).
- **Feel:** every event in the final event track that has a sound has its onset within one frame, and the polish budget holds (§8.4.3).
- **Recordings:** the composition places recordings only through `CaptureClip`, and every recording span in the master matches its source frames (SSIM above a threshold set in Phase 0, measured after the conform and scaling, outside any dialogue caption's box).
- **Text:** on-screen copy matches `facts.md`, the call-to-action URL returns HTTP 200, and all text is inside the 90% title-safe area.
- **Review images:** the contact sheet, waveform, and spectrogram are written to `final/` for you and the agent. They are the same images used to measure the Doom Perf trailer in §2.

## 11. Publishing to YouTube

**The default is a manual upload in YouTube Studio**, and the agent prepares everything:

- `trailer.mp4` and `thumbnail.png`
- `youtube.json`, with the title, the description, chapters, tags, and the category
- a credits block generated from `credits.json`. It covers glsl-studies (MIT) and its adapted-snippet credits, Walzer's sample licences, CC0 packs (credited anyway), Freedoom when used, and any AI lane used.
- a checklist

Upload as **private**. Wait for Studio's copyright check, review on YouTube itself, then schedule or publish.

**Uploading through the API is possible but has a catch.** Videos uploaded through `videos.insert` from an unverified API project are locked as private, according to Google's documentation. Third-party reports say the lock cannot be appealed. Automating uploads therefore means passing YouTube's API audit first (decision D6). It is a Phase 4 item at the earliest.

If a treatment uses realistic AI-generated footage (the Wan lane), tick YouTube's altered-or-synthetic content disclosure. Stylised, code-rendered work does not need it.

## 12. The Remote Render Box

The remote box is for jobs this laptop can't do well:

- Cycles path-traced Blender finals
- ACE-Step 1.5 or Magenta RealTime 3 on a GPU
- Wan 2.2 b-roll
- heavy glsl studies at 1440p without tiling

It is not needed for a Doom Perf-style trailer: captures, cards, Walzer, and 1080p shader shots all fit locally (§3).

- **One image.** `toolbox/remote/Dockerfile` contains the same pinned toolbox: Node 26, Playwright's Chromium, ffmpeg 7.1, Blender 5.2, and uv with the Python projects. It sits on an NVIDIA CUDA base with drivers for OptiX and EGL.
- **One job at a time.** `studio remote run <slug> <job>`:
  1. rsyncs only the job's sources and assets up
  2. runs the job
  3. rsyncs the results back
  4. tells you to stop the machine

  Reference clips go up only for an AI lane that conditions on them, and the command says so before it syncs.
- **Any hourly GPU host works.** The plan does not pick a provider. A single 24 GB-class GPU covers Cycles, ACE-Step, and Wan 2.2's image-to-video configurations.
- **Known friction:**
  - Headless EEVEE needs an EGL-capable driver.
  - Headless Chrome WebGL on NVIDIA needs `--use-angle=vulkan`.

  Phase 4 proves both. Until then, keep WebGL renders local and send only Cycles to the remote box.

## 13. Versions

These are the newest LTS lines where they exist, otherwise the latest stable release, checked on 11 December 2026.

| Dependency | Version | Notes |
| --- | --- | --- |
| Node.js | 26.15.0 (LTS since 2026-10-28) | Through fnm. The machine also has 22 and 24. |
| TypeScript | 7.0.2 | Type-checking only (`tsc --noEmit`); Node strips the types to run them |
| Playwright | 1.66.0 | Uses its bundled Chromium (Chrome 159 also works with `channel: "chrome"`) |
| Remotion | 4.0.549 | `remotion`, `@remotion/cli`, `@remotion/three`, at the same version. React at the version Remotion 4.0.549 requires. Free licence, confirmed by you. |
| @remotion/zod-types, zod | 4.0.549, 4.6.7 | Each composition's feel profile as a schema, which Remotion Studio shows as controls (§8.4.5). zod is the version Remotion 4.0.549 builds against. |
| three | 0.187.0 (r187) | With `@types/three` 0.187.0 |
| @react-three/fiber | 9.8.2 | |
| postprocessing | 6.39.6 | Zlib licence |
| Rapier | `@dimforge/rapier3d-deterministic-compat` and `@dimforge/rapier2d-deterministic-compat` 0.21.0 | Apache-2.0. Deterministic WASM builds with the binary inlined, for bundling. Used only for baked collisions (§8.4.4). |
| Vite | 8.4.2 | Review board |
| Walzer | Checkout at `45fb9de` (walzerjs 0.2.0) | Pinned, because the notation may change. `npm run native:build` for stems. |
| VHS | 2.0.0 | Terminal capture |
| Blender | **5.2.5 LTS** (supported to 2028-07-14) | blender.org tarball. 5.3.1 is newer but not LTS. Replaces apt's 3.0.1. |
| Godot | 4.7.2 | Optional lane. Godot 4 has no LTS; 4.7.0 is installed. |
| ffmpeg | **7.1.6** (the line endoflife.date marks LTS) | BtbN static GPL build. 9.1.0 is newest. Replaces apt's 4.4.2. |
| Python | **3.14.11** for `toolbox/audio` | Exception: 3.15.3 is newest, but librosa 1.0.1 and transformers 5.27.1 declare support only to 3.14 |
| uv | 0.13.5 (installed) | `uv sync --frozen` everywhere |
| torch / torchaudio | 2.15.0 / 2.11.1, CPU wheels | |
| librosa | 1.0.1 | |
| demucs | 4.1.0 | MIT. Maintained again since July 2026. |
| transformers | 5.27.1 | CLAP (`laion/larger_clap_music`; fact A2) |
| basic-pitch | 0.4.0, in its own Python **3.11** uv project | Exception: its classifiers stop at 3.11. Dropped if librosa `pyin` on the Demucs stem is good enough (Phase 0). |
| Chromaprint (`fpcalc`) | From apt `libchromaprint-tools` | LGPL-2.1, used as a separate tool |
| yt-dlp | 2026.12.6 | URL references (§7.1). Installed as a uv tool and updated before each fetch, because sites change faster than its releases. |
| Stable Audio Open Small | Hugging Face weights, through stable-audio-tools 0.0.20 on Python **3.10** | Optional. Exception: stable-audio-tools requires Python < 3.11. |
| Magenta RealTime 3 | 3.0.0 (Apache-2.0 code) | Optional. Remote or Apple Silicon; mrt.cpp only once it has a licence. |
| kokoro | 0.9.4 (installed) | Optional voice-over. Requires Python < 3.13, so it gets its own uv project. |

## 14. Phases and Exit Gates

### Phase 0: the toolbox works on this laptop

- **Install the pinned versions:** Blender 5.2.5, ffmpeg 7.1.6, Node 26, the uv projects. Free disk first (§15).
- **One spike per core lane.** Each spike makes a 10 s 640×360 preview and a 3 s 2560×1440 60 fps final from the same source. Record the times in this plan's §3. The lanes:
  - kibana-guide `web-dom`, including the scripted narrowing in Discover (§5.2)
  - doom-perf `web-canvas-exact`, ported from doom-deck-v4
  - VHS
  - a Remotion card
  - a three.js scene
  - three glsl studies, including a tiled render of `urban/01`
  - a Blender EEVEE shot with a Quaternius character
- **MarkField's engine, decided on the Kibana Guide example (§8.3):**
  - export `loglines.json` from a real run with a first `elasticsearch` adapter, and choose the scenario whose answer narrows on all four fields
  - check the legibility budget with stills at 640×360, in all three strand forms; the snakes are the riskiest, since motion can hide their serration
  - build the Order and Time stages in three.js inside Remotion, and in Godot 4.7, then compare the look, the effort, and the cost per frame at 1440p
  - measure how many marks fit in a frame budget at 1440p (target: 20,000 under 100 ms)
- **Feel, on the same two stages (§8.4):**
  - the floor, closed-form landings scheduled onto beats, and the trapdoor exit
  - the event track, and an effects layer from Walzer one-shots placed by the mixer, with every landing's onset within one frame
  - one pile baked with Rapier, rendering identically when scrubbed, at `--scale`, and at 1440p
  - the feel profile declared as a Zod schema, so Remotion Studio shows the knobs (optional for you; nothing depends on it)
  - the thumbnail test on peak-polish frames
- **Walzer:**
  - render from outside its repository
  - stems by splitting the score
  - a `sections` export
  - `loop: false` at an exact length
  - a one-shot rendered with its room tail, for the effects kit
  - confirm the General MIDI names for accordion and overdriven guitar
- **References:**
  - analyse your two clips
  - time Demucs and CLAP
  - decide between basic-pitch and `pyin`
  - set the melody-check threshold using deliberate near-copies as positives
- **Optional lanes:** time Stable Audio Open Small on CPU and test its init-clip support. Check mrt.cpp's licence again.

**Exit:** every core lane makes a preview within budget (§4.5), and the measurements are written down.

### Phase 1: seed and video rounds (kibana-guide)

Build:
- `studio seed`
- the capture plan
- the archetype library
- the shared Remotion components: `QuoteCard`, `Tagline`, `EndCard`, `CaptureClip` (as recorded), `ShaderPlane`, `ThreeScene`, `Stage`, `Polish`, `Label`
- the rest of the feel layer (§8.4): the physics helpers, the event track, the effects mixer, feel profiles for the archetypes and for V1-A to V1-D, and the feel-word vocabulary in the round skill
- action logs from every capture adapter
- the concept process (§8.2):
  - the inventory in `trailer-seed`
  - round 0 pitches in `trailer-round concept`
  - the concept spec format and its validator
  - `studio data export` with the `elasticsearch`, `jsonl`, `csv`, `git`, and `synthetic` adapters
  - `studio concept still`
- **MarkField** (§8.2.6):
  - the mark shader with its shape families and edge styles
  - encoders that enforce the §8.2.4 budgets
  - the starting layouts and transitions
  - overlays (captions and counter)
  - orthographic and 3D executions
- Kibana Guide's spec (§8.3), as MarkField's first user
- the `trailer-seed` skill and the `trailer-round video` skill
- the board, with verdicts and history
- the self-checks

**Exit:**
- From `/trailer-seed` to a board with four motion previews in ≤ 45 minutes of wall time, excluding project start-up. The previews are the four executions in §8.3.6, each with the whole log-line sequence and one recording segment.
- No broken candidate reaches the board.
- Each V1 candidate has its own feel profile, visible and audible in its preview, and every recording passes the as-recorded check.
- Feel described in words ("too floaty") visibly changes the next round, with no hand-tuning.
- Round 2 visibly follows round 1's feedback.
- **The generality check.** A second, unrelated project goes through seed and round 0 with no concept supplied. Doom Perf is the natural choice, since its capture path already exists.
  - At least one of the agent's pitches should be one you'd consider using.
  - Rendering that pitch's storyboard should need only a spec, a data adapter, and at most one new layout or transition, with no change to MarkField's core.

### Phase 2: references and audio rounds

Build:
- `studio ref add` and `studio ref analyze`, with the reference cards
- the `trailer-round audio` skill
- loudness matching
- the quarantine, melody check, and fingerprint check
- board pairing

**Exit:**
- From adding two references to four sketches in ≤ 20 minutes.
- Every sketch passes the originality gates.
- Any video plays with any sketch on the board.

### Phase 3: lock, final, package

Build:
- `studio lock`
- `edit.md` on the beat grid
- full arrangement and stems
- final renders
- the master
- `studio qa`
- `studio package` and the `trailer-publish` checklist

**Acceptance:** a 60–90 s kibana-guide trailer that you judge to be at the Doom Perf bar, made in about one working day of your attention. It opens on the log-line sequence, intersperses the Playwright recordings, and is uploaded at 1440p60.

**Optional calibration:** remake the Doom Perf trailer through the studio from its routes. Its ground truth is in §2.

### Phase 4: extensions

- the remote box (Cycles first, then ACE-Step, Magenta RealTime 3, Wan 2.2)
- the Godot lane, if it didn't win MarkField's engine comparison (§8.3.5)
- the digital-twin lane (§8.4.7), the first time a treatment calls for one
- a vertical 9:16 Shorts cut generated from the same edit
- voice-over
- the API upload path, if D6 says so

## 15. Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| **Disk: 21 GB free** | Model weights alone are about 3–5 GB: CLAP, Demucs, torch, and Blender, plus optional audio models. Final intermediates take several GB. Phase 0 starts by freeing space. Previews are small H.264, intermediates are CRF 12 rather than FFV1, `studio clean` removes old rounds' media but keeps sources, and final renders refuse to start below 10 GB free. |
| Integrated GPU: slow first compiles and lost contexts at 1080p | Compile cache, one warm browser per round, 2×2 tiling, or a remote render for the worst studies |
| RAM: the Kibana stack (≈ 3 GB), Chrome, Blender, and torch together | The render queue runs one heavy job at a time. Capture runs before analysis and Blender. |
| The agent can't watch or listen | Self-checks catch breakage (§4.6); the board makes your judgement fast; sketches are loudness-matched |
| Content ID claims from the references | The quarantine, melody check, fingerprint, and YouTube's own check (§7.3) |
| Remotion hits a rendering limit | Revideo, or the Playwright `seek(t)` stepper doom-deck-v4 already proves |
| Polish hides the data | Polish touches only free channels (§8.4.3). MarkField compares encoded attributes with polish on and off, and the thumbnail test runs on peak-polish frames. |
| Polish feels generic or overdone | One signature per event kind, cues that agree, a feel profile chosen to suit each candidate's form, and one intensity knob the agent turns down when you say it's too busy |
| Recordings drift from as recorded | `CaptureClip` takes no effect props, only an optional dialogue caption, and QA compares every recording span with its source (§10.5) |
| A digital twin misrepresents the product | Built from real snapshots; shows only real states and approved facts; reads as a representation (§8.4.7) |
| Physics breaks frame-exact rendering | Closed-form motion, or a bake read by frame (§8.4.4) |
| Concept marks don't read at a glance | §8.2.4's budgets, enforced by MarkField's encoders; the thumbnail test before motion; the grouping beat before each filter; four executions in round 1 |
| Concept pitches come out generic ("particles that form the logo") | The inventory forces real objects, attributes, and verbs from the project's code (§8.2.2). The strong-pitch rules require a real workflow and a real exit. Your own concept always wins, as with Kibana Guide. |
| MarkField grows into a charting library | Its scope is fixed to marks, layouts, transitions, and overlays (§8.2.6). A concept that needs more becomes a `kind: scene` concept in another lane. |
| A project has no exportable data | The `synthetic` adapter draws from the project's own vocabulary, and the exit cuts to footage rather than matching rows (§8.2.5) |
| The chosen run's data doesn't narrow cleanly on all four fields | Pick another scenario in Phase 0, or pad the background with lines drawn from the run's own value sets while keeping the survivors real (§8.3.4) |
| A URL reference disappears, or yt-dlp breaks on a site change | The fetched span stays in `refs/`. yt-dlp is updated before each fetch. A local file always works. |
| Walzer's notation changes | Pinned commit; the skill reads the pinned `docs/API.md` every time |
| Brand-new AI tools (Magenta RealTime 3 is three days old; mrt.cpp has no licence) | Optional lanes with gates; nothing in the core loop depends on them |
| Old apt ffmpeg and Blender on `PATH` | `toolbox/env.sh` sets absolute paths, and the CLI checks `--version` at start |
| The studio grows into a product | Creative work stays with the agent and skills. The CLI keeps to the mechanical jobs in §5.1. |
| API uploads locked private | Manual upload by default (§11) |
| On-screen claims drift from the truth | Everything on screen comes from the approved `facts.md`; QA diffs the copy |

## 16. Decisions

| # | Decision | Outcome |
| --- | --- | --- |
| D1 | Compositor | **Decided:** Remotion, on its free licence |
| D2 | Round 1's default lanes | **Decided:** capture, Remotion, three.js, glsl-studies, Blender. Godot is compared with three.js for MarkField on Kibana Guide's sequence in Phase 0, and the AI audio lanes are opt-in. |
| D3 | AI music lanes | **Decided:** keep them optional. Benchmark Stable Audio Open Small locally in Phase 0, and leave ACE-Step and Magenta RealTime 3 for the remote box after a music lock. |
| D4 | Reference input | **Decided:** URLs (through yt-dlp) or local files, for audio and video alike |
| D5 | Upload resolution | **Decided:** 2560×1440 at 60 fps, with the master rendered at 1440p (§10.4) |
| D6 | Upload path | **Decided:** manual YouTube Studio upload. API automation only after an audit. |
| D7 | Where trailer workspaces live | **Decided:** in `~/projects/trailers/projects/<slug>/`, one directory per trailer project under the studio root, `~/projects/trailers/`, whose repository ignores `projects/`. The trailed project's source stays untouched in its own directory (rather than a `.trailer-work/` inside each project, as doom-perf had). Revised 2026-12-12 from `~/projects/trailer-studio/projects/<slug>/`. |
| D8 | The style-frame checkpoint | **Decided:** on by default |
| D9 | Candidates per round | **Decided:** 4 video and 4 music, with one wildcard each in `refine` mode |
| D10 | Parallel authoring | **Decided:** one subagent per candidate when you allow it; renders still queue |
| D11 | Kibana Guide example: what "width" means for a log-line mark | **Decided:** each log line is a long, thin strand, and width is its thickness across, orthogonal to its length and much smaller. Length encodes nothing; the layout sets it. The strand's form is free: round 1 tries vertical strands, strands rising toward a vanishing point, and darting diagonal snakes (§8.3.2, §8.3.6). |
| D12 | Kibana Guide example: the sequence's data | **Decided:** a real kibana-guide run's export, so the survivors match the recording's rows. Background padding is allowed; survivors stay real. |
| D13 | Kibana Guide example: how the sequence meets the recordings | **Decided:** round 1 shows both a straight cut after the survivors (V1-A to V1-C) and mirror cuts after every filter step (V1-D) |
| D14 | Round 0 when no concept is supplied | **Decided:** on, with 3–4 pitches as stills only. Turn it off per project with `concept: none` to go straight to archetypes, as a Doom Perf-style trailer would. |
| D15 | How concepts are written | **Decided:** you are asked for the idea in prose, and the agent writes and maintains the YAML spec. You review a plain-language concept card with its assumptions listed, and you correct it in prose (§8.2.3). The agent writes TypeScript for any new layout or transition, which then joins MarkField's library. |
| D16 | Physical space and polish | **Decided:** every stylised element of every trailer has a physical space and polish, for aesthetic depth and for knobs to turn (§8.4). Polish never changes what the data or the product says. |
| D17 | Recordings and digital twins | **Decided:** recordings of a UI or CLI stay as recorded: a span, a fixed crop, and the conform only (§8.4.6). The one exception is a dialogue caption, such as an off-screen character's line at a shocking discovery. Space and polish reach the UI only through a digital twin, built when a treatment chooses to represent the UI that way (§8.4.7). |
| D18 | Who tunes feel | **Decided:** the agent, from your words or a `branch` round on feel. There is no tuning panel on the board. Remotion Studio can show the knobs because the tooling provides it, and you can skip it (§8.4.5). |

## 17. Facts to Verify

| # | Fact | Where to check |
| --- | --- | --- |
| V2 | Remotion 4.0.549's `--scale` and `--gl=angle` behaviour with `@remotion/three` on this GPU | Phase 0 spike |
| V3 | Headless EEVEE and Chrome WebGL on the chosen NVIDIA host (EGL, `--use-angle=vulkan`) | Phase 4 spike |
| V4 | The licence terms of LTX-2.x and HunyuanVideo 1.5, including territorial exclusions | Their LICENSE files |
| A1 | Stable Audio Open Small: CPU time per clip here, init-audio support, Community Licence terms | Phase 0; stability.ai/license |
| A2 | CLAP checkpoint licence and size (`laion/larger_clap_music`) | Hugging Face card |
| A3 | Walzer's exact General MIDI sound names (accordion, overdriven and distortion guitar) | The pinned checkout's soundfont name list |
| A4 | Magenta RealTime 3's weights licence, and whether mrt.cpp has gained a licence | Hugging Face `google/magenta-realtime-3`; the mrt.cpp repository |
| A5 | basic-pitch on Python 3.11 with a current ONNX runtime | Phase 0 |
| K1 | Which kibana-guide scenario's answer narrows on all four fields (time, `service.name`, status code, `url.path`), and the exact value sets in its export | The packs' expected evidence; an Elasticsearch export from a run (§8.3.4) |
| K2 | That a Playwright script can brush Discover's histogram and add the three field filters with kibana-guide's selectors on Kibana 9.5.2 | Phase 0 `web-dom` spike |
| F1 | Rapier 0.21's deterministic `-compat` builds bundle under Remotion, and a bake replays identically | Phase 0 |
| F2 | Remotion Studio 4.0.549 shows a composition's Zod-declared feel profile as editable controls | Phase 0 |
| R1 | yt-dlp's `--download-sections` fetching only the span, with audio-only and video formats, on both reference URLs | Phase 0 |
| Y1 | YouTube's private lock for unverified API uploads, and whether it can be appealed | YouTube Data API `videos.insert` documentation |
| Y2 | YouTube's current recommended upload bitrates and thumbnail limits | YouTube Help: "Recommended upload encoding settings" |

## 18. Immediate Next Actions

1. Free about 15 GB of disk.
2. Start Phase 0: install the pinned toolbox, run the lane spikes against kibana-guide and doom-perf, and build the log-line comparison (§8.3.5).
3. Tell the agent which span of each reference URL you care about. The riff reference is probably its opening; the vibe reference may be the whole track.

## 19. References

- Doom Perf: [README](../doom-perf/README.md), [release trailer](https://youtu.be/j_Fe7hDtjzg); trailer commit `0c8e5d7`
- Frame-exact capture: [srecon-2026/doom-deck-v4/README.md](../srecon-2026/doom-deck-v4/README.md), `capture/capture.mjs`, `capture/build-engine.sh`
- Kibana Guide: [README](../kibana-guide/README.md) (demonstration mode, learning-service run API, Playwright recorder); [microservice/service.py](../kibana-guide/microservice/service.py) (`emit` and the request log's ECS fields); `scenario-recorder/selectors.json`
- glsl-studies: [AGENTS.md](../glsl-studies/AGENTS.md), README "Running a study", `credit.md`, `THIRD_PARTY_NOTICES.md`
- Walzer: [README](../walzer/README.md), [docs/API.md](../walzer/docs/API.md) (§Sections, §Your own samples, §Agent workflow, §Limits), [AGENTS.md](../walzer/AGENTS.md)
- References: [Justice — "Flower In A Hurricane" (opening riff looped)](https://youtu.be/uXejJcLyM28), [Edward Maya — "Stereo Love" (DJ Vegas remix)](https://youtu.be/tK1DubYrR9I)
- Magenta RealTime 3: [Hugging Face card](https://huggingface.co/google/magenta-realtime-3), [mrt.cpp](https://github.com/betweentwomidnights/mrt.cpp)
- Stable Audio Open Small: [model card](https://huggingface.co/stabilityai/stable-audio-open-small), [Arm CPU write-up](https://developer.arm.com/community/arm-community-blogs/b/ai-blog/posts/audio-generation-arm-cpus-stable-audio-open-small-kleidiai)
- ACE-Step 1.5: [repository](https://github.com/ACE-Step/ACE-Step-1.5), [paper](https://arxiv.org/abs/2602.00744)
- Open video models: [Wan 2.2](https://github.com/Wan-Video/Wan2.2); [comparison of Wan 2.2, HunyuanVideo 1.5, and LTX](https://www.aimagicx.com/blog/open-source-ai-video-models-comparison-2026)
- Feel: Steve Swink, *Game Feel: A Game Designer's Guide to Virtual Sensation* (Morgan Kaufmann, 2008). For hit-stop and screenshake: Martin Jonasson and Petri Purho, "Juice it or lose it" (2012); Jan Willem Nijman, "The art of screenshake" (2013).
- Remotion: [`spring()`](https://www.remotion.dev/docs/spring), [`measureSpring()`](https://www.remotion.dev/docs/measure-spring), [schemas for visual editing](https://www.remotion.dev/docs/schemas)
- Rapier: [determinism in the JavaScript bindings](https://rapier.rs/docs/user_guides/javascript/determinism)
- Godot: [Creating movies (Movie Maker mode)](https://docs.godotengine.org/en/stable/tutorials/animation/creating_movies.html)
- Blender headless EEVEE: [devtalk thread](https://devtalk.blender.org/t/blender-2-8-unable-to-open-a-display-by-the-rendering-on-the-background-eevee/1436), [Blender 5.0 EEVEE notes](https://developer.blender.org/docs/release_notes/5.0/eevee/)
- YouTube API uploads: [`videos.insert`](https://developers.google.com/youtube/v3/docs/videos/insert), [audit form](https://support.google.com/youtube/contact/yt_api_form)
- Release data: endoflife.date (Blender, Node.js, Godot, ffmpeg, Python), the npm registry, PyPI, and the GitHub API, all queried 11 December 2026
