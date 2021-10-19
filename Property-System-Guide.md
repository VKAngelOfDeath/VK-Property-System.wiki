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

After you buy a property you will receive a property ID that can be found in **/myprops**. To enter your property use **/proploc <ID**> and to leave use **/leave** or **/exitprop**.

----

## Enabling editing mode for the first time

In order to edit your property, you need to be in editing mode. You enter and leave editing mode using the command **/propedit** or by pressing **F11**. In order to be allowed to enter editing mode at least 1 object needs to be created in the property. 

For beginners, it's recommended to follow this short guide on how to just place a random object below ground to get access to editing mode. However, you can also jump ahead to [Object System Guide](Object-System-Guide) if you prefer to learn how to place objects first and don't wanna waste a single object. 

* Type **/addobject 2 344**. You should now see an object that is created.
* Press **F2** and hold the **down arrow** on your keyboard for a few seconds. 
* Once the object is underground and no longer visible, press **P** to save your object.
* Type **/propedit** to exit editing mode. 

Once these steps are performed, all features of the property system can now be used.

----

## Property Settings

Each property has a certain set of rules and settings that the owner can very easily define using the [Property Setting Commands](Property-Commands#Property-Setting-Commands)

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


