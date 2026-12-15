## Diagnostic-4009

> `/Applications/DiagnosticsService.app/PlugIns/Diagnostic-4009.appex/Diagnostic-4009`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methtype`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1374.60.29.0.0
-  __TEXT.__text: 0x7b3c
-  __TEXT.__auth_stubs: 0x6b0
-  __TEXT.__objc_stubs: 0x1960
-  __TEXT.__objc_methlist: 0xdbc
-  __TEXT.__cstring: 0xb33
-  __TEXT.__const: 0x50
-  __TEXT.__gcc_except_tab: 0x168
+1374.80.10.0.0
+  __TEXT.__text: 0x8448
+  __TEXT.__auth_stubs: 0x6c0
+  __TEXT.__objc_stubs: 0x1a20
+  __TEXT.__objc_methlist: 0xe14
+  __TEXT.__cstring: 0xb60
+  __TEXT.__const: 0x58
+  __TEXT.__gcc_except_tab: 0x188
   __TEXT.__objc_classname: 0x153
-  __TEXT.__objc_methname: 0x1c73
+  __TEXT.__objc_methname: 0x1d62
   __TEXT.__objc_methtype: 0x777
-  __TEXT.__oslogstring: 0x46d
-  __TEXT.__unwind_info: 0x2b0
-  __DATA_CONST.__const: 0x240
+  __TEXT.__oslogstring: 0x579
+  __TEXT.__unwind_info: 0x2e8
+  __DATA_CONST.__const: 0x2e0
   __DATA_CONST.__cfstring: 0xa20
   __DATA_CONST.__objc_classlist: 0x68
   __DATA_CONST.__objc_protolist: 0x30

   __DATA_CONST.__objc_superrefs: 0x38
   __DATA_CONST.__objc_intobj: 0x1f8
   __DATA_CONST.__objc_doubleobj: 0x30
-  __DATA_CONST.__auth_got: 0x368
+  __DATA_CONST.__auth_got: 0x370
   __DATA_CONST.__got: 0x1e8
-  __DATA.__objc_const: 0x1460
-  __DATA.__objc_selrefs: 0x7a0
-  __DATA.__objc_ivar: 0xc4
+  __DATA.__objc_const: 0x1500
+  __DATA.__objc_selrefs: 0x7d0
+  __DATA.__objc_ivar: 0xd8
   __DATA.__objc_data: 0x410
   __DATA.__data: 0x300
   __DATA.__bss: 0x10

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 251
-  Symbols:   210
-  CStrings:  591
+  Functions: 267
+  Symbols:   211
+  CStrings:  608
 
Symbols:
+ _dispatch_sync
CStrings:
+ "Exclaves camera pending at capture, polling until it resolves"
+ "Exclaves camera re-read: %@"
+ "Exclaves camera status at end of sensor activity: %@"
+ "Exclaves camera still pending after %.1fs, giving up polling"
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
