## Diagnostic-8079

> `/Applications/DiagnosticsService.app/PlugIns/Diagnostic-8079.appex/Diagnostic-8079`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1374.60.29.0.0
-  __TEXT.__text: 0x8c7c
-  __TEXT.__auth_stubs: 0x550
-  __TEXT.__objc_stubs: 0x2420
-  __TEXT.__objc_methlist: 0xb94
-  __TEXT.__cstring: 0x6e3
-  __TEXT.__objc_methname: 0x2936
+1374.80.10.0.0
+  __TEXT.__text: 0x9528
+  __TEXT.__auth_stubs: 0x570
+  __TEXT.__objc_stubs: 0x24a0
+  __TEXT.__objc_methlist: 0xbec
+  __TEXT.__cstring: 0x712
+  __TEXT.__objc_methname: 0x2a2d
   __TEXT.__objc_classname: 0x1a0
-  __TEXT.__objc_methtype: 0x36f
+  __TEXT.__objc_methtype: 0x390
   __TEXT.__const: 0x90
-  __TEXT.__gcc_except_tab: 0x118
-  __TEXT.__oslogstring: 0xbf8
-  __TEXT.__unwind_info: 0x220
-  __DATA_CONST.__const: 0x260
+  __TEXT.__gcc_except_tab: 0x138
+  __TEXT.__oslogstring: 0xd04
+  __TEXT.__unwind_info: 0x258
+  __DATA_CONST.__const: 0x2b0
   __DATA_CONST.__cfstring: 0xca0
   __DATA_CONST.__objc_classlist: 0x88
   __DATA_CONST.__objc_protolist: 0x20

   __DATA_CONST.__objc_floatobj: 0x20
   __DATA_CONST.__objc_arraydata: 0x10
   __DATA_CONST.__objc_dictobj: 0x28
-  __DATA_CONST.__auth_got: 0x2b8
+  __DATA_CONST.__auth_got: 0x2c8
   __DATA_CONST.__got: 0x170
-  __DATA.__objc_const: 0x1938
-  __DATA.__objc_selrefs: 0xa40
-  __DATA.__objc_ivar: 0x114
+  __DATA.__objc_const: 0x19d8
+  __DATA.__objc_selrefs: 0xa78
+  __DATA.__objc_ivar: 0x128
   __DATA.__objc_data: 0x550
   __DATA.__data: 0x180
   __DATA.__bss: 0x4

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 238
-  Symbols:   185
-  CStrings:  703
+  Functions: 254
+  Symbols:   187
+  CStrings:  722
 
Symbols:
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
