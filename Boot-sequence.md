# Boot sequence
The boot sequence is the process the framework goes through before handling control over to the user.

## Hardware setup
During the boot sequence, many hardware capabilities are enabled. These include the Floating Point Unit (FPU) and Data and Instruction Caches. 

## System frequencies
Once the boot sequence ends, the Reset and Clock Control (RCC) is configured for high speed operation. The system clock is left at the maximum allowed speed compatible with the 48 MHz clock needed for the USB interface. The boot speed of each peripheral is listed in the Core configuration page.

## Interrupt state
All user provided interrupts are disabled by default, although they are pre-configured in the interrupt vector. The user must enable each interrupt when its needed. There are several interrupts that are reserved by the framework, mainly PVD, FLASH, RCC and EXTI interrupts, which are managed by `SysCtrl`. The EXTI interrupts are still available to the user behind a management layer that abstracts away the hardware line polling.

## Memory management
The framework maps all the memory regions at compile time. All SRAM regions (1 through 3) are initialized (.bss and .data) as well as Core Coupled Memory (CCM), Data Tightly Coupled Memory (DTCM) and Instruction Tightly Coupled Memory (ITCM) if they are available in the region.

A stack is setup, always in SRAM1, even if there are more SRAM regions. The Vector table might have been relocated to SRAM if the user enabled dynamic interrupts.