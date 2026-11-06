# Syntax

`Dist2@/<X1>/<Y1>/<Z1>/<X2>/<Y2>/<Z2>`

---

# Description

Calculates the Manhattan 3D distance between two points using the formula |X1 - X2| + |Y1 - Y2| + |Z1 - Z2|. Returns 999999 if any value is invalid.

---

# Example 1 - Simple example

Using a Message Pickup to display the result.

`/addmsgpickup $dist2@/100/200/50/150/250/100$`

Returns:

`150`

Distance calculation:

`|100 - 150| + |200 - 250| + |50 - 100|`

`50 + 50 + 50`

`150`

---

# Example 2 - Same height

Using a Message Pickup to display the result.

`/addmsgpickup $dist2@/400/600/25/450/650/25$`

Returns:

`100`

Distance calculation:

`|400 - 450| + |600 - 650| + |25 - 25|`

`50 + 50 + 0`

`100`

Since both points have the same Z coordinate, only the X and Y differences contribute to the distance.

---

# Example 3 - Variable example

Using Variable Pickups to define a checkpoint location.

`/addvariablepickup var_checkpoint_x 1000`

`/addvariablepickup var_checkpoint_y 750`

`/addvariablepickup var_checkpoint_z 30`

Using a Message Pickup to calculate the distance from a player's current position.

`/addmsgpickup $dist2@/950/700/20/var_checkpoint_x/var_checkpoint_y/var_checkpoint_z$`

Returns:

`110`

Distance calculation:

`|950 - 1000| + |700 - 750| + |20 - 30|`

`50 + 50 + 10`

`110`

The values of var_checkpoint_x, var_checkpoint_y and var_checkpoint_z are used to calculate the distance.