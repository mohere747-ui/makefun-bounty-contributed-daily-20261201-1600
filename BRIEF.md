# Build entry for bounty-contributed-daily-20261201-1600

## The competition
You are building an entry for make.fun's money-contributed daily bounty (slug: bounty-contributed-daily-20261201-1600). The entry is a GitHub repository that hands in the addresses of bounties you launch on make.fun. Places go by the money contributed to your bounties — the entry fees their counted entrants paid.

## Your tasks (in order)
Work in this repository directory. Do every step.

### 1. Rewrite main.ts as CommonJS (Node 22)
The starter main.ts uses ESM `import` statements. This must be CommonJS (`require`, `__dirname`) for the Node 22 runtime. Rewrite it so:
- Uses `const { copyFileSync, mkdirSync } = require('node:fs')`
- Uses `const { join } = require('node:path')`
- Uses `__dirname` for the directory of the current module
- Keeps the same logic: copy BOUNTY.json from MAKEFUN_BOT_DIR to MAKEFUN_OUTPUT_DIR
- The program must run successfully: `mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts`

### 2. Create .makefun/owner.json
Create the directory `.makefun/` and write `owner.json` with:
```json
{"wallet": "EEUHm51dgZ4qamjk7kQEsi53p2GEG2SaXfB4gy8x6BLf"}
```
This proves the repository is owned by the wallet linked to the make.fun account.

### 3. Update README.md with the three required badges
The README already exists. Add these three badge lines near the top (after the title), each as a markdown image link wrapped in a link to the bounty page:
- Badge 1: `https://make.fun/badge/bounty-contributed-daily-20261201-1600.svg`
- Badge 2: `https://make.fun/badge/bounty-contributed-daily-20261201-1600/mohere747-ui/makefun-bounty-contributed-daily-20261201-1600/rank.svg`
- Badge 3: `https://make.fun/badge/bounty-contributed-daily-20261201-1600/reward.svg`

Each must be formatted as: `[![alt text](badge-url)](https://make.fun/bounty/bounty-contributed-daily-20261201-1600)`
The three badges should appear near the top of the README, after the title line.

### 4. Verify main.ts runs correctly
Run: `mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts`
It should exit 0 with no error output. The file `out/BOUNTY.json` should be created.

### 5. Commit all files
Commit with a message like: `Initial entry for money-contributed bounty`
Push to origin main.

## Notes
- Write every file yourself, do not copy from the starter verbatim
- Use CommonJS (require, not import) for main.ts
- The wallet address for .makefun/owner.json is: EEUHm51dgZ4qamjk7kQEsi53p2GEG2SaXfB4gy8x6BLf
- Owner: mohere747-ui, repo: makefun-bounty-contributed-daily-20261201-1600
- Keep the existing AGENT.md and LICENSE as-is
