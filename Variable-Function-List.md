


## Syntax help
Everything between and including **\<** and **\>** needs to be replaced with a text/number. For example **Vehicle\_\<Vehicle Index\>\_Health** means that **\<Vehicle Index\>** should be replaced by the index number of a particular vehicle to see its health. Example: **Vehicle\_5\_Health** displays the health of vehicle with index 5!

## NPC Functions

* **[NPC@/\<NPC Index or Variable Name\>/\<NPC Variable Name\>](NPC@)**: This function allows you to execute the variables starting with NPC\_\<NPC Index\> with a variable for your NPC index!. Example: NPC@var\_npc/health or NPC@var\_npc/npc\_health displays the health of NPC with index var\_npc that you define with /addvariablepickup. The function shows in /debugmode! 
* **[player\_NPCBump\_Index](player_NPCBump)**: Gets the NPC index for the NPC the player last bumped or ran into. Gives the value NO\_VALUE if no NPC has been bumped into
* **[player\_NPCBump\_\<NPC Variable\>](player_NPCBump)**: Gets the variable value of the NPC the player last bumped or ran into. 
* **[player\_NPCShot\_Index](player_NPCBump)**: Gets the NPC index for the NPC the player last shot. 
* **[player\_NPCShot\_\<NPC Variable\>](player_NPCShot)**: Gets the variable value of the NPC the player last shot.

---

## Command Functions


* **command\_User\_\<player variable\>**: This command allows you return variables of the latest player who typed a /p command. Recommended uses is with /p. Example: command\_user\_name\_colored returns the colored name of the command user!

---
## Vehicle Variables

---

## Object Variables


---

## NPC Variables


---

## Pickup Variables


---

## Other Functions


---

