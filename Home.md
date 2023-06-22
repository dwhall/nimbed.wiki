# [status / dev Journal / blog](https://github.com/dwhall/nimbed/wiki/dev-journal)

# Dean's Master Plan

EmbeddedSystem := Nim + microcontroller + microkernel + services + application

where 
* **Nim** := the [Nim language](https://nim-lang.org) + [EmbeddedNim](https://github.com/EmbeddedNim) tools ([nim-platformio](https://github.com/dwhall/nim-platformio), [svd2nim](https://github.com/dwhall/svd2nim) ...) + more?
* **microcontroller** := [ARM Cortex-M4](https://www.arm.com/products/silicon-ip-cpu/cortex-m/cortex-m4), likely a [STM32F446RE](https://www.st.com/en/microcontrollers-microprocessors/stm32f446re.html) since I have a couple [ST Nucleo F446RE](https://www.st.com/en/evaluation-tools/nucleo-f446re.html) boards.
* **[microkernel](https://github.com/dwhall/nimbed/wiki/microkernel)** := possibly [QP/C](https://www.state-machine.com/qpc/) based, [seL4](https://sel4.systems)-inspired microkernel written in Nim.
* **service** := object binaries that can be loaded into flash de facto and launched as needed by the application.
* **application** := object binary and configuration that determines the operation of the EmbeddedSystem.

# Development Methodology

1. [Traceability](https://en.wikipedia.org/wiki/Requirements_traceability): Create requirement documents for the system, hardware, software, microkernel, services and application ("SHALL").
1. TDD ([Test Driven Development](https://www.agilealliance.org/glossary/tdd)) Connects requirements to tests (test "SHOULD... [when]...").
1. Code w/doc strings having a test tag where appropriate
