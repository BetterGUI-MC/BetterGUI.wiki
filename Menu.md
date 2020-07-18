## Info
* A menu is a bunch of icons, with some background settings to make the menu look fabulous
* This plugin provides 2 built-in types of menu, each of them follows different format:
  * _Dummy Menu_ `dummy`
  * _Simple Menu_ `simple`
  * _Args Menu_ `args`
* The default type is `simple`, which is _Simple Menu_ (You can change it in `config.yml`)
* You may specify the menu type by using the property `menu-type` in `menu-settings`
```yaml
menu-settings:
  menu-type: <type>
  ...

# Icons
...
```
## Example
https://github.com/BetterGUI-MC/BetterGUI/blob/master/src/main/resources/menu/example.yml