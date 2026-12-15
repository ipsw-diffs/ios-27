## CoreBrightness

> `/System/Library/PrivateFrameworks/CoreBrightness.framework/CoreBrightness`

```diff

-2300.60.34.0.2
-  __TEXT.__text: 0x1898d4
-  __TEXT.__objc_methlist: 0xe390
-  __TEXT.__cstring: 0xd83a
-  __TEXT.__const: 0x1bbe8
-  __TEXT.__oslogstring: 0x1c2dd
-  __TEXT.__gcc_except_tab: 0x2ac8
+2300.80.9.0.0
+  __TEXT.__text: 0x18c058
+  __TEXT.__objc_methlist: 0xe480
+  __TEXT.__cstring: 0xd87a
+  __TEXT.__const: 0x1bc08
+  __TEXT.__oslogstring: 0x1c70d
+  __TEXT.__gcc_except_tab: 0x2ad4
   __TEXT.__dlopen_cstrs: 0x218
   __TEXT.__swift5_typeref: 0xf8c
   __TEXT.__constg_swiftt: 0xd88

   __TEXT.__swift5_protos: 0x8
   __TEXT.__swift5_capture: 0x3e0
   __TEXT.__swift5_mpenum: 0x28
-  __TEXT.__unwind_info: 0x5bb0
+  __TEXT.__unwind_info: 0x5bf8
   __TEXT.__eh_frame: 0xc40
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x3438
+  __DATA_CONST.__const: 0x34c8
   __DATA_CONST.__objc_classlist: 0x7c8
   __DATA_CONST.__objc_catlist: 0x20
   __DATA_CONST.__objc_protolist: 0x3b0
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x10
-  __DATA_CONST.__objc_selrefs: 0x5fa0
+  __DATA_CONST.__objc_selrefs: 0x6040
   __DATA_CONST.__objc_protorefs: 0x158
   __DATA_CONST.__objc_superrefs: 0x658
   __DATA_CONST.__objc_arraydata: 0xdc0
-  __DATA_CONST.__got: 0x820
+  __DATA_CONST.__got: 0x830
   __AUTH_CONST.__const: 0x40b8
-  __AUTH_CONST.__cfstring: 0xf320
-  __AUTH_CONST.__objc_const: 0x3a5e0
+  __AUTH_CONST.__cfstring: 0xf360
+  __AUTH_CONST.__objc_const: 0x3a800
   __AUTH_CONST.__weak_auth_got: 0x28
   __AUTH_CONST.__objc_arrayobj: 0x468
   __AUTH_CONST.__objc_doubleobj: 0x80

   __AUTH_CONST.__auth_got: 0x1430
   __AUTH.__objc_data: 0x2f00
   __AUTH.__data: 0x7d8
-  __DATA.__objc_ivar: 0x1964
+  __DATA.__objc_ivar: 0x19a8
   __DATA.__data: 0x352a8
-  __DATA.__bss: 0x6b80
+  __DATA.__bss: 0x6b70
   __DATA.__common: 0x10
   __DATA_DIRTY.__objc_data: 0x2238
   __DATA_DIRTY.__data: 0x4e8

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 9380
-  Symbols:   10991
-  CStrings:  5057
+  Functions: 9412
+  Symbols:   11043
+  CStrings:  5083
 
Symbols:
+ +[CBDisplayModuleExtGeneric newTransferQueueForDisplayId:]
+ -[CBDisplayContaineriOS handleExtGenericServiceTerminated]
+ -[CBDisplayContaineriOS retireExtGenericModule]
+ -[CBDisplayModuleExtGeneric .cxx_construct]
+ -[CBDisplayModuleExtGeneric beginFirstReadAfter:]
+ -[CBDisplayModuleExtGeneric dropTransfers]
+ -[CBDisplayModuleExtGeneric extendReplyWait]
+ -[CBDisplayModuleExtGeneric flushPendingWrite]
+ -[CBDisplayModuleExtGeneric handleLateProbe:attempt:]
+ -[CBDisplayModuleExtGeneric handleWriteResult:level:]
+ -[CBDisplayModuleExtGeneric initWithService:andQueue:andTransferQueue:andDisplayId:]
+ -[CBDisplayModuleExtGeneric rampBrightness:]
+ -[CBDisplayModuleExtGeneric replyWait]
+ -[CBDisplayModuleExtGeneric restartFirstReadWithReason:after:]
+ -[CBDisplayModuleExtGeneric sendBrightnessUpdate]
+ -[CBDisplayModuleExtGeneric setWriteGap:]
+ -[CBDisplayModuleExtGeneric sloperRampLevelAt:]
+ -[CBDisplayModuleExtGeneric stepSloperRamp]
+ -[CBDisplayModuleExtGeneric widenWriteGapAfter:ret:]
+ -[CBIOAVServiceLookup handleServiceTerminated]
+ -[CBIOAVServiceLookup initWithVendorId:productId:serialNumber:displayId:queue:]
+ -[CBIOAVServiceLookup registerTerminationBlock:]
+ GCC_except_table67
+ _OBJC_IVAR_$_CBDisplayContaineriOS._extGenericTransferQueue
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._brightnessSetByUser
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._busyPauseUsed
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._generation
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._linkWaitStart
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._pendingLevel
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._refusedAttempts
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._relayReplyWait
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._reprobing
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._sloperRamp
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._sloperRampCount
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._transferQueue
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._writeFailures
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._writeGap
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._writeInFlight
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._writesPaused
+ _OBJC_IVAR_$_CBIOAVServiceLookup._terminationBlock
+ _OBJC_IVAR_$_CBIOAVServiceLookup._terminationNotification
+ __OBJC_$_CLASS_METHODS_CBDisplayModuleExtGeneric
+ __ZL11kCommandGap
+ __ZL11readControlP13__IOAVServicehNSt3__16chrono8durationIdNS1_5ratioILl1ELl1000EEEEEPU19objcproto9OS_os_log8NSObject
+ __ZL15kRefusedBackoff
+ __ZL18readResultToString10ReadResult
+ ___43-[CBDisplayModuleExtGeneric stepSloperRamp]_block_invoke
+ ___46-[CBDisplayModuleExtGeneric flushPendingWrite]_block_invoke
+ ___46-[CBDisplayModuleExtGeneric flushPendingWrite]_block_invoke_2
+ ___52-[CBDisplayModuleExtGeneric probeBrightnessAttempt:]_block_invoke_2
+ ___52-[CBDisplayModuleExtGeneric probeBrightnessAttempt:]_block_invoke_3
+ ___53-[CBDisplayModuleExtGeneric handleWriteResult:level:]_block_invoke
+ ___block_descriptor_40_e8_32w_e5_v8?0lw32l8
+ ___block_descriptor_54_e8_32o_e5_v8?0ls32l8
+ ___block_descriptor_74_e8_32o40o_e5_v8?0ls32l8s40l8
+ ___block_descriptor_76_e8_32o40o_e5_v8?0ls32l8s40l8
+ _kCADisplayModeSDR
+ _serviceInterestCallback
- -[CBDisplayModuleExtGeneric initWithService:andQueue:andDisplayId:]
- -[CBDisplayModuleExtGeneric writeControl:value:]
- -[CBIOAVServiceLookup initWithVendorId:productId:serialNumber:queue:]
- _OBJC_IVAR_$_CBDisplayModuleExtGeneric._firstReadGeneration
- __ZL11readControlP13__IOAVServicehPU19objcproto9OS_os_log8NSObject
- ___block_descriptor_65_e8_32o40o_e5_v8?0ls32l8s40l8
CStrings:
+ "AUX NACK"
+ "AUX defer"
+ "CBDisplayModuleExtGeneric"
+ "CBIOAVServiceLookup"
+ "ExtGeneric: display in %{public}@ mode for displayID=%u, not offering brightness control"
+ "ExtGeneric: service terminated for displayID=%u, retiring module"
+ "ExtGenericWriteGap"
+ "I2C NACK"
+ "I2C defer"
+ "WriteGapMs"
+ "already tracking a matched IOAVService, skipping"
+ "bad checksum"
+ "content protection"
+ "display %u: %.0f ms since the first read, reading without checking %{public}s"
+ "display %u: %{public}s capped at %.0f ms"
+ "display %u: %{public}s must be a number of ms >= 0"
+ "display %u: %{public}s, probing brightness control again in %.0f ms"
+ "display %u: null message, reads now wait %.0f ms for the reply"
+ "display %u: read control attempt %u: %{public}s (%{public}s 0x%08x), display busy, retrying in %.0f ms"
+ "display %u: write control 0x%02x failed: %{public}s 0x%08x, level %u, brightness control off until reconnect"
+ "display %u: write control 0x%02x failed: %{public}s 0x%08x, level %u, failure %u/%u"
+ "display %u: write failed (%{public}s), writes now %.0f ms apart, were %.0f ms"
+ "display %u: writes %.0f ms apart, were %.0f ms"
+ "display busy"
+ "failed to watch the matched IOAVService for termination (0x%x), skipping"
+ "late probe gave up after %u attempts: %{public}s (%{public}s 0x%08x)"
+ "late probe: attempt %u cur=%u -> %.3f"
+ "matched IOAVService terminated for display ven=0x%04llx prod=0x%04llx"
+ "null message"
+ "rampBrightness: rejecting non-finite value"
+ "rampBrightness: slider=%.3f -> %.3f, level %.1f -> %.1f over %.0f ms"
+ "read control 0x%02x: bad checksum %{public}.*P"
+ "restarted"
+ "the link"
+ "unsupported"
+ "write failures"
- "NACK"
- "com.apple.CoreBrightness.CBDisplayModuleExtGeneric"
- "com.apple.CoreBrightness.CBIOAVServiceLookup"
- "com.apple.CoreBrightness.ExtGeneric"
- "defer"
- "display %u: %.0f ms since start, reading without checking the link"
- "display %u: write control 0x%02x failed: %{public}s 0x%08x, level %u"
- "late probe gave up after %d attempts"
- "late probe: attempt %d cur=%u -> %.3f"
- "writeControl: opcode=0x%02x value=%u (avService=%p)"
```
