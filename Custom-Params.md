## What is a Custom Param?
Upgrades in this game work on what is called a Param System. When you pick up an item, it changes the value of a particular Param. These Params affect the code elsewhere in the game to get the desired item's effect. Let's look at Player.DoSoulReaper as an example. This is the effect that makes it so that enemies spawn ghosts when they are killed by the Super Scythe. The function that handles this in the game's code is called OnOnEnemyKilled and looks like this:
```c#
private void OnOnEnemyKilled(object arg1, EnemyController.EnemyControllerEventArgs arg2)
	{
		if (LiveParams.Player.DoSoulReaper && arg2.Source == DamageSource.PlayerGun)
		{
			Vector2 anchor = arg2.Enemy.GetAgent().GetAnchor(AgentAnchors.Top);
			SellableModel sellableModel = new SellableModel
			{
				Def = this.GhostSellable,
				QualityLevel = 0
			};
			...
		}
	}
```
We can see here that the game reads the Player.DoSoulReaper Param and then decides to spawn a ghost if this Param is true. This Param is set to true when the player carries the Super Scythe and is what allows this functionality to exist. We want to make our own Params that the game can read, and then create a patch that changes the functionality of the game around the value of that Param.

## How to Create a Custom Param
To create your own custom Param using the CustomParams library, you need a few things
- A class that contains the state of your Custom Param, the activation method, and the cleanup method.
- A patch of a function in the game's code that implements your desired effect
- The upgrade to be created and registered to the CustomParams library

## Example
Here is an example of an item that I created called "Necrootmancy", as well as the thought process that went into creating it. This item spawns a root soldier when an enemy is defeated by a player's gun.

- First, you must make sure that you import CustomParams and add it to your project
```C#
using CustomParams;
```

- Then, you should have any other dependencies, your namespace, and typical other BepInEx mod requirements. This includes the Plugin class.
- Third, you should create a class that holds the state of your mod. It must be public and static. It should contain two methods that do not take any arguments. One should set the state for the item's desired effect to be active, the other should reverse it. In this case below, my class is called NecrootmancyState, my action method is called "EnableDoNecrootmancy" which sets my custom param "DoNecrootmancy" from false to true as well as storing a reference to the RootSoldier GameObject, and my cleanup method is called "Cleanup", which sets "DoNecrootmancy" back to false
```C#
public static class NecrootmancyState
    {
        public static bool DoNecrootmancy { get; set; } = false;
        public static GameObject RootFighter { get; set; } = null;

        public static void EnableDoNecrootmancy()
        {
            if (RootFighter == null)
            {
                GameObject upgradesController = GameObject.Find("UpgradesController");

                FarmTaskUpgradeProcs farmTaskUpgradeProcs = upgradesController.GetComponent<FarmTaskUpgradeProcs>();

                RootFighter = farmTaskUpgradeProcs.RootFighter;
            }
            DoNecrootmancy = true;
        }

        public static void Cleanup()
        {
            DoNecrootmancy = false;
        }
    }
```
- Now we need to implement our custom param "DoNecrootmancy" into the game's logic via a patch. The most logical place to do this would be a function that is called when an enemy is killed. Using dnspy, I found that this would be the "OnOnEnemyKilled" function located within the "UpgradeProcs_1_6" class. If you need help creating a patch or figuring out what function to apply your patch to, feel free to DM me on Discord or ask in the Atomicrops Modding Discord. The patch would look something like this:
```C#
[HarmonyPatch(typeof(UpgradeProcs_1_6), "OnOnEnemyKilled")]
    class UpgradeProcs_1_6_OnOnEnemyKilled_Patch
    {
        static void Postfix(UpgradeProcs_1_6 __instance, object arg1, EnemyController.EnemyControllerEventArgs arg2)
        {

            if (NecrootmancyState.DoNecrootmancy && arg2.Source == DamageSource.PlayerGun)
            {
                Vector2 anchor = arg2.Enemy.GetAgent().GetAnchor(AgentAnchors.Top);

                Vector3 anchor3D = new Vector3(anchor.x, anchor.y, 0);

                SimplePool.Spawn(NecrootmancyState.RootFighter, anchor3D, Quaternion.identity);

            }
        }
    }
```

- Finally, we need to create our upgrade and put it into the game. This can be done by creating an Upgrade object and calling the "AddCustomParam" and "AddToLootPool" methods on it. This should be done within a function inside the Plugin class which is called in the Plugin's "Awake" method or should be created directly within the Plugin's "Awake" method. It should look something like this:
```C#
private void RegisterUpgrade()
        {
            Upgrade necrootmancy = new Upgrade("Necrootmancy", "Summon a root fighter on enemy kill.", "Necrootmancy.png");

            // Add custom param logic
            necrootmancy.AddCustomParam(NecrootmancyState.EnableDoNecrootmancy, NecrootmancyState.Cleanup);

            // Add to a loot pool (e.g., Main)
            // MUST BE CALLED LAST
            necrootmancy.AddUpgradeToLootPool("Main");
        }
```

Now you have your item with a custom param in the game! You can also have this item give friends, turrets, alter multiple vanilla params, etc. However, each item can only have one singular action method and cleanup method, so keep that in mind.