| Command | Description | Argument | Example |
| ------- | ----------- | -------- | ------- |
| `console: <command>` | Execute the command as the console | `<command>` <br> the command to be executed | `console: op {player}` |
| `op: <command>` | Execute the command as the operator <br> _This is a dangerous command_ <br> _A hacker can exploit by using a ClientCrasher_ | `<command>` <br> the command to be executed | `op: gamemode 1` |
| `player: <command>` | Execute the command as the player <br> _This is the default command_ <br> Don't need to have the prefix `player:` | `<command>` <br> the command to be executed | `player: spawn` <br> or `spawn` |
| `delay: <time>` | Delay the execution <br> Support expressions | `<time>`: The time in ticks | `delay: 60` |
| `condition: <expression>` | Check if the player meet the condition <br> If not, stop the execution | `<expression>`<br> the condition | `condition: {level} > 10`
| `open: <name>.yml [args]` <br> <br> `open-menu: <name>.yml [args]`| Open a menu | `<name>` <br> the name of the menu <br> `[args]` <br> the arguments| `open: example.yml`
| `back-menu` | Return to the previous menu |  | `back-menu` |
| `tell: <message>` | Send a message to the player | `<message>` <br> the message to be sent | `tell: &cHello` |
| `broadcast: <message>` | Broadcast a message to all online players | `<message>` <br> the message to be sent | `broadcast: &aHello World` |
| `close-menu` | Close the menu |  | `close-menu` |
| `update-menu` | Update the menu |  | `update-menu` |
| `permission: <permission> <command>` | Execute the command with the permission included | `<permission>` <br> the permission <br> `<command>` <br> the command | `permission: essential.fly fly` |