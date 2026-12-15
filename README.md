<!-- markdownlint-disable MD041 -->
<!-- markdownlint-disable MD033 -->
<div align="center">

<img src="public/images/banner.svg" alt="Echo Seven — a single-file 3D Antarctic expedition game" width="850" />

**A single-file 3D expedition into the legend of Admiral Byrd's missing diary.**

Fly the Echo Seven twin-engine aircraft out of Polar Base, tune the cockpit
receiver, cross into a hidden polar world, and decide what to carry back. One
self-contained HTML file, no build step, no install.

[![HTML5](https://img.shields.io/badge/HTML5-single_file-%23000000?style=flat-square&logo=html5&logoColor=%2300fbff)](Echo-Seven-3D.html)[![Three.js](https://img.shields.io/badge/Three.js-bundled-%23000000?style=flat-square&logo=threedotjs&logoColor=%2300fbff)](Echo-Seven-3D.html)[![GPT-6.3 Astra](https://img.shields.io/badge/GPT--6.3_Astra-Persistent_mode-%23000000?style=flat-square&logo=openai&logoColor=%2300fbff)](https://openai.com/index/introducing-gpt-6-3-astra)[![Vercel](https://img.shields.io/badge/Vercel-static-%23000000?style=flat-square&logo=vercel&logoColor=%2300fbff)](vercel.json)[![Status](https://img.shields.io/badge/Status-playable-%2300fbff?style=flat-square)](Echo-Seven-3D.html)

</div>

> **A work of fiction.** Rear Admiral Richard E. Byrd was a real polar
> explorer. The "missing diary" account of a flight into a prehistoric inner
> world is a work of fiction popularised in the 1960s and 1970s. Echo Seven is
> an interactive story, not a historical record of Operation Highjump.

---

## Get Started

No tools are needed to play. Open the game file in a modern browser:

```bash
git clone https://github.com/thatsavant/echo-seven.git
cd echo-seven
```

Open `Echo-Seven-3D.html` directly, or serve the folder:

```bash
npx serve .
```

Then open `http://localhost:3000`. The landing page is `index.html`; the game
is `Echo-Seven-3D.html`. Both are static files.

### Repository Layout

```text
Echo-Seven-3D.html   the game — one self-contained file, 26 MB
index.html           branded landing page and game overview
public/images/       README banner (SVG)
.superdesign/        brand reference and design system
vercel.json          static hosting headers for Vercel
```

---

## What It Does

### The flight

Polar Base is quiet. You fly the Echo Seven twin-engine aircraft with radio
operator Ellis Bell to fill a gap on the polar survey chart. A voice waits in
the static. Tune the receiver, follow the signal over the pass, and the world
below stops being Antarctica.

- **Eight chapters.** Across the ice, The signal, Beyond the pass, The last
  herd, In formation, The high city, The echo, Under orders.
- **The anomaly.** Compasses drift, the cold gives way to warm air, and the
  ice opens into green valleys, rivers and mountains.
- **The prehistoric encounter.** Raise the lens and photograph a woolly mammoth
  herd that should be extinct.
- **The escort.** Glowing disc-shaped aircraft flank the plane, repeat their
  signal on `R`, and lead the way to High Agartha.
- **The warning and the return.** Hear the warning in the high city, then fly
  home to orders from Command and choose what the record says.
- **The flight log.** Photos, discoveries, landings and course records persist
  in this browser only (`localStorage` on the page). Clearing site data clears
  the log.
- **One file.** Three.js and every scene, aircraft, texture and dialogue line
  are inlined. The only external links in the game file are the credits.
- **Accessible inputs.** Keyboard and mouse, gamepad, and touchscreens with
  on-screen controls.

### Controls

Taken from the in-game guide.

| Action | Keyboard |
| --- | --- |
| Fly / steer | `W` `A` `S` `D` or arrow keys |
| Power up / down | Hold `Shift` for more power, `Q` for less |
| Look around | Drag; double-click for free mouse look |
| Tune the radio | `A` / `D`, or drag the dial |
| Walk / run (on foot) | `W` `A` `S` `D` / `Shift` |
| Interact / board | `E` |
| Reply / select | `1` `2` `3` |
| Take a photo | `P` |
| Lower the lens | `L` |
| Repeat the escort signal | `R` |
| Pause / close | `Esc` |

- **Gamepad.** Left stick steers, right stick looks, triggers change power.
  `A` interacts, `B` brakes, `Y` changes view, `X` raises the lens, pressing
  the right stick takes a photo. D-pad selects options; Down operates the gear.
  Start pauses.
- **Touchscreen.** Steer with the left stick and drag the scenery to look. Use
  the on-screen controls to interact, change speed and operate the camera.

---

## Built with GPT-6.3 Astra in Persistent mode

The project owner calls this setup **Ultra Persistent**. OpenAI's official
name is **Persistent mode** in Codex and **persistent reasoning** in the
Responses API. It is a working mode of the same model, not a separate model.

| Model fact | Value |
| --- | --- |
| Model ID | `gpt-6.3-astra` |
| Released | December 11, 2026 |
| Context window | 1,050,000 tokens |
| Maximum input | 922,000 tokens |
| Maximum output | 128,000 tokens |
| Knowledge cutoff | May 18, 2026 |
| Input modalities | Text, image, audio |
| Output modalities | Text |
| Reasoning | Supported; Persistent mode leaves reasoning effort unset |

- **What Persistent mode does.** It gives Astra more time on one request than a
  fixed reasoning effort allows, even `max`. The model checks its own progress
  and retries with what it learned. OpenAI documents hours of independent work
  and up to 24 hours per request in the Responses API beta.
- **How to select it.**
  - **Codex:** choose **GPT-6.3 Astra**, then the infinity button (∞) next to
    the reasoning slider.
  - **Responses API:** set
    `reasoning.experimental.persistent.deadline` to `"24h"`, include the hosted
    `clock` tool, and leave `reasoning.effort` unset. Persistent reasoning is in
    beta. Do not combine it with a fixed reasoning effort in one request.
- **Cost.** Persistent mode can use substantially more tokens than a normal
  request. At release, API prices per 1M tokens are $8 input, $0.40 cached
  input and $40 output for prompts up to 272,000 tokens; higher tiers cost
  more. Check OpenAI's pricing page for current rates.

Sources, read 2026-12-15:

- [Introducing GPT-6.3 Astra — OpenAI](https://openai.com/index/introducing-gpt-6-3-astra)
- [GPT-6.3 Astra model details — OpenAI API docs](https://developers.openai.com/api/docs/models/gpt-6.3-astra)
- [Persistent reasoning — OpenAI API docs](https://developers.openai.com/api/docs/guides/persistent-reasoning)
- [GPT-6.3 Astra in ChatGPT, Codex and the API — OpenAI](https://developers.openai.com/codex/whats-new/gpt-63-astra)

---

## Design

The landing page follows the Savant ecosystem brand standard from
[thatsavant/savant-gateway](https://github.com/thatsavant/savant-gateway). The
adapted rules live in [.superdesign/design-system.md](.superdesign/design-system.md)
and [.superdesign/brand-reference.md](.superdesign/brand-reference.md).

- **Palette:** ink `#030408`, panel `#070b14`, raised `#0b1120`; cyan
  `#00fbff` primary, magenta `#ff2a6d`, purple `#b537f2`; text `#c9d4e8`.
- **Type:** Orbitron 500/700/900 for display, Rajdhani 400–700 for body,
  JetBrains Mono for labels and model facts.
- **Components:** outlined cyan display line, magenta double slash lockup,
  HUD corner brackets, squared controls, cyan primary actions with dark text.
- **Setting:** the brand palette placed in an Antarctic landscape — sliced
  synthwave sun, perspective ice grid, mountain silhouettes, scanlines.
- **Honesty:** the story disclaimer and model facts are stated with sources.
  No fake counters, telemetry or benchmarks.

`Echo-Seven-3D.html` keeps its own expedition palette and HUD. The file is
unchanged so the playable build stays exactly as tested.

---

## Deploying on Vercel

Echo Seven is a static site: no build command, no environment variables and no
database.

- **Vercel CLI (checked 2026-12-15):** logged in as `simgov`, team `savantai`
  (Hobby). GitHub integration is connected on this account — the existing
  `savant-gateway` project is linked to `thatsavant/savant-gateway` on branch
  `main`.

Deploy from the repository root:

```bash
vercel link        # create or select the echo-seven project in savantai
vercel --prod      # deploy the static folder
```

Or import the repo in the Vercel dashboard:

1. **Add New → Project**, pick `thatsavant/echo-seven`. The repository is
   private, so grant Vercel's GitHub app access to it first if it is missing.
2. Use the **Other** framework preset, root directory `.`, no build command,
   no output directory override.
3. Set the production branch to `main`.
4. Deploy. Pushes to `main` then deploy automatically.

`vercel.json` adds baseline headers: `X-Content-Type-Options: nosniff`,
`X-Frame-Options: SAMEORIGIN` and a strict-origin referrer policy.

---

## Current Limits

- **WebGL 2 required.** The game targets modern desktop, tablet and phone
  browsers. A browser without WebGL 2 cannot run the 3D scene.
- **Local saves only.** Progress lives in this browser's `localStorage`. There
  are no accounts, cloud saves or leaderboards.
- **Static hosting only.** No server, API or database is part of this repo.
- **Large single file.** `Echo-Seven-3D.html` is about 26 MB because Three.js,
  geometry, textures and audio are inlined.
- **One fictional story.** The content is fixed; the eight chapters are the
  full arc. The repo is private and no open-source license is set yet.

---

## Credits

- **Three.js** — bundled inline. MIT License, Copyright © 2010–2025 three.js
  authors; the full notice is in the game file.
- **Poly Haven** — CC0 materials ([polyhaven.com/license](https://polyhaven.com/license)).
- **Kokoro-82M** — dialogue synthesis
  ([huggingface.co/hexgrad/Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M)).
- **Kyutai Pocket TTS** — dialogue synthesis
  ([huggingface.co/kyutai/pocket-tts](https://huggingface.co/kyutai/pocket-tts)).
  Ellis uses the George preset, based on p315 from the CSTR VCTK Corpus by
  Junichi Yamagishi, Christophe Veaux and Kirsten MacDonald, University of
  Edinburgh ([doi.org/10.7488/ds/2645](https://doi.org/10.7488/ds/2645)), used
  under CC BY 4.0; the readings were edited and mixed for the game.
- **Design standard** — [thatsavant/savant-gateway](https://github.com/thatsavant/savant-gateway).
- **Banner** — `public/images/banner.svg`, drawn for this repo in the Savant
  palette.
