## Info
* Icons are part of the menu, which represent the item and other elements (command, requirements,...)
* There are different types of icon.
* The plugin provides 4 built-in types of icon, each of them follows the different format
  * _Raw Icon_: `raw`
  * _Simple Icon_: `simple`
  * _Dummy Icon_: `dummy`
  * _Animated Icon_: `animated`
  * _List Icon_: `list`
* The default type is `simple`, which is _Simple Icon_ (can be changed in `config.yml`)
* You can use `type: <icon_type>` to change the type of the icon
  * `type: animated`
* General Format
```yaml
<icon>:
  # Optional
  # If you don't set this property, It will take the default one
  type: animated

  # This is the slot of the icon
  position-x: 1
  position-y: 2
  ...
```
# Slot
* There are 2 ways of setting the slot of the icon
  * Using `position-x: ` and `position-y: `
  * Using `slot: `
* **`position-x` and `position-y`**
  * The value starts from 1
  * Set slot based on the X and Y location on the inventory graph
  * Example
```yaml
# Create the icon in the location (2,1) , which is the 11th slot in the inventory
position-x: 2
position-y: 1
```
* **`slot`**
  * The value starts from 0
  * You can set multiple slots by writing the slots separated with comma `,`
  * You can also set a range of slots by using `<start_slot>-<end_slot>`
  * Example
```yaml
# Create the icon in the slot 5
slot: 5

# Create the icon in the slot 11 and 15
slot: "11, 15"

# Create the icon in the slot 2, 5, 7, 8, 9, 10
slot: "2, 5, 7-10"
```