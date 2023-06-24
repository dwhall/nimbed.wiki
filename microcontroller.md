Since I have a couple [ST Nucleo F446RE](https://www.st.com/en/evaluation-tools/nucleo-f446re.html) boards on hand, I will use these as my starting point.  These boards have an [ARM Cortex-M4](https://www.arm.com/products/silicon-ip-cpu/cortex-m/cortex-m4) based [STM32F446RE](https://www.st.com/en/microcontrollers-microprocessors/stm32f446re.html) microcontroller.

I am using [svd2nim](https://github.com/dwhall/svd2nim) to generate a nim source file from ST's own system definition file for the '446.  The nim file has all the '446's registers and type-safe read, write and read-modify-write accessor procedures.

The other reason for choosing the Cortex-M4 is that it has a single-precision floating-point unit (FPU).  One of my goal applications is a voice codec that needs more computational capability than a Cortex-M3.

## Ideas I'm not working on yet

* Target the [microkernel](https://github.com/dwhall/nimbed/wiki/microcontroller) to the Raspberry Pi Pico [W] to exercise event-passing over the multi-cores.