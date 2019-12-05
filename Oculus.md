[Oculus Quest: Quick Start](https://developer.oculus.com/documentation/quest/latest/concepts/unreal-quick-start-guide-quest/)
---

**Prerequisites**

- Install [Android Debug Bridge](https://developer.oculus.com/documentation/quest/latest/concepts/mobile-adb/)

  [[https://github.com/chaolunner/UE4Framework/wiki/images/adb_environment_variables.png]]

- Install [Oculus ADB Drivers](https://developer.oculus.com/downloads/package/oculus-adb-drivers/)

- Install CodeWorks for Android 1R6u1, which can be found in Engine\Extras\AndroidWorks\[platform].

- Set Android SDK.

  [[https://github.com/chaolunner/UE4Framework/wiki/images/android_sdk.png]]

Oculus Quest Build Failed Solution
---

Error | Fixed
-|-
<br>ERROR: System.ArgumentException: Attempt to construct staged filesystem reference from absolute path (...). Staged paths are always relative to the staging root.</br> <br>[[https://github.com/chaolunner/UE4Framework/wiki/images/quest_build_error1.png]]</br> | <br>Delete related folders in the UE4Game folder</br> <br>[[https://github.com/chaolunner/UE4Framework/wiki/images/quest_build_fixed1.png]]</br>

Build Oculus Rift
---

If the Rift is not working in a Packaged game, make sure that **Start in VR** is checked. **Start In VR** can be found by going to **Project Settings > Description > Settings**.

[[https://github.com/chaolunner/UE4Framework/wiki/images/Rift_Packed_Game.jpg]]
