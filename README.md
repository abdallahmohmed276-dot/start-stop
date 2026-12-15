# Start / Stop

A PLC lab project for start/stop motor control: a Delta ISPSoft program with an operator screen built in Delta DOPSoft. The screen shows a green pushbutton, a red pushbutton and a motor.

![HMI screen](images/hmi-screen-full.jpg)

The HMI screen as it appears in Delta DOPSoft.

![Screen stored in the .dpa file](images/hmi-screen.png)

The second image is the screen bitmap as stored inside `hmi/start-stop.dpa`, 164 x 98 pixels, so it is shown at that small size. It is a PNG copy of the stored bitmap, not a redrawn version.

## Ladder

![Ladder program](images/ladder.jpg)

Screenshot of the program in Delta ISPSoft (title bar `START_STOP - Delta ISPSoft`), with the Delta DOP-107BV emulator running beside it showing the green and red pushbuttons and the motor. One network is visible:

- `START` (`M0`) is in parallel with a `MOTOR` (`Y0`) contact - the seal-in - and in series with `STOP` (`M1`), driving the `MOTOR` (`Y0`) coil.

The addresses and device names are as shown in the screenshot; the symbol table in it is empty.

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
