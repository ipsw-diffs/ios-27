## Diagnostic-4153

> `/Applications/DiagnosticsService.app/PlugIns/Diagnostic-4153.appex/Diagnostic-4153`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1374.60.29.0.0
-  __TEXT.__text: 0x9268
-  __TEXT.__auth_stubs: 0x4b0
-  __TEXT.__objc_stubs: 0x2820
-  __TEXT.__objc_methlist: 0xcf0
-  __TEXT.__const: 0x78
-  __TEXT.__cstring: 0x3e2
-  __TEXT.__oslogstring: 0x3be
+1374.80.10.0.0
+  __TEXT.__text: 0x9b2c
+  __TEXT.__auth_stubs: 0x4f0
+  __TEXT.__objc_stubs: 0x28c0
+  __TEXT.__objc_methlist: 0xd48
+  __TEXT.__const: 0x80
+  __TEXT.__gcc_except_tab: 0x84
+  __TEXT.__cstring: 0x40f
+  __TEXT.__oslogstring: 0x4ca
   __TEXT.__objc_classname: 0x14a
-  __TEXT.__objc_methname: 0x3142
-  __TEXT.__objc_methtype: 0xd57
-  __TEXT.__gcc_except_tab: 0x64
-  __TEXT.__unwind_info: 0x1e8
-  __DATA_CONST.__const: 0x1e8
+  __TEXT.__objc_methname: 0x3239
+  __TEXT.__objc_methtype: 0xd78
+  __TEXT.__unwind_info: 0x220
+  __DATA_CONST.__const: 0x288
   __DATA_CONST.__cfstring: 0x900
   __DATA_CONST.__objc_classlist: 0x38
   __DATA_CONST.__objc_protolist: 0x38

   __DATA_CONST.__objc_arraydata: 0x40
   __DATA_CONST.__objc_dictobj: 0xa0
   __DATA_CONST.__objc_doubleobj: 0x20
-  __DATA_CONST.__auth_got: 0x268
+  __DATA_CONST.__auth_got: 0x288
   __DATA_CONST.__got: 0x208
-  __DATA.__objc_const: 0x1358
-  __DATA.__objc_selrefs: 0xd30
-  __DATA.__objc_ivar: 0xf4
+  __DATA.__objc_const: 0x13f8
+  __DATA.__objc_selrefs: 0xd68
+  __DATA.__objc_ivar: 0x108
   __DATA.__objc_data: 0x230
   __DATA.__data: 0x2a0
   - /System/Library/Frameworks/AVFoundation.framework/AVFoundation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 221
-  Symbols:   185
-  CStrings:  771
+  Functions: 237
+  Symbols:   189
+  CStrings:  791
 
Symbols:
+ __Block_object_dispose
+ _dispatch_queue_create
+ _dispatch_sync
+ _objc_release_x9
CStrings:
+ "@\"NSObject<OS_dispatch_queue>\""
+ "Exclaves camera pending at capture, polling until it resolves"
+ "Exclaves camera re-read: %@"
+ "Exclaves camera status at end of sensor activity: %@"
+ "Exclaves camera still pending after %.1fs, giving up polling"
+ "Q"
+ "Sensor activity ended while camera pending, doing final re-read"
+ "com.apple.Diagnostics.ExclavesStatusCapture"
+ "dealloc"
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
