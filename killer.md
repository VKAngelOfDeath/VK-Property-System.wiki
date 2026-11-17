* [Variable Function List](Variable-Function-List)

---

## Syntax

`killer_<Player Variable Name>`

---

## Description

Gets the variable values of the player who most recently killed another player in the property. Only recommended to be used with pickups triggered by `/setpropkillpickup`.

Note: This variable always returns `NO_VALUE` if the player has left the server or is not inside the property.

---

## Player Variable List

A list of variable values can be found here: [Player Variable Name List](Variable-Name-List#player-variables)

By simply replacing **player** with **killer** like below:

* **killer_Action**
* **killer_Admin_Level**
* **killer_Alpha**
* **killer_Ammo**
* **killer_Angle**
* **killer_Armour**
* **killer_Away**
* **killer_CanAttack**
* **killer_CanDriveby**
* **killer_Event_Level**
* **killer_FPS**
* **killer_Frozen**
* **killer_GetAmmoAtSlot_<0-8>**
* **killer_GetCount**
* **killer_GetWeaponAtSlot_<0-8>**
* **killer_Has_PropUpgrade_<ID>**
* **killer_Health**
* **killer_ID**
* **killer_Immunity**
* **killer_Index**
* **killer_IsCrouching**
* **killer_IsDrowning**
* **killer_IsDrunk**
* **killer_IsOnFire**
* **killer_IsOnRadar**
* **killer_IsSpawned**
* **killer_Max_Index**
* **killer_Name**
* **killer_Name_Colored**
* **killer_Ping**
* **killer_Pos_<x,y,z>**
* **killer_Property_Cash**
* **killer_Property_Deaths**
* **killer_Property_Kills**
* **killer_Property_Level**
* **killer_Score**
* **killer_Skin**
* **killer_Speed_<x,y,z>**
* **killer_State**
* **killer_Typing**
* **killer_Team**
* **killer_Vehicle**
* **killer_WantedLevel**
* **killer_Weapon**
* **killer_World**

---

## Example 1 - Displaying the latest kill

Creating a message pickup that displays the name of the killer and victim from the latest kill.

`/addmsgallpickup $killer_name$ killed $victim_name$.`

Assigning the message pickup to the property's kill pickup.

`/setpropkillpickup <Property ID> <Message Pickup Index>`

Whenever a player kills another player, the message pickup will be triggered and display a message similar to:

`VK.Angel.OfDeath killed Andri.`

for everyone in the property.