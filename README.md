# KURUKSHETRA: The Divyastra Chronicles

A self-contained, single-file HTML5 Canvas 2D action game inspired by the Mahabharata. Fight six chariot battles as Arjuna with Krishna at the reins, or take up Bhima's mace in two close-range duels.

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
- **Gada-Yuddha · Bhima's Vengeance** — Choose Dushasana on the Day 16 battlefield or Duryodhana at twilight in Samantapanchaka. Each duel has two combat phases and its own cinematic ending.
- **Seven Divyastras** with distinct roles, counters, and an **Astra Clash** beam duel mechanic
- **Krishna's Guidance** — Invoke Krishna's protection or words of motivation mid-battle
- **Embedded Audio** — Procedural Web Audio sound effects and integrated audio playback (toggleable with `M`)
- **Responsive Controls** — Supports keyboard/mouse on desktop and touch controls on mobile/tablet
- **Persistent Progress** — Saves cleared battles and mute preference locally via `localStorage`

---

## Arjuna campaign controls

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

## Gada-Yuddha controls

Choose **Gada-Yuddha • Bhima** on the title screen or **Bhima’s Vengeance** in Select Battle. Pick a portrait or press `1` for Dushasana or `2` for Duryodhana. Both opponents are available immediately. Duel victories and Arjuna's progress are saved separately.

| Move | Keyboard or mouse | Effect |
| --- | --- | --- |
| Move | `A` / `D`, arrow keys or on-screen arrows | Tap for a step, hold to walk, or slide between the arrows to change direction. Bhima can move during normal swings. |
| Leap | `W` or up | Jump over a sweep. Strike in the air to dive. |
| Crouch | `S` or down | Duck a high swing. Strike from a crouch to sweep. |
| Dash | `Space` | Evade briefly. Hold a direction to dash away. |
| Strike | `J` or left click | Tap three times for a cleave, rising smash and overhead blow. |
| Guard | `K` or right click | Hold to reduce damage. Tap just before contact to parry and gain 32 rage. Grapples bypass guard. |
| Sweep | `L` or `Shift` | Target the legs. |
| Vayu-Gada Whirlwind | `1` · 25 rage | Deflect strikes and hit up to five times. |
| Earth-Shatter | `2` · 35 rage | Launch a grounded opponent with a shockwave. |
| Thunder Throw | `3` · 30 rage | Get close, lift the opponent and slam him down. |
| Oath Fury | `4` · 60 rage | Resist stagger and move and swing 35% faster for seven seconds. |
| Move guide | `H` or the book icon | Pause the duel to read the controls. |
| Pause or resume | `P` or `Esc` | Resume, retry, choose an opponent or return to the main menu. |

On touchscreens, use the movement buttons on the left, combat buttons on the right and the four rage abilities above them. Tap **Low** for a sweep.

**Dushasana** loses his shield at half health. Dodge his rushes and move out of grabbing range. **Duryodhana** gains Vajra armor at 45% health, reducing upper-body damage by 80%. Watch for Krishna's two thigh taps. After the signal, land a sweep during Duryodhana's vault or when he has 15% health or less to finish the duel.

Press `Enter` or select **Skip** after the first three seconds of an ending. **Next Duel** switches opponents.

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
