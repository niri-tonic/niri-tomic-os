# ProArt PX13 DialPad

The image exposes the ASCF1A03 `2808:0357` touchpad as
`/dev/input/px13-dialpad`. Logind grants device access to the active seat user.
Only the two on-demand `px13-dialpad-led@{on,off}.service` instances are
authorized for that user; they resolve the I²C adapter from sysfs and write the
fixed indicator commands. No input group membership or user access to I²C is required.

After booting the updated image and applying `tdesaules/chez-moi`, check:

```sh
getfacl /dev/input/px13-dialpad
systemctl --user status niri-dialpad-reorder.service
journalctl --user -u niri-dialpad-reorder.service -b
```

In Niri, hold the top-right marker and rotate the ring. The session service
temporarily grabs only the touchpad and reorders the originally selected tiled
window in the overview. Release the marker to keep its position. Rotation
sensitivity and cooldown live in the chezmoi program.
