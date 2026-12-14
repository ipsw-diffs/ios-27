## nesessionmanager

> `/usr/libexec/nesessionmanager`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__cstring`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-2365.60.13.0.1
-  __TEXT.__text: 0xb8bc8
+2365.62.1.0.0
+  __TEXT.__text: 0xb8a40
   __TEXT.__auth_stubs: 0x1e20
   __TEXT.__objc_stubs: 0x8ce0
   __TEXT.__objc_methlist: 0x3ffc
   __TEXT.__const: 0x1a8
   __TEXT.__gcc_except_tab: 0x2414
-  __TEXT.__objc_methname: 0x9e7f
+  __TEXT.__objc_methname: 0x9e60
   __TEXT.__oslogstring: 0x11be4
   __TEXT.__cstring: 0x5da8
   __TEXT.__objc_classname: 0xbc4

   __DATA_CONST.__auth_got: 0xf20
   __DATA_CONST.__got: 0x7f0
   __DATA_CONST.__auth_ptr: 0x8
-  __DATA.__objc_const: 0x8808
+  __DATA.__objc_const: 0x87e8
   __DATA.__objc_selrefs: 0x26f8
-  __DATA.__objc_ivar: 0x80c
+  __DATA.__objc_ivar: 0x808
   __DATA.__objc_data: 0x19a0
   __DATA.__data: 0x1040
   __DATA.__bss: 0x130

   - /usr/lib/libobjc.A.dylib
   Functions: 1974
   Symbols:   713
-  CStrings:  4378
+  CStrings:  4377
 
Functions:
~ sub_1000ae330 : 284 -> 264
~ sub_1000b1fb8 -> sub_1000b1fa4 : 2960 -> 2608
~ sub_1000b2d14 -> sub_1000b2ba0 : 464 -> 444
CStrings:
- "_pluginPathRulesExpandedForUID"
```
