# Library Occupancy Display (ESP32)

By Nguyễn Đình Nhật Nguyên (student ID 23521043), Computer Engineering, University of Information Technology (UIT), VNU-HCM.

This is the display part of a system that counts people going in and out of a library. The LED board sits at the entrance and shows students how many people are inside out of 50 seats, and whether they can still go in.

The real board uses a P5 HUB75 LED matrix. Wokwi cannot simulate that panel yet, so the demo runs on a 64 x 32 NeoPixel matrix with the FastLED library. The digit drawing, the font and the display logic do not depend on the LED type. Moving to HUB75 only means swapping the LED driver library.

## What the board shows

- A blue border along the top and bottom edges.
- The current count as `XX/50` in the middle of the screen. The number is green below 50 and turns red at 50.
- At 50 people, a red `FULL` blinks underneath.
- Digits and letters use a 5 x 3 font defined in `main.cpp` and are drawn with `drawSprite`.

## Simulated data

The demo is not connected to a people-counting sensor yet. The count is random and updates every 300 ms:

- Below 50: 70% chance one person comes in, 30% chance one person leaves. The count never goes below 0.
- At 50: Nobody else can come in, and each update has a 30% chance that one person leaves.

## Running it in Wokwi

1. Install the Wokwi Simulator and PlatformIO extensions for VS Code.
2. Open the project folder with PlatformIO and build it. `firmware.bin` and `firmware.elf` end up in `.pio/build/esp32dev/`.
3. Open `diagram.json` and press Wokwi's run button.

## Files

- `src/main.cpp`: The whole program (screen drawing, font, data generation).
- `platformio.ini`: Board `esp32dev` and the FastLED library.
- `diagram.json`: Wiring for Wokwi. The LED data line is on GPIO 25.
- `wokwi.toml`: Firmware paths for Wokwi.
