3D Widget UI Infront of Everything Depth Render
---

Here are two ways to do this: 

- If you want 3D widgets to be affected by motion blur
  
  Edit Widget Component |
  -|
  Set User Interface -> Space = World |
  Set Rendering -> Blend Mode = Transparent |
  Set Materials -> Elements = Widget3DPassThrough_Translucent_OneSided |

  Edit Widget3DPassThrough_Translucent_OneSided |
  -|
  Set Material -> Blend Mode = Translucent |
  Set Material -> Shading Model = Unlit |
  Set Translucency -> Disable Depth Test = True |

- Otherwise

  Edit Widget Component |
  -|
  Set User Interface -> Space = Screen |