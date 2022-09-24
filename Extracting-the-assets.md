This game being in Unity, it is compiled in a well defined way that has been reverse engineered to a point where it is possible to recover a significant amount of data from the game. There are many tools to do this, but we will focus on AssetRipper here and it's important to explain why it is the most recommended for most general purposes extractions.

## Why use AssetRipper for Bug Fables extraction?
The simplest reason why [AssetRipper](https://github.com/AssetRipper/AssetRipper) is the best for Unity game extractions is because it is the most recent and still well maintained tool with the goal of getting as close as possible to recovering a Unity project. While it might not be enough to fully recompile the game, that isn't the main purpose we are looking for when extracting the data from the game. What matters the most is the accuracy and getting as much metadata as possible which is exactly what AssetRipper aims to do. Additionally, it is the only tool that works across platforms.

There aren't any other tools that can do this just as well. The only one that comes close is [uTinyRipper](https://github.com/mafaca/UtinyRipper), but not only is that project no longer maintained, it turns out that AssetRipper is a fork of it. This means it implements a codebase that started from uTinyRipper, but with several improvements and way more features. In the end, it has shown to offer better extraction for Bug Fables than uTinyRipper as well as doing it faster and with more conveniences (mainly, AssetRipper allows to force all text assets to be exported as .txt files which wasn't possible with uTinyRipper).

While there are specific reasons why another tool should be used instead of AssetRipper, they only cover very specific use cases. For completeness, here's a brief overview of the usefulness of the other tools available.

