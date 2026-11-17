
* [Variable Name List](Variable-Name-List)

## Syntax help
Everything between and including **\<** and **\>** needs to be replaced with a text/number. For example **Vehicle\_\<Vehicle Index\>\_Health** means that **\<Vehicle Index\>** should be replaced by the index number of a particular vehicle to see its health. Example: **Vehicle\_5\_Health** displays the health of vehicle with index 5!

---
## Player Functions

* **[player\_\<Player\>\_\<Player Variable Name\>](player)**: Gets the variable values of a player with the ID/Name you enter into the function.
* **[player@/\<Player\>/\<Player Variable Name\>](player@)**: This function allows you to get the value of player\_\<player\>\_\<Player Variable Name\> by putting a variable instead of a number into \<player\>.
* **[player2\_\<Player\>\_\<player Variable Name\>](player2)**: Gets the variable values of a player with the index/name you enter into the function.
* **[player2@/\<Player\>/\<Player Variable\>](player2@)**: This function works just like player@/\<player\>/\<Player Variable Name\> but it uses player\_index instead of player\_id. It also allows you to use a player's name or part of his name! 
* **[player\_cond@/\<Argument 1\>/\<Argument 2\>/\<Argument 3\>/../\<Argument n-1\>/\<Argument n\>](player_cond@)**: Gets the name of a random player selected from the players in the property that meets the condition entered into the function.
* **[player\_random\_\<Player Variable Name\>](player_random)**: Gets the variable value of a random player in the property. 
* **[killer_\<Player Variable Name\>](killer)**: Gets the variable value of the player who most recently killed another player. Commonly used with `/setpropkillpickup`. Example: if VK.Angel.OfDeath kills Andri, then `killer_name` returns `VK.Angel.OfDeath`.
* **[victim_\<Player Variable Name\>](victim)**: Gets the variable value of the player who was most recently killed. Commonly used with `/setpropkillpickup`. Example: if VK.Angel.OfDeath kills Andri, then `victim_name` returns `Andri`. If VK.Angel.OfDeath uses `/kill`, then `victim_name` returns `VK.Angel.OfDeath`.

---

## Command Functions

* **[command\_User\_\<Player Variable Name\>](command_User)**: Gets the variable value of the player who last typed a /p command.

---
## Vehicle Variables

* **[Vehicle@\<Vehicle Index or Variable\>/\<Vehicle Variable\>](Vehicle@)**: This function allows you to get the value of variables starting with Vehicle\_\<Vehicle Index\> by putting a variable instead of a number into \<Vehicle Index\>.
* **player\_Vehicle\_Index**: Gets the Vehicle index of the Vehicle the player is in. Gives the value NO\_VALUE if a player is not in a vehicle.
* **[player\_Vehicle\_\<Vehicle Variable Name\>](player_Vehicle)**: Gets the variable value of the Vehicle the player is in. 


---

## Object Variables


* **[Object@/\<Object Index or Variable Name\>/\<Object Variable Name\>](Object@)**: This function allows you to get the value of variables starting with Object\_\<Object Index\> by putting a variable instead of a number into \<Object Index\>.
* **player\_ObjectBump\_Index**: Gets the Object index for the object the player last bumped or ran into. Gives the value NO\_VALUE if no object has been bumped into. 
* **[player\_ObjectBump\_\<Object Variable\>](player_ObjectBump)**: Gets the variable value of the Object the player last bumped or ran into.
* **player\_ObjectShot\_Index**: Gets the Object index for the object the player last shot. Gives the value NO\_VALUE if no object has been shot. 
* **[player\_ObjectShot\_\<Object Variable\>](player_ObjectShot)**: Gets the variable value of the Object the player last shot.
* **player\_StandingOnObject\_Index**: Gets the Object index for the object the player is standing on. Gives the value NO\_VALUE if the player is not standing on an object
* **[player\_StandingOnObject\_\<Object Variable\>](player_StandingOnObject)**: Gets the variable value of the Object the player is standing on. 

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
* **[Pickup\_\<Pickup Index\>\_\<Pickup Variable\>](Pickup)**: Gets the variable values of a pickup with the Index you enter into the function.


---

