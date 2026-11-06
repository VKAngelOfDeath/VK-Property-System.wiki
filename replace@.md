# Syntax

`Replace@/<Text or Variable Name>/<Search 1>/<Replace 1>/.../<Search N>/<Replace N>`

---

# Description

Performs search and replace on the given text or variable.

---

# Example 1 - Simple example

Using a Message Pickup to display the result.

`/addmsgpickup $replace@/Vice City Multiplayer/Multiplayer/MP$`

Returns:

`Vice City MP`

The text "Multiplayer" is replaced with "MP".

---

# Example 2 - Multiple replacements

Using a Message Pickup to display the result.

`/addmsgpickup $replace@/Vice City Multiplayer/Vice/VC/Multiplayer/MP$`

Returns:

`VC City MP`

The text "Vice" is replaced with "VC" and "Multiplayer" is replaced with "MP".

---

# Example 3 - Variable example

Using a Variable Pickup to define a value.

`/addvariablepickup var_server_name Vice City Multiplayer`

Using a Message Pickup to display the result.

`/addmsgpickup $replace@/var_server_name/Multiplayer/MP$`

Returns:

`Vice City MP`

The replacement is performed on the value of var_server_name before being returned.