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
### Cooldown
> Slow down the click spam, give the player time to break
* **Keyword**: `cooldown`
* **Value Type**: `Number (in seconds)`
* **Note**
  * Variables added when using this property
    * `{<clicktype>_cooldown}` or `{default_cooldown}`: The cooldown in seconds
    * `{<clicktype>_cooldown_s}` or `{default_cooldown_s}`: The cooldown in seconds
    * `{<clicktype>_cooldown_m}` or `{default_cooldown_m}` : The cooldown in minutes
    * `{<clicktype>_cooldown_h}` or `{default_cooldown_h}` : The cooldown in hours
* **Format**
```yaml
# Simple
cooldown:
  # The cooldown for each click type
  <click_type1>: <value>
  <click_type2>: <value>
  <click_type3>: <value>
  ...

  # This cooldown applies to any click type
  # Optional, if you don't need this
  DEFAULT: <value>

# Advanced
cooldown:
  # The cooldown for each click type
  <click_type1>:
    value: <value>
    command:
    - command1
    - command2
    ...
  <click_type2>:
    value: <value>
    command:
    - command1
    - command2
    ...
  ...

  # This cooldown applies to any click type
  # Optional, if you don't need this
  DEFAULT:
    value: <value>
    command:
    - command1
    - command2
    ...
```
* **Note**
  * List of Click Type: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/ClickType.html
  * For MESSAGE, You can use `{cooldown}` and `{cooldown_second}` variables as the time left
* **Example**
```yaml
# 3 seconds for any clicktypes
cooldown:
  DEFAULT: 3

# 2 seconds for left click, 5 seconds for right click
cooldown:
  LEFT: 2
  RIGHT: 5

# A advanced cooldown
cooldown:
  LEFT:
    value: 10
    command: "tell: &cCalm down"
  RIGHT:
    value: 20
    command: "tell: &cCalm down"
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
# Simple
click-requirement:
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

# Advanced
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
* **Example**
```yaml
# Simple
click-requirement:
  test:
    level: 10
    permission: my.permission

# Advanced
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