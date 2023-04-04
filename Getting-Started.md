# FAQ
## How do I add the HP path of my system?
You need to input the path to the HP value of the actor object, if you're not sure what that is, it's better to ask around your system's own discord channel on FoundryVTT's discord.

The starting path needs to start with `actor.system`, e.g. `actor.system.hitPoints`.

## How do I get the skull icon to show automatically on tokens after they hit 0 HP?
This module does not do that, you need to set a token in combat as defeated, just as you would normally.

## How to hide the estimate from some characters?
Configure Controls > Health Estimate > Hide Estimates.  
Selected tokens get their estimates hidden. Rerun the keybind on the token to revert it.