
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