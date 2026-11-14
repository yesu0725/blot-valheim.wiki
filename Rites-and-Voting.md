# Rites and Voting

A rite is a big world event the players pay for from the **pool**. There are two:

| Rite | Pool cost | Unlocked by defeating | What it does |
|---|---|---|---|
| **[Restock](Restock)** | **250** | **The Elder** (Black Forest) | Every looted dungeon, camp and ruin refills: chests, pickables, monsters |
| **[Regrowth](Regrowth)** | **750** | **Yagluth** (Plains) | Explored land without player buildings is generated again: trees, rocks, ore, locations |

- A rite spends **only its cost**; the rest of the pool stays for the next rite.
- The rites are independent: Regrowth doesn't need a Restock first, and either can be
  performed again whenever the pool can pay.
- "Defeated" means the boss has been killed on this server (the world's boss key is set) by
  anyone.
- When a rite becomes possible, everyone sees: `The gods will accept a Restock rite (pool 340).`
  This is announced once each time the pool fills up for it.

## Performing a rite

1. Go to any Obliterator and press **Left Shift + E** on its lever to open the **Rite panel**.
2. Find the rite. If something blocks it, the panel says what (`the pool holds 120/250`,
   `its boss has not fallen (defeated_gdking)`, `a rite is still running`…).
3. Press **Perform**, then **Confirm**. The panel reminds you: *If the vote passes this spends
   250 of the pool (340).*
4. A **vote** opens for everyone (below). Nothing is spent unless it passes.
5. When it passes, the cost leaves the pool, the rite starts, and it is announced in chat and
   on Discord with the vote tally.

You can also propose from chat: `/blot rite restock` or `/blot rite regrowth`.

**Who may propose:** any player whose account has offered at least **10 points** in total.

## The vote

| Rule | Default |
|---|---|
| Who votes | Every **online** player whose account has offered at least **10 points**. One vote per account. The proposer counts as **yes**. |
| How to vote | A **Yes / No / Later** window on your screen, or `/blot yes` / `/blot no` in chat |
| Passes | **More than half** of the eligible online players vote yes |
| Fails | No majority after **120 seconds**, or so many **no** votes that a majority is impossible |
| Alone | If you are the only eligible player online, it passes at once |
| Leaving | A player who disconnects is no longer counted |
| One at a time | Only one vote, and one rite, can run at a time |
| After a failed vote | The pool is untouched, and the proposer waits **10 minutes** to propose again |

"Later" hides the window; you can still vote in chat. The Rite panel shows the live tally
(`Vote on Restock: 3 yes / 1 no of 5`).

## After a rite

- The rite runs a few hundred objects per frame, so the server doesn't freeze.
- Places and zones **near players** wait until everyone has left them: up to 60 minutes for
  Restock, 30 for Regrowth. A waiting rite doesn't block the next vote.
- When it finishes, the result is posted: `Restock complete: 214 places refilled.`
- The first time each rite is performed, the world gets the key `blot_rite_restock` or
  `blot_rite_regrowth`, which quest mods such as ServerGuide can check.

Admins can perform a rite without a vote and without paying, and cancel a vote —
see [Admin Commands](Admin-Commands).