### UABE
[UABE](https://github.com/SeriousCache/UABE) or Unity Asset Bundle Editor is a Windows only application to edit and repack assets of Unity. It can at least decompress and lists the assets of Bug Fables as well as dump/edit them, but there isn't a good way to massively extract the data which makes it the least useful tool. The only purpose of it would be to repack data.unity3d with a modified asset, but this use case is not a good one because there are ways to dynamically load and replace assets with mods. It's also a very bad way to do a mod because it can only perform static patching on the data.unity3d which has several limitations. It also doesn't list the directory of the Unity projects very well meaning every files is one row which is incredibly inconvenient.

The bottom line is this tool should be avoided unless you want to do a test which can involve a lot of effort of modding and it would be faster to do it in UABE. It should not be used as a way to make a mod however.

### Asset Studio
[Asset Studio](https://github.com/Perfare/AssetStudio) is a Windows only application to extract assets from Unity games. Its focus is purely to just dump the exported assets into a folder. This isn't great for a couple of reasons, but the main one is that identical filenames will have auto generated names instead. This is a huge problem because the dialogue files in this game are made to have specific filenames consistent across all languages with each their own directory. Not only it looses the actual filename, but it's not even clear which file refers to which languages! On top of all that, it looses the organizational structure of the game which makes reverse engineering very confusing since the code will reference the Unity assets hierarchy which would be lost after extraction.

Nevertheless, it still has some specific use cases that AssetRipper does not cover. The main one is the ability to export every sprites as individual files. AssetRipper can export each atlas as one files, but it does not have the ability to export each sprites within it individually. This could be important because the boundaries of sprites matters a lot in case of wanting to mod them. It also names the files with the the internal index of the sprite as well as its atlas's name which makes it very easy to lookup which sprites is what index. As for the export quality, it's serviceable besides the loss of the game's structure, but it should be noted that the prefab exports are of very poor quality.

Bottom line: if you happen to be on Windows (proton has issues working with it), it can be useful to use for individual sprites extraction. Other than this reason, do not use.

### devx unpacker
devx unpacker is a tool that tries to do a similar job than AssetRipper, but pretty much everything about it is worse. Notably, it costs a huge license fee and has received many criticism for being basically a malware as well as in general doing a much worse job. This is a tool that should not be used under any circumstances.

--------------------------
With that being said, everything not mentioned above will be covered by AssetRipper. The only thing that AssetRipper doesn't cover as well as specialized tools is code decompilation, but it's possible to use a standalone version of ILSpy's decompiler which doesn't have as much issues than the AssetRipper's usage of it and it offers more options. Read [this](https://github.com/aldelaro5/Bug-Fables-Internal-Docs/wiki/Decompiling-the-code) for more details.

Let's get to extracting!

## Using AssetRipper
[Install the latest release of AssetRipper](https://github.com/AssetRipper/AssetRipper/releases) and extract the zip in a desired location. Launch the executable which should greet you with this window:

![AssetRipper configuration window](Screenshots/AssetRipper%20config.png)

Let's go through each options:

- Mesh Export Format: If you want actual models of the prefabs of the game (such as every map), you will want to select `Simple GLB`. Otherwise, leave it to `yaml`.
- Audio Export Format: Leave this to `default`. It will correctly export the original format from the game which is ogg. The `Convert to WAV` option will give you the same files, but they will take more space to store.
- Shader Export Format: This one can be left to `Dummy Shader` for now. There has been limited research on how the shaders of Bug Fables work and as such, this setting doesn't matter too much for now. The dummy shaders are enough to have them compiled in the Unity editor while `Decompile` patially works. You may use `Disassembly` if you wish to reverse engineer them.
- Image Export Format: This is only a convenience option, but the default `png` choice is fine.
- Sprite Exports Format: Leave this to `yaml`. This setting is a little weirdly named because it refers to the actual sprite's object, but not the images used to render it.
- Bundled Assets Export Mode: Leave this to `Group By Bundle Name`. This just changes how files can be named, but the default option gives the cleanest results.
- Terrain Export Format: Leave this to `yaml`. Bug Fables does not use terrains assets so this setting does not matter.
- TextAsset Export Format: **Always change this one to `Plain Text`**. This is because while `Parse` is supposed to detect if a TextAssets is actual text or binary data, it fails to do so here and all TextAssets from Bug Fables are text files so it's fine to force it here. It will correctly put the .txt extension on each files.
- Script Export Format: Leave this to `Decompiled`. The other options are either not implemented or not very useful (the dll export options aren't useful because the code decompiles well enough with ILSpy that it's possible to make it compile with Unity's toolset without too much effort).
- Script Content Level: For most usage, leave this to `Level 2`. Level 3 and 4 will accomplish the same thing because Bug Fables is not an IL2CPP game. `Level 1` can be useful if you want to show or present to others the structure of the game's code without actually showing them the content. `Level 0` is just to not decompile anything.
- C# Language Version: You may set it to `C# 4` as the Mono runtime the game uses officially support up to C# 4, but leaving it to `Automatic - Safe` didn't show any differences in the decompilation so either works.

Once you have configured everything, you can go to File -> Open Folder and select the `Bug Fables_Data` folder from your game. If you need details on how to find it, consult [this](https://github.com/aldelaro5/Bug-Fables-Internal-Docs/blob/master/Game%20files%20structure.md#locating-the-install-location).

Once this is done, it will load everything after a short period. This is what you should be seeing:

![AssetRipper after importing the files](Screenshots/AssetRipper%20import.png)

Notice in the menu bar an entry labeled Unity `2018.4.12`. If you click on it, it gives you an option to download this specific editor version directly which can be very handy. Other than that, the left sides shows the asset containers AssetRipper found as well as the ability to peek their contents of their yaml and metadata on the right. This isn't particularly useful (and is very laggy), but it can be done regardless.

To export everything, select Export -> Export All and select your desired folder. 

> NOTE: THIS WILL DELETE ALL CONTENTS INSIDE THE FOLDER! This is a convenience feature in case you want to export again there, but keep this in mind in case the folder is not empty!

Once this is done, it should only take a minute before being done.

And that's it! It's that simple! If you wish to go back to the configuration window and redo everything, you may use the File -> Reset option.

## Exploring the exported contents
There are a few things to keep in mind regarding the exported files. First off, the actual Unity project is exported in the `Bug Fables/ExportedProject` folder. This means that everything inside this folder is the actual extractions. The `Bug Fables/AuxilaryFiles` folder only contains the game assemblies which is useless because you already have them with the game.

Inside the exported project, you will find the project settings in its own folder which is how the project was configured in the editor at the time it was built. The really interesting folder is the `Assets` folder because it contains the actual meat of the game including sprites, audio, text, etc... More importantly, it is exported while preserving the structure of these files intact which makes it much easier to research the code with them being at the right place.

If you aren't familiar with Unity, you may wonder why is there so many .meta files. They are generated by AssetRipper, but they are actually files for Unity to use because when developing in Unity, it generates one meta file per folder or files inside the project. This is used by Unity to track them in its own format. The reason you see a bunch of them generated by AssetRipper is because it allows Unity to recognize the files if you try to open the project in the editor. The important point is they aren't part of the game, just artifacts left to make it easier to use in Unity.

As for compatibility with Unity itself, you will need to use the exact version the game was built in which is Unity 2018.4.12f1. It will only work partially out of the box even if you replace the scripts files by better decompiled ones for numerous reasons that won't be covered in this guide. The main ones are that the scripts needs to be adapted to work with Unity's toolsets, the shaders haven't been completely reverse engineered and other potential issues.
