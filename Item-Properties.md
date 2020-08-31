## Info
* _Item Properties_ are properties that indicate the settings of the item that its icon presents.
* It follows this format:
```yaml
<icon>:
  <keyword_1>: <value1>
  <keyword_2>: <value2>
  ...
```
## Example
```yaml
test-damage:
  position-x: 5 # This is an icon property, we will talk about it later
  id: diamond_sword # This indicates the material
  name: '&cJust A Sword (Old)' # This indicates the display name of the item
```
***
## Built-in Properties
### Material
> Indicate the material of the item
* **Keyword**: `id`, `material`, `mat`
* **Value Type**: `String` (Variables allowed)
* **Final Value**: `Material`
* **Note**
  * List of Material: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
* **Example**: `id: diamond_sword`
***
### Raw Material
> Indicate the material of the item (Mainly used in modded servers)
* **Keyword**: `raw-id`, `raw-material`, `raw-mat`
* **Value Type**: `String` (Variables allowed)
* **Final Value**: `Material`
* **Note**
  * Unlike [Material](https://github.com/BetterGUI-MC/BetterGUI/wiki/Item-Properties#material), The Material List of this property depends on the version your server is using. It's also case-sensitive
  * You should check The Material List on the appropriate version to make this work.
* **Example**: `raw-id: DIAMOND_SWORD`
***
### Amount
> Indicate the visual amount of the item
* **Keyword**: `amount`
* **Value Type**: `Integer` or `String` (Variables and Expressions allowed)
* **Final Value**: `Integer`
* **Example**
```yaml
amount: 50
amount: "2 * 9 + 1"
```
***
### Name
> Indicate the display name of the item
* **Keyword**: `name`
* **Value Type**: `String` (Variables allowed)
* **Final Value**: `String`
* **Note**
  * Bukkit/Spigot will ignore any empty string
  * If you want to hide the display name, give it a space, a color code or whatever that is invisible to the menu.
* **Example**: 
```yaml
name: " " # Hide the display name

name: "&cTest"
```
***
### Lore
> Indicate the lore of the item
* **Keyword**: `lore`
* **Value Type**: `List Of String` (Variables allowed)
* **Final Value**: `List Of String`
* **Example**
```yaml
lore: 
- "Hello"
- "&cMy name is Banana"
```
***
### Enchantment
> Indicate the enchants of the item
* **Keyword**: `enchant` or `enchantment`
* **Value Type**: `List Of String` (Variables allowed)
* **Final Value**: `List Of Enchantment`
* **Note**
  * The value follows the format: `<enchantment>` or `<enchantment>, <level>`
  * List of Enchantment: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html
* **Example**
```yaml
enchant:
- "UNBREAKING"
- "DAMAGE_ALL, 4"
```
***
### Item Flag
> Add some flags to hide something from the item
* **Keyword**: `flag`, `item-flags` or `itemflag`
* **Value Type**: `List Of String`
* **Final Value**: `List Of Item Flags`
* **Note**
  * List of Item Flags: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html
* **Example**
```yaml
flag:
- HIDE_ENCHANTS
- HIDE_ATTRIBUTES
```
***
### Durability
> Indicate the damage bar of the item
* **Keyword**: `durability` or `damage`
* **Value Type**: `Integer` or `String` (Variables and Expressions allowed)
* **Final Value**: `Integer`
* **Note**
  * `0` means it's not damaged
  * The higher the value is, The lower the damage bar will be
* **Example**
```yaml
damage: 10
damage: "2 * 6 + 21"
```
***
### Skull
> Indicate the skull meta
* **Keyword**: `head`, `skull` or `skull-owner`
* **Value Type**: `String` (Variables allowed)
* **Final Value**: `String`
* **Note**
  * This supports Name, UUID, Base64 and URL
  * For URL, you should use the `textures.minecraft.net` URL for the best
* **Example**
```yaml
# Name
skull: "HSGamer"

# UUID
skull: "7acc67dc-8b84-4f8d-b7ad-ec81e758f5a1"

# URL
skull: "http://textures.minecraft.net/texture/617700e458b0c7460c88dbde7b98d3d7c80fe958b64cb79de1b4bb1f27d9080"

# Base64
skull: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNjE3NzAwZTQ1OGIwYzc0NjBjODhkYmRlN2I5OGQzZDdjODBmZTk1OGI2NGNiNzlkZTFiNGJiMWYyN2Q5MDgwIn19fQ=="
```
***
### NBT Data
> Indicate the NBT data of the item *([NBT API](https://www.spigotmc.org/resources/nbt-api.7939/) Required)*
* **Keyword**: `nbt` or `nbt-data`
* **Value Type**: `String` (Variables allowed)
* **Final Value**: `String` (JSON Format)
* **Example**
```yaml
nbt-data: '{display: {color: 8910400}}'
```
***
### Hide Attributes
> Hide all atributes *([NBT API](https://www.spigotmc.org/resources/nbt-api.7939/) Required)*
* **Keyword**: `hide-attributes`
* **Value Type**: `true/false`
* **Final Value**: `true/false`
* **Example**
```yaml
hide-attributes: true
```
***
### Unbreakable
> Make the item unbreakable *([NBT API](https://www.spigotmc.org/resources/nbt-api.7939/) Required)*
* **Keyword**: `unbreakable`
* **Value Type**: `true/false`
* **Final Value**: `true/false`
* **Example**
```yaml
unbreakable: true
```
***
### Potion Effect
> Indicate the effects of the potion
* **Keyword**: `potion` or `effect`
* **Value Type**: `List Of String` (Variables allowed)
* **Final Value**: `List Of Effects`
* **Note**
  * The value follows the format: `<effect>` or `<effect> <duration> <amplifier>`
  * List of Effects: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html
* **Example**
```yaml
effect:
- "SPEED"
- "WEAKNESS, 30, 1"
- "UNLUCK 100"
- "SLOW_FALLING 30 2"
```