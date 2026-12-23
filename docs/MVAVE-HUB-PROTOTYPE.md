# M-VAVE Hub prototype

This is an experimental, read-only-safe control page layered on top of an existing RaspiMIDIHub installation.

## Open

After deploying this branch and restarting RaspiMIDIHub, open:

`http://raspberrypi.local/mvave-hub.html`

Use the Pi's IP address instead of `raspberrypi.local` if local name resolution is unavailable.

## Current scope

- Creates or reuses one RaspiMIDIHub `master_clock` plugin instance.
- Sets BPM through the existing plugin API.
- Sends MIDI Start and Stop through the Master Clock plugin.
- Lists online MIDI devices and ports.
- Shows a preliminary M-VAVE USB inventory when device names match known M-VAVE/FM-1/SMK/SMC strings.

## Important routing step

The page does not change the routing matrix. After creating the Master Clock, open the normal RaspiMIDIHub routing page and connect the Master Clock output to the MIDI input port(s) of the FM-1 devices. Confirm that both FM-1s receive clock and transport as expected.

The Master Clock plugin generates 24-PPQN clock continuously; Start and Stop control transport messages. This follows the existing plugin's behaviour.

## Firmware manager status

Firmware support is deliberately **not implemented** in this prototype. The inventory is informational only. It does not enter bootloader mode, write flash, or send firmware files. Do not treat USB VID/PID or a friendly device name as proof that a firmware image is compatible.

Before adding flashing support, document and test the exact bootloader protocol, device identity checks, image validation, interruption behaviour, and recovery path for each M-VAVE model. Start with one FM-1 on a separate test unit if possible.

## Deployment note

This branch adds one file under `src/raspimidihub/static/`; it does not replace the RaspiMIDIHub service, OS image, MIDI engine, or existing routing configuration. It has not been tested on the user's Raspberry Pi hardware yet.
