# Brag Plan: RKM Legacy League

## What is this app?
A full-stack tournament manager for the RKM Legacy League — a private student-reunion football league featuring a live slot-machine lottery draft, group standings, knockout brackets with penalty shootouts, match stats, and Golden Ball/Boot/Gloves awards.

## The angle
Most student reunion tournaments run on a chaotic WhatsApp group and a broken spreadsheet. RKM Legacy League built an entire broadcast-grade sports platform — complete with a suspenseful slot-machine player draft, live group tables, and penalty-shootout bracket logic — just for a 6-team reunion tournament.

## Hook (first 2-3 seconds)
The glowing pink `LOTTERY IS LIVE` pill from the hero pulses onto a dark pitch-night canvas, followed immediately by `Welcome to RKM Legacy League` and the grounded reunion premise: a full-stack football tournament built by RKM students.

## Key moments (the middle)
- **Live Lottery Draft (`Lottery.jsx`)**: A simulated draw rolls through player names in a decelerating slot-machine animation before locking a fictional player (`Aarav M. · FW`) into a 5-player squad across 6 teams.
- **Group Standings & Match Stats (`Tournament.jsx`)**: Group A & B standings populate alongside an expanding fixture card logging Goalscorers, Assists, and `MOTM`.
- **Knockout & Penalty Shootout**: Semifinals feed into the Grand Final, showing Season 1's actual tie-breaker scoreline (`0–0 FT · 3–2 PEN` — `Victorious Five` over `Goal Digger FC`) and the Champions banner.

## Outro / punchline
`Golden Ball`, `Golden Boot`, and `Golden Gloves` badges land, then the hexagonal `RKM Legacy League` crest locks in with its motto: `COMPETE · RISE · CONQUER`.

## User flow worth showing
1. **Entry**: `LOTTERY IS LIVE` pulse on the Hero screen (`Hero.jsx`).
2. **Key Action**: Live Lottery Draft slot-machine roll assigning a drafted player to a team (`Lottery.jsx`).
3. **Result**: Live Group Standings, expanded Match Stats (`MOTM`), Knockout Penalty Shootout (`0–0 FT · 3–2 PEN`), and Champions / Global Awards (`Tournament.jsx`).

*Privacy note: Real player/user records from the database are never used; fictional placeholder names (`Aarav M.`, `Rohan K.`, `Vikram S.`, `Kabir T.`, `Dev P.`) are substituted in the draft and match cards.*

## Tone
- Preset: `default`
- Creative direction: Playful, high-energy matchday broadcast for a student reunion league
- Interpretation: Crisp dark-mode sports-broadcast UI with fast, snappy entrances and generous settled holds so every team name, scoreline, and draft pick reads effortlessly.

## Format: landscape — 1920x1080
## Duration: 20s

## Visual identity (from the project)
- Background: `#020617` (`bg-slate-950`) with `#0f172a` (`bg-slate-900`) translucent cards
- Accent: `#818cf8` → `#a855f7` (indigo-to-purple gradient), `#ec4899` (live lottery pink), plus team gradients (`#3b82f6`, `#10b981`, `#f59e0b`, `#f43f5e`)
- Text: `#f8fafc` primary, `#94a3b8` muted (`slate-400`)
- Display font: `Inter` / `Plus Jakarta Sans` (clean geometric sans matching Tailwind `font-sans`)
- Body font: `Inter`
- Strongest visual element: The `LOTTERY IS LIVE` pulsing badge, the slot-machine draft roller, and the hexagonal `rkm_legacy_league_logo.svg` crest.

## Share copy (draft)
Built RKM Legacy League — a full-stack tournament manager for our student reunion football league, complete with a live slot-machine player draft, group standings, and penalty-shootout brackets.

## Audio direction
- Role: Punchy, upbeat sports-highlight bed with crisp UI and card-draft SFX
- Music: `happy-beats-business-moves-vol-10-by-ende-dot-app.mp3` (109.96 BPM, compact punchy loop)
- Music treatment: Start at 0.0s at 0.34 volume, 0.3s fade-in, smooth fade-out over the final 1.2s (18.8s–20.0s) so the final crest bell rings cleanly.
- Music cue guidance: Precomputed preset `happy-beats-business-moves-vol-10-by-ende-dot-app.music-cues.md` (109.96 BPM). Strong cues at `15.82s`, `18.01s`, `18.55s`; beat grid every ~0.55s (`0.27, 0.82, 1.37, 1.90, 2.46, 3.01, ...`). Lock Scene 1 hook pill near `0.27s`, Scene 2 transition near `3.01s`, and Scene 5 final crest lock near `18.01s`.
- Audio-reactive treatment: Subtle; use music RMS/bass to make the background indigo/purple radial glow and active draft card border glow breathe gently. No waveform/equalizer bars.
- SFX posture: Moderate; crisp UI clicks, decelerating slot ticks, card-slide placement, and a resonant bell on the Champions/Logo payoff.
- Audio-coupled moments:
  - Scene 1: Pill pulse + hero title lock
  - Scene 2: Simulated button click + decelerating lottery roll ticks + player lock-in card placement
  - Scene 3: Standings rows & MOTM card expansion
  - Scene 4: Penalty shootout score reveal (`3–2 PEN`)
  - Scene 5: Global awards + final crest lock
