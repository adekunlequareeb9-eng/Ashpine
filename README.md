# Ashpine

A playable 3D story-and-management game set in **Lantern Ward**, a fictional modern city. You are 19, you legally own **Ashpine**, a tea-and-herb trading house with a real martial training hall, and the mentor who handed it to you six months ago is gone.

**Play it live:** https://ashpine.vercel.app

![Friday morning](screenshots/friday-morning.png)
![Quay Stairs](screenshots/quay-stairs.png)

## What you do

Time only moves while you are playing, and the game never skips time while you are away. Each day you balance the shop, the hall, and the four friends who live and work in the house.

- **Run the house.** Settle a supplier's price demand in the ledger. You can pay the increase, give him exclusivity for the season, or switch to a cheaper blend. Each choice changes cash, the week ahead, and how the house feels about you.
- **Talk to people.** Branching dialogue with your four friends and the people who come to the door. What you say changes how close each friend is to you (their "regard": Strained, Wary, Steady, Close).
- **Train and spar.** Practise the Ash Breath to build form, breath, and insight, then spar with Ren in real-time combat: light and heavy attacks, blocking, dodging, and a stamina bar.
- **Rank up.** Public martial ranks are shown from Martial 1 to 4. Higher ranks need enough form, breath, and insight, so grinding alone will not get you there.
- **Investigate.** Look through the locked study, follow a card left at the gate, and decide whether to receive the visitor, refuse, or walk to the address on the card.
- **Keep a journal.** Important moments are written to an in-game journal, and every chapter closes with notes that reflect your choices.

The story runs over two chapters (Thursday evening into Friday morning), with an epilogue that changes depending on what you decided.

## Features

- Real-time 3D scene built with Three.js: custom character rigs with walking, striking, blocking, dodging and stun animations, name plates, and a lit world layout
- Character creator (name, presentation, pronouns, skin tone)
- Large branching dialogue system with per-line effects on stats, cash, flags and relationships
- Objective tracker that updates as you make decisions
- Combat simulation with its own timing, hit points and stamina
- Save and load that restores the exact in-game minute, stored in the browser (`localStorage`)
- In-game audio and a heads-up display with context prompts
- Responsive layout that works on laptop and phone screens
- Deployed on Vercel

## Tech stack

| Area | Tools |
|---|---|
| Framework | React 19, TanStack Start, TanStack Router, TanStack Query |
| Language | TypeScript |
| 3D | Three.js (with CSS2D name plates) |
| State | Zustand |
| UI | Tailwind CSS v4, Radix UI, Lucide icons, Recharts |
| Build | Vite 8, Nitro |
| Validation | Zod |
| Quality | ESLint, Prettier, TypeScript type checks, Node test runner |
| Hosting | Vercel |

## Project structure

```
src/
  game/
    GameApp.tsx      Main game screen, menus and overlays
    GameCanvas.tsx   Three.js canvas and render loop
    store.ts         Game state, saves and actions
    simulate.ts      Movement and combat simulation
    dialogue.ts      Conversation scripts and branches
    objectives.ts    Objectives, ranks and chapter notes
    characters.ts    Character rigs, looks and animations
    world.ts         Scene, props and lighting
    layout.ts        Building and street layout
    types.ts         Save format and shared types
    audio.ts         Sound
  routes/            App routes (TanStack Router)
  components/        Shared components
screenshots/         Images used in this README
scripts/             Build and test helper scripts
server/              Server entry for hosting
```

## Run it locally

You need Node.js 22 or newer.

```bash
git clone https://github.com/adekunlequareeb9-eng/Ashpine.git
cd Ashpine
npm install
npm run dev
```

The dev server starts at http://localhost:8080.

Other useful commands:

```bash
npm run typecheck   # TypeScript checks
npm run lint        # ESLint
npm test            # unit tests
npm run format      # Prettier
```

## Saves

Progress is stored in your browser under the key `ashpine.v1`. Clearing site data removes it. There are no accounts and no server-side storage.

## Built with

Ashpine was built with AI-assisted tooling (xAI's Grok App Builder). `AGENTS.md` and the `.grok/` folder are that tool's workspace configuration.

## Status

Playable through chapter two. More chapters are planned.
