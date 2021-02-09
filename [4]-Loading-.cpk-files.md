# Loading .cpk files
You can load custom .cpk files with the API.

1. You must have a folder to store your mod's files (read previous tutorials for more info on this). In this case, the sample mod is called "sample", and its folder is located in /moddingapi/sample/.

2. Inside this mod folder, you must have your info.txt file set up properly.

3. Place your .cpk file inside your mod folder. The name can be anything you want. In this case, the name of the cpk is "this_is_a_cpk.cpk".
4. Alongside your cpk, you must have a file with the same name, but with an added extension of "info". The full name of this smaller file will be "this_is_a_cpk.cpk.info".

5. The content of this file has to be four bytes, and in the first byte you have to write the priority or load order of the cpk. 0xD or 13 is the default priority for cpks assigned by the API, so this means that if this info file is not present, the API will assign the default priority to your cpk. In this sample, the priority has been set to 0xF or 15.
![](https://imgur.com/5oVWngI.png)

6. This is enough to make the game load the cpk properly. Here's how the folder would look after finishing this tutorial:
![](https://imgur.com/o0eMd8X.png)