
## Introduction

The property variable system is a system that implements variables into properties using the pickup system. Variables are a very useful tool in the property system. They allow users to basically build and implement anything they want. Variables can also be used to make the process of editing your property not only faster but also easier. Usually, if a user is struggling to make a particular property idea a reality the property system is the way to go. ​This makes variables very useful for implementing unique minigames, stories, scripts, and designs in your property. 

----

## Variables

So what is variable? A Variable is basically like a container that stores a value in the form of a text or number. Each variable has a unique variable name. This variable name can be used to read what the value of the variable is or to write a new value into it. 

## Features

In terms of the features, the property variable system lets the property owner:
- Access a huge amount of VC-MP variables listed here: [Variable Name List](Variable-Name-List)
- Create their own variables that they can read, display and write to. 
- Use variables inside pickups to control the pickup values. 
- Create their own unique conditions to enter/interact with a pickup. 

----

### Displaying Variables

One of the most basic use cases for variables are to display their value. The value of a variable can be displayed inside [message pickups](Property-Commands#message-pickups) like for example **/addmsgpickup**. For this example, we will display the variable **player_name** from [Variable Name List](Variable-Name-List) inside a **/addmsgpickup**. It is done by adding $ to the start and end of the variable name in the following way:

``/addmsgpickup Hello $player_name$ welcome to the property``

Now if for example, Test5 enters this pickup they will receive the message:

``Hello Test5 welcome to the property``

----

## Important Notes

* Commands might ask you for variables or variable names. When the command asks for a variable name you should use the names listed here: [Variable Name List](Variable-Name-List) or your own variable names. When it asks for a variable you should use the variable name with $ at the start and end of the name. For example if the variable name is **Player_Health** you should put it into the command as ** $Player_Health$ **.
* The variable names are case insensitive, which means that uppercase (A to Z) and lowercase (a to z) letters are the same. So if you see a variable name called: Player_Health, you can write it as: player_health, instead. 