- Restraint rule: Keep SFX spaced so they never clash or fatigue; avoid high-frequency-risk sounds on repeated ticks.

## Storyboard

### Scene 1 — Hook & Live Lottery Pill — 3.0s (0.0s – 3.0s)
Dark `#020617` canvas with subtle indigo/purple radial glow. The pulsing pink `LOTTERY IS LIVE` pill from `Hero.jsx` drops in at `0.27s`, followed by `Welcome to RKM Legacy League` and `The ultimate football league organized by the students of RKM.`
Sequential/interaction: Pill arrives first, then headline, then subtitle (all settled by 1.1s for ~1.9s hold).
Audio intent: Immediate upbeat energy; crisp UI accent on the live pill.
Audio-coupled idea: Soft UI drop/click as the live pill settles.
Music: `happy-beats-business-moves-vol-10-by-ende-dot-app.mp3`
Transition mood: clean slide → Scene 2

### Scene 2 — Live Lottery Draft — 5.0s (3.0s – 8.0s)
Recreates `Lottery.jsx`: left side shows the `Live Lottery Draft` roller (`6 Teams · 5 Players Each`); right side shows `Dream Makers` roster slot filling up. A simulated cursor clicks `Draw Next`, the roller cycles through fictional player names (`Rohan K.`, `Kabir T.`, `Vikram S.`, `Dev P.`) and locks onto `Aarav M. · FW`, which slides into the `Dream Makers` squad.
Sequential/interaction: Cursor click → decelerating name roll → locked player card slides into team roster.
Audio intent: Suspenseful draft-night build-up into a satisfying lock-in.
Audio-coupled idea: Simulated mouse click on `Draw Next`, soft decelerating ticks during the roll, card-slide/placement on roster lock.
Transition mood: clean wipe → Scene 3

### Scene 3 — Group Standings & Match Stats — 5.5s (8.0s – 13.5s)
Recreates `Tournament.jsx`: Group A & B standings table featuring the 6 teams (`Dream Makers`, `Goal Digger FC`, `Gladiator FC`, `Victorious Five`, `Pancha Pandav`, `Atletico FC`) alongside an expanding Match Card revealing `Goalscorers`, `Assists`, and `MOTM` (`Man of the Match`).
Sequential/interaction: Group standings rows stagger in on every other beat (`8.22s`, `9.29s`, `10.38s` — readable hold), then the Match Card expands at `11.0s` to reveal the `MOTM` badge.
Audio intent: Crisp data arrival, then a clean UI toggle on the match breakdown.
Audio-coupled idea: Soft card/drop accents on standings entrance and switch sound on match card expansion.
Transition mood: clean slide → Scene 4

### Scene 4 — Knockout Bracket & Penalty Shootout — 3.5s (13.5s – 17.0s)
Recreates the Knockout Bracket (`Semifinal 1`, `Semifinal 2`, `Grand Final`) with native penalty shootout tie-breaker logic. Highlights the Season 1 Final: `Victorious Five` vs `Goal Digger FC` — `0–0 FT · 3–2 PEN` — and reveals the `Champions: Victorious Five` banner.
Sequential/interaction: Bracket connectors draw in → `0–0 FT · 3–2 PEN` badge pops → `Champions` banner illuminates.
Audio intent: Climactic tournament payoff.
Audio-coupled idea: Soft impact on `3–2 PEN` reveal, followed by a celebratory chime on the Champions banner.
Transition mood: clean crossfade → Scene 5

### Scene 5 — Global Awards & Crest Outro — 3.0s (17.0s – 20.0s)
Three Global Award pills (`Golden Ball`, `Golden Boot`, `Golden Gloves`) land cleanly, then transition into the hexagonal `RKM Legacy League` SVG crest (`rkm_legacy_league_logo.svg`) with `COMPETE · RISE · CONQUER` locked at `18.01s`.
Sequential/interaction: 3 award badges arrive rapidly, then crest scales in and holds for the final 1.5s.
Audio intent: Clean resolution; music fades out under the resonant crest bell.
Audio-coupled idea: Beat-locked (`18.01s`) heavy bell on the crest lock-in.
Transition mood: fade out

**Music mood for this video:** upbeat
**Audio summary:** An energetic 110 BPM groove drives the draft and matchday UI with crisp clicks, card slides, and a resonant bell on the final league crest.
