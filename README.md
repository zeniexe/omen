# Omen

The system I built to run my PC. I talk to it, it talks back, and I can work with my hands in the air. This page explains how it fits together. The full code stays private because it runs my real life, but the pieces that stand on their own are public.

![Omen](pictures/omen.jpg)

**[Watch the film and try the page](https://firstroundleads.com)**

## Pieces you can open

| Repo | What it is |
|---|---|
| [bare-hands](https://github.com/zeniexe/bare-hands) | Hold a 3D model in your hands through a webcam |
| [hand-mouse](https://github.com/zeniexe/hand-mouse) | Run Windows with your bare hands |
| [learn-to-kick](https://github.com/zeniexe/learn-to-kick) | A body with real weight teaches itself to kick and backflip |
| [dress-up](https://github.com/zeniexe/dress-up) | Real clothes on a 3D mannequin, him, her or both |
| [hopf-knot](https://github.com/zeniexe/hopf-knot) | The home screen: a menu made of rings in four dimensions |
| [finger-snap](https://github.com/zeniexe/finger-snap) | Hears a finger snap, and nothing else |
| [page-apart](https://github.com/zeniexe/page-apart) | Any web page, lifted into layers |
| [glass-sounds](https://github.com/zeniexe/glass-sounds) | 79 sounds made from math, all in one key |
| [turbofan](https://github.com/zeniexe/turbofan) | A 99 part jet engine built by one script |
| [chat-recall](https://github.com/zeniexe/chat-recall) | Search every chat, note and picture in one place |

## How it fits together

```mermaid
flowchart LR
  me([Voice, hands, keyboard]) --> hub[Hub]
  hub --> pc[On my PC: speech, search, alerts, hand tracking]
  hub --> stage[The stage: whatever is being built, live]
  hub --> guard[Backups and the watchdog]
  hub -- only when there is thinking to do --> claude[Claude]
```

## The calls that shaped it

- **Use the expensive AI only for thinking.** Speech, search and alerts run on the PC and cost nothing.
- **Assume an update will break it.** Every build is saved. After two failed starts, the last working version comes back by itself.
- **It never acts alone on anything that matters.** It can prepare a message, an application or a purchase. I send it.
- **Repairs wait for a yes.** It writes down its own trouble and works on it at night, in a copy. Nothing reaches the real system until I approve it.
- **Alerts protect attention and privacy.** It says who wrote, never what they wrote.

## Built with

Electron, JavaScript, WebGL, three.js, MediaPipe, SQLite, Python, Blender, and Claude through Claude Code.

## Who made this

Zander Covell. I build software by directing AI: I decide what it should do, how it should feel and what it must never do, use every build myself, and send it back until it is right. Claude writes the code and runs most of the tests. More at [firstroundleads.com](https://firstroundleads.com).

The code is here to read and run. If you want to use it in something of yours, ask me.
