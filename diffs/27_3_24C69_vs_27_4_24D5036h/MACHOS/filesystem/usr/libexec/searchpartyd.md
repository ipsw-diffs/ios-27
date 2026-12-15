## searchpartyd

> `/usr/libexec/searchpartyd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_acfuncs`
- `__TEXT.__swift5_entry`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-449.32.9.13.10
-  __TEXT.__text: 0x1bbb138
-  __TEXT.__auth_stubs: 0xb6b0
+449.32.9.13.11
+  __TEXT.__text: 0x1bbb598
+  __TEXT.__auth_stubs: 0xb6d0
   __TEXT.__objc_stubs: 0x8a80
   __TEXT.__objc_methlist: 0x4bb4
-  __TEXT.__objc_methname: 0x1ba28
-  __TEXT.__cstring: 0x3605c
+  __TEXT.__objc_methname: 0x1ba08
+  __TEXT.__cstring: 0x3608c
   __TEXT.__objc_classname: 0x51c0
   __TEXT.__objc_methtype: 0x5e5e
-  __TEXT.__oslogstring: 0x59a0e
-  __TEXT.__const: 0xa6258
+  __TEXT.__oslogstring: 0x59a9e
+  __TEXT.__const: 0xa6268
   __TEXT.__swift5_typeref: 0x28c2d
   __TEXT.__constg_swiftt: 0x25f28
   __TEXT.__swift5_reflstr: 0x2a581

   __TEXT.__swift5_acfuncs: 0x49c
   __TEXT.__swift5_mpenum: 0xa80
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__unwind_info: 0x53d68
+  __TEXT.__unwind_info: 0x53d78
   __TEXT.__eh_frame: 0x113e4c
   __DATA_CONST.__const: 0x7a958
   __DATA_CONST.__cfstring: 0xa0

   __DATA_CONST.__objc_protorefs: 0x1e8
   __DATA_CONST.__objc_superrefs: 0x38
   __DATA_CONST.__linkguard: 0x15
-  __DATA_CONST.__auth_got: 0x5b60
+  __DATA_CONST.__auth_got: 0x5b70
   __DATA_CONST.__got: 0x4548
   __DATA_CONST.__auth_ptr: 0x5708
   __DATA.__objc_const: 0x21118
-  __DATA.__objc_selrefs: 0x3a88
+  __DATA.__objc_selrefs: 0x3a80
   __DATA.__objc_ivar: 0x174
   __DATA.__objc_data: 0x4b98
   __DATA.__data: 0x4ae10

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 74509
-  Symbols:   5822
-  CStrings:  15274
+  Functions: 74510
+  Symbols:   5824
+  CStrings:  15276
 
Symbols:
+ _$s11SwiftSQLite10ConnectionC6scalaryAA7Binding_pSgSS_AFdtKF
+ _$s13FindMyStorage14ConnectionPairC04readD011SwiftSQLite0D0Cvg
CStrings:
+ "Read connection schema refresh failed, database becomes available anyway: %{public}@"
+ "Read connection schema refreshed"
+ "SELECT count(*) FROM sqlite_schema"
- "findMyAccessoryManager:didDisableDevice:withReasons:faults:"
```
