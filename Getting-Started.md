With this library, you can make simple items with very little programming experience. If you want to create more advanced items, you will need some C# and/or Unity experience.

### Prerequisites
- The IDE of your choice. I recommend [Visual Studio Code](https://code.visualstudio.com/download). You will need to install the .NET Install Tool and C# extensions. This can be done using the bottom icon in the top left of the VSCode window.
- [.NET](https://dotnet.microsoft.com/en-us/download) 
- [Thunderstore Mod Manager](https://www.overwolf.com/app/thunderstore-thunderstore_mod_manager?utm_source=x&utm_medium=cpc&utm_campaign=22456853400&utm_term=&utm_content=&gsc=1&gad_source=1&gad_campaignid=22456857012&gbraid=0AAAAAo2wV3IXhw30MO4yJzsznmw1UUQyd&gclid=CjwKCAjw9uPCBhATEiwABHN9K1V5WQkJPvaaKnGGcsnN0V2I9u4mR-mOb_6IgnZd9yX4y9MyukWhcBoCbv8QAvD_BwE)
- [dnSpy](https://github.com/dnSpy/dnSpy/releases) (Optional). Allows you to view a decompiled version of the game's code. Download this if you are interested in creating more advanced items that use Custom Params.

### Setting up a project
1. Copy the example project from the Github Repo. You can do this by going to [DownGit](https://downgit.evecalm.com/#/home) and pasting in https://github.com/BigPauli/atomicrops-custom-params/tree/main/example_item/CustomParamTest_Necrootmancy
2. Change the name of the project in Template.csproj. Change "Necrootmancy" to the name of your item. This is mandatory.
3. Change the name of the plugin's GUID in Plugin.cs. This MUST be unique for your item to work. I recommend using the naming convention "your_name.plugin.item_name"

### Creating an item
- You can now modify Plugin.cs to create your item.
- Use the other pages of the wiki as a guide to understand each aspect of the Plugin to figure out how to make your item do what you want. If you have little programming experience and just want to make simple items, you can delete everything below and including the line "public static class NecrootmancyState". From there, you should just focus on looking through Vanilla Params and seeing which ones you want to change. For vanilla params, int means integer (i.e. whole numbers), float means numbers with decimals (i.e. 0.1f) and bool means either True or False.

### Building your DLL
1. When you want to test your item, type "cmd" into the top bar in file explorer in the root directory of your project, and this will open the command line.
2. Type "dotnet build" and press Enter.
3. Navigate to "../bin/Debug/netstandard2". There will be a file called "*mod_name*.dll". This is your mod. I will refer to it as the mod's DLL.

### Testing your mod
1. Open the Thunderstore mod manager.
2. Navigate to Atomicrops.
3. Create a profile called "test".
4. Download CustomParams and its dependencies.
5. Navigate to Settings -> Browse profile folder -> BepInEx -> plugins.
6. Paste your mod's dll and the png of your item in this directory. It will now appear in the game.

### Publishing your mod
1. Create a new directory that contains your mod's DLL and the PNG that represents your item. You can have multiple DLL's/PNG's in this directory if you want to create a mod that contains multiple items.
2. Use VSCode (or your IDE) to create a file called "manifest.json".
3. Copy-Paste the following into this file and fill in the information between quotations. Check for CustomParams version number on Thunderstore, there should be a "Website" button underneath it that contains the most recent version number.
{
  "name": "",
  "version_number": "",
  "website_url": "",
  "description": "",
  "dependencies": [
    "BepInEx-BepInExPack_x86-5.4.2100",
    "Pauli-CustomParams-[VERSION_NUMBER]"
  ]
}
4. Add a file called "icon.png". This will be how your mod appears on the Thunderstore mod manager.
5. Highlight every file in this directory, right click, and select "Compress to ZIP file".
6. Navigate to the Thunderstore website and upload this ZIP folder under Atomicrops and your name.