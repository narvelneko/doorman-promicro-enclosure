# Doorman Pro Micro enclosure

Version 0.2.0. See [CHANGELOG.md](CHANGELOG.md).

Snap-fit case for a Pro Micro nRF52840 [OpenHouse](https://github.com/YusufOzmen01/openhouse) Doorman dongle. It fits a bare nice!nano v2 or SuperMini clone: 33.0 × 17.8 × 1.62 mm, components on top, USB-C at one end, no headers or battery.

The shell is 69.7 mm long and 23.7 mm wide. The tray is 5.12 mm tall and the lid is 4.0 mm tall.

Solder a 31.2 mm wire to the chip antenna and lay it in the rear channel. The [Doorman dongle notes](https://github.com/YusufOzmen01/openhouse/blob/master/docs/doorman.md) describe that wire.

## Files

- [stl/doorman-23p7-perimeter-tray.stl](stl/doorman-23p7-perimeter-tray.stl): bottom shell. Board pocket and wire channel.
- [stl/doorman-23p7-perimeter-lid.stl](stl/doorman-23p7-perimeter-lid.stl): top shell.
- [3mf/doorman-23p7-perimeter.3mf](3mf/doorman-23p7-perimeter.3mf): both parts. Geometry only, millimeters, no slicer settings.

The STLs are already bed-down, spaced apart on the plate. The 3MF is that same pair.

## Print

Printed in PLA. The snap works. PETG has not been tried.

Target settings are a 0.2 mm nozzle, 0.10 mm layers, 4 walls, 5 top and bottom layers, 20% gyroid, no supports.

## Assembly

1. Put the board in component-side up, USB toward the open end.
2. Lay the wire straight in the channel and out the back.
3. Press the lid on.

To open it, work a thin plastic spudger around the seam. Keep the tool off the antenna wire and the USB plug.

## License

MIT. See [LICENSE](LICENSE).
