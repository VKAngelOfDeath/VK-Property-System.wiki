* [Variable Function List](Variable-Function-List)

---

## Syntax

`player2_<Player Index/Name>_<Player Variable Name>`

---

## Description

This function is an alternative to [player\_\<Player ID/Name\>_\<Player Variable Name\>](player). It allows you to use the **player_index** instead of the **player_id** in your function. 

The function returns the value: NO_VALUE if a player is not found inside the property.

---

## Player Variable List

A list of variable values can be found here: [Player Variable Name List](Variable-Name-List#player-variables)

By simply replacing **player** with **player2_\<Player Index\>** like below:

* **player2_\<Player Index\>\_Action**
* **player2_\<Player Index\>\_Admin\_Level**
* **player2_\<Player Index\>\_Alpha**
* **player2_\<Player Index\>\_Ammo**
* **player2_\<Player Index\>\_Angle**
* **player2_\<Player Index\>\_Armour**
* **player2_\<Player Index\>\_Away**
* **player2_\<Player Index\>\_CanAttack**
* **player2_\<Player Index\>\_CanDriveby**
* **player2_\<Player Index\>\_Event\_Level**
* **player2_\<Player Index\>\_FPS**
* **player2_\<Player Index\>\_Frozen**
* **player2_\<Player Index\>\_GetAmmoAtSlot\_\<0-8\>**
* **player2_\<Player Index\>\_GetCount**
* **player2_\<Player Index\>\_GetWeaponAtSlot\_\<0-8\>**
* **player2_\<Player Index\>\_Has\_PropUpgrade\_\<ID\>**
* **player2_\<Player Index\>\_Health**
* **player2_\<Player Index\>\_ID**
* **player2_\<Player Index\>\_Immunity**
* **player2_\<Player Index\>\_Index**
* **player2_\<Player Index\>\_IsCrouching**
* **player2_\<Player Index\>\_IsDrowning**
* **player2_\<Player Index\>\_IsDrunk**
* **player2_\<Player Index\>\_IsOnFire**
* **player2_\<Player Index\>\_IsOnRadar**
* **player2_\<Player Index\>\_IsSpawned**
* **player2_\<Player Index\>\_Max\_Index**
* **player2_\<Player Index\>\_Name**
* **player2_\<Player Index\>\_Name\_Colored**
* **player2_\<Player Index\>\_Ping**
* **player2_\<Player Index\>\_Pos\_\<x,y,z\>**
* **player2_\<Player Index\>\_Property\_Cash**
* **player2_\<Player Index\>\_Property\_Deaths**
* **player2_\<Player Index\>\_Property\_Kills**
* **player2_\<Player Index\>\_Property\_Level**
* **player2_\<Player Index\>\_Score**
* **player2_\<Player Index\>\_Skin**
* **player2_\<Player Index\>\_Speed\_\<x,y,z\>**
* **player2_\<Player Index\>\_State**
* **player2_\<Player Index\>\_Typing**
* **player2_\<Player Index\>\_Team**
* **player2_\<Player Index\>\_Vehicle**
* **player2_\<Player Index\>\_WantedLevel**
* **player2_\<Player Index\>\_Weapon**
* **player2_\<Player Index\>\_World**

---

## Player Index

For the **\<Player Index/Name\>** you must enter a player index or name. Index 0 means the first player to enter your property after it has been reset. Index 1 means the second player, Index 2 the third player, etc...

---

## Example

The health of a player with index 3 (the third player to enter the property after it has been empty) can be displayed using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup $player2_3_health$`