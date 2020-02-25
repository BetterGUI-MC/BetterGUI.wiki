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
### Cooldown
> Slow down the click spam, give the player time to break
* **Keyword**: `cooldown`
* **Value Type**: `Number (in seconds)`
* **Format**
```yaml
cooldown:
  # The cooldown for each click type
  <click_type1>: <value>
  <click_type2>: <value>
  <click_type3>: <value>
  ...

  # This cooldown applies to any click type
  # Optional, if you don't need this
  DEFAULT: <value>

  # The message if the player is in cooldown
  # Optional
  MESSAGE: <message>
```
* **Note**
  * List of Click Type: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/ClickType.html
  * For MESSAGE, You can use `{cooldown}` and `{cooldown_second}` variables as the time left
* **Example**
```yaml
# 3 seconds for any clicktypes
cooldown:
  DEFAULT: 3
```
```yaml
# 2 seconds for left click, 5 seconds for right click, with a fancy message
cooldown:
  LEFT: 2
  RIGHT: 5
  MESSAGE: "&cChill out my friend! You need to wait {cooldown_second}"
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