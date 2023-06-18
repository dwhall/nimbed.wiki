# Setting >1 register fields

Considering Item 5, where this nim code:

```nim
proc main1() =
  modifyIt(GPIOA.OTYPER):
    it.OT15 = true
    it.OT2 = false
```

generates unusually large amount of ARM assembly:

    08000270 <_Z14main1__main_45v>:
     8000270:	b570      	push	{r4, r5, r6, lr}
     8000272:	220f      	movs	r2, #15
     8000274:	b088      	sub	sp, #32
     8000276:	4d1c      	ldr	r5, [pc, #112]	; (80002e8 <_Z14main1__main_45v+0x78>)
     8000278:	4611      	mov	r1, r2
     800027a:	a804      	add	r0, sp, #16
     800027c:	682e      	ldr	r6, [r5, #0]
     800027e:	f7ff fff3 	bl	8000268 <_ZL29dotdot___stm5150f525254_11432ll>
     8000282:	9a05      	ldr	r2, [sp, #20]
     8000284:	f1c2 011f 	rsb	r1, r2, #31
     8000288:	9a04      	ldr	r2, [sp, #16]
     800028a:	f04f 34ff 	mov.w	r4, #4294967295
     800028e:	440a      	add	r2, r1
     8000290:	fa04 f202 	lsl.w	r2, r4, r2
     8000294:	40ca      	lsrs	r2, r1
     8000296:	ea26 0602 	bic.w	r6, r6, r2
     800029a:	220f      	movs	r2, #15
     800029c:	4611      	mov	r1, r2
     800029e:	a806      	add	r0, sp, #24
     80002a0:	f7ff ffe2 	bl	8000268 <_ZL29dotdot___stm5150f525254_11432ll>
     80002a4:	9b07      	ldr	r3, [sp, #28]
     80002a6:	f1c3 011f 	rsb	r1, r3, #31
     80002aa:	9b06      	ldr	r3, [sp, #24]
     80002ac:	440b      	add	r3, r1
     80002ae:	fa04 f303 	lsl.w	r3, r4, r3
     80002b2:	2202      	movs	r2, #2
     80002b4:	40cb      	lsrs	r3, r1
     80002b6:	4668      	mov	r0, sp
     80002b8:	4611      	mov	r1, r2
     80002ba:	f403 4300 	and.w	r3, r3, #32768	; 0x8000
     80002be:	4333      	orrs	r3, r6
     80002c0:	f7ff ffd2 	bl	8000268 <_ZL29dotdot___stm5150f525254_11432ll>
     80002c4:	9a01      	ldr	r2, [sp, #4]
     80002c6:	9900      	ldr	r1, [sp, #0]
     80002c8:	f1c2 021f 	rsb	r2, r2, #31
     80002cc:	4411      	add	r1, r2
     80002ce:	408c      	lsls	r4, r1
     80002d0:	40d4      	lsrs	r4, r2
     80002d2:	2202      	movs	r2, #2
     80002d4:	4611      	mov	r1, r2
     80002d6:	a802      	add	r0, sp, #8
     80002d8:	ea23 0304 	bic.w	r3, r3, r4
     80002dc:	f7ff ffc4 	bl	8000268 <_ZL29dotdot___stm5150f525254_11432ll>
     80002e0:	602b      	str	r3, [r5, #0]
     80002e2:	b008      	add	sp, #32
     80002e4:	bd70      	pop	{r4, r5, r6, pc}
     80002e6:	bf00      	nop
     80002e8:	40020004 	andmi	r0, r2, r4

I did some digging into the output of `svd2nim` for the `stm32f446`.  The code causing the problem is related to this proc that sets a one-bit wide field:

```nim
proc `OT15=`*(r: var GPIOA_OTYPER_Fields, val: bool) {.inline.} =
  var tmp = r.uint32
  tmp.clearMask(15 .. 15)
  tmp.setMask((val.uint32 shl 15).masked(15 .. 15))
  r = tmp.GPIOA_OTYPER_Fields
```

The above code seems overly chatty for a single bit.  That is because the `svd2nim` code generator also has to contend with bit fields that are greater than one bit for other register fields.  If I optimize by hand this procedure to the following:

```nim
proc `OT15=`*(r: var GPIOA_OTYPER_Fields, val: bool) {.inline.} =
  var tmp = r.uint32
  tmp = tmp and bitnot(1'u32 shl 15)
  if val: tmp = tmp or (1'u32 shl 15)
  r = tmp.GPIOA_OTYPER_Fields
```

then the output of the `main1` procedure becomes much more compact:

    08000268 <_Z14main1__main_45v>:
     8000268:	4a04      	ldr	r2, [pc, #16]	; (800027c <_Z14main1__main_45v+0x14>)
     800026a:	6813      	ldr	r3, [r2, #0]
     800026c:	f423 4300 	bic.w	r3, r3, #32768	; 0x8000
     8000270:	f023 0304 	bic.w	r3, r3, #4
     8000274:	f443 4300 	orr.w	r3, r3, #32768	; 0x8000
     8000278:	6013      	str	r3, [r2, #0]
     800027a:	4770      	bx	lr
     800027c:	40020004 	andmi	r0, r2, r4

My hypothesis of why the generated `OT15=` procedure blows up is because the boolean `val` passed in to the `bitops` procedures creates code that must create a mask based on a variable value.  Whereas my hand-coded `OT15=` procedure uses all constant values and one branch based on the boolean `val`.  