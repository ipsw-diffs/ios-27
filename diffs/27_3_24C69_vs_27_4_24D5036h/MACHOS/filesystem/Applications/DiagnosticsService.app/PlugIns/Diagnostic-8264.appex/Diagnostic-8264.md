## Diagnostic-8264

> `/Applications/DiagnosticsService.app/PlugIns/Diagnostic-8264.appex/Diagnostic-8264`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1307.60.23.0.0
-  __TEXT.__text: 0x4eb4
+1307.80.9.0.0
+  __TEXT.__text: 0x4ed4
   __TEXT.__auth_stubs: 0x380
-  __TEXT.__objc_stubs: 0x10a0
+  __TEXT.__objc_stubs: 0x10c0
   __TEXT.__objc_methlist: 0x38c
   __TEXT.__const: 0xa0
   __TEXT.__gcc_except_tab: 0x1a8
   __TEXT.__cstring: 0x884
   __TEXT.__oslogstring: 0x92e
   __TEXT.__objc_classname: 0x92
-  __TEXT.__objc_methname: 0xf71
+  __TEXT.__objc_methname: 0xf8b
   __TEXT.__objc_methtype: 0x32a
   __TEXT.__unwind_info: 0xe8
   __DATA_CONST.__const: 0x78

   __DATA_CONST.__auth_got: 0x1d0
   __DATA_CONST.__got: 0x130
   __DATA.__objc_const: 0x680
-  __DATA.__objc_selrefs: 0x530
+  __DATA.__objc_selrefs: 0x538
   __DATA.__objc_ivar: 0x40
   __DATA.__objc_data: 0xa0
   __DATA.__data: 0x1e0

   - /usr/lib/libobjc.A.dylib
   Functions: 71
   Symbols:   111
-  CStrings:  389
+  CStrings:  390
 
Functions:
~ sub_100003710 : 1980 -> 2012
CStrings:
+ "resetPerPackBatteryStatus"
```
