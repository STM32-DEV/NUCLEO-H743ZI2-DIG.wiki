
Start new STM32 project
Board Selector
Commercial Part Number: NUCLEO-H743ZI2
Click -> Next
project NUCLEO-H743ZI2-DIG-BASE -> Next -> Finish
Initialize all peripherals with their default Mode? NO

# Pinout & Configuration
- System Core / RCC
  - High Speed Clock (HSE): BYPASS Clock Source
  - Low Speed Clock (LSE): Crystal/Ceramic Resonator
- System Core / CORTEX_M7
  - Speculation default mode Settings / Speculation default mode: Enabled
  - Cortex Interface Settings / CPU ICache, CPU DCache: Enabled
- Connectivity / USART3
  - Mode: Asynchronous
- Connectivity / ETH
  - Mode: RMII
- Connectivity / USB_OTG_FS
  - Mode: Device Only
  - Activate VBUS: VBUS sensing
  - Activate SOF: Checked
- Trace and Debug / DEBUG
  - Debug: Serial Wire

Clock configuration Dialog: NO

- PLL Source Mux: HSE
- PLL1
  - DIVM1: /10
  - DIVN1: x384
  - DIVP1: /2 (480Mhz)
  - DIVR1: /10 (96MHz)
- PLL2
  - DIVM1: /25
  - DIVN1: x480
  - DIVQ2: /5 (96MHz)
- PLL3
  - DIVM1: /10
  - DIVN1: x384
  - DIVP1: /2
- System Clock Mux: PLLCLK
  - SYSCLK: 480MHz
- HPRE Prescalar: /2 (240HMz)
  - D1PRE: /2 PCLK3
  - D2PRE1: /2 PCLK1
  - D2PRE2: /2 PCLK2
  - D3PRE: /2 PCLK4

# Project Manager
- Code Generator / Generate peripheral initialization as a pair of '.c/.h' files per peripheral: Checked
- Advanced Settings / MX_USART3_UART_Init: Move up

# Code
```
	/* Infinite loop */
	/* USER CODE BEGIN WHILE */
	while (1)
	{
		HAL_GPIO_TogglePin(LD1_GPIO_Port, LD1_Pin);
		HAL_Delay(100);
		/* USER CODE END WHILE */

		/* USER CODE BEGIN 3 */
	}
	/* USER CODE END 3 */
```
