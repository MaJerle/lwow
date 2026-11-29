# LwOW — Lightweight 1-Wire library for embedded systems

[![Build & Test](https://github.com/MaJerle/lwow/actions/workflows/build-and-test.yml/badge.svg?branch=develop)](https://github.com/MaJerle/lwow/actions/workflows/build-and-test.yml)
[![Release](https://img.shields.io/github/v/release/MaJerle/lwow)](https://github.com/MaJerle/lwow/releases)
[![PlatformIO Registry](https://badges.registry.platformio.org/packages/majerle/library/LwOW.svg)](https://registry.platformio.org/libraries/majerle/LwOW)
[![License: MIT](https://img.shields.io/github/license/MaJerle/lwow)](LICENSE)
[![Documentation](https://img.shields.io/badge/docs-docs.majerle.eu-blue)](https://docs.majerle.eu/projects/lwow/)

LwOW is a lightweight, platform independent 1-Wire (Onewire) master library for embedded systems, written in C11.
Instead of bit-banging GPIOs with precise delays, it generates 1-Wire timing with a standard UART peripheral,
so the protocol keeps working with interrupts, DMA and an RTOS running. A GPIO driver is available for systems without a free UART.
It ships with a native driver for the DS18B20 and DS18S20 temperature sensors.

The UART approach is described in the [Maxim (Analog Devices) application note 214](https://www.maximintegrated.com/en/app-notes/index.mvp/id/214).

**[📖 Documentation](https://docs.majerle.eu/projects/lwow/)** · **[Changelog](CHANGELOG.md)** · **[Releases](https://github.com/MaJerle/lwow/releases)**

## Features

- Written in C (C11), compatible with `stdint.h` data types
- Platform independent, uses custom low-level layer for device drivers
- 1-Wire protocol fits UART specifications at `9600` and `115200` baud
- Allows standard one-wire single-gpio manual control (when UART peripherals are not available on the system)
- Hardware is responsible for timing characteristics
  - Allows DMA to offload CPU
- Native driver for DS18x20 family of temperature sensors (DS18B20 and DS18S20)
  - Configurable sensor resolution from `9` to `12` bits, with conversion-time helper
  - Alarm temperature set/get and dedicated alarm search command
- API for device scan, reading and writing single bits
  - Bulk device search into an array or through a search callback function
- Public CRC-8 helper function for custom protocol needs
- Compatible with an operating system, since hardware handles the timing
  - Separate thread-safe API is available
  - Ships with CMSIS-OS, pthread, ThreadX and Win32 system ports
- User friendly MIT license

## Quick start

```c
#include <stdio.h>
#include "lwow/lwow.h"
#include "lwow/devices/lwow_device_ds18x20.h"

/* Low-level UART driver, see lwow/src/system for reference implementations */
extern const lwow_ll_drv_t lwow_ll_drv_stm32;

static lwow_t ow;
static lwow_rom_t rom_ids[8];

int
main(void) {
    size_t rom_found = 0;
    float temp;

    lwow_init(&ow, &lwow_ll_drv_stm32, NULL);

    /* Scan the bus for devices */
    if (lwow_search_devices(&ow, rom_ids, LWOW_ARRAYSIZE(rom_ids), &rom_found) == lwowOK) {
        printf("Found %u devices\r\n", (unsigned)rom_found);
    }

    while (1) {
        lwow_ds18x20_start(&ow, NULL); /* Start conversion on all sensors */
        delay_ms(1000);                /* Wait for conversion to finish */

        for (size_t i = 0; i < rom_found; ++i) {
            if (lwow_ds18x20_is_b(&ow, &rom_ids[i]) && lwow_ds18x20_read(&ow, &rom_ids[i], &temp)) {
                printf("Sensor %u: %d.%02d degrees\r\n", (unsigned)i, (int)temp, (int)((temp - (int)temp) * 100));
            }
        }
    }
}
```

### Low-level driver

The library talks to the hardware through a `lwow_ll_drv_t` structure with four functions: `init`, `deinit`, `set_baudrate` and `tx_rx`.
Reference drivers for STM32 (LL and HAL), a single-GPIO driver and Win32 are in [lwow/src/system](lwow/src/system),
and complete STM32 projects are in [examples/stm32](examples/stm32).

## Configuration

Settings are configured in the `lwow_opts.h` file.
Copy [lwow/src/include/lwow/lwow_opts_template.h](lwow/src/include/lwow/lwow_opts_template.h) to your project, rename it to `lwow_opts.h`,
and override the defaults listed in [lwow_opt.h](lwow/src/include/lwow/lwow_opt.h).
See _Getting started_ in the [documentation](https://docs.majerle.eu/projects/lwow/) for details.

When OS support is enabled, the library needs a few system functions for mutex handling.
Ready-made implementations for CMSIS-OS, pthreads, ThreadX and Win32 are in [lwow/src/system](lwow/src/system).

## Add to your project

### CMake

```cmake
set(LWOW_OPTS_FILE ${CMAKE_CURRENT_LIST_DIR}/lwow_opts.h) # Optional, default options are used otherwise
set(LWOW_SYS_PORT "cmsis_os")                             # Optional, one of: cmsis_os, pthread, threadx, win32
add_subdirectory(path/to/lwow/lwow)
target_link_libraries(${PROJECT_NAME} PRIVATE lwow lwow_devices)
```

`lwow_devices` adds the DS18x20 sensor driver and can be left out if not needed.
Optional compiler options and definitions can be set with `LWOW_COMPILE_OPTIONS` and `LWOW_COMPILE_DEFINITIONS`, see [lwow/library.cmake](lwow/library.cmake).

### Any other build system

1. Copy the `lwow` folder to your project
2. Add `lwow/src/include` to the include path
3. Add the source files from `lwow/src/lwow/` and, optionally, `lwow/src/devices/` to the build
4. Add a low-level driver (and a system port when OS support is enabled) from `lwow/src/system/`, or write your own
5. Create `lwow_opts.h` in a folder on the include path (see [Configuration](#configuration))

### PlatformIO

LwOW is available in the [PlatformIO Registry](https://registry.platformio.org/libraries/majerle/LwOW). Add it to your `platformio.ini`:

```ini
lib_deps =
    majerle/LwOW
```

## Contribute

Fresh contributions are always welcome. Simple instructions to proceed:

1. Fork Github repository
2. Follow [C style & coding rules](https://github.com/MaJerle/c-code-style) and use `clang-format` to format the code
3. Create a pull request to `develop` branch with new features or bug fixes

Alternatively you may:

1. Report a bug
2. Ask for a feature request

## License

LwOW is released under the [MIT license](LICENSE).
