## HangHUD

> `/System/Library/CoreServices/HangHUD.app/HangHUD`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-430.1.0.0.0
-  __TEXT.__text: 0x31a50
+430.2.0.0.0
+  __TEXT.__text: 0x31a88
   __TEXT.__auth_stubs: 0xc90
   __TEXT.__objc_stubs: 0x5c60
-  __TEXT.__objc_methlist: 0x33dc
-  __TEXT.__const: 0x510
+  __TEXT.__objc_methlist: 0x33ec
+  __TEXT.__const: 0x4e0
   __TEXT.__gcc_except_tab: 0x43c
-  __TEXT.__objc_methname: 0xa91a
-  __TEXT.__cstring: 0x3930
+  __TEXT.__objc_methname: 0xa973
+  __TEXT.__cstring: 0x3955
   __TEXT.__objc_classname: 0x46d
   __TEXT.__objc_methtype: 0x1a2f
   __TEXT.__oslogstring: 0x5309
   __TEXT.__unwind_info: 0xce0
-  __DATA_CONST.__const: 0x1c98
-  __DATA_CONST.__cfstring: 0x5300
+  __DATA_CONST.__const: 0x1ca0
+  __DATA_CONST.__cfstring: 0x5320
   __DATA_CONST.__objc_classlist: 0x178
   __DATA_CONST.__objc_protolist: 0x68
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__objc_arrayobj: 0x60
   __DATA_CONST.__auth_got: 0x658
   __DATA_CONST.__got: 0x308
-  __DATA.__objc_const: 0x6c08
-  __DATA.__objc_selrefs: 0x21a0
-  __DATA.__objc_ivar: 0x63c
+  __DATA.__objc_const: 0x6c38
+  __DATA.__objc_selrefs: 0x21a8
+  __DATA.__objc_ivar: 0x640
   __DATA.__objc_data: 0xeb0
   __DATA.__data: 0x518
   __DATA.__bss: 0x2f8

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1563
+  Functions: 1564
   Symbols:   305
-  CStrings:  3130
+  CStrings:  3134
 
Functions:
~ sub_100007470 : 8516 -> 8564
+ sub_10000ac70
CStrings:
+ "HangTracerSamplingPercentForSubHangs"
+ "Td,R,V_samplingPercentForSubHangs"
+ "_samplingPercentForSubHangs"
+ "samplingPercentForSubHangs"
```
