## Seeding

> `/System/Library/PrivateFrameworks/Seeding.framework/Seeding`

```diff

-131.0.0.0.0
-  __TEXT.__text: 0x1d62c
-  __TEXT.__objc_methlist: 0x16c4
+132.0.0.0.0
+  __TEXT.__text: 0x1d6a0
+  __TEXT.__objc_methlist: 0x16cc
   __TEXT.__const: 0x108
   __TEXT.__gcc_except_tab: 0x620
-  __TEXT.__cstring: 0x21ef
+  __TEXT.__cstring: 0x220b
   __TEXT.__oslogstring: 0x3262
-  __TEXT.__unwind_info: 0x878
+  __TEXT.__unwind_info: 0x880
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1180
+  __DATA_CONST.__objc_selrefs: 0x1188
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x48
   __DATA_CONST.__objc_arraydata: 0x30
   __DATA_CONST.__got: 0x2b8
   __AUTH_CONST.__const: 0x300
-  __AUTH_CONST.__cfstring: 0x1aa0
+  __AUTH_CONST.__cfstring: 0x1ae0
   __AUTH_CONST.__objc_const: 0x2c60
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x78

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 703
-  Symbols:   1152
-  CStrings:  601
+  Functions: 704
+  Symbols:   1153
+  CStrings:  603
 
Symbols:
+ +[SDDevice deviceIsHomeView]
Functions:
~ _SDPlatformFromString : 212 -> 240
~ _SDStringArrayFromPlatforms : 240 -> 264
~ +[SDDevice devicePlatform] : 36 -> 68
+ +[SDDevice deviceIsHomeView]
~ +[SDDevice deviceClassForProductType:] : 324 -> 348
CStrings:
+ "HomeAccessory"
+ "homeaccessory"
```
