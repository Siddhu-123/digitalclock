# Digital Clock

> A clock drawn with CSS-rotated cells instead of text: 108 small dials rotate to spell the current time.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![CSS](https://img.shields.io/badge/CSS-1572B6?logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

## At a glance
| | |
|---|---|
| **What** | Creative-coding digital clock where each digit is built from rotating dials |
| **Stack** | Vanilla JavaScript, CSS (conic gradients, keyframe background) |
| **Status** | Complete (small demo) |
| **Run it** | open `digi.html` |

Live version: https://siddhu-123.github.io/digitalclock/digi.html

## Features
- Builds 108 dial cells in JavaScript and lays them out with flexbox.
- Each digit uses four dials; two hands per dial are rotated from a lookup table, one for the minute hand and one for the hour hand.
- Displays hours and minutes as four digits plus a separator dot.
- Hands animate with a 5 s CSS transition, so the change between digits glides.
- Background cycles through colours with a 20 s CSS keyframe animation.
- Responsive: a single `--v` CSS variable scales the whole clock down at 1476 px, 1000 px and 500 px breakpoints.
- Reloads the page shortly after each new minute to pick up the current time.

## Progress
| Area / Feature | Status | Notes |
|---|---|---|
| Dial rendering and layout | ✅ Done | `createclock()` in `digi.js` |
| Hour and minute display | ✅ Done | lookup table `o` |
| Animation and colour background | ✅ Done | `digi.css` |
| Live ticking | 🚧 In progress | page reloads once a minute instead of updating in place |
| Seconds display | ⏳ Planned | only hours and minutes are rendered |

## Quick start
1. Open `digi.html` in a browser.
2. The clock shows the current local time; leave it open and it refreshes each minute.

No build step, no dependencies, no install.

## How it works
`createclock()` appends a `.clock` cell containing a `.big` hand, a `.dot` and a `.small` hand. The `o` array stores rotation pairs per digit, and `hello()`, `hello1()`, `hello2()`, `hello3()` and `dot()` write those rotations onto the correct cells for the tens/units of hours and minutes. Dials that should stay hidden use a fixed 120° entry in the table.

## Project structure
```
digitalclock/
├── digi.html   # page shell, load handler, analytics tag
├── digi.js     # builds the dials, maps digits to rotations
└── digi.css    # cell, hand and background styling, breakpoints
```

## Tech stack
- Vanilla JavaScript (DOM creation, `Date`, `setTimeout`)
- CSS conic gradients for the hands, custom property `--v` for scaling, keyframes for the background
- Google Analytics tag in the page head
