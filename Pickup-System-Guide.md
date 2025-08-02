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

Since there a lot of pickup types the server attempts to divide them into different categories. The categories are as follows:
    + [Message Pickups](Property-Commands#message-pickups)
    + [Object Pickups](#object-pickups)
    + [Player Pickups](#player-pickups)
    + [Stats and Upgrade Pickups](#stats-and-upgrade-pickups)
    + [Property Pickups](#property-pickups)
    + [Pickup Pickups](#pickup-pickups)
    + [NPC Pickups](#npc-pickups)
    + [Trigger Pickups](#trigger-pickups)
    + [Vehicle Pickups](#vehicle-pickups)
    + [Label Pickups](#label-pickups)
    + [Variable Pickups](#variable-pickups)



----

# Removing pickups

To remove a pickup, use **/removepickup \<Index\>** — this only removes the last pickup you placed. To remove any pickup, use **/forceremovepickup \<Index\>**.

**Note:** Avoid using **/forceremovepickup** if you're using **/triggerpickups**, as it may cause bugs. If you're not using **/triggerpickups**, it’s safe to use. If you are using **/triggerpickups** use **/setpickupfake \<Index\> 1**



----
# Editing a pickup


----

# Finding Model IDs



----

# Upgrading the pickup limit



----

# More Pickup Related commands

For more pickup-related commands check: [Pickup commands](Property-Commands#pickup-commands)
