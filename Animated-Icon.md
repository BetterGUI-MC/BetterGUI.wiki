> Keyword: `animated`
## Info
* This is also a List Icon, but instead of checking top-down, the plugin will go through frame-by-frame during a refresh.
* This also introduce the use of `update` property, which indicates how many refresh step is required to go to the next frame icon.
* With the new version (3.1+), there is also a `view-requirement` node for this icon (similar to Simple Icon)
## Format
```yaml
<icon>:
  type: animated
  update: <time> # Optional
  child:
    <frame_icon1>
    <frame_icon2>
    <frame_icon3>
    ...
  ...
```
## Example
```yaml
test2:
  type: animated
  slot: 1
  update: 1
  child:
    '1':
      id: grass
      name: '1'
    '2':
      id: gravel
      name: '2'
    '3':
      id: netherrack
      name: '3'
    '4':
      id: obsidian
      name: '4'
```