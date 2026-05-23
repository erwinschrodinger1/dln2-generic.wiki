# Protocol Notes

This project implements the DLN2 USB protocol as used by the Linux `dln2` driver.

Reference documentation (vendor manual): `docs/dln-api-manual.pdf`.

## Implementation Pointers

- Core command dispatch and response queueing lives in `src/app/dln2.c`.
- USB descriptors live in `src/tusb/usb_descriptors.c`.
- Module handlers live in `src/app/` (GPIO/I2C/ADC/etc.).

The module entry points are declared in `src/app/dln2.h` (for example `dln2_handle_gpio`, `dln2_handle_i2c`, `dln2_handle_adc`).

## Known Limitations

- Not all DLN2 modules are implemented in all targets.
- Endpoint sizes and buffering are constrained by the target USB stack.
- Some modules depend on optional platform features (for example periodic ADC sampling depends on a timer API).