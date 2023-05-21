# Getting started

At first, you'll have to download the following plugins for GuiEngine to work:
- [GuiEngine](https://www.spigotmc.org/resources/guiengine.109983/) Base plugin
- [ToberoCore](https://www.spigotmc.org/resources/toberocore.109982/) Dependency

Once the plugins are installed on your server, start it.
Once the server started, you'll be able to navigate to `plugins/GuiEngine/guis`. This folder contains all guis you created without a plugin requiring them. I'll now refer to it as gui folder.

## Commands

Now, before we'll dive into creating our first gui, you should make yourself familiar with the commands the plugin provided.
The most important one will be `/guiengine reload`. This will reload all guis, no matter which plugin is requiring them.
The second command you'll need is `/guiengine open <plugin> <gui>`. This command allows you to open any gui, no matter which plugin or nesting (We'll come later to that). When using this command, I highly recommend using the tablist (The black box above the chatbar when typing). It suggests all possible options. 
When no plugins are installed using GuiEngine, the command list should show as first argument default. So a example usage for this command would be `/guiengine open default my-gui`

## Creating a gui

Now that you know the commands, let's start creating a gui. First thing you'll have to know what gui you want to create. Is it from a specific plugin? If yes, you should navigate to the gui folder of the plugin and edit a file !IMPORTANT: Don't create new files in a non default gui folder except the plugin needs it!. If you want to create a gui from scratch, you should use the gui folder fo GuiEngine.

Once you found yourself in the right folder, depending on your case, the folder might not be empty.

### Gui folder structure

The gui folder is able to contain folders and gui files. You can create folders in folders and so on to group your guis, while the gui files represent the actual gui.
Note that when you have a gui placed in a subfolder of the gui folder, it will no longer just have the name of the file, it will now be `subfoldername/filename`. If you have even one more layer of folders, there will be another subfolder in the name. 

