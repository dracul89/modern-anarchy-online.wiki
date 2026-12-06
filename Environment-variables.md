Switches you set before starting the client. They are read once at start, so restart the client after changing one.

- [How to set one](#how-to-set-one)
- [Custom textures and models](#custom-textures-and-models)
- [Graphics switches (Raspberry Pi and other small devices)](#graphics-switches-raspberry-pi-and-other-small-devices)
- [Settings that help on a Raspberry Pi](#settings-that-help-on-a-raspberry-pi)

---

## How to set one

**Windows (PowerShell)**, for this window only:

```powershell
$env:MAO_GPU_REPORT = "1"
& "$env:LOCALAPPDATA\Programs\Modern Anarchy Online\mao-client.exe"
```

Start the client from the same PowerShell window. The path above is where the installer puts it; for the `.zip`, use
the folder you unpacked it to. To keep a variable for good, add it under System Properties, **Environment
Variables**, then start the client again.

The Windows program has no console window, so what it prints (such as `MAO_GPU_REPORT`'s lines) only shows when it
goes to a file:

```powershell
& "$env:LOCALAPPDATA\Programs\Modern Anarchy Online\mao-client.exe" *> "$HOME\mao-output.txt"
```

**Linux**, in front of the command:

```sh
MAO_GPU_REPORT=1 ./ModernAnarchyOnline-<version>-linux-aarch64.AppImage
MAO_GPU_REPORT=1 ./play.sh
```

**macOS**, from Terminal:

```sh
MAO_GPU_REPORT=1 "/Applications/Modern Anarchy Online.app/Contents/MacOS/mao-client"
```

Several at once: `MAO_SOFTWARE_GPU=1 MAO_GPU_REPORT=1 ./play.sh`.

---

## Custom textures and models

| Variable | What it does |
|---|---|
| `MAO_MESH_REPLACE=<folder>` | Pictures and models in this folder are drawn in place of the game's own. |
| `MAO_TEXTURE_EXPORT=<folder>` | Every texture the client loads is also written to this folder as a PNG, under the name a replacement needs. |
| `MAO_MESH_EXPORT=<folder>` | Every model the client loads is also written to this folder as an `.obj` with its textures, to build a replacement on. |

Each folder must already exist.

### Replacing a texture

1. Make two empty folders, for example `C:\mao\export` and `C:\mao\replace`.
2. Start the client with `MAO_TEXTURE_EXPORT=C:\mao\export` and go where the texture you want to change is shown.
   Each texture that is drawn turns up in the folder once, named `<type>_<number>.png` in hexadecimal, for example
   `f6954_40f1.png`.
3. Copy the one you want into the replace folder, keep its name, and paint over it. Any size works. Its transparency
   is used as the game's own texture's would be.
4. Start the client with `MAO_MESH_REPLACE=C:\mao\replace`. The picture is drawn wherever the game uses that
   texture: a skin, armour, a wall, the ground.

On Windows, both at once:

```powershell
$env:MAO_MESH_REPLACE = "C:\mao\replace"
& "$env:LOCALAPPDATA\Programs\Modern Anarchy Online\mao-client.exe"
```

### Replacing a model

In the same replace folder, `<number>.glb` (a binary glTF, the model's number in hexadecimal, as `MAO_MESH_EXPORT`
names its `.obj` files) is drawn in place of that model: a head, worn gear, a prop. Build it on the exported
`.obj`, in the same space and size: the client keeps the original's place, turn and material, and takes only the
new triangles and the file's base colour picture. Node transforms in the file are not applied, so apply them before
exporting. This is an experiment: animated models are not replaced.

### Good to know

- Only your own client shows the change; other players see the game as it is.
- Exported textures and models come from the game's files and belong to Funcom. Keep them for your own use.

---

## Graphics switches (Raspberry Pi and other small devices)

| Variable | What it does |
|---|---|
| `MAO_SOFTWARE_GPU=1` | Draws everything on the processor instead of the graphics chip. Very slow, but shows whether a problem is the graphics driver. |
| `MAO_PLAIN_TEXTURES=1` | Keeps textures uncompressed even where the device could compress them. More graphics memory; only for comparing. |
| `MAO_GPU_REPORT=1` | Prints what the graphics device holds, every other second. A number that only climbs is a leak worth reporting. |
| `MAO_SMALL_GPU=1` | Makes a desktop graphics card act as if it had a Raspberry Pi 5's limits (4 colour targets, 4096-pixel textures). For testing on a desktop; a real Pi doesn't need it. |
| `MAO_NO_SOUND=1` | Starts without sound, to rule the sound device out when the client won't start. |

### Raspberry Pi 5

- Releases up to 0.1.19 stop with `Limit 'max_color_attachments' value 8 is better than allowed 4` on the Pi 5's
  graphics (V3D). The release after 0.1.19 fixes this; no switch is needed then.
- With 0.1.19 or older, the only way past it is `MAO_SOFTWARE_GPU=1`, which is too slow to play but shows the client
  starting.
- Use the `linux-aarch64` AppImage or `.tar.gz`. The Pi needs Raspberry Pi OS (or another distribution) with Mesa's
  Vulkan driver; `vulkaninfo --summary` should list "V3D".
- The Pi's graphics can't use compressed textures, so textures take more memory there. The client handles this by
  itself.

---

## Settings that help on a Raspberry Pi

These are settings, not variables: type them in the game's chat box, or set them in the launcher's **SETTINGS**.
They are kept for the next start.

| Command | Effect |
|---|---|
| `/setoption render_scale 0.6` | Draws at 60% of the window and scales the picture up (0.4 to 1.0). |
| `/setoption antialiasing off` | No edge smoothing (`off`, `msaa` or `taa`). |
| `/setoption view_distance 600` | Draws less far (200 to 4000). |
| `/setoption char_distance 100` | Draws other characters less far. |
| `/setoption bloom original` | No glow of bright light. |
| `/setoption effect_lights original` | Glowing effects don't light their surroundings. |
| `/setoption lighting original` | The original's lamp light. |
| `/setoption water original` | The original's water. |
| `/setoption storms original` | No modern storms. |

Shadows are set in the launcher's **SETTINGS**; turning them off saves the most on a small device.
