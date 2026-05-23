## What This Project Is

`dln2-generic` is a reusable firmware codebase that implements the **DLN2 USB protocol** compatible with the Linux `dln2` kernel drivers. It is designed to be portable across microcontrollers.

At a high level:

- The **DLN2 core** receives USB BULK transfers, parses commands, and sends responses/events.
- **Module handlers** implement DLN2 modules like GPIO, I2C master, and ADC.
- Each target MCU provides a small set of **driver interfaces** using function-pointer tables that the module handlers call into.

The porting model is intentionally simple: the protocol and module logic stay the same; you only implement the platform-specific methods.

## Where To Start

1. If you are trying to build the examples: start with [Build Guide](Build-Guide).
2. If you are bringing up a new MCU: start with [Porting](Porting) and [Drivers](Drivers-(Abstract-Interfaces)).
3. If you are integrating on Linux: start with [Linux Host](Linux-Host).

## Documentation Map

### Using the repo

- [Build Guide](Build-Guide): build/flash for STM32 and ESP32.
- [Targets](Targets): what example firmwares exist in this repo.

### Porting to a new MCU

- [Porting](Porting): what you need to implement: USB transport, drivers, and wiring.
- [Drivers (Abstract Interfaces)](Drivers-(Abstract-Interfaces)): the required method tables in `src/drivers/*.h`.

### Understanding the implementation

- [Modules (DLN2 API)](Modules): which modules exist and which files implement them.
- [Protocol Notes](Protocol-Notes): pointers to core dispatch, USB descriptors, and known constraints.

### Host configuration

- [Linux Host](Linux-Host): udev binding, Raspberry Pi OS notes, CDC serial/instrument tips, and common pitfalls.

## Pages

- [Build Guide](Build-Guide)
- [Targets](Targets)
- [Porting](Porting)
- [Drivers (Abstract Interfaces)](Drivers-(Abstract-Interfaces))
- [Modules (DLN2 API)](Modules)
- [Protocol Notes](Protocol-Notes)
- [Linux Host](Linux-Host)