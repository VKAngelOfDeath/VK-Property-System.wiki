- [Property Command List](#property-command-list)
- [General Property Commands](#general-property-commands)
- [Property Setting Commands](#property-setting-commands)
- [Vehicle Commands](#vehicle-commands)
  * [General Vehicle Commands](#general-vehicle-commands)
  * [Vehicle Setting Commands](#vehicle-setting-commands)
- [Player Commands](#player-commands)
- [Object Commands](#object-commands)
  * [General Object Commands](#general-object-commands)
  * [Object Setting Commands](#object-setting-commands)
- [Pickup Commands](#pickup-commands)
  * [Pickup Command List](#pickup-command-list)
  * [General Pickup Commands](#general-pickup-commands)
  * [Pickup Setting commands](#pickup-setting-commands)
  * [Create Pickup Commands](#create-pickup-commands)
    + [Message Pickups](#message-pickups)
    + [Object Pickups](#object-pickups)
    + [Player Pickups](#player-pickups)
    + [Stats and Upgrade Pickups](#stats-and-upgrade-pickups)
    + [Property Pickups](#property-pickups)
    + [Pickup Settings Pickups](#pickup-settings-pickups)
    + [NPC Pickups](#npc-pickups)
    + [Trigger Pickups](#trigger-pickups)
    + [Vehicle Pickups](#vehicle-pickups)
    + [Label Pickups](#label-pickups)
    + [Variable Pickups](#variable-pickups)
- [NPC Commands](#npc-commands)
  * [General NPC Commands](#general-npc-commands)
  * [NPC Setting Commands](#npc-setting-commands)
- [Message Commands](#message-commands)
- [Label Commands](#label-commands)
- [Upgrade Commands](#upgrade-commands)
- [Variable Commands](#variable-commands)

---
# Property Command List

* **/genpropcmds**: Displays a list of general property commands that a basic user should know.
* **/settings**: Displays a list of commands for changing the settings of a property.
* **/vehcmds**: Displays a list of commands for managing vehicles of a property.
* **/playercmds**: Displays a list of commands for managing the players of a property.
* **/objectcmds**: Displays a list of commands for managing the objects of a property.
* **/pickupcmds**: Displays a list of commands for managing the pickups of a property.
* **/npccmds**: Displays a list of commands for managing the NPCs of a property.
* **/messagecmds**: Displays a list of commands related to creating messages & conversations in a property.
* **/labelcmds**: Displays a list of commands for managing the 3D labels of a property.
* **/upgradecmds**: Displays a list of commands for the upgrade system.
* **/varcmds**: Displays a list of commands for the variable system.

---
# General Property Commands 
* **/prophelp**: Display a link to the wiki for properties. 
* **/editinghelp**: Displays help with editing. 
* **/myprops \<Property ID\>**: Displays your owned and shared properties. 
* **/propertylist**: Displays a list of interesting properties. 
* **/propinfo \<Property ID\>**: Displays information like name, ID, price, owner, shared owners of a property.
* **/proploc \<Property ID\>**: Used to enter a property with the specified ID. 
* **/dm**: Displays a list of common & simple DM properties created by the community
* **/map**: Displays a list of a small fraction of the maps created by the community. 
* **/leave**: Used to leave your current property.
* **/buyprop \<Property ID\>**: Used to buy a world 1 property such as stores, mansions, houses, etc.
* **/buycustomprop \<Name\>**: Used to buy a custom property.
* **/sellprop**: Used to sell a world 1 property.
* **/propedit**: Used to enable or disable editing mode in a custom property.
* **/saveprop \<Property ID\>**: Used to save the current /settings and shared owners of the property.
* **/lockprop \<Property ID\>**: Used to lock the property for everyone.
* **/lockprop2 \<Property ID\> \<Level\>**: Used to lock the property only for a specific level and lower. 
* **/unlockprop \<Property ID\>**: Used to unlock the property for everyone. 
* **/shareprop \<Property ID\> \<Player Name\> \<Level\>**: Used to add a player to the shared owners list. Level 1 to 2: Minor access to certain commands. Level 3 shared owner can access /propedit. Level 4 is an owner who can add other members.
* **/changepropsettings \<Property ID\> \<Player Name\> \<Level\>**: Used to change the level of a player who has already been added by /addpropmember.
* **/delshareprop \<Property ID\> \<Player Name\>**: Removes a player from your shared owners list.
* **/propkick \<Property ID\> \<Player Name\>**: Kicks the specified player from the specified property. (Your property level has to be 2 or higher in order to use this command)
* **/propkickall \<Property ID\> \<1-3\>**: Kicks all players from a property. 1 = Kicks everyone. 2 = Kicks everyone except yourself. 3 = Kicks all non-members. 
* **/propban \<Property ID\> \<Player Name\>**: Bans a user from entering the property until the next server restart.
* **/propunban \<Property ID\> \<Player Name\>**: Unbans a user from the property.
* **/propbans \<Property ID\>**: Displays a list of players banned from a property.
* **/propdoor \<Property ID\> \<Door ID\>**: Locks/Unlocks the doors of world 1 properties. 
* **/mapicons**: Displays an image that shows map icons and their IDs.
* **/teamids**: Displays an image that shows all teams IDs and teams colors IDs.
* **/propertyhelp**: Contains some more info & help regarding the property commands (OUTDATED)

---
# Property Setting Commands 

* **/mypropsettings**: Displays a list of most of the property settings defined in the property.
* **/setproploc \<Property ID\>**: Sets the spawn location of your property.
* **/setproploc2 \<Z Offset\>**: Sets the property location at your current position with the specified Z offset applied.
* **/setpropname \<Property ID\> \<Name\>**: Sets the name of your property. 
* **/setpropstats \<Property ID\> \<On/Off\>**: Enables/Disables upgrades & player property stats (kills, deaths)
* **/setpropstatssave \<Property ID\> \<On/Off\>**: Enables/Disables database saves of upgrades & variables with the name: var_saved.
* **/setpropcashreward \<Property ID\> \<Cash\>**: Sets the amount of cash gained per NPC or player kill. 
* **/setpropweps \<Property ID\> \<Weapon List/Off\>**: Sets a list of weapons for everyone in the property to spawn with. It also blocks players from using /wep. Default = off. 
* **/setproptele \<Property ID\> \<0-4\>**: Sets the level required for using /goto and /gotoloc. Default = 0. 
* **/setpropcarscmd \<Property ID\> \<0-4\>**: Sets the level required for using /getcar and /getpropcar. Default = 0. 
* **/setpropteam \<Property ID\> \<On/Off/Team ID\>**: Enables/Disables teams or defines a common team ID for players.
* **/setpropattack \<Property ID\> \<On/Off\>***: Enables/Disables the ability of players attacking/shooting each other.
* **/setpropfpv \<Property ID\> \<On/Off\>**: Enables/Disables the ability of players entering fpv mode (first person view). 
* **/setpropdriveby \<Property ID\> \<On/Off\>**: Enables/Disables the ability to driveby in vehicles. 
* **/setpropheal \<Property ID\> \<On/Off\>**: Enables/Disables the usage of the /heal command.
* **/setpropskin \<Property ID\> \<Skin ID/Off>**: Sets a common skin ID for players or allows them to use any skins. 
* **/setpropradar \<Property ID\> \<On/Off/Normal\>**: Enables/Disables players icons from showing up on the map. If put to normal, allows the players to use /radaroff and /radaron themselves. 
* **/setpropdistance \<Property ID\> \<On/Off\>**: Enables/Disables the usage of the /distance command. (/distance is used to get the distance between you and other players.)
* **/setpropbuddy**: Enables/Disables the ability of players using NPC buddies/bodyguards through /addbuddy command.
* **/setprophp \<Property ID\> \<Health\>**: Sets the starting health of all players in the range of 2 to 255.
* **/setpropmaxplayers \<Property ID\> \<Max Players\>**: Sets the max amount of players allowed in the property.
* **/setproparmour \<Property ID\> \<Armour\>**: Sets the starting armour of all players in the range of 0 to 255.
* **/setpropimmunity \<Property ID\> \<Immunity\>**: Sets the default immunity to damage settings for all players. See [Immunity ID](Immunity-ID).
* **/setpropteamup \<Property ID\> \<On/Off\>**: Enables/Disables the usage of the /teamup command. 
* **/setpropzlimit \<Property ID\> \<On/Off\>**: Defines the maximum height of the property world before players are teleported back to a spawn location.
* **/setpropspawnpickup \<Property ID\> \<Pickup ID\>**: Sets the ID of the pickup everyone in the property will automatically interact with when spawning.
* **/setpropjoinpickup \<Property ID\> \<Pickup ID\>**: Sets the ID of the pickup everyone in the property will automatically interact with when joining.
* **/setpropleavepickup \<Property ID\> \<Pickup ID\>**: Sets the ID of the pickup everyone in the property will automatically interact with when leaving.
* **/setpropkillpickup \<Property ID\> \<Pickup ID\>**: Sets the ID of the pickup everyone in the property will automatically interact with when killing another player.
* **/setpropdeathpickup \<Property ID\> \<Pickup ID\>**: Sets the ID of the pickup everyone in the property will automatically interact with when dying.
* **/setpropchat \<Property ID\> \<Value\>**: Defines the setting of the chat. 0 = Default, 1 = Disable chat, 2 = world chat (/wc) used in chat, 3 = /talk used in chat, 4 = /teamchat used in chat.
* **/setpropchatdistance \<Property ID\> \<Value\>**: Defines the distance in which players can see /talk when chat setting 3 is used. 
* **/setpropdeathmessage \<Property ID\> \<Value\>**: Enables/Disables disables kill/death messages. 0 = Disable. 1 = Enable. 
* **/setproppm \<Property ID\> \<Value\>**: Enables/Disables private messages between players (/pm & /msg). 0 = Disable. 1 = Enable. 
* **/setpropcommand \<Property ID\> \<Value\>**: Enables/Disables the usage of unlockable commands commonly used for joking/trolling. 0 = Disable. 1 = Enable.
* **/setpropcountdown \<Property ID\> \<2-6000\>**: Sets a countdown timer between 2-6000 in the property.
* **/disableinsert \<on/off\>**: Disables/Enables the usage of the insert key to enter editing mode. 
* **/prophelpdisable \<Property ID\> \<On/Off\>**: Disables/Enables the property help when entering the GTA III pickup in editing mode. 
* **/setpropspec \<Property ID\> \<On/Off\>**: Enables/Disables players from spectating each other on the spawn screen. 

---

# Vehicle Commands

---

## General Vehicle Commands

* **/vehhelp**: Displays help information for property vehicles.
* **/vehinfo \<Vehicle Index\>**: Displays information about the specified vehicle.
* **/buypropveh \<Property ID\> \<Model ID\> \<Color 1\> \<Color 2\>**: Lets you create a vehicle of any model/color and place it in your property. Each vehicle slot costs money.
* **/gotovehicle \<Vehicle Index\>**: Teleports you to a vehicle inside your property.
* **/getpropcar (getpropveh) \<Property ID\> \<Vehicle Index\>**: Teleports a property vehicle to the player. Works inside and outside the property. Noting that there are some restrictions on custom vehicles for shared owners (They must own the vehicle's model first).
* **/sharepropcar \<Property ID\> \<Vehicle Index\> \<1/2\> \<Player\>**: Sets maximum two shared owners per vehicle. 1 is the first slot and 2 is the second slot. Type "None" as a name to remove a shared owner based on the entered slot.
* **/propvehkick \<Property ID\> \<Vehicle Index\>**: Kicks the current driver out of the property vehicle. (Works inside and outside the property)
* **/lockpropcar \<Property ID\> \<Vehicle Index\>**: Locks the property vehicle so players can't enter it. (Works inside and outside the property)
* **/unlockpropcar \<Property ID\> \<Vehicle Index\>**: Unlocks the property vehicle so players can enter it. (Works inside and outside the property)
* **/flippropcar \<Property ID\> \<Vehicle Index\>**: Flips the vehicle. Can be used for landing or stuck situations. (Works inside and outside the property)
* **/propvehlight \<Property ID\> \<Vehicle Index\> \<On/Off\>**: Triggers the vehicle's lights on and off. (Works inside and outside the property)
* **/propvehalarm \<Property ID\> \<Vehicle Index\> \<On/Off\>**: Triggers the vehicle's alarm on and off. (Works inside and outside the property)
* **/vehsettings**: Displays a list of commands that allows you to adjust vehicle settings such as position, model, color, etc.
* **/vehpickups**: Displays a list of pickup commands that can be used to control/adjust property vehicles. Such as buying, bringing, locking, etc.

---

## Vehicle Setting Commands

* **/setpropvehpos \<Property ID\> \<Vehicle Index\>**: Sets the vehicle's spawn location to the player's current position and angle.
* **/setpropvehmodel \<Property ID\> \<Vehicle Index\> \<Model ID\>**: Sets the vehicle's model.
* **/setpropvehcolor \<Property ID\> \<Vehicle Index\> \<Color 1\> \<Color 2\>**: Sets the primary and secondary vehicle colors. Using "-1" as a color ID creates a random color everytime the vehicle is created.
* **/setpropvehimmunity \<Property ID\> \<Vehicle Index\> \<Immunity\>**: Allows you to make the vehicle immune to certain things. (Immunity reference: https://github.com/VKAngelOfDeath/VK-Property-System/wiki/Immunity-ID) (Warning: vehicles with the immunity setting larger than zero can't be brought outside the property with /getpropcar.)
* **/setpropvehghost \<Property ID\> \<Vehicle Index\> \<1/0\>**: 1 = turns your vehicle into a ghost car (can't collide with other vehicles). 0 = returns it to normal. (Warning: vehicles with the ghost setting on can't be brought outside the property with /getpropcar.)
* **/setpropvehupgrade \<Property ID\> \<Vehicle Index\> \<Upgrade ID\>**: Makes it so players can't enter the vehicle nor bring it via /getpropcar without having a specific property upgrade.
* **/setpropvehhandling \<Property ID\> \<Vehicle Index\> \<Handling\>**: Adjusts the vehicle's handling values. 0 = Default handling. 1 = Drifting. Credits to Sebastian for the handling values!

---
# Player Commands

* **/propplayers \<Property ID\>**: Displays a list of the current players inside the property.
* **/propattack \<Player\> \<on/off\>**: Enables or disables the ability for a specific player to attack or shoot within the property.
* **/propattackall \<on/off\>**: Enables or disables the ability for all players inside the property to attack or shoot. The player who uses the command is excluded and is not affected.
* **/propfreeze \<Player\>**: Freezes a specific player, preventing them from moving or using teleportation commands.
* **/propfreezeall**: Freezes all players inside the property except the user, preventing movement and the use of teleportation commands.
* **/propunfreeze \<Player\>**: Unfreezes a specific player, restoring their ability to move and use teleportation commands.
* **/propunfreezeall**: Unfreezes all players inside the property, restoring their ability to move and use teleportation commands.
* **/propbring \<Player\>**: Teleports a specific player to your current location within the property.
* **/propbringall**: Teleports all players inside the property to your current location.
* **/propgoto \<Player\>**: Teleports you to a specific player inside the property.
* **/propskin \<Player\> \<Skin ID\>**: Changes the skin of a specific player. Use **/skinids** for a list of available skin IDs.
* **/propskinall \<Skin ID\>**: Changes the skin of all players inside the property. Use **/skinids** for a list of available skin IDs.
* **/propteam \<Player\> \<Team ID\>**: Changes the team of a specific player. Use **/teamids** for a list of available team IDs.
* **/propteamall \<Team ID\>**: Changes the team of all players inside the property. Use **/teamids** for a list of available team IDs.
* **/propwep \<Player\> \<Weapon Name/ID\>**: Gives a specific weapon to a player. Weapon names and weapon IDs are supported.
* **/propwepall \<Weapon Name/ID\>**: Gives a specific weapon to all players inside the property. Weapon names and weapon IDs are supported.
* **/propdisarm \<Player\>**: Removes all weapons from a specific player.
* **/propdisarmall**: Removes all weapons from all players inside the property.
* **/propann \<Message\>**: Sends an announcement to all players inside the property.
* **/proppmann \<Player\> \<Message\>**: Sends a private announcement to a specific player inside the property.
* **/resetpropstats**: Resets all property upgrades & player property stats (kills, deaths) to 0.
* **/givepropupgrade (addplayerupgrade) \<Player\> \<Upgrade ID\>**: This command will give a player an upgrade that you have defined in /allpropupgrades. Enable /setpropstatssave if you want players to keep the upgrades after they exit the property.
* **/setupgradeall \<Upgrade\>**: Enter an upgrade that will be given to everyone in the property.
* **/setrandomupgradeall (divideupgrades) \<ID\> \<List of Upgrade IDs\>**: This command is designed for events that use upgrades to divide players into teams. Each player in the property will get one of the upgrades. The command is designed to equally divide the upgrades among all players (there will for example not be more players with one upgrade than the other). ID 1 & 3: Everyone except the person who types the command will get an upgrade. ID 2 & 4: Everyone will get an upgrade. Note: ID 1 and 2 will reset all the upgrades a player has, while ID 3 and 4 won't.
* **/removeupgradeall \<Upgrade\>**: Enter an upgrade that will be removed from everyone in the property.
* **/removeplayerupgrade \<Player\> \<Upgrade ID\>**: Removes an upgrade a player has.
* **/setpropcash \<Player\> \<Cash\>**: Sets the property cash for a player to the entered amount.
* **/givepropcash \<Player\> \<Cash increase/decrease\>**: Increases/Decreases a player's cash by the entered amount.
* **/setpropcashall \<Cash\>**: Sets the property cash for all players in the property to the entered amount.
* **/givepropcashall \<Cash increase/decrease\>**: Increases/Decreases all property players cash by the entered amount.
* **/playerpickups**: Displays a list of pickup commands that can be used to control/adjust property players. Such as skins, teleportation, health, etc.

---
# Object Commands

---

## General Object Commands
* **/objhelp**: Displays help information for property objects.
* **/objectinfo \<Object Index\>**: Displays information about the specified object.
* **/findobjects \<Distance\>**: Displays a list of all the objects inside the entered distance. (Distance Range: 1-100)
* **/infmodelsearch \<Model Name\>**: Displays a list of all the GTA VC objects that meet the name requirment. (Example: "/infmodelsearch road" displays a list of all roads objects in GTA VC)
* **/opm (object print mode) \<true/false\>**: Displays the shot object's model, coordinates, and shot coordinates. (Notes: you should avoid shooting in fpv mode or using shotguns, snipers and arms. Also not all objects can be printed with this command. Only default map objects can be printed. Also checkout https://vkserver.forumotion.com/t1682-object-ids.)
* **/osm (object select mode)**: Changes the object selection mode from one object at a time, to multiple objects at a time. Maximum amount of objects selected at the same time: 20. Enter the command again to switch between selection modes. (Note: An object will be selected the first time you shoot it and deselected the second time.)
* **/propedit**: Triggers property editing mode on/off. (Alternative: Pressing "Ins"/"Insert" button on your keyboard.)
* **/addobject \<Type\> \<Model ID\>**: Creates a new object. Type 1 = normal default placement. Type 2 = a different type of placement.
* **/addobject2 \<Model ID\> \<X\> \<Y\> \<Z\>**: Allows you to create an object based on X, Y and Z coordinates.
* **/addobject3 <Model ID> <X> <Y> <Z> <Rot X> <Rot Y> <Rot Z>**: Allows you to create an object based on X, Y and Z coordinates, as well as rotation X, Y and Z. Intended for advanced property users.
* **/objectselect \<Index\>**: Selects an object based on it's index without having to shoot it. Very useful in dealing with unshootable objects such as LOD objects, or selecting objects from range.
* **/gotoobject \<Z Offset\> \<Index\>**: Teleports you to an object in your property. Put z offset to 0 or increase/decrease it if you need to get a better height where you're teleported.
* **/editingkeys**: Displays a list of keyboard keys that will make editing much easier, faster, and more organized.
* **/deleteallpropobjects \<Property ID\>**: Deletes all the objects inside a property.
* **/objlist \< 0-94 / all\>**: Used to view descriptions of custom server objects. Type all into the command if you want the full list or just use a number if you need the description for only one model.
* **/objectsettings**: Displays a list of commands that allows you to adjust objects settings such as position, alpha, rotation, etc.
* **/objectpickups**: Displays a list of pickup commands that can be used to control/adjust objects. Such as moving the object, rotating it, etc.

---

## Object Setting Commands

* **/sense (sensitivity) \<Sensitivity\>**: Changes the speed of moving objects while editing. (Sensitivity Range: 0-500)
* **/arrows**: Allows the user to use keyboard arrows keys for editing. This is set by default.
* **/wasd**: Allows the user to use WASD keys for editing.
* **/legacyediting**: Toggles object editing mode to the old system for rotation/moving objects. 
* **/setobjecttype \<Type\>**: Adds a reaction to bumping/shooting an object. Bumping: 1-5. Shooting: 6-10. 0 = Normal (nothing). 1/6 = Death, 2/7 = alpha change, 3/8 = explosion, 4/9 = Molotov, 5/10 = Camera shake. (Note: This command cancels /setobjectpickup.)
* **/setobjectpickup \<Type\> \<Pickup Index\>**: This command allows you to assign a pickup to an object and select how the object triggers the pickup for the player. Type 0 = Nothing (normal). Type 1 = object bump, type 2 = object shot, type 3 = both, type 4 = setting used in /lumberjack. (Note: This command cancels /setobjecttype.)
* **/changeobjectalpha \<Number\>**: Changes the alpha/visibility of an object. (Alpha Range: 0-255)
* **/changeobjectpos**: Changes the position of the currently selected object(s) to the player's current position.
* **/changeobjectpos2 \<X Change\> \<Y Change\> \<Z Change\>**: Moves the object by X, Y, and Z values. Useful for advanced property editing. (Increases/Decreases the value)
* **/changeobjectpos3 \<X\> \<Y\> \<Z\>**: Moves the object to the entered X, Y, and Z coordinates. (Sets the value)
* **/changeobjectrotation \<Object Index\>**: Rotates the currently selected object to the rotation of the object index you specify. (Matches an object's rotation with another's.)
* **/changeobjectrotation2 \<X Change\> \<Y Change\> \<Z Change\>**: Rotates the object by X, Y, and Z values. (Increases/Decreases the value)
* **/changeobjectrotation3 \<X\> \<Y\> \<Z\>**: Rotates the object to the entered X, Y, and Z values. (Sets the value)

---

# Pickup Commands
---

## Pickup Command List

* **/genpickupcmds**: Displays a list of the basic/general pickup commands such as locking/unlocking pickups, removing pickups, etc.
* **/pickupsettings**: Displays a list of commands that allows you to adjust pickups settings such as alpha, model, pos, etc.
* **/messagepickups**: Displays a list of pickups that specify in creating property messages, convos, and announcements pickups.
* **/objectpickups**: Displays a list of pickups that can be used to control/adjust objects. Such as moving the object, rotating it, etc.
* **/playerpickups**: Displays a list of pickups that can be used to control/adjust property players. Such as skins, teleportation, health, etc.
* **/statspickups (upgradepickups)**: Displays a list of pickups that specify in stats and upgrades related pickups.
* **/proppickups**: Displays a list of a variety of pickups that do not change/adjust vehicles, players, objects, nor pickups. Such as bombpickup, firepickup, etc.
* **/pickupcontrols**: Displays a list of pickups that can be used to control/adjust other pickups. Such as position, model, accessibility, etc.
* **/npcpickups**: Displays a list of pickups that can be used to control/adjust NPCs. Such as checkpoints, team, moving, etc.
* **/vehiclepickups**: Displays a list of pickups that can be used to control/adjust property vehicles. Such as buying, bringing, locking, etc.
* **/triggerpickups**: Displays a list of pickups that specify in triggering other pickups.
* **/labelpickups**: Displays a list of pickups that can be used to control/adjust labels. Such as alpha, color, position, etc.
* **/variablepickups**: Displays a list of pickups that specify in dealing with the variables system.
* **/addpickupcmds**: Displays a list of all creatable pickups. (Displays all the pickups from "**genpickupcmds**" to "**variablepickups**".)
---
## General Pickup Commands

* **/pickuphelp**: Displays help information for property pickups.
* **/pickupinfo \<Pickup Index\>**: Displays information about the specified pickup.
* **/pickuplist**: Displays a list of common pickup models.
* **/pickuphistory \<Number\>**: Displays your previously entered /add...pickup commands. The specified number determines how many recent commands are shown.
* **/findpickups \<Distance\>**: Displays a list of all the pickups inside the entered distance. (Distance Range: 1-100)
* **/removepickup \<Pickup Index\>**: Removes a pickup, but will only work on the last pickup you created. 
* **/forceremovepickup \<Pickup Index\>**: Removes any pickup. Note: Do not use this command if you have added any /triggerpickups as it might bug them. If using /triggerpickups use /setpickupfake \<Pickup Index\> 1 instead.
* **/editpickup \<Pickup Index\> \<Copy pickup Index\>**: Use this to transfer the pickup values from \<Copy Pickup Index\> to \<Pickup Index\>. When you make an editing mistake, use this command to fix it.
* **/gotopickup \<Pickup Index\>**: Teleports you to a pickup in your property.
* **/copypickup \<Pickup Index\>**: Copies the pickup and all /pickupsettings defined including autotriggers.
* **/copypickup2 \<Pickup Index\>**: Copies only the pickup without all /pickupsettings except level.
* **/removeallpickup**: Removes all the pickups inside the property.
* **/lockpickup \<Pickups Indexes List\>**: Enter a list of pickups indexes you want to be locked.
* **/unlockpickup \<Pickups Indexes List\>**: Enter a list of pickups indexes you want to be unlocked.
* **/lockpickuprange \<Start\> \<End\>**: Locks all the pickups between Start Index and End Index. (Start/End Indexes included.)
* **/unlockpickuprange \<Start\> \<End\>**: Unlocks all the pickups between Start Index and End Index. (Start/End Indexes included.)
* **/usepickup \<Start\> \<End\>**: This command can be used as an alternative for entering pickups. If you just want one index then enter it 2 times in start and end. Note that this command can't trigger the pickups with type 21 (/addtriggerpickup).
* **/usepickup2 \<Pickup ID List\>**: Triggers the specified list of pickup indexes.
* **/autotriggerpickup \<Pickup Index\> \<0-4\> \<Seconds\> \<Offset Seconds\>**: 0 = Disables auto triggering. 1 = The server triggers the pickup forever (Not possible on pickups like /addhppickup or other player related pickups since the server is not a person). 2 = Triggers the pickup for everyone in the property forever (Can use it on every pickup). 3 = Like 1 but only triggers it once. 4 = like 2 but only triggers it once! Seconds = how many seconds until <pickup index> is triggered. Offset = How many seconds until the counting starts, recommended to put to 0 for beginners.
* **/autotriggerlist**: Displays a list of all autotriggerpickups in the property and their types.
* **/gotoc \<Checkpoint Index\>**: Teleports you to a checkpoint in a custom property.

---
## Pickup Setting commands

* **/changepickupalpha \<Pickup Index\> \<Alpha\>**: Changes the visibility of a pickup. Alpha Range: 0-255. (Note: Both 0 and 1 are completely invisible. But 0 makes it impossible to enter the pickup.)
* **/changepickupmodel \<Pickup Index\> \<Model\>**: Changes the pickup's model/type. (Note: 0 will reset the model back to the default.)
* **/changepickuppos \<Pickup Index\>**: Moves the pickup to the player's current position.
* **/changepickuppos2 \<Pickup Index\> \<X Change\> \<Y Change\> \<Z Change\>**: Moves the pickup by X, Y, and Z values.
* **/changepickuppos3 \<Pickup Index\> \<X\> \<Y\> \<Z\>**: Moves the pickup to the entered X, Y, and Z coordinates.
* **/changepickuplevel \<Pickup Index\> \<Level\>**: Changes a pickup's level to prevent anyone lower than that level to use it.
* **/changepickupfake (setpickupfake) \<Pickup Index\> \<1/0\>**: 1 = The pickup will disappear, but you can still use it in /autotriggerpickup or /triggerpickups. 0 = Returns it to normal mode.
* **/changepickupcooldown \<Pickup Index\> \<Cooldown\>**: Sets a cooldown (in seconds) for the pickup so it can't be accessed again before the cooldown time passes. (Cooldown Range: 0-7200)
* **/changepickupcooldown2 \<Pickup Index\> \<Player Cooldown\>**: Sets a player cooldown (in seconds) for the pickup so it can't be accessed again before the cooldown time passes. (Cooldown Range: 0-7200). Can't be used at the same time as /changepickupcooldown.
* **/changepickupcondition \<Pickup Index\> \<Variable Name 1\> \<Condition\> \<Variable Name 2\> \<AND/OR (Optional)\> \<Variable Name 3 (optional)\> \<Condition (Optional)\> \<Variable Name 4 (optional)\>... (as many times as you need)**: Sets a condition for which the pickup cannot be used without the condition being met. "/conditionslist" shows all the valid/possible conditions. Variables are either server assigned variables such as "player_Health" or a custom property variable like "var_required_health".
* **/resetpickupcondition \<Pickup Index\>**: Removes all of the assigned conditions from the entered pickup.
* **/changepickupdelay \<Pickup Index\> \<Delay\>**: Sets a delay of how many seconds it takes for the pickup to activate. (Note: The player has to move away from the pickup for it to be activated.) (Delay Range: 0-7200)
* **/changepickupcount \<Pickup Index\> \<Max Count\>**: Set how many times a pickup can be entered before getting locked. Setting the value to -1 is the default and means your pickup can be entered as many times as you want.
* **/changepickupcash (changepickupcost) \<Pickup Index\> \<Cash\>**: Sets the amount of property cash needed to use the pickup.
* **/changepickupupgrade \<Pickup Index\> \<Upgrade ID\>**: Makes it so only players with the entered upgrade can access the pickup. (Note: Upgrades as in the ones set by /addupgrade). 0 = No upgrade required.
* **/changepickuplimit \<Pickup Index\> \<Player Count\>**: Sets the amount of how many players needed inside the property for the pickup to be triggered/used.
* **/changepickupcommand \<Pickup Index\> \<Command\>**: Assigns a command to a pickup so the pickup would be triggered when a player uses "/p \<Command\>". To remove commands enter "nocommand".
* **/mypropcommands**: Displays a list of all custom commands in your property.
* **/changepickupkey \<Pickup Index\> \<Key ID\>**: Assigns a keyboard key to a pickup so the pickup would be triggered when a player presses that key. Enter 0 to remove keys. (Check "/propkeyids" to see all the possible key IDs.)
* **/mypropkeys**: Displays a list of all assigned keyboard keys in your property.
* **/changepickupvehicle \<Pickup Index\> \<Vehicle Index\>**: The player must be driving the entered vehicle to be able to use the pickup. (Note: Cannot be used with "/changepickupstate")
* **/changepickupstate \<Pickup Index\> \<ID\>**: ID 0 = Normal.  ID 1 = Player has to be on foot to trigger the pickup, ID 2 = player has to be in a vehicle. (Note: Cannot be used with /changepickupvehicle!)
* **/copypickupcondition \<Pickup Index\> \<Copy Pickup Index\>**: Copies the pickup conditions from "\<Copy Pickup Index\>" to "\<Pickup Index\>".
---

## Create Pickup Commands
---
### Message Pickups

* **/addmsgpickup \<Message/Variable\>**: Displays the message to the player who used the pickup.
If you don't want Property Message to appear use /addmsgpickup2. If you want everyone to see the message use /addmsgallpickup.
* **/addmsgpickup2 \<Message/Variable\>**: Displays the message to the player who used the pickup. (Without "Property Message: " at the begging.)
* **/addmsgallpickup \<Message/Variable\>**: Displays the message to all the players inside the property.
* **/addmsgallpickup2 \<Message/Variable\>**: Displays the message to all the players inside the property. (Without "Property Message: " at the begging.)
* **/addannpickup \<Ann ID\> \<Message\>**: Displays an announcement to all the players in the property. (Announcements IDs from 0 to 16. Check: http://wiki.thijn.ovh/index.php?title=Game_Text_Codes_and_Styles for some coding styles with announcements.)
* **/addpmannpickup \<Ann ID\> \<Message\>**: Displays an announcement to the player who uses the pickup only. (Announcements IDs from 0 to 16.)
* **/addconvpickup \<Conversation ID/Variable\>**: A pickup that starts the entered conversation when used.
* **/addchatpickup \<Value\>**: Sets the chatting setting to the player. 0 = Default chat, 1 = Disables chat, 2 = /wc is used in chat (world chat). 3 = /talk is used in chat. 4 = /teamchat used in chat.
* **/addchatdistancepickup \<Distance\>**: Enables /setpropchat setting 3 with a specific distance. Players outside of the user's entered distance/radius will not receive the chat/message. 0 = Default distance. (Distance Range: 0-1000)
* **/adddeathmessagepickup \<Value\>**: Enables/Disables the visibility of kill messages in the chat. 0 = Enabled, 1 = Disabled for everyone.
* **/addpmpickup \<Value\>**: Enables/Disables the ability of players using "/pm" and "/msg" inside the property. 0 = Enabled, 1 = Disabled for everyone.

---
### Object Pickups

**NOTE**: Make sure the original object is in its spawn/saved position before using any of the upcoming object pickup.  
**NOTE**: In commands that need 2 object indexes, press "L" to copy your original object, move/rotate the copy to where you want your object to move/rotate, enter the commands and then delete the copy.
* **/addobjecthidepickup \<Object Min Index/Variable\> \<Object Max Index/Variable/All\> \<0/1/2\>**: Hides (`1`), unhides (`0`) or toggles (`2`) objects within the specified index range.
* **/addobjectmovepickup \<Object Index\> \<Move Location Name\> \<Moving Time 1000-120000 (1000 is 1 s)\>**: Moves the object to the given location. (Location names can be found by: /saveloc, /mylocs etc.)
* **/addobjectmove2pickup \<Object Index\> \<Object Index 2\> \<Moving Time 1000-120000 (1000 is 1 s)\>**: Moves the original object to the copy. 
* **/addobjectmove3pickup \<Object Index/Variable\> \<Moving Time 0-120000 (1000 is 1 s)/Variable\> \<X/Variable\> \<Y/Variable\> \<Z/Variable\>**: Moves the object to the given X, Y, and Z coordinates. (Tip: Use "/s" to get the coordinates of your current position.)
* **/addobjectmovebypickup \<Object Index\> \<Object Index 2\> \<Moving Time 1000-120000 (1000 is 1 s)\>**: Each time you use this pickup, the original object will move towards the position the copy was at. Moving time is used to assign the movement speed. (Less Time = Higher Speed)
* **/addobjectmovebypickup2 \<Object Index/Variable\> \<Moving Time 0-120000 (1000 is 1 s)/Variable\> \<X/Variable\> \<Y/Variable\> \<Z/Variable\>**: Each time you use this pickup, the original object will move by the given X, Y, and Z values. Moving time is used to assign the movement speed. (Less Time = Higher Speed)
* **/addobjectrotationpickup \<Object Index\> \<Object Index 2\> \<Rotation Time 1000-120000 (1000 is 1 s)\>**: Rotates the original object to the copy.
* **/addobjectrotationpickup2 \<Object Index/Variable\> \<Rotation Time 0-120000 (1000 is 1 s)/Variable\> \<X/Variable\> \<Y/Variable\> \<Z/Variable\>**: Rotates the original object towards the given X, Y, and Z coordinates.
* **/addobjectrotationbypickup \<Object Index\> \<Object Index 2\> \<Rotation Time 1000-120000 (1000 is 1 s)\>**: Each time you use this pickup, the original object will rotate towards the copy. (Usage example: Making a roof fan keep on rotating/spinning forever when combined with "/autotriggerpickup")
* **/addobjectrotationbypickup2 \<Object Index/Variable\> \<Rotation Time 0-120000 (1000 is 1 s)/Variable\> \<X/Variable\> \<Y/Variable\> \<Z/Variable\>**: Each time you use this pickup, the original object will rotate by the given X, Y, and Z values.
* **/addobjectanimpickup \<Object Index\> \<Object Index 2\> \<Moving Time 0-120000 (1000 is 1 s)\> \<Rotation Time\>**: A Combination of "/addobjectmovepickup" and "/addobjectrotationpickup". (Moves the object and rotates it to the copied/second object. Enter the pickup again to move the object back to it's original position.)
* **/addobjectanimpickup2 \<Object Index\> \<Object Index 2\> \<Moving Time 0-120000 (1000 is 1 s)\> \<Rotation Time\>**: Same as "/addobjectanimpickup" but it can't move the object back to it's original position the second time you enter the pickup.

---
### Player Pickups

* **/addskinpickup \<Skin ID/Variable\> \<Team ID/Variable\>**: Changes the player's skin (player model) to the given skin ID. Put skin or team indexes to "-1" to not change skin or team. Use /skinids and /teamids for the lists of skins and teams IDs.
* **/addtelepickup \<Teleport Location\>**: Teleports the player to the given location. Locations as in the ones in "/mylocs", "/saveloc", "/gotoloc", etc.
* **/addtelepickup2 \<X/Variable\> \<Y/Variable\> \<Z/Variable\>**: Teleports the player to the given coordinates.
* **/addtelebypickup \<X/Variable\> \<Y/Variable\> \<Z/Variable\>**: Each time the pickup is used, the player will be teleported by the given X, Y, and Z coordinates.
* **/addpospickup**: Teleports the player who triggers the pickup to the pickup's location.
* **/addposallpickup**: Teleports all players in the property to the pickup's location.
* **/addanglepickup**: Players who enter this pickup will get the same angle as the creator had when they created it. (They'll look at the same direction)
* **/addanglepickup2 \<Angle/Variable\>**: Players who enter this pickup will rotate to face the given angle. (Use /s to get your current angle.)
* **/addspectatepickup**: Makes the user enter spectator mode.
* **/addspectatepickup2 \<Player/Variable\>**: Makes the user enter spectator mode but they can spectate this specific player only.
* **/addexitspectatepickup**: Forces the player to exit spectator mode.
* **/addweppickup \<Weapon/Variable\> \<Ammo/Variable\>**: Gives the player the given weapon. Weapon can be both a name or an ID. (Example: Entering "m4" or "26" will give the player an m4.) (Ammo Range: 1-99999)
* **/addweppickup2 \<Weapon/Variable\> \<Ammo Change/Variable\>**: Increases/Decreases the ammo of the given weapon. (Increase/Decrease Range: -99999 to 99999) (Note: If you add less ammo than one magazine, the GUI in VC-MP can get a little glitched. So if you got this problem, just add more ammo.) 
* **/addremoveweppickup \<Weapon/Variable\>**: Removes the given weapon from the player if they have that weapon.
* **/addhppickup \<Health/Variable\>**: Sets the player's health to the given value. (Health Range: 2-255) (Note: maximum health can be limited by "/setprophp".)
* **/addhppickup2 <Health Change/Variable>**: Increases/Decreases the player's health by the given value. (Increase/Decrease Range: -255 to 255) (Note: maximum health can be limited by "/setprophp".)
* **/addarmourpickup \<Armour/Variable\>**: Sets the player's armour to the given value. (Armour Range: 2-255) (Note: maximum armour can be limited by "/setproparmour".)
* **/addarmourpickup2 \<Armour Change/Variable\>**: Increases/Decreases the player's armour by the given value. (Increase/Decrease Range: -255 to 255) (Note: maximum armour can be limited by "/setproparmour".)
* **/adddisarmpickup**: Disarms the player from all their weapons.
* **/addattackpickup**: Enables/Disables the player's ability to attack/shoot.
* **/addimmunitypickup \<Immunity/Variable\>**: Changes the player's immunity leve/value. (Immunity reference: https://github.com/VKAngelOfDeath/VK-Property-System/wiki/Immunity-ID)
* **/addkillpickup**: Instantly kills the player when they enter the pickup.
* **/addspawnpickup**: Adds another spawn location in the property. When the player dies, he'll spawn at a spawn pickup. If there are multiple spawn pickups, the player will spawn at a randomly selected spawn pickup. 
* **/addteamspawnpickup \<Team ID\>**: Like "/addspawnpickup" but only players with the given team ID will spawn at it.
* **/addcheckpointpickup**: Creates a checkpoint that players can teleport to using /gotoc. Note: If a player enters checkpoint 8, they'll be able to teleport to checkpoints 0-7 as well.
* **/addcheckpointpickup2**: Same as /addcheckpointpickup, but if a player enters for example checkpoint 8, they'll be able to teleport to checkpoint 8 only.
* **/addcamerapickup \<Effect/Variable\> \<Locked/Variable\>**: Sets the camera for the player who triggers the pickup.
* **/addcameraallpickup \<Effect/Variable\> \<Locked/Variable\>**: Sets the camera for all players in the property.
* **/addcamerapickup2 \<Position X/Variable\> \<Position Y/Variable\> \<Position Z/Variable\> \<Look X/Variable\> \<Look Y/Variable\> \<Look Z/Variable\>**: Works like "addcamerapickup3" but allows you to specify the exact coordinates you want the player to look at.
* **/addresetcamerapickup**: Resets the camera and camera effects for the player who triggers the pickup.
* **/addresetcameraallpickup**: Resets the camera and camera effects for all players in the property.
* **/addcutscenepickup \<All/Variable\> \<Teleport/Variable\> \<Freeze/Variable\> \<Effect/Variable\> \<Camera/Variable\>**: Combines teleport, freeze, camera and effect actions into a single pickup. Useful for creating cutscenes and advanced minigames.
* **/addeffectpickup \<Effect/Variable\>**: Applies the specified camera effect to the player who triggers the pickup.
* **/addeffectallpickup \<Effect/Variable\>**: Applies the specified camera effect to all players in the property.
* **/addkickpickup \<player\>**: Kicks the player out of the property.
* **/addkickallpickup**: Kicks everyone out of the property.
* **/addboosterpickup \<1-100\>**: Cars and players will jump into the air when using this pickup. Adjust the value to change the jumping height (Note: It can be different from a vehicle to another).
* **/addboosterpickup2 \<1-100\>**: Cars/players will be boosted forward. Note: Players need to be in the air in order to be boosted forward by due to limits with VC-MP. 
* **/addboosterpickup3 <1-50/Variable>**: Creates a pickup that applies a relative speed boost to the vehicle the player is currently sitting in. This works the same way as the unlockable **/speedboost** command. Supports both fixed values and variables. Note: This pickup has no effect if the player enters it on foot.
* **/addsoundpickup \<Sound/Variable\>**: Plays the given sound at the player's position. Only players near the pickup will be able to hear the sound. Check sounds with "/checksoundid".
* **/addsoundpickup2 \<Sound/Variable\>**: Plays the given sound to everyone inside the property.
* **/addanimationpickup \<Animation Group/Variable\> \<Animation/Variable\>**: Makes the player perform the given animation.(Animation Groups Range: 0-29). (Animations Range: 0-300 (not for all groups)). List of accessible animations are on: http://wiki.vc-mp.org/wiki/Animations.
* **/adddrunkpickup**: Makes the player drunk.
* **/addsoberpickup**: Makes the player sober.
* **/addfreezepickup**: Freezes the player so they lose the ability to move and use teleportation commands.
* **/addunfreezepickup**: Unfreezes the player so they regain the ability to move and use teleportation commands.
* **/addfreezeallpickup**: Freezes all the players inside the property so they lose the ability to move and use teleportation commands.
* **/addunfreezeallpickup**: Unfreezes all the players inside the property so they regain the ability to move and use teleportation commands.
* **/addpasswordpickup \<Random Message\>**: Gives the player a 7 characters password which is different for every player, property, and is different everytime you rejoin the property. Each random message gives the player a unique password. 
* **/pickuppass \<Random Message\> \<Player Name\>**: Allows you to see the password which was given to the player for the entered random text. (Note: If the player is not online, make sure you entered the player's full name into the command.)
* **[/addcollectiblepickup](Collectible-Pickups) \<Item\> \<0/1\>**: Creates a collectible pickup for the specified item. `0` = resets when the property is emptied or exited, `1` = saved permanently.
* **[/addresetcollectiblepickup](Collectible-Pickups) \<Item\> \<0/1\>**: Resets collectible progress for the specified item. `0` = resets temporary collectibles, `1` = resets permanently saved collectibles.

---
### Stats and Upgrade Pickups

* **/addupgradepickup \<Upgrade/Variable\>**: Gives the player the entered upgrade.
* **/addupgradepickup2 \<Upgrade Unlocked/Variable\> \<Upgrade List Required/Variable\>**: Gives the player the entered upgrade if the player has all the upgrades in the given upgrades list.
* **/addremoveupgradepickup \<Upgrade/Variable\>**: Removes the entered upgrade from the player.
* **/addremoveupgradepickup2 \<Upgrade Removed/Variable\> \<Upgrade List Required/Variable\>**: Removes the entered upgrade from the player if the player has all the upgrades in the given upgrades list.
* **/addswitchupgradepickup \<Upgrade/Variable\>**: Gives the upgrade to the player if the player doesn't have it, and removes it from them if they have it. (Switches between giving/removing)
* **/adddivideupgradepickup \<Upgrade List/Variable\>**: Divides the given list of upgrades equally among the players for each person who enters the pickup.
* **/addcashpickup \<Cash/Variable\>**: Gives the player the entered amount of property cash whenever the player enters the pickup.
* **/addcashallpickup \<Cash/Variable\>**: Gives all the player inside the property the entered amount of property cash whenever any player enters the pickup.
* **/addclearupgradespickup**: Resets the player's property upgrades every time they enter the pickup.
* **/addclearcashpickup**: Resets the player's property cash every time they enter the pickup.
* **/addclearstatspickup**: Resets the player's property stats (upgrades, k/d, cash, etc) every time they enter the pickup.

---
### Property Pickups

* **/addfirepickup**: Creates a pickup that does the effects of a molotov (fire).
* **/addbombpickup**: Creats a pickup that does the effects of a grenade (explosion).
* **/addbompickup2 \<Explosion ID/Variable\>**: Creates a pickup that does the effect of the entered explosion ID. (Explosion Range: 0-12) (Check: http://wiki.vc-mp.org/wiki/Explosion_Types)
* **/addcountdownpickup \<2-6000/Variable\>**: Displays a countdown at the bottom right side of the screen for everyone inside the property.
* **/addmarkerpickup  \<Map Icon ID/Variable\> \<Red Color/Variable\> \<Blue Color/Variable\> \<Green Color/Variable\>**: Displays a marker on the map at the pickup's position for everyone inside the property. Maximum amount of markers in a property is 16 (IDs 0-15) markers. Check "/mapicons" for a list of valid map icons. (Red, Green, and Blue colors Range: 0-255)
* **/addremovemarkerpickup \<Marker ID (0-15)/Variable\>**: Deletes a map marker and leaves a free slot for another marker.
* **/addplayermarkerpickup \<Map Icon ID/Variable\> \<Red Color/Variable\> \<Blue Color/Variable\> \<Green Color/Variable\>**: Displays a marker on the map at the pickup's position for the player who uses the pickup only. (Note: Each player can have one player marker displayed. If the player enters another "addplayermarkerpickup", the old marker will be replaced with the new one.)
* **/addremoveplayermarkerpickup**: Removes the marker the player has displayed by "addplayermarkerpickup".
* **/addlockproppickup**: Locks the property so no one can enter it.
* **/addunlockproppickup**: Unlocks the property so anyone can enter it.
---
### Pickup Control Pickups
  
Note: These are pickups that change the previously mentioned pickup settings of other pickups.
* **/addpickuphidepickup \<Pickup Min Index/Variable\> \<Pickup Max Index/Variable/All\> \<0/1/2\>**: Hides (`1`), unhides (`0`) or toggles (`2`) pickups within the specified index range.
* **/addmovepickup \<Pickup Index\> \<Teleport Location\>**: Moves the pickup to the given location.
* **/addmovepickup2 \<Pickup Index/Variable\> \<X/Variable\> \<Y/Variable\> \<Z/Variable\>**: Moves the pickup to the given X, Y, and Z coordinates.
* **/addmovepickup3 \<Pickup Index\>**: Moves a pickup to a players position. 
* **/addmovebypickup \<Pickup Index/Variable\> \<X/Variable\> \<Y/Variable\> \<Z/Variable\>**: Moves the pickup by the given X, Y, and Z values.
* **/addlockpickup \<Pickups Index List\>**: Locks every pickup in the list.
* **/addunlockpickup \<Pickups Index List\>**: Unlocks every pickup in the list.
* **/addlockpickuprange \<Start\> \<End\>**: Locks every pickup inside the entered range.
* **/addunlockpickuprange \<Start\> \<End\>**: Unlocks every pickup inside the entered range.
* **/addchangedelaypickup \<Pickup Index/Variable\> \<Delay/Variable\>**: Sets "/changepickupdelay".
* **/addchangelevelpickup \<Pickup Index/Variable\> \<Level/Variable\>**: Sets "/changepickuplevel".
* **/addchangemodelpickup \<Pickup Index/Variable\> \<Model/Variable\>**: Sets "/changepickkupmodel".
* **/addchangekeypickup \<Pickup Index/Variable\> \<Key/Variable\>**: Sets "/changepickupkey".
* **/addchangestatepickup \<Pickup Index/Variable\> \<State/Variable\>**: Sets "/changepickupstate".
* **/addchangevehiclepickup \<Pickup Index/Variable\> \<Vehicle Index/Variable\>**: Sets "/changepickupvehicle".
* **/addchangecountpickup \<Pickup Index/Variable\> \<Count/Variable\>**: Sets "/changepickupcount".
* **/addchangelimitpickup \<Pickup Index/Variable\> \<Limit/Variable\>**: Sets "/changepickuplimit".
* **/addchangeupgradepickup \<Pickup Index/Variable\> \<Upgrade ID/Variable\>**: Sets "/changepickupupgrade".
* **/addchangecashpickup \<Pickup Index/Variable\> \<Cash/Variable\>**
* **/addchangealphapickup \<Pickup Index/Variable\> \<Alpha/Variable\>**: Sets "/changepickupalpha".
* **/addchangecommandpickup \<Pickup Index/Variable\> \<Command/Variable\>**: Sets "/changepickupcommand".
* **/addchangecooldownpickup \<Pickup Index/Variable\> \<Cooldown/Variable\>**: Sets "/changepickupcooldown".
* **/addautotriggerpickup \<Pickup Index/Variable\> \<0-4/Variable\> \<Seconds/Variable\> \<Offset Seconds/Variable\>**: Sets /autotriggerpickup.
* **/addautotriggerpickup2 \<0-4\> \<Seconds\> \<Offset Seconds\> \<Increase Seconds Per Pickup\> \<Increase Offset Per Pickup\> \<Pickup Index List\>**: Same as "/autotriggerpickup" but allows a list of pickups instead of just one pickup. It also has the option to increase seconds and offset seconds between each pickup. (Example: Imagine you have 3 pickups with the IDs 23, 24, and 25. Using "/addautotriggerpickup2 4 1 0 2 0 23 24 25" will make it so pickup 23 will be triggered after 1 second, pickup 24 will be triggered after 1+2 seconds, and pickup 25 will be triggered after 1+2+2 seconds.). You can also add "-1" between pickup indexes to increase the delay till the next pickup by the value of "Increase Seconds Per Pickup". (Example: Imagine you have 3 pickups with the IDs 23, 24, and 25. Using "/addautotriggerpickup2 4 1 0 2 0 23 -1 -1 -1 24 25" will make it so pickup 23 will be triggered after 1 second, pickup 24 will be triggered after 1+2+(3*2) seconds, and pickup 25 will be triggered after 2 seconds (basic increase seconds) from pickup 24 being triggerd. (Total: 11 seconds))

---
### NPC Pickups

* **/addnpchidepickup \<NPC Min Index/Variable\> \<NPC Max Index/Variable/All\> \<0/1/2\>**: Hides (`1`), unhides (`0`) or toggles (`2`) NPCs within the specified index range.
* **/addnpcanimpickup \<NPC Index\> \<Object Index\> \<Moving Time 0-120000 (1000 is 1 s)\> \<Rotation Time\>**: Moves and rotates the NPC to the entered object. The object can be deleted after the pickup is created. (Note: The NPC goes back to it's original position the second time you use the pickup.)
* **/addnpcanimpickup2 \<NPC Index\> \<Object Index\> \<Moving Time 0-120000 (1000 is 1 s)\> \<Rotation Time\>**: Moves and rotates the NPC to the entered object. The object can be deleted after the pickup is created. (Note: The NPC does not go back to it's original position the second time you use the pickup.)
* **/addnpcrespawnpickup \<Min Index/Variable\> \<Max Index/Variable\>**: Respawns all the NPCs in the entered indexes range. (Note: All NPCs must be dead or have "/setnpcrespawntime" set to "0" in order for the pickup to work.)
* **/addnpccheckpointpickup \<Min Index/Variable\> \<Max Index/Variable\> \<Checkpoint Index/Variable\>**: Moves all the NPCs in the entered indexes range to the checkpoint. Make sure "/setnpccheckpointtype" is set to either "1" or "3" for the pickup to work. (Note: If the checkpoint index doesn't exist, the NPC will keep moving forever.)
* **/addnpcmovepickup \<NPC Index\> \<Moving Time 0-120000 (1000 is 1 s)\>**: Moves the NPC to the pickup's position.
* **/addnpcmovepickup2 \<NPC Index\> \<Moving Time 0-120000 (1000 is 1 s)\> \<X/Variable\> \<Y/Variable\> \<Z/Variable\>**: Moves the NPC to the entered X, Y, and Z coordinates.
* **/addnpcmovebypickup \<NPC Index/Variable\> \<Moving Time 0-120000 (1000 is 1 s)/Variable\> \<Forward Dist/Variable\> \<Right Dist/Variable\>**: Moves the NPC by the given forward and right values. (Note: Use negative numbers to change from forward/right to backwards/left.) (Example: "2 0" Moves forward by 2. "-2 0" moves backwards by 2.)
* **/addnpcfollowpickup \<NPC Index/Variable\> \<Moving Time 0-120000 (1000 is 1 s)/Variable\> \<Forward Dist/Variable\> \<Right Dist/Variable\>**: Works like "/addnpcmovebypickup" but moves the NPC in relation to the player. (Buddies in "/addbuddy".)
* **/addnpcteampickup \<Min Index/Variable\> \<Max Index/Variable\> \<Team ID/Variable\>**: Changes the NPC's team without permanently saving it. (Team IDs Range: 0-256. 255 = Attacks everyone. 256 = Doesn't attack.)
* **/addnpckillpickup \<Min Index/Variable\> \<Max Index/Variable\>**: Kills all the NPCs in the entered indexes range. (Note: The player who triggers the pickup gets the kill credits.)
* **/addnpcattackpickup \<Min Index/Variable\> \<Max Index/Variable\>**: Makes all the NPCs in the entered indexes range attack the player who triggers the pickup.
* **/addnpcdamagepickup \<Min Index/Variable\> \<Max Index/Variable\> \<Damage/Variable\>**: Sets the damage for all NPCs within the specified index range.
* **/addnpchealthpickup \<Min Index/Variable\> \<Max Index/Variable\> \<Health/Variable\>**: Sets the health for all NPCs within the specified index range.
* **/addnpcattacktypepickup \<Min Index/Variable\> \<Max Index/Variable\> \<Attack Type/Variable\>**: Sets the attack type for all NPCs within the specified index range.
* **/addnpcattackdistancepickup \<Min Index/Variable\> \<Max Index/Variable\> \<Distance/Variable\>**: Sets the attack distance for all NPCs within the specified index range.
* **/addnpcimmunityhealthpickup \<Min Index/Variable\> \<Max Index/Variable\> \<Health/Variable\>**: Freezes the health of all NPCs within the specified index range at the specified value. Useful for implementing boss battles with different phases.
* **/addnpcbuddypickup \<NPC Index/Variable\>**: Turns the specified NPC into a buddy for the player who triggers the pickup.
* **/addnpcremovebuddypickup \<NPC Index/All/Variable\>**: Removes the specified buddy NPC from the player who triggers the pickup. Use `All` to remove all buddy NPCs.
* **[/addnpcarmypickup](npc-army-pickup)** \<Model/Variable\> \<Health/Variable\> \<Damage/Variable\> \<Attack Type/Variable\> \<Amount/Variable\> \<Pickup Index/Variable\>: Creates an army of NPCs that attack the player who triggers the pickup.
* **[/addnpcarmypickup2](npc-army-pickup)** \<Model/Variable\> \<Health/Variable\> \<Damage/Variable\> \<Attack Type/Variable\> \<Amount/Variable\> \<Pickup Index/Variable\>: Creates an army of NPCs that attack a random player when the pickup is triggered.
* **[/addnpcremovearmypickup](npc-army-pickup)**: Removes all active NPC armies without triggering their associated pickup indexes.
* **/addnpcplayerdamagereductionpickup <0-16>**: Creates a pickup that overwrites a player's damage reduction upgrade when entered. This allows you to control how much damage a player receives from NPCs. Use **/damagereductionlist** for a full list of available values.
* **/addnpcplayerdamagepickup <0-7>**: Creates a pickup that overwrites a player's damage upgrade when entered. This allows you to control how much damage a player deals to NPCs. Use **/damagelist** for a full list of available values.
---
### Trigger Pickups

* **/addtriggerpickup \<Start Index\> \<End Index\>**: Triggers all the pickups between start and end indexes. (Note: Start and end pickups are also included.)
* **/addtriggerpickup2 \<List of Pickup Indexes/Variables\>**: Triggers the entered list of pickups.
* **/addtriggerallpickup \<List of Pickup Indexes/Variables\>**: Triggers the entered list of pickups for everyone in the property.
* **/addforpickup \<Start Value/Variable\> \<End Value/Variable\> \<List of Indexes\>**: Triggers all the pickups in the list repeatedly. Repetition amount is determined by start and end values (Example: if you put 1 and 20, the pickups will be triggered 20 times.). Note that "$server_i$" is a variable that changes for each iteration/repetition. (Example: add an "/addmsgpickup2 Test $server_i$". Assuming the ID for that pickup is 0, add an "/addforpickup 0 1 3" and use it. This will print "Test 1", "Test 2", and "Test 3".)
* **/addrandomtriggerpickup \<List of Indexes/Variables\>**: Randomly triggers one of the specified pickup indexes. Locked pickups are automatically skipped.
* **/addrandomplayertriggerpickup \<List of Indexes/Variables\>**: Randomly selects a player in the property to trigger the specified pickup indexes.
* **/addautotriggerpickup \<Pickup Index/Variable\> \<0-4/Variable\> \<Seconds/Variable\> \<Offset Seconds/Variable\>**: Sets /autotriggerpickup.
* **/addautotriggerpickup2 \<0-4\> \<Seconds\> \<Offset Seconds\> \<Increase Seconds Per Pickup\> \<Increase Offset Per Pickup\> \<Pickup Index List\>**: Same as "/autotriggerpickup" but allows a list of pickups instead of just one pickup. It also has the option to increase seconds and offset seconds between each pickup. (Example: Imagine you have 3 pickups with the IDs 23, 24, and 25. Using "/addautotriggerpickup2 4 1 0 2 0 23 24 25" will make it so pickup 23 will be triggered after 1 second, pickup 24 will be triggered after 1+2 seconds, and pickup 25 will be triggered after 1+2+2 seconds.). You can also add "-1" between pickup indexes to increase the delay till the next pickup by the value of "Increase Seconds Per Pickup". (Example: Imagine you have 3 pickups with the IDs 23, 24, and 25. Using "/addautotriggerpickup2 4 1 0 2 0 23 -1 -1 -1 24 25" will make it so pickup 23 will be triggered after 1 second, pickup 24 will be triggered after 1+2+(3*2) seconds, and pickup 25 will be triggered after 2 seconds (basic increase seconds) from pickup 24 being triggerd. (Total: 11 seconds))
* **/autotriggerlist**: Displays a list of all autotriggerpickups in the property and their types.

---	
### Vehicle Pickups

* **/addvehhidepickup \<Vehicle Min Index/Variable\> \<Vehicle Max Index/Variable/All\> \<0/1/2\>**: Hides (`1`), unhides (`0`) or toggles (`2`) vehicles within the specified index range.
* **/addfixpickup**: Fixes the vehicle instantly.
* **/addvehmovepickup \<Vehicle Index\> \<Teleport Location\>**: Moves the vehicle to the entered location. The vehicle will face the same angle you were facing while using the pickup.
* **/addvehmovepickup2 \<Vehicle Index/Variable\> \<X/Variable\> \<Y/Variable\> \<Z/Variable\> \<Angle/Variable\>**: Moves the vehicle to the entered X, Y, Z, and angle coordinates.
* **/addvehspawnpickup \<Vehicle Index\> \<Teleport Location\>**: Moves the vehicle to the entered location along with temporarily setting that location as the vehicle's current spawn position. The vehicle goes back to its original spawn position when you leave the property.
* **/addvehspawnpickup2 \<Vehicle Index/Variable\> \<X/Variable\> \<Y/Variable\> \<Z/Variable\> \<Angle/Variable\>**: Same as "/addvehspawnpickup" but allows you to enter X, Y, Z, and angle coordinates.
* **/addvehrespawnpickup \<Vehicle Index/Variable\>**: Respawns the vehicle to its spawn location with full health.
* **/addvehhppickup \<Vehicle Index/Variable\> \<HP/Variable\>**: Sets the vehicle's health to the entered amount of HP.
* **/addvehimmunitypickup \<Vehicle Index/Variable\> \<Immunity/Variable\>**: Sets the vehicle's immunity to the entered value. (Immunity reference: https://github.com/VKAngelOfDeath/VK-Property-System/wiki/Immunity-ID)
* **/addvehlockpickup \<Vehicle Index/Variable\>**: Locks the vehicle so players can't enter it.
* **/addvehunlockpickup \<Vehicle Index/Variable\>**: Unlocks the vehicle so players can enter it.
* **/addvehenterpickup \<Vehicle Index/Variable\>**: Puts the player inside the vehicle as a driver. Doesn't work if the vehicle is locked.
* **/addvehejectpickup**: Kicks players out of a vehicle.
* **/addvehflippickup**: Flips the vehicle the player is driving.
* **/addvehflattyrepickup**: Turns the vehicle's tyres into flat tyres as if they were shot by a player. This does not affect the vehicle's health points.
* **/addvehboosterpickup \<1-100\>**: Cars and players will jump into the air when using this pickup. Adjust the value to change the jumping height (Note: It can be different from a vehicle to another). This command is the same as /addboosterpickup.
* **/addvehboosterpickup2 \<1-100\>**: Cars/players will be boosted forward. Note: Players need to be in the air in order to be boosted forward by due to limits with VC-MP. This command is the same as /addboosterpickup2.
* **/addvehboosterpickup3 <1-50/Variable>**: Creates a pickup that applies a relative speed boost to the vehicle the player is currently sitting in. This works the same way as the unlockable **/speedboost** command. Supports both fixed values and variables. Note: This pickup has no effect if the player enters it on foot. Note: This is the same command as /addboosterpickup3
---
### Label Pickups

* **/addlabelpickup \<Label ID / Variable\> \<1-2\> \<Text / Variable\>**: Updates a 3D label. 1 = Updates it like "/editlabel". 2 = Updates the text in a lag free manner, but might cause allignment issues.
* **/addlabelalphapickup \<Label ID / Variable\> \<Alpha / Variable\>**: Changes the visibility of the 3D label.
* **/addlabelcolorpickup \<Label ID / Variable\> \<Hex Color / Variable\>**: Changes the 3D label's color. Note that the color will not change if you entered an invalid hex value.
* **/addlabelpospickup \<Label ID / Variable\> \<X / Variable\> \<Y / Variable\> \<Z / Variable\>**: Moves the label to the entered X, Y, and Z coordinates.
* **/addlabelpospickup2 \<Label ID / Variable\> \<X change / Variable\> \<Y change / Variable\> \<Z change / Variable\>**: Moves the label by the entered X, Y, and Z values.
* **/addlabelrotationpickup \<Label ID / Variable\> \<X / Variable\> \<Y / Variable\> \<Z / Variable\>**: Changes the label's rotation to the entered X, Y, and Z values.
* **/addlabelrotationpickup2 \<Label ID / Variable\> \<X change / Variable\> \<Y change / Variable\> \<Z change / Variable\>**: Rotates the label by the entered X, Y, and Z values.

---
### Variable Pickups

* **/addvarpickup \<Variable Name\> \<$Variable$/Value/Text\>**: Creates a custom variable in your property. Variables are like assigning a value to a name. Variable names must start with either "var_" or "var_saved". "var_saved" will make it so the variable is saved after you leave the property. (Example 1: "/addvarpickup var_test 3". Followed by: "/addmsgpickup $var_test$".) (Example 2: "/addvariablepickup var_test $player_name$ sucks, Angel rules". Followed by: "/addmsgpickup $var_test$")
* **/addplayervarpickup \<Variable Name\> \<$Variable$/Value/Text\>**: Creates a variable that is unique for each player. Meaning that VK.Angel.OfDeath's "var_test" can be different from VK.Andriusas91's "var_test".
* **/addchangevarpickup \<Variable Name\> \<$Variable$/Number Change\>**: Increases/Decreases the variable's value by the number you entered. This works for numeric values only. If "Variable Name" doesn't exist, the pickup will create that variable with the value you entered. Along with increasing that value whenever you use the pickup.
* **/addchangeplayervarpickup \<Variable Name\> \<$Variable$/Number Change\>**: Increases/Decreases the player's variable's value by the number you entered.  If "Variable Name" doesn't exist, the pickup will create that variable with the value you entered. Along with increasing/decreasing that value whenever you use the pickup. (Note: Player variable pickups values can not be accessed in /autotriggerpickup 1 and 3 or /addconvpickup.)

---
# NPC Commands
---
## General NPC Commands

* **/npchelp**: Displays help information for property NPCs.
* **/npcinfo \<NPC Index\>**: Displays information about the specified NPC.
* **/addpropnpc \<Model ID\> \<Team ID\> \<Name\>**: Creates a property npc. Model IDs: 1-57, Team IDs: 0-256. 255 = Attacks everyone. 256 = Doesn't attack.
* **/copynpc \<NPC Index\>**: Copies an existing NPC. 
* **/nlist \< 1-57 / all\>**: Displays the list for the entered NPC model index. "all" = Displays the info for all NPCs.
* **/gotonpc \<NPC Index\>**: Teleports the player to the property NPC.
* **/npcdistance \<NPC Index\>**: Displays the distance between the player and the NPC.
* **/addnpccheckpoint \<NPC Index\> \<Stop Time\>**: Creates a checkpoint to the NPC at your current location. Basically, the NPC will walk to your current location. "\<Stop Time\>" defines how long the NPC will stay at that checkpoint before moving to the next one. 0 = The NPC will move to the next checkpoint immediately. (Stop Time Range: 1-120 seconds.)
* **/removenpccheckpoint \<NPC Index\>**: Removes the NPC's latest checkpoint.
* **/removepropnpc \<NPC Index\>**: Removes the NPC.
* **/removeallpropnpc**: Removes all of the property's NPCs.
* **/npcattacklist**: Displays a list of attack types which an NPC can have.
* **/npcsettings**: Displays a list of commands that are used to adjust/modify NPCs.
* **/npcpickups**: Displays a list of pickup commands that are used to adjust/modify NPCs.

---
## NPC Setting Commands

* **/setnpcteam \<NPC Index\> \<Team ID\>**: Sets the NPC's team. (Team IDs Range: 0-256. 255 = Attacks everyone. 256 = Doesn't attack.)
* **/setnpcmodel \<NPC Index\> \<Model ID\>**: Sets the NPC's model. (Model IDs Range: 1-57)
* **/setnpcpos \<NPC Index\>**: The NPC's spawn position will be changed to your current position and direction. (Note: Remember to use "/saveprop" for this to work.)
* **/setnpcname \<NPC Index\> \<Name\>**: Sets the NPC's name.
* **/setnpcrespawntime \<NPC Index\> \<Time\>**: Sets the amount of seconds needed for the NPC to respawn automatically. 0 = the NPC will not respawn automatically.
* **/setnpchealth \<NPC Index\> \<Health\>**: Sets the NPC's health. Usual health is around 100. 0 = Gives the NPC its default health back.
* **/setnpcdamage \<NPC Index\> \<Damage\>**: Sets the NPC's damage. Usual damage for weak NPCs is around 2. 0 = Gives the NPC its default damage back.
* **/setnpccash \<NPC Index\> \<Cash\>**: Sets the amount of cash which the player receives after killing the NPC. 0 = The NPC drops the default "/setpropcashreward".
* **/setnpccash2 \<NPC Index\> \<Cash\>**: Sets the amount of cash which all players inside the propery will receive after anyone kills the NPC. 0 = The NPC drops the default "/setpropcashreward".
* **/setnpcupgrade \<NPC Index\> \<Upgrade\>**: Sets an upgrade that the NPC can drop. 0 = No upgrade. (default)
* **/setnpcdetectdistance \<NPC Index\> \<Distance\>**: Sets the maximum distance which the NPC can detect a player (and possibly attack him) in. 0 = Default distance.
* **/setnpcattackdistance \<NPC Index\> \<Distance\>**: Sets the maximum distance which the NPC can attack player from. 0 = Default distance.
* **/setnpcrundistance \<NPC Index\> \<Distance\>**: Sets the maximum distance which the NPC can walk away from its spawning location before returning. 0 = Default distance.
* **/setnpcmaxzview \<NPC Index\> \<Z Offset\>**: Specifies how far up (in Z coordinates) the NPC can detect players. (How far up the NPC can look.) 0 = Default value. (Another explanation: If the NPC's Z coordinate is 10, and you put 7 into the command, the NPC can detect players that have a maximum z coordinate of "10+7".)
* **/setnpcminzview \<NPC Index\> \<Z Offset\>**: Specifies how far down (in Z coordinages) the NPC can detect players. (How far down the NPC can look.) 0 = Default value. (Another explanation: If the NPC's Z coordinate is 10, and you put 7 into the command, the NPC can detect players that have a minimum z coordinate of "10-7".)
* **/setnpcdeathmessage \<NPC Index\> \<1/0\>**: Enables/Disables death messages for the NPC. 1 = Enabled. 0 = Disabled (default).
* **/setnpccantmove \<NPC Index\> \<1/0\>**: Enables/Disables the NPC's ability to move. 1 = Disabled (NPC can't move.). 0 = Enabled (NPC can move. (Default)).
* **/setnpcfullvision \<NPC Index\> \<1/0\>**: Enables/Disables the NPC's ability to have a 360 degrees view angle. This allows the NPC to detect players behind him or anywhere around him. 1 = Enabled. 0 = Disabled (Default. Which is 114 degrees.)
* **/setnpcattacksetting \<NPC Index\> \<1/0\>**: Enables/Disables the NPC's ability to attack players. 1 = Enabled (NPC only attacks if a player attacks them first. NPCs call other NPCs near them that have the same setting enabled to attack the player as well.). 0 = NPC doesn't attack players until it can see them (Default).
* **/setnpcattacktype \<NPC Index\> \<0-26\>**: Sets the NPC's attack type.
* **/setnpccheckpointtype \<NPC Index\> \<0-3\>**: Sets NPC's checkpoints walking style. 0 = Normal walking style. 1 = Normal walking style, But the NPC can only move by "/addnpccheckpointpickup". 2 = Improved walking style. 3 = Improved walkstyle, But the NPC can only move by "/addnpccheckpointpickup".
* **/setnpcspeed \<NPC Index\> \<Speed\>**: Sets the NPC's walking speed. 0 = Default speed. (Average speed: 15-17)
* **/setnpctype \<NPC Index\> \<Type\>**: Sets the NPC's interaction type. 0 = Normal. 1 = Player dies on bump (touching the npc). 2 = NPC dies on bump. 3 = Player dies on shot (shooting the NPC). 4 = NPC dies on shot. 5 = Player dies on NPC's death. (Note: This command cancels " /setnpcpickup" and "/setnpccash2".)
* **/setnpcpickup \<NPC Index\> \<Type\> \<Pickup Index\>**: Assigns a pickup to the NPC which the NPC triggers on player interaction. Types: 0 = Nothing (Doesn't trigger the pickup. (Default)). 1 = NPC bump. 2 = NPC Shot. 3 = Bump or shot. 4 = The setting used in "/lumberjack". 5 = NPC Detects a player. 6 = NPC's death. (Note: This command cancels " /setnpcpickup" and "/setnpccash2".)

---
# Message Commands

* **/convguide**: Displays a guide of how to use the conversations system.
* **/addconv**: Creates a conversation that can be edited later on.
* **/removeconv \<Conversation Index\>**: Removes the conversation.
* **/editconvo \<Conversation Index\>**: Displays a GUI that allows you to easily edit a conversation.
* **/convinfo \<Conversation Index\>**: Displays all the dialouges and timers in the conversation.
* **/addconvpickup \<Conversation Index\>**: Creates a pickup that plays the conversation.
* **/setconvdialogue \<Conversation Index\> \<Dialogue Number\> \<Dialogue\>**: Changes the message/dialgoue in the conversation based on the dialgoue's number (can be seen using /convinfo). Enter "_RESET" to leave the dialogue blank. (Note: When combined with "/setconvtime", this is the non-GUI version of "/editconvo".)
* **/setconvtime \<Conversation Index\> \<Dialogue Number\> \<Time\>**: Changes the dialogue's timer in the conversation based on the dialgoue's number (can be seen using /convinfo). (Note: When combined with "/setconvdialogue", this is the non-GUI version of "/editconvo".)
* **/setconvpickup \<Conversation Index\> \<Pickup Index\>**: Triggers the pickup after the conversation is finished. Can only trigger pickups that are not player-dependent. -1 = Resets the command (doesn't trigger any pickups.). (Note: Use "/addautotriggerpickup" as a conversation pickup if you want it to trigger an "/addtriggerpickup".)
* **/messagepickups**: Displays a list of all pickups that are used to create messages/prints.

---
# Label Commands

* **/labelhelp**: Displays help information for property labels.
* **/labelinfo \<Label Index\>**: Displays information about the specified label.
* **/addlabel**: Creates a 3D label in your property. Opens a GUI where you can type the needed info for the label in order to create it. Which are text, text color, and label alpha.
* **/editlabel \<Label ID\>**: Allows you to edit everything about the entered 3D label.
* **/findlabels \<Distance\>**: Displays a list of all the labels within your entered distance.
* **/removelabel \<Label ID\>**: Removes/Deletes the label.
* **/changelabelpos \<Label ID\> \<X\> \<Y\> \<Z\>**: Moves the label to the entered X, Y, and Z coordinates.
* **/changelabelpos2 \<Label ID\> \<X Change\> \<Y Change\> \<Z Change\>**: Moves the label by the entered X, Y, and Z values.
* **/changelabelrotation \<Label ID\> \<X\> \<Y\> \<Z\>**: Changes the label's rotation to the entered X, Y, and Z values.
* **/changelabelrotation2 \<Label ID\> \<X Change\> \<Y Change\> \<Z Change\>**: Rotates the label by the entered X, Y, and Z values.
* **/labelpickups**: Displays a list of pickups that can be used to change labels settings.

---
# Upgrade Commands

* **/propupgradehelp**: Displays a simple guide of how to use the upgrades system.
* **/setpropstats \<Property ID\> \<On/Off\>**: Enables/Disables the property stats system. This feature is off by default.
* **/setpropstatssave \<Property ID\> \<On/Off\>**: Saves all property stats/cash/upgrades for players when they exit/rejoin the property.
* **/addupgrade \<Upgrade ID\> \<Upgrade Name\> \<Description (Optional)\>**: Creates an upgrade in your property which you can use for multiple purposes. Upgrade ID Range: 1-10000. Give it any name you want. Descriptions are optional and are usually used to remind you of what the upgrade does or why you created it.
* **/removeupgrade \<Upgrade ID\>**: Removes/Deletes the upgrade from the property.
* **/addplayerupgrade \<Player\> \<Upgrade ID\>**: Gives the upgrade to the player.
* **/removeplayerupgrade \<Player\> \<Upgrade ID\>**: Removes the upgrade from the player.
* **/mypropupgrades (propupgrades)**: Displays a list of the upgrades which the player/user has in the property.
* **/allpropupgrades**: Displays a list of all property upgrades.
* **/changepickupupgrade \<Pickup Index\> \<Upgrade ID\>**: Makes it so only players with the entered upgrade can access the pickup. (Note: Upgrades as in the ones set by /addupgrade). 0 = No upgrade required.
* **/setnpcupgrade \<NPC Index\> \<Upgrade ID\>**: Defines an upgrade that the NPC can drop. Upgrade = 0 makes it so the NPC doesn't drop any upgrades.
* **/setpropvehupgrade \<Property ID\> \<Vehicle Index\> \<Upgrade ID\>**: Makes it so players can't enter the vehicle nor bring it via /getpropcar without having a specific property upgrade.
* **/upgradepickups (statspickups)**: Displays a list of all pickups that can be used to work with the upgrades system.

---

# Variable Commands
* **/variablehelp**: Displays help information for property variables.
* **/editvar \<Variable Name\> \<$Variable$/Value/Text\>**: Creates, updates or removes a property variable. Variables must start with `var_` or `var_saved`.
* **/removevar \<Variable Name\>**: Removes the specified property variable.
* **/editplayervar \<Player\> \<Variable Name\> \<$Variable$/Value/Text\>**: Creates, updates or removes a player variable. Variable names must start with `var_` or `var_saved` and contain `_plrvar`.
* **/removeplayervar \<Player\> \<Variable Name\>**: Removes the specified player variable.
* **/debugmode <0-2>**: Displays debug messages to help you debug "/variablecmds" and "/changepickupcondition". 0 = OFF, 1 = ON, 2 = ON & stops all autotriggers temporarily so it's easier to read the debug message.
* **/varlist**: Displays a list of all default server variables which you can use in messages, conditions, etc.
* **/servervarlist**: Displays a list off all default server variables except player variables. (Includes: Vehicles, Objects, Pickups, etc.)
* **/playervarlist**: Displays a list off all default player server variables.
* **/mypropvariables**: Displays a list of all custom property variables created by "/addvarpickup".
* **/mypropplayervariables \<Player\>**: Displays a list of all custom property player variables which the player has.
* **/mypropconditions**: Displays a list of all pickups which have conditions applied on them. The list contains both the index and the condition.
* **/changepickupcondition \<Pickup Index\> \<Variable Name 1\> \<Condition\> \<Variable Name 2\> \<AND/OR (Optional)\> \<Variable Name 3 (optional)\> \<Condition (Optional)\> \<Variable Name 4 (optional)\>... (as many times as you need)**: Sets a condition for which the pickup cannot be used without the condition being met. "/conditionslist" shows all the valid/possible conditions. Variables are either server assigned variables such as "player_Health" or a custom property variable like "var_required_health".
* **/copypickupcondition \<Pickup Index\> \<Copy Pickup Index\>**: Copies the pickup conditions from "\<Copy Pickup Index\>" to "\<Pickup Index\>".
* **/andorlist**: Displays a guide of how to use AND/OR in "/changepickupcondition".
* **/conditionlist**: Displays a list of all conditions that can be used in "/changepickupcondition". (==, !=, >, etc.)
* **/variablepickups**: Displays a list of all variable-related pickups.

