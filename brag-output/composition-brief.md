# Hyperframes Composition Brief: RKM Legacy League

## Objective
Create a short launch-style brag video for RKM Legacy League.

## Output
- Composition directory: `brag-output/composition/`
- Rendered video: `brag-output/brag.mp4`
- Format: landscape — 1920x1080
- Duration: 20s

## Source Material
- Project root: `d:\Project\Tournament-Manager`
- Primary files read: `README.md`, `frontend/index.html`, `frontend/src/index.css`, `frontend/src/components/Hero.jsx`, `frontend/src/pages/Lottery.jsx`, `frontend/src/pages/Tournament.jsx`, `frontend/src/images/rkm_legacy_league_logo.svg`
- Product name: RKM Legacy League
- Tagline / strongest claim: "The ultimate football league organized by the students of RKM."
- Key UI or visual moment to recreate:
  1. Pulsing pink `LOTTERY IS LIVE` pill from `Hero.jsx`
  2. Live Lottery Draft decelerating slot-machine roller (`Lottery.jsx`) locking `Aarav M. · FW` into `Dream Makers`
  3. Group A & B live standings + expandable Match Card with `Goalscorer`, `Assist`, and `MOTM` (`Tournament.jsx`)
  4. Knockout Bracket (`Semifinal 1`, `Semifinal 2`, `Grand Final`) with `0–0 FT · 3–2 PEN` and `Champions: Victorious Five`
  5. Global Awards (`Golden Ball`, `Golden Boot`, `Golden Gloves`) + hexagonal SVG crest (`rkm_legacy_league_logo.svg`)
- Copy that must appear verbatim:
  - `Lottery is Live`
  - `Welcome to RKM Legacy League`
  - `The ultimate football league organized by the students of RKM.`
  - `Dream Makers`, `Goal Digger FC`, `Gladiator FC`, `Victorious Five`, `Pancha Pandav`, `Atletico FC`
  - `0–0 FT · 3–2 PEN`
  - `Golden Ball`, `Golden Boot`, `Golden Gloves`
  - `COMPETE · RISE · CONQUER`

## Creative Direction
- Tone preset: `default`
- Creative direction: Playful, high-energy matchday broadcast for a student reunion league
- Interpretation: Crisp dark-mode sports-broadcast UI with fast, snappy entrances and generous settled holds so every team name, scoreline, and draft pick reads effortlessly.
- Angle: Most student reunion tournaments run on a WhatsApp group and a broken spreadsheet. RKM Legacy League built a full-stack tournament manager with a live slot-machine lottery draft, group standings, and penalty-shootout brackets.
- Hook: Pulsing `LOTTERY IS LIVE` pill + `Welcome to RKM Legacy League` on pitch-night `#020617` canvas.
- Outro / punchline: `Golden Ball`, `Golden Boot`, `Golden Gloves` badges land, then the hexagonal `RKM Legacy League` crest locks in with `COMPETE · RISE · CONQUER`.
- Avoid:
  - Generic SaaS language ("streamline your workflow", etc.)
  - Abstract filler visuals
  - Unrelated visual redesign
  - Real user/player names from any database (use fictional stand-ins: `Aarav M.`, `Rohan K.`, `Vikram S.`, `Kabir T.`, `Dev P.`)

## Visual Identity
- Background: `#020617` (`slate-950`), panel cards `#0f172a` (`slate-900`) with `rgba(255,255,255,0.1)` borders
- Text: `#f8fafc` primary, `#94a3b8` muted (`slate-400`)
- Accent: `#818cf8` → `#a855f7` (indigo-to-purple gradient), `#ec4899` (live lottery pink), plus team gradients (`#3b82f6`→`#06b6d4`, `#a855f7`→`#ec4899`, `#f59e0b`→`#f97316`, `#10b981`→`#14b8a6`, `#f43f5e`→`#ef4444`, `#6366f1`→`#8b5cf6`)
- Display font: `Inter` / `Plus Jakarta Sans` (system sans fallback)
- Body font: `Inter`
- Visual references from the project: `rkm_legacy_league_logo.svg` (copied to `assets/`), `Hero.jsx` live pill, `Lottery.jsx` slot-machine roller, `Tournament.jsx` standings & knockout bracket.

