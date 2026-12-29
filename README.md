# KURUKSHETRA: The Divyastra Chronicles

A self-contained, single-file HTML5 Canvas 2D action game inspired by the Mahabharata. Step into Arjuna's chariot with Krishna at the reins and face six legendary warriors of the Kaurava army using divine weapons (*Divyastras*), timed defenses, and strategic counters.

> **Zero dependencies · No build step · Desktop & mobile touch support**

---

## Features

- **Six Boss Encounters** — Battle through the chronicles against:
  1. **Bhishma** (*Pitamaha*) — High volleys, fire, water, and sleep mist
  2. **Dronacharya** (*Acharya*) — Arrow spirals, lightning marks, and Brahmastra duels
  3. **Karna** (*Suryaputra*) — Nagastra, Vijaya, and Vasavi Shakti
  4. **Shalya** (*Maharaja*) — Iron javelins, crescent attacks, and chariot charges
  5. **Ashwatthama** — Narayanastra (cease fire and hold Space to survive!)
  6. **Kripacharya** (*Acharya*) — Returning winds, confusion effects, and beam clashes
- **Seven Divyastras** with distinct roles, counters, and an **Astra Clash** beam duel mechanic
- **Krishna's Guidance** — Invoke Krishna's protection or words of motivation mid-battle
- **Embedded Audio** — Procedural Web Audio sound effects and integrated audio playback (toggleable with `M`)
- **Responsive Controls** — Supports keyboard/mouse on desktop and touch controls on mobile/tablet
- **Persistent Progress** — Saves cleared battles and mute preference locally via `localStorage`

---

## Controls

| Action | Key / Input |
| :--- | :--- |
| Move chariot | `Arrow Keys` (or on-screen joystick on touch devices) |
| Fire ordinary arrows | `Z` or click |
| Toggle Auto Aim / Mouse Aim | `R` |
| Duck / dodge | `Space` |
| Krishna's Protection | `K` or `Q` |
| Krishna's Motivation | `E` |
| Pause / Back | `Esc` or `P` |
| Toggle Sound | `M` |
| Confirm / Start / Continue | `Enter` |

### Divyastras

| Key | Astra | Effect |
| :---: | :--- | :--- |
| `A` | **Agneyastra** | Fan of burning arrows that ignite the enemy |
| `S` | **Varunastra** | Quenches incoming fire (tap again immediately for another surge) |
| `D` | **Aindrastra** | Rains lightning arrows across the enemy's lane |
| `F` | **Brahmastra** | Fires a solar beam; meet an enemy beam for an Astra Clash |
| `G` | **Pashupatastra** | Charges up by fighting and dodging; releases a cosmic shockwave |
| `V` | **Vayavyastra** | Reflects volleys and dispels sleep or confusion for 2.8 seconds |
| `C` | **Parvatastra** | Raises a protective dome for 3.5 seconds |

---

## Run Locally

Because the entire game lives in [`index.html`](index.html), there is nothing to install or build:

1. Clone this repository:
   ```bash
   git clone https://github.com/AishikDalui/KURUKSHETRA.git
   cd KURUKSHETRA
   ```
2. Open `index.html` directly in any modern browser with Canvas 2D support (or serve it locally):
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

---

## Deploy with GitHub Pages

1. Go to your repository on GitHub: `https://github.com/AishikDalui/KURUKSHETRA`
2. Open **Settings** → **Pages** (in the left sidebar)
3. Under **Build and deployment** → **Source**, choose **Deploy from a branch**
4. Select branch **`main`** and folder **`/ (root)`**, then click **Save**
5. Wait 1–2 minutes and refresh the Pages settings screen to see your live URL:
   `https://aishikdalui.github.io/KURUKSHETRA/`

---

## Project Structure

```text
KURUKSHETRA/
├── index.html   # Complete self-contained game (HTML, CSS, Canvas 2D engine, embedded audio)
└── README.md    # Project overview, controls, and deployment guide
```
