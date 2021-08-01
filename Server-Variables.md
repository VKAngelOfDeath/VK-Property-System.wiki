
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
* **Vehicle@\<Vehicle Index/Variable\>/\<Vehicle Variable\>**: This function allows you to execute the variables starting with Vehicle\_\<Vehicle Index\> with a variable for your vehicle index!. Example: Vehicle@var\_vehicle/health or Vehicle@var\_vehicle/vehicle\_health displays the health of vehicle with index var\_vehicle that you define with /addvariablepickup. The function shows in /debugmode! \n";
		
---



		* **Object Variables**:
 		* **Object_GetCount**: Displays the number of objects in your property.
 		* **Object_Max_Index**: Displays the maximum index for all the objects, which is basically the Count value minus 1.
 		* **Object_<Object Index>_Alpha**: Display the alpha of the object.
 		* **Object_<Object Index>_Index**: Displays the index of the Object. Kinda pointless in this context but in player_objectshot_index or player_objectbump_index or player_standingonobject it can be useful see /playervariables for that.
 		* **Object_<Object Index>_Model**: Display the model of the object.
 		* **Object_<Object Index>_Pos_<x,y,z>**: Displays the position of the vehicle in each coordinate.
 		* **Object_<Object Index>_RotationEuler_<x,y,z>**: Displays the position of the vehicle in each coordinate.
 		* **Object@/<Object Index/Variable Name>/<Object Variable Name>**: This function allows you to execute the variables starting with Object_<Object Index> with a variable for your object index!. Example: Object@var_object/model displays the model of object with index var_object that you define with /addvariablepickup. The function shows in /debugmode! 
 
 
 		* **NPC Variables**:
 		* **NPC_GetCount**: Displays the number of NPCs in your property.
 		* **NPC_Max_Index**: Displays the maximum index for all the NPCs, which is basically the Count value minus 1.
 		* **NPC_<NPC Index>_Angle**: Displays the angle for the NPC that Angel uses to calculate their rotation.
 		* **NPC_<NPC Index>_Angle2**: Displays the upward and downward angle for an NPC that is only used for vehicles.
 		* **NPC_<NPC Index>_DeathTime**: Displays the time since the NPC died, if the NPC hasn't died since reloading the property the value will match server_time.
 		* **NPC_<NPC Index>_DetectedSomeone**: Displays 0 if the NPC hasn't detected anyone and 1 when it has. Note that this is an internal value used in the conversation system and it doesn't go back to zero normally! detecttime can be more useful than this one.
 		* **NPC_<NPC Index>_DetectTime**: Displays the time since a player was last detected. In VKs an NPC considers you detected if you're standing infront of it in the right distance (/setnpcdetectdistance). Interesting notes: If you're standing infront of an NPC with team ID 256 or the same team ID as you this value remains between 0 to 2 until you move away from its sight, after which the detecttime increases past 0-2. However if the NPC attacks you on sight (team ID 255 or any other) the time will always increase from when you entered combat. You can however use /setnpcattacktype <NPC Index> 26 on team ID 255 to make it replicate a team ID 256 NPC, just make sure you set the HP high if you don't want the NPC to die from hits.
 		* **NPC_<NPC Index>_FightTime**: Displays the time since the NPC last left combat or fought someone, if the NPC hasn't entered combat or fought someone since reloading the property the value will match server_time.
 		* **NPC_<NPC Index>_Immunity**: Displays the immunity of the NPC.
 		* **NPC_<NPC Index>_Index**: Displays the index of the NPC. Kinda pointless in this context but in player_npcshot_index or player_npcbump_index it can be useful see /playervariables for that.
 		* **NPC_<NPC Index>_IsFighting**: Displays 0 if the NPC isn't fighting anyone and 1 when it is fighting someone.
 		* **NPC_<NPC Index>_Health**: Displays the current health of the NPC.
 		* **NPC_<NPC Index>_Model**: Displays the model of the NPC.
 		* **NPC_<NPC Index>_Name**: Displays the current name of the NPC.
 		* **NPC_<NPC Index>_RespawnTime**: Displays the respawntime of the NPC.
 		* **NPC_<NPC Index>_Speed**: Displays the speed of the NPC in relation to how many miliseconds (1000*seconds) it takes for him/her to reach her destination.
 		* **NPC_<NPC Index>_TeamID**: Displays the team ID of the NPC.
 		* **NPC_<NPC Index>_Target**: Displays the name of the player the NPC is targetting. If he is not fighting it displays NO_VALUE.
 		* **NPC_<NPC Index>_Pos_<x, y, z>**: Displays the position of the NPC in x, y, z. Note that when an NPC is walking to a checkpoint his position of will be that of the checkpoint.
 
 		* **NPC@/<NPC Index/Variable Name>/<NPC Variable Name>**: This function allows you to execute the variables starting with NPC_<NPC Index> with a variable for your NPC index!. Example: NPC@var_npc/health or NPC@var_npc/npc_health displays the health of NPC with index var_npc that you define with /addvariablepickup. The function shows in /debugmode! 
 
 		* **Pickup Variables **:
 		* **Pickup_GetCount**: Displays the number of pickups in your property.
 		* **Pickup_Max_Index**: Displays the maximum index for all the pickups, which is basically the Count value minus 1.
 
 		* **Pickup_Alpha**: Displays the alpha for the pickup that was entered.
 		* **Pickup_Cash**: Displays /changepickupcash of a pickup. Default value: 0.
 		* **Pickup_Command**: Displays /changepickupcommand of a pickup. Default value: NO_VALUE.
 		* **Pickup_Condition**: Displays /changepickupcondition of a pickup. Default value: NO_VALUE.
 		* **Pickup_Cooldown**: Displays /changepickupcooldown of a pickup. Default value: 0.
 		* **Pickup_Count**: Displays /changepickupcount of a pickup. The value by default is -1
 		* **Pickup_Delay**: Displays /changepickupdelay of a pickup. Default value: 0.
 		* **Pickup_Index**: Displays the index for the pickup that was entered.
 		* **Pickup_Key**: Displays the /changepickupkey for the pickup that was entered. Default value: 0.
 		* **Pickup_Limit**: Displays the /changepickuplimit for the pickup that was entered. Default value: 0.
 		
 		* **Pickup_Level**: Displays the /changepickuplevel for the pickup that was entered. Default value: 0.
 		* **Pickup_Locked**: Displays if the pickup is locked or not. Default value: 0.
 		* **Pickup_Model**: Displays if the model of the pickup that was entered.
 		
 
 		* **Pickup_Pos_<x, y, z>**: Displays the position of the Pickup in x, y, z.
 
 
 		* **Pickup_State**: Displays if the /changepickupstate of the pickup that was entered. Default value: 0.
 		* **Pickup_Upgrade**: Displays if the /changepickupupgrade of the pickup that was entered. Default value: 0.
 		* **Pickup_Value**: Displays if the value stored inside your pickup what the value stores differ from pickup type to pickup type, but it's usually the thing you put into /add...pickup. There are 120+ types so if you need any details ask VK.Angel.OfDeath.
 		
 
 		* **Pickup_<Pickup Index>_<Pickup Variable>**: This command allows you to execute the same functions as above but with a different pickup index than that of the pickup you enter. Example: Pickup_10_Model displays the model of pickup index 10!
 		* **Pickup@/<Pickup Index/Variable Name>/<Pickup Variable Name>**: This function allows you to execute the variables starting with Pickup_<Pickup Index> with a variable for your pickup index!. Example: Pickup@var_pickup/model or Pickup@var_pickup/pickup_model displays the model of pickup with index var_pickup that you define with /addvariablepickup. The function shows in /debugmode! 
 
 
 		* **Other Variables/functions**:
 		* **Server_i**: This is a variable used only in /addforpickup the value is not accurate unless the variable is used only inside a variable pickup. For each repeat in /addforpickup this value increases by one (starting from <Start Value> and ends at <End Value>). If you do /addmsgpickup $server_i$ and then put it inside a /addforpickup 50 100 <Pickup Index>. You will get 51 messages first message starting at 50 and the last one ending at 100.
 		* **Server_Time**: Returns a time value that increases for every second that passes.
 
 		* **player_GetCount**: Displays the number of players in your property.
 		* **player_Max_Index**: Displays the number of players in your property minus 1 (useful for certain events). 
 		* **Add@/<Value 1 or Variable 1>/<Value 2 or Variable 2>/../<Value n-1 or Variable n-1>/<Value n or Variable n>**: Sums together the values or variables you want. You can enter as many needed. The function shows in /debugmode!
 		* **Cond@/<Argument 1>/<Argument 2>/<Argument 3>/../<Argument n-1>/<Argument n>**: Basically the same as /changepickupcondition but you have to add / instead of space! This can used in /changepickupconditions to make more advanced conditions, not recommended unless you require a very special condition! Do not use any space in your condition. Returns true/false
 		
 		* **Date_<Argument>**: Returns a text format of current date. Available formats: date_sec, date_min, date_hour, date_week_day, date_week_day_num (The week starts at 0 = Sunday, 1 = Monday, etc ..), date_day, date_month, date_month_num (0-11. 0 = january), date_year_day, date_year, date_text (/time and /lastjoined format).
 		* **Date_<Argument>@<Time>**: Returns a text format of the time you enter into the function. Available formats: date_week_day (The week starts at 0 = Sunday, 1 = Monday, etc ..), date_month.
 
 		* **Neg@/<Value or Variable>**: This command basically performs a multiplication of -1 on the value/variable. What that means is that: -1 turns into 1. Similarly, 10 turns into -10 and so on. Can be useful if want to do substraction with variables in /addchangevariablepickup and you prefer to not use sub@. The function shows in /debugmode!
 		* **Random_<Value Start>_<Value End>**: Allows you to get a random value between start and end! There is a max value to this command do not enter too high numbers.
 		* **Random@/<Value Start or Variable Start>/<Value End or Variable End>/**: Like Random_<Value Start>_<Value End> but got support for variables!
 
 		* **Sub@/<Value Start or Variable Start>/<Value 2 or Variable 2>/../<Value n-1 or Variable n-1>/<Value n or Variable n>**: Subtracts the other values/variables from the first value that is entered. The function shows in /debugmode!
 		* **Time_<Argument>@<Time>**: Returns a text format of the time. Available formats: time_seconds, time_minutes, time_hours, time_days, time_text (day, hour, minute and second in one), time_daily_job (Used in /jobs), time_race (Minute:Seconds format).
 		* **Value@<Variable Name Start>/<Added String or Variable>/..**: Returns the value of the variable formed by the text. The first argument needs to start with var_test and can only be a string. Examples: value@var_test_/var_index/_test assuming var_index = 5. Gives you the value of var_test_5_test. Useful for arrays. 
 		
 		
 
 		* **player_Action**: Displays the action ID of the player. Some IDs of interest: 12, 16 and 17 are for when aiming. 42 & 43 are for when a player gets knocked down.
 		* **player_Admin_Level**: Returns the admin level of a player.
 		* **player_Alpha**: Displays the alpha/invisibility of the player. 255 is fully visible.
 		* **player_Ammo**: Displays how much ammo a player has in the weapon he is holding.
 		* **player_Angle**: Displays the angle in which the player is facing.
 		* **player_Armour**: Displays the amount of armour the player has.
 		* **player_Away**: Displays if a player is paused or not. Gives the text: true if he is paused, otherwise false. Note also check that player is spawned to know he is truly afk with player_isspawned
 
 		* **player_CanAttack**: Displays the text true if the player can attack, otherwise false.
 		* **player_CanDriveby**: Displays the text true if the player can driveby attack, otherwise false.
 
 		* **player_Event_Level**: Returns the event level of a player.
 	
 		* **player_FPS**: Displays the players FPS.
 		* **player_Frozen**: Displays the text true if the player is frozen, otherwise false.
 		* **player_GetAmmoAtSlot_x**: Displays the ammo the player has in his weapon slot x, which is any value between 0 to 8. Slot 0: Hats, unarmed, Brass, etc... Slot 1: Katana, chainsaw, hammer, etc... Slot 2: Grenades, molotov, tear gas, etc... Slot 3: Colt45, Python, etc... Slot 4: Stubby, Spaz, Shotgun, etc... Slot 5: Uzi, MP5, Ingram, etc... Slot 6: M4, Ruger, etc... Slot 7: M60, RPG, Minigun, etc... Slot 8: Laser sniper, sniper, etc...
 		* **player_GetCount**: Displays the number of players in a property (this variable is technically a server variable and appears in /servervariablelist, but it was added here to make it easier to find).
 		* **player_GetWeaponAtSlot_x**: Same as ammo but displays the weapon ID instead.
 		* **player_Has_PropUpgrade_<ID>**: Returns the text true if the player has the property upgrade <ID> otherwise returns the text false.
 		* **player_Health**: Displays the health of the player who enters the pickup.
 		* **player_ID**: Displays the ID of the player in F5.
 		* **player_Immunity**: Displays the immunity ID of the player. Check /addimmunitypickup.
 		* **player_IsCrouching**: Displays the text true if a player is crouching, otherwise false. 
 		* **player_IsDrowning**: Returns the text true if the player is drowning otherwise returns the text false.
 		
 
 		* **player_IsDrunk**: Displays the text true if a player is drunk, otherwise false. Note the variable can't determine if the human in control of the player is drunk.
 		* **player_IsOnFire**: Displays the text true if a player is on fire, otherwise false
 		* **player_IsOnRadar**: Displays the text true if a player is on the radar (/radaron), otherwise false
 		* **player_IsSpawned**: Displays the text true if a player is spawned, otherwise false.
 		* **player_Name**: Displays the name of the player who enters the pickup.
 
 		* **player_NPCBump_Index**: Returns the NPC index you've bumped into. Returns NO_VALUE if no NPC.
 		* **player_NPCBump_<Functions>**: Example (see /servervariablelist for NPC): player_NPCBump_Model, player_NPCBump_Pos_x, etc... Returns the NPC that the player last bumped into (touched). Returns NO_VALUE if the player hasn't bumped any NPC.
 		* **player_NPCShot_Index**: Returns the NPC index you've shot. Returns NO_VALUE if no NPC.
 		* **player_NPCShot_<Functions>**: Example (see /servervariablelist for objects): player_NPCShot_Model, player_NPCShot_Pos_x, etc... Returns the NPC that the player last shot.. Returns NO_VALUE if the player hasn't shot any NPC.
 
 		* **player_ObjectBump_Index**: Returns the object index you've bumped into only works on custom propety objects. Returns NO_VALUE if no object.
 		* **player_ObjectBump_<Functions>**: Example (see /servervariablelist for objects): player_ObjectBump_Model, player_ObjectBump_Pos_x, etc... Returns the object that the player last bumped into (touched) only works on custom propety objects. Returns NO_VALUE if the player hasn't bumped any object.
 		* **player_ObjectShot_Index**: Returns the object index you've shot only works on custom property objects. Returns NO_VALUE if no object.
 		* **player_ObjectShot_<Functions>**: Example (see /servervariablelist for objects): player_ObjectShot_Model, player_ObjectShot_Pos_x, etc... Returns the object that the player last shot only works on custom propety objects. Returns NO_VALUE if the player hasn't shot any object.
 
 
 		* **player_Ping**: Displays the ping of the player.
 		* **player_Pos_<x,y,z>**: Displays the player's x coordinate, y coordinate or z coordinate. Coordinates can be viewed with /s.
 
 		* **player_Property_Cash**: Displays how much property cash the player has if your property got /setpropstats on.
 		* **player_Property_Deaths**: Displays how many property deaths the player has if your property got /setpropstats on.
 		* **player_Property_Kills**: Displays how many property kills the player has if your property got /setpropstats on.
 		* **player_Property_Level**: Returns the property level of a player.
 	
 
 		* **player_Score**: Displays the score the player has in F5 or /score.
 		* **player_Skin**: Displays the skin of the player (/skin).
 		
 		* **player_Speed_<x,y,z>**: Displays the speed of the player in terms of x, y and z coordinate change.
 		* **player_StandingOnObject_Index**: Returns the object index you're standing on. Returns NO_VALUE if you're not standing on any object.
 		* **player_StandingOnObject_<Functions>**: Example (see /servervariablelist for objects): player_StandingOnObject_Model, player_StandingOnObject_Pos_x, etc.. Returns the object you're standing on. Returns NO_VALUE if you're not standing on any object.
 		
 		* **player_State**: Displays the state of the player. ID 0 = Doing nothing. 1 = OnFoot. 2 = Aim. 3 = Driver. 4 = Passenger. 5 = Enter vehicle. 6 = Enter Passenger. 7 = Exit vehicle. 8 = not spawned.
 		* **player_Typing**: Displays the text true if a player is typing, otherwise false.
 		
 		* **player_Team**: Display the team id of the player. Use /teamids to see a list of teams.
 		
 
 		* **player_Vehicle**: Displays the text: IN_VEHICLE if the player is in a vehicle, ON_FOOT if the player is not in a vehicle.
 		
 		* **player_Vehicle_Index**: Returns the index of vehicle the player is in. If the player is not in a property vehicle it returns NO_VALUE.
 		* **player_Vehicle_<Functions>**: Example (see /servervariablelist for vehicles): player_Vehicle_Model, player_Vehicle_Pos_x, etc... The only difference is that this command returns values for the players vehicle that he is in and NO_VALUE if the player is not in a vehicle.
 
 		
 
 
 		* **player_WantedLevel**: Displays the wanted level of the player from 0-6.
 		* **player_Weapon**: Displays what weapon ID the player is currently using.
 		
 		* **player_World**: Displays what world ID the player is in.
 		
 
 
 		* **player_Name_Colored**: Displays the name of the player who enters the pickup in his team color similar to server messages.
 
 		* **command_Argument_Text**: Returns the command text of the latest thing entered in /p. If you enter /p say hello test test, the command text will be: hello test test. If you enter just /p say, the command text will be: NO_VALUE.
 	
 		* **command_Argument_<Number>**: Returns a specific argument of the command. If you enter: /p get test. command_argument_0 = get. command_argument_1 = test. Everything else will be in this case NO_VALUE.
 		
 		* **command_User_<player variable>**: This command allows you return variables of the latest player who typed a /p command. Recommended uses is with /p. Example: command_user_name_colored returns the colored name of the command user!
 	
 
 		* **player_Index**: Is the index of the player in the property starting from 0. If a player rejoins the property he will be assigned a different index. The index counting reset (start from 0 again) when all players leave the property. The variable can also display the value -1, but that should not be possible unless the player entered the property using /setworld or other administrative commands.
 		
 		* **player_<player ID>_<player Variable N ame>**: This command allows you to execute the same functions as above but with a different player ID than the person entering the pickup. Example: player_0_Name displays the name of player with ID 0!
 		* **player2_<player Index>_<player Variable Name>**: Same as the one above but uses player_index instead of player_id !
 		* **player@/<player ID/Variable Name>/<player Variable Name>**: This function allows you to get a variable value from a player like for example: player_health, var_IsHeDumb (a custom variable from /addplayervariablepickup), using his name, ID or a variable that stores the ID/name. Examples: player@var_player/player_health or player@var_player/var_test. Note: You can also do: player@var_player/health and the script will assume you want player_ by default!
 		* **player2@/<player Index/Variable Name>/<player Variable Name>**: This function works just like the one above but it uses player_index instead of player_id. It also allows you to use a player's name or part of his name! 
 		* **player_random_<player Variable Name>**: Allows you get values from a random player in your property. Returns NO_VALUE if no player is found. For example: $player_random_name$ will display a random name of a player in your property. A good usage: /addvariablepickup var_killer $random_player_name$ to save the name of a killer that is randomly selected so you can then use player@var_killer/<player_variable> to get any information about the killer.
 		* **player_cond@/<Argument 1>/<Argument 2>/<Argument 3>/../<Argument n-1>/<Argument n>**: The usage of this command is extremely advanced ignore it unless you want to know how to select a random player based on a certain condition. If you've used /changepickupcondition this command basically selects the name of a random player in the property in the same syntax as cond@ from /servervariablelist. The command returns NO_VALUE if it can not find a player that meets the condition. Usage of this command is recommended with player@ or to check if there exists ONE player that meets a certain condition for example if you want to do a message saying everyone is dead. You could add the /changepickupcondition <Pickup Index> player_cond@player_isspawned/==/true == NO_VALUE.
 	