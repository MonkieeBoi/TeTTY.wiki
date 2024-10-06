# Configuration

Config files can be at either `$XDG_CONFIG_HOME/tetty/config.ini` or `$HOME/.config/tetty/config.ini`. 

Default settings are built into the program however if they where to be made into a `config.ini` it would look like so. You do not need every option to be defined for the config to be valid. Errors in the config file are silently ignored (sorry im lazy).

```ini
[handling]
arr = 0
das = 4

[extkeys]
left  = 260
right = 261
sd    = 258
hd    = 32
ccw   = 97
cw    = 115
flip  = 100
hold  = 57441
reset = 114
quit  = 113

[scan]
left  = 75
right = 77
sd    = 80
hd    = 57
ccw   = 30
cw    = 31
flip  = 32
hold  = 42
reset = 19
quit  = 16


[norm]
left  = 68
right = 67
sd    = 65
hd    = 32
ccw   = 97
cw    = 115
flip  = 100
hold  = 122
reset = 114
quit  = 113
```