# OTA update system for Infineon TC375

A bootloader that updates the application over CAN and goes back to the previous version when an update fails. Runs on the AURIX TC375 Lite Kit, with a Python update tool on a Raspberry Pi 4.

Built in September and October 2025 as part of a team project at Hyundai AutoEver Embedded SW School. I wrote all the OTA code in a team of 6, including the CAN TP and UDS stack.

## Flash layout

The linker scripts split program flash into three parts. Each application has its own linker script, and the new image is built for the slot that is not running.

| Region | Start address |
| --- | --- |
| Bootloader (128 KB) | `0xA0000000` |
| Application A | `0xA0020000` |
| Application B | `0xA0300000` |

## Update

1. The update tool requests a programming session. The running application records the request and resets into the bootloader.
2. The tool erases the sectors the new image needs, then sends it in blocks.
3. After the last block, the tool resets the ECU and the bootloader starts the new version.

| UDS service | Use |
| --- | --- |
| `0x10` Diagnostic Session Control | Enter the programming session |
| `0x31` Routine Control | Erase flash |
| `0x34` Request Download | Set the address and size |
| `0x36` Transfer Data | Write a block |
| `0x37` Request Transfer Exit | Finish a download |
| `0x11` ECU Reset | Restart |

## Rollback

The bootloader keeps its state in a Boot Control Block (BCB) in data flash.

- **Interrupted update:** if the ECU resets while an update is in progress, the bootloader starts the previous version.
- **Update stalls:** after 15 seconds without a request, the bootloader starts the previous version.
- **New version does not boot:** the bootloader turns on the watchdog before it jumps to the application. After three watchdog resets, it marks that slot as invalid and starts the other one, if that one is valid.

## Limits

- The firmware image is not checked for integrity or authenticity. There is no signature or CRC over the whole image.
- The bootloader does not fully block writes to the running slot. The image has to be built for the right one.
- UDS Security Access (`0x27`) is not implemented.

## Code

| Path | Contents |
| --- | --- |
| `bootloader/Libraries/ota/bcb` | Boot Control Block, slot selection, rollback |
| `bootloader/Libraries/ota/can` | CAN, CAN TP, UDS |
| `bootloader/Libraries/ota/flash_programming` | Flash erase and write |
| `appA`, `appB` | Example applications for each slot |
| `tester` | Python update tool (SocketCAN, python-can, can-isotp, udsoncan) |
| `abswap(bkp)` | Earlier version that used the TC375 hardware SOTA swap |

An engineer at Infineon Technologies AG asked for feedback on AURIX boot and flash architecture. The discussion is in [issue #1](https://github.com/iamjaeone/fota-tc375LK/issues/1).
