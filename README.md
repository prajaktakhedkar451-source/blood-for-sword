# Blood for Sward

A 2D side-scrolling action game in the spirit of Contra, but with sword and shield instead of guns. Five stages, five bosses. It is a single HTML file with no install and no dependencies: open `index.html` in a browser, on desktop or phone.

## Stages and bosses

| # | Stage | Boss |
| --- | --- | --- |
| 1 | Whispering Forest | Moss Behemoth |
| 2 | Bone Catacombs | Skeleton Lord |
| 3 | Sunscorched Ruins | Sand Golem |
| 4 | Frozen Keep | Frost Troll |
| 5 | Volcano Gate | Demon God (two phases, with a cutscene between them) |

## Features

- Sword slash, hold-to-block shield, and a timed **parry** (tap block just before a hit).
- XP and levels: more health, longer reach, faster power charging.
- Three charged powers: Whirlwind, Flame Wave, Aegis. Boss kills upgrade them.
- A stolen boss power (P) from the last boss you beat.
- Each boss has its own moves, and each arena has a hazard you can lure the boss into.
- Easy / Normal / Hard, remembered between visits.
- A Controls button on the title screen with keyboard and mobile layouts.

## Controls

**Keyboard:** A/D or arrows move, W/Up/Space jump, J slash, K block (tap just before a hit to parry), U/I/O powers, P stolen boss power, Enter start or skip cutscene, 1/2/3 difficulty on the title screen.

**Mobile:** on-screen buttons for move, jump, slash, block, powers and boss power. Tap the screen to start, retry or skip a cutscene.

## Play online with GitHub Pages

1. Push these files to a repository.
2. In the repository go to Settings, then Pages.
3. Under "Build and deployment" choose "Deploy from a branch", branch `main`, folder `/ (root)`.
4. After a minute the game is at `https://<your-username>.github.io/<repository-name>/`.

## Files

- `index.html`: the whole game. Make all changes here.
- `.nojekyll`: tells GitHub Pages to serve the file as it is.

## Status

The game runs, but difficulty and boss balance are not fully playtested. Tuning is expected.
