# EmojiPrinter Class

The EmojiPrinter class is used to get emojis with your own name and it provides many helpful functions

## type(key)

The type function prints out the emoji from the selected key. To get an emoji, 
write the name of the emoji or use the .help() function

## return_ascii(key)

The return_ascii function is used to return the raw ascii code of the emoji, 
not the emoji itself for some codes.

## emoji_fr_ascii(ascii)

Returns any emoji from the ascii. Note that chr(your_ascii) may be faster.

## random()

This function will return a random emoji from the emoji_list dictionary.

## random_list(length)

Returns a list with random items. The length is chosen by `length` parameter.

## get(key)

Returns the emoji itself and does not print it. Similar to the .type() function

## help()

Prints the entire dictionary showing what keys go to what values.

# EmojiList Class

## Usage

Is basically a copy of list, but it allows for the emojis to be set into the list at the definition.

EmojiList.append_emoji() will come soon.