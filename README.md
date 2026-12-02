# omarchy-apple-contrib

Additions for using Apple hardware with [Omarchy](https://omarchy.org)

## Scripts

### `omarchy-bluetooth-cable-pair`

Pairs an Apple Magic Keyboard or Magic Mouse over Bluetooth by plugging in its
USB cable, the way macOS does — no pairing mode, no Bluetooth menu.

```
omarchy-bluetooth-cable-pair
```

Run it, plug the device in, confirm. Keep the cable in as long as you like: when
you unplug it, it connects right away so BlueZ learns its services. After that
the device reconnects on its own. Pair the next device by running it again.

**How it works:** reads the device's Bluetooth address from HID feature report
`0x34`, writes `35 01 01` + the adapter address + a fresh 16-byte link key to
report `0x35`, stores the same key (byte-reversed) in BlueZ, restarts
`bluetooth`, and starts a transient systemd user unit bound to the USB device.
The unit runs nothing while it waits; when the device disappears, systemd stops
it, its stop command connects the device once (it refuses Bluetooth while the
cable is in), and the unit is removed. So that systemd tracks the device, a
one-line udev rule tags it and is deleted again right away; udev keeps the tag
until the device is unplugged. The protocol comes from Marc Newlin's
[Magic Keyboard research](https://github.com/marcnewlin/hi_my_name_is_keyboard).

**Tested with:** Magic Keyboard with Touch ID and Numeric Keypad (`05ac:029f`),
Magic Keyboard with Numeric Keypad (`05ac:026c`),
Magic Mouse 2 (`05ac:0269`), on an Apple Silicon MacBook Pro.

**Install:**

```
sudo install -Dm755 scripts/omarchy-bluetooth-cable-pair /usr/local/bin/
```

**Security:**
- It only runs when you start it, and asks before writing anything. The unit it
  leaves while the cable is in runs no process, belongs to you, not root, and is
  gone after the unplug, at logout or at reboot.
- The only value it stores from the device is the Bluetooth address, after
  checking its format. The device's name is shown with control characters
  removed, and never written anywhere.
- Like macOS, it gives the key to whatever USB device claims to be the keyboard or mouse.

**Limitations:**
- BlueZ has no API for importing a key, so the script edits `/var/lib/bluetooth` and restarts `bluetooth`. Other Bluetooth devices drop for a moment.
- macOS on the same Mac shares the Bluetooth adapter, so the two systems overwrite each other's pairing.
- After a logout or reboot with the cable still in, a device that never connected
  over Bluetooth needs one `bluetoothctl connect <address>` after the unplug.
- The Magic Trackpad is untested.
