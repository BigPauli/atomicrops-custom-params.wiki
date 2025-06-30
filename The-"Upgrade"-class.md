This is a mod/library that includes a custom "Upgrade" class that you can use in your mod to create your own custom item and add it to any item pool of your choice.

---

### Upgrade(*string name*, *string* description, *string* imageFilePath, *Assembly* callingAssembly)
**""" Creates an upgrade object with the given name, description, and imageFilePath"""**
- name - the name of your item
- description - the description that will appear when you hover over your item
- imageFilePath - the file path of the PNG that will represent your item. Put this PNG in the same directory as your mod's DLL
- callingAssembly - the assembly that the item is being created from. This should almost always be "Assembly.GetExecutingAssembly()"
---

### .AddVanillaParam(*string* param, *float* value, *string* operation) -> void
**""" Changes an in-game parameter to the given value. See Vanilla Params for more information."""**
- param - The path to the vanilla param that you want to change. List of all valid vanilla params in [Vanilla Params](https://github.com/BigPauli/atomicrops-custom-params/wiki/Vanilla-Params).
- value - The value that you want to apply to the vanilla param.
- operation - The operation with which you will apply the value to the vanilla param. Accepted values are "Add", "Multiply", and "Set".
- EX: If you wanted to increase the Player's Movement Speed by 1, you would call myUpgrade.AddVanillaParam("Player.Speed", 1.0f, "Add");
---

### .AddVanillaParam(*string* param, *bool* value) -> void
**""" Changes a boolean in-game parameter to the given value. See Vanilla Params for more information."""**
- param - The path to the vanilla param that you want to change. List of all valid vanilla params in [Vanilla Params](https://github.com/BigPauli/atomicrops-custom-params/wiki/Vanilla-Params).
- value - The value that you want to set the vanilla param to.
- EX: If you wanted to activate Polygamy, you would call myUpgrade.AddVanillaParam("Player.Polygamy", true);
---

### .AddCustomParam(*Action* actionMethod, *Action* cleanupMethod) -> void
**""" Adds a Custom Param to an item. Takes actions that the game will run upon the item being picked up and upon starting a new run """**
- actionMethod - A user-defined method that must take no arguments. It will be called when the item is picked up and every time the game refreshes. This method can be used to define custom behavior elsewhere in the game's code through a patch.
- cleanupMethod - A user-defined method that must take no arguments. It will be called when a new game starts and should undo what was done by the actionMethod.
- More information and examples in [Custom Params](https://github.com/BigPauli/atomicrops-custom-params/wiki/Custom-Params)
---

### .AddFriends(*Dictionary<string, int>* friends) -> void
**""" Makes it so that the user's item gives the player friends when picked up """**
- friends - A dictionary that contains key-value pairs that represent the friends that an item will give and how many of these friends it will give. Accepted keys are: bee, bee2, cow, cow2, pig, pig2, chickenweed, chickenweed2, dronerifler, alienpet, rue, borage, norman, waterchris, and furryosa
---

### .AddTurrets(*Dictionary<string, int>* turrets) -> void
**""" Makes it so that the user's item gives the player turrets when picked up """**
- turrets - a dictionary that contains key-value pairs that represent the turrets that an item will give and how many of these turrets it will give. Accepted keys are: turret, curret, and scarecrow.
---

### .AddLoot(string lootType, int amount) -> void
**""" Makes it so that the user's item gives some variety of loot when picked up """**
- lootType - the type of loot the upgrade will add. Valid values are AddTime, AddTimeGreater, AddTimeGreaterTown, AddTimeTown, AllAnimalsLevel1, AllStatUp, AmmoRifle, AmmoShotgun, Bee, CashewLarge, ChickenWeed, Copia, Cow, DroneRifler, FarmStat, Fertilizer, Fertilizer5Pack, FertilizerBag, FightStat, Fuel, GoldenChestMap, Health, Health4, HealthPiece, Money, MultiDrone, Pickaxe, PickaxePack, Pig, RoseBouquet, SeedBag, SeedBagDesert0, SeedBagDesert1, SeedBagJungle0, SeedBagJungle1, SeedBagLarge, SeedBagOfPotatos, SeedBagPlains0, SeedBagPlains1, SeedBagSmall, SeedBagTundra0, SeedBagTundra1, SeedKey, TurretScarecrowPack
- amount - the amount of the lootType that the upgrade will give.
EACH UPGRADE CAN ONLY GIVE ONE TYPE OF LOOT
---

### .ToggleDebug() -> void
**""" Enables the custom item being added to the time capsule. For debugging purposes """**

---

### .AddUpgradeToLootPool(*string* pool) -> void
**""" Adds the item to the game in the desired loot pool """**
- pool - The loot pool the item will be added to. Accepted values are: Main, Special, GoldenChest (This means Pupa Pods), DeerShop, Crow, CrowOregano, PowerSow, GardenBed, TreeUpgrades, and CrowCropLeveling.
THIS MUST BE CALLED LAST
---
