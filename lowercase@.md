# Syntax

`Lowercase@<Text or Variable Name>`

---

# Description

Converts the text or variable value to lowercase.

---

# Example 1 - Simple example

Using a Message Pickup to display the result.

`/addmsgpickup $lowercase@Angel Rules$`

Returns:

`angel rules`

All uppercase letters are converted to lowercase.

---

# Example 2 - Mixed case text

Using a Message Pickup to display the result.

`/addmsgpickup $lowercase@AnGeL RuLeS 1337$`

Returns:

`angel rules 1337`

All uppercase letters are converted to lowercase. Characters that are already lowercase, as well as numbers and symbols, remain unchanged.

---

# Example 3 - Variable example

Using a Variable Pickup to define a value.

`/addvariablepickup var_gang_name AnGeL RuLeS`

Using a Message Pickup to display the result.

`/addmsgpickup $lowercase@var_gang_name$`

Returns:

`angel rules`

The value of var_gang_name is converted to lowercase before being returned.