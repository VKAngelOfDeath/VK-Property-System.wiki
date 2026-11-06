# Syntax

`Concat@/<Text or Variable Name>/<Separator>/<Item 1>/.../<Item N>`

---

# Description

Concatenates multiple strings or variable values, placing the chosen separator between each item.

---

# Example 1 - Simple example

Using a Message Pickup to display the result.

`/addmsgpickup $concat@/Angel/ /Rules$`

Returns:

`Angel Rules`

The space separator is placed between the two items.

---

# Example 2 - Custom separator

Using a Message Pickup to display the result.

`/addmsgpickup $concat@/Angel/-/Rules/Test$`

Returns:

`Angel-Rules-Test`

The "-" separator is placed between each item.

---

# Example 3 - Variable example

Using Variable Pickups to define the values.

`/addvariablepickup first_name Angel`

`/addvariablepickup last_name Rules`

Using a Message Pickup to display the result.

`/addmsgpickup $concat@/first_name/ /last_name$`

Returns:

`Angel Rules`

The values of first_name and last_name are combined using a space separator.