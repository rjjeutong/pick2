# Pick 2

Shedding card game as played in Cameroon (also known as Whot in Nigeria and huit americain; both
names sit under the title so people recognise it). Single file (`index.html`), no build step.
First version 2026-12-26 (against 1 to 3 computer players); online play with friends and two rule
changes 2026-12-28.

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
- After a joker, any card of the same colour may follow, not only the suit that was in force (Robert,
  2026-12-28). In the code `jk` holds that colour (`R` or `B`).
- The game does not stop at the first player out: it goes on until one player is left holding cards,
  the loser (Robert, 2026-12-28). `outOrder` is the finishing order, `players[p].out` the rank.

Not confirmed by Robert (my choices): a 7 and a joker answer each other; with stacked aces the
player who cannot answer misses one turn per ace; any card may be the last card; "the same colour" after a joker is
taken as the joker's own colour (one red joker, one black); a joker can still be played on anything.

## Code notes

- Movement (Robert, 2026-12-26: it must not look robotic): `play` flies the card from the
  player to the pile and `land` applies it; `drawFor` flies cards one by one from the bank to
  the player. `air` counts a card in flight, so deck + pile + hands + `air` is always 54.

- Text is in `STR` (English and French) through `L()`; language is `localStorage` `pgh-lang`.
- `window.__p2` exposes state for tests. The 54 cards must always be in deck + pile + hands.
- Do not name a top-level variable `top` (it is `window.top`; that broke the first build).
- Straight ASCII quotes only; accents in strings are written as `\u` escapes.

## Counts (2026-12-27)

`pghCount('pick2', key)`: `start` (player's first play or pick), `win` (out first), `mid` (out neither first nor last), `loss` (last one holding cards); online `start_online`, `end_online`. See the Ludo repo's `database.rules.json` (`stats`) and pocketgamehouse.com/stats.html. Cloudflare Web Analytics line before `</body>`.

## Online with friends (2026-12-28)

The two-people button in the header opens Create / Join (name, 4-digit code, invite link `?room=1234`,
2 to 4 players, the creator starts the game). Same Firebase project as Draughts and Ludo, anonymous
sign-in; the Firebase scripts are loaded only when the player opens that screen.

- Room: `rooms/p2-<code>` with `host`, `status` (waiting | playing | abandoned), `seats/<uid>`,
  `game` (id, seed, players, cards, wins, first), `acts/g<id>/<n>` (one action per number), `presence/<uid>`, `left/<uid>`.
- Nothing but the seed and the actions is stored. Every device runs the same engine: it deals from
  the seed (`rnd`, a seeded generator online; never use `Math.random` for anything that changes the
  game) and applies the actions in order (`perform`). `me` is this device's index in `players`
  (0 in a local game); never assume the person is player 0.
- An action is written with a transaction on its number, so two devices can never both write
  action n. `netPump` applies the next action when the engine is waiting (`ready`).
- Reload or rejoin: the room code is kept in `localStorage` `pick2-room`; `netStart` replays the
  whole log with no movement (`instant`), then goes on live.
- A player who left, or has been offline 15 seconds, is played by the host's device with the computer
  player (`netSub`). The host leaving closes the room for everyone. Rematch: the host starts the next
  game with whoever has not left.
- No Firebase rules change was needed: rooms not starting with `ludo-` are open to any signed-in
  player (as for Draughts). The hands can be worked out from the seed by someone who reads the
  database: fine between friends, not for strangers. Tightening this means new rules in
  `Ludo/database.rules.json`, published with Robert's yes.
- Counters: the host counts `start_online` and `end_online`.
- Tested 2026-12-28 with three headless browsers against the real database (create, join by link,
  reload and rejoin, a player leaving, a player offline, rematch, host closing). Not yet played by
  people on phones. No chat.

## Next

- Sound was offered and not yet asked for.
- Robert has not yet confirmed that "same colour" after a joker means the joker's own colour.

## Turn order (2026-12-29)

Robert: "we need to know somehow who plays after who. there needs to be some sort of visual to show that."
Play goes clockwise on screen (you, left, top, right). `drawOrder(order,cur,next)`, called at the end of the render
function, draws thin arrows in `#order` (an SVG under the seats) from each player to the one who plays after; the arrow
leaving the current player is lit and moving, the next player carries a "Next" tag (`.nxt`), and `#meTag` at the
bottom of the table stands for you ("You are next" when it is). Nothing is drawn with two players.
Players who are out are left off the ring.
