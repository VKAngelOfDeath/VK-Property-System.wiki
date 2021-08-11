* [Variable Function List](Variable-Function-List)

---

## Syntax

`Vehicle@/<Vehicle Index>/<Vehicle Variable Name>`

---

## Description

This function allows you to get the value of variables starting with Vehicle\_\<Vehicle Index\> by putting a variable instead of a number into \<Vehicle Index\> of the Vehicle@ function.

A list of Vehicle variables can be found here: [Vehicle Variable Name List](Variable-Name-List#vehicle-variables)

---

## Usage
Displaying the model of all Vehicles between index 0 to 99 using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup Vehicle Index: $server_i$. Model: $Vehicle@/server_i/Model$.`

Creating the /addforpickup to enter the pickup for all server_i values between 0 to 99.

`/addforpickup 0 99 <Message pickup Index>`


---


## Condition Examples
Adding Condition using [/changepickupcondition](/changepickupcondition).

A condition that an Vehicle with an index stored inside the var_model variable must have a model ID 130 to enter the pickup with index \<Pickup Index\>.

`/changepickupcondition <Pickup Index> Vehicle@/var_door_index/Model == 130`