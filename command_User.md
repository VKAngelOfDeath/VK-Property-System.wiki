* [Variable Function List](Variable-Function-List)

---

## Syntax

`command_User_<Player Variable Name>`

---

## Description

This command allows you to get player variables of the latest player who typed a /p command. Only recommended to be used on pickups entered/triggered with /changepickupcommand.

---

## Player Variable List

A list of variable values can be found here: [Player Variable Name List](Variable-Name-List#player-variables)

By simply replacing **player** with **command_User** like below:

* **command_User\_Action**
* **command_User\_Admin\_Level**
* **command_User\_Alpha**
* **command_User\_Ammo**
* **command_User\_Angle**
* **command_User\_Armour**
* **command_User\_Away**
* **command_User\_CanAttack**
* **command_User\_CanDriveby**
* **command_User\_Event\_Level**
* **command_User\_FPS**
* **command_User\_Frozen**
* **command_User\_GetAmmoAtSlot\_\<0-8\>**
* **command_User\_GetCount**
* **command_User\_GetWeaponAtSlot\_\<0-8\>**
* **command_User\_Has\_PropUpgrade\_\<ID\>**
* **command_User\_Health**
* **command_User\_ID**
* **command_User\_Immunity**
* **command_User\_Index**
* **command_User\_IsCrouching**
* **command_User\_IsDrowning**
* **command_User\_IsDrunk**
* **command_User\_IsOnFire**
* **command_User\_IsOnRadar**
* **command_User\_IsSpawned**
* **command_User\_Max\_Index**
* **command_User\_Name**
* **command_User\_Name\_Colored**
* **command_User\_Ping**
* **command_User\_Pos\_\<x,y,z\>**
* **command_User\_Property\_Cash**
* **command_User\_Property\_Deaths**
* **command_User\_Property\_Kills**
* **command_User\_Property\_Level**
* **command_User\_Score**
* **command_User\_Skin**
* **command_User\_Speed\_\<x,y,z\>**
* **command_User\_State**
* **command_User\_Typing**
* **command_User\_Team**
* **command_User\_Vehicle**
* **command_User\_WantedLevel**
* **command_User\_Weapon**
* **command_User\_World**

---
## Example 1 - Creating /p bringall

Creating a teleport pickup to teleport a player who enters the pickup to the command user. 

`/addtelepickup2 $command_user_pos_x$ $command_user_pos_y$ $command_user_pos_z$`

Displaying a message for when a player is brought [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup $command_user_name_colored$ brought you to his location.`

Creating a /addtriggerallpickup to make all players trigger the message pickup and the teleport when the /addtriggerallpickup is entered.

`/addtriggerallpickup <Message Pickup Index> <Teleport Pickup Index>`

Defines a command using 

`/changepickupcommand <Addtriggerall Index> bringall`

So that the /addtriggerallpickup is triggered when someone types /p bringall

Changing the level of the /addtriggerallpickup to 4 so that only shared owners of the property with a level of 4 can use the command. 

`/changepickuplevel <Addtriggerall Index> 4`