## FindMyDevice

> `/System/Library/PrivateFrameworks/FindMyDevice.framework/FindMyDevice`

```diff

-482.32.9.13.7
-  __TEXT.__text: 0x2aee0
-  __TEXT.__objc_methlist: 0x2c04
+482.32.9.13.8
+  __TEXT.__text: 0x2b698
+  __TEXT.__objc_methlist: 0x2c4c
   __TEXT.__const: 0x1858
-  __TEXT.__oslogstring: 0x310c
-  __TEXT.__cstring: 0x4747
+  __TEXT.__oslogstring: 0x31e5
+  __TEXT.__cstring: 0x47c7
   __TEXT.__gcc_except_tab: 0x214
   __TEXT.__swift5_typeref: 0x3d7
   __TEXT.__swift5_reflstr: 0x116

   __TEXT.__swift5_fieldmd: 0x424
   __TEXT.__swift5_proto: 0x174
   __TEXT.__swift5_types: 0x64
-  __TEXT.__unwind_info: 0xc38
+  __TEXT.__unwind_info: 0xc48
   __TEXT.__eh_frame: 0x380
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0xb0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1440
+  __DATA_CONST.__objc_selrefs: 0x1458
   __DATA_CONST.__objc_protorefs: 0x68
   __DATA_CONST.__objc_superrefs: 0x138
   __DATA_CONST.__got: 0x1d0
   __AUTH_CONST.__const: 0x12c8
   __AUTH_CONST.__cfstring: 0x3fc0
-  __AUTH_CONST.__objc_const: 0x7d68
+  __AUTH_CONST.__objc_const: 0x7da8
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH_CONST.__auth_got: 0x3e8
   __AUTH.__objc_data: 0x5f0
   __AUTH.__data: 0x98
-  __DATA.__objc_ivar: 0x258
+  __DATA.__objc_ivar: 0x25c
   __DATA.__data: 0xae8
   __DATA.__bss: 0x3210
   __DATA.__common: 0x8

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
-  Functions: 1484
-  Symbols:   2370
-  CStrings:  934
+  Functions: 1496
+  Symbols:   2377
+  CStrings:  941
 
Symbols:
+ -[FMDActivationLockInfo financierName]
+ -[FMDActivationLockInfo setFinancierName:]
+ -[FMDFMIPManager financierNameWithCompletion:]
+ -[FMDFMIPManager updateFinancierName:withCompletion:]
+ _OBJC_IVAR_$_FMDActivationLockInfo._financierName
+ ___46-[FMDFMIPManager financierNameWithCompletion:]_block_invoke
+ ___53-[FMDFMIPManager updateFinancierName:withCompletion:]_block_invoke
CStrings:
+ "%@ - [\n\t%@\n\t%@\n\t%@\n\tAL Status %d\n\tofflineFinding %d,\n\trestrictedSKU %d\n\tofflineFindingInLPM %d\n\tfmLockType: %@\n\tfinancierNameLength: %lu]"
+ "%s nameLength=%lu"
+ "-[FMDFMIPManager financierNameWithCompletion:]"
+ "-[FMDFMIPManager updateFinancierName:withCompletion:]"
+ "XPC error for financierNameWithCompletion: %li"
+ "XPC error for updateFinancierName:withCompletion: %li"
+ "financierNameWithCompletion encountered an error: %@"
+ "updateFinancierName encountered an error: %@"
- "%@ - [\n\t%@\n\t%@\n\t%@\n\tAL Status %d\n\tofflineFinding %d,\n\trestrictedSKU %d\n\tofflineFindingInLPM %d\n\tfmLockType: %@]"
```
