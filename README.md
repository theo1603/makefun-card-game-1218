[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/theo1603/makefun-card-game-1218/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/theo1603/makefun-card-game-1218/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

# Emberfall Duels — a three-lane card duel

An original, complete card game that plays offline in a desktop browser from its own
static files. You are the Dawn Duelist; across the table sits the Ash Duelist, a
lane-aware AI rival. Build mana each round, play Ember / Tide / Thorn / Star creatures
and spells into three lanes, and bring the rival banner from 20 life to zero before
yours falls.

## How to play

- Click a hand card (or press **1–8**), then a glowing lane (**Q / W / E**).
  Targeted spells ask you to pick a creature or hero.
- Click a green-outlined creature to attack across its lane. Defenders strike back;
  an empty lane means direct hero damage. **Space** ends your turn, **M** mutes.
- Keywords: **SWIFT** attacks the turn it lands · **GUARD** must be struck before the
  hero · **PIERCE** sends excess damage through to the hero · **DRAW** refills your hand.
- Armor soaks hero damage first. An empty deck deals growing fatigue damage.
- Three difficulties on the title screen (rival at 16 / 20 / 24 life), a live duel
  log, synthesized WebAudio sound, victory and defeat screens with duel stats.

Every card shows its mana cost (blue gem), suit by colour and shape
(▲ Ember, ≈ Tide, ❧ Thorn, ★ Star), attack (orange) and health (red) — readable
at a glance, even as a thumbnail.

## Run it

Open `game/index.html` in desktop Chrome, or serve the folder:

```sh
node serve.ts        # then open http://localhost:8080
```

No network, no libraries, no build step: the whole game is one static HTML file
with inline CSS and JavaScript.

## Hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/` to the
output directory and writes `dossier.json` with the vendored make.fun library.

## Screenshots

| Title | The table, round 6 |
|---|---|
| ![Title screen](screenshots/1-title.jpg) | ![Mid-duel table](screenshots/2-table.jpg) |
| **Victory** | **Defeat** |
| ![Victory screen](screenshots/3-victory.jpg) | ![Defeat screen](screenshots/4-defeat.jpg) |

## License

MIT — see [LICENSE](LICENSE).
