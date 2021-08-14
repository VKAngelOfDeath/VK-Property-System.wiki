* [Variable Function List](Variable-Function-List)

---

## Syntax

`player_ObjectBump_<Object Variable Name>`

---

## Description

Gets the variable value of a random player in the property. In cases where the property is empty, the function will always give the value NO\_VALUE. 

---

## Player Variable List

A list of variable values can be found here: [Player Variable Name List](Variable-Name-List#player-variables)

By simply replacing **player** with **player\_Random** like below:

* **player\_Random\_Action**
* **player\_Random\_Admin\_Level**
* **player\_Random\_Alpha**
* **player\_Random\_Ammo**
* **player\_Random\_Angle**
* **player\_Random\_Armour**
* **player\_Random\_Away**
* **player\_Random\_CanAttack**
* **player\_Random\_CanDriveby**
* **player\_Random\_Event\_Level**
* **player\_Random\_FPS**
* **player\_Random\_Frozen**
* **player\_Random\_GetAmmoAtSlot\_\<0-8\>**
* **player\_Random\_GetCount**
* **player\_Random\_GetWeaponAtSlot\_\<0-8\>**
* **player\_Random\_Has\_PropUpgrade\_\<ID\>**
* **player\_Random\_Health**
* **player\_Random\_ID**
* **player\_Random\_Immunity**
* **player\_Random\_Index**
* **player\_Random\_IsCrouching**
* **player\_Random\_IsDrowning**
* **player\_Random\_IsDrunk**
* **player\_Random\_IsOnFire**
* **player\_Random\_IsOnRadar**
* **player\_Random\_IsSpawned**
* **player\_Random\_Max\_Index**
* **player\_Random\_Name**
* **player\_Random\_Name\_Colored**
* **player\_Random\_Ping**
* **player\_Random\_Pos\_\<x,y,z\>**
* **player\_Random\_Property\_Cash**
* **player\_Random\_Property\_Deaths**
* **player\_Random\_Property\_Kills**
* **player\_Random\_Property\_Level**
* **player\_Random\_Score**
* **player\_Random\_Skin**
* **player\_Random\_Speed\_\<x,y,z\>**
* **player\_Random\_State**
* **player\_Random\_Typing**
* **player\_Random\_Team**
* **player\_Random\_Vehicle**
* **player\_Random\_WantedLevel**
* **player\_Random\_Weapon**
* **player\_Random\_World**
---

## Example 1 - Random Killer Selection

Creating a variable that stores the name of a randomly selected killer.

`/addvariablepickup var\_killer $random\_player\_name$`

Sending a message to a message to everyone about the killer using [Message Pickups](Property-Commands#message-pickups) and [player@](player@).

`/addmsgallpickup The killer is: $var\_killer$. His ping is: $player@var\_killer/ping$. His FPS is: $player@var\_killer/FPS$`

Creating an /addtriggerpickup2 so that both pickups are triggered/entered when entering the /addtriggerpickup2.

`/addtriggerpickup2 <Variable Pickup Index> <Msgall Pickup Index>`
 