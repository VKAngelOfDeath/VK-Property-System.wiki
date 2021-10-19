- [Home](home)

# Introduction

The property system allows users to create their own world within the VC-MP server: VKs Official Server. Within this world, players can create unique maps, minigames, jobs, mission/stories, and also make their own scripts using the VK variable system. 

This guide will attempt to guide you through it. The guide is currently in progress

----

# Features

The VK property system contains a lot of features. The main features of the property system include:
* An object system that allows you to create and place 200-400 of your own objects from the 6000+ models available. VKs also provide custom models between ID 6000 to 6100. 
* A vehicle system that allows you to create, place, and color 50 of your own vehicles that are available both inside and outside your property. VKs also provide custom models between ID 6400 to 6499.
* A NPC system that lets you add up to 150 of your own NPCs from 50+ available models. Note: The NPCs in VKs are custom-made objects, that try to simulate regular NPCs from singleplayer, but will not have any animation. 
* A pickup system that allows for 1000-10000 pickups with over 150 different types to choose from. Every pickup that a player interacts with got different effects. Some examples include a pickup that teleports a player, a pickup that sets a players health, etc...
* A variable system (based on the squirrel plugin) that allows you to read, display and compare already existing VC-MP variables (ex: player health, position, etc...) as well as create your own variables. 
* A 3D Label system (GUI) that lets players create their own 3D text, that can be updated using the label editor or the pickup system. 

----

## Buying a property

In order to start using the property system, you need to purchase a custom property using **/buycustomprop <Name>**. The price is 2.5 M cash (but the price gets lowered from time to time). You can also unlock a discount by playing **/lumberjack** and **/garbageman** for 1-3 days (refer to **/garbagemanrewards** and **/lumberjackrewards** in **/rewards**). 

After you buy a property you will become its owner and receive a property ID that can be found in **/myprops**. To enter your property use **/proploc \<Property ID\>**. To leave your property use **/leave** or **/exitprop**.

----

## Enabling editing mode for the first time

In order to edit your property, you need to be in editing mode. Before you can enable editing mode you need to first add one object to the property. 

For beginners, I suggest just placing one object below ground according to the steps given below, before you learn about the Object system later on in [Object System Guide](Object-System-Guide).

* Type **/addobject 2 344**. You should now see an object that is created.
* Press **F2** and hold the **down arrow** on your keyboard for a few seconds. 
* Once the object is underground and no longer visible, press **P** to save your object.
* Type **/propedit** to exit editing mode. 

After these steps are complete you can now toggle editing mode using the command **/propedit** or by pressing **F11**. The chat will tell you if editing mode is off or on when you toggle it, so always be sure to check the check that you toggled it correctly. 

----

## Adding/Removing Shared Owners

Now that you have access to the editing mode a good first step is to learn how to give other players access to the editing mode in your property as well. It can be good in case you wanna explore the system with a friend or want to get help from another player. 

Access to the property is divided up into the following levels:

| Level | Description |
|-------|-------------|
| 0     | No Access   |
| 1     | Unused      |
| 2     | Unused      |
| 3     | Editor      |
| 4     | Owner       |

By default, the owner who buys the property is given access level 4, which can not be removed. Everyone else is access level 0. Access level 0 can only enter your property and interact with it. Level 3 can access editing mode. Level 4 can access editing mode and add other editors. 

To give someone a higher access level they first have to be added to the shared owner list using the command:

**/shareprop \<Property ID\> \<Player Name\> \<Level\>**

where you replace **\<Property ID\>**, **\<Player Name\>**, **\<Level\>** with the correct values/text of your choosing. Be sure to not give someone an editor rank or higher, if you don't trust them. 

If you've already added a player once, you can change their level using:

**/changepropsettings \<Property ID\> \<Player Name\> \<Level\>**

Finally, if you wanna remove a player completely you can use:

**/delshareprop \<Property ID\> \<Player Name\>**

----

## Learning more basic commands

You've already learned about how to add/remove more shared owners. But there are other basic commands you can do that are listed in: /genpropcmds and on the following section in the command page: [General Property Commands](Property-Commands#General-Property-Commands). 

This section shows you some commands on how to lock & unlock the property as well some commands to ban/kick people from your property and much more that has been skipped in this guide. It's recommended that you look through the list and check them. But not all are that important. 

----


## Property Settings

In each property, there are more than 30 different settings that can be applied to the property. Settings are applied by editors & owners
[Setting Commands](Property-Commands#Property-Setting-Commands). 


----

## Property Commands

A list of all the property commands you can use can be found here: [Property Commands](Property-Commands)


----

## Guides

* [Object System Guide](Object-System-Guide)
* [Pickup System Guide](Pickup-System-Guide)
* [Vehicle System Guide](Vehicle-System-Guide)
* [NPC System Guide](NPC-System-Guide)
* [Upgrade System Guide](Upgrade-System-Guide)
* [Label System Guide](Label-System-Guide)


