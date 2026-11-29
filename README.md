# Doorman Pro Micro enclosure

Version 0.1.1. See [CHANGELOG.md](CHANGELOG.md).

Snap-fit case for a Pro Micro nRF52840 [OpenHouse](https://github.com/YusufOzmen01/openhouse) Doorman dongle. It fits a bare nice!nano v2 or SuperMini clone: 33.0 × 17.8 × 1.62 mm, components on top, USB-C at one end, no headers or battery. Closed size is 69.7 × 27.7 × 7.32 mm.

Solder a 31.2 mm wire to the chip antenna and lay it in the rear channel. The [Doorman dongle notes](https://github.com/YusufOzmen01/openhouse/blob/master/docs/doorman.md) describe that wire.

## Files

- [stl/doorman-promicro-tray.stl](stl/doorman-promicro-tray.stl): bottom shell. Board pocket, USB opening, wire channel.
- [stl/doorman-promicro-lid.stl](stl/doorman-promicro-lid.stl): top shell.
- [step/](step/): both parts, and the assembly.
- [3mf/print-layout.3mf](3mf/print-layout.3mf): both parts in print orientation. Geometry only, no slicer settings.
- [3mf/snap-fit-coupon.3mf](3mf/snap-fit-coupon.3mf): one housing latch.
- [3mf/mast-fit-coupon.3mf](3mf/mast-fit-coupon.3mf): mast hooks and the wire channel.

STL orientation matches the 3MF: tray floor down, lid outer face down.

## Print

Printed in PLA. The snap works. PETG has not been tried.

Target settings are a 0.2 mm nozzle, 0.10 mm layers, 4 walls, 5 top and bottom layers, 20% gyroid, no supports. For a material other than PLA, print both coupons first. In the preview, check the tab roots, the 45° ramps, and the overhang under the front board stop.

## Assembly

1. Put the board in component-side up, USB toward the open end.
2. Lay the wire straight in the channel and out the mast.
3. Align the keys and press the lid on over each latch pair. The seam should meet at the housing and at the mast.

To open, support the case at a latch. Twist a thin plastic spudger in the seam nick, then work around the seam. Repeat at the mast nick with the mast supported. Keep the tool off the antenna tip and the USB plug.

## Fit

Pocket is 33.3 × 18.1 mm. Keys and hook ends have 0.10 mm clearance per side. Wire guides are 2.2 mm apart, for a wire about 1.0 mm in diameter. The PLA snap holds. For another material, print the coupons first.

## License

MIT. See [LICENSE](LICENSE).
