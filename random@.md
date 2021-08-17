Similar to Random_<Value Start>_<Value End> but you put variable names into the function and use their value as <Value Start> and <Value End>.


* [Variable Function List](Variable-Function-List)

---

## Syntax

`Random_<Value Start>_<Value End>`

---

## Description

Similar to [Random\_\<Value Start\>\_\<Value End\>](random) but you put variable names into the function and use their value as \<Value Start\> and \<Value End\>. 

---

## Example 1 - Displaying a random pickup index

Using a [Message Pickup](Property-Commands#message-pickups) to display the result.

`/addmsgpickup Random pickup Index: $random@0/pickup_max_index`

The result will be between 0 to [Pickup_Max_Index](Variable-Name-List#pickup-variables)
