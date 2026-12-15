## Diagnostic-4004

> `/Applications/DiagnosticsService.app/PlugIns/Diagnostic-4004.appex/Diagnostic-4004`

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
-  __TEXT.__text: 0x1c10
-  __TEXT.__auth_stubs: 0x440
-  __TEXT.__objc_stubs: 0x640
+1374.80.10.0.0
+  __TEXT.__text: 0x1de0
+  __TEXT.__auth_stubs: 0x450
+  __TEXT.__objc_stubs: 0x680
   __TEXT.__objc_methlist: 0x2bc
   __TEXT.__const: 0x18
   __TEXT.__gcc_except_tab: 0x80
-  __TEXT.__cstring: 0xb4
-  __TEXT.__objc_methname: 0x727
+  __TEXT.__cstring: 0xc8
+  __TEXT.__objc_methname: 0x754
   __TEXT.__oslogstring: 0x172
   __TEXT.__objc_classname: 0x53
   __TEXT.__objc_methtype: 0x212
   __TEXT.__unwind_info: 0xe8
   __DATA_CONST.__const: 0x90
-  __DATA_CONST.__cfstring: 0x120
+  __DATA_CONST.__cfstring: 0x140
   __DATA_CONST.__objc_classlist: 0x10
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x8
-  __DATA_CONST.__objc_intobj: 0x168
-  __DATA_CONST.__auth_got: 0x230
-  __DATA_CONST.__got: 0x70
+  __DATA_CONST.__objc_intobj: 0x180
+  __DATA_CONST.__auth_got: 0x238
+  __DATA_CONST.__got: 0x80
   __DATA.__objc_const: 0x420
-  __DATA.__objc_selrefs: 0x260
+  __DATA.__objc_selrefs: 0x270
   __DATA.__objc_ivar: 0x20
   __DATA.__objc_data: 0xa0
   __DATA.__data: 0xc0

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 49
-  Symbols:   99
-  CStrings:  157
+  Symbols:   102
+  CStrings:  160
 
Symbols:
+ _OBJC_CLASS_$_NSArray
+ ___NSArray0__struct
+ _objc_release_x24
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
