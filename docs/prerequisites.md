# Prerequisites

Toolchains the projects in this repo were built with. Versions matter less
than the caveats; read those before setting up.

## Muse gadget firmware (ESP32-S3)

- ESP-IDF, set up for the ESP32-S3 target. The gadget feature sources in
  `muse-gadget/features/` are deltas against the upstream Muse Gadget SDK
  (a separate checkout, not shipped in this repo), so you need the SDK
  first and the ESP-IDF release it pins.
- A USB-C cable and a serial driver for the board. Flashing and console
  work run over the board's USB serial port.

## Circuit Breaker handheld port

- Godot 4, for the port itself.
- Android SDK, for the Android export used by handheld targets such as
  the Anbernic line.
- A JDK (17 or 21 both worked here) for the export toolchain.

## Known caveat: Java networking in the Muse VM

In Fabio's Muse VM, Java networking is broken: the egress proxy's
authentication response crashes Java's HTTP tunneling, so Gradle and
sdkmanager cannot download anything from inside the VM. This is an
environment limit, not a project defect. The workaround used for every
build here:

- Fetch SDK and Gradle inputs with curl instead (the dl.google.com zips
  lay out fine by hand).
- For Godot Android exports, use the prebuilt export template
  (`use_gradle_build=false`), which needs no Gradle and no network.
