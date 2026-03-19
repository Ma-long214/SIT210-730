# SIT210-730

# Task 1.1P: Smart Lighting System for Linda

## System Overview
This project is a smart lighting solution for Linda's home. It uses an Arduino, a push-button with an external pull-up resistor, and two LEDs. When the button is pressed (logic LOW), both lights turn on. The porch light stays on for 30 seconds, and the hallway light stays on for a total of 60 seconds.

## Code Explanation
- **Pin Setup**: Configures LED pins as outputs and the button pin as an input.
- **Main Loop**: Monitors the button state. If the button is pressed (LOW), it triggers the lighting module.
- **activateSmartLighting()**: A modular function created to encapsulate the specific timing logic. This separation ensures the main loop remains clean and allows the lighting sequence to be easily reused or modified.
    - **Step 1**: Immediately turns both LEDs HIGH (ON) to provide maximum visibility.
    - **Step 2**: Executes `delay(30000)` to keep the porch light active for 30 seconds before switching it OFF.
    - **Step 3**: Executes a second `delay(30000)` to keep the hallway light active for an additional 30 seconds (total 60 seconds) before switching it OFF.
