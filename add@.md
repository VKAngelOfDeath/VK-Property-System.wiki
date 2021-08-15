* [Variable Function List](Variable-Function-List)

---

## Syntax

`Add@/<Value 1>/<Value 2>/../<Value n-1>/<Value n>`

---

## Description

Gets the sum of all numbers you enter into the function. You can enter as many numbers as you want. If the value you enter is a variable name, the function will use the value of the variable in the addition. 

---

## Example 1 - 10+5

Using a [Message Pickup](Property-Commands#message-pickups) to display the result of 10+5.

`/addmsgpickup 10+5 = $add@10/5$`

The result will be 15. 

---

## Example 2 - 10+5+4

Using a [Message Pickup](Property-Commands#message-pickups) to display the result of 10+5+4.

`/addmsgpickup 10+5+4 = $add@10/5/4$`

The result will be 19. 

---

## Example 3 - Addition with a variable

Creating a variable using a [Variable Pickup](Property-Commands#variable-pickups) that gets increased by 1 every time someone enters/trigger the pickup.

`/addchangevariablepickup var_val1 1`

Using a [Message Pickup](Property-Commands#message-pickups) to display the result of 10+var_val1+1.

`/addmsgpickup 10+var_val1+1 = $add@10/var_val1/1$`

