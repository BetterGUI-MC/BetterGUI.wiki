> Keyword: `simple`
# Info
* This is the basic type of this plugin, a simple icon with commands, cooldown, requirements and more
* This is the default type for all icons that don't have `type: ` property
* This allows all `Icon properties` and `Icon properties`
# Example
```yaml
simple:
  # Icon properties
  command:
  - 'give-money: 100'
  view-requirement:
    condition:
      value: '{money} < 100'
      message: ''
  # Item properties
  name: '&cClick here'
  lore:
  - '&eYour Money: &f{money_formatted}'
  id: dirt
  amount: 2
```