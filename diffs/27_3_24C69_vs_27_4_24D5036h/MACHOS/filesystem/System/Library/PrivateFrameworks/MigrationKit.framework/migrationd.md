## migrationd

> `/System/Library/PrivateFrameworks/MigrationKit.framework/migrationd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__swift5_entry`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_fieldmd`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_protos`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`

```diff

-1446.60.5.0.0
-  __TEXT.__text: 0x1dd48
+1446.80.5.0.0
+  __TEXT.__text: 0x1eb38
   __TEXT.__auth_stubs: 0x1260
   __TEXT.__objc_stubs: 0x460
   __TEXT.__objc_methlist: 0x464
-  __TEXT.__cstring: 0x53c
+  __TEXT.__cstring: 0x59c
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__swift5_typeref: 0x4c5
-  __TEXT.__const: 0x6ca
-  __TEXT.__swift5_capture: 0x440
-  __TEXT.__oslogstring: 0xa14
+  __TEXT.__swift5_typeref: 0x4dd
+  __TEXT.__const: 0x6da
+  __TEXT.__swift5_capture: 0x444
+  __TEXT.__oslogstring: 0xb54
   __TEXT.__constg_swiftt: 0x204
   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_reflstr: 0x137

   __TEXT.__objc_classname: 0x11f
   __TEXT.__objc_methname: 0xb05
   __TEXT.__objc_methtype: 0x5ab
-  __TEXT.__swift_as_entry: 0xac
-  __TEXT.__swift_as_ret: 0xb4
-  __TEXT.__swift_as_cont: 0x1e0
+  __TEXT.__swift_as_entry: 0xb0
+  __TEXT.__swift_as_ret: 0xbc
+  __TEXT.__swift_as_cont: 0x1dc
   __TEXT.__swift5_assocty: 0x48
   __TEXT.__swift5_proto: 0xc
   __TEXT.__swift5_protos: 0xc
-  __TEXT.__unwind_info: 0x830
-  __TEXT.__eh_frame: 0x1700
+  __TEXT.__unwind_info: 0x850
+  __TEXT.__eh_frame: 0x1798
   __DATA_CONST.__const: 0x8f0
   __DATA_CONST.__objc_classlist: 0x18
   __DATA_CONST.__objc_protolist: 0x50

   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__auth_got: 0x938
   __DATA_CONST.__got: 0x430
-  __DATA_CONST.__auth_ptr: 0x1d8
+  __DATA_CONST.__auth_ptr: 0x1e0
   __DATA.__objc_const: 0x728
   __DATA.__objc_selrefs: 0x2b8
   __DATA.__objc_data: 0x188
-  __DATA.__data: 0x5f0
+  __DATA.__data: 0x600
   __DATA.__bss: 0x180
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation
   - /System/Library/Frameworks/CoreTelephony.framework/CoreTelephony

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 474
-  Symbols:   499
-  CStrings:  256
+  Functions: 476
+  Symbols:   500
+  CStrings:  262
 
Symbols:
+ _$ss6UInt64VMn
CStrings:
+ "a newer request owns the flush after the exported line went cold. request=%{public}llu"
+ "data transfer completion"
+ "eSIM session end"
+ "invalidating stale iMessage registration after the exported line went cold. request=%{public}llu"
+ "invalidating stale iMessage registration at once. request=%{public}llu"
+ "received an iMessage registration flush request. trigger=%{public}s, request=%{public}llu"
+ "standalone eSIM session end"
+ "the exported line never went cold; skipping the after-line-cold flush. request=%{public}llu"
- "invalidating stale iMessage registration after the exported line went cold"
- "the exported line never went cold; leaving the iMessage registration alone"
```
