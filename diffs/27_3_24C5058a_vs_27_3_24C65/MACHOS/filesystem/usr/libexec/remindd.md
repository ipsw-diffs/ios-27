## remindd

> `/usr/libexec/remindd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_entry`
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
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 4112.0.0.0.0
-  __TEXT.__text: 0x82d280
+  __TEXT.__text: 0x82d364
   __TEXT.__auth_stubs: 0x8d30
-  __TEXT.__objc_stubs: 0x1bfa0
+  __TEXT.__objc_stubs: 0x1bfc0
   __TEXT.__objc_methlist: 0xacc0
   __TEXT.__const: 0x29908
-  __TEXT.__objc_methname: 0x28971
+  __TEXT.__objc_methname: 0x28981
   __TEXT.__objc_classname: 0x63f6
   __TEXT.__cstring: 0x18f07
   __TEXT.__objc_methtype: 0x4377
   __TEXT.__gcc_except_tab: 0x213c
-  __TEXT.__oslogstring: 0x629e0
+  __TEXT.__oslogstring: 0x62a20
   __TEXT.__swift5_entry: 0x8
   __TEXT.__swift5_typeref: 0x14666
   __TEXT.__swift5_fieldmd: 0xa8c0

   __DATA_CONST.__got: 0x35b0
   __DATA_CONST.__auth_ptr: 0x28f0
   __DATA.__objc_const: 0x1dfe8
-  __DATA.__objc_selrefs: 0x7dd8
+  __DATA.__objc_selrefs: 0x7de0
   __DATA.__objc_ivar: 0x490
   __DATA.__objc_data: 0x87e8
   __DATA.__data: 0x1f710

   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 22987
   Symbols:   4307
-  CStrings:  11922
+  CStrings:  11924
 
Functions:
~ sub_100113f10 : 404 -> 416
~ sub_1001140a4 -> sub_1001140b0 : 1156 -> 1372
CStrings:
+ "RDFeedbackProvider: Survey is not enabled for non-seed builds."
+ "enableGroceryFeedbackSurvey"
```
