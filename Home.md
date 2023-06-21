# [status / dev Journal / blog](https://github.com/dwhall/nimbed/wiki/dev-journal)

# Master Plan

EmbeddedSystem := Nim + microcontroller + microkernel + services + application

where 
* Nim := the Nim language + EmbeddedNim tools (nim-platformio, svd2nim ...) + more?
* microcontroller := ARM CortexM4, likely a STM32F446 since I have a couple ST Nucleo F446RE boards.
* microkernel := a QP/C based, seL4-inspired microkernel written in Nim.
* service := object binaries that can be loaded into flash de facto and launched as needed by the application.
* application := object binary and configuration that determines the operation of the EmbeddedSystem.

# Development Methodology

1. Traceability: Create requirement documents for the system, hardware, software, microkernel, services and application ("SHALL")
1. TDD (Test Driven Development) Connects requirements to code (test "SHOULD... [when]...")
1. Code w/doc strings

# Steps

1. Nim
1.1     nim-platformio improvements
1.1     svd2nim improvements

1. newq := nim embedded wrapped QP/C
1.1     RTC tasks (HSMs optional)
1.1     MPU protection of tasks

1. krnl (name? better than guk and nimrag.  seql?)
1.1     Kernel objects
1.1.1       Internal: Flag, Evt
            ?Msg? internal or external?
            - DDS-style PubSub happens over Msg-ing
1.1.1       External: TBD
1.1.1       Example: seL4 objects (10): Endpt, ReplyObj, AddSpace, Cnode, Tcb, SchedCtxt, Notfctn, Frame, InterruptObj, Untyped

1. STM32F446
1.1     run newq
1.1     low-level peripheral driver in nim
1.1     abstract peripheral driver in nim (Mbed-like API)

1. Core services (uses Mbed-like API)
1.1     MCU resources as capabilities
1.1     DDS/Zenoh-like data service

1. Apps:
1.1     Bridge APv6 to LoRa
1.1     PTT Codec2 Vox over LoRa
1.1     small avionics multi-hop data net
