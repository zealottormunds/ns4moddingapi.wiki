# Replacing game messages
With the API you can replace any kind of game message by knowing its ID. In this example, we will replace "c_jyu_007" which is Kid Kakashi's jutsu message ID.

* In your mod folder create a new file and name it anything you want, using "ns4s" as its extension (Example: "message.ns4s")
* Any files with an .ns4s extension will be considered message files by the API. You can add as many .ns4s files as you need, and you can also write all the IDs you're replacing in a single .ns4s file.

![](https://i.imgur.com/v4fv9HZ.png)

* Next, open the file in HxD and write inside it the ID you want to replace. After the ID, write a 00 in hex mode.

![](https://i.imgur.com/Q0auiMw.png)

* Now write the message that you want the game to show instead of the original. Right after the message, write another 00 in hex mode.

![](https://i.imgur.com/b0FnZUp.png)

* Save the file, and go to the game. You should be able to see your message.

![](https://i.imgur.com/7NcbrwF.png)