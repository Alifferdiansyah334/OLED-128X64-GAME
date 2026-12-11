# OLED 128x64 Mini-Games (ESP32)

A collection of single-button arcade mini-games for **ESP32** microcontrollers using a **128x64 SSD1306 I2C OLED display** and a **capacitive touch sensor**.

## Included Games & Sketches

All sketches are located under [`game oled & touch sensor/`](game%20oled%20%26%20touch%20sensor/):

| Sketch | Description |
| :--- | :--- |
| `Game_FlappyBird` | Side-scrolling obstacle avoidance inspired by Flappy Bird |
| `Game_JanganMenyentuhBlok` | Three-lane falling block dodger |
| `Game_Meteor` | Dodge incoming meteors on the 128x64 canvas |
| `Game_Pesawat` | Arcade aircraft avoidance game |
| `Game_bola_jatuh` | Falling ball reflex game |
| `MazeRunner` | Directional navigation mini-game |
| `game_chrome` | Endless jump runner inspired by the Chrome Dino game |
| `oled_template` | Starter bitmap rendering template for SSD1306 OLED |

## Hardware & Wiring

- **Board**: ESP32
- **Display**: 0.96" OLED 128x64 (SSD1306, I2C address `0x3C`)
- **Input**: Digital touch sensor (e.g., TTP223)

| Component | ESP32 GPIO |
| :--- | :--- |
| OLED `SDA` | `GPIO 21` |
| OLED `SCL` | `GPIO 22` |
| Touch Sensor `SIG` | `GPIO 4` |

## Dependencies

Install via the Arduino IDE Library Manager:
- `Adafruit GFX Library`
- `Adafruit SSD1306`

## Getting Started

1. Open any `.ino` sketch inside `game oled & touch sensor/` using Arduino IDE.
2. Select your ESP32 board and COM/USB port.
3. Verify the wiring matches the pin definitions above, then upload.
