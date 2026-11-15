# FAQ and Troubleshooting

## Offerings

**I burned trophies and got 0 points.**
- Check the message: *"The gods are sated today"* means you hit the [daily limit](Making-Offerings#the-daily-limit).
- Items spawned with cheats score 0.
- Was it you who pulled the lever, within 15 m? Points go to the player who pulls it.
- A boss trophy you offered before scores only 1.

**My friend put the trophies in, I pulled the lever. Who gets the points?**
You do — the player who pulls the lever.

**Do my alt characters get their own daily limit or their own boss offerings?**
No. Everything belongs to your account, shared by all your characters.

**Do the points from my single-player world count on the server?**
No. Every world keeps its own record. A dedicated server only uses its own points and its own
list of offerings; your own game's files are only used for worlds you host.

**Does it matter which Obliterator I use?**
No. Every Obliterator on the server feeds the same pool.

**I burned something I wanted to keep.**
The Obliterator destroys everything in it, as in vanilla. Blót can't bring it back.

## Blessings

**A milestone passed but nothing happened.**
- An on/off blessing (Bifrost Hour, Valkyrie's Grace, Truce of the Gods) does nothing if the
  server already has that world modifier on.
- Check `/blot status` for the next milestone.

**Why does my blessing timer not move?**
Timers only count while at least one player is online — that's on purpose.

## Rites

**The Rite panel doesn't open.**
Press **Left Shift + E** on the **lever** of the Obliterator, not the box (Left Alt + E works
too). Plain **E** burns.

**Perform is greyed out.**
The panel says why under the rite: the pool is short, the boss hasn't fallen, a vote or a rite
is already running, or you haven't offered 10 points yet.

**The vote popup didn't show for me.**
Only online players who have offered at least 10 points can vote.

**Restock didn't refill a dungeon.**
- A player-built object inside it (even one workbench or chest) skips it.
- Someone was within 300 m: it waits until everyone has left, for up to 60 minutes.
- Some places are on the skip list (Start Temple, trader, Hildir, Bog Witch).

**Regrowth deleted my stuff on the ground.**
Only zones with nothing player-built, no tame and no tombstone in or next to them are regrown,
and everything left in them goes. Keep items in chests inside your base.

**The server stutters during a rite.**
Lower `maxZdoOpsPerFrame` (default 500) in the [settings](Configuration).

## Server

**Players can't join after I updated Blót.**
- Everyone needs the same Blót version as the server.
- With ServerGuard's allowed-mods list, update Blót's SHA-256 in `allowed_mods.yaml`.

**I edited `offerings.yaml` but nothing changed.**
- Edit the **server's** file (`BepInEx/config/Blot/offerings.yaml` on the server). Players'
  own copies are only used for worlds they host.
- Look for `offerings.yaml has a mistake` in `blot log` or the server log: the server keeps the
  last good list until the file is fixed.
- Use the prefab name (`TrophyBoar`), not the in-game name ("Boar Trophy").

**How do I reset the points?**
Stop the server and delete `BepInEx/config/Blot/<world id>/state.yaml` (pool, realm total,
blessings) and `contributions.yaml` (every player's total). `blot points set 0` only empties
the pool.

**Where are the logs?**
`BepInEx/LogOutput.log` on the server (offerings, rites, blessings), and `blot log` in game
(admins).
