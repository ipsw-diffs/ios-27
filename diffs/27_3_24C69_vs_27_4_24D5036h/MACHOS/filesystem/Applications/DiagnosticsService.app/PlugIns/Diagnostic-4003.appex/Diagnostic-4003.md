## Diagnostic-4003

> `/Applications/DiagnosticsService.app/PlugIns/Diagnostic-4003.appex/Diagnostic-4003`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1374.60.29.0.0
-  __TEXT.__text: 0x23e0
-  __TEXT.__auth_stubs: 0x470
-  __TEXT.__objc_stubs: 0x860
+1374.80.10.0.0
+  __TEXT.__text: 0x25b0
+  __TEXT.__auth_stubs: 0x480
+  __TEXT.__objc_stubs: 0x8a0
   __TEXT.__objc_methlist: 0x3bc
   __TEXT.__const: 0x20
   __TEXT.__gcc_except_tab: 0x80
-  __TEXT.__cstring: 0x10a
-  __TEXT.__objc_methname: 0x9db
+  __TEXT.__cstring: 0x11e
+  __TEXT.__objc_methname: 0xa08
   __TEXT.__oslogstring: 0x214
   __TEXT.__objc_classname: 0x9c
   __TEXT.__objc_methtype: 0x2aa
   __TEXT.__unwind_info: 0x100
   __DATA_CONST.__const: 0xa8
-  __DATA_CONST.__cfstring: 0x220
+  __DATA_CONST.__cfstring: 0x240
   __DATA_CONST.__objc_classlist: 0x18
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x8
-  __DATA_CONST.__objc_intobj: 0x168
+  __DATA_CONST.__objc_intobj: 0x180
   __DATA_CONST.__objc_floatobj: 0x10
-  __DATA_CONST.__auth_got: 0x248
-  __DATA_CONST.__got: 0x78
+  __DATA_CONST.__auth_got: 0x250
+  __DATA_CONST.__got: 0x88
   __DATA.__objc_const: 0x658
-  __DATA.__objc_selrefs: 0x2f8
+  __DATA.__objc_selrefs: 0x308
   __DATA.__objc_ivar: 0x34
   __DATA.__objc_data: 0xf0
   __DATA.__data: 0x180

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 64
-  Symbols:   109
-  CStrings:  207
+  Symbols:   112
+  CStrings:  210
 
Symbols:
+ _OBJC_CLASS_$_NSArray
+ ___NSArray0__struct
+ _objc_release_x24
+ _objc_retain_x8
- _objc_retain_x23
Functions:
~ sub_100000f28 : 936 -> 1040
~ sub_100001350 -> sub_1000013b8 : 684 -> 1044
CStrings:
+ "addObjectsFromArray:"
+ "alternateUsagePairs"
+ "arrayWithObjects:count:"
```
