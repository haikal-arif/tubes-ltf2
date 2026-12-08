# Arduino Football Game (Tubes LTF 2)

An Arduino-based two-player mini football (penalty shootout) game. One player controls the **shooter** servo and the other controls the **goalkeeper** servo. The game detects goals using an LDR sensor and provides feedback through an LCD, buzzer, and LEDs.

## Features

- **Two-player gameplay** with servo-controlled shooter and goalkeeper.
- **Three game modes** (selected via keypad):
  - **Penalti (1):** Player aims the shooter; the goalkeeper moves to a random position.
  - **Kiper (2):** Player controls the goalkeeper; the shooter aims at a random position.
  - **Duel (3):** Two-player mode (planned/work in progress).
- **Goal detection** using an LDR sensor to determine whether the ball went in.
- **16x2 I2C LCD** animations/messages for goal and miss events.
- **Buzzer sound effects** with different melodies for goals and misses.
- **LED celebration effect** when a goal is scored.
- **Keypad input** for mode selection and in-game controls.
- **Shift register (74HC595)** support for I/O expansion (keypad scanning).
- **Finite State Machine (FSM)** structure for game flow (`idle` → `ready` → `wait`).

## How It Works

1. The game starts in an **idle** state and waits for input.
2. The player selects a mode using the keypad.
3. In game mode, the player adjusts direction/position and confirms a shot.
4. The LDR sensor reads the ball/goal condition:
   - **Goal:** LCD shows a goal animation, LEDs flash, and a goal melody plays.
   - **Miss:** LCD shows a miss message, and a miss melody plays.
5. The game returns to the ready/idle flow based on the FSM transitions.

## Controls (Keypad)

| Key | Function |
|-----|----------|
| `1` | Select **Penalti** mode |
| `2` | Select **Kiper** mode |
| `3` | Select **Duel** mode |
| `4` | Move aim/keeper left (-30°) |
| `5` | Confirm / shoot |
| `6` | Move aim/keeper right (+30°) |

> Note: The exact keypad layout depends on the wiring and `key_table` mapping in code.

## Hardware Components

- Arduino (compatible board)
- 3x Servo motors
  - Shooter/penalty direction servo
  - Goalkeeper servo
  - Kick/trigger servo
- 1x LDR (goal detection sensor)
- 1x 16x2 I2C LCD (address `0x27`)
- 1x Buzzer
- 3x LEDs
- 4x4 Keypad
- 1x 74HC595 shift register
- Resistors, wiring, breadboard/power supply as needed

## Pin Configuration (from code)

| Component | Pin(s) | Notes |
|-----------|--------|-------|
| LDR sensor | `A6` | Analog input for goal detection |
| Buzzer | `D3` | Defined in `06_Buzzer.ino` |
| LEDs | `D2`, `D4`, `D5` | Goal animation LEDs |
| Servo (Shooter/Penalti) | `D9` | `SERVO1` |
| Servo (Goalkeeper/Kiper) | `D10` | `SERVO2` |
| Servo (Kick/Tendang) | `D11` | `SERVO3` |
| LCD (I2C) | `0x27` | 16 columns x 2 rows |
| Keypad rows | `13, 12, 11, 10` | Configured in `02_Keypad.ino` |
| Keypad columns | `9, 8, 7, 6` | Uses `INPUT_PULLUP` |
| 74HC595 shift register | `DS=0`, `SHCP=1`, `STCP=2` | Configured in `01_Shift_Register.ino` |

> **Important:** Some pin assignments in the current code overlap across modules (for example servo pins and keypad pins, and shift register pins with other signals). Review and adjust the wiring/pin definitions before deploying to hardware.

## Project Structure

```text
.
├── README.md
├── tubes_yeay/                  # Main Arduino sketch (multi-file .ino)
│   ├── tubes_yeay.ino           # Project defines (title, baud rate)
│   ├── 01_Shift_Register.ino    # 74HC595 setup
│   ├── 02_Keypad.ino            # Keypad scanning and key mapping
│   ├── 03_Servo.ino             # Servo setup, movement, and game mode logic
│   ├── 04_LCD.ino               # LCD setup and goal/miss display animations
│   ├── 05_LED.ino               # LED setup and goal animation
│   ├── 06_Buzzer.ino            # Buzzer melodies for goal/miss
│   ├── 06_1_Message.ino         # Message/celebration helper (WIP)
│   ├── 08_Fsm.ino               # Finite state machine (game flow)
│   └── 09_Utama.ino             # Main setup/loop (LDR-based goal detection demo)
└── tubes building blocks/       # Small experiments/prototypes used during development
    ├── Lcd_print_with_progmem/
    ├── Ring_Buffer/
    ├── buzze_txt_combined/
    ├── buzzer_task_control/
    └── txt_with_progmem/
```

## Dependencies (Arduino Libraries)

Install these libraries in the Arduino IDE / Library Manager:

- `Servo` (built-in Arduino library)
- `LiquidCrystal_I2C`
- `ShiftRegister74HC595`
- `Fsm` (arduino-fsm)

## Getting Started

1. Open the `tubes_yeay/` folder in Arduino IDE (open `tubes_yeay.ino`).
2. Install the required libraries.
3. Verify and adjust pin assignments to match your actual wiring.
4. Upload the sketch to your Arduino board.
5. Open Serial Monitor at **9600 baud** for debug output.

## Notes

- This repository is a course/project prototype (Tubes LTF 2) and contains both the main sketch and separate building-block experiments.
- Some parts of the code are still under development (for example, the `Duel` mode and parts of the FSM integration).
- The `tubes building blocks/` folder contains smaller test sketches for LCD text, buzzer control, and PROGMEM usage that were used while building the main project.
