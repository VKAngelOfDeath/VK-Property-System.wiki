* [Variable Name List](Variable-Name-List)
---

## Syntax

`$player_Action$`

---

## Description

Displays the action ID of the player. Some IDs of interest: 12, 16 and 17 are for when aiming. 42 & 43 are for when a player gets knocked down.

---

## Display
Displaying the variable using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup action ID: $player_action$`

---

## Condition Examples

Adding Condition using [/changepickupcondition](/changepickupcondition).

Condition that a player has to be shooting to use the pickup index. 

`/changepickupcondition <Pickup Index> player_action == 12 or player_action == 16 or player_action == 17`

Condition that a player has to not be knocked down when using the pickup index.

`/changepickupcondition <Pickup Index> player_action != 42 and player_action != 43`