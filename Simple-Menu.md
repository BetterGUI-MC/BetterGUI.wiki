> Keyword: `simple`
## Info
* This is the default menu type of the menu
* It contains all kind of icons and, of course, some background settings (more than Dummy Menu)
* You need to define the slot of all icons.
* There is one special icon, the `default-icon`, which will fill all empty slots of the inventory
## Format
```yaml
# Settings
menu-settings:
  menu-type: simple # Optional, This is the default type
  <setting1>
  <setting2>
  ...

# Default icon
# 
# OPTIONAL
default-icon:
  <icon_properties>
  ...
  <item_properties>
  ...

# Icons
...
```
## Available settings
* ``name``: Define the display name of the inventory
* ``inventory-type``: Define the type of the inventory
  * List of type: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/InventoryType.html
* ``rows``: Define the rows of the inventory, if the inventory type is CHEST
* ``permission``: Define the permission needed to open the menu
* ``command``: The commands to open the menu
* ``open-action``: The commands executed when opening the menu
* ``close-action``: The commands executed when closing the menu
* ``auto-refresh``: How long (in ticks) it takes to refresh the menu
* ``view-requirement``: Requirements to open the menu
  * It's similar to `view-requirement` in `Icon Properties`
  * You can look at the format and examples here: https://github.com/BetterGUI-MC/BetterGUI/wiki/Icon-Properties#view-requirement
* `close-requirement`: Similar to `view-requirement`, but for closing the menu
* `variable`: A bunch of user-defined variables that can be used in all the icons in the menu
  * You can look at the format and examples here: https://github.com/BetterGUI-MC/BetterGUI/wiki/Icon-Properties#variable
* `clone-icon`: Whether it'll clone the icons for every slot
* `check-only-on-creation`: Whether the `view-requirement` should be checked only on creation or after every refresh.
## Example
```yaml
# Menu settings
menu-settings:
  menu-type: simple # Optional. Will take the default type if not set
  rows: 1
  auto-refresh: 10
  name: '&c&lTest'
  command: menu
  open-action:
  - "tell: &eYou opened the example menu"

# List Icon
test-list:
  position-x: 1
  type: list
  child:
    test:
      command:
      - 'give-money: 100'
      view-requirement:
        condition:
          value: '{money} < 100'
          message: ''
      name: '&cClick here'
      Lore:
      - '&eYour Money: &f{money_formatted}'
      id: dirt
      aMOunt: 2
    test2:
      command:
      - 'give-money: 100'
      - 'condition: {money} > 300'
      - 'tell: &cYou greedy'
      - 'console: eco set {player} 0'
      name: '&bNow you are rich'
      Lore:
      - '&eYour Money: &f{money_formatted}'
      id: diamond

# Simple Icon
test-flag:
  position-x: 3
  id: diamond_sword
  name: '&cJust A Sword'
  enchant:
  - UNBREAKING, 1
  - DAMAGE_ALL, 4
  hide-attributes: false
  unbreakable: true

# Simple Icon
random:
  id: clock
  name: '&dRandom'
  position-x: 4
  lore:
  - 'Number: {random_2:3}'

# Simple Icon
test-damage:
  position-x: 5
  id: diamond_sword
  name: '&cJust A Sword (Old)'
  enchant:
  - UNBREAKING, 1
  - DAMAGE_ALL, 4
  damage: 1000

# Simple Icon
test-item-requirement:
  position-x: 6
  id: diamond_sword
  name: '&cItem Requirement'
  command:
    LEFT:
    - 'give: test1'
    RIGHT:
    - 'tell: &aThank you for paying back'
  click-requirement:
    RIGHT:
      item:
        value: test1:false
        command:
        - 'tell: &cYou need a sword'
        - 'give: test1'
        - 'tell: &c Here'
```