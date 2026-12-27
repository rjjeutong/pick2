# Pick 2

Shedding card game as played in Cameroon (also known as Whot in Nigeria and huit americain; both
names sit under the title so people recognise it). Single file (`index.html`), no build step.
First version 2026-12-26: one player against 1 to 3 computer players. No online play yet.

- Repo: https://github.com/rjjeutong/pick2 (branch `main`, GitHub Pages, must stay public)
- Live: https://pocketgamehouse.com/pick2/ ; the home page tile is in the `rjjeutong.github.io` repo.

## Rules (Robert, 2026-12-26)

- 54 cards (two jokers). Cards to start: 5 by default, 4 to 7 in Settings (`pick2-cards`).
- Play the suit in force or the same number (same number changes the suit), or pick one card;
  picking ends the turn.
- 7 = next player picks 2; joker = picks 4. They stack and add up.
- Ace = next player misses a turn; aces stack.
- Jack goes on anything and commands a suit.
- A player down to one card warns the table: "check". The game announces it by itself.
- First with no cards wins.

Not confirmed by Robert (my choices): a 7 and a joker answer each other; with stacked aces the
player who cannot answer misses one turn per ace; a joker leaves the suit in force unchanged;
any card may be the last card.

## Code notes

- Movement (Robert, 2026-12-26: it must not look robotic): `play` flies the card from the
  player to the pile and `land` applies it; `drawFor` flies cards one by one from the bank to
  the player. `air` counts a card in flight, so deck + pile + hands + `air` is always 54.

- Text is in `STR` (English and French) through `L()`; language is `localStorage` `pgh-lang`.
- `window.__p2` exposes state for tests. The 54 cards must always be in deck + pile + hands.
- Do not name a top-level variable `top` (it is `window.top`; that broke the first build).
- Straight ASCII quotes only; accents in strings are written as `\u` escapes.

## Counts (2026-12-27)

`pghCount('pick2', key)`: `start` (player's first play or pick), `win`, `loss`. See the Ludo repo's `database.rules.json` (`stats`) and pocketgamehouse.com/stats.html. Cloudflare Web Analytics line before `</body>`.

## Next (asked by Robert, 2026-12-27)

- Online play with friends, like Draughts and Ludo: room code, invite link, names, rejoin after a
  dropped connection, rematch. Reuse the shared Firebase project and the patterns in the Ludo repo
  (rooms, rules in `Ludo/database.rules.json`). Not started.
- Sound was offered and not yet asked for.
