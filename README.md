# PWM with a hardware timer

Generates a PWM signal with TIM1 and steps its duty cycle from 10 % to 90 % once a second, for example to dim an
LED.

| | |
|---|---|
| MCU | STM32F429ZI (CubeMX board STM32F429I-DISC1), 16 MHz from the internal oscillator |
| Timer | TIM1 channel 1, PWM mode 1, prescaler 15 and period 100, so about 9.9 kHz |
| Pin | PE9 (TIM1_CH1) |
| Tools | STM32CubeIDE, CubeMX 6.14, STM32Cube FW_F4 1.28.2 |

## How it works

- The 16 MHz timer clock divided by 16 gives 1 MHz ticks, and a period of 101 ticks gives about 9.9 kHz.
- After `HAL_TIM_PWM_Start()`, the main loop writes the compare register directly, `htim1.Instance->CCR1`,
  adding 10 every second: 10, 20, … 90, then back to 10.
- `MX_TIM1_Init()` sets channels 1 to 4 to 25, 50, 75 and 90 %, and the code starts all four, but only channel 1
  has a pin routed to TIM1 in CubeMX. So PE9 is the only output, and the main loop overrides its 25 %.

## Run it

1. In STM32CubeIDE: File › Import › Existing Projects into Workspace, and select this folder.
2. Connect an LED with a resistor, or an oscilloscope, to PE9 and GND.
3. Build and flash. The LED gets brighter in steps every second, then starts dim again.
