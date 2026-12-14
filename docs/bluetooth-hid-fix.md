# Experimental Bluetooth HID compatibility fix

Some LG MediaTek Bluedroid builds transmit HID output reports sent through
`luna://com.webos.service.bluetooth2/hid/internal/sendData` with HIDP header
`0xA3` (feature) instead of `0xA2` (output). A Nintendo Switch Online SNES
controller (057e:2017) ignored LED commands until the report type was corrected.

A one-byte Thumb instruction change in `libbluetooth.default.so` was tested
on hardware: player LEDs 1 and 2 responded and Magic Remote still worked.
Other controllers and firmware builds are not yet verified.

## Safety and testing

- Opt in under Root configuration, then reboot. The startup failsafe still applies.
- Only a fully verified SHA-256 input is accepted; the instruction signature
  must occur exactly once and the resulting SHA-256 must match the tested output.
- No LG binaries are distributed or overwritten. A temporary copy is bind-mounted.
- Unknown libraries, existing mounts and inactive Bluetooth services are skipped.
- If restarting the Bluetooth service fails, the script attempts to restore the
  original mount and restart the service. Disable the toggle and reboot to undo.
- Boot integration and other Bluetooth devices still require hardware testing.
- Diagnostics: `/var/lib/webosbrew/bluetooth-hid-fix.log`.

To test copy generation without mounting or restarting anything:

```sh
sh services/bluetooth-hid-fix.sh --build /path/to/original.so /tmp/test-patched.so
```

The output must not already exist. Never overwrite the system library.
