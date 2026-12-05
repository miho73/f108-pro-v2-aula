# f108-pro-v2-aula

[한국어](README.md) | **English**

Controls the lighting and dot matrix display of the AULA F108 Pro V2 keyboard from Python code. The HID commands sent by the official driver are analyzed and wrapped in classes, which you combine to build your own behavior.

This is an unofficial project and is not affiliated with AULA.

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Usage](#usage)
- [Examples](#examples)
- [Commands](#commands)
- [Protocol](#protocol)
- [Packet capture](#packet-capture)
- [License](#license)

## Features

| Feature | Description |
|---|---|
| Keyboard backlight | 19 effects, brightness, speed, primary color, secondary color, reverse |
| Side light | 6 effects, color, brightness, speed |
| Dot matrix | Background color, text color, display mode |
| Dot matrix animation | Send any number of 7x7 RGB frames, playback speed |

## Requirements

- Python 3.10 or later
- AULA F108 Pro V2 (USB)

```bash
pip3 install -r requirements.txt
```

## Usage

`main.py` has two parts.

- **Top (up to the `exec()` definition):** Finds and connects to the keyboard, and defines `exec()`, which sends commands. Leave it as it is.
- **Bottom:** Example code. Shows system memory usage as a number on the dot matrix every second.

Replace the example code with your own and run it.

```bash
python3 main.py
```

## Examples

### Backlight and side light

```python
exec(KeyboardBacklight(
    brightness=5,
    speed=3,
    light_mode=KeyboardBacklightMode.Static,
    color=RGBColor("FFFFFF"),
    colorful_effects=False,
    reverse_effects=False,
))

exec(SideLight(
    effect_mode=SideLightMode.SpectrumCycle,
    color=RGBColor("FF0000"),
    brightness=5,
    speed=3,
))
```

### Dot matrix animation

A frame is a `numpy.int8` array of shape `(7, 7, 3)`. Values are sent as raw bytes, so write 255 as `-1`.

```python
frames = []
for i in range(7):
    frame = np.zeros((7, 7, 3), dtype=np.int8)
    frame[:, i] = [-1, 0, 0]   # Column i in red
    frames.append(frame)

exec(DotMatrixAnimation(frame=frames, speed=80))
```

## Commands

| Class | Description |
|---|---|
| `KeyboardBacklight` | Keyboard backlight. Brightness and speed are 1 to 5, effects in `KeyboardBacklightMode` |
| `SideLight` | Side light. Brightness and speed are 1 to 5, effects in `SideLightMode` |
| `DotMatrix` | Dot matrix colors and mode. Modes in `PickupLightMode` |
| `DotMatrixAnimation` | Dot matrix animation. Speed is 0 to 101 |

Colors are hex strings such as `RGBColor("FF0000")`.

## Protocol

| Item | Value |
|---|---|
| VID / PID | `0x38A6` / `0x2749` |
| Interface | Usage `0x0061`, Usage Page `0xFF67` (animation), `0xFF68` (others) |
| Command | `AA <operand> ...`, 64 bytes |
| Response | `55 <operand> ...`, echoes the command |

| Operand | Command |
|---|---|
| `0x23` | Keyboard backlight |
| `0x2A` | Dot matrix |
| `0x2B` | Side light |
| `0x41` | Dot matrix animation (split into 4104-byte reports) |

To add a new command, inherit from `CommandBlock` and implement `command()` and `expect()`. It can then be sent with `exec()`.

## Packet capture

`shock.js` records reports sent and received over WebHID. Paste it into the developer tools console on the AULA web driver page, then connect the keyboard.

| Command | Action |
|---|---|
| `__aulaDebugger.table()` | Print the log as a table |
| `__aulaDebugger.export()` | Save the log as a JSON file |
| `__aulaDebugger.clear()` | Clear the log |
| `__aulaDebugger.restore()` | Stop capturing |

## License

[MIT](LICENSE)
