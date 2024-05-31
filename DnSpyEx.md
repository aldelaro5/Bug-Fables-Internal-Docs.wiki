> NOTE: This is NOT the recommended way to debug the game as explained in length [here](Debugging-the-game.md). This page only explains it as a possible alternative to it, but it should not be used as it causes issues that can be avoided using the recompilation method.

## A quick note about DnSpyEx
It's a fork of the original [DnSpy](https://github.com/dnSpy/dnSpy) project which got archived for unknown reasons. This fork adds more improvements to the original and is the prefered version over the original. [Install it](https://github.com/dnSpyEx/dnSpy) first before continuing with this guide. You want the net-win64 version.

## Setup the runtime
To setup the runtime for debugging with DnSpyEx, all you need to do is to install BepInEx 5 which comes with Doorstop 4. The documentation to do so is available [here](https://docs.bepinex.dev/articles/user_guide/installation/index.html) (Always follow the Windows instructions even if you are on linux as the game is Windows only). Doorstop 4 will allow connexions from DnSpyEx to work.

## Starting the DnSpyEx debugger
First, launch the program. Then, go to File -> open and select the `Assembly-CSharp.dll` from the game's Managed folder under the data folder of the game. This should make it appead on the left with the ability to see the decompilation. After this, Go to Debug -> Start Debugging...

In the window that appears, set Unity as the debug engine and the Bug Fables.exe as the executable. Leave the working directory as the default and click OK. This will launch the game with debugging capabilities.
