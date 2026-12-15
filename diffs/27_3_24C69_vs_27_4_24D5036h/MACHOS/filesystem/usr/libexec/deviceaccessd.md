## deviceaccessd

> `/usr/libexec/deviceaccessd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-2702.8.1.1.0
-  __TEXT.__text: 0x9bbdc
+2703.1.0.0.0
+  __TEXT.__text: 0x9baf4
   __TEXT.__auth_stubs: 0x22b0
-  __TEXT.__objc_stubs: 0x8960
+  __TEXT.__objc_stubs: 0x8920
   __TEXT.__objc_methlist: 0x2920
-  __TEXT.__const: 0x1d78
-  __TEXT.__cstring: 0x16f64
+  __TEXT.__const: 0x1d68
+  __TEXT.__cstring: 0x16f24
   __TEXT.__objc_classname: 0x3f5
   __TEXT.__objc_methtype: 0x1bda
   __TEXT.__gcc_except_tab: 0x4980
-  __TEXT.__objc_methname: 0xae9f
+  __TEXT.__objc_methname: 0xae4f
   __TEXT.__dlopen_cstrs: 0x62
   __TEXT.__swift5_typeref: 0x9ee
   __TEXT.__swift5_fieldmd: 0x490

   __TEXT.__unwind_info: 0x1b70
   __TEXT.__eh_frame: 0x10a0
   __DATA_CONST.__const: 0x2980
-  __DATA_CONST.__cfstring: 0x2340
+  __DATA_CONST.__cfstring: 0x2320
   __DATA_CONST.__objc_classlist: 0xa0
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x78

   __DATA_CONST.__auth_got: 0x1168
   __DATA_CONST.__got: 0x8e8
   __DATA_CONST.__auth_ptr: 0x2b8
-  __DATA.__objc_const: 0x3778
-  __DATA.__objc_selrefs: 0x29d8
-  __DATA.__objc_ivar: 0x310
+  __DATA.__objc_const: 0x3758
+  __DATA.__objc_selrefs: 0x29c8
+  __DATA.__objc_ivar: 0x30c
   __DATA.__objc_data: 0x8c0
   __DATA.__data: 0x13e8
   __DATA.__bss: 0xec8

   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 2595
   Symbols:   921
-  CStrings:  4221
+  CStrings:  4216
 
Functions:
~ sub_1000060c8 : 1700 -> 1708
~ sub_100009f48 -> sub_100009f50 : 3184 -> 3024
~ sub_100023798 -> sub_100023700 : 400 -> 364
~ sub_100029e34 -> sub_100029d78 : 3744 -> 3700
CStrings:
- "CheckAppSessionAccessSeconds: %f -> %f"
- "_prefCheckAppSessionAccessSeconds"
- "checkAppSessionAccessSeconds"
- "endTime"
- "setEndTime:"
```
