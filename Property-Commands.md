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
    + [Pickup Pickups](#pickup-pickups)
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

* **/myprops \<Property ID\>**: Displays your owned and shared properties. 
* **/propertylist**: Displays a list of interesting properties. 
* **/propinfo \<Property ID\>**: Displays information like name, ID, price, owner, shared owners of a property.
* **/proploc \<Property ID\>**: Used to enter a property with the specified ID. 
* **/dm**: Displays a list of common & simple DM properties created by the community
* **/map**: Displays a list of a small fraction of the maps created by the community. 
* **/leave**: Used to leave your current property.
* **/buyprop \<Property ID\>**: Used to buy a property.
* **/buycustomprop \<Name\>**: Used to buy a custom property.
* **/sellprop**: Used to sell a property.
* **/propedit**: Used to enable or disable editing in a property
* **/saveprop \<Property ID\>**: Used to save the current /settings and shared owners of the property.
* **/lockprop \<Property ID\>**: Used to lock the property for everyone.
* **/lockprop2 \<Property ID\> \<Level\>**: Used to lock the property only for a specific level and lower. 
* **/unlockprop \<Property ID\>**: Used to unlock the property for everyone. 
* **/shareprop \<Property ID\> \<Player Name\> \<Level\>**: Used to add a player into the shared owner list. Level 1 to 2: Minor access to certain commands. Level 3 is an editor with access to /propedit. Level 4 is an owner who can add other editors.
* **/changepropsettings \<Property ID\> \<Player Name\> \<Level\>**: Used to change the level of a player who has already been added into /addpropmember.
* **/delshareprop \<Property ID\> \<Player Name\>**: Remove a player from your shared owner list.
* **/propkick \<Property ID\> \<Player Name\>**: Kicks a player a property.
* **/propkickall \<Property ID\> \<1-3\>**: Kicks all players from a property. 1 = Kick everyone. 2 = Kick everyone except yourself. 3 = Kick all non members. 
* **/propban \<Property ID\> \<Player Name\>**: Bans a user from entering the property until the next server restart.
* **/propunban \<Property ID\> \<Player Name\>**: Unbans a user from the property.
* **/propbans \<Property ID\>**: Displays a list of the players banned from a property.
* **/propdoor \<Property ID\> \<Door ID\>**: Locks/Unlocks the doors of properties in world 1. 
* **/mapicons**: Displays an image showing the map icons and their ID.
* **/teamcolors**: Displays an image showing the team colors and their ID.
* **/teamids**: Displays an image showing the team ID.
* **/propertyhelp**: Contains some more info & help regarding the property commands (OUTDATED)

---
# Property Setting Commands 

* **/mypropsettings**: Displays a list of most of the property settings defined in the property.
* **/setproploc \<Property ID\>**: Sets /proploc & spawn location of your property.
* **/setpropname \<Property ID\> \<Name\>**: Sets the name of your property. 
* **/setpropstats \<Property ID\> \<On/Off\>**: Enables/Disables upgrades & player property stats (kills, deaths)
* **/setpropstatssave \<Property ID\> \<On/Off\>**: Enables/Disables database saves of upgrades & variables with name: var_saved.
* **/setpropcashreward \<Property ID\> \<Cash\>**: Sets the amount of cash gained per NPC or player kill. 
* **/setpropweps \<Property ID\> \<Weapon List/Off\>**: Sets a list of weapons everyone in the property spawns with. It also blocks /wep. Default off. 
* **/setproptele \<Property ID\> \<0-4\>**: Sets the level required for /goto and /gotoloc. Default 0. 
* **/setpropcarscmd \<Property ID\> \<0-4\>**: Sets the level required for /getcar and /getpropcar. 
* **/setpropteam \<Property ID\> \<On/Off/Team ID\>**: Enables/Disables teams or defines a common team ID for players.
* **/setpropattack \<Property ID\> \<On/Off\>***: Enables/Disables players from attacking each other.
* **/setpropfpv \<Property ID\> \<On/Off\>**: Enables/Disables players from entering fpv (first person view). 
* **/setpropdriveby \<Property ID\> \<On/Off\>**: Enables/Disables driveby from cars. 
* **/setpropheal \<Property ID\> \<On/Off\>**: Enables/Disables the usage of the /heal command.
* **/setpropskin \<Property ID\> \<Skin ID/Off>**: Sets a common skin ID for players or allows them to use any skins. 
* **/setpropradar \<Property ID\> \<On/Off/Normal\>**: Enables/Disables players from showing up on the map or if put to normal allows players to use /radaroff and /radaron themselves. 
* **/setpropdistance \<Property ID\> \<On/Off\>**: Enables/Disables the usage of the /distance command used to get the distance between you and other players.
* **/setpropbuddy**: Enables/Disables players from using NPC buddies/bodyguards. 
* **/setprophp \<Property ID\> \<Health\>**: Sets the starting health of all players in the range of 2 to 255.
* **/setpropmaxplayers \<Property ID\> \<Max Players\>**: Sets the max amount of players allowed in the property.
* **/setproparmour \<Property ID\> \<Armour\>**: Sets the starting armour of all players in the range of 0 to 255.
* **/setpropimmunity \<Property ID\> \<Immunity\>**: Sets the default immunity to damage setting for all players. See [Immunity ID](Immunity-ID).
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

* **/buypropveh /buypropveh \<Property ID\> \<Model ID\> \<Color 1\> \<Color 2\>**: Let's you create a vehicle of any model/color and place it in your property. Each vehicle slot costs money. 
* **/gotovehicle**
* **/getpropcar**
* **/sharepropcar**
* **/propvehkick**
* **/lockpropcar**
* **/unlockpropcar**
* **/flippropcar**
* **/propvehlight**
* **/propvehalarm**
* **/vehsettings**
* **/vehpickups**

---

## Vehicle Setting Commands

* **/setpropvehpos**
* **/setpropvehmodel**
* **/setpropvehcolor**
* **/setpropvehimmunity**
* **/setpropvehghost**
* **/setpropvehupgrade**
* **/setpropvehhandling**

---
# Player Commands

* **/propplayers**
* **/givepropattack**
* **/setpropfreeze**
* **/setpropfreezeall**
* **/setpropunfreeze**
* **/setpropunfreezeall**
* **/resetpropstats**
* **/givepropupgrade (addplayerupgrade)**
* **/setupgradeall**
* **/setrandomupgradeall (divideupgrades)**
* **/removeupgradeall**
* **/removeplayerupgrade**
* **/setpropcash**
* **/givepropcash**
* **/setpropcashall**
* **/givepropcashall**
* **/playerpickups**

---
# Object Commands

---

## General Object Commands

* **/findobjects**
* **/infmodelsearch**
* **/opm (object print mode)**
* **/osm (object select mode)**
* **/propedit**
* **/addobject**
* **/addobject2**
* **/objectselect**
* **/gotoobject**
* **/editingkeys**
* **/deleteallpropobjects**
* **/objectsettings**
* **/objectpickups**

---

## Object Setting Commands

* **/sense**
* **/arrows**
* **/wasd**
* **/setobjecttype**
* **/setobjectpickup**
* **/changeobjectalpha**
* **/changeobjectpos**
* **/changeobjectpos2-3**
* **/changeobjectrotation**
* **/changeobjectrotation2-3**

---

# Pickup Commands
---

## Pickup Command List

* **/genpickupcmds**
* **/pickupsettings**
* **/messagepickups**
* **/objectpickups**
* **/playerpickups**
* **/statspickups (upgradepickups)**
* **/proppickups**
* **/pickups**
* **/npcpickups**
* **/vehiclepickups**
* **/triggerpickups**
* **/labelpickups**
* **/variablepickups**
* **/addpickupcmds**
---
## General Pickup Commands

* **/findpickups**
* **/removepickup**
* **/editpickup**
* **/gotopickup**
* **/copypickup**
* **/removeallpickup**
* **/lockpickup**
* **/unlockpickup**
* **/lockpickuprange**
* **/unlockpickuprange**
* **/usepickup**
* **/autotriggerpickup**
* **/autotriggerlist**
* **/gotoc**

---
## Pickup Setting commands
* **changepickupalpha**
* **/changepickupmodel**
* **/changepickuppos**
* **/changepickuppos2-3**
* **/changepickuplevel**
* **/changepickupfake**
* **/changepickupcooldown**
* **/changepickupvariable**
* **/resetpickupcondition**
* **/changepickupdelay**
* **/changepickupcount**
* **/changepickupcash**
* **/changepickupupgrade**
* **/changepickuplimit**
* **/changepickupcommand**
* **/mypropcommands**
* **/changepickupkey**
* **/mypropkeys**
* **/changepickupvehicle**
* **/changepickupstate**

---

## Create Pickup Commands
---
### Message Pickups
* **/addmsgpickup**
* **/addmsgpickup2**
* **/addmsgallpickup**
* **/addmsgallpickup2**
* **/addannpickup**
* **/addpmannpickup**
* **/addconvpickup**
* **/addchatpickup**
* **/addchatdistancepickup**
* **/adddeathmessagepickup**
* **/addpmpickup**

---

### Object Pickups
* **/addobjectanimpickup**
* **/addobjectanimpickup2**
* **/addobjectmove3pickup**
* **/addobjectmovebypickup**
* **/addobjectmovebypickup2**
* **/addobjectrotationbypickup**
* **/addobjectrotationbypickup2**
* **/addobjectrotationpickup2**
* **/addobjectrotationpickup**
* **/addobjectmovepickup**
* **/addobjectmove2pickup**

---

### Player Pickups
* **/addcheckpointpickup**
* **/addskinpickup**
* **/addtelepickup**
* **/addtelepickup2**
* **/addtelebypickup**
* **/addanglepickup**
* **/addanglepickup2**
* **/addspectatepickup**
* **/addspectatepickup2**
* **/addexitspectatepickup**
* **/addweppickup**
* **/addweppickup2**
* **/addhppickup**
* **/addhppickup2**
* **/addarmourpickup**
* **/addarmourpickup2**
* **/adddisarmpickup**
* **/addattackpickup**
* **/addimmunitypickup**
* **/addkillpickup**
* **/addspawnpickup**
* **/addteamspawnpickup**
* **/addcamerapickup**
* **/addcamerapickup2-4**
* **/addresetcamerapickup**
* **/addkickpickup**
* **/addkickallpickup**
* **/addboosterpickup**
* **/addboosterpickup2**
* **/addsoundpickup**
* **/addsoundpickup2**
* **/addanimationpickup**
* **/adddrunkpickup**
* **/addsoberpickup**
* **/addfreezepickup**
* **/addunfreezepickup**
* **/addfreezeallpickup**
* **/addunfreezeallpickup**
* **/addpasswordpickup**
* **/pickuppass**

---

### Stats and Upgrade Pickups
* **/addclearstatspickup**
* **/addclearcashpickup**
* **/addclearupgradespickup**
* **/addremoveupgradepickup**
* **/addremoveupgradepickup2**
* **/addupgradepickup**
* **/addupgradepickup2**
* **/addswitchupgradepickup**
* **/addcashpickup**
* **/addcashallpickup**
* **/adddivideupgradepickup**

---

### Property Pickups
* **/addfirepickup**
* **/addbombpickup**
* **/addbompickup2**
* **/addcountdownpickup**
* **/addmarkerpickup**
* **/addplayermarkerpickup**
* **/addremovemarkerpickup**
* **/addremoveplayermarkerpickup**
* **/addlockproppickup**
* **/addunlockproppickup**
---

### Pickup Pickups
* **/addmovepickup**
* **/addmovepickup2**
* **/addmovebypickup**
* **/addlockpickup**
* **/addunlockpickup**
* **/addlockpickuprange**
* **/addunlockpickuprange**
* **/addchangedelaypickup**
* **/addchangelevelpickup**
* **/addchangemodelpickup**
* **/addchangekeypickup**
* **/addchangestatepickup**
* **/addchangevehiclepickup**
* **/addchangecountpickup**
* **/addchangelimitpickup**
* **/addchangeupgradepickup**
* **/addchangecashpickup**
* **/addchangealphapickup**
* **/addchangecommandpickup**
* **/addchangecooldownpickup**

---
### NPC Pickups
* **/addnpcanimpickup**
* **/addnpcanimpickup2**
* **/addnpcrespawnpickup**
* **/addnpccheckpointpickup**
* **/addnpcmovepickup**
* **/addnpcmovepickup2**
* **/addnpcmovebypickup**
* **/addnpcfollowpickup**
* **/addnpcteampickup**
* **/addnpcnamepickup**
* **/addnpckillpickup**
* **/addnpcattackpickup**
* **[/addnpcarmypickup](#npc-army-pickup)**
* **[/addnpcarmypickup2](#npc-army-pickup)**
* **[/addnpcremovearmypickup](#npc-army-pickup)**

---
### Trigger Pickups
* **/addtriggerpickup**
* **/addtriggerpickup2**
* **/addtriggerallpickup**
* **/addforpickup**
* **/addautotriggerpickup**
* **/autotriggerlist**
* **/addautotriggerpickup2**
---	

### Vehicle Pickups
* **/addfixpickup**
* **/addvehmovepickup**
* **/addvehmovepickup2**
* **/addvehspawnpickup**
* **/addvehspawnpickup2**
* **/addvehhppickup**
* **/addvehimmunitypickup**
* **/addvehlockpickup**
* **/addvehunlockpickup**
* **/addvehenterpickup**
* **/addvehejectpickup**
* **/addvehflippickup**
* **/addvehflattyrepickup**

---
### Label Pickups
* **/addlabelpickup**
* **/addlabelalphapickup**
---
### Variable Pickups
* **/addvarpickup**
* **/addplayervarpickup**
* **/addchangevarpickup**
* **/addchangeplayervarpickup**
* **/labelpickups**
* **/addobjectmovepickup3**
* **/addobjectrotationbypickup2**
* **/addobjectrotationpickup2**
* **/addobjectmovebypickup2**
* **/addtelepickup2**
* **/addanglepickup2**
* **/addtelebypickup**
* **/addnpcmovepickup2**
* **/addnpcmovebypickup**
* **/addmovepickup2**
* **/addmovebypickup**
* **/addhppickup**
* **/addhppickup2**
* **/addweppickup**
* **/addweppickup2**
* **/addremoveweppickup**
* **/addspectatepickup2**
* **/addcamerapickup4**
* **/vehiclepickups**
* **/triggerpickups**
---
# NPC Commands
---
## General NPC Commands

* **/addpropnpc**
* **/gotonpc**
* **/npcdistance**
* **/addnpccheckpoint**
* **/removenpccheckpoint**
* **/removepropnpc**
* **/removeallpropnpc**
* **/npcsettings**
* **/npcpickups**


---

## NPC Setting Commands

* **/setnpcteam**
* **/setnpcmodel**
* **/setnpcpos**
* **/setnpcname**
* **/setnpcrespawntime**
* **/setnpchealth**
* **/setnpcdamage**
* **/setnpccash**
* **/setnpcupgrade**
* **/setnpcdetectdistance**
* **/setnpcattackdistance**
* **/setnpcrundistance**
* **/setnpcmaxzview**
* **/setnpcminzview**
* **/setnpcdeathmessage**
* **/setnpccantmove**
* **/setnpcfullvision**
* **/setnpcattacksetting**
* **/setnpcattacktype**
* **/setnpccheckpointtype**
* **/setnpcspeed**
* **/setnpctype**
* **/setnpcpickup**

---
# Message Commands

* **/convguide**
* **/addconv**
* **/removeconv**
* **/convinfo**
* **/setconvdialogue**
* **/setconvtime**
* **/setconvpickup**
* **/messagepickups**


---
# Label Commands

* **/addlabel**
* **/editlabel**
* **/findlabel**
* **/removelabel**
* **/labelpickups**

---
# Upgrade Commands

* **/myupgrades**
* **/propupgradehelp**
* **/setpropstats**
* **/setpropstatssave**
* **/allpropupgrades**
* **/propupgrades**
* **/addupgrade**
* **/removeupgrade**
* **/changepickupupgrade**
* **/setnpcupgrade**
* **/setpropvehupgrade**
* **/upgradepickups**
* **/statspickups**

---

# Variable Commands

* **/debugmode**
* **/varlist**
* **/servervarlist**
* **/playervarlist**
* **/mypropvariables**
* **/mypropplayervariables**
* **/mypropconditions**
* **/changepickupcondition**
* **/andorlist**
* **/conditionlist**
* **/variablepickups**

