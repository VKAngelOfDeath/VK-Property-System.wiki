* [Variable Function List](Variable-Function-List)

---

## Syntax

`NPC@/<NPC Index>/<NPC Variable Name>`

---

## Description

This function is an alternative to [NPC Variable Name List](Variable-Name-List#npc-variables) with one major difference: you can put a variable name into **\<NPC Index\>** and **\<NPC Variable Name\>**. If a variable name is put into the function, the value of the variable will be used. 

The function gives the value: NO_VALUE if an NPC is not found inside the property. You can debug the function using: /debugmode 1-2.

---

## NPC Index

The **\<NPC Index\>** here is the index of the NPC you get with /propedit enable when you bump/walk into an NPC. You can also put a variable name into it. If you enter a variable name the function will use the value of the variable name for the index. 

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

---

## Example 3 - Respawn NPC command
Creating the /addnpcrespawnpickup using a [Command Variable](Variable-Name-List#command-variables)

`/addnpcrespawnpickup $command_argument_1$ $command_argument_2$`

Defining the command using /changepickupcommand.

`/changepickupcommand <Pickup Index> npcrespawn`

The NPCs can now be respawned using the below command. 

`/p npcrespawn <Min Index> <Max Index>`




