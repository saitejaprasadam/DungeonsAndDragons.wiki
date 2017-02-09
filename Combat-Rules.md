### Combat rules:
- Two characters are in combat C1 and C2:
- C1 rolls d20
    - If it's a 1, it's an automatic miss
    - If it's a 20, it's an automatic hit
    - else
        - it's a hit if value of roll + strength modifier > armour class of C2  
            - if it's a hit then, roll dice associated with weapon 
                - Damage = Dice roll + (strength modifier if it's a melee weapon, or dex modifier if it's ranged)
                - New Hit Points of C2 = Hit Points of C2 - Damage
