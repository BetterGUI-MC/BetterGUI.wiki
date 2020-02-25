## Info
* Icons are part of the menu, which represent the item and other elements (command, requirements,...)
* There are different types of icon.
* The plugin provides 4 built-in types of icon, each of them follows the different format
  * _Simple Icon_: `simple`
  * _Dummy Icon_: `dummy`
  * _Animated Icon_: `animated`
  * _List Icon_: `list`
* The default type is `simple`, which is _Simple Icon_ (can be changed in `config.yml`)
* You can use `type: <icon_type>` to change the type of the icon
  * `type: animated`
* General Format
```yaml
<icon>:
  # Optional
  # If you don't set this property, It will take the default one
  type: animated
  ...
```