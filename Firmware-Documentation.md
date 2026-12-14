## What We Changed

- **Board Configuration**
    - Added OSHE Reader as a supported device within the FreeInk SDK.
    - Created a dedicated `OSHE_READER` board profile.
    - Added device-specific hardware capabilities.

- **Button Configuration**
    - Implemented five active-low GPIO buttons.
    - Removed the previous multifunction center-button implementation.
    - Returned to CrossPoint's standard input-handling system.
    - Updated button assignments:

| Physical Button | GPIO | Function |
|---|---|---|
| Top Left | 6 | Confirm / Select |
| Bottom Left | 7 | Back |
| Top Right | 5 | Up / Previous Page |
| Bottom Right | 4 | Down / Next Page |
| Center | 8 | Home / Power |

- **Display Configuration**
    - Configured the SSD1677 display controller.
    - Configured the 800 x 480 display resolution.
    - Increased display SPI speed from 4 MHz to 20 MHz.
    - Updated display GPIO assignments.

- **SD Card Communication**
    - Configured the SD card to share the display's SPI bus.
    - Maintained a separate chip-select pin.
    - Used a 10 MHz communication speed because 20 MHz produced read errors.

- **Frontlight Control**
    - Enabled PWM brightness control through GPIO 15.
    - Configured 20 kHz PWM with 8-bit resolution.
    - Configured double-clicking the power button to toggle the frontlight by default.
    - Warm/cool color selection through GPIO 16 is not currently implemented.

- **Battery Monitoring**
    - Disabled the on-screen battery indicator.
    - Removed the misleading 0% battery reading.
    - Battery voltage and charging status are not connected to the processor for monitoring.

- **Firmware Compilation and Uploading**
    - Added a dedicated `[env:oshe]` PlatformIO environment.
    - Added the `flash_oshe.bat` script to simplify building and uploading firmware.
    - Enabled USB serial logging and serial testing hooks.
    - Created a separate utility to clear the e-paper display.

## What We Kept the Same

- Core CrossPoint firmware architecture.
- FreeInk SDK.
- Existing SSD1677 display driver.
- EPUB parsing and rendering.
- Font rendering and text formatting.
- Graphical user interface and themes, apart from battery indicator changes.
- File browsing and book management.
- Reading progress and bookmarks.
- Reader customization settings.
- Standard page-turning logic.
- Standard power-button handling.
- Deep-sleep and wake-up functionality.
- Existing frontlight management system.
- PlatformIO build system.

## How We Implemented the Changes

- Used the existing CrossPoint firmware as the foundation.
- Referenced the OSHE Reader PCB netlist to determine GPIO assignments.
- Integrated the OSHE board directly into the FreeInk SDK.
- Reused existing hardware drivers instead of developing new ones.
- Adapted CrossPoint's standard input system to our five-button layout.
- Used device-specific configuration to accommodate hardware differences.
- Modified the interface to hide unsupported hardware features.
- Adjusted SPI communication speeds to address SD card communication issues.
- Created a dedicated build environment and flashing script.
- Minimized modifications to the core reading functionality.

## Modified Firmware Files

| File | Purpose of Changes |
|---|---|
| `BoardConfig.h` | GPIO assignments and hardware configuration |
| `platformio.ini` | OSHE-specific build environment |
| `MappedInputManager.cpp` | Button input handling |
| `MappedInputManager.h` | Input management definitions |
| `CrossPointSettings.h` | Power button and frontlight behavior |
| `CrossPointSettings.cpp` | Battery indicator settings |
| `BaseTheme.cpp` | Hiding the battery indicator |
| `ReaderUtils.h` | Page-turning logic |
| `SettingsList.h` | Available settings |
| `SettingsActivity.cpp` | Control customization |
| `KeyboardEntryActivity.cpp` | Button-based keyboard interaction |
| `FirmwareBoardTag.cpp` | OSHE device identification |
| `main.cpp` | Startup, sleep, and power handling |
| `flash_oshe.bat` | Automated compilation and uploading |
| `tools/oshe_blank/` | Display-clearing utility |

## References and Acknowledgments

- [CrossPoint Reader](https://github.com/crosspoint-reader/crosspoint-reader)
    - Original open-source firmware used as the foundation for the OSHE Reader.

- [Silkscreen PCB](https://github.com/iandchasse/silkscreen-pcb)
    - Open-source e-reader project that served as inspiration for portions of our hardware design and firmware integration.

- [OSHE Reader Repository](https://github.com/OSHE-Github/OSHE-Reader)
    - Our custom hardware design, firmware modifications, and project documentation.

- [OSHE Firmware Changes](https://github.com/OSHE-Github/OSHE-Reader/commit/2b4d27afc1bd7f9ba06d1551596efda9cf5946ab)
    - Documentation of the firmware modifications made to support the OSHE Reader.

- Referenced the [Silkscreen project](https://github.com/iandchasse/silkscreen-pcb) 
    - for inspiration when designing our hardware and adapting the CrossPoint firmware to our custom PCB.