# Settings
## Name
The label of the rule. If left empty, it'll show the index number of the tab.

## JS Rule
You can set up your own custom rules with the JS Rule, like checking for actor types, items, effects, etc.

>Example: specific estimates for a set type (e.g. `actor.system.type === "undead"`), or creatures affected by an item/effect/feat, etc.

## Ignore Color
The Ignore Color option is a way to set up custom rules that will use the color logic of the next valid estimation for the token. Its use-case is for when a specific effect should take precedence over the current health state of the token.

> The only systems that have these by default are the D35E and PF1 systems.

# Hints
## No Estimate at 100%
Remove the estimate at 100% and leave the last estimate at 99% maximum.

## Rearranging Tabs
You don't need to rearrange the values when adding a new estimate to be in-between a range, they will get sorted automatically once you save the list.
