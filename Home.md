Welcome to the Health Estimate wiki! In this wiki you will find detailed information on the specifics of the module for game masters and developers.

## FAQ
### How do I add the HP path of my system?
You need to input the path to the HP value of the actor object, if you're not sure what that is, it's better to ask around your system's own discord channel on FoundryVTT's discord.  

Example: assuming a system that has a `health` data path, you can input `actor.system.health`, `system.health` or just `health`.

### How do I get the skull icon to show automatically on tokens after they hit 0 HP?
The module does not do that. That is a display of the "Dead" state that detects when a token is marked as defeated in combat.

### How to hide the estimate from some characters?
Configure Controls > Health Estimate > Hide Estimates.  
Selected tokens get their estimates hidden. Rerun the keybind on the token to revert it.