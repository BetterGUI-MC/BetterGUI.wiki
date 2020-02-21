## Install
1. Download the plugin
2. Copy/Cut the plugin and paste it to your "plugins" folder
3. Start the server to let it load
4. Stop the server
5. Make some configs and menus
6. Start the server and voila
***
## Add a menu
1. Go to the plugin folder and open the "menu" folder
2. Create a ".yml" file
3. Open the created file
4. Add some menu settings and icons
5. Save the file
6. Reload the plugin
7. Done

* Example of a menu
```yaml
# Menu settings
menu-settings:
  rows: 1
  auto-refresh: 10
  name: '&c&lTest'
  command: menu

# Icons
test-list: # This is a List Icon, We will talk about it later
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

random: # This is a Simple Icon, We will talk about it later
  id: clock
  name: '&dRandom'
  position-x: 4
  lore:
  - 'Number: {random_2:3}'

test-damage: # This is a Simple Icon, We will talk about it later
  position-x: 5
  id: diamond_sword
  name: '&cJust A Sword (Old)'
  enchant:
  - UNBREAKING, 1
  - DAMAGE_ALL, 4
  damage: 1000
```
***
## Add an addon
1. Download the adddon
2. Go to the plugin folder and open the "addon" folder
3. Copy/Cut the downloaded jar file and paste it to the folder
4. Reload the plugin
5. Done