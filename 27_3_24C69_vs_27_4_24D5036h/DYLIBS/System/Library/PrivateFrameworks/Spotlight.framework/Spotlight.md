## Spotlight

> `/System/Library/PrivateFrameworks/Spotlight.framework/Spotlight`

### Sections with Same Size but Changed Content

- `__TEXT.__oslogstring`

```diff

-2465.2.13.0.0
-  __TEXT.__text: 0xa54d8
-  __TEXT.__objc_methlist: 0x2ebc
+2465.3.1.0.0
+  __TEXT.__text: 0xa5958
+  __TEXT.__objc_methlist: 0x2f1c
   __TEXT.__const: 0xe84
   __TEXT.__oslogstring: 0x5822
   __TEXT.__cstring: 0x37fc

   __TEXT.__swift5_capture: 0x3f4
   __TEXT.__swift5_assocty: 0x60
   __TEXT.__swift5_builtin: 0x3c
-  __TEXT.__unwind_info: 0x18f0
+  __TEXT.__unwind_info: 0x18f8
   __TEXT.__eh_frame: 0x1200
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
   __DATA_CONST.__const: 0xf18
-  __DATA_CONST.__objc_classlist: 0x170
+  __DATA_CONST.__objc_classlist: 0x178
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3150
+  __DATA_CONST.__objc_selrefs: 0x3180
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0xc0
   __DATA_CONST.__objc_arraydata: 0x3e8
-  __DATA_CONST.__got: 0x1978
-  __AUTH_CONST.__const: 0x1528
+  __DATA_CONST.__got: 0x1980
+  __AUTH_CONST.__const: 0x1508
   __AUTH_CONST.__cfstring: 0x3140
-  __AUTH_CONST.__objc_const: 0x5278
+  __AUTH_CONST.__objc_const: 0x5308
   __AUTH_CONST.__weak_auth_got: 0x10
   __AUTH_CONST.__objc_intobj: 0x240
   __AUTH_CONST.__objc_arrayobj: 0xc0
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH_CONST.__auth_got: 0x13b0
-  __AUTH.__objc_data: 0x648
+  __AUTH.__objc_data: 0x698
   __AUTH.__data: 0x50
   __DATA.__objc_ivar: 0x46c
   __DATA.__data: 0x6d8

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 1850
-  Symbols:   3420
+  Functions: 1855
+  Symbols:   3431
   CStrings:  953
 
Symbols:
+ +[SPKQueryKindFilter _setTokensForTestingEmail:other:]
+ +[SPKQueryKindFilter emailTokens]
+ +[SPKQueryKindFilter normalizedQuery:]
+ +[SPKQueryKindFilter otherKindTokens]
+ +[SPKQueryKindFilter preheat]
+ +[SPKQueryKindFilter queryHasKindFilter:]
+ +[SPKQueryKindFilter rangeOfFirstMarkerInNormalizedQuery:fromIndex:]
+ _OBJC_CLASS_$_SPKQueryKindFilter
+ _OBJC_METACLASS_$_SPKQueryKindFilter
+ __OBJC_$_CLASS_METHODS_SPKQueryKindFilter
+ __OBJC_CLASS_RO_$_SPKQueryKindFilter
+ __OBJC_METACLASS_RO_$_SPKQueryKindFilter
+ ___ensureTokensLoaded_block_invoke
+ _extractMarkerPrefix
- ___35+[SPKMailKindTokenStripper preheat]_block_invoke
- ___57+[SPKMailKindTokenStripper classifyQuery:forwardedQuery:]_block_invoke
- _buildTokenLists
CStrings:
+ "[SPKQueryKindFilter] Could not locate com.apple.Metadata bundle"
- "[SPKMailKindTokenStripper] Could not locate com.apple.Metadata bundle"
```
