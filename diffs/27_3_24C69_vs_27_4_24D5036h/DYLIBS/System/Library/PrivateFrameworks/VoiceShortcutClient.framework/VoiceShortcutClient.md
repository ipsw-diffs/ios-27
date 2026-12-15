## VoiceShortcutClient

> `/System/Library/PrivateFrameworks/VoiceShortcutClient.framework/VoiceShortcutClient`

```diff

-5206.0.6.502.0
-  __TEXT.__text: 0x15920c
+5301.0.1.0.0
+  __TEXT.__text: 0x159f38
   __TEXT.__objc_methlist: 0xcff4
-  __TEXT.__const: 0xffa0
+  __TEXT.__const: 0xffc0
   __TEXT.__dlopen_cstrs: 0xdb4
-  __TEXT.__cstring: 0x183c4
-  __TEXT.__swift5_typeref: 0x3a53
+  __TEXT.__cstring: 0x183c6
+  __TEXT.__swift5_typeref: 0x3a67
   __TEXT.__swift5_reflstr: 0x1684
   __TEXT.__swift5_assocty: 0x510
   __TEXT.__constg_swiftt: 0x37c8

   __TEXT.__swift_as_ret: 0xf0
   __TEXT.__swift_as_cont: 0x1d0
   __TEXT.__swift5_mpenum: 0x8c
-  __TEXT.__gcc_except_tab: 0x19e0
+  __TEXT.__gcc_except_tab: 0x1a0c
   __TEXT.__ustring: 0x1de
-  __TEXT.__unwind_info: 0x72f0
-  __TEXT.__eh_frame: 0x6660
+  __TEXT.__unwind_info: 0x7318
+  __TEXT.__eh_frame: 0x66b8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0xd8
   __DATA_CONST.__objc_protolist: 0x180
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6230
+  __DATA_CONST.__objc_selrefs: 0x6240
   __DATA_CONST.__objc_protorefs: 0xa0
   __DATA_CONST.__objc_superrefs: 0x7f0
   __DATA_CONST.__objc_arraydata: 0x4740
-  __DATA_CONST.__got: 0x1240
+  __DATA_CONST.__got: 0x1258
   __AUTH_CONST.__const: 0xa7f8
   __AUTH_CONST.__cfstring: 0x19ca0
   __AUTH_CONST.__objc_const: 0x1aac8

   __AUTH_CONST.__objc_intobj: 0x4d88
   __AUTH_CONST.__objc_arrayobj: 0x180
   __AUTH_CONST.__objc_dictobj: 0x280
-  __AUTH_CONST.__auth_got: 0x1ef8
+  __AUTH_CONST.__auth_got: 0x1f28
   __AUTH.__objc_data: 0x3fa8
   __AUTH.__data: 0x1b00
   __DATA.__objc_ivar: 0xd30
-  __DATA.__data: 0x4690
+  __DATA.__data: 0x46a0
   __DATA.__bss: 0x1b1e0
   __DATA.__common: 0x98
   __DATA_DIRTY.__objc_data: 0x2368

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 10978
-  Symbols:   11783
+  Functions: 10994
+  Symbols:   11790
   CStrings:  4434
 
Symbols:
+ -[VCImageCache .cxx_destruct]
+ -[VCImageCache backingStore]
+ -[VCImageCache imageForKey:]
+ -[VCImageCache init]
+ -[VCImageCache lock]
+ -[VCImageCache removeAllObjects]
+ -[VCImageCache setImage:forKey:]
+ GCC_except_table4005
+ GCC_except_table4122
+ GCC_except_table4135
+ GCC_except_table4137
+ GCC_except_table4145
+ GCC_except_table4250
+ GCC_except_table4254
+ GCC_except_table4267
+ GCC_except_table4374
+ GCC_except_table4425
+ GCC_except_table4456
+ GCC_except_table4473
+ GCC_except_table4478
+ GCC_except_table4485
+ GCC_except_table4493
+ GCC_except_table4500
+ GCC_except_table4505
+ GCC_except_table4510
+ GCC_except_table4527
+ GCC_except_table4531
+ GCC_except_table4544
+ GCC_except_table4562
+ _NSOSStatusErrorDomain
+ _OBJC_CLASS_$_VCImageCache
+ _OBJC_IVAR_$_VCImageCache._backingStore
+ _OBJC_IVAR_$_VCImageCache._lock
+ _OBJC_METACLASS_$_VCImageCache
+ _VCInstallationStateOfAppWithIdentifier
+ _VCMayBeRestoringApps
+ __OBJC_$_INSTANCE_METHODS_VCImageCache
+ __OBJC_$_INSTANCE_VARIABLES_VCImageCache
+ __OBJC_$_PROP_LIST_VCImageCache
+ __OBJC_CLASS_RO_$_VCImageCache
+ __OBJC_METACLASS_RO_$_VCImageCache
+ ___VCMayBeRestoringApps_block_invoke
+ _symbolic _____ySsG s10ArraySliceV
+ _symbolic _____ySsG s23_ContiguousArrayStorageC
- -[WFImageCache .cxx_destruct]
- -[WFImageCache backingStore]
- -[WFImageCache imageForKey:]
- -[WFImageCache init]
- -[WFImageCache lock]
- -[WFImageCache removeAllObjects]
- -[WFImageCache setImage:forKey:]
- GCC_except_table4119
- GCC_except_table4126
- GCC_except_table4134
- GCC_except_table4142
- GCC_except_table4247
- GCC_except_table4251
- GCC_except_table4264
- GCC_except_table4371
- GCC_except_table4422
- GCC_except_table4453
- GCC_except_table4458
- GCC_except_table4475
- GCC_except_table4479
- GCC_except_table4484
- GCC_except_table4497
- GCC_except_table4502
- GCC_except_table4507
- GCC_except_table4524
- GCC_except_table4528
- GCC_except_table4541
- GCC_except_table4559
- _OBJC_CLASS_$_WFImageCache
- _OBJC_IVAR_$_WFImageCache._backingStore
- _OBJC_IVAR_$_WFImageCache._lock
- _OBJC_METACLASS_$_WFImageCache
- __OBJC_$_INSTANCE_METHODS_WFImageCache
- __OBJC_$_INSTANCE_VARIABLES_WFImageCache
- __OBJC_$_PROP_LIST_WFImageCache
- __OBJC_CLASS_RO_$_WFImageCache
- __OBJC_METACLASS_RO_$_WFImageCache
CStrings:
+ "Degrees Fahrenheit Temperature"
+ "VCImageCache.m"
+ "degreesign.fahrenheit"
- "Degrees Farenheit Temperature"
- "WFImageCache.m"
- "degreesign.farenheit"
```
