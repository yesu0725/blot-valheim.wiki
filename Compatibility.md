# Compatibility

Blót changes no game files and adds no items or pieces. It reads what burns in the
Obliterator, sets world modifiers for blessings, and rebuilds world objects for the rites.

| Mod | How they get along |
|---|---|
| **Dvergr Expanded** | Its companion ritual at the Obliterator never scores, and wisps or totems are not offerings. Companions protect their zone from Regrowth |
| **Biome Lords** | Lord trophies are offerings ([Offering Points](Offering-Points#biome-lords--full-value-once-per-player)). Biome Lords' own permanent "Blessings" are separate from Blót's; Blót's say "Blot Blessing" in game. Freyr's Bounty stacks with Iron Vein, Pack-Mule with Featherweight |
| **ServerGuard** | See [Discord and ServerGuard](Discord-and-ServerGuard). Rites delete world objects directly, so they don't flood ServerGuard's build/destroy log |
| **ServerGuide** | Quests can check the world keys `blot_rite_restock` and `blot_rite_regrowth` (set the first time each rite is performed) |
| **InterServerPortal** | Trophies brought from other worlds score normally, except cheated ones; the daily limit caps the rest |
| **valheim-donations** | Shop items tagged `valcoin` score 0 (needs that tag in valheim-donations) |
| **Mods that add trophies** | Their trophies score once the server lists them in `offerings.yaml` (or sets `defaultTrophyPoints: 1` to let every unlisted trophy score 1) |
| **Mods that change world modifiers** | Blessings multiply whatever value the world has when they start, and put it back when they end |

**Every player needs Blót.** The server refuses players without it or with a different minor
version.
