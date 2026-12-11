# Changes since Akalabeth

What a player who knows Akalabeth (Ultima 0) notices in Ultima I: what was added, what was kept, what
was kept but changed, and what was removed. The software side (programs, memory, formats, RNG) is in
[../ENGINE.md](../ENGINE.md) section 17.

**What is compared.** Ultima I is this repository's 1986/87 PC version. Akalabeth is what the sister
repository `u0-decompiled` documents: the 1997/98 MS-DOS port of the 1979 program, whose rules follow
the Applesoft listing closely (u0 `ENGINE.md` section 16). Features that the u0 docs list as new in the
port (the menu, MIDI music, the save, load and quit keys, the flag-file screens) are not counted as
Akalabeth's design. The Apple II originals are not compared.

**Citations.** Each row cites this repo first, then u0, separated by `/`. This repo: mechanics pages by
name (this folder) and source as `FILE function` (`OUTA.C` = `src/out/OUTA.C`, likewise `OUTB.C`,
`OUTC.C`, `GEN.C`; `.ASM` modules are in `src/origin/`). u0: `u0 page.md` = `u0-decompiled/docs/mechanics/page.md`,
`u0 README.md` = the index of that folder, `u0 ENGINE.md`, `u0 FORMATS.md`, `u0 FINDINGS.md` are in
`u0-decompiled/docs/`, and `u0 file.cc function` is in `u0-decompiled/src/`. **(inferred)** marks a
conclusion that neither code states. Kind: **new**, **kept**, **changed**, **gone**.

## 1. The biggest changes at a glance

1. **A real world instead of a dice-rolled one**: an authored 168 x 156 map with seas, four named
   continents, 84 named places and wandering monsters, where Akalabeth rolls a 21 x 21 field from the
   lucky number and has no surface encounters (section 2).
2. **Vehicles, space and time travel are new**: horses to aircars, a shuttle that leaves for a space
   game (SPACE.EXE) and a time machine that leads to the final battle (MONDAIN.EXE) (sections 2, 10).
3. **Character building replaces rolling**: 30 points over six attributes, a race, a sex and one of four
   classes, where Akalabeth rolls six stats and offers fighter or mage (section 3).
4. **Magic is a spell book, not one amulet**: eleven spells with charges bought in magic shops; the
   amulet's ladder spells survive, its random "Bad??" spell does not (section 5).
5. **Towns are places**: walkable maps with six kinds of shop, a pub, guards and townsfolk, instead of
   one shop menu (sections 6, 7).
6. **Death is not the end**: resurrection with 99 hit points and food, at the cost of weapons and money
   (section 4).
7. **The goal changes**: from knighthood after a ladder of kill quests to four gems, a space ace rank,
   a rescued princess, a time machine and Mondain (section 10).

## 2. World and travel

