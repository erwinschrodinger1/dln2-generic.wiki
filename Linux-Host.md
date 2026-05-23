This page documents practical host-side setup when using a DLN2-compatible USB device with the Linux `dln2` drivers.

The Linux kernel driver sources are:

- [`drivers/mfd/dln2.c`](https://elixir.bootlin.com/linux/latest/source/drivers/mfd/dln2.c)
- [`drivers/gpio/gpio-dln2.c`](https://elixir.bootlin.com/linux/latest/source/drivers/gpio/gpio-dln2.c)
- [`drivers/i2c/busses/i2c-dln2.c`](https://elixir.bootlin.com/linux/latest/source/drivers/i2c/busses/i2c-dln2.c)
- [`drivers/iio/adc/dln2-adc.c`](https://elixir.bootlin.com/linux/latest/source/drivers/iio/adc/dln2-adc.c)
- [`drivers/spi/spi-dln2.c`](https://elixir.bootlin.com/linux/latest/source/drivers/spi/spi-dln2.c)

## Device Binding (VID/PID)

Many DLN2-compatible firmwares use the Openmoko USB VID/PID `1d50:6170`.

If your kernel does not automatically bind the `dln2` driver to your device, you can add the ID using udev.

Create `/etc/udev/rules.d/40-usb-dln2.rules`:

```udev
ACTION=="add", SUBSYSTEM=="usb", \
        ATTR{idVendor}=="1d50", ATTR{idProduct}=="6170", \
        RUN+="/sbin/modprobe -b dln2"

ACTION=="add", SUBSYSTEM=="drivers", ENV{DEVPATH}=="/bus/usb/drivers/dln2", \
        ATTR{new_id}="1d50 6170 ff"
```

Note: `ff` is the vendor-class interface.

Verify:

```bash
cat /sys/bus/usb/drivers/dln2/new_id
```

## Raspberry Pi OS Notes

Some Raspberry Pi kernels ship without DLN2 modules enabled. Check:

```bash
sudo modprobe configs
zgrep DLN2 /proc/config.gz
```

You should see module configs like:

```text
CONFIG_I2C_DLN2=m
CONFIG_SPI_DLN2=m
CONFIG_GPIO_DLN2=m
CONFIG_MFD_DLN2=m
CONFIG_DLN2_ADC=m
```

If not, you need a kernel build/config that enables them.

## Kernel Fixes (Historical)

Depending on the kernel version and your use-case, you may encounter issues that were fixed in later stable releases.

Examples of past fixes:

- GPIO: interrupts when replugging
- MFD: ADC cell initialization
- IIO: lockdep warning fix

If you see odd behavior, test on a newer kernel first.

## Communicating With Instruments

### Serial (CDC-ACM)

If your DLN2 firmware exposes CDC UARTs (virtual serial ports), Linux will typically create `/dev/ttyACM*` devices.

Common tools:

- `screen /dev/ttyACM0 115200`
- `picocom -b 115200 /dev/ttyACM0`
- `pyserial` for scripting

### ModemManager Conflicts

`ModemManager` may probe newly attached `/dev/ttyACM*` devices and can interfere by opening/configuring ports.

Mitigations:

1. Remove ModemManager (if you don't need it).
2. Or add udev rules to tag the ports so ModemManager ignores them.

If you want this repo to ship a ready-to-use udev snippet for ModemManager, open an issue with:

- your VID/PID
- the interface descriptors (or `lsusb -v` output)
- which `/dev/tty*` nodes appear

### GPIO / I2C / ADC / SPI User Space

- GPIO: `gpiod` tools (`gpiodetect`, `gpioget`, `gpioset`, `gpiomon`)
- ADC: IIO sysfs (`/sys/bus/iio/devices/`) or `iio_readdev`
- I2C: standard `i2c-tools` where applicable
- SPI: typically via `/dev/spidev*` if enabled and exported

Example GPIO tooling:

```bash
sudo apt install gpiod
gpiodetect
gpioset dln2 25=1
gpioget dln2 12
gpiomon dln2 12
```

## Notes On I2C Repeated-Start

Some deployments rely on I2C repeated-start transactions. Historically, the Linux `i2c-dln2` driver behavior may differ from what some instruments expect.

If you need repeated-start support end-to-end:

- Confirm what the Linux driver does for multi-message transfers.
- Confirm what your firmware implements.

Alternative projects may exist for specific MCUs/boards that explicitly implement repeated-start behavior.