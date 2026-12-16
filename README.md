# STM32 Robot Face — MJPEG Playback on a GC9A01 Display

An embedded C/C++ project that plays animated robot faces from a microSD card on a circular 240 × 240 LCD, using an STM32F407VET6 microcontroller.

The project explores the integration of storage, image decoding, display drivers and DMA-assisted transfers on a resource-constrained microcontroller.

## Hardware and tools

| Component | Role |
| --- | --- |
| STM32F407VET6 (ARM Cortex-M4) | Embedded processing |
| GC9A01 LCD | 240 × 240 RGB565 display |
| microSD card | Local AVI/MJPEG video storage |
| SDIO and FatFs | File access |
| SPI1 and DMA | Display data transfer |
| JPEGDEC | JPEG frame decoding |
| STM32CubeIDE / CubeMX | Firmware development and peripheral configuration |
| FFmpeg | Offline video conversion |

## System architecture

```text
microSD card
    │ SDIO / FatFs
    ▼
AVI frame reader
    │ compressed JPEG frames
    ▼
JPEGDEC (RGB565)
    │ pixel blocks
    ▼
Alternating pixel buffers
    │ SPI1 / DMA
    ▼
GC9A01 LCD
```

The application reads compressed frames from AVI files, decodes them into RGB565 pixel blocks, prepares alternating buffers and transfers pixel data to the LCD. The SPI transfer-completion callback clears the display's busy flag before another transfer is initiated.

## Source layout

| Path | Purpose |
| --- | --- |
| [UserApp/main.cpp](UserApp/main.cpp) | Playback loop, JPEG callback and buffer handling |
| [Bsp/](Bsp/) | Display driver |
| [avi/](avi/) | AVI frame-reading code |
| [jpegdec/](jpegdec/) | JPEG decoding library |
| [Core/](Core/) | STM32 initialization and peripheral setup |
| [FATFS/](FATFS/) | File-system integration |
| [ZEMO_ROBOT.ioc](ZEMO_ROBOT.ioc) | CubeMX configuration |

## Preparing video files

The original project uses FFmpeg to resize video to the LCD resolution and encode it as MJPEG inside an AVI container:

```bash
ffmpeg -i input.mp4 -vf "scale=240:240" -r 30 -c:v mjpeg -an -q:v 10 output.avi
```

Copy compatible AVI files to the microSD card. The playback filenames are configured in `UserApp/main.cpp`. Adjust the encoded frame size and video quality to the firmware's buffer limits.

The 30 fps setting is an encoding target, not a measured playback rate on the MCU.

## Build and verification

1. Open the existing STM32CubeIDE project and inspect the peripheral configuration in `ZEMO_ROBOT.ioc`.
2. Connect the display and microSD hardware according to that configuration.
3. Build and flash the firmware, then test with a short compatible MJPEG clip.

These are intended reproduction steps; the current documentation revision has not been validated on physical hardware.

## Engineering notes and future work

- Measure actual playback frame rate and frame-decoding time.
- Verify bounds for compressed frame size and pixel-buffer transfers.
- Review the playback loop's filename-array bounds and DMA synchronization.
- Compare single-buffer and alternating-buffer approaches using measured timing and memory consumption.

No benchmark results are claimed until measurements are available.

## Project photographs

![Original robot face project photograph 1](https://github.com/user-attachments/assets/e48da6f8-cdb0-41f7-8447-7f14f7e89342)

![Original robot face project photograph 2](https://github.com/user-attachments/assets/f4cee9bd-5d63-4df8-b6eb-38bb66c8bf92)
