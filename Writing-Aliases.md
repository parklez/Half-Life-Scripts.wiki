### Alias syntax
Regular alias:
```
alias "command" "arg1;arg2 var;argN"
```
Key press/release sensitive alias:
```
alias +command "arg1;arg2 var;argN"
alias -command "arg3"
```
Note: It's not possible to pass more than 2 arguments/variables per semi-colons, the following will not work:
```
alias stuff "bind x fps_max 20"
```
The workaround is to create an alias for "fps_max 20":
```
alias fps20 "fps_max 20"
alias stuff "bind x fps20"
``` 

***Note that any `-command` aliases are called (alongside any -keybinds) when the menu is open OR a save is loaded.***

TODO: Looping aliases

### Common scripting console commands
`wait` - stops command parsing until the next frame.\
`alias <command>` - defines a new command.\
`alias` - prints all defined aliases.\
`cl_pitchup` - max angle for looking up.\
`cl_pitchdown` - max angle for looking down.\
`fps_max` - limits frame-rate, values are 4-byte float precise.
