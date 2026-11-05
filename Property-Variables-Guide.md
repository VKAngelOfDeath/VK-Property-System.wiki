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
	- [Creating Variables Through Commands](#creating-variables-through-commands)
	- [Viewing Custom Variables](#viewing-custom-variables)
	- [Removing Variables](#removing-variables)
- [Saving Variables](#saving-variables)
- [Variable Pickups](#variable-pickups)
	- [Creating Variables Through Pickups](#creating-variables-through-pickups)
	- [Removing Variables Through Pickups](#removing-variables-through-pickups)
	- [Changing Variable Values Through Pickups](#changing-variable-values-through-pickups)
- [Variable Conditions](#variable-conditions)
	- [Condition Types](#condition-types)
	- [Combining Conditions](#combining-conditions)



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

## Creating Variables Through Commands

Server Variables:

```
/editvar <Variable Name> <Value/Variable>
```

Player Variables:

```
/editplayervar <Variable Name> <Value/Variable>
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
/mypropplayervariables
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
/removeplayervar <Variable Name>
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

## Creating Variables Through Pickups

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

## Changing Variable Values Through Pickups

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

Every time the pickup is triggered:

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

The property system supports six condition types.

Use:

```
/conditionlist
```

to see all available condition types.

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
Health > 50 AND Armour > 50
```

requires both conditions to be true.

Example:

```
Health > 50 OR Armour > 50
```

requires only one condition to be true.

Avoid mixing AND and OR unless you fully understand how condition order works.

### Condition Order

Conditions are checked from left to right in the order they are entered.

This can affect the result when AND and OR are combined.

For complex conditions, create additional variables and use those variables in your final condition.

Scripter Note:

```
()
```

around conditions is not supported.

----

# Variable Functions

Variable functions are predefined variables that perform checks, calculations or other operations using one or more values or variables as input.

Functions can be found using:

```
/servervarlist
/playervarlist
```

or through the:

- Variable Function List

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


