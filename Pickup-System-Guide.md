IN PROGRESS

# Disclaimer

Before you read this guide please read through the [Property Guide](Property-System-Guide) if you haven't done so already. This guide is intended both for beginners and people who are familiar with the pickup system.

----

# Introduction

The pickup system allows editors and owners to create custom pickups. In singleplayer, pickups are used for weapons, health, armor, and more. In VKs, there are over 150 types of pickups available, serving a wide range of purposes. Pickups are essential for creating maps, minigames, and stories. While most pickups are simple on their own, combining them can lead to highly complex creations. 

----

# Requirement for adding pickups

Make sure you are in editing mode by typing /propedit once. Check the property guide for more information. 

----

# Creating Pickups

To create a pickup, use the specific command for the type of pickup you want. The full list of pickup commands can be found here: [Pickup Commands](Property-Commands#Create-Pickup-Commands). If you are trying out the pickup system for the first time it's recommended you start with **/addmsgpickup**. This pickup allows you to send a message to whoever enters the pickup. For example: **/addmsgpickup Hello World** will send the message "hello world". 

When you create a pickup, each pickup is assigned an **index**, which identifies it. You can see the index by entering the pickup while using **/propedit**. By default, a property can have around **200–400 pickups** at once, due to a hardcoded game limit. This limit can be bypassed using **fake pickups**, which will be explained later.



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

# Finding Model IDs



----

# Upgrading the pickup limit



----

# More Pickup Related commands

For more pickup-related commands check: [Pickup commands](Property-Commands#pickup-commands)
