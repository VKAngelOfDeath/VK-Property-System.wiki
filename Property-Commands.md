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
* **/setproploc \<Property ID\>**: Changes the location your /proploc as well as the default spawn position. 
* **/setpropname \<Property ID\> \<Name\>**: Changes the name of your property. 
* **/setpropstats \<Property ID\> \<On/Off\>**: Enables/Disables upgrades & player property stats (kills, deaths)
* **/setpropstatssave \<Property ID\> \<On/Off\>**: Enables/Disables database saves of upgrades & variables with name: var_saved.
* **/setpropcashreward \<Property ID\> \<Cash\>**: Defines the amount of cash gained per NPC or player kill. 
* **/setpropweps \<Property ID\> \<Weapon List/Off\>**: Defines a list of weapons everyone in the property spawns with and also blocks /wep. Default off. 
* **/setproptele \<Property ID\> \<0-4\>**: Defines which level a player needs to be to use /goto and /gotoloc. Default 0. 
* **/setpropcarscmd \<Property ID\> \<0-4\>**: Defines which level a player needs to be to use /getcar and /getpropcar. 
* **/setpropteam \<Property ID\> \<On/Off/Team ID\>**: Defines if teams are on or off in general. It can also be used to make everyone the same team. 
* **/setpropattack**
* **/setpropfpv**
* **/setpropdriveby**
* **/setpropheal**
* **/setpropskin**
* **/setpropradar**
* **/setpropdistance**
* **/setpropbuddy**
* **/setprophp**
* **/setpropmaxplayers**
* **/setproparmour**
* **/setpropimmunity**
* **/setpropteamup**
* **/setpropzlimit**
* **/setpropspawnpickup**
* **/setpropjoinpickup**
* **/setpropleavepickup**
* **/setpropkillpickup**
* **/setpropdeathpickup**
* **/setpropchat**
* **/setpropchatdistance**
* **/setpropdeathmessage**
* **/setproppm**
* **/setpropcommand**
* **/setpropcountdown**
* **/disableinsert**
* **/prophelpdisable**
* **/propspectatedisable (setpropspec)**

---

# Vehicle Commands

---

## General Vehicle Commands

* **/buypropveh**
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

