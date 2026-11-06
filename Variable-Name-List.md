
- [Syntax help](#syntax-help)
- [Player Variables](#player-variables)
- [Command Variables](#command-variables)
- [Vehicle Variables](#vehicle-variables)
- [Object Variables](#object-variables)
- [NPC Variables](#npc-variables)
- [Pickup Variables](#pickup-variables)
- [Date Variables](#date-variables)
- [Other Variables](#other-variables)
- [Variable Function List](Variable-Function-List)

## Syntax help
Everything between and including **\<** and **\>** needs to be replaced with a text/number. For example **Vehicle\_\<Vehicle Index\>\_Health** means that **\<Vehicle Index\>** should be replaced with the index of the desired vehicle to see its health. Example: **Vehicle\_5\_Health** displays the health of the vehicle with index 5!

---

## Player Variables
* **[player\_Action](player_action)**: Displays the ID of the player's current action (shooting, standing, etc). (Some IDs of interest: 12 = FPV mode, 16 = Shooting (weapons or melee), 17 = Punching (attcking via unnarmed/fist). 42 = Knocked down, 43 = Getting up after being knocked.)
* **[player\_Admin\_Level](player_admin_level)**: Returns the admin level of a player (player's level in general). 1-2 = Not an admin (1 = Member, 2 = VIP). 3-10 = Admin.  
* **player\_Alpha**: Displays the player's alpha/invisibility. 255 = fully visible.
* **player\_Ammo**: Displays the amount of ammo which the player has in the weapon he is currently holding. (Note: The displayed amount represents the total ammo. For example, if you have an ingram with one extra magazine (30-30), the variable will display "60".)
* **player\_Angle**: Displays the angle in which the player is facing.
* **player\_Armour**: Displays the player's armour points.
* **player\_Away**: Displays if a player is away or not. Gives the text: true if he is away, otherwise false. (Note: "away" means the game isn't the player's current window. If the game is paused but it's the current opened window, the variable will return "false".) (Note: Also check that the player is spawned to know if he is truly afk or not. Use: "player\_isspawned")
* **player\_CanAttack**: Displays the text "true" if the player can attack. Otherwise, "false".
* **player\_CanDriveby**: Displays the text "true" if the player can driveby attack. Otherwise, "false".
* **player\_Event\_Level**: Returns the event staff level of a player. Event staff levels start from level 1. 
* **player\_FPS**: Displays the player's FPS.
* **player\_Frozen**: Displays the text "true" if the player is frozen. Otherwise, "false".
* **[player\_GetAmmoAtSlot\_\<0-8\>](player_GetAmmoAtSlot)**: Displays the amount of ammo which the player has in his weapon slot 0 to 8. 
* **player\_GetCount**: Displays the number of players in the property. 
* **[player\_GetWeaponAtSlot\_\<0-8\>](player_GetWeaponAtSlot)**: Displays the weapon which the player has in his weapon slot 0 to 8.
* **player\_Has\_Upgrade\_\<ID\>**: Returns the text "true" if the player has the upgrade <ID> from /myupgrades. Otherwise, returns the text "false".
* **[player\_Has\_PropUpgrade\_\<ID\>](player_Has_PropUpgrade)**: Returns the text "true" if the player has the property upgrade \<ID\>. Otherwise, returns the text "false".
* **player\_Health**: Displays the player's health points.
* **player\_ID**: Displays the player's ID (can be seen by holding "F5").
* **player\_Immunity**: Displays the immunity ID of the player. Check "/addimmunitypickup".
* **player\_Index**: Is the index of the player in the property starting from 0. If a player rejoins the property he will be assigned to a different index. The index counting resets (start from 0 again) when all players leave the property. The variable can also display the value -1, but that should not be possible unless the player entered the property using /setworld or other administrative commands.
* **player\_IsCrouching**: Displays the text "true" if a player is crouching. Otherwise, returns "false". 
* **player\_IsDrowning**: Returns the text "true" if the player is drowning. Otherwise, returns "false". 
* **player\_IsDrunk**: Displays the text "true" if the player is drunk. Otherwise, returns "false". (Note: The variable can't determine if the human in control of the player is drunk.)
* **player\_IsOnFire**: Displays the text "true" if the player is on fire. Otherwise, returns "false".
* **player\_IsOnRadar**: Displays the text "true" if the player is on the radar (/radaron). Otherwise, returns "false".
* **player\_IsSpawned**: Displays the text "true" if the player is spawned. Otherwise, returns "false".
* **player\_Max\_Index**: Displays the number of players in your property minus 1 (useful for certain events).
* **player\_Name**: Displays the name of the player who enters the pickup. (plain white text)
* **player\_Name\_Colored**: Displays the name of the player who enters the pickup in his team color similar to server messages. (Colored text)
* **player\_Ping**: Displays the player's ping.
* **player\_Pos\_\<x,y,z\>**: Displays the player's X, Y, or Z coordinates. Coordinates can be viewed by "/s".
* **player\_Property\_Cash**: Displays the amount of property cash the player has if your property has /setpropstats on.
* **player\_Property\_Deaths**: Displays the amount of property deaths the player has if your property has /setpropstats on.
* **player\_Property\_Kills**: Displays the amount of property kills the player has if your property has /setpropstats on.
* **player\_Property\_Level**: Returns the property level of a player.
* **player\_Score**: Displays the player's score which can be seen by "F5" or "/score".
* **player\_Skin**: Displays the player's skin ID (/skin).
* **player\_Speed\_\<x,y,z\>**: Displays the speed of the player in terms of x, y and z coordinate change.
* **player\_State**: Displays the state of the player. ID 0 = Doing nothing. 1 = OnFoot. 2 = Aiming. 3 = Driver. 4 = Passenger. 5 = Enter vehicle. 6 = Enter Passenger. 7 = Exit vehicle. 8 = Not spawned.
* **player\_Typing**: Displays the text "true" if the player is typing. Otherwise, returns "false".
* **player\_Team**: Display the team id of the player. Use /teamids to see a list of all team ids.
* **player\_Vehicle**: Displays the text: "IN\_VEHICLE" if the player is in a vehicle, and "ON\_FOOT" if the player is not in a vehicle.
* **player\_WantedLevel**: Displays the wanted level of the player from 0-6.
* **player\_Weapon**: Displays the weapon ID which the player is currently using.
* **player\_World**: Displays the world ID which the player is currently in.

---

## Command Variables

* **command\_Argument\_Text**: Returns the command text of the latest thing entered in /p. If you enter "/p say hello test test", the command text will be: hello test test. If you enter just /p say, the command text will be: NO\_VALUE.
* **[command\_Argument\_\<Number\>](command_argument)**: Returns a specific argument of the command. If you enter: "/p get test". command\_argument\_0 = get. command\_argument\_1 = test. Everything else will be in this case NO\_VALUE.

---
## Vehicle Variables

* **Vehicle\_GetCount**: Displays the amount of property vehicles inside the property. Basically, world 1 vehicles and other properties vehicles will not be counted. Only vehicles that belong to this property will be counted.
* **Vehicle\_Max\_Index**: Displays the index of the latest/newest vehicle in the property, which is basically the Count value minus 1
* **Vehicle\_\<Vehicle Index\>\_Color1/Colour1**: Displays the color ID 1 (primary color) for the vehicle. Colour1 is also a valid spelling if you prefer to spell it like it's done in VC-MP squirrel.
* **Vehicle\_\<Vehicle Index\>\_Color2/Colour2**: Displays the color ID 2 (secondary color) for the vehicle. Colour2 is also a valid spelling if you prefer to spell it like it's done in VC-MP squirrel.
* **Vehicle\_\<Vehicle Index\>\_Driver**: Displays the name of the driver of the vehicle or NO\_DRIVER if there is no driver.
* **Vehicle\_\<Vehicle Index\>\_EulerAngle\_\<x,y,z\>**: Displays the euler angle of the vehicle. The z angle here in almost all cases is the one of interest. Angel puts EulerAngle\_z to player\_Angle in /setpropvehpos so that's a good idea how to make rotations based on players.
* **Vehicle\_\<Vehicle Index\>\_EulerSpawnAngle\_\<x,y,z\>**: Displays the euler spawn angle of the vehicle. Works similar to EulerAngle, but this is the angle in which your vehicle spawns!
* **Vehicle\_\<Vehicle Index\>\_GetOccupant\_0**: Displays the name of the driver. returns "NO\_OCCUPANT" if there is no one.
* **Vehicle\_\<Vehicle Index\>\_GetOccupant\_1**: Displays the name of the person sitting next to the driver. returns "NO\_OCCUPANT" if there is no one.
* **Vehicle\_\<Vehicle Index\>\_GetOccupant\_2**: Displays the name of the person sitting behind the driver. returns "NO\_OCCUPANT" if there is no one.
* **Vehicle\_\<Vehicle Index\>\_GetOccupant\_3**: Displays the name of the person sitting behind and to the right of the driver. returns "NO\_OCCUPANT" if there is no one.
* **Vehicle\_\<Vehicle Index\>\_Health**: Displays the health points of the vehicle. Vehicles health is from 0 to 1000 unlike players.
* **Vehicle\_\<Vehicle Index\>\_Immunity**: Displays the immunity of the vehicle. Check /addvehimmunitypickup for a list of immunity IDs.
* **Vehicle\_\<Vehicle Index\>\_Index**: Displays the index of the vehicle. Kinda pointless in this context but using "player\_vehicle\_index", it can be useful. see "/playervariables" for that.
* **Vehicle\_\<Vehicle Index\>\_IsGhost**: Displays "true" if /setpropvehghost is active. Otherwise, displays "false"
* **Vehicle\_\<Vehicle Index\>\_Locked**: Displays "true" if the vehicle is locked. Otherwise, displays "false"
* **Vehicle\_\<Vehicle Index\>\_Model**: Displays the model of the vehicle.
* **Vehicle\_\<Vehicle Index\>\_SpawnPos\_\<x,y,z\>**: Displays the spawn position of the vehicle in each coordinate.
* **Vehicle\_\<Vehicle Index\>\_Speed\_\<x,y,z\>**: Displays the speed of the vehicle in the entered coordinate name.
* **Vehicle\_\<Vehicle Index\>\_Pos\_\<x,y,z\>**: Displays the position of the vehicle in the entered coordinate name.

---

## Object Variables

* **Object\_GetCount**: Displays the amount of objects in your property.
* **Object\_Max\_Index**: Displays the index of the latest/newest object, which is basically the Count value minus 1.
* **Object\_\<Object Index\>\_Alpha**: Display the alpha of the object.
* **Object\_\<Object Index\>\_Index**: Displays the index of the Object. Kinda pointless in this context. But, in "player\_objectshot\_index", "player\_objectbump\_index", or "player\_standingonobject", it can be useful. see "/playervariables" for that.
* **Object\_\<Object Index\>\_Model**: Display the model ID of the object.
* **Object\_\<Object Index\>\_Pos\_\<x,y,z\>**: Displays the position of the object in the entered coordinate name.
* **Object\_\<Object Index\>\_RotationEuler\_\<x,y,z\>**: Displays the position of the object in the entered coordinate name.

---

## NPC Variables
* **NPC\_GetCount**: Displays the amount of NPCs in your property.
* **NPC\_Max\_Index**: Displays the index of the latest/newest NPC, which is basically the Count value minus 1.
* **NPC\_\<NPC Index\>\_Angle**: Displays the angle of the NPC that Angel uses to calculate their rotation.
* **NPC\_\<NPC Index\>\_Angle2**: Displays the upward and downward angle for an NPC that is only used for vehicles.
* **NPC\_\<NPC Index\>\_DeathTime**: Displays the time since the NPC had died. If the NPC hasn't died since reloading the property, the value will match server\_time.
* **NPC\_\<NPC Index\>\_DetectedSomeone**: Displays 0 if the NPC hasn't detected anyone, and 1 when it has. Note that this is an internal value used in the conversation system and it doesn't go back to zero normally. "detecttime" can be more useful than this one.
* **NPC\_\<NPC Index\>\_DetectTime**: Displays the time since a player was last detected. In VKs an NPC considers you detected if you're standing infront of it at the right distance (/setnpcdetectdistance). Interesting notes: If you're standing infront of an NPC with team ID 256 or the same team ID as you this value remains between 0 to 2 until you move away from its sight, after which the detecttime increases past 0-2. However if the NPC attacks you on sight (team ID 255 or any other) the time will always increase from when you entered combat. You can however use /setnpcattacktype \<NPC Index\> 26 on team ID 255 to make it replicate a team ID 256 NPC, just make sure you set the HP high if you don't want the NPC to die from hits.
* **NPC\_\<NPC Index\>\_FightTime**: Displays the time since the NPC last left combat or fought someone. If the NPC hasn't entered combat or fought someone since reloading the property, the value will match server\_time.
* **NPC\_\<NPC Index\>\_Immunity**: Displays the immunity of the NPC.
* **NPC\_\<NPC Index\>\_Index**: Displays the index of the NPC. Kinda pointless in this context. But, in "player\_npcshot\_index" or "player\_npcbump\_index", it can be useful. see "/playervariables" for that.
* **NPC\_\<NPC Index\>\_IsFighting**: Displays 0 if the NPC isn't fighting anyone and 1 if it's fighting someone.
* **NPC\_\<NPC Index\>\_Health**: Displays the current health of the NPC.
* **NPC\_\<NPC Index\>\_Model**: Displays the model ID of the NPC.
* **NPC\_\<NPC Index\>\_Name**: Displays the name of the NPC. (/setnpcname)
* **NPC\_\<NPC Index\>\_RespawnTime**: Displays the respawntime of the NPC.
* **NPC\_\<NPC Index\>\_Speed**: Displays the speed of the NPC in relation to how many miliseconds (seconds*1000) it takes for it to reach its destination.
* **NPC\_\<NPC Index\>\_TeamID**: Displays the team ID of the NPC.
* **NPC\_\<NPC Index\>\_Target**: Displays the name of the player the NPC is currently targetting. Displays "NO\_VALUE" if the NPC is not targetting anyone.
* **NPC\_\<NPC Index\>\_Pos\_\<x, y, z\>**: Displays the position of the NPC in X, Y, or Z. Note that when an NPC is walking to a checkpoint, its position will be the checkpoint's position.

---

## Pickup Variables
* **Pickup\_GetCount**: Displays the amount of pickups in your property.
* **Pickup\_Max\_Index**: Displays the index of the latest/newest pickup, which is basically the Count value minus 1.
* **Pickup\_Alpha**: Displays the alpha of the pickup that was entered.
* **Pickup\_Cash**: Displays the /changepickupcash value of the pickup. Default value: 0.
* **Pickup\_Command**: Displays the /changepickupcommand value of the pickup. Default value: NO\_VALUE.
* **Pickup\_Condition**: Displays the /changepickupcondition value of the pickup. Default value: NO\_VALUE.
* **Pickup\_Cooldown**: Displays the /changepickupcooldown value of the pickup. Default value: 0.
* **pickup_cooldowntype**: Displays 1 if using /changepickupcooldown2, otherwise 0. 
* **Pickup\_Count**: Displays the /changepickupcount value of the pickup. Default value: -1.
* **Pickup\_Delay**: Displays the /changepickupdelay value of the pickup. Default value: 0.
* **Pickup\_Index**: Displays the index of the pickup that was entered.
* **Pickup\_Key**: Displays the /changepickupkey value of the pickup. Default value: 0.
* **Pickup\_Limit**: Displays the /changepickuplimit value of the pickup. Default value: 0.
* **Pickup\_Level**: Displays the /changepickuplevel value of the pickup. Default value: 0.
* **Pickup\_Locked**: Displays 1 if the pickup is locked. Default (unlocked) value: 0.
* **Pickup\_Model**: Displays the model of the pickup.
* **Pickup\_Pos\_\<x, y, z\>**: Displays the position of the pickup in X, Y, or Z.
* **Pickup\_State**: Displays the /changepickupstate value of the pickup. Default value: 0.
* **Pickup\_Upgrade**: Displays the /changepickupupgrade value of the pickup. Default value: 0.
* **Pickup\_Value**: Displays the value stored inside your pickup. What the value stores differ from a pickup type to another. But, it's usually the thing you put into /add...pickup. There are 120+ types so if you need any details ask VK.Angel.OfDeath.  
  
**NOTE:** You can also use pickup variables via indexes like the other mentioned variables lists. (Example: Pickup\_\<Pickup Index\>\_Alpha)

---

## Label Variables  
* **Label\_\<Label Index\>\_Alpha**: Displays the alpha of the label.  
* **Label\_\<Label Index\>\_Index**: Displays the index of the label.  
* **Label\_\<Label Index\>\_Text**: Displays the text of the label.  
* **Label\_\<Label Index\>\_Color**: Displays the color of the label in hex format.  
* **Label\_\<Label Index\>\_Pos\_\<x, y, z\>**: Displays the position of label in x, y or z coordinate.  
* **Label\_\<Label Index\>\_Rotation\_\<x, y, z\>**: Displays the rotation of label in x, y or z coordinate.  
* **Label\_\<Label Index\>\_Size\_\<x, y, z\>**: Displays the size of label in x, y or z.  
* **label@\/\<Label Index / Variable Name\>/\<Pickup Variable Name\>**: This function allows you to execute the variables starting with Label_<Pickup Index> with a variable for your label index!. Example: Label@var_label/Alpha displays the alpha of the label with index var_label that you define with /addvariablepickup. The function shows in /debugmode!  
  

---

## Date Variables  
**NOTE:** These variables are related to get values from "/time". Which is basically the current time in GMT. 

* **Date\_Sec**: Displays the current second in /time.
* **Date\_Min**: Displays the current minute in /time.
* **Date\_Hour**: Displays the current hour in /time. 
* **Date\_Week\_Day**: Displays the day of the week (Monday to Sunday).
* **Date\_Week\_Day\_Num**: Displays the weekday in number format between 0 to 6 where Sunday is the start of the week. 0 = Sunday. 6 = Saturday. 
* **Date\_Day**: Displays the day of the month. 
* **Date\_Month**: Display the month in text format (January to December). 
* **Date\_Month\_Num**: Displays the month in number format between 0 to 11. 0 = January. 11 = December.
* **Date\_Year_Day**: Displays the day of the year. 
* **Date\_Year**: Displays the year.
* **Date\_Text**: Displays a text of the date in the same format as /lastjoined and /time.

---

## Other Variables
* **Server\_i**: This is a variable used only in /addforpickup the value is not accurate unless the variable is used only inside a variable pickup. For each repeat in /addforpickup this value increases by one (starting from \<Start Value\> and ends at \<End Value\>). If you do /addmsgpickup $server\_i$ and then put it inside a /addforpickup 50 100 \<Pickup Index\>. You will get 51 messages first message starting at 50 and the last one ending at 100.
* **Server\_Time**: Returns a time value that increases every second.  
* **Add@/\<Value 1 or Variable 1\>/\<Value 2 or Variable 2\>/../\<Value n-1 or Variable n-1\>/\<Value n or Variable n\>**: Sums together the values or variables you want. You can enter as many needed. The function shows in /debugmode!  
* **Sub@/\<Value Start or Variable Start\>/\<Value 2 or Variable 2\>/../\<Value n-1 or Variable n-1\>/\<Value n or Variable n\>**: Subtracts the other values/variables from the first value that is entered. The function shows in /debugmode!  
* **Cond@/\<Argument 1\>/\<Argument 2\>/\<Argument 3\>/../\<Argument n-1\>/\<Argument n\>**: Basically the same as /changepickupcondition but you have to add / instead of space! This can used in /changepickupcondition to make more advanced conditions, not recommended unless you require a very special condition! Do not use any space in your condition. Returns true/false  
* **Neg@/\<Value or Variable\>**: This command basically performs a multiplication of -1 on the value/variable. What that means is that: -1 turns into 1. Similarly, 10 turns into -10 and so on. Can be useful if want to do substraction with variables in /addchangevariablepickup and you prefer to not use sub@. The function shows in /debugmode!  
* **Random_\<Value Start\>_\<Value End\>**: Allows you to get a random value between start and end! There is a max value to this command do not enter too high numbers.  
* **Time_\<Argument\>@\<Time\>**: Returns a text format of the time. Available formats: time_seconds, time_minutes, time_hours, time_days, time_text (day, hour, minute and second in one), time_daily_job (Used in /jobs), time_race (Minute:Seconds format).  
* **Value@\<Variable Name Start\>/\<Added String or Variable\>/..**: Returns the value of the variable formed by the text. The first argument needs to start with var_ and can only be a string. Examples: value@var_test_/var_index/_test assuming var_index = 5. Gives you the value of variable var_test_5_test. Useful for arrays.  

---

