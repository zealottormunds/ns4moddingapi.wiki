### Coding
The plugin by default has a few functions to get you started. Below, you can see a small description of what each of the functions do.

* **void InitializePlugin:** This function is called when the plugin is initialized in the API. It will only happen once, so it's good to use it to initialize values that your plugin will use and similar things.

* **void InitializeCommands:** This function used to add commands to the Framework's console.

* **void InitializeHooks:** This function is used to hook game functions with our own. For example, let's say that the vanilla game calls a function to remove health from our player, and our plugin is supposed to change how that works, so, theoretically, we'd make a function that does what we want. To make the game call our own function instead of the original one, we use a hook. Any time the game would call the original function, it would call ours instead. To hook a function, we'd do something similar to: Hook((void*)(Main::moduleBase + address of the original game function), (void*)OurFunction, length of the hook).

* **void InitializeLuaCommands:** This function will initialize any kind of commands you want to add to the Lua system of the game. These are useful for cutscenes or custom rpg scripts. To add a command, we'd do something similar to: LuaAddFunct("LuaTest", (__int64)LuaTest)

* **void Unload:** This function is called when the user attempts to unload the plugin. This means that you need to disable hooks and special variables that you edited inside the game, in a way that the game won't call any of the plugin's functions after it is unloaded.

* **void GameLoop:** This function is called every frame after the initialization. It is useful to do code that has to be executed all the time.

* **void PreRender:** This function is called right before the game renders the current frame.

* **void PostRender:** This function is called right after the game renders the current frame.

* **void OnGUI:** Any kind of UI calls with ImGUI go here. 

* **void ParseApiFiles:** This function can be used to process any kind of files inside the mods folder. If you were to make a plugin that reads a file with a certain extension or name and does something depending on its content, this is the proper function to use.