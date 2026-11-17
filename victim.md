* [Variable Function List](Variable-Function-List)

---

## Syntax

`victim_<Player Variable Name>`

---

## Description

Gets the variable values of the player who most recently died within the property. Recommended for use with `/setpropkillpickup`

Note: This variable always returns `NO_VALUE` if the player has left the server or is not inside the property.

---

## Player Variable List

A list of variable values can be found here: [Player Variable Name List](Variable-Name-List#player-variables)

By simply replacing **player** with **victim** like below:

* **victim_Action**
* **victim_Admin_Level**
* **victim_Alpha**
* **victim_Ammo**
* **victim_Angle**
* **victim_Armour**
* **victim_Away**
* **victim_CanAttack**
* **victim_CanDriveby**
* **victim_Event_Level**
* **victim_FPS**
* **victim_Frozen**
* **victim_GetAmmoAtSlot_<0-8>**
* **victim_GetCount**
* **victim_GetWeaponAtSlot_<0-8>**
* **victim_Has_PropUpgrade_<ID>**
* **victim_Health**
* **victim_ID**
* **victim_Immunity**
* **victim_Index**
* **victim_IsCrouching**
* **victim_IsDrowning**
* **victim_IsDrunk**
* **victim_IsOnFire**
* **victim_IsOnRadar**
* **victim_IsSpawned**
* **victim_Max_Index**
* **victim_Name**
* **victim_Name_Colored**
* **victim_Ping**
* **victim_Pos_<x,y,z>**
* **victim_Property_Cash**
* **victim_Property_Deaths**
* **victim_Property_Kills**
* **victim_Property_Level**
* **victim_Score**
* **victim_Skin**
* **victim_Speed_<x,y,z>**
* **victim_State**
* **victim_Typing**
* **victim_Team**
* **victim_Vehicle**
* **victim_WantedLevel**
* **victim_Weapon**
* **victim_World**

---

## Example 1 - Displaying the latest kill

Creating a message pickup that displays the name of the killer and victim from the latest kill.

`/addmsgallpickup $killer_name$ killed $victim_name$.`

Assigning the message pickup to the property's kill pickup.

`/setpropkillpickup <Property ID> <Message Pickup Index>`

Whenever a player kills another player, the message pickup will be triggered and display a message similar to:

`VK.Angel.OfDeath killed Andri.`

for everyone in the property.

---

## Example 2 - Displaying the latest death

Creating a message pickup that displays the name of the player who most recently died.

`/addmsgallpickup $victim_name$ was the last one to die.`

If VK.Angel.OfDeath uses `/kill` or is killed by Andri, the message will display:

`VK.Angel.OfDeath was the last one to die.`

Note: This only works if at least one player has died and that player is inside the property. Otherwise, it will display `NO_VALUE`.