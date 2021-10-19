* [Variable Function List](Variable-Function-List)

---

## Syntax

`Vehicle@/<Vehicle Index>/<Vehicle Variable Name>`

---

## Description

This function is an alternative to [Vehicle Variable Name List](Variable-Name-List#Vehicle-variables) with one major difference: you can put a variable name into **\<Vehicle Index\>** and **\<Vehicle Variable Name\>**. If a variable name is put into the function, the value of the variable will be used. 

The function gives the value: NO_VALUE if a Vehicle is not found inside the property. You can debug the function using: /debugmode 1-2.

---

## Vehicle Index

The **\<Vehicle Index\>** here is the index of the Vehicle created by /buypropveh, which you can view by entering the vehicles created inside your property. You can also put a variable name into the index. If you enter a variable name into the index the function will use the value of the variable name for the index. 

---

## Vehicle Variable List

The **\<Vehicle Variable Name\>** used for this function are the Vehicle values found here: [Vehicle Variable Name List](Variable-Name-List#Vehicle-variables) but with the **Vehicle\_\<Vehicle Index\>** part removed. 

The variables names you can use are below: 

* **Color1/Colour1**
* **Color2/Colour2**
* **Driver**
* **EulerAngle\_\<x,y,z\>**
* **EulerSpawnAngle\_\<x,y,z\>**
* **GetOccupant\_0**
* **GetOccupant\_1**
* **GetOccupant\_2**
* **GetOccupant\_3**
* **Health**
* **Immunity**
* **Index**
* **IsGhost**
* **Locked**
* **Model**
* **SpawnPos\_\<x,y,z\>**
* **Speed\_\<x,y,z\>**
* **Pos\_\<x,y,z\>**

---
## Example 1 - Displaying the health of a Vehicle from a variable value

Adding a variable pickup with a value of 5 that has to be entered/trigger once.

`/addvariablepickup var_Vehicle_index 5`

Displaying the health of the Vehicle with index **var\_Vehicle\_index** using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup Name of the Vehicle: $Vehicle@/var_Vehicle_index/Health$.`


---
## Example 2 - Displaying the health of a range of Vehicles
Displaying the health of all Vehicles between index 0 to 50 using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup Vehicle Index: $server_i$. Health: $Vehicle@/server_i/Health$.`

Creating the /addforpickup to enter the pickup for all server_i values between 0 to 50.

`/addforpickup 0 50 <Message pickup Index>`

