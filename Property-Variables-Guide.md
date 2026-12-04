## Table of Contents

- [Introduction](#introduction)
- [Variables](#variables)
	- [What is a Variable?](#what-is-a-variable)
	- [Variable Types](#variable-types)
		- [Server Variables](#server-variables)
		- [Player Variables](#player-variables)
- [Finding Variables](#finding-variables)
- [Displaying Variables](#displaying-variables)
	- [Important Notes](#important-notes)
		- [Variable Name vs Variable](#variable-name-vs-variable)
		- [Variable Names Are Case Insensitive](#variable-names-are-case-insensitive)
- [Custom Variables](#custom-variables)
	- [Variable Naming Rules](#variable-naming-rules)
	- [Creating Variables Through Commands](#creating-and-editing-variables-through-commands)
	- [Viewing Custom Variables](#viewing-custom-variables)
	- [Removing Variables](#removing-variables)
- [Saving Variables](#saving-variables)
- [Variable Pickups](#variable-pickups)
	- [Creating and Editing Variables Through Pickups](#creating-and-editing-variables-through-pickups)
	- [Removing Variables Through Pickups](#removing-variables-through-pickups)
	- [Increasing and Decreasing Numeric Variable Through Pickups](#increasing-and-decreasing-numeric-variable-through-pickups)
- [Variable Conditions](#variable-conditions)
	- [Condition Types](#condition-types)
	- [Combining Conditions](#combining-conditions)
		- [Conditions](#conditions)
		- [Condition Order (Advanced)](#condition-order-advanced)
- [Debugging Variables & Conditions](#debugging-variables--conditions)
- [Variable Functions](#variable-functions)
- [Additional Commands](#additional-commands)
- [Links](#links)

## Introduction

The property variable system is a system that adds variables to properties through the pickup system. Variables are one of the most powerful features available in the property system. They allow property owners to store information, create custom logic, control pickup behavior, track player progress and build advanced interactive experiences.

Variables can be used to create unique minigames, stories, quests, scripts, roleplay systems, progression systems and much more. They can also simplify property editing by reducing the need to constantly create and modify pickups.

For many advanced property designs, variables are the feature that makes them possible.

----

# Variables

## What is a Variable?

A variable is a container that stores a value. This value can be a number or text.

Every variable has a unique variable name. The variable name is used whenever you want to read the value of the variable or write a new value into it.

For example:

```
Variable Name: player_health
Value: 100
```

In this case:

- `player_health` is the variable name.
- `100` is the value stored inside the variable.

----

## Variable Types

The property system supports two types of variables.

### Server Variables

Server variables store a single value for the entire property.

Example:

```
var_score = 100
```

Every player in the property sees and uses the same value.

### Player Variables

Player variables store a separate value for each player.

Example:

```
var_score_plrvar
```

Player A may have:

```
var_score_plrvar = 10
```

while Player B may have:

```
var_score_plrvar = 500
```

Both values exist independently of one another.

----

# Finding Variables

The property system contains a large number of predefined variables and functions.

Use the following commands to view the latest available variables directly in-game:

```
/servervarlist
/playervarlist
```

You can also use the following wiki pages:

- [Variable Name List](Variable-Name-List)
- [Variable Function List](Variable-Function-List)

The in-game commands always show the most up-to-date information and may contain entries that have not yet been documented on the wiki.

----

# Displaying Variables

One of the most common uses for variables is displaying their values.

To display a variable, place a `$` at the start and end of the variable name.

Example:

```
$player_name$
```

This can be used inside message pickups.

Example:

```
/addmsgpickup Hello $player_name$ welcome to the property
```

If a player named Test5 enters the pickup they would see:

```
Hello Test5 welcome to the property
```

Variables can be displayed anywhere a command supports variables.

----

## Important Notes

### Variable Name vs Variable

Some commands ask for a variable name.

Example:

```
player_name
```

Other commands ask for a variable.

Example:

```
$player_name$
```

The difference is simple:

- Variable Name = `player_name`
- Variable = `$player_name$`

Always check which format the command requires.

### Variable Names Are Case Insensitive

Variable names are case insensitive.

The following are treated exactly the same:

```
player_health
Player_Health
PLAYER_HEALTH
```

You are free to use whichever style you prefer.

----

# Custom Variables

In addition to the variables provided by the property system, property owners can create their own custom variables. Custom variables can be used to store any information needed by your property and can be read, displayed, modified and used inside pickups, conditions and variable functions (more details later).

## Variable Naming Rules

Custom variables must follow specific naming rules.

### Server Variables

All custom server variables must begin with:

```
var_
```

Valid examples:

```
var_score
var_level
var_reward
```

### Player Variables

All custom player variables must contain:

```
_plrvar
```

Valid examples:

```
var_score_plrvar
var_plrvar_score
var_saved_score_plrvar
```

All commands automatically enforce these naming rules.

----

## Creating and Editing Variables Through Commands

Server Variables:

```
/editvar <Variable Name> <Value/Variable>
```

Player Variables:

```
/editplayervar <Player Name> <Variable Name> <Value/Variable>
```

Example:

```
/editvar var_test 1
```

This creates or updates the variable:

```
var_test = 1
```

----

## Viewing Custom Variables

Use:

```
/mypropvariables
```

to view custom server variables.

Use:

```
/mypropplayervariables <Player Name>
```

to view custom player variables.

----

## Removing Variables

Server Variables:

```
/removevar <Variable Name>
```

Player Variables:

```
/removeplayervar <Player Name> <Variable Name>
```

Example:

```
/removevar var_test
```

This removes:

```
var_test
```

from the property.

----

# Saving Variables

By default, variables only exist while the property is loaded.

To make variables save permanently:

Enable property stats:

```
/setpropstats <Property ID> on
```

Enable stat saving:

```
/setpropstatssave <Property ID> on
```

Save the property:

```
/saveprop <Property ID>
```

Any variable beginning with:

```
var_saved
```

will now be saved permanently.

Examples:

```
var_saved_score
var_saved_level
var_saved_progress_plrvar
```

----

# Variable Pickups

Variable pickups automatically create, modify or remove variables when a player enters a pickup.

## Creating and Editing Variables Through Pickups

Server Variables:

```
/addvariablepickup <Variable Name> <Value/Variable>
```

Player Variables:

```
/addplayervariablepickup <Variable Name> <Value/Variable>
```

Example:

```
/addvariablepickup var_test 1
```

When a player enters the pickup:

```
var_test = 1
```

is created or updated.

----

## Removing Variables Through Pickups

Variables can be removed by assigning:

```
NO_VALUE
```

Example:

```
/addvariablepickup var_test NO_VALUE
```

This removes:

```
var_test
```

when the pickup is triggered.

----

## Increasing and Decreasing Numeric Variable Through Pickups
Changes a variable by adding or subtracting a value each time the pickup is triggered.

Server Variables:

```
/addchangevariablepickup <Variable Name> <Change/Variable>
```

Player Variables:

```
/addchangeplayervariablepickup <Variable Name> <Change/Variable>
```

Example:

```
/addchangevariablepickup var_score 1
```

Every time the pickup is triggered, var_score gets increased by 1:

```
var_score = var_score + 1
```

----

# Variable Conditions

Variable conditions are conditions that must be true before a pickup can be entered or triggered.

Conditions are assigned using:

```
/changepickupcondition <Pickup Index> <Conditions>
```

Example:

```
/changepickupcondition player_health > 90 AND player_armour < 100
```

This requires:

- Health greater than 90
- Armour less than 100

before the pickup can be triggered.

----

## Condition Types

The property system supports six condition types. Conditions compare the value on the left with the value on the right and determine whether a pickup can be entered or triggered.

### Equal To (==)

The value on the left must be exactly the same as the value on the right.

Examples (where $player_team$ is 1):

```txt
1 == 1
var_test == var_test
player_team == 1
```

### Not Equal To (!=)

The value on the left must not be the same as the value on the right.

Examples (where $player_team$ is not 1):

```txt
1 != 2
var_test != var_cheese
player_team != 1
```

### Greater Than (>)

The value on the left must be greater than the value on the right.

Examples:

```txt
3 > 1
100 > 50
player_health > 90
```

### Greater Than Or Equal To (>=)

The value on the left must be greater than or equal to the value on the right.

Examples (where $player_health$ is larger than or equal to 100):

```txt
3 >= 1
3 >= 3
player_health >= 100
```

### Less Than (<)

The value on the left must be less than the value on the right.

Examples (where $player_armour$ is less than 50):

```txt
1 < 3
25 < 100
player_armour < 50
```

### Less Than Or Equal To (<=)

The value on the left must be less than or equal to the value on the right.

Examples (where $player_armour$ is less than or equal to 100):

```txt
1 <= 3
1 <= 1
player_armour <= 100
```

You can use these condition types with both predefined variables and custom variables when creating pickup conditions.

Use:

```txt
/conditionlist
```

to view these condition types in-game.

----

## Combining Conditions

Conditions can be combined using:

```
AND
```

and

```
OR
```

Use:

```
/andorlist
```

for a detailed explanation.

### Conditions

Use AND if all conditions must be true.

Use OR if only one condition needs to be true.

Example:

```
player_Health > 50 AND player_Armour > 50
```

requires both conditions to be true (player health greater than 50 AND player_armour greater than 50).

Example:

```
player_Health > 50 OR player_Armour > 50
```

requires only one condition to be true (player health greater than 50 OR player_armour greater than 50).

Avoid mixing AND and OR unless you fully understand how condition order works.

### Condition Order (Advanced)

If you're new to the property system, it is recommended to avoid mixing AND and OR in the same condition. Simple conditions using only AND or only OR are usually much easier to understand.

For more advanced users, it is important to understand how condition order works when AND and OR are combined.

Conditions are checked from left to right in the exact order they are entered.

Example:

```txt
1 == 1 OR 1 == 2 AND 1 == 2
```

The first condition is:

```txt
1 == 1
```

This condition is:

```txt
true
```

because `1` is equal to `1`.

The condition now becomes:

```txt
true OR 1 == 2 AND 1 == 2
```

The next condition is:

```txt
1 == 2
```

This condition is:

```txt
false
```

because `1` is not equal to `2`.

The condition now becomes:

```txt
true OR false AND 1 == 2
```

The next condition is:

```txt
1 == 2
```

This condition is:

```txt
false
```

because `1` is not equal to `2`.

The condition now becomes:

```txt
true OR false AND false
```

Continuing from left to right:

```txt
true OR false
```

results in:

```txt
true
```

The condition now becomes:

```txt
true AND false
```

which results in:

```txt
false
```

Final result:

```txt
false
```

Some users might expect the result to be:

```txt
true
```

because they mentally group the condition as:

```txt
1 == 1 OR (1 == 2 AND 1 == 2)
```

However, conditions are never grouped automatically. The system simply starts at the left and works its way to the right until the entire condition has been processed.

Because of this, avoid mixing AND and OR unless you fully understand how the condition will be processed.

For complex conditions, consider breaking the logic into multiple pickups and custom variables.

For example, imagine you want a pickup to trigger if:

```txt
(var1 == 1 AND var2 == 2 AND var3 == 3)
OR
(var4 == 1 AND var5 == 2 AND var6 == 3)
```

In plain English, this means:

- The pickup should trigger if `var1`, `var2` and `var3` all match their required values.

OR

- The pickup should trigger if `var4`, `var5` and `var6` all match their required values.

Since `()` around conditions is not supported, one way to achieve this is to split the logic into multiple pickups.

Pickup 1 resets `var_group1`:

```txt
/addvariablepickup var_group1 0
```

Pickup 2 resets `var_group2`:

```txt
/addvariablepickup var_group2 0
```

Pickup 3 sets `var_group1` to `1` when the first group of conditions is true:

```txt
/addvariablepickup var_group1 1
/changepickupcondition <Pickup Index> var1 == 1 AND var2 == 2 AND var3 == 3
```

Pickup 4 sets `var_group2` to `1` when the second group of conditions is true:

```txt
/addvariablepickup var_group2 1
/changepickupcondition <Pickup Index> var4 == 1 AND var5 == 2 AND var6 == 3
```

The final pickup checks whether either group succeeded:

```txt
/addmsgpickup Condition is true
/changepickupcondition <Pickup Index> var_group1 == 1 OR var_group2 == 1
```

Finally, link the pickups together using:

```txt
/addtriggerpickup2 <Index List>
```

The pickups will then execute from top to bottom. If either condition group sets its variable to `1`, the final pickup condition becomes true and the message pickup will trigger.

Note: As of newer patches, [Cond@/\<Argument 1\>/\<Argument 2\>/\<Argument 3\>/../\<Argument n-1\>/\<Argument n\>](cond@) provides an alternative approach for evaluating multiple possible values or conditions within a single expression.

----

# Debugging Variables & Conditions

When creating variables, conditions and advanced pickup systems, debugging can help you understand why a pickup is or is not triggering.

Use:

```txt
/debugmode <Mode>
```

The property system supports three debug modes.

## Debug Mode 0

```txt
/debugmode 0
```

Debugging is disabled.

This is the default mode.

## Debug Mode 1

```txt
/debugmode 1
```

Debugging is enabled.

Information about pickups, variables and conditions will be displayed in the chat whenever a pickup is entered, triggered or activated through an `/autotriggerpickup`.

Use this mode when troubleshooting conditions, variable values or pickup logic.

## Debug Mode 2

```txt
/debugmode 2
```

This mode provides the same debugging information as Debug Mode 1 with the addition of `/autotriggerpickup` being temporarily disabled until debugging is turned off.

This makes debugging easier when many auto-trigger pickups are running and constantly printing messages to the chat.

```txt
/debugmode 0
```

This makes debugging easier when many auto-trigger pickups are running and constantly printing messages to the chat.

Use this mode when the amount of debugging information makes it difficult to follow what is happening.

----

# Variable Functions

Variable functions are predefined variables that perform checks, calculations or other operations using one or more values or variables as input.

Functions can be found using:

```
/servervarlist
/playervarlist
```

or through the:

- [Variable Function List](Variable-Function-List)

Most functions follow this format:

```
$FunctionName@Input1/Input2/...$
```

Example:

```
$add@var_test/var_test2$
```

This returns the result of:

```
var_test + var_test2
```

Functions can be used anywhere a variable is supported.

----

# Additional Commands

For a complete list of variable-related commands:

```
/varcmds
```

For a shorter in-game guide:

```
/varhelpshort
```

For the full in-game guide:

```
/varhelp
```
----

# Links
Check out the [Forum Property Variable Section](https://vkserver.forumotion.com/f100-property-variables) section for guides and documentation related to property variables.

> Note: Some guides may be outdated, so always verify information against the latest system version before implementing it.

