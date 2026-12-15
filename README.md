# Khazuk!

The Dwarfs, as a race mod on [Settlement Core](https://github.com/coolman44932-bot/settlementcore). You are their Ancestor Gods
(Grungni, Valaya and Grimnir): wake the Dawi from the deep rock, and they dig a hold into the mountain round your Ancestor Shrine, mine
its gold, brew its ale, keep the Book of Grudges and fight for it.

- **Minecraft 26.1.2**, NeoForge 26.1.2.125, GeckoLib 5.5.2, Java 25.
- Needs **Settlement Core 0.5.6** or a later 0.5.x, and **GeckoLib** (both required).
- Mod id `khazuk`, package `claude.khazuk`. MIT licence (`LICENSE`).

## In the game

- **The waking:** strike a gold ingot on deepslate below y 0 and the first Dawi step out of the stone. They name their hold and hand
  you the Ancestor Shrine and a founding kit: the Plans of the Hold Gate, the Great Hall, the mine and the King's Throne Room, the Book
  of Grudges, 90 gold and bread.
- **The founding:** set the Hold Gate's plan down where the hold should be and Grungni raises the gate. Walk its passage to the hall at
  its end and set the Shrine on the dais there: the first Miners and Warriors come up, and the mountain rises round their gate. Later
  Shrines are crafted, for a second hold and a third.
- **The hold, behind its gate:** Ancestors' Plans for the Great Hall, the King's Throne Room, the mine, the barracks, the brewery, the
  treasury and the Runic Forge, all dug off the gate's halls by the Miners. The halls make room for more Dawi up at once.
- **Gold, ale and runes:** gold is mined and paid for plans and units, ale brewed from wheat makes the hold hit harder, walk faster
  and work faster, a Treasury makes gold draw gold, and the Runesmith strikes runes into its kit.
- **The stores:** a Storeroom of barrels in five bays (metals and gems, stone, food, timber, spoils). What the Miners cut out of the
  rock is carried there, and every hall adds its own goods each minute with nobody at work in it: a mine its ore, a brewery its ale, a
  treasury its gold, the Engineers' Guild its black powder, the Runic Forge smelts the raw ore into ingots, and the Great Hall's hearth
  lays bread and roast in the Food bay. Food in its barrels feeds the hold, and its god. Every plan is carved from stone and metal: a
  hold under the rock needs no paper, wood or leather.
- **The Book of Grudges (Dammaz Kron):** what kills a Dwarf, breaks the hold or steals its gold is written down. Settle a grudge for
  gold, ale and runes, and the hold hits that foe harder from then on.
- **The units:** Miners, Dwarf Warriors, Quarrellers, Thunderers, Longbeards (with great weapons too), the Runesmith and the Runelord
  with the Anvil of Doom. Warriors with enough kills become Longbeards. The Mine raises Ironbreakers, gromril-armoured guards of the
  deeps who throw Cinderblast bombs. The King's Throne Room raises Hammerers, your bodyguard: they keep at your side in the hold,
  strike whatever strikes you, and take a quarter off every blow you take. The Shrine of Grimnir raises Troll Slayers: no armour,
  huge blows on large foes, harder the nearer they are to death. One who slays a giant of a foe becomes a Giant Slayer, and a Giant
  Slayer who slays a monster becomes the hold's Dragon Slayer. The Engineers' Guild raises Engineer Slayers, whose home-made guns
  scatter and sometimes blow up, and builds the Slayer mech: its boiler runs hotter and harder the longer it fights, and when it
  bursts its pilot jumps out and fights on. Every unit rolls its own look: beards, helms and colours, as
  in Total War: WARHAMMER III.
- **The god's powers,** paid from the hold's devotion (prayer at the Shrine, ale, Runesmiths and settled grudges): Grungni's Hammer,
  Valaya's Ward and Grimnir's Fury. Ride Thorgrim's **Throne of Power** for cheaper powers.

## Build and test

```bash
gradlew.bat build                                  # build/libs/khazuk-<v>.jar (the player jar) and khazuk-full-<v>.jar
gradlew.bat runGameTestServer                      # every Khazuk! GameTest, then the server stops
gradlew.bat runGameTestServer -Ponly=<batch,test>  # one batch, or tests by name
gradlew.bat runClient                              # a dev client with the Dwarfs and the engine
```

The engine is the jar in `libs/`, pinned by `libs/settlementcore.pin` (its sha256), so every commit builds against the engine it was
tested with; `-PcoreJar=<path>` swaps in another. Since engine 0.5.8 that is the engine's full jar (`settlementcore-full-<v>.jar`, the
pin's `file`: these GameTests use its test package), and the pin's `player_sha256` is the player jar the user's instance holds
(`python tools/ship.py --mod khazuk --repin` writes both). The models are made in Blockbench from scripts, and the generators in `tools/` make
the halls' and the gate's structures and the mod's data. `docs/plan.md` is the design and the order things were built in.

GameTests register only in dev runs and on the GameTest server; a player's game has none of them. Since 0.14.3 the player jar
(`jar`, what CurseForge and the instance get) leaves them out too, with their templates (`structure/arena`, `digsite`, `field`,
`realrock_*`); `fullJar` keeps them, for the engine's all-mods run. `checkPlayerJar` runs after every `jar`.
