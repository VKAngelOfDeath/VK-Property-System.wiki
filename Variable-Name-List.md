
- [Syntax help](#syntax-help)
- [Player Variables](#player-variables)
- [Command Variables](#command-variables)
- [Vehicle Variables](#vehicle-variables)
- [Object Variables](#object-variables)
- [NPC Variables](#npc-variables)
- [Pickup Variables](#pickup-variables)
- [Other Variables](#other-variables)


## Syntax help
Everything between and including **\<** and **\>** needs to be replaced with a text/number. For example **Vehicle\_\<Vehicle Index\>\_Health** means that **\<Vehicle Index\>** should be replaced by the index number of a particular vehicle to see its health. Example: **Vehicle\_5\_Health**

---

## Player Variables
* **[player\_Action](player_action)**: Displays the action ID of the player. Some IDs of interest: 12, 16 and 17 are for when aiming. 42 & 43 are for when a player gets knocked down.
* **[player\_Admin\_Level](player_admin_level)**: Returns the admin level of a player. 1-2 = Not an admin. 3-10: Admin.  
* **player\_Alpha**: Displays the alpha/invisibility of the player. 255 is fully visible.
* **player\_Ammo**: Displays how much ammo a player has in the weapon he is holding.
* **player\_Angle**: Displays the angle in which the player is facing.
* **player\_Armour**: Displays the amount of armour the player has.
* **player\_Away**: Displays if a player is paused or not. Gives the text: true if he is paused, otherwise false. Note also check that player is spawned to know he is truly afk with player\_isspawned
* **player\_CanAttack**: Displays the text true if the player can attack, otherwise false.
* **player\_CanDriveby**: Displays the text true if the player can driveby attack, otherwise false.
* **player\_Event\_Level**: Returns the event level of a player. Event staff levels start from level 1. 
* **player\_FPS**: Displays the players FPS.
* **player\_Frozen**: Displays the text true if the player is frozen, otherwise false.
* **[player\_GetAmmoAtSlot\_\<0-8\>](player_GetAmmoAtSlot)**: Displays the ammo the player has in his weapon slot x, which is any value between 0 to 8. Slot 0: Hats, unarmed, Brass, etc... Slot 1: Katana, chainsaw, hammer, etc... Slot 2: Grenades, molotov, tear gas, etc... Slot 3: Colt45, Python, etc... Slot 4: Stubby, Spaz, Shotgun, etc... Slot 5: Uzi, MP5, Ingram, etc... Slot 6: M4, Ruger, etc... Slot 7: M60, RPG, Minigun, etc... Slot 8: Laser sniper, sniper, etc...
* **player\_GetCount**: Displays the number of players in a property (this variable is technically a server variable and appears in /servervariablelist, but it was added here to make it easier to find).
* **[player\_GetWeaponAtSlot\_\<0-8\>](player_GetWeaponAtSlot)**: Same as ammo but displays the weapon ID instead.
* **player\_Has\_PropUpgrade\_\<ID\>**: Returns the text true if the player has the property upgrade \<ID\> otherwise returns the text false.
* **player\_Health**: Displays the health of the player who enters the pickup.
* **player\_ID**: Displays the ID of the player in F5.
* **player\_Immunity**: Displays the immunity ID of the player. Check /addimmunitypickup.
* **player\_IsCrouching**: Displays the text true if a player is crouching, otherwise false. 
* **player\_IsDrowning**: Returns the text true if the player is drowning otherwise returns the text false.
* **player\_IsDrunk**: Displays the text true if a player is drunk, otherwise false. Note the variable can't determine if the human in control of the player is drunk.
* **player\_IsOnFire**: Displays the text true if a player is on fire, otherwise false
* **player\_IsOnRadar**: Displays the text true if a player is on the radar (/radaron), otherwise false
* **player\_IsSpawned**: Displays the text true if a player is spawned, otherwise false.
* **player\_Name**: Displays the name of the player who enters the pickup.
* **player\_NPCBump\_Index**: Returns the NPC index you've bumped into. Returns NO\_VALUE if no NPC.
* **player\_NPCBump\_\<Functions\>**: Example (see /servervariablelist for NPC): player\_NPCBump\_Model, player\_NPCBump\_Pos\_x, etc... Returns the NPC that the player last bumped into (touched). Returns NO\_VALUE if the player hasn't bumped any NPC.
* **player\_NPCShot\_Index**: Returns the NPC index you've shot. Returns NO\_VALUE if no NPC.
* **player\_NPCShot\_\<Functions\>**: Example (see /servervariablelist for objects): player\_NPCShot\_Model, player\_NPCShot\_Pos\_x, etc... Returns the NPC that the player last shot.. Returns NO\_VALUE if the player hasn't shot any NPC.
* **player\_ObjectBump\_Index**: Returns the object index you've bumped into only works on custom propety objects. Returns NO\_VALUE if no object.
* **player\_ObjectBump\_\<Functions\>**: Example (see /servervariablelist for objects): player\_ObjectBump\_Model, player\_ObjectBump\_Pos\_x, etc... Returns the object that the player last bumped into (touched) only works on custom propety objects. Returns NO\_VALUE if the player hasn't bumped any object.
* **player\_ObjectShot\_Index**: Returns the object index you've shot only works on custom property objects. Returns NO\_VALUE if no object.
* **player\_ObjectShot\_\<Functions\>**: Example (see /servervariablelist for objects): player\_ObjectShot\_Model, player\_ObjectShot\_Pos\_x, etc... Returns the object that the player last shot only works on custom propety objects. Returns NO\_VALUE if the player hasn't shot any object.
* **player\_Ping**: Displays the ping of the player.
* **player\_Pos\_\<x,y,z\>**: Displays the player's x coordinate, y coordinate or z coordinate. Coordinates can be viewed with /s.
* **player\_Property\_Cash**: Displays how much property cash the player has if your property got /setpropstats on.
* **player\_Property\_Deaths**: Displays how many property deaths the player has if your property got /setpropstats on.
* **player\_Property\_Kills**: Displays how many property kills the player has if your property got /setpropstats on.
* **player\_Property\_Level**: Returns the property level of a player.
* **player\_Score**: Displays the score the player has in F5 or /score.
* **player\_Skin**: Displays the skin of the player (/skin).
* **player\_Speed\_\<x,y,z\>**: Displays the speed of the player in terms of x, y and z coordinate change.
* **player\_StandingOnObject\_Index**: Returns the object index you're standing on. Returns NO\_VALUE if you're not standing on any object.
* **player\_StandingOnObject\_\<Functions\>**: Example (see /servervariablelist for objects): player\_StandingOnObject\_Model, player\_StandingOnObject\_Pos\_x, etc.. Returns the object you're standing on. Returns NO\_VALUE if you're not standing on any object.
* **player\_State**: Displays the state of the player. ID 0 = Doing nothing. 1 = OnFoot. 2 = Aim. 3 = Driver. 4 = Passenger. 5 = Enter vehicle. 6 = Enter Passenger. 7 = Exit vehicle. 8 = not spawned.
* **player\_Typing**: Displays the text true if a player is typing, otherwise false.
* **player\_Team**: Display the team id of the player. Use /teamids to see a list of teams.
* **player\_Vehicle**: Displays the text: IN\_VEHICLE if the player is in a vehicle, ON\_FOOT if the player is not in a vehicle.
* **player\_Vehicle\_Index**: Returns the index of vehicle the player is in. If the player is not in a property vehicle it returns NO\_VALUE.
* **player\_Vehicle\_\<Functions\>**: Example (see /servervariablelist for vehicles): player\_Vehicle\_Model, player\_Vehicle\_Pos\_x, etc... The only difference is that this command returns values for the players vehicle that he is in and NO\_VALUE if the player is not in a vehicle.
* **player\_WantedLevel**: Displays the wanted level of the player from 0-6.
* **player\_Weapon**: Displays what weapon ID the player is currently using.
* **player\_World**: Displays what world ID the player is in.
* **player\_Name\_Colored**: Displays the name of the player who enters the pickup in his team color similar to server messages.
* **player\_Index**: Is the index of the player in the property starting from 0. If a player rejoins the property he will be assigned a different index. The index counting reset (start from 0 again) when all players leave the property. The variable can also display the value -1, but that should not be possible unless the player entered the property using /setworld or other administrative commands.
* **player\_\<player ID\>\_\<player Variable Name\>**: This command allows you to execute the same functions as above but with a different player ID than the person entering the pickup. Example: player\_0\_Name displays the name of player with ID 0!
* **player2\_\<player Index\>\_\<player Variable Name\>**: Same as the one above but uses player\_index instead of player\_id !
* **player@/\<player ID or Variable Name\>/\<player Variable Name\>**: This function allows you to get a variable value from a player like for example: player\_health, var\_IsHeDumb (a custom variable from /addplayervariablepickup), using his name, ID or a variable that stores the ID/name. Examples: player@var\_player/player\_health or player@var\_player/var\_test. Note: You can also do: player@var\_player/health and the script will assume you want player\_ by default!
* **player2@/\<player Index or Variable Name\>/\<player Variable Name\>**: This function works just like the one above but it uses player\_index instead of player\_id. It also allows you to use a player's name or part of his name! 
* **player\_random\_\<player Variable Name\>**: Allows you get values from a random player in your property. Returns NO\_VALUE if no player is found. For example: $player\_random\_name$ will display a random name of a player in your property. A good usage: /addvariablepickup var\_killer $random\_player\_name$ to save the name of a killer that is randomly selected so you can then use player@var\_killer/\<player\_variable\> to get any information about the killer.
* **player\_cond@/\<Argument 1\>/\<Argument 2\>/\<Argument 3\>/../\<Argument n-1\>/\<Argument n\>**: The usage of this command is extremely advanced ignore it unless you want to know how to select a random player based on a certain condition. If you've used /changepickupcondition this command basically selects the name of a random player in the property in the same syntax as cond@ from /servervariablelist. The command returns NO\_VALUE if it can not find a player that meets the condition. Usage of this command is recommended with player@ or to check if there exists ONE player that meets a certain condition for example if you want to do a message saying everyone is dead. You could add the /changepickupcondition \<Pickup Index\> player\_cond@player\_isspawned/==/true == NO\_VALUE.

---

## Command Variables

* **command\_Argument\_Text**: Returns the command text of the latest thing entered in /p. If you enter /p say hello test test, the command text will be: hello test test. If you enter just /p say, the command text will be: NO\_VALUE.
* **command\_Argument\_\<Number\>**: Returns a specific argument of the command. If you enter: /p get test. command\_argument\_0 = get. command\_argument\_1 = test. Everything else will be in this case NO\_VALUE.
* **command\_User\_\<player variable\>**: This command allows you return variables of the latest player who typed a /p command. Recommended uses is with /p. Example: command\_user\_name\_colored returns the colored name of the command user!

---
## Vehicle Variables

* **Vehicle\_GetCount**: Displays the number of Vehicles inside your property.
* **Vehicle\_Max\_Index**: Displays the maximum index for all the Vehicles, which is basically the Count value minus 1.
* **Vehicle\_\<Vehicle Index\>\_Color1/Colour1**: Displays the color ID 1 for the vehicle. Colour1 is also a valid if you prefer to spell it like it's done in VC-MP squirrel.
* **Vehicle\_\<Vehicle Index\>\_Color2/Colour2**: Displays the color ID 2 for the vehicle. Colour2 is also a valid if you prefer to spell it like it's done in VC-MP squirrel.";
* **Vehicle\_\<Vehicle Index\>\_Driver**: Displays the name of the driver of the vehicle or NO\_DRIVER if there is no driver.";
* **Vehicle\_\<Vehicle Index\>\_EulerAngle\_\<x,y,z\>**: Displays the euler angle of the vehicle. The z angle here in almost all cases is the one of interest. Angel puts EulerAngle\_z to player\_Angle in /setpropvehpos so that's a good idea how to make rotations based on players.";
* **Vehicle\_\<Vehicle Index\>\_EulerSpawnAngle\_\<x,y,z\>**: Displays the euler spawn angle of the vehicle. Works similar to EulerAngle, but this is the angle in which your vehicle spawns!";
* **Vehicle\_\<Vehicle Index\>\_GetOccupant\_0**: Displays the name of the driver or NO\_OCCUPANT if there is no one!";
* **Vehicle\_\<Vehicle Index\>\_GetOccupant\_1**: Displays the name of the person sitting next to the driver or NO\_OCCUPANT if there is no one!";
* **Vehicle\_\<Vehicle Index\>\_GetOccupant\_2**: Displays the name of the person sitting behind the driver or NO\_OCCUPANT if there is no one!";
* **Vehicle\_\<Vehicle Index\>\_GetOccupant\_3**: Displays the name of the person sitting behind and to the right of the driver or NO\_OCCUPANT if there is no one!";
* **Vehicle\_\<Vehicle Index\>\_Health**: Displays the health of the vehicle. Vehicle health are from 0 to 1000 unlike players!";
* **Vehicle\_\<Vehicle Index\>\_Immunity**: Displays the immunity of the vehicle. Check /addvehimmunitypickup for a list of immunity IDs.";
* **Vehicle\_\<Vehicle Index\>\_Index**: Displays the index of the vehicle. Kinda pointless in this context but in player\_vehicle\_index it can be useful see /playervariables for that.";
* **Vehicle\_\<Vehicle Index\>\_IsGhost**: Displays the true if /setpropvehghost is active, displays false otherwise.";
* **Vehicle\_\<Vehicle Index\>\_Locked**: Displays the true if the vehicle is locked, displays false otherwise.";
* **Vehicle\_\<Vehicle Index\>\_Model**: Displays the model of the vehicle.";
* **Vehicle\_\<Vehicle Index\>\_SpawnPos\_\<x,y,z\>**: Displays the spawn position of the vehicle in each coordinate.";
* **Vehicle\_\<Vehicle Index\>\_Speed\_\<x,y,z\>**: Displays the speed of the vehicle in each coordinate.";
* **Vehicle\_\<Vehicle Index\>\_Pos\_\<x,y,z\>**: Displays the position of the vehicle in each coordinate. ";
* **Vehicle@\<Vehicle Index or Variable\>/\<Vehicle Variable\>**: This function allows you to execute the variables starting with Vehicle\_\<Vehicle Index\> with a variable for your vehicle index!. Example: Vehicle@var\_vehicle/health or Vehicle@var\_vehicle/vehicle\_health displays the health of vehicle with index var\_vehicle that you define with /addvariablepickup. The function shows in /debugmode! \n";

---

## Object Variables
* **Object\_GetCount**: Displays the number of objects in your property.
* **Object\_Max\_Index**: Displays the maximum index for all the objects, which is basically the Count value minus 1.
* **Object\_\<Object Index\>\_Alpha**: Display the alpha of the object.
* **Object\_\<Object Index\>\_Index**: Displays the index of the Object. Kinda pointless in this context but in player\_objectshot\_index or player\_objectbump\_index or player\_standingonobject it can be useful see /playervariables for that.
* **Object\_\<Object Index\>\_Model**: Display the model of the object.
* **Object\_\<Object Index\>\_Pos\_\<x,y,z\>**: Displays the position of the vehicle in each coordinate.
* **Object\_\<Object Index\>\_RotationEuler\_\<x,y,z\>**: Displays the position of the vehicle in each coordinate.
* **Object@/\<Object Index or Variable Name\>/\<Object Variable Name\>**: This function allows you to execute the variables starting with Object\_\<Object Index\> with a variable for your object index!. Example: Object@var\_object/model displays the model of object with index var\_object that you define with /addvariablepickup. The function shows in /debugmode! 


---

## NPC Variables
* **NPC\_GetCount**: Displays the number of NPCs in your property.
* **NPC\_Max\_Index**: Displays the maximum index for all the NPCs, which is basically the Count value minus 1.
* **NPC\_\<NPC Index\>\_Angle**: Displays the angle for the NPC that Angel uses to calculate their rotation.
* **NPC\_\<NPC Index\>\_Angle2**: Displays the upward and downward angle for an NPC that is only used for vehicles.
* **NPC\_\<NPC Index\>\_DeathTime**: Displays the time since the NPC died, if the NPC hasn't died since reloading the property the value will match server\_time.
* **NPC\_\<NPC Index\>\_DetectedSomeone**: Displays 0 if the NPC hasn't detected anyone and 1 when it has. Note that this is an internal value used in the conversation system and it doesn't go back to zero normally! detecttime can be more useful than this one.
* **NPC\_\<NPC Index\>\_DetectTime**: Displays the time since a player was last detected. In VKs an NPC considers you detected if you're standing infront of it at the right distance (/setnpcdetectdistance). Interesting notes: If you're standing infront of an NPC with team ID 256 or the same team ID as you this value remains between 0 to 2 until you move away from its sight, after which the detecttime increases past 0-2. However if the NPC attacks you on sight (team ID 255 or any other) the time will always increase from when you entered combat. You can however use /setnpcattacktype \<NPC Index\> 26 on team ID 255 to make it replicate a team ID 256 NPC, just make sure you set the HP high if you don't want the NPC to die from hits.
* **NPC\_\<NPC Index\>\_FightTime**: Displays the time since the NPC last left combat or fought someone, if the NPC hasn't entered combat or fought someone since reloading the property the value will match server\_time.
* **NPC\_\<NPC Index\>\_Immunity**: Displays the immunity of the NPC.
* **NPC\_\<NPC Index\>\_Index**: Displays the index of the NPC. Kinda pointless in this context but in player\_npcshot\_index or player\_npcbump\_index it can be useful see /playervariables for that.
* **NPC\_\<NPC Index\>\_IsFighting**: Displays 0 if the NPC isn't fighting anyone and 1 when it is fighting someone.
* **NPC\_\<NPC Index\>\_Health**: Displays the current health of the NPC.
* **NPC\_\<NPC Index\>\_Model**: Displays the model of the NPC.
* **NPC\_\<NPC Index\>\_Name**: Displays the current name of the NPC.
* **NPC\_\<NPC Index\>\_RespawnTime**: Displays the respawntime of the NPC.
* **NPC\_\<NPC Index\>\_Speed**: Displays the speed of the NPC in relation to how many miliseconds (1000*seconds) it takes for him/her to reach her destination.
* **NPC\_\<NPC Index\>\_TeamID**: Displays the team ID of the NPC.
* **NPC\_\<NPC Index\>\_Target**: Displays the name of the player the NPC is targetting. If he is not fighting it displays NO\_VALUE.
* **NPC\_\<NPC Index\>\_Pos\_\<x, y, z\>**: Displays the position of the NPC in x, y, z. Note that when an NPC is walking to a checkpoint his position of will be that of the checkpoint.

* **NPC@/\<NPC Index or Variable Name\>/\<NPC Variable Name\>**: This function allows you to execute the variables starting with NPC\_\<NPC Index\> with a variable for your NPC index!. Example: NPC@var\_npc/health or NPC@var\_npc/npc\_health displays the health of NPC with index var\_npc that you define with /addvariablepickup. The function shows in /debugmode! 

---

## Pickup Variables
* **Pickup\_GetCount**: Displays the number of pickups in your property.
* **Pickup\_Max\_Index**: Displays the maximum index for all the pickups, which is basically the Count value minus 1.

* **Pickup\_Alpha**: Displays the alpha for the pickup that was entered.
* **Pickup\_Cash**: Displays /changepickupcash of a pickup. Default value: 0.
* **Pickup\_Command**: Displays /changepickupcommand of a pickup. Default value: NO\_VALUE.
* **Pickup\_Condition**: Displays /changepickupcondition of a pickup. Default value: NO\_VALUE.
* **Pickup\_Cooldown**: Displays /changepickupcooldown of a pickup. Default value: 0.
* **Pickup\_Count**: Displays /changepickupcount of a pickup. The value by default is -1
* **Pickup\_Delay**: Displays /changepickupdelay of a pickup. Default value: 0.
* **Pickup\_Index**: Displays the index for the pickup that was entered.
* **Pickup\_Key**: Displays the /changepickupkey for the pickup that was entered. Default value: 0.
* **Pickup\_Limit**: Displays the /changepickuplimit for the pickup that was entered. Default value: 0.

* **Pickup\_Level**: Displays the /changepickuplevel for the pickup that was entered. Default value: 0.
* **Pickup\_Locked**: Displays if the pickup is locked or not. Default value: 0.
* **Pickup\_Model**: Displays if the model of the pickup that was entered.


* **Pickup\_Pos\_\<x, y, z\>**: Displays the position of the Pickup in x, y, z.


* **Pickup\_State**: Displays if the /changepickupstate of the pickup that was entered. Default value: 0.
* **Pickup\_Upgrade**: Displays if the /changepickupupgrade of the pickup that was entered. Default value: 0.
* **Pickup\_Value**: Displays if the value stored inside your pickup what the value stores differ from pickup type to pickup type, but it's usually the thing you put into /add...pickup. There are 120+ types so if you need any details ask VK.Angel.OfDeath.


* **Pickup\_\<Pickup Index\>\_\<Pickup Variable\>**: This command allows you to execute the same functions as above but with a different pickup index than that of the pickup you enter. Example: Pickup\_10\_Model displays the model of pickup index 10!
* **Pickup@/\<Pickup Index or Variable Name\>/\<Pickup Variable Name\>**: This function allows you to execute the variables starting with Pickup\_\<Pickup Index\> with a variable for your pickup index!. Example: Pickup@var\_pickup/model or Pickup@var\_pickup/pickup\_model displays the model of pickup with index var\_pickup that you define with /addvariablepickup. The function shows in /debugmode! 

---

## Other Variables
* **Server\_i**: This is a variable used only in /addforpickup the value is not accurate unless the variable is used only inside a variable pickup. For each repeat in /addforpickup this value increases by one (starting from \<Start Value\> and ends at \<End Value\>). If you do /addmsgpickup $server\_i$ and then put it inside a /addforpickup 50 100 \<Pickup Index\>. You will get 51 messages first message starting at 50 and the last one ending at 100.
* **Server\_Time**: Returns a time value that increases for every second that passes.
* **player\_GetCount**: Displays the number of players in your property.
* **player\_Max\_Index**: Displays the number of players in your property minus 1 (useful for certain events). 
* **Add@/\<Value 1 or Variable 1\>/\<Value 2 or Variable 2\>/../\<Value n-1 or Variable n-1\>/\<Value n or Variable n\>**: Sums together the values or variables you want. You can enter as many needed. The function shows in /debugmode!
* **Cond@/\<Argument 1\>/\<Argument 2\>/\<Argument 3\>/../\<Argument n-1\>/\<Argument n\>**: Basically the same as /changepickupcondition but you have to add / instead of space! This can used in /changepickupconditions to make more advanced conditions, not recommended unless you require a very special condition! Do not use any space in your condition. Returns true/false
* **Date\_\<Argument\>**: Returns a text format of current date. Available formats: date\_sec, date\_min, date\_hour, date\_week\_day, date\_week\_day\_num (The week starts at 0 = Sunday, 1 = Monday, etc ..), date\_day, date\_month, date\_month\_num (0-11. 0 = january), date\_year\_day, date\_year, date\_text (/time and /lastjoined format).
* **Date\_\<Argument\>@\<Time\>**: Returns a text format of the time you enter into the function. Available formats: date\_week\_day (The week starts at 0 = Sunday, 1 = Monday, etc ..), date\_month.
* **Neg@/\<Value or Variable\>**: This command basically performs a multiplication of -1 on the value/variable. What that means is that: -1 turns into 1. Similarly, 10 turns into -10 and so on. Can be useful if want to do substraction with variables in /addchangevariablepickup and you prefer to not use sub@. The function shows in /debugmode!
* **Random\_\<Value Start\>\_\<Value End\>**: Allows you to get a random value between start and end! There is a max value to this command do not enter too high numbers.
* **Random@/\<Value Start or Variable Start\>/\<Value End or Variable End\>/**: Like Random\_\<Value Start\>\_\<Value End\> but got support for variables!
* **Sub@/\<Value Start or Variable Start\>/\<Value 2 or Variable 2\>/../\<Value n-1 or Variable n-1\>/\<Value n or Variable n\>**: Subtracts the other values/variables from the first value that is entered. The function shows in /debugmode!
* **Time\_\<Argument\>@\<Time\>**: Returns a text format of the time. Available formats: time\_seconds, time\_minutes, time\_hours, time\_days, time\_text (day, hour, minute and second in one), time\_daily\_job (Used in /jobs), time\_race (Minute:Seconds format).
* **Value@\<Variable Name Start\>/\<Added String or Variable\>/..**: Returns the value of the variable formed by the text. The first argument needs to start with var\_test and can only be a string. Examples: value@var\_test\_/var\_index/\_test assuming var\_index = 5. Gives you the value of var\_test\_5\_test. Useful for arrays. 

---

