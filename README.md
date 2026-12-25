# Radar_Menu

The screen for [Radar](https://github.com/desmonub/Radar). This Processing sketch reads `angle,distance.` from the Arduino over serial and draws a sweeping radar, marking objects closer than 40 cm.

## Setup

1. Upload [Radar.ino](https://github.com/desmonub/Radar) to the Arduino.
2. Install [Processing](https://processing.org/download) and open [radar_menu.pde](radar_menu.pde). Processing may ask to move it into a folder called `radar_menu`.
3. Change `"COM5"` in `setup()` to the port your Arduino is on. Baud rate is 9600.
4. The window is 1200 x 700. Change `size()` if you need another.

## Licence

GPL-3.0, see [LICENSE](LICENSE).
