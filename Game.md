## class Game (requires Utilities.h)

**Static Functions:**

* `static operator_new(__int64 a1, const char* a2, unsigned int a3)`

Initializes a block of memory (similar to malloc in C). The first parameter is the size of the block, the second parameter is a string with a description of the initialization (this parameter can be an empty string, it does not matter), and the third parameter is unknown, but it may be related to how many blocks of memory with this size we want to allocate. Refer to the IDA project for examples on how to use this function.

* `static GetResX()`

Gets the horizontal resolution of the game's screen.

* `static GetResY()`

Gets the vertical resolution of the game's screen.

