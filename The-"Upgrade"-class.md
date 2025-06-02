This is a mod/library that includes a custom "Upgrade" class that you can use in your mod to create your own mod and add it to any item pool of your choice.
---

### Upgrade(string name, string description, string imageFilePath)
#### **""" Creates an upgrade object with the given name, description, and imageFilePath"""**
- name - the name of your item
- description - the description that will appear when you hover over your item
- imageFilePath - the file path of the PNG that will represent your item. Put this PNG in the same directory as your mod's DLL

### public void Upgrade.AddVanillaParam(string param, float value, string operation)
#### **""" Changes an in-game parameter to the given value. See Vanilla Params for more information."""**
- param - The path to the vanilla param that you want to change. List of all valid vanilla params in Vanilla Params.
- value - The value that you want to apply to the vanilla param.
- operation - The operation with which you will apply the value to the vanilla param. Accepted values are "Add", "Multiply", and "Set".
- EX: If you wanted to increase the Player's Movement Speed by 1, you would call myUpgrade.AddVanillaParam("Player.Speed", 1.0f, "Add");

### public void Upgrade.AddVanillaParam(string param, bool value)
#### **""" Changes a boolean in-game parameter to the given value. See Vanilla Params for more information."""**
- param - The path to the vanilla param that you want to change. List of all valid vanilla params in Vanilla Params.
- value - The value that you want to set the vanilla param to.
- EX: If you wanted to activate Polygamy, you would call myUpgrade.AddVanillaParam("Player.Polygamy", true);

### public void AddCustomParam(Action actionMethod, Action cleanupMethod)
#### **""" Adds a Custom Param to an item. Defines actions that will
