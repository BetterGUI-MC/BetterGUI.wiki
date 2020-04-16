> Keyword: `args`
## Info
* This is a variation of Simple Menu
* The same format
* With support for command arguments as variables
## Available settings
* `min-args`: Minimum arguments to open the menu
* `min-args-action`: The commands executed when the arguments is lower than `min-args`
* `clear-args-on-close`: Whether the menu clears the stored arguments when the player closes the menu
* `args`: A list of arguments to register as variables `{arg_<name>}`
## Example
```yaml
menu-settings:
  menu-type: args
  inventory-type: HOPPER
  min-args: 1
  args:
  - xp
  name: "&c&lConfirmation (Give {arg_xp} XP)"
  
default-icon:
  id: gray stained glass pane
  name: " "
  
yes:
  name: "&aYes"
  slot: 0
  id: green stained glass pane
  command: 
  - "console: xp give {player} {arg_xp}"
  - back-menu

no:
  name: "&cNo"
  slot: 4
  id: red stained glass pane
  command:
  - back-menu
```