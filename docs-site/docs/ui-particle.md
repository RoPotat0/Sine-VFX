# UI particles & Grease Pencil

Select a **Frame** and run [Transform](/transform) to turn it into a **UI particle** emitter.
It works like a [3D particle](/part), but it spawns UI elements on screen instead of parts.

The Frame's look and children move into a hidden **RenderLabel** template, and the Frame itself
goes see-through. Each particle is a copy of that RenderLabel.

## Where particles go

- If the Frame is inside a **ScreenGui**, **SurfaceGui** or **BillboardGui**, particles spawn next
  to it there.
- Otherwise they go into a ScreenGui called `DONT_REMOVE_SineVFXGUI`. Leave it in place.

## Property groups

Open the [Properties window](/properties).

| Group          | What it does                                                                 |
| -------------- | ---------------------------------------------------------------------------- |
| **Appearance** | **Instance** (ImageLabel or TextLabel), size (scale and offset), squash, background colour and transparency. |
| **Frame**      | The emitter Frame's own position, size, anchor point, rotation and ZIndex.   |
| **Image**      | Image, colour, transparency, brightness, tiling and slicing. Shows for ImageLabel. |
| **Text**       | Text, colour and transparency. Shows for TextLabel.                          |
| **Emission**   | Speed, rotation, rotation speed, acceleration and emission direction.        |
| **Placement**  | Position, offset and spread angle.                                           |
| **Particles**  | **LockedToFrame** keeps particles moving with the Frame.                     |

Add the **Shape** and **Flipbook** addons from the **Add** dropdown, like on a 3D particle.

Changing **Instance** swaps the RenderLabel's class but keeps its children (UICorner, UIStroke
and so on).

### Brightness

**Brightness** above 1 makes the image glow. If you own the image, SineVFX bakes the brightness
into it (**EditableImage**). If not, it stacks copies of the image to fake the glow.

## Tools

[Emit](/emit), the Particle Counter, [Color](/color), the [Asset Library](/library) and the
[batch tools](/overview) all work on UI particles. A UI particle inside a 3D particle's
RenderPart (in a SurfaceGui or BillboardGui) fires with its [nested events](/part#nesting).

## Preview and ship

Preview in the [Emit window](/emit), plant the [runtime module](/module) and fire it with
`VFX.emit(frame)`. See the [Runtime API](/api).

## Grease Pencil

**Grease Pencil** is the second UI type. Instead of spawning particles, it plays frames you draw
yourself, like a flipbook. Set **UIType** to **Grease Pencil** in **Appearance**.

### Frames

The **Grease Pencil** section in Properties lists your frames, each with a thumbnail.

- **+** adds a frame and opens the drawing window.
- Click a frame to draw on it.
- The arrows move a frame up or down, and **X** deletes it.

### Drawing

You draw anywhere on the screen. The small window holds your brush:

| Setting          | What it does                                                    |
| ---------------- | --------------------------------------------------------------- |
| **Tool**         | **Draw**, **Erase** or **Fill**.                                |
| **Color**        | Brush colour.                                                   |
| **Size**         | Brush size.                                                     |
| **Softness**     | How soft the brush edge is.                                     |
| **Transparency** | How see-through the brush is.                                   |
| **Lock Camera**  | Stops the camera moving while you draw.                         |
| **Onion Skin**   | Shows frames before (red) and after (green) the one you're on. Fold it open to set how many and how faint. |

**Copy Frame** copies the current frame into a new one, and **Clear Frame** wipes it. Ctrl+Z
undoes a stroke. The canvas hides while the effect plays.

### Playback settings

| Setting                | What it does                                              |
| ---------------------- | --------------------------------------------------------- |
| **GPFramerate**        | Frames per second.                                        |
| **GPColor**            | Tints the drawing.                                        |
| **GPBrightness**       | Below 1 dims it, above 1 brightens it toward white.       |
| **GPScaleType**        | **Crop**, **Stretch**, **Fit** or **Tile**.               |
| **GPResampleMode**     | Smooth or pixelated scaling.                              |

**Emit** plays the frames once. **Enable** loops them until you disable it. A Grease Pencil
inside a BillboardGui draws and plays on the billboard.

## Related

- [2D particle](/particle-2d) - Roblox's own 2D emitter.
- [3D particle](/part) - the same idea in 3D.
