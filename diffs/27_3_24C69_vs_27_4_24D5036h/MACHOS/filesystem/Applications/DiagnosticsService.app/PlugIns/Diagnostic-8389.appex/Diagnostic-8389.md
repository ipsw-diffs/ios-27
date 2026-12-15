## Diagnostic-8389

> `/Applications/DiagnosticsService.app/PlugIns/Diagnostic-8389.appex/Diagnostic-8389`

### Sections with Same Size but Changed Content

- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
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
-  __TEXT.__text: 0x1e094
-  __TEXT.__auth_stubs: 0xf80
-  __TEXT.__objc_stubs: 0xb60
-  __TEXT.__objc_methlist: 0x5d4
-  __TEXT.__const: 0x36e0
-  __TEXT.__cstring: 0x11cd
-  __TEXT.__oslogstring: 0x190
+1374.80.10.0.0
+  __TEXT.__text: 0x1e940
+  __TEXT.__auth_stubs: 0xfd0
+  __TEXT.__objc_stubs: 0xbe0
+  __TEXT.__objc_methlist: 0x62c
+  __TEXT.__const: 0x36f0
+  __TEXT.__gcc_except_tab: 0x20
+  __TEXT.__cstring: 0x11fd
+  __TEXT.__oslogstring: 0x29c
   __TEXT.__objc_classname: 0x1f4
-  __TEXT.__objc_methname: 0x161d
-  __TEXT.__objc_methtype: 0x86b
+  __TEXT.__objc_methname: 0x171d
+  __TEXT.__objc_methtype: 0x88b
   __TEXT.__constg_swiftt: 0xda0
   __TEXT.__swift5_typeref: 0xbd9
   __TEXT.__swift5_builtin: 0x50

   __TEXT.__swift5_capture: 0xe4
   __TEXT.__swift5_protos: 0x10
   __TEXT.__swift5_mpenum: 0x18
-  __TEXT.__unwind_info: 0x8e8
+  __TEXT.__unwind_info: 0x930
   __TEXT.__eh_frame: 0x7b0
-  __DATA_CONST.__const: 0x2128
+  __DATA_CONST.__const: 0x21f0
   __DATA_CONST.__cfstring: 0x380
   __DATA_CONST.__objc_classlist: 0x28
   __DATA_CONST.__objc_protolist: 0xf0

   __DATA_CONST.__objc_protorefs: 0x78
   __DATA_CONST.__objc_superrefs: 0x8
   __DATA_CONST.__objc_intobj: 0x48
-  __DATA_CONST.__auth_got: 0x7c8
+  __DATA_CONST.__auth_got: 0x7f8
   __DATA_CONST.__got: 0x238
   __DATA_CONST.__auth_ptr: 0x198
-  __DATA.__objc_const: 0xbf0
-  __DATA.__objc_selrefs: 0x500
-  __DATA.__objc_ivar: 0xc
+  __DATA.__objc_const: 0xc90
+  __DATA.__objc_selrefs: 0x530
+  __DATA.__objc_ivar: 0x20
   __DATA.__objc_data: 0x7e8
   __DATA.__data: 0x11f0
   __DATA.__bss: 0x6780

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 855
-  Symbols:   198
-  CStrings:  451
+  Functions: 871
+  Symbols:   204
+  CStrings:  471
 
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