| kind | difference | sources |
|---|---|---|
| changed | The overworld is an authored map read from MAP.BIN, 168 x 156 squares in four 84 x 78 continents with names ("the lands of Lord British" ...), instead of a 21 x 21 map rolled from the lucky number | world-and-map.md 1, `OOA363.ASM terrain` / u0 world.md, `akworld.cc createworld` |
| new | Water: 61% of the map is sea, which only rafts, frigates and aircars cross; Akalabeth's land types are plains, mountains, trees, towns, dungeons and the castle | world-and-map.md 1, `OUTA.C canstep` / u0 world.md |
| changed | The view is 19 x 9 scrolling tiles with animated water, towns and monsters, instead of 3 x 3 squares of line figures | world-and-map.md 1, `OOAF57.ASM drawview` / u0 world.md, `akworld.cc drawworld` |
| changed | The map edge: the world wraps (north-south plainly, east-west with a shift of 77 rows), where Akalabeth's mountain border keeps the player in | world-and-map.md 1, `OOB502.ASM stepe` / u0 world.md |
| kept | Mountains block everyone ("Mountains are impassable!"; Akalabeth "You cant pass the Mountains!") | commands.md 3, `OUTA.C canstep` / u0 world.md, `ak.cc rungame` |
| changed | Places are fixed and named: 32 towns, 8 castles, 8 monuments, 36 dungeon entrances; Akalabeth rolls about 5% towns, 2% dungeons and one castle, which can be walled off or overwritten | world-and-map.md 2 / u0 world.md |
| new | Monuments (pillars, sign posts, a tower, a grave) raise one attribute by 10% when entered, not twice in a row | world-and-map.md 5, `OUTB.C monument` / u0 world.md "Places" |
| new | Surface encounters: wandering monsters spawn just outside the view (up to 10 at a time; four kinds at sea, eleven on land); Akalabeth's surface has none | monsters.md 1-2, `OUTC.C spawnmon` / u0 world.md, `ak.cc rungame` (no monster turn) |
| new | Vehicles: horse, cart, raft, frigate, aircar, shuttle and time machine, bought in transport shops and used with Board and X-it, each with its own terrain rules; the faster the vehicle, the slower the monsters | commands.md 3, 5, monsters.md 3, `OUTA.C cmdboard`, `OUTC.C transshp` / u0 README.md "Controls" (walking only) |
| new | Ship guns: Fire shoots a frigate's cannons or an aircar's lasers (range 3) | commands.md 4, `OUTC.C cmdfire` / u0 README.md "Controls" |
| new | Space travel: boarding the shuttle starts SPACE.EXE, a 7 x 7 galaxy with docking, hyperjumps and space combat | space-flight.md, `OUTA.C execveh` / u0 ENGINE.md 1 (one program, no such code) |
| new | Time travel: the time machine, with all four gems, starts MONDAIN.EXE, the final battle (section 10) | quests-and-progress.md 1, `OUTA.C cmdboard` / u0 lordbritish.md |
| new | Inform names the land, the place or the terrain under the player | commands.md 8, `OUTC.C cmdinfo` / u0 README.md "Controls" |

## 3. Character creation and stats

| kind | difference | sources |
|---|---|---|
| changed | Points instead of dice: six attributes start at 10 and the player spreads 30 points (25 at most each); Akalabeth rolls six stats of 4-24 from the lucky number, accept or roll again | character-creation.md 2, `GEN.C chargen` / u0 character.md, `akchar.cc charcreate` |
| new | Race (Human, Elf, Dwarf, Bobbit, each with a bonus) and sex (it decides whether towns have a wench or a lecher) | character-creation.md 2, world-and-map.md 4, `GEN.C pickrace` / u0 character.md |
| changed | Four classes instead of two: Fighter (+10 Strength and Agility), Cleric (spells never fail), Wizard (extra spells in shops), Thief (safer at chests and stealing); Akalabeth's mage only differs in weapons and in choosing the amulet's spell | character-creation.md 2, combat.md 3, towns-shops-castles.md 2.5, 4, `GEN.C pickclas` / u0 character.md "Fighters and mages" |
| changed | The name is given at creation; Akalabeth's Lord British asks for it on the first visit | character-creation.md 2, `GEN.C readname` / u0 lordbritish.md, `akchar.cc lb` |
| changed | The attributes are Strength, Agility, Stamina, Charisma, Wisdom, Intelligence, with hit points, food, coin and experience apart; Akalabeth's six are hit points, Strength, Dexterity, Stamina, Wisdom and gold | combat.md 1 / u0 character.md "The stats" |
| changed | Dexterity becomes Agility: both set the chance to hit **(inferred: same role, new name)** | combat.md 1 / u0 combat.md |
| kept | Stamina still makes monsters miss more | combat.md 4, 6, `OUTC.C dungmatk` / u0 combat.md, `akworld.cc movemonsters` |
| changed | Wisdom now decides whether a spell works and what spells cost; in Akalabeth it picks the first quest | combat.md 1 / u0 lordbritish.md |
| new | Charisma (selling prices) and Intelligence (buying prices, magic damage) | combat.md 1, towns-shops-castles.md 2.1 / u0 character.md |
| new | Experience and levels: kills pay experience, level = experience / 1000 + 1, and the level sets how often and how tough overworld monsters come | combat.md 3, monsters.md 1-2, `OM40A8.ASM getlevel` / u0 FORMATS.md (no experience field) |
| changed | Starting state: 150 hit points, 100 coins, 200 food, a dagger and leather armour; Akalabeth starts with rolled hit points and gold, nothing else, and goes straight to the shop | character-creation.md 2, `GEN.C chargen` / u0 character.md |
| new | A roster of four characters (`player1.u1`..`player4.u1`) | character-creation.md 3 / u0 FORMATS.md (one PLAYER.U0) |
| gone | The lucky number and the level of play (1-10): a hidden seed from the clock replaces the first, the experience level stands in for the second **(inferred for the second)** | character-creation.md 2, monsters.md 2 / u0 character.md |
| changed | Permanent stat gains come from monuments, odd kings (Strength) and castle donation squares; Akalabeth's from Lord British (+1 to all six per quest) and the amulet | world-and-map.md 5, quests-and-progress.md 3, towns-shops-castles.md 3 / u0 character.md, u0 lordbritish.md |

