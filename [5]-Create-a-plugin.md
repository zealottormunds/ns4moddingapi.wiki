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