## Date & Time Functions
* **Date\_Week\_Day@\<Value\>**: Displays the day of the week (Monday to Sunday) depending on the input value 0 to 6. 
* **Date\_Month@\<Value\>**: Display the month in text format (January to December) depending on the input value 0 to 11. 
* **[time\_Text@\<Sconds\>](time_Text)**: This function takes the value \<Seconds\> and converts it into a text displaying how many days, hours, minutes and extra seconds you can turn it into.
* **time\_Race@\<Time\>**: Displays the number of seconds entered into \<Time\> in "Minutes:Seconds" format commonly used in races. 
* **[time\_daily\_job@\<Job Start Time\>](time_Daily_Job)**: Used in /jobs with a limited amount of jobs that reset every 24 hours to tell you how many hours, minutes, and seconds are remaining until you can start your next job based on the server_time. 

---

## Other Functions

* **[Add@/\<Value 1\>/\<Value 2\>/../\<Value n-1\>/\<Value n\>](add@)**: Gets the sum of all numbers you enter into the function.
* **[Cond@/\<Argument 1\>/\<Argument 2\>/\<Argument 3\>/../\<Argument n-1\>/\<Argument n\>](cond@)**: This function is an alternative to /changepickupcondition. It gives the value true if a condition is true, otherwise it gives the value false.
* **[Neg@/\<Value\>](neg@)**: Performs a multiplication of -1 on the value you enter into the command basically turning a negative number into a positive or a positive into a negative.
* **[Random\_\<Value Start\>\_\<Value End\>](random)**: Gets a random value between \<Value Start\> and \<Value End\>. Values must be a number.
* **[Random@/\<Value Start\>/\<Value End\>/](random@)**: Similar to Random\_\<Value Start\>\_\<Value End\> but you put variable names into the function and use their value as \<Value Start\> and \<Value End\>. 
* **[Sub@/\<Start Value\>/\<Value 1\>/../\<Value n-1\>/\<Value n\>](sub@)**: Subtracts all the numbers you enter into the function from the start value. 
* **[Value@\<Variable Name Start\>/\<Added String or Variable Name\>/..](value@)**: Gets the value of the variable name formed by the text.
* **[Split@\<Text/Variable Name\>/\<Number/Variable Name\>/\<Separator(Optional)\>](split@)**: Splits text into multiple parts and returns the part at the specified index. If no separator is provided, spaces are used as the separator.
* **[Split_len@\<Text/Variable Name\>/\<Separator(Optional)\>](split_len@)**: Returns the total number of parts produced by split@. If no separator is provided, spaces are used as the separator.
* **[Split_index@\<Text/Variable Name\>/\<Separator(Optional)\>](split_index@)**: Returns the highest valid index that can be used with split@. This value is equal to split_len@ minus 1 and can be useful when looping through all split values.
* **[Concat@/\<Text or Variable Name\>/\<Separator\>/\<Item 1\>/../\<ItemN\>](concat@)**: Concatenates multiple strings or variable values, placing the chosen separator between each item.
* **[Find@/\<Text or Variable Name\>/\<Search 1\>/../\<Search N\>](find@)**: Returns 1 if all search terms appear within the text, otherwise returns 0.
* **[Lowercase@\<Text or Variable Name\>](lowercase@)**: Converts the text or variable to lowercase.
* **[Uppercase@\<Text or Variable Name\>](uppercase@)**: Converts the text or variable to uppercase.
* **[Replace@/\<Text or Variable Name\>/\<Search 1\>/\<Replace 1\>/../\<Search N\>/\<Replace N\>](replace@)**: Performs search and replace on the given text or variable.
* **[Dist@/\<X1\>/\<Y1\>/\<X2\>/\<Y2\>](dist@)**: Calculates the Manhattan 2D distance between two points using the formula |X1 - X2| + |Y1 - Y2|. Returns 999999 if any value is invalid.
* **[Dist2@/\<X1\>/\<Y1\>/\<Z1\>/\<X2\>/\<Y2\>/\<Z2\>](dist2@)**: Calculates the Manhattan 3D distance between two points using the formula |X1 - X2| + |Y1 - Y2| + |Z1 - Z2|. Returns 999999 if any value is invalid.
---