## 4. Combat

| kind | difference | sources |
|---|---|---|
| changed | Fighting happens everywhere: overworld, towns and castles (guards), dungeons, space and Mondain's arena; Akalabeth fights only in dungeons | combat.md 3-6 / u0 combat.md, u0 world.md |
| changed | A weapon is readied once (R) and the player attacks in a direction (A, or 8 2 6 4); Akalabeth asks for the weapon letter on every attack | commands.md 4, 6, `OUTA.C cmdattk` / u0 combat.md "The player's attack" |
| changed | To hit: `Agility + 50` percent; Akalabeth `(dexterity - m - L + 1) / 25` against the monster and level | combat.md 2, `OUTA.C dungshot` / u0 combat.md, `akworld.cc attack` |
| changed | Damage: `rand(2, Strength + 8 * weapon)`; Akalabeth a small weapon roll plus Strength / 5 | combat.md 2 / u0 combat.md |
| changed | Dungeon shots stop at walls and doors; Akalabeth's bow and thrown axe pass through them | combat.md 6, `OUTA.C dungshot` / u0 FINDINGS.md 3 |
| new | Armour: six suits, each step taking 8 off the monsters' hit roll; Akalabeth has only the shield, worth 1 in the same roll | combat.md 2, 4 / u0 combat.md "The monsters' turn" |
| changed | Kill rewards: pence and experience, plus hit points paid on leaving the dungeon (twice the experience earned); Akalabeth pays gold and banks `m * L / 2` hit points, paid at the same exit | combat.md 6, dungeons.md 2, `OUTB.C climbup` / u0 combat.md, u0 dungeon.md "Climbing" |
| changed | Death: resurrection with 99 hit points and 99 food on a nearby square, losing all weapons, coins and the vehicle; Akalabeth goes back to the menu and the last save | combat.md 9, `OOC47C.ASM death` / u0 README.md "The program's flow", `akchar.cc death` |
| kept | The gremlin still halves the food | combat.md 6, `OUTC.C dungmatk` / u0 combat.md |
| changed | The thief steals a weapon when it hits, and hurts too; Akalabeth's thief steals any item in place of 10% of its attacks | combat.md 6 / u0 combat.md |
| new | Other special attacks: the gelatinous cube destroys armour, the mind whipper halves Intelligence | combat.md 6, `OUTC.C dungmatk` / u0 combat.md |
| gone | Fleeing: Akalabeth's monsters run when below 30% hit points; Ultima I's dungeon monsters only close in or attack | monsters.md 4, `OUTC.C dungmons` / u0 combat.md, `akworld.cc movemonsters` |
| new | Ranged monsters (dragon turtle, pirate ship, hidden archer, wandering warlock) shoot from 3 squares | monsters.md 3 / u0 combat.md (adjacent attacks only) |

## 5. Magic

