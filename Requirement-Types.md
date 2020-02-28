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
  command: # Execute when the player didn't meet the requirement
  - command1
  - command2
  ...
  take: <true/false> # Whether the plugin take the required value from the player
```
* **Note**
  * In some requirement types, If the value type is `String` or `List Of String`, you can use expressions and/or variables on it, as long as it returns the appropriate final value.
* **Example**: Check if the level is higher. If not, send message. Otherwise, don't take it.
```yaml
  value: 50
level:
  command:
  - "tell: &cWork harder"
  take: false
```
***
## Built-in Types
### Condition
* **Keyword**: `condition`
* **Value Type**: `String` or `List of String`
* **Final Value**: `True/False`
* **Default Take**: `false` (unusable)
* **Note**
  * You can not use `"string1" == "string2"` to compare 2 strings. You have to use `STREQ("string1", "string2")` instead
* **Examples**
***
Check if the player's world is "world"
```yaml
condition: "STREQ("{world}", "world")"
```
Check if the money is higher than 100. If not, send the fail message
```yaml
condition:
  value: "{money} > 100"
  command:
  - "tell: &cYou don't have enough money"
```
***
***
### Level
* **Keyword**: `level`
* **Value Type**: `String` or `Integer`
* **Final Value**: `Integer`
* **Default Take**: `true`
* **Examples**
***
```yaml
level: 50
```
```yaml
level:
  value: "100 * {money}"
  take: false
```
***
***
### Permission
* **Keyword**: `permission`
* **Value Type**: `String` or `List Of String`
* **Final Value**: `List Of String`
* **Default Take**: `false` (unusable)
* **Note**
  * You can add `-` before the value to negate the permission (check if the player don't have that permission)
  * Ex: `-my.negated.permission`
* **Examples**
***
```yaml
permission: "my.permission"
```
```yaml
permission:
- "my.permission1"
- "-my.permission.i.should.not.have"
```
***