# Create a plugin
In this tutorial you will learn how to create a plugin for the Storm 4 Modding API.

### Required files:
* [Plugin Template (to download from your browser, click "Code" and then "Download ZIP"](https://github.com/zealottormunds/ns4moddingapi_plugintemplate)
* Visual Studio (we will use Visual Studio 2017 Community)
* C++ or coding knowledge

### Setting up the plugin

1. Extract the zip in a folder of your choosing. This will be the root folder of our plugin project.

2. Open "API Plugin.sln" with Visual Studio.

![](https://imgur.com/cOXtb8D.png)

3. Initially, this is what you should see:

![](https://imgur.com/v3Zp10p.png)

4. Change the build setting to "Release" and "x64". If this is not set up, the plugin will most likely not load properly with the API.

![](https://imgur.com/XoEkKDl.png)

5. Go to the main source file of the plugin. The code should appear on your screen when you click it. In this source file is where the magic happens.

![](https://imgur.com/YUkUK3d.png)

### Coding
The plugin by default has a few functions to get you started. Below, you can see a small description of what each of the functions do.

* **InitializePlugin:** This function is called when the plugin is initialized in the API. It will only happen once, so it's good to use it to initialize values that your plugin will use and similar things.

* **InitializeHooks:** This function is used to hook game functions with our own. For example, let's say that the vanilla game calls a function to remove health from our player, and our plugin is supposed to change how that works, so, theoretically, we'd make a function that does what we want. To make the game call our own function instead of the original one, you use a hook. Any time the game would call the original function, it will call ours instead. To hook a function, we'd do something similar to: Hook((void*)(Main::moduleBase + address of the original game function), (void*)OurFunction, length of the hook).

* **InitializeLuaCommands:** This function will initialize any kind of commands you want to add to the Lua system of the game. These are useful for cutscenes or custom rpg scripts. To add a command, we'd do something similar to: LuaAddFunct("LuaTest", (__int64)LuaTest)

* **GameLoop:** This function is called all the time while you're playing after everything has been initialized.

* **ParseApiFiles:** This function can be used to process any kind of files inside the mods folder. If you were to make a plugin that reads a file with a certain extension or name and does something depending on its content, this is the proper function to use.