| kind | difference | sources |
|---|---|---|
| changed | One magic amulet with four spells becomes eleven spells, bought one charge at a time in magic shops, readied with R and cast with C | combat.md 7, `OUTA.C cmdcast` / u0 combat.md "The magic amulet" |
| kept | Ladder Up and Ladder Down stay spells that put a ladder where the player stands | dungeons.md 7, `OUTA.C dungspel` / u0 combat.md |
| changed | Kill now kills outright; Akalabeth's spell 3 is a ranged attack that does damage | combat.md 3, 7 / u0 combat.md |
| new | Magic Missile (damage from Intelligence), Open, Unlock, Blink, Create and Destroy (force fields), Prayer (free; tops up low hit points or food) | combat.md 3, 7, dungeons.md 7 / u0 combat.md |
| changed | The amulet item survives as a magic item readied as a weapon: it raises Magic Missile by half (wand x2, staff and triangle x3) | combat.md 2, `OUTA.C spldamg` / u0 character.md "The Adventure Shop" |
| changed | A spell can fail (Wisdom + 50 percent, never for clerics); Akalabeth's spells always work, but each use has a 24% chance to use up the amulet | combat.md 3 / u0 combat.md |
| gone | "Bad??" (toad, lizard man or backfire) and the fighter's random spell; the nearest thing is Prayer casting a random spell in a dungeon **(inferred parallel)** | combat.md 3 / u0 combat.md, `akworld.cc attack` |
| new | Most spells work only in dungeons; only Magic Missile and Kill work outdoors, and nothing in towns | commands.md 6 / u0 combat.md (the amulet is a dungeon attack) |

## 6. Items and economy

| kind | difference | sources |
|---|---|---|
| changed | Six kinds of shop (armour, weapons, food, magic, pub, transport) at counters in walkable towns; each Akalabeth town is one Adventure Shop menu | towns-shops-castles.md 2 / u0 character.md "The Adventure Shop" |
| changed | Prices depend on Intelligence (buying) and Charisma (selling); Akalabeth's are fixed | towns-shops-castles.md 2.1, `OUTC.C weapshop` / u0 character.md |
| new | Selling weapons and armour back | towns-shops-castles.md 2.2, 2.4 / u0 character.md |
| changed | 16 weapons (hands to blaster, sci-fi at the top) and 6 armours; Akalabeth sells rapier, axe, shield, bow and amulet | combat.md 2 / u0 character.md |
| kept | Axe and bow survive as weapons; the bow's range drops from 5 to 3 | combat.md 2 / u0 combat.md |
| new | Stock grows with time: weapon shops add items at 1500 and 3000 turns; the vacuum and reflect suits, the aircar and the shuttle are sold after 3000 | towns-shops-castles.md 2.2, 2.4, 2.7, `OUTC.C weapshop`, `OUTC.C transshp` / u0 character.md |
| new | The best weapons (triangle, pistol, light sword, phazor, blaster) are never sold: they are stolen, taken from storerooms or found | towns-shops-castles.md 2.4, 4, 5 / u0 character.md |
| changed | Food: packs of 10 for `5 - Intelligence / 20` pence; Akalabeth 1 gold for 10 | towns-shops-castles.md 2.3, `OUTC.C foodshop` / u0 character.md |
| changed | Money is pence, shown as copper, silver and gold; Akalabeth counts gold | combat.md 3 / u0 character.md |
| new | Stealing at shop counters; being caught turns the town hostile | towns-shops-castles.md 4, `OUTB.C cmdsteal` / u0 character.md |
| new | Donations: pence dropped on special squares buy hit points, stats, weapons or food; kings trade pence for hit points | towns-shops-castles.md 3, 7, `OUTA.C altar`, `OUTC.C kingtrns` / u0 lordbritish.md |
| changed | Chests pay pence only and can be trapped (Agility, thieves safe); Akalabeth's chests always add one item and are never trapped | dungeons.md 6, `OUTC.C dungchst` / u0 dungeon.md, `ak.cc rundungeon` |
| new | Coffins: open them for pence, or release a monster | dungeons.md 6, `OUTB.C cmdopen` / u0 dungeon.md |

