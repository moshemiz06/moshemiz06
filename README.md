# Moshe Mizrahi

Building practical web and mobile apps, cultural music archives, and AI-assisted software workflows.

---

## Featured Work

*Source code for these projects is currently private.*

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

### Adaptive AI Wave-Survival Game *(Early Prototype)*
`Godot 4` · `Local Neural Networks`

An early-stage 3D action game set inside a frontier AI lab during a containment incident—fighting through waves of rogue delivery robots as the facility adapts to trap you.

Instead of scripted enemy patterns or flat difficulty sliders, the idea I'm exploring is **genuine mid-run adaptation on local CPU**:
- **Learning how you play:** lightweight neural networks observe your movement, kiting routes, and habits during a run so tactics that worked early stop working as waves escalate.
- **Adaptive environment & squad pressure:** the facility tracks the exits you keep relying on to lock down routes while robot squads shift from individual chases to coordinated flanking.
- **Headless-first simulation:** decoupled 60 Hz simulation in Godot 4 so combat mechanics and adaptive policies can be trained, replayed, and stress-tested independently of rendering.

---

## Stack

- **Languages:** TypeScript, Python, Kotlin, GDScript, HTML/CSS
- **Platforms & Tools:** Cloudflare Workers, Vite, Android (Kotlin), Godot 4, AI coding agents & automated verification
