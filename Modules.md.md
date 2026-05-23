# Modules (DLN2 API)

DLN2 groups functionality into modules. The host selects a module by sending commands with a specific `handle`.

The canonical reference for command IDs and payload structures is the vendor PDF:

- `docs/dln-api-manual.pdf`

This page documents where each module is implemented in this repo and what you need to implement to support it on a new MCU.

## Core / Generic

Core transport, slot queues, command dispatch:

- `src/app/dln2.c`

Implements basic generic commands (for example version / serial). See `dln-api-manual.pdf` for IDs.

## Pin Manager

Pin allocation and conflict management:

- `src/app/dln2-pin.c`
- `src/app/dln2-pin.h` (if present)

Modules use these helpers to claim/release pins and to reject conflicting configurations.

## GPIO

Implementation:

- `src/app/dln2-gpio.c`
- `src/app/dln2-gpio.h`

Driver dependency:

- `struct gpio_driver` (`src/drivers/gpio_driver.h`)

Supports:

- pin enable/disable
- direction and read/write
- event configuration (edge/level/periodic), subject to target support

## I2C Master

Implementation:

- `src/app/dln2-i2c-master.c`

Driver dependency:

- `struct i2c_master_driver` (`src/drivers/i2c_master_driver.h`)

Supports:

- enable/disable per port
- set/get frequency (depends on driver capabilities)
- read/write transactions with optional internal memory address phase

## ADC

Implementation:

- `src/app/dln2-adc.c`

Driver dependency:

- `struct adc_driver` (`src/drivers/adc_driver.h`)

Supports:

- enable/disable per port/channel
- get values
- event/periodic sampling if the target provides timer support

## SPI Master (WIP)

Implementation present but may be incomplete:

- `src/app/dln2-spi-master.c`

Driver dependency:

- `struct spi_master_driver` (`src/drivers/spi_master_driver.h`)

If you need SPI master support on a new target, expect to extend the driver interface to cover mode/frequency/frame size and transfer operations.