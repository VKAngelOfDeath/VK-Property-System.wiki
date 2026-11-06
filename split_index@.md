# Syntax

`Split_index@<Text/Variable Name>/<Separator(Optional)>`

---

# Description

Returns the highest valid index that can be used with split@. This value is equal to split_len@ minus 1 and can be useful when looping through all split values.

---

# Example 1 - Simple example

Using a Message Pickup to display the result.

`/addmsgpickup $split_index@Angel Rules$`

Returns:

`1`

The text is split using spaces, producing the following parts:

`Angel` (Index 0)

`Rules` (Index 1)

Since there are 2 parts, the highest valid index is 1.

---

# Example 2 - Custom separator

Using a Message Pickup to display the result.

`/addmsgpickup $split_index@Angel-Rules-Test/-$`

Returns:

`2`

The text is split using the "-" separator, producing the following parts:

`Angel` (Index 0)

`Rules` (Index 1)

`Test` (Index 2)

Since there are 3 parts, the highest valid index is 2.