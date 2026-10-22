## The list

The Mods window lists every DLL in `BepInEx\plugins` that is a BepInEx plugin, with its name, version and description. It reads them from the files, not from what's loaded, so mods that are switched off are listed too, and so are mods that failed to load.

"Open folder" opens `BepInEx\plugins` in Explorer, for adding and removing mods.

## Switching a mod off

Turning a mod off renames its DLL from `X.dll` to `X.dll.disabled`. BepInEx only loads files ending in `.dll`, so it skips the mod from the next start on. Nothing gets deleted, and turning the mod back on renames the file back. Windows allows renaming a DLL while the game has it loaded.

## Restarts

A mod that's already loaded keeps running until the game restarts, and a mod that wasn't loaded can't start in a running game. So for most mods, a switch only takes effect after a restart. Their rows say "Turns on after a restart" or "Turns off after a restart" in orange, and a line above the buttons reminds you to restart.

Mods that support the Mod Manager switch right away instead, without the orange note. The Cheat Menu is one: switching it off turns every cheat off and hides its button immediately. See [[For mod authors]] for how that works.

## Requirements

Mods can say which other mods they need, with BepInEx's `[BepInDependency]`. The Mod Manager follows these:

- Switching a mod on switches everything it needs on as well, and what those need in turn.
- A mod that a switched-on mod needs can't be switched off. Its switch is greyed out, and its row says which mods need it.
- If a mod needs something that isn't installed or is switched off, its row says so in orange.

## Libraries

Some mods only exist for other mods to use, like the [Mod Library](https://github.com/Mindus1/lawgivers2-mod-library). They are tagged LIBRARY and listed at the bottom. They stay on as long as anything needs them.

## Always on

The Mod Manager can't switch itself off, since it runs the window, and the Mod Library it's built on is always needed by it. To get rid of them, close the game and delete their DLLs.

## When something goes wrong

If the MODS button doesn't show up, or a switch doesn't do anything, `BepInEx\LogOutput.log` usually says why. Errors from the Mod Manager start with `[Error  :Mod Manager]`.
