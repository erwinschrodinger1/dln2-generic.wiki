# Drivers (Abstract Interfaces)

DLN2 module handlers are platform-agnostic. They call a small set of “driver” interfaces that you must implement per MCU/HAL.

These are C structs full of function pointers (an abstract method table).

## GPIO: `struct gpio_driver`

File: `src/drivers/gpio_driver.h`

Key fields:

- `gpio_count`: number of GPIOs exposed to DLN2
- `pins`: optional mapping table from DLN2 pin index to physical GPIO number

Key methods:

- `init(gpio)`: prepare GPIO for use
- `deinit(gpio)`: disable GPIO
- `pull_down(gpio)`: configure pulldown if supported
- `get(gpio) -> bool`: read input level
- `put(gpio, value)`: set output level
- `set_dir(gpio, out)`: set direction
- `get_dir(gpio)`: return direction
- IRQ support:
  - `set_irq_enabled(gpio, event_mask, enabled)`
  - `intr_enable(gpio)`
  - `set_irq_callback(cb)` / `uninstall_irq_callback()`

Notes:

- Event masks are target-dependent; module code translates DLN2 event config into these masks.
- If your platform doesn’t support some features, stub safely or report not supported from the module.

## I2C Master: `struct i2c_master_driver`

File: `src/drivers/i2c_master_driver.h`

Key fields:

- `master_count`
- `master_config`: per-port config (pins, frequency defaults)

Key methods:

- `init(port_num, sda, scl) -> int32_t`
- `deinit(port_num) -> int32_t`
- `read(port_num, slave_addr, mem_addr_len, mem_addr, len, data, timeout_ms) -> int32_t`
- `write(port_num, slave_addr, mem_addr_len, mem_addr, len, data, timeout_ms) -> int32_t`
- `is_enabled(port_num) -> bool`

Notes:

- The DLN2 API supports optional internal “memory address” phases; this is represented by `mem_addr_len` and `mem_addr`.
- Return values should be negative on error. The module maps failures to DLN2 result codes.

## ADC: `struct adc_driver`

File: `src/drivers/adc_driver.h`

Key fields:

- `port_count`
- `ports[]`: each `adc_port` lists available channels

Key methods:

- `init() -> int`
- `deinit()`
- `port_enable(port) -> int`
- `port_disable(port)`
- `channel_enable(port, gpio) -> int`
- `read(port, channel) -> int`

Timing helpers (optional, used for periodic/event sampling on some targets):

- `add_repeating_timer_us(delay_us, cb, user_data, out) -> bool`
- `cancel_repeating_timer(timer) -> bool`

## SPI Master: `struct spi_master_driver`

File: `src/drivers/spi_master_driver.h`

This is currently minimal in this repo (only `init()` exists). Expect to extend it if SPI master support is enabled.