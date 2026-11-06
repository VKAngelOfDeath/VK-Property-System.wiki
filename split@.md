# Syntax

`Split@<Text/Variable Name>/<Number/Variable Name>/<Separator(Optional)>`

---

# Description

Splits text into multiple parts and returns the part at the specified index. If a variable name is used for the text or index parameter, the variable value will be used. If no separator is provided, spaces are used as the separator.

---

# Example 1 - Simple example

Using a Message Pickup to display the result.

`/addmsgpickup $split@Angel Rules/0$`

Returns:

`Angel`

Using:

`/addmsgpickup $split@Angel Rules/1$`

Returns:

`Rules`

---

# Example 2 - Custom separator

Using a Message Pickup to display the result.

`/addmsgpickup $split@Angel-Rules/0/-$`

Returns:

`Angel`

Using:

`/addmsgpickup $split@Angel-Rules/1/-$`

Returns:

`Rules`
