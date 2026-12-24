# Ruletka

A browser roulette game with a 3D wheel, two wheel layouts, three game modes, and player profiles with history, statistics and a leaderboard. It runs entirely in the browser: there is no backend, and all progress is saved in `localStorage`. The game uses virtual coins only.

The interface is in Polish. This README is in English and gives the Polish on-screen names where they help.

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [How to play](#how-to-play)
- [Game rules](#game-rules)
- [Architecture](#architecture)
- [Saved data](#saved-data)
- [Changing the game](#changing-the-game)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)

## Features

- 3D wheel rendered with Three.js, with a camera and layout that adapt to phones and desktops
- European (single zero) and American (0 and 00) roulette
- Three modes: standard, a rare high-paying golden sector, and a mode where players buy bonuses that change the odds
- Several player profiles in one browser, each with its own balance and history
- Session statistics, round history and a top 5 of the highest balances
- Sound effects with a mute button
- Shortened animations when the system asks for reduced motion

## Tech stack

| Area      | Technology                                               |
| --------- | -------------------------------------------------------- |
| Language  | TypeScript 6                                             |
| UI        | Vue 3 (`<script setup>` components)                      |
| State     | Pinia, with `pinia-plugin-persistedstate` for saved data |
| 3D        | Three.js                                                 |
| Animation | GSAP, `@hiseb/confetti`                                  |
| Styling   | Tailwind CSS 4                                           |
| Icons     | Lucide                                                   |
| Tooling   | Vite 8, ESLint 10, Prettier 3, vue-tsc, pnpm             |

## Getting started

You need:

- **Node.js** 22.13 or newer in the 22 line, or 24 and newer
- **pnpm** ([installation guide](https://pnpm.io/installation))
- a browser with WebGL and JavaScript enabled

```bash
git clone https://github.com/Marcos10PL/roulette.git
cd roulette
pnpm install
pnpm dev
```

Open the address Vite prints, by default [http://localhost:5173](http://localhost:5173). There are no environment variables or databases to set up.

For VS Code, the repository recommends the Vue (Volar) and Prettier extensions.

## Scripts

| Command             | What it does                                               |
| ------------------- | ---------------------------------------------------------- |
| `pnpm dev`          | Starts the development server with hot reload              |
| `pnpm build`        | Type-checks the project, then builds it into `dist/`       |
| `pnpm preview`      | Serves the contents of `dist/` locally (run `build` first) |
| `pnpm lint`         | Runs ESLint                                                |
| `pnpm format`       | Formats the source files with Prettier                     |
| `pnpm format:check` | Checks formatting without changing files                   |

There is no automated test suite. Before committing, run `pnpm lint` and `pnpm build`.

## How to play

1. Enter a name. A new player starts with 1000 coins; an existing name (upper and lower case are treated the same) resumes that profile.
2. Pick the wheel (_Europejska_ or _Amerykańska_) and the game mode at the bottom of the screen.
3. Press **Graj!**, choose a chip (1, 5, 10, 50, 100 or 500) and click the table to place bets. Clicking the same field again adds to the bet.
4. Press **Kręć!** to spin. In the _Kontrola_ mode the button says **Dalej** and opens the bonus shop first.
5. When the wheel stops, the round is settled and added to the history.

If the balance drops to zero, it is reset to 1000 coins and the game continues.

## Game rules

### Bets

| Bet                                   | Standard payout |
| ------------------------------------- | --------------- |
| Single number, including 0 and 00     | 35:1            |
| Dozen (_tuzin_) or column (_kolumna_) | 2:1             |
| Red / black, even / odd, 1–18 / 19–36 | 1:1             |

A winning bet also returns its stake. Zeros lose every bet except a bet on that exact number.

### Modes

**Standardowy** is classic roulette: every pocket has the same chance.

**Złoty sektor** marks six golden pockets around zero. Together they come up in 3% of spins, and a straight bet on one of them pays 195:1. Other single numbers, including zero, pay 30:1; the remaining bets pay as usual.

| Wheel    | Golden pockets        |
| -------- | --------------------- |
| European | 35, 3, 26, 32, 15, 19 |
| American | 35, 14, 2, 28, 9, 26  |

**Kontrola** uses standard payouts and sells bonuses (_bonusy_) that last one round. Several can be combined. Prices are a share of the stake, rounded up to a whole coin.

| Bonus       | Effect                                                             | Price                    | Available when                      |
| ----------- | ------------------------------------------------------------------ | ------------------------ | ----------------------------------- |
| Magnes      | The number you bet on gets 1.5 times its normal weight in the draw | 50% of that number's bet | Exactly one single number is bet on |
| Blokada zer | Zeros cannot come up                                               | 7% of the total stake    | There is no bet on a zero           |
| Połowa koła | A random half of the wheel is excluded                             | 2% of the total stake    | Always                              |

The excluded half is chosen after the bets are locked in, so it cannot be used to pick better bets.

### Expected return

This is the average share of coins spent that comes back to the player over many rounds, calculated from the pocket weights in the code. Rounding of bonus prices is ignored.

| Situation                                  | European    | American    |
| ------------------------------------------ | ----------- | ----------- |
| Standard mode, any bet                     | 97.3%       | 94.7%       |
| Złoty sektor, golden number                | 98.0%       | 98.0%       |
| Złoty sektor, other number                 | 97.0%       | 94.0%       |
| Złoty sektor, all other bets               | 89.0–104.8% | 78.8–101.5% |
| Kontrola, number with Magnes               | 96.0%       | 93.5%       |
| Kontrola, any allowed bet with Blokada zer | 93.5%       | 93.5%       |
| Kontrola, any bet with Połowa koła         | 95.4%       | 92.9%       |

In _Złoty sektor_, dozens, columns and outside bets keep their standard payouts although the golden pockets rarely come up. A few of them therefore return slightly more than 100%, for example the first dozen on the European wheel.

## Architecture

### Directory structure

```text
public/               sounds, fonts and favicon
src/
├── main.ts           app entry: Vue, Pinia, persistence
├── App.vue           switches between the start and game screens
├── style.css         Tailwind, design tokens (@theme), fonts
├── components/
│   ├── betting/      table, chips, bonus shop
│   ├── game/         wheel container, player bar, controls, notices
│   ├── settings/     wheel and mode selection
│   ├── stats/        history, leaderboard, side panels
│   ├── shared/       small game-specific pieces used in several places
│   └── ui/           generic building blocks (Button, Modal, Card...)
├── composables/      logic shared by components, including the round flow
├── stores/           Pinia stores
├── utils/            pure game logic, statistics and formatting
├── three/            3D scene, wheel model and wheel texture
├── animations/       GSAP animations
├── directives/       v-stagger and v-grow entrance animations
├── const/            game configuration
└── types/            shared TypeScript types
```

### Layers

- **Game logic** (`utils/`) has no Vue code. `createGame` combines a wheel and a mode into one `Game` object holding the pockets, their weights, the bets and the payouts.
- **State** (`stores/`) holds the player, the current bets, the settings and the history. `settings` exposes the current `Game`; `round` validates bets and settles rounds.
- **3D** (`three/`) only displays the wheel. It receives a `Game` and the index of the winning pocket, and knows nothing about bets or balances. The `wheel` store connects it to the rest of the app.
- **Components** read from the stores and call their actions.

### What happens in a round

[`usePlayRound`](src/composables/usePlayRound.ts) runs the whole sequence:

1. `startRound` freezes the game, bets, bonuses and total cost, so nothing can change mid-spin.
2. `applyBoosts` adjusts the pocket weights for the bonuses that were bought.
3. The wheel marks the pockets covered by bets and dims the excluded ones.
4. `drawWinningIndex` picks the winner. Think of each pocket as holding a number of raffle tickets equal to its weight; one ticket is drawn at random.
5. The wheel spins to that pocket. The result is known before the animation starts, so the animation never affects it.
6. `finishRound` calculates the winnings, updates the balance and adds the round to the history.
7. The result notice, sound and, after a win, confetti are played.

The draw uses `Math.random()`, which is fine for a game with virtual coins but not for real gambling.

## Saved data

| `localStorage` key  | Contents                                                    |
| ------------------- | ----------------------------------------------------------- |
| `roulette-profiles` | Players, their balances and best results, the active player |
| `roulette-history`  | Up to 200 most recent rounds per player                     |
| `roulette-settings` | Selected wheel and mode                                     |

- Data stays in one browser on one device. The leaderboard compares only the profiles saved there.
- Switching players keeps the profile. The bin icon permanently deletes the active player with their history.
- Open the game in one tab at a time: tabs do not synchronise and can overwrite each other's data.
- Bets in progress and the mute setting are not saved. Reloading during a spin cancels the round without charging the stake.

To erase everything, run this in the browser console on the game's page and reload:

```js
Object.keys(localStorage)
  .filter((key) => key.startsWith('roulette-'))
  .forEach((key) => localStorage.removeItem(key))
```

## Changing the game

Most settings are in [`src/const/index.ts`](src/const/index.ts):

| To change                               | Edit                                |
| --------------------------------------- | ----------------------------------- |
| Starting balance                        | `START_BALANCE`                     |
| Chip values                             | `CHIPS`                             |
| Mode names, descriptions and payouts    | `MODES`                             |
| Golden pockets and their chance         | `GOLDEN_POCKETS`, `GOLDEN_SECTOR`   |
| Bonus prices and the strength of Magnes | `BOOSTS_PRICE_PERCENT`, `MAGNET`    |
| Sounds and their volume                 | `SOUNDS` (files are in `public/`)   |
| History and leaderboard length          | `HISTORY_LIMIT`, `LEADERBOARD_SIZE` |

Colours and fonts are design tokens in the `@theme` block of [`src/style.css`](src/style.css). The 3D wheel reads its colours from the same tokens. Camera distances are in [`src/three/constants.ts`](src/three/constants.ts).

Payouts, chances and bonus prices depend on each other, so recalculate the expected return after changing any of them. The mode descriptions also repeat some values as plain text.

## Deployment

The build is a set of static files, so any static host works:

```bash
pnpm install --frozen-lockfile
pnpm build
```

Publish the contents of `dist/`. No server code or redirect rules are needed.

If the game will not be at the root of the domain (for example `example.com/roulette/`), set the path in `vite.config.ts` before building:

```ts
export default defineConfig({
  base: '/roulette/',
  plugins: [vue(), tailwindcss()],
})
```

Saved data belongs to the site's address, so moving the game to another domain starts players from scratch.

## Troubleshooting

**The build warns that a chunk is larger than 500 kB.** This is expected. The app ships as one JavaScript file of about 760 kB (220 kB gzipped), and the build still succeeds.

**The wheel does not appear.** Check that WebGL and hardware acceleration are enabled in the browser.

**Animations are almost instant and the wheel does not turn when idle.** The operating system is set to reduce motion, and the game respects that setting.
