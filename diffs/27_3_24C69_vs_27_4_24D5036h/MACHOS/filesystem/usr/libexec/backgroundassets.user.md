## backgroundassets.user

> `/usr/libexec/backgroundassets.user`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__cstring`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_proto`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-279.60.2.0.0
-  __TEXT.__text: 0x5af70
+279.80.2.0.0
+  __TEXT.__text: 0x5aee0
   __TEXT.__auth_stubs: 0x1960
   __TEXT.__objc_stubs: 0x7840
   __TEXT.__objc_methlist: 0x3534
   __TEXT.__const: 0x1ae8
   __TEXT.__objc_classname: 0x84e
   __TEXT.__objc_methtype: 0x19a2
-  __TEXT.__oslogstring: 0x6f94
+  __TEXT.__oslogstring: 0x7014
   __TEXT.__cstring: 0x4230
   __TEXT.__objc_methname: 0x9cce
   __TEXT.__gcc_except_tab: 0x14fc

   __TEXT.__swift5_assocty: 0xf0
   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_capture: 0x100
-  __TEXT.__unwind_info: 0x1460
+  __TEXT.__unwind_info: 0x1468
   __TEXT.__eh_frame: 0x558
   __DATA_CONST.__const: 0x1f20
   __DATA_CONST.__cfstring: 0x2520

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 1952
+  Functions: 1955
   Symbols:   703
-  CStrings:  2619
+  CStrings:  2621
 
Symbols:
+ _ffsctl
- _fsctl
CStrings:
+ "BAMarkFilePurgeableForCaller: failed to open %s: %{darwin.errno}d"
+ "BAMarkFilePurgeableForCaller: refusing %s: %{darwin.errno}d"
+ "BAMarkFilePurgeableForCaller: sandbox_check_by_audit_token denied write access to %s"
- "BACallerHasFileAccessForURL: sandbox_check_by_audit_token denied write access to %s"
```
