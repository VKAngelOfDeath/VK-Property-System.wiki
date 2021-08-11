


## Syntax help
Everything between and including **\<** and **\>** needs to be replaced with a text/number. For example **Vehicle\_\<Vehicle Index\>\_Health** means that **\<Vehicle Index\>** should be replaced by the index number of a particular vehicle to see its health. Example: **Vehicle\_5\_Health** displays the health of vehicle with index 5!


## Player Variables
Command Variables
Vehicle Variables
Object Variables
NPC Variables
Pickup Variables
Other Variables

## Player Functions

* **[player\_\<player ID\>\_\<Player Variable\>]**: This command allows you to execute the same functions as above but with a different player ID than the person entering the pickup. Example: player\_0\_Name displays the name of player with ID 0!
* **[player2\_\<player Index\>\_\<player Variable\>]**: Same as the one above but uses player\_index instead of player\_id !
* **[player\_random\_\<Player Variable\>]**: Allows you get values from a random player in your property. Returns NO\_VALUE if no player is found. For example: $player\_random\_name$ will display a random name of a player in your property. A good usage: /addvariablepickup var\_killer $random\_player\_name$ to save the name of a killer that is randomly selected so you can then use player@var\_killer/\<player\_variable\> to get any information about the killer.


---

## Command Functions


* **command\_User\_\<player variable\>**: This command allows you return variables of the latest player who typed a /p command. Recommended uses is with /p. Example: command\_user\_name\_colored returns the colored name of the command user!

---
## Vehicle Variables

---

## Object Variables


---

## NPC Functions
* **[NPC@/\<NPC Index Variable\>/\<NPC Variable\>](NPC@)**: This function allows you to execute the variables starting with NPC\_\<NPC Index\> with a variable for your NPC index!
* **player\_NPCBump\_Index**: Gets the NPC index for the NPC the player last bumped or ran into. Gives the value NO\_VALUE if no NPC has been bumped into
* **[player\_NPCBump\_\<NPC Variable\>](player_NPCBump)**: Gets the variable value of the NPC the player last bumped or ran into. 
* **player\_NPCShot\_Index**: Gets the NPC index for the NPC the player last shot. 
* **[player\_NPCShot\_\<NPC Variable\>](player_NPCShot)**: Gets the variable value of the NPC the player last shot.


---

## Pickup Variables


---

## Other Functions


---

