
---

## Vehicle Variables

* **Vehicle_GetCount**: Displays the number of Vehicles inside your property.
* **Vehicle_Max_Index**: Displays the maximum index for all the Vehicles, which is basically the Count value minus 1.
		case 4: return "[#ffff00]Vehicle_<Vehicle Index>_Color1/Colour1[#FFFFFF]: Displays the color ID 1 for the vehicle. Colour1 is also a valid if you prefer to spell it like it's done in VC-MP squirrel.";
		case 5: return "[#ffff00]Vehicle_<Vehicle Index>_Color2/Colour2[#FFFFFF]: Displays the color ID 2 for the vehicle. Colour2 is also a valid if you prefer to spell it like it's done in VC-MP squirrel.";
		case 6: return "[#ffff00]Vehicle_<Vehicle Index>_Driver[#FFFFFF]: Displays the name of the driver of the vehicle or NO_DRIVER if there is no driver.";
		case 7: return "[#ffff00]Vehicle_<Vehicle Index>_EulerAngle_<x,y,z>[#FFFFFF]: Displays the euler angle of the vehicle. The z angle here in almost all cases is the one of interest. Angel puts EulerAngle_z to player_Angle in /setpropvehpos so that's a good idea how to make rotations based on players.";
		case 8: return "[#ffff00]Vehicle_<Vehicle Index>_EulerSpawnAngle_<x,y,z>[#FFFFFF]: Displays the euler spawn angle of the vehicle. Works similar to EulerAngle, but this is the angle in which your vehicle spawns!";
		case 9: return "[#ffff00]Vehicle_<Vehicle Index>_GetOccupant_0[#FFFFFF]: Displays the name of the driver or NO_OCCUPANT if there is no one!";
		case 10: return "[#ffff00]Vehicle_<Vehicle Index>_GetOccupant_1[#FFFFFF]: Displays the name of the person sitting next to the driver or NO_OCCUPANT if there is no one!";
		case 11: return "[#ffff00]Vehicle_<Vehicle Index>_GetOccupant_2[#FFFFFF]: Displays the name of the person sitting behind the driver or NO_OCCUPANT if there is no one!";
		case 12: return "[#ffff00]Vehicle_<Vehicle Index>_GetOccupant_3[#FFFFFF]: Displays the name of the person sitting behind and to the right of the driver or NO_OCCUPANT if there is no one!";
		case 13: return "[#ffff00]Vehicle_<Vehicle Index>_Health[#FFFFFF]: Displays the health of the vehicle. Vehicle health are from 0 to 1000 unlike players!";
		case 14: return "[#ffff00]Vehicle_<Vehicle Index>_Immunity[#FFFFFF]: Displays the immunity of the vehicle. Check /addvehimmunitypickup for a list of immunity IDs.";
		case 15: return "[#ffff00]Vehicle_<Vehicle Index>_Index[#FFFFFF]: Displays the index of the vehicle. Kinda pointless in this context but in player_vehicle_index it can be useful see /playervariables for that.";
		case 16: return "[#ffff00]Vehicle_<Vehicle Index>_IsGhost[#FFFFFF]: Displays the true if /setpropvehghost is active, displays false otherwise.";
		case 17: return "[#ffff00]Vehicle_<Vehicle Index>_Locked[#FFFFFF]: Displays the true if the vehicle is locked, displays false otherwise.";
		case 18: return "[#ffff00]Vehicle_<Vehicle Index>_Model[#FFFFFF]: Displays the model of the vehicle.";
		case 19: return "[#ffff00]Vehicle_<Vehicle Index>_SpawnPos_<x,y,z>[#FFFFFF]: Displays the spawn position of the vehicle in each coordinate.";
		case 20: return "[#ffff00]Vehicle_<Vehicle Index>_Speed_<x,y,z>[#FFFFFF]: Displays the speed of the vehicle in each coordinate.";
		case 21: return "[#ffff00]Vehicle_<Vehicle Index>_Pos_<x,y,z>[#FFFFFF]: Displays the position of the vehicle in each coordinate. ";
		case 22: return "[#ffff00]Vehicle@<Vehicle Index/Variable>/<Vehicle Variable>[#FFFFFF]: This function allows you to execute the variables starting with Vehicle_<Vehicle Index> with a variable for your vehicle index!. Example: Vehicle@var_vehicle/health or Vehicle@var_vehicle/vehicle_health displays the health of vehicle with index var_vehicle that you define with /addvariablepickup. The function shows in /debugmode! \n";
		
---