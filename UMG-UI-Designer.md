3D Widget Infront of Everything Depth Render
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

3D Item Preview Widget
---

- Create **Render Target** (Right Click at Content Browser -> Textures & Materials -> Render Target)

- Create **Actor** and Open
  - Add **StaticMesh** Component Component
  - Add **SceneCaptureComponent2D** Component
  - Add you created **Render Target** to SceneCaptureComponent2D -> Screen Capture -> Texture Target
  - If you want to **PostProcess** worked on Widget you also need to change Screen Capture -> Capture Source to **Final Color (LDR) in RGB**
  - Add this Actor to the Scene (If you don't want to see anything else in the scene, pull it out of the sky box)

- Create Material and Open
  - Change Material Domain to **User Interface**
  - Change Blned Mode to **Translucent**
  - Add a Texture Sample Node and link to Final Color
  - Set you created **Render Target** to Texture Sample -> Material Expression Texture Base -> Texture
  - If you want to use Alpha, you also need to Set Opacity

- Create Widget Blueprint and Open
  - Add a Image widget
  - Set you created Material to Image -> Appearance -> Brush -> Image

Interact with 3D Widget
---

- Add a **WidgetInteraction** Component
  
  [[https://github.com/chaolunner/UE4Framework/wiki/images/widget_interaction.png]]

- Refer to how to respond to mouse press or VR controller press
  
  [[https://github.com/chaolunner/UE4Framework/wiki/images/widget_interaction_response_mouse_press.png]]

  [[https://github.com/chaolunner/UE4Framework/wiki/images/widget_interaction_response_vr_controller_press.png]]