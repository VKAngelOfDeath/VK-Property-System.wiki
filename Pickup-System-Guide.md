# Disclaimer

Before you read this guide please read through the [Property Guide](Property-System-Guide) if you haven't done so already. This guide is intended both for beginners and people who are familiar with the pickup system.

----

## Introduction

The pickup system allows editors and owners to create custom pickups. In singleplayer, pickups are used for weapons, health, armor, and more. In VKs, there are over 150 types of pickups available, serving a wide range of purposes. Pickups are essential for creating maps, minigames, and stories. While most pickups are simple on their own, combining them can lead to highly complex creations. 

----

## Requirement for adding pickups

Make sure you are in editing mode by typing /propedit once. Check the property guide for more information. 

----

## Creating/Removing Pickups

To create a pickup, use the specific command for the type of pickup you want. The full list of pickup commands can be found here: [Pickup Commands](Property-Commands#pickup-commands). However, if you're new to the system, it's recommended to read this guide first for a better understanding as examples will be provided

Each pickup you create is assigned an **index**, which identifies it. You can see the index by entering the pickup while using **/propedit**. By default, a property can have around **200–400 pickups** at once, due to a hardcoded game limit. This limit can be bypassed using **fake pickups**, which will be explained later.

To remove a pickup, use **/removepickup \<Index\>** — this only removes the last pickup you placed. To remove any pickup, use **/forceremovepickup \<Index\>**.

**Note:** Avoid using **/forceremovepickup** if you're using **/triggerpickups**, as it may cause bugs. If you're not using **/triggerpickups**, it’s safe to use. If you are using **/triggerpickups** use **/setpickupfake \<Index\> 1**

----

## Basic Pickups 

* **Health & Armour**:  Use **/addhppickup \<Value\>** and **/addarmourpickup \<Value\>** to set how much health or armour a player receives upon entering the pickup. Alternatively, **/addhppickup2 \<Value\>** and **/addarmourpickup2 \<Value\>** will **add or subtract** the specified amount from the player’s current health or armour, depending on whether the value is positive or negative.



----



## How the pickups are divided

Since there are so many different pickup types. VKs divide them into the following categories. 



----

## Creating pickups




----
## Editing a pickup


----

## Finding Model IDs



----

## Upgrading the pickup limit



----

## More Pickup Related commands

For more pickup-related commands check: [Pickup commands](Property-Commands#pickup-commands)
