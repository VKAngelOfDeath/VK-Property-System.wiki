Examples: value@var\_test\_/var\_index/\_test assuming var\_index = 5. Gives you the value of var\_test\_5\_test. Useful for arrays. 

* [Variable Function List](Variable-Function-List)

---

## Syntax

`Value@<Text 1>/<Text 2>/.../<Text n>`

---

## Description

Gets the value of the variable name formed by the texts. If a variable name is put into \<Text 2\> to \<Text n\>, the function will take the variable value of it. 

---

## Example 1 - Simple example. 

Using a [Message Pickup](Property-Commands#message-pickups) to display the result.

`/addmsgpickup $value@var_test/5/_test]$`

Gives the variable value of **var_test5_test**.

For this simple case that does not involve any variables 

`/addmsgpickup $var_test5_test$`

---

## Example 2 - Variable example

Using a [Variable Pickup](Property-Commands#variable-pickups) to add a variable pickup.

`/addvariablepickup var_test AngelRules`

Now by entering the variable pickup and Using a [Message Pickup](Property-Commands#message-pickups), the result can be displayed with:

`/addmsgpickup $value@var_test/5/_/var_test/_1337$`

Which will give the variable value of **var_test5_AngelRules_1337**.


---

## Example 3 - Arrays

Defining the variables var_test[0] to var_test[10] as 10.

`/addvariablepickup var_test[$server_i$] 10`

Creating an /addforpickup to trigger the variable pickup 10 times with a value of server_i starting from 0 and ending at 10.

`/addforpickup 0 10 <Variable Pickup Index>`

Now we have the values of var_test[0] to var_test[10] set to 10.

Next we use value@ to display the value of var_test[0] to var_test[10]

`/addmsgpickup Value of var_test[$server_i$]: $value@var_test/var_test/[/server_i/]$`

Which will send 10 messages displaying the value of var_test[0] to var_test[10].


