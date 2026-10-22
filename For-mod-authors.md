Your mod shows up in the Mods window without any changes. A few attributes make it look better and tell the Mod Manager what it needs, and one call lets it switch without a restart.

## Description and requirements

```csharp
[BepInPlugin("you.lawgivers2.mymod", "My Mod", "1.0.0")]
[BepInDependency(ModLibrary.Plugin.Guid)]
[BepInDependency("someone.otherlib")]
[ModDescription("One sentence about what My Mod does.")]
public class Plugin : BasePlugin { ... }
```

- `[BepInPlugin]` gives the name and version in the list.
- `[ModDescription]` from the [Mod Library](https://github.com/Mindus1/lawgivers2-mod-library) is the line under the name. Without it, the row shows the file name.
- Hard `[BepInDependency]` entries are requirements: switching your mod on switches them on, and they can't be switched off while your mod is on. Soft dependencies are ignored.
- `[ModLibrary]`, also from the Mod Library, marks a mod that only exists for other mods to use.

The Mod Manager reads all of these straight from your DLL, so they show even while your mod is switched off.

## Switching without a restart

Reference `ModManager.dll` with `Private="false"`, add the dependency, and register in `Load()`:

```csharp
[BepInDependency(ModManager.Plugin.Guid)]
public class Plugin : BasePlugin
{
    public override void Load()
    {
        Mods.Register(this, enabled =>
        {
            // false: undo whatever your mod changed in the running game.
            // true: do it again.
        });
    }
}
```

The callback runs when the player flips your switch. Your mod stays loaded either way, so "off" means your mod has to stop on its own:

- Hide your buttons and panels. `GameHud.Button.SetVisible(false)` hides a HUD button and closes the gap.
- Undo what your mod changed in the game, where that makes sense. The Cheat Menu gives back the money it replaced.
- Harmony patches stay active. They need to check a flag of your own and do nothing while it's off.

The file is still renamed, so a mod that was off stays off after a restart, and its callback isn't needed then.
