* [Variable Name List](Variable-Name-List)
---

## Syntax

`/addnpcarmypickup <Model/Variable> <Health/Variable> <Damage/Variable> <Attack Type / Variable> <Amount/Variable> <Pickup Index/Variable>`

---

## Description

This command creates an army of NPCs that attacks the player who enters the pickup. When all NPCs die the \<Pickup Index\> is triggered. You can enter several of this pickups at the same time, but you can only create up to 75 NPCs in total. The \<Pickup Index\> has to be a player indepdent pickup to work. Only 1 pickup index can be triggered when all NPC die, the pickup index will be the <Pickup Index> defined by the /addnpcarmypickup that a player last entered. If you want multiple pickups to be triggered instead of just one follow the advice given in /setconvpickup using /addtriggerallpickup or /addrandomplayertriggerpickup. Try out /addnpcarmypickup2 if you want each NPC to attack a random player in the prop.

Use /addnpcremovearmypickup to remove the entire army when entering the pickup

You can track NPC kills using the `player_property_cash` variable. Enable `/setpropstats <Property ID> on` and `/setpropcashreward <Property ID> 1` to increase the player's property cash stats by 1 for each NPC killed through `/addnpcarmypickup`.

---

## Examples

Create army pickups that can be controlled through a custom command. 

`/addnpcarmypickup2 $command_argument_1$ $command_argument_2$ $command_argument_3$ $command_argument_4$ $command_argument_5$ $command_argument_6$`

`/changepickupcommand <Index> npcarmy2`

Use the command:
`(model, health, damage, attack id, amount, pickup)`

`/p npcarmy 8 5 1 1 75 71`
