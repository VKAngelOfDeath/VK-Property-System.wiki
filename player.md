* [Variable Function List](Variable-Function-List)

---

## Syntax

`player_<Player>_<Player Variable Name>`

---

## Description

This function allows you to get the variable values of a specific player through an ID or name. 

The function gives the value: NO_VALUE if a player is not found inside the property.

---

## Player Variable List

A list of variable values can be found here: [Player Variable Name List](Variable-Name-List#player-variables)

By simply replacing **player** with **player_\<Player\>** like below:

* **player_\<Player\>\_Action**
* **player_\<Player\>\_Admin\_Level**
* **player_\<Player\>\_Alpha**
* **player_\<Player\>\_Ammo**
* **player_\<Player\>\_Angle**
* **player_\<Player\>\_Armour**
* **player_\<Player\>\_Away**
* **player_\<Player\>\_CanAttack**
* **player_\<Player\>\_CanDriveby**
* **player_\<Player\>\_Event\_Level**
* **player_\<Player\>\_FPS**
* **player_\<Player\>\_Frozen**
* **player_\<Player\>\_GetAmmoAtSlot\_\<0-8\>**
* **player_\<Player\>\_GetCount**
* **player_\<Player\>\_GetWeaponAtSlot\_\<0-8\>**
* **player_\<Player\>\_Has\_PropUpgrade\_\<ID\>**
* **player_\<Player\>\_Health**
* **player_\<Player\>\_ID**
* **player_\<Player\>\_Immunity**
* **player_\<Player\>\_Index**
* **player_\<Player\>\_IsCrouching**
* **player_\<Player\>\_IsDrowning**
* **player_\<Player\>\_IsDrunk**
* **player_\<Player\>\_IsOnFire**
* **player_\<Player\>\_IsOnRadar**
* **player_\<Player\>\_IsSpawned**
* **player_\<Player\>\_Max\_Index**
* **player_\<Player\>\_Name**
* **player_\<Player\>\_Name\_Colored**
* **player_\<Player\>\_Ping**
* **player_\<Player\>\_Pos\_\<x,y,z\>**
* **player_\<Player\>\_Property\_Cash**
* **player_\<Player\>\_Property\_Deaths**
* **player_\<Player\>\_Property\_Kills**
* **player_\<Player\>\_Property\_Level**
* **player_\<Player\>\_Score**
* **player_\<Player\>\_Skin**
* **player_\<Player\>\_Speed\_\<x,y,z\>**
* **player_\<Player\>\_State**
* **player_\<Player\>\_Typing**
* **player_\<Player\>\_Team**
* **player_\<Player\>\_Vehicle**
* **player_\<Player\>\_WantedLevel**
* **player_\<Player\>\_Weapon**
* **player_\<Player\>\_World**

---

## Player
For the **\<Player\>** you must enter a player ID or name. A player's ID can be seen by holding F5 or by using /id.

---

## Example

The health of a player with ID 5 can be displayed using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup $player_5_health$`

 