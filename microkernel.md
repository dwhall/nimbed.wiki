I am not interested in making or using an RTOS with threads, mutex and semaphores.  I am interested in the Actor model and message passing; or, more appropriately scaled for a microcontroller, [ActiveObjects](https://www.state-machine.com/active-object) and event passing.

Ideas to accomplish this:

* wrap, [c2nim](https://github.com/nim-lang/c2nim) or nim-native replica of [QP/C](https://www.state-machine.com/qpc/)
    - I don't want to force the use of state machines; but I do want to have them available and tightly-coupled to the kernel.
* create a nim-native microkernel inspired by [Tock](https://tockos.org) and [seL4](https://sel4.systems)

Misc ideas:

* Events (a tuple of Signal and Value) are core kernel objects,
* Message passing is heavier weight and comes as an app-level, loadable option.  It uses DMA to pass a message between Endpoint objects.
