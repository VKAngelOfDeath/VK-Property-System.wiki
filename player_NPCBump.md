* [Variable Function List](Variable-Function-List)

---

## Syntax

`player_NPCBump_<NPC Variable Name>`

---

## Description

Gets the variable value of the NPC the player last bumped or ran into. 

---

## NPC Variable List

A list of NPC variables can be found here: [NPC Variable Name List](Variable-Name-List#npc-variables)

Simply replace NPC\_\<NPC\>\ with player\_NPCBump\ like below:

* **player\_NPCBump\_Angle**
* **player\_NPCBump\_Angle2**
* **player\_NPCBump\_DeathTime**
* **player\_NPCBump\_DetectedSomeone**
* **player\_NPCBump\_DetectTime**
* **player\_NPCBump\_FightTime**
* **player\_NPCBump\_Immunity**
* **player\_NPCBump\_Index**
* **player\_NPCBump\_IsFighting**
* **player\_NPCBump\_Health**
* **player\_NPCBump\_Model**
* **player\_NPCBump\_Name**
* **player\_NPCBump\_RespawnTime**
* **player\_NPCBump\_Speed**
* **player\_NPCBump\_TeamID**
* **player\_NPCBump\_Target**
* **player\_NPCBump\_Pos\_\<x, y, z\>**

---

## Display
Displaying the variable using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup`

---


## Condition Examples
Adding Condition using [/changepickupcondition](/changepickupcondition).

A condition that ... to enter the pickup with index <Pickup Index>.

`/changepickupcondition <Pickup Index> `