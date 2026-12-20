# Moshe Mizrahi

Building practical web and mobile apps, cultural music archives, and adaptive local-ML games—powered by AI-assisted software workflows.

---

## Featured Work

*Source code for these projects is currently private.*

### Fail Open · The Incident *(In Progress)*
`Godot 4.7` · `GDScript` · `Local CPU Neural Networks` · `Multi-Agent PPO`

A 3D top-down wave-survival game set inside a frontier AI lab during an autonomous containment incident—combining kinetic melee, firearms, battery ricochets, and a robot dispatch remote with an adaptive enemy squad that learns how you play in real time.

- **Two local CPU neural networks (< 1 ms per 8 Hz squad tick):**
  - **Combat Policy MLP:** trained via **Multi-Agent PPO** across progressive checkpoints so enemy squads escalate from clumsy early waves to coordinated tactical flanking and doorway coverage.
  - **Live Player-Predictor MLP (`10 → 20 → 2`):** initialized blank on every run and trained online with **Adam backpropagation** on CPU from your live movement and post-dispatch habits to anticipate escape routes and drive counter-positioning.
- **Decoupled 60 Hz simulation & telemetry:** built with headless route, combat, and 30-robot stress tests alongside per-run JSONL playtest journals for iterating on game feel.

### Pizmonim Archive
`TypeScript` · `Cloudflare Workers` · `Vite`

A full-stack web library for the Syrian Jewish liturgical music tradition, designed around five dedicated views (**Calendar**, **Songs**, **Prayers**, **Maqam**, and **Library**) with unified search, a persistent audio player, and an interactive maqam hub featuring a built-in scale player and practice mode. Built across 160+ pull requests with automated lyric and media manifest verification, edge caching, and tailored desktop and mobile layouts.

![Pizmonim Archive — Weekly Shabbat Calendar and Service View](assets/pizmonim-calendar.png)

![Pizmonim Archive — Maqam Rast Hub and Quarter-Tone Scale Player](assets/pizmonim-maqam.png)

### Arabic Music
`Kotlin` · `Android`

A native Android music app built on Koda for Arabic repertoire—featuring bilingual song display (English transliteration first, Arabic script secondary), automatic local transliteration, composition grouping, maqam discovery pages, performance-aware browsing, Apple Music playlist metadata import, and playlist sharing.

<p align="center">
  <img src="assets/arabic-music-explore.png" alt="Arabic Music — Explore" width="31%" />
  &nbsp;
  <img src="assets/arabic-music-maqam.png" alt="Arabic Music — Maqam Nahawand" width="31%" />
  &nbsp;
  <img src="assets/arabic-music-now-playing.png" alt="Arabic Music — Now Playing" width="31%" />
</p>

---

## Stack

- **Languages:** TypeScript, Python, Kotlin, GDScript, HTML/CSS
- **Platforms & Tools:** Godot 4, Cloudflare Workers, Vite, Android (Kotlin), local ML / Multi-Agent PPO, AI coding agents & automated verification
