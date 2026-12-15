## IconFoundation

> `/System/Library/PrivateFrameworks/IconFoundation.framework/IconFoundation`

```diff

-793.2.6.0.0
-  __TEXT.__text: 0x3a3f4
-  __TEXT.__objc_methlist: 0x31d4
+793.2.7.0.0
+  __TEXT.__text: 0x3a754
+  __TEXT.__objc_methlist: 0x321c
   __TEXT.__cstring: 0x12cf8
   __TEXT.__const: 0x998
   __TEXT.__oslogstring: 0xcd3

   __TEXT.__swift5_typeref: 0x48
   __TEXT.__swift5_fieldmd: 0xb0
   __TEXT.__swift5_types: 0x2c
-  __TEXT.__unwind_info: 0xf48
+  __TEXT.__unwind_info: 0xf58
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1f60
+  __DATA_CONST.__objc_selrefs: 0x1fa0
   __DATA_CONST.__objc_superrefs: 0x120
   __DATA_CONST.__objc_arraydata: 0x18
   __DATA_CONST.__got: 0x3c8
   __AUTH_CONST.__const: 0x8c8
   __AUTH_CONST.__cfstring: 0x1b80
-  __AUTH_CONST.__objc_const: 0x4e48
+  __AUTH_CONST.__objc_const: 0x4e78
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH_CONST.__auth_got: 0x8e8
-  __DATA.__objc_ivar: 0x34c
+  __DATA.__objc_ivar: 0x350
   __DATA.__data: 0xd8
   __DATA.__crash_info: 0x148
   __DATA.__bss: 0x2e8

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 1557
-  Symbols:   2570
+  Functions: 1562
+  Symbols:   2576
   CStrings:  2891
 
Symbols:
+ +[IFBundle containedBundleWithURL:]
+ -[IFBundle initWithURL:restrictingResourcesToBundle:]
+ -[IFBundle restrictsResourcesToBundle]
+ -[IFBundle setRestrictsResourcesToBundle:]
+ -[NSURL(IconFoundationAdditions) _IF_isContainedInDirectory:]
+ GCC_except_table42
+ _OBJC_IVAR_$_IFBundle._restrictsResourcesToBundle
- GCC_except_table40
Functions:
~ -[IFBundle URLForResource:withExtension:subdirectory:] : 60 -> 204
+ +[IFBundle containedBundleWithURL:]
+ -[IFBundle initWithURL:restrictingResourcesToBundle:]
~ -[IFBundle URLsForResourcesWithExtension:subdirectory:] : 56 -> 448
+ -[IFBundle restrictsResourcesToBundle]
+ -[IFBundle setBundle:]
+ -[NSURL(IconFoundationAdditions) _IF_isContainedInDirectory:]
```
