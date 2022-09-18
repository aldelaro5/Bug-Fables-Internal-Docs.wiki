> NOTE: This is NOT the recommended way to debug the game as explained in length [here](Debugging-the-game.md). This page only explains it as a possible alternative to it, but it should not be used as it causes issues that can be avoided using the recompilation method.

## A quick note about DnSpyEx
It's a fork of the original [DnSpy](https://github.com/dnSpy/dnSpy) project which got archived for unknown reasons. This fork adds more improvements to the original and is the prefered version over the original. [Install it](https://github.com/dnSpyEx/dnSpy) first before continuing with this guide. You want the net-win64 version.

## Setup the runtime
There's 2 ways to setup the runtime for debugging with DnSpyEx: either upgrade it to the newer one and use Doorstop 4's ability to automatically detect DnSpyEx or use the old one, but replace it with a patched version to work with the debugger.

For the upgraded runtime way, simply follow [this guide](Upgrading-the-mono-runtime.md) as it will give you the setup you need by the end of it.

For the older runtime way, there's no sources of a patched mono.dll provided by the DnSpy's archive. One was made specifically for Bug Fables which you can download [here](files/mono.dll). Once you have it, go to the game's folder (use [this guide](https://github.com/aldelaro5/Bug-Fables-Internal-Docs/blob/master/Game%20files%20structure.md) to help with it) and rename the existing mono.dll located at `Mono/EmbedRuntime/mono.dll` to a different name such as `mono-vanilla.dll`. Then, copy the one you downloaded there. This way, you have a backup of the original should you want to revert this procedure.

## Starting the DnSpyEx debugger
First, launch the program. Then, go to File -> open and select the `Assembly-CSharp.dll` from the game's Managed folder under the data folder of the game. This should make it appead on the left with the ability to see the decompilation. After this, Go to Debug -> Start Debugging...

In the window that appears, set Unity as the debug engine and the Bug Fables.exe as the executable. Leave the working directory as the default and click OK. This will launch the game with debugging capabilities.
