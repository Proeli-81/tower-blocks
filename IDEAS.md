# Ideas backlog

Game ideas for the hub. Move an idea to **In progress** when it gets its own
`your-game.html` file, and to **Released** once it is linked from `index.html`.

## Released

- **Tower Blocks** (`tower-blocks.html`) — stacking game with combos, golden and slow-mo blocks, 3 difficulties.
- **Hex-Hex** (`hex-hex.html`) — hex sliding puzzle with guaranteed-solvable generated levels.

## In progress

- _(none yet — pick something from the ideas below)_

## Ideas

- Hex-Hex colour scheme (done): all arrows share one colour; each arrow direction has one fixed body colour (`SCHEMES[scheme].dirTiles[dirIdx]`, order E/NE/NW/W/SW/SE), so same-direction tiles always look identical. Rule: the arrow colour and the direction-body palette are coupled per scheme — white arrows ↔ light bodies, very dark arrows ↔ dark bodies, halo = opposite tone; whenever the arrow colour changes, the body palette must change with it to match the theme. Future: pick the scheme per difficulty or level range (e.g. `schemeName = diff` or by level), maybe a scheme picker in the HUD.
- _Add the next idea here — one line each: genre, core mechanic, why it's fun._
