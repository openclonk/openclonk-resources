# Icon sources added for the high-resolution (2x/4x) GUI icons

The 2x and 4x GUI and HUD icons in `planet/Graphics.ocg` and
`planet/Objects.ocd/Icons.ocd` are rendered from the icon `.blend` files in
this folder. These files were added for icons that had no model, or that
needed a different pose than the existing files have.

Render them in **Blender 2.79b** with Blender Internal, like the other icon
files here. Newer Blender versions lose their materials and lighting. The
exceptions are the two keyboard files, which use Blender 5 with Cycles.

| File | Icons | Notes |
|---|---|---|
| `GUI Icons/mouse.blend` | GUIIcons: mouse, mouse with X; Control: mouse; keyboard and mouse pictures | New model, fitted to the original 40px icon. Scene as rendered: orthographic camera `c`, sun lamps `key` and `fill`. |
| `GUI Icons/exclamation.blend` | GUIIcons: gear with "!"; GUIIcons2: folder with "!" | The question mark scene of `assorted symbols.blend` (layer 3, `Camera.002`) with an exclamation mark of the same depth and material in its place. Rendered grey and tinted afterwards. |
| `GUI Icons/keyboard WASD.blend`, `GUI Icons/keyboard Dvorak.blend` | Control: keyboard and mouse pictures | Blender 5, Cycles. Keys in the Clonk key shape with Endeavour letters (font packed). The mouse and the red plus are added when composing the picture. |
| `HUD/ExitDoor.blend` | GUIIcons: door with red arrow | The door of `Icons.blend` (layer 2) with the leaf opened inwards by 125°, without the black inner plane, and with the camera lowered by 10°. |
| `HUD/ArrowLeft.blend` | GUIIcons: door with red arrow | The arrow of `Icons.blend` (layer 1, action `Enter`) turned by 20° to point left and tilted by 20°; camera lens 30 mm so it stays in frame. Rendered grey and tinted afterwards. |

Each file renders to a transparent PNG with its saved camera and lights.
