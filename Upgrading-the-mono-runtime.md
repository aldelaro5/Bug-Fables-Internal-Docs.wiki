> NOTE: As for 2024-05-29, the mono runtime has been upgraded to the stable one. It is no longer necessary to upgrade the mono runtime since version 1.1.3 of the game (specifically after the hotfix that was applied on 2024-05-29). The following document is kept as is for historical and reference purposes only, but it is only relevant for older versions of the game (1.1.2 or older).

Bug Fables ships with Unity 2018.4.12f1 which is a version that offered 2 Mono runtimes to games. One was labeled the "legacy" runtime which partially or fully matched the .net 2.0 profile. The other one was labeled the "stable" runtime which gave the choice of a .net 4.x profile or a .net standard 2 profile. More details available [here](https://docs.unity3d.com/2018.4/Documentation/Manual/dotnetProfileSupport.html). 

The game uses the legacy one because it is how it was developed originally in Unity 5.5.4 which did not offered the newer runtime. The engine upgrade had to be done to support consoles, but due to the risk of breakage, Moonsprout decided to not upgrade the Mono runtime. This complicates research for a couple of reasons that will be explained followed by how to have the game use the newer runtime.

For reference, this is the settings in which Bug Fables was built (source: image directly sent by a Moonsprout Games developper in the [official discord server](https://ptb.discord.com/channels/401557298461540354/405859489359724544/710150030929035344)): 

![Bug Fables scripting build settings](Screenshots/Bug%20Fables%20scripting%20settings.png)

## Some backgrounds
The reason the 2.0 one was named legacy is because it was being deprecated: it actually uses Mono 2.x which came out it 2008! That's a very long time to support it, but Unity eventually switched to Mono 5.x which came out in 2017 and by the time 2018.x Unity version rolled around, it was the default for every new project and was deemed stable so the old one was deprecated and only kept for compatibility. More info on [this page](https://docs.unity3d.com/2018.4/Documentation/Manual/dotnetProfileSupport.html).

It turns out that the newer Mono came out after Microsoft decided to open source .net which is huge because Mono no longer had to reimplement everything Microsoft was doing (which was proprietary at the time). They deprecated all their old tooling with Mono 5 and this is where it starts to give us problems.

## The symbols problem
At the time of Mono 2.x Microsoft only generated full pdb files which are a proprietary format only available on Windows. Mono created their own format called mdb to make their tools work as a result. When Microsoft open sourced .net, they created a new format called portable pdb which although shares the same pdb extension than full pdb files, they are completely different. It's a much more open and documented format which made it a better choice than mdb. When Mono 5 came out, they deprecated their entire tooling such as their build system (xbuild), their compiler and more notably, their mdb symbols format. Mono now deals with portable pdb only.

The reason this is a problem when it comes to debugging using recompiled sources is because Mono 2.x is so old, it's no longer supported by modern IDE. It is possible to use Unity's own Mono toolset to compile the decompiled sources, but due to compiler incompatibilities, it refuses to compile what should be considered valid code as part of the C# specification. While it is possible to eventually get the decompiled code to a state where it can be built by Unity's Mono, the result is still filled of caveats. Tests revealed very unstable debugging experience and even the connection suddenly crashing on linux using JetBrains Rider with slightly more luck on Windows with Visual Studio. This is still very cumbersome.

## Avoiding to compile with Mono
There is a way to not have to use Mono to compile the decompiled sources, but it mandates to use Windows because it requires full pdb files. Once the symbols are generated, there's a utility called pdb2mdb that can convert the symbols to mdb. This allows to compile the sources using modern tooling which avoids all the issues mentioned, but the catch is this utility only works with full pdb files, not portable pdb. Thus, it requires Windows to generate them. While testing shows that it does work stable enough, its stability long term has yet to be determined and this setup still has some caveats. The main one is this is not supported by Doorstop 4's debugger meaning to have this setup, it is required to turn the release build of the game into a development build. While this isn't complex to do, it's still not as convenient if this isn't needed.

All these downsides leads us to the last option which is what this guide is about: upgrading the Mono runtime to the stable one.

## Reasoning for upgrading the runtime
Upgrading the runtime is actually easy because of how a Unity game is built. Most of the files shipped are provided by the engine at compile time which includes the Mono runtime. Consequently, nothing is stopping us from moving files around to change which one it uses.

This new runtime will understand portable pdb and more importantly: provide a much more stable and more widely supported debugging experience. It does have the risk that it can alter the behavior of the game, but it should be noted that the console versions of the game were compiled using IL2CPP using the newer Mono. This means this risk is very low and it should be safe to use with accuracy in mind.

With all that explained, let's upgrade the runtime.

## Upgrading to MonoBleedingEdge
We are going to upgrade the game to use the .net Standard 2.0 profile with the newer Mono runtime. While we can use the .net 4.x profile instead, it's not needed and hasn't been tested as well as Unity recommending to use it by default unless the features added by 4.x are needed. It won't matter for what we do so might as well pick the simplest one. First, download [this zip file](files/Bug%20Fables%20new%20Mono%20files.zip). This file contains all the files needed for Bug Fables to be upgraded to the new runtime. It only replaces one file, but it's only to change a line in `boot.config` to tell Unity that we are using the newer runtime. 

Once you are there, locate the location of your game's install. For details on how to do this, go [here](https://github.com/aldelaro5/Bug-Fables-Internal-Docs/blob/master/Game%20files%20structure.md). Once done, extract the zip file at the root of the game folder. If it asks you to merge folders, accept, same for overwriting `boot.config`. 

Let's take a moment to explain how these files allows this. All these files were directly copied from a Unity 2018.4.12f1 installation which is publicly available. In fact, games built with this version using the newer runtime are intended to ship with these files so it's fine to share. You can actually install Unity yourself to install them, but the zip is provided as a convenience to not have to do it.

Let's go over what's in this zip in details:

- `MonoBleedingEdge`: This folder contains the 64 bit release version of the newer Mono runtime that Unity copies to the game during build time. There is no harm in having both the `Mono` and the `MonoBleedingEdge` folder at the same time because the game can only be configured to use one of the 2 so you can keep the older Mono for convenience in case you want to undo this procedure.
- `Bug Fables_Data/Managed/MonoBleedingEdgeLibs`: This is where the essential .net libraries are located for a .net standard 2.0 build. While the original ones are directly inside the Managed folder, extracting the newer ones in a different folder is more convenient because we can use Doorstop to change the ones to use at will.
- The `boot.config` file allows to specify different options for how Unity should boot the game. This is where you can specify to use the old Mono or the new one. Specifically, the file in the zip is the same one than the game ships, but it has had the line `scripting-runtime-version=legacy`, changed to `scripting-runtime-version=latest`. This tells Unity to use the newer Mono. If you need to revert to the old one, this needs to be changed back.

As alluded to earlier, this setup requires Doorstop. It's a generic solution to allow to run code before Unity runs. It's essential for the most common mod loaders and the newer version even allows to debug the game with the correct options. However, there's a little precision we have to talk about with BepInEx (a common mod loader) in regards to compatibility with debugging.

## Issue with Doorstop 4 and BepInEx 5
At the time of this writing, Doorstop 4 is the latest stable version which introduced debugging support without having to patch anything in the game (as long as it uses the newer Mono runtime). This is great, but it causes problems with BepInEx (a very common mod loader) because the latest major stable version of BepInEx is 5 which only supports Doorstop 3 and most plugins currently uses it.

This version of Doorstop will work with the Mono upgrade, but it will not allow debugging without turning the release build into a debug build. This is doable, but it requires a Unity installation and the benefits vs simply using Doorstop 4 are very minimal. It should be noted that BepInEx 6 will support Doostop 4 when it becomes stable, but the plugins of BepInEx 5 are not compatible with it yet (it is planned however). In the meantime, the problems still exists.

Luckily for us, the breaking changes between Doorstop 3 and 4 are not too bad and it's possible to adapt BepInEx to use Doorstop 4. There is a build you can use of BepInEx 5.4.21 with Doostop 4 [here](files/BepInEx_x64_5.4.22.0.zip). If you want to know its changes, here's [the fork's branch](https://github.com/aldelaro5/BepInEx/tree/v5-lts) of it with the source code. This is the recommended way to install Doorstop 4 since BepInEx comes with a proper entrypoint which works even if you do not intend to use BepInEx plugins. To install BepInEx, extract this zip to the root of the game.

After installing BepInEx, you will need to change `doorstop_config.ini` to have a line under the  `[UnityMono]` bloock that  says: `dll_search_path_override=Bug Fables_Data/Managed/MonoBleedingEdgeLibs`. This will cause Doorstop to redirect the core libs to be in our new folder instead of using the original one. 
> Please note that if you wish to revert to the older runtime, you need to BOTH change `boot.config` like mentioned above AND comment the line in your Doorstop config by adding a `#` to front of it.

## Additional steps for Wine/Proton
If you are on Linux, Doorstop won't work immediately because you need to apply a dll override setting in the winecfg of the wine prefix you are using. If you plan to run the game through Steam only using proton, simply follow the exact instructions provided in [BepInEx's documentation](https://docs.bepinex.dev/articles/advanced/proton_wine.html).

If you are using wine by itself however, this is simpler. Simply run `winecfg` on the prefix you use (if it's the default one, the command alone is fine) and go to the libraries tab. Type `winhttp` in the field and click add. You should now see `winhttp (native, builtin)` at the end of the list.

### Debugging the game running under Wine/Proton
There is a special quirk with Doorstop debugging under wine: the mono debugging server will send the Windows paths of the files to the client. This means Windows path using wine's virtual Z: drive. This is known to not be reocognised correctly by debuggers because the paths don't actually exist outside of wine.

To workaround this issue, I took the code of the mono that came from Unity 2018.4.12f1 and applied a patch to translate all modules's filepaths to UNIX compatible ones. It by default only does it if it starts with `Z:`, but you should only be using this mono version if you are planning to debug the game as it runs under Wine/Proton.

You can find the binaries (and consult the changes if you'd like) here: https://github.com/aldelaro5/mono/releases/tag/2018.4.12f1-mbe-winepath-fix Use the bitness corresponding to your version (usually 64 bit). To patch it, replace the file `MonoBleedingEdge/EmbedRuntime/mono-2.0-bdwgc.dll` with the one in the zip. You may rename the old one before replacing it in case you want to revert to the vanilla one. This is ONLY necessary for debugging: mods shouldn't need it to function.

This should be all that's needed for the debugger to see all modules and to invoke them for evaluation.

## Additional step for debugging using Jetbrains Rider
Rider's debugger has a quirk that in order for its evaluator to fully function (such as reading fields without using the evaluator dialogue or use LINQ methods), it needs to invoke methods on UnityEngine.CoreModule.dll. This gets problematic when BepInEx is installed because by default, its entrypoint is set to be in that dll and in order for the entrypoint to work, it needs to load the assembly in memory and patch it in memory. This results in the link between the assembly and the actual dll on disk to be broken: the mono debug server won't even return the dll's filepath when the client requests it, but rather the memory address at which it was loaded. Rider's debug evaluator really hates this and will no longer allow to evaluate much related to GameObjects or even basic core libs's methods.

The solution for this problem is fortunately, very simple: BepInEx allows to change the assembly to use as the entrypoint. We could target another assembly instead of UnityEngine.CoreModule.dll. Practically speaking, this can introduce compatibility issues with BepInEx as a whole, but for just Bug Fables, a suitable entrypoint that's not in that assembly can work just as well with testing.

A suitable entrypoint for this game is one located in the UnityEngine.VFXModule.dll using the .cctor of the type VFXManager. With testing, BepInEx's ChainLoader still worked and plugins could load, but this should only be done for debugging in case it impacts mods's compatibilities.

In order to do this change, launch the game once with BepInEx installed which will create a file at `BepInEx/config` called `BepInEx.cfg`. Close the game and the file changing the following:

```
[Preloader.Entrypoint]

## The local filename of the assembly to target.
# Setting type: String
# Default value: UnityEngine.CoreModule.dll
Assembly = UnityEngine.CoreModule.dll

## The name of the type in the entrypoint assembly to search for the entrypoint method.
# Setting type: String
# Default value: Application
Type = Application

## The name of the method in the specified entrypoint assembly and type to hook and load Chainloader from.
# Setting type: String
# Default value: .cctor
Method = .cctor
```
to
```
[Preloader.Entrypoint]

## The local filename of the assembly to target.
# Setting type: String
# Default value: UnityEngine.CoreModule.dll
Assembly = UnityEngine.VFXModule.dll

## The name of the type in the entrypoint assembly to search for the entrypoint method.
# Setting type: String
# Default value: Application
Type = VFXManager

## The name of the method in the specified entrypoint assembly and type to hook and load Chainloader from.
# Setting type: String
# Default value: .cctor
Method = .cctor
```
and save the file. You may relaunch the game and plugins should still work on top of BepInEx as well as the Rider debugger's evaluator.

> NOTE: If you happen to use Rider on Linux while the game runs via Wine/Proton, you ALSO need to do the steps mentioned above about Wine/Proton separately to this.

## Once everything is done
You can now try to launch the game normally. If you have performed everything correctly, the game should launch with no noticeable changes. If it just hangs without anything happening or if the crash handler launches, verify that you have copied the correct files and changed your `boot.config` as well as your `doorstop_condig.ini` correctly then try again.

And that's all! Your game now uses the newer Mono runtime!