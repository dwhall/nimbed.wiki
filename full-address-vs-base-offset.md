I was reading the output of [svd2nim](wiki/svd2nim) and I noticed that for a peripheral, the full address of each of the peripheral's registers was encoded as a 32-bit Nim constant value.  I wondered if we could save some program memory by encoding the base address of the peripheral as a 32-bit value and each register could have a 16-bit constant offset.  Would the runtime execution speed and RAM usage not suffer?  So I created an isolated example of each to see.

The result of this little experiment is plus/minus.  The plus is that the offsets do indeed take up half the const/program memory.  The minus is that the addition of `base + offset` is translated to two add instructions.  Next, I will see if I can apply the `static` keyword in key places to make improvements.

<table>
<tr>
<td></td><td> Full 32-bit addresses </td> <td> Base + Offset </td>
</tr>

<tr>
<td>Code</td>
<td>

```nim
type
  GPIOA_MODER_Fields* = distinct uint32

type GPIOA_MODER_Type* = object
  loc: uint
type GPIOA_OTYPER_Type* = object
  loc: uint
type GPIOA_OSPEEDR_Type* = object
  loc: uint
type GPIOA_PUPDR_Type* = object
  loc: uint
type GPIOA_Type* = object
  MODER*: GPIOA_MODER_Type
  OTYPER*: GPIOA_OTYPER_Type
  OSPEEDR*: GPIOA_OSPEEDR_Type
  PUPDR*: GPIOA_PUPDR_Type
const GPIOA* = GPIOA_Type(
  MODER: GPIOA_MODER_Type(loc: 0x40020000'u),
  OTYPER: GPIOA_OTYPER_Type(loc: 0x40020004'u),
  OSPEEDR: GPIOA_OSPEEDR_Type(loc: 0x40020008'u),
  PUPDR: GPIOA_PUPDR_Type(loc: 0x4002000c'u),
)
proc read*(reg: GPIOA_MODER_Type): GPIOA_MODER_Fields {.inline.} =
  volatileLoad(cast[ptr GPIOA_MODER_Fields](reg.loc))

proc main() =
  let a = read(GPIOA.MODER)
```

</td>
<td>

```nim
type
  GPIOA_MODER_Fields* = distinct uint32

type GPIOA_MODER_Type* = object
  offset: uint16
type GPIOA_OTYPER_Type* = object
  offset: uint16
type GPIOA_OSPEEDR_Type* = object
  offset: uint16
type GPIOA_PUPDR_Type* = object
  offset: uint16
type GPIOA_Type* = object
  base: uint
  MODER*: GPIOA_MODER_Type
  OTYPER*: GPIOA_OTYPER_Type
  OSPEEDR*: GPIOA_OSPEEDR_Type
  PUPDR*: GPIOA_PUPDR_Type
const GPIOA* = GPIOA_Type(
  base: 0x40020000'u,
  MODER: GPIOA_MODER_Type(offset: 0x0000'u16),
  OTYPER: GPIOA_OTYPER_Type(offset: 0x0004'u16),
  OSPEEDR: GPIOA_OSPEEDR_Type(offset: 0x0008'u16),
  PUPDR: GPIOA_PUPDR_Type(offset: 0x000c'u),
)
proc read*(reg: GPIOA_MODER_Type): GPIOA_MODER_Fields {.inline.} =
  volatileLoad(cast[ptr GPIOA_MODER_Fields](GPIOA.base + reg.offset))

proc main() =
  let a = read(GPIOA.MODER)
```

</td></tr>

<tr>
<td>disassembly of interest</td>
<td>

```
080002cc <_Z13main__main_55v>:
 80002cc:	4b01      	ldr	r3, [pc, #4]	@ (80002d4...)
 80002ce:	681b      	ldr	r3, [r3, #0]
 80002d0:	681b      	ldr	r3, [r3, #0]
 80002d2:	4770      	bx	lr
 80002d4:	20000000 	andcs	r0, r0, r0

20000000 <GPIOA__main_16>:
20000000:	40020000 	andmi	r0, r2, r0
20000004:	40020004 	andmi	r0, r2, r4
20000008:	40020008 	andmi	r0, r2, r8
2000000c:	4002000c 	andmi	r0, r2, ip
```

</td>
<td>

