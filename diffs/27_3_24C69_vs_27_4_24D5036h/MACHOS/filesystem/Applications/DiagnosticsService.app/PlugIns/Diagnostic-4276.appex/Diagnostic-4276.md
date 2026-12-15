## Diagnostic-4276

> `/Applications/DiagnosticsService.app/PlugIns/Diagnostic-4276.appex/Diagnostic-4276`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1374.60.29.0.0
-  __TEXT.__text: 0x5988
-  __TEXT.__auth_stubs: 0x660
-  __TEXT.__objc_stubs: 0x1760
+1374.80.10.0.0
+  __TEXT.__text: 0x5b58
+  __TEXT.__auth_stubs: 0x650
+  __TEXT.__objc_stubs: 0x17a0
   __TEXT.__objc_methlist: 0x98c
-  __TEXT.__cstring: 0x346
-  __TEXT.__objc_methname: 0x198e
+  __TEXT.__cstring: 0x35a
+  __TEXT.__objc_methname: 0x19bb
   __TEXT.__objc_classname: 0xed
   __TEXT.__objc_methtype: 0x520
   __TEXT.__const: 0x38

   __TEXT.__oslogstring: 0x323
   __TEXT.__unwind_info: 0x230
   __DATA_CONST.__const: 0x1d0
-  __DATA_CONST.__cfstring: 0x480
+  __DATA_CONST.__cfstring: 0x4a0
   __DATA_CONST.__objc_classlist: 0x38
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x28
-  __DATA_CONST.__objc_intobj: 0x1b0
+  __DATA_CONST.__objc_intobj: 0x1c8
   __DATA_CONST.__objc_arraydata: 0x40
   __DATA_CONST.__objc_dictobj: 0x78
   __DATA_CONST.__objc_doubleobj: 0x70
-  __DATA_CONST.__auth_got: 0x340
-  __DATA_CONST.__got: 0x108
+  __DATA_CONST.__auth_got: 0x338
+  __DATA_CONST.__got: 0x118
   __DATA.__objc_const: 0xef8
-  __DATA.__objc_selrefs: 0x780
+  __DATA.__objc_selrefs: 0x790
   __DATA.__objc_ivar: 0xa8
   __DATA.__objc_data: 0x230
   __DATA.__data: 0x180

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 204
-  Symbols:   166
-  CStrings:  471
+  Symbols:   167
+  CStrings:  474
 
Symbols:
+ _OBJC_CLASS_$_NSArray
+ ___NSArray0__struct
- _objc_retain_x23
Functions:
~ sub_10000504c : 936 -> 1040
~ sub_100005474 -> sub_1000054dc : 684 -> 1044
CStrings:
+ "addObjectsFromArray:"
+ "alternateUsagePairs"
+ "arrayWithObjects:count:"
```
