## Diagnostic-3939

> `/Applications/DiagnosticsService.app/PlugIns/Diagnostic-3939.appex/Diagnostic-3939`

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
-  __TEXT.__text: 0x7a7c
-  __TEXT.__auth_stubs: 0x5b0
-  __TEXT.__objc_stubs: 0x19a0
+1374.80.10.0.0
+  __TEXT.__text: 0x7c4c
+  __TEXT.__auth_stubs: 0x5a0
+  __TEXT.__objc_stubs: 0x19c0
   __TEXT.__objc_methlist: 0xaac
   __TEXT.__const: 0x40
   __TEXT.__gcc_except_tab: 0x2ec
-  __TEXT.__cstring: 0x359
-  __TEXT.__objc_methname: 0x1f39
+  __TEXT.__cstring: 0x36d
+  __TEXT.__objc_methname: 0x1f4e
   __TEXT.__oslogstring: 0x44f
   __TEXT.__objc_classname: 0x19f
   __TEXT.__objc_methtype: 0x5aa
   __TEXT.__unwind_info: 0x258
   __DATA_CONST.__const: 0x300
-  __DATA_CONST.__cfstring: 0x860
+  __DATA_CONST.__cfstring: 0x880
   __DATA_CONST.__objc_classlist: 0x88
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x70
-  __DATA_CONST.__objc_intobj: 0x2b8
+  __DATA_CONST.__objc_intobj: 0x2d0
   __DATA_CONST.__objc_doubleobj: 0x70
-  __DATA_CONST.__auth_got: 0x2e8
-  __DATA_CONST.__got: 0x148
+  __DATA_CONST.__auth_got: 0x2e0
+  __DATA_CONST.__got: 0x150
   __DATA.__objc_const: 0x1700
-  __DATA.__objc_selrefs: 0x878
+  __DATA.__objc_selrefs: 0x880
   __DATA.__objc_ivar: 0xe0
   __DATA.__objc_data: 0x550
   __DATA.__data: 0x180

   - /usr/lib/libobjc.A.dylib
   Functions: 233
   Symbols:   196
-  CStrings:  563
+  CStrings:  565
 
Symbols:
+ ___NSArray0__struct
- _objc_retain_x23
Functions:
~ sub_100001138 : 936 -> 1040
~ sub_100001560 -> sub_1000015c8 : 684 -> 1044
CStrings:
+ "addObjectsFromArray:"
+ "alternateUsagePairs"
```
