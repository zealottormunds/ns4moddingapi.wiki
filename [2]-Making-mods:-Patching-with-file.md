# Patching with .ns4p file
In this section you will learn how to create ns4p patches. For this example, we will replicate the **character limit expansion mod**. You can apply this knowledge for your patches. I will tell you the spots that you need to patch for this tutorial, but for your own different patches you will have to find them yourself.

There is four bytes in the executable that we need to patch to edit the character limit. Two of those bytes are in the first address that I will show you, and the other two are in the second address. As you may know, the vanilla character limit of Storm 4 is 218 (which is 00DA in hexadecimal. In the executable the number is inverted, so it will appear as DA00).

**The spots on the exe that contain the character limit are these:**
* 7EF18D (First spot, DA 00)
* 8505BF (Second spot, DA 00)

If you want to look at their content, open your NSUNS4.exe file in HxD, then press CTRL+E and paste the first spot in the upper box.

![](https://i.imgur.com/0Png7M1.png)

![](https://i.imgur.com/UQxVije.png)

![](https://i.imgur.com/0xG0kPN.png)

With the API we can change both those DA 00 bytes in the executable to FF FF, which is the hexadecimal for 65535. This will expand the limit from 218 to 65535 characters in total. To do this, we need to create two patch files.

Lets go to our mod's folder, and create a file called "7EF18D.ns4p". The filename is always the location or address that we want to replace in the executable. Then the ns4p extension tells the game that the file is a patch.

![](https://i.imgur.com/X5sR1EN.png)

Open the file in HxD, and write all the new bytes that you want to paste in the location 7EF18D:

![](https://i.imgur.com/H9w5mG9.png)

Save the file, and now repeat the process with a new file called 8505BF.ns4p (which is the other section in the exe that we want to modify).

After you've done that, save both files and run the game. The character limit should be expanded now, and you're free to add as many characters as you want.

You can use this to patch any section from the executable, as long as you know what those bytes do.