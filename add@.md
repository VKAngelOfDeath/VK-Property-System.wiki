* [Variable Function List](Variable-Function-List)

---

## Syntax

`Cond@/<Argument 1>/<Argument 2>/<Argument 3>/../<Argument n-1>/<Argument n>`

---

## Description

Gets the sum of all numbers you enter into the function. If the value you enter is a variable name, the function will use the value of the variable in the addition. 

---

## Example 1 - 10+5+1

Using a [Message Pickup](Property-Commands#message-pickups) to display the result of 10+5+1.

`/addmsgpickup 10+5+1 = $add@10/5/1`

---

## Example 2 - Addition with a variable

Creating a variable using a [Variable Pickup](Property-Commands#variable-pickups) that gets increased by 1 every time someone enters/trigger the pickup.

`/addchangevariablepickup var_val1 10`

Using a [Message Pickup](Property-Commands#message-pickups) to display the result of 10+var_val1+1.

`/addmsgpickup 10+5+1 = $add@10/var_val1/1`

