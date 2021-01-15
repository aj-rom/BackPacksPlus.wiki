### BackPackLimiter - BETA
Allows you to limit the number of backpacks a player can carry in their inventory at once.
#### How to Enable
* Turn `General.BackPackLimiter.Enabled` to `true`
* Change `General.BackPackLimiter.Repeat`to your desired repeat interval, default _20 ticks_ = _1 second_
* View how to assign permissions to players for this [here](https://github.com/CoachLuck/BackPacksPlus/wiki/Permissions#backpacklimiter---beta).
### Default Settings
```Yaml
# Configuration Version - DO NOT CHANGE
Config-Version: 3

# Suppoted Languaged - https://github.com/CoachLuck/BackPacksPlus/tree/rework/src/main/resources/lang)
Languag: "en"

# Whether or not to check if the plugin is out of date
# Only checks once on startup
Check-For-Update: true
General:

  # Whether or not to limit the number of backpacks players can carry at once.
  # Requires Restart to take effect.
  BackPackLimiter:
    Enabled: false
    Repeat: 20
```