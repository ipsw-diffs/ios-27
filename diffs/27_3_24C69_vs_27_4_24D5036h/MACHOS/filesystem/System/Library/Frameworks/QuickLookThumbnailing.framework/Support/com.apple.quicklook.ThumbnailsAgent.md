## com.apple.quicklook.ThumbnailsAgent

> `/System/Library/Frameworks/QuickLookThumbnailing.framework/Support/com.apple.quicklook.ThumbnailsAgent`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-218.3.2.0.0
-  __TEXT.__text: 0x17c4
-  __TEXT.__auth_stubs: 0x3c0
-  __TEXT.__objc_stubs: 0x740
+218.4.1.0.0
+  __TEXT.__text: 0x18b8
+  __TEXT.__auth_stubs: 0x3e0
+  __TEXT.__objc_stubs: 0x7e0
   __TEXT.__objc_methlist: 0x394
   __TEXT.__const: 0x80
   __TEXT.__objc_classname: 0x65
-  __TEXT.__objc_methname: 0xbc0
+  __TEXT.__objc_methname: 0xc6e
   __TEXT.__objc_methtype: 0x475
   __TEXT.__cstring: 0x104
-  __TEXT.__oslogstring: 0xcb
+  __TEXT.__oslogstring: 0xf7
   __TEXT.__gcc_except_tab: 0x30
   __TEXT.__unwind_info: 0xe8
   __DATA_CONST.__const: 0x50

   __DATA_CONST.__objc_protolist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x8
-  __DATA_CONST.__auth_got: 0x1f0
-  __DATA_CONST.__got: 0xc8
+  __DATA_CONST.__auth_got: 0x200
+  __DATA_CONST.__got: 0xd0
   __DATA.__objc_const: 0x458
-  __DATA.__objc_selrefs: 0x308
+  __DATA.__objc_selrefs: 0x330
   __DATA.__objc_ivar: 0x18
   __DATA.__objc_data: 0xa0
   __DATA.__data: 0x120

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 47
-  Symbols:   93
-  CStrings:  182
+  Symbols:   96
+  CStrings:  188
 
Symbols:
+ _OBJC_CLASS_$_QLThumbnailGenerator
+ _objc_release_x27
+ _objc_release_x28
Functions:
~ sub_100000f58 : 544 -> 788
CStrings:
+ "Rejecting thumbnail request from pid %d: %@"
+ "errorWithCode:request:additionalUserInfo:"
+ "failedToGenerateThumbnailOfType:forRequestWithUUID:error:"
+ "isAuthorizedForClientWithAuditToken:"
+ "requestedMostRepresentativeType"
+ "uuid"
```
