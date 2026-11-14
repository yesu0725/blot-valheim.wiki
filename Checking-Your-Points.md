# Checking Your Points

There are two kinds of points:

| Number | Whose | Goes up | Goes down |
|---|---|---|---|
| **Pool** | The whole server | Every offering | When a rite is performed: by that rite's cost |
| **Offered** (realm total) | The whole server | Every offering | Never — it drives the [blessings](Blessings) |
| **Your total** | Your account | Your offerings | Never — 10+ lets you propose and vote on rites |
| **Today** | Your account | Your offerings | Back to 0 each day — the [daily limit](Making-Offerings#the-daily-limit) |

## 1. Hover over the Obliterator's lever

Look at the lever of any Obliterator. Under the normal text you see:

```
Blot - pool 340  |  Restock ready  |  Regrowth 340/750
Your offerings today: 120/200
[Left Shift + E] Rites
```

Each rite shows one of:

| Shown | Meaning |
|---|---|
| `ready` | The pool can pay for it and its boss has fallen |
| `340/750` | Its boss has fallen; the pool has 340 of the 750 it costs |
| `sealed` | Its boss has not been defeated yet |

## 2. Open the Rite panel

Press **Left Shift + E** on the lever (Left Alt + E works too; on a gamepad, the game's
alt-interact buttons). The panel looks like a chest window and shows:

- **Pool** and **Offered** (the realm total).
- **Your offerings**: your total and how much of today's limit you used.
- Each **rite** with its cost and what is still blocking it, and a **Perform** button.
- The **blessings** running now and how long they have left.
- The open **vote**, if there is one.

Close it with **Esc** or the **Close** button. You can drag it around the screen.

## 3. Commands

Type these in chat with a `/` in front, or in the F5 console without it.

| Command | Shows |
|---|---|
| `/blot me` | Your name and account, **your total offered**, and today's use of the limit (`today: 120/200`) |
| `/blot status` | The pool, the realm total and when the next blessing comes, each rite's cost, gate and what blocks it, the running blessings, the open vote and any rite still running |

Example `/blot status`:

```
Blot - pool 340, offered 820 (next blessing at 900)
  Restock   cost   250  gate defeated_gdking open  -> READY
  Regrowth  cost   750  gate defeated_goblinking open  -> the pool holds 340/750
  blessing Odin's Insight: 1 h 12 min left
```

## 4. Chat and Discord

- Every offering's result goes to your chat.
- Every blessing, every rite that becomes ready, every vote and every performed rite is
  announced in chat for everyone, and on the server's Discord if it has one.
