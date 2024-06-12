# Pinout & Configuration
- Connectivity / USART3
  - DMA Settings: Add USART3_TX
  - NVIC Settings: USART3 global interrupt
  - Parameter Settings
    - Fifo Mode: Enable
    - Txfifo Threshold empty / Rxfifo Threshold Full
# Project Manager
- Register CallBack
  - UART: ENABLE
  - USART: ENABLE

# Code
```C
stm32_lock.h
#define STM32_LOCK_MAX_NESTED_LEVELS 4 /**< Max nesting level of interrupts */
```