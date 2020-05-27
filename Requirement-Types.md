> This is used to specify the requirements of the icons
## Usage
* **Simple**
```yaml
<keyword>: <value>
```
* **Advanced**
```yaml
<keyword>:
  value: <value>
  take: <true/false> # Whether the plugin take the required value from the player
```
* **Note**
  * In some requirement types, If the value type is `String` or `List Of String`, you can use expressions and/or variables on it, as long as it returns the appropriate final value.
* **Example**: Check if the level is higher, but don't take it.
```yaml
level:
  value: 50
  take: false
```
***
## Inverted Requirement
* Some types can be inverted (check if the player didn't meet the requirement) by adding the prefix "not-"
* Examples:
```yaml
# Check if the player doesn't have the permission "my.permission"
not-permission: "my.permission"
```
***
## Built-in Types
### Condition
* **Keyword**: `condition`
* **Value Type**: `String` or `List of String`
* **Final Value**: `True/False`
* **Default Take**: `false` (unusable)
* **Support Inverted**
* **Note**
  * List of supported operators and expressions: https://github.com/uklimaschewski/EvalEx#supported-operators
  * You can not use `==` to compare 2 strings, Here are some expressions for strings
    * `STREQ("s1", "s2")`  : `s1` matches `s2`
    * `STREQIC("s1", "s2")`: `s1` matches `s2` (case-insensitive)
    * `STRCT("s1", "s2")`  : `s1` contains `s2`
    * `STREDW("s1", "s2")` : `s1` ends with `s2`
    * `STRSTW("s1", "s2")` : `s1` starts with `s2`
    * `STRLEN("s1")`       : get the length of `s1`
* **Examples**
```yaml
# Check if the player's world is "world"
condition: "STREQ("{world}", "world")"

# Check if the money is higher than 100
condition: "{money} > 100"
```
***
### Level
* **Keyword**: `level`
* **Value Type**: `String` or `Integer`
* **Final Value**: `Integer`
* **Default Take**: `true`
* **Support Inverted**
* **Variable**: `require_levels`
* **Examples**
```yaml
level: 50

level:
  value: "100 * {money}"
  take: false
```
***
### Permission
* **Keyword**: `permission`
* **Value Type**: `String` or `List Of String`
* **Final Value**: `List Of String`
* **Default Take**: `false` (unusable)
* **Support Inverted**
* **Note**
  * You can add `-` before the value to negate the permission (check if the player don't have that permission)
  * Ex: `-my.negated.permission`
* **Examples**
```yaml
permission: "my.permission"

permission:
- "my.permission1"
- "-my.permission.i.should.not.have"
```
***
### Cooldown
* **Keyword**: `cooldown`
* **Value Type**: `String` or `Integer`
* **Final Value**: `Integer`
* **Default Take**: `true` (start the cooldown)
* **Variable**
  * `cooldown`
  * `cooldown_s` or `cooldown_seconds`
  * `cooldown_m` or `cooldown_minutes`
  * `cooldown_h` or `cooldown_hours`
* **Examples**
```yaml
cooldown: 60 # 60 seconds

cooldown: "{level} * 10" # level-based cooldown
```