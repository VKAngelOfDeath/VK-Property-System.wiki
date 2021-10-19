* [Variable Function List](Variable-Function-List)

---

## Syntax

`Pickup@/<Pickup Index>/<Pickup Variable Name>`

---

## Description

This function is an alternative to [Pickup Variable Name List](Variable-Name-List#Pickup-variables) with one major difference: you can put a variable name into **\<Pickup Index\>** and **\<Pickup Variable Name\>**. If a variable name is put into the function, the value of the variable will be used. 

The function gives the value: NO_VALUE if a Pickup is not found inside the property. You can debug the function using: /debugmode 1-2.

---

## Pickup Index

The **\<Pickup Index\>** here is the index of the Pickup, which you can view by entering the Pickups with /propedit enabled. You can also put a variable name into the index. If you enter a variable name into the index the function will use the value of the variable name for the index. 

---

## Pickup Variable List

The **\<Pickup Variable Name\>** used for this function are the Pickup values found here: [Pickup Variable Name List](Variable-Name-List#Pickup-variables) but with the **Pickup\_** part removed. 

The variables names you can use are below: 
* **Alpha**
* **Cash**
* **Command**
* **Condition**
* **Cooldown**
* **Count**
* **Delay**
* **Index**
* **Key**
* **Limit**
* **Level**
* **Locked**
* **Model**
* **Pos\_\<x, y, z\>**
* **State**
* **Upgrade**:
* **Value**


---
## Example 1 - Displaying the model of a Pickup from a variable value

Adding a variable pickup with a value of 5 that has to be entered/trigger once.

`/addvariablepickup var_Pickup_index 5`

Displaying the health of the Pickup with index **var\_Pickup\_index** using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup Name of the Pickup: $Pickup@/var_Pickup_index/Model$.`


---
## Example 2 - Displaying the model of a range of Pickups
Displaying the model of all Pickups between index 0 to 50 using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup Pickup Index: $server_i$. Model: $Pickup@/server_i/Model$.`

Creating the /addforpickup to enter the pickup for all server_i values between 0 to 50.

`/addforpickup 0 50 <Message pickup Index>`

