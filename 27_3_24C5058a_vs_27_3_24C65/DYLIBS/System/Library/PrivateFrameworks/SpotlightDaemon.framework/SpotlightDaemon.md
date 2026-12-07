## SpotlightDaemon

> `/System/Library/PrivateFrameworks/SpotlightDaemon.framework/SpotlightDaemon`

```diff

 2465.2.13.0.0
-  __TEXT.__text: 0xccf24
-  __TEXT.__objc_methlist: 0x4f1c
+  __TEXT.__text: 0xcd2b4
+  __TEXT.__objc_methlist: 0x4f3c
   __TEXT.__const: 0x420
-  __TEXT.__cstring: 0xa0a5
+  __TEXT.__cstring: 0xa082
   __TEXT.__gcc_except_tab: 0x4b04
-  __TEXT.__oslogstring: 0xd917
+  __TEXT.__oslogstring: 0xd97d
   __TEXT.__dlopen_cstrs: 0xf4
-  __TEXT.__unwind_info: 0x2b20
+  __TEXT.__unwind_info: 0x2b28
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_protolist: 0x50
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3ff0
+  __DATA_CONST.__objc_selrefs: 0x4008
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x158
   __DATA_CONST.__objc_arraydata: 0x320
   __DATA_CONST.__got: 0xc40
   __AUTH_CONST.__const: 0x1448
-  __AUTH_CONST.__cfstring: 0x8420
-  __AUTH_CONST.__objc_const: 0x66d8
+  __AUTH_CONST.__cfstring: 0x83c0
+  __AUTH_CONST.__objc_const: 0x6728
   __AUTH_CONST.__weak_auth_got: 0x10
   __AUTH_CONST.__objc_arrayobj: 0x3c0
   __AUTH_CONST.__objc_intobj: 0x228
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__auth_got: 0x1180
   __AUTH.__objc_data: 0x2d0
-  __DATA.__objc_ivar: 0x58c
+  __DATA.__objc_ivar: 0x594
   __DATA.__data: 0x410
   __DATA.__bss: 0x1f8
   __DATA.__common: 0x4

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libutil.dylib
-  Functions: 3524
-  Symbols:   5294
-  CStrings:  2790
+  Functions: 3529
+  Symbols:   5300
+  CStrings:  2793
 
Symbols:
+ -[SDConnectionConfiguration mayUseSupplementalQueryFields]
+ -[SDConnectionConfiguration platformBinary]
+ -[SDConnectionConfiguration shouldLogSupplementalQueryFieldRejection]
+ -[SPCoreSpotlightTask _makeAdditionalQueryGroupsForQueryContext:]
+ -[SPCoreSpotlightTask _makeInstantAnswersQueryGroupsForQueryContext:]
+ GCC_except_table49
+ GCC_except_table53
+ GCC_except_table57
+ GCC_except_table60
+ GCC_except_table64
+ GCC_except_table67
+ _OBJC_IVAR_$_SDConnectionConfiguration._platformBinary
+ _OBJC_IVAR_$_SDConnectionConfiguration._supplementalQueryFieldRejectionLogged
+ _bundleIDsOutsideScope
- -[SPCoreSpotlightTask _makeAdditionalQueryStringForQueryContext:]
- -[SPCoreSpotlightTask _makeInstantAnswersQueryStringForQueryContext:]
- GCC_except_table48
- GCC_except_table52
- GCC_except_table54
- GCC_except_table58
- GCC_except_table61
- GCC_except_table65
CStrings:
+ "Client %@ sent a query without a context dictionary"
+ "Ignoring supplemental query fields from client %@"
+ "abi"
+ "aq"
+ "iab"
+ "iaq"
- "((%@) && (%@ == \"%@\") && (%@))"
- "((%@) && (%@))"
- "23F"
```
