### Objects in the game:
- **Character**
    * Types:
        * Player Character
        * Monster Character (non player)
    * Class:
        * Fighter
        * Ranger
        * Rogue
    * Abilities
        * Strength
        * Dexterity
        * Constitution
    * Levels
    * Constitution Modifier (CM)
    * Ability Modifier
    * Gold Pieces
* Weapons
* Armour
* Map
* Campaign
* Dice
* Treasure Chest


### Object Relationships:
* A campaign has multiple maps.
* A map has an associated Player Character and multiple non-player Characters.
    * These characters are combat characters. 
* A map has (treasure) chests.
* A campaign has a store that stores weapons found in chest.

### Object Description
* Ability:
    * Type: Dex, Str, Con
    * Score: calculated using 4d6
    * Modifier: Ceil((Score-10)/2)
* Weapon:
    * name: longsword, Bow, Javelin, Pike
    * Type: Mellee or Ranged
    * Hit Score: Weapons dice role + (strength modifier if it's melee weapon, or dex modifier if it's ranged).
* Armour:
    * name: chain shirt, leather armour
    * Armour Class: (base class score associated with armour) + dex modifier
* Armour Modifier:
    * name: sheild
    * Modifying Score: associated with type of armour 
    * Armour Class: (Armour Class of Armour) + Modifying Score


