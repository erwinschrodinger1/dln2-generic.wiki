The DLN2 protocol handling in `src/app/` is designed to be reused across MCUs. Porting to a new target is mostly about wiring three layers:

1. USB device transport (TinyUSB or equivalent)
2. Platform HAL drivers (GPIO/I2C/ADC/SPI)
3. Board configuration (pin mapping, counts, capabilities)

## 1. USB Device Transport

The host expects a vendor-specific interface with a pair of BULK endpoints.

If you intend to use Linux `dln2` drivers out of the box, also ensure your descriptors (VID/PID, interface class, endpoints) match what the kernel driver binds to. See `Linux-Host.md` for udev-based binding and troubleshooting.

In this repo, TinyUSB is used and the glue lives in:

- `src/app/driver.c`: TinyUSB class driver that opens endpoints and forwards transfers to DLN2 core
- `src/tusb/usb_descriptors.c`: USB descriptors

To port to another USB stack, you need an equivalent of:

- “open interface + endpoints”
- callback when OUT data arrives: call `dln2_xfer_out(len)`
- callback when IN transfer completes: call `dln2_xfer_in(len)`

## 2. Implement The Driver Interfaces

Module handlers call into abstract interfaces defined in `src/drivers/*.h`.

You provide concrete function pointers for your target and set counts/pin maps as appropriate.

See:

- `src/drivers/gpio_driver.h`
- `src/drivers/i2c_master_driver.h`
- `src/drivers/adc_driver.h`
- `src/drivers/spi_master_driver.h` (currently minimal)

## 3. Wire Drivers Into DLN2

The DLN2 modules take a `struct dln2_peripherials` (note the spelling in code):

```c
struct dln2_peripherials {
  struct gpio_driver *gpio;
  struct adc_driver *adc;
  struct i2c_master_driver *i2c_master;
  struct spi_master_driver *spi_master;
};
```

Then initialize the modules you want:

```c
dln2_gpio_init(&peripherals);
dln2_i2c_master_init(&peripherals);
dln2_adc_init(&peripherals);
// dln2_spi_master_init(&peripherals); // if implemented for your target
```

The DLN2 core routes incoming commands by `handle`/module and calls the module handlers.

## Required “Abstract Methods”

If you enable a module, you must implement the corresponding driver table.

Examples:

- GPIO module needs `gpio_driver` functions for init/deinit, direction, read/write, and IRQ configuration.
- I2C master module needs `i2c_master_driver` init/deinit, read/write, and `is_enabled`.
- ADC module needs `adc_driver` init, port/channel enable, read, and optional repeating timer helpers (used for periodic/event behavior).

If a driver pointer is NULL or a function is unimplemented, the safest behavior is to return “not implemented” at the module level.

## Capabilities / Pin Availability

DLN2 exposes “pins” to the host. Your target must decide which physical pins are available and for what.

The pin allocation helpers live in `src/app/dln2-pin.c` and are used by modules to prevent conflicts.