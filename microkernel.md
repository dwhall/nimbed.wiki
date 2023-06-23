I am interested in the Actor model and message passing; or, more appropriately scaled for a microcontroller, [ActiveObjects](https://www.state-machine.com/active-object) and [events](https://www.state-machine.com/event-driven-programming).

Ideas to accomplish this:

* Either wrap [QP/C](https://www.state-machine.com/qpc/) using [c2nim](https://github.com/nim-lang/c2nim) or [futhark](https://github.com/PMunch/futhark)
* Or create a nim-native microkernel inspired by QP, [Tock](https://tockos.org) and [seL4](https://sel4.systems)
* I don't want to force the use of state machines; but I do want to have them available and tightly-coupled to the kernel.

Misc ideas:

* Events (a tuple of Signal and Value) are core kernel objects,
* Message passing is heavier weight and could be an app-level, loadable option.  It uses DMA to pass a message between Endpoint objects.
