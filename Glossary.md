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

### Item Stat Boost

## J

## K

## L
### Learnset

### Level

### Location

### Location Group

### Lootbox

## M
### Mega Evolution, Mega Pokémon

### Move

### Move Damage Class

### Moveset

### Move Tutor

## N
### Nature

### Non-Player Character (NPC)

## O

## P
### Party 

### Placed Item

### Player versus Entity (PvE)

### Player versus Player (PvP)

### Pokémon, Pokémon Species, Pokémon Variety, Pokémon Form

### PokéOne

### PokéOneCommunity

### PvP Tier

## Q
### Quest

## R
### Region

## S
### Season

### Spawn

### Stat

### Synchronize

## T
### Time of Day

### Trade

## U
### Unofficial PokéOne Guide

## V

## W

## X

## Y

## Z