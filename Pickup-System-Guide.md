IN PROGRESS

# Disclaimer

Before you read this guide please read through the [Property Guide](Property-System-Guide) if you haven't done so already. This guide is intended both for beginners and people who are familiar with the pickup system.

----

# Introduction

The pickup system allows editors and owners to create custom pickups. In singleplayer, pickups are used for weapons, health, armor, and more. In VKs, there are over 150 types of pickups available, serving a wide range of purposes. Pickups are essential for creating maps, minigames, and stories. While most pickups are simple on their own, combining them can lead to highly complex creations. 

In this guide we use terms as "Trigger" in the context of pickups. If a pickup gets triggered it means that it gets used. For example if a pickup is designed to send a message, triggering the pickup means that the message gets sent.

----

# Requirement for adding pickups

In order to edit, create, debug and delete pickups you need to be in editing mode. Editing mode enabled/disabled by typing /propedit. Check the property guide for more information. 

----

# Creating Pickups

To create a pickup, use the specific command for the type of pickup you want. The full list of pickup commands can be found here: [Pickup Commands](Property-Commands#Create-Pickup-Commands). If you are trying out the pickup system for the first time it's recommended you start with **/addmsgpickup**. This pickup allows you to send a message to whoever enters the pickup. For example: **/addmsgpickup Hello World** will send the message "hello world". 

When you create a pickup, each pickup is assigned an **index**, which identifies it. You can see the index by entering the pickup while having **/propedit** enabled. By default, a property can have around **200–400 pickups** at once, due to a hardcoded game limit. This limit can be bypassed using **fake pickups**, which will be explained later.



----

# Pickup Categories

Since there a lot of pickup types the server attempts to divide them into different categories. The division is not perfect The categories are as follows:
* [Message Pickups](Property-Commands#message-pickups): Pickups that sends a message of some sort.
* [Object Pickups](Property-Commands#object-pickups): Pickups used to control & change settings of objects in the object system. 
* [Player Pickups](Property-Commands#player-pickups): Pickups used to control & change settings for players.
* [Stats and Upgrade Pickups](Property-Commands#stats-and-upgrade-pickups): Pickups that are used for the upgrade/stats system. 
* [Property Pickups](Property-Commands#property-pickups): General pickups with no other category. 
* [Pickup Pickups](Property-Commands#pickup-pickups): Pickups that are used to control & change settings of other pickups.
* [NPC Pickups](Property-Commands#npc-pickups): Pickups that are used to control & change settings of other pickups.
* [Trigger Pickups](Property-Commands#trigger-pickups): Pickups that are used to trigger 1 or more pickups under certain conditions
* [Vehicle Pickups](Property-Commands#vehicle-pickups)
* [Label Pickups](Property-Commands#label-pickups)
* [Variable Pickups](Property-Commands#variable-pickups)


----

# Removing pickups

To remove a pickup, use **/removepickup \<Index\>** — this only removes the last pickup you placed. To remove any pickup, use **/forceremovepickup \<Index\>**. When a pickup at index **x** is removed, all pickups with a higher index shift down by 1. Example: If pickups are at indexes 0, 1, and 2, and you remove index 0,  
pickup 1 becomes index 0, and pickup 2 becomes index 1.

**Note:** Avoid using **/forceremovepickup** if you're using **/triggerpickups**. If you're not using **/triggerpickups**, it’s safe to use. If you are using **/triggerpickups** use **/setpickupfake \<Index\> 1**

----
# Editing a pickup

If you want to change a pickup that has already been created. One approach is to remove the pickup and create it again. The downside with that approach is that the index of the pickup might change, that might be ok with if you are not using **/triggerpickups**. Another approach is to create a new temporary pickup with the changes and then copy its values to the old pickup. This can be done using: 

**/editpickup \<Pickup Index\> \<Copy pickup Index\>**

Where "\<Pickup Index\>" is the original pickup index and \<Copy pickup Index\> is the index of the temporary pickup. After entering this command the temporary pickup can be removed using **/removepickup**. 

----

# Combining Pickups

Pickups can be combined together using **/triggerpickups**: [Trigger Pickups](Property-Commands#trigger-pickups). For example if you want a pickup that sets both health & armour you can combine them together in one pickup. The advantage of doing this compared to just placing multiple pickups at the exact same location is that this is more cleaner and consistent approach. Trigger pickups make sure that all pickups it combines are triggered everytime in the correct order, while placing two pickups in the same location might not always gurantee both.

There also exists more advanced options for **/triggerpickups** commands that trigger pickups under certain conditions or in certain ways. Like for example:
* /addrandomtriggerpickup: When a player triggers the pickup, randomly trigger one of the indexes.
* /addtriggerallpickup: When a player triggers the pickup, make it so all players trigger all of the indexes.
* /addrandomplayertriggerpickup: When a player triggers the pickup, make it so a random player triggers all of indexes. 


## Example - Combining health & Armour pickup

Step 1: **/addarmourpickup 100** - Creates a pickup that gives players 100 armour.
Step 2: **/addhealthpickup 100** - Creates a pickup that gives players 100 health.
Step 3: Enter the health pickup and armour pickup while being in editing mode to get the index of both. 
Step 4: **/addtriggerpickup2 \<Health Pickup Index\> \<Armour Pickup Index\>** where \<Health Pickup Index\> should be replaced with the index of the health pickup and \<Armour Pickup Index\> should be replaced with armour pickup index. 
Step 5 (Optional): There is an optional step that is good to do related to faking the pickups. This is explained in the next section. 

* **/setpickupfake \<Health Pickup Index\> 1**
* **/setpickupfake \<Armour Pickup Index\> 1**

----

# Pickup Limits & Faking pickups

In VC-MP servers there exist a total amount of pickups allowed to exist at once. Due to this limitation, there exist a limit of 100 pickups that can physically exist in each property at once. This limit can be increased to 250 by unlocking rewards from **/jobs** and **/minigames** (see **/rewards**). It can also be increased by going to the **/zone** and paying 250 k per 5 pickup increase of the limit up to 250 using the command **/buypickupupgrade**. 

This is obviously not ideal for property owners, so VKs have introduced the concept of fake pickups that have a limit of 10000 per property. Fake pickups are invisible pickups that cant be physically triggered by a player walking into them, but they can be triggered by /triggerpickups and the server (if they use **/autotriggerpickup**). In the example above related to combining one health and armour pickup. We can save 2 real pickups by making the armour and health pickup fake. 

We can fake a pickup using 
**/setpickupfake \<Pickup Index\> 1**

We can make a fake pickup real again using:
**/setpickupfake \<Pickup Index\> 0**


----

# Adding a delay to pickups

----

# Automatically Trigger Pickups

It is possible to make it so pickups are automatically triggered by itself either once or forever using autotriggers. One example being if you have a message pickup you can make it trigger every 5 seconds for every player. The concept of autotriggers can be quite complex when it was initially made. It has now been made easier to use, using other features in the server. If the user wants to understand how the system works, they can read all of this guide, otherwise skip to the recommended usages as of latest patch. 

Before starting the user needs to understand there are two types of pickups:
* ** Player dependent pickups:** Are pickups that need a player in order to work. That can be pickups like setting player health, armour and weapons. 
* **Player independent pickups:** Are pickups that don't need a player in order to work. That can be pickups like moving an object, triggering an explosion, etc. 

There are two ways to autotrigger pickups:
1. Making the server trigger the pickup by itself (only works on player independent pickups)
2. Making it so every player automatically triggers the pickup (Works on all pickups, but is not recommended for all player indepdent pickups). 

In general having the server trigger the pickup is best. Having all players trigger the pickup can work as well in some situations but for this the user have to be mindful of potential issues. Some pickups that are player independent like /addobjectanimpickup is designed to move an object between 2 locations. Meaning if it gets triggered once it moves to a new location, if it gets triggered twice it moves back to its original location. If you make it so every player automatically triggers this pickup the final location of the object will depend on how many players you have. If you have 2 or even amount of players the object won't move at all (because it's triggered twice, if you have 1 or odd amount of players the object will move. 

Usecases:

1 Trigger pickups trigger once/forever after/every x seconds for just 1 player. 

* Step 1: **/addrandomplayertriggerpickup \<Pickup Index List\>** replace \<Pickup Index List\> with a list of all pickup indexes you want to be triggered. For example: **/addrandomplayertriggerpickup 1 5 3** to trigger pickup index 1, 5 and 3. 
* Step 2: Save the index of /addrandomplayertriggerpickup. Use the **/autotriggerpickup** command.

Type **/autotriggerpickup \<addrandomplayertriggerpickup Pickup Index\> 1 \<Seconds\> 0** to make it trigger forever for the amount of seconds you specify.

Type **/autotriggerpickup \<addrandomplayertriggerpickup Pickup Index\> 3 \<Seconds\> 0** to make it trigger only once (after entering the property) for the amount of seconds you specify.

Limitations:
* Do not use player dependent pickups in the \<Pickup Index List\> like for example armour, health, weapons unless you want a random player to get health/armour/weapons, etc. If you want all players to get these effects use usecase 2 instead.



2 Trigger pickups trigger once/forever after/every x seconds for all players. 

* Step 1: **/addtriggerallpickup \<Pickup Index List\>** replace \<Pickup Index List\> with a list of all pickup indexes you want to be triggered for every player. For example: **/addtriggerallpickup 1 5 3** to trigger pickup index 1, 5 and 3 for all players. 
* Step 2: Save the index of /addtriggerpickupall. Use the **/autotriggerpickup** command.

Type **/autotriggerpickup \<Addtriggerall Pickup Index\> 1 \<Seconds\> 0** to make it trigger forever for the amount of seconds you specify.

Type **/autotriggerpickup \<Addtriggerall Pickup Index\> 3 \<Seconds\> 0** to make it trigger only once (after entering the property) for the amount of seconds you specify.



Limitations/Recommendations:
- if /addtriggerpickup2 contain only player independent pickups /addtriggerpickup2 are always seen as player dependent, meaning the server can't trigger it. To bypass this use /addrandomplayertriggerpickup but make sure to not use any player dependent pickups in it. 
- It's recommended to use /addtriggerpickupall and make the server trigger
- triggering an objectmove with this. 

----

# More Pickup Related commands

For more pickup-related commands check: [Pickup commands](Property-Commands#pickup-commands)
