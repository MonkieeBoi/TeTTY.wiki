# Dropping inputs in alacritty

While alacritty does implement the extended keyboard protocol, for whatever reason if you type a capital letter the unicode character for the capital letter is sent which from my interpretation of the [spec](https://sw.kovidgoyal.net/kitty/keyboard-protocol/#key-codes) is wrong.

This means if you have shift as a keybind (default hold key) regular alpha keys won't be properly recognised with shift held.

# no fd
There are 3 ways input is handled and if the 2nd fails "no fd" is printed to the top left and the 3rd input method is used.

This warning basically tells yous wherever you're trying to play this is not supported and you won't get the full experience. Either use a supported terminal or a tty.