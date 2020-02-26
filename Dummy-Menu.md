> Keyword: `dummy`
## Info
* This is the most basic menu type in this plugin.
* This menu contains some general `menu-settings` and `Dummy Icons`
* Icons in this menu don't require pre-defined slots, as they'll fill the menu slot-by-slot.
## Format
```yaml
# Settings
menu-settings:
  menu-type: dummy
  <setting1>
  <setting2>
  ...

# Dummy Icons
...
```
## Available settings
* ``name``: Define the display name of the inventory
* ``inventory-type``: Define the type of the inventory
  * List of type: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/InventoryType.html
* ``rows``: Define the rows of the inventory, if the inventory type is CHEST
* ``permission``: Define the permission needed to open the menu
## Example
```yaml
# Settings
menu-settings:
  name: "&cDummy Menu"
  inventory-type: CHEST
  rows: 5
  permission: "my.permission"

# Icons
sword:
  id: diamond_sword
  name: "&cA long sword"

dirt:
  id: dirt
  name: "&cThe poor one"
```