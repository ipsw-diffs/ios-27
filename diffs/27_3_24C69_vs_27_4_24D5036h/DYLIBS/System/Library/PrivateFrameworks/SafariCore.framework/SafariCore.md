## SafariCore

> `/System/Library/PrivateFrameworks/SafariCore.framework/SafariCore`

```diff

-626.1.17.10.7
-  __TEXT.__text: 0x22da54
-  __TEXT.__objc_methlist: 0xdc54
+626.2.3.10.3
+  __TEXT.__text: 0x22e348
+  __TEXT.__objc_methlist: 0xdc94
   __TEXT.__const: 0x8d74
   __TEXT.__gcc_except_tab: 0x7cd4
-  __TEXT.__cstring: 0x1a37b
+  __TEXT.__cstring: 0x1a3ab
   __TEXT.__ustring: 0x1dd8
   __TEXT.__oslogstring: 0xef81
   __TEXT.__dlopen_cstrs: 0x157

   __TEXT.__swift5_types: 0x274
   __TEXT.__swift5_types2: 0x4
   __TEXT.__swift_as_entry: 0x3a8
-  __TEXT.__swift_as_ret: 0x400
-  __TEXT.__swift_as_cont: 0x808
+  __TEXT.__swift_as_ret: 0x404
+  __TEXT.__swift_as_cont: 0x80c
   __TEXT.__swift5_capture: 0x1690
   __TEXT.__swift5_protos: 0x40
   __TEXT.__swift5_mpenum: 0x18
-  __TEXT.__unwind_info: 0xab48
-  __TEXT.__eh_frame: 0xb9e8
+  __TEXT.__unwind_info: 0xab70
+  __TEXT.__eh_frame: 0xba18
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x5f20
+  __DATA_CONST.__const: 0x5f18
   __DATA_CONST.__objc_classlist: 0x760
   __DATA_CONST.__objc_catlist: 0x160
   __DATA_CONST.__objc_protolist: 0x208
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x8
-  __DATA_CONST.__objc_selrefs: 0x7bc0
+  __DATA_CONST.__objc_selrefs: 0x7be8
   __DATA_CONST.__objc_protorefs: 0xf8
   __DATA_CONST.__objc_superrefs: 0x4b8
   __DATA_CONST.__objc_arraydata: 0x2aa0
   __DATA_CONST.__got: 0x14d8
-  __AUTH_CONST.__const: 0xc7e0
-  __AUTH_CONST.__cfstring: 0x1b6a0
-  __AUTH_CONST.__objc_const: 0x17310
+  __AUTH_CONST.__const: 0xc828
+  __AUTH_CONST.__cfstring: 0x1b6c0
+  __AUTH_CONST.__objc_const: 0x17340
   __AUTH_CONST.__weak_auth_got: 0x18
   __AUTH_CONST.__objc_intobj: 0x930
   __AUTH_CONST.__objc_dictobj: 0x190
   __AUTH_CONST.__objc_arrayobj: 0x5a0
-  __AUTH_CONST.__auth_got: 0x2390
+  __AUTH_CONST.__auth_got: 0x2398
   __AUTH.__objc_data: 0xc68
   __AUTH.__data: 0x6f8
   __DATA.__objc_ivar: 0xd48
-  __DATA.__data: 0x3d10
-  __DATA.__bss: 0xb820
+  __DATA.__data: 0x3d30
+  __DATA.__bss: 0xb850
   __DATA.__common: 0x88
   __DATA_DIRTY.__objc_data: 0x4548
   __DATA_DIRTY.__data: 0x1978

   - /System/Library/PrivateFrameworks/ScreenTimeCore.framework/ScreenTimeCore
   - /System/Library/PrivateFrameworks/SharedWebCredentials.framework/SharedWebCredentials
   - /System/Library/PrivateFrameworks/SoftLinking.framework/SoftLinking
+  - /System/Library/PrivateFrameworks/SpringBoardServices.framework/SpringBoardServices
   - /System/Library/PrivateFrameworks/StorageContainersPrivate.framework/StorageContainersPrivate
   - /System/Library/PrivateFrameworks/URLFormatting.framework/URLFormatting
   - /System/Library/PrivateFrameworks/UserManagement.framework/UserManagement

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 12499
-  Symbols:   12497
-  CStrings:  5563
+  Functions: 12518
+  Symbols:   12517
+  CStrings:  5565
 
Symbols:
+ +[WBSFeatureAvailability isCameraInSearchFieldEnabled]
+ +[WBSFeatureAvailability isSearchAttachmentsButtonEnabled]
+ -[WBSDevice hasDynamicIsland]
+ -[WBSSavedAccountStore _mergeSavedAccountWithPasskey:toSavedAccountWithPassword:completionHandler:]
+ -[WBSSavedAccountStore _mergeSavedAccountWithPasskeyOnInternalQueue:toSavedAccountWithPassword:]
+ GCC_except_table337
+ GCC_except_table377
+ GCC_except_table440
+ _SBSIsSystemApertureAvailable
+ _WBSMTESafeComparePointers
+ _WBSOSLogSearchAttachments
+ _WBSOSLogSearchAttachments.log
+ _WBSOSLogSearchAttachments.onceToken
+ ___54+[WBSFeatureAvailability isCameraInSearchFieldEnabled]_block_invoke
+ ___58+[WBSFeatureAvailability isSearchAttachmentsButtonEnabled]_block_invoke
+ ___81-[WBSSavedAccountStore _mergeSavedAccountWithPasskey:toSavedAccountWithPassword:]_block_invoke
+ ___99-[WBSSavedAccountStore _mergeSavedAccountWithPasskey:toSavedAccountWithPassword:completionHandler:]_block_invoke
+ ___WBSOSLogSearchAttachments_block_invoke
+ ___swift_closure_destructor.35Tm
+ ___swift_closure_destructor.44Tm
+ _isCameraInSearchFieldEnabled.isCameraInSearchFieldEnabled
+ _isCameraInSearchFieldEnabled.onceToken
+ _isSearchAttachmentsButtonEnabled.isSearchAttachmentsButtonEnabled
+ _isSearchAttachmentsButtonEnabled.onceToken
- GCC_except_table474
- _WBSDebugVerticalToolbarIncludesShare
- ___swift_closure_destructor.32Tm
- ___swift_closure_destructor.41Tm
CStrings:
+ "EnableCameraInSearchField"
+ "EnableSearchAttachmentsButton"
+ "SearchAttachments"
- "DebugVerticalToolbarIncludesShare"
```
