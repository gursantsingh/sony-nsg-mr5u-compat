# sony-nsg-mr5u-compat
This is a project where I will attempt to reverse-engineer the SONY NSG-MR5U media remote and reprogram its firmware to be compatible with modern operating systems such as Windows, Android, webOS, and common Linux distros.

## Goals
- Document hardware and internal components
- Capture Bluetooth HID behaviour
- Identify firmware architecture
- Modify or emulate HID mappings for improved compatibility

## Device
Sony NSG-MR5U Bluetooth remote. It features a trackpad, several standard remote and media buttons, and a full standard keyboard.

## Planned Work
- HID Keycode identification using EventGhost
- Hardware Teardown
- Test pad discovery
- Firmware extraction
- HID packet analysis
- Firmware modification or external remapping

## Tools
### Hardware
- Multimeter
- Screwdrivers
- Logic analyzer
- Debugger
### Software
- Ghidra
- EventGhost
- Bluetooth packet sniffers
- HID Debug tools

## Logs
Located in `/logs`

## MIT License
