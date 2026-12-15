## perfdiagsselfenabled

> `/usr/libexec/perfdiagsselfenabled`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-430.1.0.0.0
-  __TEXT.__text: 0xc718
-  __TEXT.__auth_stubs: 0x600
+430.2.0.0.0
+  __TEXT.__text: 0xc764
+  __TEXT.__auth_stubs: 0x5f0
   __TEXT.__objc_stubs: 0xf40
-  __TEXT.__objc_methlist: 0xaf0
-  __TEXT.__const: 0x23c
-  __TEXT.__cstring: 0x14c0
+  __TEXT.__objc_methlist: 0xafc
+  __TEXT.__const: 0x20c
+  __TEXT.__cstring: 0x14f7
   __TEXT.__oslogstring: 0x2096
   __TEXT.__objc_classname: 0xd2
   __TEXT.__objc_methtype: 0x553
-  __TEXT.__objc_methname: 0x34bb
+  __TEXT.__objc_methname: 0x3514
   __TEXT.__gcc_except_tab: 0x18
   __TEXT.__unwind_info: 0x270
-  __DATA_CONST.__const: 0x6d0
-  __DATA_CONST.__cfstring: 0x16a0
+  __DATA_CONST.__const: 0x6d8
+  __DATA_CONST.__cfstring: 0x16e0
   __DATA_CONST.__objc_classlist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x10
   __DATA_CONST.__objc_intobj: 0x18
-  __DATA_CONST.__auth_got: 0x310
+  __DATA_CONST.__auth_got: 0x308
   __DATA_CONST.__got: 0xd0
-  __DATA.__objc_const: 0x1bd0
-  __DATA.__objc_selrefs: 0x790
-  __DATA.__objc_ivar: 0x1c8
+  __DATA.__objc_const: 0x1c00
+  __DATA.__objc_selrefs: 0x798
+  __DATA.__objc_ivar: 0x1cc
   __DATA.__objc_data: 0x370
   __DATA.__data: 0x38
   __DATA.__bss: 0x68

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libtailspin.dylib
-  Functions: 322
-  Symbols:   130
-  CStrings:  843
+  Functions: 323
+  Symbols:   129
+  CStrings:  848
 
Symbols:
- _objc_retain_x3
CStrings:
+ "HangTracerSamplingPercentForSubHangs"
+ "Td,R,V_samplingPercentForSubHangs"
+ "_samplingPercentForSubHangs"
+ "always_on_subhang"
+ "samplingPercentForSubHangs"
+ "\xf0\xf0a!f!"
- "\xf0\xf0Q!f!"
```
