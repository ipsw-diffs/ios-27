## corepersonalizationd

> `/usr/libexec/corepersonalizationd`

### Sections with Same Size but Changed Content

- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift5_acfuncs`
- `__DATA.__objc_selrefs`

```diff

-5.12.0.0.0
-  __TEXT.__text: 0x53d7c
-  __TEXT.__auth_stubs: 0x2630
+5.12.0.1.0
+  __TEXT.__text: 0x54bb4
+  __TEXT.__auth_stubs: 0x2670
   __TEXT.__objc_stubs: 0x140
-  __TEXT.__const: 0x1908
-  __TEXT.__swift5_typeref: 0xac6
-  __TEXT.__swift5_capture: 0x1e8
+  __TEXT.__const: 0x19a8
+  __TEXT.__swift5_typeref: 0xb12
+  __TEXT.__swift5_capture: 0x220
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__constg_swiftt: 0x388
+  __TEXT.__constg_swiftt: 0x3d0
   __TEXT.__swift5_builtin: 0x28
-  __TEXT.__swift5_reflstr: 0x249
-  __TEXT.__swift5_fieldmd: 0x1d0
-  __TEXT.__swift5_types: 0x28
-  __TEXT.__swift_as_entry: 0x1fc
-  __TEXT.__swift_as_ret: 0x30c
-  __TEXT.__swift_as_cont: 0x52c
-  __TEXT.__objc_classname: 0x15f
-  __TEXT.__objc_methname: 0x1f1
+  __TEXT.__swift5_reflstr: 0x279
+  __TEXT.__swift5_fieldmd: 0x21c
+  __TEXT.__swift5_types: 0x2c
+  __TEXT.__swift_as_entry: 0x204
+  __TEXT.__swift_as_ret: 0x318
+  __TEXT.__swift_as_cont: 0x538
+  __TEXT.__objc_classname: 0x18f
+  __TEXT.__objc_methname: 0x241
   __TEXT.__objc_methtype: 0x1
-  __TEXT.__oslogstring: 0x12e8
-  __TEXT.__cstring: 0x59e
+  __TEXT.__cstring: 0x5ce
+  __TEXT.__oslogstring: 0x1338
   __TEXT.__swift5_proto: 0x84
   __TEXT.__swift5_protos: 0x8
   __TEXT.__swift5_assocty: 0xa0
   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_acfuncs: 0xa0
-  __TEXT.__unwind_info: 0x19c8
-  __TEXT.__eh_frame: 0x62c0
-  __DATA_CONST.__const: 0x7f8
-  __DATA_CONST.__objc_classlist: 0x30
+  __TEXT.__unwind_info: 0x1a38
+  __TEXT.__eh_frame: 0x6368
+  __DATA_CONST.__const: 0x870
+  __DATA_CONST.__objc_classlist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__auth_got: 0x1320
-  __DATA_CONST.__got: 0xc88
-  __DATA_CONST.__auth_ptr: 0x5a0
-  __DATA.__objc_const: 0x578
+  __DATA_CONST.__auth_got: 0x1340
+  __DATA_CONST.__got: 0xc90
+  __DATA_CONST.__auth_ptr: 0x5d8
+  __DATA.__objc_const: 0x668
   __DATA.__objc_selrefs: 0x50
-  __DATA.__objc_data: 0xa0
-  __DATA.__data: 0xcf0
+  __DATA.__objc_data: 0xf0
+  __DATA.__data: 0xde0
   __DATA.__bss: 0x1090
   __DATA.__common: 0x28
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation

   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftDistributed.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftSynchronization.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 1692
-  Symbols:   146
-  CStrings:  149
+  Functions: 1721
+  Symbols:   148
+  CStrings:  157
 
Symbols:
+ _swift_retain_x8
+ _xpc_transaction_exit_clean
CStrings:
+ "Action Suggestions is not active"
+ "Action Suggestions is not active, rejecting every session"
+ "Action Suggestions is now active, leaving so that the next launch serves"
+ "_TtC20corepersonalizationd12OptInWatcher"
+ "exitWhenClean"
+ "isEligible"
+ "lastRead"
+ "minimumInterval"
+ "now"
+ "rejectingListeners"
- "Action Suggestions is not active, exiting without serving"
- "unsupportedDeviceListeners"
```
