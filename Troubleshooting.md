# Dropping inputs in alacritty

While alacritty does implement the extended keyboard protocol which is default input methods, for whatever reason if you type a capital letter the unicode character for the capital letter is sent which from my interpretation of the [spec](https://sw.kovidgoyal.net/kitty/keyboard-protocol/#key-codes) is wrong. This means if you have shift as a keybind, which is the default hold key, regular letter keybinds won't be properly recognised.

# no fd
There are 3 ways input is handled and if the 2nd fails "no fd" is printed to the top left and the 3rd input method is used. This input method very crudely just checks the characters being sent as keypresses and has no way to distinguish between keydown and keyup. This input method should never be able to fail however no sane person would ever want to play on it and as such the error message is kept since you are making an error to play on this mode.