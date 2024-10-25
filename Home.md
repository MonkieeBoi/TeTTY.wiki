# Configuration

Config files can be at either `$XDG_CONFIG_HOME/tetty/config.ini` or `$HOME/.config/tetty/config.ini`. 

Default settings are built in, however if they were to be made into a `config.ini` it would look like below. You do not need every option to be defined for the config to be valid. Errors in the config file are silently ignored (sorry im lazy). Going in order in human readable format the default keybinds would translate to left arrow, right arrow, down arrow, space, a, s, d, shift (z in norm input), r and q. DAS and ARR are in frames at 60fps.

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

# Why are there three sets of keybinds?

Getting keyup and keydown events is crucial for making TeTTY actually playable, however this is simultaneously both easier and harder in a terminal then you'd think.

In a tty it is simple to just read the scancodes like `showkey -s` does. This however, doesn't work outside the tty unless you give it root access (don't) which I find (sometimes?) crashes my compositor for whatever reason.

Luckily kitty created a new [keyboard protocol](https://sw.kovidgoyal.net/kitty/keyboard-protocol/) which I can't find a formal name for and ended up calling the extended keyboard protocol or extkey for short. This enables better input parsing for supported terminals.

Sadly not every terminal supports this protocol and thus comes the final input method, reading the text that is typed. This mostly exists as a catchall and no-one sane should be seriously trying the play the game with this method.

# Okay but what do the numbers mean?
Under [extkeys] the numbers are simply the decimal lowercase unicode keycodes. The more special keycodes can be found [here](https://sw.kovidgoyal.net/kitty/keyboard-protocol/#functional-key-definitions). Arrow keys are treated as exceptions and use 259, 258, 260, 261 for up, down, left and right. Use `echo -e '\e[>11u' 1>&2  && read && read` (be prepared to force quit the terminal it will not be usable after this) in a compatible terminal and read the number after the ^[[ after pressing the desired key to get that key's number.

With [scan] the number is just the decimal keydown scancode which can be found using `scankey -s`.

Using [norm] the number is just the ascii character's decimal reprentation. Arrows send a sequence of characters which normally would't be recognised under this input method however in the sequences for up, down, left and right are the characters A, B, D, C (yes in that order) which can be used instead.

The default input method used is extkeys which, if not supported falls back to scan which, if also not supported falls backs to norm.