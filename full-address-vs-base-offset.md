I was reading the output of [svd2nim](wiki/svd2nim) and I noticed that for a peripheral, the full address of each of the peripheral's registers was encoded as a 32-bit Nim constant value.  I wondered if we could save some program memory by encoding the base address of the peripheral as a 32-bit value and each register could have a 16-bit constant offset.  Would the runtime execution speed and RAM usage not suffer?  So I created an isolated example of each to see.

The result of this little experiment is inconclusive, but not looking good.  The output shows two additional `add` instructions, but no fewer `load` instructions.  The register offset values appear to be encoded as 16-bit values, but they also appear to have 16-bits of padding and their placement is not regular; one is in the upper 16 of one word and the other is in the lower 16 of the next word.  Something funny seems to have happened and I need to investigate further.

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
type GPIOA_Type* = object
  MODER*: GPIOA_MODER_Type
  OTYPER*: GPIOA_OTYPER_Type
  OSPEEDR*: GPIOA_OSPEEDR_Type
const GPIOA* = GPIOA_Type(
  MODER: GPIOA_MODER_Type(loc: 0x40020000'u),
  OTYPER: GPIOA_OTYPER_Type(loc: 0x40020004'u),
  OSPEEDR: GPIOA_OSPEEDR_Type(loc: 0x40020008'u),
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
type GPIOA_Type* = object
  base: uint
  MODER*: GPIOA_MODER_Type
  OTYPER*: GPIOA_OTYPER_Type
  OSPEEDR*: GPIOA_OSPEEDR_Type
const GPIOA* = GPIOA_Type(
  base: 0x40020000'u,
  MODER: GPIOA_MODER_Type(offset: 0x0000'u16),
  OTYPER: GPIOA_OTYPER_Type(offset: 0x0004'u16),
  OSPEEDR: GPIOA_OSPEEDR_Type(offset: 0x0008'u16),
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

 20000000 <GPIOA__main_12>:
 20000000:	40020000 	andmi	r0, r2, r0
 20000004:	40020004 	andmi	r0, r2, r4
 20000008:	40020008 	andmi	r0, r2, r8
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


 20000000 <GPIOA__main_14>:
 20000000:	40020000 	andmi	r0, r2, r0
 20000004:	00040000 	andeq	r0, r4, r0
 20000008:	00000008 	andeq	r0, r0, r8
```

</td>
</tr>
</table>