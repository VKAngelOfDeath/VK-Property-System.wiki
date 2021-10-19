* [Variable Function List](Variable-Function-List)

---

## Syntax

`NPC@/<NPC Index>/<NPC Variable Name>`

---

## Description

This function is an alternative to [NPC Variable Name List](Variable-Name-List#npc-variables) with one major difference: you can put a variable name into **\<NPC Index\>** and **\<NPC Variable Name\>**. If a variable name is put into the function, the value of the variable will be used. 

The function is supported in /debugmode 1-2 and returns errors/warnings if you enter invalid values into the function

---

## Use Cases

* For when your minigame requires you to store NPC indexes inside a variable.
* For when you want to utilize /addforpickup to get NPC values for a range of NPCs (Really useful in advanced scripts). 
* For when you want to make NPC-related commands using /changepickupcommand and [Command Variable Name List](Variable-Name-List#command-variables) for your /npcpickups. 

---

## NPC Index

For the **\<NPC Index\>** you can enter a number or variable name. If you enter a variable name the function will use the value of the variable name for the index. 

---

## NPC Variable List

The **\<NPC Variable Name\>** used for this function are the NPC values found here: [NPC Variable Name List](Variable-Name-List#npc-variables) but with the **NPC\_\<NPC Index\>** part removed. 

The variables names you can use are below: 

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

#

**Note:** 
* The function also allows you to add NPC_\<The Variables listed above\> if you prefer that. 
* You can also enter a variable name into the function. If you do, the function takes the value of that variable. If your variable doesn't store any of the above values, it will return an error in /debugmode 1-2


---
## Example 1 - Displaying the name of an NPC from a variable value

Adding a variable pickup with a value of 5 that has to be entered/trigger once.

`/addvariablepickup var_npc_index 5`

Displaying the name of the NPC with index **var\_npc\_index** using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup Name of the NPC: $NPC@/var_npc_index/Name$.`


---
## Example 2 - Displaying the health of a range of NPCs
Displaying the health of all NPCs between index 0 to 99 using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup NPC Index: $server_i$. Health: $NPC@/server_i/Health$.`

Creating the /addforpickup to enter the pickup for all server_i values between 0 to 99.

`/addforpickup 0 99 <Message pickup Index>`




