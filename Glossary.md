# PokeOneWeb Glossary
This document will list the terms used to model and describe the domain upon which this application bases.

## A
### Ability
Every _Pokémon_ has exactly one ability. An ability can have various effects during or outside of battles, such as raising or lowering stats, granting immunities, boosting attacks and many more.
![image](https://user-images.githubusercontent.com/11535974/159175238-91488a57-c389-49ed-9124-d1e7799baeed.png)

Every _Pokémon Species_ may have a pool of up to three different abilities which are available to the Pokémon of that species. Once caught, an ability is permanent, which is why it is important to catch a specimen with the desired ability. The abilities of a Pokémon Species occupy three "slots":
* Primary Ability
* Secondary Ability
* Hidden Ability (HA)

All species have a primary ability, while secondary and hidden ability may not be available for some species. If all those slots are available, primary and secondary ability have a chance of (about) 50% to appear on a wild Pokémon, while the Hidden Ability only has a chance of 1%.

![image](https://user-images.githubusercontent.com/11535974/159175452-70155c60-f102-4e3a-aa8a-0ad6826f53e5.png)

The ability of a Pokémon may change when it evolves, if the evolved species has a different pool of abilities. The "slot" remains the same though, so if the Pokémon had the Hidden Ability prior to the evolution, it will still have the Hidden Ability after the evolution.

## B
### Bag Category
Bag Categories are the categories with which the items in PokéOne are sorted in the inventory ("bag").

![image](https://user-images.githubusercontent.com/11535974/159175878-fd9732f7-14e1-41e0-9ec9-1fd7ad38c0e9.png)

### Battle
A confrontation between the Pokémon team of the player and either another "real" player (Player vs. Player, PvP) or an NPC trainer or NPC Boss Pokémon (Player vs. Entity, PvE). Battles can be in one of the following modes:
- Single battle: A single Pokémon of each opponent is actively battling at once.
- Double battle: Two Pokémon on each side are active.
- Triple battle: Three Pokémon on each side are active.

During a battle, the active Pokémon of both opponents attack once per turn. A battle ends, when the Hitpoints (HP) of all Pokémon of one opponents team reach 0.

### Base Stats
The base stats are a part of the calculation of a Pokémons final / actual stats. The base stats are the same for every Pokémon of the same species (more precisely: Every Pokémon Variety has the same base stats). The base stats often determine the Pokémon's predominant role in battle (offensive physical, offensive special, defensive etc.)

### Boss
A Boss is an NPC Trainer or an NPC Pokémon which can be challenged once per day. If the battle is won, items, money, experience and/or Pokémon may be won.

### Build
A build is a "battle-ready" configuration of a Pokémon, including the choice of nature, ability, Effort Values (EVs), Individual Values (IVs), held item, moveset.

### Buff
Buffs are items which grant the player an advantage for a limited time. Buffs include increased chance to find shiny (rare-colored) Pokémon, rare Pokémon, Pokémon with hidden abilities, or may increase money or trainer/pokémon/effort value experience gained from battles.

## C
### Catching
Catching is the process of obtaining a Pokémon in the wild (i.e. tall grass or caves) using Pokéballs. The chance with which a Pokémon remains in the ball depends on the species, current Hitpoints, and status conditions (asleep, paralyzed...).

### Currencies in PokéOne
In PokéOne, mainly two currencies exist:
- Poké Dollars for trade with NPCs and trading with other players
- Poké Gold for trade with NPCs and buying of costumes and similar

Additionally, items such as shards or heart scales may be requested for NPC trades.

## D

## E
### Effort Values (EV)
The Effort Values are a part of the calculation of a Pokémons final / actual stats. Effort Values can be trained by defeating opponent Pokémon (wild Pokémon or trainer battles). Every species yields a specific set of EVs when defeated ("EV yield"), i.e. every time a Basculin is defeated, 2 EVs are gained for the speed stat. Thus it is possible to train specific EVs by defeating select Pokémon. For every 4 EVs in a stat, the final stats are increased by 1 point (rounded down). A maximum of 252 EVs can be trained per stat, and a maximum of 510 EVs can be trained overall.

### Egg
Eggs are method of obtaining Pokémon. In the original games, eggs can be obtained by breeding two Pokémon. In PokéOne however, breeding has been excluded in order to favor hunting for Pokémon in the wild over breeding excessively.

In PokéOne, eggs can be obtained from NPCs and may be dropped by bosses. The Pokémon contained in the egg depends on which boss dropped it. Eggs can then be hatched by walking around while the egg is in the team. The amount of steps required to hatch an egg depends on the species of the Pokémon in the egg. The duration can be halved by also having a Pokémon with the ability Flame Body or Magma Armor in the team.

### Elemental Type
Elemental types determine, how "effective" a specific move is, when used against a certain Pokémon. Every move has exactly one type. Pokémon may have one or two elemental types. For every (unidirectional) combination of elemental types, an effectivity is defined. Water against Fire is "very effective", while Fire against Water is "not very effective".

Effectivities can be:
- Very effective: Damage x2
- Normal effectivity: Damage x1
- Not very effective: Damage x0.5
- Immune: Damage x0

If the target Pokémon has two types, the effectivities stack. Thus, effectivities of x4 (i.e. Electric against Water/Flying) or 0.25 are possible.

Additionally, if the Pokémon using the move has the same type as the move it uses, it gets a damage bonus of 1.5, called "Same-type attack bonus", STAB.

### Event
Events are held in PokéOne for occasions such as Easter, Halloween and Christmas. Events typically include an event region which is only accessible during the event. Event regions include new Pokémon spawns, bosses, items and quests.

### Evolution
Evolution is the process of a Pokémon changing its species through a specific trigger. A multitude of species-dependant triggers exist, such as Leveling up, happiness, items, trading it with another player and many more. Some evolutions are reversible (and may not be considered evolutions on other sources), such as Mega Evolutions or reversible form changes. However, in PokeOneWeb, all processes in which anything else than just visuals change, are considered evolutions.

### Experience
Pokémon gain experience points when battling against other Pokémon and eventually level up. Leveling up will increase the Pokémons stats and may lead to an evolution.

In PokéOne, the trainer itself can also gain experience and level up. Trainer Exp is gained by winning NPC trainer and boss battles, and completing quests. The trainer level limits the level of his Pokémon during battle (i.e. a Level 80 Pokémon used by a Level 50 trainer will only be Level 50 during battles, but will be Level 80 in all other circumstances, including evolution).

## F

## G
### Generation
Generations are a fan-created categorization of Pokémon by release year. With every new region that is officially released, a new set of Pokémon is released as well, forming a new generation of Pokémon. As of 2022, 9 Generations exist. PokéOne includes all Pokémon from Generation 1 through Generation 7 (although some are not yet obtainable).

## H
### Hunting Configuration
When hunting, players typically try to catch Pokémon which have a desired nature and ability (if multiple are available). A Hunting Configuration is a suggestion of what combination(s) of Nature + Ability players should preferrably catch for a specific species.

## I
### Individual Values (IV)
The Individual Values are a part of the calculation of a Pokémons final / actual stats. IVs range from 0 to 31 in every stat and are directly applied to the final stats (scaled by Level). IVs are determined by random when a Pokémon is obtained. In PokéOne, IVs can be reset, called "rerolled" for a high price. Reroll Tokens (expensive) can additionally be used to lock IVs, which should not be reset. Rerolling IVs is one of the most expensive processes in PokéOne.

### Item
Items are inanimate objects in PokéOne which can be consumed/used in or outside battles, given to Pokémon as held items for effects in battles, and can be sold to NPCs and other players. Items can be found laying around in the world ("Placed Items"), bought from NPCs or other players, obtained as rewards for battles, quests and bosses defeated, or found in loot boxes.

### Item Stat Boost
Certain items can boost the stats of Pokémon, when given to them as held items. Some items only boost the stats if held by specific species of Pokémon, other items boost the stats of all Pokémon, regardless of species.

## J

## K

## L
### Learnset
The learnset is the set of moves, which a Pokémon can learn, and is available when configuring a Pokémon.

### Level
Pokémon have a Level which scales their stats. Higher level Pokémon have higher stats and are thus generally "stronger" than low-level Pokémon. In PokéOne the minimum level possible is Lv. 5. The maximum level for player Pokémon is Lv. 100. However, some NPCs use Pokémon above Lv. 100, to a current maximum of around Lv. 138 (Darkrai Teammode boss with a 3-player Party).

Additionally, in PokéOne, the player/trainer also has a level, which also starts at Lv. 5 when entering a new region (separate level per region) and goes up to Lv. 100. The trainer level limits the level of his Pokémon during battle (i.e. a Level 80 Pokémon used by a Level 50 trainer will only be Level 50 during battles, but will be Level 80 in all other circumstances, including evolution). Certain trainer levels may be required to access the next region.

### Location
A Location is a part of the ingame world. A location features a set of Pokémon that can spawn and items that can be picked up there.

### Location Group
Location Groups group together multiple locations which are very closely related, such as parts of a cave, floors of a tower, sections of a route with different spawns and similar.

### Lootbox
Lootboxes in PokéOne contain random items and equipment (clothes, mounts). They come in two variants, red and blue lootboxes, where blue lootboxes contain one and red lootboxes three items. Blue lootboxes are obtained for free by just being online for a while, red lootboxes are obtained when leveling up the own trainer level, as reward for daily quests, or when bought with real money.

## M
### Mega Evolution, Mega Pokémon
Mega Evolutions are a game mechanic, where certain Pokémon can perform a temporary evolution during battle, if it holds a certain item. Mega Evolutions boost the Pokémons stats and may change its type and ability. Only one mega evolution can be performed per battle, and only a few select species can perform mega evolutions.

At the moment, Mega Evolutions are not available to the players of PokéOne. Some NPCs and bosses do however already use Mega Evolutions.

### Move
A move is a possible action that a Pokémon can take during a turn in battle. A move can inflict damage on the opponent, cause a status condition (sleep, paralysis...), reduce or increase stats and more. Damaging moves are either physical or special moves. Physical moves use the Attack stat of the attacker and the Defense stat of the defender to determine the damage. Special moves use the Special Attack and Special Defense stats instead. A Pokémon may know at most 4 different moves at once. Power Points limit how often a move can be used during battle. The Elemental Type of the move determines how effective it is.

### Move Damage Class
Move damage classes are categories for moves. They denote whether a move is a physical damaging move, a special damaging move, or a non-damaging move ("status move").

### Moveset
The moveset is the set of a moves a Pokémon knows at the time, and that can be used in battle. A Pokémon may known at most 4 moves at once. The moves can be selected from the set of moves which it can learn, called the "learnset".

### Move Tutor
A move tutor is an NPC which is able to teach one or more moves to a Pokémon.

## N
### Nature
Every Pokémon has exactly one nature. The nature of a Pokémon can affect its stats. A nature boosts one stat by 10% and decreases one stat by 10%. Some natures increase and decrease the same stat, having no effect, called "neutral natures". Natures can be supporting the important aspects of a Pokémon ("good natures") or be detrimental to the desired qualities ("bad natures"). Which natures are good or bad depends mostly on the species.

### Non-Player Character (NPC)
A human-like or Pokémon character that can be interacted with that is not controlled by an actual "real" player.

## O

## P
### Party 
In PokéOne, up to three players can form a spontaneous team, called a Party. Whenever any of these players encounter a wild Pokémon, all other players of the party will also enter the same battle, resulting in a triple battle against three wild Pokémon. A party may also tackle NPC and boss battles together, given the battle is unlocked/available for all players. Some battles are party-locked and unable to party on.

### Placed Item
A Placed Item is a concrete instance of an item which can be picked up in a specific location. Note that the entity "Item" denotes the **types** of items there are, while placed items are single **instances** of items, along with information about where to find them.

### Player versus Entity (PvE)
PvE is a type of battle, where the player fights against a computer-controlled entity such as NPC trainers, wild Pokémon and bosses.

### Player versus Player (PvP)
PvP battles are fought between two "real" human players.

### Pokémon, Pokémon Species, Pokémon Variety, Pokémon Form
The terms "Pokémon" and "Pokémon Species" are often used interchangeably. Within the project PokeOneWeb, these two terms are explicitly and consistently used for different things. The terms (Pokémon) Variety and (Pokémon) Form are terms introduced to best model the complex system of how some Pokémon Species contain multiple different kinds of Pokémon.

A **Pokémon Species** designates a type of Pokémon. The Pokémon Species are defined as the entries found in the Pokédex (Pokémon Index), an ingame tool that offers information about the different types of Pokémon.

A **Pokémon** is one single specific instance of a **Pokémon Species**. You may can catch infinitely many Pokémon of the same species.

**Pokémon Varieties** can be seen as subtype, or higher granularity type to the Pokémon Species. Some Pokémon Species include multiple different types of Pokémon, such as Vulpix vs. Alolan Vulpix (both have the same species, but have different types and moves). If two Pokémon belong to the same species but differ in anything else other than just visuals, they belong to different varieties. Varieties of the same species may differ in elemental types, base stats, evolution behaviour, learnset, gender ratio or available abilities.

**Pokémon Forms** are a subtype to Pokémon Varieties. Pokémon Forms are different types of Pokémon where all "functional" aspects such as types, base stats, evolution and so on are the same, but have different appearances (sprites). An example would be the various colors and wing patterns of Vivillon. Note that sprite differences due to gender as well as shiny variants are not considered separate forms.

Note that in other sources the term "Pokémon Form" is usually used for both Forms and Varieties as used here.

### PokéOne
PokéOne is a fan-made Pokémon game. It launched in 2018 and has been constantly expanded and improved since then. The game is a multiplayer-enabled remaked and extension of the original Pokémon Video Games.

### PokéOne Community
PokéOne Community is a group of players that host a website about PokéOne and organizes many ingame-events. Their focus is on community-related topics and events.

### PvP Tier
When composing teams for use in player-vs-player battles, The available Pokémon are ranked by their usefulness and viability for such matches. Typically, one or more tier systems are used for this, where every Pokémon is assigned one or multiple PvP-Tiers.

## Q
### Quest
A quest is a task in PokéOne, that when completed usually yields a rewards in money, experience and/or items. Quests can be part of the main story, some side story or small individual and/or repeatable tasks.

## R
### Region
The PokéOne ingame world is separated into multiple regions, which are then again separated into locations. Those regions which are remakes of the original Pokémon games are usually considered "main" regions. Other, PokéOne-invented regions are usually labelled as "side" regions. Areas, which are only accessible during events, are called "event" regions.

## S
### Season
In PokéOne, seasons (spring, summer, autumn, winter) occur. The current ingame season influences the availability of some Pokémon spawns, quest availabilities and some areas are only accessible during certain seasons. Furthermore, depending on the season, the various phases of an ingame day (morning, day, evening, night) are longer or shorter, and start and end at different ingame times. Ingame seasons are approximately 5 times shorter than "real" seasons and last for a few weeks each.

### Spawn
A spawn describes a way to obtain a Pokémon. The typical spawns are wild Pokémon where a certain species may spawn in a certain location through a specific method at a certain time and season with a certain rarity. Atypical ways to obtain Pokémon such as Fossil revival, NPC gifts, static encounters and so on, are also modeled as spawns.

### Stats
The stats of a Pokémon describe how well it performs during battles. Every Pokémon has a value in six stats: Hitpoints, (Physical) Attack, (Physical) Defense, Special Attack, Special Defense and Speed. The attack and defense stats determine how much damage the Pokémon deals or takes when physical or special damaging moves are used. Hitpoints define how much damage the Pokémon may take until it faints. Speed determines which Pokémon moves first during a turn.

The actual stats that are applied in battle are calculated from multiple components:
- Base stats (depends on species)
- Individual Values (determined randomly)
- Effort Values (can be trained by defeating certain Pokémon)
- Nature (boosts one stat, decreases one stat)
- Ability effects
- Item effects,
- Stat modifiers (from moves and abilities during battle)
- Field boosts (from moves and abilities, affecting multiple Pokémon)

The stats scale with the level of the Pokémon.

### Synchronize
Synchronize is an ability which is of special significance as it often plays an important role when catching Pokémon. If a Pokémon with the ability Synchronize is at the top of the team, a wild Pokémon has a 52% chance to have the same nature as the Synchronize Pokémon, instead of the 4% if natures would be random. This can be used to get a Pokémon with the desired nature much more easily.

## T
### Time of Day
An ingame day is split into morning, day, evening and night. The time of day influences some spawns and a few quests. The ingame times of day start and end at certain hours, which depend on the current ingame season. As ingame time is 5 times faster than real time, all times of day occur multiple time per real day and last for 1-2 hours each.

### Trade
In PokéOne, Pokémon, items and money (Poké Dollars) can be traded with other players. A trade chat or the discord channel is usually used to find trading partners.

## U

## V

## W

## X

## Y

## Z