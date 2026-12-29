# Call Tower: a three.js game world for Python's call stack

**Status (2026-12-29).** The design is settled and its movement is approved, based on a rough playable prototype: [Call tower](https://claude.ai/artifact/SejUPKpuqKMH4YmaQo7BVm) (private to the project owner, who can also read its source there). The real application is not built yet. §10 lists the stages.

## 1. What it is

A small 3D world that shows a running Python program as a tower of round rooms. Each function call is a room hanging below the one that called it. The viewer moves one character through the rooms: down through a hatch for a call, and back up on a lift for a return. It answers one question:

> When a Python function calls another function, how does the answer get back, and what happens to it then?

The idea to remember is that **a call leaves a gap, and the return fills it**. The caller can't continue, so it waits with an empty place where the answer will go. A new room works out the answer, one object comes back up, and it lands in that place. Then the caller carries on.

It is for people who can read simple Python but have no picture of what happens between a call and its return. After one run, a viewer should be able to say:

- which room is running, and which are paused above it;
- what each paused room is waiting for, and where it will resume;
- what comes back from a call, and what is lost when a room disappears.

## 2. Decisions

| Decision | Status |
| --- | --- |
| Python first. | decided |
| Abstract. No memory addresses, registers, or bytes. | decided |
| The stack grows downward, and the viewer physically moves down and up with it. | decided |
| The first version covers one thing: a function calls a second function, gets a value back, and uses it. | decided |
| Built on three.js, with the look of a video game, not of a code editor. | decided |
| Almost no text. An earlier design made of coloured strips of code was dropped for being too text-heavy. | decided |
| One zoomable tower shows both the whole stack and a single frame (§4). | decided |
| The movement of the call, the return, and the camera, as in the prototype (§5, §6). | decided |
| The heap stays out of the first version (§9). | proposed |
| Objects are plain shapes, and the program makes a lamp (§3). | proposed |
| The code is hidden until the viewer asks for it (§7). | proposed |
| The first version is a static page that replays a recorded run. No iximiuz playground yet (§10). | proposed |
| TypeScript, Vite, and plain three.js, without React (§10). | proposed |

The proposed rows are what the prototype does, or what this plan recommends. They stand unless the owner changes them.

## 3. The program

```python
def melt(shape):
    ball = shape.replace("cube", "ball")
    return ball

def make_lamp(shape):
    ball = melt(shape)
    lamp = ball + " in a ring"
    return lamp

light = make_lamp("cube")
print(light)
```

It prints `ball in a ring`. On screen, a cube goes down, a ball comes back, and the ball goes into a ring to make a lamp. This program is the smallest one that shows everything the page needs:

- It goes two rooms down, so a viewer sees that a paused function can itself be waiting on another.
- Both returned values are used: the ball goes into the lamp, and the lamp lights the top room.
- `shape` and `ball` each exist in two rooms at once. Every call has its own names.
- Every value is a different shape, so the viewer can follow the data without reading.

## 4. The whole stack and one frame

This was the main design problem, and the answer is distance. There is one world and one camera, with no separate screens and no cuts.

```text
WHOLE STACK (pulled back)         ONE FRAME (pushed in)

      ( ◎ )  outline: waiting                           ┃
┌───⚑───┴───────┐                                       ┃  lift shaft,
│  the program  │  dim                                  ┃  back up to make_lamp
└───┃───────────┘                 ╭─────────────────────┃───╮
    ┃                             │   ·  ·  · ⌂ ·  ☺  · ┃   │  ⌂ machine
┌───┃───────⚑───┐                 │  ·                  ┃·  │  · path
│   make_lamp   │  dim            │  ·     ■      ○     ┃·  │  ☺ the character
└───────────┃───┘                 │  ·   shape   ball   ┃·  │
            ┃                     │   ·                 ┃   │
┌───────────┃───┐                 │    ·  ·  ·  ·  ·   (◎)  │  ◎ pad
│  ☺  melt      │  lit            ╰─────────────────────────╯
└───────────────┘
```

- **Pulled back**, the tower is the call stack. The lit room at the bottom is running, and the dim rooms above are paused. A viewer can count the depth, see the flags, and see what each room is waiting for.
- **Pushed in**, the room is one stack frame: its path, its objects, and its way out.
- **The camera makes the trip on every call and return.** It pulls back, the character changes rooms, and it pushes in again. The viewer sees where each room belongs without having to ask.
- **The viewer can also zoom at any time** with a button, by scrolling, or by pinching.
- **Tapping any room pushes in on it.** This is how a viewer inspects a paused frame. The character stays where it is, because looking at a frame doesn't run anything.

The tower reads in the same order as a Python traceback, which also puts the most recent call last. The debugger commands match too: `up` and `down` in `pdb` move the way the camera does.

## 5. The rules of the world

| In the world | In Python |
| --- | --- |
| **Room** | One call. It appears when the call starts and crumbles when the call returns. |
| **Room colour** | The function. Recursion gives several rooms of the same colour, because it is the same code running again. |
| **The character** | Where Python is. There is only ever one. |
| **Path** | The function's lines, walked one way round the room. Tiles light up once walked, so a paused room shows how far it got. |
| **Stands** | The call's own names. Each stand holds the object that name refers to. |
| **Machine** | Work the function does itself, such as `replace` or `+`. In the top room it is a lever that lights the lamp, which stands for `print(light)`. |
| **Hatch** | A call. Its lid has the colour of the room it leads to. |
| **Flag** | Where the caller will resume. It is planted at the hatch as the character leaves. |
| **Outline** | The object a paused room is waiting for, drawn faintly on the stand where it will land. |
| **Lift** | The return. It carries **one** object. |
| **Crumbling** | The frame is gone, along with everything left on its stands. |

Three rules hold the picture together:

1. **The way in is the way out.** The pad where the character lands is directly under the hatch above, and the path loops back round to it. That pad is the lift.
2. **Only one thing is lit.** The running room is bright and the others are dim, so nobody has to search for the current line.
3. **Nothing hides the loss.** The cube is still on its stand when `melt` crumbles. The viewer sees that only the returned object got out.

### The nine steps

| Step | What the viewer sees | Button | Debugger's word |
| ---: | --- | :---: | --- |
| 1 | The character stands on a hatch in the top room, holding a cube. The lamp post beside it holds only an outline. | ↓ | step into |
| 2 | A marigold room hangs below, with the cube on its first stand. A flag marks the hatch above. | → | step over |
| 3 | The character is at the next hatch. The second stand shows the outline of a ball. | ↓ | step into |
| 4 | Three rooms deep. The coral room has the cube, and the two rooms above are dim. | → | step over |
| 5 | The machine has turned the cube into a ball. | ↑ | step out |
| 6 | The ball has filled the outline. The coral room and its cube are gone. | → | step over |
| 7 | The ball is in a ring: a lamp. | ↑ | step out |
| 8 | The lamp is on the post in the top room. Only that room is left. | → | step over |
| 9 | The lamp is lit. | ⟲ | |

Steps 6 and 8 are the point of the page: something made below fills a gap above, and the caller then uses it.

## 6. Movement

Nothing moves until the viewer acts. These times were measured in the prototype.

| Move | Time | What happens |
| --- | ---: | --- |
| **Call** | 3.1 s | The lid opens and a flag goes up. The camera pulls back as the shaft reaches down and the new room assembles under it. The character hops and falls, and the camera pushes in. The argument flies to its stand. |
| **Return** | 5–6 s | The character walks round to the pad and picks up one object. The lift rises while the room below breaks into wedges and falls. The camera pushes in on the caller, and the object flies into its outline. |
| **Work** | 2–3 s | The character walks to the machine, an object flies in, and a new one lands on a stand. |

- **Pressing the button during a move speeds it up** seven times. Presses never queue.
- **Back** cuts straight to the previous step, even in the middle of a move.
- **With reduced motion turned on**, every step cuts straight to its final picture.
- The return is the longest move because of the walk round to the pad. If it drags on repeat viewing, shorten the walk, not the ride.

## 7. Look and controls

The world is a bright toy hanging in the sky. Going deeper takes you from pale aqua into dark blue, so the background shows depth too.

| Part | Colour | Notes |
| --- | --- | --- |
| Top room | `#dcecef` | The program itself |
| Second room | `#ffb52b` | `make_lamp` |
| Third room | `#ff6b5e` | `melt` |
| Fixtures | `#18244a` | Stands, machines, cables, and hatch rims. Always the same, so they read as equipment. |
| Cube | `#7a4dff` | |
| Ball | `#ffe680` | Glows slightly |
| Sky | `#8fdcd6` to `#18245a` | Shifts with camera height |

- **Shading** is flat, with three tones per surface and one light that casts shadows.
- **The character** is a small white robot with a visor and a coral scarf. It carries objects above its head, so what it holds is always visible.
- **A floating white marker** points at the next stop.
- **Drifting specks** in the sky make falling feel like falling.

**Controls.** There are four round buttons and no words on screen:

- **Code** shows the current function with its current line marked. It is off by default.
- **Back** goes back one step.
- **The main button** changes its icon to match the next move: down, along, up, or start again.
- **Zoom** switches between the room and the tower.

Dragging turns the tower. The left and right arrow keys step, and the up and down arrow keys look at other rooms.

**Accessibility.** Every control is a real button with a spoken label, and each step has a sentence for screen readers. Colour is never the only signal: values differ in shape, and waiting is shown by a flag and an outline as well as by dimming. If WebGL is unavailable, the page says so.

**Next for the art**, once the real build is running: sound for the drop, the lift, and the object landing; a proper character model; and more detail on each room's machine.

## 8. Wording

Text is rare, so these rules apply to the button labels, the screen-reader sentences, and anything written around the page.

- Say "room" in the interface. Introduce "stack frame" once a viewer has been down and up.
- Say "paused", not "blocked" or "suspended".
- Say a returned value "fills" the place that was waiting for it, not that it "is stored in" it.
- Labels say what will happen, such as "Return to make_lamp with the ball", never "Next".

## 9. What is left out, and where it would go

| Later addition | Where it fits |
| --- | --- |
| **Heap** | Beside the tower, not under it. Today the cube appears in two rooms, although Python has one object with two names. That is harmless here because strings can't change. The first program that needs the heap is one where two rooms change the same list. The list would then float beside the tower, joined by a line to a stand in each room. |
| **Unnamed results** | In this program every returned value gets a name straight away, so it lands on a stand. In `return melt(shape) + "!"` it has no name. It needs a socket beside the hatch, emptied when the line finishes. |
| **Two calls on one line** | Two hatches side by side, each with its own socket. Only one is open at a time. |
| **Recursion** | More rooms of the same colour. No new rule is needed. |
| **Loops** | The character walks back to the loop's first tile, and those tiles go dark again. The room doesn't change. |
| **Deep stacks** | When rooms would become too small to read, the middle of the tower folds into a short stack of thin discs. Tapping it unfolds it. |
| **Errors** | An exception with no handler crumbles the rooms one at a time from the bottom, and nothing rides the lift. The rooms that went are the traceback. |
| **Finding a bug** | The same tower with a wrong answer. The viewer sets a breakpoint on a tile, drops in, and finds the room where an object first goes wrong. |
| **How a real machine does it** | A separate view, opened deliberately, so that "deeper into calls" and "closer to the machine" are never the same movement. |

## 10. Building it

**The steps come from real Python, never from hand-written animation.** Python's own tracing hook (`sys.settrace`) reports each call, line, and return, with every frame's names and values. The page turns that recording into steps, and the steps into rooms.

```text
lamp.py ──► recorder ──► trace.json ──► steps ──┬──► pose(step)      draw a step, no movement
            (Python)                            └──► move(step)      animate to the next step
```

**Drawing a step and moving to it are separate, and must agree.** `pose` builds the world for any step from nothing. Back, reduced motion, and tests all use it. `move` animates from one step to the next. Playing to a step and posing it must give the same world, and a test compares the two for every step. This is what makes Back and fast clicking safe.

**Room layout is calculated.** Rooms are round so that they can be turned: a new room is rotated until its pad sits under the hatch above, whichever hatch called it. The number of hatches comes from the call expressions in the function, and the number of stands from its names. The prototype's three rooms are placed by hand, so this calculation is new work.

**Tools.** TypeScript, Vite, and plain three.js with a pinned version, as in the EKS contention plan. There is one scene, four buttons, and a lot of carefully ordered animation, which React would complicate. It can be reconsidered if stage 4 needs a larger interface around the editor.

### What was tested on 2026-12-29

| Checked | Result |
| --- | --- |
| Prototype against real Python | Its steps are written by hand. All nine match states in a recorded run: the same rooms, lines, names, and values. |
| Playing against posing | The same world for all nine steps. Pressing Back in the middle of a return leaves nothing behind. |
| Controls | Scroll, drag, tapping each room, arrow keys, and reduced motion work in a desktop browser. |
| Python in the browser | Pyodide 314.0.8 (Python 3.14.2) recorded this program identically to Python on Linux. This ran in Node, not yet in a browser tab. |
| Finding the waiting call | Python reports the exact part of a line that is waiting (`co_positions` with the frame's `f_lasti`). It was right for `f(a) + f(b)` and for `f(f(x))`, in Pyodide too. |
| Download size | About 430 KB compressed, nearly all of it three.js, before any build step. |

**Not tested:** any real phone or tablet, pinch zoom, how smoothly it runs on a weak graphics chip, and Safari or Firefox. The phone layout was only checked at phone size in a desktop browser.

### Stages

| Stage | Build | Done when |
| --- | --- | --- |
| **1. The real page** | The prototype rebuilt in TypeScript. A recorder script writes the trace to JSON, and the steps are derived from it. | It moves like the prototype. Tests check every step against the trace, and playing against posing. It runs smoothly on a mid-range phone. |
| **2. Watch people use it** | Three to five people who know basic Python and haven't seen it | After one run, most can say what a paused room is waiting for, what came back, and what was lost |
| **3. More programs** | Calculated room layout. Recursion, a loop, two calls on one line, an unnamed result, a deep stack. | The §9 rules hold with no special cases in the code |
| **4. Your own code** | An editor, with Pyodide loaded only when it is opened, plus limits on steps and running time | A viewer's program runs and becomes a tower, and an endless loop stops with a clear message |
| **5. Debugging** | Breakpoints and a program with a bug. Then decide on an iximiuz lab where the tower follows a real `pdb` session. | Its own plan |

Stages 1 to 4 need no server. iximiuz Labs becomes useful in stage 5, when the goal is a real debugger in a real terminal.

## 11. Risks

- **It could be fun and teach nothing.** With no words on screen, a viewer might enjoy the ride and never connect it to Python. Stage 2 tests exactly this. If it fails, the first fix is to show the names on the stands whenever the code is open. The second is to open the code by default after the first full trip.
- **Any value needs a shape.** Cubes and balls work because the program was written for them. Real programs have numbers, lists, and long strings. Stage 4 needs a general rule, probably a shape for the type with a short label on it. This is the largest open design problem.
- **A path has limited room.** The ring holds 24 tiles, and some are taken by the pad and hatches. Long functions need several lines per tile, or a limit on what the editor accepts.
- **Phones.** Shadows and toon shading are cheap here, but that is an expectation, not a measurement. The first fallback is to turn shadows off.

## 12. Open questions

None of these blocks stage 1.

1. Should the names appear on the stands when the code is open?
2. Is the lamp the right theme, or would crafting (ore, ingot, sword) suit the game look better? Only the objects and machines would change.
3. Should it have sound from the first release?
