# Fixed Length Strings

### Motivation

Columns in enterprise tables often consist of many short string values. C++ implementations like clang and gcc are using small string optimization (SSO). Short strings with a specific maximum length (e.g. 15 in gcc>=5 or 22 in clang) can be stored directly in the string object. The content of the string gets allocated in the heap if the string exceeds this maximum short string length. The string object then has a pointer to the address in the heap. More information about how this works with different compilers can be found [here](https://shaharmike.com/cpp/std-string/).

