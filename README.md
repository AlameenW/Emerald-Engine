# Behind the Emerald Desk: An AI Ethics Game

> *"Pay no attention to the algorithm behind the curtain... or **do**."*

**Behind the Emerald Desk** is a Wizard of Oz-themed, browser-based decision game about **responsible AI governance at a university**. You run the rollout of "The Emerald Engine", a new campus AI system that much of the campus treats as pure wizard magic, and you decide whether it becomes a trusted tool, a hidden menace, or a headline disaster.

It is a single self-contained HTML file with no build step, no dependencies and no backend.

## The Goal

Guide the Emerald Engine through **5 chapters**, from launch day to the State of the University address, while keeping three meters healthy:

| Meter | What it means |
|---|---|
| 🔍 **Transparency** | Do people know how the AI actually works? |
| 🤝 **Public Trust** | Do students and faculty believe in you? |
| 🎯 **Accuracy** | Does the AI actually get things right? |

Every choice moves the meters, and there is no free lunch. Shortcuts that boost accuracy usually cost trust and transparency, while ethical choices can cost performance. Your final stats decide which of **4 endings** you earn (and up to **3 stars**).

## How the Game Plays

1. **Pick a persona** with its own starting stats and a one-use special ability.
2. **Face the dilemmas** across five chapters: public messaging, data privacy, algorithmic bias, automated grading, admissions fairness, facial-recognition surveillance, and the final address.
3. **Watch the meters.** Floating numbers show what each choice did, and a meter pulses red below 35%.
4. **Unlock policies** that build your "Active Policy Charter".
5. **Reach an ending** and see your star rating and stats summary.

### Personas

| Persona | Starting edge | Special ability (one use) |
|---|---|---|
| **The Wizard** (President Wainwright) | Balanced 50 / 50 / 50 | *Pull the Curtain*: reveals the stat effects of both options |
| **Dorothy Gale** (SGA President) | High Trust | *Rally Students*: +12 Public Trust |
| **The Scarecrow** (Lead AI Researcher) | High Accuracy | *Run Diagnostics*: +12 Accuracy |
| **Tin Woodman** (Ethics Board Chair) | High Transparency | *Ethics Review*: +12 Transparency |

### Endings

- **The Emerald Standard** (perfect ethical ending)
- **The Wizard's Mirage** (high performance, low trust)
- **The Bureaucratic Gridlock** (transparent but inefficient)
- **Algorithmic Catastrophe** (critical governance failure)

## Features

- Branching story with different Chapter 2 and 3 paths depending on your earlier choices
- Typewriter dialogue with advisor characters speaking each chapter
- Animated meters, a "yellow brick road" progress tracker, and chapter title cards
- Floating, clickable tip widgets on the landing page
- Policy-unlock banners, particle effects, screen shake and glow feedback
- Sound effects generated with the Web Audio API (with a mute button)
- Keyboard controls: `1`/`2` or `A`/`B` to choose, `Q` for your ability, `Space` to skip text
- Responsive layout and `prefers-reduced-motion` support

## What You'll Practice

Data privacy and consent, algorithmic bias, human-in-the-loop decision making, transparency, and the responsible use of surveillance AI.

## Running the Game

No installation required.

**Option 1: open the file.** Double-click `index.html`. It opens in your default browser.

**Option 2: local server** (optional):

```bash
python -m http.server 8000
# then visit http://localhost:8000/index.html
```

> Keep `index.html` in the same folder as the PNG images. They are loaded by relative path.

## Project Structure

```
.
├── index.html      # The entire game: HTML, CSS and JavaScript
├── wizard.png      # Character art: President Wainwright (The Wizard)
├── scarecrow.png   # Character art: The Scarecrow
├── tinman.png      # Character art: The Tin Woodman
├── glinda.png      # Character art (currently used as a placeholder for Dorothy Gale)
└── README.md
```

If an image fails to load, the game falls back to a built-in drawn portrait for that character.

## Tech

Plain HTML, CSS and vanilla JavaScript. Canvas for particle effects, Web Audio API for sound. No frameworks, build tools or network requests.

## Notes

- Dorothy Gale currently uses `glinda.png` as a placeholder portrait.
- Progress is not saved; the game state lives in memory only.
