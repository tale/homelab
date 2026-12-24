# UPS appliance

A Raspberry Pi 4 runs NUT and a metrics exporter. The UPS connects over USB, and
the Pi connects to the cluster over Ethernet. The image is built with
[rpi-image-gen](https://github.com/raspberrypi/rpi-image-gen).

SSH, network, and UPS settings are in [config.yaml](config.yaml). After changing
them, rebuild the image and flash the SD card.

## Build

Use the [GitHub workflow](../.github/workflows/rpi-image.yaml):

```sh
gh workflow run 'RPi Image'
gh run watch
gh run download -n nut-img
```

On a Linux host with Docker or Podman, `mise run rpi:image` also works. Don't run
it on macOS: the privileged build can crash the machine.

## Flash

On macOS, run these from the directory containing `nut.img.zst`. Check the disk
number carefully because `dd` overwrites the entire card.

```sh
unzstd nut.img.zst
diskutil list
printf 'SD card disk number: '
read -r disk_number
diskutil unmountDisk "/dev/disk$disk_number"
sudo dd if=nut.img of="/dev/rdisk$disk_number" bs=4m
diskutil eject "/dev/disk$disk_number"
```

## Check

The Pi has no default route. Reach it through the cluster subnet or the management
route set in `config.yaml`:

```sh
ssh core@172.31.42.5
upsc cyberpower
curl -s localhost:9199/ups_metrics | head
```

If NUT can't find the UPS, check `journalctl -u nut-server` and make sure
`nut.vendorid` matches the vendor ID shown by `lsusb`.
