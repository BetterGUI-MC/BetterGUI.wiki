## Info
* A requirement set is a set contains multiple requirement types and other options
## Format
```yaml
<any_name>:
  <requirement1>
  <requirement2>
  <requirement3>
  ...
  # Optional
  # Commands executed if the player didn't meet the requirements
  fail-command:
  - command1
  - command2
  ...
  # Optional
  # Commands executed if the player met the requirements
  success-command:
  - command1
  - command2
  ...
```
## Example
```yaml
test:
  item: "stone"
  condition: "{money} > 10"
  fail-command:
  - "tell: &cNah... Try Again Later"
```