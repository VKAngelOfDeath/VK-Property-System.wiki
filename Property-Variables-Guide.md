## Introduction

The property variable system is a system that allows users to create, read, compare and write to variables using the pickup system. This guide describes what variables are and how they can be used. 

----

## What are variables?

Variables are used to store values in the form of text or numbers. They are very useful for implementing minigames, stories, and scripts.

Each variable has a name. The name is used to access the stored value of the variable. The property owners can create their own variables & variable names, as well as use the already existing variables in vc-mp found here: [Variable Name List](Variable-Name-List)

Values of variables are accessed using the symbol $. It must be at the start and end of a variable name. For example, to access the text/number of a variable with name **var_test**, you must use **$var_test$**.


----

## Displaying Variables

The most basic and common use of variables is to display/read them. You can read/display a variable by creating a pickup that can display a message. In vks you can do /messagepickups (FIXME A LINK) to find a list of all of them. One common pickup is: /addmsgpickup that displays a message to the person who interacts/enter the pickup. 

Example if you create this pickup:

``/addmsgpickup Hello $player_name$ welcome to the property``

and the player named Test5 enters it. The message they receive will be:

``Hello Test5 welcome to the property``

----

## Important Notes

* Commands might ask you for variables or variable names. When the command ask for a variable name you should use the names listed here: [Variable Name List](Variable-Name-List) or your own variable names. When it asks for a variable you should use the variable name with $ at the start and end of the name. For example if the variable name is **Player_Health** you should put it into the command as **$Player_Health$**.
* The variable names are case insensitive, which means that uppercase (A to Z) and lowercase (a to z) letters are the same. So if you see a variable name called: Player_Health, you can write it as: player_health, instead. 