## 7. NPCs and conversation

| kind | difference | sources |
|---|---|---|
| new | Townsfolk who move: guards, merchants, a bard or jester, a wench or lecher, kings and princesses; Akalabeth has no one but Lord British | towns-shops-castles.md 1, monsters.md 5, `OUTA.C entturn` / u0 ENGINE.md 10 |
| new | Tavern gossip: eight pages of hints, the main quest among them | towns-shops-castles.md 2.6, `OUTB.C tavern` / u0 ENGINE.md 10 |
| new | Hostility: hitting anyone or being caught stealing makes guards attack and shops refuse | towns-shops-castles.md 1, combat.md 5, `OUTA.C townatk` / u0 character.md |
| new | Thieving townsfolk: the bard or jester can lift a weapon when it bumps into the player | monsters.md 5, `OUTA.C wander` / u0 ENGINE.md 10 |
| new | The princess: kill the jester for the key, unlock her cell and walk her out for 500 hit points, pence and experience | towns-shops-castles.md 6, 8, `OUTB.C princess` / u0 lordbritish.md |
| kept | No dialogue system in either: talking is a fixed menu (Transact; Akalabeth's castle visit) | ../ENGINE.md 10 / u0 ENGINE.md 10 |

## 8. Dungeons

| kind | difference | sources |
|---|---|---|
| kept | An 11 x 11 level with an outer wall, ladders at (7,3) and (3,7) swapping by level parity, the exit ladder at (1,1) of level 1, a first-person line view, and monster names printed as they come into sight | dungeons.md 3, 8, `OUTB.C mkdung` / u0 dungeon.md, `akworld.cc createdungeon` |
| kept | Movement: up steps forward, down turns around, left and right turn | dungeons.md 4 / u0 README.md "Controls" |
| changed | Layout: five open north-south corridors joined through rolled cells (floor, wall, secret door, door), plus extra walls and force fields; Akalabeth has 5 x 5 one-square rooms joined by rolled gaps | dungeons.md 3 / u0 dungeon.md |
| changed | Ten levels, no way down from level 10; Akalabeth's dungeon has no bottom | dungeons.md 5, `OUTB.C mkdung` / u0 dungeon.md |
| changed | Each entrance has its own dungeon (the seed includes the entrance's position); in Akalabeth every entrance opens on the same levels | dungeons.md 3, `OUTB.C dungseed` / u0 ENGINE.md 5, `akworld.cc createdungeon` |
| changed | What comes back: walls are fixed per character, entrance and level, but chests and monsters are rolled anew from the clock on each visit; in Akalabeth everything is fixed by the lucky number, so chests refill and the same monsters wait on the same squares | dungeons.md 3 / u0 dungeon.md |
| changed | Monsters: 25 kinds in groups of five per pair of levels, three on a level and a new one after each kill; Akalabeth has 10 kinds, at most one of each, all placed at once | monsters.md 4, `OUTB.C dungmon` / u0 dungeon.md, `akworld.cc createmonsters` |
| kept | Names carried over: skeleton, thief, giant rat, orc, viper, carrion crawler (now "creeper"), gremlin, mimic (still shown as a chest), daemon, balrog (now "Balron") | monsters.md 4 / u0 combat.md |
| changed | Monsters react only within 6 steps; in Akalabeth every monster on the level homes in from the first turn | monsters.md 4, `OUTC.C dungmons` / u0 ENGINE.md 11 |
| gone | Floor traps and holes that drop the player a level; Ultima I's only trap is on chests | dungeons.md 6 / u0 dungeon.md |
| changed | Secret doors block until found with Inform (search); Akalabeth's hidden doors look like walls but can be walked through | dungeons.md 1, 8, `OUTB.C dunglook` / u0 dungeon.md "Moving" |
| new | Force fields (block like walls; Create and Destroy) and coffins | dungeons.md 1, 6 / u0 dungeon.md |
| changed | Climbing is K, facing north or south; Akalabeth takes E, K or X on the ladder | commands.md 8, `OUTB.C climbup` / u0 README.md "Controls" |

## 9. Time and food

| kind | difference | sources |
|---|---|---|
| kept | Every key is a turn, valid or not | commands.md 1, ../ENGINE.md 3.2 / u0 README.md "Turns" |
| new | Waiting: 1500 polls with no key (about four minutes) count as Pass; Akalabeth waits for a key | commands.md 1 / u0 ENGINE.md 7 (`readkey` busy-waits) |
| new | A saved 32-bit turn counter that opens shop stock and the shuttle; Akalabeth keeps only an unsaved dungeon counter | quests-and-progress.md 6 / u0 FORMATS.md |
| changed | Food: one unit every 2 turns on foot, every 3 to 11 turns by vehicle, none in towns, castles or dungeons; Akalabeth eats one per turn on the surface and one per 5 turns in a dungeon | out-state.md (food counter), `OUTC.C foodtick` / u0 README.md "Food and death", `akchar.cc checkstatus` |
| changed | Starving still kills (food 0), but leads to resurrection (section 4) | combat.md 9 / u0 README.md "Food and death" |

## 10. Quest and ending

| kind | difference | sources |
|---|---|---|
| changed | Lord British is one of eight kings, all of whom give quests; Akalabeth has one castle | quests-and-progress.md 3 / u0 lordbritish.md |
| changed | Quests: four kings ask for one named dungeon monster each (reward: a gem), four ask for a visit to a monument (reward: Strength); Akalabeth climbs the monster list from wisdom / 3 up to the balrog | quests-and-progress.md 3, `OUTC.C questtxt` / u0 lordbritish.md, `akchar.cc lb` |
| kept | A kill quest counts any kill of that kind, and quest rewards can be farmed by repeating them | quests-and-progress.md 2 / u0 lordbritish.md |
| changed | The goal: four gems, 20 enemy ships for the ace rank, level 8, a rescued princess to reveal the time machine, then Mondain and his gem; Akalabeth's goal is knighthood after the balrog | quests-and-progress.md 1, `OUTB.C princess` / u0 lordbritish.md |
| new | The final battle: a 19 x 9 arena against Mondain in two forms, the gem to destroy, an ending picture and no way back | final-battle.md 3, 5 / u0 lordbritish.md (the knighthood speech) |
| gone | The level-of-play gate on the ending (Akalabeth's full ending needs level 10; the port then unlocks menu entries, a port feature) | quests-and-progress.md 1 / u0 lordbritish.md, u0 ENGINE.md 16 |

## 11. Interface and commands

| kind | difference | sources |
|---|---|---|
| changed | A full letter command set (Attack, Board, Cast, Drop, Enter, Fire, Get, Inform, K-Limb, Noise, Open, Quit, Ready, Steal, Transact, Unlock, X-it, Ztats); Akalabeth has a handful of keys | commands.md 2 / u0 README.md "Controls" |
| changed | The screen: map window above a scrolling message area and a status panel "Hits, Food, Exp., Coin"; Akalabeth's view sits over four text lines with Food, H.P. and Gold | ../ENGINE.md 6.5 / u0 ENGINE.md 6 "Screen layout" |
| kept | Z shows the character and inventory (Ztats) | commands.md 9, `OM4437.ASM ztats` / u0 README.md "Controls" |
| new | Noise turns the sound off and on, and the setting is saved with the character | commands.md 9 / u0 README.md "Controls" |
| changed | Q saves only outdoors, and the game goes on; Akalabeth's save works anywhere on the surface (Q and Ctrl-S are port keys) | commands.md 9, `OUTB.C cmdquit` / u0 README.md "Controls", u0 ENGINE.md 16 |
| gone | Loading and quitting from inside the game (the port's Ctrl-R and Ctrl-Q): no Ultima I command ends the program **(inferred from the key table)** | commands.md 2 / u0 README.md "Controls", u0 ENGINE.md 16 |
