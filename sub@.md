* [Variable Function List](Variable-Function-List)

---

## Syntax

`sub@/<Start Value>/<Value 1>/../<Value n-1>/<Value n>`

---

## Description

Subtracts all the numbers you enter into the function from the start value. You can enter as many numbers as you want. If the value you enter is a variable name, the function will use the value of the variable in the addition. 

---

## Example 1 - 10-5

Using a [Message Pickup](Property-Commands#message-pickups) to display the result of 10-5.

`/addmsgpickup 10-5 = $sub@10/5$`

The result will be 5. 

---

## Example 2 - 10-5-4

Using a [Message Pickup](Property-Commands#message-pickups) to display the result of 10-5-4.

`/addmsgpickup 10-5-4 = $sub@10/5/4$`

The result will be 1. 

---

## Example 3 - Addition with a variable

Creating a variable using a [Variable Pickup](Property-Commands#variable-pickups) that gets increased by 1 every time someone enters/trigger the pickup.

`/addchangevariablepickup var_val1 1`

Using a [Message Pickup](Property-Commands#message-pickups) to display the result of 10-var_val1-1.

`/addmsgpickup 10+var_val1+1 = $add@10/var_val1/1$`

