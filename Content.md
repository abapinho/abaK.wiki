A `content` is a way to get the data that will be fed into a `format` in order for `abaK` to build our constants. In other words, it defines the source of the data to be provided.

Format classes implement interface `ZIF_ABAK_CONTENT`.

# Built-in format types
abaK supports the following content types out-of-the-box:
* [Database](https://github.com/abapinho/abaK/wiki/Content:-Database)
* [File](https://github.com/abapinho/abaK/wiki/Content:-File)
* [Inline](https://github.com/abapinho/abaK/wiki/Content:-Inline)
* [RFC](https://github.com/abapinho/abaK/wiki/Content:-RFC)
* [SO10](https://github.com/abapinho/abaK/wiki/Content:-SO10)
* [URL](https://github.com/abapinho/abaK/wiki/Content:-URL)

# Custom content types
abaK can be easily extended with new custom-made content types to suit specific needs. Learn how to do it in page [[ Content: Custom ]].