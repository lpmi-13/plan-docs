# Call Stack Visualization: design and plan

**Status (2026-12-29).** The design is ready for review, and nothing is built beyond a clickable prototype: [Down the call stack](https://claude.ai/artifact/FzAkRCRQwKUBobug77mchr) (private to the project owner). Rows marked *decided* in §2 came from the owner. Rows marked *proposed* are what the prototype shows and need a yes or a change. Implementation starts once §2 is settled.

## 1. What it is

A single page that steps through a small Python program and moves the viewer physically down one floor for each function call, then back up when the function returns. It answers one question:

> When a Python function calls another function, how does the answer get back, and what happens to it then?

The idea to remember is that **a call is a gap in a line of code**. The line can't finish, so it waits. Python goes down a floor to work out the value, brings it back up, and the value takes the place of the call. Then the line finishes.

It is for people who can read simple Python but have no picture of what happens between a call and its return. After one run, a viewer should be able to say:

- which line is running, and which lines are paused above it;
- why a paused line is paused, and what it is waiting for;
- where a returned value goes, and what happens to the names inside the function that returned it.

## 2. Decisions

| Decision | Status |
| --- | --- |
| Python first. | decided |
| Abstract. No memory addresses, registers, or bytes. | decided |
| The stack grows downward, and the viewer physically moves down and up with it. | decided |
| The first version covers one thing: a function calls a second function, gets a value back, and uses it. | decided |
| Settle the interface and the first screen before building. | decided |
| The heap stays out of the first version (§8). | proposed |
| Each call is a full-width coloured floor. A shaft in the called function's colour joins the call to the floor below (§4). | proposed |
| The program is the dinner bill (§3), and the first screen asks one question about one line. | proposed |
| Road-sign lettering and flat colour (§6). | proposed |
| The first version is a static React page with real recorded steps. No iximiuz playground yet (§9). | proposed |

## 3. The program

```python
def add_tip(bill):
    tip = bill * 0.2
    return bill + tip

def split(bill, people):
    total = add_tip(bill)
    return total / people

each = split(50, 4)
print(each)
```

It prints `15.0`. It is the smallest program that shows everything the page needs:

- It goes two floors down, so a viewer sees that a paused function can itself be waiting on another.
- Both returned values are used: `60.0` becomes `total`, then goes into `total / people`.
- `bill` exists on two floors at once. Each call has its own names.
- Every number can be checked in your head.

## 4. The picture

### 4.1 First screen

```text
┌──────────────────────────────────────────────────────────────┐
│  What happens when                                           │  white: the program
│  Python runs this line?                                      │
│                                                              │
│  # split and add_tip are defined above                       │
│██each = ┌─────────────┐██████████████████████████████████████│  black: Python is here
│         │ split(50, 4)│                                      │
│  print(e│ach)         │                                      │
│         │   yellow    │                                      │  the shaft: the way down
├─────────┴─────────────┴──────────────────────────────────────┤
│  Four friends add a 20% tip to a 50 dinner bill, then        │  grey: the ground
│  split it. Python has stopped on the black line. It can't    │
│  finish until split gives it a number.                       │
│                             [ Back ]  [ ↓ Go down into split]│
│  ▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔   │  the route
└──────────────────────────────────────────────────────────────┘
```

There is no intro page, menu, or tour. The viewer sees one question, one line of code, a visible way down, and one obvious button.

### 4.2 Two floors down

```text
│  each = ┌ split(50, 4) ┐                  The program is paused │  white
├─────────┘              └────────────────────────────────────────┤
│      total = ┌ add_tip(bill) ┐                  split is paused │  yellow
├──────────────┘               └──────────────────────────────────┤
│  def add_tip(bill):                                             │  blue
│██████tip = bill * 0.2███████████████████████████████████████████│
│      return bill + tip                                          │
│  bill [50]                                            add_tip   │
├─────────────────────────────────────────────────────────────────┤
```

### 4.3 Rules

| Element | Meaning |
| --- | --- |
| **Floor** | One call. It opens when the call starts and is gone when the call returns. |
| **Colour** | The function. Recursion gives two floors of the same colour, because it is the same code running twice. |
| **Black line** | Where Python is. There is only ever one. |
| **Shaft** | A call that isn't finished. It runs from the call's place in the line down to the floor working it out. |
| **Paused line** | When a floor opens, the caller shrinks to just its unfinished line, which stays at the top of the screen. The paused lines pile up, and that pile is the call stack. |
| **Value** | A small outlined tile. Its colour says which function made it, so the blue `60.0` on the yellow floor visibly came from below. |
| **Names** | `bill`, `tip`, and `total` sit under the code of the call that owns them, each beside its value. |
| **Ground** | The controls sit in the ground. New floors rise out of it, so the space below the deepest floor is never empty. |

The picture reads in the same order as a Python traceback, which also puts the most recent call last. This matters for debugging later: a traceback is this picture written as text. The debugger commands match too, because `up` and `down` in `pdb` move the way the screen does.

## 5. The nine steps

Each button names what will happen, and a small line under it gives the debugger's word for the same move.

| Step | On screen | Button | Debugger's word |
| ---: | --- | --- | --- |
| 1 | The program is stopped on `each = split(50, 4)` | ↓ Go down into split | step into |
| 2 | `50` and `4` drop into `bill` and `people` on a new yellow floor | ↓ Go down into add_tip | step into |
| 3 | `50` drops into `bill` on a new blue floor. Two lines are paused above. | Work out tip | step over |
| 4 | `10.0` moves out of the line and becomes `tip` | ↑ Go back up to split | step out |
| 5 | `60.0` rises into the place where `add_tip(bill)` was. The blue floor drops away, and `tip` goes with it. | Name it total | step over |
| 6 | `60.0` becomes `total`, and `split` moves to its next line | ↑ Go back up to the program | step out |
| 7 | `15.0` rises into the place where `split(50, 4)` was. The yellow floor drops away. | Name it each | step over |
| 8 | `15.0` becomes `each` | Print it | step over |
| 9 | `15.0` is printed | Start again | |

Steps 5 and 7 are the point of the page. A debugger usually shows a value arriving and being named as one move. Here they are two, so the viewer sees the value sitting in the gap before it gets a name.

**Other controls**

- **Route.** The strip at the bottom draws the whole run as stacked bars: time across, depth down. It shows progress and the shape of the trip, and clicking any part jumps there. It is also a small flame graph, which viewers will meet again in profilers.
- **Look up.** Clicking a paused line opens that floor without moving Python. The text says so: "You're looking up at split. Python is still down in add_tip, on the black line."
- **Keyboard.** Left and right arrows step back and forward.

## 6. Look

The model is an underground car park: each level has its own flat colour and its name painted huge on the wall. You always know how deep you are without reading anything.

| Token | Value | Use |
| --- | --- | --- |
| White | `#ffffff` | The program, the top floor |
| Yellow | `#ffc81e` | `split` |
| Blue | `#74c2ff` | `add_tip` |
| Black | `#000000` | Python's current line, all text, the main button |
| Concrete | `#d2d6d0` | The ground |

- **Type.** Overpass for words and Overpass Mono for code. Both come from American highway-sign lettering, so the signs and the code look like one family. Code is large, up to 44 px, because the code is the picture.
- **Colours for more functions.** Each new colour must keep black text readable and differ in lightness from its neighbours. A pale pink and a mid green are the next two to try.
- **One palette.** The floor colours carry meaning, so there is no separate dark theme.
- **What stays out.** Shadows, gradients, 3D perspective, and a decorative lift. The floors and the shaft are the only bold elements.

**Motion**

- Nothing moves until the viewer acts.
- **Going down** takes about 0.8 seconds. The caller scrolls up to its paused line while the new floor rises out of the ground, still joined to the shaft. Arguments fall at the same time.
- **Coming back up** reverses it. The value leads, and the floor drops away beneath it.
- Clicking quickly finishes the current movement at once and never queues.
- With reduced motion turned on, every step cuts straight to its final picture.

**Phones.** The layout is the same. Code shrinks to about 22 px, and the "is paused" labels are dropped because the shape already shows it.

**Accessibility.** Each step's sentence is announced to screen readers. Every control is a real button with a visible focus outline. Colour is never the only signal: floors have names, values have outlines, and the current line is the only black one.

## 7. Wording

- Say "takes the place of" for a returned value. It is what happens, and it avoids "is stored in".
- Say "names it total", not "puts it in total". Python names refer to values, and this wording stays true when the heap arrives.
- Say "paused", not "blocked" or "suspended".
- Say "floor" in the interface. Introduce "stack frame" once a viewer has been down and up.
- Buttons say what will happen, never "Next".

## 8. What is left out, and where it would go

| Later addition | Where it fits |
| --- | --- |
| **Heap** | To the side of the floors, not below them. Values that several names share, such as a list, would sit there, with a line from each name. The dinner bill has only numbers, so it gains nothing from this. The first program that needs it is one where two floors change the same list. |
| **Finding a bug** | Same picture, with a wrong answer. The viewer sets a breakpoint, goes down, and finds the floor where a value first goes wrong. An error would knock out the floors one at a time from the bottom, and leave the traceback behind. |
| **Recursion** | Already works in the design: same colour, new floor. |
| **Deep stacks** | When paused lines would fill more than about 40% of the screen, the oldest fold into one line, such as "12 more paused above". |
| **Loops** | The black line moves back up within a floor. The floor doesn't change. |
| **Two calls on one line** | Each call has its own gap. Only the active one has a shaft, and a finished one shows its value. |
| **How a real machine does it** | A separate view of the same run, opened deliberately, so that "deeper into calls" and "closer to the machine" are never the same movement. |

## 9. Building it

**The steps come from real Python, never from hand-written animation.** Python's own tracing hook (`sys.settrace`) reports each call, line, and return, with every floor's names and values. The page turns that recording into steps.

What was tested on 2026-12-29:

- **The prototype is accurate.** Its steps are written by hand, but all nine match states in a real recorded run: the same floors, lines, names, and values.
- **Python in the browser records the same thing.** Pyodide 314.0.8 (Python 3.14) produced a trace identical to Python 3.13 on Linux. This was run in Node, not yet in a browser tab.
- **The gap can be found automatically.** Python reports the exact part of the line that is waiting (`co_positions` with the frame's `f_lasti`). It was right for two calls on one line, `f(a) + f(b)`, and for a call inside a call, `f(f(x))`. This also worked in Pyodide.

So visitors could eventually type their own program with no server. iximiuz Labs becomes useful when the goal is a real debugger in a real terminal, with this view following along.

| Stage | Build | Done when |
| --- | --- | --- |
| **1. The page** | React and TypeScript. A recorder script writes the dinner bill's trace to JSON, and the page derives the nine steps from it. | It matches the prototype on desktop and phone, and a test checks each step against the trace |
| **2. Watch people use it** | Three to five people who know basic Python and haven't seen it | After one run, most can say what a paused line is waiting for, and where `60.0` went |
| **3. A few more programs** | Recursion, a loop, two calls on one line, a deep stack | The §8 rules hold with no special cases in the code |
| **4. Your own code** | An editor, with Pyodide loaded only when it is opened, plus limits on steps and running time | A viewer's program runs and is drawn, and an endless loop stops with a clear message |
| **5. Debugging** | Breakpoints and a program with a bug. Then decide on an iximiuz lab that follows a real `pdb` session. | Its own plan |

## 10. Risks

- **The shaft crosses the lines below the call.** The text stays readable because it is black on every colour, but it is the busiest part of the picture. Watch for confusion in stage 2. The fallback is to show the shaft only during the move.
- **"Floor" could suggest a fixed building.** Floors have to be seen opening and disappearing, so those movements can't be cut to save time.
- **Long lines** don't fit at this size. Programs shown here are written to fit, and the editor in stage 4 needs a rule for code that isn't.

## 11. Questions for the owner

1. Does the first screen feel right: one question, one line, and a shaft going down?
2. Is the dinner bill the right program?
3. Should the debugger's words stay from the start, or appear only after the first full trip?
