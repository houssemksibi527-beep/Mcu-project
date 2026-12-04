# Mcu-project

Sensor-based 6-step BLDC motor controller for a scooter using Hall sensors, brake input, and ADC throttle input, targeting the AURIX TC375 Lite Kit V2 using the Infineon Low Level Driver (iLLD).

## Repository Files

* `code.c`: Main application source implementing Hall-sensor 6-step BLDC commutation, PWM generation, brake handling, and ADC throttle reading for the AURIX TC375 Lite Kit V2.
* `ESC-PCB-3PWM.pdsprj`: Proteus project file containing the circuit schematic, PCB layout, and project configuration for the 3-PWM ESC.
* `.gitignore`: Tells Git to ignore local Proteus `.workspace` files across machines and users.

## Program Flow

1. `core0_main()` runs in order:
* Enables interrupts (`IfxCpu_enableInterrupts()`).
* Disables the CPU watchdog and safety watchdog.
* Synchronizes cores using `cpuSyncEvent` (`IfxCpu_emitEvent` and `IfxCpu_waitEvent`).
* Calls `Bldc_init()` once to initialize hardware and preload bootstrap capacitors.
* Enters the `while (1)` main loop and repeatedly calls `Bldc_step()`.
2. `Bldc_init()` calls these three `init_*` functions in order:
* `init_gpio()`
* `init_pwm()`
* `init_adc()`
3. Main loop function: `Bldc_step()` runs continuously inside `while (1)` in `core0_main()`.
