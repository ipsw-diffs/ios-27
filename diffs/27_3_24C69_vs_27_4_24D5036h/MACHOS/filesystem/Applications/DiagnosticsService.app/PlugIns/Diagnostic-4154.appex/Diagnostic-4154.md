## Diagnostic-4154

> `/Applications/DiagnosticsService.app/PlugIns/Diagnostic-4154.appex/Diagnostic-4154`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1374.60.29.0.0
-  __TEXT.__text: 0x7bfc
+1374.80.10.0.0
+  __TEXT.__text: 0x7dcc
   __TEXT.__auth_stubs: 0x580
-  __TEXT.__objc_stubs: 0x22e0
+  __TEXT.__objc_stubs: 0x2300
   __TEXT.__objc_methlist: 0xa6c
   __TEXT.__const: 0x138
   __TEXT.__gcc_except_tab: 0x19c
-  __TEXT.__cstring: 0x354
+  __TEXT.__cstring: 0x368
   __TEXT.__objc_classname: 0xb0
-  __TEXT.__objc_methname: 0x265b
+  __TEXT.__objc_methname: 0x2670
   __TEXT.__objc_methtype: 0x345
   __TEXT.__oslogstring: 0x1a3
   __TEXT.__unwind_info: 0x1a8
   __DATA_CONST.__const: 0x108
-  __DATA_CONST.__cfstring: 0x6a0
+  __DATA_CONST.__cfstring: 0x6c0
   __DATA_CONST.__objc_classlist: 0x20
   __DATA_CONST.__objc_protolist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x10
   __DATA_CONST.__objc_floatobj: 0x50
-  __DATA_CONST.__objc_intobj: 0x2a0
+  __DATA_CONST.__objc_intobj: 0x2b8
   __DATA_CONST.__objc_doubleobj: 0x20
   __DATA_CONST.__auth_got: 0x2d0
-  __DATA_CONST.__got: 0x140
+  __DATA_CONST.__got: 0x148
   __DATA.__objc_const: 0x1218
-  __DATA.__objc_selrefs: 0xa08
+  __DATA.__objc_selrefs: 0xa10
   __DATA.__objc_ivar: 0x124
   __DATA.__objc_data: 0x140
   __DATA.__data: 0x120

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 209
-  Symbols:   161
-  CStrings:  589
+  Symbols:   162
+  CStrings:  591
 
Symbols:
+ ___NSArray0__struct
Functions:
~ sub_1000074a4 : 936 -> 1040
~ sub_1000078cc -> sub_100007934 : 684 -> 1044
CStrings:
+ "addObjectsFromArray:"
+ "alternateUsagePairs"
```
