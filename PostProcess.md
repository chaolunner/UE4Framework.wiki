Post Process Materials
---

Mobile devices can now use **Custom Stencil** in post-processing materials allowing for object outlines, visualizing occluded objects, or other such effects.

This feature requires MobileHDR to be enabled. To enable this feature in your project go to Project Settings -> Rendering -> Postprocessing and set **Custom Depth-Stencil Pass** to **Enabled with Stencil**.

At this moment, custom depth does not work on translucent materials so we are going to work using Opaque material. The translucent workaround is to use a second copy of the mesh using a simple opaque material with Custom Depth enabled and Render Main pass disabled.

We need to set the material domain to **Post Process**.

The material instance must be added to the Materials list of the **Post Process Volume**, we can enable the **Infinite Extend** check if we want to apply the effect to the entire world, regardless of the volume bounds.

Motion Blur
---

How to disable motion blur |
-|
Camera -> PostProcess -> RenderingFeatures -> Motion Blur -> Amount = 0.0 |
PostProcessVolume -> RenderingFeatures -> Motion Blur -> Amount = 0.0 |
ProjectSettings -> Rendering -> Default Settings -> Motion Blur = False |

Reference
---

- [Post Process Materials](https://docs.unrealengine.com/en-US/Engine/Rendering/PostProcessEffects/PostProcessMaterials/index.html)