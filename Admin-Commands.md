# Admin Commands

**Who is an admin:** the host of a single-player or hosted world, anyone in the server's
vanilla `adminlist.txt`, and ServerGuard staff (with ServerGuard 2.2+).

Run them in chat with `/` (`/blot status`) or in the F5 console without it. Every admin command
except `status` and `log` is posted to the admin Discord channel.

## Admin commands

| Command | What it does |
|---|---|
| `blot points add <n>` | Adds n to the pool **and** to the realm total (so it can start blessings). A negative n only lowers the pool |
| `blot points set <n>` | Sets the pool to n (the realm total is unchanged) |
| `blot perform <rite>` | Performs Restock or Regrowth now: no vote, **nothing taken from the pool**. The boss must have fallen |
| `blot perform <rite> force` | The same, even if the boss hasn't fallen |
| `blot vote cancel` | Closes the open vote as failed (the pool is untouched) |
| `blot bless` | Lists the blessing ids |
| `blot bless <blessing> [minutes]` | Starts a blessing (default length if no minutes are given) |
| `blot bless end <blessing>` | Ends a running blessing and restores the modifier |
| `blot reload` | Reloads `offerings.yaml` and `blessings.yaml` now and shows what was loaded. Rarely needed: the server picks up saved changes by itself within seconds |
| `blot log [n]` | The last n lines (default 15, up to 40) of the Blót log: rites, blessings, votes |

Blessing names are forgiving: `odins_insight`, `Odin's Insight`, `odin` and `truce` all work, as
long as the start of the name is unique.

`blot status` shows admins one more line: whether ServerGuard is present and whether the world
is dedicated or local.

## Test commands

For trying things out on a test copy of the world. Each one runs the same code as the real
event. `blot test` alone lists them.

| Command | What it does |
|---|---|
| `blot test offer <prefab> [count] [player] [dry]` | Scores items as if burned (points, daily limit, the once-per-boss rule, milestones). `dry` = show the score only |
| `blot test cap reset [player]` | Clears a player's daily limit for today |
| `blot test bless <blessing> <minutes>` | Starts a blessing |
| `blot test bless end <blessing>` | Ends one (and rolls the modifier back) |
| `blot test bless tick <minutes>` | Fast-forwards every blessing timer |
| `blot test milestone` | Grants the next milestone blessing |
| `blot test vote <rite> [yes\|no\|- …]` | Opens a vote with simulated voters: one per `yes`, `no` or `-` (eligible, hasn't voted) |
| `blot test vote timeout` | Ends the open vote as if time ran out |
| `blot test restock [zone \| radius <m>] [dry]` | Runs Restock around you only (default 64 m; `zone` = 40 m). Players nearby are ignored in a test. `dry` = count only |
| `blot test regrowth [zone \| radius <m>] [dry]` | Runs Regrowth around you only, the same way |
| `blot test discord` | Posts one sample of every announcement, marked `[TEST]` |

Use the `dry` versions first: a real Restock or Regrowth test changes the world.
