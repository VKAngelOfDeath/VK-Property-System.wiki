* [Variable Function List](Variable-Function-List)

---

## Syntax

`player2_<Player>_<Player Variable Name>`

---

## Description

This function is an alternative to [player\_\<Player\>_\<Player Variable Name\>](player) which uses the player index instead of the player ID to get player variables. 

The function gives the value: NO_VALUE if a player is not found inside the property.

---

## Player Variable List

A list of variable values can be found here: [Player Variable Name List](Variable-Name-List#player-variables)

By simply replacing **player** with **player2_\<Player Index\>** like below:

* **player2_\<Player\>\_Action**
* **player2_\<Player\>\_Admin\_Level**
* **player2_\<Player\>\_Alpha**
* **player2_\<Player\>\_Ammo**
* **player2_\<Player\>\_Angle**
* **player2_\<Player\>\_Armour**
* **player2_\<Player\>\_Away**
* **player2_\<Player\>\_CanAttack**
* **player2_\<Player\>\_CanDriveby**
* **player2_\<Player\>\_Event\_Level**
* **player2_\<Player\>\_FPS**
* **player2_\<Player\>\_Frozen**
* **player2_\<Player\>\_GetAmmoAtSlot\_\<0-8\>**
* **player2_\<Player\>\_GetCount**
* **player2_\<Player\>\_GetWeaponAtSlot\_\<0-8\>**
* **player2_\<Player\>\_Has\_PropUpgrade\_\<ID\>**
* **player2_\<Player\>\_Health**
* **player2_\<Player\>\_ID**
* **player2_\<Player\>\_Immunity**
* **player2_\<Player\>\_Index**
* **player2_\<Player\>\_IsCrouching**
* **player2_\<Player\>\_IsDrowning**
* **player2_\<Player\>\_IsDrunk**
* **player2_\<Player\>\_IsOnFire**
* **player2_\<Player\>\_IsOnRadar**
* **player2_\<Player\>\_IsSpawned**
* **player2_\<Player\>\_Max\_Index**
* **player2_\<Player\>\_Name**
* **player2_\<Player\>\_Name\_Colored**
* **player2_\<Player\>\_Ping**
* **player2_\<Player\>\_Pos\_\<x,y,z\>**
* **player2_\<Player\>\_Property\_Cash**
* **player2_\<Player\>\_Property\_Deaths**
* **player2_\<Player\>\_Property\_Kills**
* **player2_\<Player\>\_Property\_Level**
* **player2_\<Player\>\_Score**
* **player2_\<Player\>\_Skin**
* **player2_\<Player\>\_Speed\_\<x,y,z\>**
* **player2_\<Player\>\_State**
* **player2_\<Player\>\_Typing**
* **player2_\<Player\>\_Team**
* **player2_\<Player\>\_Vehicle**
* **player2_\<Player\>\_WantedLevel**
* **player2_\<Player\>\_Weapon**
* **player2_\<Player\>\_World**

---

## Player

For the **\<Player\>** you must enter a player index or name. Index 0 means the first player to enter your property after it has been reset. Index 1 means the second player, Index 2 the third player, etc...

---

## Example

The health of a player with index 3 (the third player to enter the property after it has been empty) can be displayed using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup $player2_3_health$`