# Offering Points

Every item that scores, with the server's **default** points. They are all listed in the
server's `offerings.yaml`, where the admin can add, remove or re-price any of them at any time,
without a restart ([Configuration](Configuration#offeringsyaml)).

Item names are the English names from the game files. The prefab name is what the server's
`offerings.yaml` and the `blot test offer` command use.

## Bosses — full value once per player

The first copy your account ever offers scores the full value; every copy after that scores
**1**. First-time boss offerings ignore the [daily limit](Making-Offerings#the-daily-limit).

| Biome | Boss | Offering | Prefab name | Points |
|---|---|---|---|---|
| Meadows | Eikthyr | Eikthyr Trophy | `TrophyEikthyr` | 10 |
| Black Forest | The Elder | The Elder Trophy | `TrophyTheElder` | 20 |
| Swamp | Bonemass | Bonemass Trophy | `TrophyBonemass` | 35 |
| Mountain | Moder | Moder Trophy | `TrophyDragonQueen` | 50 |
| Plains | Yagluth | Yagluth Trophy | `TrophyGoblinKing` | 70 |
| Mistlands | The Queen | The Queen Trophy | `TrophySeekerQueen` | 95 |
| Ashlands | Fader | Fader Trophy | `TrophyFader` | 125 |
| Deep North | The Deep North boss | **Crown Jewel** | `CrownJewel` | 160 |

The Deep North boss has no trophy in the game files, so its offering is the **Crown Jewel** it
drops in its final phase.

Total for one player offering every boss once: **565 points**.

## Biome Lords — full value once per player

Needs the **Biome Lords** mod. Each Lord trophy is worth half the boss of its biome, with the
same "full value once, then 1" rule.

| Biome | Lord | Offering | Prefab name | Points |
|---|---|---|---|---|
| Meadows | Neck Lord | Trophy of the Neck Lord | `TrophyNeckLord` | 5 |
| Black Forest | Greydwarf Shaman Lord | Trophy of the Greydwarf Shaman Lord | `TrophyGreydwarfShamanLord` | 10 |
| Swamp | Draugr Elite Lord | Trophy of the Draugr Elite Lord | `TrophyDraugrEliteLord` | 18 |
| Mountain | Fenring Lord | Trophy of the Fenring Lord | `TrophyFenringLord` | 25 |
| Plains | Lox Lord | Trophy of the Lox Lord | `TrophyLoxLord` | 35 |
| Mistlands | Seeker Lord | Trophy of the Seeker Lord | `TrophySeekerLord` | 48 |
| Ashlands | Fallen Valkyrie Lord | Trophy of the Fallen Valkyrie Lord | `TrophyFallerValkyrieLord` | 63 |
| Deep North | Gammeltroll Lord | Trophy of the Gammeltroll Lord | `TrophyGammeltrollLord` | 80 |

Total for one player offering every Lord once: **284 points**.

## Rare trophies and items — every copy

These score their value **every time**, and count against the daily limit.

| Offering | From | Prefab name | Points |
|---|---|---|---|
| Brenna Trophy | Hildir's quest, Black Forest | `TrophySkeletonHildir` | 5 |
| Geirrhafa Trophy | Hildir's quest, Mountain | `TrophyCultist_Hildir` | 5 |
| Thungr Trophy | Hildir's quest, Plains | `TrophyGoblinBruteBrosBrute` | 5 |
| Zil Trophy | Hildir's quest, Plains | `TrophyGoblinBruteBrosShaman` | 5 |
| Krigen Trophy | Krigen | `TrophyJotunWarrior` | 5 |
| Hexen Trophy | Hexen | `TrophyJotunWitch` | 5 |
| Dragon Egg | Mountain altars | `DragonEgg` | 15 |

## Every other trophy — 1 point each

Every creature trophy in the game scores **1 point** per copy. Trophies added by other mods
score nothing until the server adds them to `offerings.yaml`. These are the game's own, as of
the game build read on 2026-11-14:

| Item (in game) | Prefab name | Points |
|---|---|---|
| Abomination Trophy | `TrophyAbomination` | 1 |
| Asksvin Trophy | `TrophyAsksvin` | 1 |
| Barka Trophy | `TrophyBarka` | 1 |
| Bear Trophy | `TrophyBjorn` | 1 |
| Blob Trophy | `TrophyBlob` | 1 |
| Boar Trophy | `TrophyBoar` | 1 |
| Bonemaw Trophy | `TrophyBonemawSerpent` | 1 |
| Cultist Trophy | `TrophyCultist` | 1 |
| Deathsquito Trophy | `TrophyDeathsquito` | 1 |
| Deer Trophy | `TrophyDeer` | 1 |
| Drake Trophy | `TrophyHatchling` | 1 |
| Draugr Elite Trophy | `TrophyDraugrElite` | 1 |
| Draugr Trophy | `TrophyDraugr` | 1 |
| Draugr Trophy (female draugr) | `TrophyDraugrFem` | 1 |
| Dvergr Trophy | `TrophyDvergr` | 1 |
| Elaking Trophy | `TrophyElaking` | 1 |
| Eyeless One Trophy | `TrophyMole` | 1 |
| Fallen Valkyrie Trophy | `TrophyFallenValkyrie` | 1 |
| Fenring Trophy | `TrophyFenring` | 1 |
| Frost Blob Trophy | `TrophyBlob_Frost` | 1 |
| Fuling Berserker Trophy | `TrophyGoblinBrute` | 1 |
| Fuling Shaman Trophy | `TrophyGoblinShaman` | 1 |
| Fuling Trophy | `TrophyGoblin` | 1 |
| Ghost Trophy | `TrophyGhost` | 1 |
| Gjall Trophy | `TrophyGjall` | 1 |
| Greydwarf Brute Trophy | `TrophyGreydwarfBrute` | 1 |
| Greydwarf Shaman Trophy | `TrophyGreydwarfShaman` | 1 |
| Greydwarf Trophy | `TrophyGreydwarf` | 1 |
| Growth Trophy | `TrophyGrowth` | 1 |
| Hare Trophy | `TrophyHare` | 1 |
| Kvastur | `TrophyKvastur` | 1 |
| Lava Blob Trophy | `TrophyBlob_Lava` | 1 |
| Leech Trophy | `TrophyLeech` | 1 |
| Lox Trophy | `TrophyLox` | 1 |
| Marksman Trophy | `TrophyCharredArcher` | 1 |
| Moose Trophy | `TrophyMoose` | 1 |
| Morgen Trophy | `TrophyMorgen` | 1 |
| Neck Trophy | `TrophyNeck` | 1 |
| Pulp Trophy | `TrophyBlob_Morkhalla` | 1 |
| Rancid Remains Trophy | `TrophySkeletonPoison` | 1 |
| Seal Trophy | `TrophySeal` | 1 |
| Seeker Soldier Trophy | `TrophySeekerBrute` | 1 |
| Seeker Trophy | `TrophySeeker` | 1 |
| Serpent Trophy | `TrophySerpent` | 1 |
| Skeleton Trophy | `TrophySkeleton` | 1 |
| Stone Golem Trophy | `TrophySGolem` | 1 |
| Surtling Trophy | `TrophySurtling` | 1 |
| Tick Trophy | `TrophyTick` | 1 |
| Troll Trophy | `TrophyForestTroll` | 1 |
| Troll Trophy (frost troll) | `TrophyFrostTroll` | 1 |
| Ulv Trophy | `TrophyUlv` | 1 |
| Vile Trophy | `TrophyBjornUndead` | 1 |
| Volture Trophy | `TrophyVolture` | 1 |
| Warlock Trophy | `TrophyCharredMage` | 1 |
| Warrior Trophy | `TrophyCharredMelee` | 1 |
| Wolf Trophy | `TrophyWolf` | 1 |
| Wraith Trophy | `TrophyWraith` | 1 |
| Writhan Trophy | `TrophyWrithan` | 1 |
| White deer trophy (no English name in the game files yet) | `TrophyDeerWhite` | 1 |

## Everything else — 0 points

Wood, stone, metals, food, weapons, armour and every other item score **0**, unless the
server adds them to `offerings.yaml`. They still burn.

## Quick maths

| Goal | Points | For example |
|---|---|---|
| One blessing | 150 | Eikthyr + The Elder + Bonemass + Moder + 35 ordinary trophies |
| Restock | 250 in the pool | Every boss from Eikthyr to Yagluth (185) + 65 ordinary trophies |
| Regrowth | 750 in the pool | Two players offering every boss once (1,130) — enough for Regrowth, with change |

Ordinary trophies are slow on purpose: at 1 point each and 200 a day, farming them is capped.
Boss trophies are the big offerings, and each player can offer each boss once.
