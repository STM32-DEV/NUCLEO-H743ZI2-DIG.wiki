- System Core / SYS
  - Timebase Source: TIM7
- Middleware and Software / FREERTOS
  - Interface: CMSIS_V2
  - Config parameters
    - MINIMAL_STACK_SIZE: 256
    - TOTAL_HEAP_SIZE: 32768 /* 32KB */
  - Advanced settings
    - USE_NEWLIB_REENTRANT: Enabled

# Code
https://github.com/STM32-DEV/NUCLEO-H743ZI2-DIG/blob/ccdfdb031a1985ab98b889c98418a9f02e7edc20/NUCLEO-H743ZI2-DIG-FreeRTOS/Core/Src/freertos.c#L114-L124
```C
void StartDefaultTask(void *argument)
{
	/* USER CODE BEGIN StartDefaultTask */
	/* Infinite loop */
	for(;;)
	{
		HAL_GPIO_TogglePin(LD1_GPIO_Port, LD1_Pin);
		osDelay(100);
	}
	/* USER CODE END StartDefaultTask */
}
```

mpu_wrappers.h 
portUSING_MPU_WRAPPERS (FreeRTOSConfig.h)

stm32_lock.h
#define STM32_LOCK_MAX_NESTED_LEVELS 4 /**< Max nesting level of interrupts */
