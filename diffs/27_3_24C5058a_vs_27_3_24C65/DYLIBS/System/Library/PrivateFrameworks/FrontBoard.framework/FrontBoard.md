## FrontBoard

> `/System/Library/PrivateFrameworks/FrontBoard.framework/FrontBoard`

```diff

 1153.3.2.0.0
-  __TEXT.__text: 0x84b1c
-  __TEXT.__objc_methlist: 0x5b10
+  __TEXT.__text: 0x85900
+  __TEXT.__objc_methlist: 0x5b20
   __TEXT.__const: 0x2dc
-  __TEXT.__cstring: 0xb551
-  __TEXT.__oslogstring: 0x6176
+  __TEXT.__cstring: 0xb70c
+  __TEXT.__oslogstring: 0x63ae
   __TEXT.__gcc_except_tab: 0xda0
   __TEXT.__dlopen_cstrs: 0x20a
   __TEXT.__unwind_info: 0x2038

   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x270
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3858
+  __DATA_CONST.__objc_selrefs: 0x3860
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x228
   __DATA_CONST.__objc_arraydata: 0x20
-  __DATA_CONST.__got: 0x908
+  __DATA_CONST.__got: 0x910
   __AUTH_CONST.__const: 0x8a0
-  __AUTH_CONST.__cfstring: 0x8fe0
+  __AUTH_CONST.__cfstring: 0x90c0
   __AUTH_CONST.__objc_const: 0xb728
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_arrayobj: 0x30

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 3184
-  Symbols:   4778
-  CStrings:  1782
+  Functions: 3189
+  Symbols:   4782
+  CStrings:  1803
 
Symbols:
+ -[FBSystemService _vetActionsInOptions:withMode:reason:]
+ _FBSOpenApplicationOptionKeyActions
+ ___BSSafeCast
+ __os_feature_enabled_impl
CStrings:
+ "Actions with replies are disallowed for %s."
+ "Disallowed action for %s."
+ "Invalid action for %s."
+ "Invalid actions for %s."
+ "UIKit"
+ "Un-trusted clients may no longer open view-service apps."
+ "[FBSystemService][%{public}@] Allowing un-trusted request from %{public}@ for validated URL."
+ "[FBSystemService][%{public}@] Allowing un-trusted request from %{public}@ for validated open-document URL."
+ "[FBSystemService][%{public}@] Allowing un-trusted request from %{public}@ for validated payload."
+ "[FBSystemService][%{public}@] Allowing un-trusted request from %{public}@ for validated user activity."
+ "[FBSystemService][%{public}@] Trusting open request from %{public}@ for allow-listed background activation."
+ "[FBSystemService][%{public}@] Trusting open request from %{public}@ for debugging."
+ "[FBSystemService][%{public}@] Trusting open request from %{public}@ for entitlement."
+ "[FBSystemService][%{public}@] Trusting open request from %{public}@ for legacy sensitive URL request."
+ "[FBSystemService][%{public}@] Trusting open request from %{public}@ for view-service background activation."
+ "allow-listed background activation"
+ "app_viewservices_independence"
+ "legacy sensitive URL request"
+ "reason != ((void*)0)"
+ "reason cannot be zero length"
+ "validated URL"
+ "validated open-document URL"
+ "validated payload"
+ "validated user activity"
+ "view-service background activation"
- "[FBSystemService][%{public}@] Allowing un-trusted request from %{public}@."
- "[FBSystemService][%{public}@] Trusting allow-listed background activation from %{public}@."
- "[FBSystemService][%{public}@] Trusting entitled client %{public}@."
- "[FBSystemService][%{public}@] Trusting legacy sensitive URL request from %{public}@."
```
