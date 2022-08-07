## class Utilities (requires Utilities.h)
This class contains general utilities.

**Static Functions:**

* `void Nop(__int64 address, int bytes)`

This function fills a specific address of the exe with 0x90 bytes (no operation). The first parameter is the target address, and the second parameter is the number of bytes that you want filled with 0x90s.

* `DWORD ChangeProtect(__int64 address, int bytes, int pageProtection)`

Certain pieces of memory in the exe are protected and in read-only mode. This function changes the protection of an address so you can perform write operations in it. The first parameter is the target address, the second parameter is the number of bytes that you want to change the protection for, and the third parameter is the new protection type (such as PAGE_EXECUTE_READWRITE, PAGE_EXECUTE_READ, etcetera).

* `bool IsDebugVersion()`

It checks whether you are using the debug version of the game.