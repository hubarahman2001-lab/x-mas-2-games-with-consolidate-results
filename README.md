**Live:** https://hubarahman2001-lab.github.io/x-mas-2-games-with-consolidate-results/

# Jingle Jam: Cookie Rush and Reindeer Race, played in rounds

Two Christmas party games for the office, played on one big screen with everyone joining on their phone. This is a copy of the two phone games from [Xmas-games](https://github.com/hubarahman2001-lab/Xmas-games), with rounds and a combined result added. The games look and play the same as there. The changes to play: Cookie Rush cookies come out faster, and you pick 3 rounds to 15 points or 1 round to 50.

## The games

- **Cookie Rush** (`cookie/`): up to 60 phones in 3 teams (Gingerbread, Sugarplum, Peppermint). Each player gets a cookie shape. When the oven pops out your shape, tap fast: 3 points within 0.8 seconds, 2 within 1.5 seconds, 1 after that. A wrong tap or a tap on a burnt cookie costs your team half a point. Every game has at least one burnt cookie, in a random round at a random moment (and sometimes more). Two ways to play, picked in the lobby: **15 points, 3 rounds** or **50 points, 1 round**. A cookie stays out for 2 seconds, and a new one comes about every 3.5 seconds.
- **Reindeer Race** (`reindeer/`): up to 60 phones in 4 teams (Dasher, Comet, Blitzen, Cupid). Tap your phone as fast as you can to push your team's reindeer to the finish.

## Rounds and the combined result

1. Open a game on the big screen. Everyone scans the code and joins a team.
2. **Cookie Rush:** in the lobby, pick **15 points, 3 rounds** or **50 points, 1 round**, then press Start baking. **Reindeer Race:** play as many rounds as you like.
3. After each round, the results card shows that round's winner and the running total, with **Bake round 2** / **Race round 2** (same teams, next round) and **End game**. After the last Cookie Rush round the button says **Final results**. The teams stay the same. Anyone who joins late goes into the smallest team.
4. Press **End game** to see:
   - the overall winner and a podium of the totals
   - a team table with each team's result in every round and the total
   - a player table with what each person scored in every round and their total (it scrolls when there are many players)
   - **Certificates** for the whole game: the Champion Team, plus the top 3 players
   - **New game**: Reindeer Race starts again from round 1 with the same players; Cookie Rush goes back to the lobby (same players and teams) so you can pick 3 rounds or 1 round again
5. Every phone shows its team's overall place.

How the totals work:

- **Cookie Rush:** each team's round points are added up. Equal totals go to the team that won more rounds. A player's own points are 3, 2 or 1 for each tap on their shape, minus 0.5 for each wrong tap.
- **Reindeer Race:** each race gives points by place: 1st 4, 2nd 3, 3rd 2, 4th 1. Equal points go to the team with more wins, then to the team that covered more distance. A player's number is their taps.

The pause menu (round button next to the home button, or Esc) works as before. On the End game screen, **Play again** starts a new game.

## Before the party

- The big screen and the phones need internet. Phones join by scanning the code on screen.
- `Open-Jingle-Jam.bat` opens this site in Chrome with sound allowed from the start.
- Turn the TV volume up. Every game has carols and a sound button in the corner.

## Copyright

© 2026 Huba Rahman. All rights reserved. Do not copy, reuse or sell. See `LICENSE`.
