Xcode Settings
---

- Regenerate Xcode project files by right-clicking on your project's .uproject file, then under Services select **Generate Xcode Project**.

Using Animation instead of Timeline in UMG
---

**Usually, you don't have to!**

If you want to use Timeline, you can move this part of the Nodes to the **Actor** that can get the **Widget Component Object Reference**, and get the **Variables** on the Widget by following methods: 

&emsp; **Widget Component Object Reference -> Get User Widget Object -> Cast To Widget Class**

If you still want to do this, you can refer to the following methods: 

- Add a custom **Variable**.

- Enable **Expose to Cinematics** at the **Details**.

- *(Is better set **Category** to Animations).

- Add a new Animation with two Tracks

  - Add a Properties Track to record you created Variable.

  - Add a **Repeater** Event Track and Bind a Function to this Track, then you can get you created Variable in this Function.

[Unreal Property System (Reflection)](https://www.unrealengine.com/zh-CN/blog/unreal-property-system-reflection)
---

- Garbage Collection

  **UE4 Garbage Collection only counts references to UObjects that are UPROPERTY()**

  For more details, please see [Garbage Collection & Dynamic Memory Allocation](https://wiki.unrealengine.com/Garbage_Collection_%26_Dynamic_Memory_Allocation#.H).

Data
---

- [Data Driven Gameplay Elements](https://docs.unrealengine.com/en-US/Gameplay/DataDriven/index.html)

- [Data Table](https://docs.unrealengine.com/en-US/BlueprintAPI/DataTable/index.html)

- [JSON Query](https://github.com/Stefander/JSONQuery)

- [Saving Your Game](https://docs.unrealengine.com/en-US/Gameplay/SaveGame/index.html)

Reference
---

- [Logs, Printing Messages To Yourself During Runtime](https://wiki.unrealengine.com/Logs,_Printing_Messages_To_Yourself_During_Runtime#Log_an_Int)

- [Simple Global Event System](https://wiki.unrealengine.com/Simple_Global_Event_System)

- [Global Data Access, Data Storage Class Accessible From Any CPP or BP Class During Runtime](https://wiki.unrealengine.com/index.php?title=Global_Data_Access,_Data_Storage_Class_Accessible_From_Any_CPP_or_BP_Class_During_Runtime)