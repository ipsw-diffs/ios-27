## Diagnostic-6004

> `/Applications/DiagnosticsService.app/PlugIns/Diagnostic-6004.appex/Diagnostic-6004`

### Sections with Same Size but Changed Content

- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1374.60.29.0.0
-  __TEXT.__text: 0x14d78
-  __TEXT.__auth_stubs: 0xf40
-  __TEXT.__objc_stubs: 0xe20
-  __TEXT.__objc_methlist: 0x504
-  __TEXT.__cstring: 0xa5c
+1374.80.10.0.0
+  __TEXT.__text: 0x15624
+  __TEXT.__auth_stubs: 0xf90
+  __TEXT.__objc_stubs: 0xea0
+  __TEXT.__objc_methlist: 0x55c
+  __TEXT.__cstring: 0xa8c
   __TEXT.__objc_classname: 0x31e
-  __TEXT.__const: 0xb98
-  __TEXT.__oslogstring: 0x22e
-  __TEXT.__objc_methname: 0x1330
-  __TEXT.__objc_methtype: 0x50b
+  __TEXT.__const: 0xba8
+  __TEXT.__gcc_except_tab: 0x20
+  __TEXT.__oslogstring: 0x33e
+  __TEXT.__objc_methname: 0x1436
+  __TEXT.__objc_methtype: 0x53b
   __TEXT.__swift5_typeref: 0x1508
   __TEXT.__constg_swiftt: 0x6fc
   __TEXT.__swift5_reflstr: 0x625

   __TEXT.__swift5_capture: 0x25c
   __TEXT.__swift5_proto: 0x18
   __TEXT.__swift5_types: 0x34
-  __TEXT.__unwind_info: 0x4c8
+  __TEXT.__unwind_info: 0x508
   __TEXT.__eh_frame: 0x88
-  __DATA_CONST.__const: 0xc38
+  __DATA_CONST.__const: 0xd00
   __DATA_CONST.__cfstring: 0x3a0
   __DATA_CONST.__objc_classlist: 0x60
   __DATA_CONST.__objc_protolist: 0xc8

   __DATA_CONST.__objc_protorefs: 0x60
   __DATA_CONST.__objc_superrefs: 0x8
   __DATA_CONST.__objc_intobj: 0x48
-  __DATA_CONST.__auth_got: 0x7a8
+  __DATA_CONST.__auth_got: 0x7d8
   __DATA_CONST.__got: 0x2f8
   __DATA_CONST.__auth_ptr: 0x2e0
-  __DATA.__objc_const: 0xdb0
-  __DATA.__objc_selrefs: 0x510
-  __DATA.__objc_ivar: 0xc
+  __DATA.__objc_const: 0xe50
+  __DATA.__objc_selrefs: 0x540
+  __DATA.__objc_ivar: 0x20
   __DATA.__objc_data: 0x7f8
   __DATA.__data: 0x1160
   __DATA.__bss: 0x400

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 483
-  Symbols:   217
-  CStrings:  387
+  Functions: 499
+  Symbols:   223
+  CStrings:  407
 
Symbols:
+ __Block_object_dispose
+ __Unwind_Resume
+ ___objc_personality_v0
+ _dispatch_async
+ _dispatch_queue_create
+ _dispatch_sync
CStrings:
+ "@\"NSObject<OS_dispatch_queue>\""
+ "B"
+ "Exclaves camera pending at capture, polling until it resolves"
+ "Exclaves camera re-read: %@"
+ "Exclaves camera status at end of sensor activity: %@"
+ "Exclaves camera still pending after %.1fs, giving up polling"
+ "Q"
+ "Sensor activity ended while camera pending, doing final re-read"
+ "com.apple.Diagnostics.ExclavesStatusCapture"
+ "endSensorActivity"
+ "endSensorActivityPerformingFinalRead:"
+ "finishPendingPoll"
+ "pendingPollDeadline"
+ "pendingPollFinished"
+ "pendingPollGroup"
+ "pollPendingCamera"
+ "refreshPendingCamera"
+ "sensorActivityEnded"
+ "stateQueue"
+ "waitForExclavesPendingStatusToResolve"
```
