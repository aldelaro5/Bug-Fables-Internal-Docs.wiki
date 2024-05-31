This page is going to explain everything there is to know about debugging the code of Bug Fables. While it is possible to read the code after decompiling it (details on this alone [here](Decompiling-the-code.md)), this only does what in reverse engineering is refered to as static analysis.

Static analysis does allow you to understand a lot, but often times, that's not enough. What if you need to see the game and code in action to understand its nuances? That's where dynamic analysis is more appropriate where the game is ran and you inspect what it does in details as it does so. That's essentially what debugging is.

It will take some manipulations to make this work. The result however is seamless debugging with Visual Studio or JetBrains Rider which gives you a ton of insights on the game. This is especially important for very complex modules like `BattleControl`.

There are 3 main options to setup debugging: DnSpyEx and Doorstop debugging. Let's describe what each options entails before detailing the steps to do to set this up.

## DnSpy/DnSpyEx
[DnSpy](https://github.com/dnSpy/dnSpy) was a program that integrated [ILSpy](https://github.com/icsharpcode/ILSpy) to be able to decompile C# code as well as to debug this code. While the decompilation is of poor quality thanks to using a very old version of ILSpy, the debugging part can still be useful. For many, it was the first option since it's relatively quick to setup and it only requires to patch the game's runtime (which is just one file change).

Unfortunately, DnSpy is no longer maintained. Its repository got archived for unknown reasons. Thankfully, someone revived the project calling it [DnSpyEx](https://github.com/dnSpyEx/dnSpy) which already has seen multiple improvements on it. Sadly, it only works on Windows and attempts to make it run on Linux has not shown good results. If you want to use it, you MUST have access to a Windows machine (physical or virtual).

That being said, while it works great for many games, Bug Fables is not one of them. The problem is DnSpyEx is very inefficient at decompiling particularly large methods and modules. Bug Fables happens to contain 2 that are large enough to slow the program to a crawl during debugging on each launch (up to 5 minutes of waiting per launch). To make matters worse, these 2 methods are very common and essential to the game's codebase meaning they can't easily be avoided in debugging.

To give an idea why this is such a huge issue, if you want to debug an enemy's attack, it first involves letting DnSpyEx decompile BattleControl which takes about 1-2 minutes. Then, you need to start the game or attach to it, this part is fine. Finally, you would let the enemy do the attack so your breakpoint can be hit. When it is hit however, DnSpyEx needs to further decompile things and this one can take UP TO 3 MINUTES! And none of this work is cached anywhere: unless DnSpyEx is never closed, it will always do this regardless because you are debugging DoAction which is the largest function in the game and DnSpyEx simply has a lot of trouble to deal with it.

To top it all off, extended usage has revealed that the debugging connection is not particularly stable. It can easily cause a game crash or just interrupt unexpectedly leaving the game softlocked. If this happens, the whole decompilation process needs to happen again. If you want to use the editor, once again, it takes forever to even load the code window let alone apply the changes on large functions. Finally, the last issue: you are still dealing with a poor decompilation meaning the code isn't even that easy to read compared to what you can get from a better decompiler.

All in all, these issues makes **DnSpyEx the worst choice for debugging**. It is usable but it offers so much caveats that there's a lot of limit to what one can do with it. That being said, for the sake of completeness, there's a page that covers how to set it up [separately](DnSpyEx.md).

Let's move on to the option this guide will focus on: decompiling with recompiled sources.

## Debugging using recompiled sources
To understand how this method works, a couple of questions needs to be answered namely how is this even possible?

ILSpy has gotten to the point where the code is VERY close to be able to be compiled with modern compilers. This means it is possible to compile your own `Assembly-CSharp.dll` either with or without modifications which is invaluable for testing.

The best advantage about this is since we are using actual sources with modern tools, there is no performance penalty. It will behave as if a real program was being debugged. This one pros makes it the best way to go about it.

It's alone already a better way to analyze the code and test editing it, but thanks to Doorstop 4, we can go further.

### About Doorstop 4 debugging capabilities
Before Doorstop 4 released, the only way to debug the game assemblies using recompiled sources was to turn the release build of the game into a development build. This is possible because the way a Unity game is built results in most of the files coming from Unity's installation directly and there isn't anything stopping you from swapping the release build version of the files to their development ones.

This is however very cumbersome and inconvenient because not only it involves installing Unity itself, but it involves replacing most of the files of the game without an easy way to revert this procedure. The only way to revert would be to replace the files from a backup or use the Steam's feature called verify integrity of cache files. Additionally, this will impact the game's behavior because the game now treats the environment as if it was a development build and it is known to alter some logic. This can be desired, but it can also be unwanted due to wanting to research the game as it is shipped to users.

That being said, we still want its debugging capability which are huge because it allows to have a debugging server that modern IDE can see. This even allows remote debugging since it's a server so you can debug on your local network! Fortunately, Doorstop 4 added the capability to do exactly the same thing without the need to go through this procedure. 

All you need to do is to install BepInEx 5 which comes with Doorstop 4. The documentation to do so is available [here](https://docs.bepinex.dev/articles/user_guide/installation/index.html) (Always follow the Windows instructions even if you are on linux as the game is Windows only).

> NOTE: You MUST use a BepInEx version between 5.4.23 inclusive and 6.x exclusive. This is because version 5 is stable at the time of writting unlike version 6 and 5.4.23 is the first version that comes with Doorstop 4 which is needed here.

~~In theory, this would be all that was needed to debug the game. However, there's another problem and it has to do with the game using the old Mono runtime Unity shipped with. It's so old that even when it was shipped in Unity 2018.4, it was far deprecated. This creates a lot of problems for modding in general, but the main one that directly impacts debugging is it does not work with Doorstop 4's debugger. Let's explore briefly why this runtime is such a problem.~~

> NOTE: As of 2024-05-29, the mono runtime is no longer an issue as a hotfix was applied in version 1.1.3 of the game that upgrades the runtime. For historical reasons, the procedure to upgrade the runtime for older version can be consulted [here](Upgrading-the-mono-runtime.md).

## Configuring Doorstop 4 for debugging
Open Doorstop's `doorstop_config.ini` that you installed as part of the runtime upgrade procedure above with a text editor. Scrolling down a bit, you should see this by default:

```ini
# If true, Mono debugger server will be enabled
debug_enabled=false

# When debug_enabled is true, this option specifies whether Doorstop should initialize the debugger server
# If you experience crashes when starting the debugger on debug UnityPlayer builds, try setting this to false
debug_start_server = true

# When debug_enabled is true, specifies the address to use for the debugger server
debug_address=127.0.0.1:10000

# If true and debug_enabled is true, Mono debugger server will suspend the game execution until a debugger is attached
debug_suspend=false
```

The explanation provided by Doorstop are pretty helpful and this mechanism works almost the exact same way then if you turned the release build into a development one. For example, simply changing `debug_enabled` to true will have the server run continuously without suspending the game and it will be accessible on your local machine (that's what `127.0.0.1` means) on port 10000.

If you instead want the game to stall until you connected, change `debug_suspend` to true. If for some reason, you want to use another port or address, change `debug_address` accordingly. `debug_start_server` should not be changed because as mentioned before, we are not going to turn the release build into a development build. This setting is only there due to potential conflict between the 2 debuggers and is therefore unneeded here.

For remote debugging, you can change the address to 0.0.0.0 which will allow any devices on your LAN to contact the debug server allowing remote debugging.

Save the file and once it's done, you are now setup for debugging! At least on the game's side, let's talk about how to setup the sources for debugging.

## Setting up the code
I mentioned earlier that we need to be able to recompile `Assembly-CSharp.dll` which first involves decompiling it. For the decompilation part, the entire process is outlined in [this guide](Decompiling-the-code.md). Follow this guide and come back here once it is done.

Once you are done, you should have a `.csproj` file as well as all the sources ready to be compiled. From there, you can open the csproj using the IDE of your choice, but either Visual Studio or JetBrains Rider is recommended. Visual Studio Code may also work, but is untested. Either way, recompiling works the same way no matter the tool you use.

To recompile, it should be as simple as doing a simple solution build. ILSpy's decompilation quality is so good that there shouldn't be any issue: it should be able to be recompilable as is.

That is all that you need to recompile! Once you have done so, you should have a compiled dll and its corresponding pdb file. Move both of these files to the place the original `Assembly-CSharp.dll` is located overwriting it in the process. The pdb MUST be next to the dll for the debugging to work and this must be done every time you recompile the dll.

Lastly, we need to setup some stuff on the IDE side.

## Setting up an IDE
From now on, debugging the game behaves as if you are debugging a standard Unity development build so if you are familiar with this procedure, you are done! The only detail worth mentioning for you is unlike Unity's way of debugging, it will not broadcast the server's address. This means if you try to attach, the server search of your IDE will not find it. You will have to enter the address and port you configured earlier manually.

If you aren't familiar however, this part is for you. This is where it starts to differ depending on which IDE you are using. 

### Visual Studio
On Visual Studio, you want to launch the installer and install a module called Visual Studio Tools for Unity or VSTU for short. This does not come by default so make sure you have it installed before proceeding. After you have it installed, open the project (or the solution Visual Studio generated for you) and launch the game. Once it's launched, you can go to debug -> Attach Unity Debugger and click on Input IP. From there, enter the address and port that you chose in your `doorstop_config.ini` file and click OK. You should now be connected to the game. To test debugging works, put a breakpoint at the start of `MainManager.Update()` which should be hit soon after you place it.

### JetBrains Rider
The required plugin (labeled Unity Support) already comes bundled with your installation so you don't need to install anything. Simply open the project and launch the game. From there, go to Run -> Attach to Unity Process... and click Add player address manually. From there, enter the address and port that you chose in your `doorstop_config.ini` file and click OK. Finally, click on the Custom Player entry that appear and click OK. You should now be connected to the game. To test debugging works, put a breakpoint at the start of `MainManager.Update()` which should be hit soon after you place it.

#### Additional step for debugging using Jetbrains Rider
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

### Visual Studio Code
Visual studio code is untested, but Microsoft released an extension that should support this debugging method. More information [on the extension's page](https://marketplace.visualstudio.com/items?itemName=VisualStudioToolsForUnity.vstuc)

## Additional steps for Wine/Proton
If you are on Linux, Doorstop won't work immediately because you need to apply a dll override setting in the winecfg of the wine prefix you are using. If you plan to run the game through Steam only using proton, simply follow the exact instructions provided in [BepInEx's documentation](https://docs.bepinex.dev/articles/advanced/proton_wine.html).

If you are using wine by itself however, this is simpler. Simply run `winecfg` on the prefix you use (if it's the default one, the command alone is fine) and go to the libraries tab. Type `winhttp` in the field and click add. You should now see `winhttp (native, builtin)` at the end of the list.

There is also a special quirk with Doorstop debugging under wine: the mono debugging server will send the Windows paths of the files to the client. This means Windows path using wine's virtual Z: drive. This is known to not be reocognised correctly by debuggers because the paths don't actually exist outside of wine.

To workaround this issue, I took the code of the mono that came from Unity 2018.4.12f1 and applied a patch to translate all modules's filepaths to UNIX compatible ones. It by default only does it if it starts with `Z:`, but you should only be using this mono version if you are planning to debug the game as it runs under Wine/Proton.

You can find the binaries (and consult the changes if you'd like) [here]( https://github.com/aldelaro5/mono/releases/tag/2018.4.12f1-mbe-winepath-fix) Use the bitness corresponding to your version (usually 64 bit). To patch it, replace the file `MonoBleedingEdge/EmbedRuntime/mono-2.0-bdwgc.dll` with the one in the zip. You may rename the old one before replacing it in case you want to revert to the vanilla one. This is ONLY necessary for debugging: mods shouldn't need it to function.

This should be all that's needed for the debugger to see all modules and to invoke them for evaluation, but there is one more thing if you use Jetbrains Rider.
