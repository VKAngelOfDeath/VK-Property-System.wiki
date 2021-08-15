* [Variable Name List](Variable-Name-List)

---

## Syntax

`player_Has_PropUpgrade_<ID>`

---

## Description

Returns the text true if the player has the property upgrade **<ID>** otherwise returns the text false.

---

## Display
Displaying the variable using a [Message Pickup](Property-Commands#Upgrade-Commands).

Displays if a player has upgrade ID 5.

`/addmsgpickup player_Has_PropUpgrade_5`

See [Upgrade Commands](Property-Commands#Upgrade-Commands) for a list of upgrade commands. 

---

## Condition Examples
Adding Condition using [/changepickupcondition](/changepickupcondition).

A condition that a player needs to have upgrade 5 AND 2 to enter the pickup with index <Pickup Index>.
`/changepickupcondition <Pickup Index> player_Has_PropUpgrade_5 == true and player_Has_PropUpgrade_2 == true`