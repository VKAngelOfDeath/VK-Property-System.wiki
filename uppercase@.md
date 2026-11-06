# Syntax

`Uppercase@<Text or Variable Name>`

---

# Description

Converts the text or variable value to uppercase.

---

# Example 1 - Simple example

Using a Message Pickup to display the result.

`/addmsgpickup $uppercase@Vice City Multiplayer$`

Returns:

`VICE CITY MULTIPLAYER`

All lowercase letters are converted to uppercase.

---

# Example 2 - Mixed case text

Using a Message Pickup to display the result.

`/addmsgpickup $uppercase@ViCe CiTy MuLtIpLaYeR 1337$`

Returns:

`VICE CITY MULTIPLAYER 1337`

All lowercase letters are converted to uppercase. Characters that are already uppercase, as well as numbers and symbols, remain unchanged.

---

# Example 3 - Variable example

Using a Variable Pickup to define a value.

`/addvariablepickup var_server_name Vice City Multiplayer`

Using a Message Pickup to display the result.

`/addmsgpickup $uppercase@var_server_name$`

Returns:

`VICE CITY MULTIPLAYER`

The value of var_server_name is converted to uppercase before being returned.