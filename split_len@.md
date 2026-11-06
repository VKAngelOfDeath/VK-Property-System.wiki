# Syntax

`Split_len@<Text/Variable Name>/<Separator(Optional)>`

---

# Description

Returns the total number of parts produced by split@. If a variable name is used, the variable value will be used. If no separator is provided, spaces are used as the separator.

---

# Example 1 - Simple example

Using a Message Pickup to display the result.

`/addmsgpickup $split_len@Angel Rules$`

Returns:

`2`

The text is split using spaces, producing the parts:

`Angel`

`Rules`

---

# Example 2 - Custom separator

Using a Message Pickup to display the result.

`/addmsgpickup $split_len@Angel-Rules-Test/-$`

Returns:

`3`

The text is split using the "-" separator, producing the parts:

`Angel`

`Rules`

`Test`