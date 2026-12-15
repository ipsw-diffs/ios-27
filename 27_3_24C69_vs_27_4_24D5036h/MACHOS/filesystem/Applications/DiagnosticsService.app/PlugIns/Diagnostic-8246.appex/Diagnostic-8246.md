## Diagnostic-8246

> `/Applications/DiagnosticsService.app/PlugIns/Diagnostic-8246.appex/Diagnostic-8246`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1374.60.29.0.0
-  __TEXT.__text: 0x5228
-  __TEXT.__auth_stubs: 0x400
-  __TEXT.__objc_stubs: 0x1900
-  __TEXT.__objc_methlist: 0x74c
-  __TEXT.__const: 0x60
-  __TEXT.__objc_methname: 0x1b5e
-  __TEXT.__cstring: 0x1d5
+1374.80.10.0.0
+  __TEXT.__text: 0x5ad4
+  __TEXT.__auth_stubs: 0x460
+  __TEXT.__objc_stubs: 0x1980
+  __TEXT.__objc_methlist: 0x7a4
+  __TEXT.__const: 0x68
+  __TEXT.__objc_methname: 0x1c55
+  __TEXT.__cstring: 0x202
   __TEXT.__objc_classname: 0xc5
-  __TEXT.__objc_methtype: 0x52e
-  __TEXT.__oslogstring: 0x52e
-  __TEXT.__unwind_info: 0x140
-  __DATA_CONST.__const: 0x130
+  __TEXT.__objc_methtype: 0x54f
+  __TEXT.__oslogstring: 0x63a
+  __TEXT.__gcc_except_tab: 0x20
+  __TEXT.__unwind_info: 0x180
+  __DATA_CONST.__const: 0x1d0
   __DATA_CONST.__cfstring: 0x4a0
   __DATA_CONST.__objc_classlist: 0x28
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x18
   __DATA_CONST.__objc_intobj: 0x108
-  __DATA_CONST.__auth_got: 0x208
+  __DATA_CONST.__auth_got: 0x240
   __DATA_CONST.__got: 0x1f0
-  __DATA.__objc_const: 0xbe8
-  __DATA.__objc_selrefs: 0x808
-  __DATA.__objc_ivar: 0x90
+  __DATA.__objc_const: 0xc88
+  __DATA.__objc_selrefs: 0x840
+  __DATA.__objc_ivar: 0xa4
   __DATA.__objc_data: 0x190
   __DATA.__data: 0x180
   - /System/Library/Frameworks/AVFoundation.framework/AVFoundation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 138
-  Symbols:   147
-  CStrings:  481
+  Functions: 154
+  Symbols:   154
+  CStrings:  500
 
Symbols:
+ __Block_object_dispose
+ __Unwind_Resume
+ ___objc_personality_v0
+ _dispatch_async
+ _dispatch_queue_create
+ _dispatch_sync
+ _objc_release_x9
CStrings:
+ "@\"NSObject<OS_dispatch_queue>\""
+ "Exclaves camera pending at capture, polling until it resolves"
+ "Exclaves camera re-read: %@"
+ "Exclaves camera status at end of sensor activity: %@"
+ "Exclaves camera still pending after %.1fs, giving up polling"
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
