# Syntax

`Dist@/<X1>/<Y1>/<X2>/<Y2>`

---

# Description

Calculates the Manhattan 2D distance between two points using the formula |X1 - X2| + |Y1 - Y2|. Returns 999999 if any value is invalid.

---

# Example 1 - Simple example

Using a Message Pickup to display the result.

`/addmsgpickup $dist@/100/200/150/250$`

Returns:

`100`

Distance calculation:

`|100 - 150| + |200 - 250|`

`50 + 50`

`100`

---

# Example 2 - Same X coordinate

Using a Message Pickup to display the result.

`/addmsgpickup $dist@/300/100/300/175$`

Returns:

`75`

Distance calculation:

`|300 - 300| + |100 - 175|`

`0 + 75`

`75`

---

# Example 3 - Variable example

Using Variable Pickups to define two locations.

`/addvariablepickup var_shop_x 500`

`/addvariablepickup var_shop_y 800`

Using a Message Pickup to calculate the distance from a fixed location.

`/addmsgpickup $dist@/450/750/var_shop_x/var_shop_y$`

Returns:

`100`

Distance calculation:

`|450 - 500| + |750 - 800|`

`50 + 50`

`100`