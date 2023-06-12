I coded a minimal STM32F4XX blink for the Nucleo F446RE board.  This board has a user LED (LD2) on GPIO A 5.  The source:

```nim
import stm32f446

proc main() =
  modifyIt(RCC.AHB1ENR): it.GPIOAEN= true
  modifyIt(GPIOA.MODER): it.MODER5= 1
  while true:
    GPIOA.BSRR.write(BS5=true)
    GPIOA.BSRR.write(BR5=true)

when isMainModule:
  main()
```

The LED looks solid, albeit dim, because it is blinking faster than the human eye can discern.  This was intentional.  I wanted to see how fast this "default" configuration for Nim could drive the GPIO pin.  My oscilliscope says the pin is a 50% duty cycle square wave at 7.77 KHz.  This is the baseline I will use to measure for improvement.

I disassembled the .elf file and found that the two `write()` procedures, despite being defined as `{.inline.}` in the `stm32f446` module remain a procedure call.  This is pretty inefficient in the tight `while` loop.  So I'm looking into improving that.

***

4 hours later . . . 

***

Quiz time!  What's the difference between the code above and this code:

```nim
import stm32f446

proc main() =
  modifyIt(RCC.AHB1ENR): it.GPIOAEN= true
  modifyIt(GPIOA.MODER): it.MODER5= 1
  while true:
    GPIOA.BSRR.write((1 shl 5).GPIOA_BSRR_Fields)
    GPIOA.BSRR.write((1 shl 21).GPIOA_BSRR_Fields)

when isMainModule:
  main()
```

The answer?  Not one.  Not two.  But THREE ORDERS OF MAGNITUDE!  The code at the top toggles the pin at 7.7 KHz.  The second code listing toggles the pin at 3.2 MHz.  It pays to measure the signals and disassemble the .elf.