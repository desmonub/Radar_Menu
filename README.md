<p align="center"><picture>
  <source media="(max-width: 600px)" srcset="docs/header-phone.svg">
  <img src="docs/header.svg" width="960" alt="Radar Menu. A radar screen with a sweeping line, objects marked in the distance, and the angle and distance printed below.">
</picture></p>

I'm not working on this anymore. The code is here as I left it.

# Radar_Menu

The screen for [Radar](https://github.com/desmonub/Radar). This Processing sketch reads `angle,distance.` from the Arduino over serial and draws a sweeping radar, marking objects closer than 40 cm. The four arcs stand for 10, 20, 30 and 40 cm, and the current angle and distance are printed under them.

## Setup

1. Upload [Radar.ino](https://github.com/desmonub/Radar) to the Arduino. The wiring is in that repo.
2. Install [Processing](https://processing.org/download) and open [radar_menu.pde](radar_menu.pde). Processing may ask to move it into a folder called `radar_menu`.
3. Change `"COM5"` in `setup()` to the port your Arduino is on. Baud rate is 9600.
4. The window is 1200 x 700. Change `size()` if you need another.

## Licence

GPL-3.0, see [LICENSE](LICENSE).
