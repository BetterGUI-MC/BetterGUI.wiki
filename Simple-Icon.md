> Keyword: `simple`
# Info
* This is the basic type of this plugin, a simple icon with commands, cooldown, requirements and more
* This is the default type for all icons that don't have `type: ` property
* This allows all `Icon properties` and `Icon properties`
# Other nodes
* `check-only-on-creation`: Whether the `view-requirement` should be checked only on creation or after every refresh.
# Example
```yaml
simple:
  # Icon properties
  view-requirement:
    test-level:
      condition:
        value: '{level} > 10'
  # Item properties
  name: '&cClick here'
  lore:
  - '&eYour Level: &f{level}'
  id: dirt
  amount: 2
  check-only-on-creation: true
```