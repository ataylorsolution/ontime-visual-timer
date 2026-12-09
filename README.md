# Ontime visual timer

A [custom view](https://docs.getontime.no/features/custom-views/) for [Ontime](https://github.com/cpvalente/ontime) that shows the running timer as a disc that shrinks as time runs out, like the visual timers used with kids.

- The disc starts full and shrinks clockwise from 12 o'clock as time passes.
- The colour follows Ontime's warning and danger phases.
- In overtime the disc is empty and the time counts up in red.
- When paused or stopped, the time text turns grey.
- In roll mode, between events, the disc counts down to the next event's start and the title shows "Up next: <title>".

## Install

1. In Ontime, open **Editor → Settings → Custom views**.
2. Upload `index.html` with the name `visual-timer`.
3. Open `http://<ontime-host>:4001/external/visual-timer/`.

## URL options

| Option            | Example       | Effect                           |
| ----------------- | ------------- | -------------------------------- |
| `hideTitle=true`  |               | Hide the event title             |
| `hideTime=true`   |               | Hide the digital time            |
| `color=<hex>`     | `color=00aaff`| Disc colour (no `#`)             |
| `bg=<hex>`        | `bg=000000`   | Page background                  |
| `face=<hex>`      | `face=333333` | Colour of the empty part of the disc |

Example: `/external/visual-timer/?hideTitle=true&color=00aaff&bg=000000`

## How it works

The page connects to Ontime's websocket (`/ws`) and reads the `timer` and `eventNow` fields from `runtime-data` messages. The remaining fraction is measured against the event's scheduled duration. If added time pushes the remaining time past that duration, the disc measures against the remaining time instead. While waiting to roll into the next event, the page counts down `timer.secondaryTimer` and measures the disc against the length of the gap. Between updates the timer is animated locally, so the disc moves smoothly.

The view is a single file with no external scripts, stylesheets or fonts, so it works on screens with no internet access.
