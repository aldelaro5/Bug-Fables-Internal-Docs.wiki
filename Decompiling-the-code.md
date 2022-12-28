# Disclaimer
DO NOT PUBLISH OR PUBLICLY SHARE ANY SOURCE FILES YOU GOT AS A RESULT OF FOLLOWING THIS GUIDE! While decompiling the game's code doesn't recover all of it, it recovers it enough to be VERY CLOSE to be binary compatible. You could be held legally liable for copyright infrigement by publishing these files! Keep them on your machine and only use them for your personal purposes!

# Preface
To understand Bug Fables's internals, it's very important to be able to read its code and to reverse engineer it. Since this game is in Unity with the Mono scripting backend, a lot of this process is already done with easy to use tools. It's important to understand why as this is usually not the case in games that were made in Unreal for example who primarly uses C++. This guide will focus on the Steam version of the game, but it will be similar and work for any PC version other than gamepass.

## About Unity and the C# language
Unity primarly offers C# as the scripting language of choice, a part of the .NET framework. C# functions similarly to Java in the sense that unlike many compiled languages such as C/C++, when the code is compiled, the end result is not CPU specific assembly code. What the C# compiler does is it will compile to a special language called IL (stands for intermediate language) which offers much more abstraction compared to the target CPU's assembly code. The CPU cannot read this directly so instead, the C# runtime (which needs to be installed) runs the code via real time compilation to CPU assembly. It's said to compile "just in time" so this is often called a JIT or a recompiler. This whole process results in not just portable code, but portable executables as well since everything runs using the same runtime. For more information, you can consult [this documentation by Microsoft](https://docs.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/).

The reason this is important in the case of reverse engineering is because the code we have is at a much higher level than other compiled languages would produce. It contains way more informations which is good since reverse engineering is all about gathering information and understanding what has been gathered. It contains so much information that with tools specialised in decompiling IL, it is possible to recover a significant portion of the code.

It should be noted how not all Unity games have their code end up in IL because Unity offers 2 backends to compile the scripts: Mono and IL2CPP. The former is an open source implementation of the .NET runtime with some modifications by Unity so the code will end up in IL just like anything in C# would. IL2CPP on the other hand is a backend that involves first compiling to IL, then recompiling it to C++ and finally compiling that to native CPU assembly. What this means is games that uses this backend will have assembly code which is much more complex to reverse engineer. While there are ways to recover informations from IL2CPP games, it will not recover nowhere as much as any Mono games can get recovered. For more about IL2CPP, consult [this documentation by Unity](https://docs.unity3d.com/2018.4/Documentation/Manual/IL2CPP-HowItWorks.html)

Luckilly, Bug Fables was compiled using the Mono scripting backend meaning everything recoverable by IL code is available.

## Which decompiler tool to use?
There are many choices of C# IL decompiler, but only one of them stood out to be the best after thorough testing: [ILSpy](https://github.com/icsharpcode/ILSpy). The decompiler  especially matters for Bug Fables because it contains some large functions which can be very difficult for a decompiler to reproduce semantically. It also should be able to generate code that is as close as possible to being recompilable which can help to quickly perform patches as a test and it can also help with debugging.

