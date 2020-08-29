### Nestable BackPacks
Enable or disable backpacks being able to store into other backpacks
#### How to Enable/Disable
* Turn `General.NestableBackPack` to `true` or `false`
### BackPackLimiter - BETA
Allows you to limit the number of backpacks a player can carry in their inventory at once.
#### How to Enable
* Turn `General.BackPackLimiter.Enabled` to `true`
* Change `General.BackPackLimiter.Repeat`to your desired repeat interval, default _20 ticks_ = _1 second_
* View how to assign permissions to players for this [here](https://github.com/CoachLuck/BackPacksPlus/wiki/Permissions#backpacklimiter---beta).
### Default Settings
```Yaml
# Configuration Version - DO NOT CHANGE
Config-Version: 1

# Whether or not to check if the plugin is out of date
# Only checks once on startup
Check-For-Update: true
General:
  # Whether or not to allow backpacks to be stored within other backpacks.
  # Feel free to change this whenever and can be applied with /bpp reload
  NestableBackPack: true

  # Whether or not to limit the number of backpacks players can carry at once.
  # Requires Restart to take effect.
  BackPackLimiter:
    Enabled: false
    Repeat: 20

# Configuration Section for all BackPacks
BackPacks:
  Basic:
    # The name of the backpack
    Name: "&c&lBackPack+"

    # The title of the BackPack GUI
    Title: "&e&lBackPack"

    # The material of the backpack item
    Material: "PLAYER_HEAD"

    # The custom texture link to apply to the item - ONLY WORKS FOR `PLAYER_HEAD`
    Texture: "http://textures.minecraft.net/texture/8351e505989838e27287e7afbc7f97e796cab5f3598a76160c131c940d0c5"

    # Custom Model Data - Leave empty for custom textures
    CustomData:

    # The lore of the backpack
    Lore:
      - "&8&m                                      "
      - " &7Click me to open this &dBackPack"
      - "&8&m                                      "
    # Whether or not to make the backpack glow
    Enchanted: true
    
    # The permission to craft the backpack
    Permission: "backpack.basic"

    # The size of the backpack (Must be 9, 18, 27, 36, or 45)
    Size: 18

    # The Crafting Recipe for the BackPack
    Recipe:
      # The shape of the crafting table with items inside
      # Each letter can correspond to a different material defined under Recipe.Materials
      # To not use all spaces, choose some character `X`, and set the Material to AIR
      Shape:
        - "LLL"
        - "LCL"
        - "LLL"
      # The materials used in the crafting recipe
      Materials:
        # The corresponding letter used in the above recipe shape
        L:
          # The material to use
          Material: "LEATHER"
        C:
          Material: "CHEST"
  Advanced:
    Name: "&e&lAdvanced &c&lBackPack+"
    Title: "&e&lAdvanced&c&lBackPack"
    Material: "CLOCK"
    Texture: ""
    CustomData:
    Lore:
      - "&8&m                                      "
      - " &7Click me to open this &dBackPack"
      - "&8&m                                      "
    Enchanted: true
    Permission: "backpack.advanced"
    Size: 27
    Recipe:
      Shape:
        - "GGG"
        - "GCG"
        - "GGG"
      Materials:
        G:
          Material: "GOLD_BLOCK"
        C:
          Material: "CHEST"
  Mega:
    Name: "&b&lMega &c&lBackPack+"
    Title: "&b&lMega&c&lBackPack"
    Material: "PLAYER_HEAD"
    Texture: "http://textures.minecraft.net/texture/df70fab3246fe027ce0bba885a73c6e82d8ff8f358231e8461f956560cfa58f"
    CustomData:
    Lore:
      - "&8&m                                      "
      - " &7Click me to open this &dBackPack"
      - "&8&m                                      "
    Enchanted: true
    Permission: "backpack.mega"
    Size: 45
    Recipe:
      Shape:
        - "DDD"
        - "DCD"
        - "DDD"
      Materials:
        D:
          Material: "DIAMOND_BLOCK"
        C:
          Material: "CHEST"
```