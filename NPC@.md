* [Variable Function List](Variable-Function-List)

---

## Syntax

`NPC@/<NPC Index>/<NPC Variable Name>`

---

## Description

This function allows you to get the value of variables starting with NPC\_\<NPC Index\> by putting a variable instead of a number into \<NPC Index\> of the NPC@ function.

A list of NPC variables can be found here: [NPC Variable Name List](Variable-Name-List#npc-variables)

---

## Usage
Displaying the health of all NPCs between index 0 to 99 using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup NPC Index: $server_i$. Health: $NPC@/server_i/Health$.`
Creating the /addforpickup to enter the pickup for all server_i values between 0 to 99 for 
`/addforpickup 0 99 <Message pickup Index>`


---


## Condition Examples
Adding Condition using [/changepickupcondition](/changepickupcondition).

A condition that an NPC with an index stored inside the var_boss_index variable must have 0 health or less to enter the pickup with index \<Pickup Index\>.

`/changepickupcondition <Pickup Index> NPC@/var_boss_index/Health <= 0`