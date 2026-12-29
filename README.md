# Звёздный рейд / Star Raid Arcade 🚀 v1.1.0

A tiny retro space shooter, inspired by late-1980s arcade games. Runs entirely in a browser — no build, server, or dependencies.

## Play

Open the published Netlify site on iPhone, iPad, or desktop and press **Play** or **Играть**.

- Touch and drag to steer on mobile; arrow keys or WASD on desktop.
- The ship fires automatically.
- Collect **P** for weapon upgrades, **R** for rapid fire, and **+** for an extra life.
- Score record is saved locally in your browser.

## Hosting

This repository is configured for [Netlify](https://www.netlify.com/): every push to `main` can trigger an automatic production deploy once the GitHub repository is linked to the Netlify project.

- **GitHub repository:** https://github.com/JaM-Blocks/star-raid-arcade
- **Production site:** https://star-raid-arcade.netlify.app
- **Project:** https://app.netlify.com/projects/star-raid-arcade
- **Branch:** `main`
- **Build command:** none
- **Publish directory:** `.` (repository root; configured in `netlify.toml`)

To test locally, open `index.html` in a browser. No installation required.

## Language and narration

Tap EN or RU to open the language picker. You can switch during play.
Read aloud uses the browser's speech engine after a gesture and starts off.
The game remembers both settings locally. Use `?lang=en&read=1` or
`?lang=ru&read=0` to override them on launch.

Run `python3 -m http.server 8000` from the repository root.
At http://localhost:8000, start a round, change language, and check that
the current round continues. Check the prompts with Read aloud on and off.