```
080002cc <_Z13main__main_84v>:
 80002cc:	4b03      	ldr	r3, [pc, #12]	@ (80002dc...)
 80002ce:	889b      	ldrh	r3, [r3, #4]
 80002d0:	f103 4380 	add.w	r3, r3, #1073741824	@ 0x40000000
 80002d4:	f503 3300 	add.w	r3, r3, #131072	@ 0x20000
 80002d8:	681b      	ldr	r3, [r3, #0]
 80002da:	4770      	bx	lr
 80002dc:	20000000 	andcs	r0, r0, r0

20000000 <GPIOA__main_17>:
20000000:	40020000 	andmi	r0, r2, r0
20000004:	00040000 	andeq	r0, r4, r0
20000008:	000c0008 	andeq	r0, ip, r8
```

</td>
</tr>
</table>

***

I added the `static` keyword to the `reg` parameter of the `read()` procedure and wrapped the addition as well: `static(base + offset)`.  I also changed the register I was reading in order to use a non-zero offset.  The use of `static` resulted in a bit of code reduction.  The copy of register addresses from 0x20000000 is optimized away.  Now, the compile-time-computed address is built into the read function and the `read()` function inlined into two 16-bit `ldr` instrucitons!  Very compact!

<table>
<tr>
<td></td><td> static(base + offset) </td>
</tr>

<tr>
<td>Code</td>
<td>

```nim
type
  GPIOA_MODER_Fields* = distinct uint32
  GPIOA_OSPEEDR_Fields* = distinct uint32

type GPIOA_MODER_Type* = object
  offset: uint16
type GPIOA_OTYPER_Type* = object
  offset: uint16
type GPIOA_OSPEEDR_Type* = object
  offset: uint16
type GPIOA_PUPDR_Type* = object
  offset: uint16
type GPIOA_Type* = object
  base: uint
  MODER*: GPIOA_MODER_Type
  OTYPER*: GPIOA_OTYPER_Type
  OSPEEDR*: GPIOA_OSPEEDR_Type
  PUPDR*: GPIOA_PUPDR_Type
const GPIOA* = GPIOA_Type(
  base: 0x40020000'u,
  MODER: GPIOA_MODER_Type(offset: 0x0000'u16),
  OTYPER: GPIOA_OTYPER_Type(offset: 0x0004'u16),
  OSPEEDR: GPIOA_OSPEEDR_Type(offset: 0x0008'u16),
  PUPDR: GPIOA_PUPDR_Type(offset: 0x000c'u16),
)
proc read*(reg: static GPIOA_MODER_Type): GPIOA_MODER_Fields {.inline.} =
  volatileLoad(cast[ptr GPIOA_MODER_Fields](static(GPIOA.base + reg.offset)))
proc read*(reg: static GPIOA_OSPEEDR_Type): GPIOA_OSPEEDR_Fields {.inline.} =
  volatileLoad(cast[ptr GPIOA_OSPEEDR_Fields](static(GPIOA.base + reg.offset)))

proc main() =
  let a = read(GPIOA.OSPEEDR)
```

</td></tr>

<tr>
<td>disassembly of interest</td>
<td>

```
080002f0 <_Z13NimMainModulev>:
 80002f0:	4b01      	ldr	r3, [pc, #4]	@ (80002f8 <_Z13NimMainModulev+0x8>)
 80002f2:	681b      	ldr	r3, [r3, #0]
 80002f4:	f7ff bfd4 	b.w	80002a0 <_Z16nimTestErrorFlagv>
 80002f8:	40020008 	andmi	r0, r2, r8
```

</td>
</tr>
</table>

***

Once I realized that `static` made the list of addresses go away, I knew I could apply that to the original "full 32-bit addresses" method that `svd2nim` is using to generating code.  I just have to add one `static` to the `read()` procedure's parameter.  Here's the reduction in RAM and Flash for this tiny example:

<table>
<tr>
<td>Before:</td>
<td>

```
RAM:   [          ]   0.1% (used 164 bytes from 131072 bytes)
Flash: [          ]   0.6% (used 3132 bytes from 524288 bytes)
```

</td>
</tr>
<tr>
<td>After:</td>
<td>

```
RAM:   [          ]   0.1% (used 148 bytes from 131072 bytes)
Flash: [          ]   0.6% (used 3104 bytes from 524288 bytes)
```

</td>
</tr>
</table>