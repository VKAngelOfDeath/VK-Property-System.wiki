* [Variable Name List](Variable-Name-List)
---
## Syntax
condition that a player

`player_GetAmmoAtSlot_<0-8>`

---

## Description
Displays the ammo the player has in his weapon slot depending on the value 0 to 8 you put into **\<0-8\>** of **player_GetAmmoAtSlot_\<0-8\>**

| Slot | Weapons                             |
|------|-------------------------------------|
| 0    | Hats, unarmed, Brass, etc...        |
| 1    | Katana, chainsaw, hammer, etc...    |
| 2    | Grenades, molotov, tear gas, etc... |
| 3    | Colt45, Python, etc...              |
| 4    | Stubby, Spaz, Shotgun, etc...       |
| 5    | Uzi, MP5, Ingram, etc...            |
| 6    | M4, Ruger, etc...                   |
| 7    | M60, RPG, Minigun, etc...           |
| 8    | Laser sniper, sniper, etc...        |

Link for weapon IDs: http://wiki.thijn.ovh/index.php?title=Weapons

---
## Display
[Message Pickups](Property-Commands#message-pickups)

---
## Condition Examples
Condition that a player 

`/changepickupcondition <Pickup Index> player_GetAmmoAtSlot_3 == 17`

---