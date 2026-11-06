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

## Shared Owners

Now that you have access to the editing mode a good first step is to learn how to give other players access to the editing mode as well. It can be good in case you wanna explore the system with a friend or want to get help editing from another player. 

Access to the property is divided up into the following levels:

| Level | Description |
|-------|-------------|
| 0     | No Access   |
| 1     | Unused      |
| 2     | Unused      |
| 3     | Editor      |
| 4     | Owner       |

By default, the owner who buys the property is given access level 4, which can not be removed. Everyone else is access level 0. Access level 0 can only enter your property and interact with it. Level 3 can access editing mode. Level 4 can access editing mode and add other editors. 

To give someone a higher access level they first need to be added to the shared owner list using the command:

**/shareprop \<Property ID\> \<Player Name\> \<Level\>**

where you replace **\<Property ID\>** with your property ID, **\<Player Name\>** with the name of the player you are adding, **\<Level\>** with the level you are making them. Be sure to not give someone an editor rank or higher, if you don't trust them. 

If you've already added a player once, you can change their level using:

**/changepropsettings \<Property ID\> \<Player Name\> \<Level\>**

Finally, if you wanna remove a player completely you can use:

**/delshareprop \<Property ID\> \<Player Name\>**

----

## Locking your property

By default, a property is open to the public, which means that any players can join your property and interact with it. This can be annoying, especially when you are editing your property, that's why it's possible to lock/unlock your property. To lock your property use the command:

**/lockprop \<Property ID\>**

Where you replace **\<Property ID\>** with your own property ID. This command will last until your property becomes empty and it once again unlocks itself.

You can also unlock your property using:

**/unlockprop \<Property ID\>**


----

## Kicking/Banning players
It's possible to kick unwanted players from your property. Kicks can be used with /lockprop to get rid of players that are already inside your property. The command for kicking is:

**/propkick \<Property ID\> \<Player Name\>**

There also exist a command to kick multiple players called:

**/propkickall \<Property ID\> \<1-3\>**

Where the values \<1-3\> has the following the effect

| Value | Description |
|-------|-------------|
| 1     | Kick everyone   |
| 2     | Kick everyone except yourself      |
| 3     | Kick all non members      |

It is also possible to ban/unban people from your property using:

**/propban \<Player Name\>**
**/propunban \<Property ID\> \<Player Name\>**

Banned users can not enter the property again until the next server restart, which usually is between 2-14 days. 

A list of banned users can be displayed using the command:

**/propbans \<Property ID\>**

----

## Property Settings

If you want to customize your property there are over 30 default settings you can apply to it. Settings can only be applied by editors & owners. 

When changing the settings it's important that you use the command:

**/saveprop \<Property ID\>**

after applying them, otherwise, the settings will disappear after a time. 

A list of all the settings and their description can be found here: [Setting Commands](Property-Commands#Property-Setting-Commands). Some settings are related to pickups and can be ignored for now until we get to the pickup section in the guide. Note that some commands require you to enter the number 0-4 into it, which is the [Property levels](#Shared-Owners) discussed previously. 

The most common setting everyone should know is the command to set your property spawning position which is:

**/setproploc \<Property ID\>**

For Event properties or private properties some useful settings are:
* **/setproptele \<Property ID\> 4** (Level 4 required for teleporting)
* **/setpropcarscmd \<Property ID\> 4** (Level 4 required for bringing cars)
* **/setpropteamup \<Property ID\> off** (Disables /teamup which teleports players to each other when they die)
* **/setpropbuddy \<Property ID\> off** (Disables /addbuddy which can glitch through walls)
* **/setpropcommand \<Property ID\> 0** (Disables /unlockedcmds which can cause weapon/skin changes)
* **/setpropheal \<Property ID\> off** (Disables /heal)

For DM properties some useful settings are:
* **/setpropteam \<Property ID\> off** (Disables teams so everyone can fight each other)
* **/setpropdriveby \<Property ID\> off** (Disables driveby)
* **/setprophp \<Property ID\> \<Health\>** (Sets the max health)
* **/setproparmour \<Property ID\> \<Armour\>** (Sets the max Armour)
* **/setpropfpv \<Property ID\> \<On/Off\>**: Enables/Disables players from entering fpv (first person view). 

For non-DM properties some useful settings are:
* **/setpropweps \<Property ID\> fist** (Only fists are allowed in the property)
* **/setpropteam \<Property ID\> 6** (Everyone is in the same team and can't kill each other)
* **/setpropattack \<Property ID\> off** (Prevents players from attacking each other)

----

## Editing mode

Before continuing to other guides. It is important to know of one more command, that command is the command to enter and exit editing mode. Certain commands or actions can only be performed when you are in editing mode. You can enter editing mode by typing **/propedit** and you can exit it by typing **/propedit** again. 

All commands that require you to enter editing mode will display a message asking you to enter it.

----

## All Commands

A list of all the property commands you can use can be found here: [Property Commands](Property-Commands). In this, we guide went over the most important commands in \"General Property Commands\" and \"Property Settings\". It's recommended to check out the other guides available in the next sections to get a better understanding of some of the other commands. 

----

## Guides (Completed)
* [Property Variables Guide](Property-Variables-Guide)


## Guides (In progress)

* [Object System Guide](Object-System-Guide) 
* [Pickup System Guide](Pickup-System-Guide)
* [Vehicle System Guide](Vehicle-System-Guide)
* [NPC System Guide](NPC-System-Guide)
* [Upgrade System Guide](Upgrade-System-Guide)
* [Label System Guide](Label-System-Guide)




