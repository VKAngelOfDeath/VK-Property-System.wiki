* [Variable Function List](Variable-Function-List)

---

## Syntax

`player_<Player ID>_<Player Variable Name>`

---

## Description

Gets the variable values of a player with the ID you enter into the function. You can find the ID of a player by holding F5 and checking the player list. If the player ID is not found or the player is not in the property the value NO_VALUE is the returned value. 

---

## Player Variable List

A list of variable values can be found here: [Player Variable Name List](Variable-Name-List#player-variables)

By simply replacing **player** with **player_\<Player ID\>** like below:

* **player_\<Player ID\>\_Action**
* **player_\<Player ID\>\_Admin\_Level**
* **player_\<Player ID\>\_Alpha**
* **player_\<Player ID\>\_Ammo**
* **player_\<Player ID\>\_Angle**
* **player_\<Player ID\>\_Armour**
* **player_\<Player ID\>\_Away**
* **player_\<Player ID\>\_CanAttack**
* **player_\<Player ID\>\_CanDriveby**
* **player_\<Player ID\>\_Event\_Level**
* **player_\<Player ID\>\_FPS**
* **player_\<Player ID\>\_Frozen**
* **player_\<Player ID\>\_GetAmmoAtSlot\_\<0-8\>**
* **player_\<Player ID\>\_GetCount**
* **player_\<Player ID\>\_GetWeaponAtSlot\_\<0-8\>**
* **player_\<Player ID\>\_Has\_PropUpgrade\_\<ID\>**
* **player_\<Player ID\>\_Health**
* **player_\<Player ID\>\_ID**
* **player_\<Player ID\>\_Immunity**
* **player_\<Player ID\>\_Index**
* **player_\<Player ID\>\_IsCrouching**
* **player_\<Player ID\>\_IsDrowning**
* **player_\<Player ID\>\_IsDrunk**
* **player_\<Player ID\>\_IsOnFire**
* **player_\<Player ID\>\_IsOnRadar**
* **player_\<Player ID\>\_IsSpawned**
* **player_\<Player ID\>\_Max\_Index**
* **player_\<Player ID\>\_Name**
* **player_\<Player ID\>\_Name\_Colored**
* **player_\<Player ID\>\_Ping**
* **player_\<Player ID\>\_Pos\_\<x,y,z\>**
* **player_\<Player ID\>\_Property\_Cash**
* **player_\<Player ID\>\_Property\_Deaths**
* **player_\<Player ID\>\_Property\_Kills**
* **player_\<Player ID\>\_Property\_Level**
* **player_\<Player ID\>\_Score**
* **player_\<Player ID\>\_Skin**
* **player_\<Player ID\>\_Speed\_\<x,y,z\>**
* **player_\<Player ID\>\_State**
* **player_\<Player ID\>\_Typing**
* **player_\<Player ID\>\_Team**
* **player_\<Player ID\>\_Vehicle**
* **player_\<Player ID\>\_WantedLevel**
* **player_\<Player ID\>\_Weapon**
* **player_\<Player ID\>\_World**

---

## Example

The health of a player with ID 5 can be displayed using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup $player_5_health$`

 