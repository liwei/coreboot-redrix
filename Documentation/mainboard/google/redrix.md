# Google Redrix (HP Elite Dragonfly Chromebook)

This branch carries fixes for running Linux on redrix with MrChromebox
UEFI firmware.

## Fixes on this branch

### Keyboard backlight: revert "Hack KBLT for coolstar's Windows driver"

Reverts b31a98fe4a955a81af508cc01a72c60603923b81.

The hack enabled a method-less `KBLT` device under `CREC` (for
coolstar's Windows driver) and disabled `\_SB.KBLT`, which holds the
real `KBQC`/`KBCM` methods backed by the EC `KBLV` ACPI field. Linux's
`cros_kbd_led_backlight` binds the method-less device, so brightness
writes are accepted but never reach the EC: the on-screen OSD moves
while the light stays fixed. The revert restores the single working
`\_SB.KBLT` device.

### Side volume buttons: revert "drop SYNC IRQ for CREC device"

Reverts 0789d0ac5e1a0592c9547d29bcb18f75603f8613.

Dropping the `EC_SYNC_IRQ` Interrupt from `CREC._CRS` leaves the kernel
without an MKBP event interrupt. EC button events queue until the EC
logs "MKBP common FIFO depth 16 reached" and the side volume buttons
are dead. The revert restores the Interrupt (brya: GPP_F17, IRQ 0x67,
ExclusiveAndWake) in `CREC._CRS`.

### EC keyboard-backlight registration gotcha (not a coreboot issue)

The EC registers its kblight driver only at `CHIPSET_STARTUP` (the
S5->S0 transition). After an EC sysjump (e.g. `ectool reboot_ec ro`),
the newly running image never sees that transition, so brightness
writes only update a cached percent: `EC_CMD_PWM_GET_KEYBOARD_BACKLIGHT`
reports `enabled=0xff` and the PWM duty stays frozen. Warm reboots do
not recover this; a full power-off/power-on cycle does.

## Building and flashing

- Build the redrix UEFI image with the standard MrChromebox flow on
  this tree.
- Write the device VPD (from the offline factory backup) into the ROM
  before flashing:

      cbfstool coreboot.rom write -r RO_VPD -f ro_vpd.bin

- Flash from Linux with MrChromebox `firmware-util.sh` ("Flash Custom
  Firmware"). Its bundled flashrom accesses `/dev/mem` and needs
  `iomem=relaxed` on the kernel command line.

## Factory firmware backup

The stock firmware backup of this unit is kept offline, not in this
repository: the full 32 MiB AP flash dump (Google_Redrix.14505.914.0),
the RO/RW VPD regions, and the HWID.

- `stock-redrix.rom` sha256:
  `6c9cc34a7ce64a0c71074e098732ea9ba27fb9d8147ff31c3045fa935bc83ec8`

Restore to stock (boots ChromeOS/depthcharge only, no UEFI):

    flashrom -p internal -w stock-redrix.rom
