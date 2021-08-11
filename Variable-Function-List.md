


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

* **[player\_\<player ID\>\_\<Player Variable Name\>]**: This command allows you to execute the same functions as above but with a different player ID than the person entering the pickup. Example: player\_0\_Name displays the name of player with ID 0!
* **player@/\<player ID\>/\<Player Variable Name\>**: This function allows you to get a variable value from a player like for example: player\_health, var\_IsHeDumb (a custom variable from /addplayervariablepickup), using his name, ID or a variable that stores the ID/name. Examples: player@var\_player/player\_health or player@var\_player/var\_test. Note: You can also do: player@var\_player/health and the script will assume you want player\_ by default!
* **player\_cond@/\<Argument 1\>/\<Argument 2\>/\<Argument 3\>/../\<Argument n-1\>/\<Argument n\>**: The usage of this command is extremely advanced ignore it unless you want to know how to select a random player based on a certain condition. If you've used /changepickupcondition this command basically selects the name of a random player in the property in the same syntax as cond@ from /servervariablelist. The command returns NO\_VALUE if it can not find a player that meets the condition. Usage of this command is recommended with player@ or to check if there exists ONE player that meets a certain condition for example if you want to do a message saying everyone is dead. You could add the /changepickupcondition \<Pickup Index\> player\_cond@player\_isspawned/==/true == NO\_VALUE.
* **[player\_random\_\<Player Variable\>]**: Allows you get values from a random player in your property. Returns NO\_VALUE if no player is found. For example: $player\_random\_name$ will display a random name of a player in your property. A good usage: /addvariablepickup var\_killer $random\_player\_name$ to save the name of a killer that is randomly selected so you can then use player@var\_killer/\<player\_variable\> to get any information about the killer.
* **[player2\_\<player Index\>\_\<player Variable Name\>]**: Same as the one above but uses player\_index instead of player\_id !
* **player2@/\<player Index or Variable Name\>/\<Player Variable\>**: This function works just like the one above but it uses player\_index instead of player\_id. It also allows you to use a player's name or part of his name! 



---

## Command Functions


* **command\_User\_\<player variable\>**: This command allows you return variables of the latest player who typed a /p command. Recommended uses is with /p. Example: command\_user\_name\_colored returns the colored name of the command user!

---
## Vehicle Variables

---

## Object Variables


---

## NPC Functions
* **[NPC@/\<NPC Index\>/\<NPC Variable Name\>](NPC@)**: This function allows you to execute the variables starting with NPC\_\<NPC Index\> with a variable for your NPC index!
* **player\_NPCBump\_Index**: Gets the NPC index for the NPC the player last bumped or ran into. Gives the value NO\_VALUE if no NPC has been bumped into
* **[player\_NPCBump\_\<NPC Variable Name\>](player_NPCBump)**: Gets the variable value of the NPC the player last bumped or ran into. 
* **player\_NPCShot\_Index**: Gets the NPC index for the NPC the player last shot. 
* **[player\_NPCShot\_\<NPC Variable Name\>](player_NPCShot)**: Gets the variable value of the NPC the player last shot.


---

## Pickup Variables


---

## Other Functions


---

