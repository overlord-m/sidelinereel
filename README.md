<p align="center"><b>SIDELINEREEL · JERSEY CHECK</b></p>

# SidelineReel: Jersey Check prototype

A clickable prototype of the top roadmap item for SidelineReel, a youth sports app in the [Ajaia](https://ajaia.ai) product suite. When two kids on a roster wear look-alike numbers, the app stops guessing: the coach confirms the clip in one tap before reels go out, and parents can pull a wrong clip from their kid's reel instantly.

**Live:** https://overlord-m.github.io/sidelinereel/
**Roadmap, spec and AI note:** [SUBMISSION.md](SUBMISSION.md)

## Features

- **Coach check queue**: After a game is processed, the coach sees how many clips need a check and the deadline. Anything not checked is left out of reels, never guessed.
- **One-tap confirm**: Each unsure clip shows the footage, a jersey close-up, what the model read and how sure it was, why it was flagged (for example "#4 and #14 are both on your roster"), and the two most likely kids. One tap assigns it.
- **Someone else / Not our player**: The coach can pick anyone on the roster, or remove the clip from every reel.
- **Held-back clips**: A clip waiting for a check does not appear in the parent's reel. The parent sees "1 more clip is waiting" until the coach confirms it.
- **"Not Maya?" on every clip**: A parent can remove a wrong clip from their kid's reel. It disappears at once, with Undo, and goes back to the coach's queue marked "Flagged by parent".
- **Phone first**: On a phone the prototype fills the screen. On desktop it sits in a phone frame next to a short guide.

## How to Use

1. As the **Coach**, press **Check 3 clips** and answer each one.
2. Press **See Maya's reel as her parent**, or switch to **Parent** at the top. Her goal shows a "Checked by Coach Daniels" tag.
3. Tap **Not Maya?** on the breakaway clip and confirm. Switch back to **Coach** to see it waiting in the queue.
4. Use **Reset demo** to start over. Try opening the parent view before the coach checks anything: the goal is held back.

## Demo Scenarios

| Clip | What the model read | Why it is flagged | Right answer |
| --- | --- | --- | --- |
| Goal, 18:42 | #4, 62% sure | #4 and #14 both on the roster; an arm hides the "1" | Maya Chen, #14 |
| Save, 27:10 | #1, 71% sure | #1 and #11 both on the roster | Lily Okafor, #11 |
| Assist, 39:55 | #21, 58% sure | #12 and #21 use the same digits, swapped | Zoe Martin, #12 |
| Breakaway run, 52:30 | #14, 93% sure | Not flagged by the model; Maya's parent reports it | Sofia Alvarez, #4 |

All names, clips and numbers are made up.

## Tech Stack

- **One file**: `index.html` with plain HTML, CSS and JavaScript. No framework, no build step, no dependencies.
- **Footage**: drawn as inline SVG, so the prototype works offline.
- **Hosting**: GitHub Pages from `main`.

## Run Locally

Open `index.html` in any modern browser. Nothing to install.

## Project Structure

```text
index.html       # The whole prototype: styles, demo data, screens and interactions
SUBMISSION.md    # Assessment write-up: roadmap call, spec, prototype notes, AI workflow note
README.md        # This file
```

## Known Limitations

- Demo data is fixed; there is no backend, so state resets on reload.
- Footage is an illustration, not video.
- Share uses the phone's share sheet where available and copies the link on desktop.
