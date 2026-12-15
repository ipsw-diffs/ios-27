## iCloudQuotaUI

> `/System/Library/PrivateFrameworks/iCloudQuotaUI.framework/iCloudQuotaUI`

```diff

-301.24.2.9.0
-  __TEXT.__text: 0x16b090
-  __TEXT.__objc_methlist: 0x9f0c
+301.24.2.10.0
+  __TEXT.__text: 0x16bdc4
+  __TEXT.__objc_methlist: 0x9f54
   __TEXT.__const: 0xad44
-  __TEXT.__gcc_except_tab: 0xf98
-  __TEXT.__cstring: 0xb436
-  __TEXT.__oslogstring: 0xc2e2
+  __TEXT.__gcc_except_tab: 0xf9c
+  __TEXT.__cstring: 0xb506
+  __TEXT.__oslogstring: 0xc4c2
   __TEXT.__dlopen_cstrs: 0x691
   __TEXT.__swift5_typeref: 0x9fee
   __TEXT.__swift5_reflstr: 0x1b30

   __TEXT.__swift_as_cont: 0x180
   __TEXT.__swift5_builtin: 0x50
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x5528
+  __TEXT.__unwind_info: 0x5550
   __TEXT.__eh_frame: 0x3598
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x27a8
+  __DATA_CONST.__const: 0x27b0
   __DATA_CONST.__objc_classlist: 0x590
   __DATA_CONST.__objc_catlist: 0x88
   __DATA_CONST.__objc_protolist: 0x278
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6ca0
+  __DATA_CONST.__objc_selrefs: 0x6cd0
   __DATA_CONST.__objc_protorefs: 0x80
   __DATA_CONST.__objc_superrefs: 0x360
   __DATA_CONST.__objc_arraydata: 0x578
   __DATA_CONST.__got: 0x1d88
-  __AUTH_CONST.__const: 0x6c20
-  __AUTH_CONST.__cfstring: 0x85a0
+  __AUTH_CONST.__const: 0x6c60
+  __AUTH_CONST.__cfstring: 0x8680
   __AUTH_CONST.__objc_const: 0x22058
   __AUTH_CONST.__objc_arrayobj: 0x120
   __AUTH_CONST.__objc_intobj: 0x1c8

   __AUTH.__data: 0x25d8
   __DATA.__objc_ivar: 0xbe4
   __DATA.__data: 0x41f8
-  __DATA.__bss: 0xcf18
+  __DATA.__bss: 0xcf38
   __DATA.__common: 0x2a8
   __DATA_DIRTY.__objc_data: 0x478
   __DATA_DIRTY.__data: 0x58

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 8113
-  Symbols:   8267
-  CStrings:  2646
+  Functions: 8125
+  Symbols:   8281
+  CStrings:  2660
 
Symbols:
+ -[ICQInAppMessaging _mockOfferAlertForReason:placement:]
+ -[ICQInAppMessaging(SignedOut) _isSignedOutMock]
+ -[ICQInAppMessaging(SignedOut) _isSignedOut]
+ -[ICQInAppMessaging(SignedOut) _signInLink]
+ -[ICQInAppMessaging(SignedOut) _signedOutAIAlertForReason:]
+ -[ICQInAppMessaging(SignedOut) signedOutAIMessageForReason:]
+ GCC_except_table32
+ GCC_except_table42
+ GCC_except_table45
+ GCC_except_table49
+ GCC_except_table59
+ GCC_except_table77
+ GCC_except_table89
+ _ICQUIInAppMessageIdentifierSignInRequired
+ __ICQContentTypeForAIReason
+ __ICQSignedOutAlertCopyKeys.onceToken
+ __ICQSignedOutAlertCopyKeys.table
+ __ICQSignedOutCopyKeys.onceToken
+ __ICQSignedOutCopyKeys.table
+ __OBJC_$_INSTANCE_METHODS_ICQInAppMessaging(SignedOut|U18)
+ ___56-[ICQInAppMessaging _mockOfferAlertForReason:placement:]_block_invoke
+ ____ICQSignedOutAlertCopyKeys_block_invoke
+ ____ICQSignedOutCopyKeys_block_invoke
- GCC_except_table28
- GCC_except_table44
- GCC_except_table47
- GCC_except_table58
- GCC_except_table60
- GCC_except_table75
- GCC_except_table87
- __OBJC_$_INSTANCE_METHODS_ICQInAppMessaging(U18)
- ___60-[ICQInternetPrivacyDetailSpecifierProvider _switchOffAlert]_block_invoke_3
CStrings:
+ "No primary Apple Account for bundle %{public}@; using signed-out AI-limit copy"
+ "No signed-out %{public}@ alert for bundle %{public}@"
+ "No signed-out %{public}@ copy for bundle %{public}@"
+ "Returning signed-out %{public}@ alert for bundle %{public}@"
+ "Returning signed-out %{public}@ message for bundle %{public}@"
+ "SIGNED_OUT_AI_CANCEL_BUTTON_TITLE"
+ "SIGNED_OUT_AI_CONCISE_TITLE"
+ "SIGNED_OUT_AI_MESSAGE"
+ "SIGNED_OUT_AI_SIGN_IN_BUTTON_TITLE"
+ "SignInRequired"
+ "Unable to find in-app message for reason %{public}@: %{public}@"
+ "fetchAlertForReason:%{public}@ placement:%{public}@ returning alert from icqctl mock offer %{public}@"
+ "https://support.apple.com/127901?cid=mc-ols-icloud-article_127901-ios_ipados-62020270"
+ "icqctl signed-out mock is set; using signed-out AI-limit copy"
+ "prefs:root=APPLE_ACCOUNT"
+ "signInBtnId"
- "INTERNET_PRIVACY_OPEN_SYSTEM_STATUS_BUTTON_TITLE"
- "Unable to find in-app message for reason %{public}@"
```
