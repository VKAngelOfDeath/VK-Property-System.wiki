* [Variable Function List](Variable-Function-List)

---

## Syntax

`Object@/<Object Index>/<Object Variable Name>`

---

## Description

This function is an alternative to [Object Variable Name List](Variable-Name-List#Object-variables) with one major difference: you can put a variable name into **\<Object Index\>** and **\<Object Variable Name\>**. If a variable name is put into the function, the value of the variable will be used. 

The function gives the value: NO_VALUE if an Object is not found inside the property. You can debug the function using: /debugmode 1-2.

---

## Object Index

The **\<Object Index\>** here is the index of the object which you can get from shooting an object with /propedit enabled or through /objectcmds. You can also put a variable name into the index. If you enter a variable name into the index the function will use the value of the variable name for the index. 

---

## Object Variable List

The **\<Object Variable Name\>** used for this function are the Object values found here: [Object Variable Name List](Variable-Name-List#Object-variables) but with the **Object\_\<Object Index\>** part removed. 

The variables names you can use are below: 

* **Alpha**
* **Index**
* **Model**
* **Pos\_\<x,y,z\>**
* **RotationEuler\_\<x,y,z\>**


---
## Example 1 - Displaying the model of an Object from a variable value

Adding a variable pickup with a value of 5 that has to be entered/trigger once.

`/addvariablepickup var_Object_index 5`

Displaying the model of the Object with index **var\_Object\_index** using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup Name of the Object: $Object@/var_Object_index/Model$.`


---

## Example 2 - Displaying the health of a range of Objects
Displaying the models of all Objects between index 0 to 50 using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup Object Index: $server_i$. Health: $Object@/server_i/model$.`

Creating the /addforpickup to enter the pickup for all server_i values between 0 to 50.

`/addforpickup 0 50 <Message pickup Index>`

