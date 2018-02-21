# Fixed Length Strings

### Motivation

Columns in enterprise tables often consist of many short string values. C++ implementations like clang and gcc are using small string optimization (SSO). Short strings with a specific maximum length (e.g. 15 in gcc>=5 or 22 in clang) can be stored directly in the string object on the stack. The amount of memory allocated is always the specific maximum length regardless of the actual string length.

If the string exceeds this maximum short string length the content of the string will be stored on the heap. The string object then has a pointer to the address in the heap. More information about how this works with different compilers can be found [here](https://shaharmike.com/cpp/std-string/).

### Our solution

We created a new data type called `FixedString`. It stores a string as a sequence of chars. In order to insert `FixedStrings` into a dictionary column, we introduced a wrapper (namely `ValueVector`) for `pmr_vector`. A `ValueVector` differentiates between regular C++ data types (such as `float`, `std::string`) and `FixedString` depending on the specified column type.

As soon as we have a regular column type, the `ValueVector` forwards the method calls to the `pmr_vector`. In case we want to store `FixedStrings`, it turns out to be more difficult. All string values of a column are stored as a vector of chars. The longest string within the column determines the string length of the `FixedString`. If a value is smaller than that, we fill the space with null bytes. Our `ValueVector` class provides the interface in such a way, that we can apply regular operations like iterating, inserting and searching values etc. on the char vector.

The decision when to use `ValueVector<std::string>` or `ValueVector<FixedString>` will be made, when compressing a `ValueColumn` to a `DictionaryColumn`. If the column contains of heavily different string lengths `ValueVector<std::string>` is preferred, since it saves memory.

Currently, only a `DictionaryColumn` can have an underlying `ValueVector`. Hence, `FixedStrings` are only supported for this type of column. The integration of the `ValueVector` in `ValueColumn` is not in the scope of the DYODB seminar and can be considered as future work accordingly.

### Architecture

As depicted in Fig. 1 the `ValueVector` is hierarchically located between the `DictionaryColumn` and the `pmr_vector`.

![Fig. 1](https://i.imgur.com/etTaw1r.jpg)

_Fig. 1_ Architecture overview