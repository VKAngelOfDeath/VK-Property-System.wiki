* [Variable Function List](Variable-Function-List)

---

## Syntax

`Pickup@/<Pickup Index>/<Pickup Variable Name>`

---

## Description

This function allows you to get the value of variables starting with Pickup\_\<Pickup Index\> by putting a variable instead of a number into \<Pickup Index\> of the Pickup@ function.

A list of Pickup variables can be found here: [Pickup Variable Name List](Variable-Name-List#pickup-variables)

---

## Usage
Displaying the model of all Pickups between index 0 to 99 using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup Pickup Index: $server_i$. Model: $Pickup@/server_i/Model$.`

Creating the /addforpickup to enter the pickup for all server_i values between 0 to 99.

`/addforpickup 0 99 <Message pickup Index>`


---


## Condition Examples
Adding Condition using [/changepickupcondition](/changepickupcondition).

A condition that an Pickup with an index stored inside the var_model variable must have the model ID 130 to enter the pickup with index \<Pickup Index\>.

`/changepickupcondition <Pickup Index> Pickup@/var_model/Model == 130`