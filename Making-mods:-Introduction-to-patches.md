# What is a patch?
A patch is a file that changes some bytes in the executable file (NSUNS4.exe). Usually, mods that use this kind of patching need to share their .exe, which increases the mod size and downloading times, not to mention the need of backuping the .exe.

Instead of doing that process, this API can patch the executable without replacing the original one, editing bytes when the game starts, and then reverting them back to the original when it closes.

A good example of a patch is the Character Limit Expander, which requires to edit four bytes inside the executable. By using the API, the character limit can be expanded without doing anything in the .exe file.

# Types of patches:
In this section you will learn how to make patches for the executable. The API uses two kinds of patches:
* **Memory patch (.ns4p):** These files will patch the executable in any location that the modder needs. Whatever you write inside this file will be pasted at the corresponding location of the executable in run time.
* **Script patch (.ns4e):** These files contain scripts to patch the game by using commands. This is useful when you need to get dynamic bytes from the game's memory when it's running.