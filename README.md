# Start / Stop

A PLC lab project for start/stop motor control: a Delta ISPSoft program with an operator screen built in Delta DOPSoft. The screen shows a green pushbutton, a red pushbutton and a motor.

![HMI screen](images/hmi-screen-full.jpg)

The HMI screen as it appears in Delta DOPSoft.

![Screen stored in the .dpa file](images/hmi-screen.png)

The second image is the screen bitmap as stored inside `hmi/start-stop.dpa`, 164 x 98 pixels, so it is shown at that small size. It is a PNG copy of the stored bitmap, not a redrawn version.

## Ladder

![Ladder program](images/ladder.jpg)

Screenshot of the program in Delta ISPSoft (program `Prog0`). Three networks are visible:

- **Network 1:** input `X0` in parallel with output `Y0`, in series with `X1` normally-closed, drives `M0`. `X0` starts the rung and `Y0` holds it on; `X1` breaks it.
- **Network 2:** `M0` in series with `X2` and a normally-closed `X3` drives `Y0`.
- **Network 3:** `M0` and `X3` feed the `Y1` coil, with one element in the rung left unfilled in the screenshot, so what sits between `X3` and the coil is not readable there.

The symbol table in the screenshot is empty, so the addresses are visible but their device comments are not.

## Files

| File | What it is | What opens it |
| --- | --- | --- |
| `program/start-stop.isp` | Delta ISPSoft PLC program project file. The ladder program, the device configuration and the program settings all live inside this one file. | Delta ISPSoft |
| `program/hmi.ini` | HMI project configuration for the screen: language, CPU type, driver and station settings. | Delta DOPSoft; it is a plain text `.ini` file and also readable in any text editor. |
| `hmi/start-stop.dpa` | The Delta DOPSoft HMI screen file. It is stored as a 164 x 98 pixel, 24-bit bitmap. | Delta DOPSoft; the bitmap itself also opens in any image viewer that reads BMP. |
| `images/hmi-screen-full.jpg` | Screenshot of the screen inside Delta DOPSoft. | Any image viewer. |
| `images/hmi-screen.png` | PNG copy of the screen, extracted from `hmi/start-stop.dpa`, 164 x 98 pixels. | Any image viewer. |
| `images/ladder.jpg` | Screenshot of the ladder program in Delta ISPSoft. | Any image viewer. |

## Notes

- The ladder program is inside `program/start-stop.isp` and is not reproduced as text here.
- No license is included in this repository.
