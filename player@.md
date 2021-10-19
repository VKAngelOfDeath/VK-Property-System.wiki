* [Variable Function List](Variable-Function-List)

---

## Syntax

`Player@/<Player>/<Player Variable Name>`

---

## Description

This function is an alternative to [player_\<Player\>_\<Player Variable Name\>](player) with one major difference: you can put a variable name into **\<Player\>** and **\<Player Variable Name\>**. If a variable name is put into the function, the value of the variable will be used. 

The function gives the value: NO_VALUE if a Player is not found inside the property. You can debug the function using: /debugmode 1-2.

---

## Player
The **\<Player\>** here is the name or ID of the player. You can also put a variable name into it. If you enter a variable name the function will use the value of the variable name for the name/ID.

---

## Player Variable List

The **\<Player Variable Name\>** used for this function are the Player values found here: [Player Variable Name List](Variable-Name-List#Player-variables) but with the **Player\_** part removed. 

The variables names you can use are below: 

* **Action**
* **Admin\_Level**
* **Alpha**
* **Ammo**
* **Angle**
* **Armour**
* **Away**
* **CanAttack**
* **CanDriveby**
* **Event\_Level**
* **FPS**
* **Frozen**
* **GetAmmoAtSlot\_\<0-8\>**
* **GetCount**
* **GetWeaponAtSlot\_\<0-8\>**
* **Has\_PropUpgrade\_\<ID\>**
* **Health**
* **ID**
* **Immunity**
* **Index**
* **IsCrouching**
* **IsDrowning**
* **IsDrunk**
* **IsOnFire**
* **IsOnRadar**
* **IsSpawned**
* **Max\_Index**
* **Name**
* **Name\_Colored**
* **Ping**
* **Pos\_\<x,y,z\>**
* **Property\_Cash**
* **Property\_Deaths**
* **Property\_Kills**
* **Property\_Level**
* **Score**
* **Skin**
* **Speed\_\<x,y,z\>**
* **State**
* **Typing**
* **Team**
* **Vehicle**
* **WantedLevel**
* **Weapon**
* **World**

---
## Example - Displaying the name of a Player from a variable value

Adding a variable pickup that stores the name of the killer. The killer is selected as the last person to enter the pickup

`/addvariablepickup var_Player_Killer $player_name$`

Displaying the name and Health of the killer who last entered the pickup:

`/addmsgpickup Name of the killer: $Player@/var_Player_Killer/Name_Coloured$. Health: $Player@/var_Player_Killer/Health$.`

