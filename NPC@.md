* [Variable Function List](Variable-Function-List)

---

## Syntax

`NPC@/<NPC Index>/<NPC Variable Name>`

---

## Description

This function is an alternative to [NPC Variable Name List](Variable-Name-List#npc-variables) with only one major advantage compared to the others: It allows you to define the **\<NPC Index\>** and **\<NPC Variable Name\>** using another variable. 

---

## NPC Index

---

## NPC Variable List

The **\<NPC Variable Name\>** used for this function are the NPC values found here: [NPC Variable Name List](Variable-Name-List#npc-variables)

Put with the **NPC\_\<NPC Index\>** part removed. The values are below: 

* **Angle**
* **Angle2**
* **DeathTime**
* **DetectedSomeone**
* **DetectTime**
* **FightTime**
* **Immunity**
* **Index**
* **IsFighting**
* **Health**
* **Model**
* **Name**
* **RespawnTime**
* **Speed**
* **TeamID**
* **Target**
* **Pos\_\<x, y, z\>**

Note: The function also allows you to add NPC_\<The Variables listed here\> if you prefer that. 

## Example 1 - Displaying the health of a range of NPCs
Displaying the health of all NPCs between index 0 to 99 using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup NPC Index: $server_i$. Health: $NPC@/server_i/Health$.`

Creating the /addforpickup to enter the pickup for all server_i values between 0 to 99.

`/addforpickup 0 99 <Message pickup Index>`


