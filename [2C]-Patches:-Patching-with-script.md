# Creating a script patch
You can create scripts to patch the executable dynamically. For example, reading the bytes at certain location of the exe and pasting them in another. These files can be named anything you want, but the extension has to be .ns4e. For this example, I'll name my file "patch.ns4s".

# How to write script patches
These files can be edited in notepad. There's only two available commands:
* **Get():** This command will read a certain count of bytes at any desired location. For example, `Get(14E8EB8,30)` will read 30 bytes on the location 14E8EB8 of the exe. Every time you use Get(), the previously read bytes will be cleared.
* **Write():** This command will write in a desired location all the bytes that you've previously read with Get(). For example, `Write(14E8768,30)` will write 30 of these bytes to location 14E8768. After using this command, all the bytes read with Get() will be cleared and you'll need to use Get() again to read bytes.

# Example script:
patch.ns4s:

`Get(14E8EB8,30)`

`Write(14E8768,30)`

This patch reads 30 bytes at the location 14E8EB8 of the exe, and then pastes them at location 14E8768.