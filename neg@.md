* [Variable Function List](Variable-Function-List)

---

## Syntax

`Neg@/<Value>`

---

## Description

Performs a multiplication of -1 on the value you enter into the command basically turning a negative number into a positive or a positive into a negative. If the value you enter is a variable name, the function will use the value of the variable in the addition. 

---

## Example 1 - -10

Using a [Message Pickup](Property-Commands#message-pickups) to display the result of -10*-1.

`/addmsgpickup -10*-1 = $neg@-10$`

The result will be 10. 

---

## Example 1 - 10

Using a [Message Pickup](Property-Commands#message-pickups) to display the result of 10*-1.

`/addmsgpickup 10*-1 = $neg@10$`

The result will be -10. 

---

## Example 3 - Neg with a variable

Creating a variable using a [Variable Pickup](Property-Commands#variable-pickups) that gets increased by 1 every time someone enters/trigger the pickup.

`/addchangevariablepickup var_val1 1`

Using a [Message Pickup](Property-Commands#message-pickups) to display the result of var_val1*-1.

`/addmsgpickup var_val1*-1 = $neg@var_val1$`

