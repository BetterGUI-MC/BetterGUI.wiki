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
* **Keyword**: `id`, `material`
* **Value Type**: `String` (Variables allowed)
* **Final Value**: `Material`
* **Note**
  * List of Material: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
* **Example**: `id: diamond_sword`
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