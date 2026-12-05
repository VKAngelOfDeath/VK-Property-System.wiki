* [Variable Function List](Variable-Function-List)

---

## Syntax

`Cond@/<Argument 1>/<Argument 2>/<Argument 3>/../<Argument n-1>/<Argument n>`

---

## Description

This function is an alternative to /changepickupcondition. It gives the value **true** if a condition is true, otherwise it gives the value **false**. It was introduced to simplify complex condition ordering by allowing multiple conditions to be evaluated within a single expression. For background on the issue it solves, see [Condition Order (Advanced)](Property-Variables-Guide#condition-order-advanced).

---

## Use Cases

* For when you want to store the result of a condition into a variable
* For when you want to combine two conditions and create more advanced conditions that includes both OR and AND.

---

## Example 1 - Converting a /changepickupcondition to cond@

An example of condition is given below. 

`/changepickupcondition <Pickup Index> player_health <= 50 AND player_armour <= 20`

To convert it to cond@ we must remove every space from the condition and replace it with / to get it in a function format. 

`cond@player_health/<=/50/AND/player_armour/<=/20 == true`

---

## Example 2 - Combining two conditions

In this example we will use [player\_Has\_PropUpgrade\_\<ID\>](player_Has_PropUpgrade)

The first condition requires a player to have upgrade 1 and 2 to enter a pickup. 

`/changepickupcondition <Pickup Index> player_Has_PropUpgrade_1 == true AND player_Has_PropUpgrade_2 == true`

The second condition requires a player to have upgrade 3 and 4 to enter a pickup.

`/changepickupcondition <Pickup Index> player_Has_PropUpgrade_3 == true AND player_Has_PropUpgrade_4 == true`

Now if we want a condition where you either needs to have upgrade 1 and 2, or 3 and 4 the following condition would not work.

`(WRONG) /changepickupcondition <Pickup Index> player_Has_PropUpgrade_1 == true AND player_Has_PropUpgrade_2 == true OR player_Has_PropUpgrade_3 == true AND player_Has_PropUpgrade_4 == true`

Because it would not know which order to evaluate the AND and OR. Instead, we need to divide it up into two cond@ as follows

`/changepickupcondition <Pickup Index> cond@player_Has_PropUpgrade_1/==/true/AND/player_Has_PropUpgrade_2/==/true == true OR cond@player_Has_PropUpgrade_3/==/true/AND/player_Has_PropUpgrade_4/==/true == true`