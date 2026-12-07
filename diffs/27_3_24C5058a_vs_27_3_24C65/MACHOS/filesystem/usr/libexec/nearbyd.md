## nearbyd

> `/usr/libexec/nearbyd`

### Sections with Same Size but Changed Content

- `__TEXT.__gcc_except_tab`
- `__TEXT.__const`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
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

   __TEXT.__auth_stubs: 0x35d0
   __TEXT.__objc_stubs: 0x19240
   __TEXT.__init_offsets: 0x70c
-  __TEXT.__objc_methlist: 0x10a14
+  __TEXT.__objc_methlist: 0x10a24
   __TEXT.__gcc_except_tab: 0x586a0
   __TEXT.__const: 0x3fc1b0
   __TEXT.__cstring: 0x3a83b
-  __TEXT.__objc_methname: 0x26f05
+  __TEXT.__objc_methname: 0x26f55
   __TEXT.__oslogstring: 0x691cd
   __TEXT.__objc_classname: 0x2486
-  __TEXT.__objc_methtype: 0x246fb
+  __TEXT.__objc_methtype: 0x2474b
   __TEXT.__ustring: 0x60
   __TEXT.__swift5_typeref: 0xcec
   __TEXT.__swift5_capture: 0xc54

   __DATA_CONST.__auth_got: 0x1b00
   __DATA_CONST.__got: 0xf48
   __DATA_CONST.__auth_ptr: 0x408
-  __DATA.__objc_const: 0x1de38
-  __DATA.__objc_selrefs: 0x79c0
+  __DATA.__objc_const: 0x1de40
+  __DATA.__objc_selrefs: 0x79c8
   __DATA.__objc_ivar: 0x1bf4
   __DATA.__objc_data: 0x5b60
   __DATA.__data: 0x49dc

   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 25051
   Symbols:   1445
-  CStrings:  20960
+  CStrings:  20963
 
CStrings:
+ "findMyAccessoryManager:didTransitionDeviceToState2:withReasons:faults:"
+ "v44@0:8@\"CLFindMyAccessoryManager\"16@\"NSUUID\"24Q32I40"
+ "v44@0:8@16@24Q32I40"
```
