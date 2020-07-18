> Keyword: `list`
## Info
* Here comes the advanced type, a list icon (or priority list, some may say)
* This is a special icon that contains multiple icons
* When the player open a menu including this icon, the plugin will check through all "child" icons top-down.
* If there is an icon that can be shown by the player, the plugin will show it.
## Other Nodes
* `keep-current-index`: Whether the icon keeps the current child icon on every refresh or checks all the child icons again
## Format
```yaml
<icon>:
  type: list
  child:
    <child_icon1>
    <child_icon2>
    <child_icon3>
    ...
  ...
```
## Example
```yaml
test-condition:
  position-x: 2
  type: list
  keep-current-index: true
  child:
    # Will be shown if the player is in "world"
    world:
      view-requirement:
        test-world:
          condition: STREQ("{world}", "world")
      name: '&aYou are in {world}'
      id: grass
    # Will be shown if the player is in "world_nether"
    nether:
      view-requirement:
        test-world:
          condition: STREQ("{world}", "world_nether")
      name: '&aYou are in {world}'
      id: netherrack
```