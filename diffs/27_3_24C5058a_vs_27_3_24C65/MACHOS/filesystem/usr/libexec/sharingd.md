## sharingd

> `/usr/libexec/sharingd`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift_as_ret`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 2131.30.65.0.0
-  __TEXT.__text: 0x6bec88
-  __TEXT.__auth_stubs: 0xb280
+  __TEXT.__text: 0x6bf81c
+  __TEXT.__auth_stubs: 0xb270
   __TEXT.__objc_stubs: 0x37aa0
-  __TEXT.__objc_methlist: 0x1e7ec
-  __TEXT.__cstring: 0x3f761
-  __TEXT.__objc_methname: 0x4f285
+  __TEXT.__objc_methlist: 0x1e7f4
+  __TEXT.__cstring: 0x3f781
+  __TEXT.__objc_methname: 0x4f2c5
   __TEXT.__objc_classname: 0x5b57
-  __TEXT.__objc_methtype: 0xbcd2
+  __TEXT.__objc_methtype: 0xbd32
   __TEXT.__const: 0x160f8
   __TEXT.__gcc_except_tab: 0x68ec
-  __TEXT.__oslogstring: 0x3e0b8
+  __TEXT.__oslogstring: 0x3e178
   __TEXT.__ustring: 0x94
   __TEXT.__dlopen_cstrs: 0x438
   __TEXT.__swift5_typeref: 0x81c0

   __DATA_CONST.__objc_dictobj: 0x1720
   __DATA_CONST.__objc_arrayobj: 0x720
   __DATA_CONST.__objc_doubleobj: 0x20
-  __DATA_CONST.__auth_got: 0x5950
+  __DATA_CONST.__auth_got: 0x5948
   __DATA_CONST.__got: 0x3b88
   __DATA_CONST.__auth_ptr: 0x4488
-  __DATA.__objc_const: 0x38a08
-  __DATA.__objc_selrefs: 0x11228
+  __DATA.__objc_const: 0x38a10
+  __DATA.__objc_selrefs: 0x11230
   __DATA.__objc_ivar: 0x2964
   __DATA.__objc_data: 0xa3b8
   __DATA.__data: 0x14b48

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 26547
-  Symbols:   5096
-  CStrings:  27738
+  Functions: 26548
+  Symbols:   5095
+  CStrings:  27745
 
Symbols:
- _$s10Foundation4DataV15withUnsafeBytesyxxSPyq_GKXEKr0_lF
CStrings:
+ "', params='ftsType:anyToken')"
+ "Rejecting AirDrop stream header with negative declared length %ld"
+ "Rejecting truncated AirDrop stream header (%ld bytes)"
+ "SDAirDropCompressor: rejecting bogus chunk size %ld"
+ "qselect(NIL,and(pvp(PS1,CS97),pvp(nm_unknownHandle,'"
+ "simulateHardwareFault:onBeacon:disabled:completion:"
+ "text(NIL,PS33, '"
+ "v40@0:8I16@\"NSUUID\"20B28@?<v@?@\"NSError\">32"
+ "v40@0:8I16@20B28@?32"
- ", params='ftsType:anyToken')"
- "qselect(NIL,and(pvp(PS1,CS97),pvp(nm_unknownHandle,"
```
