## Variables

What are variables? Variables are used to store text and numbers. They are very useful for implementing minigames, stories and scripts.

The stored values of the variables, can be accessed using the variable name. It is possible for players to create their own variable as well as used the already existing ones: [Variable Name List](Variable-Name-List). 

To access the text/number of a variable with name "var_test", you must use $var_test$. 


## Important Notes

* Commands might ask you for variables or variable names. When the command ask for a variable name you should use the names listed here: [Variable Name List](Variable-Name-List) or your own variable names. When it asks for a variable you should use the variable name with $ at the start and end of the name. For example if the variable name is **Player_Health** you should put it into the command as **$Player_Health$**.
* The variable names are case insensitive, which means that uppercase (A to Z) and lowercase (a to z) letters are the same. So if you see a variable name called: Player_Health, you can write it as: player_health, instead. 

----

## Displaying Variables

The most basic and common use of variables is to display/read them. You can read/display a variable by creating a pickup that can display a message. In vks you can do /messagepickups (FIXME A LINK) to find a list of all of them. One common pickup is: /addmsgpickup that displays a message to the person who interacts/enter the pickup. 

Example if you create this pickup:

``/addmsgpickup Hello $player_name$ welcome to the property``

and the player named Test5 enters it. The message they receive will be:

``Hello Test5 welcome to the property``

----