## Storyboard
Use the storyboard in `brag-output/brag-plan.md` as the creative contract.

Scene summary:
1. Hook & Live Lottery Pill — 3.0s (0.0s–3.0s) — Pulsing `Lottery is Live` pill + `Welcome to RKM Legacy League` + subtitle.
2. Live Lottery Draft — 5.0s (3.0s–8.0s) — Simulated click on `Draw Next`, decelerating slot-machine name roll, `Aarav M. · FW` locks into `Dream Makers` squad.
3. Group Standings & Match Stats — 5.5s (8.0s–13.5s) — Group A & B standings stagger in on beats, then Match Card expands to show `Goalscorer`, `Assist`, and `MOTM`.
4. Knockout Bracket & Penalty Shootout — 3.5s (13.5s–17.0s) — Semifinals → Grand Final (`Victorious Five` vs `Goal Digger FC`, `0–0 FT · 3–2 PEN`) → `Champions` banner.
5. Global Awards & Crest Outro — 3.0s (17.0s–20.0s) — `Golden Ball`, `Golden Boot`, `Golden Gloves` badges land, then `rkm_legacy_league_logo.svg` crest + `COMPETE · RISE · CONQUER` locks at `18.01s`.

## Audio
- Audio role: Punchy, upbeat sports-highlight bed with crisp UI and card-draft SFX
- Audio arc: Energetic 110 BPM groove drives the draft and matchday UI; music fades smoothly from 18.8s–20.0s as the final crest bell rings out.
- Music: `happy-beats-business-moves-vol-10-by-ende-dot-app.mp3`
- Music treatment: Start at 0.0s, volume 0.34, 0.3s fade-in, 1.2s fade-out at end (18.8s–20.0s).
- Music cue guidance: Bundled preset `C:\Users\ASUS\.gemini\config\skills\brag\assets\music\cues\happy-beats-business-moves-vol-10-by-ende-dot-app.music-cues.json` (109.96 BPM). Lock Scene 1 pill near `0.27s`, Scene 2 transition near `3.01s`, Scene 3 staggered rows on every-other-beat (`8.22s`, `9.29s`, `10.38s`), and Scene 5 final crest lock near `18.01s`.
- Audio-reactive treatment: Subtle; use music RMS/bass to modulate background indigo/purple radial glow opacity/scale and active draft card border glow. No waveform/equalizer bars.
- Audio-coupled moments:
  - Scene 1 (0.27s) — Live pill entrance
  - Scene 2 (3.4s–6.5s) — Simulated `Draw Next` click, decelerating slot ticks, player card lock-in to `Dream Makers`
  - Scene 3 (8.22s–11.5s) — Standings row arrivals and Match Card `MOTM` expansion
  - Scene 4 (15.0s–16.0s) — Penalty shootout `3–2 PEN` impact + Champions chime
  - Scene 5 (18.01s) — Final crest bell payoff
- SFX selection guidance: Match motion and interaction; keep repeated ticks low-HF-risk and warm.
- SFX analysis guidance: `C:\Users\ASUS\.gemini\config\skills\brag\assets\sfx\sfx-analysis.md`
- Exact SFX choice: Hyperframes should choose filenames, timestamps, density, and volume based on the implemented animation.
- Audio files: Copy chosen music and SFX into `brag-output/composition/assets/`.

## Hyperframes Instructions
- Show at least one real UI, copy, or visual element from the source project.
- Keep all text readable in the final render (use sRGB hex/rgb colors, verify WCAG contrast in `hyperframes check`).
- Keep the video at 20 seconds (within 15-25s).
- Use local assets for audio and logo SVG.
- Run `hyperframes check` before render — it is brag's single gate.
- Keep creation and rendering local.
