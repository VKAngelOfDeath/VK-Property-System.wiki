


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

* **[player\_\<player ID\>\_\<Player Variable Name\>]**: 
* **player@/\<player ID\>/\<Player Variable Name\>**: This function allows you to get the value of player\_\<player ID\>\_\<Player Variable Name\> by putting a variable instead of a number into \<player ID\>.
* **[player2\_\<player Index\>\_\<player Variable Name\>]**: Same as player\_\<player ID\>\_\<Player Variable Name\> above but uses player\_index instead of player\_id!
* **player2@/\<player Index or Variable Name\>/\<Player Variable\>**: This function works just like player@/\<player ID\>/\<Player Variable Name\> but it uses player\_index instead of player\_id. It also allows you to use a player's name or part of his name! 
* **player\_cond@/\<Argument 1\>/\<Argument 2\>/\<Argument 3\>/../\<Argument n-1\>/\<Argument n\>**: The usage of this command is extremely advanced ignore it unless you want to know how to select a random player based on a certain condition. If you've used /changepickupcondition this command basically selects the name of a random player in the property in the same syntax as cond@ from /servervariablelist. The command returns NO\_VALUE if it can not find a player that meets the condition. Usage of this command is recommended with player@ or to check if there exists ONE player that meets a certain condition for example if you want to do a message saying everyone is dead. You could add the /changepickupcondition \<Pickup Index\> player\_cond@player\_isspawned/==/true == NO\_VALUE.
* **[player\_random\_\<Player Variable\>]**: Allows you get values from a random player in your property. Returns NO\_VALUE if no player is found. For example: $player\_random\_name$ will display a random name of a player in your property. A good usage: /addvariablepickup var\_killer $random\_player\_name$ to save the name of a killer that is randomly selected so you can then use player@var\_killer/\<player\_variable\> to get any information about the killer.




---

## Command Functions


* **command\_User\_\<player variable\>**: This command allows you return variables of the latest player who typed a /p command. Recommended uses is with /p. Example: command\_user\_name\_colored returns the colored name of the command user!

---
## Vehicle Variables

* **[Vehicle@\<Vehicle Index or Variable\>/\<Vehicle Variable\>](Vehicle@)**: This function allows you to get the value of variables starting with Vehicle\_\<Vehicle Index\> by putting a variable instead of a number into \<Vehicle Index\>.
* **player\_Vehicle\_Index**: Gets the Vehicle index of the Vehicle the player is in. Gives the value NO\_VALUE if a player is not in a vehicle.
* **[player\_Vehicle\_\<Vehicle Variable Name\>]**: Gets the variable value of the Vehicle the player is in. Works the same as [Vehicle Variables](#vehicle-variables) but the **Vehicle_\<Vehicle Index\>** is replaced with **player\_Vehicle**. 


---

## Object Variables


* **[Object@/\<Object Index or Variable Name\>/\<Object Variable Name\>](Object@)**: This function allows you to get the value of variables starting with Object\_\<Object Index\> by putting a variable instead of a number into \<Object Index\>.
* **player\_ObjectBump\_Index**: Gets the Object index for the object the player last bumped or ran into. Gives the value NO\_VALUE if no object has bumped into. 
* **[player\_ObjectBump\_\<Object Variable\>**: Gets the variable value of the Object the player last bumped or ran into. Works the same as [Object Variables](#object-variables) but the **Object_\<Object Index\>** is replaced with **player\_ObjectBump**. 
* **player\_ObjectShot\_Index**: Gets the Object index for the object the player last shot. Gives the value NO\_VALUE if no object has been shot. 
* **[player\_ObjectShot\_\<Object Variable\>]**: Gets the variable value of the Object the player last shot. Works the same as [Object Variables](#object-variables) but the **Object_\<Object Index\>** is replaced with **player\_ObjectShot**. 
* **[player\_StandingOnObject\_Index]**: Gets the Object index for the object the player is standing on. Gives the value NO\_VALUE if the player is not standing on an object
* **[player\_StandingOnObject\_\<Object Variable\>]**: Gets the variable value of the Object the player is standing on. Works the same as [Object Variables](#object-variables) but the **Object_\<Object Index\>** is replaced with **player\_StandingOnObject**. 

---

## NPC Functions
* **[NPC@/\<NPC Index\>/\<NPC Variable Name\>](NPC@)**: This function allows you to get the value of variables starting with NPC\_\<NPC Index\> by putting a variable instead of a number into \<NPC Index\>.
* **player\_NPCBump\_Index**: Gets the NPC index for the NPC the player last bumped or ran into. Gives the value NO\_VALUE if no NPC has been bumped into
* **[player\_NPCBump\_\<NPC Variable Name\>](player_NPCBump)**: Gets the variable value of the NPC the player last bumped or ran into. 
* **player\_NPCShot\_Index**: Gets the NPC index for the NPC the player last shot. 
* **[player\_NPCShot\_\<NPC Variable Name\>](player_NPCShot)**: Gets the variable value of the NPC the player last shot.

---

## Pickup Functions

* **[Pickup@/\<Pickup Index\>/\<Pickup Variable Name\>](Pickup@)**: This function allows you to get the value of variables starting with Pickup\_\<Pickup Index\> by putting a variable instead of a number into \<Pickup Index\>.

---

## Other Functions

* **Add@/\<Value 1 or Variable 1\>/\<Value 2 or Variable 2\>/../\<Value n-1 or Variable n-1\>/\<Value n or Variable n\>**: Sums together the values or variables you want. You can enter as many needed. The function shows in /debugmode!
* **Cond@/\<Argument 1\>/\<Argument 2\>/\<Argument 3\>/../\<Argument n-1\>/\<Argument n\>**: Basically the same as /changepickupcondition but you have to add / instead of space! This can used in /changepickupconditions to make more advanced conditions, not recommended unless you require a very special condition! Do not use any space in your condition. Returns true/false
* **Date\_\<Argument\>@\<Time\>**: Returns a text format of the time you enter into the function. Available formats: date\_week\_day (The week starts at 0 = Sunday, 1 = Monday, etc ..), date\_month.
* **Neg@/\<Value or Variable\>**: This command basically performs a multiplication of -1 on the value/variable. What that means is that: -1 turns into 1. Similarly, 10 turns into -10 and so on. Can be useful if want to do substraction with variables in /addchangevariablepickup and you prefer to not use sub@. The function shows in /debugmode!
* **Random@/\<Value Start or Variable Start\>/\<Value End or Variable End\>/**: Like Random\_\<Value Start\>\_\<Value End\> but got support for variables!
* **Sub@/\<Value Start or Variable Start\>/\<Value 2 or Variable 2\>/../\<Value n-1 or Variable n-1\>/\<Value n or Variable n\>**: Subtracts the other values/variables from the first value that is entered. The function shows in /debugmode!
* **Time\_\<Argument\>@\<Time\>**: Returns a text format of the time. Available formats: time\_seconds, time\_minutes, time\_hours, time\_days, time\_text (day, hour, minute and second in one), time\_daily\_job (Used in /jobs), time\_race (Minute:Seconds format).
* **Value@\<Variable Name Start\>/\<Added String or Variable\>/..**: Returns the value of the variable formed by the text. The first argument needs to start with var\_test and can only be a string. Examples: value@var\_test\_/var\_index/\_test assuming var\_index = 5. Gives you the value of var\_test\_5\_test. Useful for arrays. 

---

