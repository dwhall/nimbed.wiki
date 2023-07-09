# [status / dev Journal / blog](https://github.com/dwhall/nimbed/wiki/dev-journal)

# Dean's Master Plan

EmbeddedSystem := Nim + microcontroller + microkernel + services + application

where 
* **[Nim](https://github.com/dwhall/nimbed/wiki/nim)** := memory safety + selectable memory management + efficiency + expressive elegance.
* **[microcontroller](https://github.com/dwhall/nimbed/wiki/microcontroller)** := starting with ARM Cortex-M4.
* **[microkernel](https://github.com/dwhall/nimbed/wiki/microkernel)** := possibly QP/C based, seL4-inspired microkernel written in Nim.
* **service** := object binaries that can be loaded into flash de facto and launched as needed by the application.
* **application** := object binary and configuration that determines the operation of the EmbeddedSystem.

# Products

1. A microkernel for microcontrollers in Nim
1. A state machine framework for microcontrollers in Nim
1. An APv6 (compressed IPv6 over LoRa) network stack in Nim
1. An APv6 to Internet bridge; raspberry pi + LoRa
1. An APv6 messenger bridge; BT or WiFi smartphone bridge + LoRa
1. An APv6 node (solar + battery = year-round relay)
;
# Development Methodology

1. [Traceability](https://en.wikipedia.org/wiki/Requirements_traceability): Create requirement documents for the system, hardware, software, microkernel, services and application ("SHALL").
1. TDD ([Test Driven Development](https://www.agilealliance.org/glossary/tdd)) Connects requirements to tests (test "SHOULD... [when]...").
1. Code w/doc strings having a test tag where appropriate
