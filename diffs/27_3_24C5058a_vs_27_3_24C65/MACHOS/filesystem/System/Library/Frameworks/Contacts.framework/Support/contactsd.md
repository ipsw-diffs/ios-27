## contactsd

> `/System/Library/Frameworks/Contacts.framework/Support/contactsd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 3846.300.54.0.0
-  __TEXT.__text: 0x30418
-  __TEXT.__auth_stubs: 0x1670
-  __TEXT.__objc_stubs: 0x42c0
+  __TEXT.__text: 0x30600
+  __TEXT.__auth_stubs: 0x1680
+  __TEXT.__objc_stubs: 0x4300
   __TEXT.__objc_methlist: 0x1c7c
   __TEXT.__const: 0x918
   __TEXT.__gcc_except_tab: 0x268
   __TEXT.__cstring: 0x15e2
-  __TEXT.__objc_methname: 0x5b3d
+  __TEXT.__objc_methname: 0x5b5d
   __TEXT.__oslogstring: 0x2709
   __TEXT.__objc_classname: 0x5b4
   __TEXT.__objc_methtype: 0x133f

   __TEXT.__swift_as_cont: 0x10
   __TEXT.__unwind_info: 0xb98
   __TEXT.__eh_frame: 0x5c8
-  __DATA_CONST.__const: 0x1550
+  __DATA_CONST.__const: 0x1578
   __DATA_CONST.__cfstring: 0x960
   __DATA_CONST.__objc_classlist: 0x100
   __DATA_CONST.__objc_catlist: 0x18

   __DATA_CONST.__objc_arraydata: 0x28
   __DATA_CONST.__objc_arrayobj: 0x60
   __DATA_CONST.__objc_intobj: 0x30
-  __DATA_CONST.__auth_got: 0xb48
-  __DATA_CONST.__got: 0x578
+  __DATA_CONST.__auth_got: 0xb50
+  __DATA_CONST.__got: 0x580
   __DATA_CONST.__auth_ptr: 0x168
   __DATA.__objc_const: 0x3138
-  __DATA.__objc_selrefs: 0x1600
+  __DATA.__objc_selrefs: 0x1610
   __DATA.__objc_ivar: 0x134
   __DATA.__objc_data: 0xb28
   __DATA.__data: 0xf30

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 1025
-  Symbols:   591
-  CStrings:  1389
+  Functions: 1026
+  Symbols:   593
+  CStrings:  1391
 
Symbols:
+ _CNErrorUserInfoAffectedRecordsKey
+ _objc_retain_x27
Functions:
~ sub_100006bac : 464 -> 660
+ sub_100007190
CStrings:
+ "errorWithDomain:code:userInfo:"
+ "userInfo"
```
