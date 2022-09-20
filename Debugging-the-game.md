This page is going to explain everything there is to know about debugging the code of Bug Fables. While it is possible to read the code after decompiling it (details on this alone [here](Decompiling-the-code.md), this only does what in reverse engineering is reffered to as static analysis.

Static analysis does allow you to understand a lot, but often times, that's not enough. What if you need to see the game and code in action to understand its nuances? That's where dynamic analysis is more appropriate where the game is ran and you inspect what it does in details as it does so. That's essentially what debugging is.

It will some manipuilations to make this work. The result however is seamless debugging with Visual Studio or Jetbrains Rider which gives you a ton of insights on the game. This is especially important for very complex modules like `BattleControl`.

There are 2 main options to setup debugging: DnSpyEx and recompiling the sources with a transformed build. Let's describe what each options entails before detailing the steps to do to set this up.

## DnSpy/DnSpyEx
[DnSpy](https://github.com/dnSpy/dnSpy) was a program that integrated [ILSpy](https://github.com/icsharpcode/ILSpy) to be able to decompile C# code as well as to debug this code. While the decompilation is of poor quality thanks to using a very old version of ILSpy, the debugging part can still be useful. For many, it was the first option since it's realitively quick to setup (much more than other options) and it only requires to patch the game's runtime (which is just one file change).

Unfortunately, DnSpy is no longer maintained. Its respository got archived for unknown reasons. Thankfully, someone revived the project calling it [DnSpyEx](https://github.com/dnSpyEx/dnSpy) which already has seen multiple improvements on it. Sadly, it only works on Windows and attempts to make it run on Linux has not shown good results so already. If you want to use it, you MUST have access to a Windows machine (physical or virtual).

That being said, while it works great for many games, Bug Fables is not one of them. The problem is DnSpyEx is very inneficient at decompiling particularly large functions and modules. Bug Fables happens to contain 2 that are large enough to slow the program to a crawl during debugging on each launch (up to 5 minutes of waiting per launch). To make matters worse, these 2 functions are very common and essential to the game's codebase meaning they can't easilly be avoided in debugging.

To give an idea why this is such a huge issue, if you want to debug an enemy's attack, it first involves letting DnSpyEx decompile BattleControl which takes about 1-2 minutes. Then, you need to start the game or attach to it, this part is fine. Finally, you would let the enemy do the attack so your breakpoint can be hit. When it is hit however, DnSpyEx needs to further decompile things and this one can take UP TO 3 MINUTES! And none of this work is cached anywhere: unless DnSpyEx is never closed, it will always do this regardless because you are debugging DoAction which is the largest function in the game and DnSpyEx simply has a lot of trouble to deal with it.

To top it all off, extended usage has revealed that the debugging connexion is not particularly stable. It can easilly cause a game crash or just interrupt unexpetedly leaving the game softlocked. If this happens, the whole decompilation process needs to happen. If you want to use the editor, once again, it takes forever to even load the code window let alone apply the changes on large functions. Finally, the last issue: you are still dealing with a poor decompilation meaning the code isn't even that easy to read compared to what you can get from a better decompiler.

All in all, these issues makes **DnSpyEx the worst choice for debugging**. It is usable however and it is the easiest to setup, but it offers so much caveats that there's a lot of limit to what one can do with it. That being said, for the sake of completeness, this wiki will cover how to set it up [separately](DnSpyEx.md).

Let's move on to the option this guide will focus on: decompiling with recompiled sources.

## Debugging using recompiled sources
To understand how this method works, a couple of questions needs to be answered namely how is this even possible?

ILSpy has gotten to the point where the code is VERY close to be able to be compiled with modern compilers. This means it is possible to compile your own `Assembly-CSharp.dll` either with or without modifications which is invaluable for testing.

The best advantage about this is since we are using actual sources with modern tools, there is no performance penalty. It will behave as if a real program was being debugged. This one pros makes it the best way to go about it.

It's alone already a better way to analyse the code and test editing it, but thanks to Doorstop 4, we can go further.

### About Doorstop 4 debugging capabilities
Before Doorstop 4 released, the only way to debug the game assemblies using recompiled sources was to turn the release build of the game into a development build. This is possible because the way a Unity game is built results in most of the files coming from Unity's installation directly and there isn't anything stopping you from swapping the release build version of the files to their development ones.

This is however very combersome and inconvenient because not only it involves installing Unity itself, but it involves replacing most of the files of the game without an easy way to revert this procedure. The only way to revert would be to replace the files from a backup or use the Steam's feature called verify integrety of cache files. Additionally, this will impact the game's behavior because the game now treats the environement as if it was a development build and it is known to alter some logic. This can be desired, but it can also be unwanted due to wanting to research the game as it is shipped to users.

That being said, we still want its debugging capability which are huge because it allows to have a debugging server that modern IDE can see. This even allows remote debugging since it's a server so you can debug on your local network! Fortunately, Doorstop 4 added the capability to do exactly the same thing without the need to go through this procedure. All you need in theory is to install Doorstop 4 and configure the debugging options and that's all.

In theory, this would be all that was needed to debug the game. However, there's another problem and it has to do with the game using the old Mono runtime Unity shipped with. It's so old that even when it was shipped in Unity 2018.4, it was far deprecated. This creates a lot of problems for modding in general, but the main one that directly impacts debugging is it does not work with Doorstop 4's debugger. Let's explore briefly why this runtime is such a problem.

## Why is the Bug Fables's runtime such an issue?
Unity 2018.x moved an experimental runtime they called `.NET 4.x Equivalent` to be the new stable one to use and moved the older one called `.NET 3.5 Equivalent` to be deprecated. They actually removed it entirely in Unity 2019.2.x, but the reason Bug Fables was using it is still is because the project was actually started in Unity 5.5.4. Since by this version, the new runtime wasn't available, the project started with the old one and it stayed the same after the engine upgrade at the fear of not introducing breakage.

This has many negative impacts for debugging, but also modding because it limits the capability of what a plugin can do. To add even more problems, this tool is so old, most IDE stopped supporting it and tests debugging with it revealed to be very unstable. It isn't a surprise modern modding tools such as Doorstop 4 doesn't support it.

The good thing however is this is an easy problem to solve: we can force the game to use the newer runtime this Unity version had available.

### Solving the runtime problem
This procedure is entirely outlined in [this guide](Upgrading%20the%20mono%20runtime.md) as well as a more detailed version of why it is by far the best option for debugging the game using recompiled sources. It also includes a procedure to install a build of BepInEx 5 with support for Dooorstop 4 so by the end of this guide, you will have everything you need to setup debugging in this guide with the bonus of being able to load all BepInEx 5 plugins. This is a relatively simple procedure with 2 zip extractions, one line change in the game's boot configuration and one setting change in Doorstop's configuration.

Once you are done following this guide, come back here for the rest of the debugging setup.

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

Save the file and once it's done, you are now setup for debugging! At least on the game's side, let's talk about how to setup the sources for debugging.

## Setting up the code
I mentioned earlier that we need to be able to recompile `Assembly-CSharp.dll` which first involves decompiling it. For the decompilation part, the entire process is outlined in [this guide](Decompiling-the-code.md). Follow this guide and come back here once it is done.

Once you are done, you should have a `.csproj` file as well as all the sources ready to be compiled. From there, you can open the csproj using the IDE of your choice, but either Visual Studio or JetBrains Rider is recommended. Visual Studio Code may also work, but is untested. Either way, recompiling works the same way no matter the tool you use.

## Recompiling the code
While ILSpy produces code that's very close to be compilable, there's one issue in particular that prevents it from being compilable from the start. It is likely a bug since it's about a feature that shouldn't be available in C# 4 which is what Unity supported officially in the version of Mono the game used. Specifically, you will get errors like:

```[CS8025] Feature 'byref locals and returns' is not available in C# 4. Please use language version 7.0 or greater.```

With codes that looks like
```cs
ref Vector3 reference = ref anArray[0];
Vector3 vector = reference;
Vector3? startpos3 = anObject.something;
reference = vector + startpos3.Value;
```
The problem is for complex reasons, ILSpy is not able to inline this `reference` part and is therefore not able to prevent this C# feature to be used when it shouldn't be since this code is C# 4. Since we know more than ILSpy, we can fix this manually by inlining `reference` which implies `vector` needs to be inlined and you keep inlining until you get this:
```cs
anArray[0] += anObject.something.Value;
```

This line is equivalent to the previous 4. This error can be fixed in a similar ways for every occurrences. As to why this happens, it seems to be a specific compiler optimization making the IL trip up ILSpy's inline detection.

That is all that you need to recompile! Once you have done so, you should have a compiled dll and its corresponding pdb file. Move both of these files to the place the original `Assembly-CSharp.dll` is located overwritting it in the process. The pdb MUST be next to the dll for the debugging to work and this must be done everytime you recompile the dll.

Lastly, we need to setup some stuff on the IDE side.

## Setting up an IDE
From now on, debugging the game behaves as if you are debugging a standard Unity development build so if you are familiar with this procedure, you are done! The only detail worth mentioning for you is unlike Unity's way of debugging, it will not broadcast the server's address. This means if you try to attach, the server search of your IDE will not find it. You will have to enter the address and port you configured earlier manually.

If you aren't familiar however, this part is for you. This is where it starts to differ depending on which IDE you are using. 

### Visual Studio
On Visual Studio, you want to launch the installer and install a module called Visual Studio Tools for Unity or VSTU for short. This does not come by default so make sure you have it installed before proceeding. After you have it installed, open the project (or the solution Visual Studio generated for you) and launch the game. Once it's launched, you can go to debug -> Attach Unity Debugger and click on Input IP. From there, enter the address and port that you chose in your `doorstop_config.ini` file and click OK. You should now be connected to the game. To test debugging works, put a breakpoint at the start of `MainManager.Update()` which should be hit soon after you place it.

### JetBrains Rider
The required plugin (labbeled Unity Support) already comes bundled with your installation so you don't need to install anything. Simply open the project and launch the game. From there, go to Run -> Attach to Unity Process... and click Add player address manually. From there, enter the address and port that you chose in your `doorstop_config.ini` file and click OK. Finally, click on the Custom Player entry that appear and click OK. You should now be connected to the game. To test debugging works, put a breakpoint at the start of `MainManager.Update()` which should be hit soon after you place it.

### Visual Studio Code
Unfortunately, Unity has [stopped maintaining the official extension debugger extension](https://github.com/Unity-Technologies/vscode-unity-debug/issues/207#issuecomment-1131464573). You may have moore luck with an [unofficial fork of it](https://marketplace.visualstudio.com/items?itemName=deitry.unity-debug), but that fork also got unmaintained by its author. It's fair to say that if you want to make debugging work on this, there's no official support. It may be possible, but it hasn't been tested.

## A quick note about debugging on Linux
As it turns out, if everything is setup properly, debugging should also be perfect on Linux even if the game runs through Wine or Proton. This even works if the game is launched by steam too! The only thing to watch out for is making sure that the `winhttp` override in winecfg is added in the wine prefix you are using. The runtime upgrade guide mentioned previously explains how to do this, but as long as it's configured correctly, debugging will work. It also works cross platform: if the game runs on Windows, you can debug from Linux and vice versa. You just need to enter the IP address of the remote machine in your local network.
