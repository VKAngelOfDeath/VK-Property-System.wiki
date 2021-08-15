* [Variable Function List](Variable-Function-List)

---

## Syntax

`player_Cond@/<Argument 1>/<Argument 2>/<Argument 3>/../<Argument n-1>/<Argument n>`

---

## Description

Gets the name of a random player selected from the players in the property that meets the condition entered into the function. The function gives the value NO_VALUE if it can not find a player that meets the condition. 

The inputs to the command are similar to [cond@](cond@). 

---

## Use Cases

* You want to select a random player but don't want the function to select from all players in the property like how it's done in [player\_random\_\<Player Variable Name\>](player_random)
* You want to check if a certain condition is true for any players in the property. For example: is everyone dead? 

---

## Example 1 - Selecting a random team member.

You want to select a random team member of team ID 5 using [Message Pickups](Property-Commands#message-pickups)

`/addmsgpickup The next person to compete is: player_cond@player_team/==/5`

---

## Example 2 - Check so no one is AFK

A condition all players must not be AFK to enter a pickup

`/changepickupcondition <Pickup Index> player_cond@player_away/==/true == NO_VALUE`

If player_cond@ returns the name of a player it means that at least one person is AFK. 



