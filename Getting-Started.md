# FAQ
## Generic System: How to add your own HP path?
You need to input the path to the HP value in the actor object. For example: `actor.data.data.hitPoints`.

## How to show the skull icon on tokens after they're dead automatically?
This module does not do that. If you really want that and are using D&D 5e, use [CUB's Triggler](https://imgur.com/a/8EixkB7).

Normally, HE only marks NPCs as dead if they were targetted by the Mark Dead macro.  
Here's how each setting changes the behavior:  
`NPCs die immediately` setting makes it also mark NPCs with 0 HP as dead (otherwise, they would be Unconscious, the last state by default).  
`Death State on Condition` setting makes it mark NPCs with the icon defined on `Death Marker` setting as dead (generally, its skull, but other systems might use a different icon).  
`Death State Name` is the text that will be shown for dead tokens.

## How to hide the estimate from some characters?
Compendium Packs > Health Estimate Macros > Hide Estimate.  
Selected tokens get their estimates hidden. Rerun the macro on the token to revert it.

## How to hide the estimate while out of combat
This is a hacky way to hide the first stage of health (Uninjured): on the `Stages` setting, erase the last stage name but leave the comma at the end. Example: setting Stages as `Bloodied,` would mean you wouldn't see any estimate before the target hit 50% (assuming Perfectionism setting is off).