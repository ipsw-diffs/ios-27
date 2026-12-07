## AppleMediaServices

> `/System/Library/PrivateFrameworks/AppleMediaServices.framework/AppleMediaServices`

```diff

 10.2.18.0.0
-  __TEXT.__text: 0x8f48d0
+  __TEXT.__text: 0x8f493c
   __TEXT.__delay_helper: 0x114
   __TEXT.__lazy_helpers: 0x42f4
   __TEXT.__objc_methlist: 0x26a7c
   __TEXT.__const: 0x61db8
   __TEXT.__dlopen_cstrs: 0xa54
-  __TEXT.__cstring: 0x32a83
+  __TEXT.__cstring: 0x32a88
   __TEXT.__swift5_typeref: 0x98a3
   __TEXT.__swift5_reflstr: 0x735e
   __TEXT.__swift5_assocty: 0x14d0

   __TEXT.__oslogstring: 0x395ba
   __TEXT.__gcc_except_tab: 0x5650
   __TEXT.__ustring: 0x204
-  __TEXT.__unwind_info: 0x17c00
+  __TEXT.__unwind_info: 0x17c08
   __TEXT.__eh_frame: 0x210c4
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
Functions:
~ sub_18c5b6cd0 -> sub_18c594cd0 : 88 -> 76
~ -[AMSURLProtocolHandler _handleResponse:task:] : 2028 -> 2048
~ -[AMSDelegateAction description] : 172 -> 188
~ -[AMSDialogAction description] : 264 -> 292
~ -[AMSDialogRequest description] : 208 -> 224
~ ___67-[AMSMediaTokenService _tokenRequestPromiseWithPrivateAccessToken:]_block_invoke : 1008 -> 996
~ +[AMSPaymentSheetPerformanceMetrics _clientBuildType] : 12 -> 56
~ ___44-[AMSPaymentSheetTask _performInProcessTask]_block_invoke : 836 -> 840
~ -[AMSPaymentSheetTask _recordAuthenticationTimingEventWithMethod:startTime:endTime:challengeRenderTime:success:] : 1644 -> 1640
~ ___34-[AMSPurchaseTask performPurchase]_block_invoke : 2568 -> 2576
CStrings:
+ "<private>"
- "seed"
```
