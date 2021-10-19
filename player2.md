* [Variable Function List](Variable-Function-List)

---

## Syntax

`player2_<Player Index/Name>_<Player Variable Name>`

---

## Description

This function is an alternative to [player ID/Name>_<Player Variable Name>](player)

Gets the variable values of a player with the index you enter into the function. Index 0 always means the first player to enter the property after it has been empty, Index 1 means the second player who entered, etc...

If the player is not found or if the player is not in the property the value NO_VALUE is the returned value. 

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

For the **\<Player Index\>** you can enter a number or variable name. If you enter a variable name the function will use the value of the variable name for the index. 

---

## Example

The health of a player with index 3 (the third player to enter the property after it has been empty) can be displayed using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup $player2_3_health$`