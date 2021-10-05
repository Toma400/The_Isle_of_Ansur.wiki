# Statpack Tutorial
***
## What is statpack?
Statpack is set of one or more .json files adding one of following features:
* [Races](https://github.com/Toma400/The_Isle_of_Ansur/wiki/Statpack-Tutorial#racesjson)
* [Classes](https://github.com/Toma400/The_Isle_of_Ansur/wiki/Statpack-Tutorial#classesjson)
* Items

For each of these features it is needed respectively named .json file (races.json, classes.json, items.json), by default, placed in "stats/name_of_statpack/" directory. File itself needs to contain specific keys and values.
* [General races/classes values](https://github.com/Toma400/The_Isle_of_Ansur/wiki/Statpack-Tutorial#list-of-general-player-statistics)
* General items values

Remember that your statpack folder name has to be lowercased and use underline instead of spaces. Folder name is considered as your mod ID and it is used for any further ID types (RID/CID/IID), therefore using other ways of writing it can cause issues.
Don't also forget about JSON syntax, since examples mentioned here shows how it should be done for one element. For more than one, you will need to follow syntax rules (files put in links can help to see syntax patterns). Remember that numerical values don't use quotation marks, same with booleans taking only `true/false` values.
***
## Races.json
Races represent main factor of creating character statistics, adding bonuses for attributes, powers, sometimes also perks and abilities.
You can start by seeing vanilla template uploaded [here](https://drive.google.com/file/d/1nLyoPmMxBYhFnm1TzhfKntHXuwhNqwOd/view?usp=sharing).

One of races uploaded can look like this:
```
{
  "baedoorian": [
    {
      "race_id": "ansur:baedoorian",
      "descript": "Human, Born in Baedoor",
      "atr_strength": 2,
      "atr_charisma": 1,
      "atr_intelligence": 1,
      "atr_endurance": -1,
      "pwr_tech": 3,
      "abil_firearms": 1,
      "abil_persuasion": 1,
      "spec_diamond": false,
      "spec_moon": false
    }
}
```
As you see, it contains key ("baedoorian" on top) and several values. While statistics are pretty straight-forward (you can see them listed [below](https://github.com/Toma400/The_Isle_of_Ansur/wiki/Statpack-Tutorial#list-of-general-player-statistics)), other values could be explained:
* `key` - name of your race, following rules of creating a folder (lowercase, underline). Used as a second part for RID.
* `race_id` - also called "RID". It is ID which will be used for race. Remember that RID is basically name of your mod's folder and key.
* `descript` - viewable name of your race in-game.
* `spec_diamond` - boolean value, set by default to false. Makes player ignore Tech - Magic relation penalty.
* `spec_moon` - boolean value, set by default to false. Makes player ignore Void - Connection relation penalty.

## Classes.json
Classes are almost identical to races, the difference is only focus: they mostly add abilities, and bonus for attributes is really rare. Perks can be added, though, same with powers. Using `spec_diamond/spec_moon` is not prohibited, but it's definitely lore-unfriendly, as this bonus comes only with race.

Example file with vanilla classes can be found [here](https://drive.google.com/file/d/1Dn0jOxeOzoqI2pqwwP3IiQA49IIyQ7kv/view?usp=sharing).

If you want to make your class exclusive to specific race, you can use `race_exclusive: RID` value, stating RID of selected race.

***
## List of general player statistics
It is list of all statistics values you can use for races/classes creation. Values effects in-game are further explained [here](https://github.com/Toma400/The_Isle_of_Ansur/wiki/List-of-statistics).
If you want to create bonus points to specific element, use positive value (n) - and for depleting element, use negative ones (-n).

#### Powers
`   'pwr_tech': n`
`   'pwr_magic': n`
`   'pwr_conn': n`
`   'pwr_void': n`

#### Attributes

`   'atr_charisma' : n`
`   'atr_dexterity' : n`
`   'atr_endurance' : n`
`   'atr_intelligence' : n`
`   'atr_strength' : n`

#### Abilities

* `   'abil_shortswords' : n`
`   'abil_longswords' : n`
`   'abil_archery' : n`
`   'abil_firearms' : n`
`   'abil_castspelling' : n`
* `   'abil_restoration_magic' : n`
`   'abil_transformation_magic' : n`
`   'abil_destruction_magic' : n`
`   'abil_necromancy' : n`
`   'abil_connection' : n`
* `   'abil_trade' : n`
`   'abil_persuasion' : n`
`   'abil_repair' : n`
`   'abil_traps' : n`
* `   'abil_resource_processing' : n`
`   'abil_tools' : n`
`   'abil_smithery' : n`
`   'abil_herbalism' : n`
`   'abil_alchemy' : n`
* `   'abil_lockpicking' : n`
`   'abil_sneaking' : n`
`   'abil_trapspotting' : n`
`   'abil_pickpocketing' : n`
* `   'abil_healing' : n`
`   'abil_cooking' : n`
`   'abil_survival' : n`
`   'abil_toughness' : n`

#### Perks
Perks should have usually boolean value (True/False). Boolean perks are listed with `m`, integer (numerical) perks are listed with `n`.

`   'perk_assassin_hit' : m`
`   'perk_trader_sight' : m`
`   'perk_vehicle_driving' : m`
`   'perk_toxin_immunity' : n`
`   'perk_animal_friend' : m`
`   'perk_animal_trainer' : m`