## Diagnostic-4005

> `/Applications/DiagnosticsService.app/PlugIns/Diagnostic-4005.appex/Diagnostic-4005`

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
-  __TEXT.__text: 0x1fa4
+1374.80.10.0.0
+  __TEXT.__text: 0x2174
   __TEXT.__auth_stubs: 0x480
-  __TEXT.__objc_stubs: 0x740
+  __TEXT.__objc_stubs: 0x780
   __TEXT.__objc_methlist: 0x36c
   __TEXT.__const: 0x20
   __TEXT.__gcc_except_tab: 0x80
-  __TEXT.__cstring: 0xe3
-  __TEXT.__objc_methname: 0x888
+  __TEXT.__cstring: 0xf7
+  __TEXT.__objc_methname: 0x8b5
   __TEXT.__oslogstring: 0x1b9
   __TEXT.__objc_classname: 0x88
   __TEXT.__objc_methtype: 0x266
   __TEXT.__unwind_info: 0x100
   __DATA_CONST.__const: 0xa0
-  __DATA_CONST.__cfstring: 0x1c0
+  __DATA_CONST.__cfstring: 0x1e0
   __DATA_CONST.__objc_classlist: 0x18
   __DATA_CONST.__objc_protolist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x8
-  __DATA_CONST.__objc_intobj: 0x168
+  __DATA_CONST.__objc_intobj: 0x180
   __DATA_CONST.__auth_got: 0x250
-  __DATA_CONST.__got: 0x70
+  __DATA_CONST.__got: 0x80
   __DATA.__objc_const: 0x5a8
-  __DATA.__objc_selrefs: 0x2b8
+  __DATA.__objc_selrefs: 0x2c8
   __DATA.__objc_ivar: 0x28
   __DATA.__objc_data: 0xf0
   __DATA.__data: 0x120

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 60
-  Symbols:   107
-  CStrings:  183
+  Symbols:   109
+  CStrings:  186
 
Symbols:
+ _OBJC_CLASS_$_NSArray
+ ___NSArray0__struct
+ _objc_retain_x8
- _objc_retain_x23
Functions:
~ sub_100000e20 : 936 -> 1040
~ sub_100001248 -> sub_1000012b0 : 684 -> 1044
CStrings:
+ "addObjectsFromArray:"
+ "alternateUsagePairs"
+ "arrayWithObjects:count:"
```
