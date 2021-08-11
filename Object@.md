* [Variable Function List](Variable-Function-List)

---

## Syntax

`Object@/<Object Index>/<Object Variable Name>`

---

## Description

This function allows you to get the value of variables starting with Object\_\<Object Index\> by putting a variable instead of a number into \<Object Index\> of the Object@ function.

A list of Object variables can be found here: [Object Variable Name List](Variable-Name-List#object-variables)

---

## Usage
Displaying the model of all Objects between index 0 to 99 using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup Object Index: $server_i$. Model: $Object@/server_i/Model$.`

Creating the /addforpickup to enter the pickup for all server_i values between 0 to 99.

`/addforpickup 0 99 <Message pickup Index>`


---


## Condition Examples
Adding Condition using [/changepickupcondition](/changepickupcondition).

A condition that an Object with an index stored inside the var_door_index variable must have a model ID 311 to enter the pickup with index \<Pickup Index\>.

`/changepickupcondition <Pickup Index> Object@/var_boss_index/Model == 311`