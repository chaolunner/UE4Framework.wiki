Set Visual Studio Version
---

Edit -> Editor Preferences -> General -> Source Code -> Source Code Editor

Edit -> Project Settings -> Platforms -> Windows -> Toolchain -> CompilerVersion

Deleting a specific C++ Class
---

In order to delete a C++ class from your project follow the steps below:

- Close Visual Studio
- Close UE4 Editor
- Remove the corresponding .cpp and .h file from your disk in explorer
- Remove everything in the folder Binaries
- Right click the .uproject file and click Generate Visual Studio project Files
- Get back to your normal activity

If an error pops up telling you to rebuild the project when launching the UE4 Editor click “Yes”.

How to do a correct move or rename operation
---

You need to know something about [Redirectors](https://docs.unrealengine.com/en-US/Engine/Basics/Redirectors/index.html).

In short, after you did the move or rename, right click on the **Content** browser and click **Fix Up Redirectors in Folder**.

Shortcut Keys
---

Keys | Action
-|-
**F8** | Possess or eject player
**Shift + F1** | Show or hide mouse cursor
**End** | Snap to floor
**~** | Open or close Console

Reference
---

- [Unreal Engine 4 For Unity Developers](https://docs.unrealengine.com/en-US/GettingStarted/FromUnity/index.html)

- [Programming Quick Start](https://docs.unrealengine.com/en-US/Programming/QuickStart/index.html)

- [Blueprints Quick Start Guide](https://docs.unrealengine.com/en-US/Engine/Blueprints/QuickStart/index.html)

- [Blueprint Macro Library](https://docs.unrealengine.com/en-US/Engine/Blueprints/UserGuide/Types/MacroLibrary/index.html)

- [Setting Up Visual Studio for Unreal Engine](https://docs.unrealengine.com/en-US/Programming/Development/VisualStudioSetup/index.html)

- [Introduction to C++ Programming in UE4](https://docs.unrealengine.com/en-US/Programming/Introduction/index.html)

- [Redirectors](https://docs.unrealengine.com/en-US/Engine/Basics/Redirectors/index.html)

- [UMG UI Designer Quick Start Guide](https://docs.unrealengine.com/en-US/Engine/UMG/QuickStart/index.html)

- [Creating 3D Widget Interaction](https://docs.unrealengine.com/en-US/Engine/UMG/HowTo/InWorldWidgetInteraction/index.html)