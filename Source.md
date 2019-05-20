A `source` is a way to get the data that will be fed into a `format` in order for `abaK` to build our constants. In other words, it defines the source of the data to be provided.

Source classes implement interface `ZIF_ABAK_SOURCE`.

# Built-in source types
abaK supports the following source types out-of-the-box:
* [Database](https://github.com/abapinho/abaK/wiki/Source:-Database)
* [File](https://github.com/abapinho/abaK/wiki/Source:-File)
* [Inline](https://github.com/abapinho/abaK/wiki/Source:-Inline)
* [RFC](https://github.com/abapinho/abaK/wiki/Source:-RFC)
* [SO10](https://github.com/abapinho/abaK/wiki/Source:-SO10)
* [URL](https://github.com/abapinho/abaK/wiki/Source:-URL)

# Custom source types
abaK can be easily extended with new custom-made source types to suit specific needs. Learn how to do it in page [[ Source: Custom ]].