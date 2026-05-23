# Build Guide

## Branch Notes

- STM32 example firmware builds on `main`.
- ESP32 example firmware currently works on `oldtinyusb`.

## STM32

```bash
cd examples/stm-fw-dln2
./build.sh
```

Flash:

```bash
./build.sh flash_openocd
# or
./build.sh flash_st
```

## ESP32

```bash
git checkout oldtinyusb
cd examples/esp-fw-dln2
idf.py build
idf.py flash monitor
```