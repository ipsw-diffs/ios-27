## CoreServices

> `/System/Library/Frameworks/CoreServices.framework/CoreServices`

```diff

-1517.2.6.0.0
-  __TEXT.__text: 0x1cea24
+1517.3.2.0.0
+  __TEXT.__text: 0x1ceb78
   __TEXT.__delay_helper: 0x1b8
   __TEXT.__lazy_helpers: 0xa8
-  __TEXT.__objc_methlist: 0xe364
+  __TEXT.__objc_methlist: 0xe36c
   __TEXT.__const: 0x9f0
-  __TEXT.__cstring: 0x29659
-  __TEXT.__oslogstring: 0x16dc9
-  __TEXT.__gcc_except_tab: 0x2a374
+  __TEXT.__cstring: 0x2967f
+  __TEXT.__oslogstring: 0x16db0
+  __TEXT.__gcc_except_tab: 0x2a3d0
   __TEXT.__ustring: 0x23c
-  __TEXT.__unwind_info: 0xc7f8
+  __TEXT.__unwind_info: 0xc800
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x75c0
+  __DATA_CONST.__const: 0x7598
   __DATA_CONST.__objc_classlist: 0x7b0
   __DATA_CONST.__objc_catlist: 0x78
   __DATA_CONST.__objc_protolist: 0x180
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6638
+  __DATA_CONST.__objc_selrefs: 0x6648
   __DATA_CONST.__objc_protorefs: 0x90
   __DATA_CONST.__objc_superrefs: 0x640
   __DATA_CONST.__objc_arraydata: 0x990
   __DATA_CONST.__got: 0xbb8
   __AUTH_CONST.__const: 0x3c00
   __AUTH_CONST.__cfstring: 0x17da0
-  __AUTH_CONST.__objc_const: 0x15770
+  __AUTH_CONST.__objc_const: 0x15780
   __AUTH_CONST.__weak_auth_got: 0x18
   __AUTH_CONST.__lazy_load_got: 0x10
   __AUTH_CONST.__objc_intobj: 0x7e0

   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  Functions: 9632
-  Symbols:   14329
-  CStrings:  6126
+  Functions: 9635
+  Symbols:   14331
+  CStrings:  6127
 
Symbols:
+ -[FSNode isExecutableModeFileMaskedByHFSType]
+ __LSServer_IsForbiddenBackgroundLaunch
+ __ZL51_FSNodeGetTypeCodeOfExtensionlessExecutableModeFileP6FSNodePj
+ __ZNSt3__123__optional_storage_baseIU8__strongP12NSDictionaryLb0EE13__assign_fromB9fqn220106INS_27__optional_move_assign_baseIS3_Lb0EEEEEvOT_
- ____LSServer_OpenApplication_block_invoke
- ___block_descriptor_64_ea8_32s40s48s56bs_e20_v20?0B8"NSError"12ls32l8s40l8s48l8s56l8
CStrings:
+ "_LSServer_IsForbiddenBackgroundLaunch"
+ "denying open request from pid %d: it cannot map the LS database and provided the launch option FBSOpenApplicationOptionKeyActivateSuspended"
- "error opening %@ is being swallowed for pid %d because it cannot map the LS database and provided the launch option FBSOpenApplicationOptionKeyActivateSuspended: %@"
```
