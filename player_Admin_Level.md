* [Variable Name List](Variable-Name-List)
---

## Syntax

`$player_Admin_Level$`

---

## Description
Returns the admin level of a player.

---

## Display
Displaying the variable using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup Admin Level: $player_Admin_Level$.`

---
## Conditions
Adding Condition using [/changepickupcondition](/changepickupcondition).

Condition that a player has to be a VK server admin to enter the pickup. 

`/changepickupcondition <Pickup Index> player_Admin_Level >= 3`