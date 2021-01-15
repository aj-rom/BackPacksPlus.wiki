In order to use custom textures you must first find a head skin from [MineCraftHeads.com](https://minecraft-heads.com/custom-heads/search?searchword=backpack) and scroll down and copy the Minecraft URL section.

Ensure that all of these under the desired backpack are set to PLAYER_HEAD, and custom data is unset.

Next insert the desired textures link.
```Yaml
    Material: "PLAYER_HEAD"
    Texture: "http://textures.minecraft.net/texture/<YOURCUSTOMTEXTUREID>"
```
or

```Yaml
    Material: "CUSTOM"
    Texture: "http://textures.minecraft.net/texture/<YOURCUSTOMTEXTUREID>"
```
or

```Yaml
    Material: "SKULL"
    Texture: "http://textures.minecraft.net/texture/<YOURCUSTOMTEXTUREID>"
```