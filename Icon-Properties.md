## Info
* _Icon Properties_ are properties that indicate some hidden features of the icon.
* Like _Item Properties_, It also follows this format:
```yaml
<icon>:
  <keyword_1>: <value1>
  <keyword_2>: <value2>
  ...
```
* Depend on the icon's type, It may support this properties or not
* Each property follows its own value settings, we will need to look further to understand it.
## Built-in Properties
### Close On Click
> Whether the menu will be closed when the icon is clicked
* **Keyword**: `close-on-click`
* **Value Type**: `true/false`
* **Example**
```yaml
close-on-click: true
```
***
### Variable
> Create icon-only variables
* **Keyword**: `variable` or `placeholder`
* **Value Type**: `String`
* **Format**
```yaml
variable:
  <variable1>: <value1>
  <variable2>: <value2>
  <variable3>: <value3>
  ...
```
* **Example**
```yaml
# Create {server} and {ip}
variable:
  server: "yourserver.com"
  ip: "123.213.112.221"
```
***
### View Requirement
> Create view requirements. If the player meet the requirements, he will see the icon
* **Keyword**: `view-requirement`
* **Format**
```yaml
view-requirement:
  <name1>:
    <requirement1>
    <requirement2>
    <requirement3>
    success-command: # Optional
    - command1
    - command2
  <name2>:
    <requirement1>
    <requirement2>
    <requirement3>
    success-command:
    - command1
    - command2
  ...
  fail-command: # Optional
  - command1
  - command2
```
* **Note**
  * How to create requirements: https://github.com/BetterGUI-MC/BetterGUI/wiki/Requirement-Types
* **Example**
```yaml
# View the icon if the level is higher than 50
view-requirement:
  test-level:
    level:
      value: 50
      take: false
  fail-command:
  - "tell: &cWork harder"
```
***
### Click Requirement
> Requirements when clicking
* **Keyword**: `click-requirement`
* **Format**
```yaml
click-requirement:
  <clicktype1>:
    <name1>:
      <requirement1>
      <requirement2>
      <requirement3>
      success-command: # Optional
      - command1
      - command2
    <name2>:
      <requirement1>
      <requirement2>
      <requirement3>
      success-command:
      - command1
      - command2
    ...
    fail-command: # Optional
    - command1
    - command2
  <clicktype2>:
    <name1>:
      <requirement1>
      <requirement2>
      <requirement3>
      success-command: # Optional
      - command1
      - command2
    <name2>:
      <requirement1>
      <requirement2>
      <requirement3>
      success-command:
      - command1
      - command2
    ...
    fail-command: # Optional
    - command1
    - command2
  ...

  # This applied for all click types
  DEFAULT:
    <name1>:
      <requirement1>
      <requirement2>
      <requirement3>
      success-command: # Optional
      - command1
      - command2
    <name2>:
      <requirement1>
      <requirement2>
      <requirement3>
      success-command:
      - command1
      - command2
    ...
    fail-command: # Optional
    - command1
    - command2
    ...
```
* **Note**
  * List of Click Type: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/ClickType.html
  * How to create requirements: https://github.com/BetterGUI-MC/BetterGUI/wiki/Requirement-Types
  * There are some requirement types that have built-in variables
  * You can get these values as variables by using the format `{<click_type>_<requirement_set>_<requirement_variable>}`
  * Example variable usage (in the example menu, the icon "advanced_cooldown")
    * `{left_test_cooldown}`
    * `{right_test_cooldown}`
* **Example**
```yaml
click-requirement:
  LEFT:
    test1:
      item: "stone"
      condition: "{money} > 10"
  RIGHT:
    test2:
      level: 10
  DEFAULT:
    test3:
      permission: "my.permission"
```
***
### Command
> Run command on clicked
* **Keyword**: `command`
* **Value Type**: `List Of String` (Support Variables)
* **Format**
```yaml
# Simple
command:
- "command1"
- "command2"
- "command3"
...

# Advanced
command:
  <clicktype1>:
  - "command1"
  - "command2"
  - "command3"
  ...

  <clicktype2>:
  - "command1"
  - "command2"
  - "command3"
  ...
  
  DEFAULT:
  - "command1"
  - "command2"
  - "command3"
  ...
```
* **Note**
  * Special commands: https://github.com/BetterGUI-MC/BetterGUI/wiki/Command-Types
* **Example**
```yaml
# Simple
command:
- "tell: &cHello World"
- "spawn"

# Advanced
command:
  LEFT:
  - "tell: &cYou left-clicked"
  RIGHT:
  - "tell: &cYou right-clicked"
  DEFAULT:
  - "tell: &cCan not identify the click"
```