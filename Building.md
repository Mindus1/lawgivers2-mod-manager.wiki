You need the .NET SDK (6 or newer) and the game with BepInEx installed and started once. The project compiles against the installed `ModLibrary.dll`, so build and install the [Mod Library](https://github.com/Mindus1/lawgivers2-mod-library) first.

```bash
dotnet build -c Release
```

The project expects the game in Steam's default folder, `C:\Program Files (x86)\Steam\steamapps\common\Lawgivers II`. If yours is somewhere else, pass `-p:GameDir="..."`, or put a `Directory.Build.props` that sets `GameDir` in the folder above the project:

```xml
<Project>
  <PropertyGroup>
    <GameDir>D:\Games\Steam\steamapps\common\Lawgivers II</GameDir>
  </PropertyGroup>
</Project>
```

The build copies `ModManager.dll` into `BepInEx\plugins`, so close the game first.

To try requirements and locking, build the Mod Library's [example mods](https://github.com/Mindus1/lawgivers2-mod-library/wiki/Examples) and copy both into `BepInEx\plugins`.

## Releases

Bump the version in `Plugin.cs`, commit, and run:

```bash
powershell -ExecutionPolicy Bypass -File release.ps1
```

It refuses to run with uncommitted changes or when the version's tag exists already. Otherwise it builds the DLL, tags the version, pushes the tag and creates a GitHub release with the DLL attached.
