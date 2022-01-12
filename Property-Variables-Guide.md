## Introduction

The property variable system is a system that allows owners to display, write, compare, and create variables using the pickup system. This guide describes what variables are and how they can be used. 

----

## What are variables?

Variables are used to store values in the form of text or numbers. They are very useful for implementing unique minigames, stories, scripts, and designs in your property. 

Each variable has a name. The name is used to access the stored value of the variable. The property owners can create their own variables & variable names, as well as use the already existing variables in vc-mp found here: [Variable Name List](Variable-Name-List)

Values of variables are accessed using the symbol $. It must be at the start and end of a variable name. For example, to access the text/number of a variable with name **var_test**, you must use **$var_test$**.

----

## Displaying Variables

The most basic use case of the system is to display a variable value. Variable values can be displayed to players using [message pickups](Property-Commands#message-pickups). In the following example, we will use the variable **player_name** from [Variable Name List](Variable-Name-List) and the message pickup **/addmsgpickup** to display the name of the person who enters the message pickup. The pickup is created in the following way:

``/addmsgpickup Hello $player_name$ welcome to the property``

If a player called test5 enters the message pickup, the message they receive will be:

``Hello Test5 welcome to the property``

----

## Important Notes

* Commands might ask you for variables or variable names. When the command ask for a variable name you should use the names listed here: [Variable Name List](Variable-Name-List) or your own variable names. When it asks for a variable you should use the variable name with $ at the start and end of the name. For example if the variable name is **Player_Health** you should put it into the command as **$Player_Health$**.
* The variable names are case insensitive, which means that uppercase (A to Z) and lowercase (a to z) letters are the same. So if you see a variable name called: Player_Health, you can write it as: player_health, instead. 
