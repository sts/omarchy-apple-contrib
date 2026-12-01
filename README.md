# omarchy-apple-contrib

Additions for using Apple hardware with [Omarchy](https://omarchy.org)

## Scripts

### `omarchy-bluetooth-cable-pair`

Pairs an Apple Magic Keyboard or Magic Mouse over Bluetooth by plugging in its
USB cable, the way macOS does — no pairing mode, no Bluetooth menu.

```
omarchy-bluetooth-cable-pair
```

Run it, plug the device in, confirm. Unplug the cable and the device works over
Bluetooth. Nothing stays installed or running in the background.

**How it works:** reads the device's Bluetooth address from HID feature report
`0x34`, writes `35 01 01` + the adapter address + a fresh 16-byte link key to
report `0x35`, stores the same key (byte-reversed) in BlueZ, and restarts
`bluetooth`. The protocol comes from Marc Newlin's
[Magic Keyboard research](https://github.com/marcnewlin/hi_my_name_is_keyboard).

**Tested with:** Magic Keyboard with Touch ID and Numeric Keypad (`05ac:029f`),
Magic Mouse 2 (`05ac:0269`), on an Apple Silicon MacBook Pro.

**Install:**

```
sudo install -Dm755 scripts/omarchy-bluetooth-cable-pair /usr/local/bin/
```

**Security:**
- It only runs when you start it, and asks before writing anything.
- The only value it takes from the device is the Bluetooth address, after checking its format.
- Like macOS, it gives the key to whatever USB device claims to be the keyboard or mouse.

**Limitations:**
- BlueZ has no API for importing a key, so the script edits `/var/lib/bluetooth` and restarts `bluetooth`. Other Bluetooth devices drop for a moment.
- macOS on the same Mac shares the Bluetooth adapter, so the two systems overwrite each other's pairing.
- The Magic Trackpad is untested.
