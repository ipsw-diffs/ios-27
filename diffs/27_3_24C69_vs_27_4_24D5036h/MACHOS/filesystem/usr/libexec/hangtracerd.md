## hangtracerd

> `/usr/libexec/hangtracerd`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-430.1.0.0.0
-  __TEXT.__text: 0x38ecc
+430.2.0.0.0
+  __TEXT.__text: 0x38ef0
   __TEXT.__auth_stubs: 0xfd0
   __TEXT.__objc_stubs: 0x5da0
-  __TEXT.__objc_methlist: 0x28a4
-  __TEXT.__const: 0x430
-  __TEXT.__cstring: 0x4e92
-  __TEXT.__objc_methname: 0x9cfc
+  __TEXT.__objc_methlist: 0x28b4
+  __TEXT.__const: 0x400
+  __TEXT.__cstring: 0x4ecc
+  __TEXT.__objc_methname: 0x9d55
   __TEXT.__objc_classname: 0x37d
-  __TEXT.__objc_methtype: 0x1355
+  __TEXT.__objc_methtype: 0x1356
   __TEXT.__gcc_except_tab: 0x450
   __TEXT.__oslogstring: 0x6c9e
   __TEXT.__unwind_info: 0xc20
-  __DATA_CONST.__const: 0x2338
-  __DATA_CONST.__cfstring: 0x6680
+  __DATA_CONST.__const: 0x2350
+  __DATA_CONST.__cfstring: 0x66c0
   __DATA_CONST.__objc_classlist: 0x128
   __DATA_CONST.__objc_protolist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__auth_got: 0x7f8
   __DATA_CONST.__got: 0x490
   __DATA_CONST.__auth_ptr: 0x10
-  __DATA.__objc_const: 0x5b10
-  __DATA.__objc_selrefs: 0x1f40
-  __DATA.__objc_ivar: 0x530
+  __DATA.__objc_const: 0x5b40
+  __DATA.__objc_selrefs: 0x1f48
+  __DATA.__objc_ivar: 0x534
   __DATA.__objc_data: 0xb90
   __DATA.__data: 0x548
   __DATA.__bss: 0x558

   - /usr/lib/libarchive.2.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libtailspin.dylib
-  Functions: 1411
+  Functions: 1412
   Symbols:   405
-  CStrings:  3199
+  CStrings:  3204
 
Functions:
~ sub_1000117e0 : 9016 -> 9044
+ sub_100015f50
CStrings:
+ "HangTracerSamplingPercentForSubHangs"
+ "SubHang Runloop Hang"
+ "Td,R,V_samplingPercentForSubHangs"
+ "^{?=II[8{hangEvent=QQddAiCCCC^{_opaque_pthread_t}Qi[64c][256c]B^?AQAQAQBB[10{HTRBStateInfo=QC}]AQ}][10{HTAssertionInfo=QQQQ[64c]B}]iQAQAQAQ}"
+ "_samplingPercentForSubHangs"
+ "samplingPercentForSubHangs"
- "^{?=II[8{hangEvent=QQdAiCCCC^{_opaque_pthread_t}Qi[64c][256c]B^?AQAQAQBB[10{HTRBStateInfo=QC}]AQ}][10{HTAssertionInfo=QQQQ[64c]B}]iQAQAQAQ}"
```