## About DnSpy/DnSpyEx
It should be noted here that a popular tool called [DnSpy](https://github.com/dnSpy/dnSpy) is frequently mentioned to perform this task. While it does use ILSpy, its usage in decompilation is **not recommended** because it uses an ancient version of it and it has been shown to produce results of poor quality compared to the current version of ILSpy available. This also doesn't help that the project is no longer maintained, but there is a fork with improvements available called [DnSpyEX](https://github.com/dnSpyEx/dnSpy) which is more maintained, but still uses an ancient version of ILSpy. DnSpyEx remains an option for debugging, abeilt with several caveats such as the fact it only works on Windows (testing to run it using wine/proton on Linux have been unfruitful).

## About AssetRipper
As it turns out, the best tool for extracting the assets of the game, [AssetRipper](https://github.com/AssetRipper/AssetRipper), does offer ILSpy integration and it will export the scripts using a very recent version of ILSpy. That being said, there was an issue prior to preview 0.3.0.1 that resulted in improper lambdas and Coroutines decompililation which resulted in much worse code than using ILSpy standalone. **Make sure you use AssetRipper preview 0.3.0.1 or later if you intend to use it**. If you have a recent enough version though, this is the quickest way to get started because it also extracts the whole game as an added bonus which is detailed [here](https://github.com/aldelaro5/Bug-Fables-Internal-Docs/wiki/Extracting-the-assets).

Alos note that AssetRipper's purpose is to recover a Unity project as close as possible which means it will not generate a csproj file. This is only a mild inconvenience, but it means you will need to create the csproj yourself using any IDE and add the files later. It should be a "Class Library" using C# version 4. Make sure the project name is `Assembly-CSharp`.

If you still want to decompile the game without extracting it, keep reading this page.

## Locating the compiled code from the game
First, locate your game's install location. You can consult [this document](https://github.com/aldelaro5/Bug-Fables-Internal-Docs/blob/master/Game%20files%20structure.md) for help on it and how it should look.

From there, we want to decompile the `Assembly-CSharp.dll` as it contains all the code of the game. We are not interested in `Assembly-CSharp-firstpass.dll` as it only contains the [Steamworks.NET](https://github.com/rlabrecque/Steamworks.NET) code which is already open source and not stricly related to Bug Fables (you may need to decompile it if you intend to use an AssetRipper's exported Unity project). The file should be under the Bug `Fables_Data/Managed` folder. Keep in mind the location of this file for later.

## How to use ILSpy to decompile the game
There are many frontends available, but for a simple decompilation, there are mainly 2 that are of interest: the dotnet tool command line version and the GUI version. They use the same decompiler, but the GUI version has slightly more features (such as the ability to specify if you want all enum values to be explicit).

### ILSpy GUI/AvaloniaILSpy
If you are on Windows, you want to get [the standard GUI application](https://github.com/icsharpcode/ILSpy/releases) as it has less UI issues than the Avalonia version. If you are on Linux, you must use [AvaloniaILSpy](https://github.com/icsharpcode/AvaloniaILSpy/releases) as the standard version does not support Linux. There are minor caveats with the Avalonia version, but they will be mentioned further in this guide and both version are similar in UI so most instructions will apply to either versions.

Simply download the lattest release and extract the zip to your desired location (note for AvaloniaILSpy users: you may need to extract a zip inside of a zip due to a quirk in the way it is shipped). Execute the executable inside the extracted folder.

Once you open it, make sure you select the C# version 4 at the top. The reason for this is because since this game uses the older Mono runtime from Unity, it only officially supports C# 4. It tends to get rid of recompilation issues too. You may configure additional settings in the View -> Options menu.

#### Options window
We are only interested in the Decompiler tab of the settings window. It is not recommended to touch the C# settings as the defaults are suitable already (and we are only using the features up to C# 4). 

A quick note for AvaloniaILSpy users: unfortunately, there is a graphical bug in how the checkboxes of the settings work. You may need to first select the setting you want to toggle first and then click on the checkbox a second time to actually toggle it. It may not look like it is enabled, but you can confirm it was toggled properly by selecting any other settings in the list to visually see the checkmark.

That being said, there are a couple of settings that can be of interests:
- Use SDK style project format: this should remain checked, but in the event that you want to recompile the code using Unity's xbuild toolset, this will need to be disabled as xbuild cannot recognise the new SDK format.
- Always show enum members values: I would recommend turning this on because this game tends to contain large enums which can be weird to track which value is which if you are looking at its definition. If it is unchecked, it will just output implicit declaration (where each enum value increases by one after the previous one).
- Separate local variable declaration: I recommend leaving this one unchecked because this tends to add unnecessary lines and is overall nicer to read.

The rest should be left at default. Click OK once you are done.

#### Decompiling
Click the open file icon or use the File -> Open... menu. Select your `Assembly-CSharp.dll` file that you located earlier and from there, you should see it appearing on the assembly list located to your right. To make sure it is detecting the file properly, you should see one element being named `MainManager`. To locate it, expend the DLL assembly by clicking the + button on the left and expend the `-` entry underneath it.

This allows you to preview the code on the right, but there are better tools to analyse and read the code once it is exported as a csproj project. To do so, right click on `Assembly-CSharp` on the left and choose Save Code... From there, select a folder (preferably an empty one) to export the file and click OK.

> NOTE FOR AvaloniaILSpy USERS: MAKE SURE THE FILE NAME FIELD ENDS WITH THE `.csproj` EXTENSION! There is a bug where it will not put it automatically and not having it will result in the decompiler exporting in single file mode which is undesirable.

After a short time, the decompilation should end and you should have the files ready in the folder you selected. In there, you will see all the .cs files that were decompiled, an assemblyinfo.cs file that was generated by ILSpy as well as the csproj file. This csproj file is compatible with IDE such as Visual Studio, Visual Studio Code and Jetbrains Rider.

That's it! You may now analyse and read the code of Bug Fables.

## ILSpyCmd
If you wish to use the [command line version](https://github.com/icsharpcode/ILSpy/tree/master/ICSharpCode.ILSpyCmd) instead, you must have the [dotnet SDK](https://dotnet.microsoft.com/en-us/download) (not the runtime, the SDK) installed on your machine. After doing so, perform the following command:

`dotnet tool install ilspycmd -g`

Once it is installed, you can do the following command to start the decompilation:

`ilspycmd -p -o DESTINATION_FOLDER -lv CSharp4 ASSEMBLY-CSHARP-DLL`

This will decompile `ASSEMBLY-CSHARP-DLL` as a csproj project located at `DESTINATION_FOLDER` enforcing the version 4 of C# (this gets rid of recompilation problems and it is the version the Mono runtime the game uses officially supports). You should export to an empty folder and to make sure that you are passing the `Assembly-CSharp.dll` file from the game. 

After a short time, the decompilation should end and you should have the files ready in the folder you selected. In there, you will see all the .cs files that were decompiled, an assemblyinfo.cs file that was generated by ILSpy as well as the csproj file. This csproj file is compatible with IDE such as Visual Studio, Visual Studio Code and Jetbrains Rider. You can confirm the decompilation went sucessfully if one of the cs files is named `MainManager.cs`.

And that's all there is to it. Unfortunately, the command line version does not give access to much options so you cannot export to the older project style and you cannot export with explicit enum values.
