Retro Vision Pro ReadMe
=====================================================

Retro Vision Pro effects are Post Process Materials.
Each effect also includes a ready-to-use Material Instance located next to the material.

1) Add a Post Process Volume
----------------------------
1. Place a Post Process Volume in your level.
2. If you want the effect to apply everywhere, enable:
   Infinite Extent (Unbound)

2) Add an Effect Instance to the Volume
---------------------------------------
1. Select the Post Process Volume.
2. Find the Post Process Materials array:
   Details -> Rendering Features -> Post Process Materials
   (The exact section name may vary by UE version.)
3. Click "+" to add a new slot.
4. Set the slot type to Asset Reference (if required).
5. Assign the Material Instance of the effect you want (for example "M_NTSC_Bleed_Classic").

3) Adjust the Effect Settings
-----------------------------
1. Open the chosen Material Instance (MI_*).
2. Modify the parameters (sliders / toggles) in the instance.
3. Changes update in real time in the viewport and in Play mode.

4) Stack Multiple Effects (Optional)
------------------------------------
1. Add more slots to the Post Process Materials array.
2. Assign additional Material Instances for other effects.
3. Use the order in the array to control which effect is applied first/last (results may vary per effect).

Notes
-----
- Use Material Instances for editing. Do not edit master materials unless you want to change the shader itself.
