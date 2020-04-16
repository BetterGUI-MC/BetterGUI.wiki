## Info
* A menu is a bunch of icons, with some background settings to make the menu look fabulous
* This plugin provides 2 built-in types of menu, each of them follows different format:
  * _Dummy Menu_ `dummy`
  * _Simple Menu_ `simple`
  * _Args Menu_ `args`
* The default type is `simple`, which is _Simple Menu_ (You can change it in `config.yml`)
* You may specify the menu type by using the property `menu-type` in `menu-settings`
```yaml
menu-settings:
  menu-type: <type>
  ...

# Icons
...
```
## Example
```yaml
# Menu settings
menu-settings:
  menu-type: simple # Optional. Will take the default type if not set
  rows: 1
  auto-refresh: 10
  name: '&c&lTest'
  command: menu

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

# List Icon
test-condition:
  position-x: 2
  type: list
  child:
    world:
      view-requirement:
        condition: STREQ("{world}", "world")
      name: '&aYou are in {world}'
      id: grass
    nether:
      view-requirement:
        condition: STREQ("{world}", "world_nether")
      name: '&aYou are in {world}'
      id: netherrack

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