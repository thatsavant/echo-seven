# Echo Seven — Savant design system application

Echo Seven is a static site with two surfaces: a landing page (`index.html`)
and the game (`Echo-Seven-3D.html`). The landing page follows the Savant
ecosystem brand standard from `thatsavant/savant-gateway`.

## Direction

Cyberpunk/neon noir from the Savant standard, placed in an Antarctic setting.

- Ink `#030408`, panel `#070b14`, raised `#0b1120`.
- Cyan `#00fbff` primary, magenta `#ff2a6d`, purple `#b537f2`.
- Text `#c9d4e8`; supporting text uses a lighter dim tone for contrast.
- Cyan primary actions use dark `#030408` text.
- Glow sits on one or two focal edges, never on body text.

## Typography

- Orbitron 500/700/900 for display and headings.
- Rajdhani 400–700 for body copy.
- JetBrains Mono 400/500/700 for labels, tags, model facts and metadata.
- Avoid paragraphs in all caps. Display words may be uppercase.

## Layout

- Asymmetric hero with the wordmark lockup, headline, short description and
  two actions: **Launch the expedition** (cyan, dark text) and **Read the
  design notes** (outlined ghost).
- HUD corner brackets and narrow neon rules frame sections.
- 4–8 px corners on utility surfaces. Straight divider rows, not repeated
  rounded cards.
- Sections: hero, the flight (what it is), the log (what you do), controls,
  built with GPT-6.3 Astra, footer.
- Mobile: single column, stacked actions, usable touch targets; the game
  carries its own touch controls.

## Honesty

- The story is fiction. Byrd was a real explorer; the missing-diary account is
  a later literary invention. The site says so.
- Model facts come from OpenAI documentation and are dated and linked.
- "Ultra Persistent" is the operator's name for the feature OpenAI documents
  as **persistent mode**. The site uses the official name and notes the
  operator label.

## Accessibility

- Visible focus rings on every control.
- Body text keeps at least 4.5:1 contrast.
- `prefers-reduced-motion: reduce` disables reveal, parallax and drift.
- Semantic landmarks, one `h1`, a skip link, and `alt` text for decorative
  imagery set to empty where it adds no meaning.

## Game surface

`Echo-Seven-3D.html` is a self-contained 26 MB build with its own inlined
Three.js renderer, expedition palette and HUD. The landing page is the branded
entry point; the game file is kept byte-for-byte unchanged so the verified
build is not altered by a restyle.
