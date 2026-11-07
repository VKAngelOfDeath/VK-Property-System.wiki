# Collectible Pickups

Collectible pickups are used to track items players discover and collect. Each collectible can only be collected once. When collected, a progress message is displayed showing how many collectibles of that type have been found.

---

# Commands

* **/addcollectiblepickup \<Item\> \<0/1\>**: Creates a collectible pickup for the specified item. `0` = resets when the property is emptied or exited, `1` = saved permanently.

* **/addresetcollectiblepickup \<Item\> \<0/1\>**: Resets collectible progress for the specified item. `0` = temporary collectibles, `1` = permanently saved collectibles.

---

# Generated Variables

Collectible pickups create:

`var_plrvar_collect_<Item>`

or

`var_saved_plrvar_collect_<Item>`

if Saved is set to `1`.

A unique variable is also generated for each collectible pickup:

`var_plrvar_collect_<Item>_<Pickup Index>_found`

or

`var_saved_plrvar_collect_<Item>_<Pickup Index>_found`

These variables are used to track whether a specific collectible has already been collected.

Use `/mypropplayervariables` to view the exact variable names.

---

# Using Conditions

The collection counter can be used with `/changepickupcondition` to require players to collect a certain number of items before accessing another pickup.

Example:

`/changepickupcondition <Pickup Index> var_plrvar_collect_coin >= 10`

This requires the player to collect at least 10 coins before entering the pickup.

If the collectible was created with Saved set to `1`, use:

`var_saved_plrvar_collect_coin`

instead.

---

# Resetting Collectibles

The easiest way to reset collectibles is with:

`/addresetcollectiblepickup <Item> <0/1>`

Alternatively, the generated variables can be removed manually using:

`/removeplayervar var_plrvar_collect_<Item>_<Pickup Index>_found`

`/removeplayervar var_saved_plrvar_collect_<Item>_<Pickup Index>_found`

`/removeplayervar var_plrvar_collect_<Item>`

`/removeplayervar var_saved_plrvar_collect_<Item>`

---

# Example

Creating 10 collectible coins.

`/addcollectiblepickup coin 0`

After collecting all 10 coins:

`var_plrvar_collect_coin`

will have the value:

`10`

This variable can then be used with conditions, messages, rewards, achievements, NPC dialogue, or any other system that supports variables.

---

# Notes

* The `<Item>` argument must be a single word. Use `_` instead of spaces if multiple words are needed.

* Permanently saved collectibles (`1`) require both `/setpropstats` and `/setpropstatssave` to be enabled.

* Use `/mypropplayervariables` to inspect collectible variables and verify they are working correctly.