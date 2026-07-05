# game-ui-ux-pro-max

**Game UX/UI design intelligence skill for Claude Code** — PC, console, mobile, and web games.

A research-grounded skill that gives Claude deep game UX/UI expertise: HUD design, menus, game feel/juice, input & controller navigation, onboarding/FTUE, game accessibility, platform certification, and ethical monetization UX.

## Foundations

Every rule traces back to published frameworks:

- **Celia Hodent — *The Gamer's Brain***: the 7 usability pillars (Signs & Feedback, Clarity, Form Follows Function, Consistency, Minimum Workload, Error Prevention & Recovery, Flexibility) + engage-ability (Motivation via Self-Determination Theory, Emotion, Game Flow)
- **Steve Swink — *Game Feel***: real-time control + simulated space + polish; input latency discipline
- **Game Accessibility Guidelines / Xbox Accessibility Guidelines / AbleGamers APX**: industry accessibility baseline, AAA-proven (TLOU2, God of War Ragnarök)
- **Mobile F2P FTUE research**: session-1 retention, open loops, interruptibility
- **"Juice It or Lose It"** + its GDC counterpoint: juice amplifies meaning, it doesn't create it

## What's inside

- **10 priority-ordered rule categories** (~130 rules with IDs): Readability, Input & Navigation, Feedback & Game Feel (CRITICAL) → HUD, Menus, Accessibility, Onboarding (HIGH) → Style, Platform/Cert, Monetization (MEDIUM/LOW)
- **Genre pattern table**: FPS, ARPG, strategy, roguelike, mobile casual, racing, horror, fighting, MMO, puzzle
- **Engine implementation notes**: Unity (UI Toolkit/uGUI), Unreal (UMG/CommonUI), Godot, Phaser, Roblox, UEFN
- **5-step workflow** ending in a Hodent UX Audit (usability + engage-ability pass)
- **UI-specific playtest methods**: squint test, grayscale test, couch test, gamepad-only run, chaos frame test
- **Pre-ship checklist**: readability, input, feel, accessibility, platform, ethics
- **Cited bibliography** for justifying design decisions to a team

## Install

```bash
git clone https://github.com/byandresfe/game-ui-ux-pro-max.git
cp -r game-ui-ux-pro-max/game-ui-ux-pro-max ~/.claude/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/byandresfe/game-ui-ux-pro-max.git
Copy-Item -Recurse game-ui-ux-pro-max\game-ui-ux-pro-max $env:USERPROFILE\.claude\skills\
```

Or drop the `game-ui-ux-pro-max/` folder into your project's `.claude/skills/` so every collaborator gets it on clone.

## Usage

The skill auto-activates when your request matches game UI/UX work:

- *"Design the HUD for my top-down roguelike in Godot"* → full workflow: info hierarchy, genre conventions, engine notes
- *"Players say the pause menu feels clunky"* → Hodent UX Audit with rule-cited findings
- *"Hits don't feel weighty"* → feedback stack: hit-flash + hitmarker + damage numbers + hitstop, with juice discipline
- *"Get my game to AAA accessibility standards"* → grayscale pass, XAG subtitle standards, remapping, QTE alternatives
- *"Porting from PC to Switch and mobile"* → gamepad-first navigation, dynamic glyphs, safe zones, touch targets

Force it explicitly with `/game-ui-ux-pro-max` or "use the game ux skill".

## License

MIT
