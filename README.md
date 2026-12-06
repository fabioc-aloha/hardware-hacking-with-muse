# Hardware Hacking with Muse

![Banner](assets/banner-hardware-hacking-with-muse.svg)

A working set of hardware projects, firmware mods, and agent skills built
with Muse, Meta's personal AI assistant. Everything here came out of real
work on real devices on one bench: checking a build before flashing it,
reading an SDK board file before claiming what a board can do, and writing
down what the device actually did.

## What is in the set

### Skills

Agent skills for hardware work. Each one is a plain SKILL.md playbook.

- [gadget-firmware-preflight](skills/gadget-firmware-preflight/): verify a
  Muse gadget firmware build on disk before handing it over for flashing.
- [gadget-capability-check](skills/gadget-capability-check/): check the
  gadget SDK board files and the device skill catalog on disk before
  stating what a board or device can or cannot do.

### Muse gadget (ESP32-S3)

Custom firmware work for a Waveshare ESP32-S3-Touch-AMOLED-1.75C running
the Muse Gadget SDK.

- [features](muse-gadget/features/): five feature mods with sources and
  patches (apps memory reserve, avatar clips built in, pocket watch face,
  settings reset, speaker capability).
- [docs](muse-gadget/docs/): build reports and design notes from those
  builds.
- [flasher](muse-gadget/flasher/): the web flasher page and its
  manifests.
- [wasm-apps](muse-gadget/wasm-apps/): small WebAssembly gadget apps in C
  (hello, gyre, genius) with the shared `gadget.h`.

The gadget SDK itself is upstream Meta work and is not shipped here. The
feature sources are deltas against it.

### Handhelds

- [circuit-breaker-port](handhelds/circuit-breaker-port/): brief and
  device research for the Godot 4 port of the Circuit Breaker game to
  handhelds, Anbernic RG Rotate first. The game source lives in its own
  private repo and is not part of this set.
- [research](handhelds/research/): surveys of hackable badge devices and
  hackable devices without a fixed form factor.

### Docs

- [prerequisites](docs/prerequisites.md): toolchains used by the projects
  here, and the environment caveats that came with them.

## Safety

Flashing firmware can brick a device. The builds and patches here are
written for the exact boards named in each section, and a build that works
on one board revision can fail on another. Back up stock firmware before
flashing anything, check the board file for your hardware first, and treat
every flash as your own risk.
