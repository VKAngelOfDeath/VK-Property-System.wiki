* [Variable Function List](Variable-Function-List)

---

## Syntax

`Pickup_<Pickup Index>_<Pickup Variable Name>`

---

## Description

Gets the variable values of a pickup with the Index you enter into the function. If the pickup index is not found the value NO_VALUE is given. 

---

## Pickup Variable List

A list of variable values can be found here: [Pickup Variable Name List](Variable-Name-List#pickup-variables)

By simply replacing **Pickup** with **Pickup_\<Pickup Index\>** like below:

* **Pickup\_\<Pickup Index\>\_Alpha**: Displays the alpha for the pickup that was entered.
* **Pickup\_\<Pickup Index\>\_Cash**: Displays /changepickupcash of a pickup. Default value: 0.
* **Pickup\_\<Pickup Index\>\_Command**: Displays /changepickupcommand of a pickup. Default value: NO\_VALUE.
* **Pickup\_\<Pickup Index\>\_Condition**: Displays /changepickupcondition of a pickup. Default value: NO\_VALUE.
* **Pickup\_\<Pickup Index\>\_Cooldown**: Displays /changepickupcooldown of a pickup. Default value: 0.
* **Pickup\_\<Pickup Index\>\_Count**: Displays /changepickupcount of a pickup. The value by default is -1
* **Pickup\_\<Pickup Index\>\_Delay**: Displays /changepickupdelay of a pickup. Default value: 0.
* **Pickup\_\<Pickup Index\>\_Index**: Displays the index for the pickup that was entered.
* **Pickup\_\<Pickup Index\>\_Key**: Displays the /changepickupkey for the pickup that was entered. Default value: 0.
* **Pickup\_\<Pickup Index\>\_Limit**: Displays the /changepickuplimit for the pickup that was entered. Default value: 0.
* **Pickup\_\<Pickup Index\>\_Level**: Displays the /changepickuplevel for the pickup that was entered. Default value: 0.
* **Pickup\_\<Pickup Index\>\_Locked**: Displays if the pickup is locked or not. Default value: 0.
* **Pickup\_\<Pickup Index\>\_Model**: Displays if the model of the pickup that was entered.
* **Pickup\_\<Pickup Index\>\_Pos\_\<x, y, z\>**: Displays the position of the Pickup in x, y, z.
* **Pickup\_\<Pickup Index\>\_State**: Displays if the /changepickupstate of the pickup that was entered. Default value: 0.
* **Pickup\_\<Pickup Index\>\_Upgrade**: Displays if the /changepickupupgrade of the pickup that was entered. Default value: 0.
* **Pickup\_\<Pickup Index\>\_Value**: Displays if the value stored inside your pickup what the value stores differ from pickup type to pickup type, but it's usually the thing you put into /add...pickup. There are 120+ types so if you need any details ask VK.Angel.OfDeath.

---

## Example

The model of a pickup with index 5 can be displayed using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup $pickup_5_model$`

 