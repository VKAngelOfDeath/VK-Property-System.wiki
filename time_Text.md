* [Variable Function List](Variable-Function-List)

---

## Syntax

`time_Text@<Seconds>`

---

## Description

This function takes the value \<Seconds\> and converts it into a text displaying how many days, hours, minutes and extra seconds you can turn it into.

If \<Time\> is a variable name, the function will use the variable value of it. 

---

## Example 1

Using a [Message Pickups](Property-Commands#message-pickups) to display the result.

`/addmsgpickup $time\_text@50$`

`/addmsgpickup $time\_text@62$`

`/addmsgpickup $time\_text@86470$`

The result will be in order: 

`"0 Days. 0 Hours. 0 Minutes. 50 Seconds."`

`"0 Days. 0 Hours. 1 Minutes. 2 Seconds."`

`"1 Days. 0 Hours. 1 Minutes. 10 Seconds."`

---

## Custom Format

If you're after a custom format to display this the 4 values: Days, Hours, Minutes and Seconds got their own function as follows:

* **time\_Days@\<Seconds\>**: Returns only the "Days" number in the above example.
* **time\_Hours@\<Seconds\>**: Returns only the "Hours" number in the above example. 
* **time\_Minutes@\<Seconds\>**: Returns only the "Minutes" number in the above example. 
* **time\_Seconds@\<Seconds\>**: Returns only the "Seconds" number in the above example. 


---

## Example 2

Using a [Message Pickups](Property-Commands#message-pickups) to display the result.

`/addmsgpickup DAY:HOUR:MINUTE:SECOND - $time\_Days@86470$:$time\_Hours@86470$:$time\_Minutes@86470$:$time\_Seconds@86470$`

The result will be:
"DAY:HOUR:MINUTE:SECOND - 1:0:1:10"

---
